---
title: API Conventions
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: Solution Architect (docs/reviews/phase-5-architect-review.md, APPROVE WITH CHANGES), QA Engineer (docs/reviews/phase-5-qa-review.md, APPROVE WITH CHANGES); v0.2 resolves the findings addressed to the Tech Lead
approved_by: (pending)
source_refs: [PRD §13.5, §5.3-5.4, ADR-004, ADR-013, ADR-014, ADR-016, ADR-017, BR-002, BR-162, NFR-006, NFR-031, NFR-097, NFR-099, NFR-103, NFR-110, DEC-046, DEC-061, DEC-069, DEC-090, DEC-120, DEC-121, DEC-127, DEC-140..DEC-144, DEC-148..DEC-155, DEC-161..DEC-170, docs/designs/wireframes.md shared copy, module-3/4/5 copy keys, docs/reviews/phase-4-architect-final-review.md, docs/reviews/phase-5-architect-review.md, docs/reviews/phase-5-qa-review.md]
---

# API Conventions

## Purpose
Rules every endpoint in `docs/api/openapi.yaml` follows, so backend, frontend and tests share one behaviour. Where this file and the OpenAPI file disagree, raise it with the Tech Lead; neither silently wins.

Status: **Draft** (Phase 5 drafted in parallel with the Phase 4 gate, DEC-119). Nothing is approved or implemented.

## Content

### 1. Base path, versioning, transport
- All endpoints are under `/api/v1` (PRD §13). The SPA calls the same-site path through the web proxy (ADR-014); no cross-site API host.
- **Versioning:** additive changes (new endpoint, new optional field, new enum value in a *response* the client ignores safely) stay in v1. Removing or renaming a field, changing a type, making a request field required, or changing an error code is breaking and needs `/api/v2` plus a change-log entry. No v2 exists in the MVP.
- JSON only (`application/json; charset=utf-8`), except the upload (`multipart/form-data`). Unknown request fields are rejected (`additionalProperties: false` → 422 `not_allowed`), so a client cannot smuggle `organization_id`, `status`, `assignee`, `visibility` or similar (US-034 AC5-6, US-050 AC4).
- Timestamps: ISO 8601 UTC with `Z` (NFR-042). IDs: UUID strings. The ticket reference (`SUP-000123`, DEC-047) is display-only; paths use the ticket UUID (review F-17).
- OpenAPI/Swagger UI is served only when `APP_ENV=development` (ADR-004, ADR-011).

### 2. Tenant scoping and route families (DEC-148)
| Family | Path prefix | Who | Tenant source |
|---|---|---|---|
| Health | `/health/*` | anyone | none; no tenant data (US-066) |
| Auth, own account | `/auth/*`, `/users/me*` | anyone / own account | none (global account) |
| Portal (pre-membership) | `/portal/{workspace_name}*` | visitor or logged-in account | workspace name → `portal_org_by_workspace`; writes only through definer functions |
| Invitation token flows | `/invitations/*` (token in the **body**) | link holder | token row (definer functions) |
| Staff | `/organizations/{organization_id}/...` | owner, admin, agent | active membership of the caller in the path org (ADR-013 R1) |
| Customer | `/organizations/{organization_id}/customer/...` | customer | same |
| Notifications | `/organizations/{organization_id}/notifications*` | any active member | same; recipient = caller's membership |

