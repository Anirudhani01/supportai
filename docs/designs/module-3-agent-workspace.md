---
title: Module 3 — Agent workspace (flows, screens, wireframes, decisions)
owner: UI/UX Designer
status: Draft
version: 0.5
last_updated: 2026-12-26
reviewed_by:
approved_by:
source_refs: [US-035, US-036, US-038, US-039, US-040, US-041, US-042, US-043, US-044, US-045, US-046, US-047, US-048, US-049, US-051, US-053, US-054, US-056, US-057, US-058, US-070, BR-040, BR-041, BR-042, BR-043, BR-044, BR-045, BR-046, BR-047, BR-048, BR-049, BR-050, BR-052, BR-053, BR-054, BR-060, BR-061, BR-062, BR-063, BR-090, BR-091, BR-092, BR-093, BR-162, P-34 to P-50, P-54, P-58, DEC-030, DEC-033, DEC-034, DEC-038, DEC-044, DEC-046, DEC-061, DEC-073, DEC-079 to DEC-081, DEC-088, DEC-091, DEC-094, DEC-096, DEC-099, DEC-103, NFR-040, NFR-042, NFR-043]
---

# Module 3 — Agent workspace

## Purpose
Everything needed to design and build the staff side of ticket handling: the staff app shell, the agent landing page, the two queues, ticket details with replies, internal notes, status, assignment and history, staff ticket creation for an existing customer, and the staff notification bell. It is written so a prototype builder needs no further questions: sizes, copy, states and rules are stated. Tokens and components come from `design-system.md` v0.4 (used exactly, "Calm and trustworthy"); shell and form conventions from `wireframes.md` section 0 and V; routes from `information-architecture.md`; this file is the only file written for Module 3 (the shared design files are read-only for this module, so required follow-up edits are listed in section 13 for the Coordinator).

Scope check: every screen and behaviour below is backed by a user story (section 1 and section 12). Where a useful idea has no story it is listed under "Deliberately not included" (section 11) instead of being designed.

## Content

## Part 1 — Decided by Designer (user may override)
Logged as DEC-103 (Decided by: UI/UX Designer). The one privacy-sensitive item (D13) was proposed and is now **decided by the user (DEC-104: Q-082 (a), Q-083 (a))**.

| # | Decision | Alternatives considered | Impact |
|---|---|---|---|
| D1 | **Staff shell.** Top bar 60 px (lockup, organization chip with role badge, bell, user menu with Profile and Log out only, DEC-091) and a 248 px sidebar. Items per role as in IA section 3. No counts, badges or metrics in the navigation. Under 768 px the sidebar is a drawer. | Count badge on "Unassigned queue" | G06; US-004, US-005, US-006, US-010; Frontend shell |
| D2 | **Agent landing G01** is two panels, "Assigned to me" and "Unassigned queue", 10 rows each with a "View all" link. No charts or numbers beyond the list totals (ASM-010, US-038 AC5). | Single combined list; stat cards | G01; US-038 |
| D3 | **One list pattern for G01, G02, G03 (and the admin list D02).** Search by reference and subject only, single-select filters (status, priority, category), one sort select, page size 25 / 50 / 100, all state in the URL query string so Back keeps context. Default status filter is "Active" (every status except resolved and closed, BR-110, ASM-034). The unassigned queue hides the status filter because every unassigned ticket is `open` and sorts oldest first (fair queue). The assigned list sorts last updated first. | Multi-select filters; sortable column headers; infinite scroll | G02, G03; US-038, US-040, US-053; BR-052; DEC-046 |
| D4 | **Take** is available on every unassigned row and on the ticket. A lost race shows one message that never names the other agent (BR-047: an agent must not learn about tickets of other agents). | Confirm dialog before taking | G03, G04; US-042 AC1-3 |
| D5 | **Ticket detail G04 layout.** Header with reference (mono), subject, status pill and priority badge. Main column has tabs Messages, AI conversation (only if a conversation is linked, US-048 AC2) and History, with the composer under the messages. Side column has four cards: Customer, Assignee, Status, Details. Under 1024 px the side cards sit **above** the tabs in a collapsed disclosure (this amends IA section 5 "stacks below", so status and assignment stay reachable without scrolling past a long thread). | History inline in the thread; side column below on mobile | G04; US-036, US-041 to US-049, US-051, US-053 |
| D6 | **Status control** shows only the BR-041 targets allowed for this viewer and this ticket state, as buttons (table in 6.5). When none is allowed, a sentence explains the next step instead of disabled buttons. "Close ticket" and "Reopen ticket" open a confirmation dialog. | Select with disabled options | G04, G08; US-043, US-045, US-046; BR-041 to BR-043, DEC-033 |
| D7 | **Priority and category** are edited in the Details card with one explicit Save button, visible only to the assignee, admins and owners. | Save on every change | G04; US-044; BR-048 |
| D8 | **Composer** has two tabs, Public reply and Internal note, each with its own draft, its own helper line and its own button wording. The mode is shown by border style, background, icon, label and button text together (design-system 5.10). An agent who has not taken the ticket sees a disabled composer and "Take this ticket to reply". On a resolved ticket only Internal note is available. A closed ticket has no composer. Leaving with unsent text asks first. | One textarea with a visibility switch; confirm dialog before every public reply | G04, G08; US-049, US-051; BR-054, BR-062 |
| D9 | **Assign and Reassign** (owner and admin only) are one dialog (G07) listing active staff, plus an "Assign to me" shortcut on unassigned tickets. Agents get no reassign or release control. Agents who own a ticket see a one-line explanation. | Inline select in the side card | G07; US-041; BR-045; DEC-033 |
| D10 | **Freshness.** Lists and ticket pages refresh on window focus, when the 30 s notification poll reports a matching event, and by a manual Refresh button with a "Updated 14:05" cue (DEC-088, DEC-044). New messages are never inserted under the user's cursor and drafts are never reset. | Own 30 s polling per ticket page; live push (MSG-05 is P1) | G01 to G04, G09; US-038 AC2, US-053; RSK-044 |
| D11 | **Staff bell G09.** Shows the 5 latest notifications of the four staff types (NOT-01, NOT-06, NOT-07, NOT-08), text composed from type and reference only (DEC-044 payload), per-item "Mark as read", no "Mark all as read" in the dropdown (it exists on N01 only, Q-092, DEC-114). "View all" goes to N01 (Module 5). | Mark all as read; grouping by type | G09; US-054, US-056, US-057, US-058, US-070 |
| D12 | **History wording** never says "deactivated" (agents cannot see member status, P-16, except the single staff-only inactive-customer notice on that customer's own ticket, DEC-107). A system unassignment reads "returned to the unassigned queue because its assignee became unavailable". | Name the cause | G04 History; US-047 AC1; BR-049 |
| D13 | **DECIDED by the user (DEC-104, Q-082 (a)): staff ticket creation G05 identifies the customer by exact email.** A "Find customer" lookup shows the customer's name for confirmation. Every failure (no account, account of another organization, inactive) gives the same message. The searchable picker is not offered (it would widen an agent's view beyond P-16). See Q-082. | (b) exact email with no preview, (c) picker for owner and admin only, (d) picker for all staff | G05; US-035; P-16, P-34; RSK-043 |
| D14 | **"No longer available" state.** If an action or refresh finds that the viewer lost access to an open ticket (reassigned to another agent), the ticket body is replaced by "This ticket is no longer available to you." A fresh load of an inaccessible URL still shows the generic A17 "Page not found" (US-065). | Same generic page for both | G04; US-038 AC3, US-065 |

## Part 2 — Needs user decision
New questions, most blocking first. All are logged in `open-questions.md`. Recommendations are the Designer's; DEC-036 routing is stated.

| Q | Question | Why it needs a decision | Options | Designer recommendation | Decider |
|---|---|---|---|---|---|
| Q-082 (**decided (a), DEC-104**: exact email plus "Find customer" with name confirmation, one generic failure, lookups rate-limited and audited by the Tech Lead) | How do staff identify the customer when creating a ticket (US-035)? | Privacy and security. Agents may not list members (P-16). A picker lets an agent browse customers they have no ticket with. Any lookup also lets staff test whether an email belongs to a customer (RSK-043). | (a) exact email plus lookup that shows the name for confirmation. (b) exact email, checked only on submit. (c) searchable picker for owner and admin only. (d) searchable picker for all staff. | (a): it reveals exactly what the created ticket would reveal, and a ticket created for the wrong person cannot be edited or deleted (BR-048, P-53). Tech Lead throttles and audits the lookup. G05 is drawn as (a). | User |
| Q-083 (**decided (a), DEC-104**: staff see customer name and email) | Do staff see the customer's email as well as the name in the ticket context? | Privacy. P-16 and P-35 mention the name only. The customer join page already says staff see name and email (DEC-085g). | (a) name and email. (b) name only for agents, both for owner and admin. | (a). G04 is drawn as (a). | User |
| Q-084 (**decided (a), DEC-105**: recorded as staff-only history events, never shown to customers) | Should a priority or category change appear in the ticket history? | BR-049 and US-047 list only status and assignment events. A handover is easier if staff see who raised the priority. | (a) record as staff-only events. (b) not recorded. | (a). Decided (a): the History tab shows the two extra event types (6.3). | Business Analyst (DEC-036) |
| Q-085 (**decided (a), user decision**: staff may reply; staff-only INACTIVE_NOTICE in the composer) | May staff reply on a ticket whose customer account has been deactivated? | No story. The customer cannot log in to read the reply. | (a) allowed, with a staff-only notice in the composer. (b) public reply blocked, notes allowed. | (a), no rule change. G04 is drawn as (a) with the notice (copy INACTIVE_NOTICE). The notice appears only if the API returns the customer's state to staff, which is a Tech Lead decision. | Business Analyst (DEC-036) |

Not questions (decided by the user or by earlier decisions and applied here): Q-080 customers see "Support team" only (DEC-102, so staff names are shown only inside the staff app); Q-054 no admin exception for agents; Q-043 self-assignment; Q-057 only linked conversations; DEC-033 reopen as an action and no release.

## 1. Module 3 screen list (IDs continue the inventory's G-series)

