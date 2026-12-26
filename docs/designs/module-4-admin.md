---
title: Module 4 — Admin workspace (flows, screens, wireframes, decisions)
owner: UI/UX Designer
status: Draft
version: 0.3
last_updated: 2026-12-26
reviewed_by:
approved_by:
source_refs: [US-003, US-011, US-012, US-013, US-014, US-015, US-016, US-028, US-029, US-030, US-031, US-032, US-039, US-040, US-041, US-068, US-069, BR-006, BR-013, BR-031, BR-056, BR-080, BR-081, BR-082, BR-084, BR-093, BR-144, BR-148, BR-149, BR-150, BR-156, BR-157, BR-160, BR-161, BR-162, P-11 to P-26, P-69, P-70, NFR-043, NFR-094, DEC-016, DEC-018, DEC-024, DEC-028, DEC-030, DEC-031, DEC-034, DEC-038, DEC-045, DEC-046, DEC-057, DEC-059, DEC-060, DEC-061, DEC-065, DEC-071, DEC-073, DEC-079 to DEC-081, DEC-091, DEC-094, DEC-096, DEC-103, DEC-107, DEC-108]
---

# Module 4 — Admin workspace

## Purpose
Everything an owner or admin needs to set up and run a workspace: the admin overview with its setup checklist, the all-tickets list, members and invitations, categories, the knowledge base (articles, upload, publishing, indexing states) and organization settings. It is written so a prototype builder needs no further questions: sizes, copy, states and rules are stated. Tokens and components come from `design-system.md` v0.6 ("Calm and trustworthy", used exactly). The staff shell, the shared list pattern, the dialog rules, toasts and the assign dialog come from `module-3-agent-workspace.md` (G06, section 5.2, 5.3, 6.6, 6.7) and are **reused, not redefined**; page patterns and shared copy come from `wireframes.md` sections 0 and V. This is the only file written for Module 4. The shared design files are read-only for this module, so the edits they need are listed in section 15 for the Coordinator.

Scope check: every screen and behaviour is backed by a user story (section 1 and section 14). Ideas without a story are not designed. They are in section 13 or asked as questions (Part 2). Not in this module by decision: audit-log viewer (P-60, Q-038), AI settings screen, team screens, platform-operator UI (DEC-016, DEC-091), "Change workspace" menu item (Q-073), article preview (KB-08 is P1, no story, BR-080), analytics (Module 5).

## Content

## Part 1 — Decided by Designer (user may override)
Logged as DEC-108 (Decided by: UI/UX Designer). Anything touching security, privacy, scope, cost or an earlier decision is in Part 2, not here.

| # | Decision | Alternatives considered | Impact |
|---|---|---|---|
| M4-1 | **Shell.** Admin and owner use the Module 3 staff shell G06 unchanged. Sidebar order: Overview, Tickets, Members, Knowledge, Categories, Analytics, Settings. No counts or badges. Owner and admin differ only by the role badge and by the actions inside Members. | Separate owner navigation | G06; US-004 AC1, US-006 |
| M4-2 | **D01 Overview** has exactly two cards: the customer portal address (read-only, with Copy) and the three-step setup checklist of US-003 with a "ready" state. No numbers, charts or shortcuts to tickets (Module 5 owns analytics). The portal address is the same read-only value as the workspace name in D09 and is the address shown at creation (US-002 AC1). | Add counts, recent activity or a "failed articles" alert card | D01; US-003, US-002 AC1 |
| M4-3 | **D02 All tickets** is the Module 3 list (5.2, 5.3) with these admin details: status filter also offers **Open** (admins see unassigned tickets), Assignee filter, an Assignee column, and a row action [ Assign ] on Open rows that opens G07. To fit 968 px of content width at a 1280 px window, the Category column is dropped (Category stays a filter and is shown on G04) and "Updated" moves under the subject as a caption. "Assign to me" is covered by choosing "(you)" in G07. | Keep Category column and scroll horizontally | D02; US-039, US-040, US-041 |
| M4-4 | **D03 Members** is one table for staff, customers and pending invitations, with the role filter of US-013 and the paging of DEC-046. Fixed order: role (Owner, Admin, Agent, Customer), then status (Pending, Active, Inactive), then name. Status chips Active, Inactive, Pending, each with icon and text. A pending row shows the name the admin typed marked "Pending" and a caption for the link state (expires, expired, revoked). | Separate staff and customer pages; separate invitations table | D03; US-013, US-012 AC7 AC12 |
| M4-5 | **Row actions follow the permission matrix exactly** (table in 7.2). Owner: change role and deactivate or reactivate anyone except themselves. Admin: deactivate or reactivate agents and customers only. Nobody gets actions on their own row, which also means the "last active owner" can never be offered an action by the UI (the server still rejects it). Admins see "Managed by an owner" on owner and admin rows. Pending rows have only Re-issue link and Revoke link. Reactivate is never offered on a pending row (US-015 AC4a). | Show everything and rely on server errors | D03, D10 to D12; P-14 to P-20; US-014, US-015, US-016 |
| M4-6 | **Role change (D10)** is a dialog with three radio options (Owner, Admin, Agent) for **active staff only**; customers have no role change (BR-032), pending rows none. Each option states what the role can do. It says the change applies on the member's next request and that other companies are not affected. | Inline select in the row; role change for inactive members | D10; US-014 |
| M4-7 | **Deactivate and reactivate (D11)** are confirmation dialogs that state the consequences: for staff the ticket count that returns to the unassigned queue and that every active owner, admin and agent is notified (NOT-08); for customers that tickets and conversations stay and staff can still work open tickets; for reactivation that the password is not changed. | Deactivate without a dialog | D11; US-015, US-016, US-070 |
| M4-8 | **Invite agent (D04)** is one dialog with two steps. Step 1: name and email, role fixed to Agent (invitations create agents only, BR-156). Step 2: the one-time link shown **once** in a read-only box with Copy, the configured expiry shown as a variable ({expiry}, currently 72 hours, DEC-127), and the sentence that the admin can never activate the account or see or set a password. If the dialog is closed before Copy was used, a guard explains the link cannot be shown again. The outcome looks identical for a new and an existing email (US-012 AC6). Re-issue reuses step 2. | Email the link to the agent (email scope is reset and code only, DEC-031) | D04, D12; US-012; BR-149, BR-157 |
| M4-9 | **Categories (D08)** is one page: an inline "Add a category" form, a table with usage counts, a Rename dialog and a Delete dialog. Delete is always clickable and opens a dialog that either confirms or explains why it is blocked (in use, or the last category), so there are no disabled buttons. List order is alphabetical, case-insensitive, and the same order should be used in every category select. | Inline editing in the table; disabled Delete buttons | D08, D14; US-069 |
| M4-10 | **Article states (D05, D06)** use five pills that are not ticket statuses: Draft, Indexing, Published, Not live: update failed, Archived. A draft whose first publish failed stays a Draft pill with an error line. Actions per state are fixed in table 9.1. Editing, publishing and archiving are unavailable while an article is Indexing. The list and editor refetch only while an Indexing article is on screen: every 5 s for the first 2 minutes, then every 15 s, paused while the tab is hidden and refetched on focus (DEC-142). | One generic "status" select; polling always | D05, D06; US-029, US-031 AC2 AC4 AC7; DEC-045, DEC-071 |
| M4-11 | **Editor (D06)** is a plain-text editor (title, optional category, content) with a "Publishing" side card holding state, retry, unpublish, archive and delete. A published article shows a warning that saving takes it out of use until it is indexed again. A form with unsaved changes turns [ Publish ] into [ Save and publish ]. | Rich-text or markdown editor | D06; US-028, US-029, US-031 |
| M4-12 | **Upload (D07)** is a dialog with a file chooser (no drag and drop), client pre-checks for type and size (the server is the authority), a processing state that cannot be dismissed, and on success a draft titled from the file name that opens in D06. | Drag and drop; background upload with a toast | D07; US-030 |
| M4-13 | **Confirmations (D13)** for Unpublish, Archive and Delete. Delete says it is permanent and points to Archive. Publish needs no dialog. | Confirm every action | D13; US-029, US-032 AC4 |
| M4-14 | **Settings (D09)** is one card with organization name, support information and the read-only workspace name with its portal address. Unsaved changes are guarded with the discard dialog. | Separate cards per field | D09; US-011 |
| M4-15 | **New shared components** introduced here and to be moved into the design system: row actions menu, link box, article state pills, member status chips, checklist row, role-option radio card, file chooser (section 2.4). They use existing tokens only. | None | design-system.md follow-up |

## Part 2 — Needs user decision
Logged in `open-questions.md` (Q-086 to Q-091). Most blocking first. Recommendations are the Designer's. "Decider" follows DEC-036.

| Q | Question | Why it needs a decision | Options | Designer recommendation | Decider |
|---|---|---|---|---|---|
| Q-087 (**decided (a), user, DEC-110**: search plus status filter on Members and Knowledge; drawn in 7.1 and 9.2) | Add **search and a status filter** to Members (D03) and Knowledge (D05)? The stories give the members list a role filter only (US-013 AC1) and the articles list nothing. | Scope addition. Without search, finding one customer among hundreds to deactivate (US-016) means paging, and finding one failed article among many means scanning. | (a) Members: search by name or email plus a status filter. Knowledge: status filter plus title search. (b) Members only. (c) None, as drawn. | (a). Only query parameters, no new data. If approved the builder adds, above each table, a labelled search field and a Status select in the same filter bar pattern as 5.2 of Module 3 (Members status options: All statuses, Active, Inactive, Pending. Knowledge status options: All states, Draft, Indexing, Published, Not live, Archived). The drawn pages work without them. | User (PM advises) |
| Q-086 (**decided (a), user, DEC-110**: "Restore as draft" exists; drawn in 9.1) | May an **archived article be restored**? No story leaves the Archived state (US-029 AC2, BR-080), so archived is drawn read-only with Delete only. | Scope addition (a new action). An admin who archives by mistake can only delete or retype. | (a) Add "Restore as draft". (b) Archived articles can be edited and published directly. (c) None, as drawn. | (a): nothing is lost, a draft is never retrievable, one extra action, no new state. | User (BA advises) |
| Q-091 (**decided, Architect, DEC-112**: indexing ends after 3 attempts or 30 minutes, Delete allowed while indexing, other writes answered 409) | **Indexing that never ends.** What ends an Indexing article when the worker never finishes, may an article be deleted while indexing, and must the API reject edits while indexing? | The UI depends on it. DEC-045 says a failure leaves an error visible to the admin, but not what happens to a stuck job. | (a) After the job's retries the article becomes failed (Not live: update failed, or Draft with an error), Delete is allowed while indexing, edits, publish and archive are rejected while indexing (as drawn). (b) Other. | (a). The UI also shows "This is taking longer than usual" after 2 minutes, with no state change of its own. | Solution Architect (DEC-036) |
| Q-088 (**decided (a), BA, DEC-111**: agent role only) | Does an active **admin or owner count** for setup step 2 "at least one active agent" (BR-013, US-003)? | Decides when the step shows complete. | (a) Only a member whose role is agent (literal reading). (b) Any active staff member. | (a). Drawn as (a). | Business Analyst (DEC-036) |
| Q-089 (**decided (a), PM, DEC-115**: stored only, not displayed) | **Where is "support information" shown?** US-011 stores it, but no story shows it to anyone. | Without an answer the helper text must not promise a purpose. | (a) Stored only, not displayed in the MVP, helper text makes no promise (as drawn). (b) Show on customer home C01. (c) Show on portal landing A06. | (a) until a story exists. | Product Manager (DEC-036) |
| Q-090 (**decided (a), BA, DEC-111**: revoke and re-issue only) | A **pending invitation cannot be removed**, only revoked and re-issued (no story removes it, US-015 AC4a). After Revoke the row stays "Pending" and BR-160 stops the same email being invited again from scratch. | Gap, not a security issue. A "remove" would be scope. | (a) Accept for the MVP, the row stays and can be re-issued. (b) Add "Remove invitation" (needs a story, business rule and audit event). | (a). | Business Analyst, user if scope is added |

