---
title: "ADR-005: Persistence — SQLAlchemy 2.x (sync), psycopg 3, Alembic, transaction and connection model"
owner: Solution Architect
status: Accepted (Architect decisions DEC-039, DEC-064, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §9.5, §12.2, §21, NFR-012, NFR-030, NFR-036, NFR-050, NFR-070, NFR-091, NFR-105, BR-072, DEC-009, DEC-039, DEC-064, ADR-004, ADR-008, ADR-013, RSK-034, TL review F-06, F-19, DevOps review F-03, F-05]
---

# ADR-005: Persistence — SQLAlchemy 2.x (sync), psycopg 3, Alembic

## Context
PRD §9.3: SQLAlchemy 2.x and Alembic. PRD §9.5 uses the `postgresql+psycopg` URL (psycopg 3). ADR-013 needs a per-transaction tenant context and DB guards that live in migrations. The Tech Lead review (F-06) found the v0.1 rule "one session and one transaction per request" contradicts chat (commit the customer message before the AI call), the 15 s provider call, and security counters that must survive a rollback (RSK-034).

## Decision
**ORM and migrations**
- SQLAlchemy 2.x ORM with typed `Mapped[]` models in **synchronous** sessions.
- Alembic holds all DDL, including enums, composite FKs, RLS policies, triggers, functions and grants (`op.execute` for hand-written DDL). Roles and extensions are created by the superuser bootstrap, not by Alembic (deployment-topology.md §2.2).
- **Migrations run only in the one-shot `migrate` service** (as `supportai_owner`), never on api or worker start, so the two cannot race (DevOps F-03a). The api and worker check at readiness that the DB is at the expected Alembic head and refuse to serve otherwise.
- Security-relevant migrations are forward-only (data-model.md §8, DevOps F-05c).
- Runtime roles: `supportai_app` (API) and `supportai_worker` (jobs), both non-owner, NOBYPASSRLS, column-restricted (ADR-013).
- Tenant-owned data is reached only through repositories with an explicit `TenantContext`. Raw SQL only with bound parameters (NFR-012).
- With a transaction-mode pooler, psycopg prepared statements are disabled (`prepare_threshold=None`).

**Transaction patterns (F-06, DEC-064)**
| Pattern | Used by | Rule |
|---|---|---|
| **A Unit of work** | Most endpoints | One transaction per request, committed before the response. Side effects (history, audit, notifications) in the same transaction |
| **B Commit, release, call, new transaction** | Chat message (ai-rag-design.md §3), login (Argon2 verify), registration, upload parsing | No pooled connection is held during slow non-DB work (provider call up to 15 s, Argon2id, embedding, PDF subprocess). Chat: T1 insert customer message and commit (BR-072) → release → embed question → T2 short read transaction for retrieval → release → provider call → T3 store assistant message, sources, usage log |
| **C Independent short transaction** | `rate_limit_counters`, `users.failed_login_count/locked_until`, `security_events` | Runs in its own session from a separate `sessionmaker` without the tenant hook (all three tables are global). Committed whether or not the request's main transaction later rolls back, so a 401 still counts the failure (NFR-091, NFR-105). Preferably executed before the main transaction begins or after it ends, so a request rarely holds two connections |

**Context re-application (F-06(3))**
- A request-scoped (or job-scoped) `contextvar` holds `user_id`, `org_id`, `role`. It is filled only by the context sources C1–C3 (tenant-isolation.md §3.3).
- The SQLAlchemy `after_begin` hook applies **all** values from the contextvar with `set_config(…, true)` at **every** transaction begin, so commits in pattern B never lose context.

**Pool sizing (F-06(1))**
- Config keys: `DB_POOL_SIZE` (default 10), `DB_MAX_OVERFLOW` (default 10), `DB_POOL_TIMEOUT_S` (default 5; on timeout the API returns 503, never hangs), `API_THREADPOOL_SIZE` (default 40).
- Relationship: the threadpool may exceed the pool because no thread holds a connection across slow work (pattern B), so DB hold times are milliseconds. Rule of thumb: `DB_POOL_SIZE + DB_MAX_OVERFLOW ≥ expected concurrent DB-active requests`, and the sum across api + worker stays well below PostgreSQL `max_connections` (default 100).
- Worker: its own pool (`WORKER_DB_POOL_SIZE`, default 3) on the `supportai_worker` DSN, also in embedded mode.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| SQLModel | Less boilerplate | Less control over composite constraints | Baseline is SQLAlchemy |
| Raw SQL only | Full control | No ORM productivity | Baseline |
| Async SQLAlchemy | Concurrency | See ADR-004 | Tech Lead may revisit |
| One transaction per request everywhere (v0.1) | Simple | Pool exhaustion during provider calls; lost security counters on rollback (F-06) | Replaced by patterns A–C |
| Migrations on api start | One service fewer | Race between api and worker (DevOps F-03a) | One-shot `migrate` service |

## Consequences
- Migrations are security-relevant (RLS and grants), so migration review is part of `tenant-isolation-check` (tenant-isolation.md §3 and §5; the v0.1 reference to "§6" was wrong, TL F-19).
- Pattern B means the assistant answer is stored in a later transaction than the customer message. If the conversation was escalated in between, the answer is still stored (harmless, visible in history).
- Two DSNs (`DATABASE_URL_APP`, `DATABASE_URL_WORKER`) plus `DATABASE_URL_OWNER` for `migrate`.

## Verification
- Migration up test on an empty DB; downgrade tests for non-security migrations only.
- CI: the runtime roles are not table owners and lack BYPASSRLS.
- **Pool-exhaustion test:** `FakeProvider` with a 10 s delay, 30 concurrent chat requests, while list endpoints keep p95 under 500 ms and no `pool timeout` occurs.
- **Counter persistence test:** a failed login returns 401 and `failed_login_count` and the `security_events` row are still committed.
- **Context re-application test:** a pattern-B request commits mid-way and the next transaction still sees only its tenant's rows; a fresh transaction on a reused connection sees zero rows.
No external facts used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | TL F-06 (patterns A–C, contextvar re-application, pool sizing), F-19 (reference fixed); DevOps F-03a (one-shot migrate, head check), F-05c (forward-only security migrations); worker role DSN (ADR-013) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073). The `after_begin` hook also applies `app.current_session_id` from the C1 contextvar (DEC-075, tenant-isolation.md §3.3) | Solution Architect |
