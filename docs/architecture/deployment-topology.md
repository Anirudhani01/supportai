---
title: Deployment Topology and Free-Tier Feasibility
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: DevOps (v0.1, APPROVE WITH CHANGES), Tech Lead (v0.1, REQUEST CHANGES)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.4, §9.5, §15.3, §16.2, Q-020, Q-021, NFR-001, NFR-010, NFR-025, NFR-053, NFR-060, NFR-061, RSK-003, RSK-004, RSK-010, RSK-011, RSK-012, RSK-016, RSK-022, RSK-028, RSK-029, RSK-036, RSK-037, RSK-038, ADR-001, ADR-005, ADR-009, ADR-012, ADR-013, ADR-014, ADR-016, ADR-019, DEC-068, DEC-069, DevOps review F-01..F-15, TL review F-18]
---

# Deployment Topology and Free-Tier Feasibility

## 1. Scope
The **MVP exit is the local demo** (Q-021). The user chose local-only hosting (Q-067, DEC-073). Only fictional test data may be used. The accepted data-layer residual (Q-071 (a), RSK-035) is not suitable for production or real customer data (security.md, restriction at the top). Free-tier hosting is a stretch goal. Anything requiring payment, or any change in data handling, is escalated to the user (Q-067). This document fixes the **architecture-level** rules; DevOps turns them into the Compose file, scripts and runbooks in Phase 5 (PROPOSE mode, user approval before creating files).

## 2. Local topology (MVP, Docker Compose)
### 2.1 Services
| Service | Image / build | Ports (host, bound to 127.0.0.1, configurable via env) | Notes |
|---|---|---|---|
| db | `pgvector/pgvector` for PostgreSQL 16, tag pinned by DevOps | 5432 (`DB_HOST_PORT`) | Volume `pgdata`. Healthcheck `pg_isready` |
| migrate | backend image, one-shot | — | Runs the idempotent bootstrap (superuser) then `alembic upgrade head` (owner). Exits 0 on success. The **only** place migrations run (DevOps F-03a) |
| api | backend image | internal 8000 | Uvicorn as `supportai_app`; `WORKER_MODE=embedded` by default (worker loop in-process on the `supportai_worker` DSN). Healthcheck `/api/v1/health/ready` |
| worker | backend image, `python -m app.workers` | — | **Optional** (profile `separate-worker`; CI target). Healthcheck is a command that reads its `worker_heartbeats` row (no HTTP port) |
| web | Vite dev server (dev) or static build behind a small proxy (demo; nginx or Caddy, DevOps choice) | 5173 (`WEB_HOST_PORT`) | Proxies `/api` to api:8000 same-origin (ADR-014) and sets `X-Forwarded-For` (ADR-016) |
| mailpit | Mailpit | 1025 SMTP, 8025 UI | Local only; never exposed (it shows reset links and codes, DevOps F-09d) |
| seed | backend image, one-shot, profile `seed` | — | Optional fictional seed (§2.4) |

- `LLM_PROVIDER=fake` is the default, so a fresh clone works without a Gemini key (DevOps F-13). With a key in local `.env`, `LLM_PROVIDER=gemini`.
- Named volumes: `pgdata`, optional `hf-cache`. Mailpit without persistence.
- `docker compose down -v` destroys the demo database. It is a destructive, **user-run** action, documented as such; no script runs it automatically (DevOps F-05d).

