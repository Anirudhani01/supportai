---
title: User Flows (Module 1 — Authentication and onboarding)
owner: UI/UX Designer
status: Draft
version: 0.8
last_updated: 2026-12-26
reviewed_by: Product Manager
approved_by:
source_refs: [US-001, US-002, US-004, US-005, US-007, US-008, US-009, US-010, US-017, US-018, US-019, US-067, US-068, DEC-025, DEC-029, DEC-057, DEC-059, DEC-073, DEC-085]
---

# User Flows — Module 1: Authentication and onboarding

## Purpose
Flows for owner signup and company creation, login and the staff workspace chooser, customer registration and join, agent invitation (new email and existing account), password reset, profile and password change. Module 2 flows (G1 to G5) are below; Module 3, 4 and 5 flows live in their module files and are referenced at the end of this file. Screen IDs refer to `screen-inventory.md`; wireframes are in `wireframes.md`. Mermaid text contains no semicolons.

## Content

### F1. Owner signup and organization creation (US-001, US-002)
```mermaid
flowchart TD
  A01["A01 Landing"] -->|"Sign up"| A02["A02 Owner sign up: name, email, password"]
  A02 --> V{"Client check: name 1 to 100, password 12 to 128"}
  V -->|"fails"| E1["Show rule that failed, naming the limit (BR-162, NFR-090)"]
  E1 --> A02
  V -->|"passes"| S["Submit to server"]
  S --> R{"Server result"}
  R -->|"throttled"| E2["Generic message: too many attempts, try later"]
  R -->|"email already has an account"| E3["Message: account exists, log in to continue. Nothing created"]
  R -->|"created"| A03["A03 Create organization: name 1 to 100, workspace name 3 to 40"]
  E2 --> A02
  E3 -->|"Log in"| A04["A04 Staff login"]
  A03 --> W{"Server result"}
  W -->|"name rule broken, reserved, or taken"| E4["Show message naming the rule"]
  E4 --> A03
  W -->|"created in one transaction"| D01["D01 Admin overview with portal address /w/name shown and checklist"]
```
Notes: no email verification and no email sent (US-001 AC1). The new account is signed in so it can continue (ASM-025). The same flow serves an existing account that chooses "Create a new company" from the chooser (US-002 AC8): it starts at A03, no password is asked.

### F2. Login, staff workspace chooser, logout, session expiry (US-004, US-005, US-006)
```mermaid
flowchart TD
  A04["A04 Staff login: email, password"] --> S["Submit"]
  S --> R{"Server result"}
  R -->|"wrong email, wrong password, locked or throttled"| E1["One generic message (NFR-099). Never says which"]
  E1 --> A04
  R -->|"valid"| M{"Active staff memberships"}
  M -->|"exactly 1"| H{"Role"}
  H -->|"owner or admin"| D01["D01 Admin overview"]
  H -->|"agent"| G01["G01 Agent dashboard"]
  M -->|"2 or more"| A05["A05 Chooser lists organizations and roles"]
  A05 -->|"Open organization"| H
  A05 -->|"Create a new company"| A03["A03 Create organization"]
  M -->|"0 active, for any reason incl. only inactive memberships"| A05e["A05 empty state: No workspace available, same for every cause"]
  A05e -->|"Create a company workspace"| A03
  A05e -->|"Open an invitation link"| INV["Invitation page F4 or F5"]
  A05e -->|"Log out"| A04
  D01 --> X["Any protected page"]
  G01 --> X
  X -->|"Log out in user menu"| A04L["A04 with notice: you have been logged out"]
  X -->|"idle 30 min, 12 h limit, or session revoked. No warning before expiry (DEC-091)"| A04X["A04 with notice: session ended, log in again. Optional return to an allow-listed same-site page (UX detail, Tech Lead to confirm)"]
  X -->|"role not allowed or other organization"| A17["A17 Page not found, same as a missing page"]
```

