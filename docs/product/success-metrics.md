---
title: Success Metrics and KPI Definitions
owner: Product Manager
status: Approved
version: 1.1
last_updated: 2026-12-26
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021)
source_refs: [PRD v1.0 §7.9, §16.1, §16.2, §12.1, §4.2, SupportAI_PRD_v1.1.md §16, DEC-016, Q-010, Q-011, Q-015, Q-016, Q-029]
---

# Success Metrics and KPI Definitions

## Purpose
PRD §16.1 requires every KPI to specify time range, denominator, excluded states and reopened-ticket treatment. This document states the PRD definition verbatim, then the precise definition. The user accepted these definitions (**Q-029, DEC-016**). Items still dependent on an open question are marked pending. No target values are set (Q-041 open).

## Content

### 1. Cross-cutting rules (accepted, Q-029)
| Topic | Rule | Basis |
|---|---|---|
| Time range | MVP dashboard shows all-time figures; a date-range filter is ANA-02 (P1), out of MVP. Definitions state the range basis so they work with a filter later. | ANA-01 P0 has no range; ANA-02 P1 |
| Time zone | Timestamps stored in UTC; range boundaries in UTC until an organization time zone exists. | PRD §12.2, §15.4 |
| Clock | Wall-clock time; no business hours. | PRD §4.2 |
| Tenant scope | Every metric is computed per organization only; no cross-tenant aggregates. | PRD §5.4 |
| Reopened tickets | A reopened ticket stays the same ticket (same `ticket_number`). Backlog counts it as open again. First response time is not reset. Resolution time reported to first resolution; later resolutions not counted twice. Reopen count may be shown separately. Reopen is allowed from `resolved` only; `closed` cannot reopen (Q-016). | Q-016, Q-029 |
| Test/demo data | All data is fictional (Q-020); seeded demo data is flagged or not used for reporting. | Q-020; proposal accepted via Q-029 |
| Status buckets | "Open backlog" = every status except `resolved` and `closed` (includes `open`, `assigned`, `in_progress`, `waiting_for_customer`). "In-progress" on the dashboard = `in_progress` only. "Resolved" = `resolved` (`closed` shown separately). Status `open` differs from "open tickets". | Q-029; the six statuses themselves are pending Q-026 |
| "AI resolved" | A conversation counts as resolved by AI only when the customer clicked "This answered my question." (AI-13). | Q-015 |

### 2. KPI definitions (PRD §16.1)
| KPI | PRD definition (verbatim) | Precise formula (accepted, Q-029) | Denominator | Exclusions | Reopen treatment | MVP status / pending |
|---|---|---|---|---|---|---|
| AI containment rate | "Eligible conversations resolved by AI without human escalation / eligible conversations" | Eligible conversations where the customer confirmed resolution (Q-015) AND no ticket was created from the conversation, divided by eligible conversations | Eligible = conversations with at least one customer message and one AI reply | Conversations with no AI reply (customer asked for a human first, provider failure), staff test conversations | Not applicable to conversations; if a ticket is later created from a "resolved" conversation it counts as escalated from then | Counts shown via ANA-05 (P0, Q-011); resolution marker decided Q-015; "escalation event" detail pending Q-028 |
| Human escalation rate | "Conversations escalated to a human / conversations requiring support" | Conversations with a linked ticket created by escalation, divided by conversations requiring support | Requiring support = eligible conversations plus conversations where the customer requested a human | Tickets created directly (not from a conversation); provider-failure conversations unless the customer then escalated | Reopen does not create a new escalation | Counts via ANA-05 (P0); pending Q-028 |
| First response time | "Time from ticket creation to first public agent response" | Timestamp of first public message by an agent membership minus ticket creation time; report median and mean | Tickets that received a first public agent response | AI messages; internal notes; customer replies; tickets with no agent response (shown as "awaiting") | First response never reset by reopen | No dashboard requirement in MVP (ANA-02..04 are P1) |
| Resolution time | "Time from ticket creation to resolution" | First transition to `resolved` minus ticket creation time | Tickets that reached `resolved` at least once | Tickets never resolved | Measured to first resolution; reopen count reported separately | No dashboard requirement in MVP |
| Open ticket backlog | "Count of tickets not in resolved/closed states" | Count of tickets with status not in (`resolved`, `closed`) at measurement time | None (a count) | Archived/deleted tickets (none defined) | Reopened tickets counted as open | ANA-01 P0 (open and in-progress counts) |
| Customer satisfaction | "Average submitted rating, with response count" | Arithmetic mean of submitted ratings, with number of ratings | Submitted ratings only | Tickets with no rating | One rating per ticket; a rating submitted before a reopen is kept | Ratings collected (CUST-07 is P0, Q-010); scale pending Q-030; shown in the MVP as a basic satisfaction chart (ANA-06, P0; Q-048, DEC-019) |
| Agent workload | "Open tickets assigned to each agent" | Per agent membership: count of assigned tickets not in `resolved`/`closed` | None | Unassigned tickets; deactivated agents' tickets (deactivation effect pending Q-037) | Reopened tickets count again | Not in MVP (ANA-04 is P1) |
| AI provider failure rate | "Failed AI requests / total AI requests" | Requests in `ai_usage_logs` with a non-null `error_code`, divided by all AI requests that reached the provider call | All Gemini requests attempted | Requests rejected before the provider call (validation, rate limit) | Not applicable | Not a dashboard requirement in MVP (AI-08 not promoted, Q-011); error-code taxonomy is for the Architect |

