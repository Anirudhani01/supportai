---
title: "ADR-017: In-app notifications by polling"
owner: Solution Architect
status: Accepted (Architect decision DEC-044, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.1
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §7.7, §7.8, NOT-01..03, NOT-06..08, MSG-05, BR-090..093, US-054..058, US-070, RSK-007, RSK-014, DEC-038, DEC-044]
---

# ADR-017: In-app notifications by polling

## Decision
- Notifications are rows created **in the same transaction** as the triggering change (assignment, public reply, customer reply, new unassigned ticket, requeue).
- Types: `ticket_assigned` (NOT-01), `staff_public_reply` (NOT-02), `customer_reply` (NOT-06), `new_unassigned_ticket` (NOT-07), `ticket_requeued` (NOT-08, recipients active owners/admins/agents per DEC-038; triggered by T-07→`open` and T-08).
- The payload holds only `ticket_id`, `ticket_number` and the type. Text is rendered on the client and never includes message bodies (BR-060/091).
- Delivery: the SPA polls every 30 s while the tab is visible, and refetches on focus. Lists are paginated (25/100).
- **v1.1 note (DEC-141, DEC-121):** the poll target is `GET /organizations/{org}/notifications/summary`, which returns `{unread_count, latest: up to 5 × {id, type, ticket_id, ticket_number, created_at, read}, server_time}`. This one response feeds the bell (5 latest), the unread badge, the matching-event refetch of the open list or ticket (D10), the "New activity" banner (G04) and the "N new" cue (N01). It has the same fields as above: no bodies, names or subjects. It is served by the partial unread index and the `(organization_id, recipient_membership_id, created_at DESC)` index. Accepted limit: the banner fires only for events that notify the viewer; focus and manual Refresh cover the rest. The load profile is unchanged (one request per poll).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Server-Sent Events | Push | Long-lived connections on free hosts; proxy config | Not needed for demo |
| WebSockets | Bi-directional | MSG-05 is P1; RSK-007 | PRD defers |

## Consequences
Up to a 30 s delay. The load is included in the p95 profile (20% polls, DEC-046).

## Verification
Trigger tests per type, including NOT-08 on reopen-to-open and on deactivation (one per ticket), and no notification on reopen-to-in_progress; recipient isolation tests.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073) | Solution Architect |
| 1.1 | 2026-12-26 | CHG-015: summary poll endpoint (DEC-141, 5 latest per DEC-121), replacing the count-only poll; same payload fields. Technical decision under DEC-036, user may override at the Phase 5 gate | Solution Architect |
