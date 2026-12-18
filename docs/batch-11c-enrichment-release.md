# Sinau — Batch 11C enrichment
Released: 2026-12-18

## Scope
Expand the shared published question bank from 876 to 1,600, using the existing grade-specific curriculum mapping. Only objective mappings whose QA status is pending_educator or verified are eligible. Grades 1–2 remain inactive.

| Grade | Previous published | Added math | Added Indonesian | Added total | Published math | Published Indonesian | Published total |
|---|---:|---:|---:|---:|---:|---:|---:|
| 3 | 44 | 74 | 32 | 106 | 100 | 50 | 150 |
| 4 | 155 | 104 | 41 | 145 | 210 | 90 | 300 |
| 5 | 232 | 47 | 21 | 68 | 200 | 100 | 300 |
| 6 | 43 | 76 | 31 | 107 | 100 | 50 | 150 |
| 7 | 45 | 80 | 25 | 105 | 105 | 45 | 150 |
| 8 | 46 | 79 | 25 | 104 | 105 | 45 | 150 |
| 9 | 311 | 70 | 19 | 89 | 300 | 100 | 400 |
| Total | 876 | 530 | 194 | 724 | 1,120 | 480 | 1,600 |

## Verification
- Each grade imported and published in its own transaction, using the existing private batch import function.
- 724 new shared published questions, 724 version-1 records, 724 private answer keys and explanations.
- Zero invalid mappings, invalid content structure, unexpected publication states, or duplicate normalized prompts against other question IDs within the same grade.
- All eligible mapped objective competencies for grades 3–9 have at least one published question.
- Prior 879 question rows (876 published, three nonpublished), 1,341 versions, and 1,341 private keys unchanged, verified by count and deterministic row hashes.
- Four previously human-verified curriculum mappings retained; all seven supported grades ready under the existing readiness function at a 30-question threshold; grades 1–2 not ready.
- No schema, frontend, authentication, attempt history, or role changes.

## Content and limitations
Added contextual and calculation items (including parameterized variants), and original reading passages, instructions, and data interpretation questions. All additions are four-option single-choice items; answer positions are distributed and explanations included. Visual/multimodal questions use self-contained text representations of labels, posters, diagrams or tables where needed; real image-based content is deferred. Automated structural checks do not constitute formal educator validation or empirical item calibration. Existing feedback and question administration workflows remain available for ongoing review.

No question text, keys, or family data are included in this public release note.
