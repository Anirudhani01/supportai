---
title: "ADR-013: Tenant isolation — app-layer scoping, composite FKs, PostgreSQL RLS and DB-level credential/membership guards"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-050 as revised by DEC-062 and DEC-072; Q-061, Q-072 approved; Q-071 option (a) accepted for the fictional-data demo only). Definer-function self-validation (DEC-075) awaits the user's acknowledgement
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1, v0.2 re-review), DevOps (v0.1)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.3, §5.4, §12.2, §17.3, NFR-005, NFR-015, NFR-016, NFR-080..086, BR-001..004, BR-140..158, BR-145, DEC-024, DEC-026, DEC-028, DEC-050, DEC-057, DEC-062, DEC-063, DEC-072, DEC-073, DEC-075, ASM-022, RSK-001, RSK-023, RSK-026, RSK-031, RSK-033, RSK-035, RSK-036, TL review F-02..F-05, F-09, F-12]
---

# ADR-013: Tenant isolation strategy

> **Fictional test data only (DEC-073, Q-071, RSK-035).** The user accepted the data-layer residual described below **only for the controlled demo that uses fictional test data**. This design is **not suitable for production use or for real customer data**. Before any production use or any real data, all of these must be done:
> 1. Close or reduce the T-DL residual with Q-071 option (b) (a dedicated `supportai_auth` DB role that alone can run the five current-user-trusting functions and write `auth_sessions`) or an equivalent control, then re-run the data-layer suite.
> 2. Review the security baseline against OWASP ASVS 5.0 and NIST SP 800-63B rev. 4 (Q-064, DEC-074).
> 3. Complete the external verification of every UNVERIFIED fact (DEC-056, RSK-028), including the PostgreSQL behaviours this ADR relies on.
> 4. Have a retention policy in place (NFR-024, Q-008) and run `WORKER_MODE=separate` (DEC-072).

## Context
PRD §5.4 asks for shared tables with `organization_id`, a tenant from verified membership, composite constraints, and RLS to be *considered*. DEC-024/026 and BR-145/NFR-084 go further: the association, invitation and credential rules (BR-140..BR-157) must also hold at the **database authorization layer**, so that "a direct data-layer attempt that skips application code" fails. App-layer checks alone cannot meet that.

The v0.1 design was found not to hold under PostgreSQL semantics (Tech Lead review F-02..F-05): permissive policies are OR-combined, FORCE RLS also binds the table owner (so owner-owned SECURITY DEFINER functions saw no rows), several pre-membership flows would have set a whole-org context, and guards trusted `app.current_user_id`, which any app-role SQL can set. v0.2 fixes each point and states the threat model explicitly.

## Threat model for "direct data-layer attempt" (T-DL, ASM-022)
**Adversary:** can run arbitrary SQL over a connection authenticated as the API runtime role `supportai_app` (for example SQL injection, a buggy repository, or a misused console). They can set any `app.*` setting (GUC). They do **not** hold: raw invitation or reset tokens, verification codes, refresh tokens, the server keys (`SECRET_KEY`, `HMAC_KEY`), or the credentials of any other DB role (`supportai_owner`, `supportai_worker`, superuser).

