---
title: Review — Phase 4 complete design, Product Manager final review (scope and end-user experience)
owner: Product Manager
status: Draft
version: 0.1
last_updated: 2026-12-26
source_refs: [docs/designs/wireframes.md (Modules 1-2), docs/designs/module-3-agent-workspace.md@0.4, docs/designs/module-4-admin.md@0.2, docs/designs/module-5-analytics-notifications.md@0.2, docs/designs/screen-inventory.md@0.7, docs/designs/information-architecture.md@0.4, docs/designs/design-system.md, docs/designs/accessibility.md, docs/product/SupportAI_PRD_v1.1.md (content v1.2), docs/product/mvp-scope.md@1.0, docs/governance/decision-log.md (to DEC-120), docs/reviews/phase-4-module-1-pm-review.md, DEC-036, DEC-037, DEC-080, DEC-095, DEC-121 to DEC-125, Q-095, Q-096]
---

# Review — Phase 4 complete design, PM final review

- **Artifact(s):** the design files listed in source_refs. Module 1 findings (phase-4-module-1-pm-review.md, ux-improvements) were not re-reviewed except where a later module breaks them. accessibility.md and design-system.md were checked only for scope additions and for contradictions with the module files, not for contrast or WCAG detail (QA, RSK-040).
- **Author role:** UI/UX Designer
- **Reviewer role:** Product Manager
- **Skill(s) used:** requirement-analysis (scope and journey check)

## 1. Scope check (MVP in, nothing added without a decision)

**Every P0 item has a screen.** Checked against mvp-scope.md sections 1 to 3 and 8 and PRD section 8.

| Area | Result |
|---|---|
| Owner and org (AUTH-01..08, AUTH-11, ORG-01..05) | A02, A03, A04, A05, A11-A16, D01, D03, D04, D09. Covered. |
| Customer (CUST-01..07, CUST-09) | A06-A10, C01-C07. Covered. Rating C07 and "Talk to a human" present. |
| AI (AI-01..07, AI-13) | C02, C03 (notice, no-evidence, provider failure, "This answered my question."). Covered. |
| Knowledge base (KB-01..07) | D05, D06, D07, D08, D13. Covered. KB-08 preview correctly absent. |
| Tickets (TKT-01..10, TKT-13, TKT-14) | G01-G05, G07, G08, D02, C04-C06. Covered, including self-assign, manual assign, reopen, history, search/filter/sort/page. |
| Messages and notes (MSG-01..04, TKT-06, TKT-07) | G04 composer with two visibly distinct modes; customer views show public only. Covered. |
| Notifications (NOT-01, 02, 03, 06, 07, 08) | G09, N01-S, N01-C, customer bell. Covered. |
| Analytics (ANA-01, 05, 06) | N03-A, B, C. Covered; ANA-02 to 04 and ANA-07 absent as required. |
| Audit (AUD-01, 02) | No screen, by design (no viewer, Q-038). Correct. |

**Nothing from the exclusion list was designed:** no teams, no AI settings, no audit viewer, no operator UI, no org switcher or "Change workspace", no attachments, no WebSocket, no email notifications beyond reset, no CSV export, no dark theme in MVP, no date-range control, no per-agent workload, no article preview, no bulk actions. A search of the design files for these terms found only "not included" statements.

**Additions beyond the PRD baseline: all have a recorded decision.**
| Addition | Decision |
|---|---|
| Restore archived article as draft; search and status filter on Members and Knowledge | User, DEC-110 (US-029 AC5-7, US-071, BR-168, BR-169) |
| "Mark all as read" on N01 only | User, DEC-114 (US-058 AC5-7, BR-170) |
| Staff ticket creation by exact email with name confirmation | User, DEC-104 |
| Staff-only notice for an inactive customer | User, DEC-107 |
| NOT-08 requeue notification | DEC-034 (US-070) |
| Priority and category changes in the staff History | BA, DEC-105 (staff only; customers never see it) |
| Landing page, customer home | PM, DEC-089; PRD section 8.1/8.2 |
| "Support team" author label, external-AI notice | User, DEC-102 |

**Small design additions with no story and no earlier decision** (UX conveniences, no new data or permission): Ctrl+Enter to send, "Copy address" and "Copy link" buttons, "Change customer" link in G05, the portal address card on D01 and D09 (see F-08, decided DEC-125). All accepted. The prototype "View as" switch is review-only and not in the wireframes.

**mvp-scope.md is now behind the design.** Version 1.0 (Approved) predates DEC-104, DEC-105, DEC-107, DEC-110, DEC-114. These are recorded in the decision log and the stories but not in the scope list. I recommend the Coordinator logs a change-log entry and I bump mvp-scope.md to 1.1 after the Phase 4 gate, adding: restore archived article (KB-01), members and article search (US-013, US-071), mark all as read (NOT-03), NOT-08, history of priority and category (TKT-08), staff exact-email lookup (TKT-01). No priority change is involved.

