---
title: Operations Runbook
owner: DevOps Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: —
approved_by: —
source_refs: [NFR-010, NFR-025, NFR-033, NFR-053, NFR-105, BR-155, DEC-029, DEC-046, DEC-066, DEC-068, DEC-069, DEC-072, DEC-073, ADR-008, ADR-012, ADR-016, ADR-018, ADR-019, deployment-topology.md §5, data-model.md (security_events, rate_limit_counters, jobs, worker_heartbeats), DevOps review F-07, F-08, F-09, F-11]
---

# Operations Runbook

PROPOSE mode. Commands are for the user (or an approved operator) to run locally. Service names refer to the proposed Compose file in `local-setup.md`. Query column names come from data-model.md; table or enum names that the Backend Developer may change must be re-checked in Phase 6. Never print `.env` or secret values while troubleshooting. All data is fictional (NFR-025).

## 1. Routine operations
| Task | Command |
|---|---|
| Start | `docker compose up -d --build` |
| Stop (keep data) | `docker compose down` |
| Status | `docker compose ps` |
| Logs (JSON, redacted) | `docker compose logs -f --tail=200 api` (also `worker`, `migrate`, `db`) |
| Seed demo | `docker compose --profile seed run --rm seed` |
| Separate-worker mode | override file + `--profile separate-worker` (local-setup.md section 4) |
| Reset (**USER-RUN, DESTRUCTIVE**) | `docker compose down -v`, then start and seed |
| Warm-up before a demo | wait for `ready`, open the demo URL, do one login and one chat with the fake provider |

## 2. Health checks (no tenant data in any response, US-066)
| Endpoint | Meaning | Use |
|---|---|---|
| `/api/v1/health/live` | Process up; no DB call | Restarts |
| `/api/v1/health/ready` | DB reachable, Alembic at head, role self-check passed | Traffic, `depends_on` |
| `/api/v1/health/worker` | Heartbeat age, queue depth, oldest queued age, running/failed counts, stale locks, AI breaker state | Monitoring only; **never** a restart trigger. In embedded mode it reports the in-process loop |

Access through the web proxy: `curl -s http://localhost:5173/api/v1/health/ready`.

## 3. Troubleshooting
| Symptom | Likely cause | Action |
|---|---|---|
| `migrate` exits non-zero | Bootstrap or migration failure; wrong passwords in `.env` (existing volume has old role passwords) | `docker compose logs migrate`. Bootstrap re-sets role passwords from env; check for missing `.env` vars. If a security migration failed halfway, see `rollback.md` |
| `api` not ready, "Alembic head mismatch" | App and schema out of sync | Rebuild and rerun `migrate`; do not edit `alembic_version` |
| `api` not ready, "role self-check failed" | A runtime role has an extra attribute, membership or privilege (DEC-073(2)) | Re-run the bootstrap (idempotent); run `assert_isolation.sql`; treat persistent failure as a defect |
| `api` exits at startup with config error | Fail-fast rule (ADR-004): placeholder or short keys, `COOKIE_SECURE=false` with `APP_ENV` other than `development`, `0.0.0.0/0` in `TRUSTED_PROXY_CIDRS` | Fix `.env`; do not weaken the rule |
| `api` refuses to start: worker-mode error | DEC-166: `WORKER_MODE=separate` with `DATABASE_URL_WORKER` in the API environment, or `APP_ENV=production` with embedded mode | Remove the worker DSN from `api` (override file) or fix the mode; never bypass the rule |
| Login works, then logged out after ~15 minutes | Refresh cookie `Secure` on plain HTTP in an unsupported browser (DEC-067) | Use Chromium or Firefox; troubleshooting only: `COOKIE_SECURE=false` with `APP_ENV=development` |
| Everyone throttled at once | All browser traffic shares one IP locally (gateway address, DEC-066) | Expected locally; wait out the window or restart with a fresh counter; per-IP behavior is tested in-process |
| Articles stay "indexing" | Worker not running, model missing, or job failed | Section 5 queries; `/health/worker`; in separate mode check `docker compose ps worker` |
| Out of memory kills (exit 137) | Docker VM too small (ASM-024) | Raise Docker VM memory (>= 4 GB), use embedded mode, or consider the ONNX backend (ADR-009) |
| Port already in use | Local Postgres on 5432 or another app | Change `DB_HOST_PORT`/`WEB_HOST_PORT`/`MAILPIT_UI_PORT` in `.env` |
| Chat falls back to ticket | AI breaker open or Gemini quota/outage (RSK-003) | `/health/worker` breaker state; switch `LLM_PROVIDER=fake` for rehearsals |
| No reset email | Mailpit not up, or job failed | `http://localhost:8025`; failed-jobs query below. Remember Mailpit shows reset links: keep it on 127.0.0.1 |
| Model errors with `HF_HUB_OFFLINE` | Model not baked into the image | Rebuild image (network needed at build time only) |

