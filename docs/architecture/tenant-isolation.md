---
title: Tenant Isolation Design
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1 REQUEST CHANGES; v0.2 re-review REQUEST CHANGES narrow), DevOps (v0.1, APPROVE WITH CHANGES)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.3, §5.4, §13.5, §17.3, §21, NFR-004, NFR-005, NFR-015, NFR-016, NFR-021, NFR-080..086, NFR-108, BR-001..004, BR-009, BR-047, BR-060, BR-140..158, DEC-024, DEC-026, DEC-028, DEC-032, DEC-050, DEC-057, DEC-062, DEC-063, DEC-064, ADR-005, ADR-013, ADR-014, ADR-021, ASM-022, CLAUDE.md Product guardrails]
---

# Tenant Isolation Design

> Mechanism status: DEC-050 as revised by DEC-062, DEC-063 and DEC-072, and ADR-013, were **approved by the user (DEC-073; Q-061, Q-072)**. The definer-function self-validation contract (§3.4, DEC-075) implements user requirement DEC-073(3) and awaits the user's acknowledgement.
>
> **Fictional test data only.** The T-DL residual (ADR-013, RSK-035) was accepted under Q-071 option (a) **only for the controlled demo with fictional test data**. It is **not suitable for production use or real customer data**. The list of what must change first is in ADR-013 (top box) and security.md (top).
>
> **User security requirements (DEC-073), enforced in this document:** (1) RLS and DB guards are tested against cross-tenant access at the data layer (§5.3); (2) the application DB roles cannot bypass RLS through ownership or elevated privileges (§3.4a); (3) every definer function validates authorization and tenant context itself (§3.4, V1–V6); (4) the local-only cookie exception is development-only (security.md §4, ADR-014).

