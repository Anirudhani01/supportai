---
title: Review — Phase 4 final design review (Business Analyst)
owner: Business Analyst
status: Draft
version: 0.1
last_updated: 2026-12-26
source_refs: [docs/designs/screen-inventory.md@0.7, docs/designs/wireframes.md (Modules 1-2), docs/designs/module-3-agent-workspace.md@0.4, docs/designs/module-4-admin.md@0.2, docs/designs/module-5-analytics-notifications.md@0.2, user-stories.md (US-001 to US-071), business-rules.md (to BR-170), permission-matrix.md (to P-72), nfr.md (NFR-110), traceability.md@1.7, DEC-121 to DEC-128]
---

# Review — Phase 4 final design review (Business Analyst)

- **Artifact(s):** the complete Phase 4 design (files above)
- **Author role:** UI/UX Designer
- **Reviewer role:** Business Analyst
- **Skill(s) used:** requirement-analysis (time-boxed: story-to-screen index, transition table, permission rows, limits, decided-question checks; not every acceptance criterion was read against every wireframe)

## Result in numbers
- P0 requirements: 64. With a screen: 56 (88 percent). System-only by design: 8 (AUTH-02, AUTH-03, AI-02, AI-03, KB-04, KB-05, AUD-01, AUD-02). With neither screen nor stated reason: 0.
- User stories US-001 to US-071: 66 (93 percent) have a screen or UI element. 5 have none by design with the reason stated in the inventory (US-026, US-033, US-063, US-064, US-066). Neither: 0.
- Traceability "Design screen" column filled in traceability.md v1.7 (CHG-013).
- Contradictions of a business rule or permission row found: 0. Checked: status buttons against T-01 to T-09 and BR-041 to BR-043, composer against BR-054 and BR-062 (including admin reply on an unassigned ticket, internal note on resolved), customer view against BR-049 (status lines yes, assignment, priority, category and notes no), members row actions against P-14 to P-20, analytics buckets against BR-110 to BR-112, field limits against BR-162, mark all as read against BR-170, restore and filters against BR-168 and BR-169, inactive-customer notice against BR-167, exact-email lookup against BR-165, staff customer name and email against BR-166.

## Findings
| # | Location | Severity (blocker / major / minor / nit) | Finding | Recommended fix | Resolution | Status |
|---|---|---|---|---|---|---|
| F-01 | C02 (deleted source chip), requirements | major | The customer chat shows "Source no longer available" for a deleted cited article (user decision DEC-118, DEC-124: customer chat only). No requirement text exists: no BR and no AC on US-021. The design is ahead of the requirements; a test case could not trace it. | BA adds BR-171 and an AC on US-021 as decided in DEC-126 (past answers keep their text, no title or content retained, customer chat only). | Decided DEC-126. Requirements edit is the next BA task (user-stories 1.8, business-rules 1.7, CHG). Tracked as traceability G-26 | Open |
| F-02 | module-4 sections 13 and 14; module-5 sections 9 and 10; screen-inventory section 5 | major | Stale text contradicts decisions the same files draw elsewhere. Module 4 section 13 lists "member search or status filters" and "restoring an archived article" as not included, yet 7.1 and 9 draw them; its coverage table omits US-071, US-013 AC6-9 and US-029 AC5-7. Module 5 section 9 says "Mark all as read" is not included and section 10 omits US-058 AC5-7. The inventory story index says "all 70 stories" and has no US-071. A prototype builder or QA reading the coverage tables would skip approved ACs. | UI/UX Designer corrects the four sections and adds US-071 to the inventory index (DEC-128 (3)). | Decided DEC-128 | Open |
| F-03 | module-4 D01 and D09 | minor | Read-only portal address with Copy has no story of its own (only US-002 AC1 shows it at creation). | None. Kept by the PM (DEC-125). Trace added to the ORG-02 row. | Closed (DEC-125) | Closed |
| F-04 | module-4 INVITE_LINK_NOTE, D04, D12 | minor | Copy states "72 hours". NFR-107 gives the value as a BA proposal pending the Architect (Q-034). | Build the copy from the configured value, never hard-code it. | Decided DEC-127 (1) | Open (Phase 6 item) |
| F-05 | design-wide accessibility target | minor | NFR-041 and Q-040 (accessibility standard) are still open in nfr.md while the design targets WCAG 2.1 AA (DEC-091). | Record WCAG 2.1 AA in the next nfr.md version. | Decided DEC-128 (1) | Open |
| F-06 | design-only timings (5 s refetch, 2 min "taking longer", 6 s toast, 300 ms debounce, 30 s poll) | nit | Numbers appear in the design with no requirement. They are presentation values, not rules. | No NFR needed. | Decided DEC-127 (2) | Closed |
| F-07 | screen-inventory section 4 and header; wireframes intro; module-3 ASM-031 and section 13 "open details" | nit | Totals ("41 entries" against 50 in the changelog), "Modules 2 to 5 are not wireframed" in the wireframes intro, ASM-031 still listed though superseded by DEC-105, and Q-083 to Q-085 listed as open details though decided. | Designer tidies in the same pass as F-02. | DEC-128 (3) | Open |
| F-08 | Copy keys CAT_EMPTY (wireframes, "Choose a category.") and CAT_EMPTY (module 4, "Enter a category name") | nit | Same key, two messages. | None here. Settled by the PM (DEC-121). | Closed (DEC-121) | Closed |
| F-09 | A01 landing page, C01 customer home, G01 agent dashboard, A17 generic pages | minor | Screens with no or thin story backing (PRD sections 8.1 to 8.3). Already flagged in the inventory (G-1 to G-3) and traceability G-10, G-16. Content is limited to approved behaviour (C01 launcher, G01 two lists, no metrics). No new scope found. | None. Accept as designed. No story added. | Closed (traceability G-10) | Closed |
| F-10 | G04 "no longer available to you" state (D14) | nit | US-038 AC3 allows "not found or forbidden". The in-session replacement text is consistent with it and names no other agent (BR-047). A fresh load shows A17 (US-065). | None. | Closed | Closed |

No design element found that adds a role, permission, data field or visibility not covered by a requirement, apart from F-01 and the presentation items above. No story or acceptance criterion is without a screen or state. Stories flagged as depending on open values (Q-034 rate-limit and code values, Q-033 AI verification method, Q-007) are unchanged by the design.

## Escalations to the user
None. Scope, security and privacy items surfaced in Phase 4 were already decided by the user (DEC-104, DEC-107, DEC-110, DEC-114, DEC-118). Requirement-detail items were decided under DEC-036 (DEC-126 to DEC-128, user may override).

## Verdict
APPROVE WITH CHANGES. Blockers: none. Majors: F-01 (BA, requirements edit) and F-02 (Designer, document corrections). Neither changes any screen drawing; both are text and traceability fixes that can be done before or at the gate.