Not questions (decided earlier and applied here): DEC-028/Q-058 (admin never activates or sets a password, code to the invited email), DEC-057/059 (verified-email rule, invisible to the admin, US-012 AC6), DEC-060 (same-organization duplicate email rejected, names only the admin's own organization; member list shows the account's own name after acceptance), DEC-034 (category and role rules, requeue notification), DEC-065 (upload limits), DEC-071 (indexing and "Not live" wording basis), DEC-073 (account model: one global login, a membership per company), DEC-107 (staff-only inactive customer notice, Module 3).

## 1. Module 4 screen list (IDs continue the inventory's D-series)

| ID | Screen | Type | Roles | Route (proposed) | User stories |
|---|---|---|---|---|---|
| D01 | Admin overview: portal address and setup checklist | Page | owner, admin | `/admin` | US-003, US-002 AC1 |
| D02 | All tickets (admin variant of the Module 3 list, opens G07 and G04) | Page | owner, admin | `/admin/tickets` | US-039, US-040, US-041 |
| D03 | Members: list, role filter, row actions, pending invitations | Page | owner, admin | `/admin/members` | US-013, US-014, US-015, US-016, US-012 AC7 AC12, US-068 AC16 |
| D04 | Invite agent and one-time link (also shows the new link after re-issue) | Overlay | owner, admin | opened from D03 | US-012, US-007 (what the agent will do), US-068 |
| D10 | Change role dialog | Overlay | owner | opened from D03 | US-014 |
| D11 | Deactivate and reactivate dialogs (staff and customer) | Overlay | owner, admin | opened from D03 | US-015, US-016, US-070 |
| D12 | Re-issue link and revoke link dialogs | Overlay | owner, admin | opened from D03 | US-012 AC7 AC8 AC12 |
| D05 | Knowledge: article list | Page | owner, admin | `/admin/knowledge` | US-028, US-029, US-030, US-031, US-032 |
| D06 | Article editor (new and existing), with the Publishing side card | Page | owner, admin | `/admin/knowledge/new`, `/admin/knowledge/:id` | US-028, US-029, US-031 AC2 AC4 AC7 |
| D07 | Upload document | Overlay | owner, admin | opened from D05 | US-030 |
| D13 | Article confirmations: Unpublish, Archive, Delete | Overlay | owner, admin | opened from D05, D06 | US-029, US-032 |
| D08 | Categories: add form and list | Page | owner, admin | `/admin/categories` | US-069 |
| D14 | Category dialogs: Rename, Delete (confirm or blocked) | Overlay | owner, admin | opened from D08 | US-069 |
| D09 | Organization settings | Page | owner, admin | `/admin/settings` | US-011 |

Reused, not redrawn: G06 (shell), G07 (assign dialog), G08 (discard dialog, extended with a second wording in 2.3), G09 (staff bell), G04 (ticket details, opened from D02, route `/admin/tickets/:id`), G05 (new ticket, button on the D02 header), A16 (profile). Pages: 7 (D01, D02, D03, D05, D06, D08, D09). Overlays: 7 (D04, D07, D10 to D14). Stories with no Module 4 screen by design: US-064 (audit events are written, no viewer, P-60), US-066 (no platform-operator UI).

## 2. Conventions used in this module

### 2.1 Fictional sample data (use in the prototype)
Organization "Harbor Lane Goods" (monogram H), workspace name `harbor-lane-goods`, portal address `http://localhost:5173/w/harbor-lane-goods`. The prototype has a **review-only** "View as" switch (Owner Owen Brooks, Admin Mei Tanaka) so both action sets can be seen. It is not a product feature and is not drawn in the wireframes.

| Name | Email | Role | Status | Notes |
|---|---|---|---|---|
| Owen Brooks | owen.brooks@example.com | Owner | Active | logged-in owner |
| Mei Tanaka | mei.tanaka@example.com | Admin | Active | logged-in admin |
| Priya Nair | priya.nair@example.com | Agent | Active | 3 tickets in work states |
| Tomas Weber | tomas.weber@example.com | Agent | Active | 1 ticket in progress (SUP-000123) |
| Rhea Patel | rhea.patel@example.com | Agent | Inactive | previously active |
| Daniel Costa | daniel.costa@example.com | Agent (typed by the admin) | Pending | link expires 29 Dec 2026, 14:05 |
| Ines Moreau | ines.moreau@example.com | Agent | Pending | link expired |
| Kofi Mensah | kofi.mensah@example.com | Agent | Pending | link revoked |
| Lena Fischer, Jorge Ruiz, Aisha Khan | lena.fischer@example.com, jorge.ruiz@example.com, aisha.khan@example.com | Customer | Active | |
| Sam Okafor | sam.okafor@example.com | Customer | Inactive | |

Categories (tickets, articles using them): Account (9, 1), Billing (14, 2), Other (11, 1), Shipping (0, 0, added by the owner), Technical (6, 1).

Articles: "Returns and refunds" (Billing, Published, updated 26 Dec 2026, 09:30), "Delivery times" (Other, Published, 24 Dec 2026, 16:10), "Resetting your password" (Account, Draft, 26 Dec 2026, 08:15), "Gift card terms" (Billing, Indexing, 26 Dec 2026, 14:02), "Warranty policy" (Technical, Not live: update failed, 26 Dec 2026, 13:40), "Holiday opening hours 2025" (no category, Archived, 02 Jan 2026, 10:00), "Care instructions" (Draft whose last publish failed, no category, 25 Dec 2026, 17:20).

### 2.2 Shared components reused (no change)
Page frame, list container, filter bar, pagination, URL-state rule, skeleton rows, toasts, alerts, empty states, buttons, inputs and counters (from 80 percent of a BR-162 limit, red over the limit, error text names the limit), dialog rules (radius 16, `--shadow-lg`, ink 45 percent scrim, focus to the title, Tab trapped, Esc and Cancel close and return focus to the trigger, confirm button left of Cancel), status and priority pills, `code` token for references, dates (`26 Dec 2026, 14:05` local with UTC in `datetime`): all as in `module-3-agent-workspace.md` 2.2 and 6.6 and `design-system.md` section 5. A control a role may never use is hidden (IA rule). A control that is blocked by a state is replaced by an explanation. Delete in D14 is the one case where the click opens an explanation (M4-9).

### 2.3 Copy keys (exact strings) used in this module
Shared keys (SERVER, THROTTLE, EMAIL_BAD, NAME_LONG, LIST_ERROR pattern) are in `wireframes.md` section 0 and `module-3` 2.3.

| Key | Text |
|---|---|
| OV_READY | Your workspace is ready. All three setup steps are complete. |
| OV_NOT_READY | Finish these steps to get your workspace ready. They are only a guide. Customers can use your portal at any time. |
| OV_STEP1 | Save your support information |
| OV_STEP1_DESC | Describe your support in a few words. |
| OV_STEP2 | Add an active agent |
| OV_STEP2_DESC | Invite an agent so tickets can be handled. |
| OV_STEP3 | Publish your first article |
| OV_STEP3_DESC | Give the assistant approved content to answer from. |
| OV_ERROR | We couldn't load your setup steps. Please try again. |
| MEM_LEAD_OWNER | Manage who can access {org}. You can't change your own role or status. Ask another owner. |
| MEM_LEAD_ADMIN | Manage agents and customers. Roles, admins and owners are managed by owners. |
| MEM_ERROR | We couldn't load the members. Please try again. |
| MEM_EMPTY_FILTER | No members match this role. |
| MEM_MANAGED | Managed by an owner |
| MEM_STALE | This member changed since you opened this page. We refreshed the list. |
| MEM_FORBIDDEN | You don't have permission to make this change. |
| INVITE_NAME_EMPTY | Enter the agent's name (1 to 100 characters). |
| INVITE_DUP_MEMBER | This email already has a membership in {org}. Check the member list. |
| INVITE_DUP_PENDING | This email already has a pending invitation in {org}. Issue a new link from the member list instead. |
| INVITE_LINK_NOTE | This link is shown only once. Send it only to {name}. It expires in {expiry}. (`{expiry}` is built from the configured invitation lifetime, NFR-094, currently 72 hours; the text is never hard-coded, DEC-127) |
| INVITE_NEXT | {name} opens the link and follows the steps on screen. Only they can finish: they confirm that {email} is theirs and use or choose their own password. You can't activate the account, and you can never see or set a password. |
| INVITE_NOT_COPIED | You haven't copied the link yet. It can't be shown again. If you close now, you can issue a new link from the member list. |
| COPY_FAIL | We couldn't copy the link automatically. Select the link and copy it yourself. |
| LINK_COPIED | Link copied. |
| INVITE_NOT_PENDING | This invitation is no longer pending. We refreshed the list. |
| ROLE_LAST_OWNER | This workspace must keep at least one active owner. Make someone else an owner first. |
| ROLE_OK | {name}'s role is now {role}. It applies on their next request. |
| DEACT_STAFF_OK | {name} was deactivated. |
| DEACT_REQUEUE | {n} tickets returned to the unassigned queue. |
| DEACT_CUSTOMER_OK | {name} was deactivated. |
| REACT_OK | {name} was reactivated. |
| REVOKE_OK | The link for {name} was revoked. |
| CATNAME_EMPTY | Enter a category name (1 to 50 characters). |
| CAT_LONG | Category name must be 50 characters or fewer. |
| CAT_DUP | A category with this name already exists. |
| CAT_ADDED | Category "{name}" added. |
| CAT_RENAMED | Category renamed to "{name}". |
| CAT_DELETED | Category "{name}" deleted. |
| CAT_IN_USE | This category is in use by tickets or articles, so it can't be deleted. Rename it instead. |
| CAT_LAST | At least one category must remain. Add another category first. |
| CAT_STALE | This category changed since you opened this page. We refreshed the list. |
| CAT_ERROR | We couldn't load the categories. Please try again. |
| ART_TITLE_EMPTY | Enter a title (1 to 200 characters). |
| ART_TITLE_LONG | Title must be 200 characters or fewer. |
| ART_CONTENT_EMPTY | Enter the article content. |
| ART_CONTENT_LONG | Content must be 10,485,760 characters or fewer. |
| ART_SAVED | Draft saved. |
| ART_SAVED_LIVE | Changes saved. Indexing has started. The assistant won't use this article until indexing finishes. |
| ART_PUBLISH_STARTED | Indexing started for "{title}". It goes live when indexing finishes. |
| ART_NOW_LIVE | "{title}" is now published. |
| ART_PUBLISH_FAILED | We couldn't publish this article. It is still a draft. Try publishing again. |
| ART_INDEX_FAILED | We couldn't index this article, so the assistant isn't using it. Try again, or unpublish it. |
| ART_RETRY_STARTED | Indexing started again. |
| ART_SLOW | This is taking longer than usual. You can leave this page. Check again later. |
| ART_UNPUBLISHED | "{title}" unpublished. The assistant no longer uses it. |
| ART_ARCHIVED | "{title}" archived. The assistant no longer uses it. |
| ART_DELETED | "{title}" deleted. |
| ART_STALE | This article changed since you opened this page. We refreshed it. |
| ART_ERROR | We couldn't load the articles. Please try again. |
| UP_TYPE | Only PDF and TXT files are supported. Check that the file is a real PDF or text file. |
| UP_BIG | This file is larger than 5 MB. Choose a smaller file. |
| UP_SCANNED | We couldn't find any text in this PDF. Scanned or image-only PDFs aren't supported. |
| UP_UNREADABLE | We couldn't read this file. It may be password protected or damaged. Try another file. |
| UP_OK | Draft created from {file}. Review it, then publish. |
| SET_NAME_EMPTY | Enter an organization name (1 to 100 characters). |
| SET_NAME_LONG | Organization name must be 100 characters or fewer. |
| SET_SUPPORT_LONG | Support information must be 2,000 characters or fewer. |
| SET_OK | Settings saved. |
| DISCARD_CHANGES | (G08 wording variant) Title "Discard your changes?" Body "Your unsaved changes will be lost." Buttons [ Keep editing ] (primary, default focus), [ Discard ] |

