# AIBO Assistant — Operational Runbooks & Procedures

This directory contains the authoritative operational runbooks, incident response protocols, deployment strategies, and observability standards governing the **AIBO Assistant** multi-repository production ecosystem.

---

## 1. Authoritative Runbooks Index

| Runbook | Scope & Objective | Severity / Trigger | Target Services |
| :--- | :--- | :--- | :--- |
| **[V1.0 Production Deployment Runbook](V1.0_PRODUCTION_DEPLOYMENT_RUNBOOK.md)** | Step-by-step release rollout sequence, container image verification, dependency boot order, preflight checks, and smoke tests. | Scheduled release windows, RC promotion | All Services (`aibo-frontend`, `aibo-backend`, `aibo-engine`, MongoDB, Redis, Ollama) |
| **[V1.0 Production Rollback Runbook](V1.0_PRODUCTION_ROLLBACK_RUNBOOK.md)** | Emergency rollback procedure, image reversion, schema backward compatibility, cache eviction, and state preservation. | Elevated 5xx error spikes, unrecoverable provider failure | All Services |
| **[V1.0 Canonical Rollout Runbook](V1.0_CANONICAL_ROLLOUT_RUNBOOK.md)** | Controlled traffic migration from legacy routes (`/process`, `/respond`) to canonical orchestration (`POST /orchestrate`). | Orchestration migration, traffic shifting | `aibo-backend`, `aibo-engine` |
| **[V1.0 Incident Runbook](V1.0_INCIDENT_RUNBOOK.md)** | Incident classification (Sev 1 - Sev 3), triage trees, provider circuit breaking, HMAC token validation failures, and database degradation. | Outages, latency alerts, security anomalies | All Services |
| **[V1.0 Production Readiness Review](V1.0_PRODUCTION_READINESS.md)** | Formal release gate sign-off criteria covering automated tests, security boundaries, observability probes, and container sanity. | Release gate approvals | Entire Ecosystem |
| **[V1.0 Observability Contract](V1.0_OBSERVABILITY.md)** | Standardized in-process metrics, log sanitization rules, correlation ID propagation (`x-request-id`, `x-correlation-id`), and liveness/readiness probes. | Continuous Monitoring & Diagnostics | Backend, Engine |

---

## 2. Emergency Incident Classification Matrix

```
                      ┌───────────────────────────────────────────────┐
                      │             INCIDENT DETECTED                 │
                      └───────────────────────┬───────────────────────┘
                                              │
                     ┌────────────────────────┼────────────────────────┐
                     ▼                        ▼                        ▼
           ┌───────────────────┐    ┌───────────────────┐    ┌───────────────────┐
           │   SEVERITY 1      │    │   SEVERITY 2      │    │   SEVERITY 3      │
           │ Critical Outage   │    │ Degraded Service  │    │ Minor Anomaly     │
           ├───────────────────┤    ├───────────────────┤    ├───────────────────┤
           │ • Total API Down  │    │ • LLM Failover    │    │ • Non-critical UI │
           │ • Data Corruption │    │ • High Latency    │    │   glitch          │
           │ • Auth Bypassed   │    │ • Socket Drops    │    │ • Rate limit lag  │
           │ • Monotonic Dead- │    │ • Retry Storms    │    │ • Transient log   │
           │   line Cascade    │    │                   │    │   warning         │
           ├───────────────────┤    ├───────────────────┤    ├───────────────────┤
           │ SLA: < 15 mins    │    │ SLA: < 1 hour     │    │ SLA: < 24 hours   │
           │ Action: Execute   │    │ Action: Circuit   │    │ Action: Standard  │
           │ Rollback Runbook  │    │ Breaker / Ollama  │    │ Bugfix Patch      │
           └───────────────────┘    └───────────────────┘    └───────────────────┘
```

---

## 3. Quick Incident Mitigation Commands

### Check Live System Health
```powershell
# Probe Backend Readiness
curl -s http://localhost:5000/api/v1/health/ready | jq .

# Probe Engine Readiness
curl -s http://localhost:5001/ready | jq .

# Inspect Container Health & Resource Usage
docker compose ps
docker stats --no-stream
```

### Force Orchestration Rollback (Server-Side)
If canonical orchestration experiences anomalies, switch backend mode to legacy fallback without deploying new code:
```bash
# In Backend environment or docker-compose.yml:
ORCHESTRATION_MODE=legacy
# Restart backend container:
docker compose restart aibo-backend
```

### Provider Circuit Breaker Fallback
If cloud LLM providers (Gemini / OpenAI) fail or experience quota exhaustion:
```bash
# The Engine automatically activates its circuit breaker and fails over to local Ollama (qwen2.5:7b)
# Verify Ollama availability:
curl -s http://localhost:11434/api/tags | jq .
```

---

## 4. Runbook Authoring Standards

All new runbooks added to this directory must adhere to the standard runbook template:
1. Target Service & Architecture Ownership
2. Preconditions & Access Requirements
3. Health Probes & Verification Commands
4. Step-by-Step Procedure (with idempotency guarantees)
5. Rollback Procedure
6. Escalation Matrix & Contact Roles
