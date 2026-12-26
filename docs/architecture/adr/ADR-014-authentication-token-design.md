---
title: "ADR-014: Authentication and token design (answers Q-007)"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-049 answers Q-007; local-dev cookie rule DEC-067; development-only cookie exception confirmed as user requirement DEC-073(4))
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead, DevOps (Phase 3 reviews)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [DEC-073, DEC-075, PRD §7.1 security note, §9.5, §13.1, §15.1, AUTH-03, AUTH-04, AUTH-07, NFR-003, NFR-013, NFR-092, NFR-093, NFR-098, NFR-099, NFR-101, BR-025, BR-029, Q-007, RSK-029, DEC-049]
---

# ADR-014: Authentication and token design

## Context
PRD §7.1 prefers short-lived access tokens plus securely managed refresh tokens, HttpOnly SameSite cookies, and no long-lived credentials in local storage. Approved values: access 15 min (NFR-092); session idle 30 min and absolute 12 h (NFR-093); all sessions end on reset (NFR-098).

## Decision
- **Access token:** a JWT signed with HS256 (key ≥ 256 bits from `SECRET_KEY`, `kid` header for rotation), valid 15 min. Claims: `sub` (user id), `sid` (session id), `iat`, `exp`, `typ=access`. **No organization or role claims**: tenant authority is resolved per request from memberships (ADR-013). The SPA keeps it **in memory only** and sends `Authorization: Bearer`.
- **Refresh token:** 256-bit random, opaque, in cookie `sa_refresh` with `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth`. Stored only as SHA-256 in `auth_sessions`.
  - Rotated on every `/auth/refresh`, with **reuse detection**: presenting an already-rotated token revokes the whole session family.
  - Idle expiry 30 min, extended on each refresh. Absolute expiry 12 h from login.
- **Per-request check:** the access token is verified, then the `auth_sessions` row for `sid` must be active and the user active (one indexed lookup). Logout and reset therefore take effect immediately, not after 15 min.
- **Logout** revokes the session and clears the cookie. **Password reset** revokes all sessions of the user (NFR-098). **Password change** revokes all *other* sessions (ASVS V3.3.3 option, applied by default).
- **CSRF:** only `/auth/refresh` and `/auth/logout` read cookies. They require SameSite=Strict, a custom header `X-SupportAI-CSRF: 1` and an `Origin` in the allowlist. All other endpoints use the bearer header only and are not CSRF-prone. XSS exposure is limited because the refresh token is unreadable by JS and the access token is short-lived and in memory (NFR-013).
- **Same-site deployment required (RSK-029):** in local development the Vite dev server proxies `/api`; in any deployment the frontend host rewrites or proxies `/api` to the backend, so cookies are first-party.
- On page reload the SPA calls `/auth/refresh` to obtain a new access token.
- **Local-development cookie rule (DevOps F-06, DEC-067, approved by DEC-073). User requirement DEC-073(4): the `COOKIE_SECURE=false` exception is strictly development-only.**
  1. Production defaults never change: `Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/api/v1/auth`.
  2. Development default is also `COOKIE_SECURE=true`. Chromium- and Firefox-based browsers are believed to treat `http://localhost` as a secure context and accept Secure cookies there (UNVERIFIED, RSK-028). These are the documented supported browsers for local development.
  3. Override `COOKIE_SECURE=false` exists only for browsers that refuse Secure cookies on plain-HTTP localhost (Safari is believed to, UNVERIFIED). The config loader **fails at startup** (the process exits with a configuration error and never serves a request) if `COOKIE_SECURE=false` and `APP_ENV` is anything other than `development`, including unset. The Compose file binds the web port to `127.0.0.1` only. HttpOnly, SameSite=Strict and the path can never be relaxed by configuration in any environment. `APP_ENV=development` is forbidden in every deployment (pre-deploy checklist).
  4. Optional: DevOps may add a local TLS profile (Caddy with a locally trusted certificate) in Phase 5 if testing shows it is needed; that removes the need for the override.
  DevOps tests the rule per browser in Phase 5 and records results in `docs/devops/local-setup.md`.
- The session-check per request uses `app.current_user_id` only after the `auth_sessions` row is verified (context source C1, tenant-isolation.md §3.3). The database cannot verify passwords, so session creation is trusted application code. C1 also sets `app.current_session_id`, which the session-trusting definer functions validate against a live `auth_sessions` row (DEC-075). Residual RSK-035 was accepted under Q-071 (a) **only for the fictional-data demo** (DEC-073).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Classic server session cookie (no JWT) + CSRF token on all writes | Simplest revocation | Every write needs CSRF tokens; diverges from PRD §7.1/§9.5 pattern | PRD preference; our per-request session check gives the same revocation |
| Tokens in localStorage | Easy | XSS steals long-lived credentials; PRD says avoid | PRD §7.1 |
| Org claim in token | Fewer DB lookups | Stale authority after deactivation/role change | Must deny on next request (US-015 AC1) |

## Consequences
One DB lookup per request for session plus membership. This is acceptable for the p95 target and is indexed. Multi-tab: the refresh rotation race is handled by a short grace window (the previous token is accepted for 10 s after rotation, returning the same new token) to avoid false reuse detection.

## Verification
Tests: expiry at 15 min; idle 30 min; absolute 12 h; rotation; reuse revokes the family; refresh without the CSRF header or with a bad Origin is rejected; logout and reset immediately invalidate access tokens; no token in localStorage (frontend test); startup fails with `COOKIE_SECURE=false` and `APP_ENV` set to `production`, `test`, `staging`, any other value or unset; startup succeeds only with `APP_ENV=development`; no configuration can turn off HttpOnly or SameSite=Strict. ASVS mapping in security.md (citations UNVERIFIED, RSK-028).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-06: explicit local-development cookie rule (DEC-067); note on session trust (RSK-035) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073; cookie exception stated as strictly development-only (DEC-073(4)) with expanded startup tests; C1 session id for definer validation (DEC-075) | Solution Architect |