## 2. End-to-end journeys

| Journey | Result |
|---|---|
| **Owner**: sign up (A02) > create company (A03) > Overview with portal address and 3-step checklist (D01) > settings (D09) > invite agent (D03/D04) > write or upload article (D05-D07) > publish > checks Analytics (N03) | Hangs together. Two issues: checklist step 1 asks for information nobody sees (F-01); the portal address card has no story (F-08, kept). The ready state correctly never blocks customers. |
| **Admin**: sees new ticket bell (NOT-07) > All tickets (D02) > Assign (G07) > can reassign, close, reopen > members and categories | Coherent. D02 and G04 share the agent patterns. Admin reaches G04 at /admin/tickets/:id. |
| **Agent**: invite link (A11) > first login > Dashboard (G01) > Take > read AI tab > reply or note > status buttons > resolve | Coherent. Composer mode separation is strong (border, background, icon, label, button text). Resolved tickets are hidden from the default "Active" filter, so nobody is prompted to close them; deliberate (ASM-034), noted in section 4. |
| **Customer**: portal address > register (A08) > home (C01) > chat with notice > confirms answer, or talks to a human > ticket created from chat > replies appear on C06 with a bell notice > resolved > rating > reopen if needed | Coherent. Post-escalation chat messages become public ticket messages (US-024 AC7), matching what the agent sees. Two gaps by design: no notice on resolve (RSK-049, accepted by user, DEC-114) and rating lost if staff close first (F-02). |
| **Cross-role**: customer reply > NOT-06 to the assignee, NOT-07 to staff on new tickets, NOT-08 on requeue, NOT-02 to the customer; analytics counts use the same status buckets as the lists; reopen shows in both customer and staff views (customer sees only the status line) | Consistent. Sample data in Module 5 agrees with Module 3 (125 tickets, references). |
| **Privacy**: customers never see internal notes, assignee, staff names, priority/category history; staff see customer name and email (DEC-104); ineligible lookups give one generic failure; deactivated users get identical failures | Consistent across modules. |

## 3. Findings

Severity: blocker (cannot proceed), major (journey wrong or misleading, or a contradiction a builder could build wrongly), minor (clarity or consistency), nit (wording).

