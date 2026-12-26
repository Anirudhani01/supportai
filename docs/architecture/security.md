---
title: Security Architecture
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1, REQUEST CHANGES), DevOps (v0.1, APPROVE WITH CHANGES)
approved_by: User, 2026-12-26 (DEC-073; Q-064 baseline DEC-074)
source_refs: [PRD §5.3, §7.1, §9.5, §15.1, §15.2, NFR-001..018, NFR-080..108, BR-020..030, BR-140..158, DEC-022..031, DEC-034, DEC-047..055, DEC-073, DEC-074, DEC-075, ASM-007, ASM-008, ASM-014, ADR-007, ADR-010, ADR-013, ADR-014, ADR-016, ADR-018]
---

# Security Architecture

> ## Restriction: fictional test data only
> The user accepted the database-level risk (Q-071 option (a), RSK-035) **only for the controlled demo that uses fictional test data** (DEC-073). This security architecture is **not suitable for production use or for real customer data** as it stands. Real people's data must not be loaded until all of the following are done:
> 1. **Close the data-layer residual:** adopt Q-071 option (b) (a dedicated `supportai_auth` DB role that alone can run `accept_invitation`, `join_workspace`, `change_own_password`, `verify_account_email`, `create_organization` and write `auth_sessions`), or an equivalent control, and re-run the data-layer suite (ADR-013).
> 2. **Standards review:** review the baseline against OWASP ASVS 5.0 and NIST SP 800-63B rev. 4, including the password minimum and the V2.5.5 notification (§8, DEC-074).
> 3. **External verification (DEC-056, RSK-028):** verify every UNVERIFIED citation and external fact (§7, provider terms, licences, PostgreSQL behaviours) against official sources, with URL and access date.
> 4. **Retention and privacy:** a retention policy covering content, client IPs and security events (NFR-024, Q-008); verified Gemini data terms (RSK-016).
> 5. **Deployment hardening:** `WORKER_MODE=separate` (DEC-072), `APP_ENV` never `development`, same-site HTTPS deployment, enumeration review (RSK-027), and the pre-deploy checklist (deployment-topology.md §4).

Status: **Approved by the user (DEC-073).** This covers all security proposals (DEC-048–055, DEC-062, DEC-063, DEC-065–067, DEC-069, DEC-072) and answers Q-007, Q-034, Q-061, Q-062 and Q-063. The security standard baseline (Q-064) was approved by DEC-074 (§8). The definer-function self-validation contract (DEC-075) implements user requirement DEC-073(3) and awaits the user's acknowledgement. Approved *values* (NFR-090 to NFR-102, DEC-030), user decisions (DEC-057) and BA requirement details (DEC-059 to DEC-061) are implemented as decided and not changed here.

**Additional user security requirements (DEC-073), binding on design, implementation and tests:**
| # | Requirement | Where enforced |
|---|---|---|
| U1 | PostgreSQL RLS and the database guards must be **tested against cross-tenant access at the data layer** | tenant-isolation.md §5.3 (mandatory CI and post-restore gate); ADR-013 Verification |
| U2 | The application DB roles must **not be able to bypass RLS** through table ownership or elevated privileges: no ownership, no BYPASSRLS, no superuser, no membership in owner or definer roles, no TRUNCATE; checked in CI, post-restore and at startup | §2.1 below; tenant-isolation.md §3.4a; ADR-013 |
| U3 | Every secure (SECURITY DEFINER) function must **itself** validate authorization and tenant context (caller identity, membership, role, organization) and must not rely on being reached through a particular code path | §2.2 below; tenant-isolation.md §3.4 (V1–V6, per-function review); ADR-013 (c2); DEC-075 |
| U4 | The local-only cookie exception (`COOKIE_SECURE=false`) is **strictly development-only**; startup fails otherwise | §4 below; ADR-014; DEC-067 |