### F3. Customer registration, login and "Join this workspace" (US-017, US-018, US-019, US-067)
```mermaid
flowchart TD
  U["Visitor opens /w/name"] --> X{"Workspace exists"}
  X -->|"no"| A07["A07 Not found, no hint about other workspaces"]
  X -->|"yes"| L{"Session state"}
  L -->|"logged out"| A06["A06 Portal landing: Log in, Create an account"]
  L -->|"logged in with active customer membership"| C01["C01 Customer home"]
  L -->|"logged in, no membership in this org"| A10["A10 Join this workspace"]
  L -->|"logged in as staff of this org"| A06S["A06-S Signed in as staff: link to staff workspace and Log out. No Join"]
  A06 -->|"Create an account"| A08["A08 Registration: name, email, password"]
  A06 -->|"Log in"| A09["A09 Customer login"]
  A08 --> R{"Server result"}
  R -->|"invalid field"| E0["Show rule naming the limit"]
  E0 --> A08
  R -->|"throttled"| E1["Generic: too many attempts, try later"]
  E1 --> A08
  R -->|"new email"| C01
  R -->|"email already has an account"| E2["Message: log in with your existing account, then choose Join this workspace. Nothing created"]
  E2 -->|"Log in"| A09
  A09 --> R2{"Server result"}
  R2 -->|"generic failure, lock, or inactive membership here"| E3["One generic login message"]
  E3 --> A09
  R2 -->|"valid and active customer membership"| C01
  R2 -->|"valid, no membership in this workspace"| A10
  A10 -->|"Join this workspace"| R3{"Server result"}
  R3 -->|"joined as customer"| C01
  R3 -->|"throttled or not possible"| E4["Generic message, no account or membership detail"]
  E4 --> A10
```
Notes: the existing-email message is the only account-existence disclosure (DEC-025, DEC-029, BR-153). A10 never lists the account's other memberships (BR-154). An inactive membership is shown the same generic failures; it is not reactivated (US-016 AC3).

### F4. Agent invitation, new email: link, code, password (US-007)
```mermaid
flowchart TD
  L["Agent opens /invite/token"] --> V{"Link valid, unused, unexpired"}
  V -->|"no, any reason"| E0["A11 Same message for invalid, used, expired or never issued: ask your administrator for a new link"]
  V -->|"yes, email has an account"| F5["Go to F5: A12 Log in to accept"]
  V -->|"yes, new email"| S1["A11 step 1: Verify your email. Button Send me a code"]
  S1 -->|"Send me a code"| T{"Server result"}
  T -->|"throttled"| E1["Generic: too many requests, try later or ask for a new link"]
  E1 --> S1
  T -->|"code sent only to the invited email"| S2["A11 step 2: Enter the 6-digit code"]
  S2 -->|"Submit code"| C{"Code result"}
  C -->|"wrong, expired or used"| E2["One message: that code is not valid. Does not say which"]
  E2 --> S2
  S2 -->|"Send a new code"| T
  C -->|"too many attempts"| E3["Generic: too many attempts, request a new code or ask for a new link"]
  E3 --> S1
  C -->|"correct"| S3["A11 step 3: Set your password (12 to 128). Org name shown"]
  S3 -->|"Create account"| P{"Server result"}
  P -->|"password rule broken"| E4["Show rule that failed"]
  E4 --> S3
  P -->|"link invalid or expired meanwhile"| E0
  P -->|"account created, membership active, email verified"| OK["A04 Staff login with success notice: account ready, log in"]
```
Notes: the admin never sees the code or the password (US-007 AC1b, AC1d). The page shows no organization name and no email address before the code is verified (DEC-085). The first name of the account is the name the admin typed (US-007 AC1g), editable later in A16.

### F5. Agent invitation, existing account: log in, verify email if needed, accept (US-068, DEC-057, DEC-059)
```mermaid
flowchart TD
  L["Holder opens /invite/token, email has an account"] --> A12["A12 Log in to accept: email, password, Forgot password link"]
  A12 -->|"Log in"| R{"Login result"}
  R -->|"generic failure"| E1["One generic login message"]
  E1 --> A12
  R -->|"logged in"| A13["A13 Accept invitation: organization name, org will see your name and email"]
  A13 -->|"Accept invitation"| C{"Server result"}
  C -->|"active, verified, no existing membership"| OK["Membership active. Go to agent workspace G01"]
  C -->|"email not verified"| V1["A13 verify step: We will send a code to the invited email. Button Send code"]
  V1 -->|"Send code"| V2["Enter 6-digit code"]
  V2 -->|"correct"| A13
  V2 -->|"wrong, expired or used"| E2["One message: that code is not valid"]
  E2 --> V2
  C -->|"logged in as a different account"| E3["Message: this invitation cannot be accepted with this account"]
  C -->|"already a member of this organization"| E4["Message: you already have a membership in this organization. Invitation stays pending"]
  C -->|"link used, expired or revoked"| E5["Same message as an invalid link"]
  V1 -.->|"Squatter case: owner of unverified account cannot read the agent mailbox"| X["Stays pending, no access"]
  A12 -.->|"Real agent with unknown password: helper line on A12"| F6["F6 Forgot password then open the invitation link again. Reset also verifies the email"]
```
Notes: no password field exists on this path (BR-140). Acceptance is an explicit button (US-068 AC3). The code goes only to the invited address (US-068 AC11).

