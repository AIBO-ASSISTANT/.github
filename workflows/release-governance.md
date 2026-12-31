# Release Governance

## Semantic Versioning Strategy

AIBO Assistant enforces strict Semantic Versioning (`MAJOR.MINOR.PATCH`) across all sub-repositories and root coordination artifacts:

- **`MAJOR` (e.g., 2.0.0)**: Breaking API protocol changes (e.g., changing `POST /orchestrate` request/response envelope schemas), major database model changes requiring data migration, or complete architectural shifts.
- **`MINOR` (e.g., 1.1.0)**: Backward-compatible functionality additions (e.g., adding a new LLM provider to the Cognitive Gateway, adding new NLU intent slots, adding new dashboard analytics).
- **`PATCH` (e.g., 1.0.1)**: Backward-compatible bug fixes, security patches, performance optimizations, and documentation clarifications.

---

## Release Candidate (RC) Lifecycle

```mermaid
graph LR
    A["1. Code Freeze & Branching"] --> B["2. Automated Full Matrix CI (2,116 tests + 1 skipped)"]
    B --> C["3. Env Schema & Compose Validation"]
    C --> D["4. Smoke & Real-Stack E2E Testing"]
    D --> E["5. Production Tag & Release Notes"]
```

1. **Feature Freeze**: Changes are merged into `main` after passing branch protection status checks.
2. **Automated Verification**: Complete test matrix executes:
   - Backend unit/coverage (`598`) and integration (`167`) tests
   - Cross-repo E2E scenarios (`92` scenarios)
   - Frontend unit (`64`) and Vitest component (`164`) tests
   - Engine Pytest suite (`1,031 passed, 1 skipped` on Python 3.13)
3. **Preflight Audit**: Validate secret-injected env files against `env.validation.ts` and `src/config/settings.py`, and verify `docker-compose.production.yml` interpolation.
4. **Smoke Scenario Execution**: Run container readiness/smoke verification and `AIBO-FRONTEND/e2e-real-stack` against a candidate staging cluster to verify end-to-end user workflows without state corruption.
5. **Tagging & Documentation**: Release tags (`v1.0.0`, etc.) are minted with corresponding release notes formatted according to [`../templates/release-notes-template.md`](../templates/release-notes-template.md).

---

## Rollback Readiness Requirement

No release may be deployed to production without an established rollback plan matching [`../operations/V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md`](../operations/V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md). Database schema changes must remain backward-compatible with N-1 software versions to permit instantaneous rollback without data loss.