| Guarantee under T-DL | Mechanism | Rules |
|---|---|---|
| G1 An invitation link holder (or any app-role SQL, even one that creates its own invitation and token) cannot activate a **new** agent account without the emailed code | Codes are issued only by `supportai_worker` (EXECUTE revoked from PUBLIC and not granted to `supportai_app`, R-02). The code table has no privileges for `supportai_app`. `invitations.email_verified_at` cannot be inserted or updated by runtime roles (column grants + guard trigger, R-01). Activation is possible only inside `complete_invited_signup(raw_token, …)`, which requires the invitation to be verified by `verify_invitation_code(raw_token, code_hmac)` | BR-148, BR-149, BR-157, NFR-086 |
| G2 No invitation, registration or join path creates a second credential for an existing email or modifies an existing one | No INSERT on `users` and no UPDATE on `users.password_hash`/`email`/`email_verified_at` for `supportai_app`. Accounts are created only by definer functions that INSERT (unique email, so an existing email fails) | BR-140, DEC-024(1) |
| G3 `supportai_app` cannot flip a pending membership to active, insert an active staff membership, or repoint `memberships.user_id` | RESTRICTIVE INSERT policy (pending agent rows only), no UPDATE grant on `user_id`, and a status-guard trigger keyed on `current_user` (not on a GUC) | BR-141, BR-143, BR-148 |
| G4 Verification and acceptance state cannot be written by `supportai_app` | No INSERT or UPDATE grant on `invitations.email_verified_at/accepted_by_user_id/consumed_at` (R-01), guard trigger; revoked/superseded set-once (R-05); no privileges on `invitation_verification_codes` or `password_reset_tokens`; secrets are checked inside definer functions that take the **raw** token and hash it internally | BR-149, BR-150, BR-157, DEC-057 |
| G5 A password can be **reset** only with a valid raw reset token | `reset_password(raw_token, new_hash)`; reset tokens issued only by `supportai_worker` (EXECUTE revoked from PUBLIC, R-02). Note: own password **change** is not covered (RSK-035) | BR-025, NFR-095 |
| G6 Audit and history are append-only | INSERT/SELECT grants only + trigger | DEC-054 |

**Not guaranteed under T-DL (bug-defense only).** These protections stop application mistakes, not an adversary with arbitrary app-role SQL:
- Tenant row isolation and internal-note visibility: both use `app.current_org_id`/`app.current_role`, which the adversary can set. NFR-084 does not require these under T-DL (it covers DEC-024/028 rules). NFR-005/NFR-016 are met as defense in depth against bugs.
- Steps whose proof is "the holder is logged in" (join, existing-account accept, own password change, organization creation). The database cannot verify an Argon2id password, so it must trust the application's authentication. An adversary who can INSERT an `auth_sessions` row or set `app.current_user_id` can act as any user in these steps. The raw invitation token is no obstacle under T-DL, because app-role SQL can create its own invitation (R-04). Consequences: any **already-verified** account can be made an active agent of any organization, and any password can be changed through `change_own_password`. Recorded as **RSK-035**. The user chose **Q-071 option (a)** (DEC-073): the residual is accepted **only for the controlled demo with fictional test data**. It is not accepted for production or real customer data (see the box at the top). DEC-075 narrows the bug-defense gap further: these functions now validate an active session row, not only `app.current_user_id`.
- **Scope of T-DL (R-06):** T-DL is **SQL-level** access only. In `WORKER_MODE=embedded` (local default) the API process also holds `DATABASE_URL_WORKER`; anyone with shell or console access to the API container gets the worker credentials and so can issue codes and reset tokens, defeating G1 and G5. Accepted as a local-demo residual on RSK-035; **any non-local deployment must use `WORKER_MODE=separate`** with the worker DSN only in the worker container (DEC-072, approved by DEC-073).

## Decision
Four layers (details in tenant-isolation.md):

1. **App layer (primary):** each request resolves `TenantContext(org_id, membership_id, role)` from the path organization plus the authenticated user's **active** membership in it. A request field never grants tenant scope. Repositories require a TenantContext and add `organization_id` to every statement. Role and row rules come from the permission matrix in the service layer.

2. **Composite foreign keys:** every tenant-owned table has `UNIQUE (organization_id, id)`. Every reference between tenant-owned rows is `FOREIGN KEY (organization_id, x_id) REFERENCES x (organization_id, id)`.

