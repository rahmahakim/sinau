# Sinau v1.0 — Operations

Production accepted by owner on 2026-12-15. UAT 001–006 accepted. Development milestone closed; operational maintenance begins.

Production baseline: ff6b77b81ba0bf311445691d5ed5b89a63975892.

## Maintenance
- Review and version question content before publishing. Initial published inventory: 135; draft inventory: 183. Target 30 daily sets: 1,350 published questions, subject to quality review.
- Preserve existing sessions, scores and reward ledger. Test database changes with rollback where possible.
- Review security advisories and access permissions; never commit credentials or answer keys.
- Use unique passwords. Outstanding: leaked password protection, concurrency stress tests, full post-hardening reward regression, account-management Edge Function security review, formal release tag and changelog review.
- Keep feature scope frozen unless owner approves a new milestone. Verify deployments and document changes.

Production confirmation is owner-reported, not independent automated browser verification.