| # | Location | Severity | Finding | Recommended fix | Resolution | Status |
|---|---|---|---|---|---|---|
| F-01 | module-4 D09 helper; D01 step 1 | major | The D09 helper says "for example opening hours", which implies customers will see the text. DEC-115 says it is stored only and the helper must promise nothing. The checklist (US-003) also tells the owner to "save your support information" for a field no one reads. | Helper text replaced (DEC-123): "Optional notes about your support. Saved with your organization settings. Not shown to customers in this version." Checklist wording stays (approved story). User question Q-096 (non-blocking). | DEC-123 | Resolved in decision, Designer to apply |
| F-02 | module-3 6.5, 6.6; C06; US-059 | major | Staff can close a resolved ticket immediately. The rating panel shows only while a ticket is resolved, so a quick close means the customer can never rate (CUST-07, ANA-06 are P0). Neither the Close dialog nor the Status card warns of this. | Copy fix (DEC-122): Close dialog adds "If the customer has not rated it yet, they can no longer rate it."; resolved helper adds "Closing the ticket ends both." Rule question to user as Q-095 (default: unchanged). | DEC-122, Q-095 | Copy decided, rule open (non-blocking) |
| F-03 | several files (list in the fix) | major | Module files and shared docs contradict decisions or each other, so a Phase 5 or 6 reader could build the wrong thing. (a) Bell dropdown: 5 latest in module-3 8.1, IA, inventory and wireframes, but "10 latest" in design-system.md (staff bell row), the DEC-103 log row and module-5 section 12; (b) module-3 D11 and section 11 still say there is no "mark all" (true only for the dropdown, DEC-114), module-3 ASM-031 says priority and category are not in history (superseded by DEC-105); (c) module-4 section 13 still lists member search and status filters (Q-087) and restoring an archived article (Q-086) as "not included", and section 15 says the source chip disappears when an article is deleted (superseded by DEC-110 and DEC-118); (d) staff AI tab: DEC-113 and DEC-118 mention a staff placeholder chip, but G04 shows no sources (module-3 6.2); (e) screen-inventory: totals say 41 and 50 in different places, the "all 70 stories" index lacks US-071, "open questions: Q-080" is already decided (DEC-102); (f) module-3 cites design-system v0.4, modules 4 and 5 cite v0.6. | Designer fixes each statement to match the decisions. DEC-121 settles (a) as 5 latest everywhere. DEC-124 settles (d): placeholder applies in C02 only. No behaviour change. | DEC-121, DEC-124 | Open, Designer |
| F-04 | copy keys, wireframes Module 2, module-3, module-4 | minor | Same key, different text: CAT_EMPTY is "Choose a category." in Module 2 and "Enter a category name (1 to 50 characters)." in Module 4; Module 3 uses CATEGORY_REQUIRED for the Module 2 text; DESC_EMPTY differs between customer and staff forms. A shared i18n table would collide. | Rename per DEC-121(3): CATEGORY_REQUIRED, CATNAME_EMPTY, DESC_EMPTY_CUSTOMER, DESC_EMPTY_STAFF. | DEC-121 | Open, Designer |
| F-05 | G09, N01-S vs customer N01 | minor | Staff rows say "Mark read", customer rows say "Mark as read". | "Mark as read" everywhere (DEC-121(2)). | DEC-121 | Open, Designer |
| F-06 | module-3 8.1 wireframe | nit | The sample list is not in newest-first order (11:40 above 14:05) although the text says newest first. | Reorder the sample to match module-5 3.1. | | Open, Designer |
| F-07 | module-5 6.1 | nit | Comment "reversible by nothing but harmless" is unclear; NOTIF_ALL_READ is used but missing from the 3.3 key table. | Reword ("Marking as read is not destructive and is not undone") and add the key. | | Open, Designer |
| F-08 | module-4 D01, D09 | minor | The portal address card with Copy has no story except US-002 AC1 (shown at creation). It is useful (customers cannot find the portal otherwise, CUST-01) and carries no new data. | Kept (DEC-125). BA adds a traceability note under US-003 or US-011. | DEC-125 | Resolved in decision, BA note open |
| F-09 | module-3 D14, NA_TICKET | nit | NA_TICKET says "It may have been assigned to someone else" when an agent follows a notification to a ticket now held by another agent. The text is hedged and the agent already knows the ticket exists from the notification, so BR-047 is not breached. | Accept. Tech Lead: the API should answer a fresh request for a never-accessible ticket exactly like a missing one (A17). | | Accepted |
| F-10 | staff views | nit | G04 must render chat messages added after escalation (US-024 AC7) as normal customer messages and apply T-04 and NOT-06 the same way as a ticket reply. Module 3 does not say this. | BA/QA confirm in the test plan; no design change. | | Open, BA/QA |

Counts: F-01 to F-03 major; F-04, F-05, F-08 minor; F-06, F-07, F-09, F-10 nit; no blocker (10 findings).

## 4. Open product questions and observations

| Item | Type | Status |
|---|---|---|
| Q-095 Allow rating after close, or leave as approved with a warning? | Scope, user | Open, non-blocking, default (a) keep as approved |
| Q-096 Show "support information" to customers? | Scope, user | Open, non-blocking, default (a) keep deferred |
| Resolved tickets are never auto-closed and are hidden from the agent default view (ASM-034). Over time, resolved tickets may pile up. No story asks for auto-close or a "resolved awaiting close" cue. | Observation | No action for MVP; revisit in the retrospective |
| No notification to the customer on resolve or on a status change (Q-031 (b), RSK-049) | Accepted by user | No action |
| Module 1 items still awaiting verification in Phase 5: return-path allow-list (F-16), throttle retry period (F-14), own verified flag (F-10 of Module 1) | Tech Lead | Carried over |

No escalation needed for security, privacy or cost: the design adds no paid service, no new data category and no new cross-tenant read path.

## 5. Notes for other roles
- **UI/UX Designer:** fix F-03 to F-07 and apply DEC-121 to DEC-124 in one pass (module-3, module-4, module-5, wireframes Module 2, design-system, screen-inventory).
- **BA:** DEC-125 trace; F-10 confirmation; US-071 into the inventory index with the Designer.
- **Tech Lead (Phase 5):** F-09 API behaviour; carried-over Module 1 items.
- **Coordinator:** log mvp-scope drift (section 1) in change-log.md; PM bumps mvp-scope.md to 1.1 on instruction.

## Verdict
**APPROVE WITH CHANGES.** No blocker. The design covers every MVP item, adds nothing without a recorded decision, and the owner, admin, agent and customer journeys hang together. Three majors (F-01 misleading helper text, F-02 rating lost on quick close, F-03 contradictory statements across files) must be fixed by the Designer before the Phase 4 gate is presented. They are copy and document fixes, none changes behaviour or scope. Q-095 and Q-096 are non-blocking user choices with defaults applied.

Counts: blocker 0, major 3, minor 3, nit 4 (10 findings).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial final review | Product Manager |
