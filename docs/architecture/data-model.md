---
title: Data Model (logical and physical)
owner: Solution Architect
status: Approved
version: 1.2
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1, REQUEST CHANGES), DevOps (v0.1, APPROVE WITH CHANGES)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.4, §12, §14, §15.3, NFR-005, NFR-016, NFR-031, NFR-032, NFR-042, NFR-070, NFR-071, NFR-080..086, NFR-094, NFR-095, NFR-107, BR-001, BR-011, BR-040..054, BR-056, BR-060, BR-080..084, BR-090..093, BR-100, BR-120, BR-140..158, DEC-033, DEC-034, DEC-038, DEC-040, DEC-045, DEC-047, DEC-050..054, ADR-005, ADR-006, ADR-013, ADR-020]
---

# Data Model

## 1. Conventions
- PostgreSQL 16+; extensions `vector`, `citext`, `pgcrypto` (ADR-006).
- PK `id uuid DEFAULT gen_random_uuid()` (NFR-070). Timestamps are `timestamptz`, UTC (NFR-042).
- **Tenant-owned table** = it has `organization_id uuid NOT NULL REFERENCES organizations(id)`, plus `UNIQUE (organization_id, id)`, and every reference to another tenant-owned table is a **composite FK** `(organization_id, x_id) → x(organization_id, id)`. RLS is enabled and forced (ADR-013, tenant-isolation.md).
- **Platform/global table** = no `organization_id`, or a nullable one used only for filtering; not under the tenant RLS policy; reached only through specific services or functions.
- Secrets are stored only as a hash: SHA-256 for ≥128-bit random tokens; HMAC-SHA256 with a server key for short codes and for emails in security logs.
- Enums are PostgreSQL enum types (consistent with API and frontend, DEC-033).
- **Account model (ADR-020, accepted by DEC-073):** option A applies. There is one global `users` row per person (one credential) and a separate membership per company. Credentials are never overwritten by another company's administrator. The former [Q-049] markers have been removed; §9 is kept as history only.
- **Fictional test data only:** the accepted data-layer residual (RSK-035, Q-071 (a)) makes this schema and its guards fit only for the controlled demo with fictional data. See security.md (restriction at the top).
- **Field-length limits** follow BR-162 / NFR-110 (BA DEC-061): counted in Unicode code points after trimming; rejected, never truncated; enforced in the API and by DB `CHECK (char_length(col) BETWEEN …)` constraints, with trimming done by the API before insert. Article content size and email length are Architect values (ADR-010, below).
- Invitation details follow BR-160 / BR-161 (BA DEC-060).
- Policy and trigger expressions use the helpers `app_current_org()`, `app_current_user()`, `app_current_role()` (ADR-013), never a bare `current_setting`.
- Grants per column for the runtime roles are in tenant-isolation.md §3.4.

## 2. Entity overview
```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : holds
    USERS ||--o{ AUTH_SESSIONS : has
    USERS ||--o{ PASSWORD_RESET_TOKENS : has
    ORGANIZATIONS ||--o{ MEMBERSHIPS : has
    ORGANIZATIONS ||--|| ORGANIZATION_COUNTERS : numbers
    ORGANIZATIONS ||--o{ CATEGORIES : owns
    MEMBERSHIPS ||--o| INVITATIONS : "pending agent"
    INVITATIONS ||--o{ INVITATION_VERIFICATION_CODES : has
    ORGANIZATIONS ||--o{ TICKETS : owns
    MEMBERSHIPS ||--o{ TICKETS : "customer / assignee"
    CATEGORIES ||--o{ TICKETS : classifies
    CATEGORIES |o--o{ KNOWLEDGE_ARTICLES : classifies
    TICKETS ||--o{ TICKET_MESSAGES : contains
    TICKETS ||--o{ TICKET_HISTORY : tracks
    TICKETS ||--o| FEEDBACK : receives
    CONVERSATIONS |o--o| TICKETS : "escalated to (1:1)"
    CONVERSATIONS ||--o{ CONVERSATION_MESSAGES : contains
    CONVERSATION_MESSAGES ||--o{ CONVERSATION_MESSAGE_SOURCES : cites
    KNOWLEDGE_ARTICLES ||--o{ KNOWLEDGE_CHUNKS : "indexed as"
    MEMBERSHIPS ||--o{ NOTIFICATIONS : receives
    ORGANIZATIONS ||--o{ AUDIT_LOGS : records
    ORGANIZATIONS ||--o{ AI_USAGE_LOGS : records
```
Platform tables (no relationships drawn): `security_events`, `rate_limit_counters`, `jobs`, `worker_heartbeats`. Reserved, not created in the MVP: `teams`, `team_members`, `tickets.team_id`.

## 3. Global / platform tables