### F6. Password reset (US-008, US-009)
```mermaid
flowchart TD
  A04["A04 or A09 or A12: Forgot password link"] --> A14["A14 Forgot password: email"]
  A14 -->|"Send reset link"| N["Same neutral confirmation always: if an account exists, a link was sent"]
  N --> M["Email with single-use link reaches the local email catcher"]
  M --> A15["A15 Reset password: new password (12 to 128)"]
  A15 -->|"Set new password"| R{"Server result"}
  R -->|"password rule broken"| E1["Show rule that failed"]
  E1 --> A15
  R -->|"link invalid, used or expired"| E2["Message: link not valid, request a new one"]
  E2 --> A14
  R -->|"updated, all sessions ended"| OK["A15 confirmation page: password updated, Log in button, customers use the portal address, invited agents open the invitation link again"]
  OK --> A04
```
Notes: the confirmation on A14 is identical for unknown email, throttled request and normal request (NFR-097). Memberships do not change (US-009 AC1, AC5). No admin reset screen exists anywhere (US-009 AC6).

### F7. Profile and change password (US-010)
```mermaid
flowchart TD
  U["User menu: Profile"] --> A16["A16 Profile: name, email read-only, change password"]
  A16 -->|"Save name"| N{"Name 1 to 100 characters"}
  N -->|"fails"| E1["Message names the limit"]
  N -->|"ok"| T1["Toast: profile saved"]
  A16 -->|"Change password: current and new"| P{"Server result"}
  P -->|"current password wrong"| E2["Message: current password is incorrect. Nothing changes"]
  P -->|"new password breaks a rule"| E3["Message names the rule"]
  P -->|"changed, other sessions ended"| T2["Success message. This session stays signed in"]
```

## MODULE 2 — Customer portal and AI chat (v0.5)
Screens C01 to C07 and N01/N02 (customer variant); see `wireframes.md` Module 2. Mermaid text has no semicolons.

### G1. Chat: start or resume, ask, answer, confirm, follow up (US-020, US-021, US-022, US-025, US-027)
```mermaid
flowchart TD
  C01["C01 Customer home"] -->|"Ask the assistant"| C02["C02 Chat opens"]
  C02 --> R{"Latest conversation neither escalated nor answered"}
  R -->|"exists"| T["Resume it. Composer focused. External-AI notice visible"]
  R -->|"none"| N["Empty state: Ask your first question. Notice visible"]
  T --> Q["Customer types a message"]
  N --> Q
  Q --> V{"1 to 4000 characters after trimming"}
  V -->|"empty or too long"| E0["Show CHAT_EMPTY or CHAT_LONG. Nothing stored, AI not called"]
  E0 --> Q
  V -->|"ok"| TH{"Chat rate limit"}
  TH -->|"exceeded"| E1["CHAT_THROTTLE. Text stays in the box, nothing lost"]
  E1 --> Q
  TH -->|"ok"| W["Message shown, typing indicator, send ignored while waiting"]
  W --> A{"Result"}
  A -->|"grounded answer with sources"| G["Answer card with source chips and two buttons"]
  A -->|"no evidence or model cannot answer"| NE["Offer card: cannot verify, button Talk to a human. No ticket yet"]
  A -->|"provider timeout, error or quota"| F["Fallback card, message kept, button Create a ticket. No ticket yet"]
  G -->|"This answered my question."| OK["Conversation marked answered, thanks line, button Ask a new question"]
  G -->|"types a follow-up"| Q
  G -->|"Talk to a human"| ESC["Go to G2"]
  NE -->|"Talk to a human"| ESC
  NE -->|"rephrases"| Q
  F -->|"Create a ticket"| ESC
  F -->|"types again later"| Q
  OK -->|"Ask a new question"| N
  C02 -->|"header: Talk to a human, always available"| ESC
```

