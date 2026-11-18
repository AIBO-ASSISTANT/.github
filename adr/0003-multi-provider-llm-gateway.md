# ADR 0003: Multi-Provider LLM Gateway with Local Ollama Support

## Status

Accepted

## Context

Sole reliance on an external, third-party proprietary LLM provider creates single-point-of-failure vulnerabilities, quota exhaustion risks, and network latency volatility. Furthermore, users require the ability to run fully local, privacy-preserving offline inference without transmitting data to external third parties.

## Decision

We implemented a resilient, multi-tiered LLM Gateway inside `AIBO-ENGINE-V1.0`:
1. **Tiered Fallback Cascade**:
   - Primary: **Google Gemini 1.5/2.5 Flash** (high throughput, fast reasoning).
   - Secondary: **OpenAI GPT-4o-mini** (cloud failover upon quota exhaustion or transient error).
   - Tertiary / Local: **Ollama (`qwen2.5:7b` or `qwen2.5:3b`)** (local on-premise execution).
   - Quaternary: **Deterministic Mock / Rule Engine** (guarantees system availability even in complete network or GPU blackout).
2. **Circuit Breaker Pattern**: Automatic failure counting trips provider circuits after consecutive errors, temporarily diverting traffic to healthy fallbacks with exponential backoff and half-open probing.
3. **Budget Clamping**: Monotonic timeouts are strictly partitioned across provider calls to prevent downstream timeouts.
4. **Structured JSON Output Parsing**: Robust parsing with automated schema validation and repair for both cloud and local model outputs.

## Consequences

### Positive
- Zero single-point-of-failure in AI inference.
- Full privacy-preserving local offline operation using local Ollama.
- High resilience and uptime even under extreme provider outages.

### Negative / Tradeoffs
- Local inference requires host hardware resources (minimum 8 GB RAM, ideally 16 GB).
- Prompts must be optimized to work reliably across both large cloud models and compact 7B local models.