### users
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| email | citext NOT NULL UNIQUE, CHECK length ≤ 254 | trimmed, lower-cased, NFC (DEC-047, ASM-009). 254 = practical SMTP path limit (Architect value, DEC-070; RFC citation UNVERIFIED, RSK-028) |
| name | text NOT NULL, 1–100 chars (BR-162) | user-editable (BR-030) |
| password_hash | text NOT NULL | Argon2id (ADR-007). **App role has no UPDATE privilege on this column**; changes only through SECURITY DEFINER functions (ADR-013) |
| email_verified_at | timestamptz NULL | **DEC-057.** Set only by `complete_invited_signup`, `verify_account_email` and `reset_password` (ADR-021). Not writable by any runtime role. Required by `accept_invitation` |
| is_active | boolean NOT NULL DEFAULT true | platform-level only; no tenant role can change it (S5) |
| failed_login_count | int NOT NULL DEFAULT 0 | NFR-091 |
| locked_until | timestamptz NULL | soft lock |
| password_changed_at | timestamptz NOT NULL | |
| created_at, updated_at | timestamptz | |

Runtime grants (F-12): `supportai_app` SELECT; UPDATE only `name, failed_login_count, locked_until, updated_at`; no INSERT/DELETE (accounts are created by definer functions). No RLS on `users` in the MVP: login needs a by-email lookup, and repositories expose other users only through membership joins in the current org. Optional own-row/shared-org RLS is a post-MVP hardening item.

### auth_sessions (ADR-014)
`id uuid PK, user_id → users, family_id uuid, refresh_token_hash bytea UNIQUE, previous_token_hash bytea NULL (10 s grace), created_at, last_used_at, idle_expires_at, absolute_expires_at, revoked_at NULL, revoked_reason text NULL, user_agent text NULL, ip inet NULL`. Indexes: `(user_id) WHERE revoked_at IS NULL`, `(family_id)`.

### password_reset_tokens (NFR-095)
`id, user_id → users, token_hash bytea UNIQUE, created_at, expires_at (created + 10 min), consumed_at NULL, invalidated_at NULL`. A new request sets `invalidated_at` on earlier open tokens. Partial index `(user_id) WHERE consumed_at IS NULL AND invalidated_at IS NULL`. No privileges for `supportai_app`; rows are written only by `issue_reset_token(email, token_hash)` (worker role; resolves the user and returns the recipient itself, DEC-075) and `reset_password` (definer).

### security_events (DEC-054, NFR-105)
`id bigserial, occurred_at, event_type enum (login_failed, login_locked, reset_requested, password_reset, password_changed, rate_limited, code_failed, registration_existing_email, join_failed, …), ip inet, email_hmac bytea NULL, user_id uuid NULL, organization_id uuid NULL, metadata jsonb`. Indexes `(event_type, occurred_at)`, `(ip, occurred_at)`, `(email_hmac, occurred_at)`.

### rate_limit_counters (ADR-016)
`key text, window_start timestamptz, count int, failure_streak int, blocked_until timestamptz NULL, PRIMARY KEY (key, window_start)`. Old windows are pruned by the worker (operational data, not retention-governed content).

### jobs (ADR-019)
`id, type enum, organization_id uuid NULL, payload jsonb (never contains plaintext secrets), status enum (queued, running, done, failed), attempts, run_after, locked_by, locked_at, heartbeat_at NULL, dedupe_key text NULL, last_error, created_at`. Index `(status, run_after)`. Partial UNIQUE `(dedupe_key) WHERE status IN ('queued','running')` so recurring housekeeping is enqueued at most once (DevOps F-11). `heartbeat_at` is renewed by long jobs; stale = no heartbeat for 5 min (ADR-019, TL F-14c).

### worker_heartbeats (TL F-10d, DevOps F-07)
`worker_id text PK, mode enum (separate, embedded), started_at, last_seen_at, version text`. Read by `/api/v1/health/worker` and the worker container healthcheck. Platform table, no tenant data.

### organizations
| Column | Type | Notes |
|---|---|---|
| id | uuid PK | |
| name | text NOT NULL, CHECK 1–100 chars (BR-162, DEC-061) | |
| workspace_name | citext NOT NULL UNIQUE | `CHECK (workspace_name ~ '^[a-z0-9-]{3,40}$')`; reserved list in config (DEC-047); immutable: a trigger rejects UPDATE (BR-011) |
| support_info | text NULL, 0–2,000 chars (BR-162) | BR-012 |
| status | enum (active, suspended) DEFAULT active | platform-level |
| created_at, updated_at | timestamptz | |

