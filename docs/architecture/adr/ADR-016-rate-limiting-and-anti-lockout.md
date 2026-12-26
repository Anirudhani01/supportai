---
title: "ADR-016: Rate limiting, progressive tightening and anti-lockout"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-051, DEC-052, DEC-066 approved; Q-034 security part answered); v1.1 chat-throttle amendment approved (DEC-161, DEC-170); v1.2 values approved (DEC-149, F-09, DEC-170)
version: 1.2
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073); User, 2026-12-26 (DEC-170)
source_refs: [PRD §15.1, NFR-008, NFR-085, NFR-091, NFR-096, NFR-100, NFR-103..105, NFR-107, NFR-108, BR-147, BR-152..155, BR-157, BR-158, BR-165, DEC-029, DEC-034, RSK-019, RSK-027, RSK-030, RSK-032, DEC-051, DEC-052, DEC-104, DEC-143, DEC-149, DEC-152, DEC-161, DEC-168, DEC-170]
---

# ADR-016: Rate limiting and anti-lockout

## Context
DEC-029: server-side limits by IP and by account/email, progressively stricter. DEC-034: final values are deferred to the Architect, starting from 10/IP/hour and 5/email/hour, and **repeated failures must not lock another person out** (BR-158/NFR-108). This works without Redis (zero cost).

## Decision
**Mechanism:** a PostgreSQL table `rate_limit_counters(key, window_start, count, failure_streak, blocked_until)`, updated with `INSERT … ON CONFLICT DO UPDATE` in its own short transaction (ADR-005 pattern C, so counts survive a rollback). Keys are namespaced: `reg:ip:<ip>`, `reg:email:<hmac>`, `join:acct:<user_id>`, etc. Throttled responses are HTTP 429 with one generic body (NFR-103), and the event is recorded in `security_events`.