Rules:
1. The path org only names the target; authority is the caller's **active** membership there. Pending and inactive memberships count as none (R5). No body or query field carries an org id.
2. Customer-facing data is served **only** by the `/customer/` family and by notifications. Those DTOs never contain internal notes, staff identity (`author_kind: support_team` only, DEC-102), staff-only history (no actor; only `created` and status changes T-02..T-07 incl. T-04 and reopen; assignment-driven status changes T-01, T-09 and the T-08 requeue are staff-only and never move `last_updated`, DEC-164), `updated_at` (customers get `last_updated` = `customer_activity_at`, DEC-140) or the customer's inactive flag (BR-167).
3. A customer session on a staff path → 403 `FORBIDDEN`. A staff session of the same org on a `/customer/` path → 403 `FORBIDDEN` (BR-163). Both are role denials on resources the caller may know exist. **Explicit exceptions (review F-06):**
   - `GET /organizations/{org}/categories` **without** `include` is allowed for every active member, customers included (P-70; needed by C03/C04). `include=usage` → 403 for agents and customers.
   - `/organizations/{org}/notifications*` is allowed for every active member (recipient-scoped).
   - Analytics: owner, admin only; agent/customer of the same org → 403 (DEC-162).
   The generated isolation suite takes the expected status per operation and role from a table derived from `openapi.yaml` (each operation's documented roles), never from the path prefix alone.
4. Tokens (invitation, reset) and emails never appear in a URL query string or an API path (DEC-069). The SPA route `/invite/:token` and `/reset-password/:token` carry the token (ASM-026); the SPA posts it in the body.

### 3. Response envelope
Success:
```json
{ "data": { ... } | [ ... ], "meta": { } }
```
Error:
```json
{ "error": { "code": "TICKET_STATE_CHANGED", "message": "The ticket changed.", "details": { } } }
```
- `meta` is always present (empty object when nothing applies).
- `message` is a developer-facing English default. **The UI never shows `message`;** it shows the copy key mapped from `code` (section 5).
- The request id is returned in the `X-Request-ID` header and written to logs; it is **not** in the body, so two identical errors have byte-identical bodies (required for the 404 non-disclosure test, review F-12).
- No stack traces, SQL, internal ids of other tenants, file paths or provider error text in any body (NFR-044).
- **Caching (DEC-167):** every `/api/v1` response, health included, sends `Cache-Control: no-store` and `Pragma: no-cache`, set once in middleware, so tokens, one-time invitation links, customer emails and ticket content are never cached. ETag/If-Match (section 7) is validation, not caching, and is unaffected.
- **Closed customer schemas (DEC-165):** customer-family, notification and lookup response schemas have `additionalProperties: false`; serializers must not add fields.

### 4. HTTP status usage
| Status | Use |
|---|---|
| 200 | Read, update, idempotent action that changed or confirmed state |
| 201 | Resource created (also an action that creates: invite, register, chat exchange, escalation) |
| 202 | Accepted for async work: reset request, code send, publish, retry indexing |
| 204 | Success with no body (logout, delete, password change, reset confirm) |
| 400 | Invalid secret token or code (`INVITATION_INVALID`, `RESET_TOKEN_INVALID`, `CODE_INVALID`, `CURRENT_PASSWORD_INVALID`) |
| 401 | `UNAUTHENTICATED` (no/expired/invalid access token, revoked session) and `AUTH_FAILED` (login) |
| 403 | Role denial on a knowable resource (`FORBIDDEN`), `TAKE_REQUIRED`, `INVITATION_ACCOUNT_MISMATCH`, `CSRF_REJECTED` |
| 404 | `NOT_FOUND` - identical body for "does not exist", "other tenant", "not in your scope" (BR-002, R4). `CUSTOMER_NOT_FOUND` for the lookup |
| 409 | State conflicts (section 5); `STALE_RESOURCE` (section 7); `ACCOUNT_EXISTS`, `JOIN_FAILED` |
| 413 | `PAYLOAD_TOO_LARGE`, `UPLOAD_TOO_LARGE` |
| 415 | `UPLOAD_TYPE_NOT_SUPPORTED` |
| 422 | `VALIDATION_FAILED` (section 6); `UPLOAD_NO_TEXT`, `UPLOAD_UNREADABLE` |
| 429 | `RATE_LIMITED`, `CHAT_RATE_LIMITED` (section 9) |
| 500 | `INTERNAL_ERROR` (generic) |
| 503 | `SERVICE_UNAVAILABLE` (DB pool timeout, ADR-005/DEC-064; not ready) |

403 vs 404 detail: a role that may never use an org-level collection (agent → members list, customer → staff ticket list) gets 403. A specific row outside the caller's scope (another agent's ticket, another customer's ticket, a note id requested by a customer) gets 404. A caller with no active membership in the path org always gets the uniform 404, whatever the endpoint. Analytics follows the same rule (DEC-162, confirmed by the user in DEC-163): agent or customer of the org → 403, another org → 404.

### 5. Error codes and UI copy keys (DEC-151)
Codes are `SCREAMING_SNAKE`, stable, and listed in the `ErrorCode` enum. Generic security codes have **one body for every cause**.

| Code | HTTP | Meaning | UI copy key |
|---|---|---|---|
| UNAUTHENTICATED | 401 | token missing/expired/revoked | (refresh once, then A04/A09 with session-ended notice) |
| FORBIDDEN | 403 | role denial | MEM_FORBIDDEN (admin screens), else A17 |
| NOT_FOUND | 404 | not found or no access | A17 or NA_TICKET (only for a ticket loaded earlier in the view) |
| VALIDATION_FAILED | 422 | field rules | per field + rule, table in section 6a |
| STALE_RESOURCE | 409 | If-Match mismatch | MEM_STALE, CAT_STALE, ART_STALE, or refetch + SERVER |
| RATE_LIMITED | 429 | throttled | THROTTLE |
| CSRF_REJECTED | 403 | refresh/logout without header/Origin | (treated as logged out) |
| PAYLOAD_TOO_LARGE | 413 | body over endpoint cap | SERVER (should not occur via UI) |
| SERVICE_UNAVAILABLE / INTERNAL_ERROR | 503 / 500 | generic | SERVER |
| AUTH_FAILED | 401 | wrong email, wrong password, soft lock, inactive portal membership | LOGIN_FAIL + LOGIN_HELP_STAFF / LOGIN_HELP_PORTAL |
| ACCOUNT_EXISTS | 409 | email has an account | EXISTS_OWNER (A02) / EXISTS_CUSTOMER (A08) |
| RESET_TOKEN_INVALID | 400 | used/expired/invalid reset link | RESET_INVALID |
| CURRENT_PASSWORD_INVALID | 400 | wrong current password | PW_CURRENT_WRONG |
| JOIN_FAILED | 409 | any join failure | JOIN_FAIL |
| INVITATION_INVALID | 400 | used/expired/revoked/superseded/never-issued link | LINK_INVALID |
| CODE_INVALID | 400 | wrong/expired/used/invalidated code | CODE_INVALID |
| INVITATION_ACCOUNT_MISMATCH | 403 | logged in as another account | A13 wrong-account text |
| INVITATION_REQUIRES_LOGIN | 409 | invited email now has an account | A12 |
| EMAIL_VERIFICATION_REQUIRED | 409 | accept with unverified email | A13 verify step |
| MEMBERSHIP_EXISTS | 409 | already a member of that org (BR-160) | A13 existing-membership text |
| WORKSPACE_NAME_TAKEN | 409 | workspace name used | A03 field error |
| INVITE_DUP_MEMBER / INVITE_DUP_PENDING | 409 | BR-160 at creation | INVITE_DUP_MEMBER / INVITE_DUP_PENDING |
| INVITE_NOT_PENDING | 409 | re-issue/revoke on a non-pending row or no open link | INVITE_NOT_PENDING |
| LAST_OWNER | 409 | would leave no active owner | ROLE_LAST_OWNER |
| ROLE_CHANGE_NOT_ALLOWED | 409 | customer↔staff | MEM_FORBIDDEN |
| MEMBER_STATE_CHANGED | 409 | e.g. reactivate a pending row | MEM_STALE |
| CUSTOMER_NOT_FOUND | 404 | lookup or create miss, any cause | CUSTOMER_NOT_FOUND |
| CATEGORY_NAME_TAKEN / CATEGORY_IN_USE / CATEGORY_LAST | 409 | BR-056 | CAT_DUP / CAT_IN_USE / CAT_LAST |
| TAKE_CONFLICT | 409 | already assigned; never names who | TAKE_CONFLICT |
| TAKE_REQUIRED | 403 | agent posts on an untaken ticket | no copy key: the UI refetches the ticket and shows the disabled composer with "Take this ticket to reply" (G04); typed text stays in the box |
| ASSIGNEE_INELIGIBLE | 409 | inactive/customer/other org | ASSIGN_BAD_PERSON |
| TICKET_STATE_CHANGED | 409 | `from_status` or state precondition failed | STATUS_REJECTED / ASSIGN_BAD_STATE |
| TRANSITION_NOT_ALLOWED | 409 | not in BR-041 (details.allowed_targets) | STATUS_REJECTED |
| TICKET_NOT_ACCEPTING_REPLIES / _NOTES | 409 | BR-054 | REPLY_REJECTED / NOTE_REJECTED |
| FEEDBACK_EXISTS / FEEDBACK_NOT_ALLOWED | 409 | BR-100 | SERVER toast, then refetch: FEEDBACK_EXISTS shows the stored rating read-only; FEEDBACK_NOT_ALLOWED hides the rating panel (ticket no longer resolved) |
| CONVERSATION_ESCALATED / CONVERSATION_CLOSED / CONVERSATION_NOT_ANSWERED | 409 | BR-074..076 | ESCALATED: composer switches to "Message our support team" and the text is kept for posting to `details.ticket_id`; CLOSED: composer replaced by the "start a new conversation" action, text kept; NOT_ANSWERED: confirm button hidden after refetch. No toast text beyond SERVER |
| CHAT_RATE_LIMITED | 429 | chat limits (DEC-168); throttled message not stored, no AI call (DEC-161) | CHAT_THROTTLE; text stays in the box |
| ARTICLE_INDEXING | 409 | write while indexing (DEC-112) | ART_BUSY |
| ARTICLE_STATE_CONFLICT | 409 | action invalid in current state | ART_STALE |
| UPLOAD_TOO_LARGE / UPLOAD_TYPE_NOT_SUPPORTED / UPLOAD_NO_TEXT / UPLOAD_UNREADABLE | 413/415/422/422 | ADR-010 | UP_BIG / UP_TYPE / UP_SCANNED / UP_UNREADABLE |

Generic-response guarantees (tested byte-for-byte): `NOT_FOUND`, `AUTH_FAILED`, `RATE_LIMITED` (identity), `INVITATION_INVALID`, `CODE_INVALID`, `RESET_TOKEN_INVALID`, `JOIN_FAILED`, `CUSTOMER_NOT_FOUND`, and the `202` of reset request. `INVITE_DUP_*` messages name only the caller's own organization.

### 6. Validation and field limits (BR-162, NFR-110, NFR-090)
- Strings are trimmed (leading/trailing whitespace) by the API before validation and storage; lengths are counted in Unicode code points; `minLength: 1` means non-empty after trimming. Values are **rejected, never truncated**.
- 422 body: `details.fields = [{field, rule, limit?}]`; `rule` ∈ `required, too_short, too_long, invalid_format, invalid_value, not_allowed, immutable, reserved, password_too_short, password_too_long, password_common, page_size_exceeded`. The UI maps `field + rule` to its copy key (section 6a) and prints `limit`.
- Passwords are not trimmed (NFR-090: spaces allowed, no truncation).

| Field | Limit | Field | Limit |
|---|---|---|---|
| Person name | 1-100 | Ticket subject | 1-200 |
| Organization name | 1-100 | Ticket description | 1-10,000 |
| Support information | 0-2,000 | Ticket message (reply, customer reply, note) | 1-10,000 |
| Category name | 1-50 | Customer chat message | 1-4,000 |
| Article title | 1-200 | Feedback comment | 0-2,000 |
| Article content | 1-10,485,760 (DEC-065) | Email | ≤ 254 (DEC-070) |
| Password | 12-128 (NFR-090) | Workspace name | `^[a-z0-9-]{3,40}$`, not reserved (DEC-047) |
| Ticket search `q` | 1-100 (DEC-154) | Member search `q` | 1-254 |
| Article search `q` | 1-200 | Verification code | 6 digits |

The DB enforces the same limits with CHECK constraints (data-model §1); tests cover limit and limit+1 at API and DB.

### 6a. VALIDATION_FAILED: field + rule → copy key (QA F-07)
Copy keys are the exact strings in `docs/designs` (DEC-121 renames applied). `too_short` on a field with minimum 1 is reported as `required`.

| Screen(s) | Field | Rule | Copy key |
|---|---|---|---|
| A02, A08, A16 | `name` | required / too_long | NAME_EMPTY / NAME_LONG |
| D04 (invite) | `name` | required / too_long | INVITE_NAME_EMPTY / NAME_LONG |
| all email fields | `email` | invalid_format / too_long | EMAIL_BAD / EMAIL_LONG |
| A02, A08, A11, A15, A16 | `password`, `new_password` | required / password_too_short / password_too_long / password_common | PW_EMPTY / PW_SHORT / PW_LONG / PW_COMMON |
| A03 | `name` (organization) | required / too_long | A03 inline: "Enter an organization name (1 to 100 characters)." / "Organization name must be 100 characters or fewer." |
| A03 | `workspace_name` | too_short or too_long / invalid_format / reserved | A03 inline: "Workspace name must be 3 to 40 characters." / "Use only lowercase letters, numbers and hyphens." / "This workspace name is reserved. Choose another." (taken = 409 WORKSPACE_NAME_TAKEN) |
| D09 | `name` / `support_info` | required, too_long / too_long | SET_NAME_EMPTY, SET_NAME_LONG / SET_SUPPORT_LONG |
| D08 | `name` (category) | required / too_long | CATNAME_EMPTY / CAT_LONG |
| C03, C04 | `subject` / `description` / `category_id` | required, too_long / required, too_long / required | SUBJECT_EMPTY, SUBJECT_LONG / DESC_EMPTY_CUSTOMER, DESC_LONG / CATEGORY_REQUIRED |
| G05 | `subject` / `description` / `category_id` | required, too_long / required, too_long / required | SUBJECT_EMPTY, SUBJECT_LONG / DESC_EMPTY_STAFF, DESC_LONG / CATEGORY_REQUIRED |
| G04 composer | `body` (visibility public / internal) | required / too_long | MSG_EMPTY_PUBLIC or MSG_EMPTY_NOTE / MSG_LONG |
| C06 | `body` | required / too_long | REPLY_EMPTY / REPLY_LONG |
| C02 | `content` | required / too_long | CHAT_EMPTY / CHAT_LONG |
| C07 | `rating` / `comment` | required, invalid_value / too_long | RATING_EMPTY / COMMENT_LONG |
| D06 | `title` / `content` | required, too_long / required, too_long | ART_TITLE_EMPTY, ART_TITLE_LONG / ART_CONTENT_EMPTY, ART_CONTENT_LONG |
| A11, A13 | `code` | invalid_format | CODE_INVALID |
| any | unknown field | not_allowed | SERVER (cannot occur from the UI) |
| lists | `page_size` | page_size_exceeded | SERVER (cannot occur from the UI) |

### 7. Concurrency (DEC-151)
- **ETag / If-Match** on organization settings, members, categories and articles. Responses carry a weak `ETag` derived from the row's version (`updated_at`, plus `content_version` for articles). Mutations accept `If-Match`; a mismatch → 409 `STALE_RESOURCE` and no change. `If-Match` is optional at the protocol level (scripts and tests may omit it); the SPA always sends it.
- **Tickets use semantic preconditions instead of ETags**, because unrelated activity (a new message) changes the row: status changes send `from_status`; take uses `assigned IS NULL AND status='open'`; assign re-checks state and assignee under row locks. Failures → 409 `TICKET_STATE_CHANGED` / `TAKE_CONFLICT` / `ASSIGNEE_INELIGIBLE`. Priority/category updates accept `If-Match` (ETag of the ticket's detail fields only).
- Server-side guards are the authority (RSK-044); the UI "We refreshed it" copy follows any 409.

### 8. Pagination, filtering, sorting (DEC-046, DEC-151, DEC-154)
- **Offset pages for lists** (tickets, members, articles, notifications, conversations): `page` (≥ 1, default 1) and `page_size` (default 25, max 100; above max → 422 `page_size_exceeded`). `meta = {page, page_size, total, total_pages}`; `total` is the count within the caller's scope (US-040 AC4). Every list has a deterministic order with `id` as the last tie-breaker, so pages never duplicate or skip rows between requests with no writes.
- **Cursor pages for threads** (ticket messages, ticket history, conversation messages, linked conversation): `cursor` + `limit` (default 25, max 100), chronological ascending by `(created_at, id)`. `meta = {limit, total, next_cursor, prev_cursor}`. The cursor is opaque (base64 of `created_at,id`, signed with `HMAC_KEY` so it cannot be forged into another ticket). For customers `total` and paging count public messages only (US-052 AC1).
- **Not paginated:** categories (alphabetical; organizations hold few categories), assignable staff, `GET /organizations` (own workspaces), notification summary (5 latest, DEC-121/DEC-141).
- **Filters** are explicit query parameters only (PRD §13.5, BR-169). Comma-separated lists for multi-value filters (`status=assigned,in_progress`), plus the `active` keyword (every status except resolved and closed, ASM-034). Unknown values → 422.
- **Sorting:** `sort=<field>` ascending, `sort=-<field>` descending, one field, whitelisted per endpoint. Priority sorts urgent > high > medium > low.
- **Search:** case-insensitive substring (`ILIKE` with `%`, `_` and `\` escaped) on the documented columns only. Ticket `q` also matches a reference exactly (`SUP-000118`, `000118` or `118`). Ticket search never touches message text (US-040 AC5). Member search runs through `memberships` joined to `users` in the current org; pending rows match `invited_name`/`invited_email` (review F-11).

### 9. Rate limits (ADR-016, DEC-152, DEC-149, DEC-161)
- One generic body per class. **Identity / anti-enumeration endpoints** (register, login, reset request/confirm, join, invitation lookup/code/verify/complete/accept, customer lookup, password change) return 429 `RATE_LIMITED` with **no `Retry-After` and no `RateLimit-*` headers**, because a per-key wait time could reveal account or lock state (NFR-097, NFR-099, NFR-103; answers design F-14: keep "wait a while" copy).
- **Operational endpoints** (chat, upload, invitation create/re-issue) return 429 with `Retry-After` (seconds). Chat uses `CHAT_RATE_LIMITED`.
- `RateLimit-*` headers are not emitted in the MVP.
- Values: ADR-016 (approved) plus, approved by the user in DEC-170:
  - staff customer lookup: 20 per staff membership per hour, 200 per organization per hour (identity class);
  - invitation create + re-issue: 30 per admin membership per hour (operational, Retry-After);
  - password change with a wrong current password: 10 failures per account per hour (identity class; not counted toward the NFR-091 soft lock);
  - password-reset confirm: per IP 10 per hour, progressively stricter after repeated failures, no account key (Architect F-09);
  - request body caps (section 12).
  The Architect records these in ADR-016 through change-log.
- **Chat (DEC-161, approved DEC-170):** the chat limit is checked before any write. Over the limit: 429 `CHAT_RATE_LIMITED` with Retry-After, no message row, no AI call; the client keeps the text in the input box. BR-072 "stored" applies only to an accepted message whose provider call fails.
- Client IP = trusted-proxy derivation only (DEC-066). Every throttle writes `security_events`.

### 10. Authentication and CSRF (ADR-014)
- `Authorization: Bearer <access token>` on every protected call. On 401 the SPA calls `POST /auth/refresh` once and retries; a second 401 ends the session (A04 / A09 with notice).
- Only `/auth/refresh` and `/auth/logout` use the `sa_refresh` cookie; they require `X-SupportAI-CSRF: 1` and an allow-listed `Origin`. The fetch wrapper sends `credentials: 'include'` only to those two.
- Register (owner and customer) and login return the access token in the body and set the refresh cookie. Invited-signup completion and password reset do **not** start a session.
- Return path after session end (design F-16, DEC-155): handled only in the SPA (router state, same-origin relative path starting with a single `/`, allow-listed route prefixes); the API takes no redirect parameter.

### 11. Idempotency (DEC-153)
No generic `Idempotency-Key` in the MVP (it needs a new table). Natural idempotency instead:
| Operation | Repeat behaviour |
|---|---|
| Escalate conversation | 200 with the existing ticket (UNIQUE `conversation_id`, US-024 AC2) |
| Confirm resolution | 200, no new record (US-025 AC6) |
| Mark one / all notifications read | 200, unchanged |
| Logout | 204 |
| Take | second request from the same agent → 409 `TAKE_CONFLICT` (the UI already shows it taken) |
| Ticket create, message post, chat send | not idempotent; the UI disables submit while pending |

### 12. Request size limits (DEC-149, approved DEC-170)
Edge/body caps: default JSON body 256 KiB; article create/update 44 MiB (10,485,760 code points × 4 bytes + JSON overhead); upload 5,242,880 bytes per file checked while streaming, multipart total cap 6 MiB. Over cap → 413.

### 13. Logging and privacy rules for API code
- Access logs record the route template (`/organizations/{organization_id}/tickets/{ticket_id}`), status, duration, request id, client IP - never bodies, tokens, codes, passwords or emails (DEC-069).
- Emails in `security_events` and the customer-lookup audit row are HMAC only (DEC-054, DEC-143).
- Notification payloads carry type, ticket id and reference only (DEC-044); the UI builds the text (ASM-032).

### 14. Notifications polling (ADR-017, DEC-141, DEC-121)
`GET …/notifications/summary` every 30 s while the tab is visible and on focus; one request feeds the bell (5 latest), the unread badge, the D10 matching-event refetch and the G04 banner. Opening a notification marks it read (`PATCH …/notifications/{id}`); "Mark all as read" only on N01 (`POST …/mark-all-read`).

### 15. Async state endpoints (DEC-045, DEC-112, DEC-142)
Article `state` is derived by the server (draft, indexing, published, not_live, archived) with `publish_failed`, `indexing_started_at`, `slow`; the list filter uses the same expression. Client refetch while a row is indexing: 5 s for the first 2 minutes, then 15 s, paused while hidden (DEC-142).

### 16. Contract testing
- Backend: schema snapshot test that the FastAPI-generated OpenAPI (read in-process via `app.openapi()`, so the docs UI stays development-only) matches this file for paths, methods, required fields and error codes (diff reviewed in each feature batch).
- Contract tests validate **responses strictly** against the closed schemas (DEC-165).
- The cross-tenant API suite (tenant-isolation.md §5.2) is generated from this file's `{organization_id}` routes, with per-operation role expectations (section 2 rule 3). The generator harness is an exit criterion of FB-06, the first batch with `{organization_id}` routes; each later batch extends it with its routes (review F-16).
- The generated suite **recursively asserts** that no customer-family or notification response contains the keys `updated_at`, `priority`, `assignee`, `visibility`, `actor`, `is_active`, `internal`, a staff `author` object or any staff `membership_id` (DEC-165).
- Every response is checked for `Cache-Control: no-store` (DEC-167).
- Frontend types are generated from this file (openapi-typescript, tool list approved in DEC-170; the install is still asked at execution) so request/response shapes cannot drift silently.

## Assumptions (ASM-IDs)
- ASM-041: offset pagination with exact `total` is fast enough at the DEC-046 load profile (≤ 2,000 tickets per org); verified by the load test.
- ASM-042: the invitation link origin is a config value `APP_ORIGIN` (ASM-037).

## Risks (RSK-IDs)
- RSK-051: error-code/copy-key mapping drifts between backend, frontend and design. Mitigation: one generated `ErrorCode` type, a frontend mapping test that fails on an unmapped code.

## Open questions (Q-IDs)
- None open for this file. Q-099 answered by DEC-162; Q-098 answered by DEC-161 (approved DEC-170). Both are applied.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft; folds in the Phase 4 Architect final review additions and DEC-140..DEC-144, DEC-121, DEC-127 | Technical Lead |
| 0.2 | 2026-12-26 | Phase 5 review fixes: analytics exception removed, 403/404 per DEC-162 (Architect F-01, QA F-02); role-route exceptions listed (F-06); DEC-164 customer history rule; DEC-165 closed schemas and forbidden-key assertion; DEC-167 no-store; DEC-168 chat code with storage pending DEC-161; section 6a field+rule→copy key table and visible outcomes for refetch codes (QA F-07); generated suite as FB-06 exit (F-16); Q-098/Q-099 open items removed | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review. User decisions DEC-169/DEC-170 applied: DEC-161 chat throttle behaviour; DEC-149 values and the F-09 reset-confirm limit in §9 and §12; tool approval noted in §16. Section 6a field+rule→copy key table added | Technical Lead |
