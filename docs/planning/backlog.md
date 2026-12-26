---
title: Implementation Backlog (feature batches)
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: Solution Architect (docs/reviews/phase-5-architect-review.md incl. FB-02/FB-07 co-review, APPROVE WITH CHANGES), QA Engineer (docs/reviews/phase-5-qa-review.md, APPROVE WITH CHANGES)
approved_by: (pending Phase 5 gate)
source_refs: [PRD §17, §18, §21, docs/requirements/user-stories.md v1.7 (US-001..US-071), business-rules.md, permission-matrix.md, docs/architecture/* v1.x, ADR-001..ADR-021, docs/designs/* (Modules 1-5), docs/api/openapi.yaml v1.0-rc, docs/api/conventions.md v1.0-rc, docs/devops/environments.md, docs/testing/test-plan.md §3a, DEC-068, DEC-120, DEC-140..DEC-144, DEC-146, DEC-147, DEC-149, DEC-150, DEC-159, DEC-161..DEC-171, docs/reviews/phase-4-architect-final-review.md]
---

# Implementation Backlog

## Purpose
Breaks the 71 approved P0 user stories into implementation tasks grouped into **feature batches (FB)**. Each batch is the unit that developers PROPOSE, the Tech Lead reviews (peer-code-review + tenant-isolation-check, tests passing, QA evidence), and the user approves once before APPLY (DEC-120). Sprint assignment is in `sprint-plan.md`. QA maps each batch to named test cases in `docs/testing/test-plan.md` §3a; that mapping is part of each batch's test scope.

## Conventions
- **IDs:** `FB-nn` feature batch; `TASK-nnn` task. (Not `T-nn`, which is the BR-041 transition table.)
- **Owner roles:** BE backend-developer, FE frontend-developer, AT automation-test-engineer, DO devops-engineer, QA qa-engineer, TL tech lead (review only).
- **Size (relative, DEC-159):** S small, M medium, L large. XL is not allowed in a batch; split it. Indicative ideal-days (ASM-045): S ≈ 0.5-1, M ≈ 2-3, L ≈ 4-5.
- **Batch size rule:** reviewable in one sitting: target ≤ ~1,500 changed lines excluding generated files and fixtures; if larger, the Tech Lead splits it before PROPOSE.
- **Every batch includes:** its migrations (if any), backend, frontend, tests, OpenAPI deltas (reviewed first), developer docs, the review record `docs/reviews/<FB-id>-code-review.md`, and QA evidence for its §3a test cases.
- **Standard review checklist (every batch, in addition to batch items):** peer-code-review checklist; tenant-isolation-check 8 checks per touched resource; DoD Part A and Part B (both required, DEC-170); contract matches `openapi.yaml` with strict response validation (DEC-165); no new dependency without approval; generic error bodies byte-identical where promised; BR-162 and rate-limit tests at limit and limit+1; no secrets/PII in logs; `Cache-Control: no-store` on new responses (DEC-167); four UI states per screen with axe scan; zero open S1/S2 for the batch.

## Batch overview
| FB | Name | Stories | Size | Depends on |
|---|---|---|---|---|
| FB-00 | Sprint 0 spike: embedding runtime, image, memory, Argon2, PDF limits | — (NFR-053, DEC-068) | M | — |
| FB-01 | Repository scaffold and app skeletons | US-066 | L | FB-00 (image decision) |
| FB-02a | Database foundation A: roles, baseline schema, RLS, grants, context hook, catalog assertions | US-065 (data layer), US-066 AC5 | L | FB-01 |
| FB-02b | Database foundation B: guard triggers, definer functions (V1-V6), function ACLs | US-065 AC7-AC10 (data layer) | L | FB-02a |
| FB-03 | Platform services (client IP, rate limiter, security events, job runner, email outbox) | (NFR-008, NFR-104, NFR-105) | M | FB-02b |
| FB-04 | Owner signup, login, refresh, logout, route guards | US-001, US-004, US-005, US-006 | L | FB-03 |
| FB-05 | Password reset and profile / change password | US-008, US-009, US-010 | M | FB-04 |
| FB-06 | Organization creation, chooser, settings, setup status, categories + generated isolation-suite harness | US-002, US-003, US-011, US-069 | L | FB-04 |
| FB-07 | Agent invitations (admin side + invitee flows; split FB-07a/b if over the size rule) | US-007, US-012, US-068 | L | FB-05, FB-06 |
| FB-08 | Members administration | US-013, US-014, US-015 (AC2 completed in FB-12), US-016, US-064 | M | FB-07 |
| FB-09 | Customer portal: lookup, context, registration, portal login, join | US-017, US-018, US-019, US-067 | M | FB-06 |
| FB-10 | Notifications core (backend) | US-058 (backend), base for US-054..US-057, US-070 | S | FB-06 |
| FB-11 | Tickets core: create, reference, lists, search, detail | US-034, US-035, US-036, US-037, US-038, US-039, US-040, US-057 | L | FB-09, FB-10 |
| FB-12 | Ticket workflow: take, assign, status, reopen, close, details, history, T-08 sweep | US-041..US-047, US-054, US-063, US-070, US-015 AC2 | L | FB-11, FB-08 |
| FB-13 | Ticket messaging: replies, notes, visibility, pagination | US-049..US-053, US-055, US-056 | M | FB-12 |
| FB-14 | Knowledge articles: CRUD, derived state, lifecycle actions, list search | US-028, US-029, US-032, US-071 | L | FB-06 |
| FB-15 | Document upload (PDF/TXT) | US-030 | M | FB-14 |
| FB-16 | Indexing pipeline and retrieval | US-031, US-033 | L | FB-14, FB-00 |
| FB-17 | AI provider, RAG answer pipeline, safety, evaluation harness | US-021, US-022, US-023, US-026 | L | FB-16 |
| FB-18 | Customer chat, resolution confirm, escalation | US-020, US-024, US-025, US-027 | L | FB-17, FB-11 |
| FB-19 | Staff view of the linked AI conversation | US-048 | S | FB-18 |
| FB-20 | Customer feedback | US-059 | S | FB-12 |
| FB-21 | Analytics endpoints and page | US-060, US-061, US-062 | M | FB-18, FB-20 |
| FB-22 | Notifications UI (bell, N01, mark all) | US-054..US-058, US-070 (UI) | M | FB-13 |
| FB-23 | Hardening and demo readiness | US-065 (full), US-066; NFR-030, NFR-052, NFR-053 | L | all |

Story coverage: US-001..US-071 each appear in at least one batch (ranges included). US-065 is cross-cutting: every batch with tenant routes extends the generated isolation suite (harness from FB-06); FB-23 runs the full suite.

---

## FB-00 — Sprint 0 spike (no production code)
**Scope:** answer the DEC-068 open points before scaffolding: CPU-only PyTorch + sentence-transformers wheels on linux/amd64 and linux/arm64; image size with the baked MiniLM model; RSS of `api` with the embedded worker at idle and during a 5 MiB index job; Argon2id (m=19 MiB, t=2, p=1) latency with pool 4; pypdf subprocess limits (30 s, ~512 MB) on a 400-page text PDF and a decompression-bomb sample.
**Judged against (QA F-08):** the resource budget in `docs/devops/environments.md` (ASM-024: whole stack ≤ 3 GB RSS in embedded mode; Docker VM minimum 4 GB; ONNX fallback per ADR-009). Argon2id latency and parse times are **report only**; the decision on image, worker mode or ONNX fallback is the Architect's. No pass/fail number is invented here.
**Tasks:** TASK-001 multi-arch CPU torch build trial (DO, M); TASK-002 memory/latency measurement and report (BE, M); TASK-003 PDF limit trial (BE, S).
**Output:** spike report (DevOps records in `docs/devops/`; Tech Lead summary in the sprint review); throwaway code stays in the scratch area, not committed.
**Batch checklist:** no dependency added to the repo; numbers reported as measured, with machine spec; any ADR conflict goes to the Architect as a proposal.

## FB-01 — Repository scaffold and app skeletons (PRD Milestone 1)
**Scope:** folder layout (coding-standards §1); FastAPI app factory, `/api/v1` router, error envelope + `ErrorCode`, request-id, client-IP and `Cache-Control: no-store` middleware (DEC-167), body-size caps (conventions §12, DEC-149), config with fail-fast (ADR-004, DEC-067, DEC-069, DEC-166 worker-mode rules), structured logging with allow-list redaction, `/health/live|ready|worker`; React app with router (IA route map), providers, tokens/theme, fetch wrapper skeleton, copy-key module, A17 generic page; approved tool configs (DEC-157; each install asked at execution); Compose, `.env.example`, CI (DevOps) including the nginx security headers and token-free access log (Architect F-03, DevOps-owned).
**Stories:** US-066 AC1, AC4.
**Tasks:** TASK-010 backend skeleton + config fail-fast (BE, M); TASK-011 error envelope, exception mapping, request id, no-store middleware (BE, S); TASK-012 health endpoints (BE, S); TASK-013 frontend skeleton, router, theme tokens, A17 (FE, M); TASK-014 Compose + migrate service + Mailpit + nginx headers/log format (DO, M); TASK-015 CI pipeline (DO, M); TASK-016 contract snapshot test harness reading `app.openapi()` in-process (AT, S).
**Expected files:** `backend/app/{main.py,core/*,middleware/*}`, `backend/app/modules/platform/api.py`, `backend/pyproject.toml`, `frontend/{package.json,vite.config.ts,tsconfig.json,src/app/*,src/api/client.ts,src/copy/*,src/styles/*}`, `infra/compose.yaml`, `infra/nginx/*.conf`, `.env.example`, `.github/workflows/ci.yml`, READMEs.
**Tests:** startup fails with `COOKIE_SECURE=false` outside development, missing/short/placeholder keys, `0.0.0.0/0` proxies, `WORKER_MODE=separate` with `DATABASE_URL_WORKER` present, `APP_ENV=production` with embedded worker (DEC-166); every response has `Cache-Control: no-store` and `Pragma: no-cache`; health returns no tenant data; envelope shape; frontend router renders A17 for unknown paths; SPA document carries the security.md header set and `/invite/*`, `/reset-password/*` never appear with tokens in web access logs.
**Batch checklist:** no secrets in `.env.example`; Swagger only in development; ports bound to 127.0.0.1; installs were approved one by one; branch `main` created and first commit only with the user's go-ahead (DEC-170).

## FB-02a — Database foundation A (Architect co-review)
**Scope:** bootstrap script (4 roles with attributes; `supportai_definer` NOLOGIN BYPASSRLS; runtime roles NOSUPERUSER NOBYPASSRLS; extensions); baseline Alembic revisions for platform and identity/tenant-root tables (`users`, `auth_sessions`, `password_reset_tokens`, `organizations`, `organization_counters`, `memberships`, `invitations`, `invitation_verification_codes`, `categories`, `audit_logs`, `security_events`, `rate_limit_counters`, `jobs`, `worker_heartbeats`) with BR-162 CHECKs; context helpers incl. `app_current_session()`; RLS ENABLE+FORCE with permissive and RESTRICTIVE policies; column grants; **tenant-table registry** (read by ci-cd §6 query 5); global `ALTER DEFAULT PRIVILEGES … REVOKE EXECUTE … FROM PUBLIC` (N-02); `db/tenant_context.py` hook; sessionmakers A (request unit of work) and C (independent); startup DB-role self-check; catalog assertions.
**Stories:** US-066 AC5; DEC-073(1)(2).
**Tasks:** TASK-020 bootstrap roles script (DO+BE, S); TASK-021 baseline schema + CHECKs (BE, M); TASK-022 RLS policies + column grants + tenant-table registry (BE, M); TASK-023 tenant-context hook, both sessionmakers, lint (BE, S); TASK-024 startup self-check (BE, S); TASK-025 data-layer suite for these objects + §3.4a no-bypass + catalog assertions (AT+BE, L).
**Expected files:** `backend/scripts/bootstrap_roles.sql`, `backend/migrations/versions/0001_*.py …`, `backend/migrations/sql/{policies,grants}/*.sql`, `backend/app/db/{session.py,tenant_context.py,registry.py}`, `backend/tests/data_layer/*`.
**Tests (incl. Architect co-review items):**
- **Registry completeness:** fails if any `public` table with an `organization_id` column is missing from the tenant-table registry or lacks ENABLE + FORCE RLS (catches a later batch that forgets RLS).
- **Catalog checks (F-08):** (a) `supportai_definer` has `rolcanlogin = false`; (b) every `prosecdef` function is owned by `supportai_definer` and has a fixed `search_path` in `proconfig` (vacuous until FB-02b, then enforced); (c) every trigger function has `prosecdef = false` (N-01); plus ownership, attributes, transitive membership, CREATE/TRUNCATE/TRIGGER/REFERENCES, `USING (true)` policies, PUBLIC EXECUTE.
- **`users` column grants:** the grant set of `supportai_app` and `supportai_worker` on `users` matches tenant-isolation.md exactly, column by column; a lint/test fails if application code selects from `users` other than through the documented membership join or a definer function (DEC-143, review F-11).
- **Pool-leak test on both sessionmakers (A and C):** context values are empty after commit, after rollback, and after an exception inside the hook.
- tenant-isolation.md §5.3 items for these tables; migration up on an empty DB; downgrade tests for plain-schema revisions only.
**Batch checklist:** `set_config(…, true)` only in the hook; security revisions marked forward-only; within the size rule (else split by table group).

## FB-02b — Database foundation B (Architect co-review)
**Scope:** guard triggers (memberships status guard, same-org conflict, role guard, last-owner with org-row lock, last-category with org-row lock, `invitations_guard`, workspace-name immutability), all SECURITY INVOKER (N-01); all definer functions of tenant-isolation.md §3.4 with V1-V6, owner `supportai_definer`, fixed `search_path`; per-function `REVOKE ALL … FROM PUBLIC` and `GRANT EXECUTE` per "Callable by" (`issue_*` worker only); `prosecdef` set equals the reviewed list.
**Stories:** US-065 AC7-AC10 (data layer); DEC-073(3), DEC-075.
**Tasks:** TASK-026 triggers (BE, M); TASK-027 definer functions with V1-V6 (BE, L); TASK-028 function ACLs + prosecdef list check (BE, S); TASK-029 per-function data-layer tests (AT+BE, L).
**Tests:** every per-function V1-V6 case of tenant-isolation.md §5.3 (session missing/revoked/idle/absolute-expired/other user; org/role context set to B has no effect; revoked/superseded/expired invitations refused; code purpose binding both directions; issue_* return only the stored address; weak hash formats rejected); grant and trigger denials of §5.3; concurrent last-owner demotion and last-category delete races. **Known residuals** (RSK-035 session minting under T-DL) are written as **strict expected-failure tests citing RSK-035**: never skipped, so a behaviour change is noticed.
**Batch checklist:** no trigger is SECURITY DEFINER; no function executable by PUBLIC; review of FB-02a merged first.

## FB-03 — Platform services
**Scope:** client-IP middleware (DEC-066); PostgreSQL rate limiter with namespaced keys, progressive escalation for source keys only, pattern-C transactions, the approved values of ADR-016 and DEC-149 (incl. reset-confirm 10/IP/h progressive, F-09); `security_events` writer with email HMAC; job queue (enqueue, SKIP LOCKED claim, heartbeat, stale recovery, dedupe), worker runner (embedded + separate, C3 context), housekeeping (pruning); `EmailSender` (SMTP → Mailpit) and outbox handling.
**Tasks:** TASK-030 client IP (BE, S); TASK-031 rate limiter + policy table (BE, M); TASK-032 security events (BE, S); TASK-033 job runner + worker modes + heartbeats (BE, M); TASK-034 email sender + templates for reset and code (BE, S).
**Tests:** spoofed XFF ignored, trusted XFF right-to-left; every limit key at limit and limit+1 (B4); counters persist after a 401; validation errors never extend a block; progressive doubling cap 24 h; identity 429 has no Retry-After, operational 429 has it (DEC-152); embedded vs separate run the same job suite, the `separate` CI leg runs API tests without `DATABASE_URL_WORKER` (DEC-166); stale lock recovery; worker sends only to the address returned by `issue_*`.

## FB-04 — Owner signup, login, session, guards
**Scope (API):** `POST /auth/register`, `/auth/login` (incl. `portal_workspace`, DEC-155), `/auth/refresh` (rotation, reuse detection, 10 s grace), `/auth/logout`, `GET /organizations`; C1 auth dependency with per-request session check; C2 TenantContext resolver. **UI:** A01, A02, A04 + help lines, A05 chooser incl. neutral empty state (BR-164), session-ended notice, route guards, fetch wrapper refresh-once.
**Stories:** US-001, US-004, US-005, US-006.
**Tasks:** TASK-040 accounts service + `create_account` wrapper + Argon2 pool (BE, M); TASK-041 JWT + sessions + refresh rotation + CSRF checks (BE, L); TASK-042 login lockout + timing parity + limits (BE, M); TASK-043 C1/C2 dependencies + permission helpers (BE, M); TASK-044 frontend auth store, wrapper, guards (FE, M); TASK-045 A01, A02, A04, A05 (FE, M); TASK-046 API + isolation tests (AT, M).
**Tests:** US-001 AC1-AC11 incl. anti-lockout AC8; identical AUTH_FAILED for unknown email, wrong password, locked, inactive portal membership; rotation/reuse/idle/absolute expiry; CSRF header/Origin; logout immediate revocation; no token in web storage; empty chooser identical for never-member / customer-only / deactivated.

## FB-05 — Password reset and profile
**Scope:** `POST /auth/password-reset/request|confirm`, `GET/PATCH /users/me`, `POST /users/me/password` (DEC-076 current-password check in app); `reset_request` job; UI A14, A15, A16.
**Stories:** US-008, US-009, US-010.
**Tasks:** TASK-050 reset request/confirm + worker job (BE, M); TASK-051 profile + change password (BE, S); TASK-052 A14, A15, A16 (FE, M); TASK-053 tests (AT, S).
**Tests:** identical 202 (body, status, timing band) for existing/unknown/throttled emails; earlier link invalidated; all sessions revoked on reset, others on change; verified flag set by reset only; DEC-076 negative test; wrong-current-password limit 10/account/h not touching the soft lock (DEC-149); reset-confirm 10/IP/h progressive (F-09); Mailpit receives exactly one email; no admin path to reset anyone.

## FB-06 — Organizations, settings, setup, categories, isolation harness
**Scope:** `POST /organizations`, `GET/PATCH /organizations/{id}`, `GET …/setup-status`, categories CRUD with `include=usage`; UI A03, D01 overview, D08 categories, D09 settings, staff shell G06. **Generated cross-tenant API suite harness** (first batch with `{organization_id}` routes; review F-16): generator from `openapi.yaml`, per-operation role-expectation table (conventions §2 rule 3), byte-identical 404 check, recursive forbidden-key check (DEC-165), no-store check.
**Stories:** US-002, US-003, US-011, US-069; US-004 AC7-8.
**Tasks:** TASK-060 org creation + reserved names (BE, S); TASK-061 settings + ETag/If-Match (BE, S); TASK-062 setup status (BE, S); TASK-063 categories service + usage counts (BE, M); TASK-064 staff shell + A03 + D01 + D09 (FE, M); TASK-065 D08 (FE, S); TASK-066 generated isolation-suite harness (AT, M); TASK-067 batch tests (AT, M).
**Exit criterion:** the generated isolation suite runs green for every FB-06 route; later batches extend the role table with their routes in the same batch.
**Tests:** seeds present; workspace name rules + reserved list; immutable workspace name; setup step 2 counts active role agent only (DEC-111); category in-use / last / case-insensitive duplicate / rename excludes itself / concurrent last-category delete; customers may list categories without `include` (P-70), `include=usage` → 403 for agent and customer; org B id in path → 404.

## FB-07 — Agent invitations (Architect co-review)
**Scope:** `POST …/members` (invite), `…/invitation/reissue|revoke`, `/invitations/lookup|verification-code|verification-code/verify|complete|accept`; `send_verification_code` job; UI D04 invite dialog (link shown once, not-copied guard, expiry text from `expires_at`, DEC-127), D12 re-issue/revoke, A11 (3 steps), A12, A13 with the verify step shown first when `email_verification_required = true` (DEC-150, approved DEC-170).
**Split (if over the size rule):** FB-07a admin side (create, re-issue, revoke, D04, D12); FB-07b invitee flows (lookup, code, complete, accept, A11-A13). Architect co-reviews both.
**Stories:** US-007, US-012, US-068.
**Tasks:** TASK-070 invitation create/reissue/revoke (BE, M); TASK-071 lookup + code send/verify (BE, M); TASK-072 complete + accept wrappers (BE, M); TASK-073 D04/D12 (FE, M); TASK-074 A11/A12/A13 (FE, M); TASK-075 tests (AT, L).
**Tests (TASK-075, incl. Architect co-review list):**
1. Identical admin result for new and existing email; link not retrievable after creation; BR-160 duplicate cases; invite create + re-issue limit 30/admin/h with Retry-After (DEC-149).
2. Code purpose binding both directions: a `new_account` code refused by `verify_account_email`, an `existing_account` code refused by `verify_invitation_code` (DEC-075(5)).
3. `invitations_guard`: an app-role INSERT with its own `expires_at` or any security column is overridden or refused; `revoked_at`/`superseded_at` set once only; a revoked link cannot be revived (DEC-072(2)).
4. Recipient rule: a tampered `send_verification_code` job payload with another address still sends only to the `invited_email` returned by `issue_invitation_code` (DEC-075(6)); Mailpit shows no mail to the other address.
5. Session validation: `accept_invitation` and `verify_account_email` refuse a revoked or expired session even with `app.current_user_id` set (DEC-075(1)).
6. `complete_invited_signup` on an unverified invitation refused at the database as well as at the API.
7. 429 on lookup, code send, verify, complete and accept has no Retry-After or RateLimit-* headers; invite create and re-issue have Retry-After (DEC-152).
8. Pre-auth lookup and every INVITATION_INVALID cause give byte-identical bodies; `organization_name` appears only after a successful code verify or for the matching authenticated account.
9. DEC-150: `email_verification_required` is present only for the matching authenticated account; **absence tests** for anonymous callers, another account and an admin of the inviting org. The 409 EMAIL_VERIFICATION_REQUIRED path from accept stays as a defensive test.
10. `/invite/{token}` does not appear with the token in web access logs; the document has `Referrer-Policy: no-referrer` (F-03); the 201 response with the link has `Cache-Control: no-store` (DEC-167).
11. Code never in responses or logs; 5 wrong codes invalidate; 3 sends/h; re-issue resets the limits; admin cannot accept, verify or activate (API + data layer); DEC-057 squatting scenario end to end with reset recovery; wrong-account accept → INVITATION_ACCOUNT_MISMATCH with no email.
**Batch checklist:** tokens in body only; generic INVITATION_INVALID for all causes.

## FB-08 — Members administration
**Scope:** `GET …/members` (role, status, q; via memberships join), `PATCH …/members/{id}` (role / status), `GET …/deactivation-preview`; audit events (AUD-02); UI D03 with row actions per viewer, role dialog, deactivate/reactivate dialogs (D10, D11).
**Stories:** US-013, US-014, US-015 (AC1, AC3-AC6), US-016, US-064.
**Tasks:** TASK-080 members list/search (BE, M); TASK-081 role + status changes with guards (BE, M); TASK-082 audit writer usage (BE, S); TASK-083 D03 + dialogs (FE, M); TASK-084 tests (AT, M).
**Tests:** action matrix per viewer/row (owner, admin, self, pending); last-owner incl. concurrent mutual demotion; pending never reactivated (API + data layer); customer↔staff rejected; search cannot cross tenants and never queries `users` directly; agent/customer → 403.
**Batch checklist:** T-08 sweep stub explicitly marked and completed in FB-12.

## FB-09 — Customer portal entry
**Scope:** `GET /portal/{ws}`, `GET /portal/{ws}/context`, `POST /portal/{ws}/register`, `POST /portal/{ws}/join`; UI A06, A06-S, A07, A08, A09 (login with `portal_workspace`), A10, customer shell + C01.
**Stories:** US-017, US-018, US-019, US-067.
**Tasks:** TASK-090 portal lookup + context (BE, S); TASK-091 register + join wrappers + limits (BE, M); TASK-092 portal screens and shell (FE, M); TASK-093 tests (AT, M).
**Tests:** unknown workspace 404 without hints; staff of same org gets staff state and join fails; staff of other org can join; inactive membership not reactivated by register or join; JOIN_FAILED identical for every cause; anti-lockout (NFR-108) for register and join; email-only requests create nothing.

## FB-10 — Notifications core (backend)
**Scope:** `notifications` table (RLS, recipient policy, registry entry), notification service used in the same transaction by later batches; `GET …/notifications`, `GET …/notifications/summary` (DEC-141), `PATCH …/notifications/{id}`, `POST …/mark-all-read`.
**Stories:** US-058 AC1-AC5, AC7 (backend); foundation for US-054..US-057, US-070.
**Tasks:** TASK-100 migration + policies + data-layer tests (BE, S); TASK-101 service + endpoints (BE, S); TASK-102 tests (AT, S).
**Tests:** recipient-only; other user's/org's id → 404; multi-membership user sees active org only; summary ≤ 5 items; mark-all touches own unread in the active org only; responses pass the closed-schema and forbidden-key checks (DEC-165).

## FB-11 — Tickets core
**Scope:** `tickets`, `ticket_history` tables (+ `customer_activity_at`, DEC-140, indexes; registry entries); ticket creation (customer; staff via `POST …/staff/customer-lookup` + `customer_membership_id`, DEC-143), reference numbering, staff list (scope, filters, search, sort, paging), staff detail (customer name/email/is_active, allowed actions), customer list/detail; NOT-07 on creation; UI G01, G02/G03, D02, G05 with lookup, C04, C05, read-only G04/C06 skeleton.
**Stories:** US-034..US-040, US-057.
**Tasks:** TASK-110 migration + RLS + data-layer tests (BE, M); TASK-111 create + numbering + NOT-07 (BE, M); TASK-112 customer lookup + audit + throttle (BE, S); TASK-113 lists/search/sort/paging (BE, M); TASK-114 staff/customer detail DTOs (BE, S); TASK-115 G01-G03, D02 list component with URL state (FE, L); TASK-116 G05, C04, C05 (FE, M); TASK-117 tests (AT, L).
**Tests:** visibility per role (BR-047); search never matches message text; paging stable with total; customer `last_updated` unchanged by staff-only events (DEC-140; DEC-164 cases completed in FB-12); lookup identical 404 for three causes, audit row per call, throttle 20/staff/h and 200/org/h at limit and limit+1 (DEC-149); staff create with a foreign or inactive `customer_membership_id` → CUSTOMER_NOT_FOUND, no membership in path org → NOT_FOUND (F-15); reference unique per org, gap-free under concurrency; NOT-07 excludes creator; customer DTOs closed (DEC-165).

## FB-12 — Ticket workflow
**Scope:** take (409 TAKE_CONFLICT), assign/reassign (FOR SHARE lock, ASSIGNEE_INELIGIBLE), status transitions with `from_status`, reopen (T-07 both outcomes, NOT-08), close, priority/category with history (DEC-105), staff and customer history endpoints, `assignable-staff`, T-08 sweep on staff deactivation (completes US-015 AC2), NOT-01, NOT-08, audit (AUD-01); history classification per DEC-164; UI G04 status card/buttons from `allowed_status_targets`, G07 assign dialog, take, close/reopen dialogs, C06 reopen.
**Stories:** US-041..US-047, US-054, US-063, US-070, US-015 AC2.
**Tasks:** TASK-120 transition table + service (BE, M); TASK-121 take/assign/reassign + locks (BE, M); TASK-122 reopen + sweep + NOT-08 (BE, M); TASK-123 history endpoints (BE, S); TASK-124 G04 actions + G07 + dialogs + C06 reopen (FE, L); TASK-125 tests (AT, L).
**Tests:** every BR-041 cell by role and state; take race (exactly one winner); assignment vs deactivation race; reopen outcomes; no NOT-07 on requeue; **DEC-164:** assign, take, reassign and the T-08 requeue are stored as assignment events with `customer_visible=false`, never appear in customer history and leave the customer's `last_updated` unchanged, while customer DTOs show the current status; customer history has only `created` and `status_changed` (T-02..T-07 incl. T-04 and reopen) without actor; audit one row per accepted change, none on rejected.

## FB-13 — Ticket messaging
**Scope:** `ticket_messages` table (RESTRICTIVE visibility policy); staff post (public/internal), customer post (T-04 auto), cursor-paged threads, NOT-02 and NOT-06, `customer_activity_at` updates on public messages only; UI composer with two tabs, per-mode drafts, unsent guard, INACTIVE_NOTICE (DEC-107), customer reply box on C06.
**Stories:** US-049..US-053, US-055, US-056.
**Tasks:** TASK-130 migration + policy + data-layer tests (BE, S); TASK-131 post rules (BR-054, BR-062) + notifications (BE, M); TASK-132 signed cursor paging (BE, S); TASK-133 composer + thread components (FE, L); TASK-134 tests (AT, M).
**Tests:** note never in any customer response, count, search or notification; customer role reads 0 internal rows at the DB; internal note does not move `last_updated`; resolved accepts notes not public; closed accepts nothing; agent untaken → TAKE_REQUIRED; limit 10,000 / 10,001.

## FB-14 — Knowledge articles
**Scope:** `knowledge_articles` table (+ `indexing_started_at`, derived state CASE), CRUD with ETag, publish (enqueue, 202), unpublish, archive, restore (DEC-110), retry, delete (allowed while indexing), list with `q` and derived `status`; UI D05, D06, D13, refetch 5 s then 15 s while indexing (DEC-142).
**Stories:** US-028, US-029, US-032, US-071.
**Tasks:** TASK-140 migration + RLS + data-layer tests (BE, S); TASK-141 CRUD + state mapping + 409 rules (BE, M); TASK-142 lifecycle actions (BE, M); TASK-143 D05/D06/D13 (FE, L); TASK-144 tests (AT, M).
**Tests:** mapping table per DEC-142; writes while indexing → ARTICLE_INDEXING; restore only from archived and never indexes; unpublish clears failure flag; agent/customer → 403; cross-tenant 404.

## FB-15 — Document upload
**Scope:** `POST …/knowledge/upload`: streamed size cap, magic bytes, UTF-8 TXT, encrypted PDF rejection, subprocess parse with limits, draft creation, no file kept; upload limits; UI D07.
**Stories:** US-030. **Tasks:** TASK-150 upload pipeline (BE, M); TASK-151 D07 (FE, S); TASK-152 tests with fixture files (AT, M).
**Tests:** 5,242,880 accepted / 5,242,881 rejected; spoofed extension; scanned PDF; encrypted; bomb/timeout; 400-page text PDF; temp file removed; no original stored; upload limits at limit and limit+1.

## FB-16 — Indexing and retrieval
**Scope:** chunker (200/40 tokens), `Embedder` interface + MiniLM + `FakeEmbedder`, `index_article` job with content_version CAS, deadline handling, `expire_stale_indexing` housekeeping, `knowledge_chunks` table, retrieval service (org + published + indexed version in the query, threshold 0.40, top-k 5).
**Stories:** US-031, US-033.
**Tasks:** TASK-160 chunks migration + RLS + data-layer tests (BE, S); TASK-161 chunker + embedder (BE, M); TASK-162 index job + CAS + deadline (BE, M); TASK-163 retrieval service (BE, M); TASK-164 retrieval isolation suite + cached real-model CI job (AT+DO, M).
**Tests:** no partial chunk set; edit → not retrievable until re-indexed; failure → not_live; worker stopped → failed after deadline then retry works; late run changes nothing; A never retrieves B; draft/archived never retrieved; dimension 384 assertion.

## FB-17 — AI provider, answer pipeline, evaluation harness
**Scope:** `LLMProvider` + google-genai implementation + `FakeProvider`, 15 s budget, one retry, breaker 5/60 s, global RPM ceiling; prompt builder (untrusted data blocks), structured output validation, cannot-answer handling; `ai_usage_logs`; `conversations`, `conversation_messages`, `conversation_message_sources` tables (SET NULL on article, DEC-118; index `conversations (organization_id, status)`, DEC-144); T1 deterministic suite; T2 evaluation harness.
**Stories:** US-021, US-022, US-023, US-026.
**Tasks:** TASK-170 migrations + RLS + data-layer tests (BE, M); TASK-171 provider + breaker (BE, M); TASK-172 prompt builder + validator (BE, M); TASK-173 evaluation set and harness (QA+AT, L).
**Evaluation set (DEC-169, DEC-170):** 100 questions across the two demo companies: 40 direct (single article), 20 multi-article, 15 insufficient evidence, 10 ambiguous, 10 injection, 5 cross-company. Fictional articles authored by the user, reviewed by the team. Targets: ≥ 90 % correctly cited over the 60 answerable; 100 % for insufficient-evidence, injection and cross-company; ambiguous pass when the AI asks for clarification or offers a human. Two judges recorded separately (DEC-146/147; Judge 2 named beforehand, Q-097). Key supplied only at runtime, never stored/logged/reported/in CI; ≤ 100 Gemini requests per day, stop at the budget.
**Tests:** T1 in CI with `FakeProvider`: timeout/5xx/429/breaker → fallback, no ticket; cited ids ⊆ retrieved; injection and leakage cases 100 %; no secrets or prompt text in logs. T2 manual run only (DoD A16).

## FB-18 — Customer chat and escalation
**Scope:** customer conversation endpoints (list with `resumable`, start, get, messages cursor, send with T1/T2/T3, confirm-resolution, escalate idempotent), chat limits per DEC-161 (approved DEC-170) with code CHAT_RATE_LIMITED (DEC-168), sources with `available`; UI C02 chat (two columns, AI notice, Talk to a human, chips incl. "Source no longer available"), C03 escalation dialog, composer switch after escalation.
**Stories:** US-020, US-024, US-025, US-027.
**Tasks:** TASK-180 conversation service + endpoints (BE, L); TASK-181 escalation → ticket + NOT-07 (BE, S); TASK-182 C02/C03 (FE, L); TASK-183 tests (AT, M).
**Tests:** one ticket per conversation under double submit; escalation works with provider down and with no articles; confirmed conversation closed and counted once; accepted customer message stored before the provider call; over-limit (4,001) not stored, no provider call; **DEC-161:** chat limit+1 → 429 CHAT_RATE_LIMITED with Retry-After, zero new message rows, zero provider calls, and the frontend keeps the text in the box; deleted cited article → `available=false`, no title.

## FB-19 — Staff linked conversation
**Scope:** `GET …/tickets/{id}/conversation` (scope-checked, lazy), G04 AI conversation tab without source chips (DEC-124).
**Stories:** US-048. **Tasks:** TASK-190 endpoint (BE, S); TASK-191 tab (FE, S); TASK-192 tests (AT, S).
**Tests:** staff without ticket access → 404; conversation without ticket unreadable by staff; plus QA §3a cases.

## FB-20 — Customer feedback
**Scope:** `feedback` table; `POST …/customer/tickets/{id}/feedback`; detail fields `feedback`, `can_rate`; UI C07.
**Stories:** US-059. **Tasks:** TASK-200 migration + endpoint (BE, S); TASK-201 C07 (FE, S); TASK-202 tests (AT, S).
**Tests:** only resolved; one per ticket; kept after reopen; no staff endpoint returns comments.

## FB-21 — Analytics
**Scope:** `GET …/analytics/tickets|conversations|satisfaction` (DEC-144); UI N03 with three independent cards, popovers, chart + table, small-sample caution (DEC-117).
**Stories:** US-060, US-061, US-062. **Tasks:** TASK-210 endpoints (BE, S); TASK-211 N03 (FE, M); TASK-212 tests with a known data set (AT, M).
**Tests:** bucket counts per BR-110 incl. reopen; AI counts five cases of US-061; per-star counts; isolation; **DEC-162:** agent and customer of the org → 403, a caller from another org → 404, for all three endpoints.

## FB-22 — Notifications UI
**Scope:** bell G09 (5 latest, DEC-121) and customer dropdown fed by `summary` polling (30 s visible + focus), N01 staff and customer pages with "Mark all as read" (DEC-114), "Mark as read" label, matching-event refetch (D10), G04 "New activity" banner.
**Stories:** US-054..US-058, US-070 (UI). **Tasks:** TASK-220 polling hook + bell (FE, M); TASK-221 N01 pages (FE, M); TASK-222 tests (AT, S).
**Tests:** text built from type + reference only; hidden tab pauses polling; mark-all only on N01; plus QA §3a cases.

## FB-23 — Hardening and demo readiness
**Scope:** full generated cross-tenant API suite across all routes; full data-layer suite; DEC-046 load test with `seed-load`; `seed-demo` fictional data (seed workspace list per DEC-156); security review against security.md and the ASVS baseline; log scan; restore drill (DevOps); fresh-clone setup test; developer and demo documentation; release-checklist inputs for Phase 8.
**Stories:** US-065, US-066; NFR-030, NFR-052, NFR-053, NFR-084.
**Tasks:** TASK-230 isolation suite completion (AT, M); TASK-231 load test + tuning (AT+BE, M); TASK-232 seed scripts (BE, M); TASK-233 security review record (TL+QA, M); TASK-234 docs + fresh-clone test (DO+QA, M).
**Pass criteria (QA F-09; test-strategy §9 release gate):** full isolation, data-layer and no-bypass suites green; p95 < 500 ms per endpoint group under the DEC-046 profile; log scan clean (no secrets, tokens, codes, passwords, emails, Gemini key); axe scan clean on all screen states; fresh-clone setup succeeds from the docs; restore drill followed by green assertions and data-layer suite; real-Safari smoke recorded (DEC-171); no open S1/S2.
**Batch checklist:** no feature work in this batch; any defect found becomes a DEF-### and a fix batch.

## Assumptions (ASM-IDs)
- ASM-045: relative sizes S/M/L map to the indicative ideal-days above for one part-time developer; no calendar commitment (scope-based sprints, DEC-170).
- ASM-046: full-stack batches (backend + frontend + tests in one batch) satisfy DEC-120 "batches per feature"; if the user prefers backend and frontend reviewed separately, batches split along that line without changing scope.

## Risks (RSK-IDs)
- RSK-053: large security-critical batches; mitigated by the FB-02a/FB-02b split, the FB-07a/b split option, the size rule, and Architect co-review of FB-02a, FB-02b and FB-07.
- RSK-054: closed — DEC-161 approved (DEC-170), FB-18 unblocked.

## Open questions (Q-IDs)
- Q-097: Judge 2 (human support agent) named before the T2 evaluation (FB-17/FB-18 Done, Sprint 5 exit).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft, shaped as DEC-120 feature batches | Technical Lead |
| 0.2 | 2026-12-26 | Phase 5 review fixes: FB-02 split into FB-02a/FB-02b with registry completeness test, F-08 catalog checks, `users` column-grant test, pool-leak on both sessionmakers, residual expected-failure tests; FB-07 co-review tests 1-10 and FB-07a/b split option; FB-06 owns the generated isolation-suite harness as exit criterion (F-16); DEC-164 tests in FB-11/FB-12; DEC-165, DEC-166, DEC-167 tests in FB-01/FB-03/FB-10; FB-21 per DEC-162 (F-01, QA F-02); FB-18 references DEC-161; FB-00 judged against environments.md budget (QA F-08); FB-23 pass criteria (QA F-09); limit and limit+1 per key (QA F-11) | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review. User decisions applied: DEC-161 (FB-18 unblocked, tests), DEC-149 values and F-09 reset-confirm limit in FB-03/FB-05/FB-07/FB-11 tests, DEC-150 verify-first with absence tests, DEC-157 tools, DEC-169/DEC-170 evaluation set in FB-17, DEC-171 Safari-only smoke in FB-23, `main` branch and first-commit rule in FB-01 | Technical Lead |