### G2. Escalation to a ticket, with required category (US-024, US-023 AC4, US-069 AC8, Q-028)
```mermaid
flowchart TD
  S["Talk to a human or Create a ticket from chat"] --> D["C03 dialog: subject and description prefilled and editable, category required with no default"]
  D -->|"Create ticket"| V{"Validate"}
  V -->|"subject over 200, description over 10000, empty field or no category"| E["Show the field message. Nothing truncated, ticket not created"]
  E --> D
  V -->|"ok"| SUB["Submit once. Double submit gives one ticket"]
  SUB --> R{"Server result"}
  R -->|"rate limited or error"| E2["Generic message, input kept"]
  E2 --> D
  R -->|"created or already exists for this conversation"| OK["Chat shows With our team and reference SUP-000123. Toast with link"]
  OK --> C["Later text in this conversation is added to the ticket as a public message and is not sent to the AI"]
  OK -->|"View ticket"| C06["C06 Ticket details"]
```

### G3. Create a ticket directly, list and open tickets (US-034, US-037, US-040)
```mermaid
flowchart TD
  H["Home, menu or My tickets: New ticket"] --> C04["C04 New ticket: subject, description, category required"]
  C04 -->|"Create ticket"| V{"Validate and submit"}
  V -->|"field error"| E["Field message naming the limit or Choose a category"]
  E --> C04
  V -->|"created, works even if the AI is down"| C06["C06 Ticket details with success message"]
  M["Menu: My tickets"] --> C05["C05 List: search, status filter, sort, 25 per page, total"]
  C05 -->|"open a row"| C06
  C05 -->|"no tickets"| EM["Empty state: Create a ticket or Ask the assistant"]
  C05 -->|"focus or Refresh"| RF["List refetched, new statuses shown"]
```

### G4. Ticket detail, reply, reopen and feedback (US-037, US-045, US-050, US-052, US-059, DEC-033)
```mermaid
flowchart TD
  C06["C06 Ticket details: request, public replies, status changes. No internal notes, no assignee"] --> ST{"Status"}
  ST -->|"open, assigned, in progress"| CP["Composer: reply 1 to 10000 characters"]
  ST -->|"waiting for customer"| WB["Banner: our team is waiting for your reply, then composer"]
  ST -->|"resolved"| RS["Panel: marked as resolved. Button Reopen ticket. Feedback panel if not yet rated"]
  ST -->|"closed"| CL["Panel: closed, create a new ticket. No reply, no rating, no reopen"]
  CP -->|"Send reply"| SR{"Result"}
  WB -->|"Send reply"| SR
  SR -->|"empty or too long"| E1["REPLY_EMPTY or REPLY_LONG, nothing stored"]
  SR -->|"stored"| OK1["Message appears. If it was waiting for customer the status shows In progress after refresh"]
  RS -->|"Reopen ticket"| RO{"Server"}
  RO -->|"previous agent active"| IP["Status In progress, same reference. Customer only sees the status change"]
  RO -->|"previous agent unavailable"| OP["Status Open, same reference. Customer only sees the status change"]
  RS -->|"Submit rating"| FB{"Rating 1 to 5, comment 0 to 2000"}
  FB -->|"no rating or comment too long"| E2["RATING_EMPTY or COMMENT_LONG"]
  FB -->|"stored, one per ticket"| TY["Thanks and read-only stars. Never shown again as a form, even after reopen"]
  C06 -->|"focus, Refresh or notification poll for this ticket"| RF["Thread refetched, New reply pill if not at bottom"]
```

### G5. Customer notifications and polling (US-055, US-058, DEC-044)
```mermaid
flowchart TD
  P["Tab visible"] -->|"every 30 seconds and on focus"| POLL["Bell count and open ticket refetched"]
  POLL --> N{"New public reply from staff"}
  N -->|"yes"| B["Bell badge increases, polite announcement. Item: Our team replied on SUP-000123"]
  N -->|"status change or internal note only"| X["No notification created"]
  B -->|"open the bell"| DD["Dropdown with five latest and View all"]
  DD -->|"click an item"| R["Marked read, opens C06"]
  DD -->|"Mark as read"| R2["Marked read, stays"]
  DD -->|"View all"| N01["N01 list, 25 per page"]
```
Notes: the external-AI notice (Q-035, AI_NOTICE) is part of C02 before and after the first message and has no consent step. Inactive customers see the generic session-ended login page. Another customer's or organization's conversation or ticket shows A17.

