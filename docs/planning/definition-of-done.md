---
title: Definition of Done
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: QA Engineer (docs/reviews/phase-5-qa-review.md, APPROVE WITH CHANGES: F-01, F-03, F-04, F-10, F-12 resolved here), Solution Architect (docs/reviews/phase-5-architect-review.md)
approved_by: (pending Phase 5 gate) — Part B approved by the user 2026-12-26 (DEC-170)
source_refs: [PRD §21, NFR-051, NFR-052, NFR-084, CLAUDE.md "Code-change protocol", DEC-010, DEC-073(1)-(4), DEC-076, DEC-120, DEC-146, DEC-147, DEC-160, DEC-165, DEC-167, DEC-169, DEC-170, DEC-171, tenant-isolation.md §5, docs/testing/test-strategy.md §9, docs/testing/test-plan.md §3a, .claude/skills/peer-code-review, .claude/skills/tenant-isolation-check]
---

# Definition of Done

## Purpose
When a story, a feature batch (DEC-120), a sprint and the release count as done. Part A is the approved baseline: PRD §21, NFR-051, the CLAUDE.md rule that a story is Done only after `tenant-isolation-check`, and user decisions recorded as requirements. Part B holds the Tech Lead additions, **approved by the user on 2026-12-26 (DEC-170)** and therefore required.

## Content

### Part A — Baseline (approved)
A story is Done only when all of these hold:
| # | Criterion | Source | Evidence |
|---|---|---|---|
| A1 | Its user story and acceptance criteria are met | PRD §21 | Review record maps every AC to code and a test |
| A2 | Backend authorization is implemented and tested | PRD §21, NFR-004 | API tests for each role in the permission-matrix rows the story touches |
| A3 | Tenant isolation is verified for tenant-owned data | PRD §21, NFR-005 | Cross-tenant tests (PRD §17.3) for every resource touched, in the generated suite (harness from FB-06) |
| A4 | Request and response schemas are documented | PRD §21 | `docs/api/openapi.yaml` updated; contract test green, responses validated strictly against closed schemas (DEC-165) |
| A5 | Relevant unit and integration tests pass | PRD §21 | Actual test output reported (including failures) |
| A6 | Loading, empty, success and failure states are handled in the UI | PRD §21, NFR-043 | Frontend tests per screen state plus an automated axe scan per screen state (QA TC-077 to TC-079) |
| A7 | Logs do not expose secrets or unnecessary personal information | PRD §21, NFR-010 | Log-scan test or review evidence |
| A8 | Database changes are represented by Alembic migrations | PRD §21 | Migration in the batch |
| A9 | Developer documentation is updated | PRD §21 | README/runbook diff in the batch |
| A10 | `tenant-isolation-check` passed (all eight checks) | CLAUDE.md, DEC-008 | Appended to the review record; any fail = blocker |
| A11 | Data-layer tests: RLS and every DB guard tested against cross-tenant access directly at the database | DEC-073(1) | `tests/data_layer/` green for every migration, policy, grant, trigger or definer change |
| A12 | The application DB roles cannot bypass RLS (no ownership, no BYPASSRLS, no privileged role membership) | DEC-073(2) | §3.4a and catalog assertions green in CI |
| A13 | Definer functions validate authorization and tenant context themselves (V1-V6) | DEC-073(3), DEC-075 | Per-function data-layer tests |
| A14 | Password change verifies the current password in the application before `change_own_password` | DEC-076 | API test: wrong current password → rejected, no DB write |
| A15 | `COOKIE_SECURE=false` is accepted only with `APP_ENV=development` | DEC-073(4) | Startup tests |
| A16 | **AI changes (FB-17, FB-18, and any later change to the prompt, retrieval or provider):** the deterministic T1 suite is green in CI with `FakeProvider` (refusal, cross-company isolation and prompt-injection cases 100 %); the T2 manual evaluation is run under DEC-146/147/169/170 with evidence in `docs/testing/test-execution.md`: 100 questions across the two demo companies (40 direct, 20 multi-article, 15 insufficient evidence, 10 ambiguous, 10 injection, 5 cross-company); ≥ 90 % correctly cited over the 60 answerable; 100 % for the 15 insufficient-evidence, 10 injection and 5 cross-company questions; ambiguous pass when the AI asks for clarification or offers a human; two judges recorded separately (Judge 1: project owner (user); Judge 2: human support agent, named beforehand, Q-097) with disagreements resolved before results are final, and disclosure if a judge is automated; fictional data only; the user's Gemini key supplied only at runtime (temporary environment variable or secure local input), never committed, persisted, logged, reported, stored in the DB or used in CI; at most 100 Gemini requests per day, stop at the budget, no paid switch | DEC-073 (Q-033 targets), DEC-146, DEC-147, DEC-169, DEC-170 | CI T1 output; T2 report with both judges' sheets; key-handling attestation; request count |
| A17 | **Browsers:** manual smoke of the QA test-plan §6 journeys in real **Safari** (version recorded), at Sprint 2 exit, Sprint 5 exit and before release (Phase 7/8), alongside the automated Chromium, Firefox and Playwright WebKit runs. Microsoft Edge is out of scope: neither tested nor claimed as supported (DEC-171). A pass is never claimed for a browser that was not actually used | DEC-146(3) as amended by DEC-171, DEC-169 | Smoke record in `docs/testing/test-execution.md` |

