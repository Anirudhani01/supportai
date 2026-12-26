---
title: Traceability Matrix
owner: Business Analyst
status: Approved
version: 1.8
last_updated: 2026-12-26
reviewed_by: Product Manager; Project Coordinator
approved_by: User, 2026-12-26 (DEC-035); v1.8 change under DEC-036 (owner authority), DEC-126, DEC-140, CHG-014; v1.7 change: "Design screen" column filled from the Phase 4 design (DEC-036 owner authority, CHG-013, docs/reviews/phase-4-ba-final-review.md); v1.6 change: user decision DEC-110 and DEC-111 under DEC-036 (owner authority), CHG-012; v1.1 change approved under DEC-057/DEC-058 and DEC-036 (owner authority), CHG-004; v1.2 change under DEC-036 (owner authority) applying user decision DEC-073, CHG-008; v1.3 change under DEC-036 (owner authority), DEC-092, CHG-009
source_refs: [DEC-073, DEC-057, DEC-058, DEC-059, DEC-060, DEC-061, PRD v1.1 §5-§8, §15-§17, mvp-scope.md@1.0, user-stories.md, business-rules.md, nfr.md, permission-matrix.md, DEC-024, DEC-025, DEC-027, DEC-028, DEC-030, DEC-031, DEC-032, DEC-033, DEC-034, DEC-035, screen-inventory.md@0.7, wireframes.md, module-3-agent-workspace.md@0.4, module-4-admin.md@0.2, module-5-analytics-notifications.md@0.2]
---

# Traceability Matrix

## Purpose
Maps every PRD v1.1 requirement ID to its user stories, acceptance criteria, business rules, NFRs and open questions. The "Design screen" column (filled in v1.7 from the Phase 4 design, screen IDs of `screen-inventory.md`) names the screens that carry the requirement. "n/a (system)" means the requirement is backend behaviour with no screen of its own, as stated in the inventory; it is not a gap. The columns "API endpoint" and "Test case" are reserved for Phase 5 (API contract, test cases) and Phase 7 and are empty on purpose. The "Open Q" column lists only questions that are still open; "none" means every question for that item is answered (DEC-030 to DEC-033).

Notation: "US-007 AC1-3" = acceptance criteria 1 to 3 of US-007. Screen IDs: A = authentication and onboarding, C = customer portal, G = agent workspace, D = admin, N = analytics and notifications.

## Content