### 2.4 New shared components (all from existing tokens)
| Component | Spec |
|---|---|
| **Row actions menu** | 40 by 40 ghost icon button (three dots icon, 20 px), accessible name "Actions for {row name}", `aria-haspopup="menu"`, `aria-expanded`. Opens a menu card (white, radius 12, `--shadow-lg`, min width 200, padding 4). Items 40 high, `label` text, `role="menuitem"`. A destructive item is last, after a 1 px `--n-100` divider, text #B3261E. Enter, Space or Down opens and focuses the first item. Up and Down move, Home and End jump, Esc closes and returns focus to the button, Tab closes. Choosing an item that needs confirmation opens its dialog and, on close, focus returns to the menu button (or to the next row's button if the row is gone). Under 768 px the same menu opens under the button, right aligned. If a row has no allowed action the button is not rendered. |
| **Link box** | A read-only `<textarea>` (rows 3, spellcheck off, `autocomplete="off"`, `code` token 14/20 mono, `--surface-sunken`, 1 px `--border`, radius 8, padding 12, text breaks anywhere) with a visible label, followed by a [ Copy link ] secondary button. Focus selects all. After Copy the button reads "Copied" with a check icon for 3 s and a polite status says LINK_COPIED. |
| **Article state pill** | 24 high, radius full, `caption` 600, 14 px outline icon left. Draft: n-100 background, n-700 text, file icon (8.21:1). Indexing: #E6F0F7 background, #1F5F8B text, loader icon turning once per 1.2 s (static under reduced motion) (5.92:1). Published: #E4F3E9 background, #1B6E3C text, check-circle icon (5.47:1). Not live: update failed: #FBF0DB background, #8A5300 text, alert-triangle icon (5.61:1). Archived: white background, 1 px n-400 border, n-600 text (7.30:1), archive icon. Labels exactly: "Draft", "Indexing", "Published", "Not live: update failed", "Archived". They are never reused for tickets and the six ticket pills (5.8) are never used for articles. |
| **Member status chip** | Same size as the article pill. Active: #E4F3E9 / #1B6E3C, user-check icon. Inactive: n-100 / n-700, user-x icon. Pending: #FBF0DB / #8A5300, mail icon. Labels "Active", "Inactive", "Pending". |
| **Role badge (table)** | Rectangular, radius 6, 24 high, n-100 background, n-700 text, `caption` 600, the same look as the role badge in the top bar. Text "Owner", "Admin", "Agent", "Customer". |
| **Checklist row** | Row height 72, padding 16 24, 1 px `--n-100` divider. Left a 28 px circle: done = success fill #1B6E3C with white check, to do = white with 2 px n-300 ring. Title `h3`, description `body-sm` n-700 below, action on the right: to do = secondary small button, done = ghost link "Edit" or "View". The state is also text: a visually hidden "Done" or "To do" prefix, and a visible `caption` 600 "Done" in success colour or "To do" in n-700 left of the action. |
| **Role option card** | Radio with a card look: radius 12, 1 px `--border`, padding 16, role name `h3`, description `body-sm` n-700. Selected: 2 px teal-600 border and teal-50 background. Current role: disabled, text "(current role)", n-25 background. Focus ring as inputs. |
| **File chooser** | A native file input restyled as a secondary button [ Choose file ] with the chosen file name and size in `body-sm` to its right, `accept=".pdf,.txt"` (a hint, not a check). No drag and drop. |

### 2.5 Prototype notes
Must be reachable: owner and admin action sets in D03, link shown once with the not-copied guard, new-email and existing-email invite looking identical, duplicate email rejection, re-issue and revoke, role change with the last-owner rejection (simulate with a "make the server refuse" toggle), deactivate with ticket count, category in-use and last-category blocking, every article state with its action set, a simulated 4 s indexing that ends in Published or in failure, upload success and each upload error, settings save and discard guard.

## 3. Flows (Mermaid, no semicolons in node or edge text)

### F-M4-1. First-time setup from the overview (US-003, US-011, US-012, US-029)
```mermaid
flowchart TD
  L["Owner logs in"] --> D01["D01 Overview with 3 setup steps"]
  D01 -->|"Step 1 to do"| D09["D09 Settings: save support information"]
  D01 -->|"Step 2 to do"| D03["D03 Members: Invite agent"]
  D01 -->|"Step 3 to do"| D05["D05 Knowledge: write or upload, then publish"]
  D09 --> BK["Back on D01 after navigation"]
  D03 --> BK
  D05 --> BK
  BK --> R{"All three steps complete?"}
  R -->|"no"| D01
  R -->|"yes"| OK["Ready banner OV_READY. Checklist stays visible"]
  D01 -.->|"never blocks customers"| P["Customer portal works at any time"]
```
Note: step 3 completes only when an article is Published and indexed, not while it is Indexing (US-029 AC1). Step 2 counts per Q-088 (drawn as role agent only, active).

### F-M4-2. Invite an agent (admin side, US-012, DEC-028, DEC-057, DEC-060)
```mermaid
flowchart TD
  A["D03 Invite agent"] --> S1["D04 step 1: name and email, role fixed to Agent"]
  S1 --> V{"Valid? Name 1 to 100, email valid"}
  V -->|"no"| VE["Field errors name the limit. Nothing created"]
  VE --> S1
  V -->|"yes"| SV{"Server result"}
  SV -->|"email already a member of this organization"| DUP["INVITE_DUP_MEMBER or INVITE_DUP_PENDING. Nothing created"]
  SV -->|"throttled"| TH["THROTTLE"]
  SV -->|"created, same result for a new or an existing account"| S2["D04 step 2: link shown once with Copy"]
  DUP --> S1
  S2 --> CP{"Copied before closing?"}
  CP -->|"yes"| DONE["Close. Row appears as Pending with link expiry"]
  CP -->|"no"| GD["Guard: INVITE_NOT_COPIED"]
  GD -->|"Copy link"| DONE
  GD -->|"Close without copying"| DONE
  DONE --> NX["Admin hands the link to the agent outside the system"]
  NX --> AG["Agent steps are in F4 and F5 of user-flows. The admin never sees the code or password"]
```

### F-M4-3. Re-issue or revoke a pending invitation (US-012 AC7, AC8, AC12, BR-144)
```mermaid
flowchart TD
  R["D03 pending row actions"] --> C{"Choice"}
  C -->|"Re-issue link"| RD["D12 dialog: current link stops working"]
  C -->|"Revoke link"| VD["D12 dialog: link stops, membership stays pending"]
  RD -->|"Confirm"| RS{"Server result"}
  RS -->|"still pending"| NL["D04 step 2 shows the new link once"]
  RS -->|"accepted or no longer pending"| NP["INVITE_NOT_PENDING and the list refreshes"]
  VD -->|"Confirm"| VS{"Server result"}
  VS -->|"still pending"| RV["Toast REVOKE_OK. Row caption: Link revoked"]
  VS -->|"no longer pending"| NP
  RV --> RI["Admin can re-issue later"]
```

### F-M4-4. Change role, deactivate, reactivate (US-014, US-015, US-016, BR-006, BR-031)
```mermaid
flowchart TD
  M["D03 member row"] --> W{"Viewer"}
  W -->|"owner, not own row"| OA["Menu: Change role, Deactivate or Reactivate"]
  W -->|"admin, agent or customer row"| AA["Menu: Deactivate or Reactivate"]
  W -->|"admin, owner or admin row"| NA["No menu. Text: Managed by an owner"]
  W -->|"own row"| NO["No menu"]
  OA --> RC["D10 choose a new role"]
  RC -->|"Change role"| RR{"Server result"}
  RR -->|"ok"| ROK["Toast ROLE_OK. Applies on the next request"]
  RR -->|"would leave no active owner"| RL["ROLE_LAST_OWNER in the dialog"]
  RR -->|"member changed meanwhile"| ST["MEM_STALE and refresh"]
  OA --> DE["D11 deactivate dialog with consequences"]
  AA --> DE
  DE -->|"Deactivate"| DR{"Server result"}
  DR -->|"ok, staff with tickets"| DQ["Tickets return to the unassigned queue. NOT-08 to every active owner, admin and agent"]
  DR -->|"ok, otherwise"| DOK["Toast DEACT_STAFF_OK or DEACT_CUSTOMER_OK"]
  DR -->|"last active owner"| RL
  OA --> RE["D11 reactivate dialog"]
  AA --> RE
  RE -->|"Reactivate"| REOK["Toast REACT_OK. Access restored. Tickets stay unassigned. Password unchanged"]
```
The reactivate item exists only for a member who was active and is now inactive. It is never offered for Pending (US-015 AC4a).

### F-M4-5. Categories (US-069, DEC-034)
```mermaid
flowchart TD
  C["D08 Categories"] --> A["Add: type a name and press Add category"]
  C --> RN["Rename: D14 dialog"]
  C --> DL["Delete: D14 dialog"]
  A --> AV{"Name valid and unique ignoring case?"}
  AV -->|"no"| AE["CATNAME_EMPTY, CAT_LONG or CAT_DUP on the field"]
  AV -->|"yes"| AOK["Toast CAT_ADDED. Offered on ticket and article forms"]
  RN --> RV{"Valid and unique?"}
  RV -->|"yes"| ROK["Toast CAT_RENAMED. Tickets and articles keep it"]
  RV -->|"no"| RE["Error in the dialog"]
  DL --> DS{"Category state"}
  DS -->|"in use"| BU["Blocked dialog: CAT_IN_USE with a Rename button"]
  DS -->|"the only category"| BL["Blocked dialog: CAT_LAST"]
  DS -->|"unused and others exist"| CF["Confirm dialog"]
  CF -->|"Delete category"| DOK["Toast CAT_DELETED"]
  CF -->|"became in use meanwhile"| BU
```

### F-M4-6. Article states (US-029, US-031, DEC-045, DEC-071)
```mermaid
stateDiagram-v2
  [*] --> Draft: Create or upload
  Draft --> Indexing: Publish
  Indexing --> Published: Indexing succeeds
  Indexing --> Draft: First publish fails, error line shown
  Published --> Indexing: Save an edit
  Indexing --> NotLive: Re-index of an edit fails
  NotLive --> Indexing: Retry indexing or save again
  NotLive --> Draft: Unpublish
  Published --> Draft: Unpublish
  Published --> Archived: Archive
  NotLive --> Archived: Archive
  Draft --> [*]: Delete
  Published --> [*]: Delete
  NotLive --> [*]: Delete
  Archived --> [*]: Delete
  Indexing --> [*]: Delete
```
Only Published is used by the assistant. Indexing, Not live and every other state are not (BR-070). A first publish that fails returns to Draft with an error line, a failed edit of a Published article becomes "Not live: update failed" and the previous content is not restored (US-031 AC7). Archived can be restored as a draft or deleted (Q-086 (a), DEC-110): Restore as draft goes to Draft and the article must be published again.

### F-M4-7. Write, publish, edit and retry (US-028, US-029, US-031)
```mermaid
flowchart TD
  N["D05 New article"] --> E["D06 editor: title, optional category, content"]
  E --> SV{"Valid?"}
  SV -->|"no"| ER["Field errors. Nothing saved"]
  ER --> E
  SV -->|"Save draft"| DR["Draft saved. Toast ART_SAVED"]
  SV -->|"Publish or Save and publish"| IX["State Indexing. Toast ART_PUBLISH_STARTED"]
  DR --> E
  IX --> PL["Page refetches every 5 s for 2 minutes then every 15 s while indexing, paused when the tab is hidden"]
  PL --> RS{"Indexing result"}
  RS -->|"success"| PB["Published. Polite announcement ART_NOW_LIVE"]
  RS -->|"first publish failed"| PF["Draft with error line ART_PUBLISH_FAILED"]
  RS -->|"edit of a published article failed"| NL["Not live: update failed with ART_INDEX_FAILED"]
  PF --> E
  NL --> RT["Retry indexing or Unpublish or Edit"]
  RT --> IX
  PB --> ED["Edit later: warning, save, Indexing again, not used until done"]
  ED --> IX
```

