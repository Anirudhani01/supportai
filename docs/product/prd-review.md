---
title: PRD Review — SupportAI PRD v1.0
owner: Product Manager
status: Approved
version: 1.0
last_updated: 2026-12-25
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021)
source_refs: [PRD §1-§22, Q-001..Q-043, RSK-001..RSK-019]
---

# PRD Review — SupportAI PRD v1.0

## Purpose
Full findings review of the frozen PRD baseline (`docs/product/source/SupportAI_PRD_v1.0.md`) using the `requirement-analysis` checks: traceable, unambiguous, testable, consistent (priority vs scope vs §16.2 vs §8 vs §12), complete, feasible under the zero-cost constraint (§9.4), no invention. The PRD is not edited; resolutions are carried by the final PRD after the user answers `decision-brief.md`.

## Content

### How to read this
- Type: gap / conflict / ambiguity / untestable / risk.
- Blocking = Y means the item changes MVP scope, priorities, or the PRD's functional text and must be answered before the PRD is finalized (decision-brief group A). N = can be resolved in Phase 2/3/4 without changing scope (group B, or a note for BA/Architect).
- "Existing" = already logged by the Coordinator (Q-001..Q-022, RSK-001..RSK-013); verified against the PRD by the PM. New items are Q-023..Q-043 and RSK-014..RSK-019.
- Verification result: all 22 existing questions are confirmed as real findings. None was found to be invalid.

### A. PRD §20 open decisions (verified)
| ID | PRD ref | Type | Finding | Proposed question | Blocking? |
|---|---|---|---|---|---|
| F-001 | §20.1; §1 header; CUST-01 | gap | Customer access model undecided (accounts vs public portal). Drives auth, data model (`conversations.customer_membership_id` assumes a membership), and every customer journey. | Q-001 (existing) | Y |
| F-002 | §20.2; ORG-01; §6.1 | gap | Tenant onboarding self-service vs admin-created undecided. | Q-002 (existing) | Y |
| F-003 | §20.3; ORG-04 | gap | Agent invitation method undecided. | Q-003 (existing) | Y |
| F-004 | §20.4; TKT-04 | gap | Manual vs automatic assignment undecided. | Q-004 (existing) | Y |
| F-005 | §20.5; KB-03 | gap | File types and size limit undecided. | Q-005 (existing) | Y |
| F-006 | §20.6; CUST-01 | gap | Portal URL scheme undecided. | Q-006 (existing) | Y |
| F-007 | §20.7; AUTH-03, AUTH-07; §7.1 note | gap | Auth token strategy undecided; PRD says finalize before frontend work. Technology choice, so Architect-owned. | Q-007 (existing) | N |
| F-008 | §20.8; §12.2; §15.2 | gap | Retention/deletion undefined; required before real data. | Q-008 (existing) | N (depends on Q-020) |

### B. Conflicts and gaps logged at intake (verified)
| ID | PRD ref | Type | Finding | Proposed question | Blocking? |
|---|---|---|---|---|---|
| F-009 | §5.3 (agents access "teams they are authorized to serve"); §12.1 `tickets.team_id`; §8.3, §8.4 vs ORG-06 (P1) | conflict | MVP permission rule depends on teams, but teams are P1. | Q-009 (existing) | Y |
| F-010 | §4.1(10); §6.3 step 8; §16.2; §18 Phase 6; §8.2 vs CUST-07 (P1) | conflict | Feedback is in MVP scope text, success criteria and roadmap but P1 in the requirement table. | Q-010 (existing) | Y |
| F-011 | §16.2 "basic ticket and AI metrics" vs ANA-01 (P0 ticket-only), ANA-05 (P1); AI-08 (P1) vs `ai_usage_logs` in §12.1 | conflict | MVP success requires AI metrics that no P0 requirement delivers. | Q-011 (existing) | Y |
| F-012 | §8.1 "Forgot/reset password" vs AUTH-08 (P1) | conflict | Screen listed but requirement is P1; also no P0 email delivery to support it. | Q-012 (existing) | Y |
| F-013 | §6.1 step 6; ORG-04 (P0) vs NOT-04/AUTH-09 (P1 email) | gap | Invited agents need credentials but email is P1. | Q-013 (existing) | Y |
| F-014 | Header "customer-provided API access" vs §9.4 "user's existing API key"; §9.5 single `GEMINI_API_KEY` | ambiguity | Platform key vs per-tenant key unclear. | Q-014 (existing) | Y |
| F-015 | §7.9 note; §16.1 AI containment | gap | "Explicitly marked resolved" — nobody/nothing defined to mark it. | Q-015 (existing) | Y |
| F-016 | §7.6 "reopened according to organization policy" | ambiguity | No org-policy settings exist in MVP; window and who can reopen unspecified. | Q-016 (existing) | Y |
| F-017 | §13.5 `SUP-000123`; TKT-02; §12.1 `ticket_number` | ambiguity | Sequence scope (per tenant/global) and prefix configurability unspecified. | Q-017 (existing) | N |
| F-018 | §3 Persona D; §5.2; AUD-04 (P1) | gap | Operator role has no P0 requirement, bootstrap, or UI; `organizations.status` values and who changes them undefined. | Q-018 (existing) | Y |
| F-019 | TKT-01 | gap | Agent-created ticket for customer without account undefined (depends on Q-001). | Q-019 (existing) | Y |
| F-020 | whole PRD; §9.4 "do not store customer data in untrusted public demo" | gap | Project purpose unstated; changes privacy/legal depth. | Q-020 (existing) | Y |
| F-021 | §9.4; §16.2 (local run only) vs §18 Phase 7/Milestone 5 (deployment) | conflict | Free-tier deployment is both optional and a roadmap deliverable. | Q-021 (existing) | Y |
| F-022 | §4.2 (languages post-MVP); AI-12 (P2) | gap | MVP language never stated explicitly. | Q-022 (existing) | Y |

