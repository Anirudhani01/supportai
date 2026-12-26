---
title: Module 5 — Analytics and notifications (flows, screens, wireframes, decisions)
owner: UI/UX Designer
status: Draft
version: 0.3
last_updated: 2026-12-26
reviewed_by:
approved_by:
source_refs: [US-054, US-055, US-056, US-057, US-058, US-059, US-060, US-061, US-062, US-070, ANA-01, ANA-05, ANA-06, NOT-01, NOT-02, NOT-03, NOT-06, NOT-07, NOT-08, BR-060, BR-090, BR-091, BR-092, BR-093, BR-110, BR-111, BR-112, BR-113, BR-162, P-54, P-55, P-56, P-57, ASM-010, ASM-011, DEC-016, DEC-019, DEC-030, DEC-034, DEC-036, DEC-037, DEC-038, DEC-044, DEC-046, DEC-079 to DEC-081, DEC-082, DEC-088, DEC-091, DEC-094, DEC-096, DEC-102, DEC-103, DEC-109, NFR-040, NFR-042, NFR-043, success-metrics v1.0, mvp-scope v1.0]
---

# Module 5 — Analytics and notifications

## Purpose
Everything needed to design and build the last two areas of the MVP: the **analytics page** that owners and admins use to see ticket counts, AI-resolved versus human-escalated conversation counts and a basic satisfaction chart (N03), and the **notifications centre**: the full notifications list for staff (N01, staff instance) and for customers (N01, customer instance, already drawn in Module 2 and only referenced here), with the bell dropdown (N02) reused from Module 3 (G09) and Module 2. It is written so a prototype builder needs no further questions: sizes, copy, sample numbers, chart geometry, states and rules are stated. Tokens and components come from `design-system.md` v0.6 (used exactly, "Calm and trustworthy"); shell and form conventions from `wireframes.md` section 0 and V; the staff shell G06 and the bell G09 from `module-3-agent-workspace.md` (reused, not redefined); routes from `information-architecture.md`. This file is the only file written for Module 5. Shared design files are read-only here, so the follow-up edits are listed in section 12 for the Coordinator.

Scope check: every screen and behaviour below is backed by an approved user story (section 10). Where a useful idea has no story it is listed in section 9 "Deliberately not included" instead of being designed. The date-range filter (ANA-02), status and priority breakdown (ANA-03) and agent workload (ANA-04) are P1 (mvp-scope v1.0) and are not designed.

## Content

## Part 1 — Decided by Designer (user may override)
Logged as DEC-109 (Decided by: UI/UX Designer). None of these items touches security, privacy, cost, a prior user decision or an MVP scope change; the two items that touch scope or an approved P0 wording are in Part 2.

| # | Decision | Alternatives considered | Impact |
|---|---|---|---|
| D1 | **N03 Analytics is its own page** for owner and admin at `/admin/analytics`, not part of D01 Overview (consistent with DEC-088). The sidebar item "Analytics" already exists (Module 3 section 4). US-060 to US-062 say "the dashboard": the metrics dashboard is this page. D01 stays the setup page (US-003). | Metrics on D01 | N03; US-060 to US-062; IA W4 |
| D2 | **Three independent cards in a fixed order:** Tickets (ANA-01), AI chat outcomes (ANA-05), Customer satisfaction (ANA-06). Each card loads, fails and refreshes on its own, so one failing figure never blanks the page. If all three requests fail together the page shows one page-level error with one Try again. | One combined request and one state; tabs | N03-A, N03-B, N03-C; Phase 5 API may still serve one response |
| D3 | **Counts only. No percentages, rates, trends, donut or pie charts, and no date control.** The approved KPI documents define ANA-05 as two counts and say the containment and escalation rates "are not a separate dashboard requirement" (success-metrics section 2). The two conversation counts do not share one denominator (a human-escalated conversation may have no AI reply, BR-111), so a percentage or a two-slice chart would imply a whole that does not exist. A static label "All time" replaces the date control (ANA-02 is P1; a disabled picker would promise a feature the MVP does not have). | Percentage of eligible conversations; donut chart; disabled date-range picker | N03; BR-110, BR-111, BR-113; success-metrics |
| D4 | **Ticket tiles follow BR-110 exactly:** Total, Open backlog, In progress, Resolved, and Closed shown separately and visibly outside the backlog (US-060 AC3). One reconciliation line under the tiles ("13 open backlog + 12 resolved + 100 closed = 125 total") lets an admin check the numbers. Tiles do not reuse the status pills (those are the six ticket statuses; "Open backlog" is not a status). No tile is a link (no story for drill-down). | Status pills on tiles; tiles linking to the ticket list | N03-A; US-060 AC1-4; BR-110 |
| D5 | **Satisfaction (ANA-06):** the card shows the average as "3.8 out of 5", always "Based on N ratings", a **horizontal bar chart of ratings per star (5 stars at the top down to 1 star)** with a value label on every bar, and an **always-visible data table** with the same figures. Counts only on the chart and the table (no share per star). Individual comments are never shown (US-059 AC7, BR-100). | Column chart; stacked or coloured bars per star; average-only number; table hidden behind a toggle | N03-C; US-062; BR-112 |
| D6 | **Small-sample honesty.** The number of ratings is always printed next to the average. Under **10** ratings an info caution (not a warning colour, nothing is wrong) says the average is based on very few ratings. With zero ratings no average is shown at all (an average of nothing would read as 0.0). The same rule is used for any future figure derived from ratings. The value 10 is confirmed by the PM (ASM-038, DEC-117). | No threshold; hiding the average under a threshold | N03-C; ASM-038 |
| D7 | **Definitions are click-and-focus popovers**, never hover-only: an info button next to each metric label opens a small panel with the approved wording (copy keys in 3.3), Esc or a second press closes it, only one is open at a time. Touch, keyboard and screen reader users get the same text. | Hover tooltips; one long definitions section at the bottom | N03; NFR-040; accessibility.md section 5 |
| D8 | **Refresh model for N03:** loads on open, refetches on window focus, and has a manual Refresh button with an "Updated 14:05" cue. No 30 s polling (the figures are all-time totals; DEC-044 polling is for notifications, DEC-088 lists a matching event). The notification poll does not refresh N03. | 30 s polling; refresh on matching notification | N03; ASM-040, DEC-044, DEC-088 |
| D9 | **Chart construction:** one series in teal-600, no legend, no colour-only meaning, no animation, bars labelled directly, integer-only axis ticks with a fixed rule (3.5), the chart container is an image with a full text summary (`role="img"`), and the visible table is the real text alternative (accessibility.md section 8). Forced-colours mode maps bars to the system "CanvasText" colour. The chart library is Recharts (DEC-039); this file is library-neutral. | Colour per rating; hover-only values | N03-C; RSK-050, RSK-040 |
| D10 | **N01 staff is a full page reached from the bell** ("View all notifications" in G09, and the same link when the bell list fails). No sidebar item is added (the sidebar is fixed in Module 3) and no sidebar item is highlighted on N01. Fixed page size 25 (DEC-046), newest first, no filters, no sort, no page-size selector (no story). The header shows the exact unread count; the bell badge caps at "9+". | Sidebar item "Notifications"; unread-only filter; page-size selector | N01-S; US-058 AC1, AC4 |
| D11 | **Row behaviour on N01:** the row text is one link to the ticket (opening it marks the notification read), unread rows also have a [ Mark as read ] button that marks without leaving (US-058 AC2), read rows have no button, a read notification can never be marked unread (BR-092). A row never reorders under the cursor: a poll that brings new items shows "N new notifications, show" (same pattern as G09 8.2). | Whole row as a button; mark as unread | N01-S; US-058; BR-092; DEC-044 |
| D12 | **Notification text is built in the frontend from the type and the reference only** (payload holds id, number and type, DEC-044, ASM-032). It names no person, no subject, no message text and no cause. Staff texts are the four of G09 (NOT-01, NOT-06, NOT-07, NOT-08); the customer text is the Module 2 text for NOT-02 ("Our team replied on {ref}", the word "team" carries no staff name, consistent with DEC-102 where "Support team" is the author label). | Names of the assigner or customer in the text | 3.3, section 7; BR-060, BR-091 |
| D13 | **One sample dataset** for the bell G09 and the list N01 (3.1). It replaces the G09 sample row "SUP-000125 is back in the unassigned queue, 12:30", which contradicts the Module 3 queue sample (SUP-000125 is created at 13:55). The NOT-08 sample is now SUP-000117, which another agent has already taken, so opening it shows NA_TICKET (flow F-M3-7). | Keep the G09 sample | 3.1, section 12 |
| D14 | **Customer N01 (N01-C) is Module 2's design, unchanged**: same row anatomy, one type (NOT-02), same states. Module 5 only adds the polling and "new items" cue and the accessibility names so staff and customer pages behave the same. | Redraw | N01-C; US-055, US-058 |

## Part 2 — Needs user decision
Both are logged in `open-questions.md`. The prototype is drawn with the Designer's recommendation.