## 0. Threat model (TL F-05, ASM-022)
| Adversary | In scope | Primary defenses |
|---|---|---|
| Anonymous internet client | Yes | Generic responses, rate limits (ADR-016), Argon2id, CSRF rules, upload limits |
| Authenticated member acting outside their role or tenant (IDOR, crafted ids/bodies) | Yes | TenantContext from active membership, permission matrix, 404 non-disclosure, composite FKs, RLS as bug-defense |
| Admin abusing invitations (impersonating an agent, choosing a password, squatting) | Yes | DEC-028/DEC-057 flows: emailed code, verified-email flag, no credential path (ADR-021) |
| Holder of an invitation link who is not the invitee | Yes | Link alone insufficient; code to the invited email only |
| **Direct data-layer attempt (T-DL):** arbitrary SQL as `supportai_app`, can set GUCs, holds **no** raw tokens, codes, refresh tokens, server keys or other DB-role credentials | Yes, for the secret-bearing DEC-024/028/057 rules (NFR-084): G1 new-account activation needs the emailed code; G5 reset needs a worker-issued token | Column-level SELECT/INSERT/UPDATE grants (incl. INSERT on `invitations` limited to safe columns, R-01), `invitations_guard` trigger, RESTRICTIVE policies, `current_user`-keyed guard, raw-token definer functions, EXECUTE revoked from PUBLIC with explicit grants (R-02), worker-only issuance (ADR-013 G1–G6) |
| T-DL against tenant read isolation, internal-note visibility, and "logged-in holder" steps (join, existing-account accept, own password change, org creation) | **Not guaranteed** (GUCs and session rows are writable by the app role; the DB cannot verify a password; the invitation token is not a secret here because app-role SQL can create its own invitation, R-04) | Bug-defense only. Concretely: any already-verified account can be made an active agent of any org, and any password can be changed via a minted session. Residual **RSK-035**, accepted under **Q-071 (a)** for the fictional-data demo only (DEC-073; see the restriction at the top) |
| Shell/console access to the API container in `WORKER_MODE=embedded` | **Not covered by T-DL** (T-DL is SQL-level only, R-06): the process holds the worker DSN, so G1/G5 can be defeated | Local-demo residual on RSK-035; non-local deployments must run `WORKER_MODE=separate` (DEC-072, approved by DEC-073) |
| Compromised `supportai_owner`, superuser, host, or server keys | Out of scope | Operational controls (env-only secrets, local-only DB binding) |

## 1. Authentication and sessions
See ADR-014 (DEC-049, answers Q-007):
- 15-min JWT access token in memory;
- rotating opaque refresh token in an HttpOnly, Secure, SameSite=Strict cookie with path `/api/v1/auth`;
- server-side `auth_sessions` with idle 30 min and absolute 12 h;
- reuse detection;
- per-request session check;
- CSRF defense on the cookie endpoints;
- same-site deployment.

Password hashing: ADR-007 (DEC-048).

### 1.1 Flows
| Flow | Mechanism |
|---|---|
| Owner signup / customer registration | Validate input, field limits (BR-162) and password (NFR-090) **before** the existence check; existing email → DEC-025 message only, nothing created (BR-146); new email → `create_account` (owner) or `register_customer` (account + customer membership atomically); `email_verified_at` stays NULL (BR-159); rate limits ADR-016 |
| Login | Pattern B (ADR-005): read user, release connection, Argon2id verify (dummy hash for unknown email), then create the session. Generic error (NFR-099); soft lock after 10 failures for 15 min (NFR-091), counters in an independent transaction so they survive the 401; at the portal, the membership for the URL org must be active |
| Join this workspace | Authenticated; `join_workspace(workspace)` creates an active customer membership for the session user only; never reactivates; audited |
| Agent invitation: create | Admin creates a pending agent membership (`invited_email`, `invited_name`) + invitation (256-bit token, SHA-256 stored, 72 h, NFR-094); rejected if the email already has any membership in the org (BR-160); the link is shown once |
| Agent invitation: new email | `find_invitation(raw)` → invitee requests a code → worker issues it (`issue_invitation_code`, worker-only) and emails `invited_email` → `verify_invitation_code(raw, code_hmac)` → `complete_invited_signup(raw, name, hash)` creates the account **verified** and activates (ADR-021) |
| Agent invitation: existing account | Holder logs in as that email. If `email_verified_at` is NULL, the **logged-in** holder requests a code to `invited_email` and enters it (`verify_account_email`), which sets the flag and changes no credential. Then `accept_invitation(raw)` requires email match + verified flag + no same-org membership (DEC-057, BR-159, BR-160). No password is set or changed |
| Password reset | Request enqueues `reset_request(email)` and returns a fixed response (NFR-097); the worker generates a token (≥128-bit) and calls `issue_reset_token(email, token_hash)` (worker-only). The function looks up the account itself, stores the hash, invalidates older tokens and returns the stored email. The worker emails only that returned address, and sends nothing if no account exists (DEC-075); redemption via `reset_password(raw_token, new_hash)`, which also sets `email_verified_at` if NULL (DEC-057); all sessions revoked (NFR-098); memberships untouched (BR-025) |
| Password change | Current password verified by the app; `change_own_password(new_hash)` for the session user; other sessions revoked |

