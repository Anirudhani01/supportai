---
title: Design Decision Brief (foundations and Module 1)
owner: UI/UX Designer
status: Draft
version: 0.7
last_updated: 2026-12-26
reviewed_by: Product Manager
approved_by:
source_refs: [DEC-036, DEC-037, DEC-082, DEC-083, DEC-084, DEC-085, DEC-086, DEC-087, DEC-088, DEC-089, DEC-090, DEC-091, DEC-092, DEC-093, Q-040, Q-073, Q-074, Q-075, Q-076, Q-077, Q-078, Q-079, Q-080]
---

# Design Decision Brief — foundations and Module 1

## Purpose
Records what the Designer decided (Part 1, user may override) and what needs the user (Part 2), per DEC-036 and DEC-037. Covers the shared foundations and Module 1 (authentication and onboarding). Module 2 is appended below; Modules 3, 4 and 5 keep their Part 1 and Part 2 in their own module files. Decisions are also logged in `decision-log.md` (DEC-082 to DEC-088, and DEC-093 for the v0.2 review fixes). Version 0.2 applies the PM review (F-01 to F-26) and the user and BA decisions DEC-089 to DEC-092.

## Content

### Part 1 — Decided by Designer (user may override)

| DEC | Decision | Alternatives | Impact |
|---|---|---|---|
| DEC-082 | **Workspaces, routes and navigation.** Four workspaces (public/auth, customer portal `/w/{workspace-name}`, agent `/agent`, admin `/admin`). Staff shell = top bar plus left sidebar; portal shell = header only. Navigation items shown per role only. One generic "Page not found" for unknown, forbidden and other-organization paths. No in-app organization switcher (log out to change; see Q-073). Customer login never shows the chooser. | Combined staff shell for all roles; role-specific 403 page | information-architecture.md; US-004, US-006, US-017, US-065; Phase 5 route table and guards (UX only); Frontend routing; tests: hidden route returns the generic page |
| DEC-083 | **Visual foundation.** Tailwind plus shadcn/ui baseline, system font stack (no web font to download), 4 px spacing scale, palette and status, priority and note styles in design-system.md; six status pills only (BR-040); priority badges with icon plus text; public reply and internal note distinguished by border style, background, icon and text label together. Light theme only in the MVP with CSS-variable tokens so another theme can be added. | Web font (Inter); dark theme in MVP (Q-076) | design-system.md; US-051 AC4, US-052; Frontend theme config; contrast verification (RSK-040); QA visual tests |
| DEC-084 | **Form and message conventions.** Labels above fields; required marked in text; no confirm-password field; "Show" password toggle; paste allowed; password rules stated before typing and on failure naming the rule (NFR-090, US-001 AC2); character counters from 80 percent of a BR-162 limit; limit errors name the limit; no silent truncation; submit buttons stay enabled so the error summary can explain; error summary at the top with links to fields. Fixed copy set for generic messages (LOGIN_FAIL, THROTTLE, EXISTS_OWNER, EXISTS_CUSTOMER, RESET_SENT, LINK_INVALID, CODE_INVALID) in wireframes.md. Wording follows the approved messages and rules only. | Confirm-password field (not in stories); disabled submit | wireframes.md; US-001, US-018, US-010; BR-162, NFR-099, NFR-097; Frontend form components; QA copy checks and boundary tests (limit, limit plus one) |
| DEC-085 | **Authentication flow UX.** (a) Owner signup signs the user in and continues to organization creation (ASM-025). (b) After login: 1 active staff membership goes straight in (DEC-077); 2 or more show the chooser; 0 show the chooser's empty state with "Create a company workspace". (c) The invitation page sends the verification code only when the invitee presses "Send me a code" (no automatic email on opening the link, so a link holder cannot trigger emails by opening it). (d) The invitation page shows no organization name and no email address before the code is verified or the holder is authenticated; the organization name appears from step 3 or on the accept screen (US-068 AC16). (e) A pending invitation is reached only through its link; no list of pending invitations after login (US-068 open question). (f) Existing account accepting: explicit "Accept invitation" button with the organization-sees-name-and-email text. (g) "Join this workspace" page states, in plain words, that staff will see the customer's name and email. | (c) auto-send on open; (d) show organization and masked email; (e) list pending invitations after login | user-flows.md F1-F5; US-001, US-004, US-007, US-068, US-067; API: invitation lookup response must expose no organization or email pre-auth (Tech Lead, ASM-027); Frontend; tests: no email sent on link open, generic invalid-link response |
| DEC-086 | **Organization creation form.** Workspace name pre-filled from the organization name and editable; live preview of the portal address; text warning that the name cannot be changed; no live availability check (avoids an extra lookup endpoint); rule messages named (taken, reserved, length, characters). | Live availability check; no pre-fill | wireframes.md A03; US-002 AC2, AC4, AC7; Frontend slug helper (client only, server remains authority) |
| DEC-087 | **Accessibility conventions that are not the standard choice.** Focus moves to the page heading after route changes and to the error summary on failed submit; `autocomplete` tokens including `one-time-code`; the 6-digit code is one input (not six boxes); status and notices announced through `role="status"` or `role="alert"`; tables become cards under 768 px. The choice of standard and browsers stays with the user (Q-040). | Six-box code input; per-field errors only | accessibility.md; PRD §8.5, §15.4; Frontend components; QA accessibility checks |
| DEC-088 | **Screen granularity for later modules (inventory only, no wireframes yet).** Admin overview and Analytics are separate screens (PRD §8.4 lists both); feedback is an inline panel on ticket details (C07), not a separate page; ticket creation forms carry no priority field (US-034 AC1 sets `medium`; staff change priority later, US-044); customers see staff replies as "Support team" as a PLACEHOLDER only (not backed by a story; US-037 AC2 does not require hiding staff names; product decision Q-080 raised for Module 2); ticket detail and lists refresh on window focus and when the 30 s notification poll reports a matching event, plus a manual Refresh (DEC-044). Details are confirmed when each module is delivered. | Single combined overview; separate feedback page; priority field on customer form | screen-inventory.md; US-003, US-034, US-037, US-059, US-060 to US-062; PM scope review; later wireframes |

