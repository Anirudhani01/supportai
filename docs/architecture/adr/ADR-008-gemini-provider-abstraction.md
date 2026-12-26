---
title: "ADR-008: Gemini through a provider abstraction, with failure handling"
owner: Solution Architect
status: Accepted (Architect decision DEC-042, confirmed as Phase 3 baseline by the user, DEC-073). Data-minimisation and safety parts DEC-055 approved by DEC-073
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §10, §14.2, §14.4, §14.5, AI-03, AI-07, NFR-022, NFR-034, NFR-036, NFR-044, BR-072, Q-014, Q-032, RSK-003, RSK-016, DEC-042, DEC-055]
---

# ADR-008: Gemini through a provider abstraction, with failure handling

## Context
There is one platform-wide Gemini key (Q-014), shared by all tenants (RSK-003). On provider failure the customer is offered a ticket, never given one automatically (Q-032, BR-072). PRD §10: keep Gemini code behind an interface. PRD §9.3: official Google Gen AI SDK (`google-genai`).

## Decision
- Interface `LLMProvider.generate(request: GroundedPrompt) -> ProviderResult` with typed outcomes: `Ok(answer)`, `Timeout`, `RateLimited`, `QuotaExhausted`, `ProviderError`, `InvalidResponse`. Implementations: `GeminiProvider` (google-genai) and a `FakeProvider` for tests and offline demos (deterministic, scripted).
- Settings: `GEMINI_MODEL`, temperature 0.2, max output 512 tokens, JSON response schema (ADR-015). The key is read from the environment only, never logged or returned.
- **Resilience:**
  - total budget 15 s per customer message (NFR-036);
  - one retry with jitter only on timeout/5xx and only if budget remains;
  - **no retry on 429/quota**;
  - circuit breaker: 5 consecutive failures open it for 60 s, during which calls fail fast;
  - global concurrency/rate ceiling `GEMINI_MAX_RPM` set to the key's quota.
- **Fallback (BR-072):** the customer message is already committed before the call. On any non-Ok outcome, store an assistant `system_fallback` message with friendly text (no technical detail, NFR-044) and set `offer_ticket=true` in the response. No ticket is created. Ticket creation does not depend on the provider (NFR-034).
- `ai_usage_logs` row per call: provider, model, latency, token usage if available, error_code. No prompt text, no key.
- **No DB connection is held during the provider call** (ADR-005 pattern B, TL F-06).
- **Where breaker and RPM state live (DevOps F-08):** in memory, per process. Only the API process calls Gemini (the worker never does), and the MVP runs one API process (ASM-020), so the state is effectively global. A restart resets the breaker and the RPM window, which is acceptable. Breaker transitions are logged as structured events (`ai_breaker_open`, `ai_breaker_closed`) and the current state is reported in `/api/v1/health/worker`'s detail section (no tenant data). Moving the state to PostgreSQL is needed only if more API processes are added (ASM-020 revisit).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| SDK called directly in services | Less code | Untestable failures; vendor lock-in | PRD §10 |
| Auto-create ticket on failure | Fewer clicks | Contradicts Q-032 | User decision |
| Retry on 429 | Might succeed | Burns shared quota | RSK-003 |

## Consequences
The `FakeProvider` lets the whole demo and CI run without a key or quota (NFR-060).

## Verification
Tests with the fake provider simulating timeout, 5xx, 429, invalid JSON and an open breaker. Assert: the message is persisted, the fallback is shown, no ticket is created, and the usage log row carries no secret. External facts (SDK name/status, quota behaviour) are **UNVERIFIED** (RSK-028): https://ai.google.dev/gemini-api/docs, access date pending (Q-065).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | TL F-06 (no connection across the call); DevOps F-08 (breaker/RPM state location and visibility) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073); DEC-055 approved. Gemini use stays limited to fictional data (DEC-056, RSK-016) | Solution Architect |
