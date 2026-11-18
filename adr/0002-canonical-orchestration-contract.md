# ADR 0002: Canonical Cognitive Engine Orchestration Contract

## Status

Accepted

## Context

Legacy interactions between the frontend, backend, and engine relied on disparate endpoints (`/process` and `/respond`) with inconsistent payload structures, unclear error contracts, and no mechanism for budgeting execution latency or enforcing action safety. This led to UI hangs, uncoordinated state changes, and vulnerabilities to double-execution or replay attacks.

## Decision

We designed and implemented a unified, canonical orchestration contract centered on `POST /orchestrate`:
1. **Monotonic Execution Budgeting**: Requests specify a deadline budget (e.g., 30s) propagated across the HTTP gateway to prevent hanging downstream calls.
2. **Three-Tier Action Authorization**: Actions proposed by the engine are categorized by risk level:
   - `AUTO_EXECUTE`: Read-only queries or harmless creation (executed immediately by Backend).
   - `ASK_PERMISSION`: Low-risk mutations requiring user clarification or consent.
   - `REQUIRE_CONFIRMATION`: High-risk or irreversible mutations (deletion, mass reschedule) requiring explicit user confirmation.
3. **HMAC-SHA256 Bound Confirmation Tokens**: When an action requires confirmation, a record-bound HMAC token is generated and persisted in MongoDB (`orchestration_state`). The client must submit this token back to execute the pending action.
4. **Atomic Claim & Replay Prevention**: The backend atomically transitions the state record from `AWAITING` to `EXECUTING` via an atomic MongoDB update (`findOneAndUpdate` with status check), ensuring the token cannot be reused or replayed.
5. **Dual-Route Compatibility**: Server-side configuration `ORCHESTRATION_MODE=canonical` controls traffic routing, while retaining legacy route support for backward compatibility.

## Consequences

### Positive
- Strict security boundaries: The cognitive engine cannot directly mutate application state; it can only propose actions.
- Total protection against race conditions and duplicate action execution.
- Predictable execution latency through distributed monotonic budgets.

### Negative / Tradeoffs
- Multi-step confirmation requires persistent state storage on the backend and client-side confirmation dialog handling.