## 2. Authorization
Backend-only (BR-003), in two steps:
- (1) tenant context from the active membership (tenant-isolation.md);
- (2) the permission matrix implemented as a declarative policy table per endpoint (role + row rule).

DB layer: RLS + composite FKs + guards (ADR-013). There is no admin credential path anywhere (BR-026, NFR-015).

### 2.1 Application DB roles cannot bypass RLS (U2, DEC-073(2))
`supportai_app` and `supportai_worker`:
- own no objects and are not the database owner;
- are NOSUPERUSER, NOBYPASSRLS, NOCREATEROLE, NOCREATEDB and NOREPLICATION;
- are not members (directly or through other roles) of `supportai_owner`, `supportai_definer`, any SUPERUSER or BYPASSRLS role, or the predefined data/server-file roles;
- have no CREATE on the database or on `public`, and no TRUNCATE, TRIGGER or REFERENCES on any table.

FORCE RLS is set on every tenant-owned table. The checks run in CI, after every restore, and as a startup self-check that makes readiness fail (tenant-isolation.md §3.4a).

### 2.2 Definer functions validate authorization themselves (U3, DEC-073(3), DEC-075)
Every SECURITY DEFINER function applies V1–V6 itself (tenant-isolation.md §3.4):
- caller role via `session_user`;
- for session-trusting functions, a live `auth_sessions` row for `app_current_user()` (new `app_current_session()`);
- the organization only from the validated token, workspace name or own membership, never from `app.current_org_id`/`app.current_role`;
- membership and role state re-checked;
- token and code state and purpose checked;
- issuance functions choose the recipient themselves;
- Argon2id hash format checked.

None of them assumes it was called by a particular route, service or job. One limit is stated openly: `change_own_password` cannot check the current password inside PostgreSQL (no Argon2id there), so that proof stays in the application (RSK-035, fictional-data demo only).