| Q | Question | Why it needs a decision | Options | Designer recommendation | Decider |
|---|---|---|---|---|---|
| Q-092 (**decided (a), user, DEC-114**: "Mark all as read" on N01 only, drawn in 6.1) | Should N01 have a "Mark all as read" button? | MVP scope add (DEC-037(5)). US-058 AC2 only covers marking one notification. Module 3 (D11) left it out because no story asks for it. Every new ticket (NOT-07) notifies every active owner, admin and agent, so an owner who does not work the queue will carry a long unread list and a permanent badge. | (a) add on N01 only (not in the dropdown), for the signed-in user's notifications in the active organization. (b) one by one only, as drawn. | (a). It creates no new data and needs no new permission (same as marking one, BR-092). The BA would add one acceptance criterion to US-058. Not drawn until the user decides. | User (BA adds the AC) |
| Q-093 (**decided (a), PM, DEC-116**: "Resolved by AI" and "Escalated to a human") | UI label for ANA-05: "Resolved by AI" or "AI-assisted"? | Wording of an approved P0 item. PRD ANA-05 says "AI-assisted"; ASM-011 and BR-111 define it as "customer clicked 'This answered my question.' and no ticket was created". "AI-assisted" would suggest every conversation the AI took part in. | (a) "Resolved by AI" and "Escalated to a human". (b) "AI-assisted (customer confirmed)" and "Human-escalated". (c) other wording. | (a). It matches the title of US-061 and the KPI wording "AI resolved" (success-metrics). The definition popover states the exact rule either way. | User (PM advises) |

Not questions (decided earlier and applied here): DEC-016 (CUST-07 and ANA-05 are P0), DEC-019 (ANA-06 is P0), DEC-030 (Q-030 base only: 1 to 5 stars, optional comment, no comment-viewing screen), Q-041/BR-113 (no KPI targets, so no target lines or colour thresholds on any figure), DEC-034 and DEC-038 (NOT-08 recipients include owners, the actor is not excluded), DEC-044 (30 s polling, payload without message text), DEC-088 (analytics is a separate page), DEC-091 (WCAG 2.1 AA as design target, no conformance claim).

## 1. Module 5 screen list (IDs continue the inventory's N-series)

The inventory already lists N01, N02 and N03. This module keeps those IDs and splits them into variants and panels (no new standalone screens).

| ID | Screen | Type | Roles | Route | User stories |
|---|---|---|---|---|---|
| N03 | Analytics page (page frame, header, refresh cue, three cards, page-level states) | Page | owner, admin | `/admin/analytics` | US-060, US-061, US-062 |
| N03-A | Card "Tickets": five tiles and reconciliation line | Panel of N03 | owner, admin | in N03 | US-060 (AC1 to AC4, AC6) |
| N03-B | Card "AI chat outcomes": two conversation counts | Panel of N03 | owner, admin | in N03 | US-061 (AC1 to AC6) |
| N03-C | Card "Customer satisfaction": average, number of ratings, bar chart, data table | Panel of N03 | owner, admin | in N03 | US-062 (AC1 to AC3), US-059 AC7 (no comments) |
| N03-P | Metric definition popover (one component, copy per metric) | Overlay | owner, admin | in N03 | US-060 AC2, US-061 AC2 to AC5 (rules made visible) |
| N01-S | Notifications list, staff instance (full page with paging) | Page | agent, admin, owner | `/agent/notifications`, `/admin/notifications` | US-054, US-056, US-057, US-058, US-070 |
| N01-C | Notifications list, customer instance (drawn in Module 2, referenced) | Page | customer | `/w/:ws/notifications` | US-055, US-058 |
| N02 | Bell and dropdown. Staff instance = **G09** (Module 3 section 8), customer instance = Module 2. Only the cues added in 6.4 belong to this module | Overlay | all logged-in roles | in the shell or portal header | US-058 |

Pages: 3 routed screens (N03, N01-S, N01-C), 3 panels, 1 popover, bell instances reused. Stories with no new Module 5 screen by design: US-059 (feedback panel is C07 in Module 2, only its result is charted here).

## 2. Conventions used in this module

### 2.1 Page frame
Both pages sit inside the staff shell G06 (top bar 60, sidebar 248, canvas `--n-50`, content max width 1280, padding 32, 24 under 1024, 16 under 640, skip link first). Page header = `h1` (28/34) left, cue and actions right, 24 px below it the content. The demo notice pill is not shown inside the staff shell (design-system 5.12).

### 2.2 Copy conventions
Sentence case, plain English, second person; numbers use thousands separators (`1,250`), never abbreviations such as "1.2k" (an abbreviation hides exactness). Averages show one decimal, rounded half up ("3.8", "4.0"). Times: `14:05` local in cues, `26 Dec 2026, 14:05` in rows with the UTC value in `datetime` (NFR-042).

## 3. Sample data and copy