### C. New findings
| ID | PRD ref | Type | Finding | Proposed question | Blocking? |
|---|---|---|---|---|---|
| F-023 | §6.1 step 2 "registers and verifies their account" vs AUTH-09 (P1, requires free email delivery) | conflict | Onboarding journey assumes verification that is not MVP. | Q-042 | Y |
| F-024 | CUST-01..06; §5.2; §6.2 step 1; §8.1 | gap | No journey for how a customer obtains an account/membership in a tenant (Sign up screen is org-owner oriented). Open registration also creates spam/quota-abuse risk. | Q-023 | Y |
| F-025 | §5.1 ("UI may guide a user into one active organization"); ORG-07 (P1) vs §8.1 "Workspace selection", §18 Milestone 2 "active organization selection" | conflict | Workspace selection is P1 but listed as MVP screen/milestone. A global user can hold memberships in several orgs (e.g., owner in A, customer in B). | Q-024 | N |
| F-026 | §5.2; ORG-03, ORG-05; §6.1 | gap | "Owner" vs "admin" permission differences undefined; multiple owners, ownership transfer, last-owner protection, and one-role-per-membership not stated (only creation is protected, §6.1 AC). | Q-025 | N |
| F-027 | §7.6 "Suggested statuses" and "transitions should be validated" | ambiguity | Statuses are "suggested", transitions/actors undefined, `assigned` vs assignee field redundancy, who sets `closed` unclear. | Q-026 | N |
| F-028 | TKT-03; KB-02 | gap | Category required on tickets and articles but no list or owner of the list exists; no category screen in §8.4. | Q-027 | N |
| F-029 | TKT-03; §13.5 example | gap | Priority default and who may set priority at creation (customer vs agent) undefined. | Q-027 | N |
| F-030 | §6.3 AC "at most one active ticket for the same escalation event" | ambiguity | "Escalation event" undefined; ER (§12.3) allows many conversations per ticket but one ticket per conversation. | Q-028 | N |
| F-031 | §6.3 step 2 "required details"; §12.1 `conversations.status` | gap | Which details are required is unspecified (AI-10 summarising is P1); conversation status values and lifecycle (open/closed/escalated/resolved) undefined; "resume" rules (§6.2 step 2) undefined. | Q-028 | N |
| F-032 | §16.1 AI containment, escalation rate | ambiguity | "Eligible conversations" and "conversations requiring support" undefined. | Q-029 | Y |
| F-033 | ANA-01; §16.1 backlog | gap | Dashboard lists total/open/in-progress/resolved but statuses are six; buckets for `assigned`, `waiting_for_customer`, `closed` undefined. Naming collision: status `open` vs "open tickets". | Q-029 | Y |
| F-034 | §16.1; ANA-02 (P1) | gap | No time range for any KPI; date filter is P1; time zone for range boundaries undefined. | Q-029 | Y |
| F-035 | §16.1 first response time, resolution time | ambiguity | "First public agent response" (exclude AI and internal notes?), wall-clock vs business hours (post-MVP §4.2), and reopen treatment undefined. | Q-029 | Y |
| F-036 | CUST-07; §16.1 customer satisfaction; §12.1 `feedback.rating` | gap | Rating scale undefined; feedback links only to tickets, so AI-only conversations cannot be rated. | Q-030 | N |
| F-037 | NOT-01, NOT-02; §6.3 step 7; §6.4 step 7 | gap | Only assignment and public-reply-to-customer notifications exist. No notification to an agent when the customer replies, nor to admins/agents when a new unassigned ticket arrives, nor to customers on status change. Without email, nobody is alerted outside the app. | Q-031 | Y |
| F-038 | §14.4 (six escalation triggers) vs AI-05/06/07 (P0) | gap | Three triggers (complaint/sensitive account matter; unauthorized action; model indicates unreliable) map to no requirement ID and are hard to detect deterministically. Provider failure: auto-create ticket vs offer escalation is ambiguous (§14.4 vs §15.3). | Q-032 | Y |
| F-039 | §6.2 AC; §14.2 steps 5, 8; §14.3 | untestable | "Does not claim unsupported facts", "adequate evidence", "similarity threshold", "top relevant chunks", chunk size/overlap have no measurable criteria or values. | Q-033 | N |
| F-040 | §15.3 p95 < 500 ms "modest test load"; §6.2 step 4, §15.1 rate limits | untestable | Load profile and rate-limit values undefined. | Q-034 | N |
| F-041 | §15.2 "clear notice"; "unnecessary personal data" | ambiguity | Notice wording/placement, consent, and what counts as unnecessary data sent to Gemini undefined. | Q-035 | N |
| F-042 | KB-01 (archive) vs KB-07 and §14.3 (deleted); §14.1 step 8 (index, then publish) vs §13.3 (publish and index); KB-08 (P1 preview) vs §6.5 step 7 (admin reviews) | conflict | Deletion semantics, when indexing occurs, whether the original uploaded file is kept, and preview-before-publish are inconsistent. | Q-036 | N |
| F-043 | KB-03 "text and PDF"; §20.5 "PDF and TXT"; §9.3 "pypdf / python-docx as needed" | conflict | DOCX appears in tooling but not in requirements; scanned PDFs/OCR unaddressed. | Q-005 (existing) | Y |
| F-044 | ORG-05 | gap | Effect of deactivating an agent (open assigned tickets) or a customer undefined. | Q-037 | N |
| F-045 | §8.4 Audit log, AI assistant settings, Team management; §8.2 Feedback form; §8.1 | conflict | Screens exist for requirements that are P1 (AI-09, ORG-06, CUST-07) or absent (audit log viewing; AUD-01/02 only require recording). | Q-038 (plus Q-009, Q-010) | Y |
| F-046 | ORG-03; §6.1 step 5 | ambiguity | "Support details"/"basic support information" fields undefined. | Q-039 | N |
| F-047 | §8.5; §15.4 | untestable | "Accessible", "responsive", "contrast" with no standard or browser/device baseline. | Q-040 | N |
| F-048 | §16.1 | gap | KPIs have no target values; unclear whether any success threshold applies. | Q-041 | N |
| F-049 | TKT-04 (admins assign); §6.4 step 5 "if permitted"; §8.3 "team/unassigned queue" | gap | Can agents claim/self-assign unassigned tickets? Who can see the unassigned queue without teams? | Q-043 | Y |
| F-050 | §13.2 feedback endpoint; §13.4 analytics/tickets and /agents endpoints | conflict | API tables carry no priority; they include endpoints for P1 features (feedback, ANA-03/04). | resolved via Q-010/Q-011 | N |
| F-051 | §13 vs requirements | gap | Endpoints missing for: profile update (AUTH-05), conversation resolve (Q-015), audit log, teams, article unpublish/archive/delete, categories, customer registration, invitations, notification unread count. | Note for BA/Tech Lead (Phase 2/5); no user question | N |
| F-052 | §12.1 vs requirements | gap | No entities for: uploaded source document, categories, invitations/credential issuance, refresh sessions, org settings/support details, AI settings, conversation feedback/resolved marker. | Note for Architect (Phase 3) | N |
| F-053 | §7.7; §12.1 `ticket_messages` vs `messages` | ambiguity | "Conversation" used for AI chat and for human thread; MSG-01 vs two message tables; agent visibility of prior AI transcript is implied (§6.3 step 5) but not stated. | Note for BA/Architect | N |
| F-054 | TKT-09 | ambiguity | Searchable fields, sortable fields, default page size undefined. | BA to specify | N |
| F-055 | TKT-05; §6.4 step 5 | ambiguity | "Permitted fields/ permitted memberships" — no permission matrix. | BA permission matrix (Phase 2) | N |
| F-056 | AUTH-01/02; §9.5 `ACCESS_TOKEN_EXPIRE_MINUTES=15` example | gap | Password policy, lockout, refresh lifetime, session duration unspecified. | Q-042 | N |
| F-057 | AUTH-03, AUTH-07, §13.1 `/auth/refresh` "if refresh-token flow is used" | ambiguity | Token design conditional; the PRD §7.1 security note prefers HttpOnly/SameSite cookies. | Q-007 (existing) | N |
| F-058 | ORG-02 | gap | Slug format, reserved words, case rules, and changeability (URLs break) unspecified. | BA to specify; confirm in Q-006 | N |
| F-059 | §6.1 AC "clearly indicates incomplete setup steps" | untestable | Which steps are required for "ready" is undefined. | BA to enumerate steps | N |
| F-060 | §16.2 "Core workflows have automated tests" | untestable | "Core workflows" and required coverage unspecified. | Proposed fix: BA/QA define as journeys §6.1-6.5 plus §17.3 checks | N |
| F-061 | §18 Phase numbers 0-8 vs project lifecycle phases 0-9 | ambiguity | Name collision between PRD phases and our lifecycle phases; PRD phases (8) and milestones (5) have no mapping; PRD gives no durations ("one developer part-time"). | Resolved by roadmap.md mapping (ASM-002) | N |
| F-062 | §18 Milestone 5 (tests, security review at the end) vs §21 DoD and §17 | conflict | Plan defers tests and tenant-isolation review to the end; DoD requires them per feature. | RSK-017; roadmap applies DoD per story | N |
| F-063 | §4.2 "Data export, retention controls" post-MVP vs §15.2, §12.2, §20.8 | conflict | Retention is both post-MVP and required before real data. | Q-008 (existing) | N |
| F-064 | §6.3 step 4 "assigned according to configured rules" | conflict | No rules are configurable in MVP if assignment is manual. | Q-004 (existing) | Y |
| F-065 | §6.2 step 5 "identifies whether the query is suitable for retrieval" | ambiguity | Mechanism undefined; an extra LLM call would consume quota (RSK-003). | Architect (Phase 3) | N |
| F-066 | §14.1 step 4 "irrelevant boilerplate" | ambiguity | Undefined normalisation rules. | Architect/BA | N |
| F-067 | §9.5 `GEMINI_MODEL=configure_a_supported_model_name`; §9.5 DB URL has a stray space | gap | Model not named; the stray space is self-flagged by the PRD. | Architect ADR; informational | N |
| F-068 | §3 Persona D; AUD-05 | gap | "Unless specifically authorized" — authorization process for operator access to tenant content undefined. | Q-018 (existing) | N |
| F-069 | §5.2 Customer; §12.2 global `users` | risk | Same email can exist across tenants; registration/login can reveal whether an email exists elsewhere. | Architect (Phase 3); RSK-001 related | N |
| F-070 | §7.7; §9.1; §6.2 step 2 | gap | Rules to "resume" a conversation (one active per customer? history shown?) undefined. | Q-028 | N |
| F-071 | §14.5; §9.4 | risk | Gemini free-tier data-handling terms must be verified before real data; RSK-009 is generic. | RSK-016; ASM validation | N |
| F-072 | §9.3 embedding `all-MiniLM-L6-v2`; §4.2 language | risk | Model suitability for non-English content must be verified if Q-022 changes. | Q-022; Architect | N |
| F-073 | AUD-01 vs TKT-08 | ambiguity | Ticket status/assignment changes are recorded twice (`ticket_history`, `audit_logs`); relationship undefined. | Architect/BA | N |
| F-074 | §6.4 step 3 "customer details" | ambiguity | Which customer fields are visible to agents undefined (`users` holds name, email only). | BA | N |
| F-075 | §7.2 ORG-05 "change permitted memberships" | ambiguity | Which role changes are "permitted" and by whom undefined. | Q-025 | N |