### Part 2 — Needs user decision (scope, security, privacy, legal or compliance, cost)

**Status in v0.2: every Part 2 item below is now decided; the table is kept as the record of what was asked.**
| Q | Outcome | By |
|---|---|---|
| Q-040 | WCAG 2.1 AA as design and test target, no formal conformance claim; latest two versions of Chrome, Firefox, Safari (Edge removed, DEC-171); 320 to 1920 px | User, DEC-091, DEC-171 |
| Q-073 | No "Change workspace" item | User, DEC-091 |
| Q-074 | Keep landing page A01, minimal | PM, DEC-089 |
| Q-075 | One-line footer exactly "Controlled demo. Use fictional data only." on public, login and customer-portal pages | User, DEC-091 |
| Q-076 | Light theme only; dark tokens UNVERIFIED and not in MVP | User, DEC-091 |
| Q-077 | No idle-timeout warning; WCAG 2.1 SC 2.2.1 recorded as a known deviation; no full conformance claim | User, DEC-091 |
| Q-078 | Deactivated customer: generic failure only; a static help line is allowed on all failures | PM, DEC-090 |
| Q-079 | Staff at their own portal and neutral empty chooser (BR-163, BR-164) | BA, DEC-092 |
New for Module 2: Q-080 (customers see staff names or "Support team").