## MODULE 3 — Agent workspace (flows live in the module file)
Flows F-M3-1 to F-M3-8 are the Module 3 source and are **not duplicated here**: see `module-3-agent-workspace.md` section 3.
| Flow | Subject | Stories |
|---|---|---|
| F-M3-1 | Agent daily work, login to close | US-004, US-038, US-042, US-043, US-046, US-049 |
| F-M3-2 | Take a ticket and lose the race | US-042 |
| F-M3-3 | Allowed status buttons by state (BR-041) | US-043, US-045, US-046 |
| F-M3-4 | Admin or owner assigns and reassigns | US-041 |
| F-M3-5 | Reply or internal note | US-049, US-051 |
| F-M3-6 | Create a ticket for an existing customer (exact email, "Find customer", name confirmation, one generic failure; Q-082 (a), DEC-104) | US-035 |
| F-M3-7 | Notifications and polling | US-054, US-056 to US-058, US-070 |
| F-M3-8 | Reopen a resolved ticket as staff | US-045 |

## MODULES 4 AND 5 (flows live in the module files)
Not duplicated here. Module 4 (`module-4-admin.md` section 3): F-M4-1 first-time setup (US-003, US-011, US-012, US-029), F-M4-2 invite an agent (US-012), F-M4-3 re-issue or revoke (US-012 AC7, AC8, AC12), F-M4-4 role change, deactivate, reactivate (US-014, US-015, US-016), F-M4-5 categories (US-069), F-M4-6 article states including Restore as draft (US-029, US-031, DEC-045, DEC-071), F-M4-7 write, publish, edit, retry (US-028), F-M4-8 upload (US-030), F-M4-9 unpublish, archive, delete (US-029, US-032), F-M4-10 organization settings (US-011), F-M4-11 all tickets and assignment (US-039 to US-041). Module 5 (`module-5-analytics-notifications.md` section 4): F-M5-1 analytics (US-060 to US-062), F-M5-2 satisfaction card by number of ratings (US-062, US-059), F-M5-3 life of a notification (US-054 to US-058, US-070), F-M5-4 opening a notification (US-058, US-065).

## Assumptions (ASM-IDs)
ASM-025 (owner signup signs the user in), ASM-026 (the reset and invitation links carry the token in the path, not the query string, DEC-069), ASM-027 (the invitation API reveals the organization name only after the code is verified or the holder is authenticated).

## Risks (RSK-IDs)
RSK-027 (accepted disclosure in F3 and F5), RSK-029 (same-site cookie requirement affects session expiry behaviour in F2).

## Open questions (Q-IDs)
Q-073, Q-078 (see `design-questions.md`).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.8 | 2026-12-26 | Intro corrected (Module 2 flows are included, Modules 3 to 5 referenced); flow G4 note: closing a resolved ticket ends rating and reopen (DEC-122, Q-095 decided DEC-145) | UI/UX Designer |
| 0.7 | 2026-12-26 | Module 4 (F-M4-1 to F-M4-11) and Module 5 (F-M5-1 to F-M5-4) flows referenced | UI/UX Designer |
| 0.6 | 2026-12-26 | Module 3 flows referenced (F-M3-1 to F-M3-8 stay in module-3-agent-workspace.md) | UI/UX Designer |
| 0.5 | 2026-12-26 | Module 2 flows G1 to G5 added (chat, escalation, tickets, ticket detail with reopen and feedback, notifications) | UI/UX Designer |
| 0.2a | 2026-12-26 | v0.4 UX pass: no flow change. Notes only: A03 shows the two-step indicator only when reached from owner signup (UX-18), single-field screens autofocus (UX-03) | UI/UX Designer |
| 0.2 | 2026-12-26 | PM review: F2 empty chooser for every cause (DEC-092), "Return to same page" marked UX detail, F3 staff-at-own-portal branch A06-S, F5/F6 recovery wording, A15 confirmation page | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft, Module 1 only | UI/UX Designer |