### 2.2 Start-up order, bootstrap and migrations (DevOps F-03)
```mermaid
flowchart TB
  START([docker compose up]) --> DB[db: PostgreSQL 16 + pgvector]
  DB -->|healthcheck pg_isready OK| MIG[migrate: one-shot]
  subgraph MIGSTEPS[migrate steps]
    direction TB
    B1[1 bootstrap as superuser, idempotent: create roles if missing, set role passwords from env, create extensions if missing, grant definer role to owner]
    B2[2 alembic upgrade head as supportai_owner: tables, RLS, policies, triggers, grants, definer functions]
    B1 --> B2
  end
  MIG --- MIGSTEPS
  MIG -->|exit 0, service_completed_successfully| API[api: Uvicorn as supportai_app, embedded worker on supportai_worker DSN]
  MIG -->|exit 0| WRK[worker: optional separate mode]
  API -->|readiness: DB reachable and Alembic at head| WEB[web: Vite or static proxy, /api same-origin]
  MP[mailpit: SMTP 1025, UI 8025] -.->|no dependency| API
  API -->|healthy| SEED[seed: optional one-shot, profile seed]
  SEED -->|enqueues index jobs| API
  WEB --> READY([Browser at http://localhost:5173])
```
- `depends_on` with `condition: service_healthy` (db, api) and `service_completed_successfully` (migrate).
- **Bootstrap is idempotent** (works on a fresh or existing `pgdata` volume): `DO` blocks that create each role only if missing, `ALTER ROLE … PASSWORD` from env, `CREATE EXTENSION IF NOT EXISTS`. It uses the superuser credentials (`POSTGRES_PASSWORD`) only inside `migrate`; the api and worker never receive them. The Postgres image's `docker-entrypoint-initdb.d` is not relied on, because it runs only on an empty volume.
- Role passwords for `supportai_owner`, `supportai_app`, `supportai_worker` come from env; the Compose file contains no secret values (DevOps F-10).
- **No RLS bypass (DEC-073(2)):** the bootstrap creates `supportai_app` and `supportai_worker` as NOSUPERUSER NOBYPASSRLS NOCREATEROLE NOCREATEDB NOREPLICATION and grants them no role membership. It runs again idempotently with `ALTER ROLE` to enforce those attributes on an existing volume. api and worker run the tenant-isolation.md §3.4a self-check at startup and stay not-ready if it fails.
- api and worker refuse readiness if the DB is not at the expected Alembic head (app/schema skew guard, DevOps F-05c).

### 2.3 Resources and worker mode (DevOps F-02, TL F-18)
- **Local default `WORKER_MODE=embedded`**: one copy of PyTorch and the model. `separate` remains available and is the CI target. Semantics are identical (ADR-019).
- **Budget (to be measured in the Sprint 0 spike, not assumed):** whole stack ≤ 3 GB RSS in embedded mode during indexing plus the DEC-046 load. Indicative: db ~0.3–0.5 GB, api with model ~0.6–1.2 GB plus PDF subprocess ≤ ~512 MB transient plus Argon2 pool 4 × 19 MiB, mailpit < 50 MB.
- Compose `mem_limit` per service is set by DevOps from the measurements (starting proposal: db 768 MB, api 2 GB, worker 1.5 GB, mailpit 128 MB, web 512 MB). Documented minimum Docker VM memory: **4 GB** (ASM-024, to confirm by measurement). If the budget is exceeded: ONNX backend (ADR-009).
- Images are multi-arch (amd64 + arm64), CPU-only torch, model baked in (ADR-009). DevOps records image size, idle/peak RSS and cold-start time in `docs/devops/local-setup.md`.

### 2.4 Seed (DevOps F-03d)
- **Path:** the seed is a Python entry point in the backend image that calls the **application service layer** as `supportai_app` (no owner or BYPASSRLS shortcut). It creates accounts and organizations through the same definer functions (`create_account`, `create_organization`, `register_customer`) and then acts **as the created owner/admin memberships**, so every tenant insert happens under a context source C2 (tenant-isolation.md §3.3) and FORCE RLS applies as in production.
- Passwords go through the real Argon2id path. For the large load profile, one fictional password hash is computed once through that path and reused across load-profile accounts (keeps the seed to minutes).
- Published articles: the seed creates and publishes them through the service, which enqueues `index_article` jobs; the worker (embedded or separate) indexes them with the real model. The seed waits until the jobs finish (or reports pending ones).
- **Targets:** `seed-demo` (2 fictional orgs for manual demos and the cross-tenant fixture) and `seed-load` (the DEC-046 5-org profile; optional and separate).
- **Idempotent:** keyed on fictional workspace names; re-running skips what exists. **Fictional data only** (NFR-025): generated names and `example.test`-style emails; no real data import path.
- Acceptance: "fresh clone → `compose up` → `seed-demo` → working demo" test (NFR-053), owned by DevOps/QA.