### 3.1 Fictional sample data (use in the prototype)
Organization "Harbor Lane Goods" (the Module 3 staff organization; Module 2's customer-side sample company "Northwind Learning" is only used on the customer instance). Figures are as of **26 Dec 2026, 14:05** and consistent with the Module 3 ticket list (SUP-000102 resolved, SUP-000118 and SUP-000123 in progress, SUP-000109 waiting, SUP-000121 assigned, SUP-000124 and SUP-000125 open, latest reference SUP-000125, so 125 tickets exist).

**Tickets (N03-A)**
| Bucket | Count | Composition |
|---|---|---|
| Total | 125 | every ticket |
| Open backlog | 13 | Open 2 (SUP-000124, SUP-000125) + Assigned 3 + In progress 5 + Waiting for customer 3 |
| In progress | 5 | part of the open backlog |
| Resolved | 12 | includes SUP-000102 |
| Closed | 100 | final |
Check: 13 + 12 + 100 = 125. The composition of the backlog is not shown on screen (status breakdown is ANA-03, P1); it is listed here so the prototype data is consistent.

**AI chat outcomes (N03-B)**
| Measure | Count |
|---|---|
| Resolved by AI | 31 |
| Escalated to a human | 19 |
Consistency: 19 conversations created a ticket by escalation, so 19 of the 125 tickets came from chat. Some conversations are in neither number (the AI answered, the customer neither confirmed nor escalated); that number is deliberately not shown (3.3, D3).

**Customer satisfaction (N03-C), main sample (24 ratings)**
| Rating | Ratings |
|---|---|
| 5 stars | 9 |
| 4 stars | 7 |
| 3 stars | 4 |
| 2 stars | 2 |
| 1 star | 2 |
All ratings 24. Sum of stars 45 + 28 + 12 + 4 + 2 = 91. Average 91 / 24 = 3.79, shown as **3.8**. (24 ratings is possible because 112 tickets are resolved or closed.)

**Satisfaction, small sample (5 ratings, state "Few ratings")**
5 stars 2, 4 stars 1, 3 stars 1, 2 stars 0, 1 star 1. Sum 10 + 4 + 3 + 0 + 1 = 18, average 18 / 5 = **3.6**.

**Staff notifications for Priya Nair, agent (N01-S and G09)**, 31 in total, 3 unread (bell badge 3), newest first. Rows 1 to 10 are exactly what the bell shows.
| # | When | Type | Text | State |
|---|---|---|---|---|
| 1 | 26 Dec 2026, 14:05 | NOT-06 customer_reply | The customer replied on SUP-000118. | unread |
| 2 | 26 Dec 2026, 13:55 | NOT-07 new_unassigned_ticket | New unassigned ticket SUP-000125. | read |
| 3 | 26 Dec 2026, 13:48 | NOT-07 | New unassigned ticket SUP-000124. | unread |
| 4 | 26 Dec 2026, 12:30 | NOT-08 ticket_requeued | SUP-000117 is back in the unassigned queue. | read (ticket now taken by another agent, opening it shows NA_TICKET) |
| 5 | 26 Dec 2026, 11:40 | NOT-01 ticket_assigned | Ticket SUP-000121 was assigned to you. | unread |
| 6 | 24 Dec 2026, 09:40 | NOT-06 | The customer replied on SUP-000109. | read |
| 7 | 23 Dec 2026, 15:05 | NOT-07 | New unassigned ticket SUP-000112. | read |
| 8 | 22 Dec 2026, 08:30 | NOT-01 | Ticket SUP-000102 was assigned to you. | read |
| 9 | 21 Dec 2026, 17:45 | NOT-07 | New unassigned ticket SUP-000109. | read |
| 10 | 20 Dec 2026, 11:12 | NOT-07 | New unassigned ticket SUP-000102. | read |
| 11 to 31 | 19 Dec 2026 and earlier | alternating NOT-07 and NOT-06 | one per 3 hours going back from 19 Dec 2026, 20:00, references descending from SUP-000101 | all read |
Page 1 shows rows 1 to 25, page 2 rows 26 to 31 ("Showing 26 to 31 of 31 notifications"). SUP-000112 and SUP-000117 are not in Module 3's list because Priya has no access to them; opening row 7 shows NA_TICKET as well (they belong to other agents). Prototype only: a simulated poll at 30 s adds "New unassigned ticket SUP-000126." (NOT-07, 14:36, unread), which raises the bell to 4 and the N01 header to "4 unread".

**Customer notifications (N01-C)** use the Module 2 sample as drawn there ("Our team replied on SUP-000123, 26 Dec, 14:05" unread, "Our team replied on SUP-000118, 24 Dec, 09:12" read, 31 in total).

### 3.2 Notification text (exact, built from type and reference)
| Type | Rule | Staff or customer | Text | Icon (outline, 20 px) |
|---|---|---|---|---|
| ticket_assigned | NOT-01 | staff | Ticket {ref} was assigned to you. | user |
| staff_public_reply | NOT-02 | customer | Our team replied on {ref}. | reply (corner-up-left) |
| customer_reply | NOT-06 | staff | The customer replied on {ref}. | message |
| new_unassigned_ticket | NOT-07 | staff | New unassigned ticket {ref}. | inbox |
| ticket_requeued | NOT-08 | staff | {ref} is back in the unassigned queue. | inbox with a return arrow |
`{ref}` is set in `code` (mono) inside the sentence. Module 2 draws the customer text without the final full stop in its list; Module 5 uses the full stop in every notification text for consistency (a punctuation change only, see 12).

### 3.3 Copy keys (exact strings) used in this module
| Key | Text |
|---|---|
| ANA_RANGE | All time. All tickets and chat conversations since this workspace was created. |
| ANA_UPDATED | Updated {time} (cue, for example "Updated 14:05") |
| ANA_UPDATED_SR | Analytics updated. (polite, only after a manual Refresh) |
| ANA_DEF_TOTAL | Total tickets. Every ticket in this workspace in any status, including closed ones. |
| ANA_DEF_BACKLOG | Open backlog. Tickets that are not Resolved and not Closed: the statuses Open, Assigned, In progress and Waiting for customer. This is not the same as the status Open. A reopened ticket counts here again. |
| ANA_DEF_INPROG | In progress. Tickets with the status In progress. They are also part of the open backlog. |
| ANA_DEF_RESOLVED | Resolved. Tickets with the status Resolved. A ticket that is reopened is no longer counted here. |
| ANA_DEF_CLOSED | Closed. Tickets with the status Closed. Closed tickets are final and are not part of the open backlog. |
| ANA_RECON | {backlog} open backlog + {resolved} resolved + {closed} closed = {total} total. |
| ANA_TICKETS_EMPTY | No tickets yet. Counts appear as customers and staff create tickets. |
| ANA_DEF_AI_RES | Resolved by AI. Conversations where the AI answered, the customer clicked "This answered my question.", and no ticket was created from the conversation. If the customer creates a ticket later, the conversation moves to Escalated to a human. Conversations without an AI answer are never counted here. |
| ANA_DEF_AI_ESC | Escalated to a human. Conversations from which the customer created a ticket. Tickets created directly or by staff are not counted. |
| ANA_AI_NOTE | These are counts of conversations, not percentages. A conversation that was neither confirmed nor escalated is in neither number. |
| ANA_AI_EMPTY | No chat conversations with an AI answer yet. Counts appear after customers use the chat. |
| ANA_DEF_AVG | Average rating. The mean of all submitted ratings from 1 to 5 stars. Each ticket can be rated once, after it is resolved, and a rating is kept if the ticket is reopened later. |
| ANA_SAT_COUNT | Based on {n} ratings (singular: "Based on 1 rating") |
| ANA_SAT_SMALL | Only {n} ratings so far. One more rating can change the average a lot, so read it with care. (singular: "Only 1 rating so far. One more rating can change the average a lot, so read it with care.") |
| ANA_SAT_EMPTY_T | No ratings yet. |
| ANA_SAT_EMPTY | Customers can rate a ticket after it is resolved. Ratings will appear here. |
| ANA_SAT_ALT | Bar chart of {n} ratings. 5 stars: {c5}. 4 stars: {c4}. 3 stars: {c3}. 2 stars: {c2}. 1 star: {c1}. Average {avg} out of 5. |
| ANA_TICKETS_ERROR | We couldn't load the ticket counts. |
| ANA_AI_ERROR | We couldn't load the chat outcomes. |
| ANA_SAT_ERROR | We couldn't load the ratings. |
| ANA_ALL_ERROR | We couldn't load the analytics. Please try again. |
| ANA_STALE | Couldn't update. Showing figures from {time}. |
| NOTIF_EMPTY_T | You have no notifications. |
| NOTIF_EMPTY_STAFF | You'll see assignments, customer replies and new tickets here. |
| NOTIF_EMPTY_CUST | You will see a message here when our team replies to a ticket. (title "No notifications yet", Module 2) |
| NOTIF_ERROR | We couldn't load your notifications. |
| NOTIF_POLL_FAIL | Couldn't update. Showing earlier results. |
| NOTIF_NEW | {n} new notification, show (plural: "{n} new notifications, show") |
| NOTIF_NEW_PAGE | {n} new notifications. Go to the first page |
| NOTIF_UNREAD | {n} unread (zero: "No unread notifications") |
| NOTIF_MARK_ERROR | We couldn't mark that as read. Please try again. |
| NOTIF_ALL_READ | All notifications marked as read. (success toast after [ Mark all as read ], DEC-114) |
| SERVER, THROTTLE | shared strings from wireframes.md section 0 |
| NA_TICKET | shared, Module 3 section 2.3 |

## 4. Flows (Mermaid, no semicolons in node or edge text)

### F-M5-1. Admin or owner views analytics (US-060, US-061, US-062, US-006, US-065)
```mermaid
flowchart TD
  L["Owner or admin is signed in and sees the staff shell"] --> NAV["Chooses Analytics in the sidebar"]
  NAV --> N03["N03 Analytics opens with three cards, each showing a skeleton"]
  AG["Agent or customer opens the same address"] --> A17["A17 Page not found, no figures requested or shown"]
  N03 --> RQ{"Each card requests its own figures"}
  RQ -->|"ticket counts arrive"| TA["N03-A tiles and reconciliation line"]
  RQ -->|"conversation counts arrive"| TB["N03-B two counts"]
  RQ -->|"ratings arrive"| TC["N03-C see F-M5-2"]
  RQ -->|"one request fails"| ER["That card shows its error with Try again, the others stay usable"]
  RQ -->|"all requests fail"| AE["One page-level error with one Try again"]
  TA --> RF["Refresh button, window focus or reload fetches again and updates the Updated cue"]
  TB --> RF
  TC --> RF
  RF -->|"fetch fails after earlier success"| ST["Old figures stay with the ANA_STALE notice"]
```

### F-M5-2. Satisfaction card by number of ratings (US-062, US-059 AC7)
```mermaid
flowchart TD
  S["N03-C receives ratings per star 1 to 5"] --> Z{"Total number of ratings"}
  Z -->|"0"| EM["Empty state: No ratings yet. No average, no chart, no table, no error"]
  Z -->|"1 to 9"| SM["Average with Based on N ratings, info caution ANA_SAT_SMALL, chart and table"]
  Z -->|"10 or more"| FU["Average with Based on N ratings, chart and table, no caution"]
  SM --> NC["No percentages and no comments anywhere"]
  FU --> NC
```

### F-M5-3. Life of a notification (US-054 to US-058, US-070, DEC-044)
```mermaid
flowchart TD
  EV["A ticket event happens: assigned by another person, customer reply, new unassigned ticket, ticket returned to the queue or staff public reply"] --> CR["Server stores a notification for each eligible recipient in the same change"]
  CR --> POLL["Recipient browser fetches the unread count every 30 s while the tab is visible and on window focus"]
  POLL --> BG["Bell badge updates silently, a polite announcement only when the number rises"]
  BG --> OPEN{"Recipient action"}
  OPEN -->|"opens the bell"| G09["G09 or customer dropdown with the latest items"]
  G09 -->|"View all notifications"| N01["N01 full list, 25 per page, newest first"]
  OPEN -->|"is on N01 when new items arrive"| CUE["N new notifications, show appears at the top, rows do not move"]
  CUE -->|"Show"| N01
  N01 -->|"Mark as read on a row"| MR["Row loses dot and button, unread count falls"]
  N01 -->|"Open a row"| OR["Row marked read and the ticket opens"]
```

### F-M5-4. Opening a notification (US-058, US-065, flow F-M3-7 extended)
```mermaid
flowchart TD
  ROW["User activates the text of a notification row"] --> MK["Notification is marked read first"]
  MK --> NAVG{"Which workspace"}
  NAVG -->|"staff"| SG["G04 ticket details opens"]
  NAVG -->|"customer"| CG["C06 ticket details opens"]
  SG --> AV{"Ticket still visible to this user"}
  AV -->|"yes"| OK["Ticket shown"]
  AV -->|"no, for example taken by another agent"| NA["NA_TICKET in place of the ticket, notification stays read"]
  CG --> CV{"Ticket still the customer's own"}
  CV -->|"yes"| OK
  CV -->|"no"| NF["A17 Page not found"]
  MK -->|"marking fails"| ME["Navigation still happens and the row stays unread"]
```

## 5. N03 Analytics (US-060, US-061, US-062)

### 5.1 Page layout (desktop 1280, owner or admin, populated)
Route `/admin/analytics`. Window title "Analytics - Harbor Lane Goods". `h1` "Analytics". Under it (`body-sm`, n-700): "Harbor Lane Goods" and the ANA_RANGE text. Right of the header: the cue "Updated 14:05" (`caption`, n-700, not a live region) and a ghost [ Refresh ] button (16 px refresh icon). Three white cards stacked, gap 24.
```
+--------------------------------------------------------------------------------------------------------+
| (top bar G06)  [mark] SupportAI | (H) Harbor Lane Goods [Admin]                    (bell 3)  (M) Mei v |
+----------------------+---------------------------------------------------------------------------------+
| Overview             | Analytics                                         Updated 14:05  [ (refresh) Refresh ] |
| Tickets              | Harbor Lane Goods                                                                    |
| Members              | All time. All tickets and chat conversations since this workspace was created.       |
| Knowledge            |                                                                                      |
| Categories           | +----------------------------------------------------------------------------------+ |
| > Analytics          | | Tickets                                                                  (h2)    | |
| Settings             | |----------------------------------------------------------------------------------| |
|                      | | +----------+ +----------+ +----------+ +----------+  |  +----------+                 | |
| active item:         | | | Total (i)| | Open     | | In       | | Resolved |  |  | Closed   |                 | |
| teal-50, 3 px bar    | | |          | | backlog  | | progress | |   (i)    |  |  |   (i)    |                 | |
|                      | | |          | |    (i)   | |    (i)   | |          |  |  |          |                 | |
|                      | | |   125    | |    13    | |     5    | |    12    |  |  |   100    |                 | |
|                      | | | All      | | Not      | | Part of  | | Marked   |  |  | Final.   |                 | |
|                      | | | tickets  | | resolved | | the open | | resolved,|  |  | Not in   |                 | |
|                      | | |          | | or closed| | backlog  | | not yet  |  |  | the open |                 | |
|                      | | |          | |          | |          | | closed   |  |  | backlog  |                 | |
|                      | | +----------+ +----------+ +----------+ +----------+  |  +----------+                 | |
|                      | | 13 open backlog + 12 resolved + 100 closed = 125 total.                           | |
|                      | +----------------------------------------------------------------------------------+ |
|                      |                                                                                      |
|                      | +----------------------------------------------------------------------------------+ |
|                      | | AI chat outcomes                                                         (h2)    | |
|                      | |----------------------------------------------------------------------------------| |
|                      | | +-------------------------------------+  +-------------------------------------+ | |
|                      | | | (check) Resolved by AI          (i) |  | (user) Escalated to a human     (i) | | |
|                      | | |  31                                 |  |  19                                 | | |
|                      | | |  Customer confirmed the answer and  |  |  Customer created a ticket from the | | |
|                      | | |  no ticket was created              |  |  chat                               | | |
|                      | | +-------------------------------------+  +-------------------------------------+ | |
|                      | | These are counts of conversations, not percentages. A conversation that was neither | |
|                      | | confirmed nor escalated is in neither number.                                        | |
|                      | +----------------------------------------------------------------------------------+ |
|                      |                                                                                      |
|                      | +----------------------------------------------------------------------------------+ |
|                      | | Customer satisfaction                                                    (h2)    | |
|                      | |----------------------------------------------------------------------------------| |
|                      | |  (star)  3.8 out of 5  (i)        Ratings by star count                          | |
|                      | |          Based on 24 ratings       5 stars | ████████████████████████████ 9      | |
|                      | |                                    4 stars | ██████████████████████ 7            | |
|                      | |  Rating          Ratings           3 stars | ████████████ 4                      | |
|                      | |  5 stars             9             2 stars | ██████ 2                            | |
|                      | |  4 stars             7             1 star  | ██████ 2                            | |
|                      | |  3 stars             4                     +----+----+----+----+----+---         | |
|                      | |  2 stars             2                     0    2    4    6    8    10           | |
|                      | |  1 star              2                              Number of ratings            | |
|                      | |  All ratings        24                                                           | |
|                      | +----------------------------------------------------------------------------------+ |
+----------------------+---------------------------------------------------------------------------------+
```
Card: white, 1 px `--border`, radius 12, `--shadow-sm`, padding 24, header `h2` (20/28) with a 1 px `--n-100` divider below and 16 px gap. Content width: the card is as wide as the page frame (max 1280 minus shell).

### 5.2 N03-A Tickets (US-060)
- Markup: `<section aria-labelledby>` and a `<dl>` per tile (`dt` label, `dd` number, description linked with `aria-describedby`). Tile: background `--n-25`, 1 px `--n-200`, radius 12, padding 16, min height 120. Label (`label`, n-700) with the info button (5.4) on the same line, number in `display-lg` (34/40, 700, ink, tabular figures) with thousands separator, helper in `body-sm` 14/20 n-700.
- Order and helpers: Total ("All tickets"), Open backlog ("Not resolved or closed"), In progress ("Part of the open backlog"), Resolved ("Marked resolved, not yet closed"), Closed ("Final. Not in the open backlog."). Closed sits after a 1 px `--n-200` vertical divider (24 px margin both sides) at 1280 and wider, so it is visibly outside the backlog group (US-060 AC3); at narrower widths the divider is dropped and the helper text carries the meaning.
- Reconciliation line (ANA_RECON) under the tiles: `body-sm`, n-700, 16 px top margin. It states what the numbers are and lets an admin verify them; it is derived from the same figures (never a separate request).
- Layout: 5 columns at 1280 and wider, 3 columns (Total, Open backlog, In progress, then Resolved, Closed) from 640 to 1279, and one column of rows (label left, number right, helper under the label) under 640. Reopen effect (US-060 AC4): after a reopen the next refetch shows Resolved lower by one and the ticket in its new bucket; the Updated cue shows when the figures were read.
- Another organization's tickets are never counted (US-060 AC6) and nothing in the UI names another organization.

| State | Behaviour |
|---|---|
| Loading | Five tile skeletons (label bar 80 by 14, number bar 64 by 40, helper bar 120 by 14, `--n-100`, 1.2 s pulse, static under reduced motion). Card `aria-busy="true"`. Skeleton hidden from assistive technology. |
| Empty (no tickets yet) | Tiles show 0 (zero is true data) with the line ANA_TICKETS_EMPTY under the reconciliation line, which reads "0 open backlog + 0 resolved + 0 closed = 0 total." |
| Error | Error alert (design-system 5.5) ANA_TICKETS_ERROR and [ Try again ] in place of the tiles. A 429 shows THROTTLE. |
| Stale | Previous tiles stay and an info alert ANA_STALE with [ Try again ] appears above them. |
| Success | Tiles and reconciliation line. Manual Refresh: spinner in the button, previous figures stay, then the cue updates and ANA_UPDATED_SR is announced politely. |

### 5.3 N03-B AI chat outcomes (US-061)
- Two equal tiles (`--n-25`, same anatomy as 5.2, number `display-lg`) in a 2-column grid (one column under 640): "Resolved by AI" with a check-circle icon and "Escalated to a human" with a user icon (both decorative, `aria-hidden`, teal-600 stroke 1.5). Helpers: "Customer confirmed the answer and no ticket was created" and "Customer created a ticket from the chat". Definitions in the popovers (ANA_DEF_AI_RES, ANA_DEF_AI_ESC). Under the tiles the note ANA_AI_NOTE (`body-sm`, n-700).
- **No chart, no percentage, no total.** The counts have different bases (D3). The tiles do not use red or green: neither number is "good" or "bad" in itself, and no targets exist (BR-113).
- Labels decided: "Resolved by AI" and "Escalated to a human" (Q-093 (a), PM, DEC-116).

| State | Behaviour |
|---|---|
| Loading | Two tile skeletons, `aria-busy`. |
| Empty | Both tiles show 0 and ANA_AI_EMPTY replaces the note. |
| Error | ANA_AI_ERROR with [ Try again ]. |
| Stale / Success | As 5.2. |

### 5.4 Metric definition popover (N03-P, D7)
| Property | Spec |
|---|---|
| Trigger | Icon button (info icon 20 px, stroke 1.5, `#455A5E`) beside the label, visual 24 px, hit area 44 by 44 px (negative margin so layout does not grow). Accessible name "About {metric}" ("About Open backlog"). `aria-expanded`, `aria-controls`. Tab stop. |
| Panel | Placed directly after the button in the DOM. White, 1 px `--n-200`, radius 12, `--shadow-lg`, padding 16, max width 320, `body-sm` ink, first word(s) up to the first full stop in `label` weight (the metric name). No arrow, no scrim, not modal, no focus trap, contains no controls. |
| Opens | Click, Enter or Space. Not on hover (touch and keyboard parity). |
| Closes | Esc (focus stays on the button), pressing the button again, clicking outside, or opening another popover. Under 640 px the panel is full width minus 32 px, below the tile. |
| Content | The ANA_DEF_* strings of 3.3 (single source of truth, the same wording as success-metrics and BR-110 to BR-112). |
Metrics with a popover: Total, Open backlog, In progress, Resolved, Closed, Resolved by AI, Escalated to a human, Average rating (eight in total).

### 5.5 N03-C Customer satisfaction (US-062, US-059)

**Layout.** At 1024 and wider two columns: left (width 320) holds the average block and the data table; right (flexible, min 360) holds the chart with a small heading "Ratings by star count" (`h3`). Under 1024 everything stacks in this order: average block, caution (if any), chart, table.

**Average block.** A 28 px filled star icon (teal-600, decorative), the number in `display-lg` ("3.8"), the text "out of 5" in `body` n-700 on the same baseline, the info button (ANA_DEF_AVG), and under it ANA_SAT_COUNT in `body-sm` 600 ink ("Based on 24 ratings"). No row of five partly filled stars (a fractional fill is ambiguous). With fewer than 10 ratings the info alert ANA_SAT_SMALL sits directly under the count (5.5 info variant: tint #E6F0F7, left bar #1F5F8B, info icon, ink text).

**Chart specification (exact, library-neutral, D9)**
| Property | Value |
|---|---|
| Type | Horizontal bar chart, one series ("Number of ratings") |
| Category axis (vertical) | Five rows top to bottom: "5 stars", "4 stars", "3 stars", "2 stars", "1 star" (the text is the label, `body-sm` 14/20 ink, 72 px wide, right aligned). Rows 44 px high, bar height 28, 16 px between bars |
| Value axis (horizontal) | Starts at 0 (never truncated), title "Number of ratings" under the axis (`body-sm` n-700, centred). Integer ticks only, labelled in `body-sm` n-700. Tick rule by the largest count m: m up to 5 gives 0 to 5 step 1, up to 10 gives 0 to 10 step 2, up to 20 gives 0 to 20 step 5, up to 50 gives 0 to 50 step 10, up to 100 gives 0 to 100 step 20, above that the next multiple of 50 (step 10 percent of it) |
| Sample axes | Main sample (max 9): 0, 2, 4, 6, 8, 10. Small sample (max 2): 0 to 5 step 1 |
| Bars | Fill `#0F6F6B` (teal-600, 5.99:1 against white, above the 3:1 needed for graphics), flat left edge on the axis, 4 px radius on the right end. Hover and keyboard-independent highlight: fill `#0B5A58` (teal-700, 8.02:1). No outline, no pattern, no gradient, no shadow |
| Value labels | At the end of every bar (8 px gap): the count in `body-sm` 600 ink, always visible, never only on hover. A row with 0 shows a 2 px stub on the axis in `#7F9599` and the label "0". The plot keeps 32 px free on the right so a two-digit label never clips |
| Axis line and grid | Baseline 1 px `#7F9599` (n-400, 3.15:1). Vertical grid lines 1 px `#E3EBEC` (n-100), decorative only because every bar is labelled |
| Legend | None (one series). The title above the chart names it |
| Colour | One colour, no meaning carried by colour. Order and labels carry the rating |
| Tooltip (supplement) | On pointer hover over a row: small card (white, `--shadow-lg`, radius 8, `caption` 14 ink) "5 stars: 9 ratings". Nothing depends on it |
| Animation | None (bars render at full length at once, also without reduced motion) |
| Size | Plot min width 280, chart height 5 x 44 + 8 + 40 (axis and title) = 268. Under 640 px the label column is 64 px and the plot spans the rest |
| Forced colours | Bars use `CanvasText`, baseline and labels `CanvasText` (no reliance on custom colours) |
| Text alternative | The container has `role="img"` and `aria-label` = ANA_SAT_ALT filled with the real numbers. The visible table next to it is the full equivalent and is **not** inside the `role="img"` container. A visually hidden sentence is not needed beyond the label |

Chart, main sample, as drawn (24 ratings):
```
 Ratings by star count
 5 stars |██████████████████████████████████████████  9
 4 stars |████████████████████████████████            7
 3 stars |██████████████████                          4
 2 stars |█████████                                   2
 1 star  |█████████                                   2
         +-----------+-----------+-----------+-----------+-----------+
         0           2           4           6           8           10
                               Number of ratings
```
Small sample (5 ratings), axis 0 to 5 step 1, bars 2, 1, 1, 0 (stub plus "0"), 1:
```
 5 stars |████████████████                    2
 4 stars |████████                            1
 3 stars |████████                            1
 2 stars |▏                                   0
 1 star  |████████                            1
         +------+------+------+------+------+
         0      1      2      3      4      5
                   Number of ratings
```

**Data table (always visible).** `<table>` with a visually hidden caption "Ratings by star count", `<th scope="col">` "Rating" and "Ratings", `<th scope="row">` per rating ("5 stars" ... "1 star", order 5 to 1), numbers right aligned in tabular figures, a final row "All ratings" (24) in 600 weight. Style: container radius 12 with 1 px `--n-200`, header on `--n-25`, rows `--n-100` dividers, row height 40. Counts only, no percentage column (D5, D6).

Average 3.8 and the table are computed from the same per-star counts (ASM-039) so the three representations (average, chart, table) can never disagree.

| State | Behaviour |
|---|---|
| Loading | Average skeleton (bar 120 by 40), five chart row skeletons with decreasing widths (240, 200, 160, 120, 120 on `--n-100`), table skeleton of six rows. `aria-busy`, hidden from assistive technology. |
| Empty (0 ratings, US-062 AC2) | Empty-state component (design-system 5.7: 72 px teal-50 circle, outline star icon, one saffron dot) with `h3` ANA_SAT_EMPTY_T and ANA_SAT_EMPTY. No average, no chart, no table, no error, no "0.0". |
| Few ratings (1 to 9) | Everything shown plus ANA_SAT_SMALL. |
| Error | ANA_SAT_ERROR with [ Try again ]. |
| Stale / Success | As 5.2. Comments are never shown anywhere (US-059 AC7), and the card does not mention them. |

### 5.6 N03 page states
| State | Behaviour |
|---|---|
| Loading | Header and cue visible (the cue reads "Updating..." until the first response), three card skeletons, each card independent. |
| Empty (new workspace, nothing yet) | Tickets: zeros plus ANA_TICKETS_EMPTY. AI chat outcomes: zeros plus ANA_AI_EMPTY. Satisfaction: the empty state. No page-level error and no page-wide illustration. |
| Error | Per card as above. If all three fail together: a single error alert ANA_ALL_ERROR with [ Try again ] replaces the three cards. |
| Forbidden or unknown | An agent or customer opening the address sees A17 "Page not found" (no data is requested, US-060 AC5, US-061 AC7, US-062 AC4, DEC-082). |
| Success | Populated cards. |

### 5.7 N03 wireframes for the states

**Loading**
```
| Analytics                                             Updating...  [ Refresh ] (disabled)      |
| +-----------------------------------------------------------------------------------------+ |
| | Tickets                                                                                 | |
| | [▒▒▒▒▒▒▒▒]  [▒▒▒▒▒▒▒▒]  [▒▒▒▒▒▒▒▒]  [▒▒▒▒▒▒▒▒]  |  [▒▒▒▒▒▒▒▒]                            | |
| +-----------------------------------------------------------------------------------------+ |
| | AI chat outcomes   [▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒]  [▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒]                                | |
| | Customer satisfaction   [▒▒▒▒]  rows: ▒▒▒▒▒▒▒▒▒▒▒▒ / ▒▒▒▒▒▒▒▒▒ / ▒▒▒▒▒▒ / ▒▒▒▒ / ▒▒▒▒       | |
```

**Empty (new workspace)**
```
| Tickets                                                                                      |
| [ Total 0 ] [ Open backlog 0 ] [ In progress 0 ] [ Resolved 0 ]  |  [ Closed 0 ]              |
| 0 open backlog + 0 resolved + 0 closed = 0 total.                                             |
| No tickets yet. Counts appear as customers and staff create tickets.                          |
|-----------------------------------------------------------------------------------------------|
| AI chat outcomes                                                                              |
| [ Resolved by AI 0 ]   [ Escalated to a human 0 ]                                             |
| No chat conversations with an AI answer yet. Counts appear after customers use the chat.      |
|-----------------------------------------------------------------------------------------------|
| Customer satisfaction                                                                         |
|            (  star icon in a teal-50 circle, one saffron dot )                                |
|                         No ratings yet.                                                       |
|        Customers can rate a ticket after it is resolved. Ratings will appear here.            |
```

**Few ratings (5)**
```
| Customer satisfaction                                                                         |
|  (star) 3.6 out of 5 (i)                  Ratings by star count (chart as in 5.5, 0 to 5)      |
|  Based on 5 ratings                                                                            |
|  (i) Only 5 ratings so far. One more rating can change the average a lot, so read it with care. |
|  table: 5 stars 2, 4 stars 1, 3 stars 1, 2 stars 0, 1 star 1, All ratings 5                    |
```

**Card error, others fine**
```
| Tickets   ( normal tiles )                                                                   |
| AI chat outcomes                                                                              |
| [!] We couldn't load the chat outcomes.   [ Try again ]                       (error alert)   |
| Customer satisfaction  ( normal )                                                             |
```

**Page-level error and stale**
```
| [!] We couldn't load the analytics. Please try again.                         [ Try again ]   |
| ----- after an earlier success, a refresh fails: -----                                        |
| (i) Couldn't update. Showing figures from 14:05.                              [ Try again ]   |
| ( the three cards stay as they were )                                                         |
```

**Definition popover open**
```
| Open backlog (i)                                                                              |
|   +--------------------------------------------------------------+                           |
|   | Open backlog. Tickets that are not Resolved and not Closed:  |                           |
|   | the statuses Open, Assigned, In progress and Waiting for     |                           |
|   | customer. This is not the same as the status Open. A         |                           |
|   | reopened ticket counts here again.                           |                           |
|   +--------------------------------------------------------------+                           |
```

**Mobile (375 px, shell with drawer, page padding 16)**
```
+---------------------------------+
| (=) (H) Harbor Lane..  (bell)(M)|
|---------------------------------|
| Analytics                       |
| Harbor Lane Goods               |
| All time. All tickets and chat  |
| conversations since this        |
| workspace was created.          |
| Updated 14:05      [ Refresh ]  |
| +-----------------------------+ |
| | Tickets                     | |
| | Total (i)                125| |
| | All tickets                 | |
| | Open backlog (i)          13| |
| | Not resolved or closed      | |
| | In progress (i)            5| |
| | Part of the open backlog    | |
| | Resolved (i)              12| |
| | Marked resolved, not yet    | |
| | closed                      | |
| | Closed (i)               100| |
| | Final. Not in the open      | |
| | backlog.                    | |
| | 13 open backlog + 12        | |
| | resolved + 100 closed = 125 | |
| | total.                      | |
| +-----------------------------+ |
| | AI chat outcomes            | |
| | Resolved by AI (i)       31 | |
| | Escalated to a human (i) 19 | |
| | counts note ...             | |
| +-----------------------------+ |
| | Customer satisfaction       | |
| | (star) 3.8 out of 5 (i)     | |
| | Based on 24 ratings         | |
| | Ratings by star count       | |
| | 5 stars |█████████████  9   | |
| | 4 stars |██████████    7    | |
| | ... axis, title             | |
| | table (5 rows and total)    | |
| +-----------------------------+ |
+---------------------------------+
```
Touch targets 44 px (info buttons, Refresh, Try again).

## 6. Notifications centre (US-054 to US-058, US-070)

### 6.1 N01-S Notifications list, staff (desktop 1280, Priya Nair, page 1)
Route `/agent/notifications` (agent) or `/admin/notifications` (owner, admin), rendered in the same staff shell G06 as every other staff page; no sidebar item is active (D10). Window title "Notifications - Harbor Lane Goods". `h1` "Notifications". Under it `body-sm` n-700: "Harbor Lane Goods" and NOTIF_UNREAD ("3 unread") as one line; the organization name makes the active-organization scope visible (US-058 AC4). Right: the cue "Updated 14:05", a ghost [ Refresh ] button and, only while the user has unread notifications, a secondary button **[ Mark all as read ]** (Q-092 (a), DEC-114; N01 only, never in the bell dropdown). It marks every unread notification of the signed-in user in the active organization as read (all pages, not only the visible rows), needs no confirmation (marking as read is not destructive and is not undone), creates no new data and no new permission (BR-092). After it succeeds: toast NOTIF_ALL_READ "All notifications marked as read.", the dots and per-row buttons disappear, the header shows "0 unread", the bell badge hides, the button is removed and focus moves to the `h1`. On failure: the rows stay unread and the error toast NOTIF_MARK_ERROR stays until dismissed. Under 640 px the button is full width under Refresh (44 px high). Accessible name "Mark all notifications as read". Applies to N01-S and N01-C.
```
+----------------------+---------------------------------------------------------------------------------+
| (sidebar, none active)| Notifications        Updated 14:05  [ Refresh ]  [ Mark all as read ] |
|                      | Harbor Lane Goods . 3 unread                                                          |
|                      |                                                                                      |
|                      | +----------------------------------------------------------------------------------+ |
|                      | |  *  (msg)  The customer replied on SUP-000118.        26 Dec 2026, 14:05 [ Mark as read ] | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | |     (inbox) New unassigned ticket SUP-000125.         26 Dec 2026, 13:55              | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | |  *  (inbox) New unassigned ticket SUP-000124.         26 Dec 2026, 13:48 [ Mark as read ] | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | |     (inbox-return) SUP-000117 is back in the unassigned queue.  26 Dec 2026, 12:30    | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | |  *  (user) Ticket SUP-000121 was assigned to you.     26 Dec 2026, 11:40 [ Mark as read ] | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | |     (msg)  The customer replied on SUP-000109.        24 Dec 2026, 09:40              | |
|                      | |     ... rows 7 to 25 ...                                                           | |
|                      | |-----------------------------------------------------------------------------------| |
|                      | | Showing 1 to 25 of 31 notifications              < Previous   1  2   Next >        | |
|                      | +----------------------------------------------------------------------------------+ |
+----------------------+---------------------------------------------------------------------------------+
 * = 6 px teal-600 dot (unread only). (msg)... = 36 px circle, teal-50 fill, 20 px outline icon in teal-700.
```
**Row anatomy** (`<li>` in `<ul aria-label="Notifications">`, min height 64, padding 12 16, divider `--n-100`, hover `--n-50`, focus ring on the link):
| Part | Spec |
|---|---|
| Dot column | 6 px teal-600 dot for unread, an empty 6 px space for read (keeps alignment). The dot is decorative. The link contains the visually hidden prefix "Unread, " |
| Icon | 36 px circle teal-50, 20 px outline icon teal-700 (3.2), decorative |
| Text | One `<a>` to the ticket, `body` 16/24. Unread: weight 600. Read: weight 400. The reference is in `code` inside the sentence. The link area is stretched over the whole row except the button |
| Time | `<time datetime>` `caption` (14) n-700, `26 Dec 2026, 14:05`, right aligned, tabular figures |
| Mark as read | Ghost small button (32 high, hit area 44) shown on unread rows only. Accessible name "Mark as read: {text}" ("Mark as read: The customer replied on SUP-000118."). Marks without navigating (US-058 AC2) |
Link target: `/agent/tickets/:id` or `/admin/tickets/:id` by role (the page the staff member can open). Activating the text marks the notification read and opens G04 (flow F-M5-4).
**Paging:** `<nav aria-label="Pagination">` "Showing 1 to 25 of 31 notifications" (total always shown), [ Previous ], page numbers (current plus 2 each side with ellipsis), [ Next ]. No page-size selector (D10). Page in the query string (`?page=2`). A page beyond the last shows the last page. Marking read never reorders or removes rows.

**Mark as read behaviour.** The dot and the button disappear, the weight returns to normal, the header count falls ("2 unread", polite announcement), the bell badge falls, and focus moves to the row's link (the button it came from no longer exists). If the request fails the row stays unread and an error toast shows NOTIF_MARK_ERROR (stays until dismissed). Another user's or another organization's notification is never listed and, if its id is requested, the API answers not found (US-058 AC3).

### 6.2 N01-S states and wireframes
| State | Behaviour |
|---|---|
| Loading | Six skeleton rows (36 px circle, two text bars 280 and 160, time bar 120). Header count shows "Loading..." . `aria-busy`. Skeleton hidden from assistive technology. |
| Empty | Empty-state component (bell icon, one saffron dot) `h3` NOTIF_EMPTY_T and NOTIF_EMPTY_STAFF. Header count line shows only the organization name. No action button (nothing to do). |
| Error | Error alert NOTIF_ERROR and [ Try again ] in the container. The bell keeps its last badge. 429 shows THROTTLE. |
| Poll failure | Rows and count stay as they were, a `caption` line "Couldn't update. Showing earlier results." with [ Try again ] under the header (NOTIF_POLL_FAIL). No toast for a background failure. |
| New items (page 1) | Info bar (5.5 info variant, compact) at the top of the list: NOTIF_NEW as a button ("2 new notifications, show"). Pressing it refetches page 1, the new rows appear at the top and focus moves to the first new row. Rows never reorder by themselves. |
| New items (page 2 or later) | The same bar with NOTIF_NEW_PAGE as a link to page 1. |
| Mark as read success | As 6.1. |
| Ticket no longer available | The link opens G04 which shows NA_TICKET in place of the ticket (flow F-M3-7). The notification stays read. |
| Forbidden / other | A customer or a user without a staff membership never reaches this route (A17). |

**Loading and empty**
```
| Notifications                                                    Updating...  [ Refresh ]     |
| Harbor Lane Goods . Loading...                                                                 |
| +-----------------------------------------------------------------------------------------+ |
| |   (o)  [▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒]                                    [▒▒▒▒▒▒▒▒]             | |
| |   (o)  [▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒]                                       [▒▒▒▒▒▒▒▒]             | |   x6
| +-----------------------------------------------------------------------------------------+ |

| Notifications                                                                                  |
| Harbor Lane Goods                                                                              |
| +-----------------------------------------------------------------------------------------+ |
| |                 (bell in a teal-50 circle, one saffron dot)                             | |
| |                       You have no notifications.                                         | |
| |      You'll see assignments, customer replies and new tickets here.                      | |
| +-----------------------------------------------------------------------------------------+ |
```
**Error and poll failure**
```
| +-----------------------------------------------------------------------------------------+ |
| | [!] We couldn't load your notifications.                                  [ Try again ]  | |
| +-----------------------------------------------------------------------------------------+ |
|                                                                                                |
| Couldn't update. Showing earlier results.  [ Try again ]           (caption, above the list) |
```
**New items cue (page 1) and after pressing it**
```
| +-----------------------------------------------------------------------------------------+ |
| | (i) [ 1 new notification, show ]                                                         | |
| |-----------------------------------------------------------------------------------------| |
| |  *  (msg) The customer replied on SUP-000118.        26 Dec 2026, 14:05  [ Mark as read ]  | |   rows unchanged
|
| after Show (prototype: "New unassigned ticket SUP-000126.", 26 Dec 2026, 14:36, unread):     |
| |  *  (inbox) New unassigned ticket SUP-000126.        26 Dec 2026, 14:36  [ Mark as read ]  | |   focus here
| |  *  (msg) The customer replied on SUP-000118.        26 Dec 2026, 14:05  [ Mark as read ]  | |
```
**Mobile (375 px)**
```
+---------------------------------+
| (=) (H) Harbor Lane..  (bell)(P)|
|---------------------------------|
| Notifications                   |
| Harbor Lane Goods . 3 unread    |
| Updated 14:05      [ Refresh ]  |
| +-----------------------------+ |
| | * (msg) The customer        | |
| |   replied on SUP-000118.    | |
| |   26 Dec 2026, 14:05        | |
| |   [ Mark as read ]             | |   44 px high, left aligned
| |-----------------------------| |
| |   (inbox) New unassigned    | |
| |   ticket SUP-000125.        | |
| |   26 Dec 2026, 13:55        | |
| |-----------------------------| |
| | Showing 1 to 25 of 31       | |
| | [ Previous ]   [ Next ]     | |
| +-----------------------------+ |
+---------------------------------+
```
Under 640 px the time sits under the text, the button under the time, page numbers collapse to Previous and Next with "Page 1 of 2".

### 6.3 N01-C Notifications list, customer (reused from Module 2)
Exactly the Module 2 design (`wireframes.md`, "N01 / N02 Customer notifications"), in the portal shell, route `/w/:ws/notifications`, with the Module 2 sample (Northwind Learning). Module 5 confirms only these points so staff and customers behave alike:
| Point | Rule |
|---|---|
| Types | Only NOT-02, text "Our team replied on {ref}." (3.2). No notification exists for internal notes or status changes (US-055 AC2, AC3, BR-091), so none is ever drawn |
| Row | Same anatomy as 6.1 (dot, 36 px icon circle, link, time, [ Mark as read ] on unread rows). Link goes to C06 `/w/:ws/tickets/:id`. [ Mark all as read ] in the header while unread exist (6.1, DEC-114) |
| Paging | 25 per page, "Showing 1 to 25 of 31 notifications", newest first |
| States | Loading, empty (title "No notifications yet", NOTIF_EMPTY_CUST), error (NOTIF_ERROR), poll failure, new-items cue: as 6.2 with the customer texts |
| Names | Customers see "Our team", never a staff name (DEC-102) |
| Isolation | A customer sees only their own notifications of this organization. Another customer's notification id is answered as not found (US-055 AC4, US-058 AC3) |
```
 Notifications                          Updated 14:05  [ Refresh ]  [ Mark all as read ]
 Northwind Learning . 1 unread
 +--------------------------------------------------------------------------+
 | *  (reply) Our team replied on SUP-000123.     26 Dec 2026, 14:05 [ Mark as read ] |
 |    (reply) Our team replied on SUP-000118.     24 Dec 2026, 09:12                 |   (full stop included)
 +--------------------------------------------------------------------------+
 Showing 1 to 25 of 31 notifications                   < Previous  1  2  Next >
```

### 6.4 N02 bell and dropdown (reuse) and the cues Module 5 adds
G09 (Module 3 section 8) is reused unchanged for staff, and the Module 2 dropdown for customers. Module 5 adds nothing visual to them except:
- The "View all notifications" link goes to N01-S (staff) or N01-C (customer).
- The first unread count request after sign-in and the focus refetch use the same endpoint as N01 (one count source, Phase 5), so the bell badge and the N01 header count cannot disagree for more than one poll interval (30 s).
- When N01 is open and the bell badge rises, the N01 "N new notifications, show" bar (6.2) appears; the dropdown behaviour is unchanged.
- The dropdown shows the 5 latest for staff and customers alike (aligned in the v0.7 shared-docs pass; no story sets a number).

## 7. Notification catalogue (every NOT item of the approved scope)
| Rule | Type key | Recipients | Created when | Not created when | Text (3.2) | Opens | Stories |
|---|---|---|---|---|---|---|---|
| NOT-01 | ticket_assigned | the new assignee | an admin or owner assigns or reassigns the ticket to that staff member | the agent takes the ticket themselves, or an admin assigns to themselves | Ticket {ref} was assigned to you. | G04 | US-054, BR-090 |
| NOT-02 | staff_public_reply | the ticket's customer | staff add a public reply | internal note, status change (US-055 AC2, AC3) | Our team replied on {ref}. | C06 | US-055, BR-090 |
| NOT-03 | (not a type) | any user | the user marks their own notification read (no one else's) | n/a | n/a | n/a | US-058, BR-092 |
| NOT-04 | email notifications | none | P1, not in the MVP (email only for reset and invitation codes, DEC-031) | always | not designed | n/a | mvp-scope |
| NOT-05 | preferences | none | P2, not in the MVP | always | not designed | n/a | mvp-scope |
| NOT-06 | customer_reply | the ticket's assignee | the customer posts a reply on an assigned ticket | the ticket has no assignee (accepted gap, US-056 AC2) | The customer replied on {ref}. | G04 | US-056 |
| NOT-07 | new_unassigned_ticket | every active owner, admin and agent of the organization | a new unassigned ticket is created by a customer, by escalation or by staff | the staff creator, inactive members, other organizations, returned or reopened tickets (NOT-08 instead, US-057 AC5) | New unassigned ticket {ref}. | G04 | US-057 |
| NOT-08 | ticket_requeued | every active owner, admin and agent, the person who caused it is not excluded (DEC-038) | a reopen with an unavailable previous assignee, or a system unassignment on deactivation of the assignee | a reopen that returns the ticket to In progress with its assignee (US-070 AC3) | {ref} is back in the unassigned queue. | G04 | US-070, BR-093 |

Text rules (all types): built from the type and the reference only (DEC-044, ASM-032). No customer name, no staff name, no subject, no message or note text (BR-060, US-054 AC4, US-070 AC7). NOT-08 does not say why the ticket returned (a reopen or a deactivation), because agents cannot see member status (P-16, Module 3 D12). A recipient who was offline finds the notification at the next sign-in (US-057 AC3, US-070 AC5).

## 8. Accessibility notes for Module 5 (adds to accessibility.md, WCAG 2.1 AA target, DEC-091)
| Area | Requirement |
|---|---|
| Landmarks and headings | Shell landmarks as Module 3 section 10. One `h1` per page ("Analytics", "Notifications"), one `h2` per N03 card, `h3` for the chart title. Unique window titles. |
| Chart | Container `role="img"` with `aria-label` (ANA_SAT_ALT). The data table with the same figures is always visible and outside the image container, so a screen reader user reads real table semantics. Bars are not focusable, no information is available only on hover. Value labels are always visible. Integer axis. No colour-only meaning (one series), contrast: bars 5.99:1 and hover 8.02:1 against white, baseline 3.15:1, labels ink (16.78:1), axis text n-700 (9.93:1), all calculated, RSK-040. Works at 320 px and 200 percent zoom (plot shrinks, table stays readable), forced-colours mapped to system colours (D9). No animation. |
| Stat tiles | `dl` with `dt` (label) and `dd` (number). The number is not announced as live content. Figures use text, never images. The reconciliation line is plain text. |
| Info popovers | Button name "About {metric}", `aria-expanded`, `aria-controls`, panel directly after the button, Esc closes and keeps focus on the button, not hover-only, 44 px hit area. |
| Updates | The "Updated" cue is not a live region. A manual Refresh announces ANA_UPDATED_SR politely once. Background focus refetch and the poll never announce. Errors use `role="alert"`, stale and caution notices `role="status"`. |
| Notification list | `<ul aria-label="Notifications">`, each link name starts with "Unread, " for unread rows (the dot is decorative), time in `<time>`, [ Mark as read ] name includes the text of its notification. Header count change announced politely ("2 unread"). Bell count announced only when it rises (accessibility.md section 6). |
| Keyboard | Tab order: Refresh, then each row link then its Mark as read button, then pagination. Enter on a row link navigates, Space or Enter on Mark as read acts. After Mark as read focus goes to that row's link. After "show" focus goes to the first new row. No keyboard trap. |
| Targets | 44 px for info buttons, Mark as read, Refresh, Try again, pagination controls on touch widths. |
| Colour | Unread state = dot plus weight plus hidden text plus the button, never colour alone. Info caution = icon plus text plus bar. |
| Time | Absolute times with `datetime`; the cue shows local time. SC 2.2.1 deviation unchanged (DEC-091). |

## 9. Deliberately not included (no approved story)
Date-range filter or placeholder (ANA-02, P1), counts by status and priority (ANA-03, P1), agent workload (ANA-04, P1), CSV export (ANA-07, P2), AI provider failure rate and usage panel (AI-08 not promoted, success-metrics), first response time and resolution time (no dashboard requirement in the MVP), percentages and rates, trend lines, comparison with a previous period, targets or goal lines (BR-113, Q-041), ticket reopen count, tile or chart click-through to tickets, a view of individual ratings or comments (US-059 AC7, Q-030), per-agent or per-customer breakdowns, an analytics page for agents, notification filters, "unread only" toggle, "Mark as unread", delete or archive a notification, notification preferences (NOT-05), email notifications (NOT-04), push, sound or desktop notifications, unread count in the browser tab title, a sidebar item for notifications, a notification for ticket status changes to the customer (excluded by US-055 AC3, BR-090), and "Mark all as read" in the bell dropdown (it exists on N01 only, US-058 AC5-6, DEC-114).

## 10. Story coverage and permission check
| Story | Where it is satisfied | Notes |
|---|---|---|
| US-060 | N03, N03-A (5.2) | AC1 four counts all-time (Total, Open backlog, In progress, Resolved), AC2 bucket rules in the popovers and the reconciliation line, AC3 Closed shown separately outside the backlog, AC4 reopen visible after the next refetch, AC5 A17 for agent and customer, AC6 organization-only (no other organization named). |
| US-061 | N03-B (5.3) | AC1 two counts, AC2 and AC3 and AC4 in ANA_DEF_AI_RES and ANA_DEF_AI_ESC, AC5 "Conversations without an AI answer are never counted here", AC6 organization-only, AC7 A17 for others. Labels decided (Q-093 (a), DEC-116). |
| US-062 | N03-C (5.5) | AC1 chart plus number of ratings, AC2 empty state without error, AC3 organization-only, AC4 A17 for others. |
| US-059 | Module 2 C07 (input), N03-C (only the aggregate) | AC7 no comments anywhere in Module 5. |
| US-054 | N01-S, G09 | NOT-01 text, no notification for self-assignment, text without note content. |
| US-055 | N01-C | Customer text, only NOT-02, own notifications only. |
| US-056 | N01-S, G09 | NOT-06 text, assignee only. |
| US-057 | N01-S, G09 | NOT-07 text, creator excluded (no row is drawn for the creator). |
| US-070 | N01-S, G09 | NOT-08 text, no cause, owners included (DEC-038). |
| US-058 | N01-S, N01-C, N02 | AC1 own, active organization, newest first, unread flagged, paginated. AC2 Mark as read lowers the count. AC3 not-found for another user's or organization's item. AC4 only the active organization (organization name on the page, route per workspace). AC5 [ Mark all as read ] on N01 marks all of the user's own unread notifications in the active organization (6.1). AC6 the bell dropdown has per-item mark as read only. AC7 with no unread notifications the button is not shown, so nothing can change and no error appears. |
| US-006, US-065 | A17 | Generic page for N03 by agent or customer and for other organizations' resources. |

Permission check against `permission-matrix.md`: P-54 (own notifications for all five roles that have them, customers included; staff types only to staff), P-55 (ticket counts, owner and admin only), P-56 (AI counts, owner and admin only), P-57 (satisfaction chart, owner and admin only). Agents, customers and anyone outside the organization get A17 and no data.

## 11. Impact on later phases
- **Phase 4 follow-ups:** PM review of this module (end-user view), then BA and Architect with the full design. Q-092 (DEC-114) and Q-093 (DEC-116) are decided.
- **Phase 5 (Tech Lead, API):** one or more owner/admin-only analytics endpoints returning **plain counts only, never rows**: ticket buckets per BR-110 (total, open backlog, in progress, resolved, closed), conversation counts per BR-111 (Resolved by AI, Escalated to a human), ratings per star 1 to 5 per BR-112 (the UI derives the number of ratings and the average, ASM-039); tenant from the verified membership only; a decision whether seeded demo data is flagged or excluded from reporting (success-metrics cross-cutting rule); notification list with total and unread counts, page size 25 default and 100 maximum, mark one read, not-found for foreign ids; the count endpoint shared by the bell and N01. Rate-limit and 429 shape for analytics (THROTTLE copy).
- **Phase 6 (Frontend):** chart wrapper that renders a horizontal bar chart with the stated tick rule, direct labels, `role="img"` summary and the data table; stat tile and popover components; per-card skeletons and error states; notification row component shared by N01-S, N01-C and the bell; focus-refetch and 30 s poll cues; new-items bar. Recharts is the baseline (DEC-039), the spec does not depend on it.
- **Phase 7 (QA, Automation):** known data set test (counts equal the BR-110 buckets, US-060 AC2), reopen test (AC4), closed shown separately, tenant isolation (another organization's tickets, conversations and ratings never included), agent and customer receive forbidden at the API and A17 in the UI, AI counts for the five cases of US-061 (AC2 to AC5), zero-rating empty state with no error, one to nine ratings caution copy, chart table equals chart equals average, no comment visible in any API response for staff, notification triggers (BR-090, BR-091, BR-093), notification text contains no names or note content, N01 not-found for another user's id, mark read lowers the count, keyboard walk of N03 and N01, 320 px and 200 percent zoom, forced-colours and contrast check of bars (RSK-040, RSK-050).
- **Prototype:** N03 and N01-S are built from this file with the data in 3.1. Reachable states by a review-only switch: N03 populated, loading, few ratings (5), empty, error per card, page-level error, stale notice; popovers on all eight metrics; N01 populated (page 1 and page 2), loading, empty, error, poll-failure line, simulated new-items bar at 30 s, mark read, opening row 4 (NA_TICKET). The bell G09 uses the same notification data as N01 (D13).

## 12. Follow-up edits for shared docs (applied in the shared-docs v0.7 pass)
- `screen-inventory.md`: Module 5 rows become N01 (variants N01-S and N01-C), N02 (staff instance G09), N03 with panels N03-A, N03-B, N03-C and popover N03-P; story index US-054 to US-058 and US-070 keep N01 and N02, US-060 to US-062 N03 (no change in story coverage). Add the two Module 5 questions Q-092 and Q-093.
- `information-architecture.md`: state that `/agent/notifications` and `/admin/notifications` have no sidebar item (reached from the bell) and that no sidebar item is active there; confirm `/admin/analytics` is the metrics page and D01 has no metrics.
- `user-flows.md`: add F-M5-1 to F-M5-4 or reference this file.
- `design-system.md`: add "Module 5 components" as 5.16: stat tile (`dl`, display-lg number), metric info popover, horizontal bar chart (this file 5.5 is the source), notification row, compact "new notifications" bar, chart skeleton.
- `accessibility.md`: reference section 8 of this file in 8a.
- `module-3-agent-workspace.md` G09 sample: replace the row "SUP-000125 is back in the unassigned queue, 12:30" (SUP-000125 is created at 13:55 in the same document) by the dataset in 3.1 (SUP-000117 as the NOT-08 example, NOT-07 row for SUP-000125 at 13:55 read).
- `wireframes.md` Module 2 N01/N02 customer text: the text "Our team replied on SUP-000123" gets a final full stop (3.2); both dropdowns show the 5 latest items (decided DEC-121; applied in design-system, Module 3 and the inventory).
- `requirements/user-stories.md` (BA): if Q-092 is approved, add one acceptance criterion to US-058 for "Mark all as read"; if Q-093 option (a), no change (BR-111 already reads AI-assisted as AI-resolved, ASM-011).
- `requirements/traceability.md`: ANA-01 to N03-A, ANA-05 to N03-B, ANA-06 to N03-C, NOT-01 to NOT-03 and NOT-06 to NOT-08 to N01 and N02.

## Assumptions (ASM-IDs)
ASM-038 (caution under 10 ratings), ASM-039 (analytics API returns counts and per-star ratings only, UI derives average), ASM-040 (analytics refresh without polling). Existing and relied on: ASM-010 (no metrics on the agent landing), ASM-011 (AI-assisted means AI-resolved), ASM-032 (notification text built in the frontend).

## Risks (RSK-IDs)
RSK-049 (few customers may rate because they are not notified of a resolution, so the satisfaction sample stays small), RSK-050 (SVG chart accessibility and forced colours), RSK-040 (contrast values calculated, not tool-verified).

## Open questions (Q-IDs)
None. Q-092 (DEC-114) and Q-093 (DEC-116) decided.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.3 | 2026-12-26 | Final-review clean-up: "Mark as read" label, NOTIF_ALL_READ key added, comment reworded, section 9 and 10 corrected (Mark all as read exists on N01, US-058 AC5-7), dropdown shows 5 latest everywhere (DEC-121) | UI/UX Designer |
| 0.2 | 2026-12-26 | Part 2 decided (Q-092 Mark all as read drawn on N01-S and N01-C, DEC-114; Q-093 labels DEC-116; ASM-038 confirmed DEC-117); dropdown counts aligned to 5; follow-ups applied | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial Module 5 design: analytics page N03 (tickets, AI chat outcomes, satisfaction chart with data table and small-sample rules), staff notifications list N01-S, customer N01-C and bell referenced, notification catalogue NOT-01 to NOT-08, flows F-M5-1 to F-M5-4, states, sample data, accessibility, impact and follow-ups (DEC-109) | UI/UX Designer |
