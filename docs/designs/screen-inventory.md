---
title: Screen Inventory
owner: UI/UX Designer
status: Draft
version: 0.8
last_updated: 2026-12-26
reviewed_by: Product Manager
approved_by:
source_refs: [PRD §8.1-§8.5, user-stories.md@1.3, permission-matrix.md@1.2, DEC-073, DEC-088]
---

# Screen Inventory

## Purpose
Every MVP screen, grouped by delivery module, with the user stories it satisfies. Gaps are flagged in section 4. Wireframes exist only for Module 1 in this version (`wireframes.md`); later modules are inventoried now so the structure is stable.

Type: **Page** = routed screen; **Panel** = region inside another page; **Overlay** = dialog or dropdown.

## Content

### 1. Module 1 — Authentication and onboarding (wireframed in v0.1)
| ID | Screen | Type | Roles | User stories |
|---|---|---|---|---|
| A01 | Landing page | Page | visitor | none (PRD §8.1 only, see gap G-1) |
| A02 | Owner sign up | Page | visitor | US-001 |
| A03 | Create organization (name, workspace name) | Page | logged-in account | US-002 (AC1-8) |
| A04 | Staff login | Page | visitor | US-004 (AC1-6), US-005 AC2 |
| A05 | Staff workspace chooser (incl. neutral empty state "No workspace available", identical for every cause) | Page | logged-in account | US-004 AC4, AC7-8, US-002 AC8 (BR-164) |
| A06 | Portal landing `/w/{ws}` (logged out), plus state A06-S "signed in as staff of this organization" (no Join) | Page | visitor, own-org staff | US-017 AC1, AC6-7, US-067 AC14 (BR-163) |
| A07 | Portal not found (workspace does not exist) | Page | visitor | US-017 AC2 |
| A08 | Customer registration at the portal (incl. existing-email message) | Page | visitor | US-018 |
| A09 | Customer login at the portal | Page | visitor | US-019 |
| A10 | "Join this workspace" | Page | logged-in account without membership | US-067, US-017 AC4, US-019 AC2, AC6 |
| A11 | Agent invitation, new email: send code, enter code, set password (3 steps) | Page | invitee | US-007 |
| A12 | Agent invitation, existing account: log in to accept | Page | invitee | US-068 AC1, US-007 AC5 |
| A13 | Accept invitation (with verify-email step) | Page | invitee (logged in) | US-068 AC2-4, AC10-12, AC15-16 |
| A14 | Forgot password | Page | visitor | US-008 |
| A15 | Reset password | Page | holder of link | US-009 |
| A16 | Profile and change password | Page | all roles | US-010 |
| A17 | Generic pages: page not found, session expired notice | Page | all | US-006 AC1, AC4, US-004 AC5, US-005 AC2, US-065 AC1 |

### 2. Module 2 — Customer portal and AI chat (wireframed in v0.5)
Wireframes: wireframes.md "MODULE 2": C01 to C07 and the customer variant of N01/N02. Customer notifications show only NOT-02 (US-055); staff types are Module 5.
| ID | Screen | Type | User stories |
|---|---|---|---|
| C01 | Customer home | Page | US-017 AC3 (PRD §8.2; see gap G-2) |
| C02 | AI support chat (conversation list, thread, "This answered my question.", external-AI notice, insufficient-evidence and failure states) | Page | US-020, US-021, US-022, US-023, US-025, US-027, US-053 AC4 (US-026 is behaviour only) |
| C03 | Escalation form ("Talk to a human", required category) | Overlay/page | US-024, US-023 AC4, US-034 AC2, AC7 |
| C04 | New ticket form | Page | US-034 |
| C05 | My tickets (list, search, filter, pagination) | Page | US-037, US-040 |
| C06 | Ticket details and public conversation, reply, reopen | Page | US-037, US-045, US-047 AC2, US-050, US-052, US-053 |
| C07 | Feedback (rating 1-5 and optional comment) | Panel on C06 | US-059 |

