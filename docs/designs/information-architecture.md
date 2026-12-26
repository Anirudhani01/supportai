---
title: Information Architecture and Navigation
owner: UI/UX Designer
status: Draft
version: 0.4
last_updated: 2026-12-26
reviewed_by: Product Manager
approved_by:
source_refs: [PRD §8.1-§8.5, US-004 AC7-8, US-002 AC8, US-006 AC4, US-017, US-019, Q-024, Q-046, Q-066, DEC-073, DEC-082, DEC-085]
---

# Information Architecture and Navigation

## Purpose
Defines the four workspaces (public/auth, customer portal, agent, admin/owner), the navigation each role sees, the route map, and the staff workspace chooser. It is the shared foundation for all modules. Route paths are design proposals; the Tech Lead fixes final paths in Phase 5 (reserved workspace names in DEC-047 already block `admin`, `app`, `login`, `signup`, `register`, `reset`, `invite`, `w`, so the proposed paths below do not clash).

Delivery is module by module (see `screen-inventory.md`). This file covers all roles; screen detail for Module 1 is in `wireframes.md`.

## Content

### 1. Workspaces

| Workspace | Who | Entry | Active organization comes from | Layout shell |
|---|---|---|---|---|
| W1 Public / auth | Visitors, anyone logging in, agents opening an invite link | `/`, `/login`, `/signup`, `/forgot-password`, `/reset-password/:token`, `/invite/:token` | none (global account only) | Centered card on plain background, slim header with product name |
| W2 Customer portal | Customers | `/w/{workspace-name}` and sub-paths | The workspace name in the URL, authorized by the verified customer membership (Q-024, US-017 AC3) | Portal header (organization name, nav, bell, user menu), single content column (max 1024 px) |
| W3 Agent | Agents | `/agent/...` | The staff membership chosen at login or the only one (US-004 AC1, AC7) | Staff shell: top bar plus left sidebar |
| W4 Admin / owner | Admins and owners | `/admin/...` | Same as W3 | Staff shell: top bar plus left sidebar |

No platform-operator workspace exists (US-066 AC1). No organization switcher for customers (Q-046, PRD §8.1).

### 2. Route map (proposed)