### F-M4-8. Upload a document (US-030, DEC-018, DEC-053, DEC-065)
```mermaid
flowchart TD
  U["D05 Upload document"] --> CH["D07 choose a file"]
  CH --> PC{"Client check: PDF or TXT and 5 MB or less?"}
  PC -->|"no"| PE["UP_TYPE or UP_BIG. Nothing sent"]
  PE --> CH
  PC -->|"yes"| PR["Processing: dialog cannot be dismissed"]
  PR --> SR{"Server result"}
  SR -->|"wrong type or signature mismatch"| UT["UP_TYPE"]
  SR -->|"over 5 MB"| UB["UP_BIG"]
  SR -->|"no text found"| US["UP_SCANNED"]
  SR -->|"encrypted, damaged or too slow to read"| UU["UP_UNREADABLE"]
  SR -->|"throttled"| TH["THROTTLE"]
  SR -->|"draft created, original file not kept"| OK["D06 opens the new draft with toast UP_OK"]
  UT --> CH
  UB --> CH
  US --> CH
  UU --> CH
```

### F-M4-9. Unpublish, archive, delete (US-029 AC2, US-032)
```mermaid
flowchart TD
  A["Article row or Publishing card"] --> W{"Action"}
  W -->|"Unpublish"| UD["D13 dialog"]
  W -->|"Archive"| AD["D13 dialog"]
  W -->|"Delete"| DD["D13 dialog: permanent, suggests Archive"]
  UD -->|"Unpublish"| UR["Draft. Next customer question does not use it. Toast ART_UNPUBLISHED"]
  AD -->|"Archive"| AR["Archived and kept. Toast ART_ARCHIVED"]
  DD -->|"Delete article"| DR["Article and indexed content removed for good. Toast ART_DELETED"]
  UD -->|"state changed meanwhile"| ST["ART_STALE and refresh"]
  AD -->|"state changed meanwhile"| ST
  DD -->|"state changed meanwhile"| ST
```

### F-M4-10. Organization settings (US-011)
```mermaid
flowchart TD
  S["D09 Settings"] --> ED["Edit organization name and support information"]
  ED --> VA{"Valid? Name 1 to 100, support 0 to 2000"}
  VA -->|"no"| ER["Errors name the limit. Nothing saved"]
  VA -->|"yes"| SV["Save settings"]
  SV --> OK["Toast SET_OK. Top bar organization name updates"]
  ED -->|"navigate away with changes"| GD["Discard dialog"]
  S -.->|"workspace name"| RO["Read-only. No control to change it"]
```

### F-M4-11. All tickets and assignment (US-039, US-040, US-041)
The flow is F-M3-4 in `module-3-agent-workspace.md` with one entry point added: on D02, an Open row's [ Assign ] opens G07 directly.
```mermaid
flowchart TD
  D02["D02 All tickets"] --> F["Search, filter by status, priority, category, assignee, sort, page"]
  F --> RW{"Row"}
  RW -->|"Open row"| AS["Assign opens G07"]
  RW -->|"any row"| G04["Open G04 at /admin/tickets/:id"]
  AS --> R{"Server result"}
  R -->|"ok"| OK["Toast ASSIGN_OK. Row shows Assigned and the assignee. New assignee notified unless self"]
  R -->|"not eligible or state changed"| E["ASSIGN_BAD_PERSON or ASSIGN_BAD_STATE and the list refreshes"]
```

## 4. Admin shell variant (G06 for owner and admin)
Same layout, top bar, user menu (Profile and Log out only), skip link, drawer and window titles as `module-3` section 4. Only the sidebar differs.
```
+----------------------+------------------------------------------------------------------------------+
| [home]   Overview    |  Page header (h1 left, actions right)                                         |
| [inbox]  Tickets     |  ---------------------------------------------------------------------------  |
| [users]  Members     |  Page content, canvas n-50, max width 1280, padding 32                        |
| [book]   Knowledge   |                                                                              |
| [tag]    Categories  |                                                                              |
| [chart]  Analytics   |  (Module 5)                                                                   |
| [gear]   Settings    |                                                                              |
+----------------------+------------------------------------------------------------------------------+
Top bar role badge: "Owner" or "Admin". Active item per section: Overview, Tickets (D02, G04, G05), Members, Knowledge (D05, D06), Categories, Settings.
Window titles: "Overview - Harbor Lane Goods", "Members - Harbor Lane Goods", "Edit article - Harbor Lane Goods", and so on.
```
Landing after login: D01. Agents never see any of these routes (the generic A17 "Page not found", US-006, US-065). Under 768 px the sidebar is the drawer of Module 3.

## 5. D01 Admin overview (US-003)
Route `/admin`. h1 "Overview", sub line "Harbor Lane Goods". Content column 720 wide, left aligned, two cards 24 px apart.
```
+--------------------------------------------------------------------------------+
| Overview                                                                       |
| Harbor Lane Goods                                                              |
|                                                                                |
| +----------------------------------------------------------------------------+ |
| | Customer portal address                                          (h2)      | |
| | Share this address with your customers.                                    | |
| | [ http://localhost:5173/w/harbor-lane-goods ]            [ Copy address ]  | |
| +----------------------------------------------------------------------------+ |
| +----------------------------------------------------------------------------+ |
| | Setup                                      1 of 3 steps done      (h2)     | |
| | (i) Finish these steps to get your workspace ready. They are only a guide. | |
| |     Customers can use your portal at any time.                             | |
| |----------------------------------------------------------------------------| |
| | (v) Save your support information                  Done        [ Edit ]    | |
| |     Describe your support in a few words.                                  | |
| |----------------------------------------------------------------------------| |
| | ( ) Add an active agent                            To do  [ Invite an agent ] | |
| |     Invite an agent so tickets can be handled.                             | |
| |----------------------------------------------------------------------------| |
| | ( ) Publish your first article                     To do  [ Write an article ]| |
| |     Give the assistant approved content to answer from.                    | |
| +----------------------------------------------------------------------------+ |
+--------------------------------------------------------------------------------+
Ready state: the info alert is replaced by a success alert OV_READY, all rows show Done with ghost links Edit, View members, View articles.
```
- Portal address: a read-only link box of one line (`code` token) and [ Copy address ] (same behaviour as the link box, the status says "Address copied."). The value is the application origin plus `/w/{workspace-name}`. It is not a secret.
- Step actions: step 1 goes to D09, step 2 to D03 (the Invite agent button is on that page), step 3 to D05. When done, the ghost links go to the same pages ("Edit" to D09, "View members" to D03, "View articles" to D05).
- Progress text "1 of 3 steps done" is plain text, not a progress bar. The ready state is the three-step checklist being complete (BR-013, Q-039). The checklist never blocks anything (US-003 AC4), and it says so in OV_NOT_READY.
- Status is read from the server on page load, on window focus and when returning from another page (so AC2 holds without a manual reload).
| State | Behaviour |
|---|---|
| Loading | Portal card with a skeleton line, setup card with 3 skeleton rows, `aria-busy` |
| Empty | n/a (the checklist always has three steps) |
| Error | Setup card shows an error alert OV_ERROR with [ Try again ]. The portal address card works from the session and stays visible |
| Success | The checklist as above. After returning from a completed step, the row changes to Done and a polite status says "Step 2 is done" |

## 6. D02 All tickets (US-039, US-040, US-041)
Route `/admin/tickets`. Built exactly from `module-3` 5.2 (controls, URL state, pagination, states) and 5.3. Only the differences are drawn.
```
| Tickets                                                                      [ New ticket ]     |
| +--------------------------------------------------------------------------------------------+ |
| | [ (lens) Search by reference or subject______________ ] [ Search ]                         | |
| | Status [Active v] Priority [All v] Category [All v] Assignee [All assignees v] Sort [Last updated v] |
| |                                              Updated 14:05 [Refresh]   (Clear filters)     | |
| |--------------------------------------------------------------------------------------------| |
| | Reference   Subject                        Customer      Status          Priority Assignee    Action  | |
| | SUP-000124  Discount code rejected at      Aisha Khan    (o) Open        (-) Medium Unassigned [ Assign ]| |
| |             checkout  26 Dec, 13:48                                                                 | |
| | SUP-000125  Parcel marked delivered but    Sam Okafor    (o) Open        (!) Urgent Unassigned [ Assign ]| |
| |             not received  26 Dec, 13:55                                                             | |
| | SUP-000118  Refund for a damaged mug       Lena Fischer  (play) In prog. (^) High   Priya Nair          | |
| |             26 Dec, 14:05                                                                            | |
| |--------------------------------------------------------------------------------------------| |
| | Showing 1 to 3 of 3 tickets            Rows per page [25 v]        < Previous  1  Next >    | |
| +--------------------------------------------------------------------------------------------+ |
```
- Columns, widths at 968 px: Reference 112 (`code`), Subject flex (min 220, wraps to two lines, "Updated {date}" as `caption` under it, the whole subject cell is the row link), Customer 130, Status 150, Priority 100, Assignee 130, Action 96. Row height 64.
- Status filter options: **Active** (default), All statuses, Open, Assigned, In progress, Waiting for customer, Resolved, Closed.
- Assignee filter: All assignees (default), Unassigned, Me, then each active staff member (ASM-033). Assignee cell: the name, or "Unassigned" with a user-x icon (text n-600). A past, now-inactive assignee of a resolved or closed ticket is shown by name with no marker (the list never says "deactivated", D12 of Module 3).
- Action: [ Assign ] (secondary small, accessible name "Assign SUP-000124") only on Open rows, opens G07, which lists the viewer as "(you)". There is no Take button for admins (P-39). Other rows have an empty cell. Row link opens `/admin/tickets/:id` (G04).
- Mobile and tablet (under 768 px): the Module 3 card, with the Assignee as a line "Assigned to Priya Nair" or "Unassigned", and a full-width [ Assign SUP-000124 ] button (44 high) on Open cards.
| State | Behaviour |
|---|---|
| Loading | As Module 3 5.2 |
| Empty | Nothing in the organization: empty state (inbox icon, saffron dot) "No tickets yet." / "Tickets appear here when customers or staff create them." with [ New ticket ]. Filtered: "No tickets match your search or filters." and [ Clear filters ] |
| Error | LIST_ERROR alert with [ Try again ]. 429 shows THROTTLE |
| Success | After G07: toast ASSIGN_OK or REASSIGN_OK, the row refetches (status Assigned, assignee shown, Action cell empty) and stays if it still matches the filters. Failure copy ASSIGN_BAD_PERSON, ASSIGN_BAD_STATE as in Module 3 |

## 7. Members and invitations (D03, D04, D10, D11, D12)