### 2.5 Local environment configuration
Key settings (DevOps proposes `.env.example` in Phase 5): `APP_ENV`, `SECRET_KEY`, `HMAC_KEY`, `DATABASE_URL_APP`, `DATABASE_URL_WORKER`, `DATABASE_URL_OWNER`, `POSTGRES_PASSWORD` (migrate only), `WORKER_MODE`, `LLM_PROVIDER`, `GEMINI_API_KEY` (optional), `EMBEDDER`, `COOKIE_SECURE`, `TRUSTED_PROXY_CIDRS`, `SMTP_HOST=mailpit`, `SMTP_PORT=1025`, `SMTP_FROM`, empty `SMTP_STARTTLS/USER/PASSWORD`, host-port overrides. Fail-fast rules: ADR-004.

## 3. Candidate stretch topology
```mermaid
flowchart LR
  B[Browser] -->|HTTPS| FE[Static host: SPA + proxy rewrite /api/* to backend]
  FE -->|HTTPS| BE[Container host: api + embedded worker + model]
  BE --> PG[(Managed Postgres with pgvector)]
  BE --> GEM[Gemini API]
  BE --> SMTP[Real SMTP provider<br/>replaces Mailpit]
```
Requirements on any host:
- same-site `/api` rewrite that **proxies** (not redirects) and preserves the cookie `Path` and `Secure` flags (RSK-029, DevOps F-12e);
- **≥ 1 GB RAM** for the backend with the embedding model (RSK-010);
- no reliance on local disk (no files stored; RSK-011 largely resolved);
- tolerate cold starts (RSK-012); embedded worker plus a pre-demo warm-up; the polling worker and client polling can keep a serverless DB awake and burn compute quotas (DevOps F-12a);
- Postgres with `vector`, `citext`, `pgcrypto`, and permission to create roles, **a BYPASSRLS NOLOGIN role** (RSK-036), FORCE RLS on owner-owned tables and SECURITY DEFINER ownership changes.

## 4. Free-tier feasibility assessment
**IMPORTANT: current provider terms could not be verified.** WebFetch/WebSearch failed in this session (model configuration error, 2026-12-26; RSK-028, DEC-056). Every value below is **Architect knowledge, UNVERIFIED, possibly outdated**. "Access date" is pending until re-verified (Q-065, before release). Do not plan a deployment on these figures.