| Q | Question | Why it needs the user | Options | Designer recommendation |
|---|---|---|---|---|
| Q-040 (open) | Accessibility standard and browser/device baseline. | Accessibility can carry legal and compliance implications (DEC-037(5)). Proposed — awaiting user approval. | (a) WCAG 2.1 AA; latest two versions of Chrome, Firefox, Safari (Edge later removed, DEC-171); 320 to 1920 px (PM recommendation). (b) WCAG 2.2 AA. (c) No formal standard (tests stay untestable). | (a). Section 1 of accessibility.md; (b) adds only target size and focus rules at low cost if wanted |
| Q-073 | Should staff with several companies get a "Change workspace" shortcut in the user menu (returns to the chooser without logging out)? | ORG-07 "organization switcher" is P1 and not in the MVP; a shortcut touches that boundary (scope). | (a) none: log out and back in (as designed). (b) menu item that returns to the chooser (no in-app switcher UI). | (a) to stay in scope; (b) is a very small addition if the PM agrees |
| Q-074 | Keep the Landing page (A01)? It is in PRD §8.1 but no user story covers it. | Screen without a story (scope). | (a) keep minimal as drawn. (b) drop and send `/` to the login page. | (a), PM to confirm |
| Q-075 | Show a visible "controlled demo, fictional data only" notice in the UI (small footer on public and portal pages)? | The PRD Usage restriction (DEC-073) requires documentation, not a UI notice; adding one is a privacy and compliance choice. | (a) no UI notice (documentation only). (b) one-line footer on A01, A02, A04, A06, A08 and A09. (c) persistent banner. | (b): it reminds testers not to type real data at no feature cost |
| Q-076 | Include dark mode in the MVP? | Scope and testing cost; PRD is silent. | (a) light only; tokens ready (as designed). (b) light and dark. | (a) |
| Q-077 | Session time limit and accessibility: the 30-minute idle and 12-hour limits (NFR-093) have no warning or "extend" prompt, which WCAG 2.1 SC 2.2.1 normally expects unless the limit is essential for security. Add a warning dialog or accept and document the limitation? | Security rule versus accessibility compliance (DEC-037). A warning needs a new interaction and API behaviour. | (a) accept and document, with a clear notice at log-in (as designed, RSK-039). (b) add a warning two minutes before the idle limit. | (a) for the controlled demo, revisit before real use |
| Q-078 | Generic messages for a deactivated customer: at the portal login and on "Join this workspace" show the same generic failure as other failures (no "your account is deactivated"). Confirm? | Security and privacy rule (BR-153, BR-154, DEC-029); stricter reading chosen but the user may prefer clearer support messages. | (a) generic only (as designed). (b) a specific "contact the company" message. | (a) |

Carried to Module 3, now decided: how staff select the customer when creating a ticket (US-035) is exact email plus "Find customer" with name confirmation (Q-082 (a), DEC-104).

### Items the Product Manager should review for scope
A01 (G-1), C01 (G-2), A17 (G-3), DEC-088 granularity, DEC-085(g) and A10 copy about staff seeing the customer's name and email, Q-073 to Q-078.

### Impact on later phases
- Phase 5 (Tech Lead): route table (proposed paths in information-architecture.md), API responses for invitation lookup (no organization or email pre-auth), verification-code endpoint called only on explicit action, uniform generic responses (LOGIN_FAIL, RESET_SENT, LINK_INVALID), field-limit messages carrying the rule name, session-end behaviour (redirect with notice and return path), token links with the token in the path (ASM-026).
- Phase 6 (Frontend): Tailwind and shadcn/ui theme from the tokens, form components with error summary and counters, stepper, code input, chooser, focus management.
- Phase 7 (QA): copy and message tests, boundary tests for BR-162 limits, accessibility checks per `accessibility.md` once Q-040 is decided, contrast verification (RSK-040).
- Later modules reuse the same tokens, components and states.

## MODULE 2 — Customer portal and AI chat (v0.5)