### 7.1 D03 Members (US-013, US-014, US-015, US-016, US-012 AC7 AC12)
Route `/admin/members`. h1 "Members". Lead (`body`, n-700): MEM_LEAD_OWNER for owners and MEM_LEAD_ADMIN for admins. Page action [ Invite agent ] (primary) for both roles (P-14).
```
| Members                                                                    [ Invite agent ]     |
| Manage who can access Harbor Lane Goods. You can't change your own role or status.              |
| Ask another owner.                                                                               |
| +--------------------------------------------------------------------------------------------+ |
| | Search [name or email______]  Role [All roles v]  Status [All statuses v]  Updated 14:05 [Refresh] | |
| |--------------------------------------------------------------------------------------------| |
| | Name                  Email                       Role      Status             Actions     | |
| | Owen Brooks (you)     owen.brooks@example.com     [Owner]   (v) Active          -          | |
| | Mei Tanaka            mei.tanaka@example.com      [Admin]   (v) Active          [...]      | |
| | Priya Nair            priya.nair@example.com      [Agent]   (v) Active          [...]      | |
| | Tomas Weber           tomas.weber@example.com     [Agent]   (v) Active          [...]      | |
| | Daniel Costa          daniel.costa@example.com    [Agent]   (mail) Pending      [...]      | |
| |   typed by you, not yet accepted                            Link expires 29 Dec 2026, 14:05 | |
| | Ines Moreau           ines.moreau@example.com     [Agent]   (mail) Pending      [...]      | |
| |   typed by you, not yet accepted                            Link expired                     | |
| | Kofi Mensah           kofi.mensah@example.com     [Agent]   (mail) Pending      [...]      | |
| |   typed by you, not yet accepted                            Link revoked                     | |
| | Rhea Patel            rhea.patel@example.com      [Agent]   (x) Inactive        [...]      | |
| | Aisha Khan            aisha.khan@example.com      [Customer](v) Active          [...]      | |
| | Lena Fischer ...                                                                           | |
| | Sam Okafor            sam.okafor@example.com      [Customer](x) Inactive        [...]      | |
| |--------------------------------------------------------------------------------------------| |
| | Showing 1 to 25 of 41 members           Rows per page [25 v]       < Previous  1  2  Next > | |
| +--------------------------------------------------------------------------------------------+ |
Admin view: the same table. Owner and admin rows show "Managed by an owner" (n-600 caption) in the Actions column instead of the menu button. The own row shows no menu. The Actions column header has the visually hidden text "Actions".
```
- **Columns** (968 px): Name 220, Email 240 (ellipsis with full text on hover and focus), Role 100, Status 150, Actions 64 or flex for the text. Name cell: `label` 600, "(you)" after the viewer's own name. For a Pending row a second `caption` line "typed by you, not yet accepted" is replaced by "Name typed by an admin, not yet accepted" if the viewer is not the creator (the page knows only that it was typed by an admin). Use the one wording **"Name typed by an admin, not yet accepted"** for everyone, so no creator lookup is needed. The right part of the second line holds the link caption in `caption` n-700: "Link expires 29 Dec 2026, 14:05", "Link expired" or "Link revoked".
- **Names:** after an existing account accepts, the row shows the account's own name (BR-161, DEC-060), never the typed name. The page does not mention the change.
- **Search and status filter (Q-087 (a), DEC-110):** a labelled search field "Search members" (placeholder "Name or email", `<form role="search">`, applies on Enter or after a 300 ms pause, a clear button, matches name or email case-insensitively within this organization only) and a Status select "All statuses" (default), Active, Inactive, Pending. Filters combine (AND). All are in the URL (`?q=aisha&status=inactive`). The count line reflects the filtered total and a polite status announces "N members" after a change.
- **Role filter:** single select "All roles" (default), Owner, Admin, Agent, Customer. Pending rows appear under Agent. Filter, page size and page are in the URL (`?role=agent&page=2&size=25`). A filter change returns to page 1. Role badge and status chip carry text and icon.
- **Order and paging:** fixed order in M4-4. Total always shown. Page size 25 (default), 50, 100 (DEC-046).
- **Refresh:** "Updated 14:05" and a ghost [ Refresh ]. The list also refetches on window focus. There is no polling.
- **Mobile and tablet (under 768 px):** cards. Name (`h3`) with the role badge on the right, email (`body-sm`), status chip and link caption, and a full-width ghost button "Actions for Daniel Costa" (44 high) that opens the same menu. Owner and admin cards for an admin show "Managed by an owner".
| State | Behaviour |
|---|---|
| Loading | Filter bar rendered, 6 skeleton rows (cards under 768), `aria-busy`. Refetch keeps rows at 60 percent opacity with "Updating..." in the count line |
| Empty | Cannot be empty (the viewer is a member). Filtered: MEM_EMPTY_FILTER with [ Clear filter ]. "Showing 0 of 0 members" |
| Error | Error alert MEM_ERROR with [ Try again ], filter bar still works. 429 shows THROTTLE |
| Success | Each action shows its toast (section 2.3), the row updates in place after a refetch, and focus follows the menu rule (2.4). A polite status says "List updated" only if the visible rows changed. A conflict (member changed meanwhile) shows MEM_STALE as an error toast and refetches |

### 7.2 Row actions by viewer and member (the table the UI and the tests follow)
Menu button name "Actions for {name}". Items in this order. "none" means no menu button is rendered.
| Member row | Owner sees | Admin sees |
|---|---|---|
| Own row | none | none |
| Owner, active (not self) | Change role, Deactivate | text "Managed by an owner" |
| Owner, inactive | Reactivate | text "Managed by an owner" |
| Admin, active | Change role, Deactivate | text "Managed by an owner" |
| Admin, inactive | Reactivate | text "Managed by an owner" |
| Agent, active | Change role, Deactivate | Deactivate |
| Agent, inactive (was active) | Reactivate | Reactivate |
| Pending (agent) | Re-issue link, Revoke link | Re-issue link, Revoke link |
| Customer, active | Deactivate | Deactivate |
| Customer, inactive (was active) | Reactivate | Reactivate |
Never offered: Reactivate on Pending (US-015 AC4a), Change role on Pending, Inactive or Customer rows (BR-032), any credential action (BR-026, BR-148), Activate on a pending row (P-67), Delete member (no story). Server checks every one again. The "last active owner" is not offered an action in the UI because it can only be the viewer (viewers have no actions on their own row). If two owners act on each other at once, the server rejects with ROLE_LAST_OWNER.

### 7.3 D04 Invite agent and one-time link (US-012, DEC-028)
Dialog width 480. Opens from [ Invite agent ]. Two steps in one dialog, step shown as `caption` "Step 1 of 2" and "Step 2 of 2" above the title (text only).

