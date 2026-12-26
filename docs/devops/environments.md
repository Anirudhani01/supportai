---
title: Environment Plan
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [PRD §9.4, §9.5, §16.2, Q-021, Q-067, Q-065, NFR-001, NFR-010, NFR-025, NFR-053, DEC-056, DEC-066, DEC-067, DEC-068, DEC-069, DEC-072, DEC-073, ADR-004, ADR-009, ADR-014, RSK-004, RSK-010, RSK-012, RSK-016, RSK-022, RSK-028, RSK-035]
---

# Environment Plan

PROPOSE mode. Nothing in this document has been created, installed or deployed. All external provider facts are UNVERIFIED (RSK-028, DEC-056, Q-065).

## 1. Environments
| Environment | Status | Purpose | Data | Paid services |
|---|---|---|---|---|
| **local** (Docker Compose) | MVP exit (Q-021, Q-067 = local only, DEC-073) | Development, manual demo, cross-tenant fixture, load run | Fictional only (NFR-025) | None |
| **ci** (GitHub Actions, ephemeral) | Planned (Phase 5/6) | Automated checks; see `ci-cd.md` | Generated fixtures | None (free tier, UNVERIFIED) |
| **demo/staging (hosted)** | Stretch, NOT approved | Would only exist after the user lifts Q-067 | Fictional only | None allowed as requirement |
| **production** | Out of scope | Not allowed. The data-layer residual (RSK-035, Q-071 (a)) is accepted only for the controlled fictional-data demo. Real data needs a new security review (DEC-073, DEC-076) | — | — |

## 2. Per-environment configuration matrix
| Setting | local | ci | hosted stretch (candidate) |
|---|---|---|---|
| `APP_ENV` | `development` | `test` | `production` (never `development`) |
| `WORKER_MODE` | `embedded` (default), `separate` optional | both (matrix) | `separate` mandatory (DEC-072) |
| `COOKIE_SECURE` | `true` (default). `false` only with `APP_ENV=development` (DEC-067, DEC-073(4)) | `true` (the `test` value does not permit `false`, ADR-004) | `true` |
| `LLM_PROVIDER` | `fake` default; `gemini` with key in local `.env` (fictional data only, DEC-056) | `fake`, no AI calls in CI | `gemini` only if the user approves Q-067 for the stretch |
| `EMBEDDER` | `local` (baked model, HF offline) | `fake` (default job); `local` in the cached real-model job | `local` (>= 1 GB RAM or ONNX) |
| Email | Mailpit (local only) | Mailpit container | Real SMTP provider (RSK-022); needs approval if payment details are required |
| `TRUSTED_PROXY_CIDRS` | fixed Compose subnet (DEC-066) | in-process peers in tests | host proxy range only; `0.0.0.0/0` rejected |
| Secrets | local `.env` (gitignored, never committed or printed) | throwaway values generated per run, masked | host secret store; never in repo |
| Swagger/OpenAPI | enabled | enabled | disabled (ADR-004, ADR-011) |
| Ports | bound to 127.0.0.1 | n/a | provider-managed HTTPS (NFR-001) |

## 3. Local environment (MVP)
Detailed in `local-setup.md`. Summary:
- Zero paid services: fake LLM by default, Mailpit, local embedding model baked into the image, PostgreSQL 16 + pgvector in a container.
- Services: `db`, `migrate` (one-shot), `api` (embedded worker), `web`, `mailpit`; optional `worker` (profile `separate-worker`) and `seed` (profile `seed`).
- Resource budget (ASM-024, to be measured in the Sprint 0 spike, not assumed): whole stack <= 3 GB RSS in embedded mode; documented minimum Docker VM memory 4 GB. Fallback: ONNX embedding backend (ADR-009).
- Runtime: Docker Engine / Compose v2 is the tested target; Podman and Colima best effort (F-14). The tested runtime and versions will be recorded in `local-setup.md` after the spike.

## 4. Stretch hosting notes (not planned for execution)
Per Q-067 the user chose local-only hosting. These notes exist only so a later decision is informed. No provider is recommended, and none may be used until the current terms are verified and recorded (Q-065) and the user approves the specific action.

Requirements for any host (from deployment-topology.md §3):
1. Same-site `/api` rewrite that proxies (not redirects) and preserves cookie `Path` and `Secure` (RSK-029).
2. Backend with >= 1 GB RAM including the embedding model, or a verified ONNX footprint <= 400 MB (RSK-010). Image size with CPU torch may be 1.5-3 GB (UNVERIFIED) and may exceed free registry or build limits.
3. Postgres with `vector`, `citext`, `pgcrypto`, and permission to create roles including a NOLOGIN BYPASSRLS role, FORCE RLS on owner-owned tables and SECURITY DEFINER ownership changes (RSK-036). Verify on a scratch instance before anything else.
4. Cold-start tolerance and a pre-demo warm-up (RSK-012). The always-polling worker and 30-second client polling can keep a serverless DB awake and burn compute quotas; a sleeping backend pauses jobs.
5. Transaction-mode poolers are compatible with `set_config(..., true)` but not with session `SET`, `LISTEN` or prepared-statement caches (CI lint proposed in `ci-cd.md`).
6. Real SMTP provider replacing Mailpit (RSK-022).
7. Gemini free tier: data-use terms reportedly allow product improvement; acceptable only with fictional data (RSK-016, Q-020).
8. Any "free" tier requiring a card on file is a cost escalation to the user (Q-067).

Candidates named by the Architect (all UNVERIFIED, access date pending): static hosts (Vercel Hobby, Netlify, Cloudflare Pages), container hosts (Render, Koyeb, Cloud Run), Postgres (Neon, Supabase), SMTP (Resend, Brevo, Mailjet). Free-tier limits to record in `deployment.md` once verified: sleep behavior, storage, connection limits, compute-hour caps, role restrictions.

## 5. Risks and ownership (DevOps proposals, to be recorded by the Coordinator)
- RSK-004 (free DB limits) and RSK-012 (sleep and quotas): mitigations are embedded worker, warm-up script, scratch-DB pre-check, re-verification before any deploy (see `deployment.md`).
- RSK-010 (embedding memory): measured in Sprint 0; ONNX fallback.
- RSK-035: embedded mode puts the worker DSN in the API process (DEC-072); acceptable locally for fictional data only.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (Phase 5, parallel with Phase 4 gate) | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only) | DevOps Engineer |
