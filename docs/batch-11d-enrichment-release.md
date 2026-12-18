# Sinau — Batch 11D enrichment (2026-12-18)

Raised the four 150-question grades to 300 shared published questions each. Grades 4, 5 and 9 left unchanged. No schema, frontend, auth, roles, or historical attempts changed.

| Grade | Previous | Added Mathematics | Added Indonesian | Published Mathematics | Published Indonesian | New total |
|---|---:|---:|---:|---:|---:|---:|
| 3 | 150 | 100 | 50 | 200 | 100 | 300 |
| 4 | 300 | 0 | 0 | 210 | 90 | 300 |
| 5 | 300 | 0 | 0 | 200 | 100 | 300 |
| 6 | 150 | 100 | 50 | 200 | 100 | 300 |
| 7 | 150 | 100 | 50 | 205 | 95 | 300 |
| 8 | 150 | 100 | 50 | 205 | 95 | 300 |
| 9 | 400 | 0 | 0 | 300 | 100 | 400 |
| Total | 1,600 | 400 | 200 | 1,520 | 680 | 2,200 |

## Verification
- Four separate transactions each imported and published 150 questions. New versions and private keys: 600 each.
- Exact normalized duplicate prompts within the same grade: zero for new additions. Invalid mappings, content structures, answer indices, or publication statuses: zero.
- All eligible objective mappings in grades 3–9 remain covered. Allocation prioritized the least-exposed question counts per grade and subject.
- Existing 1,603 question rows (1,600 shared published, 3 other), 2,065 question versions and private keys each were unchanged by deterministic row hashes.
- Existing readiness check at threshold 30: grades 3–9 ready, grades 1–2 not ready. Four human-verified curriculum mapping records retained.
- All new content uses four-option single-choice with explanations and version 1. Calculation problems include parameterized variants, text-based visual representations, and original reading items. Automated structural/duplication checks are not independent educator review, item calibration, or a guarantee of semantic uniqueness. Monitor student feedback and empirical item performance.

No private answer keys, question text, or family information in this release note.