### 3. MVP success criteria (PRD v1.1 §16.2) — measurability
| Criterion | How it is verified | Status |
|---|---|---|
| A new business owner can self-register and create a workspace | Pass/fail scenario (ORG-01/02) | Testable (Q-002) |
| Owner creates an agent account and invite link; agent sets password and logs in | Pass/fail scenario | Testable (Q-003, Q-013); expiry/password values pending Q-047 |
| A customer can register at the workspace portal | Pass/fail scenario incl. rate limiting | Testable (Q-023); limit values pending Q-034 |
| Two organizations cannot see each other's data | Cross-tenant test suite (PRD §17.3) | Testable |
| Customer gets an answer grounded in the organization's published knowledge | Fixed evaluation set (PM proposal) | Untestable until Q-033 answered |
| Customer can click "This answered my question." | Pass/fail scenario | Testable (Q-015) |
| Customer can escalate to a ticket | Pass/fail scenario | Testable |
| Agent can take/receive a ticket, respond and resolve | Pass/fail scenario | Testable (Q-043) |
| Customer sees the public response and submits feedback | Pass/fail scenario | Testable (Q-010); scale pending Q-030 |
| Admin can view ticket metrics, AI-assisted vs human-escalated counts, and a satisfaction chart (UI labels "Resolved by AI" and "Escalated to a human", DEC-116) | Dashboard shows ANA-01, ANA-05 and ANA-06; satisfaction card shows the number of ratings and a small-sample caution under 10 ratings (DEC-117) | Testable (Q-011, Q-048); scale pending Q-030 |
| A user can reset a forgotten password by registered email; memberships and permissions unchanged | Pass/fail scenario using the local email catcher | Testable (AUTH-08, DEC-023); expiry value per Q-047 |
| Core workflows have automated tests | Journeys PRD §6.1-6.7 plus §17.3 checks automated | "Core" defined as these journeys (proposal for BA/QA) |
| Runs locally with documented free/open-source setup | Fresh-machine run of the documented instructions | Testable; local run is the exit (Q-021) |

### 4. Engineering targets that are not product KPIs
PRD §15.3: p95 < 500 ms for non-AI API requests "under a modest test load" — load undefined (Q-034). AI latency measured separately.

## Assumptions (ASM-IDs)
ASM-003 (validated via Q-029).

## Risks (RSK-IDs)
RSK-018 (unmeasurable criteria), RSK-002.

## Open questions (Q-IDs)
Q-026, Q-028, Q-030, Q-033, Q-034, Q-037, Q-041, Q-047 (values to be proposed and approved), Q-049.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-25 | Initial draft | Product Manager |
| 0.2 | 2026-12-25 | KPI definitions marked accepted (Q-029, DEC-016); resolved markers applied (Q-010, Q-011, Q-015, Q-016); success criteria updated to PRD v1.1 §16.2; new pending items Q-047, Q-048; status In Review | Product Manager |
| 1.0 | 2026-12-25 | Satisfaction KPI now shown via ANA-06 (Q-048); success criteria added for admin metrics incl. satisfaction chart and password reset (DEC-023); Q-048 closed, Q-049 noted; status Approved (DEC-021) | Product Manager |
| 1.1 | 2026-12-26 | Wording only: ANA-05 UI labels "Resolved by AI" / "Escalated to a human" (DEC-116); small-sample caution under 10 ratings (DEC-117). No formula, denominator or scope change | Product Manager |