## 3. Mapping: NFR-090 to NFR-108 and DEC-024/028/029 → mechanism
| ID | Requirement (short) | Mechanism | Where |
|---|---|---|---|
| NFR-090 | Password policy | Server-side validator: length 12–128 (code points), allow ≥64, no composition rules, no truncation, local common-password list (case-insensitive); same validator for signup, registration, invite, reset, change | accounts service; ADR-007 |
| NFR-091 | 10 failures → 15-min soft lock; per-IP limit | `users.failed_login_count/locked_until`; per-IP 30 failed/hour progressive (DEC-051); a successful reset clears the lock (approved, DEC-073) | ADR-016 |
| NFR-092 | Access 15 min | JWT exp | ADR-014 |
| NFR-093 | Idle 30 min, absolute 12 h | `auth_sessions.idle_expires_at/absolute_expires_at` | ADR-014 |
| NFR-094 | Invite link | 256-bit token (≥128 required), SHA-256 stored, 72 h, single use, revocable, re-issue only while pending (supersedes old) | data-model invitations |
| NFR-095 | Reset link | ≥128-bit token, hash, 10 min, single use, newest invalidates older | password_reset_tokens |
| NFR-096 | 3 reset requests/account/hour | Counter in the worker; over the limit = no email, same response | ADR-016 |
| NFR-097 | Identical reset response and timing | Handler always enqueues the same job and returns a constant response; the account lookup happens in the worker | ADR-012 |
| NFR-098 | Sessions end on reset | `reset_password` revokes all `auth_sessions` of the user; the per-request check makes it immediate | ADR-014 |
| NFR-099 | Generic login error | One message/status for unknown email, wrong password, locked; timing parity via dummy hash | ADR-007 |
| NFR-100 | Registration rate limits | Per IP + per email (existing-email responses only) + progressive on IP | ADR-016 (DEC-051) |
| NFR-101 | Change requires current password; no confirmation email | As specified. No password-changed notice: an accepted ASVS 4.0.3 V2.5.5 deviation for the demo (Q-068, DEC-074, §8) | §1.1 |
| NFR-102 | Argon2id ≥19 MiB, t=2, p=1 | Explicit pwdlib config | ADR-007 |
| NFR-103 | Generic responses; only the DEC-025 disclosure | Response catalogue per flow; contract tests compare known/unknown email responses | API contract (Phase 5) |
| NFR-104 | Server-side limits by IP and account/email, progressive | ADR-016 | DEC-051 |
| NFR-105 | Monitoring of attempts | `security_events` (email as HMAC) + flag thresholds | ADR-018 |
| NFR-106 | Documented limitation | This doc §6 + release checklist item | §6 |
| NFR-107 | Invitation code | 6 digits, HMAC stored, 10 min, 5 attempts, 3 sends/invitation/hour, per-IP 10 verifies/hour, sent only to `invited_email`, never in a response or log | DEC-052 |
| NFR-108 | No lockout of others | Escalation only on source keys; email key counts only existing-email responses; join keyed to the authenticated account | ADR-016 |
| DEC-024(1) / BR-140 | Invite never touches existing credentials | No INSERT on `users`, no UPDATE on `password_hash` for runtime roles; INSERT-only definer account creation | ADR-013 |
| DEC-024(2) / BR-141 | Email alone never associates | Join requires a session; accept requires session email = invited email + verified flag (plus the raw token at the API; under T-DL the token is no protection, R-04, RSK-035) | ADR-013, ADR-021 |
| DEC-028 / BR-148–150 | Admin cannot activate; link alone insufficient; token properties | `current_user`-keyed status guard; worker-only code issuance; raw-token definer functions; hashed tokens | ADR-013, DEC-052 |
| DEC-057 / BR-159 / NFR-109 | Verified-email flag gates existing-account acceptance | `users.email_verified_at` writable only by three secret-checking definer functions; never in an API response | ADR-021 |
| BR-160 / BR-161 | No invitation for a same-org email; names | Trigger + function re-checks + UNIQUE; `invited_name` | ADR-021, data-model |
| BR-162 / NFR-110 | Field limits | API validation + DB CHECK constraints | data-model |
| DEC-029 / BR-151–155 | Enumeration accepted + mitigations | ADR-016 limits, generic responses, monitoring, documented in §6 | — |

Other security NFRs (NFR-001 to NFR-018) are mapped in nfr-mapping.md.

## 4. Transport, browser and secrets
- HTTPS in any deployment (NFR-001). HSTS at the proxy. CORS allowlist from `CORS_ORIGINS` (NFR-007); same-site deployment makes CORS mostly moot.
- Security headers: `Content-Security-Policy` (`default-src 'self'`; no inline script), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` (keeps reset/invite tokens out of referrers), `frame-ancestors 'none'`.
- Tokens in URLs: reset and invite links carry the token in the URL **fragment** (`#token=`), read by the SPA and POSTed. Fragments are not sent to servers or logged in access logs.
- Secrets (`SECRET_KEY`, `HMAC_KEY`, `GEMINI_API_KEY`, DB role passwords) come from the environment only; `.env` is gitignored; `.env.example` holds placeholders (NFR-010). Startup fails on missing, short or placeholder keys outside development (ADR-004, DEC-069). Keys are backed up separately from data dumps (deployment-topology.md §6). Key rotation: JWT `kid` supports two active keys.
- **Client IP** is derived only through trusted proxies (`TRUSTED_PROXY_CIDRS`, right-to-left `X-Forwarded-For`); headers from untrusted peers are ignored (ADR-016, DEC-066).
- **Local development cookies (U4, DEC-073(4), DEC-067):** the refresh cookie is Secure, HttpOnly and SameSite=Strict in every environment by default, including development. `COOKIE_SECURE=false` is an exception **only for local development**:
  - it is accepted only when `APP_ENV=development`. With any other `APP_ENV` value (including unset), the process **fails at startup** with a configuration error and never serves requests;
  - HttpOnly, SameSite=Strict and the `/api/v1/auth` path cannot be relaxed in any environment;
  - in development the web port is bound to 127.0.0.1;
  - `APP_ENV=development` must never be used in any deployment (pre-deploy checklist, deployment-topology.md §4);
  - a startup test covers it (tenant-isolation.md §5 item 10; ADR-014).