3. **RLS:** `ENABLE` and `FORCE ROW LEVEL SECURITY` on every tenant-owned table.
   - **Context helpers** (STABLE SQL functions, used in every policy and trigger, F-09): `app_current_org()`, `app_current_user()`, `app_current_role()` and (DEC-075) `app_current_session()`, each `nullif(current_setting('app.current_…', true), '')::<type>`. An unset or emptied setting yields NULL, so access is denied rather than raising an error.
   - **Base policy** (PERMISSIVE, all commands, to `supportai_app` and `supportai_worker`): `organization_id = app_current_org()`.
   - **Extra PERMISSIVE SELECT policies** (widen reads only): `memberships` where `user_id = app_current_user()` (own memberships for login and chooser); `organizations` where an active membership of `app_current_user()` exists (names for the chooser).
   - **RESTRICTIVE policies** (AND-combined with the permissive ones, F-02):
     - `ticket_messages` FOR SELECT: `visibility = 'public' OR app_current_role() IN ('owner','admin','agent')` (NFR-016).
     - `memberships` FOR INSERT: `WITH CHECK (status = 'pending' AND role = 'agent' AND user_id IS NULL)`. Every other membership insert (owner row, customer registration, join, invitation activation) is done only by definer functions, which bypass RLS.
     - `invitations` FOR UPDATE: `USING (consumed_at IS NULL)` so consumed invitations are frozen for the app role.
   - Context is set **per transaction** with `set_config(name, value, true)` (pool-safe). Allowed context sources are listed in tenant-isolation.md §3.3 (F-04): the request TenantContext hook and the job runner, nothing else.

4. **DB guards for DEC-024/028/057 (F-02, F-05):**
   - (a) **Column-level grants** (F-12). `supportai_app` on `users`: SELECT; UPDATE only `name`, `failed_login_count`, `locked_until`, `updated_at`; no INSERT, no DELETE. On `memberships`: UPDATE only `role`, `status`, `activated_at`, `deactivated_at`, `updated_at` (never `user_id`, `invited_email`, `organization_id`). INSERT on `memberships` only for columns `organization_id, invited_email, invited_name, role, status, created_by_membership_id`. On `invitations`: SELECT on all columns except `token_hash`; **INSERT only for columns `organization_id, membership_id, token_hash, created_by_membership_id`** (R-01; `created_at`/`expires_at` from defaults); UPDATE only `revoked_at`, `superseded_at`, set-once (R-05). No privileges on `invitation_verification_codes` and `password_reset_tokens`.
   - (a2) **`invitations` guard trigger** (R-01, R-05), BEFORE INSERT OR UPDATE, belt to the grants: unless `current_user = 'supportai_definer'`, rejects any non-null verification, acceptance or lifecycle column on INSERT, forces `expires_at = created_at + 72 h` (NFR-094), and on UPDATE allows only NULL → value on `revoked_at`/`superseded_at`.
   - (a3) **Function privileges** (R-02): `ALTER DEFAULT PRIVILEGES FOR ROLE supportai_owner, supportai_definer REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`; `REVOKE ALL ON FUNCTION … FROM PUBLIC` for every definer and trigger function; then `GRANT EXECUTE` only per tenant-isolation.md §3.4 ("Callable by"). Without this, PostgreSQL's default PUBLIC EXECUTE would let `supportai_app` call `issue_reset_token` and take over any account. Only the context helpers stay PUBLIC.
   - (b) **Status-guard trigger on `memberships`** (BEFORE UPDATE): rejects `pending → active` and any change to `user_id` unless `current_user = 'supportai_definer'` (that is, inside a definer function). Inside a SECURITY DEFINER function `current_user` is the function owner, so this check does not depend on a GUC. `user_id` is immutable once non-null, even for the definer. Role guard (customer ↔ staff rejected, BR-032) and last-owner guard (BR-006, with `SELECT … FOR UPDATE` on the `organizations` row, F-11) stay.
   - (c) **SECURITY DEFINER functions** with `SET search_path = pg_catalog, public` and schema-qualified references, owned by `supportai_definer`. Functions that redeem a secret take the **raw** token and hash it inside (`digest(raw, 'sha256')`), so reading a stored hash gives nothing. Codes are compared as HMACs computed by the application with `HMAC_KEY` (the stored HMAC is unreadable to `supportai_app`). The full list, with callers and checks, is in tenant-isolation.md §3.4.
   - (c2) **Self-validation contract for every SECURITY DEFINER function** (user requirement DEC-073(3); design change DEC-075). Each function checks authorization and tenant context **itself**. It must never rely on being reached through a particular API route, service method, job type or grant alone:
     - **V1 Caller role.** The function checks that `session_user` is one of its allowed caller roles. These are the same roles as its EXECUTE grant: `supportai_app` for API functions, `supportai_worker` for `issue_*`. If not, it raises. This is a second check on top of the grant.
     - **V2 Caller identity.** A function that acts for a logged-in user (`create_organization`, `join_workspace`, `verify_account_email`, `accept_invitation`, `change_own_password`) needs both `app_current_user()` and the new `app_current_session()` to be set. The session must be an `auth_sessions` row of that user that is not revoked and not past its idle or absolute expiry, and the user must be active. The `app.current_session_id` value is set only by context source C1. Under T-DL this is still bug-defense only (RSK-035, accepted for the fictional-data demo).
     - **V3 Tenant context from validated data only.** The organization comes from the validated token row, the workspace name or the user's own membership. Functions never read `app_current_org()` or `app_current_role()`, and never take an organization id or user id as a trusted argument. Where it matters, the function checks that the organization is active.
     - **V4 Membership and role state.** Each function re-checks the membership state it relies on: the pending agent membership of the invitation, "no membership yet" for join and registration, and the BR-160 same-org conflict. It also re-checks the role it creates (customer for join and registration, agent for invitations, owner only in `create_organization`). Each function writes only the caller's own rows, or the rows bound to the validated token.
     - **V5 Secret and state checks.** A function that redeems a token or code checks that it is open: not consumed, revoked, superseded, invalidated or expired. It also checks that the code's `purpose` matches the function. `issue_*` functions take the target from the database, not from the caller: `issue_reset_token(email, token_hash)` looks the user up by email and returns the stored email as the recipient, and `issue_invitation_code(invitation_id, code_hmac)` returns `invited_email` and works out the purpose itself. The worker sends only to the address the function returns.
     - **V6 Credential input.** A function that stores a password hash rejects anything that is not an Argon2id PHC string with at least the NFR-102 parameters (m ≥ 19456, t ≥ 2, p ≥ 1).
     - **Known limit (stated plainly):** `change_own_password` cannot check the current password inside the database, because PostgreSQL cannot run Argon2id. That proof stays in the application. The function does check the session (V2) and changes only the session user's own row. This is part of RSK-035.
     - Every trigger function is SECURITY INVOKER. The set of SECURITY DEFINER functions must equal the reviewed list in tenant-isolation.md §3.4, and CI checks this.
   - (d) `audit_logs` and `ticket_history` are INSERT/SELECT only, plus a trigger rejecting UPDATE/DELETE.