### Part 1 — Decided by Designer (DEC-101, user may override)
| # | Decision | Alternatives | Impact |
|---|---|---|---|
| M2-1 | Chat is a two-column screen (conversation list plus thread); mobile uses a sheet for the list. [ Talk to a human ] is a permanent header button in addition to the buttons under each answer (BR-074 always available). | Single column with a menu only | C02; US-020, US-024; Frontend layout |
| M2-2 | Source references are plain chips with the article title, not links, because customers have no article view (P-27, US-021 AC1). | Link to a customer-facing article page (new screen, out of scope) | C02; US-021 |
| M2-3 | Conversation chips use their own labels (Active, Answered, With our team) so they are never confused with the six ticket statuses. | Reuse ticket pills | C02, design-system 5.14; BR-040 consistency |
| M2-4 | After escalation the chat composer becomes "Message our support team" and posts to the ticket; staff replies are read on the ticket, not in the chat (US-024 AC7). Resolved or closed tickets replace the composer with a link to the ticket or a new ticket. | Read-only chat after escalation | C02; US-024, US-050, BR-054 |
| M2-5 | The escalation dialog opens with focus on the Category select (subject and description are prefilled) and has no priority field (DEC-088). Same dialog for the provider-failure path with the title "Create a ticket". | Separate failure form | C03; US-024, US-023 AC4, US-034 |
| M2-6 | Customer ticket list shows reference, subject, status pill and last activity (customer-visible events only, DEC-140) only, with search by reference or subject, status filter and sort; no priority, category or assignee (not required by US-037, BR-049). | Show priority and category | C05; US-037, US-040 |
| M2-7 | Reopen is one click without a confirmation dialog (not destructive); the customer sees only the resulting status change line, never the assignee or the reopen mechanics (DEC-033, BR-049). | Confirmation dialog | C06; US-045, US-047 AC2 |
| M2-8 | Feedback is an inline panel on a resolved ticket with a radiogroup of stars and an optional comment; after submit it becomes read-only text and stars; never shown again after a reopen (US-059 AC5). | Separate page | C07; US-059 |
| M2-9 | Customer notifications only list "Our team replied on {reference}" (NOT-02); click opens the ticket and marks read; [ Mark all as read ] on the N01 page only, not in the dropdown (Q-092, DEC-114). Status changes create nothing (US-055 AC3). | Add status-change notices | N01/N02; US-055, US-058 |
| M2-10 | Refresh cues: bell every 30 s and on focus (DEC-044); lists and ticket pages refetch on focus and when a notification matches, plus a manual Refresh and "Updated {time}"; new replies out of view show a "New reply" pill; chat does not poll. | Poll lists every 30 s | all C screens; DEC-044, DEC-088 |
| M2-11 | The demo pill is shown on the logged-in customer-portal pages as well (DEC-091 says customer-portal pages), 24 px under the content. | Only on logged-out pages | all C screens; DEC-091, DEC-098 |

### Part 2 — Needs user decision
**Decided (DEC-102):** Q-080 = "Support team" only on staff replies (variant A; B and C and the review switch removed). Q-081 = external-AI notice approved as drawn. The demo pill on logged-in customer pages (M2-11) stays as designed. The table below is the record of what was asked.
| Q | Question | Why it needs the user | Options | Designer recommendation |
|---|---|---|---|---|
| Q-080 (decided, DEC-102) | Do customers see the replying staff member's name on ticket replies, or only "Support team"? | Privacy and customer-visible behaviour with no approved story | A "Support team" only; B staff first name plus "Support team"; C full name plus "Support team" | A for a controlled demo with fictional data (least personal data); B or C feel more personal. The prototype shows all three through a review-only switch; Variant A is the default |
| Q-081 (decided, DEC-102) | Approve the final wording and placement of the external-AI notice (US-027, Q-035, NFR-023): "Your messages in this chat are processed by an external AI service (Google Gemini) to generate answers. Please do not share sensitive personal information." as a non-dismissible box directly above the chat input, before and after the first message, no consent box. | Privacy and legal notice (DEC-037); the working wording is the BA's, placement is the Designer's | (a) approve as drawn; (b) change wording; (c) also add a link to a privacy page (no such page exists in scope) | (a) |

### Impact on later phases (Module 2)
- Phase 5: API for conversation list and resume rules, chat message limits and throttle response with a generic message and no cause, ticket creation from a conversation with the category as required input, public-only message and history endpoints for customers (BR-049), reopen result shown only as status, notification payload (reference only) for NOT-02, refetch on focus.
- Phase 6: chat thread component (log region), composer with Enter to send, escalation dialog, status pills, star rating radiogroup, new-reply pill.
- Phase 7: tests for no-evidence and failure cards, double-submit escalation, limits at 4,000 and 10,000 characters, internal notes absent in customer views, reopen result, one rating per ticket.

## Assumptions (ASM-IDs)
ASM-025, ASM-026, ASM-027, ASM-028.

## Risks (RSK-IDs)
RSK-039, RSK-040.