### 3. Module 3 — Agent workspace, Module 4 — Admin, Module 5 — Analytics and notifications (inventory only)
| ID | Screen | Type | Module | User stories |
|---|---|---|---|---|
| G01 | Agent dashboard | Page | 3 | US-038 AC5 |
| G02 | Assigned tickets | Page | 3 | US-038, US-040 |
| G03 | Unassigned queue with "Take" | Page | 3 | US-038, US-042, US-040 |
| G04 | Ticket details, staff (header, tabs Messages / AI conversation (only when linked) / History, side cards Customer, Assignee, Status, Details, composer with public reply and internal note modes, status actions per BR-041, priority and category). The AI conversation is a **tab**, not a panel. Admin and owner see the same screen with assign and reassign | Page | 3 | US-041, US-042, US-043, US-044, US-045, US-046, US-047, US-048, US-049, US-051, US-053 |
| G05 | New ticket for an existing customer (exact email, "Find customer", name confirmation, one generic failure; Q-082 (a), DEC-104) | Page | 3 | US-035 |
| G06 | Staff app shell (top bar with organization chip, sidebar or drawer, user menu, page frame) | Layout | 3 | US-004 AC1, US-005, US-006, US-010 |
| G07 | Assign and reassign dialog (owner and admin, plus "Assign to me") | Overlay | 3 | US-041 |
| G08 | Confirmation dialogs: Close ticket, Reopen ticket, Discard unsent text | Overlay | 3 | US-046, US-045, US-049, US-051 |
| G09 | Staff notification bell and dropdown (staff instance of N02; NOT-01, NOT-06, NOT-07, NOT-08) | Overlay | 3 | US-054, US-056, US-057, US-058, US-070 |
| D01 | Admin overview (setup checklist, portal address) | Page | 4 | US-003 |
| D02 | All tickets (ticket management, assign and reassign). **Admin variant of the G02 list**: same pattern plus an Assignee column and filter and an [ Assign ] row action opening G07, no Take button (specified in `module-3-agent-workspace.md` 5.3; Module 4 reuses it) | Page | 4 | US-039, US-040, US-041 |
| D03 | Members (list with search, role filter and status filter (Q-087 (a), DEC-110), row actions, pending invitations; role change is owner-only; Module 4 spec) | Page | 4 | US-013, US-014, US-015, US-016, US-012 AC7, AC12 |
| D04 | Invite agent and one-time link display (also shows the new link after re-issue) | Overlay | 4 | US-012 |
| D10 | Change role dialog | Overlay | 4 | US-014 |
| D11 | Deactivate and reactivate dialogs (staff and customer) | Overlay | 4 | US-015, US-016, US-070 |
| D12 | Re-issue link and revoke link dialogs | Overlay | 4 | US-012 AC7, AC8, AC12 |
| D13 | Article confirmations: Unpublish, Archive, Delete (Restore as draft needs none, DEC-110) | Overlay | 4 | US-029, US-032 |
| D14 | Category dialogs: Rename, Delete (confirm or blocked) | Overlay | 4 | US-069 |
| D05 | Knowledge article list (states: draft, indexing, published, not live, archived; search and status filter; Restore as draft on archived rows; D02 omits the Category column, M4-3) | Page | 4 | US-029, US-031, US-032 |
| D06 | Article editor | Page | 4 | US-028, US-029, US-031 AC2, AC7 |
| D07 | Document upload (PDF or TXT) | Panel/overlay | 4 | US-030 |
| D08 | Category management | Page | 4 | US-069 |
| D09 | Organization settings | Page | 4 | US-011 |
| N01 | Notifications list: variants N01-S (staff) and N01-C (customer); [ Mark all as read ] on N01 only (Q-092 (a), DEC-114) | Page | 5 | US-054, US-055, US-056, US-057, US-058, US-070 |
| N02 | Notification bell and dropdown (staff instance is G09; 5 latest for everyone) | Overlay | 5 | US-058 |
| N03 | Analytics dashboard with panels N03-A tickets (US-060), N03-B "Resolved by AI" and "Escalated to a human" (US-061, DEC-116), N03-C satisfaction (US-062, caution under 10 ratings, DEC-117) and metric definition popover N03-P | Page | 5 | US-060, US-061, US-062 |

Module 4 and Module 5 are specified in `module-4-admin.md` and `module-5-analytics-notifications.md` (the module files are the source for those screens).

### 4. Counts and gaps

**Totals (v0.8):** 50 inventory entries: 36 pages (A01 to A17, C01, C02, C04 to C06, G01 to G05, D01, D02, D03, D05, D06, D08, D09, N01, N03) and 14 overlays, panels or layouts (C03, C07, G06 to G09, D04, D07, D10 to D14, N02). By module: 1 = 17, 2 = 7, 3 = 9, 4 = 14, 5 = 3. N03 sub-panels N03-A, N03-B, N03-C and the popover N03-P, and the variants N01-S and N01-C, are counted inside N03 and N01. Shared screens used by several roles: A16, N01, N02, G04.

**Stories with no dedicated screen (by design, behaviour or system rule):**
| Story | Reason |
|---|---|
| US-005 | Log out is an action in the user menu; effect shown on A04 |
| US-006 | Route and role guards; surfaces only as A17 |
| US-026 | AI safety behaviour; UI only renders replies as plain text |
| US-033 | Retrieval scoping (system) |
| US-036 | Reference display, appears on every ticket screen |
| US-063, US-064 | Audit recording, no viewer in the MVP (Q-038) |
| US-065 | Tenant isolation (system); UI shows A17 |
| US-066 | No operator screen in the MVP (Q-018) |