`organizations` is the tenant root: RLS lets a user see a row if they hold an active membership in it, and the public portal reads only `name` by workspace name through `portal_org_by_workspace` (P-11). No INSERT grant for the runtime roles: rows are created only by `create_organization` (definer) together with the counter, the owner membership and the seed categories (TL F-04). The app role may UPDATE `name`, `support_info`, `updated_at`.

### organization_counters
`organization_id PK → organizations, next_ticket_number bigint NOT NULL DEFAULT 1`. Ticket creation runs `UPDATE … SET next_ticket_number = next_ticket_number + 1 RETURNING` in the same transaction (gap-free per org, BR-050). Under the tenant RLS policy; INSERT only by `create_organization`.

## 4. Tenant-owned tables

### memberships
| Column | Type | Notes |
|---|---|---|
| id | uuid PK; UNIQUE (organization_id, id) | |
| organization_id | uuid NOT NULL | |
| user_id | uuid NULL → users | NULL only while a new-email invitation is pending |
| invited_email | citext NULL | set for invitations; the admin sees only what they typed (BR-143) |
| invited_name | text NULL, 1–100 chars (BR-162) | admin-typed name; shown only while pending; seeds `users.name` on a new-email redemption; ignored after an existing account accepts (BR-161, DEC-060, TL F-10a) |
| role | enum (owner, admin, agent, customer) | one role per membership (BR-005) |
| status | enum (pending, active, inactive) | |
| activated_at, deactivated_at | timestamptz NULL | |
| created_by_membership_id | uuid NULL | composite FK |
| created_at, updated_at | | |

Constraints:
- `UNIQUE (organization_id, user_id) WHERE user_id IS NOT NULL` (no second membership, BR-142, BR-160 backstop).
- `UNIQUE (organization_id, invited_email) WHERE status='pending'`.
- `CHECK (status <> 'active' OR user_id IS NOT NULL)`.
- `CHECK (status <> 'pending' OR (role = 'agent' AND invited_email IS NOT NULL AND invited_name IS NOT NULL))` (invitations are for agents only, BR-156).

Grants and policies (ADR-013): the app role may INSERT only the columns `organization_id, invited_email, invited_name, role, status, created_by_membership_id`, and only pending agent rows with `user_id IS NULL` (RESTRICTIVE policy); it may UPDATE only `role, status, activated_at, deactivated_at, updated_at`. No DELETE.

Triggers (helpers only, no bare `current_setting`):
- **status guard (BEFORE UPDATE):** rejects `pending → active` and any change of `user_id` unless `current_user = 'supportai_definer'`; `user_id` is immutable once non-null for everyone (TL F-02b). Admin reactivation `inactive → active` stays allowed (US-016).
- **same-org conflict guard (BEFORE INSERT of pending rows):** rejects when the org already has a membership whose user email, or pending `invited_email`, equals `NEW.invited_email` (BR-160).
- **role guard:** customer↔staff change rejected (BR-032).
- **last-owner guard:** locks the org row (`SELECT … FROM organizations WHERE id = OLD.organization_id FOR UPDATE`) and then rejects demotion or deactivation of the last active owner (BR-006). The lock serialises concurrent mutual demotions (TL F-11).

Revocation: revoking an invitation sets `invitations.revoked_at`; the membership stays pending (US-012 AC12). A fresh link for the same email is created by re-issue, because BR-160 rejects a second invitation while a pending membership exists. Discarding a pending membership is not a requirement and is not added (TL F-10b).

Indexes: `(organization_id, role, status)`, `(user_id)`.

### invitations (BR-023, BR-144, BR-150, NFR-094)
`id; organization_id; membership_id (composite FK); token_hash bytea UNIQUE; created_by_membership_id; created_at; expires_at (+72 h); consumed_at NULL; revoked_at NULL; superseded_at NULL; email_verified_at NULL (invitation-level: code verified on the new-account path); accepted_by_user_id NULL`. Partial UNIQUE `(membership_id) WHERE consumed_at IS NULL AND revoked_at IS NULL AND superseded_at IS NULL` (one open invitation per pending membership; the old `membership_id UNIQUE` would have blocked re-issue). Re-issue = mark the old row superseded and insert a new one (only while the membership is pending). The v0.1 column `existing_account` is dropped: the path is computed by `find_invitation` and never stored or shown to the admin.

Access (ADR-013): `supportai_app` may SELECT all columns except `token_hash`; INSERT **only** `organization_id, membership_id, token_hash, created_by_membership_id` (R-01; `created_at DEFAULT now()`, `expires_at DEFAULT now() + interval '72 hours'`); UPDATE only `revoked_at`, `superseded_at` (RESTRICTIVE: only while `consumed_at IS NULL`). Guard trigger `invitations_guard` (BEFORE INSERT OR UPDATE): unless `current_user = 'supportai_definer'`, rejects non-null `email_verified_at`, `accepted_by_user_id`, `consumed_at`, `revoked_at`, `superseded_at` on INSERT, forces `expires_at = created_at + 72 h`, and makes `revoked_at`/`superseded_at` set-once (NULL → value only, R-05). Verification and acceptance columns are written only by definer functions. Under T-DL app-role SQL can still create an invitation with a token of its choosing (by design); the emailed code and the verified flag are what protect the rules (R-04).