| Risk | Concern | Architect assessment (unverified) | Official source to verify |
|---|---|---|---|
| RSK-010 embedding memory | Sentence Transformers + PyTorch CPU + MiniLM | Estimated 300–600 MB resident (model about 90 MB; torch dominates). **Does not fit 512 MB free instances** alongside the API. Options: (a) ONNX backend; (b) a host with ≥ 1 GB free RAM; (c) keep deployment local. Image size with CPU torch may be 1.5–3 GB, possibly beyond free registry/build limits (DevOps F-12d) | https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2 ; https://www.sbert.net |
| RSK-011 ephemeral storage | Uploaded files lost | **Resolved by design:** originals are never stored (Q-036); the model is baked into the image | — |
| RSK-012 sleep / quotas | Free web services spin down after inactivity; first request takes tens of seconds; monthly instance-hour caps | Demo unreliable without warm-up. Worker jobs pause while asleep. Mitigation: embedded worker; pre-demo warm-up script (DevOps) | https://render.com/docs/free ; https://www.koyeb.com/pricing ; https://cloud.google.com/run/pricing |
| RSK-004 free DB limits | Storage about 0.5 GB, auto-suspend, connection limits, role restrictions | Believed: Neon free about 0.5 GB with autosuspend; Supabase free about 500 MB, pausing after inactivity; both offer pgvector. Demo data fits. Transaction-mode poolers are compatible with `set_config(…, true)` but not with session `SET`, `LISTEN` or prepared-statement caches (CI lint, DevOps F-12b) | https://neon.tech/pricing ; https://supabase.com/pricing |
| RSK-036 role restrictions | Managed Postgres may refuse `CREATE ROLE … BYPASSRLS` | Fallback: definer functions set a transaction-local org context from the validated token (ADR-013) | provider docs |
| Frontend host | Vercel Hobby is believed to be for non-commercial/personal use only | Acceptable for a personal demo; terms to verify. Alternatives: Netlify, Cloudflare Pages | https://vercel.com/docs/limits ; https://vercel.com/legal/terms |
| RSK-016 Gemini data terms | Free tier: Google is believed to use submitted content to improve products | Acceptable **only** with fictional data (Q-020, DEC-056). Escalated (Q-067) | https://ai.google.dev/gemini-api/terms |
| RSK-003 Gemini quota | Free-tier RPM/RPD low, shared by all tenants | Chat limits (ADR-016) + `GEMINI_MAX_RPM` + breaker + fallback-to-ticket; fake provider for rehearsals | https://ai.google.dev/gemini-api/docs/rate-limits |
| RSK-022 email | Mailpit is local only | Deployment needs a real SMTP provider (believed free tiers: Resend, Brevo, Mailjet). Swap via `EmailSender` config. Escalate if payment details are required | https://resend.com/pricing ; https://www.brevo.com/pricing/ |
| Payment details | Several "free" tiers require a card on file | Cost escalation, user decision (Q-067) | provider pages above |

**Overall assessment:** a free-tier deployment is **feasible only conditionally**: a backend host with ≥ 1 GB RAM (or a verified ONNX footprint ≤ 400 MB), acceptance of cold starts, a real SMTP provider, and a Postgres that allows the role model (RSK-036). Gemini free-tier data terms acceptable for fictional data only. **Recommendation:** keep the MVP local, verify terms before release, then decide per provider (Q-067).

**Pre-deploy checklist (architecture items; DevOps owns the full list, DevOps F-12):** run the bootstrap and migrations on a scratch instance of the target Postgres and confirm roles, BYPASSRLS, FORCE RLS, extensions and definer ownership; run the data-layer isolation suite against it; set `TRUSTED_PROXY_CIDRS` to the host proxy only; run `WORKER_MODE=separate` with `DATABASE_URL_WORKER` present only in the worker container (DEC-072, TL R-06); run the `pg_proc.proacl` and `pg_auth_members` assertions (R-02, R-03) and the full §3.4a no-RLS-bypass checks (DEC-073(2)); confirm `APP_ENV` is not `development` and `COOKIE_SECURE` is not false (DEC-073(4)); confirm the fictional-data restriction has been lifted by the user, with the security.md list completed, before any real data; confirm the `/api` rewrite proxies and preserves cookies; re-verify provider terms (RSK-028); no deployment without explicit user approval.

## 5. Operability
- **Health endpoints (DevOps F-07), none return tenant data (US-066):**
  - `/api/v1/health/live`: process up; no DB call. Used for restarts.
  - `/api/v1/health/ready`: DB reachable and Alembic at head. Used for traffic and `depends_on`.
  - `/api/v1/health/worker`: monitoring only, never used for restarts. Heartbeat age per worker, queue depth, oldest queued age, running and failed job counts, stale locks, AI breaker state. In embedded mode it reports the in-process loop's heartbeat.
  - Separate worker container: command healthcheck reading its heartbeat row.