No approved story is left without either a screen or a stated reason.

**Screens with no backing story (flagged, not added to scope):**
| Gap | Screen | Resolution |
|---|---|---|
| G-1 | A01 Landing page | In PRD §8.1 list but no US. Kept minimal (DEC-089, PM decision). |
| G-2 | C01 Customer home | In PRD §8.2, only US-017 AC3 reaches it. Designed as a thin launcher (two actions and a link). No content beyond approved stories. |
| G-3 | A17 Generic pages | Not a feature; needed to satisfy US-006 and US-065 consistently. |

**Decided questions that touched inventory:** Q-073 no "Change workspace" item, Q-075 one-line demo footer on public, login and portal pages (DEC-091). Q-080 is decided: customers see "Support team" only (DEC-102). Q-081 (AI notice approved as drawn, DEC-102). Q-082 to Q-094 are decided (DEC-104 to DEC-118, see the module files). Q-095 (keep no rating on closed tickets, staff warning added) and Q-096 (support information stored only) are decided by DEC-145.

### 5. Story to screen index (all 71 stories)
US-001 A02 · US-002 A03, A05 · US-003 D01 · US-004 A04, A05, A17 · US-005 user menu, A04 · US-006 A17 · US-007 A11 · US-008 A14 · US-009 A15 · US-010 A16 · US-011 D09 · US-012 D03, D04 · US-013 D03 · US-014 D03 · US-015 D03 · US-016 D03 · US-017 A06, A07, C01, A10 · US-018 A08 · US-019 A09 · US-020 C02 · US-021 C02 · US-022 C02 · US-023 C02, C03 · US-024 C03, C02 · US-025 C02 · US-026 none · US-027 C02 · US-028 D06 · US-029 D05, D06 · US-030 D07 · US-031 D05, D06 · US-032 D05 · US-033 none · US-034 C04, C03 · US-035 G05 · US-036 all ticket screens · US-037 C05, C06 · US-038 G01, G02, G03 · US-039 D02 · US-040 C05, G02, G03, D02 · US-041 D02, G04 · US-042 G03, G04 · US-043 G04 · US-044 G04 · US-045 C06, G04 · US-046 G04 · US-047 G04, C06 · US-048 G04 · US-049 G04 · US-050 C06 · US-051 G04 · US-052 C06 · US-053 G04, C06, C02 · US-054 N01, N02 · US-055 N01, N02 · US-056 N01, N02 · US-057 N01, N02 · US-058 N01, N02 · US-059 C07 · US-060 N03 · US-061 N03 · US-062 N03 · US-063 none · US-064 none · US-065 A17 · US-066 none · US-067 A10 · US-068 A12, A13 · US-069 D08 · US-070 N01, N02 · US-071 D05 (search and status filter; US-013 AC6-9 on D03, US-029 AC5-7 Restore as draft on D05, US-058 AC5-7 Mark all as read on N01 only).

Screens added since v0.5 for the story index: US-004 and US-005 also G06; US-041 also G07; US-045 and US-046 also G08; US-054 to US-058 and US-070 also G09; US-012 also D12; US-014 D10; US-015 and US-016 D11; US-069 also D14; US-032 and US-029 also D13.

## Assumptions (ASM-IDs)
ASM-025, ASM-027.

## Risks (RSK-IDs)
None new.

## Open questions (Q-IDs)
None open in this file (Q-080 to Q-096 decided).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.8 | 2026-12-26 | Final-review clean-up: totals recounted (50 entries, 36 pages, 14 overlays, panels or layouts), story index now covers 71 stories incl. US-071 and the new screens, Q-080 and later questions marked decided | UI/UX Designer |
| 0.7 | 2026-12-26 | Modules 4 and 5 applied (module files): D10 to D14 added, D03 and D05 updated (search and filters, Restore as draft), N01 variants and N03 panels, decided questions Q-086 to Q-094 noted. Totals now 50 inventory entries (counting sub-panels N03-A to N03-P as part of N03) | UI/UX Designer |
| 0.6 | 2026-12-26 | Module 3 (module-3-agent-workspace.md): added G06 to G09, G04 AI conversation is a tab, D02 noted as admin variant of G02, G05 decided (DEC-104). Totals now 45 inventory entries | UI/UX Designer |
| 0.5 | 2026-12-26 | Module 2 wireframed (C01 to C07, customer N01/N02); coverage check: US-017 AC3, US-020 to US-025, US-027, US-034, US-037, US-040 (customer), US-045, US-047 AC2, US-050, US-052, US-053, US-055, US-058, US-059 all have a screen; US-026 behaviour only | UI/UX Designer |
| 0.2 | 2026-12-26 | A06-S state, A05 empty state, G-1 resolved (DEC-089), decided questions noted | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft (all modules inventoried, Module 1 wireframed) | UI/UX Designer |