### invitation_verification_codes (NFR-107, DEC-052)
`id; organization_id; invitation_id (composite FK); purpose enum (new_account, existing_account); code_hmac bytea; created_at; expires_at (+10 min); attempts int NOT NULL DEFAULT 0; consumed_at NULL; invalidated_at NULL`. A new send invalidates the previous open code. The verify function increments `attempts` and sets `invalidated_at` on the 5th failure; later attempts are rejected by the function (no CHECK that would raise on a 6th increment, TL F-20). No privileges for `supportai_app`; written only by `issue_invitation_code` (worker role) and the verify functions (definer).

### categories (BR-056, US-069)
`id; organization_id; name text 1–50 (BR-162); created_at; updated_at`.
- `UNIQUE (organization_id, lower(name))` (case-insensitive unique names).
- Tickets reference it `ON DELETE RESTRICT`, articles too, so an in-use category cannot be deleted (DEC-034(2)).
- A trigger `BEFORE DELETE` first locks the org row (`FOR UPDATE`), then rejects deletion if it is the last category of the org (≥1 remains). The lock prevents two concurrent deletes from both passing (TL F-11).
- Seeds Billing, Technical, Account, Other are inserted by `create_organization` (BR-010).

### tickets (BR-040..053, DEC-033)
| Column | Type | Notes |
|---|---|---|
| id, organization_id | | UNIQUE (organization_id, id) |
| ticket_number | bigint NOT NULL | UNIQUE (organization_id, ticket_number); displayed `SUP-%06d` (DEC-047) |
| customer_membership_id | uuid NOT NULL | composite FK; active customer membership checked by the service (BR-053) |
| assigned_membership_id | uuid NULL | composite FK; active staff at assignment checked by the service (BR-045). Kept on `resolved` tickets, so reopen T-07 reads it |
| created_by_membership_id | uuid NOT NULL | composite FK |
| category_id | uuid NOT NULL | composite FK, ON DELETE RESTRICT |
| conversation_id | uuid NULL **UNIQUE** | composite FK; one ticket per conversation (BR-075) |
| subject | text 1–200 (BR-162) | immutable after creation (BR-048, service rule; no UPDATE path in the API) |
| description | text 1–10,000 (BR-162) | immutable (service rule) |
| status | enum ticket_status (open, assigned, in_progress, waiting_for_customer, resolved, closed) | exactly six (BR-040) |
| priority | enum (low, medium, high, urgent) DEFAULT medium | |
| first_resolved_at, resolved_at, closed_at | timestamptz NULL | KPIs |
| reopen_count | int DEFAULT 0 | |
| created_at, updated_at | | `updated_at` is staff-facing only (BR-052); never returned by customer APIs |
| customer_activity_at | timestamptz NOT NULL DEFAULT now() | **DEC-140 / BR-172.** Set at creation, on every public message and on every `ticket_history` row with `customer_visible = true`. Never changed by internal notes, priority or category changes, assignment, reassignment or the T-08 requeue (DEC-164). Customer APIs return it as `last_updated` and sort by it |

Constraints:
- `CHECK ((status = 'open') = (assigned_membership_id IS NULL))`: open ⇔ unassigned; every other status has an assignee (the "assign before resolve" rule of BR-041 at the DB layer).
- **Ticket-domain triggers deferred (TL F-16 accepted, DEC-070).** The v0.1 transition-table trigger, subject/description immutability trigger, assignee-validity and customer-role triggers are not built in the MVP. The rules live in the tickets service (one transition table in code, BR-041) with unit and API tests. BR-145 requires DB enforcement only for BR-140..BR-157, not for the ticket workflow. Kept at the DB layer: the enum, the open ⇔ unassigned CHECK, composite FKs, UNIQUE `conversation_id`, append-only grants.
- **Assignment vs deactivation race (TL F-11):** assignment takes `SELECT … FOR SHARE` on the assignee membership row and re-checks `status='active'`; deactivation takes `FOR UPDATE` on that row before the T-08 sweep. Either the assignment commits first and is swept, or it sees `inactive` and fails.