### 1. P0 requirements (in MVP scope)
| PRD ID | Requirement (short) | Stories and ACs | BR | NFR | Open Q | Design screen | API endpoint | Test case |
|---|---|---|---|---|---|---|---|---|
| AUTH-01 | Register and log in securely (owner, customer, agent by invite) | US-001 AC1-11; US-004 AC1-6; US-007 AC1; US-018 AC1; US-019 AC1; US-067 | BR-020, 021, 022, 028, 141, 146, 158, 159, 162 | NFR-090, 091, 099, 100, 080, 081, 108, 109, 110 | Q-034 (values) | A02, A04, A05, A08, A09, A11, A12, A17 | | |
| AUTH-02 | Passwords hashed (Argon2id or suitable) | US-001 AC3; US-004 AC6; US-010 AC8 | BR-027 | NFR-002, 102 | none | n/a (system); password inputs on A02, A08, A11, A15, A16 | | |
| AUTH-03 | Access tokens issued and validated | US-004 AC1, AC5 | BR-029 | NFR-003, 092, 093 | Q-007 | n/a (system); expiry surfaces as A17 session-expired notice on A04 | | |
| AUTH-04 | Protected routes require authentication | US-006 AC1, AC4; US-005 AC2 | BR-003 | NFR-004 | none | A17, A04 | | |
| AUTH-05 | View and update permitted profile fields (name; change password with current password) | US-010 AC1-8 | BR-030 | NFR-090, 101 | none | A16 | | |
| AUTH-06 | Organization memberships and roles | US-006 AC2-5; US-013 AC1-4; US-004 AC7-8; US-014 AC1-6 | BR-004, 005, 006, 007, 008, 032 | NFR-004 | none | A04, A05, G06, D03, D10 | | |
| AUTH-07 | Logout, invalidate or rotate refresh credentials | US-005 AC1-2 | BR-029 | NFR-003 | Q-007 | G06 user menu (Log out), A04 | | |
| AUTH-08 | Self-service password reset by email | US-008 AC1-5; US-009 AC1-7 | BR-025, 026, 159 | NFR-061, 095, 096, 097, 098, 109 | none | A14, A15 | | |
| AUTH-11 | Agent opens one-time invite link, verifies the invited email with a code, sets own password | US-007 AC1-8 (incl. AC1a-1g); US-012 AC1-2, AC7-16; US-068 AC1-16 | BR-023, 024, 140, 143, 144, 148, 149, 150, 156, 157, 159, 160, 161 | NFR-094, 080, 083, 086, 107, 061, 109 | Q-034 (code values) | A11, A12, A13, D04 | | |
| ORG-01 | Owner creates organization | US-002 AC1, AC3, AC6, AC8 | BR-008, BR-010 | none | none | A03, A05 | | |
| ORG-02 | Unique, immutable workspace identifier in portal URL (3-40 chars, lowercase letters, digits, hyphens) | US-002 AC1, AC2, AC4, AC5; US-011 AC4; US-017 AC1-2 | BR-011 | none | none | A03, D09 (read-only), D01 (read-only address with Copy, kept by DEC-125, backed by US-002 AC1 and CUST-01), A06, A07 | | |
| ORG-03 | Update organization profile and support details | US-011 AC1-5; US-003 AC1-5, AC2a | BR-012, 013, 162 | NFR-110 | none | D09, D01 | | |
| ORG-04 | Create agent accounts and issue one-time invite link | US-012 AC1-17; US-068 | BR-023, 024, 143, 144, 148, 149, 150, 156, 157, 159, 160, 161, 162 | NFR-094, 086, 107, 109, 110 | none | D03, D04, D12 | | |
| ORG-05 | Activate, deactivate, change memberships (owner-only role changes; admin manages agents and customers) | US-013 (AC5 member-list name, DEC-060; AC6-9 search and status filter, DEC-110); US-014; US-015; US-016 | BR-004, 006, 031, 032, 093, 161, 169 | none | none | D03, D10, D11 | | |
| CUST-01 | Customers reach the right portal `/w/{workspace-name}` | US-017 AC1-5; US-019 AC1 | BR-007, 011, 141 | none | none | A06, A07, A09, C01 | | |
| CUST-02 | Start and continue conversations | US-020 AC1-4; US-021 AC8 (chat message limit) | BR-061, 076, 162 | NFR-110 | none | C02 | | |
| CUST-03 | Customers create tickets (category required, default priority medium) | US-034 AC1-8 | BR-044, 051, 056, 162 | NFR-034, 110 | none | C04, C03 | | |
| CUST-04 | Customers list and view only their own tickets | US-037 AC1, AC3, AC4, AC6 (customer-visible activity time, DEC-140) | BR-047, 172 | none | none | C05, C06, A17 | | |
| CUST-05 | Customers see public replies and status | US-037 AC2, AC5; US-050 AC1 | BR-049, 060 | NFR-016 | none | C06 | | |
| CUST-06 | Customers request human support | US-024 AC1-7 | BR-074, 075 | none | none | C02, C03 | | |
| CUST-07 | Customers rate a resolved support experience (1-5 stars, optional comment, one per ticket, not on closed) | US-059 AC1-8 | BR-100, 162 | NFR-110 | none | C07 (on C06) | | |
| CUST-09 | Customer self-registration (rate limited; existing email creates nothing; existing holder uses "Join this workspace"; customers never invited) | US-018 AC1-14; US-019 AC2, AC6; US-067 AC1-13 | BR-021, 022, 141, 142, 146, 147, 151 to 156, 158, 159, 162 | NFR-090, 100, 081, 082, 085, 103 to 106, 108, 109, 110 | Q-034 (values) | A08, A09, A10, A06 | | |
| AI-01 | Published KB is the source of truth | US-021 AC1-3, AC9 (deleted source, DEC-126); US-033 AC1-4 | BR-070, 171 | none | Q-033 | C02 (sources, "Source no longer available"); retrieval itself n/a (system) | | |
| AI-02 | Tenant-scoped retrieval | US-021 AC2; US-033 AC1-4 | BR-070 | NFR-005 | none | n/a (system) | | |
| AI-03 | Retrieved context sent to Gemini, platform key | US-021 AC1, AC6 | BR-070 | NFR-036 | none | n/a (system); external-AI notice on C02 (US-027) | | |
| AI-04 | Store conversation messages and response metadata | US-021 AC4; US-020 AC1 | BR-078 | none | none | n/a (system); transcript on C02, staff AI tab on G04 | | |
| AI-05 | Human escalation on request | US-024 AC1-7 | BR-074, 075 | none | none | C02, C03 | | |
| AI-06 | Escalate or decline when evidence is insufficient | US-022 AC1-4 | BR-071, 073 | none | Q-033 | C02 (no-evidence card), C03 | | |
| AI-07 | Provider errors handled; ticket offered, not auto-created | US-023 AC1-5 | BR-072 | NFR-034, 036, 044 | none | C02 (failure card), C03 | | |
| AI-13 | Customer confirms "This answered my question." | US-025 AC1-6 | BR-076 | none | none | C02 | | |
| KB-01 | Create, edit, publish, unpublish, archive, delete articles (draft first; index on publish) | US-028 AC1-7; US-029 AC1-7 (AC5-7 restore as draft, DEC-110); US-032 AC1-4; US-071 AC1-5 (article search and status filter, DEC-110) | BR-080, 162, 168, 169 | NFR-110 | none | D05, D06, D13 | | |
| KB-02 | Articles can be categorized (optional category from the organization's list) | US-028 AC1, AC6; US-069 | BR-082, 056 | none | none | D06, D08, D14 | | |
| KB-03 | Ingest PDF and TXT, 5 MB, text-based PDFs only; draft article, original not kept | US-030 AC1-8 | BR-081, 084 | NFR-009 | Q-034 | D07, D06 | | |
| KB-04 | Split documents into chunks | US-031 AC1 | BR-083 | none | Q-033 | n/a (system); Indexing state on D05, D06 | | |
| KB-05 | Embeddings stored in pgvector | US-031 AC1, AC4 | BR-083 | NFR-071 | none | n/a (system); failure shown on D05, D06 | | |
| KB-06 | Retrieval filtered by organization and publication state | US-033 AC1-4; US-029 AC1-2 | BR-070 | NFR-005 | none | n/a (system); article state pills on D05, D06 | | |
| KB-07 | Update or delete re-indexes chunks | US-031 AC2-3, AC6; US-032 AC1-2 | BR-080 | none | none | D06 (edit warning, Indexing, Not live), D05, D13 | | |
| TKT-01 | Customers and any staff create tickets (existing customers only) | US-034; US-035 AC1-11 | BR-044, 053, 162, 165, 166 | NFR-110 | none | C04, C03, G05 | | |
| TKT-02 | Unique human-readable ticket reference (per-organization sequence, fixed prefix) | US-036 AC1-4 | BR-050 | none | none | all ticket screens (C05, C06, G01 to G04, D02, G09, N01) | | |
| TKT-03 | Subject, description, category (required), priority (default medium), status | US-034 AC1; US-044 AC1-5; US-069 | BR-040, 051, 056 | none | none | C04, C03, G05, G04 (Details card) | | |
| TKT-04 | Admins assign and reassign any ticket | US-041 AC1-5 | BR-045 | none | none | G07, G04, D02 | | |
| TKT-05 | Agents update permitted ticket fields | US-043 AC1-9; US-044 AC1-5 | BR-041, 048 | none | none | G04 (Status and Details cards) | | |
| TKT-06 | Public replies | US-049 AC1-9 | BR-060, 061, 054, 167 | none | none | G04 (composer), C06 | | |
| TKT-07 | Private internal notes | US-051 AC1-6; US-052 | BR-060, 054 | NFR-016 | none | G04 (composer note mode); never on C06 | | |
| TKT-08 | Status, assignment, priority and category changes recorded in history (priority and category: DEC-105) | US-047 AC1-4 (incl. AC1a); US-041 AC1-2; US-042 AC1; US-063 | BR-049 | NFR-011 | none | G04 (History tab); C06 (status lines only) | | |
| TKT-09 | Search, filter, sort, paginate | US-038; US-039; US-040 AC1-6 | BR-047, 052 | NFR-031 | Q-034 (page size) | G01, G02, G03, D02, C05 | | |
| TKT-10 | Ticket linked to AI conversation | US-024 AC1; US-048 AC1-4 | BR-063, 075 | none | none | G04 (AI conversation tab), C03, C06 (View the conversation) | | |
| TKT-13 | Agents self-assign unassigned tickets | US-042 AC1-7 | BR-046 | none | none | G03, G04 | | |
| TKT-14 | Resolved may be reopened (action, not a status); closed is final; no window | US-045 AC1-8; US-046 AC1-4 | BR-042, 043, 093 | none | none | G04, G08 (staff); C06 (customer reopen) | | |
| MSG-01 | Messages stored persistently | US-049 AC1, AC7; US-050 AC1, AC7 | BR-061, 162 | NFR-110 | none | G04, C06 | | |
| MSG-02 | Public and internal message types distinct | US-049 AC1; US-051 AC1-4, AC7 | BR-060, 062, 162 | NFR-016, 110 | none | G04 (two composer modes) | | |
| MSG-03 | Message history paginated | US-053 AC1-4 | BR-061 | NFR-031 | Q-034 (page size) | G04, C06, C02 | | |
| MSG-04 | Customers see only public messages | US-052 AC1-4 | BR-060 | NFR-016 | none | C06 | | |
| NOT-01 | In-app notification on assignment | US-054 AC1-4 | BR-090 | none | none | G09, N01-S, N02 | | |
| NOT-02 | Customer notified on public reply | US-055 AC1-4 | BR-090 | none | none | N01-C, N02 | | |
| NOT-03 | Mark notifications read (incl. "Mark all as read" on N01 only, DEC-114) | US-058 AC1-7 | BR-092, 170 | none | none | N01-S, N01-C, N02, G09 | | |
| NOT-06 | Assignee notified on customer reply | US-056 AC1-3 | BR-090 | none | none | G09, N01-S | | |
| NOT-07 | Owners, admins and agents notified of new unassigned ticket (not the creator) | US-057 AC1-5 | BR-090, 091 | none | none | G09, N01-S | | |
| NOT-08 (new, DEC-034) | Owners, admins and agents notified in-app whenever a ticket returns to the unassigned queue (reopen to `open` when the previous assignee is unavailable, T-07; deactivation of the assignee, T-08) | US-070 AC1-7; US-015 AC2; US-045 AC1a, AC7; US-057 AC5 | BR-090, 091, 093 | none | none | G09, N01-S; D11 (consequence text) | | |
| ANA-01 | Dashboard: total, open, in-progress, resolved | US-060 AC1-6 | BR-110 | none | none | N03-A (with N03-P) | | |
| ANA-05 | AI-resolved vs human-escalated counts | US-061 AC1-7 | BR-076, 111 | none | none | N03-B (labels "Resolved by AI" and "Escalated to a human", DEC-116) | | |
| ANA-06 | Basic satisfaction chart | US-062 AC1-4 | BR-112 | none | none | N03-C | | |
| AUD-01 | Record ticket status and assignment changes | US-063 AC1-5 | BR-049, 120 | NFR-011 | none | n/a (system, no viewer in the MVP, Q-038); staff-visible subset is G04 History | | |
| AUD-02 | Record membership and role changes | US-064 AC1-4; US-012 AC5; US-014 AC1; US-015 AC5; US-016 AC5; US-067 AC8 | BR-120 | NFR-011 | none | n/a (system, no viewer in the MVP, Q-038) | | |

### 2. Rejected, guardrail and cross-cutting items
| PRD ref | Item | Stories and ACs | BR | NFR | Open Q | Design screen | API endpoint | Test case |
|---|---|---|---|---|---|---|---|---|
| AUTH-12 | Admin-initiated password reset (Rejected, DEC-023) | Negative criteria only: US-009 AC6; US-065 AC7 | BR-026 | NFR-015 | none | none by design (D03 offers no credential control, module-4 §13) | | |
| §5.2 Persona D, §5.3 | Platform operator separate from tenant roles; no operator UI (Q-018) | US-066 AC1-5 | BR-009 | none | none | none by design (no operator screen) | | |
| §5.3 | Backend authorization; customers see own records; internal notes protected; file downloads verified | US-006; US-052; US-065 | BR-003, 060 | NFR-004, 016, 017 | none | A17, C06, G04 | | |
| §5.4, §17.3 | Tenant isolation, cross-tenant tests for every resource (incl. categories) | US-065 AC1-10; US-033; US-018 AC4; US-069 AC7 | BR-001, 002, 004, 145 | NFR-005, 015, 082, 084 | none | A17 (generic page); otherwise n/a (system) | | |
| DEC-024, DEC-025, DEC-027 (CLAUDE.md guardrail) | Invitations and associations: no credential overwrite, email alone never authorizes association, enforced at API and database authorization layers | US-001 AC5-6; US-007 AC5, AC7-8; US-012 AC6-11; US-017 AC5; US-018 AC6-9; US-019 AC6; US-065 AC7-10; US-067; US-068 | BR-140 to BR-147, BR-151 to BR-155 | NFR-080 to NFR-085, NFR-103 to NFR-106 | none | A08, A10, A11, A12, A13, D04 | | |
| DEC-028, DEC-030 (Q-058), DEC-031 | Admin cannot activate an agent or choose its password; link alone never activates; invitee proves ownership of the invited email with a code; token properties; email scope is reset + invitation code only | US-007 AC1, 1a-1e; US-012 AC1, AC12; US-068 AC8 | BR-148 to BR-150, BR-157 | NFR-086, 094, 107, 061 | Q-034 (code values) | A11, A13, D04 (INVITE_NEXT text), D12 | | |
| DEC-032 | Customers never receive invitations; existing-email registration creates nothing; holder logs in and clicks "Join this workspace" | US-012 AC13; US-018 AC6, AC11; US-067 AC1 | BR-022, 142, 146, 156 | NFR-081 | none | A08, A10, D04 (role fixed to Agent) | | |
| DEC-057, DEC-059 | Verified-email flag: an existing account may accept an agent invitation only if its email is verified (set only by a successful invitation code or a password reset); unverified account must first verify by code sent to that email; squatting scenario blocked; no verification added to signup or customer registration | US-001 AC9-10; US-007 AC1f, AC5; US-009 AC7; US-012 AC1, AC6, AC14; US-018 AC13; US-068 AC2, AC10-14 | BR-020, 021, 024, 025, 143, 148 to 150, 157, 159 | NFR-086, 107, 109 | Q-034 (code values) | A12, A13 (verify-email step), D04 (identical outcome for new and existing email) | | |
| DEC-060 | Invitation for an email that already has a membership in the same organization; member-list name after an existing account accepts | US-012 AC15-16; US-068 AC15-16; US-013 AC5; US-007 AC1g | BR-160, 161, 032, 142 | none | none | D04 (INVITE_DUP_MEMBER, INVITE_DUP_PENDING), D03 | | |
| DEC-092 (Q-079, Module 1 review F-01, F-05) | Staff at own portal see a staff notice, no join; staff of another org may still join as customer; inactive-only staff see the same neutral no-workspace state as any account without staff membership | US-017 AC6-7; US-067 AC14; US-004 AC4 | BR-163, BR-164, 028, 153, 154, 160 | NFR-099 | none | A06 (state A06-S), A05 (neutral empty state), A10 | | |
| DEC-110 (Q-086, Q-087, user) | Restore archived article as draft (same roles as archive); search and status filters on Members and Knowledge lists as query parameters only | US-029 AC5-7; US-013 AC6-9; US-071 AC1-5 | BR-168, BR-169, BR-080, BR-165 | none | none | D05 (Restore as draft row action, search, status filter), D03 (search, status filter) | | |
| DEC-111 (Q-088, Q-090, BA) | Setup step 2 counts role agent only; no remove action for a pending invitation in the MVP | US-003 AC2a; US-012 AC17 | BR-013, BR-160 | none | none | D01 (checklist step 2), D03 (pending rows: Re-issue and Revoke only) | | |
| DEC-061 | Field-length limits (person and organization name, support information, category, article title, ticket subject, description, ticket message, chat message, feedback comment) | US-001 AC11; US-002 AC7; US-010 AC9; US-011 AC5; US-012 AC16; US-018 AC14; US-021 AC8; US-024 AC8; US-028 AC7; US-034 AC8; US-035 AC6; US-049 AC7; US-050 AC7; US-051 AC7; US-059 AC8; US-069 AC9 | BR-162 | NFR-110 | none | A02, A03, A08, A16, C02, C03, C04, C06, C07, G04, G05, D04, D06, D08, D09 (limits table in wireframes section V, module-3 §9, module-4 §11) | | |
| DEC-033 | Six statuses only; reopen is an action; system-only unassignment; no agent release; open must be assigned before resolution | US-041 to US-047; US-015 AC2; US-042 AC7 | BR-040 to BR-043, BR-045, BR-049 (section 5.1) | none | none | G04 (status card, History), G07, G08, C06 | | |
| DEC-034 (Q-060, Q-027) | Admin-managed categories and category-management screen; seeds; category required on tickets, optional on articles; in-use categories cannot be deleted; unique names; at least one category remains; default priority medium; customer chooses the category on the escalation form | US-069 AC1-8; US-002 AC6; US-034, 035, 044, 024 AC4 | BR-051, 056, 075, 082 | none | none | D08, D14, C03, C04, G05, G04 | | |
| DEC-034 | Repeated failures must not lock another person out of registration or join (no exploitation of rate limits against the legitimate holder) | US-001 AC8; US-018 AC12; US-067 AC13 | BR-152, BR-158 | NFR-104, NFR-108 | Q-034 (final values) | A02, A08, A10 (THROTTLE copy only; rule is n/a (system)) | | |
| DEC-034 | Silent requeue rejected: notification whenever a ticket returns to the unassigned queue | US-070; US-015 AC2; US-045 AC1a, AC7; US-057 AC5 | BR-093, BR-091 | none | none | G09, N01-S, D11, G08 (reopen dialog) | | |
| §6.1 AC | No orphan organization; unique workspace name; setup progress | US-002; US-003 | BR-010, 011, 013 | none | none | A03, D01 | | |
| §6.2 AC | Grounded, honest, tenant-scoped, fallback, confirmed resolution | US-021 to US-026 | BR-070 to 078 | NFR-018, 034, 036 | Q-033 | C02, C03 | | |
| §6.3 AC | One ticket per escalation, link to conversation, history | US-024; US-047; US-048 | BR-049, 075 | none | none | C03, G04 | | |
| §6.6 AC | Customer registration: rate limit, one organization, deactivation | US-018; US-016; US-067 | BR-021, 022, 142, 158 | NFR-100, 108 | Q-034 (final values) | A08, A10, D11 (customer deactivation) | | |
| §6.7 AC | Invite link single use, expiry, recorded | US-007; US-012; US-068 | BR-023, 150, 157 | NFR-094, 107 | Q-034 (code values) | A11, A12, A13, D04, D12 | | |
| §6.8 AC | Reset link single-use, time-limited, no disclosure, rate limited | US-008; US-009 | BR-025 | NFR-095, 096, 097, 098 | none | A14, A15 | | |
| §7.4 safety | AI safety requirements | US-026 | BR-077 | NFR-018 | Q-033 | none by design (replies rendered as plain text on C02) | | |
| §15.1 to §15.5 | Non-functional requirements | n/a (see nfr.md) | n/a | NFR-001 to NFR-110 | Q-007, Q-034, Q-040 | n/a; UI-facing NFR-040 to NFR-044 carried by the shared patterns of design-system.md and accessibility.md (WCAG 2.1 AA target, DEC-091) | | |
| §15.2 | External-AI notice | US-027 AC1-2 | BR-079 | NFR-023 | none | C02 | | |
| §16.2 | MVP success criteria | See section 4 below | n/a | NFR-052, 053 | Q-033 | n/a | | |
| §21 | Definition of Done | n/a (applied to every story) | n/a | NFR-051 | none | n/a | | |

### 3. Post-MVP: no story yet
| PRD ID | Priority | Item | Status |
|---|---|---|---|
| AUTH-09 | P1 | Email verification | post-MVP, no story yet (excluded, Q-042; no customer verification email, DEC-031) |
| AUTH-10 | P2 | Multi-factor authentication | post-MVP, no story yet |
| ORG-06 | P1 | Teams | post-MVP, no story yet (Q-009) |
| ORG-07 | P1 | Organization switcher | post-MVP, no story yet (no switcher in the MVP, Q-024) |
| ORG-08 | P2 | Branding and custom domain | post-MVP, no story yet |
| CUST-08 | P1 | Customer attachments | post-MVP, no story yet |
| AI-08 | P1 | Detailed AI usage tracking | post-MVP, no story yet (failure recording only in US-023 AC5) |
| AI-09 | P1 | Assistant settings | post-MVP, no story yet (Q-038) |
| AI-10 | P1 | AI suggests category and priority | post-MVP, no story yet |
| AI-11 | P1 | AI conversation summary | post-MVP, no story yet |
| AI-12 | P2 | Sentiment and multilingual | post-MVP, no story yet |
| KB-08 | P1 | Preview before publish | post-MVP, no story yet (Q-036) |
| KB-09 | P2 | Article usage and helpfulness | post-MVP, no story yet |
| TKT-11 | P1 | Ticket attachments | post-MVP, no story yet |
| TKT-12 | P2 | SLA deadlines | post-MVP, no story yet |
| MSG-05 | P1 | Live WebSocket messaging | post-MVP, no story yet |
| MSG-06 | P2 | Typing indicators and read receipts | post-MVP, no story yet |
| MSG-07 | P2 | Agent presence | post-MVP, no story yet |
| NOT-04 | P1 | Email notifications | post-MVP, no story yet (email scope is reset + invitation code only, DEC-031) |
| NOT-05 | P2 | Notification preferences | post-MVP, no story yet |
| ANA-02 | P1 | Date range filter | post-MVP, no story yet |
| ANA-03 | P1 | Counts by status and priority | post-MVP, no story yet |
| ANA-04 | P1 | Agent workload | post-MVP, no story yet |
| ANA-07 | P2 | CSV export | post-MVP, no story yet |
| AUD-03 | P1 | Record knowledge publication and deletion | post-MVP, no story yet |
| AUD-04 | P1 | Operator inspects service health without tenant content | post-MVP, no story yet (US-066 AC4 covers only the health endpoint in the MVP roadmap) |
| AUD-05 | P1 | Sensitive admin access auditable | post-MVP, no story yet |

### 4. PRD §16.2 MVP success criteria
| Criterion | Stories | Design screens |
|---|---|---|
| A new owner can self-register and create a workspace | US-001, US-002 | A02, A03 |
| Owner creates an agent account and invite link; agent verifies the invited email, sets a password and logs in | US-012, US-007, US-004 | D03, D04, A11, A04 |
| A user can reset a forgotten password by email; memberships unchanged | US-008, US-009 | A14, A15 |
| A customer can register at the workspace portal | US-017, US-018, US-019 | A06, A08, A09 |
| Two organizations cannot see each other's data | US-065, US-033 | A17 (system) |
| A customer gets an answer grounded in the organization's knowledge | US-021, US-033 (verification method open, Q-033) | C02 |
| A customer can confirm that the AI answer resolved the question | US-025 | C02 |
| A customer can escalate to a ticket | US-024 | C03 |
| An agent can take a ticket (or an admin assigns it), respond and resolve | US-042, US-041, US-049, US-043 | G03, G04, G07, D02 |
| The customer sees the public response and submits feedback | US-037, US-059 | C06, C07 |
| An admin sees ticket metrics, AI vs human counts, satisfaction chart | US-060, US-061, US-062 | N03-A, N03-B, N03-C |
| Core workflows have automated tests | NFR-052 | n/a |
| Runs locally from documented free/open-source setup | NFR-053, NFR-060 | n/a |

### 5. Gap report
**P0 PRD requirements without a user story: none.** Every P0 requirement in section 1 maps to at least one story. The following are covered only partly, by non-story requirements, or are closed, and are listed so nothing is hidden.

| # | Observation | Type | Where handled |
|---|---|---|---|
| G-1 | The PRD names no way to create an admin (ORG-04 covers agents only; ORG-05 says "change permitted memberships"). | closed (DEC-030, Q-025) | An owner promotes an existing agent to admin (US-014, BR-032; ASM-018) |
| G-2 | An invite for an email that already has an account could overwrite that account's password under a global identity. | risk, closed by rule | DEC-024(1), DEC-027: BR-140, BR-143, BR-144; US-007 AC5, AC7; US-068; RSK-023 |
| G-3 | Registration with an existing email conflicts with non-disclosure (PRD §6.6 AC). | ambiguity, decided | DEC-025, DEC-032: creates nothing, login then "Join this workspace" (BR-146, BR-142, US-067); the response discloses that the email is registered; the enumeration risk is accepted for the MVP demo by DEC-029 (BR-151 to BR-155, NFR-103 to NFR-106, RSK-027); RSK-024 |
| G-4 | Automatic status changes, reopen target and notification gaps. | closed (DEC-030, DEC-033) | BR-041, BR-042, section 5.1, BR-091 |
| G-5 | Messages on `resolved`/`closed` tickets. | closed (DEC-030, Q-053) | BR-054 |
| G-6 | "Authorized agents", admin and owner rights on tickets, agent release/reassign, exceptions to agent visibility, agent read access to the KB. | closed (DEC-030, Q-054; DEC-033) | BR-045, BR-047, BR-053 |
| G-7 | Permitted profile fields and change-password. | closed (DEC-030, Q-055) | BR-030, US-010 |
| G-8 | Workspace name format and mutability. | closed (DEC-030, Q-056) | BR-011, US-002 AC4, US-011 AC4 |
| G-9 | "Staff test conversations" in success-metrics vs no staff chat screen. | closed (DEC-030, Q-057) | BR-063; no staff test chat in the MVP |
| G-10 | PRD §8.3 "Agent dashboard" and §8.2 "Customer home" have no defined content. | closed by design (v1.7) | ASM-010; designed as G01 (two lists, no metrics) and C01 (thin launcher), see the Phase 4 review finding F-09 |
| G-11 | PRD persona B says agents "reassign tickets when permitted", TKT-04 says admins assign and reassign any ticket. | closed (DEC-030, Q-054; DEC-033) | Agents cannot reassign or release (BR-045) |
| G-12 | "AI-assisted" (ANA-05 text) vs "AI-resolved" (PRD §7.9 definition). | ambiguity, UI wording decided (DEC-116) | ASM-011; UI labels "Resolved by AI" and "Escalated to a human" |
| G-13 | Ticket history events visible to customers. | closed (BR-049, Q-026 accepted) | BR-049 |
| G-14 | The "5 MB" byte definition (MB or MiB). | ambiguity | ASM-016 (design uses 5,242,880 bytes, DEC-065) |
| G-15 | Data entities needed by decided items that PRD §12 does not model: invite links, invitation verification codes, password-reset tokens, categories per organization, conversation-resolved marker, registration/throttle records, workspace-name rules and reserved words, customer-visible history rule. Listed for the Architect; no design here. | gap (RSK-015) | Phase 3 (done) |
| G-16 | PRD §8.1 landing page, and the contents of the customer home and agent dashboard, have no story. Not dropped scope. | gap (noted) | A01 kept minimal (DEC-089, PM), C01 thin launcher, G01 two lists; no story added (Phase 4 review F-09) |
| G-17 | DEC-024 and DEC-028 coverage: rules BR-140 to BR-150, BR-156, BR-157, NFR-080 to NFR-086, NFR-107, permission rows P-65 to P-68 and the negative ACs in US-001 AC6, US-006 AC6, US-007 AC1a-1e, AC5, AC7-8, US-012 AC6-14, US-017 AC5, US-018 AC6-9, US-019 AC6, US-065 AC8-10, US-067, US-068 (including AC10-14, DEC-057; BR-159, NFR-109, P-71). Test cases must exercise each by direct API call and by direct data-layer attempt (NFR-084). | coverage | Phase 5 and 7 test design |
| G-18 | How the intended agent proves they are the intended person. | closed (DEC-030, Q-058; DEC-031) | BR-157, NFR-107, US-007 AC1-1e. Code values (expiry, attempts) are pending with Q-034 |
| G-19 | Whether the account model is compatible with DEC-024(1). | closed (DEC-073) | One global login, a membership per company, no per-company passwords (Q-049, Q-059) |
| G-20 | Category removal while in use, duplicate category names, removal of a seed or the last category. | closed (DEC-034, Q-060) | BR-056, US-069 AC4-5, P-69 |
| G-21 | The ticket category is required at escalation, but the escalation form details of Q-028 name only subject and description. | closed (DEC-034) | The customer chooses the required category on the escalation form, no default invented; US-024 AC4, BR-075 |
| G-22 | A ticket returning to the unassigned queue (reopen to `open`, T-07; deactivation of the assignee, T-08) would have appeared in the queue without any notification. | closed (DEC-034): silent requeue rejected | New NOT-08, US-070, BR-093; US-015 AC2, US-045 AC1a and AC7, US-057 AC5 |
| G-23 | Final registration and join rate-limit values, monitoring thresholds and NFR-107 code values. | deferred to the Architect (DEC-034, Q-034) | NFR-100, NFR-104, NFR-105, NFR-107; BA numbers are proposed starting values only; NFR-108 and BR-158 are binding whatever the values |
| G-24 | Account squatting: an account created by owner signup (no email verification) with an invited agent's email could accept that agent's invitation (Tech Lead review F-01). | closed (DEC-057, DEC-059) | BR-024, BR-159, NFR-109, NFR-086; US-068 AC10-14; US-012 AC14; P-71. Test cases: squatting scenario, flag set only by code or reset, by API and data-layer attempt (NFR-084). Residual: a squatter can trigger invitation codes to the agent's mailbox, limited by NFR-107 per-invitation limits |
| G-25 | Gaps from review F-10 and F-17. | closed (DEC-060, DEC-061) | BR-160, BR-161, BR-162, NFR-110. Still not set: article content size (BR-081 and the Architect's text cap, DEC-058), email address length. Architect to add an organization-name length check (1 to 100) to the data model |
| G-26 | Phase 4 final BA review (v1.7): the customer chat shows a "Source no longer available" chip for a deleted cited article (DEC-118, DEC-124) and the invitation copy names a 72-hour expiry, with no requirement text; stale sections of the module files (review F-02) hide approved ACs from a prototype builder. | F-01 closed by US-021 AC9 and BR-171 (CHG-014); F-02 open with the Designer | docs/reviews/phase-4-ba-final-review.md F-01, F-02, F-04; DEC-126, DEC-127, DEC-128 |

Stories whose acceptance criteria depend on open questions or values are flagged on the story's "Open questions" line. Remaining flags, all Phase 3 or later: US-001, US-018, US-067 (final rate-limit values, Q-034), US-004, US-005 (Q-007), US-007 (code values, Q-034), US-021, US-022, US-026, US-031 (Q-033), US-030, US-040, US-053 (Q-034). US-069 is no longer flagged (Q-060 answered).

### 6. Design coverage summary (v1.7, Phase 4 final review)
| Measure | Result |
|---|---|
| P0 requirements in section 1 | 64 |
| With at least one design screen | 56 (88 percent) |
| System-only, no screen by design ("n/a (system)") | 8: AUTH-02, AUTH-03, AI-02, AI-03, KB-04, KB-05, AUD-01, AUD-02 |
| P0 requirements with neither a screen nor a stated reason | 0 |
| User stories (US-001 to US-071) with at least one screen or UI element | 66 of 71 (93 percent) |
| Stories with no screen, reason stated in screen-inventory section 4 | 5: US-026, US-033, US-063, US-064, US-066 |
| Stories with neither | 0 |

## Assumptions (ASM-IDs)
ASM-006, ASM-010, ASM-011, ASM-016, ASM-017 (confirmed, DEC-034), ASM-018 (confirmed, DEC-034).

## Risks (RSK-IDs)
RSK-015, RSK-018, RSK-023, RSK-024, RSK-025, RSK-026, RSK-027.

## Open questions (Q-IDs)
See `requirements-questions.md`.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 1.8 | 2026-12-26 | Post-approval change (CHG-014), status stays Approved: DEC-036 owner authority. AI-01 row adds US-021 AC9 and BR-171 (DEC-126); CUST-04 row adds US-037 AC6 and BR-172 (DEC-140); G-26 updated (F-01 closed). No other row changed. | Business Analyst |
| 1.7 | 2026-12-26 | Post-approval change (CHG-013), status stays Approved: DEC-036 owner authority. "Design screen" column filled for every P0 row and every cross-cutting row from the Phase 4 design (screen-inventory 0.7, modules 1 to 5); new section 6 (design coverage summary); success-criteria table gains a screen column; G-10, G-12, G-14, G-16 updated; new G-26 (open, tracked in the Phase 4 review). No change to any story, rule or NFR. | Business Analyst |
| 1.6 | 2026-12-26 | Post-approval change (CHG-012), status stays Approved: user decision DEC-110 (Q-086, Q-087): rows ORG-05 and KB-01 extended, new US-071, new DEC-110 row. DEC-111 (Q-088, Q-090): ORG-03 and ORG-04 rows extended, new DEC-111 row. DEC-114 (Q-092, user): NOT-03 row extended (US-058 AC5-7, BR-170). No new PRD ID. | Business Analyst |
| 1.5 | 2026-12-26 | Post-approval change (CHG-011), status stays Approved: DEC-036 owner authority applying user decision DEC-106 (Q-085). BR-167 and US-049 AC8-9 added to the TKT-06/MSG-01 rows. | Business Analyst |
| 1.4 | 2026-12-26 | Post-approval change (CHG-010), status stays Approved: DEC-036 owner authority. DEC-105 (Q-084): TKT-08 row extended (US-047 AC1a). User decision DEC-104 (Q-082, Q-083): TKT-01 row adds US-035 AC7-11 and BR-165, BR-166. | Business Analyst |
| 1.3 | 2026-12-26 | Post-approval change (CHG-009), status stays Approved: DEC-036 owner authority, DEC-092. New DEC-092 row; BR-163, BR-164 added. | Business Analyst |
| 1.2 | 2026-12-26 | Post-approval change (CHG-008), status stays Approved: DEC-036 owner authority applying user decision DEC-073. Q-049 and Q-059 flags removed from rows and the flag list; G-19 closed; ORG-01 row adds US-002 AC8 and BR-008; AUTH-06 row adds US-004 AC7-8 and BR-007. No new story. | Business Analyst |
| 1.1 | 2026-12-26 | Post-approval change (Phase 3 feedback, CHG-004), status stays Approved: change approved under DEC-057 (user), DEC-058 and DEC-036 owner authority. New rows for DEC-057/DEC-059, DEC-060, DEC-061; AUTH-01, AUTH-08, AUTH-11, ORG-03, ORG-04, ORG-05, CUST-02, CUST-03, CUST-07, CUST-09, KB-01, TKT-01, MSG-01, MSG-02 rows extended; new gaps G-24 (squatting, closed) and G-25 (F-10, F-17, closed); G-17 extended; NFR range now NFR-001 to NFR-110; rules BR-159 to BR-162; permission row P-71. | Business Analyst |
| 1.0 | 2026-12-26 | Approved by the user (DEC-035), applying DEC-034. New row NOT-08 and DEC-034 rows (categories, anti-lockout, silent requeue); AUTH-01, CUST-09, TKT-14, ORG-05 rows extended; Q-060 flags cleared; G-20, G-21, G-22 closed; new G-23 (rate-limit values deferred to the Architect); NFR range now NFR-001 to NFR-108; P0 requirements now include NOT-08. | Business Analyst |
| 1.0-rc | 2026-12-25 | Final pass before the Phase 2 gate. DEC-030 to DEC-033 applied: Open Q column cleared where answered; new story US-069 and rows for Q-027, DEC-032, DEC-033; TKT-03, KB-02, ORG-02, AUTH-05, AUTH-11, TKT-14, NOT-07, CUST-07 rows updated; NFR range now NFR-001 to NFR-107; gaps G-1, G-4 to G-9, G-11, G-13, G-18 closed; new G-20 (Q-060), G-21, G-22. | Business Analyst |
| 0.3 | 2026-12-25 | DEC-029: CUST-09 and DEC-024 rows and G-3 extended with BR-151 to BR-155 and NFR-103 to NFR-106; N-01 to N-04 recorded in the Review response of requirements-questions.md. | Business Analyst |
| 0.2 | 2026-12-25 | Response to PM review: F-05 (DEC-024 and DEC-028 rows, gap G-17); F-06 (CUST-09 row includes US-067); F-16 (G-16 landing page); F-01 to F-04 (rows for AUTH-01, AUTH-11, ORG-04, CUST-01; G-2, G-3 updated; G-18, G-19). | Business Analyst |
| 0.1 | 2026-12-25 | Initial draft | Business Analyst |
