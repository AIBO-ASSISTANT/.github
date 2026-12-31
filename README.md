# AIBO Engineering Governance, Architecture & Operations

This repository serves as the central engineering operating system, shared architectural standards, immutable release contracts, operational runbooks, and cross-repository verification documentation for the **AIBO Assistant** multi-repository ecosystem:

- [`AIBO-BACKEND`](https://github.com/AIBO-ASSISTANT/AIBO-BACKEND) — Node 22 / Express 5 authenticated API gateway, task/schedule/project orchestration boundary, real-time Socket.io hub, and authoritative MongoDB persistence.
- [`AIBO-FRONTEND`](https://github.com/AIBO-ASSISTANT/AIBO-FRONTEND) — React 19 / Vite 8 / TypeScript modern web application, state management, and real-time interactive user interface.
- [`AIBO-ENGINE-V1.0`](https://github.com/AIBO-ASSISTANT/AIBO-ENGINE-V1.0) — Canonical cognitive AI engine, multi-provider LLM gateway (Gemini, OpenAI, Ollama), intent classification, planning pipeline, and confirmation policy.
- [`.github`](https://github.com/AIBO-ASSISTANT/.github) — Central engineering governance, community health, architecture specifications, operational runbooks, test verification matrices, and onboarding workflows.

AIBO is an intelligent personal assistant that unifies natural language intent understanding, scheduling with conflict prevention, multi-user project boards, task management, personal journaling, and proactive notification intelligence with strict monotonic deadlines and durable confirmation safety.

---

## 1. Verified System Implementation Status (V1.0 — Pre-Launch)

> **Programme Status:** `Phase 2` technical E2E roadmap accepted (`2026-12-31`). Formal **`M5`** release acceptance, **`M6`** launch authorization, cloud infrastructure provisioning, and legal license review remain **pending** — **`PRODUCTION: NO-GO`**.

| Subsystem / Area | Implementation Status | Test & Verification Evidence (`main` CI) | Architecture Notes |
| :--- | :---: | :--- | :--- |
| **Cognitive Engine** (`AIBO-ENGINE-V1.0`) | **Implemented (Pre-Launch)** | **1,031 passed, 1 skipped** (Pytest 3.13 CI), Ruff + MyPy (97 files) + `pip-audit` clean | FastAPI 0.141, Pydantic 2.13, `google-genai==3.12.0` + OpenAI + Ollama (`qwen2.5:7b`), monotonic execution budgets, `aibo-exec-proof-v1`, entropy-validated secrets. |
| **Backend API Gateway** (`AIBO-BACKEND`) | **Implemented (Pre-Launch)** | **167 integration + 598 unit/cov tests passed** (`12/12` + `54/54` suites); `0` lint errors | Express 5, Node 22+, Mongoose 9.6 (bounded 5s/10s timeouts, `503 DATABASE_UNAVAILABLE`), Redis 7 / BullMQ 6.9, Socket.io, `ORCHESTRATION_MODE` default `canonical`. |
| **Web Frontend** (`AIBO-FRONTEND`) | **Implemented (Pre-Launch)** | **64 unit + 164 Vitest component tests passed**; `8/8` CI checks incl. Playwright + axe | React 19, Vite 8, React Router 7, Zustand 5, Recharts, **light-only** semantic tokens (4 accent palettes: `emerald`, `blue`, `indigo`, `amber`), Scheduler, Kanban, Diary, Dashboard, Settings. |
| **Cross-Repo E2E Suite** | **Implemented (Pre-Launch)** | **92/92 E2E scenarios passed** + **`7/7` live Kanban DB assertions** (`0` failures) | Real Engine + Backend + isolated MongoDB `rs0` + Redis testing canonical orchestration, confirmation replay prevention, idempotency, proof validation, and failure paths. |
| **Notification Engine** | **Implemented (Pre-Launch)** | Real-time Socket.io + BullMQ queue + quiet-hours audit passing | Dual-channel real-time notifications with authoritative MongoDB persistence, category grouping, and optimistic read-state sync. |
| **Deployment & Containers** | **Local Verified / Cloud Pending** | `docker-compose.yml` validated & running locally (`6/6` healthy); `docker-compose.production.yml` requires injected secret env files | Local topology: `aibo-frontend` (Nginx `8080`), `aibo-backend` (`5000`), `aibo-engine` (`5001`), `mongodb` (`rs0`), `redis` (`6380→6379`), and `ollama` (`11434`). Registry push & cloud staging/prod pending. |
| **Observability & Diagnostics** | **Implemented (Pre-Launch)** | Dedicated health probes and in-process metrics snapshots | Structured JSON logging (Pino and Structlog), correlation propagation (`x-request-id`, `x-correlation-id`), `/api/v1/health/live`, `/ready`, `/dependencies`, and `/metrics`. |
| **Security Governance** | **Implemented (Pre-Launch)** | Zero DB mutation on security failure; `aibo-exec-proof-v1` parity enforced | Server-authoritative confirmation tokens, shared `ENGINE_SECRET` boundary, HttpOnly cookie refresh sessions (2s TOCTOU grace), JWT access tokens, input sanitization, and secret/dependency scanners. |

See the complete [Feature Maturity Matrix](docs/product/feature-maturity-matrix.md) and [Investor Scope Document](docs/product/AIBO_V1_INVESTOR_SCOPE_DOCUMENT.md) for granular breakdowns.

---

## 2. Multi-Repository Ecosystem Architecture

```
                                  ┌─────────────────────────────┐
                                  │      .github Governance     │
                                  │  (Standards, Architecture,  │
                                  │   Runbooks, Test Matrices)  │
                                  └──────────────┬──────────────┘
                                                 │ defines standards
                   ┌─────────────────────────────┼─────────────────────────────┐
                   ▼                             ▼                             ▼
    ┌─────────────────────────────┐ ┌─────────────────────────────┐ ┌─────────────────────────────┐
    │        AIBO-FRONTEND        │ │         AIBO-BACKEND        │ │       AIBO-ENGINE-V1.0      │
    │  (React 19 + Vite 8 + CSS)  │ │  (Express 5 + Mongoose + TS)│ │(FastAPI + Python + LLM Gate)│
    │  Port 8080 (Browser Client) │ │  Port 5000 (API & Gateway)  │ │  Port 5001 (Cognitive Brain)│
    └──────────────┬──────────────┘ └──────────────┬──────────────┘ └──────────────┬──────────────┘
                   │                               │                               │
                   │ HTTP /api/v1 + Bearer Token   │                               │
                   └──────────────────────────────►│ Internal HTTP + HMAC Secret   │
                                                   │ POST /orchestrate (Canonical) │
                                                   ├──────────────────────────────►│
                                                   │◄──────────────────────────────┤
                                                   │ Execution Callbacks           │
                                                   │                               │
                                                   ├──────────────┬────────────────┴────────────────┐
                                                   ▼              ▼                                 ▼
                                           ┌──────────────┐┌──────────────┐                 ┌──────────────┐
                                           │   MongoDB    ││    Redis     │                 │    Ollama    │
                                           │ (Replica rs0)││  (BullMQ +   │                 │ (Qwen2.5:7b) │
                                           │ Port 27017   ││  Rate Limit) │                 │  Port 11434  │
                                           └──────────────┘└──────────────┘                 └──────────────┘
```

| Repository | Responsibility Boundary | Primary Technologies | Authority & Access Limits |
| :--- | :--- | :--- | :--- |
| **`.github`** | Central engineering governance, architecture standards, CI/CD policy, ADRs, runbooks, and test evidence. | Markdown, JSON Schema, GitHub Actions | Owns organization-wide engineering policy; does not contain application business logic. |
| **`AIBO-BACKEND`** | Authenticated API gateway, session lifecycle, MongoDB persistence, durable state coordinator, task/schedule/project management, real-time Socket.io hub. | Node.js 22+, Express 5, TypeScript 6, Mongoose 9.6, BullMQ, Redis, Pino | Authoritative for all persistence and user authorization. Only layer with direct database connections. |
| **`AIBO-FRONTEND`** | Web application, user interface, route composition, client-side auth refresh lifecycle, responsive views, real-time WebSocket events. | React 19, Vite 8, TypeScript 6, Zustand 5, Recharts, Lucide, Vitest | Presentation and user experience. Holds access token in memory; never writes to database directly. |
| **`AIBO-ENGINE-V1.0`** | Cognitive brain, NLU intent classification, entity extraction, planning, authorization policy evaluation, multi-provider LLM gateway, execution coordinator. | Python 3.11+, FastAPI, Pydantic 2, Structlog, Uvicorn, Gemini SDK, OpenAI SDK, Ollama | Cognitive domain authority. Stateless cognitive coordinator; has **zero direct database access**. |

---

## 3. Architecture Highlights

### 3.1 Canonical Orchestration Pipeline
Cognitive interactions flow through the canonical lifecycle defined in [V1.0 Orchestration Contract](releases/V1.0_ORCHESTRATION_CONTRACT.md):
1. **Request Ingress & Budgeting**: The request enters `POST /api/v1/engine/orchestrate` with monotonic deadline ceilings (default 30s) and correlation tracking (`x-request-id`, `x-correlation-id`).
2. **Context Hydration**: Session history and semantic cognitive memory are retrieved.
3. **Understanding**: Intent classification and entity extraction anchor temporal expressions (`date_resolver.py`) relative to reference dates.
4. **Planning & Decision**: Single-task proposals or multi-action breakdown plans (`ActionBuilder`, `PlanningService`).
5. **Authorization Policy**: Actions evaluated into `AUTO_EXECUTE`, `ASK_PERMISSION`, or `REQUIRE_CONFIRMATION` based on risk level.
6. **Durable State Protection**: High-risk actions generate HMAC-SHA256 record-bound confirmation tokens stored durably in MongoDB.
7. **Atomic Execution**: On confirmation, backend atomically claims the pending state record, preventing race conditions or replay attacks.

### 3.2 Dual-Route Backward Compatibility
The system preserves 100% backward compatibility for legacy clients:
- **Canonical Route**: `POST /api/v1/engine/orchestrate` -> `POST /orchestrate`
- **Legacy Fallback Routes**: `POST /process` and `POST /respond`
- **Rollback Control**: Server controls `ORCHESTRATION_MODE=canonical` or `ORCHESTRATION_MODE=legacy`. Clients cannot force execution modes.

### 3.3 Authoritative Database Model
- **MongoDB**: Authoritative document store for Users, Sessions, Tasks, Schedules, Projects, Columns, Notifications, Assets, Activity Logs, and Durable Orchestration State Records.
- **Redis**: In-memory high-throughput cache for BullMQ background event queues and multi-tier rate limiters.
- **PostgreSQL Elimination**: Relational database dependencies have been eliminated in favor of a unified Mongoose schema with atomic MongoDB replica set transactions. See [ADR 0001](adr/0001-unified-mongodb-persistence.md).

---

## 4. Documentation Navigation Map

All documentation is centralized exclusively within this repository:

| Domain | Primary Index | Key Documents |
| :--- | :--- | :--- |
| **Architecture** | [architecture/overview.md](architecture/overview.md) | [service-boundaries.md](architecture/service-boundaries.md) • [repository-relationships.md](architecture/repository-relationships.md) • [ai-lifecycle.md](architecture/ai-lifecycle.md) • [deployment-topology.md](architecture/deployment-topology.md) • [database-ownership.md](architecture/database-ownership.md) • [AIBO_LLM_PROMPTS.md](architecture/AIBO_LLM_PROMPTS.md) |
| **Architecture Decision Records** | [adr/README.md](adr/README.md) | [ADR 0001: Unified MongoDB](adr/0001-unified-mongodb-persistence.md) • [ADR 0002: Orchestration Contract](adr/0002-canonical-orchestration-contract.md) • [ADR 0003: LLM Gateway](adr/0003-multi-provider-llm-gateway.md) • [ADR 0004: Real-Time Notifications](adr/0004-realtime-notification-architecture.md) |
| **Product & Investor Scope** | [docs/product/vision.md](docs/product/vision.md) | [AIBO_V1_INVESTOR_SCOPE_DOCUMENT.md](docs/product/AIBO_V1_INVESTOR_SCOPE_DOCUMENT.md) • [feature-maturity-matrix.md](docs/product/feature-maturity-matrix.md) • [scope.md](docs/product/scope.md) • [ROADMAP.md](ROADMAP.md) |
| **Operational Runbooks** | [operations/README.md](operations/README.md) | [V1.0_PRODUCTION_DEPLOYMENT_RUNBOOK.md](operations/V1.0_PRODUCTION_DEPLOYMENT_RUNBOOK.md) • [V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md](operations/V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md) • [V1.0_INCIDENT_RUNBOOK.md](operations/V1.0_INCIDENT_RUNBOOK.md) • [V1.0_OBSERVABILITY.md](operations/V1.0_OBSERVABILITY.md) • [V1.0_CANONICAL_ROLLOUT_RUNBOOK.md](operations/V1.0_CANONICAL_ROLLOUT_RUNBOOK.md) |
| **Contracts & Releases** | [releases/README.md](releases/README.md) | [V1.0_ORCHESTRATION_CONTRACT.md](releases/V1.0_ORCHESTRATION_CONTRACT.md) • [V1.0_DURABLE_ORCHESTRATION_STATE.md](releases/V1.0_DURABLE_ORCHESTRATION_STATE.md) • [V1.0_SECURITY_TRUST_BOUNDARY.md](releases/V1.0_SECURITY_TRUST_BOUNDARY.md) • [V1.0_LLM_GATEWAY_GOVERNANCE.md](releases/V1.0_LLM_GATEWAY_GOVERNANCE.md) • [V1.0_PHASE10_FINAL_REPORT.md](releases/V1.0_PHASE10_FINAL_REPORT.md) |
| **Testing & Verification** | [testing/README.md](testing/README.md) | [V1.0_CROSS_REPOSITORY_E2E.md](testing/V1.0_CROSS_REPOSITORY_E2E.md) • [AIBO_NOTIFICATION_PERFECTION_REPORT.md](testing/AIBO_NOTIFICATION_PERFECTION_REPORT.md) • [AIBO_DATABASE_PERFECTION_AUDIT.md](testing/AIBO_DATABASE_PERFECTION_AUDIT.md) • [V1.0_TEST_MATRIX.json](testing/V1.0_TEST_MATRIX.json) |
| **Developer Onboarding** | [onboarding/README.md](onboarding/README.md) | [docker-setup.md](onboarding/docker-setup.md) • [local-setup.md](onboarding/local-setup.md) • [backend-setup.md](onboarding/backend-setup.md) • [engine-setup.md](onboarding/engine-setup.md) • [frontend-setup.md](onboarding/frontend-setup.md) • [testing-guide.md](onboarding/testing-guide.md) |
| **Observability** | [observability/README.md](observability/README.md) | [monitoring-strategy.md](observability/monitoring-strategy.md) • [health-check-standards.md](observability/health-check-standards.md) • [logging-standards.md](observability/logging-standards.md) • [incident-response.md](observability/incident-response.md) |
| **Security Governance** | [SECURITY.md](SECURITY.md) | [security/security-governance.md](security/security-governance.md) • [security/secrets-management.md](security/secrets-management.md) • [security/auth-token-policy.md](security/auth-token-policy.md) • [security/logging-redaction.md](security/logging-redaction.md) |
| **Engineering Standards** | [standards/README.md](standards/README.md) | [engineering-principles.md](standards/engineering-principles.md) • [coding-standards.md](standards/coding-standards.md) • [code-review-standards.md](standards/code-review-standards.md) • [branching-strategy.md](standards/branching-strategy.md) • [release-process.md](standards/release-process.md) |

---

## 5. Quick Start (Docker Compose with Local Ollama)

### Start Complete Stack
```powershell
# 1. Copy environment template
cp .env.example .env

# 2. Build and start containers
docker compose config
docker compose up -d

# 3. Pull local Ollama inference model (qwen2.5:7b)
docker exec -it aibo-ollama ollama pull qwen2.5:7b

# 4. Verify running health status
docker compose ps
```

### Access Points
- **Web Application**: `http://localhost:8080`
- **Backend API Readiness**: `http://localhost:5000/api/v1/health/ready`
- **Cognitive Engine Readiness**: `http://localhost:5001/ready`
- **Ollama API**: `http://localhost:11434/api/tags`

---

## 6. Verification Commands Across Sub-Repositories

```powershell
# 1. Cognitive Engine (1,031 passed, 1 skipped in CI + Ruff + MyPy + pip-audit)
cd AIBO-ENGINE-V1.0
uv run pytest tests/ -v
uv run mypy src

# 2. Backend API Gateway (167 int + 598 unit/cov + 92 cross-repo E2E)
cd ../AIBO-BACKEND
npm run build
npm test
npm run test:integration
npm run test:e2e

# 3. Web Frontend (64 unit + 164 Vitest + type-check + build)
cd ../AIBO-FRONTEND
npm test
npm run type-check
npm run build
```

---

## 7. Governance & Contribution Rules

1. **Pull Request Policy**: All PRs must target a specific feature/fix branch, include automated test coverage, provide green verification evidence, and use [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md).
2. **Contract Freeze**: Any modification to `POST /orchestrate` or state-transition tables requires an approved Architecture Decision Record (ADR) in [adr/](adr/).
3. **Zero Secret Leakage**: Credentials and keys (`ENGINE_SECRET`, `JWT_SECRET`, API keys) must never be checked into version control. Environment files (`.env`) are strictly ignored across all subtrees.
4. **License**: This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
