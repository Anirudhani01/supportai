---
title: Product Roadmap
owner: Product Manager
status: Approved
version: 1.0
last_updated: 2026-12-25
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021)
source_refs: [PRD v1.0 §18, SupportAI_PRD_v1.1.md §16.2, §18, §21, CLAUDE.md lifecycle, DEC-011, DEC-014, DEC-016, DEC-018]
---

# Product Roadmap

## Purpose
Maps the PRD's delivery roadmap (§18: "Phase 0-8" and "Milestone 1-5") onto the project lifecycle (CLAUDE.md: Phases 0-9). The two numbering schemes collide, so PRD items are prefixed **PRD-P#** (PRD phase) and **PRD-M#** (PRD milestone) and lifecycle phases **LC-#**. No dates or durations are given: the PRD gives none and none are invented. The mapping is an assumption (ASM-002) until approved.

## Content

### 1. Mapping table
"Depends on" lists only questions still open; decided ones are cited in the notes column of the PRD v1.1.

| PRD item | PRD work / deliverable | Lifecycle phase(s) | Gate (user approves) | Open dependencies |
|---|---|---|---|---|
| PRD-P0 | Requirements, wireframes, architecture / approved blueprint | LC-1 Product baseline, LC-2 Requirements, LC-3 Architecture, LC-4 UX design, LC-5 Technical planning | One approval per phase (DEC-012) | Group B questions (see section 3) |
| PRD-P1 / PRD-M1 | Repository, Docker, PostgreSQL, FastAPI, React / running dev environment | LC-5 (environment plan, standards) then first sprint of LC-6 | LC-5 gate; LC-6 sprint approval | Q-007 (auth ADR). Local run is the MVP exit (Q-021) |
| PRD-P2 / PRD-M2 | Auth, organizations, memberships, RBAC; owner signup, customer registration at `/w/{workspace-name}`, agent invite links / multi-tenant foundation | LC-6 sprint(s) | Each diff + sprint (tenant-isolation-check) | Q-007, Q-024, Q-025, Q-049; Q-047 values to be proposed and approved; password reset (AUTH-08) needs email catcher ADR |
| PRD-P3 / PRD-M3 | Tickets, messages, manual assignment, agent self-assignment, reopen, history / working helpdesk | LC-6 sprint(s) | Each diff + sprint | Q-017, Q-026, Q-027, Q-037 |
| PRD-P4 / PRD-M4 (first half) | Knowledge base, PDF/TXT ingestion (5 MB, text-based PDFs only), pgvector / searchable tenant knowledge | LC-6 sprint(s) | Each diff + sprint | Q-036 |
| PRD-P5 / PRD-M4 (second half) | Gemini integration (one platform key), RAG, escalation, customer resolution confirmation / AI support workflow | LC-6 sprint(s) | Each diff + sprint | Q-028, Q-033 |
| PRD-P6 / PRD-M5 (first part) | Dashboards (ANA-01, ANA-05), notifications (NOT-01/02/06/07), feedback (CUST-07) / MVP user experience | LC-6 sprint(s) | Each diff + sprint | Q-030 (dashboards also include the satisfaction chart ANA-06) |
| PRD-P7 / PRD-M5 (second part) | Tests, security review, documentation / demo-ready MVP running locally | Tests per story in LC-6 (PRD §21), formal test cycle LC-7, release readiness in LC-8 | LC-7 results; LC-8 go/no-go | Q-034, Q-040 |
| PRD-P7 deployment (stretch) | Free-tier hosting deployment | LC-8, only if pursued | Separate user approval | Stretch goal, not an exit criterion (Q-021) |
| PRD-P8 | WebSockets and advanced capabilities / post-MVP release | LC-9 Retrospective: lessons and next-iteration scope, then a new planning cycle | LC-9 approval | Post-MVP list (mvp-scope.md sections 4, 6, 7) |

Notes on the mapping:
- PRD-M4 combines PRD-P4 and PRD-P5; the table splits it because the PRD roadmap table lists them separately.
- Lifecycle order after the PRD is PM, BA, Architect, then UI/UX with PM (DEC-011, DEC-014).
- PRD-M5 lists automated tests and security review at the end. The Definition of Done (PRD §21) requires them per feature and CLAUDE.md requires `tenant-isolation-check` per story, so LC-7 is a verification pass (RSK-017).
- No code is written before LC-1..LC-5 approvals (CLAUDE.md rule 1).

### 2. Milestone exit criteria (PRD v1.1 §16.2)
Controlled-demo readiness (local run, fictional data only; Q-020, Q-021) requires: owner self-registers and creates a workspace; owner creates an agent account and invite link and the agent sets a password; customer registers at the workspace portal; two-organization isolation; user can reset a forgotten password by email via the local email catcher (AUTH-08, DEC-023); grounded customer answer (verification method open, Q-033); customer can click "This answered my question."; escalation to ticket; agent takes or is assigned a ticket, replies and resolves; customer sees reply and submits feedback; admin sees ticket metrics, AI-assisted vs human-escalated counts, and a satisfaction chart; automated tests of core workflows; documented local run on free/open-source dependencies. Free-tier deployment is a stretch goal and not an exit criterion.

### 3. Lifecycle gates in the near term
| Phase | Lead | Exit = user approval of | Status of inputs |
|---|---|---|---|
| LC-1 Product baseline (current) | PM, reviewed by Coordinator | PRD review, MVP scope, metrics, roadmap, answered decision brief, and PRD v1.1 | Approved by the user 2026-12-25 (DEC-021) after applying DEC-019 and DEC-023 |
| LC-2 Requirements | BA, reviewed by PM | Stories, NFRs, business rules, traceability | Open: Q-008, Q-017, Q-024..Q-028, Q-030, Q-035..Q-037, Q-039, Q-041; Q-047 values proposed by BA for user approval |
| LC-3 Architecture | Architect | Architecture, ADRs, data model, security | Q-007, Q-033, Q-034, Q-036, Q-049 (cross-tenant account and password management), Q-047 values; email catcher ADR (candidate Mailpit); RSK-010, RSK-011, RSK-021, RSK-022 assessed |
| LC-4 UX design | UI/UX with PM | Flows, wireframes, design system | Q-035, Q-040 |

### 4. Post-MVP backlog order (not scheduled)
PRD §4.2 and the P1 list. Candidate first items by PRD wording: WebSocket messaging (MSG-05); email notifications (NOT-04), which would also unlock email verification (AUTH-09) and email invitations (password reset by email is already in the MVP, DEC-023); teams (ORG-06); dashboard filters and breakdowns (ANA-02..04; ANA-06 is already in the MVP); attachments (CUST-08, TKT-11); audit viewer and AI settings (AI-09); operator UI. Ordering is a later decision for the user (LC-9).

## Assumptions (ASM-IDs)
ASM-002.

## Risks (RSK-IDs)
RSK-007, RSK-004, RSK-017, RSK-008, RSK-020, RSK-021, RSK-022.

## Open questions (Q-IDs)
All questions in the "Open dependencies" column.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-25 | Initial draft | Product Manager |
| 0.2 | 2026-12-25 | Applied DEC-016/DEC-018: removed answered dependencies, local demo as exit with stretch deployment, updated milestone content and exit criteria, new open Q-045..Q-048; status In Review | Product Manager |
| 1.0 | 2026-12-25 | Applied DEC-019 and DEC-023: removed Q-045..Q-048 dependencies, added Q-049, AUTH-08 and email catcher ADR dependencies, ANA-06 in MVP; status Approved (DEC-021) | Product Manager |