**Client-IP derivation (DevOps F-01, TL F-13b, DEC-066, approved by DEC-073):**
- Config `TRUSTED_PROXY_CIDRS` (list; default empty = trust no proxy).
- The client IP is the socket peer address **unless** the peer is inside a trusted CIDR. Then `X-Forwarded-For` is read **right to left**, skipping addresses inside trusted CIDRs; the first untrusted address is the client IP. If the header is missing or malformed, the peer address is used. `X-Forwarded-For` from an untrusted peer is ignored entirely, so a client cannot spoof its IP.
- Implemented once in a middleware (Uvicorn's proxy-headers support with `forwarded_allow_ips` may be used if it gives exactly this behaviour; to be confirmed by the Tech Lead, UNVERIFIED) and exposed as `request.state.client_ip`. Nothing else reads the header.
- **Local Compose:** the web proxy (Vite dev server or demo proxy) sets `X-Forwarded-For`, and `TRUSTED_PROXY_CIDRS` is the fixed Compose network subnet. Because Docker port publishing often presents the host browser as the Docker gateway address, all local browser traffic may still share one IP. That is acceptable for a single developer. Per-IP tests therefore call the API in-process (test client with an explicit peer address) or send `X-Forwarded-For` from a trusted test peer.
- **Load test (DEC-046):** excludes the rate-limited auth endpoints already; the remaining limits (chat, upload) are not in the load mix. No limit bypass flag exists.
- **Deployment:** `TRUSTED_PROXY_CIDRS` = the host's proxy range only (pre-deploy checklist, deployment-topology.md §4).

**What counts as a "failure" for progressive escalation (TL F-13a):** an attempt that was throttled (429), or a registration that received the "email already registered" response, or a failed login or failed code. Input-validation errors (weak password, malformed email, over-length field) are **not** failures and never extend a block, so a real user who mistypes a password policy three times is not penalised.

**Anti-lockout principle:** progressive escalation applies only to **source keys** (IP), never to the victim's identity keys. Identity keys (email/account) count only actions that the legitimate holder never needs, or that only the holder can perform.

| Flow | Limits (approved values, DEC-073) | Why the legitimate holder is not locked out |
|---|---|---|
| Owner signup + customer registration | Per IP: 10/hour; after 3 consecutive failures the IP block doubles (1 h → 2 h → … ≤ 24 h); a success resets the streak. Per email: 5/hour, counting **only** attempts that get the "email already registered" response; validation failures are not counted; no escalation on the email key | A new-email holder is never counted against their email. An existing-email holder doesn't need registration (they log in and join) |
| Join this workspace | Per authenticated account 5/hour; per IP 30/hour (not subject to the registration IP penalty) | Only the authenticated holder can consume their account key |
| Login | Account soft lock per NFR-091 (approved); per IP 30 failed/hour, progressive. A successful password reset clears the soft lock (approved, DEC-073) | Reset gives the holder a way back (RSK-030) |
| Reset request | Per account 3/hour (NFR-096, approved); per IP 10/hour; same response when throttled | — |
| Reset confirm (v1.2, Phase 5 review F-09, approved DEC-170) | Per IP 10/hour; progressive like the other source keys (after 3 consecutive failures the IP block doubles, 1 h → 2 h → … ≤ 24 h; a success resets the streak). No account key: the token is the secret. Identity 429 with no Retry-After (DEC-152) | Only a source key is counted; the holder can retry from another network or request a new link |
| Password change, wrong current password (v1.2, DEC-149(3), approved DEC-170) | Per account 10 failures/hour → identity 429 (no Retry-After). Not counted toward the NFR-091 login soft lock | Only the authenticated holder can consume the key; login is never blocked by it |
| Invite code (NFR-107) | Code: 6 digits, 10 min, 5 wrong attempts invalidate it; 3 sends per invitation per hour; per IP 10 verify attempts/hour; no escalation on the invitation key; admin re-issue resets it | Worst case the intended agent waits ≤ 1 h or asks the admin to re-issue (BA note on BR-158) |
| Invite redemption / accept | Per IP 10/hour; per account 5/hour (accept) | as above |
| Invitation create + re-issue (v1.2, DEC-149(2), approved DEC-170) | Per admin membership 30/hour; operational 429 with Retry-After (DEC-152) | Counts only the admin's own actions |
| Staff customer lookup (v1.2, DEC-149(1), approved DEC-170; BR-165, DEC-104, DEC-143) | Per staff membership 20/hour; per organization 200/hour; identity 429 with no Retry-After (DEC-152); every call, including throttled ones, writes `security_events`, and every lookup writes the `audit_logs` row | The per-org cap needs at least 10 staff accounts to exhaust; one compromised account cannot block colleagues |
| Chat (AI) | Per customer membership 5/min and 20/hour; per org 300 AI calls/hour; global ceiling `GEMINI_MAX_RPM` | v1.1 (DEC-161, approved by the user in DEC-170): the limit is checked **before** anything is written; a throttled message is **not stored** and no AI call is made; the server returns 429 `CHAT_RATE_LIMITED` with Retry-After (DEC-152, DEC-168) and the client keeps the text in the input box (design CHAT_THROTTLE), so the message is not lost (US-021 AC5) and a resend creates no duplicate. BR-072 (message stored) applies only to a message the server accepted whose provider call then failed, not to throttling. Ticket creation is not limited by the chat limit |
| Upload | Per admin membership 20/hour; per org 50/day | — |
| Monitoring | Record every failed/throttled attempt; flag an IP with > 20 throttled/hour or an email (HMAC) with > 10/hour for operator review (queryable table; no UI, Q-018) | — |

**BR-153 compliance note (TL F-13c):** the email key returns 429 only after an email has already received the "already registered" response (it counts only those). The 429 therefore reveals nothing the caller was not already told by the earlier response, and an unregistered email never reaches the email limit. The 429 body is identical for every key.

**Invitation code issuance (ADR-021):** sends are counted inside `issue_invitation_code` (3 per invitation per hour) so the limit holds even for direct calls.

**Request body caps (v1.2, DEC-149(4), approved DEC-170):** default JSON body 256 KiB; article create/update 44 MiB; upload multipart total 6 MiB, with the 5,242,880-byte file cap checked while streaming. Over the cap → 413 before parsing.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Trust `X-Forwarded-For` always | Simple | Spoofable; defeats every per-IP limit | DevOps F-01 |
| Per-email limit counting all attempts, with escalation (BA starting proposal) | Simple | An attacker blocks the holder's email (violates BR-158) | DEC-034 |
| In-memory limiter (slowapi) | No DB writes | Lost on restart; per-process; no monitoring trail | Persistence is needed for 24 h windows and NFR-105 |
| Redis | Fast | Extra service | Zero-cost, single-instance (ASM-020) |

## Consequences
One small write per limited request; fine at demo scale. Residuals: shared-IP users, and squatting of unregistered emails (RSK-032).

## Verification
Per-key limit tests; progressive doubling; validation errors do not extend a block; NFR-108 negative tests: after an attacker exhausts the email and IP keys from IP X, the holder from IP Y can still register a new email or join with their account; the invite lockout is recovered by re-issue. Client-IP tests: spoofed `X-Forwarded-For` from an untrusted peer is ignored; from a trusted peer the right-most untrusted address is used; counters persist after a 401. v1.2 keys (reset confirm, password-change failures, invitation create and re-issue, customer lookup per staff and per org): limit passes, limit+1 → 429. Identity keys send no Retry-After, operational keys do. Body caps: cap passes, cap+1 → 413. Chat throttle (v1.1, DEC-161 approved): at limit+1 the response is 429 `CHAT_RATE_LIMITED` with Retry-After, and no message row and no AI call are created.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-01 / TL F-13: client-IP derivation and trusted proxies (DEC-066); failure definition; BR-153 note; pattern C transactions; code-send limit inside the issuance function | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073; reset-clears-lock approved | Solution Architect |
| 1.1 | 2026-12-26 | Q-098: chat row changed from "throttled message is still stored" to "not stored, kept in the input box, 429 with Retry-After"; verification adds a no-row-written test. Proposed (DEC-161), awaiting user approval; until approved the 1.0 wording stands | Solution Architect |
| 1.1.1 | 2026-12-26 | CHG-015: chat throttle error code named `CHAT_RATE_LIMITED` (copy CHAT_THROTTLE) to match conventions.md and openapi.yaml (DEC-168, naming only, technical under DEC-036). The DEC-161 behaviour change is still **Proposed — awaiting user approval**; until approved, the 1.0 "still stored" behaviour stands | Solution Architect |
| 1.2 | 2026-12-26 | CHG-016: user approvals in DEC-170. DEC-161 v1.1 chat row changed from Proposed to approved (throttled message not stored, no AI call, text kept in the box). DEC-149 values added: staff customer lookup 20/h per staff membership and 200/h per org; invitation create and re-issue 30/h per admin; password change 10 wrong-current-password failures/h per account (not counted toward the soft lock); request body caps. Phase 5 review F-09 added: reset confirm 10/h per IP, progressive, no account key. Verification gains limit and limit+1 tests for each new key | Solution Architect |
