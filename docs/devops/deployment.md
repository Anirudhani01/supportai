---
title: Deployment Plan and Pre-Deploy Checklist
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [PRD §9.4, §9.5, NFR-001, NFR-010, NFR-024, NFR-025, Q-020, Q-021, Q-065, Q-067, DEC-056, DEC-066, DEC-067, DEC-068, DEC-069, DEC-072, DEC-073, DEC-075, DEC-076, DEC-166, DEC-167, deployment-topology.md §3, §4, RSK-003, RSK-004, RSK-010, RSK-012, RSK-016, RSK-022, RSK-028, RSK-029, RSK-035, RSK-036, RSK-037]
---

# Deployment Plan and Pre-Deploy Checklist

## 0. Status
**No deployment is planned or permitted.** The user chose local-only hosting (Q-067, DEC-073). This document is the gate a future stretch deployment must pass. Nothing here authorizes creating cloud resources; each remote action (account creation, resource creation, deploy, DNS, secret entry) needs the user's explicit approval for that specific action.

Hard restrictions that persist (DEC-073, DEC-076):
- Fictional test data only (NFR-025). The data-layer residual (RSK-035, Q-071 (a)) is accepted only for the controlled demo. It is **not** approval for production or real customer data.
- `change_own_password` relies on the application verifying the current password (DEC-076); the database cannot.
- Real data requires: completed security.md list, retention policy covering IPs (NFR-024), review against ASVS 5.0 / NIST rev. 4 (DEC-074), and a dedicated auth role decision (Q-071 (b)).

## 1. Provider terms record (to fill before any choice; all currently UNVERIFIED)
Verification could not be done (web tools unavailable, RSK-028, DEC-056). Before a provider is considered, DevOps records for each: official source URL, access date, and the following. Empty rows mean "do not deploy there".
| Item | Provider A | Notes |
|---|---|---|
| Plan name and price (must be 0, no card on file; card required = Q-067 escalation) | TBD | |
| Sleep/idle behavior and cold-start time (RSK-012) | TBD | |
| RAM / CPU for backend (needs >= 1 GB with model, RSK-010) | TBD | |
| Image/registry/build size limits (CPU torch image 1.5-3 GB, UNVERIFIED) | TBD | |
| Monthly compute-hour or request caps | TBD | |
| Postgres storage, connection limit, autosuspend, pooler mode (RSK-004) | TBD | |
| Role/extension permissions: `CREATE ROLE`, BYPASSRLS NOLOGIN role, `vector`/`citext`/`pgcrypto`, FORCE RLS, SECURITY DEFINER ownership (RSK-036) | TBD | |
| `/api` rewrite proxies (not redirects) and preserves cookie `Path`/`Secure` (RSK-029) | TBD | |
| Terms of use for the frontend host (for example non-commercial limits) | TBD | |
| SMTP free tier and whether a card is needed (RSK-022) | TBD | |
| Gemini free-tier data terms (RSK-016): acceptable for fictional data only | TBD | |

## 2. Pre-deploy checklist (every item must be checked and evidence recorded; any failure = no-go)
### 2.1 Approval and scope
- [ ] User approval recorded in `docs/governance/` for this specific deployment and provider (Q-067 reopened and answered).
- [ ] Provider terms record (section 1) complete with access dates; Q-065 verification done.
- [ ] Data is fictional only; the user has not lifted the restriction. If the user lifts it: security.md list completed, retention policy in place, RSK-035 re-reviewed. Otherwise stop.
- [ ] Release checklist (Phase 8) with QA and Tech Lead passed: required CI green on the release commit, `real-model` and `compose-smoke` green, defect status accepted.