## 1. Threats addressed
1. Member of A reads or modifies B's data by guessing IDs or sending B's `organization_id` (PRD §17.3).
2. Cross-tenant references (for example assigning A's ticket to B's agent, or using B's category).
3. Role overreach inside a tenant (customer reads internal notes; agent reads another agent's ticket).
4. Association bypass: email-only association, invitation overwriting credentials, admin activating an agent, email squatting (DEC-024/028/057).
5. Side channels: notifications, analytics, retrieval, search counts, error messages, logs.
6. Infrastructure mistakes: pooled connections carrying another tenant's context; a runtime role bypassing RLS.
7. Direct data-layer attempts as defined by T-DL (ADR-013): arbitrary SQL as `supportai_app` without secrets.

## 2. Request lifecycle (API layer)
```mermaid
sequenceDiagram
    participant B as Browser SPA
    participant A as FastAPI
    participant DB as PostgreSQL
    B->>A: GET /api/v1/organizations/{org}/tickets/{id} (Bearer)
    A->>A: verify JWT (sig, exp) gives user_id and sid
    A->>A: contextvar.user = user_id
    A->>DB: BEGIN, hook applies app.current_user_id from contextvar
    A->>DB: session sid active? user active?
    A->>DB: membership WHERE org={org} AND user_id=user AND status='active'
    alt no active membership
        A-->>B: 404 (same as nonexistent resource, BR-002)
    else member
        A->>A: contextvar.org = org, contextvar.role = role
        A->>DB: hook re-applies app.current_org_id and app.current_role (also on every later BEGIN)
        A->>A: permission check (permission matrix) incl. row rule
        A->>DB: SELECT ... WHERE organization_id = :org AND id = :id (+ row rule)
        DB-->>A: rows (RLS also filters)
        A-->>B: 200 or 404
    end
    A->>DB: COMMIT (settings vanish with the transaction)
```
Rules:
- **R1 Scope source:** `org` in the path only names the target. Authority = the active membership of the authenticated user in that org. Body or query `organization_id` fields are ignored; creation always uses the context org (US-034 AC5, US-012 AC10, US-018 AC4).
- **R2 Portal flows:** `/w/{workspace}` is resolved to an org id by `portal_org_by_workspace`. Registration and join run through definer functions (§3.4) and never set an org context in application code.
- **R3 Repositories** take a `TenantContext` (required argument). There is no repository method without one for tenant-owned tables. Lint rule: no `session.query`/`select()` on tenant models outside repositories.
- **R4 Non-disclosure:** "other tenant", "not found" and "not permitted to see this row" all return the same 404 shape (BR-002). 403 only for role denials on resources the caller can legitimately know exist.
- **R5 Inactive or pending membership:** treated as no membership (NFR-083, BR-004).
- **R6 Platform operator:** no tenant membership, so no tenant data. Health endpoints return no tenant data (US-066).

## 3. Database layer
### 3.1 Composite foreign keys
Every tenant-owned relation uses `(organization_id, x_id) → x(organization_id, id)` (data-model.md §1).

### 3.2 Row-Level Security
- `ENABLE` and `FORCE ROW LEVEL SECURITY` on every tenant-owned table.
- Context helpers (STABLE): `app_current_org()`, `app_current_user()`, `app_current_role()`, `app_current_session()` (DEC-075) = `nullif(current_setting('app.current_…', true), '')::<type>`. Used in every policy and trigger. Unset or emptied → NULL → no rows (F-09).
- Policies:
  | Table | Kind | Command | Expression | Purpose |
  |---|---|---|---|---|
  | all tenant-owned | PERMISSIVE | ALL | `organization_id = app_current_org()` | Base tenant policy |
  | memberships | PERMISSIVE | SELECT | `user_id = app_current_user()` | Own memberships before an org context exists (login, chooser, portal) |
  | organizations | PERMISSIVE | SELECT | `id = app_current_org() OR EXISTS (active membership of app_current_user())` | Names for the chooser |
  | ticket_messages | **RESTRICTIVE** | SELECT | `visibility = 'public' OR app_current_role() IN ('owner','admin','agent')` | Internal notes never in a customer context (NFR-016) |
  | memberships | **RESTRICTIVE** | INSERT | `status = 'pending' AND role = 'agent' AND user_id IS NULL` | App role can only create pending agent invitations (F-02a) |
  | invitations | **RESTRICTIVE** | UPDATE | `consumed_at IS NULL` | Consumed invitations frozen |
- RESTRICTIVE policies are AND-ed with the permissive set, so the base policy cannot widen them (F-02a, F-02d).
- Definer functions run as `supportai_definer` (BYPASSRLS), so they work with no tenant context (F-03). Each function scopes its own queries to the org derived from the validated token, workspace name or session.

### 3.3 Context sources and connection-pool safety (F-04, F-06)
**Allowed sources of `app.*` settings (exhaustive):**
| # | Source | Sets | Precondition | Code location |
|---|---|---|---|---|
| C1 | Authentication dependency | `app.current_user_id` and `app.current_session_id` (DEC-075) (via contextvar) | JWT valid and `auth_sessions` row active, user active | `dependencies.auth` |
| C2 | TenantContext resolver | `app.current_org_id`, `app.current_role` (via contextvar) | An **active** membership of the C1 user in the path org | `dependencies.tenant` |
| C3 | Job runner (`supportai_worker` connection) | `app.current_org_id` from the job row, `app.current_role = 'system'` | Job row claimed, org exists | `platform.jobs.runner` |
- Only `db.tenant_context` (the SQLAlchemy `after_begin` hook) calls `set_config`, applying whatever C1/C2/C3 stored in the request- or job-scoped contextvar. It runs on **every** transaction begin, so a mid-request commit does not lose the context (F-06(3)).
- **No other code path may set tenant context.** Pre-membership flows (customer registration, join, org creation, invitation lookup, code verification, invited signup, existing-account accept, password reset, portal lookup) run inside definer functions with no org context.
- CI lint: the strings `set_config(` and `app.current_` appear only in `db.tenant_context` and the policy migrations; a test asserts it.
- `set_config(name, value, is_local => true)` only. PostgreSQL discards it at COMMIT/ROLLBACK, so a pooled connection never carries it. Session-level `SET` is forbidden (lint).
- The worker role's grants limit what C3 can touch: only `knowledge_articles` (index columns), `knowledge_chunks`, `jobs`, `worker_heartbeats`, `users` (SELECT). So a job context is not a whole-org context (F-04 jobs).
- Test: borrow a connection after a request for A, start a transaction without setting context, `SELECT count(*)` on tickets → 0. Pool-exhaustion test: ADR-005.

### 3.4 Roles, grants and definer functions
Roles: ADR-013 table (`supportai_owner`, `supportai_definer` NOLOGIN BYPASSRLS, `supportai_app`, `supportai_worker`).

#### 3.4a No RLS bypass for the application roles (user requirement DEC-073(2))
`supportai_app` and `supportai_worker` must not be able to bypass RLS through table ownership or elevated privileges:
| Rule | Check (CI, post-restore, and startup self-check that fails readiness) |
|---|---|
| Owns no table, view, sequence, function, type or schema; is not the database owner | No `pg_shdepend` rows with `deptype = 'o'` for the role; `pg_database.datdba` is not the role |
| NOSUPERUSER, NOBYPASSRLS, NOCREATEROLE, NOCREATEDB, NOREPLICATION | `pg_roles` attributes |
| Not a member (directly or through other roles) of `supportai_owner`, `supportai_definer`, any SUPERUSER or BYPASSRLS role, or `pg_read_all_data`, `pg_write_all_data`, `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program` | Recursive `pg_auth_members`; `SET ROLE` to owner or definer fails |
| No CREATE on the database or schema `public`; no TRUNCATE (not subject to RLS), TRIGGER or REFERENCES on any table | `has_database_privilege`, `has_schema_privilege`, `has_table_privilege` |
| RLS enabled and forced on every tenant-owned table; no policy that applies to these roles with the expression `true` | `pg_class.relrowsecurity`, `relforcerowsecurity`; `pg_policies` |

The bootstrap creates both roles with these attributes, and the first migration revokes CREATE on `public` from PUBLIC. The API and the worker each run the self-check for their own role (`current_user`) at startup and report not-ready if it fails.

Column-level grants for `supportai_app` (F-12):
| Table | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| users | all columns | — | `name, failed_login_count, locked_until, updated_at` | — |
| auth_sessions | all | yes | `last_used_at, idle_expires_at, refresh_token_hash, previous_token_hash, revoked_at, revoked_reason` | — |
| memberships | all | **columns** `organization_id, invited_email, invited_name, role, status, created_by_membership_id` only (plus RESTRICTIVE policy: pending agent, `user_id IS NULL`) | `role, status, activated_at, deactivated_at, updated_at` | — |
| invitations | all except `token_hash` | **columns** `organization_id, membership_id, token_hash, created_by_membership_id` only (R-01); `created_at`/`expires_at` from defaults, all verification/acceptance/lifecycle columns NULL | `revoked_at, superseded_at`, **set-once** (NULL → value only, R-05) | — |
| invitation_verification_codes, password_reset_tokens | — | — | — | — |
| audit_logs, ticket_history, ticket_messages | yes | yes | — | — |
| other tenant tables | yes | yes | as needed by services | categories (trigger-guarded), knowledge_articles |

**`invitations` guard trigger (R-01, R-05; BEFORE INSERT OR UPDATE, belt to the column grants):** unless `current_user = 'supportai_definer'`, it (a) rejects an INSERT with any non-null `email_verified_at`, `accepted_by_user_id`, `consumed_at`, `revoked_at`, `superseded_at`, (b) forces `created_at = now()` and `expires_at = created_at + interval '72 hours'` (NFR-094), and (c) on UPDATE rejects any change to a column other than `revoked_at`/`superseded_at` and any change of those two once non-null. Column-grant review for every other plain INSERT grant: `memberships` limited as above; `auth_sessions` is the RSK-035 residual; `jobs` INSERT lets the app enqueue a code send, but the code goes only to `invited_email` and is issued by the worker.

**Function privileges (R-02):** PostgreSQL grants EXECUTE on new functions to `PUBLIC` by default. The first migration therefore runs `ALTER DEFAULT PRIVILEGES FOR ROLE supportai_owner, supportai_definer REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`, then `REVOKE ALL ON FUNCTION … FROM PUBLIC` for every definer and trigger function, then `GRANT EXECUTE` exactly per the "Callable by" column below (app = `supportai_app`; worker only = `supportai_worker`). Only the STABLE context helpers stay executable by PUBLIC.

Definer functions (owner `supportai_definer`, fixed `search_path`, raw secrets hashed inside).

**Self-validation contract (user requirement DEC-073(3), DEC-075).** Every function below checks authorization and tenant context **itself**. It never relies on being reached through a particular route, service, job or grant:
- **V1 caller role:** `session_user` must be one of the roles in "Callable by", otherwise the function raises. This repeats the GRANT inside the function.
- **V2 caller identity (session-trusting functions, marked S):** `app_current_user()` and `app_current_session()` must both be set. The session must be an `auth_sessions` row of that user that is not revoked and is within its idle and absolute expiry. The user must be active.
- **V3 tenant from validated data only:** the organization comes from the token row, the workspace name or the caller's own membership. Functions never read `app_current_org()`/`app_current_role()` and never accept an org id or user id as a trusted argument.
- **V4 membership and role state:** re-checked inside every function (column "Checks").
- **V5 secrets and state:** tokens and codes must be open (not consumed, revoked, superseded, invalidated or expired) and the code purpose must match. `issue_*` functions derive the recipient and the purpose from the database.
- **V6 credential input:** password hashes must be Argon2id PHC strings with at least the NFR-102 parameters (m ≥ 19456, t ≥ 2, p ≥ 1).

Review result for v1.0 (item 3(c) of DEC-073): every function was checked against V1–V6. The changes are marked **(DEC-075)** in the table.

| Function | Callable by | Caller identity / anonymous by design | Tenant scope source | Checks (membership, role, state) | Writes |
|---|---|---|---|---|---|
| `portal_org_by_workspace(name)` | app | Anonymous by design (public portal, P-11) | workspace name | V1 (DEC-075); org `active` | — (returns id and name only) |
| `find_invitation(raw_token)` | app | Anonymous by design (token holder) | token row | V1 (DEC-075); token hash matches; not consumed, revoked, superseded or expired; membership still `pending` (DEC-075) | — (returns invitation id, org name, path `new_account` or `existing_account`; never the code or the email) |
| `create_account(email, name, hash)` | app | Anonymous by design (owner signup) | none (global) | V1, V6 (DEC-075); email normalised (trimmed, lower-case) and ≤ 254; unique email, so an existing email fails (BR-140) | INSERT `users` (`email_verified_at` NULL) |
| `register_customer(workspace, email, name, hash)` | app | Anonymous by design (customer registration) | workspace name | V1, V6 (DEC-075); org active; email unused; role fixed to `customer` inside the function | INSERT user + active customer membership, audit |
| `create_organization(name, workspace)` | app | **S** — V2 (DEC-075: active session check added) | new org created inside | V1 (DEC-075); owner membership created only for the session user (V4) | INSERT org, counter, owner membership, seed categories, audit |
| `join_workspace(workspace)` | app | **S** — V2 (DEC-075) | workspace name | V1 (DEC-075); org active (DEC-075); the session user has no membership in the org (never reactivates, BR-142); role fixed to `customer` | INSERT active customer membership for the session user only, audit |
| `verify_invitation_code(raw_token, code_hmac)` | app | Anonymous by design (new-account path; proof = token + emailed code) | token row | V1 (DEC-075); invitation open and unexpired, membership pending; open code row with `purpose = 'new_account'` (DEC-075); attempts < 5; HMAC equal | sets `invitations.email_verified_at` or increments attempts; the 5th failure sets `invalidated_at` (F-20) |
| `complete_invited_signup(raw_token, name, hash)` | app | Anonymous by design (proof = token + code verified earlier) | token row | V1, V6 (DEC-075); invitation verified, not consumed, revoked, superseded or expired (DEC-075: the last three made explicit); membership pending; `invited_email` has no account; no same-org membership appeared since issue (BR-160) | INSERT user with `email_verified_at = now()`, set membership `user_id` + `active`, consume invitation, audit |
| `verify_account_email(raw_token, code_hmac)` | app | **S** — V2 (DEC-075) | token row | V1 (DEC-075); invitation open and unexpired, membership pending; session user's email = `invited_email`; open code row with `purpose = 'existing_account'` (DEC-075); attempts < 5; HMAC equal | sets `users.email_verified_at` (only if NULL); same attempt handling |
| `accept_invitation(raw_token)` | app | **S** — V2 (DEC-075) | token row | V1 (DEC-075); invitation not consumed, revoked, superseded or expired (DEC-075: previously implied only); membership pending and role `agent`; session user's email = `invited_email` AND `email_verified_at IS NOT NULL` (DEC-057, BR-159); the account has no membership in the org (BR-160) | set membership `user_id` + `active`, consume, `accepted_by_user_id`, audit. Never touches credentials (BR-140) |
| `reset_password(raw_token, new_hash)` | app | Anonymous by design (proof = worker-issued reset token) | none (global; acts only on the token's user) | V1, V6 (DEC-075); reset token open (not consumed or invalidated) and unexpired | `password_hash`, `password_changed_at`, `email_verified_at = coalesce(…, now())` (DEC-057), revoke all sessions, consume; clears the soft lock (DEC-051, approved) |
| `change_own_password(new_hash)` | app | **S** — V2 (DEC-075) | none (global; session user only) | V1, V6 (DEC-075); acts only on the session user's row; never accepts a user id. **Known limit:** the current-password check happens in the application, because the DB cannot run Argon2id (RSK-035) | `password_hash`, `password_changed_at`, revoke the user's other sessions |
| `issue_reset_token(email, token_hash)` | **worker only** | Worker by role (V1, DEC-075) | none (global) | **DEC-075: signature changed from `(user_id, …)`.** Looks up the account by normalised email itself; no account → returns nothing; NFR-096 3/hour inside | INSERT token, invalidate older; **returns the stored email as the only allowed recipient** |
| `issue_invitation_code(invitation_id, code_hmac)` | **worker only** | Worker by role (V1, DEC-075) | invitation row | Invitation open and unexpired, membership pending; 3 sends/hour inside; **purpose worked out inside** from whether an account with `invited_email` exists (DEC-075) | INSERT code, invalidate older; **returns `invited_email` as the only allowed recipient** (DEC-075) |

The worker sends emails only to the address returned by `issue_*`, never to an address from the job payload (DEC-075). This also closes a path where a job row written by app-role SQL could redirect a code or link. All trigger functions are SECURITY INVOKER. CI checks that the set of SECURITY DEFINER functions (`pg_proc.prosecdef`) equals this table.

T-DL notes (corrected v0.3, R-04): under T-DL the **raw invitation token is not a secret the adversary lacks**, because app-role SQL can create its own invitation with a token hash of its choosing (needed by design: the API generates the link). What protects the invitation rules under T-DL is the **emailed code** (issued only by the worker, stored HMAC unreadable) and the **verified flag** (writable only by code- or reset-checking functions). Reset-token redemption is safe because reset tokens are issued only by the worker. Functions that rely on `app_current_user()` (`create_organization`, `join_workspace`, `verify_account_email`, `accept_invitation`, `change_own_password`) are guarded against bugs only. Consequence: **app-role SQL can make any already-verified account an active agent of any organization** (manufactured invitation + spoofed current user), and can change any password via a minted session (the DEC-075 session check does not stop this, because app-role SQL can also insert an `auth_sessions` row). Residual: RSK-035, accepted by the user under Q-071 (a) **only for the fictional-data demo**, not for production or real data (DEC-073).

### 3.5 DB guards for the DEC-024 / DEC-028 / DEC-057 rules
| Rule | DB guard | Holds under T-DL? |
|---|---|---|
| BR-140 invitation never sets or overwrites an existing credential | No INSERT on `users`, no UPDATE on `password_hash` for the app role; accounts created only by INSERT-only definer functions | Yes |
| BR-141 email alone never associates | Membership INSERT by the app role only for pending agent rows with `user_id IS NULL`; association only via `join_workspace`/`accept_invitation`/`complete_invited_signup` | New accounts: yes (code required). Join and existing-account accept: bug-defense only; the token gives no protection under T-DL, so any verified account can be associated (RSK-035) |
| BR-143 pending is inert | API requires `status='active'`; RLS context only after an active membership | Bug-defense |
| BR-148 admin cannot activate | Status-guard trigger keyed on `current_user = 'supportai_definer'`; activation only inside definer functions that check secrets | Yes for new accounts (code required); for existing verified accounts bug-defense only (RSK-035) |
| BR-149/BR-157 link alone not enough | Code issued only by the worker role (EXECUTE revoked from PUBLIC, R-02); code table unreadable; `invitations.email_verified_at` cannot be inserted or updated by runtime roles (column grants + guard trigger, R-01); `complete_invited_signup` requires the verified state set by `verify_invitation_code` | Yes (after R-01/R-02) |
| BR-160 no invitation for an email with a same-org membership; no conversion | BEFORE INSERT trigger on pending memberships + re-check in accept functions + `UNIQUE (organization_id, user_id)` | Yes (functions re-check) |
| DEC-057 / BR-159 / RSK-033 squatting | `accept_invitation` requires `users.email_verified_at`, writable only by `complete_invited_signup`, `verify_account_email` (code) and `reset_password` (token) | Yes (all setters need a secret) |
| BR-150 token properties | Hash stored; UNIQUE; raw token hashed inside functions; `token_hash` not selectable; expiry forced to 72 h by trigger; revoked/superseded set-once (R-05) | Yes for expiry, single use and revocation; app-role SQL can still create its own token (R-04) |
| BR-156 invitations agents only | CHECK `status <> 'pending' OR role = 'agent'` + RESTRICTIVE INSERT | Yes |
| BR-026/NFR-015 no admin credential change | No function accepts another user's id for a password change | Yes for admin paths; own-change is bug-defense (RSK-035) |

## 4. Tenant-isolation-check (design-level, per resource)
Legend: ✔ = covered by design; evidence = section/ADR. (Code-level evidence follows in Phase 6.)

| Resource | 1 Scope source | 2 Queries filtered | 3 Composite refs | 4 Role scope | 5 Internal-note visibility | 6 Inactive denied | 7 Non-disclosure | 8 Side channels |
|---|---|---|---|---|---|---|---|---|
| memberships / members list | ✔ R1 | ✔ RLS + repo | ✔ | ✔ owner/admin only (P-16) | n/a | ✔ R5 | ✔ R4 | ✔ no other-org memberships shown (S4) |
| invitations / codes | ✔ definer functions only | ✔ | ✔ | ✔ P-14/15; code never returned; code table unreadable | n/a | ✔ | ✔ invalid/expired/used same response | ✔ code only to bound email; not logged |
| tickets | ✔ | ✔ | ✔ customer, assignee, category, conversation | ✔ own / assigned+unassigned / all | n/a | ✔ | ✔ | ✔ search scoped (US-040) |
| ticket_messages | ✔ | ✔ | ✔ | ✔ | ✔ RESTRICTIVE RLS + API filter + counts | ✔ | ✔ note id → 404 for customer | ✔ notifications carry no bodies |
| ticket_history | ✔ | ✔ | ✔ | ✔ customer sees `customer_visible` only | ✔ | ✔ | ✔ | ✔ |
| conversations / messages | ✔ | ✔ | ✔ | ✔ customer own; staff only via accessible ticket (BR-063) | ✔ no notes in AI context | ✔ | ✔ | ✔ AI prompt contains only own conversation |
| knowledge articles / chunks / retrieval | ✔ | ✔ org + published + indexed version in query + RLS | ✔ | ✔ admin manage; customer indirect only | n/a | ✔ | ✔ | ✔ sources only own org; deleted → never cited |
| categories | ✔ | ✔ | ✔ | ✔ manage owner/admin; read all members | n/a | ✔ | ✔ | — |
| feedback | ✔ | ✔ | ✔ | ✔ customer own; aggregates to admins | n/a | ✔ | ✔ | ✔ no comment screen |
| notifications | ✔ | ✔ + recipient | ✔ | ✔ recipient only | ✔ payload has no bodies | ✔ recipients must be active (BR-091) | ✔ | ✔ |
| analytics | ✔ | ✔ every aggregate `WHERE organization_id` + RLS | n/a | ✔ owner/admin | ✔ counts exclude internal | ✔ | ✔ | ✔ |
| audit_logs / ai_usage_logs | ✔ written in context | ✔ | ✔ | no read API | n/a | n/a | n/a | ✔ no secrets |
| users / sessions / reset tokens (global) | ✔ own user only | ✔ by user id | n/a | ✔ no tenant role reads other users except member name/email in own org (repository rule; F-12 residual: `users` has no RLS) | n/a | ✔ session/user active check | ✔ reset response identical | ✔ HMAC emails in security_events |
| jobs / worker_heartbeats (platform) | ✔ C3 only | ✔ org from job row | n/a | worker role grants | n/a | n/a | n/a | ✔ payload has no secrets |
| files | n/a: originals not kept, no download (BR-084) | | | | | | | |

**Design verdict:** all eight checks are addressed for every resource type. The DEC-024/028/057 guards hold under T-DL except for the residual listed in ADR-013 (RSK-035; accepted under Q-071 (a) for the fictional-data demo only). Any implementation deviation is a blocker (skill rule).

## 5. Cross-tenant test strategy (PRD §17.3, NFR-005, NFR-084)
1. **Fixture:** organizations A and B, each with owner, admin, two agents, two customers, tickets in every status, public and internal messages, conversations (active, escalated, resolved), published, draft and archived articles with chunks, categories, notifications, feedback, pending invitations, one unverified and one verified existing account, and one shared-person account (Option A) with memberships in both.
2. **API suite (generated per endpoint from the OpenAPI spec):** for every route with `{organization_id}` and resource ids, as each role of A: (a) B's org id in the path; (b) A's org with B's resource id; (c) B's ids in body/query fields. Expect 404 or ignore, no B data in the body, no change in B (DB snapshot). Also: inactive and pending membership → 404; customer cannot see internal notes anywhere; agent cannot see another agent's ticket. **Squatting (DEC-057):** sign up as owner with the invited email, log in, open the link, try to accept → refused until the email is verified by code (sent to the invited address) or by reset.
3. **Data-layer suite (NFR-084, written to the T-DL definition, ASM-022). Mandatory per user requirement DEC-073(1): RLS and every DB guard are tested against cross-tenant access directly at the database, not only through the API. This is a CI gate for any change to migrations, policies, grants, triggers or definer functions, and it runs after every restore.** Connect as `supportai_app`, with no context, A's context, A's context with a customer role, and with `app.current_user_id` spoofed to the invitee:
   - SELECT/UPDATE/DELETE on B rows (bug-model);
   - INSERT rows referencing B ids (composite FK failure);
   - INSERT active, customer or owner membership; INSERT pending with `user_id` (F-02a);
   - UPDATE `memberships.user_id`; UPDATE pending→active (F-02b);
   - UPDATE invitation verification/acceptance columns; any access to code and reset-token tables; SELECT `token_hash` (F-02c);
   - INSERT an invitation with each of `email_verified_at`, `accepted_by_user_id`, `consumed_at`, `revoked_at`, `superseded_at` set, or with a custom `expires_at` → denied or overridden (R-01); then `complete_invited_signup` on an invitation never verified by a code → refused;
   - UPDATE `revoked_at`/`superseded_at` back to NULL or to a new value → rejected (R-05);
   - `pg_proc.proacl` assertion: no SECURITY DEFINER function executable by PUBLIC; `issue_*` executable only by `supportai_worker`; EXECUTE of `issue_reset_token` then `reset_password` by `supportai_app` → permission denied (R-02);
   - `pg_auth_members` assertion: `supportai_app` and `supportai_worker` have no direct or transitive membership in `supportai_definer` or `supportai_owner`; `SET ROLE supportai_definer` from either fails (R-03; also run post-restore);
   - customer role reads internal messages → zero rows (F-02d);
   - UPDATE `users.password_hash` / `email_verified_at`; INSERT into `users` (denied);
   - EXECUTE `issue_reset_token` / `issue_invitation_code` (denied);
   - call `accept_invitation` for an unverified account (refused), `complete_invited_signup` before code verification (refused), `verify_invitation_code` with a wrong HMAC 5 times (code invalidated);
   - every definer function works with no tenant context (F-03);
   - **no-bypass checks (DEC-073(2), §3.4a):** every row of the §3.4a table, for both `supportai_app` and `supportai_worker`, including attempts to `TRUNCATE` a tenant table, to `CREATE TABLE`/`CREATE FUNCTION` in `public`, and to `ALTER TABLE … DISABLE/NO FORCE ROW LEVEL SECURITY` or `DROP POLICY` (all denied);
   - **definer self-validation (DEC-073(3), DEC-075), per function:** V2 functions called with `app.current_user_id` but no `app.current_session_id`, with a revoked, idle-expired or absolute-expired session, with another user's session, or for an inactive user → refused; V3 functions called with `app.current_org_id`/`app.current_role` set to B or `owner` → result unchanged (scope comes only from the token, workspace or session); V5 `accept_invitation`, `complete_invited_signup` and `verify_account_email` on a revoked, superseded or expired invitation → refused; a `new_account` code used in `verify_account_email` and an `existing_account` code used in `verify_invitation_code` → refused; `join_workspace` on a suspended org → refused; `issue_reset_token`/`issue_invitation_code` return only the stored address, and a job payload with another address sends nothing to that address; V6 hashes that are plain, bcrypt or Argon2id below m=19456/t=2/p=1 → rejected; `pg_proc.prosecdef` set equals §3.4.
   Residual cases (session minting, RSK-035) are listed as known, not asserted as passing.
4. **Retrieval suite:** same-topic articles in A and B; A's queries never return B chunks; draft/archived/edited-but-not-reindexed never returned (US-033).
5. **Pool-leak and pool-exhaustion tests:** §3.3 and ADR-005.
6. **Anti-lockout tests (NFR-108):** see ADR-016 Verification.
7. **Concurrency tests (F-11):** last-category delete race, mutual owner demotion, assignment vs deactivation sweep, stale indexing finalisation.
8. **Post-restore check:** suite 3, the role/grant assertions and the §3.4a no-bypass checks run after any restore (deployment-topology.md §6).
9. CI gate: suites 2–5 and 7 run on every change touching tenant data; the `tenant-isolation-check` review record cites them. A failure of suite 3 or of the §3.4a checks blocks the merge and the release.
10. **Development-only cookie exception (DEC-073(4), DEC-067):** a startup test proves that `COOKIE_SECURE=false` with any `APP_ENV` other than `development` stops the process (security.md §4).

## Assumptions (ASM-IDs)
ASM-020 (single instance), ASM-021, ASM-022 (T-DL definition, now stated in ADR-013).

## Risks (RSK-IDs)
RSK-001, RSK-023, RSK-024, RSK-026, RSK-031, RSK-033, RSK-035, RSK-036.

## Open questions (Q-IDs)
All answered by DEC-073: Q-061 and Q-072 approved; Q-071 option (a), fictional-data demo only; Q-049 option A (shared-person fixture active). Open: user acknowledgement of DEC-075 (definer self-validation, strengthening only).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | TL F-02..F-06, F-09, F-11, F-12, F-20 and DEC-057: RESTRICTIVE policies; context helpers; exhaustive context sources C1–C3 with lint; column grants; definer function table (raw tokens, `supportai_definer`, worker-only issuance); DEC-057 guard; T-DL column in §3.5; tests per F-02 item, squatting, concurrency, post-restore. Mermaid diagram fixed (no ";" in messages, Coordinator request) | Solution Architect |
| 0.3 | 2026-12-26 | TL re-review: R-01 column-level INSERT grants on invitations/memberships + invitations guard trigger; R-02 REVOKE EXECUTE FROM PUBLIC and explicit grants; R-03 role-membership assertion; R-04 T-DL wording corrected (token is not a secret under T-DL; verified accounts can be associated); R-05 set-once revoked/superseded; tests added (DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073. Fictional-data-only restriction. User requirements: (1) data-layer cross-tenant suite made a mandatory CI and post-restore gate; (2) new §3.4a no-RLS-bypass rules with checks; (3) definer self-validation contract V1–V6 and per-function review (DEC-075: `app_current_session()` and C1 session id, caller-role check, explicit invitation-state checks, code purpose binding, `issue_reset_token(email, …)`, recipient returned by `issue_*`, Argon2id hash check, prosecdef set check); (4) cookie startup test. Q-049/Q-061/Q-071/Q-072 answers recorded | Solution Architect |