A11-A17 are user decisions; they are listed here so the gate is in one place, not added by the Tech Lead.

### Part B — Tech Lead additions (approved by the user, DEC-160 via DEC-170; required)
| # | Criterion | Evidence |
|---|---|---|
| B1 | `peer-code-review` verdict APPROVE recorded in `docs/reviews/<batch-id>-code-review.md` before the batch is shown to the user | Review record |
| B2 | Lint, format, type-check and import-contract checks pass (approved tool list, DEC-157) | CI output |
| B3 | Every new or changed error path returns a code from the `ErrorCode` enum, and the frontend maps it to a design copy key (conventions.md §5, §6a); the exhaustive mapping test is green | Frontend mapping test (RSK-051) |
| B4 | Field limits (BR-162) tested at limit and limit+1 at API and DB for every field the story touches; rate limits tested at limit and limit+1 per key | Boundary tests |
| B5 | Generic responses are byte-identical where the contract promises it (404, AUTH_FAILED, identity 429, token/code invalid, JOIN_FAILED, CUSTOMER_NOT_FOUND) | Byte-comparison tests |
| B6 | No new dependency, install or config outside the approved list; any addition went through user approval | Review record |
| B7 | For UI stories: keyboard path and 320 px reflow checked on the story's screens (plus the A6 axe scan) | Frontend test / review evidence |

### Feature batch Done (DEC-120 process)
A feature batch is Done when:
1. Every story in the batch meets Part A and Part B.
2. The developer agent(s) produced the batch in PROPOSE mode; the Tech Lead's `peer-code-review` and `tenant-isolation-check` are APPROVE/PASS with the tests passing on the proposed code.
3. **QA evidence (QA F-03):** the batch's test cases mapped in `docs/testing/test-plan.md` §3a were executed on the proposed code and again after APPLY, with evidence recorded in `docs/testing/test-execution.md`, and there are **zero open S1 or S2 defects** for the batch.
4. The Coordinator presented the batch (summary + full diff) and the **user approved it once**.
5. The approved diff was applied exactly (APPLY mode), the relevant tests were run after applying, and the actual results were reported (including failures).
6. Any failure after apply is fixed through a new proposed diff in the same batch, reviewed again and re-approved; nothing is silently patched.
7. Installs, destructive commands, commits and pushes each had their own explicit approval.

### Sprint Done
- All batches planned for the sprint are Done, or moved with the user's agreement.
- The sprint's generated cross-tenant API suite and the data-layer suite run green on the integrated code.
- A **QA exit note** for the sprint exists (test-strategy §9), and the A17 browser smoke is recorded where the sprint requires it (Sprints 2 and 5).
- Governance logs updated (decisions, assumptions, risks, questions); the sprint review is recorded and the user approves the sprint (review after every sprint, DEC-170).

### Release Done (input to Phase 8)
All sprints Done; FB-23 criteria met (full isolation and data-layer suites green, DEC-046 load test p95 < 500 ms per endpoint group, log scan clean, axe scan clean); A16 T2 evaluation passed; A17 smoke in real Safari recorded (Edge out of scope, DEC-171); QA release-gate criteria of test-strategy §9 met.

### Not Done
Skipped or empty tests; a test marked passed without recorded evidence; any `tenant-isolation-check` fail; any open S1/S2 defect for the batch; a customer-facing response containing note text, staff identity or staff-only fields; an over-limit value truncated; a secret, token, code, password, email or the Gemini key in a log, report or database record; a browser pass claimed without a real run; a batch applied without the user's approval.

## Assumptions (ASM-IDs)
None new.

## Risks (RSK-IDs)
RSK-017 (tests left to the end) is mitigated by per-batch tests and QA evidence. RSK-061 (browser coverage; Edge out of scope per DEC-171, Safari verified).

## Open questions (Q-IDs)
- Q-097: name of Judge 2 (human support agent) before the T2 evaluation.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft; reflects DEC-120 batch approval | Technical Lead |
| 0.2 | 2026-12-26 | QA review: A16 AI evaluation gates (DEC-146/147), A17 manual Safari and Edge smoke (QA F-01, F-12); QA evidence, zero open S1/S2 and sprint QA exit note (F-03); axe scan in A6/B7 (F-10); "pass without evidence" in Not Done; Release Done section | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review. Part B approved by the user (DEC-160 via DEC-170) and made required; A16 filled with the DEC-169/170 evaluation numbers, key handling and 100-requests/day budget; A17 real Safari only, Edge out of scope (DEC-171, Q-104 resolved) | Technical Lead |