## 4. Saved monitoring queries (NFR-105, BR-155; no UI in the MVP, Q-018)
Run with:
`docker compose exec -T db psql -U postgres -d supportai -c "<query>"`
These are read-only. Use the superuser only locally; a hosted environment would use a dedicated read-only role (to be decided before any deployment).

```sql
-- 4.1 IPs with more than 20 throttled events in the last hour (flag threshold, DEC-029/ADR-016)
SELECT ip, count(*) AS throttled
  FROM security_events
 WHERE event_type = 'rate_limited' AND occurred_at > now() - interval '1 hour'
 GROUP BY ip HAVING count(*) > 20 ORDER BY throttled DESC;

-- 4.2 Email HMACs with more than 10 failure events in the last hour (emails are HMAC only)
SELECT encode(email_hmac, 'hex') AS email_hmac, count(*) AS events
  FROM security_events
 WHERE email_hmac IS NOT NULL AND occurred_at > now() - interval '1 hour'
   AND event_type IN ('login_failed','login_locked','reset_requested','code_failed','registration_existing_email','join_failed')
 GROUP BY email_hmac HAVING count(*) > 10 ORDER BY events DESC;

-- 4.3 Event mix, last 24 h
SELECT event_type, count(*) FROM security_events
 WHERE occurred_at > now() - interval '24 hours' GROUP BY 1 ORDER BY 2 DESC;

-- 4.4 Currently blocked keys (rate limits / anti-lockout)
SELECT key, failure_streak, blocked_until FROM rate_limit_counters
 WHERE blocked_until > now() ORDER BY blocked_until DESC LIMIT 50;
```
Note: the exact enum labels in `security_events.event_type` (listed with "…" in data-model.md) must be confirmed in Phase 6; adjust 4.2.

## 5. Job queue queries (ADR-019)
```sql
-- 5.1 Queue summary
SELECT status, count(*), min(created_at) AS oldest FROM jobs GROUP BY status ORDER BY status;

-- 5.2 Failed jobs (kept for review; poison jobs after 3 attempts have no alert, F-11d)
SELECT id, type, organization_id, attempts, left(last_error, 200) AS last_error, created_at
  FROM jobs WHERE status = 'failed' ORDER BY created_at DESC LIMIT 50;

-- 5.3 Queued but overdue (older than 5 minutes past run_after)
SELECT id, type, run_after, attempts FROM jobs
 WHERE status = 'queued' AND run_after < now() - interval '5 minutes' ORDER BY run_after LIMIT 50;

-- 5.4 Running jobs with a stale heartbeat (> 5 minutes; recovered by recover_stale_locks)
SELECT id, type, locked_by, locked_at, heartbeat_at FROM jobs
 WHERE status = 'running' AND coalesce(heartbeat_at, locked_at) < now() - interval '5 minutes';

-- 5.5 Worker heartbeats
SELECT worker_id, mode, version, started_at, last_seen_at, now() - last_seen_at AS age
  FROM worker_heartbeats ORDER BY last_seen_at DESC;

-- 5.6 Indexing failures (articles) - column names from data-model.md, confirm in Phase 6
SELECT id, organization_id, index_state, index_error FROM articles
 WHERE index_state <> 'indexed' ORDER BY updated_at DESC LIMIT 50;   -- ASSUMPTION: names
```
Retrying a failed job is a data change: do it only through an application-supported path once one exists; do not hand-edit job rows (payloads and recipients are validated by the app, DEC-075).

