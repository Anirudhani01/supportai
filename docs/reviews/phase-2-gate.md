---
title: Phase 2 Gate Review — Requirements
owner: Project Coordinator
status: Draft
version: 0.1
last_updated: 2026-12-26
source_refs: [docs/requirements/*.md@1.0-rc, docs/reviews/phase-2-pm-review.md@0.2, DEC-024–DEC-033]
---

# Phase 2 Gate Review — Requirements

## Deliverables checklist
| Deliverable | Version / status | Reviewed by | Result |
|---|---|---|---|
| user-stories.md (69 stories) | 1.0-rc / In Review | PM (review + re-review), Coordinator | Pass |
| business-rules.md (89 BRs incl. BR-041 table) | 1.0-rc / In Review | PM, Coordinator; table approved by user (DEC-033) | Pass |
| permission-matrix.md (70 rows) | 1.0-rc / In Review | PM, Coordinator | Pass |
| nfr.md (71 NFRs, security table NFR-090–102) | 1.0-rc / In Review | PM, Coordinator; table approved by user (DEC-030) | Pass |
| glossary.md | 1.0-rc / In Review | PM | Pass |
| traceability.md | 1.0-rc / In Review | Coordinator | Pass. Every P0 PRD requirement maps to ≥1 story |
| requirements-questions.md | 1.0-rc / In Review | PM, Coordinator | Pass |

## Review history
- PM review v0.1: REQUEST CHANGES (3 blockers, 4 majors).
- PM re-review v0.2: all 19 findings resolved; APPROVE WITH CHANGES (4 minor).
- BA v0.3: minors fixed. BA v1.0-rc: user decisions DEC-030–DEC-033 applied.

## Coordinator checks (v1.0-rc)
- All seven files are at 1.0-rc and In Review, with 69 stories.
- Six statuses only: BR-040 explicitly states that "reopened" is an action, not a status. No seventh status was found.
- No story, rule or permission row lets an admin set or choose a password or activate an agent account.
- The DEC-029 rate-limit numbers are isolated in a "Pending user approval" table. NFR-100/104/105 keep "values pending".
- The PM did not re-review the v1.0-rc changes, which only apply explicit user decisions. Coordinator spot checks above.

## Items for the user at the gate
| # | Item | BA recommendation |
|---|---|---|
| 1 | DEC-029 rate-limit numbers (10/IP/hour, 5/email-or-account/hour, doubling window after 3 failures, monitoring flags) | Approve, or defer to Architect with Q-034 |
| 2 | Q-060: category removal and duplicates | (a) in-use category cannot be removed; names unique; at least one category always |
| 3 | ASM-017: article category optional (required applies to tickets only) | Confirm |
| 4 | ASM-018: only owners change staff roles | Confirm |
| 5 | Observation G-21: customer chooses the (required) category on the escalation form | Confirm |
| 6 | Observation G-22: reopened or auto-unassigned tickets reach the queue without a notification (per Q-052) | Accept, or add a notification |

## Carried forward (not blocking)
- NFR-107 verification-code expiry and attempt limits → Phase 3 with Q-034.
- Q-007, Q-033, Q-034, Q-040, Q-049, Q-059 → Phase 3–5.
- RSK-021, RSK-023, RSK-024, RSK-026, RSK-027 → Architect to design the mitigations.

## Recommendation
**READY WITH CONDITIONS.** Approve the requirements once items 1–6 are answered (or explicitly deferred).