### 2.2 Configuration rules (fail-fast; ADR-004, DEC-066, DEC-067, DEC-069, DEC-072, DEC-073(4))
- [ ] `APP_ENV=production`. It is **not** `development` and not unset. (`test` is for CI only.)
- [ ] `COOKIE_SECURE` is `true`, or unset (defaults true). `false` is never allowed outside `APP_ENV=development`, and the app refuses to start otherwise; confirm by reading effective config, not by trust.
- [ ] Served over HTTPS only (NFR-001); the `/api` rewrite proxies and keeps cookie `Path=/api/v1/auth` and `Secure` and `SameSite=Strict`.
- [ ] `APP_ENV=production` with `WORKER_MODE=embedded` is refused by the API at startup, and `WORKER_MODE=separate` with `DATABASE_URL_WORKER` in the API environment is refused too (DEC-166); still verify both by listing variable names per service.
- [ ] **`WORKER_MODE=separate`**. `DATABASE_URL_WORKER` is present **only** in the worker container and absent from the API container (DEC-072, R-06). Verified with the platform's environment listing for each service (names only; never print values).
- [ ] `SECRET_KEY` and `HMAC_KEY` generated fresh for this environment (>= 64 hex characters), different from local, not equal to any `.env.example` placeholder; stored only in the host secret store and in the user's separate key backup.
- [ ] DB role passwords (`supportai_owner`, `supportai_app`, `supportai_worker`) unique to this environment, env-only.
- [ ] `TRUSTED_PROXY_CIDRS` is the host proxy range only; not empty if behind a proxy (otherwise all clients share one IP), never `0.0.0.0/0`.
- [ ] `LLM_PROVIDER` set deliberately; `GEMINI_API_KEY` only in the host secret store; `GEMINI_MAX_RPM` set to a value below the verified provider limit (RSK-003).
- [ ] Frontend host sets, on the SPA document and token routes (`/invite/{token}`, `/reset-password/{token}`): `Content-Security-Policy` (default-src 'self', frame-ancestors 'none'), `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (and HSTS over HTTPS); its access log excludes paths of token routes and query strings (F-03, DEC-069). Verified with `curl -I` and a canary-token request. Static hosts that cannot set headers or filter logs fail this item.
- [ ] The `/api` rewrite/proxy does not strip or override API response headers: `Cache-Control: no-store` and `Pragma: no-cache` (DEC-167) are visible through the proxy, and no CDN caches `/api/*`.
- [ ] Swagger/OpenAPI disabled (default outside development).
- [ ] Mailpit not deployed; a real SMTP provider configured (`SMTP_HOST`, `SMTP_PORT`, `SMTP_STARTTLS`, `SMTP_USER`, `SMTP_PASSWORD` from secret store) and a reset-email test performed with a fictional address.
- [ ] No secrets in images, Compose/platform files, repository or logs (CI secret scan green on the release commit).

### 2.3 Database (run first on a **scratch instance of the target Postgres**, then on the real one)
- [ ] Bootstrap and `alembic upgrade head` succeed on the scratch instance with the roles `supportai_owner`, `supportai_definer` (NOLOGIN BYPASSRLS), `supportai_app`, `supportai_worker`, and extensions `vector`, `citext`, `pgcrypto` (RSK-036). If the provider refuses any step, use the documented fallback or stop; record the result.
- [ ] `scripts/ci/assert_isolation.sql` (ci-cd.md section 6) returns zero rows: attribute flags, no membership in privileged roles (`pg_auth_members`), no ownership, no CREATE/TRUNCATE/TRIGGER/REFERENCES, FORCE RLS on all tenant tables, no `true` policies, `pg_proc.proacl` (no PUBLIC EXECUTE on SECURITY DEFINER functions, `issue_*` worker-only), reviewed definer set.
- [ ] Data-layer cross-tenant suite (`-m data_layer`) passes against the target DB (as `supportai_app` and `supportai_worker`), including `SET ROLE` denial and no-bypass checks.
- [ ] Pooler mode checked: transaction-mode pooling is acceptable only because the app uses `set_config(..., true)`; the CI lint for session-level state is green (F-12b).
- [ ] Connection budget: API pool + worker pool + migrate fits the provider's connection limit; autosuspend interaction with the polling worker understood (RSK-004).
- [ ] Backup taken and restore drill performed on the scratch instance (`rollback.md`).

### 2.4 Runtime
- [ ] Backend host >= 1 GB RAM with the model (or verified ONNX footprint <= 400 MB), image fits the registry/build limits (RSK-010).
- [ ] Health checks wired: restarts use `/api/v1/health/live`; traffic and ordering use `/api/v1/health/ready` (DB + Alembic head + role self-check); `/api/v1/health/worker` for monitoring only (never restarts).
- [ ] Worker container command healthcheck configured (heartbeat row).
- [ ] Migrations run only in the one-shot `migrate` step, never on api/worker start. App and schema versions deploy together; readiness refuses on head mismatch.
- [ ] Warm-up script/procedure prepared for cold starts (RSK-012): hit `/health/ready`, then one chat flow with the fake or real provider, before any demo.
- [ ] Monitoring queries from `runbook.md` saved and tested against the deployed DB.
- [ ] Rollback plan reviewed (`rollback.md`); previous image tag retained.

### 2.5 Go / no-go
Only the user can approve. The checklist, evidence and any deviations go to `docs/reviews/` with QA and Tech Lead sign-off. If anything marked UNVERIFIED still gates a decision, that is a no-go.

## 3. Deployment procedure (outline; becomes concrete only for an approved provider)
1. Create secrets in the host secret store (user action or explicitly approved action).
2. Provision Postgres; run bootstrap as superuser and Alembic as owner (one-shot job); run section 2.3 assertions.
3. Deploy worker (`WORKER_MODE=separate`, own container, same image) and API (no worker DSN).
4. Deploy frontend with the same-site `/api` proxy rewrite; verify cookie flags in the browser.
5. Seed fictional data (`seed-demo` through the service layer), wait for indexing jobs.
6. Smoke test: login, article search, chat with the fake provider, reset email via the real SMTP provider, cross-tenant spot check.
7. Record the deployment (image tag, commit, schema head, date) in the runbook log.

## 4. Risk mitigations (proposed risk-log updates through the Coordinator)
| Risk | Mitigation | Status |
|---|---|---|
| RSK-004 free DB limits | Scratch-DB pre-check; fictional data fits; connection budget; poll backoff (1-30 s); re-verify terms | Proposed |
| RSK-012 sleep/quotas | Embedded worker is NOT allowed for non-local (DEC-072), so use a separate worker plus warm-up script; accept paused jobs while asleep | Proposed |
| RSK-010 memory | Sprint 0 measurement; ONNX fallback; >= 1 GB host | Proposed |
| RSK-029 cookie/rewrite | Pre-deploy item 2.2 and browser test | Proposed |
| RSK-036 role limits | Scratch-instance check; fallback per ADR-013 | Proposed |
| RSK-037 backup weakening isolation | Restore procedure + mandatory post-restore check | Proposed |
Note the tension recorded in F-12a/RSK-012: a separate worker is mandatory for non-local deployment (DEC-072), but a sleeping host pauses it. This may rule out some free providers. That is an input to the user's decision, not a reason to relax DEC-072.

## 5. Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (no deployment permitted; checklist and provider terms record) | DevOps Engineer |
| 0.2 | 2026-12-26 | Architect review F-03 (headers, token-free logs on any frontend host), F-11/DEC-166 (startup refusals), DEC-167 (no-store through the proxy) added to the pre-deploy checklist | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only) | DevOps Engineer |