**Roles (F-03):**
| Role | Attributes | Owns / does |
|---|---|---|
| `supportai_owner` | LOGIN, NOSUPERUSER, NOBYPASSRLS | Owns tables. Runs Alembic. Member of `supportai_definer` (so migrations can assign function ownership). Data migrations that must read across tenants use `SET LOCAL ROLE supportai_definer` and are reviewed under tenant-isolation-check |
| `supportai_definer` | **NOLOGIN, BYPASSRLS** | Owns only the SECURITY DEFINER functions. Has only the table privileges those functions need. Needed because FORCE RLS also binds the table owner, so owner-owned functions would see no rows in global flows |
| `supportai_app` | LOGIN, NOSUPERUSER, NOBYPASSRLS, not owner | API runtime. Column-restricted privileges as above. EXECUTE on the API-callable functions only |
| `supportai_worker` | LOGIN, NOSUPERUSER, NOBYPASSRLS, not owner | Job runner (separate or embedded mode). Privileges only for the tables jobs need (`jobs`, `worker_heartbeats`, `knowledge_articles` index columns, `knowledge_chunks`, `users` SELECT). EXECUTE on the issuance functions `issue_reset_token` and `issue_invitation_code`, which `supportai_app` cannot call |

**No RLS bypass for the runtime roles (user requirement DEC-073(2)).** `supportai_app` and `supportai_worker` must never be able to bypass RLS through table ownership or elevated privileges. Concretely, each of them:
- owns no object: no table, view, sequence, function, type or schema, and is not the database owner;
- is NOSUPERUSER, NOBYPASSRLS, NOCREATEROLE, NOCREATEDB and NOREPLICATION;
- is not a direct or transitive member of `supportai_owner`, `supportai_definer`, any role with SUPERUSER or BYPASSRLS, or the predefined roles `pg_read_all_data`, `pg_write_all_data`, `pg_read_server_files`, `pg_write_server_files`, `pg_execute_server_program`;
- has no CREATE on the database or on schema `public`, and no TRUNCATE, TRIGGER or REFERENCES privilege on any table (TRUNCATE is not subject to RLS);
- has no policy that grants it rows unconditionally (no `USING (true)` policy that applies to it).

