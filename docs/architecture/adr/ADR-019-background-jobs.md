---
title: "ADR-019: Background jobs on a PostgreSQL queue; asynchronous publish/indexing"
owner: Solution Architect
status: Accepted (Architect decisions DEC-045, DEC-068, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.1
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.1, §14.1, §15.3, KB-01, KB-07, NFR-035, BR-080, US-029, US-031, ASM-021, ASM-023, DEC-045, DEC-068, ADR-005, ADR-013, TL review F-11, F-14, DevOps review F-02, F-07, F-08, F-11]
---

# ADR-019: Background jobs and asynchronous indexing

## Decision
**Queue**
- `jobs` table (data-model.md): id, type, organization_id (nullable), payload jsonb (no plaintext secrets), status, attempts, run_after, locked_by, locked_at, heartbeat_at, dedupe_key, last_error.
- Claim: `SELECT … FOR UPDATE SKIP LOCKED`, then set `status='running', locked_by=<worker_id>, locked_at=now(), heartbeat_at=now()`. Exponential backoff, max 3 attempts; then `failed` (kept for review, counted in `/health/worker`).
- **Lock heartbeat (TL F-14c, DevOps F-11b):** a running job renews `heartbeat_at` every 60 s (from a timer thread, using its own short transaction). Stale recovery requeues a `running` job only when `heartbeat_at` is older than 5 min. A long indexing job is therefore never claimed twice while alive.
- **Polling (DevOps F-11c):** idle backoff from 1 s up to `WORKER_POLL_MAX_S` (default 30 s); reset to 1 s after a job. Optional later: `LISTEN/NOTIFY` wake-up (not with transaction-mode poolers).
- **Housekeeping (DevOps F-11a):** a scheduler loop inside the worker enqueues recurring jobs (`prune_tokens`, `prune_rate_limits`, `prune_done_jobs`, `recover_stale_locks`) with `dedupe_key = '<type>:<period>'`. The partial UNIQUE on `dedupe_key` for queued/running rows makes the enqueue idempotent, so two workers or restarts never duplicate them.
- **Heartbeat row:** the worker upserts `worker_heartbeats` every 30 s (worker id, mode, version).
- Job types: `index_article` (tenant), `reset_request`, `send_verification_code` (global, via worker-only definer functions), housekeeping types. Email jobs send only to the address returned by `issue_*`, never to one from the payload (DEC-075).
- Jobs run on the `supportai_worker` DSN (ADR-013). Tenant jobs set context source C3 (org from the job row, `app.current_role='system'`); the worker role's grants limit them to the indexing tables.

**Worker modes (DevOps F-02)**
- `WORKER_MODE=embedded` is the **local default**: the worker loop runs in a background thread of the API process, sharing the one embedding model; its DB pool uses the worker DSN. `WORKER_MODE=separate` (own container, same image) is optional locally and the CI target.
- **Semantics are identical in both modes:** same claim SQL, same heartbeat and stale-lock rules, `locked_by` includes host and pid. Embedded mode only changes where the loop runs. On API shutdown the loop stops claiming, finishes or abandons the current job; an abandoned job is recovered by the stale rule.
- Embedding executor concurrency stays 1 in embedded mode, so indexing cannot starve request threads of CPU for long; chat query embedding uses the same executor with priority (short items).

**Publish flow**
1. Publish sets `index_state='indexing'` and enqueues `index_article(article_id, content_version)`.
2. The worker chunks, embeds (batches of 64) and inserts chunks with that `content_version`.
3. **Compare-and-set finalisation (TL F-11):** in one transaction, `UPDATE knowledge_articles SET indexed_version = :v, status = 'published', index_state = 'indexed' WHERE id = :id AND organization_id = :org AND content_version = :v AND index_state = 'indexing'`, then delete chunk versions other than `:v`. If 0 rows are updated (the article was edited, unpublished or deleted meanwhile), the job deletes the chunks it inserted for `:v` and ends without changing the article. A stale version-v job can never overwrite v+1.
4. **Failure (TL F-14a/b):** set `index_state='failed'` with an error (CAS on the same version) and **delete the chunks inserted for the failed version**.
   - First publish: status stays as before (not published). The admin sees the error (US-031 AC4).
   - Edit of a published article: status stays `published` but the article is **not live** (`live = published AND indexed` is false). The API exposes `live` and the UI shows "Not live — update failed" with a retry action (Phase 4 copy). Interpretation for BA confirmation: ASM-023.