- **Logs:** allow-list redaction, no request-body echo, no tokens in query strings (ADR-018, DEC-069).
- Dependency scanning (pip-audit, npm audit) and secret scanning in CI (NFR-014, DevOps).

## 5. File upload safety
ADR-010 (DEC-053 as amended by DEC-065, approved by DEC-073; Q-062): streamed 5 MiB cap, magic bytes, sandboxed pypdf with time and memory limits, PDF text cap 10,485,760 characters, no TXT cap below the byte limit (BR-081 not narrowed), no stored originals.

## 6. Documented limitations (NFR-106, BR-151)
- **Enumeration (RSK-027):** registration, join and invitation redemption reveal that an email is registered. Accepted for the controlled demo with fictional data only (DEC-029). It must be revisited before any public deployment; no real data before that review.
- **Account squatting (RSK-032, RSK-033):** without email verification at signup (Q-042), someone can register an unregistered email first. The holder recovers through password reset. Squatting can **no longer** be used to accept an agent invitation (DEC-057, ADR-021); residual: a squatter can trigger code emails to the real agent's mailbox, bounded by the NFR-107 per-invitation limits.
- **Login soft-lock DoS (RSK-030):** see NFR-091 row.
- **Data-layer residual (RSK-035):** see §0. Accepted by the user under Q-071 (a) **only for the controlled demo with fictional test data**. It is not suitable for production or real customer data (restriction at the top).
- **ASVS 4.0.3 V2.5.5 deviation:** there is no password-changed notice in the MVP. Accepted for the demo (DEC-074, §8).

## 7. Citation verification (ASM-014)
**Verification could not be performed.** WebFetch and WebSearch failed in this session with a model-configuration error ("There's an issue with the selected model (auto)"), on 2026-12-26 (RSK-028). The table below is an **Architect knowledge check, UNVERIFIED against live sources**. ASM-014 therefore stays **Open** (Q-065). URLs to check:
- ASVS 4.0.3: https://github.com/OWASP/ASVS/tree/v4.0.3/4.0/en
- Cheat Sheets: https://cheatsheetseries.owasp.org/
- NIST: https://pages.nist.gov/800-63-4/sp800-63b.html

Access date: pending.

| Cited in | Citation | Architect assessment (unverified) |
|---|---|---|
| NFR-090 | ASVS V2.1.1 (min 12), V2.1.2 (64 allowed, >128 denied), V2.1.3 (no truncation), V2.1.4 (any printable Unicode), V2.1.9, V2.1.10, V2.1.11 | Consistent with my knowledge of 4.0.3. V2.1.3 also allows collapsing consecutive spaces (no impact) |
| NFR-090 | V2.1.7 breached-password check | Consistent, but my recollection is that 2.1.7 covers registration, **login** and password change. NFR-090 omits login. **F-01 (possible gap, minor)** |
| NFR-091 | "ASVS V2.2.1 gives no number" | **F-02 likely wrong:** my recollection is that V2.2.1 states that no more than 100 failed attempts per hour should be possible on a single account. The approved value (10) is well within it; only the citation text is wrong |
| NFR-091 | NIST SP 800-63B §5.2.2, ≤100 consecutive failures | Correct for SP 800-63B (rev. 3). SP 800-63-4 (believed finalized in 2025) supersedes it and renumbers sections. **F-04: the citation should pin the revision** |
| NFR-090 vs NIST rev. 4 | — | **F-05:** my recollection is that SP 800-63B-4 requires a minimum of 15 characters for passwords used as a single factor, and that ASVS 5.0 sets 8 with 15 recommended. The approved 12 meets ASVS 4.0.3 but would not meet 800-63B-4. Not changed (approved value); raised in Q-064 |
| NFR-093 | V3.3.2 L2: 12 h or 30 min idle | Consistent |
| NFR-094 | V2.3.1 (activation codes random, ≥6 chars, short expiry); V3.2.2 (≥64-bit session tokens) | Consistent (used as analogies, as the BA stated) |
| NFR-095 | V2.7.2 (10 min), V2.7.3 (single use) | **F-06 misapplied:** V2.7 is "Out of Band Verifier" (SMS/push authenticators), not credential recovery. Reset links belong under V2.5 (Credential Recovery) and the Forgot Password Cheat Sheet. The 10-minute value is still a reasonable choice; only the citation is imprecise |
| NFR-098 | V3.3.3 (option to terminate other sessions after a password change) | Consistent; NFR-098 is stricter (mandatory), fine |
| NFR-101 | V2.1.5, V2.1.6 | Consistent |
| NFR-101 | "V2.5.5 not adopted" | **F-03 deviation:** V2.5.5 (notify the user when an authentication factor changes) is an L1 requirement. Not adopting it is an ASVS L1 deviation that the user should knowingly accept; an in-app notice would satisfy it without email (Q-068) |
| NFR-102 | Password Storage Cheat Sheet: Argon2id 19 MiB, 2 iterations, parallelism 1 | Consistent with my knowledge |
| NFR-096/097 | Forgot Password Cheat Sheet: consistent message, uniform timing, rate limit | Consistent |
| NFR-099 | Authentication Cheat Sheet: generic error messages | Consistent |
| General | ASVS 5.0 renumbering (V6 authentication, V7 session) | Consistent with my knowledge (ASVS 5.0 believed released 2025). **Recommendation:** pin ASVS **4.0.3** for the MVP since all NFRs cite it, and add a 5.0 mapping before any production work (Q-064) |

