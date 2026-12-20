# Competency Tracker v1 (Batch 1–2)

Release: 2026-12-20. Read-only competency report; no changes to daily selection, grading, or source attempts.

- API: `sinau_competency_report(p_student uuid,p_grade integer default null)`. Private, authenticated authorization verifies active family/student, same-family parent or matching student profile. Historical grade selectable only if submitted mission exists. Grades 3–9 supported.
- Current and historical grade mapping uses mission.grade and question.grade; current live mapping/assessment mode. No destructive backfill or persisted mastery rollup.
- Per grade and objective competency, current published single-choice question versions with keys available to the student's family. Ignore superseded versions and retired/draft questions for evidence only. Feedback status does not distinguish accepted vs rejected defect; feedback alone never changes evidence. Retire or supersede confirmed defective items through question management.
- Keep latest valid submitted response per question ID; latest 10 different questions per competency; count distinct mission learning dates in this sample. 0 = unseen; fewer than 5 distinct questions or fewer than 2 days = insufficient; accuracy <60% = reinforce; below 80% = developing; >=80% = mastered. Fixed initial 80% competency target is distinct from configurable daily passing score.
- Coverage denominator is all mapped objective competencies in the chosen grade; numerator is objective competencies with >=1 valid answer. Mastery numerator is mastered. Performance/practical indicators excluded from automatic calculation.
- Admin/validator without parent role has no access to family report. No keys, raw answers, student email or other family data in report.
- SQL migration stored as supporting release detail below; database migration name sinau_competency_tracker_v1.
- Frontend adds Progres harian/Kompetensi tabs with grade/child/subject/status selection. On demand; no durable client cache. Priorities are suggestions, not changes to adaptive question selection.

## SQL applied
```sql
-- Sinau competency tracker v1: read-time, grade-specific evidence.
create or replace function private.sinau_mastery_status(p_count integer,p_days integer,p_correct integer,p_target numeric)
returns text language sql immutable set search_path='' as $$
 select case when p_count=0 then 'unseen'
             when p_count<5 or p_days<2 then 'insufficient'
             when 100.0*p_correct/p_count<60 then 'reinforce'
             when 100.0*p_correct/p_count<p_target then 'developing'
             else 'mastered' end
$$;
revoke all on function private.sinau_mastery_status(integer,integer,integer,numeric) from public,anon,authenticated;
create or replace function private.sinau_competency_report(p_student uuid,p_grade integer default null)
returns jsonb language plpgsql stable security definer set search_path='' as $$
declare s public.students%rowtype; g integer; grades jsonb; output jsonb; target constant numeric:=80;
begin
 select st.* into s from public.students st
 join public.profiles p on p.family_id=st.family_id and p.id=auth.uid()
 join public.families f on f.id=st.family_id and f.is_active
 where st.id=p_student and st.is_active and
 (p.role='parent' or (p.role='student' and st.profile_id=p.id));
 if not found then raise exception 'Access denied' using errcode='42501'; end if;
 select jsonb_agg(x.grade order by x.grade) into grades from
 (select s.grade as grade union select m.grade from public.daily_missions m
   where m.student_id=s.id and m.grade between 3 and 9
   and exists(select 1 from public.learning_sessions ls where ls.mission_id=m.id and ls.submitted_at is not null)) x;
 g:=coalesce(p_grade,s.grade);
 if not (grades @> jsonb_build_array(g)) then raise exception 'Grade not available' using errcode='22023'; end if;
 if g not between 3 and 9 then
 return jsonb_build_object('student_id',s.id,'current_grade',s.grade,'grade',g,'grades',grades,'target',target,'entries','[]'::jsonb,'supported',false);
 end if;
 with mapped as (
  select cg.competency_id,cg.learning_indicator,cg.mapping_status,cg.curriculum_basis,c.name competency,c.assessment_mode,
         d.name domain,d.subject_id
  from public.competency_grades cg join public.competencies c on c.id=cg.competency_id
  join public.domains d on d.id=c.domain_id
  where cg.grade=g and d.subject_id in ('matematika','bahasa_indonesia')
 ), eligible as (
  select q.id question_id,q.competency_id,v.id version_id
  from public.questions q join mapped mp on mp.competency_id=q.competency_id and mp.assessment_mode='objective'
  join public.question_batches b on b.id=q.batch_id
  join lateral(select vv.id,vv.question_type from public.question_versions vv where vv.question_id=q.id order by vv.version desc limit 1) v on true
  join private.question_keys k on k.version_id=v.id
  where q.grade=g and q.status='published' and (q.is_shared or b.family_id=s.family_id) and v.question_type='single_choice'
 ), bank as (
  select competency_id,count(*)::integer available from eligible group by competency_id
 ), latest as (
  select distinct on (e.question_id) e.question_id,e.competency_id,m.learning_date,ls.submitted_at,a.is_correct,a.id
  from public.daily_missions m join public.learning_sessions ls on ls.mission_id=m.id and ls.submitted_at is not null
  join public.session_items i on i.session_id=ls.id join public.attempts a on a.item_id=i.id and a.is_correct is not null
  join eligible e on e.version_id=i.version_id
  where m.student_id=s.id and m.grade=g
  order by e.question_id,ls.submitted_at desc,a.id desc
 ), ranked as (
  select l.*,row_number() over(partition by competency_id order by submitted_at desc,id desc) rn from latest l
 ), evidence as (
  select competency_id,count(*)::integer practiced,
    count(*) filter(where rn<=10)::integer sample_count,
    count(*) filter(where rn<=10 and is_correct)::integer correct_count,
    count(distinct learning_date) filter(where rn<=10)::integer sample_days,
    max(learning_date) last_practiced
  from ranked group by competency_id
 ), data as (
  select mp.*,coalesce(b.available,0) available,
    coalesce(e.practiced,0) practiced,coalesce(e.sample_count,0) sample_count,coalesce(e.correct_count,0) correct_count,
    coalesce(e.sample_days,0) sample_days,e.last_practiced,
    case when e.sample_count>0 then round(100.0*e.correct_count/e.sample_count,1) end accuracy,
    case when mp.assessment_mode<>'objective' then 'manual'
         else private.sinau_mastery_status(coalesce(e.sample_count,0),coalesce(e.sample_days,0),coalesce(e.correct_count,0),target) end status
  from mapped mp left join bank b on b.competency_id=mp.competency_id left join evidence e on e.competency_id=mp.competency_id
 )
 select coalesce(jsonb_agg(to_jsonb(data) order by subject_id,domain,competency,competency_id),'[]'::jsonb) into output from data;
 return jsonb_build_object('student_id',s.id,'current_grade',s.grade,'grade',g,'grades',grades,'target',target,'entries',output,'supported',true);
end $$;
create or replace function public.sinau_competency_report(p_student uuid,p_grade integer default null)
returns jsonb language sql stable security invoker set search_path='' as $$
 select private.sinau_competency_report(p_student,p_grade)
$$;
revoke all on function private.sinau_competency_report(uuid,integer) from public,anon,authenticated;
revoke all on function public.sinau_competency_report(uuid,integer) from public,anon,authenticated;
grant execute on function private.sinau_competency_report(uuid,integer) to authenticated;
grant execute on function public.sinau_competency_report(uuid,integer) to authenticated;

```