- **Logs:** JSON to stdout with the allow-list redaction filter (ADR-018). Latency: `duration_ms` and `route_group` per request (p95 from the load tool, cross-checked from logs). AI latency separately (NFR-033).
- **Monitoring procedure (DevOps F-08):** no UI in the MVP (Q-018). DevOps writes a runbook with saved SQL queries: IP with > 20 throttled/hour, email HMAC with > 10/hour, failed jobs, stuck/stale jobs, indexing failures. Breaker and RPM state are in-memory per process (ADR-008).
- **Secrets:** environment variables only; never in images, Compose files or the repo; fail-fast rules in ADR-004; secret scan in CI.

## 6. Backup, restore and migration rollback (DevOps F-05, DEC-069, approved by DEC-073)
- **What a backup must preserve:** roles and their attributes (including the NOLOGIN BYPASSRLS `supportai_definer`), table ownership, ENABLE/FORCE RLS flags, policies, column grants, triggers, function ownership and `search_path`. A dump restored with `--no-owner`/`--no-acl`, or without roles, silently weakens isolation (RSK-037).
- **Procedure (architecture rule; DevOps writes the scripts):**
  1. `pg_dumpall --roles-only` (role definitions; role passwords are re-set from env on restore, so the dump may use `--no-role-passwords`).
  2. `pg_dump -Fc` of the application database (keeps ownership, ACLs, RLS flags, policies, functions).
  3. Restore: run the bootstrap (roles), then `pg_restore` as superuser **without** `--no-owner` or `--no-acl`.
  4. **Post-restore check (mandatory):** role-attribute and grant assertions, the §3.4a no-RLS-bypass checks, plus the data-layer isolation suite (tenant-isolation.md §5.3) against the restored DB. Serving starts only after it passes.
- **Keys:** `SECRET_KEY` and `HMAC_KEY` are backed up **separately** from data dumps (for example a password manager), never in the repo or next to the dump. Losing `SECRET_KEY` logs everyone out (acceptable). Losing `HMAC_KEY` invalidates open invitation codes (short-lived) and breaks correlation of old `security_events` email HMACs; no user data is lost. Key rotation: JWT `kid` supports two active keys (security.md §4); `HMAC_KEY` rotation starts a new correlation period.
- **Migration rollback:** security-relevant migrations are forward-only; plain schema migrations keep tested downgrades. App and schema versions are coupled by the readiness head check. DevOps writes `rollback.md` with a forward-fix versus restore decision table.
- **Demo data:** fictional; backups are a convenience, not a recovery obligation. Reset is a documented, user-run `down -v` plus `seed-demo`.

## Assumptions (ASM-IDs)
ASM-019, ASM-020, ASM-024.

## Risks (RSK-IDs)
RSK-003, RSK-004, RSK-010, RSK-011, RSK-012, RSK-016, RSK-022, RSK-028, RSK-029, RSK-036, RSK-037, RSK-038.

## Open questions (Q-IDs)
Q-065 (verification, deferred by DEC-056). Answered by DEC-073: Q-067 (local-only), Q-072 (incl. DEC-069).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-02 (embedded default, budget, mem_limit, Sprint 0 measurement), F-03 (migrate one-shot, idempotent bootstrap, start-up diagram, RLS-compatible fictional seed, offline model), F-05 (backup/restore preserving roles and RLS, key backup, post-restore check, forward-only security migrations), F-07 (health split), F-08 (monitoring procedure), F-09 (Mailpit local-only), F-10 (env-only secrets), F-12 (stretch additions, pre-deploy checklist), F-13 (127.0.0.1, configurable ports, fake default, PostgreSQL 16); TL F-18 (multi-arch, spike); new roles (ADR-013) | Solution Architect |
| 0.3 | 2026-12-26 | Pre-deploy checklist: separate worker mode for non-local deployment, function-ACL and role-membership assertions (TL re-review R-02, R-03, R-06; DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073. Local-only hosting and fictional-data-only restriction; bootstrap enforces no-bypass role attributes and startup self-check (DEC-073(2)); pre-deploy and post-restore checks extended; `APP_ENV`/`COOKIE_SECURE` deployment check (DEC-073(4)) | Solution Architect |