- **Edit of a published article:** saving increments `content_version` and sets `index_state='indexing'`. Retrieval requires `chunk.content_version = indexed_version` and `index_state='indexed'`, so the article is not retrievable until re-indexed (US-031 AC2 strict, ASM-021).

**Ending, retrying and deleting an indexing run (DEC-112, Q-091)**
- **One version per run:** every transition into `indexing` (publish, re-publish, save of a published article, Retry) increments `content_version` and sets `indexing_started_at = now()`. Two runs never share a version, so a late or duplicate run can neither finalise nor delete the chunks of another run.
- **Job start:** the job first checks the article still exists with `content_version = :v` and `index_state = 'indexing'` (otherwise it ends `done`, no change), then deletes any chunks of its own version `:v` left by a crashed attempt (only one live claim exists, thanks to the heartbeat rule).
- **Attempts:** a transient error (embedding/runtime/DB) re-queues with backoff and the article stays `indexing`. The last allowed attempt failing, a deterministic error (for example the text yields no chunks) or stale-lock recovery moving a job to `failed` applies the failure CAS of step 4 **in the same transaction**, so a job never ends `failed` while its article stays `indexing`.
- **Deadline:** `INDEXING_DEADLINE_MIN` (default 30 min, configurable). The finalisation CAS adds `AND indexing_started_at >= now() - deadline`; a run that misses it applies the failure CAS with `index_error='timed_out'`. The housekeeping job `expire_stale_indexing` (every 5 min, `dedupe_key`) persists the same failure for runs whose worker is gone, and the API reports an over-deadline `indexing` article as `failed` on read, so the admin sees the failure and Retry even when the worker is down. 30 min covers three attempts with backoff, one 5-min stale recovery and a 5 MiB text at executor concurrency 1 on free-tier CPU.
- **Writes while indexing:** the API rejects save, publish, unpublish, archive and retry of an article that is effectively indexing (409), using a conditional UPDATE so the check is race-safe. After the deadline the failed-state actions are allowed.
- **Delete while indexing:** allowed. The article hard delete cascades chunks; the job sees the article missing (or its chunk INSERT fails the FK) and ends `done` with `last_error='article_deleted'`, never retried.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Synchronous indexing in the request | Simple | A large text means thousands of chunks and many seconds (NFR-035) | Requirement |
| Celery/RQ + Redis | Mature | Extra service | Zero cost |
| FastAPI BackgroundTasks | No table | Lost on restart; no retry | Reliability |
| Fixed 5-min lock timeout without heartbeat (v0.1) | Simpler | A long job could run twice | TL F-14c |
| Revert an edited article to its previous indexed version on failure | Old content stays live | Contradicts the strict US-031 AC2 reading (ASM-021) | Requirement interpretation |

## Consequences
- Operators read queue state from `/api/v1/health/worker` and saved SQL queries (DevOps runbook, Phase 5).
- Embedded mode makes the API container's memory budget include the worker (deployment-topology.md §2.3).

## Verification
Publish success; embedding failure leaves the article unpublished (first publish) or not live (edit) with **no** chunks of the failed version; a crash mid-index leaves old/no chunks retrievable but never a partial new set; edit hides the article until re-indexed; a version-v job finishing after an edit to v+1 changes nothing; a long job with heartbeat is not re-claimed; housekeeping enqueued twice yields one job; embedded and separate modes pass the same job test suite. DEC-112: worker stopped → article reported failed after the deadline and Retry works once the worker is back; a run finishing after the deadline changes nothing and leaves no chunks; retries exhausted → article failed in the same transaction as the job; edit/publish/unpublish/archive/retry while indexing → 409; delete while indexing → article and chunks gone, job `done`, no retry.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | TL F-11 (CAS finalisation), F-14 (failure semantics, chunk cleanup, lock heartbeat); DevOps F-02 (embedded default, identical semantics), F-07 (heartbeat row), F-11 (housekeeping dedupe, poll backoff, poison jobs); worker DSN (DEC-068) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073); email-job recipient rule (DEC-075) | Solution Architect |
| 1.1 | 2026-12-26 | DEC-112 (Q-091): one version per run, job start checks, failure applied with the job's final state, 30-min indexing deadline, 409 for writes while indexing, delete while indexing allowed | Solution Architect |