| Area | Route | Screen ID | Access |
|---|---|---|---|
| W1 | `/` | A01 | public |
| W1 | `/signup` | A02 | public |
| W1 | `/create-organization` | A03 | any logged-in account |
| W1 | `/login` | A04 | public |
| W1 | `/choose-workspace` | A05 | logged-in, 2 or more active staff memberships (or 0, see section 4) |
| W1 | `/forgot-password` | A14 | public |
| W1 | `/reset-password/:token` | A15 | holder of a valid token |
| W1 | `/invite/:token` | A11, A12, A13 | holder of a link (screen depends on step) |
| W1 | `/profile` | A16 | any logged-in user (inside the shell of the user's current workspace) |
| W2 | `/w/:ws` | A06 (logged out), C01 (logged in customer), A06-S (logged-in staff of this organization, no Join), A10 (logged in, no membership in this organization) | US-017 AC1-4, AC6-7, BR-163 |
| W1 | `/` | A01 (a logged-in user is sent to their workspace landing) | public |
| W2 | `/w/:ws/login`, `/w/:ws/register`, `/w/:ws/join` | A09, A08, A10 | public / logged-in |
| W2 | `/w/:ws/chat`, `/w/:ws/tickets`, `/w/:ws/tickets/new`, `/w/:ws/tickets/:id`, `/w/:ws/notifications`, `/w/:ws/profile` | C02, C05, C04, C06, N01, A16 | active customer |
| W3 | `/agent` , `/agent/tickets/assigned`, `/agent/tickets/unassigned`, `/agent/tickets/new`, `/agent/tickets/:id`, `/agent/notifications`, `/agent/profile` | G01, G02, G03, G05, G04, N01, A16 | agent |
| W4 | `/admin`, `/admin/tickets`, `/admin/tickets/new`, `/admin/tickets/:id`, `/admin/members`, `/admin/knowledge`, `/admin/knowledge/:id`, `/admin/categories`, `/admin/analytics`, `/admin/settings`, `/admin/notifications`, `/admin/profile` | D01, D02, G05, G04, D03, D05, D06, D08, N03, D09, N01, A16 | owner, admin |
| all | any unknown path, or a path the logged-in role may not use | A17 | one generic "Page not found" (no hint whether the resource exists, US-006 AC4, US-065 AC1) |
| all | a protected path requested without a session | A04 (staff paths) or A09 (portal paths) | US-006 AC1 |

Route guards are a UX convenience only; every API call is authorized by the backend (US-006 AC4, overview §5).

### 3. Navigation per role

Header (all workspaces after login): product or organization name (left), notification bell (right, N02), user menu (right: user name, "Profile", "Log out"). Log out is an action (US-005), not a screen.

| Role | Primary navigation (sidebar for staff, header links for the portal) | Landing page after login |
|---|---|---|
| Visitor | Log in, Sign up (landing page); on a portal: Log in, Create an account | n/a |
| Customer | Home, Ask the assistant, My tickets, New ticket | C01 Customer home |
| Agent | Dashboard, Assigned to me, Unassigned queue, New ticket | G01 Agent dashboard (ASM-010) |
| Admin | Overview, Tickets, Members, Knowledge, Categories, Analytics, Settings | D01 Admin overview |
| Owner | Same as admin (the owner-only actions, role change and managing admins, appear inside Members, US-014) | D01 Admin overview |

Rules:
- A navigation item is shown only if the role may use it (US-006 AC4). Hidden screens still reject direct API calls.
- Within a screen, an action the role may not perform is hidden, not disabled, unless an explanation helps (for example an agent viewing an unassigned ticket sees the composer disabled with "Take this ticket to reply", US-049 AC6).
- Sidebar collapses to a hamburger drawer below 768 px; the portal header collapses to a menu button below 640 px.
- Breadcrumbs: ticket detail pages show "Back to list" only (no breadcrumb trail), to keep the structure flat.
- The organization name is always visible in the staff top bar so staff with several companies know which one they are in.

### 4. Login routing and the staff workspace chooser (Q-066, US-004 AC1, AC7-8, US-002 AC8)

```mermaid
flowchart TD
  L["Log in at /login"] --> C{"Active staff memberships?"}
  C -->|"exactly 1"| W["Go to that workspace landing: admin or agent by role"]
  C -->|"2 or more"| CH["A05 Workspace chooser"]
  C -->|"0 active, any cause"| N["A05 empty state: No workspace available (same for every cause)"]
  CH --> W
  CH -->|"Create a new company"| O["A03 Create organization"]
  N --> O
```

Chooser behaviour:
- Lists only the account's active **staff** memberships (organization name and role). Customer memberships are not listed; customers enter through `/w/{workspace-name}`.
- Choosing an entry opens that workspace in the role held there. The active organization is resolved on the server from the verified membership; the UI sends the choice but the server never trusts it alone (US-004 AC8). A rejected choice shows the generic A17 "Page not found".
- "Create a new company" leads to A03 for an existing account (US-002 AC8). No password is asked.
- There is no in-app switcher and no "Change workspace" menu item (user decision DEC-091, Q-073). To change company a staff user logs out and logs in again.
- Empty state (BR-164, DEC-092): an account with no active staff membership, including one whose only staff memberships are inactive, sees the same neutral "No workspace available" content for every cause, with three options: open an invitation link, create a company workspace, log out. It names no organization and never mentions deactivation.
- Customer login at `/w/{ws}/login` never shows the chooser (Q-024).

### 5. Content hierarchy and page patterns
- List pages: title, primary action (top right), filter/search bar, table (cards below 768 px), pagination footer with total count (US-040 AC4). Default page size 25, maximum 100 (DEC-046).
- Detail pages: header (reference, subject, status pill), main column (thread), side column (details and actions). **Staff ticket details (G04) exception (DEC-103, accepted):** under 1024 px the side cards (Customer, Assignee, Status, Details) sit **above** the tabs, collapsed, instead of stacking below the thread, so status and assignment actions stay reachable on tablet and mobile. Customer ticket details (C06) keep the stack-below rule.
- Staff notifications: `/agent/notifications` and `/admin/notifications` are the staff instance of N01 (Module 5) and have **no sidebar item** (reached from the bell; no sidebar item is active there); the bell dropdown is G09 and shows the 5 latest.
- Admin routes added by Modules 4 and 5: `/admin/knowledge/new` (D06 new mode), `/admin/knowledge/:id`, `/admin/members` (D03 with Invite agent as a button, actions filtered by owner or admin), `/admin/analytics` (N03, the metrics page), `/admin` (D01 overview, no metrics).
- Forms: single column, labels above fields, primary action bottom left, secondary action as text button (see `design-system.md`).
- Every page defines loading, empty, error and success states (NFR-043); Module 1 is specified in `wireframes.md`.

### 6. Responsive breakpoints
Mobile under 640 px, tablet 640-1023 px, desktop 1024 px and up (Tailwind defaults, PRD §8.5 desktop, tablet, mobile). Minimum supported viewport width 320 px (reflow requirement, `accessibility.md`).

## Assumptions (ASM-IDs)
ASM-025, ASM-027 (see `design-questions.md`).

## Risks (RSK-IDs)
RSK-027 (account existence is disclosed by the DEC-025 flow; wording kept to the approved message only).

## Open questions (Q-IDs)
None open in this file. Q-073 and Q-040 are decided by the user (DEC-091).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.4 | 2026-12-26 | Added /admin/knowledge/new and other Module 4 and 5 routes, staff notifications have no sidebar item | UI/UX Designer |
| 0.3 | 2026-12-26 | G04 side-column rule amended (side cards above tabs, collapsed, under 1024 px, DEC-103); staff notification routes noted | UI/UX Designer |
| 0.2 | 2026-12-26 | PM review and user decisions: A06-S route state, `/` for logged-in users, logged-out protected route behaviour (F-15), empty chooser (BR-164), no Change-workspace item (DEC-091) | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft (foundations, all roles) | UI/UX Designer |