In addition, every tenant-owned table has both `relrowsecurity` and `relforcerowsecurity` set to true. These rules are checked in CI, after every restore, and by an API/worker self-check at startup (readiness fails if the process's own role breaks any of them). See Verification.

Creating a BYPASSRLS role needs a superuser. That is done once by the idempotent bootstrap step (deployment-topology.md §2.2). Managed hosts may refuse it (RSK-036); the documented fallback is that each definer function sets a transaction-local `app.current_org_id` derived from the validated token row before querying, with `supportai_definer` then NOBYPASSRLS.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| App-layer scoping + composite FKs only | Simpler | No DB-layer enforcement (BR-145/NFR-084 unmet) | Requirement |
| RLS encoding every role rule (customer own rows, agent assigned) | Maximum DB enforcement | Duplicates the permission matrix in SQL; and still GUC-trusting under T-DL | Tenant + internal-note visibility + credential/membership guards give the highest value |
| Guards keyed on `app.current_user_id` (v0.1) | Simple | Any app-role SQL can set the GUC (F-05) | Replaced by `current_user` checks and secret checks inside definer functions |
| Definer functions owned by `supportai_owner` (v0.1) | One role fewer | FORCE RLS binds the owner, so global flows see no rows (F-03) | Replaced by `supportai_definer` |
| `TO supportai_owner` bypass policies | No BYPASSRLS needed | Weaker: the owner is also the migration login | Kept only as the RSK-036 fallback alternative |
| Dedicated auth DB role (closes RSK-035) | Session minting impossible from non-auth code | Third runtime DSN; more grants | Offered to the user (Q-071 option b) |
| Schema per tenant | Strong isolation | PRD chose shared tables | PRD §5.4 |

## Consequences
- Transaction and connection rules are in ADR-005 (per-transaction context re-applied from a request contextvar; no connection held across the provider call).
- Every definer function is security-critical code: small, reviewed under tenant-isolation-check, and covered by a "works with no tenant context" test.
- Hosted poolers in transaction mode stay compatible (transaction-local settings, prepared statements off). Session-level `SET` is a CI lint failure.
- Security migrations (policies, grants, triggers, functions) are forward-only (deployment-topology.md §6).
- RSK-031 (misconfiguration) is mitigated by CI role and grant assertions and by the startup self-check. RSK-035 (T-DL residual) was accepted by the user **for the fictional-data demo only** (Q-071 (a), DEC-073). It must be re-decided before production use or real data (box at top).

## Verification
**Mandatory (user requirement DEC-073(1)):** PostgreSQL RLS and the database guards must be **tested against cross-tenant access at the data layer**, not only through the API. The data-layer suite (tenant-isolation.md §5.3) is a CI gate for every change to migrations, policies, grants, triggers or functions, and it runs after every restore. It runs as `supportai_app` (and as `supportai_worker` for the worker-scope cases), with one test per guarantee and per F-02 item:
- no context returns zero rows; A's context cannot read or write B;
- (F-02a) INSERT of an active or customer or staff membership is rejected, INSERT of a pending agent row with `user_id` set is rejected;
- (F-02b) UPDATE of `memberships.user_id` is rejected; `pending → active` by UPDATE is rejected even with `app.current_user_id` set to the invitee;
- (F-02c) UPDATE of `invitations.email_verified_at/consumed_at/accepted_by_user_id` and any access to the code and reset-token tables is permission denied; `SELECT token_hash` is denied;
- (F-02d) with `app.current_role = 'customer'`, internal messages return zero rows;
- `UPDATE users SET password_hash / email_verified_at` is denied; `issue_reset_token` and `issue_invitation_code` are not executable by `supportai_app`;
- every definer function works with no tenant context (F-03);
- (R-01) INSERT into `invitations` with any of `email_verified_at`, `accepted_by_user_id`, `consumed_at`, `revoked_at`, `superseded_at`, or a custom `expires_at`, is denied or overridden; `complete_invited_signup` on an invitation not verified by a code is refused;
- (R-05) setting `revoked_at`/`superseded_at` back to NULL or to another value is rejected;
- CI: `rolbypassrls = false` for `supportai_app`/`supportai_worker`/`supportai_owner`, `true` only for the NOLOGIN `supportai_definer`; the app and worker roles own nothing; per-column grant assertions (SELECT, INSERT, UPDATE); a lint that `set_config('app.` appears only in the TenantContext hook and the job runner;
- CI (R-02): over `pg_proc.proacl`, no SECURITY DEFINER function grants EXECUTE to PUBLIC, `issue_*` is executable only by `supportai_worker`, every API-callable function only by `supportai_app`;
- CI and post-restore (R-03): `pg_auth_members` shows no direct or transitive membership of `supportai_app` or `supportai_worker` in `supportai_definer` or `supportai_owner`; `SET ROLE` to either fails. Specified now, implemented in Phase 5.
- **No-bypass checks (DEC-073(2)), in CI, post-restore and at startup:** `pg_roles` shows `rolsuper`, `rolbypassrls`, `rolcreaterole`, `rolcreatedb` and `rolreplication` false for `supportai_app`/`supportai_worker`; `pg_shdepend` has no ownership (`deptype = 'o'`) entries for either role, and `pg_database.datdba` is neither; recursive `pg_auth_members` shows no path to `supportai_owner`, `supportai_definer`, any SUPERUSER/BYPASSRLS role or the listed predefined roles; `has_table_privilege(…, 'TRUNCATE' / 'TRIGGER' / 'REFERENCES')` is false on every table; `has_schema_privilege(…, 'public', 'CREATE')` and `has_database_privilege(…, 'CREATE')` are false; every tenant-owned table has `relrowsecurity` and `relforcerowsecurity` true; no policy that applies to these roles has the expression `true`.
- **Definer self-validation (DEC-073(3), DEC-075):** the set of `prosecdef` functions equals the reviewed list; each function, called as an allowed role but with no context, wrong context or a spoofed context, refuses as specified: V1 called by a role that is not allowed (where a grant exists in a test-only fixture) raises; V2 `app.current_user_id` set without `app.current_session_id`, or with a revoked or expired session, or with another user's session, refuses; V3 setting `app.current_org_id` or `app.current_role` changes nothing; V5 revoked, superseded, expired or consumed tokens and wrong-purpose codes refuse; `issue_*` send to the stored address only; V6 a non-Argon2id or weak-parameter hash is rejected.
No external facts beyond PostgreSQL semantics (Architect knowledge, to be proven by these tests). The PostgreSQL behaviours relied on (RESTRICTIVE policies AND-combined, FORCE RLS binding the owner, BYPASSRLS needing a superuser to grant, `current_user` = owner inside SECURITY DEFINER) are UNVERIFIED against live docs this session (RSK-028).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | TL review F-02..F-05, F-09, F-12: T-DL threat model; RESTRICTIVE policies; column grants; `current_user`-keyed membership guard; raw-token definer functions; `supportai_definer` (BYPASSRLS, NOLOGIN) and `supportai_worker` roles; context helpers; DEC-057 verified-email guard; residual RSK-035 / Q-071 | Solution Architect |
| 0.3 | 2026-12-26 | TL re-review: R-01 column-level INSERT grants + invitations guard trigger; R-02 REVOKE EXECUTE FROM PUBLIC + explicit grants; R-03 role-membership assertion; R-04 residual wording; R-05 set-once lifecycle columns; R-06 T-DL is SQL-level only, embedded-mode residual, separate worker required for non-local deployment (DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073. Fictional-data-only box and list of what must change before production. User security requirements: (1) data-layer cross-tenant tests mandatory as a CI and post-restore gate; (2) no RLS bypass through ownership or privileges, with a full check list in CI, post-restore and at startup; (3) definer-function self-validation contract V1–V6 (DEC-075); (4) see ADR-014 for the cookie rule. RSK-035 / Q-071 (a) recorded as accepted for the demo only | Solution Architect |