| ID | Screen | Type | Roles | Route (proposed) | User stories |
|---|---|---|---|---|---|
| G06 | Staff app shell (top bar, sidebar, drawer, user menu, page frame) | Layout | agent, admin, owner | wraps `/agent/*` and `/admin/*` | US-004 AC1, US-005, US-006, US-010 (Profile link) |
| G01 | Agent dashboard (landing) | Page | agent | `/agent` | US-038 AC5, AC1 |
| G02 | Assigned to me (list, also the shared list pattern) | Page | agent | `/agent/tickets/assigned` | US-038, US-040, US-053 (paging of the list), US-036 |
| G03 | Unassigned queue with Take | Page | agent | `/agent/tickets/unassigned` | US-038, US-040, US-042, US-036 |
| G04 | Ticket details (staff): header, Messages with composer, AI conversation, History, side cards Customer, Assignee, Status, Details | Page | agent, admin, owner | `/agent/tickets/:id`, `/admin/tickets/:id` | US-036, US-041, US-042, US-043, US-044, US-045 (staff reopen), US-046, US-047, US-048, US-049, US-051, US-053, US-038 AC3 |
| G05 | New ticket for an existing customer | Page | agent, admin, owner | `/agent/tickets/new`, `/admin/tickets/new` | US-035, US-057 AC4 |
| G07 | Assign and reassign dialog | Overlay | owner, admin | opened from G04 (and from D02 rows) | US-041 |
| G08 | Confirmation dialogs: Close ticket, Reopen ticket, Discard unsent text | Overlay | agent, admin, owner | opened from G04, G05 | US-046, US-045, US-049, US-051 (guard) |
| G09 | Staff notification bell and dropdown (the staff instance of inventory N02; the full list N01 stays Module 5) | Overlay | agent, admin, owner | in G06 top bar | US-054, US-056, US-057, US-058, US-070 |

Variant, not a new screen: **D02 All tickets** (Module 4 owns it) reuses G02 with the Assignee column and filter and a row action "Assign" that opens G07 (US-039, US-040, US-041). Specified in 5.3 so Module 4 does not redesign it.

Pages count: 5 routed pages (G01 to G05), 1 layout, 3 overlays. Stories with no Module 3 screen by design: US-050 and US-052 (customer side, Module 2), US-045 customer reopen (C06).

## 2. Conventions used in this module

### 2.1 Fictional sample data (use in the prototype)
Organization "Harbor Lane Goods" (monogram H). Staff: Priya Nair (agent, the logged-in agent in the examples), Tomas Weber (agent), Mei Tanaka (admin), Owen Brooks (owner). Customers: Lena Fischer lena.fischer@example.com, Jorge Ruiz jorge.ruiz@example.com, Aisha Khan aisha.khan@example.com, Sam Okafor sam.okafor@example.com. Categories: Billing, Technical, Account, Other.

| Reference | Subject | Customer | Status | Priority | Category | Assignee | Updated |
|---|---|---|---|---|---|---|---|
| SUP-000118 | Refund for a damaged mug | Lena Fischer | In progress | High | Billing | Priya Nair | 26 Dec 2026, 14:05 |
| SUP-000121 | Cannot update delivery address | Jorge Ruiz | Assigned | Medium | Account | Priya Nair | 26 Dec 2026, 11:40 |
| SUP-000109 | Wrong size shipped | Lena Fischer | Waiting for customer | Low | Other | Priya Nair | 24 Dec 2026, 16:22 |
| SUP-000102 | Invoice copy request | Jorge Ruiz | Resolved | Low | Billing | Priya Nair | 22 Dec 2026, 09:10 |
| SUP-000124 | Discount code rejected at checkout | Aisha Khan | Open | Medium | Billing | none | 26 Dec 2026, 13:48 |
| SUP-000125 | Parcel marked delivered but not received | Sam Okafor | Open | Urgent | Other | none | 26 Dec 2026, 13:55 |
| SUP-000123 | Login link does not work | Sam Okafor | In progress | Medium | Technical | Tomas Weber | 26 Dec 2026, 10:02 (not visible to Priya) |