**Step 1**
```
+--------------------------------------------------------------+
| Step 1 of 2                                             (x)  |
| Invite an agent                                       (h2)   |
|                                                              |
| Agent's name (required)                    12 / 100 (at 80)  |
| [ Daniel Costa____________________________________ ]         |
| Agent's email (required)                                     |
| [ (mail) daniel.costa@example.com ________________ ]         |
| Role: Agent. You can't set a password. They choose their own.|
|                                                              |
| [ Create invitation ]   [ Cancel ]                           |
+--------------------------------------------------------------+
```
- Fields: name 1 to 100 (INVITE_NAME_EMPTY, NAME_LONG), email format valid and at most 254 characters (EMAIL_BAD, EMAIL_LONG "Email must be 254 characters or fewer.", the 254 is the Architect's data-model value, DEC-070). Trimmed. No role field (the "Role: Agent" line is text). No password field. No "send email" option.
- The page never says whether the email already has an account. Same dialog, same second step, same time (US-012 AC6).
- Errors above the fields (`role="alert"`): INVITE_DUP_MEMBER (an existing membership of any role and status in this organization), INVITE_DUP_PENDING (a pending invitation exists), THROTTLE, SERVER. The email stays in the field, focus returns to it.

**Step 2, link shown once**
```
+--------------------------------------------------------------+
| Step 2 of 2                                             (x)  |
| Invitation created for Daniel Costa                    (h2)  |
| (v) role="status"  Pending until Daniel Costa finishes.      |
|                                                              |
| Invitation link (shown only once)                            |
| [ http://localhost:5173/invite/Q7vL2xN9aKd3TfR8mZc4WuYe6HbJ1 |
|   sPo5GtV0iXqAyE_____________________________________ ]      |
| [ Copy link ]                                                |
| This link is shown only once. Send it only to Daniel Costa.  |
| It expires in {expiry}.   (variable, e.g. "72 hours")        |
|                                                              |
| What happens next                                            |
| Daniel Costa opens the link and follows the steps on screen. |
| Only they can finish: they confirm that daniel.costa@example.com |
| is theirs and use or choose their own password. You can't    |
| activate the account, and you can never see or set a password.|
|                                                              |
| [ Done ]                                                     |
+--------------------------------------------------------------+
Guard (replaces the lower part when Done, x or Esc is used before Copy):
| (!) You haven't copied the link yet. It can't be shown again. If you close now, you can issue |
|     a new link from the member list.                                                            |
| [ Copy link ]   [ Close without copying ]                                                      |
```
- The link box is the component in 2.4. The link is in the response of the create call only. It is not shown in the member list, the URL, a toast, the page title or any log, and a page reload cannot bring it back (US-012 AC2). The box is cleared from memory when the dialog closes.
- After Done, the dialog closes, focus returns to [ Invite agent ] and the list refetches. The new row shows Pending and "Link expires {date}".
- Re-issue (D12) opens this same step 2 with the title "New invitation link for {name}" and the note "The previous link no longer works."
- States: Loading: [ Create invitation ] spinner, fields read-only, repeated presses ignored. Empty: n/a. Error: above. Success: step 2.

### 7.4 D10 Change role (US-014)
Owners only. Dialog width 480. Opened from the row menu "Change role".
```
+--------------------------------------------------------------+
| Change role for Priya Nair                              (x)  |
| New role (required)                    radiogroup            |
| +----------------------------------------------------------+ |
| | ( ) Owner                                                | |
| | Everything an admin can do, plus changing roles and      | |
| | managing admins and owners.                              | |
| +----------------------------------------------------------+ |
| | ( ) Admin                                                | |
| | Manages tickets, agents and customers, knowledge,        | |
| | categories and settings. Can't change roles or manage    | |
| | admins and owners.                                       | |
| +----------------------------------------------------------+ |
| | (x) Agent (current role)  disabled                       | |
| | Works on tickets assigned to them or in the unassigned   | |
| | queue.                                                   | |
| +----------------------------------------------------------+ |
| (i) Shown only when Owner is chosen: Priya Nair will have     |
|     full control of this workspace, including other owners.  |
| (i) Shown when the new role has fewer rights: They lose      |
|     access to admin features on their next request.          |
| The change applies on their next request. Their other        |
| companies are not affected.                                  |
| [ Change role ]  [ Cancel ]                                  |
+--------------------------------------------------------------+
```
- [ Change role ] is disabled (`aria-disabled`) until a different role is chosen. No role is preselected.
- Errors (alert inside the dialog): ROLE_LAST_OWNER, MEM_STALE (dialog closes, list refreshes), MEM_FORBIDDEN (dialog closes), SERVER.
- Success: toast ROLE_OK ("Priya Nair's role is now Admin. It applies on their next request."), row updates. Recorded as a membership event (AUD-02), no screen shows it.

### 7.5 D11 Deactivate and reactivate (US-015, US-016, US-070)
Dialog width 440. Names come from the row. `{n}` is the number of that person's tickets in assigned, in progress or waiting for customer (ASM-035).
| Dialog | Title and body | Buttons |
|---|---|---|
| Deactivate staff | Title "Deactivate Tomas Weber?" Body: "Tomas Weber will lose access to Harbor Lane Goods on their next request. Their access to other companies is not affected." Then, if n is 1 or more: "{n} ticket(s) assigned to them will return to the unassigned queue. Every active owner, admin and agent will be notified." Then: "You can reactivate them later." | [ Deactivate ] (destructive), [ Cancel ] |
| Deactivate customer | Title "Deactivate Lena Fischer?" Body: "Lena Fischer won't be able to log in to your portal. Their tickets and conversations are kept, and staff can still work on their open tickets. You can reactivate them later." | [ Deactivate ] (destructive), [ Cancel ] |
| Reactivate staff | Title "Reactivate Rhea Patel?" Body: "Rhea Patel will regain access to Harbor Lane Goods as an agent. Tickets that returned to the queue stay unassigned. Their password is not changed." | [ Reactivate ] (primary), [ Cancel ] |
| Reactivate customer | Title "Reactivate Sam Okafor?" Body: "Sam Okafor will be able to log in to your portal again. Their password is not changed." | [ Reactivate ] (primary), [ Cancel ] |
The reactivate role in the sentence is the member's role (agent, admin, owner). Errors in the dialog: ROLE_LAST_OWNER wording for the last owner ("This workspace must keep at least one active owner. Make someone else an owner first."), MEM_STALE, MEM_FORBIDDEN, SERVER. Success toasts: DEACT_STAFF_OK, DEACT_CUSTOMER_OK, REACT_OK. For staff with tickets the toast adds DEACT_REQUEUE ("3 tickets returned to the unassigned queue."). The history of each ticket and the NOT-08 notifications are system effects and not shown here. Loading: confirm button spinner, repeated presses ignored.

### 7.6 D12 Re-issue and revoke (US-012 AC7 AC8 AC12, BR-144)
Pending rows only. Dialog width 440.
| Dialog | Title and body | Buttons |
|---|---|---|
| Re-issue link | Title "Issue a new link for Daniel Costa?" Body: "The current link stops working at once. The new link is shown only once, so copy it right away." | [ Issue new link ] (primary), [ Cancel ] |
| Revoke link | Title "Revoke the link for Daniel Costa?" Body: "The link stops working at once. Daniel Costa's invitation stays pending and you can issue a new link at any time. Nothing else changes." | [ Revoke link ] (destructive), [ Cancel ] |
Re-issue success shows D04 step 2 (7.3). Revoke success toast REVOKE_OK and the row caption becomes "Link revoked". If the invitation was accepted or is no longer pending: INVITE_NOT_PENDING error toast, list refetch, dialog closes (BR-144: re-issue for active or inactive memberships is rejected). No dialog mentions codes or passwords because the admin has no role in them. Note: agents cannot see member status (P-16), except the single staff-only inactive-customer notice on that customer's own ticket (DEC-107, G04); status is never in lists, lookups or customer views.

## 8. Categories (D08, D14, US-069)
Route `/admin/categories`. h1 "Categories". Lead: "Categories are used on tickets and articles. Customers pick one when they ask for help." (US-069 AC2, US-034 AC2 context) Content column 720.
```
| Categories                                                                                      |
| Categories are used on tickets and articles. Customers pick one when they ask for help.        |
| +----------------------------------------------------------------------------------------+ |
| | Add a category                                                              (h2)       | |
| | Category name (required)                                       12 / 50 (at 40)         | |
| | [ Shipping_____________________________________ ]   [ Add category ]                   | |
| +----------------------------------------------------------------------------------------+ |
| +----------------------------------------------------------------------------------------+ |
| | Name                 Used by                          Actions                          | |
| | Account              9 tickets, 1 article             [ Rename ]  [ Delete ]           | |
| | Billing              14 tickets, 2 articles           [ Rename ]  [ Delete ]           | |
| | Other                11 tickets, 1 article            [ Rename ]  [ Delete ]           | |
| | Shipping             Not used                         [ Rename ]  [ Delete ]           | |
| | Technical            6 tickets, 1 article             [ Rename ]  [ Delete ]           | |
| +----------------------------------------------------------------------------------------+ |
```
- Add form: one field and a primary button on one line (stacked under 640 px). Trim, 1 to 50 characters, unique ignoring case (CATNAME_EMPTY, CAT_LONG, CAT_DUP on the field, `aria-invalid`). Counter from 40. Success: toast CAT_ADDED, field cleared, focus stays in the field, the new row is announced politely ("Category Shipping added").
- Table: name `label` 600, "Used by" `body-sm` ("{n} ticket(s), {m} article(s)" or "Not used"), actions [ Rename ] (ghost small) and [ Delete ] (ghost small, text #B3261E). Accessible names "Rename Billing", "Delete Billing". Alphabetical, case-insensitive. Not paginated (no limit is set, Tech Lead may add one). Under 640 px each row is a card with the two buttons below.
- No default or order control, no archive, no color: only what US-069 describes.
| State | Behaviour |
|---|---|
| Loading | Add form shown, table with 4 skeleton rows |
| Empty | Cannot be empty (at least one category always remains, BR-056). If the API returns none: error alert CAT_ERROR |
| Error | Table area error alert CAT_ERROR with [ Try again ]. Add failure: THROTTLE or SERVER above the form |
| Success | Toasts per action, table refetches, focus per dialog rule |

### D14 Dialogs
Width 440.
**Rename**
```
+---------------------------------------------------+
| Rename category                              (x)  |
| Category name (required)           7 / 50 (at 40) |
| [ Billing_____________________________ ]          |
| The new name appears everywhere this category is   |
| used. Tickets and articles keep it.                |
| [ Save name ]  [ Cancel ]                          |
+---------------------------------------------------+
```
[ Save name ] stays disabled until the value changes. A change of letter case only (billing to Billing) is allowed because uniqueness ignores the category itself. Errors on the field: CATNAME_EMPTY, CAT_LONG, CAT_DUP, in the dialog: CAT_STALE, SERVER. Success: toast CAT_RENAMED, table updated.

**Delete, three variants** (the page chooses from the list data, the server decides)
| Variant | Title and body | Buttons |
|---|---|---|
| Confirm (unused, others exist) | Title "Delete category Shipping?" Body "This removes the category from your list. No tickets or articles use it. This can't be undone." | [ Delete category ] (destructive), [ Cancel ] |
| Blocked, in use | Title "Billing can't be deleted" Body "Billing is used by 14 tickets and 2 articles, so it can't be deleted. Rename it instead." | [ Rename category ] (primary, opens the rename dialog), [ Close ] |
| Blocked, last category | Title "Shipping can't be deleted" Body "At least one category must remain. Add another category first." | [ Close ] |
If the server refuses a confirmed delete because the category became in use meanwhile, the dialog switches to the "in use" variant with CAT_IN_USE and the table refetches. Success: toast CAT_DELETED. Loading: spinner on the confirm button.

## 9. Knowledge base (D05, D06, D07, D13)

### 9.1 Article states and actions (the table the UI and the tests follow)
| State (pill) | Used by the assistant | What the admin sees | Actions (menu order, then Delete) |
|---|---|---|---|
| Draft | no | Caption: none. If the last publish failed: error line "We couldn't publish this article. It is still a draft. Try publishing again." under the title in the list and an error alert in D06 | Edit (title link), Publish, Delete |
| Indexing | no | Caption "Not live until indexing finishes." After 2 minutes: ART_SLOW | Open (read-only), Delete |
| Published | yes | none | Edit, Unpublish, Archive, Delete |
| Not live: update failed | no | Caption "The assistant isn't using this article." and ART_INDEX_FAILED | Edit, Retry indexing, Unpublish, Archive, Delete |
| Archived | no | Caption "Hidden from the assistant. Kept." | Open (read-only), **Restore as draft**, Delete |
Publish needs no dialog. Unpublish, Archive and Delete open D13. Retry indexing and **Restore as draft** need no dialog (Q-086 (a), DEC-110): Restore moves the article to Draft (never used by the assistant until published again), shows toast ART_RESTORED "Article restored as a draft. The assistant doesn't use it until you publish it." and the row refetches. While Indexing, the API rejects edit, publish and archive with a 409 (DEC-112, ASM-036), so those items are not shown; Delete stays allowed. If the API still answers 409 (for example a stale page) the toast ART_BUSY "This article is being indexed. Try again when it finishes." is shown. Indexing ends after 3 attempts or 30 minutes (DEC-112): it then shows as Not live: update failed (a previously published article, action [ Retry indexing ]) or Draft with the publish error (first publish, action [ Publish ] only, which starts a new indexing run; "Retry indexing" is used for Not live only, DEC-142).

### 9.2 D05 Article list (US-028, US-029, US-030, US-031, US-032)
Route `/admin/knowledge`. h1 "Knowledge". Lead: "Articles the assistant can use to answer your customers. Only published articles are used." Page actions [ Upload document ] (secondary) and [ New article ] (primary). Same list container, URL state and paging as the Module 3 pattern, with a **search field and a Status select (Q-087 (a), DEC-110)**: "Search articles" (placeholder "Title", matches article titles case-insensitively in this organization, Enter or 300 ms pause, clear button) and Status "All states" (default), Draft, Indexing, Published, Not live, Archived, in the URL (`?q=gift&status=published`). Sorted last updated first. Archived rows offer Restore as draft (9.1).
```
| Knowledge                                              [ Upload document ]  [ New article ]    |
| Articles the assistant can use to answer your customers. Only published articles are used.     |
| +--------------------------------------------------------------------------------------------+ |
| | Search [title______]  Status [All states v]               Updated 14:05 [Refresh]          | |
| |--------------------------------------------------------------------------------------------| |
| | Title                         Category    Status                          Updated   Actions | |
| | Gift card terms               Billing     (loader) Indexing               26 Dec, 14:02 [...]| |
| |   Not live until indexing finishes.                                                         | |
| | Warranty policy               Technical   (!) Not live: update failed     26 Dec, 13:40 [...]| |
| |   The assistant isn't using this article.                                                   | |
| | Returns and refunds           Billing     (v) Published                   26 Dec, 09:30 [...]| |
| | Resetting your password       Account     (file) Draft                    26 Dec, 08:15 [...]| |
| | Care instructions             No category (file) Draft                    25 Dec, 17:20 [...]| |
| |   (!) We couldn't publish this article. It is still a draft. Try publishing again.          | |
| | Delivery times                Other       (v) Published                   24 Dec, 16:10 [...]| |
| | Holiday opening hours 2025    No category (archive) Archived              02 Jan, 10:00 [...]| |
| |--------------------------------------------------------------------------------------------| |
| | Showing 1 to 7 of 7 articles           Rows per page [25 v]        < Previous  1  Next >    | |
| +--------------------------------------------------------------------------------------------+ |
```
- Columns at 968 px: Title flex (`label` 600 link to D06, one line, ellipsis, full text on hover and focus), Category 110 ("No category" in n-600), Status 190 (pill plus a `caption` or error line under the title cell as shown), Updated 120, Actions 64 (row actions menu with the items of 9.1). Row height 64, 80 when a caption line is shown.
- Under 768 px: cards with the title (`h3`), pill, caption, category and updated, and a full-width "Actions for {title}" button.
- Refetch: on focus, with [ Refresh ], and, while any visible row is Indexing, **every 5 s for the first 2 minutes and then every 15 s** (stops when none is, paused while the tab is hidden, refetched on focus, DEC-142). When a row leaves Indexing the page announces politely "{title} is now published." or "{title} could not be indexed." (not a toast, so reading is not interrupted).
- No bulk selection, no download (the original file is not kept, BR-084), no preview (KB-08).
| State | Behaviour |
|---|---|
| Loading | Header and 6 skeleton rows, `aria-busy` |
| Empty | Empty state (article icon, saffron dot) "No articles yet." / "Write an article or upload a document so the assistant has something to answer from." with [ New article ] and [ Upload document ]. The empty state is also shown when the filter (Q-087) matches nothing with "No articles match your filter." |
| Error | Alert ART_ERROR with [ Try again ]. 429 shows THROTTLE |
| Success | Action toasts (ART_PUBLISH_STARTED, ART_RETRY_STARTED, ART_UNPUBLISHED, ART_ARCHIVED, ART_DELETED), the row refetches into its new state. A conflict shows ART_STALE as an error toast and refetches |

### 9.3 D06 Article editor (US-028, US-029, US-031)
Routes `/admin/knowledge/new` and `/admin/knowledge/:id`. Layout like G04: main column fluid (max 800), side column 320 with the "Publishing" card, gap 24. Under 1024 px the side card moves above the form and is not collapsed.

**Draft, new or saved, with unsaved text**
```
| < Back to list                                                                                  |
| New article                                                           (h1, "Edit article" when saved) |
| +--------------------------------------------------------------+  +-------------------------+ |
| | Title (required)                               24 / 200 (at 160) |  | PUBLISHING             | |
| | [ Returns and refunds______________________________ ]        |  | (file) Draft            | |
| | Category (optional)                                          |  | Only published articles | |
| | [ Billing                                               v ]  |  | are used by the         | |
| |   No category / Account / Billing / Other / Shipping / Technical |  | assistant. Publishing   | |
| | Content (required)                          1,284 characters |  | starts indexing.        | |
| | [ ______________________________________________________ ]  |  |-------------------------| |
| | [ ______________________________________________________ ]  |  | [ Delete article ]      | |
| | [ ______________________________________________________ ]  |  | (hidden until saved)    | |
| | (12 rows, auto-grows to 24 then scrolls)                     |  +-------------------------+ |
| |                                                              |                               |
| | [ Save and publish ]  [ Save draft ]   Cancel                |                               |
| +--------------------------------------------------------------+                               |
```
- Fields: Title 1 to 200 (counter from 160, ART_TITLE_EMPTY, ART_TITLE_LONG), Category optional select ("No category" first, then the organization's categories alphabetically, US-028 AC1 AC6), Content required (ART_CONTENT_EMPTY), plain text with line breaks kept, `body` 16/24, spellcheck on, no formatting toolbar, no markdown rendering. Content shows a character count at all times ("1,284 characters", `caption`, tabular numerals). Maximum 10,485,760 characters (ART_CONTENT_LONG, DEC-065). Above 1,000,000 characters an info line "This article is very large. Editing may be slow." (RSK-046).
- Buttons: a draft with no unsaved changes shows [ Publish ] (primary) and [ Save draft ] (secondary, disabled until changes). With unsaved changes the primary reads [ Save and publish ], which saves and, only if the save is valid, starts indexing. Cancel is a text link to the list. With unsaved changes Cancel, Back to list, the sidebar and any navigation open the discard dialog (DISCARD_CHANGES).
- Publishing card, by state:
  | State | Card content |
  |---|---|
  | Draft (never published or after unpublish) | Pill, helper "Only published articles are used by the assistant. Publishing starts indexing." [ Delete article ] (secondary, destructive text, only once saved) |
  | Draft with a failed publish | The same plus an error alert at the top of the page: ART_PUBLISH_FAILED |
  | Indexing | Pill, helper "Indexing is running. The assistant will use this article when it finishes." `caption` "Checking every few seconds." [ Refresh ], [ Delete article ]. ART_SLOW after 2 minutes |
  | Published | Pill, helper "The assistant is using this article." [ Unpublish ], [ Archive ], [ Delete article ] |
  | Not live: update failed | Pill, error alert ART_INDEX_FAILED, [ Retry indexing ] (primary), [ Unpublish ], [ Archive ], [ Delete article ] |
  | Archived | Pill, helper "This article is archived. The assistant doesn't use it. It can't be edited." [ Delete article ] |
- **Published or Not live article, form state:** a warning alert above the title: "This article is published. If you save changes, the assistant stops using it until it has been indexed again." (Not live: "This article is not live. Save your changes or retry indexing to bring it back.") The primary button reads [ Save changes ] (disabled until changes). Saving starts indexing, the page then shows the Indexing state with the form read-only and toast ART_SAVED_LIVE. The previous version is not restored on failure (US-031 AC7).
- **Indexing and Archived:** the form fields are read-only (not disabled, so the text stays selectable), there are no Save buttons, and an info alert says why ("Indexing is running. You can edit again when it finishes." or "This article is archived and can't be edited.").
- A category that was renamed shows its new name; an article never loses its category (US-069 AC3).
| State | Behaviour |
|---|---|
| Loading | Header and card skeletons, form fields as skeleton bars |
| Empty | New article: empty fields. A saved article cannot be empty (title and content are required) |
| Error | Validation: error summary at the top of the card with links to fields (DEC-084) and messages under fields, nothing saved (US-028 AC5, AC7). Not found or other organization: the generic A17 page (US-028 AC4). ART_STALE when the state changed. SERVER keeps the text |
| Success | Draft saved: toast ART_SAVED, URL becomes `/admin/knowledge/:id`, title becomes "Edit article". Publish started: toast ART_PUBLISH_STARTED and the Indexing state. When indexing ends the card updates and a polite status says ART_NOW_LIVE or ART_INDEX_FAILED. Focus stays where the user was |

### 9.4 D07 Upload document (US-030)
Dialog width 480. Opens from [ Upload document ].
```
+--------------------------------------------------------------+
| Upload a document                                       (x)  |
| Choose a PDF or TXT file up to 5 MB. We read the text and    |
| create a draft article from it. Scanned PDFs aren't          |
| supported. We don't keep the file itself, only its text.     |
|                                                              |
| File (required)                                              |
| [ Choose file ]  harbor-lane-returns.pdf  (1.2 MB)           |
|                                                              |
| [ Upload and create draft ]   [ Cancel ]                     |
+--------------------------------------------------------------+
Processing (dialog cannot be closed, x and Esc are inert, focus stays on the status):
|  (spinner) Reading harbor-lane-returns.pdf...  role="status"  |
|  This can take up to 30 seconds for large PDFs.               |
```
- Client pre-checks (instant, no upload): extension is .pdf or .txt (UP_TYPE) and size is at most 5 MiB = 5,242,880 bytes (UP_BIG, 5 MB in the text, DEC-047). The server repeats every check and also checks the file signature and, for PDFs, whether text can be read (DEC-053). An error appears as an alert inside the dialog, the chosen file is cleared, focus returns to [ Choose file ]. Errors: UP_TYPE, UP_BIG, UP_SCANNED, UP_UNREADABLE, THROTTLE (upload limit per admin and per organization), SERVER.
- Success: the dialog closes and D06 opens the new draft. Its title is the file name without the extension, cut to 200 characters, and can be edited. Toast UP_OK. The draft is never published or indexed by the upload (US-030 AC1 AC2).
- The file name is shown as plain text only and is never used as a path or link. No file is stored or downloadable (US-030 AC8, BR-084).
| State | Behaviour |
|---|---|
| Loading | Processing state above |
| Empty | No file chosen: [ Upload and create draft ] disabled |
| Error | As listed, the dialog stays open for another try |
| Success | D06 with UP_OK |

### 9.5 D13 Confirmations (US-029, US-032)
Dialog width 440, rules of Module 3 6.6.
| Dialog | Title and body | Buttons |
|---|---|---|
| Unpublish | Title "Unpublish Returns and refunds?" Body "The assistant will stop using this article right away. It goes back to Draft and keeps its content. You can publish it again later." | [ Unpublish ] (primary), [ Cancel ] |
| Archive | Title "Archive Returns and refunds?" Body "The assistant will stop using this article right away. It is hidden but kept." | [ Archive ] (primary), [ Cancel ] |
| Delete | Title "Delete Returns and refunds permanently?" Body "The article and its indexed content are removed for good. The assistant will never use it again. This can't be undone. If you only want to hide it, archive it instead." | [ Delete article ] (destructive), [ Cancel ], and a ghost link "Archive instead" (only when the article can be archived) |
Errors: ART_STALE (dialog closes, the page refetches), SERVER. Success toasts: ART_UNPUBLISHED, ART_ARCHIVED, ART_DELETED. After Delete in D06 the app returns to D05 with the toast. In D05 the row disappears and focus moves to the next row's menu button.

## 10. Organization settings (D09, US-011)
Route `/admin/settings`. h1 "Settings". One card, content column 640.
```
| Settings                                                                                       |
| +--------------------------------------------------------------------------------------+       |
| | Organization                                                                (h2)     |       |
| | Organization name (required)                                    18 / 100 (at 80)     |       |
| | [ Harbor Lane Goods_____________________________ ]                                    |       |
| | Support information (optional)                              0 / 2,000 (at 1,600)     |       |
| | [ ____________________________________________________________ ]                     |       |
| | [ ____________________________________________________________ ]                     |       |
| | Optional notes about your support. Saved with your organization settings. Not shown to customers in this version. |       |
| | Workspace name                                                                       |       |
| | [ harbor-lane-goods ] read-only                                                       |       |
| | Your portal address is http://localhost:5173/w/harbor-lane-goods                      |       |
| | The workspace name is fixed after creation and can't be changed.     [ Copy address ]|       |
| | [ Save settings ]                                                                     |       |
| +--------------------------------------------------------------------------------------+       |
```
- Fields: Organization name 1 to 100 (SET_NAME_EMPTY, SET_NAME_LONG, counter from 80). Support information 0 to 2,000, textarea 4 rows auto-growing to 10 (SET_SUPPORT_LONG, counter from 1,600). Workspace name is a read-only input (n-25 background, no edit affordance, focusable so it can be selected) with the portal address under it. There is no other field (US-011 AC1, BR-012) and no control that could change the workspace name (AC4, Q-056). The support information helper is exactly "Optional notes about your support. Saved with your organization settings. Not shown to customers in this version." (DEC-123, DEC-115, Q-096 decided DEC-145: stored only); it never implies that customers see the text. The read-only portal address card on D01 and D09 is kept (DEC-125).
- [ Save settings ] is disabled until a value changes. Navigating away with changes opens the discard dialog (DISCARD_CHANGES).
| State | Behaviour |
|---|---|
| Loading | Skeleton for the fields, `aria-busy` |
| Empty | Support information empty is valid (shows only the helper) |
| Error | Field errors, error summary when several, SERVER keeps the entered text, a permission or tenant rejection shows the generic A17 page (US-011 AC2 AC3) |
| Success | Toast SET_OK. The top bar organization chip and the window title use the new name at once. The workspace name and portal address are unchanged |

## 11. Field limits and validation for Module 4 (BR-162, DEC-061)
Lengths are in characters after trimming leading and trailing whitespace. "1" means not empty after trimming. Nothing is silently truncated. Errors name the limit.
| Field | Screen | Rule | Message keys | Counter |
|---|---|---|---|---|
| Agent name | D04 | 1 to 100 | INVITE_NAME_EMPTY, NAME_LONG | from 80 |
| Agent email | D04 | valid format, at most 254 characters (Architect value, DEC-070) | EMAIL_BAD, EMAIL_LONG | none |
| Category name | D08, D14 | 1 to 50, unique per organization ignoring case | CATNAME_EMPTY, CAT_LONG, CAT_DUP | from 40 |
| Article title | D06 | 1 to 200 | ART_TITLE_EMPTY, ART_TITLE_LONG | from 160 |
| Article content | D06 | not empty, at most 10,485,760 characters (DEC-065), no BR-162 value | ART_CONTENT_EMPTY, ART_CONTENT_LONG | character count always shown |
| Article category | D06 | optional, one of the organization's categories | none (select) | none |
| Upload file | D07 | PDF or TXT, at most 5 MB = 5,242,880 bytes | UP_TYPE, UP_BIG, UP_SCANNED, UP_UNREADABLE | none |
| Organization name | D09 | 1 to 100 | SET_NAME_EMPTY, SET_NAME_LONG | from 80 |
| Support information | D09 | 0 to 2,000 | SET_SUPPORT_LONG | from 1,600 |
| Workspace name | D09 | read-only, immutable (BR-011) | no control | none |
| Role (change) | D10 | Owner, Admin or Agent, different from the current | none (radio) | none |
| Search on D02 | D02 | no limit set by BR-162 (Tech Lead sets a safe maximum) | none | none |

## 12. Accessibility notes for Module 4 (adds to accessibility.md, WCAG 2.1 AA target, DEC-091)
| Area | Requirement |
|---|---|
| Landmarks and titles | As Module 3 section 10: header, `nav aria-label="Main"`, `main`, skip link first, one `h1` per page, unique window titles ("Members - Harbor Lane Goods"). Dialogs have `role="dialog"`, `aria-modal`, `aria-labelledby` the title |
| Tables | Real `<table>` with `<th scope>` and a visually hidden caption ("Members", "Articles", "Categories", "Tickets"), cards (`<ul>`) under 768 px. The Actions column header has the hidden text "Actions". Row names are links or text with the exact accessible names given in this file |
| Row actions menu | Pattern in 2.4 (menu button, `menuitem`, arrow keys, Esc returns focus). The own row and the "Managed by an owner" cell have no focusable control. The hidden prefix "No actions for your own account" is read on the own row |
| Status and role | Role badge, member chip and article pill always have text and an icon, never colour alone. Pending link captions are text |
| Link box | Labelled "Invitation link, shown only once". Read-only textarea, focus selects all, Copy result announced in a polite status (LINK_COPIED). The guard alert uses `role="alert"` once. The link is not placed in `aria-live` regions or the page title |
| Dialogs | Rules of Module 3 6.6. Role dialog: radiogroup with arrow keys, descriptions linked by `aria-describedby`, disabled current role has `aria-disabled` and its reason in text. Processing dialog (D07): Esc and the close button are inert, a polite status announces progress, focus stays inside |
| Indexing | Refetch (5 s, then 15 s after 2 minutes, DEC-142) changes content silently. State changes are announced politely once ("Gift card terms is now published."). The page never moves focus on its own. Reduced motion: the loader icon is static |
| Forms | Visible labels, "(required)" in the label text, errors linked by `aria-describedby`, error summary with `role="alert"` and links, counters not live. Autocomplete: none on the invite name and email (they describe another person), `autocomplete="organization"` on the organization name |
| Checklist | `<ol>`, each row's state is text ("Done" or "To do") and the visually hidden prefix. Action names include the step ("Invite an agent, step 2") |
| Targets and zoom | Controls 40 px high on desktop, 44 px under 768 px, menu items 40 px. Reflow at 320 px and 200 percent zoom: tables become cards, the editor side card moves above the form |
| Contrast | All pairs from design-system 2.6 plus the pill pairs in 2.4 (calculated, not tool-verified, RSK-040) |

## 13. Deliberately not included (no approved story)
Audit-log viewer (P-60, Q-038), AI settings, model or prompt controls, team screens, platform-operator UI (US-066), "Change workspace" (Q-073), analytics or counts on the overview (Module 5), article preview (KB-08 is P1), article versions or history, rich-text or markdown editing, file download (BR-084), drag and drop upload, bulk actions on members, tickets or articles, password or credential controls of any kind (BR-026), "activate" or "resend code" buttons for pending invitations (P-67), email delivery of invitation links (DEC-031), removing a pending invitation (Q-090 decided: revoke and re-issue only), role assignment at invite time (BR-156), deleting members, per-agent workload views, category colours or ordering, notifications about failed indexing (no type exists, RSK-047), editing the workspace name (Q-056).

## 14. Story coverage and permission check
| Story | Where it is satisfied | Notes |
|---|---|---|
| US-003 | D01, flow F-M4-1 | AC1 to AC3 checklist and ready state. AC4 OV_NOT_READY wording. AC5 agents never reach D01 |
| US-011 | D09 | AC1 fields. AC2 and AC3 generic page. AC4 no control for the workspace name. AC5 limits |
| US-012 | D04, D12, D03 pending rows, flows F-M4-2, F-M4-3 | AC1 link shown, AC2 shown once, AC4 email error, AC6 identical result, AC7 re-issue, AC8 re-issue only for pending (menu), AC12 revoke, AC13 agent only, AC15 duplicate rejection, AC16 name 1 to 100 shown while pending. AC3, AC5, AC9 to AC11, AC14 are server rules |
| US-068 (admin side) | D03 name rule | AC16: after acceptance the list shows the account's own name. The admin never sees a code or a password |
| US-013 | D03 | AC1 name, email, role, status, role filter. AC4 paging. AC5 pending shows the typed name marked pending. AC3 agents and customers get the generic page. AC6 search by name or email (a pending row matches its typed name), AC7 status filter (Active, Inactive, Pending), AC8 query-parameter only and combinable with the role filter, AC9 not available to agents or customers (7.1) |
| US-014 | D10, 7.2 | AC1 role change applies on next request. AC2 ROLE_LAST_OWNER. AC3 admins have no control. AC5 no customer role change. AC6 other companies unchanged text |
| US-015 | D11, 7.2 | AC1 effect text. AC2 ticket count and NOT-08 text. AC3 last owner. AC3a admins manage agents only. AC4 reactivate. AC4a never on pending |
| US-016 | D11, 7.2 | AC1 portal login text. AC2 tickets kept. AC4 reactivate |
| US-028 | D06 | AC1 draft with optional category. AC2 edit with the re-index warning. AC5, AC6, AC7 validation |
| US-029 | D05, D06, D13, flows F-M4-6, F-M4-7, F-M4-9 | AC1 indexing state. AC2 unpublish and archive. AC3 and AC4 server rules. AC5 Restore as draft on archived rows (no dialog, toast ART_RESTORED, still not retrievable, no indexing started). AC6 offered on Archived only. AC7 owner and admin only, server rule |
| US-071 | D05 filter bar | AC1 title search, AC2 status filter (Draft, Indexing, Published, Not live, Archived) combinable with search, AC3 query parameters only and paged, AC4 agents and customers never reach D05, AC5 empty result "No articles match your filter." (not an error) |
| US-030 | D07, flow F-M4-8 | AC1 to AC5 and AC7 messages. AC8 no stored file, no download |
| US-031 | D05, D06 states | AC2 edit then Indexing, not used until done. AC4 failure visible after the attempt. AC7 Not live: update failed with Retry and Unpublish. AC1, AC3, AC5, AC6 are system behaviour |
| US-032 | D13 | AC4 confirmation before delete, wording points to Archive |
| US-039, US-040, US-041 | D02, G07 | See `module-3` 5.3 and 6.7. D02 filter and column details in section 6 |
| US-069 | D08, D14, flow F-M4-5 | AC1 seeds listed. AC2 add. AC3 rename. AC4 delete rules via blocked dialogs. AC5 uniqueness. AC9 50 characters. AC6 and AC7 server rules |
| US-070 (effect) | D11 | Notification text only in the dialog, bell is G09 |

Permission check against `permission-matrix.md`: P-11 and P-12 (D09 for owner and admin), P-13 (no control), P-14 (D04, owner and admin, agent only), P-15 (D12, pending only), P-16 (D03, owner and admin only), P-17 (D10, owner only, admins see "Managed by an owner"), P-18 (agents only for admins), P-19 (customers), P-20 (server, never offered in the UI), P-21 (D01), P-22 to P-25 (D05 to D07, D13), P-26 (D06 shows content to owner and admin only), P-28 (no download), P-34 (G05 from D02), P-38 (G07), P-60 (no audit viewer), P-67 (no activate control), P-69 (D08, D14), P-70 (category selects).

## 15. Impact on later phases and follow-up edits for the Coordinator
**Follow-up edits to shared files: applied in the shared-docs v0.7 pass (screen-inventory, information-architecture, user-flows, design-system 5.16, accessibility 8a, module-3 fix). Original list:**
- `screen-inventory.md`: add D10 (change role dialog), D11 (deactivate and reactivate dialogs), D12 (re-issue and revoke dialogs), D13 (article confirmations), D14 (category dialogs). Update D04 to say "also shows the new link after re-issue" and D03 to say "pending rows, role change owner-only". Note that D02 omits the Category column (M4-3). Totals: 14 Module 4 entries (7 pages, 7 overlays).
- `information-architecture.md`: add `/admin/knowledge/new` to the W4 route list (D06 new mode). Sidebar order and landing unchanged. Optionally note that "Invite agent" is a button on D03 and that Members actions are role-filtered (owner versus admin).
- `user-flows.md`: reference F-M4-1 to F-M4-11 in this file.
- `design-system.md`: add section 5.16 "Module 4 components" pointing to section 2.4 of this file: row actions menu, link box, article state pills, member status chips, checklist row, role option card, file chooser, and the G08 wording variant "Discard your changes?".
- `wireframes.md` shared copy: none required. New keys are listed in 2.3.
- `accessibility.md`: reference section 12 of this file.
- `module-3-agent-workspace.md`: 6.7 says "Assign to me" exists on D02 rows while 5.3 lists only [ Assign ]. This file follows 5.3 (the shortcut is choosing "(you)" in G07). Module 3's list pattern is otherwise unchanged. The Status filter of the admin variant adds the Open option.
- Traceability (Coordinator): map D01 to US-003, D02 to US-039 to US-041, D03 to D04 and D10 to D12 to US-012 to US-016, D05 to D07 and D13 to US-028 to US-032, D08 and D14 to US-069, D09 to US-011.

**Phase 5 (Tech Lead, API and standards):** members list for owner and admin with name, email, role, status, paging and the fixed order, and for pending rows the link state (expires at, expired, revoked) but never the link or the token (ASM-035). Create invitation and re-issue return the link once (ASM-037). Revoke, reactivate and role change with a membership event each (AUD-02). Deactivation response or a pre-check with the number of tickets that would return to the queue. Category list with per-category ticket and article counts, create, rename (excluding itself in the uniqueness check) and delete with the in-use and last-category rejections. Article list and detail with a derived state and a "last publish failed" flag, publish, unpublish, archive, delete, retry indexing, edit rejected while indexing (ASM-036, Q-091), upload returning the new draft id and a title from the file name. Setup status endpoint for D01. Organization settings read and update. Throttles for invite creation, uploads and member actions (NFR-100 family). Open details: maximum search length on D02, whether categories are paginated, the content size limit for article text beyond DEC-065.
**Phase 6 (Frontend):** the row actions menu, link box, role option cards, pills and chips; dialogs with per-variant bodies (category delete has three); conditional refetch for indexing (5 s for 2 minutes, then 15 s, paused when hidden); a 5 MiB draft test in the editor (RSK-046); discard guard on D06 and D09.
**Phase 7 (QA and automation):** action matrix per viewer and member row (7.2) including own row, admin on owner or admin, pending rows; link shown once and absent after reload, not in lists or logs; identical response for a new and an existing email; same-organization duplicate rejection (member and pending); revoke then re-issue; last-owner rejection by direct API call; deactivation requeue with NOT-08 to owners, admins and agents; reactivation never for pending (API and data layer); category in-use and last-category deletion, case-insensitive duplicates, 50 and 51 characters; article state transitions including edit-while-indexing rejection, failed first publish returning to Draft, failed re-index giving Not live, retrieval excludes every non-Published state; upload boundary cases 5,242,880 and 5,242,881 bytes, spoofed extension, scanned and encrypted PDF; delete removes chunks; settings limits 100 and 101, 2,000 and 2,001; workspace name immutable by API; keyboard walk of every menu and dialog; 320 px and 200 percent zoom.
**Other modules:** Module 2 conversation history shows the placeholder chip "Source no longer available" when the cited article is deleted (DEC-118, customer chat C02 only; staff G04 shows no sources, DEC-124). Module 5 uses D01 as the landing page and N03 sits beside it in the sidebar.

## Assumptions (ASM-IDs)
ASM-035 (API data for category usage, deactivation ticket count and pending link state), ASM-036 (article state, failure flag, 5 s refetch while indexing, edits rejected while indexing), ASM-037 (invitation link format and one-time return). Also relies on ASM-033 (assignable-staff endpoint) and ASM-026 (token in the URL path).

## Risks (RSK-IDs)
RSK-045 (invitation link visible on the admin's screen and clipboard), RSK-046 (very large article in a plain textarea), RSK-047 (indexing failure only visible in the list), RSK-048 (wrong person promoted), RSK-040 (contrast values calculated, not tool-verified).

## Open questions (Q-IDs)
All decided: Q-086 and Q-087 (user, DEC-110), Q-088 and Q-090 (BA, DEC-111), Q-091 (Architect, DEC-112), Q-089 (PM, DEC-115). Q-094 (a deleted article's source chip in old chats shows "Source no longer available", user, DEC-118) is applied in Module 2 (C02).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.3 | 2026-12-26 | Final-review clean-up: copy key CATNAME_EMPTY, D09 helper text (DEC-123), portal address card kept (DEC-125), invitation expiry as a variable (DEC-127), indexing refetch 5 s then 15 s paused when hidden (DEC-142), first-publish-failed Draft shows Publish only, D12 "except DEC-107" note, section 13 and 14 corrected (US-071, US-013 AC6-9, US-029 AC5-7), Q-096 decided (DEC-145) | UI/UX Designer |
| 0.2 | 2026-12-26 | Part 2 decided (Q-086, Q-087 DEC-110, Q-088, Q-090 DEC-111, Q-089 DEC-115, Q-091 DEC-112), Restore as draft and search or status filters drawn (7.1, 9.1, 9.2), indexing timeout copy, follow-ups applied, Module 3 "Assign to me" mismatch resolved | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial Module 4 design: admin shell variant, overview, all tickets, members and invitations, categories, knowledge base, organization settings, flows, states, field limits, accessibility notes, decisions and questions | UI/UX Designer |