Indexes:
- `(organization_id, status, updated_at DESC)`
- `(organization_id, assigned_membership_id, status)`
- `(organization_id, customer_membership_id, created_at DESC)`
- `(organization_id, customer_membership_id, customer_activity_at DESC)` (customer list "Last updated" order, DEC-140)
- `(organization_id, category_id)`
- `(organization_id) WHERE assigned_membership_id IS NULL` (unassigned queue)
- trigram or `lower(subject)` index for search, only if the DEC-046 p95 test needs it; adopting `pg_trgm` adds it to the ADR-006 extension list (TL F-22).

Self-assign concurrency: `UPDATE … WHERE id=:id AND organization_id=:org AND assigned_membership_id IS NULL AND status='open'`; 0 rows → 409 (BR-046).

### ticket_messages (BR-054, BR-060..062)
`id; organization_id; ticket_id (composite FK); author_membership_id (composite FK); visibility enum (public, internal); body text 1–10,000 (BR-162); created_at`. **RESTRICTIVE** SELECT policy: `visibility='public' OR app_current_role() IN ('owner','admin','agent')` (NFR-016, TL F-02d). The rules "customers never write internal notes", "no public message on `resolved`" (BR-054) and "nothing on `closed`" are service rules with tests (the v0.1 trigger is dropped with F-16, which also resolves TL F-15). Index `(organization_id, ticket_id, created_at, id)` for stable pagination. No update/delete grants (P-53).

### ticket_history (BR-049, AUD-01)
`id; organization_id; ticket_id; actor_membership_id NULL (system); event_type enum (created, assigned, self_assigned, reassigned, unassigned_system, status_changed, reopened, priority_changed, category_changed); old_value jsonb; new_value jsonb; customer_visible boolean; created_at`. INSERT/SELECT only. Index `(organization_id, ticket_id, created_at)`.

**Customer visibility (DEC-164, BR-049, BR-172).** `customer_visible = true` only for `created` and for `status_changed` / `reopened` rows of T-02 to T-07 (including the system T-04 on a customer reply). Assignment-driven status changes are stored as their assignment event (`assigned` for T-01, `self_assigned`, `reassigned` for T-09, `unassigned_system` for the T-08 requeue) with `customer_visible = false`, even though the ticket status changes. `priority_changed` and `category_changed` are always `false` (DEC-105). Customer history returns only `customer_visible` rows, without actor. Only `customer_visible` rows update `tickets.customer_activity_at` (DEC-140). Tests: assign, take, reassign and requeue leave customer history and `customer_activity_at` unchanged.

### feedback (BR-100)
`id; organization_id; ticket_id UNIQUE (composite FK); customer_membership_id (composite FK); rating smallint CHECK 1..5; comment text NULL 0–2,000 (BR-162); created_at`. "Only on `resolved`" is a service rule with tests (F-16). Index `(organization_id, created_at)`.

### conversations (BR-076, Q-028)
`id; organization_id; customer_membership_id (composite FK); status enum (active, escalated, resolved_by_ai); resolved_by_ai_at NULL; escalated_at NULL; created_at; last_message_at`. Partial index `(organization_id, customer_membership_id, last_message_at DESC) WHERE status='active'` (resume latest). Index `(organization_id, status)` for the analytics counts (DEC-144: live `GROUP BY` under tenant context, no cache or materialised view in the MVP).

### conversation_messages (BR-078; PRD `messages`)
`id; organization_id; conversation_id (composite FK); sender_type enum (customer, assistant, system_fallback); sender_membership_id NULL; content text (customer messages 1–4,000 per BR-162, enforced by the API before any AI call; assistant answers ≤ 2,000 per ADR-015; DB CHECK ≤ 4,000); metadata jsonb (can_answer, offer_escalation, offer_ticket, similarity stats; no prompt text); created_at`. Index `(organization_id, conversation_id, created_at, id)`.

### conversation_message_sources
`id uuid PK; organization_id; message_id (composite FK, ON DELETE CASCADE); article_id uuid NULL (composite FK `(organization_id, article_id) REFERENCES knowledge_articles (organization_id, id) ON DELETE SET NULL (article_id)`, DEC-113/DEC-118); chunk_id uuid NULL (**snapshot, not an FK**: old chunk versions are deleted on re-index); similarity real; created_at`. UNIQUE `(organization_id, id)`. The source title is read live from the article.

**Deleted cited article (DEC-113, approved by the user in DEC-118, Q-094; supersedes the DEC-070 cascade on this FK):** the column-list form `SET NULL (article_id)` (PostgreSQL 15+, within the PG 16 baseline of ADR-006) nulls only `article_id`; `organization_id` stays, so the row remains tenant-scoped and RLS-protected (resolves TL F-08). The message text is unchanged. The API returns such a source as unavailable (`available: false`, no title), and the chip "Source no longer available" is shown wherever source chips appear. Today that is the customer chat (C02) only: the staff AI-conversation tab shows no sources (DEC-124, BR-171). If a later story adds them, the same rule applies. No title or content of the deleted article is retained anywhere. Tests: delete a cited article → source row kept with `article_id NULL` and its `organization_id`, placeholder in the customer chat, no title in the response, no cross-tenant visibility; re-index a cited article → chip still shows the live title.

