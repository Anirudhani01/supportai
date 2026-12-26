---
title: "ADR-018: Audit logging, ticket history and security events"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-054 and log-hygiene additions DEC-069 approved)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §7.10, §12.1, AUD-01, AUD-02, NFR-010, NFR-011, NFR-105, BR-049, BR-120, BR-155, Q-008, Q-038, DEC-054]
---

# ADR-018: Audit logging, ticket history and security events

## Decision
- **`ticket_history`** (tenant-owned): every status/assignment event, including reopen, self-assign and system unassignment. Customer-visible flag for status events (BR-049).
- **`audit_logs`** (tenant-owned): AUD-01 ticket status/assignment, AUD-02 membership/role events (invite create/re-issue/revoke/verify/redeem/accept, join, registration membership, role change, deactivation/reactivation). Actor = membership id (or user id for join/registration), action, resource, old/new in `metadata`, time.
- Both are written **in the same transaction** as the change. A rejected change writes nothing (US-063 AC3).
- **Append-only:** the app role has INSERT and SELECT only; a trigger raises on UPDATE/DELETE. There is no viewer and no API for edit/delete (Q-038).
- **`security_events`** (platform-level, not tenant-owned): failed logins, soft locks, reset requests, password changes and resets, throttles, failed code attempts. Emails are stored as HMAC-SHA256 (keyed) plus IP. These feed NFR-105 monitoring and are queryable by the operator through SQL (no UI).
- **Application logs:** structured JSON with request id, route, status and latency. Never passwords, tokens, codes, cookies, the API key or message bodies (NFR-010).
- **Security events survive rollback:** written in an independent short transaction (ADR-005 pattern C).
- **Log hygiene additions (DevOps F-09, DEC-069, approved by DEC-073):**
  - A central redaction filter with an **allow-list** of log fields (request id, route template, method, status, duration_ms, route_group, org id, membership id, error code). Anything else is dropped, not masked.
  - Framework exception and validation handlers never echo request bodies (login and registration carry passwords); validation errors log field names and error types only.
  - Access logs record the route template, not the raw path with query string. Tokens travel only in URL fragments or POST bodies (security.md §4), never in query strings.
  - Client IPs appear in `security_events`, `auth_sessions` and access logs. They are personal data in many regimes; acceptable only with fictional data, and covered by the retention policy required before real data (NFR-024, Q-008).
  - Mailpit shows reset links and codes in clear; it is local-only and bound to 127.0.0.1 (DevOps documents it in `local-setup.md`).
- **Latency metrics (DevOps F-08):** each request log line carries `duration_ms` and `route_group`. p95 for DEC-046 is computed from the load tool's client-side results and cross-checked from these logs. No `/metrics` endpoint in the MVP.
- **Retention:** no automated deletion in the MVP (Q-008). Real data requires a retention policy first (NFR-024).

## Alternatives considered
Separate audit database or log shipping: unnecessary at demo scale. Audit via application log files: not queryable, and not atomic with the change.

## Verification
Tests: exactly one audit row per accepted change; none for rejected; UPDATE/DELETE on audit tables fails for the app role; a security event is kept after the request fails; log scan in tests for secret patterns (password field values, `#token=`, 6-digit codes next to "code", refresh cookie values, the API key), including a failed-validation login request.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-08 (latency fields), F-09 (redaction allow-list, no body echo, IP note, Mailpit); TL F-06(2) (security events survive rollback) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073. Personal data in logs (IPs) stays acceptable only for fictional data (security.md restriction) | Solution Architect |