### 2.2 Shared components (all from design-system.md)
- Reference: `code` token (JetBrains Mono 14/20), ink, never wrapped, always shown in full (US-036 AC1).
- Status pill: five of the six pills plus closed, exactly design-system 5.8. Priority badge: 5.9. "Reopen" is a button, never a pill.
- Dates: `26 Dec 2026, 14:05` local with the UTC value in `datetime`. In lists a relative form ("2 h ago", "Yesterday") may be shown with the absolute value in a tooltip that also opens on focus (design-system section 8).
- Buttons: 5.1. Inputs: 5.2 (counter from 80 percent of a BR-162 limit, turns #B3261E over the limit, error text names the limit). Alerts: 5.5. Toasts: 5.6. Empty states: 5.7 (72 px teal-50 circle, outline icon, one saffron detail, `h3`, one muted line, one action).
- Page frame inside G06: canvas `--n-50`, content max width 1280, padding 32 (24 under 1024, 16 under 640). Page header = `h1` (28/34) left, page actions right, 24 px below it the content.
- List container (tables): white, 1 px `--border`, radius 12, `--shadow-sm`; filter bar inside the top of the container, padding 16, bottom divider `--n-100`; table header on `--n-25` with `label` text n-700; row height 56; row hover `--n-50`; dividers `--n-100`.
- Disabled-versus-hidden rule (IA): a control the role may never use is hidden. A control that becomes available after a step the user can take (Take, Assign) is replaced by an explanation plus that step (D8, D6).

### 2.3 Copy keys (exact strings) used in this module
| Key | Text |
|---|---|
| TAKE_OK | You took {ref}. It is now in Assigned to me. |
| TAKE_CONFLICT | Someone else took this ticket first. It is no longer in your queue. |
| ASSIGN_OK | {ref} assigned to {name}. |
| REASSIGN_OK | {ref} reassigned to {name}. |
| ASSIGN_BAD_PERSON | That person can't be assigned to this ticket. Choose someone else. |
| ASSIGN_BAD_STATE | This ticket can't be assigned in its current status. We refreshed it. |
| STATUS_OK | Status changed to {status}. |
| STATUS_REJECTED | That status change is no longer available because the ticket changed. We refreshed it. |
| REOPEN_OK_ASSIGNED | {ref} reopened and returned to {name}. |
| REOPEN_OK_QUEUE | {ref} reopened and returned to the unassigned queue. |
| CLOSE_OK | {ref} closed. |
| DETAILS_OK | Details saved. |
| REPLY_OK | Public reply sent. |
| NOTE_OK | Internal note added. |
| REPLY_REJECTED | This ticket no longer accepts public replies. We refreshed it. Your text is still in the box. |
| NOTE_REJECTED | This ticket no longer accepts notes. We refreshed it. Your text is still in the box. |
| NA_TICKET | This ticket is no longer available to you. It may have been assigned to someone else. |
| CUSTOMER_NOT_FOUND | We couldn't find an active customer with that email in this workspace. Check the address. The customer needs an account on your portal before you can create a ticket for them. |
| CREATE_OK | Ticket {ref} created for {name}. It is in the unassigned queue. |
| INACTIVE_NOTICE | This customer's account is inactive. They won't see replies until it is reactivated. (staff-only info alert in the composer area, shown only on that ticket; Q-085 (a) decided; needs the API to return the customer's state to staff on the ticket) |
| MSG_EMPTY_PUBLIC | Enter a reply (1 to 10,000 characters). |
| MSG_EMPTY_NOTE | Enter a note (1 to 10,000 characters). |
| MSG_LONG | Message must be 10,000 characters or fewer. |
| SUBJECT_EMPTY | Enter a subject (1 to 200 characters). |
| SUBJECT_LONG | Subject must be 200 characters or fewer. |
| DESC_EMPTY_STAFF | Enter a description (1 to 10,000 characters). |
| DESC_LONG | Description must be 10,000 characters or fewer. |
| CATEGORY_REQUIRED | Choose a category. |
| LIST_ERROR | We couldn't load the tickets. Please try again. |
| SERVER | Something went wrong. Please try again. (shared, wireframes.md) |
| THROTTLE | Too many attempts. Please wait a while and try again. (shared) |
| EMAIL_BAD | Enter a valid email address. (shared) |

## 3. Flows (Mermaid, no semicolons in node or edge text)

### F-M3-1. Agent daily work, from login to close (US-004, US-038, US-042, US-043, US-046, US-049)
```mermaid
flowchart TD
  A04["A04 Staff login"] --> G01["G01 Dashboard: Assigned to me and Unassigned queue"]
  G01 -->|"View all assigned"| G02["G02 Assigned to me"]
  G01 -->|"View all unassigned"| G03["G03 Unassigned queue"]
  G03 -->|"Take on a row"| TK{"Server result"}
  TK -->|"success"| TOK["Toast TAKE_OK and the row leaves the queue"]
  TK -->|"already taken"| TC["TAKE_CONFLICT and the list refreshes. Ticket unchanged"]
  TOK --> G02
  G03 -->|"Open a ticket"| G04["G04 Ticket details"]
  G02 -->|"Open a ticket"| G04
  G04 --> W["Read customer, AI conversation and history"]
  W --> R["Send a public reply or add an internal note"]
  R --> S["Change status with the allowed buttons"]
  S --> RES{"Resolved?"}
  RES -->|"no"| G04
  RES -->|"yes"| CL["Close ticket after confirmation (final)"]
  CL --> G02
```

### F-M3-2. Take a ticket and lose the race (US-042 AC1-3, AC5)
```mermaid
flowchart TD
  Q["Agent A and agent B both see SUP-000124 in the unassigned queue"] --> A1["A selects Take"]
  Q --> B1["B selects Take at the same moment"]
  A1 --> DB{"Server accepts exactly one"}
  B1 --> DB
  DB -->|"A first"| AOK["A sees TAKE_OK. History records the take. Status becomes Assigned (T-01)"]
  DB -->|"B second"| BCF["B sees TAKE_CONFLICT. No name is shown. Ticket unchanged"]
  BCF --> BR["B list refreshes and the row is gone"]
  AOK --> NN["No notification for self-assignment (BR-090)"]
```

### F-M3-3. Allowed status buttons by state for the assignee, admin or owner (US-043, US-045, US-046, BR-041)
```mermaid
flowchart LR
  OPEN["Open, unassigned: no status buttons. Take or Assign first"] -->|"T-01 take or assign"| ASG["Assigned"]
  ASG -->|"T-02 Mark in progress"| INP["In progress"]
  ASG -->|"T-03 Wait for customer"| WFC["Waiting for customer"]
  INP -->|"T-03 Wait for customer"| WFC
  WFC -->|"T-04 Mark in progress, or system when the customer replies"| INP
  ASG -->|"T-05 Mark resolved"| RSV["Resolved"]
  INP -->|"T-05 Mark resolved"| RSV
  WFC -->|"T-05 Mark resolved"| RSV
  RSV -->|"T-06 Close ticket after confirmation"| CLS["Closed: no buttons, final"]
  RSV -->|"T-07 Reopen ticket after confirmation"| RO{"Previous assignee still active?"}
  RO -->|"yes"| INP
  RO -->|"no"| OPEN
```
Notes: T-08 (system unassignment when an assignee is deactivated) is never a button. There is no button that sends a ticket back to Open. Customers cannot resolve or close, so these buttons appear only in staff screens.

### F-M3-4. Admin or owner assigns and reassigns (US-041, T-01, T-09)
```mermaid
flowchart TD
  G04["G04 Ticket details"] --> ST{"Ticket status"}
  ST -->|"open"| AS["Assign and Assign to me are shown"]
  ST -->|"assigned, in progress or waiting for customer"| RA["Reassign is shown"]
  ST -->|"resolved or closed"| NO["No assign control. Text explains why"]
  AS --> G07["G07 dialog: choose an active staff member"]
  RA --> G07
  G07 -->|"Confirm"| R{"Server result"}
  R -->|"success"| OK["Toast ASSIGN_OK or REASSIGN_OK. History entry added. New assignee notified unless it is the actor (NOT-01)"]
  R -->|"person not eligible"| E1["ASSIGN_BAD_PERSON and the list reloads"]
  R -->|"status changed meanwhile"| E2["ASSIGN_BAD_STATE and the ticket refreshes"]
  OK --> LOSE["Previous assignee, if an agent, no longer sees the ticket"]
```

### F-M3-5. Reply or note (US-049, US-051, BR-054, BR-062)
```mermaid
flowchart TD
  C["Composer opens on Messages"] --> V{"Who is the viewer and what is the status?"}
  V -->|"agent, ticket not taken"| D["Both tabs disabled: Take this ticket to reply or add a note"]
  V -->|"assignee, admin or owner, status Assigned, In progress or Waiting for customer"| B["Both tabs enabled. Default tab is Public reply"]
  V -->|"status Resolved"| P["Public reply tab disabled with reason. Internal note tab enabled and selected"]
  V -->|"status Closed"| X["No composer. Read-only notice"]
  V -->|"admin or owner, ticket not assigned"| B
  B --> M{"Tab"}
  M -->|"Public reply"| PR["Text goes to the customer and the customer is notified"]
  M -->|"Internal note"| IN["Text is staff only and nobody else is notified"]
  PR --> SEND["Send"]
  IN --> SEND
  SEND --> SR{"Server result"}
  SR -->|"stored"| OKK["Message appended. Composer cleared. Toast"]
  SR -->|"rejected because the status changed"| REJ["REPLY_REJECTED or NOTE_REJECTED. Ticket refreshed. Text kept"]
  SR -->|"over limit or empty"| LIM["Message names the limit. Nothing stored"]
```

### F-M3-6. Create a ticket for an existing customer (US-035, D13, Q-082 decided (a), DEC-104)
```mermaid
flowchart TD
  G05["G05 New ticket: step 1 Customer"] --> EM["Enter the customer's exact email"]
  EM --> FV{"Valid email format?"}
  FV -->|"no"| EE["EMAIL_BAD"]
  EE --> EM
  FV -->|"yes"| LK["Find customer"]
  LK --> LR{"Server result"}
  LR -->|"active customer of this organization"| FD["Show the customer's name and email for confirmation"]
  LR -->|"no account, other organization or inactive"| NF["CUSTOMER_NOT_FOUND, same text for every cause. No ticket, no account"]
  LR -->|"throttled"| TH["THROTTLE"]
  NF --> EM
  FD --> ST2["Step 2 Ticket details: category, subject, description"]
  ST2 --> SUB{"Valid? Category chosen, subject 1 to 200, description 1 to 10,000"}
  SUB -->|"no"| ER["Messages name the limit or the missing field"]
  ER --> ST2
  SUB -->|"yes"| CR{"Server creates the ticket"}
  CR -->|"customer no longer eligible"| NF
  CR -->|"created, status Open, unassigned, priority Medium"| DONE["G04 of the new ticket with CREATE_OK"]
  DONE --> NT["Other owners, admins and agents get NOT-07. The creator does not"]
```

### F-M3-7. Notifications and polling (US-054, US-056 to US-058, US-070, DEC-044)
```mermaid
flowchart TD
  T["Tab visible"] --> P["Refetch every 30 s and on window focus"]
  P --> B["Bell badge shows the unread count"]
  B --> DD["User opens G09"]
  DD --> L["List of the 5 latest. Each row: text from type and reference"]
  L -->|"Open a row"| N["Row marked read and G04 opens"]
  L -->|"Mark as read on a row"| MR["Row loses its dot. Count falls"]
  N --> AV{"Ticket still available to this user?"}
  AV -->|"yes"| G04["G04 Ticket details"]
  AV -->|"no, for example taken by someone else"| NA["NA_TICKET message in place of the ticket"]
  P --> M{"Poll reports an event for the ticket page the user is on?"}
  M -->|"yes"| BN["Banner on G04: New activity. Show it"]
  M -->|"no"| X["Nothing changes on the page"]
  T -->|"tab hidden"| H["Polling pauses. Refetch when visible again"]
```

### F-M3-8. Reopen a resolved ticket as staff (US-045, T-07, BR-042, BR-093)
```mermaid
flowchart TD
  G04["G04 resolved ticket"] --> RB["Reopen ticket button"]
  RB --> DG["G08 dialog explains both possible results"]
  DG -->|"Reopen ticket"| SR{"Server result"}
  SR -->|"previous assignee active"| IP["Status In progress and same assignee. No notification"]
  SR -->|"previous assignee inactive or none"| OP["Status Open and unassigned. NOT-08 to every active owner, admin and agent"]
  SR -->|"status changed meanwhile"| RJ["STATUS_REJECTED and refresh"]
  IP --> H["History entry: reopened"]
  OP --> H
```

## 4. Staff app shell (G06)

### 4.1 Layout (desktop 1280)
```
+------------------------------------------------------------------------------------------------+
| [mark] SupportAI | (H) Harbor Lane Goods [Agent]                        (bell 3)  (P) Priya Nair v |  top bar 60, white, 1 px bottom border
+----------------------+-------------------------------------------------------------------------+
| [home]  Dashboard    |  Skip link (first focusable): Skip to main content                      |
| [user]  Assigned to  |                                                                         |
|         me           |   Page header (h1 left, actions right)                                  |
| [inbox] Unassigned   |   -----------------------------------------------------------------     |
|         queue        |   Page content on canvas n-50, max width 1280, padding 32               |
| [plus]  New ticket   |                                                                         |
|                      |                                                                         |
| 248 wide, surface,   |                                                                         |
| 1 px right border    |                                                                         |
+----------------------+-------------------------------------------------------------------------+
Active item: teal-50 background, teal-700 text, 3 px teal-600 bar on the left, aria-current="page".
Item: height 40, padding 0 12, radius 8, icon 20 (stroke 1.5) + label (`label` token). Gap between items 4.
No counts, no badges, no section captions in capitals.
```
- **Top bar contents (left to right):** hamburger button (visible under 768 px only, 40 by 40, accessible name "Open menu"), brand lockup (mark 28 and wordmark 18; mark only under 640 px), a 1 px divider, organization chip (monogram 28 px radius 8 teal-100 with teal-800 initial, organization name `h3` truncated with ellipsis and full name in a tooltip, role badge: n-100 background, n-700 text, `caption` 600, radius 6, text "Owner", "Admin" or "Agent"). The organization name is always visible (IA rule, US-004 AC1). Right: bell (G09) and user menu.
- **User menu (UX-14):** avatar circle 32 (teal-100, first letter of the name in teal-800), name (hidden under 640 px), chevron. `aria-haspopup="menu"`, `aria-expanded`. Items: Profile (to A16) and Log out only. No Change-workspace item (DEC-091, Q-073).
- **Sidebar by role (labels exact):**
  | Role | Items in order |
  |---|---|
  | Agent | Dashboard (G01), Assigned to me (G02), Unassigned queue (G03), New ticket (G05) |
  | Admin, owner | Overview (D01), Tickets (D02), Members (D03), Knowledge (D05), Categories (D08), Analytics (N03), Settings (D09). "New ticket" (G05) is a button on the Tickets page header |
  The admin items other than Tickets belong to Modules 4 and 5.
- **Landing after login:** agent goes to G01, admin and owner to D01 (IA section 3).
- **No demo footer inside the staff shell** (design-system 5.12, DEC-091).
- **Under 768 px:** the sidebar becomes a left drawer (width 280, `--shadow-lg`, ink 45 percent scrim) opened by the hamburger, focus trapped, Esc closes and returns focus to the hamburger, each item 44 px high. The page padding is 16.
- **Window title:** `{Page} - Harbor Lane Goods`, for example "Assigned to me - Harbor Lane Goods".

### 4.2 States
| State | Behaviour |
|---|---|
| Loading | The shell renders at once from the session. The organization chip shows a skeleton pill until the organization name arrives. Page content shows its own skeleton. |
| Empty | n/a |
| Error | If the session is invalid or ended, the app goes to A04 with the existing notice. Shell data failure shows only "Harbor Lane Goods" replaced by a plain "Workspace" label and the page-level error of the screen. |
| Success | n/a |

## 5. Queue screens

### 5.1 G01 Agent dashboard (US-038 AC5, AC1)
Route `/agent`. h1 "Dashboard". Sub line (`body-sm`, n-700): "Harbor Lane Goods". No charts, no numbers except list totals (ASM-010).
```
+------------------------------------------------------------------------------------------------+
| Dashboard                                                                                       |
| Harbor Lane Goods                                                                               |
|                                                                                                 |
| +--------------------------------------------+  +-----------------------------------------+     |
| | Assigned to me                  (View all 3)|  | Unassigned queue            (View all 2)|     |
| |--------------------------------------------|  |-----------------------------------------|     |
| | SUP-000118  Refund for a damaged mug       |  | SUP-000124  Discount code rejected at   |     |
| |   [play In progress] [^ High]  14:05       |  |   checkout            [- Medium]  13:48 |     |
| |                                            |  |                                [ Take ] |     |
| | SUP-000121  Cannot update delivery address |  | SUP-000125  Parcel marked delivered but |     |
| |   [user Assigned] [- Medium]   11:40       |  |   not received        [! Urgent]  13:55 |     |
| |                                            |  |                                [ Take ] |     |
| | SUP-000109  Wrong size shipped             |  +-----------------------------------------+     |
| |   [clock Waiting] [v Low]      24 Dec      |                                                  |
| +--------------------------------------------+                                                  |
|  card 1fr each, gap 24, panel header h2 + ghost link right, rows 64 high                        |
+------------------------------------------------------------------------------------------------+
```
- Two white cards (radius 12, `--shadow-sm`, padding 0, header padding 16 24 with `h2` and a ghost link "View all (n)" whose accessible name is "View all assigned tickets, 3"). Under 1024 px they stack, assigned first.
- **Assigned panel:** up to 10 rows, status filter "Active", sorted last updated first. Row: reference (`code`) and subject (`body`, one line, ellipsis, full text on hover and focus) as one link; second line status pill, priority badge and the updated time (`caption`). Rows do not show the customer.
- **Unassigned panel:** up to 10 rows, oldest first. Row: reference and subject as one link, priority badge, created time (`caption`), and a [ Take ] secondary small button on the right. No status pill (all are Open).
- **Last updated cue:** a `caption` line under the h1, right side: "Updated 14:05" and a ghost [ Refresh ] button (16 px refresh icon). Not a live region.
- Resolved tickets that wait to be closed are found with the status filter on G02 (they are not in the default "Active" view). This is deliberate (ASM-034).

| State | Behaviour |
|---|---|
| Loading | Each panel shows its header and 5 skeleton rows (`--n-100`, 1.2 s pulse, static under reduced motion). `aria-busy="true"` on each panel. The two panels load independently. |
| Empty | Assigned panel: empty state (inbox icon, saffron dot) "Nothing is assigned to you." and a ghost link "Take a ticket from the unassigned queue" (to G03). Unassigned panel: "The unassigned queue is empty." and the line "New tickets appear here and you get a notification." |
| Error | Per panel: error alert (design-system 5.5) with LIST_ERROR and [ Try again ]. The other panel keeps working. |
| Success | After a Take: toast TAKE_OK with a link "Open {ref}", the taken row leaves the unassigned panel and appears at the top of the assigned panel after the refetch. Focus moves to the next row's Take button or, if none, to the panel heading. |

### 5.2 G02 Assigned to me and G03 Unassigned queue (US-038, US-040, US-042, US-053)
Routes `/agent/tickets/assigned` and `/agent/tickets/unassigned`. One shared page layout; the page header holds a two-link switcher (a `nav` with `aria-label="Ticket queues"`: "Assigned to me" and "Unassigned queue", the current one `aria-current="page"` and styled as a pill: teal-50 background, teal-700 text, 1 px teal-200) in place of the h1 text; the h1 is the current name.

**G02 Assigned to me, desktop**
```
+------------------------------------------------------------------------------------------------+
| Assigned to me                                          [ Assigned to me ] ( Unassigned queue ) |
| +--------------------------------------------------------------------------------------------+ |
| | Search tickets                                                                             | |
| | [ (lens) Search by reference or subject______________ ] [ Search ]                         | |
| | Status [Active v]  Priority [All v]  Category [All v]  Sort [Last updated, newest v]        | |
| |                                              Updated 14:05 [Refresh]   (Clear filters)     | |
| |--------------------------------------------------------------------------------------------| |
| | Reference   Subject                        Customer       Status           Priority Category Updated      | |
| | SUP-000118  Refund for a damaged mug       Lena Fischer   (play) In progress (^) High Billing  26 Dec, 14:05 | |
| | SUP-000121  Cannot update delivery address Jorge Ruiz     (user) Assigned    (-) Medium Account 26 Dec, 11:40| |
| | SUP-000109  Wrong size shipped             Lena Fischer   (clock) Waiting... (v) Low  Other   24 Dec, 16:22 | |
| |--------------------------------------------------------------------------------------------| |
| | Showing 1 to 3 of 3 tickets            Rows per page [25 v]        < Previous  1  Next >    | |
| +--------------------------------------------------------------------------------------------+ |
+------------------------------------------------------------------------------------------------+
```
**G03 Unassigned queue, desktop** (differences: no Status filter, no Status column, Sort default "Oldest first", an Action column)
```
| Status filter hidden. Priority [All v]  Category [All v]  Sort [Oldest first v]                 |
| Reference   Subject                           Customer       Priority   Category Created        Action   |
| SUP-000124  Discount code rejected at checkout Aisha Khan    (-) Medium Billing  26 Dec, 13:48  [ Take ] |
| SUP-000125  Parcel marked delivered but not .. Sam Okafor    (!) Urgent Other    26 Dec, 13:55  [ Take ] |
```
**Mobile and tablet cards (under 768 px)**
```
+------------------------------------+
| SUP-000124            (-) Medium   |  reference in mono, priority badge right
| Discount code rejected at checkout |  h3, wraps to 2 lines then ellipsis
| Aisha Khan - Billing               |  body-sm n-700
| Created 26 Dec, 13:48              |  caption
| [ Take SUP-000124 ]                |  full width, 44 high
+------------------------------------+
```
In G02 cards the Take button is replaced by the status pill beside the priority badge.

**Controls (exact)**
| Control | Spec |
|---|---|
| Search | `<form role="search">`. Label "Search tickets" (visible). Input 40 high, left lens icon, clear (x) button inside when it has text. Submits on Enter or [ Search ]. Matches reference and subject only, never message text (US-040 AC1; internal-note words match nothing for customers, and staff search is reference and subject too). Placeholder example "SUP-000118 or mug" (not a label). No length limit is set by BR-162 (Tech Lead sets one). |
| Status (G02 only) | Single select. Options: "Active" (default), "All statuses", Assigned, In progress, Waiting for customer, Resolved, Closed. "Open" is not offered because an open ticket is always unassigned (BR-041) and so never appears in Assigned to me. |
| Priority | Single select: "All priorities" (default), Low, Medium, High, Urgent. Options carry the priority badge icon. |
| Category | Single select: "All categories" (default) plus the organization's categories (P-70). |
| Sort | Single select: Last updated, newest (G02 default) / Last updated, oldest / Newest first / Oldest first (G03 default) / Highest priority first / Lowest priority first. Sort keys are created time, updated time and priority (US-040 AC3, BR-052). Ties are broken by reference so paging is stable (US-040 AC4). |
| Clear filters | Text button, shown only when any control differs from its default. Resets search, filters and sort, keeps page size, returns to page 1. |
| Refresh | Ghost button with the "Updated 14:05" caption (D10). Refetches the current page. |
| Pagination | `<nav aria-label="Pagination">`: "Showing 1 to 25 of 62 tickets" (total count always shown, US-040 AC4), [ Previous ], page numbers (current plus 2 each side with ellipsis), [ Next ], "Rows per page" select (25 default, 50, 100 = the maximum, DEC-046). Changing any filter, the search, the sort or the page size returns to page 1. A page number beyond the last page (list shrank) shows the last page. |
| URL state | `?q=mug&status=active&priority=high&category=billing&sort=updated_desc&page=2&size=25`. Defaults are omitted. Back from G04 returns to the same list state and scroll position where the browser allows it. |
| Row link | The reference and subject are one link (accessible name "SUP-000118, Refund for a damaged mug"), whole row hover highlight, row opens G04. Status pill and priority badge always icon plus text. |
| Take (G03) | Secondary small button, accessible name "Take SUP-000124". On press: spinner, `aria-busy`, repeat presses ignored. No confirm dialog (D4). |

**States (G02 and G03)**
| State | Behaviour |
|---|---|
| Loading | First load: filter bar rendered and active, 6 skeleton rows (cards under 768). Refetch after a filter change: previous rows stay at 60 percent opacity with "Updating..." (`caption`) in the count line and `aria-busy="true"`, then swap. |
| Empty, nothing in scope | G02: empty state (inbox, saffron dot) "Nothing is assigned to you." / "Take a ticket from the unassigned queue." / [ Go to the unassigned queue ] (to G03). G03: "The unassigned queue is empty." / "New tickets appear here and you get a notification." No action button. |
| Empty, filtered | "No tickets match your search or filters." and [ Clear filters ]. The count line reads "Showing 0 of 0 tickets". |
| Error | Error alert inside the container with LIST_ERROR and [ Try again ]. Filter bar stays usable. A 429 shows THROTTLE. |
| Success | Take success: toast TAKE_OK with link "Open {ref}" (6 s), the row is removed, count and "Showing" text update, the count change is announced politely ("1 ticket taken. 1 ticket left."). Take conflict: error toast TAKE_CONFLICT (stays until dismissed), the row is removed after the refetch, and it is not stated who took it. Any other Take failure: SERVER toast, the row stays. A refetch triggered by focus or by the poll may remove or add rows: the "Updated" cue changes and the polite announcement is "List updated" only when the visible row set changed. |

### 5.3 Admin variant (D02 All tickets, Module 4 builds it with this pattern)
Same container, filter bar and states as G02 with these differences (US-039, US-040, US-041):
- Scope: every ticket of the organization in every status (US-039 AC1). Default status "Active". h1 "Tickets". Page action [ New ticket ] (primary, to G05).
- Extra filter **Assignee**: All assignees (default), Unassigned, Me, then each active staff member (list from ASM-033; inactive past assignees are not listed).
- Extra column **Assignee** (name, or "Unassigned" in n-600 italic-free text with a user-x icon) and an **Action** column with [ Assign ] on rows whose status is Open (opens G07). No Take button (admins assign, P-39).
- Rows link to `/admin/tickets/:id`.

## 6. Ticket details (G04)

### 6.1 Layout (desktop 1280, ticket SUP-000118 assigned to Priya Nair, viewed by Priya)
```
+------------------------------------------------------------------------------------------------+
| < Back to list                                                    Updated 14:05 [ Refresh ]      |
| SUP-000118  (play) In progress  (^) High                                                        |
| Refund for a damaged mug                                                      (h1 28, ink)       |
| Created 26 Dec 2026, 09:12                                                                        |
+----------------------------------------------------------------+-------------------------------+
| [ Messages 3 ] [ AI conversation ] [ History ]      Go to reply | CUSTOMER                      |
| ---------------------------------------------------------------| (user) Lena Fischer           |
|  banner (only when needed): New activity on this ticket [Show]  |  lena.fischer@example.com     |
|                                                                 |-------------------------------|
|  Original request from Lena Fischer         26 Dec, 09:12       | ASSIGNEE                      |
|  +-----------------------------------------------------------+ |  Priya Nair (you)             |
|  | The handle of the mug was cracked when it arrived. I      | |  Only an admin or owner can   |
|  | would like a refund or a replacement.                     | |  reassign this ticket.        |
|  +-----------------------------------------------------------+ |-------------------------------|
|                                                                 | STATUS    (play) In progress  |
|   (eye) Public reply . Visible to customer                      |  Move this ticket to:         |
|   Priya Nair, Staff                         26 Dec, 10:30       |  [ Wait for customer ]        |
|   +-------------------------------------------------------+     |  [ Mark resolved ]            |
|   | Sorry about that, Lena. I can send a replacement or    |     |-------------------------------|
|   | refund the order. Which do you prefer?                 |     | DETAILS                       |
|   +-------------------------------------------------------+     |  Priority [High v]            |
|                                                                 |  Category [Billing v]         |
|  (lock) Internal note . Staff only    (dashed, warm tint)       |  [ Save details ]             |
|   Priya Nair, Staff                         26 Dec, 11:02       |                               |
|   +- - - - - - - - - - - - - - - - - - - - - - - - - - - - +   |                               |
|   : Checked the order: carrier reported rough handling.   :   |                               |
|   : Refund approved by Mei.                               :   |                               |
|   +- - - - - - - - - - - - - - - - - - - - - - - - - - - - +   |                               |
|                                                                 |                               |
|  Composer (see 6.4)                                             |                               |
+----------------------------------------------------------------+-------------------------------+
 main column: fluid, max 800.  side column: 320 fixed, gap 24, cards white radius 12 shadow-sm padding 20.
```
- **Header block:** "Back to list" ghost link (returns to the list with its query string; "Back to list" only, no breadcrumbs, IA rule). Reference in `code`, status pill, priority badge, subject as `h1` (28/34, may wrap, the subject is never edited, BR-048, P-45). "Created {date}" in `caption`. Right: the Last updated cue and [ Refresh ]. Header primary action area (right of the status line, or under it on narrow screens): agent on an unassigned ticket sees [ Take ticket ] (primary). Owner and admin on an unassigned ticket see [ Assign ] (primary) and [ Assign to me ] (secondary). Nothing else for other states.
- **Tabs** (`role="tablist"`, one tab stop, arrow keys move, Home and End jump): "Messages" with the message count (staff count includes notes), "AI conversation" (present only if the ticket has a linked conversation, US-048 AC2, AC4), "History". Selected tab: ink text, 2 px teal-600 underline; others n-600. A "Go to reply box" ghost link at the right of the tab row (Messages tab only) jumps focus to the composer textarea.
- **Under 1024 px:** side cards move above the tabs into one disclosure "Customer, assignee and actions" (`<details>`-style button with `aria-expanded`, collapsed by default, a summary line shows "Assigned to Priya Nair, In progress"). Header keeps the primary Take or Assign button visible. Content width 100 percent, padding 16 under 640.
- **Customer card (US-035, P-35):** heading "Customer", user icon, name (`h3`), email in `body-sm` (shown to all staff in scope, Q-083 (a) decided, DEC-104). Q-085 (a) is decided: staff may reply and add notes on a ticket whose customer is inactive, and the composer area shows INACTIVE_NOTICE as a staff-only info alert on that ticket only (the API must supply the state, Tech Lead).
- **Assignee card:** heading "Assignee". Shows the name and "(you)" for the viewer, or "Unassigned" with a user-x icon. Helper (`body-sm`, n-700) by viewer and state:
  | Viewer and state | Controls and helper |
  |---|---|
  | Agent, own ticket in a work state | No control. Helper "Only an admin or owner can reassign this ticket." |
  | Agent, unassigned ticket | [ Take ticket ] (primary). Helper "Take this ticket to reply, add notes and change its status." |
  | Owner or admin, unassigned | [ Assign ] and [ Assign to me ] |
  | Owner or admin, work state | [ Reassign ] (secondary) |
  | Owner or admin, resolved or closed | No control. Helper "Resolved and closed tickets can't be reassigned." For resolved add "Reopen the ticket first." |
  Agents never see "Unassign", "Release" or another agent's controls (DEC-033, P-40).
- **Status card:** section 6.5.
- **Details card:** heading "Details". For the assignee, owner and admin: Priority select (Low, Medium, High, Urgent, each with its badge icon), Category select (the organization's categories, no empty option because a category is required, US-044 AC5) and [ Save details ] (disabled until a value changes). For an agent who has not taken the ticket: both values as read-only text and helper "Take this ticket to change priority or category." On closed tickets the values are read-only for everyone (BR-043).
- **Message list:** `<ol aria-label="Messages">` oldest first. The newest 25 load first (page size DEC-046), a [ Show earlier messages ] button at the top loads the previous 25 and keeps the reading position, with the caption "Showing 25 of 61 messages". The first item is the customer's description labelled "Original request from {name}". Message anatomy: avatar 28 (customer: n-100 fill, ink initial. staff: teal-100 fill, teal-800 initial), name `label`, role text "Customer" or "Staff" in `caption`, time right. Containers (design-system 5.10):
  | Message | Container | Header label (text plus icon) |
  |---|---|---|
  | Customer message, and the original request | white, 1 px n-200, radius 12, max width 640, left aligned | user icon, "Customer message" (original request: "Original request") |
  | Staff public reply | teal-50 background, 1 px solid teal-200, radius 12, max width 640, left aligned | eye icon, "Public reply · Visible to customer", teal-700 |
  | Internal note | #FBF0DB background, 2 px dashed #8A5300, radius 12, full width of the column | lock icon, "Internal note · Staff only", #8A5300 |
  Bodies are plain text with line breaks kept (`white-space: pre-wrap`), escaped, never rendered as HTML or markdown. Each `<li>` has a visually hidden prefix such as "Internal note by Priya Nair" so screen readers do not depend on the visual treatment.
- **Banner "New activity":** an info alert at the top of the Messages panel, `role="status"`, text "New activity on this ticket." and [ Show ]. Appears when a focus or poll refresh finds newer data while the user is scrolled away or typing. [ Show ] refreshes ticket data and appends new messages. If the user is at the bottom and not typing, new messages are appended without the banner and a polite "1 new message" is announced. A status or assignee change is applied in place immediately and announced politely ("Status changed to Resolved."). The composer text and tab are never touched.

### 6.2 AI conversation tab (US-048)
```
| [ Messages 3 ] [ AI conversation ] [ History ]                                                  |
| The customer talked to the AI assistant before asking for a person. Read-only.                   |
|  Customer                                                  26 Dec, 09:05                         |
|  +----------------------------------------------------+                                         |
|  | How do I return a damaged item?                    |   white, n-200 border                    |
|  +----------------------------------------------------+                                         |
|  (bot) AI assistant                                        26 Dec, 09:05                         |
|  +----------------------------------------------------+                                         |
|  | I could not find that in our published help        |   n-25 background, n-200 border          |
|  | articles. Would you like to talk to a person?      |                                         |
|  +----------------------------------------------------+                                         |
```
- Only the conversation linked to this ticket is shown (Q-057, BR-063). Customer messages and assistant replies in time order, the same "Show earlier messages" paging (US-053 AC4). Plain text only (DEC-055). No input, no staff test chat. Source chips are not shown to staff (not required by US-048; the "Source no longer available" placeholder applies in the customer chat C02 only, DEC-124).
- Tab absent when there is no link: no error, no empty tab (US-048 AC2).
| State | Behaviour |
|---|---|
| Loading | Skeleton of 4 bubbles, `aria-busy`. Loaded when the tab is first opened, not with the ticket. |
| Empty | n/a (tab absent). If a linked conversation has zero messages: "This conversation has no messages." |
| Error | Alert in the tab: "We couldn't load the AI conversation." and [ Try again ]. The rest of the ticket works. A request that is refused for access reasons shows NA_TICKET styling only if the whole ticket is refused. |
| Success | The transcript. |

### 6.3 History tab (US-047)
```
| [ Messages 3 ] [ AI conversation ] [ History ]                                                  |
|  (o) Mei Tanaka assigned this ticket to Priya Nair                       26 Dec, 09:20           |
|  (o) Priya Nair changed the status from Assigned to In progress          26 Dec, 09:41           |
|  (o) Priya Nair changed the status from In progress to Waiting for customer   26 Dec, 10:31     |
|  (o) System changed the status from Waiting for customer to In progress  26 Dec, 12:15           |
|      when the customer replied                                                                   |
```
- Vertical timeline, oldest first, `<ol>`, each entry: 24 px circle icon (user for assignment, play for status, refresh for reopen, inbox for queue), one sentence (actor, event, old value and new value, US-047 AC1), time at the right. Read-only; no edit or delete control exists (US-047 AC3). Status values in the sentence use the same status names as the pills (text only, no coloured pills, to keep the timeline calm).
- Sentence patterns (exact): "{actor} assigned this ticket to {name}", "{actor} took this ticket", "{actor} reassigned this ticket from {old} to {new}", "{actor} changed the status from {old} to {new}", "System changed the status from Waiting for customer to In progress when the customer replied", "{actor} reopened this ticket. Status is now In progress and assigned to {name}", "{actor} reopened this ticket. It returned to the unassigned queue", "This ticket returned to the unassigned queue because its assignee became unavailable (was {name})". Priority and category changes are listed as **staff-only history events** (Q-084 (a) decided, DEC-105): "{actor} changed the priority from {old} to {new}" and "{actor} changed the category from {old} to {new}", with a sliders icon in the 24 px circle. They appear only in this staff History tab and never in any customer view (C06 shows public messages and status changes only).
- First 25 entries load, [ Show more ] loads the next 25 (DEC-046 default).
| State | Behaviour |
|---|---|
| Loading | Skeleton of 4 lines. |
| Empty | "No changes recorded yet." (a new ticket that has not been assigned) |
| Error | Alert "We couldn't load the history." and [ Try again ]. |
| Success | The timeline. New entries appear after a refresh. |

### 6.4 Composer (US-049, US-051, BR-054, BR-062)
Sits under the message list inside the Messages tab, full column width, 24 px above it a 1 px divider. The two tabs are a `role="tablist"` labelled "Message type".

**Mode A, Public reply selected**
```
+------------------------------------------------------------------------------------------------+
| [ (eye) Public reply ]   ( (lock) Internal note )          tab: active = teal-600 fill, white text |
|  container: teal-50 background, 1 px solid teal-200, radius 12, padding 16                       |
|  (eye) Public reply . Visible to customer                                  (teal-700, label)     |
|  Reply to Lena Fischer (required)                                                                |
|  [ ______________________________________________________________________ ]  textarea 4 rows    |
|  The customer will see this reply and will be notified.         2,140 / 10,000  (from 8,000)     |
|  [ Send public reply ]   (primary teal)                                                          |
+------------------------------------------------------------------------------------------------+
```
**Mode B, Internal note selected**
```
+------------------------------------------------------------------------------------------------+
| ( (eye) Public reply )   [ (lock) Internal note ]          active = #8A5300 fill, white text      |
|  container: #FBF0DB background, 2 px DASHED #8A5300, radius 12, padding 16                       |
|  (lock) Internal note . Staff only                                         (#8A5300, label)      |
|  Internal note (required)                                                                        |
|  [ - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - ]  textarea, 1 px dashed #8A5300 |
|  Only staff can see this note. The customer is not notified.     0 / 10,000                      |
|  [ (lock) Add internal note ]   (bg #8A5300, white text, hover #6E4200 darker than base)         |
+------------------------------------------------------------------------------------------------+
```
- Distinction rules (all together, never colour alone): container border style (solid versus dashed), background (teal-50 versus warm tint), icon (eye versus lock), header text, field label ("Reply to {name}" versus "Internal note"), helper sentence, and the button text. Textarea itself is white in both modes for readability, so only its border style changes. Contrast: teal-700 on teal-50 7.11, #8A5300 on #FBF0DB 5.61, white on #8A5300 6.33 (calculated, RSK-040). The hover colour #6E4200 is darker than the base and not separately calculated, like the destructive hover in design-system 2.3.
- Each mode keeps its **own draft**. Switching tabs never moves or sends text. Drafts live in page memory only (they are lost if the session ends, RSK-041, Q-077 decision). The tab label shows a small dot with the visually hidden text "unsent text" when that mode has a draft.
- Default tab: Public reply when public replies are accepted, otherwise Internal note.
- Textarea: min 4 rows, auto-grows to 12 rows then scrolls, 16 px text, spellcheck on. Trimmed length counted in characters. Counter (`caption`, tabular numerals) shown from 8,000 and red over 10,000 with the text MSG_LONG. Whitespace-only counts as empty.
- Send button: sends on press only (Ctrl or Cmd + Enter is a shortcut announced in the helper text for keyboard users: "Press Ctrl+Enter to send." shown at 14 px n-700 on screens 1024 px and wider). While sending: spinner, `aria-busy`, the textarea becomes read-only (not disabled, so the text is kept and readable), repeated presses ignored.
- No confirmation dialog before sending a public reply (speed matters) and the confirmation of what will happen is the persistent helper sentence plus the button name.

**Composer availability by viewer and ticket state**
| Ticket state and viewer | Public reply tab | Internal note tab | What the user sees |
|---|---|---|---|
| Agent, unassigned ticket (not taken) | disabled | disabled | A neutral container (n-25 background, 1 px solid n-200, no teal and no warm tint, so it cannot be mistaken for either mode) with the text "Take this ticket to reply or add a note." and [ Take ticket ] (US-049 AC6, US-051 AC5). Tabs shown with `aria-disabled="true"`. |
| Owner or admin, unassigned ticket | enabled | enabled | Normal composer. A note under the tabs: "This ticket is not assigned. Status can't change until it is assigned." |
| Assignee, owner or admin; Assigned, In progress, Waiting for customer | enabled | enabled | Normal composer |
| Resolved (any staff with access) | disabled | enabled and selected | Text under the tabs: "Public replies are closed on a resolved ticket. Reopen the ticket to reply, or add an internal note." (Q-053, BR-054, US-049 AC5, US-051 AC6) |
| Closed | none | none | No composer. Info alert: "This ticket is closed. No new messages can be added." (BR-054) |
| Agent who lost access | none | none | NA_TICKET state replaces the page (D14) |

| State | Behaviour |
|---|---|
| Loading | Sending: see above. The composer is available as soon as the ticket header has loaded. |
| Empty | Message list empty cannot happen (the original request is always the first item). Composer with no text: Send gives the empty message error. |
| Error | Empty or whitespace: MSG_EMPTY_PUBLIC or MSG_EMPTY_NOTE under the field, `aria-invalid`, focus stays in the field, nothing stored (US-049 AC2). Over the limit: MSG_LONG, nothing stored (US-049 AC7, US-051 AC7). Rejected because the status changed (for example the customer reopened and another staff resolved it): REPLY_REJECTED or NOTE_REJECTED, error alert above the composer, the ticket refreshes, the text stays. Other failure: SERVER alert, text stays. Session ended: redirect to A04 with the existing notice and the text is lost (RSK-041). |
| Success | The new message is appended at the end of the list, the composer clears and focus returns to the textarea, toast REPLY_OK or NOTE_OK (6 s, polite), message count and the "Updated" cue refresh. An internal note creates nothing for the customer. |
| Leaving with unsent text | Route change, Back to list, a notification click or closing the tab shows the discard dialog (G08, browser dialog for tab close). |

### 6.5 Status card (US-043, US-045, US-046, BR-041 to BR-043, DEC-033)
Heading "Status", current status pill, then (when buttons exist) the line "Move this ticket to:" and a vertical stack of secondary buttons, 40 high, full width of the card, icon left that matches the target status icon.

**Buttons shown, exactly, for the assignee (agent or staff), an admin or an owner** (the owner and admin may act on any ticket of the organization, the agent only on own tickets)
| Current status | Buttons shown (transition) | Text shown when no button applies |
|---|---|---|
| Open (unassigned) | none | Agent: "Take this ticket to change its status." Owner or admin: "Assign this ticket to change its status." (BR-041, US-043 AC7: open tickets cannot go anywhere else) |
| Assigned | [ Mark in progress ] (T-02), [ Wait for customer ] (T-03), [ Mark resolved ] (T-05) | |
| In progress | [ Wait for customer ] (T-03), [ Mark resolved ] (T-05) | |
| Waiting for customer | [ Mark in progress ] (T-04), [ Mark resolved ] (T-05) | Helper line: "If the customer replies, this changes to In progress by itself." |
| Resolved | [ Close ticket ] (T-06, confirm), [ Reopen ticket ] (T-07, confirm) | Helper: "The customer can rate this ticket and reopen it. Closing the ticket ends both." (US-043 AC5, DEC-122; rule kept as approved, Q-095 decided DEC-145) |
| Closed | none | "This ticket is closed. It is final. A new ticket is needed for further help." (BR-043) |

Rules: a button never appears for a transition the backend would reject for this viewer (US-043 AC2). Buttons that do not exist for the role are not rendered at all, there are no disabled status buttons. The agent who is not the assignee never reaches this card for an assigned ticket (no access, BR-047); on an unassigned ticket the text above replaces the buttons. A customer never sees this card (Module 2).

| State | Behaviour |
|---|---|
| Loading | Pill and button area skeleton. During a change: the pressed button shows a spinner and the other buttons ignore presses (`aria-busy` on the card). |
| Empty | The "text shown when no button applies" lines |
| Error | STATUS_REJECTED (error alert in the card, role="alert") with the ticket refreshed (the buttons then match the new state). Other failure: SERVER. Closed ticket: no change request possible (US-043 AC4). |
| Success | Pill updates at once, toast STATUS_OK (6 s) naming the status, history gains an entry, focus moves to the card heading (tabindex -1) so the new buttons are announced from the top. Resolve: no confirmation. No notification goes to the customer for any status change (US-043 AC6), so the toast never claims one. |

### 6.6 Dialogs (G08)
All dialogs: radius 16, `--shadow-lg`, ink 45 percent scrim, focus to the title, Tab trapped, Esc and [ Cancel ] close and return focus to the trigger, the confirm button is on the left of Cancel.
| Dialog | Title and copy | Buttons |
|---|---|---|
| Close ticket (T-06) | Title "Close SUP-000118?" Body "Closed tickets are final. You and the customer can't reopen it, and a new ticket is needed for any further help. If the customer has not rated it yet, they can no longer rate it." (DEC-122) | [ Close ticket ] (destructive style), [ Cancel ] |
| Reopen ticket (T-07, staff) | Title "Reopen SUP-000102?" Body "The ticket goes back to In progress with Priya Nair if she is still available. Otherwise it returns to the unassigned queue and every owner, admin and agent is notified." (the name is the previous assignee, shown to staff who can see the ticket. For a ticket that has no recorded assignee the sentence reads "The ticket returns to the unassigned queue and every owner, admin and agent is notified.") | [ Reopen ticket ] (primary), [ Cancel ] |
| Discard unsent text | Title "Discard your unsent message?" Body "Your text will be lost." | [ Keep editing ] (primary, default focus), [ Discard ] (secondary) |
Error and success: a rejected confirm shows STATUS_REJECTED in the dialog's alert and a refresh, then the dialog closes. Success closes the dialog and shows CLOSE_OK, REOPEN_OK_ASSIGNED or REOPEN_OK_QUEUE as a toast.

### 6.7 Assign and reassign dialog (G07, US-041, T-01, T-09)
```
+----------------------------------------------------------+
| Assign SUP-000124                                   (x)  |   Reassign: "Reassign SUP-000118"
|                                                          |
| Assign to (required)                                     |   Reassign adds: "Currently assigned to Priya Nair."
| [ Priya Nair . Agent                               v ]   |
|    Mei Tanaka . Admin (you)                              |
|    Owen Brooks . Owner                                   |
|    Priya Nair . Agent                                    |
|    Tomas Weber . Agent                                   |
| Priya Nair will be notified.                (hidden if assignee = you)|
| The status stays In progress.               (reassign only)          |
|                                                          |
| [ Assign ticket ]   [ Cancel ]                            |
+----------------------------------------------------------+
```
- Dialog width 440. The select lists **active** owners, admins and agents only (ASM-033, US-041 AC3), sorted by name, each "Name . Role", the viewer marked "(you)", the current assignee in a reassign is shown disabled with "(current)". No customers. Type-ahead on the select.
- Confirm button text: "Assign ticket" or "Reassign ticket". Available only for Open (assign) and for Assigned, In progress and Waiting for customer (reassign) (US-041 AC5).
- "Assign to me" exists **on G04 only** (D02 rows keep only [ Assign ], section 5.3; on D02 the admin picks "(you)" in this dialog, resolved with Module 4). It performs the same call with the viewer as assignee without opening the dialog, and shows ASSIGN_OK. No notification is created for it (self-assignment, BR-090).
| State | Behaviour |
|---|---|
| Loading | Staff list skeleton (1 line), confirm disabled until loaded. |
| Empty | Cannot be empty (the viewer is always listed). |
| Error | List failure: alert "We couldn't load staff." and [ Try again ]. Rejected person: ASSIGN_BAD_PERSON, the list reloads. Ticket no longer assignable: ASSIGN_BAD_STATE, dialog closes, ticket refreshes. Other failure: SERVER. |
| Success | Dialog closes, toast ASSIGN_OK or REASSIGN_OK, the Assignee card, status pill (Open becomes Assigned) and history update. If the previous assignee was an agent, that agent no longer sees the ticket (their next refresh shows the D14 state). |

### 6.8 States of the whole page (G04)
| State | Behaviour |
|---|---|
| Loading | Header skeleton (reference, two lines), side card skeletons, message list skeleton of 3 items. Page `aria-busy`. Tabs are rendered once the header data is known. |
| Empty | See each tab. A ticket always has an original request. |
| Error | Load failure: error alert "We couldn't load this ticket." with [ Try again ] and a "Back to list" link. A ticket that does not exist, belongs to another organization or is assigned to another agent: the generic A17 "Page not found" on a fresh load (US-038 AC3-4, US-065). |
| Success | Toasts as listed per control. |
| Access lost in place (D14) | When a refresh or an action finds that an open ticket became inaccessible (for example an admin reassigned it to another agent), the page body is replaced by an info alert NA_TICKET with a link "Back to list". Unsent text is dropped with the page; a short dialog is not shown because the content is no longer available. This also applies when a notification link opens an inaccessible ticket (flow F-M3-7). |

## 7. New ticket for an existing customer (G05, US-035)

Route `/agent/tickets/new` or `/admin/tickets/new`. Single column, 640 wide, on canvas n-50. h1 "New ticket". Lead (`body`, n-700): "Create a ticket for a customer who already has an account with this workspace." Decided (Q-082 (a), DEC-104): the customer is identified by the exact email and the button [ Find customer ], the found customer's name is shown for confirmation before the ticket details appear, every failure shows one generic message (CUSTOMER_NOT_FOUND, no hint of the cause), and lookups are rate-limited and audited (Tech Lead specifies, RSK-043).
```
+---------------------------------------------------------------+
| New ticket                                                    |
| Create a ticket for a customer who already has an account    |
| with this workspace.                                          |
|                                                               |
| +-----------------------------------------------------------+ |
| | 1  Customer                                      (h2)     | |
| | Customer email (required)                                 | |
| | [ (mail) aisha.khan@example.com ____________ ] [ Find customer ] |
| | Enter the exact email the customer used to create their   | |
| | account.                                                  | |
| |                                                           | |
| | Found:  (user) Aisha Khan   aisha.khan@example.com        | |
| |         [ Change customer ]                               | |
| +-----------------------------------------------------------+ |
| +-----------------------------------------------------------+ |
| | 2  Ticket details                                (h2)     | |
| | Category (required)                                       | |
| | [ Choose a category                                  v ]  | |
| | Subject (required)                       12 / 200 (at 160)| |
| | [ ________________________________________________ ]     | |
| | Description (required)              0 / 10,000 (at 8,000) | |
| | [ ________________________________________________ ]     | |
| | [ ________________________________________________ ]     | |
| | Priority starts as Medium. The ticket starts unassigned.  | |
| | [ Create ticket ]   Cancel                                | |
| +-----------------------------------------------------------+ |
+---------------------------------------------------------------+
```
- **Card 2 appears only after a successful lookup.** Focus moves to the Category field and a polite status announces "Customer found. Enter the ticket details." Pressing [ Change customer ] hides card 2 (entered text is kept in memory and restored if the same customer is found again, discarded for a different customer) and returns focus to the email field.
- Fields: Customer email (required), Category (required, no default, the organization's categories), Subject (required, 1 to 200), Description (required, 1 to 10,000). No priority field (DEC-088, US-035 AC1: priority is Medium), no assignee field (the ticket is created unassigned and Open), no attachments, no "send on behalf" options.
- Found card text: name `h3`, email `body-sm`, success icon. This is the only place the name appears before creation (D13).
- **Cancel** is a text link back to the previous list; with entered text it opens the discard dialog (G08).
| State | Behaviour |
|---|---|
| Loading | Lookup: [ Find customer ] shows a spinner and `aria-busy`, the email field read-only. Create: button spinner, form fields read-only, repeated presses ignored. Category list loads with the page: if still loading, the select shows "Loading categories..." and Create waits. |
| Empty | Initial state: only card 1. If the organization has no categories (cannot happen after setup, BR-056 keeps at least one): the Category select shows "No categories available" and an alert "Ask an admin to add a category." |
| Error | Email format: EMAIL_BAD on the field. Lookup failure for any cause: alert CUSTOMER_NOT_FOUND (the same text for no account, another organization, inactive, US-035 AC2-3), no card 2, no hint of the cause. Throttled: THROTTLE. Missing category: CATEGORY_REQUIRED (US-035 AC5). Subject: SUBJECT_EMPTY or SUBJECT_LONG. Description: DESC_EMPTY_STAFF or DESC_LONG. Several errors: the error summary at the top of the card with links to fields (shared form pattern, DEC-084), focus on it. Customer no longer eligible at create time: CUSTOMER_NOT_FOUND alert and card 2 hides. Other failure: SERVER, entered text kept. |
| Success | The app opens G04 of the new ticket and shows toast CREATE_OK ("Ticket SUP-000126 created for Aisha Khan. It is in the unassigned queue."). The ticket is Open, unassigned, Medium (US-035 AC1). It appears in the unassigned queue. Every other active owner, admin and agent gets a NOT-07 notification and the creator does not (US-035 AC4, US-057 AC4). The reference is shown in `code`. |

Field limits: see section 9. Security notes: no account is ever created or changed here (US-035 AC2), the lookup is limited to the caller's organization, and the failure text is identical for every cause (RSK-043).

## 8. Staff notifications (G09, US-054, US-056, US-057, US-058, US-070)

### 8.1 Bell and dropdown
```
 top bar right:   (bell 3)      -> button, 40 by 40 ghost, badge #B3261E white 12 px bold, "9+" cap, 2 px white ring
                                   accessible name "Notifications, 3 unread"

+--------------------------------------------------+   dropdown: white, radius 12, shadow-lg, 360 wide
| Notifications                    Updated 14:05  [R]|   h2 + caption + refresh icon button ("Refresh notifications")
|--------------------------------------------------|
| * (reply) The customer replied on SUP-000118.     |   newest first; unread: 6 px teal-600 dot, label weight
|   26 Dec, 14:05                       [ Mark as read ]|
|   (inbox) New unassigned ticket SUP-000125.       |   read: no dot, normal weight
|   26 Dec, 13:55                                   |
| * (inbox) New unassigned ticket SUP-000124.       |
|   26 Dec, 13:48                       [ Mark as read ]|
|   (inbox) SUP-000117 is back in the unassigned    |
|   queue.  26 Dec, 12:30                            |
| * (user) Ticket SUP-000121 was assigned to you.   |
|   26 Dec, 11:40                       [ Mark as read ]|
|--------------------------------------------------|
| View all notifications                            |   link to N01 (Module 5): /agent/notifications
+--------------------------------------------------+
```
- The four texts, composed in the frontend from the notification type and the reference only (DEC-044 payload has no subject or body, ASM-032, BR-060):
  | Type | Rule | Text | Icon |
  |---|---|---|---|
  | ticket_assigned | NOT-01 | "Ticket {ref} was assigned to you." | user |
  | customer_reply | NOT-06 | "The customer replied on {ref}." | message |
  | new_unassigned_ticket | NOT-07 | "New unassigned ticket {ref}." | inbox |
  | ticket_requeued | NOT-08 | "{ref} is back in the unassigned queue." | inbox with a return arrow |
  Self-assignment, customer reply on an unassigned ticket, and a reopen to In progress create no notification (BR-090, BR-091), so none is drawn.
- Each row is a link to the ticket (`/agent/tickets/:id` or `/admin/tickets/:id` by role). Opening it marks it read and opens G04. A [ Mark as read ] ghost small button on unread rows marks read without navigating (US-058 AC2). The dropdown shows the 5 latest only (aligned with the customer dropdown and design-system 5.11; no story sets a number). "View all notifications" opens N01 with paging (US-058 AC1). There is no "Mark all as read" in the dropdown; it exists on N01 only (Q-092 (a), DEC-114, Module 5).
- Only the active organization's notifications are listed (US-058 AC4).
- Dropdown behaviour: opens on Enter, Space or click; focus moves to the first row; arrow keys move between rows; Esc closes and returns focus to the bell; clicking outside closes. Disclosure pattern with `aria-expanded` (not a `menu` role, because rows are links with buttons).

### 8.2 Polling cues (DEC-044, DEC-088)
- While the tab is visible the unread count refetches every 30 s and on window focus. When the tab is hidden polling pauses and refetches on return. No spinner or flicker on a background poll.
- The badge number changes silently. When the number **increases**, a polite live region announces "1 new notification" (never assertive, so reading is not interrupted, accessibility.md section 6). A decrease is not announced.
- The dropdown shows "Updated 14:05" and a refresh icon button. If a poll returns new items while the dropdown is open, the list does not reorder under the cursor: a button "1 new notification, show" appears at the top and inserts them on press.
- Page-level effect (DEC-088): a poll result that contains an event for the ticket that is open in G04 (for example customer_reply for SUP-000118) triggers the New activity banner (6.1). A poll result that mentions a ticket in the list triggers a list refetch. No other page changes by itself.
- Offline or failed poll: the badge keeps the last known count, and the dropdown (if open) shows a `caption` line "Couldn't update. Showing earlier results." with [ Try again ]. No error toast for a background failure.

| State | Behaviour |
|---|---|
| Loading | First open before data: 3 skeleton rows, `aria-busy`. Badge hidden until the first count arrives. |
| Empty | Empty-state variant (bell icon, saffron dot, `h3` "You have no notifications.", muted line "You'll see assignments, customer replies and new tickets here."). Badge hidden when zero. |
| Error | Alert in the dropdown "We couldn't load your notifications." and [ Try again ]. |
| Success | Mark as read: dot disappears, row weight returns to normal, count falls and a polite "2 unread" is announced. Opening a row whose ticket is no longer available shows NA_TICKET in G04 (flow F-M3-7). |

## 9. Field limits and validation for Module 3 (BR-162, DEC-061)
Lengths are in characters after trimming leading and trailing whitespace; "1" means not empty after trimming; nothing is silently truncated; errors name the limit.
| Field | Screen | Rule | Message keys | Counter |
|---|---|---|---|---|
| Ticket subject | G05 | 1 to 200 | SUBJECT_EMPTY, SUBJECT_LONG | from 160 |
| Ticket description | G05 | 1 to 10,000 | DESC_EMPTY_STAFF, DESC_LONG | from 8,000 |
| Public reply | G04 | 1 to 10,000 | MSG_EMPTY_PUBLIC, MSG_LONG | from 8,000 |
| Internal note | G04 | 1 to 10,000 | MSG_EMPTY_NOTE, MSG_LONG | from 8,000 |
| Category | G05, G04 | required, one of the organization's categories, cannot be cleared | CATEGORY_REQUIRED | none |
| Priority | G04 | one of Low, Medium, High, Urgent | none (select) | none |
| Customer email | G05 | valid format only (no length rule set) | EMAIL_BAD | none |
| Ticket search | G02, G03, D02 | no limit set by BR-162 (Tech Lead sets a safe maximum) | none | none |
| Subject and description after creation | G04 | not editable (BR-048) | no control | none |

## 10. Accessibility notes for Module 3 (adds to accessibility.md, WCAG 2.1 AA target, DEC-091)
| Area | Requirement |
|---|---|
| Landmarks | `header` (top bar), `nav aria-label="Main"` (sidebar), `main`, skip link first, `nav aria-label="Ticket queues"` and `nav aria-label="Pagination"`. One `h1` per page (the subject on G04). Unique titles. |
| Lists and tables | Real `<table>` with `<th scope>`, caption "Tickets" (visually hidden), under 768 px a list of cards (`<ul>`). Row link name "SUP-000118, Refund for a damaged mug". Take button name "Take SUP-000124". |
| Filter bar | `<form role="search">`, every control has a visible label, filter changes apply on selection and the result count is announced politely ("12 tickets"). |
| Tabs | Ticket tabs and composer tabs use `role="tablist"`, `tab`, `tabpanel`, roving tabindex, Left and Right arrows, Home and End. Composer tab names: "Public reply, visible to customer" and "Internal note, staff only". A disabled tab has `aria-disabled="true"` and its reason is plain text nearby and linked by `aria-describedby`. |
| Composer | The label of each textarea states the mode ("Reply to Lena Fischer" or "Internal note"). The mode is never conveyed by colour only (border style, icon and text, 6.4). Mode change is announced by the selected tab and the visible header label. Counter is not live, the limit error is linked with `aria-describedby`. |
| Status and assignment | Button group `role="group"` labelled "Move this ticket to". Results announced in a `role="status"` region. After a status change focus goes to the Status card heading. Errors `role="alert"`. |
| Messages | `<ol aria-label="Messages">`, each item prefixed by hidden text naming type and author ("Internal note by Priya Nair"). New messages are announced politely as "N new messages", not read in full. |
| Dialogs | Focus to title, Tab trapped, Esc closes, focus returns to the trigger. If the trigger no longer exists (a taken row) focus goes to the next row's Take button or the list heading. |
| Bell | Name includes the count ("Notifications, 3 unread"). Count increase announced politely, decrease silent. Dropdown keyboard model as in 8.1. |
| Targets and zoom | Controls 40 px high on desktop, 44 px under 768 px. Content reflows at 320 px and 200 percent zoom: the side cards collapse (D5), tables become cards. |
| Colour and contrast | All pairs from design-system 2.6 and the pairs named in 6.4 (calculated, not tool-verified, RSK-040). Status, priority, note and unread state always carry text and an icon. |
| Time | Absolute time in `datetime` and in the tooltip, which also opens on focus. Session-limit deviation (SC 2.2.1) and draft loss: DEC-091, RSK-041. |

## 11. Deliberately not included (no approved story)
No "mark all as read" in the bell dropdown (it exists on the N01 page only, DEC-114), no bulk actions on tickets, no release or unassign button for anyone (DEC-033), no staff test chat (Q-057), no customer list or customer picker for agents (P-16, Q-082), no attachments, no canned replies, no editing of subject or description (BR-048), no priority or assignee on the creation form (US-035 AC1), no "send and set to waiting" shortcut, no metrics or charts on the agent dashboard (ASM-010), no counts in the navigation, no live push (MSG-05 is P1), no email notifications, no per-agent workload view, no reassign request from an agent, no view of tickets assigned to other agents.

## 12. Story coverage and permission check
| Story | Where it is satisfied | Notes |
|---|---|---|
| US-035 | G05, flow F-M3-6 | AC1 Open, unassigned, Medium. AC2 and AC3 one failure text. AC4 notification text in 8.1 and success state. AC5 CATEGORY_REQUIRED. AC6 limits in section 9. |
| US-036 | Every screen: `code` reference in lists, header, notifications, toasts | Reference unchanged after reopen (history shows the same ref). |
| US-038 | G01, G02, G03, G04 NA state | AC1 scope, AC2 refresh removes a taken row, AC3-4 generic page, AC5 landing. |
| US-039 | D02 variant (5.3) | Module 4 builds it. |
| US-040 | 5.2 controls | AC1 search, AC2 filters (assignee filter in the admin variant, agents use the two queues), AC3 sort, AC4 total count and stable paging, AC6 agents see only in-scope tickets. AC5 is customer side. |
| US-041 | G04 Assignee card, G07, flow F-M3-4 | AC1 history entry and NOT-01, AC2 T-09, AC3 eligibility, AC4 no agent control, AC5 not for resolved or closed. |
| US-042 | G03, G04, flow F-M3-2 | AC2-3 conflict, AC5 queue removal, AC7 no release control. |
| US-043 | 6.5 | Table of allowed buttons per state. AC6 no customer notification. AC9 customer side. |
| US-044 | Details card | Rule for who sees the editors. AC5 category cannot be cleared. |
| US-045 | 6.5, 6.6, flow F-M3-8 | Staff reopen. AC7 notification effect. The customer reopen is C06. |
| US-046 | 6.5, 6.6 | Close with confirmation. No auto close text is shown. |
| US-047 | 6.3 | AC1 fields in each entry, AC3 no edit control. AC2 customer view is Module 2. |
| US-048 | 6.2 | Tab absent when not linked. |
| US-049 | 6.4 | AC2 empty, AC5 resolved and closed, AC6 take first, AC7 limit. AC3 customer notification is a system effect shown only in the helper line. |
| US-051 | 6.4 | AC4 explicit choice and visible marking. AC5 take first. AC6 resolved allows, closed refuses. |
| US-053 | 6.1, 5.2, 6.2, 6.3 | Page size 25 default, 100 maximum. |
| US-054, US-056, US-057, US-070 | G09 | Texts and absence of notifications for the accepted gaps. |
| US-058 | G09, N01 link | Mark as read, own and active organization only. |
| US-004 AC1, US-005, US-006, US-010 | G06 | Landing, user menu, role-filtered navigation. |
| US-065 | A17 on fresh load of an inaccessible ticket | Generic page. |

Permission check against `permission-matrix.md`: P-34 (G05 for all staff), P-35 (agent in scope only, G02 G03 G04), P-36 (5.2), P-37 (History tab for staff in scope), P-38 (G07 owner and admin only), P-39 (Take for agents, Assign to me for admin and owner), P-40 (no release anywhere), P-41 to P-43 (6.5), P-44 (Details card), P-45 (no edit control), P-46 and P-47 (6.4), P-48 and P-49 (thread), P-50 (AI conversation tab), P-53 (no edit or delete control), P-54 (G09), P-58 (G01), P-70 (category selects).

## 13. Impact on later phases and follow-up edits for the Coordinator
Follow-up edits to files outside this module: **applied by the shared-docs owner in the v0.6 pass** (screen-inventory, information-architecture, user-flows, design-system, accessibility); list kept for reference:
- `screen-inventory.md`: add G06 (shell), G07 (assign dialog), G08 (confirmation dialogs), G09 (staff bell, instance of N02); G04 and G05 route names unchanged; note that D02 is the admin variant of the G02 list (5.3); G04 notes "AI conversation panel" becomes a tab.
- `information-architecture.md`: section 5 "side column stacks below the main column" does not apply to G04 under 1024 px (D5); `/agent/notifications` route is the staff N01.
- `user-flows.md`: add F-M3-1 to F-M3-8 or reference this file.
- `design-system.md`: add the composer tab style, the two-card dashboard panel and the staff top bar organization chip as components if the Coordinator wants them centralised (they use existing tokens only).
- `accessibility.md`: reference section 10 of this file.

Phase 5 (Tech Lead, API and standards): endpoints for list with scope, search, filters, sort and paging (US-040), ticket detail with messages (staff view, notes included) and history with paging, take with a conflict result and no assignee name, assign and reassign with eligibility checks, status transitions with a per-role allowed-targets response (so the UI never guesses BR-041), priority and category update, linked conversation read, assignable-staff list for owner and admin only (ASM-033), exact-email customer lookup limited to the caller's organization with throttling and audit and one generic failure (RSK-043, Q-082), notification list and unread count for the four staff types with payload limited to id, number and type (ASM-032), mark read. Decided details to implement: the customer's inactive state is returned only on the staff ticket-detail DTO (Q-085, DEC-107, Architect F-08), the customer's name and email are returned to staff in scope (Q-083, DEC-104), and history includes priority and category change events for staff only (Q-084, DEC-105).
Phase 6 (Frontend): the shell, the shared list component with URL state, the composer with per-mode drafts and navigation guard, the status buttons driven by the API's allowed targets, the dialogs, polling with focus refetch.
Phase 7 (QA and automation): transition matrix by role and state (every button present or absent), take race, unassigned composer lock, resolved note-only composer, closed read-only, note never visible in any customer view (with Module 2), generic lookup failure identical for the three causes, BR-162 limit and limit plus one for subject, description, reply and note, keyboard walk of the queue, ticket and bell, 320 px and 200 percent zoom checks.
Prototype: Module 3 screens are built from this file with the sample data in 2.1; Take, status buttons, composer modes, assign dialog, lookup failure and success, bell polling cues (simulated 30 s) and the conflict and no-longer-available states must be reachable.

## Assumptions (ASM-IDs)
ASM-010 (agent landing without metrics), ASM-030 (staff see customer name and email), ASM-031 (explicit Save for priority and category; its "not in history" part is superseded by DEC-105), ASM-032 (notification text built in the frontend from type and reference), ASM-033 (assignable-staff endpoint for owner and admin), ASM-034 (default "Active" filter).

## Risks (RSK-IDs)
RSK-043 (exact-email lookup lets staff test whether an email is a customer), RSK-044 (stale ticket page actions), RSK-041 (unsent text lost when the session ends), RSK-040 (contrast values calculated, not tool-verified).

## Open questions (Q-IDs)
Q-082 and Q-083 (DEC-104), Q-084 (DEC-105) and Q-085 are all decided. None open.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.5 | 2026-12-26 | Final-review clean-up (PM, BA, Architect): "Mark as read" label everywhere, copy key DESC_EMPTY_STAFF, Close dialog and Status card warning that closing ends rating and reopen (DEC-122, Q-095 decided DEC-145), stale "no mark all", ASM-031 and open-details text corrected, D12 "except DEC-107" note, no staff source chips (DEC-124) | UI/UX Designer |
| 0.4 | 2026-12-26 | Cross-module fixes: G09 sample uses SUP-000117 for the NOT-08 example, dropdown shows 5 latest (aligned with the customer dropdown), "Assign to me" only on G04 (D02 keeps [ Assign ], "(you)" in G07) | UI/UX Designer |
| 0.3 | 2026-12-26 | Q-084 decided (DEC-105): priority and category changes shown as staff-only History events; Q-085 decided: staff-only INACTIVE_NOTICE with new neutral wording. Part 2 marked decided | UI/UX Designer |
| 0.2 | 2026-12-26 | User decisions DEC-104 applied: Q-082 (a) and Q-083 (a) marked decided in Part 2, G05 and G04 customer card text updated; shared-docs follow-ups applied | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial Module 3 design: shell, dashboard, queues, ticket details, composer, status and assignment rules, ticket creation, staff bell, flows, states, field limits, accessibility notes | UI/UX Designer |
