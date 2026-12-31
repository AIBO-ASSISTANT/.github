# Release Process Standards

This document establishes the release qualification procedure, release tagging discipline, and operational promotion gates for AIBO Assistant.

---

## Semantic Versioning Discipline

All repositories adhere to Semantic Versioning (`MAJOR.MINOR.PATCH`):

- **`MAJOR`**: Breaking API changes (e.g., changes to `/api/v1/` request/response envelopes or `POST /orchestrate` contract), database model breaking migrations, or authentication protocol revisions.
- **`MINOR`**: Backward-compatible new capabilities (e.g., adding LLM provider options, adding Kanban column filters, new analytical charts).
- **`PATCH`**: Backward-compatible bug fixes, security patches, performance improvements, and documentation updates.

---

## Release Candidate Qualification Gates

Before any version is tagged as a Release Candidate (`vX.Y.Z-rcN`) or promoted to production:

```mermaid
graph TD
    A["1. Automated CI Matrix (2,116 tests + 1 skipped)"] --> B["2. Env Schema & Compose Validation"]
    B --> C["3. Container Runtime Smoke & Real-Stack E2E"]
    C --> D["4. Rollback Runbook Sign-off (V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md)"]
    D --> E["5. Git Tag & Release Notes Generation"]
```

1. **Automated Verification**: Complete passing matrix across `main` CI:
   - Backend unit/coverage (`598`) + integration (`167`): `765` tests
   - Cross-repo E2E scenarios: `92` tests
   - Frontend unit (`64`) + Vitest component (`164`): `228` tests
   - Engine Pytest suite (Python 3.13): `1,031 passed, 1 skipped`
2. **Environment & Compose Validation**: Validate secret-injected env files against `AIBO-BACKEND` `env.validation.ts` and `AIBO-ENGINE-V1.0` `src/config/settings.py`, and run `docker compose -f docker-compose.production.yml config`.
3. **Smoke Execution**: Execute container readiness/smoke verification and Playwright real-stack E2E (`AIBO-FRONTEND/e2e-real-stack`) against a staging cluster before promotion.
4. **Rollback Review**: Confirm that database changes are backward-compatible and rollback steps in [`../operations/V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md`](../operations/V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md) are executable.

---

## Release Notes Specification

Every release tag MUST publish release notes using [`../templates/release-notes-template.md`](../templates/release-notes-template.md) containing:
- Executive Summary & Version Identifiers
- Affected Sub-Repositories (`AIBO-BACKEND`, `AIBO-FRONTEND`, `AIBO-ENGINE-V1.0`, `.github`)
- User-Facing Features & Bug Fixes
- API & Contract Modifications
- Database Schema Changes
- Security & Dependency Updates
- Rollback & Verification Procedures