### knowledge_articles (BR-080..084, DEC-045)
`id; organization_id; title 1–200 (BR-162); content text (DB CHECK `char_length(content) <= 10485760`; TXT uploads can never exceed 5,242,880 code points, so the approved 5 MiB limit is not narrowed, ADR-010 / DEC-065 / TL F-07); category_id NULL (composite FK, ON DELETE RESTRICT); status enum (draft, published, unpublished, archived); index_state enum (not_indexed, indexing, indexed, failed); index_error text NULL; content_version int DEFAULT 1; indexed_version int NULL; source_type enum (manual, upload_pdf, upload_txt); source_filename text NULL (display only); created_by_membership_id; published_at NULL; created_at; updated_at`. Delete is a hard delete; chunks and source rows cascade. Indexes `(organization_id, status)`, `(organization_id, updated_at DESC)`. Derived for API/UI: `live = (status='published' AND index_state='indexed')`; `published + failed` is shown as "not live — update failed" (ADR-019, TL F-14a, ASM-023). (The PRD's article `slug` is dropped **only while ASM-015 holds**; if Phase 4 adds customer KB browsing, the slug returns, TL F-23.)

**Indexing lifecycle rules (DEC-112, answers Q-091):**
- New column `indexing_started_at timestamptz NULL`, set to `now()` whenever `index_state` becomes `indexing`.
- `content_version` is the **indexing generation**: it is incremented on every transition into `indexing` (first publish, re-publish after unpublish or restore, save of a published article, Retry). Each indexing run therefore has a unique version, and the existing compare-and-set on `content_version` (ADR-019) isolates runs from each other.
- **Deadline:** `INDEXING_DEADLINE_MIN` (default 30). Effective state for API/UI: `indexing` with `indexing_started_at < now() - deadline` is reported as `failed` (`index_error = 'timed_out'`). The same condition is part of the finalisation CAS, and the housekeeping job `expire_stale_indexing` (every 5 min, dedupe key) persists it. Because the API derives it on read, the article leaves "Indexing" even when the worker is down.
- **While effectively indexing**, every article write except delete (save of title, content or category, publish, unpublish, archive, retry) is rejected with 409. It is enforced in the conditional UPDATE (`… AND NOT (index_state = 'indexing' AND indexing_started_at >= now() - deadline)`; 0 rows → 409), so it is race-safe without an extra trigger.
- **Delete while indexing is allowed.** Hard delete cascades the chunks already written; a concurrent chunk INSERT either commits first and is cascaded or fails its FK, and the job ends as `done` (`last_error = 'article_deleted'`), never retried.

**Derived article state for API and UI (DEC-142).** The server computes one `state`, and the list `?status=` filter uses the same SQL CASE expression (evaluated in this order):

| Condition | `state` | Helper fields |
|---|---|---|
| `status = 'archived'` | archived | |
| `index_state = 'indexing' AND indexing_started_at >= now() - deadline` | indexing | `indexing_started_at`; `slow = indexing_started_at < now() - interval '2 minutes'` |
| `status = 'published' AND index_state = 'indexed'` | published | |
| `status = 'published'` AND (`index_state = 'failed'` OR indexing past the deadline) | not_live | Retry indexing offered |
| `status IN ('draft','unpublished')` | draft | `publish_failed = (index_state = 'failed')`; Publish starts a new indexing generation |

Unpublish and Restore as draft set `index_state = 'not_indexed'` and `index_error = NULL`, so a stale failure flag never shows on a later draft. Clients refetch every 5 s for the first 2 minutes of indexing, then every 15 s, and pause while the tab is hidden. Tests: one test per mapping row; unpublish clears the failure flag.

### knowledge_chunks (KB-04, KB-05, DEC-040, DEC-041)
`id; organization_id; article_id (composite FK ON DELETE CASCADE); content_version int; chunk_index int; content text; token_count int; embedding vector(384) NOT NULL; created_at`. `UNIQUE (article_id, content_version, chunk_index)`. Index `(organization_id, article_id, content_version)`. HNSW `(embedding vector_cosine_ops)` only above about 50k chunks per tenant (ADR-006).

### notifications (BR-090..093, DEC-038, DEC-044)
`id; organization_id; recipient_membership_id (composite FK); type enum (ticket_assigned, staff_public_reply, customer_reply, new_unassigned_ticket, ticket_requeued); ticket_id (composite FK); payload jsonb (ticket_number only); read_at NULL; created_at`. Index `(organization_id, recipient_membership_id, created_at DESC)` and partial `… WHERE read_at IS NULL`.

### audit_logs (AUD-01, AUD-02, DEC-054)
`id bigserial; organization_id; actor_membership_id NULL; actor_user_id NULL; action text; resource_type text; resource_id uuid; metadata jsonb; created_at`. INSERT/SELECT only. Index `(organization_id, created_at)`.

### ai_usage_logs (PRD §12.1)
`id; organization_id; conversation_id (composite FK); provider; model; latency_ms; usage_metadata jsonb; error_code text NULL; created_at`. Index `(organization_id, created_at)`.

## 5. Ticket number and status invariants at a glance
| Rule | Mechanism |
|---|---|
| Six statuses only | enum `ticket_status` |
| open ⇔ unassigned | CHECK constraint |
| Allowed transitions T-01..T-09 | service rule + tests (trigger deferred, F-16) |
| Closed is final | service rule + tests |
| One ticket per conversation | UNIQUE `tickets.conversation_id` |
| Assignee is active staff of the same org | composite FK (same org) + service check under `FOR SHARE` lock |
| Per-org reference, never reused | `organization_counters` + UNIQUE (org, number) |

## 6. Deletion and retention (pending policy, Q-008)
| Data | MVP behaviour |
|---|---|
| Articles | Hard delete on admin request (chunks and source rows cascade). Archive keeps the row (BR-080) |
| Uploaded files | Never stored (Q-036) |
| Tickets, messages, history, feedback, conversations, audit, notifications | Never deleted in the MVP (no automated deletion, Q-008/NFR-024). Deactivating a member keeps their records (BR-031) |
| Categories | Delete only if unused and not the last |
| Tokens/codes/sessions | Expire logically; pruning job removes rows older than 30 days after expiry (operational, not content) |
| security_events, rate_limit_counters | Counters pruned after 48 h; security_events not deleted (Q-008); emails stored only as HMAC. `security_events.ip` and `auth_sessions.ip` are personal data in many regimes: acceptable only because the MVP holds fictional data; the retention policy required before real data (NFR-024) must cover them (DevOps F-09) |
| jobs, worker_heartbeats | Done jobs pruned after 7 days; failed jobs kept for operator review; heartbeats overwritten |
| Organization deletion | Not in scope (no requirement) |

A retention policy must exist before any real data (NFR-024). Not decided here.

## 7. Index summary (NFR-032)
Tenant + status + assignee + timestamp filters are covered by the ticket indexes above. Every tenant-owned table leads its main index with `organization_id`, so tenant filters stay index-backed and RLS predicates are cheap.

## 8. Migration notes
- **Bootstrap (superuser, idempotent, outside Alembic):** roles `supportai_owner`, `supportai_definer` (NOLOGIN BYPASSRLS), `supportai_app`, `supportai_worker`; `GRANT supportai_definer TO supportai_owner`; extensions `vector`, `citext`, `pgcrypto`. See deployment-topology.md §2.2.
- **First Alembic migration (as `supportai_owner`):** context helpers, enums, tables, composite FKs, RLS (ENABLE + FORCE), permissive and RESTRICTIVE policies, triggers (incl. `invitations_guard`), column-level SELECT/INSERT/UPDATE grants, and SECURITY DEFINER functions with `ALTER FUNCTION … OWNER TO supportai_definer` and `SET search_path = pg_catalog, public` (TL F-03).
- **Function privileges in the same migration (R-02):** `ALTER DEFAULT PRIVILEGES FOR ROLE supportai_owner, supportai_definer REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`; `REVOKE ALL ON FUNCTION <each definer and trigger function> FROM PUBLIC`; then `GRANT EXECUTE` per tenant-isolation.md §3.4 only (`issue_*` to `supportai_worker` only). Context helpers may remain PUBLIC. A CI assertion over `pg_proc.proacl` enforces it.
- **Role membership (R-03):** `supportai_app` and `supportai_worker` are never granted membership in `supportai_definer` or `supportai_owner`; asserted in CI and post-restore via `pg_auth_members`.
- **No RLS bypass (DEC-073(2)):**
  - the bootstrap creates `supportai_app`/`supportai_worker` as LOGIN NOSUPERUSER NOBYPASSRLS NOCREATEROLE NOCREATEDB NOREPLICATION;
  - they own nothing;
  - the first migration runs `REVOKE CREATE ON SCHEMA public FROM PUBLIC` and grants no TRUNCATE, TRIGGER or REFERENCES;
  - all checks are in tenant-isolation.md §3.4a (CI, post-restore, startup self-check).
- **Definer self-validation (DEC-073(3), DEC-075):**
  - the first migration adds the helper `app_current_session()`;
  - every SECURITY DEFINER function implements V1–V6 (tenant-isolation.md §3.4);
  - all trigger functions are SECURITY INVOKER;
  - CI checks that the `prosecdef` set equals the reviewed list.
- Security-relevant migrations (policies, grants, triggers, functions) are **forward-only**: a mistake is fixed by a new forward migration, not by `downgrade` (DevOps F-05). Plain schema migrations keep tested downgrades.
- Data migrations never need tenant bypass in the MVP; if one ever does, it uses `SET LOCAL ROLE supportai_definer` and is reviewed under tenant-isolation-check.
- Embedding dimension 384 is fixed in the migration; changing the model needs a new migration and a full re-index (ADR-009).

## 9. Deltas if Q-049 were not Option A (history only)
Q-049 was answered with option A (DEC-073), so none of these deltas apply. The table is kept only as a record.

| Option | Delta |
|---|---|
| B per-company | `users` gains `organization_id` (tenant-owned), `UNIQUE (organization_id, email)`; memberships merge into users or stay 1:1; `auth_sessions` and `password_reset_tokens` gain `organization_id`; join and invite-accept for existing accounts disappear |
| C org-bound sessions | `auth_sessions.organization_id NOT NULL`; the refresh flow is per org |
| D one membership | `UNIQUE (user_id)` on memberships where `user_id IS NOT NULL` |

## Assumptions (ASM-IDs)
ASM-009 (confirmed by DEC-047), ASM-015, ASM-016 (resolved by DEC-047), ASM-019, ASM-021, ASM-023.

## Risks (RSK-IDs)
RSK-001, RSK-015, RSK-031, RSK-033, RSK-035, RSK-036.

## Open questions (Q-IDs)
Answered by DEC-073: Q-049 (A), Q-059, Q-066, Q-061, Q-071 (a, fictional-data demo only), Q-072. Still open: Q-008 (retention, a gate before any real data).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | Review response. TL: F-02/F-12 grants and RESTRICTIVE policies; F-03 definer role in migration notes; F-07 article content cap raised to 10,485,760 (TXT never narrowed); F-08 sources `id` PK, cascade, chunk snapshot; F-09 helpers; F-10 `invited_name`, revocation semantics, `worker_heartbeats`; F-11 locks; F-14 derived `live`; F-15/F-16 ticket-domain triggers deferred; F-20 code invalidation; F-21 `last_assignee_membership_id` dropped; F-22, F-23 notes. DEC-057/BA DEC-059: `users.email_verified_at`. BA DEC-060: same-org conflict guard, `invited_name`. BA DEC-061: BR-162 limits applied, organization name CHECK added, F-17 markers removed; email ≤ 254 (Architect). DevOps: F-05 forward-only security migrations, F-09 IP retention note, F-11 `dedupe_key`/`heartbeat_at` | Solution Architect |
| 0.3 | 2026-12-26 | TL re-review: R-01 column-level INSERT grants on invitations and memberships + `invitations_guard` trigger; R-02 REVOKE EXECUTE FROM PUBLIC in the first migration; R-03 role-membership rule; R-04 note; R-05 set-once lifecycle columns (DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073. Option A confirmed; [Q-049] markers removed and §9 marked history; fictional-data-only note; migration notes for no-RLS-bypass role attributes and checks (DEC-073(2)) and definer self-validation with `app_current_session()` (DEC-073(3), DEC-075); `issue_reset_token(email, …)` | Solution Architect |
| 1.1 | 2026-12-26 | DEC-112 (Q-091): `knowledge_articles.indexing_started_at`, `content_version` as indexing generation, 30-min indexing deadline (derived on read, in the CAS, persisted by housekeeping), 409 for all writes except delete while indexing, delete while indexing allowed. DEC-113 (Proposed, awaiting user): `ON DELETE SET NULL (article_id)` on sources with "Source no longer available"; baseline cascade unchanged until approved | Solution Architect |
| 1.1.1 | 2026-12-26 | Patch: DEC-113 approved by the user (DEC-118, Q-094); conversation_message_sources moved from proposal to design: `article_id` NULL-able, `ON DELETE SET NULL (article_id)`, chip "Source no longer available", no deleted content kept | Solution Architect |
| 1.2 | 2026-12-26 | CHG-015, technical decisions under DEC-036 (user may override at the Phase 5 gate): DEC-140 `tickets.customer_activity_at` with index `(organization_id, customer_membership_id, customer_activity_at DESC)`; DEC-164 customer-visibility rule for ticket_history (assignment-driven status changes are staff-only); DEC-144 index `conversations (organization_id, status)`; DEC-142 derived article state table; Phase 4 review F-07 source-chip wording aligned with DEC-124 (customer chat only). Status stays Approved | Solution Architect |