## Review response (PM review of Module 1, docs/reviews/phase-4-module-1-pm-review.md)
Logged as DEC-093 (Designer, user may override). "wf" = wireframes.md.
| F-ID | Change |
|---|---|
| F-01 | New A06-S state "You're signed in as staff of this organization" with link to staff workspace and Log out, no Join; staff of another organization still see A10 (BR-163, DEC-092). wf A06, user-flows F3, IA route table |
| F-02 | A15 success is a confirmation page with a Log in button and the lines for customers and invited agents (no redirect, no portal guessing). wf A15, F6 |
| F-03 | A12 reworded to "invited email address" with a Forgot-password helper; A15 success line "open your invitation link again"; empty chooser lists "Open an invitation link". wf A12, A15, A05 |
| F-04 | LOGIN_HELP_PORTAL and LOGIN_HELP_STAFF static lines under every login failure (A04, A09, A12), never revealing the cause (DEC-090) |
| F-05 | A04 and A05: no active staff membership, for any cause including inactive, shows the same neutral "No workspace available" state, three equal options (BR-164, DEC-092) |
| F-06 | A11 step 1 adds "Only continue if you were expecting it" and the inbox and spam hint; email and organization still not shown |
| F-07 | A11 step 3 shows "Your name will be shown as ..." after verification |
| F-08 | Email pre-filled on A04 after invitation signup |
| F-09 | "Decline and go back" renamed "Not now", destination stated (log out, A04), invitation stays pending |
| F-10 | A13 notes the verify-first order if the API lets the holder read their own verified flag; Tech Lead to confirm (Phase 5) |
| F-11 | A13 error adds a next step and a Log out link; "revokes" replaced by "cancels the invitation" |
| F-12 | A04 link reworded "Setting up a company? (Create an owner account)" |
| F-13 | A16 helper lines about name shown to every company and password used for all workspaces |
| F-14 | Copy kept ("wait a while"); Tech Lead to say whether a retry period can be shown without weakening NFR-097 and NFR-099 (Phase 5 note, no number invented) |
| F-15 | A17 and IA: no session on a protected route goes to A04 or A09; wrong role or other organization gets A17 |
| F-16 | Return path marked a UX detail, allow-listed same-site path only, fallback to normal landing; Tech Lead to confirm or drop |
| F-17 | A10 adds "You keep using your existing password" and JOIN_FAIL ending "contact the company"; A08 adds the "staff will see your name and email" line |
| F-18 | Mail-catcher location goes in the demo guide, not in UI copy (wf A14 note); no address in the footer |
| F-19 | A01 keeps one pair of actions (hero), logged-in user at `/` goes to their landing, hero claims limited to PRD §4.3 |
| F-20 | Accepted, confirm at Module 2 review (Customer home stays thin) |
| F-21 | Accepted, no change |
| F-22 | Citation corrected; "Support team" kept only as a placeholder, Q-080 raised for Module 2 (DEC-088 row) |
| F-23 | Dark column in design-system labelled UNVERIFIED and not in the MVP |
| F-24 | Accepted, no change |
| F-25 | Terminology fixed: "Sign up" and "owner account" for owners, "Create an account" for customers, "Register" not used (wf conventions, A06, A08, A09) |
| F-26 | Accepted, no change |
| User and BA decisions | DEC-091: Q-040 baseline, Q-073 none, Q-075 footer final, Q-076 light only, Q-077 no warning with SC 2.2.1 deviation (accessibility.md, design-system.md, wf footer). DEC-089 keep A01. DEC-090 generic failure plus help line. DEC-092 A06-S and empty chooser |

## Open questions (Q-IDs)
Q-080 (Module 2). All others decided.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.7 | 2026-12-26 | Edge removed from the Q-040 browser baseline (DEC-171) | UI/UX Designer |
| 0.6 | 2026-12-26 | Final-review clean-up: stale Module 3 carry-over and Module 2 rows corrected (mark all on N01, last activity), intro updated; Q-095 (keep no rating on closed, add staff warning) and Q-096 (support information stored only) decided by DEC-145 | UI/UX Designer |
| 0.5a | 2026-12-26 | DEC-102 recorded: Q-080 and Q-081 decided, M2-11 confirmed | UI/UX Designer |
| 0.5 | 2026-12-26 | Module 2 Part 1 and Part 2 added (DEC-101, Q-080 open, Q-081 new) | UI/UX Designer |
| 0.2 | 2026-12-26 | PM review response (F-01 to F-26), user decisions DEC-091, DEC-089, DEC-090, BA DEC-092; Part 2 recorded as decided | UI/UX Designer |
| 0.1 | 2026-12-26 | Initial draft, foundations and Module 1 | UI/UX Designer |
