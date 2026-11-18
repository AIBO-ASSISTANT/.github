# Architecture Decision Records (ADR)

This directory contains the authoritative records of significant architectural decisions made in the **AIBO Assistant** multi-repository ecosystem.

---

## 1. Catalog of Accepted ADRs

| ADR | Title | Status | Date | Primary Scope |
| :--- | :--- | :---: | :---: | :--- |
| **[ADR 0001](0001-unified-mongodb-persistence.md)** | Unified MongoDB Persistence & Elimination of Postgres | Accepted | 2026-05 | Database consolidation, Mongoose ODM, MongoDB replica set transactions. |
| **[ADR 0002](0002-canonical-orchestration-contract.md)** | Canonical Cognitive Engine Orchestration Contract | Accepted | 2026-07 | `POST /orchestrate`, monotonic budgets, HMAC confirmation tokens, durable state. |
| **[ADR 0003](0003-multi-provider-llm-gateway.md)** | Multi-Provider LLM Gateway with Local Ollama Support | Accepted | 2026-08 | Tiered fallback (Gemini -> OpenAI -> Ollama), circuit breaker, offline privacy. |
| **[ADR 0004](0004-realtime-notification-architecture.md)** | Dual-Channel Real-Time Notification Architecture | Accepted | 2026-09 | Authoritative MongoDB store, BullMQ scheduler, Socket.io push, quiet hours. |

---

## 2. When to Create an ADR

Create an ADR for changes that impact:
- Cross-repository service boundaries
- Database schema ownership and transactions
- Authentication, session, and authorization strategy
- External AI and LLM inference providers
- Inter-service network protocols and contracts
- Major deployment topology and infrastructure choices

---

## 3. How to Submit a New ADR

1. Copy the standard template from [`0000-template.md`](0000-template.md).
2. Assign the next sequential number (e.g., `0005-your-decision-title.md`).
3. Set the status to `Proposed`.
4. Open a pull request against the `.github` repository targeting `main`.
5. Once reviewed and approved by repository maintainers, update status to `Accepted` and merge.
