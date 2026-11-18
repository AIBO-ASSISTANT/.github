# AIBO Assistant — Release Specifications, Contracts & Audits

This directory contains the immutable contract definitions, migration reports, security trust boundary audits, and milestone completion certificates for **AIBO Assistant V1.0**.

---

## 1. Canonical Orchestration & Interface Contracts

| Document | Format | Description & Authority |
| :--- | :---: | :--- |
| **[V1.0 Orchestration Contract](V1.0_ORCHESTRATION_CONTRACT.md)** | Markdown | Master architectural contract defining `POST /orchestrate` payload schemas, action structures, monotonic execution budgets, and confirmation flows. |
| **[V1.0 Orchestration Contract Schema](V1.0_ORCHESTRATION_CONTRACT.json)** | JSON Schema | Machine-readable JSON schema defining request/response models and action proposal payloads. |
| **[V1.0 Request Lifecycle](V1.0_REQUEST_LIFECYCLE.md)** | Markdown | End-to-end execution path from client click to LLM token stream and database transaction commit. |
| **[V1.0 Durable Orchestration State](V1.0_DURABLE_ORCHESTRATION_STATE.md)** | Markdown | Specification of durable state machine: HMAC-SHA256 confirmation tokens, pending action storage, atomic claims, and replay attack prevention. |
| **[V1.0 Security Trust Boundary](V1.0_SECURITY_TRUST_BOUNDARY.md)** | Markdown | Formal verification of the perimeter between untrusted clients, authenticated API gateway, and cognitive engine. |
| **[V1.0 Canonical Migration Guide](V1.0_CANONICAL_ORCHESTRATION_MIGRATION.md)** | Markdown | Strategy and procedure for migrating legacy `/process` and `/respond` consumers to canonical orchestration. |

---

## 2. LLM Gateway & Model Governance

| Document | Format | Description & Authority |
| :--- | :---: | :--- |
| **[V1.0 LLM Gateway Governance](V1.0_LLM_GATEWAY_GOVERNANCE.md)** | Markdown | Architecture of the multi-provider LLM gateway, fallback cascade (Gemini Flash -> OpenAI GPT-4o-mini -> Local Ollama Qwen2.5), circuit breaker, and timeout budgeting. |
| **[V1.0 LLM Baseline Specification](V1.0_LLM_BASELINE.md)** | Markdown | Baseline evaluation thresholds, prompt structures, and accuracy metrics. |
| **[V1.0 LLM Baseline Data](V1.0_LLM_BASELINE.json)** | JSON | Benchmark dataset and golden test cases for intent classification and entity extraction. |
| **[V1.0 Model Configuration Governance](V1.0_MODEL_CONFIGURATION_GOVERNANCE.md)** | Markdown | Environment variables, temperature ceilings, max token allocations, and safety filter settings. |
| **[V1.0 LLM Subsystem Verification](V1.0_LLM_SUBSYSTEM_FINAL_VERIFICATION.md)** | Markdown | Final verification audit of LLM fallback resiliency, token budgeting, and output parser safety. |

---

## 3. Milestone Completion & Audit Reports

| Report | Milestone | Summary of Findings |
| :--- | :---: | :--- |
| **[V1.0 Phase 10 Final Report](V1.0_PHASE10_FINAL_REPORT.md)** | Phase 10 | Final production readiness sign-off across all sub-repositories. |
| **[V1.0 Phase 8 Final Report](V1.0_PHASE8_FINAL_REPORT.md)** | Phase 8 | Observability, health check endpoints, and structured logging sign-off. |
| **[V1.0 Phase 7 Production Readiness](V1.0_PHASE7_PRODUCTION_READINESS.md)** | Phase 7 | Multi-container Docker Compose validation and volume isolation. |
| **[V1.0 Phase 6 Final Report](V1.0_PHASE6_FINAL_REPORT.md)** | Phase 6 | Dual-route backward compatibility and fallback execution tests. |
| **[V1.0 Phase 5 Final Report](V1.0_PHASE5_FINAL_REPORT.md)** | Phase 5 | Durable state record persistence and replay defense tests. |
| **[V1.0 Phase 4 Final Report](V1.0_PHASE4_FINAL_REPORT.md)** | Phase 4 | Canonical orchestration integration between Backend and Engine. |
| **[V1.0 Final Engine Closure Report](V1.0_FINAL_ENGINE_CLOSURE_REPORT.md)** | Engine V1.0 | 100% test pass rate (606 tests) and zero MyPy type errors in Engine. |
| **[V1.0 Final LLM Closure Audit](V1.0_FINAL_LLM_CLOSURE_AUDIT.md)** | LLM Gateway | Provider failover and deterministic fallback audit. |
| **[V1.0 Final Prompt Closure Audit](V1.0_FINAL_LLM_PROMPT_CLOSURE_AUDIT.md)** | Prompts | System prompt audit and injection boundary tests. |
| **[V1.0 Production Readiness Report](V1.0_PRODUCTION_READINESS_REPORT.md)** | Preflight | Pre-deployment environment verification and smoke test evidence. |
| **[V1.0 Release Manifest](V1.0_RELEASE_MANIFEST.json)** | Manifest | Machine-readable release inventory, git commit SHAs, and checksums. |