## Summary
- 75 findings: 22 verified from the intake list (F-001..F-022), 53 new or sharpened.
- Blocking (decision-brief group A): F-001..F-006, F-009..F-016, F-018..F-024, F-032..F-035, F-037, F-038, F-043, F-045, F-049, F-064.
- No existing Q or RSK was found invalid or duplicated. New questions Q-023..Q-043 and risks RSK-014..RSK-019 are logged in `docs/governance/`.

## Assumptions (ASM-IDs)
ASM-001, ASM-002 (see `docs/governance/assumptions.md`).

## Risks (RSK-IDs)
RSK-008, RSK-013 (existing); RSK-014..RSK-019 (new).

## Open questions (Q-IDs)
Q-001..Q-043. Recommendations are in `decision-brief.md`.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-25 | Initial draft | Product Manager |
| 0.2 | 2026-12-25 | Status In Review. Findings text unchanged; resolutions of group A findings are carried by PRD v1.1 (DEC-016, DEC-018); new questions Q-045..Q-048 are in decision-brief.md | Product Manager |
| 1.0 | 2026-12-25 | Status Approved (DEC-021). Findings text unchanged (F-012 forgot/reset password screen conflict is now resolved by DEC-023: AUTH-08 is P0 and the screen is in the MVP). Q-045..Q-048 answered (DEC-019); new Q-049 and RSK-021, RSK-022 recorded in the governance logs | Product Manager |