The F-01, F-02, F-04 and F-06 citation-text corrections belong to the BA (NFR text). Final positions on F-03 and F-05 are in §8.

## 8. Security standard baseline (Q-064, DEC-074 — Approved)
Approved by the user on 2026-12-26 (DEC-074), for the controlled fictional-data demo:
1. **Baseline:** OWASP ASVS **4.0.3** is the security baseline. **Accepted ASVS 4.0.3 deviation:** V2.5.5. The MVP sends no in-app or email notification when a password changes (Q-068, NFR-101).
2. **Password policy, an accepted PROJECT CHOICE:** minimum 12 characters, maximum 128, hashed with Argon2id (NFR-090, NFR-102). This is **not** an ASVS 4.0.3 deviation, because 12 characters meets ASVS 4.0.3 V2.1.1. It is also **not** a claim of compliance with the newer NIST SP 800-63B rev. 4 guidance. The Architect recalls a 15-character minimum there for single-factor passwords, but that figure is UNVERIFIED (RSK-028).
3. **Scope:** both positions apply only to the controlled demo with fictional data. Before any production use, the baseline must be reviewed against ASVS 5.0 and NIST SP 800-63B rev. 4 (restriction at the top, item 2).

## Assumptions (ASM-IDs)
ASM-007, ASM-008 (confirmed by approved NFR-095/098); ASM-014 (stays open until the DEC-056 verification before release); ASM-022 (T-DL definition, stated in §0).

## Risks (RSK-IDs)
RSK-019, RSK-021, RSK-023, RSK-024, RSK-026, RSK-027, RSK-028, RSK-029, RSK-030, RSK-031, RSK-032, RSK-033, RSK-035, RSK-037, RSK-038.

## Open questions (Q-IDs)
Answered: Q-007, Q-034, Q-061, Q-062, Q-063, Q-068, Q-071 (a, fictional-data demo only), Q-072 (DEC-073); Q-064 (DEC-074). Still open: Q-065 (external verification, deferred to release by DEC-056); user acknowledgement of DEC-075.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | TL F-01 (DEC-057 flows, ADR-021), F-05 (§0 threat model), F-06 (login pattern B, counters survive rollback); BA DEC-059..061 aligned (BR-159..162); DevOps F-01 (client IP), F-06 (dev cookie rule), F-09/F-10 (logs, secrets); F-07 upload cap (DEC-065) | Solution Architect |
| 0.3 | 2026-12-26 | TL re-review: §0 G1/G5 claims now rest on R-01 (column-level INSERT grants, guard trigger) and R-02 (EXECUTE revoked from PUBLIC); R-04 wording of the residual; R-06 embedded-mode row; BR-141 row (DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073/DEC-074. Fictional-data-only restriction at the top, with what must change before production. User requirements U1–U4 table; new §2.1 (no RLS bypass) and §2.2 (definer self-validation, DEC-075); reset flow uses `issue_reset_token(email, …)` with returned recipient; cookie exception spelled out as development-only with startup failure; new §8 Q-064 baseline (ASVS 4.0.3, V2.5.5 deviation accepted, 12-character minimum as a project choice that is neither an ASVS 4.0.3 deviation nor a NIST rev. 4 compliance claim); statuses updated | Solution Architect |