## 6. Latency and AI metrics
- Request latency: structured log fields `duration_ms` and `route_group`; p95 comes from the load tool (DEC-046) and is cross-checked from logs. AI latency is separate (NFR-033).
- Example (jq on JSON logs): `docker compose logs --no-log-prefix api | jq -r 'select(.route_group!=null) | [.route_group,.duration_ms] | @tsv'` (field names to be confirmed in Phase 6).
- Breaker and `GEMINI_MAX_RPM` state are in memory per API process (ADR-008); visible only in `/health/worker`.
- Load-run rules (F-15): `LLM_PROVIDER=fake`, no concurrent indexing, record host specs with results.

## 7. Log hygiene (DEC-069, ADR-018)
- Logs are JSON to stdout with an allow-list redaction filter; no passwords, tokens, codes, cookies, API keys or message bodies; access logs use route templates and never carry tokens in query strings.
- Client IPs (`security_events`, `auth_sessions`, access logs) are personal data in many regimes; acceptable only because the data is fictional. A retention policy is required before real data (NFR-024).
- When sharing logs for support, scan them first for tokens; never paste `.env`.

- The `web` (nginx) access log records only a route template (`/invite/{token}`, `/reset-password/{token}`, `/api/*`, `/spa`), never paths with tokens, query strings or emails; its error log is limited to critical entries (local-setup.md section 4a). If a token is ever found in a web log, treat it as exposed: revoke the invitation or reset token and fix the config.

## 8. Secrets
- Env only. Never in images, Compose files or git. `.env` is gitignored (verify before the first commit).
- Generate: `openssl rand -hex 32` (documented command; run by the user).
- Back up `SECRET_KEY` and `HMAC_KEY` separately from data dumps (`rollback.md`).
- JWT key rotation uses `kid` with two active keys; steps to be written with the Backend Developer. `HMAC_KEY` rotation starts a new correlation period.
- If a key or the Gemini key is exposed: rotate it, restart, treat existing sessions as invalid. The exposed key must be revoked at the provider.

## 9. Incident basics (local demo)
1. Stop the exposure: `docker compose stop web` if a cross-tenant leak is suspected.
2. Preserve evidence: `docker compose logs`, relevant `security_events` rows, DB dump to a non-repo path.
3. Run `make verify-isolation` (role assertions and data-layer suite) to see whether the DB guards are intact.
4. Record a defect (DEF-###) and notify the Coordinator; isolation failures are blockers.
5. Fix forward or restore (`rollback.md`).

## 10. Housekeeping facts
- Done jobs are pruned after 7 days; failed jobs are kept; rate-limit counters pruned after 48 h; `security_events` are not deleted in the MVP (Q-008). The worker's scheduler enqueues `prune_*`, `recover_stale_locks` and `expire_stale_indexing` idempotently via `dedupe_key`.
- The worker polls with backoff from 1 s to `WORKER_POLL_MAX_S` (default 30 s).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (PROPOSE) | DevOps Engineer |
| 0.2 | 2026-12-26 | Web log hygiene note (F-03) and DEC-166 troubleshooting row | DevOps Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for Phase 5 gate; checked against DEC-170 (tool list approved, each install still asked at execution; primary branch `main`; first commit only when Phase 6 starts with user OK) and DEC-171 (Edge out of scope; supported browsers Chromium/Firefox, Safari manual only) | DevOps Engineer |
