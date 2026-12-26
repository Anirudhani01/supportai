---
title: Review — Phase 5 technical planning (testability)
owner: QA Engineer
status: Draft
version: 0.1
last_updated: 2026-12-26
source_refs: [docs/planning/definition-of-done.md@0.1, docs/planning/backlog.md@0.1, docs/planning/sprint-plan.md@0.1, docs/api/conventions.md@0.1, docs/designs (copy keys), DEC-073, DEC-076, DEC-120, DEC-146, DEC-147, DEC-149, DEC-160, DEC-161, DEC-162]
---

# Review — Phase 5 technical planning (testability)

- **Artifact(s):** `docs/planning/definition-of-done.md` @ 0.1, `docs/planning/backlog.md` @ 0.1, `docs/planning/sprint-plan.md` @ 0.1, `docs/api/conventions.md` @ 0.1 (error-code table)
- **Author role:** Technical Lead
- **Reviewer role:** QA Engineer
- **Skill(s) used:** none of the listed skills fits; reviewed against the QA test strategy v0.2 and the Phase 5 gate request (testability checklist below)

## Checklist result
| Check | Result |
|---|---|
| Every feature batch has testable acceptance criteria and named tests | Mostly. All 24 batches list stories and a "Tests" paragraph, except FB-23 (no pass criteria) and FB-00 (spike, informational). Tests are named by behaviour, not by TC-### or file; QA supplies the batch-to-TC mapping in `test-plan.md` §3a. FB-19, FB-22 are thin (finding F-09) |
| DoD includes mandatory isolation / no-bypass / data-layer tests (DEC-073) | Yes: A3, A10, A11, A12, A13, A15 |
| DoD includes the DEC-076 password test | Yes: A14 (wrong current password rejected, no DB write) |
| DoD includes AI evaluation gates (DEC-146/147) | **No** (finding F-01) |
| Error-code table matches design copy keys used by QA test cases | Yes for all keys QA cites (THROTTLE, CHAT_THROTTLE, JOIN_FAIL, LOGIN_FAIL, LOGIN_HELP_*, CODE_INVALID, LINK_INVALID, RESET_INVALID, PW_CURRENT_WRONG, EXISTS_*, CUSTOMER_NOT_FOUND, TAKE_CONFLICT, ASSIGN_BAD_*, STATUS_REJECTED, REPLY/NOTE_REJECTED, UP_*, CAT_*, MEM_*, INVITE_*, ROLE_LAST_OWNER, ART_*, SERVER, NA_TICKET) exist in `docs/designs`. Gaps: F-02, F-07 |

## Findings
| # | Location | Severity | Finding | Recommended fix | Resolution | Status |
|---|---|---|---|---|---|---|
| F-01 | definition-of-done.md (Parts A and B, FB Done, Sprint Done); sprint-plan.md Sprint 5 | major | No DoD gate for the AI evaluation conditions the user made mandatory (DEC-146, DEC-147). Sprint 5 exit mentions "citation >= 90 % in a manual run" but not: key only at runtime and never stored/logged/reported/in DB/CI; fictional data; quota respect; two judges with separate assessments and resolution; Judge 1 = project owner, Judge 2 = human support agent identified beforehand (Q-097); disclosure if an automated judge is used; manual Safari and Edge smoke | Add to DoD (as Part A, user-decided like A11-A15): A16 "AI changes (FB-17, FB-18): T1 deterministic suite green in CI (refusal, isolation, injection 100 %); T2 manual run executed under DEC-146/147 with evidence in `test-execution.md`; no key in repo, logs, CI, DB or reports"; A17 "Release: manual Safari and Edge smoke recorded". Add Q-097 and the runtime-key arrangement as Sprint 5 blocking inputs | Open: Tech Lead | Open |
| F-02 | conventions.md §4 last paragraph, "Open questions" Q-099; backlog.md FB-21 test ("status per Q-099") | major | Analytics still documented as 404 for non-admin roles (DEC-144). DEC-162, confirmed by the user (DEC-163), sets 403 for agent/customer of the same org and 404 for a non-member. QA tests (TC-011) now assert DEC-162; the contract and openapi.yaml must agree or the contract test and TC-011 will conflict | Remove the exception paragraph; list both outcomes in §4; update FB-21 tests and openapi.yaml; close Q-099 note | Open: Tech Lead (already noted in DEC-162 impact) | Open |
| F-03 | definition-of-done.md Sprint Done / Feature batch Done | major | DoD does not require QA evidence. A batch can be Done with "tests passing" but nothing says the batch's TCs were executed with recorded evidence in `test-execution.md`, that no S1/S2 defect is open for the batch, or that a QA exit note exists per sprint (test-strategy §9). "Not Done" omits "a test marked passed without evidence" | Add to FB Done: batch TCs (test-plan §3a) executed on the proposed code and after APPLY, evidence recorded, zero open S1/S2 for the batch. Add to Sprint Done: QA exit note. Add to Not Done: "Pass without evidence" | Open: Tech Lead | Open |
| F-04 | definition-of-done.md Part B (DEC-160, pending) | major | The testability of several generic guarantees depends on Part B being approved: B3 (exhaustive error-code to copy-key mapping test, RSK-051), B4 (limit and limit+1 at API and DB), B5 (byte-identical generic responses). Without them these are only "standard review checklist" lines in backlog.md, not Done criteria | QA recommends the user approve B3, B4, B5, B7 at the Phase 5 gate; B1, B2, B6 are process and need no QA view | Recommendation to user | Open |
| F-05 | sprint-plan.md Sprint 5 | major | Sprint 5 exit requires the T2 real-provider run, which cannot happen without a named human Judge 2 (Q-097) and the user supplying the key (Q-102). Blocking inputs list only Q-098 | Add Q-097, Q-102, Q-103 (evaluation set composition) as blocking inputs before Sprint 5 exit; Q-098/DEC-161 before FB-18 | Open: Tech Lead | Open |
| F-06 | backlog.md FB-18, conventions.md §9, §11 | minor | Q-098 / DEC-161 still undecided. FB-18 and conventions §9 are consistent with DEC-161 (429 `RATE_LIMITED`/`CHAT_RATE_LIMITED` with Retry-After; no stored message), but conventions "Open questions" and ADR-016 still say the throttled message is stored. QA test TC-069 follows DEC-161 and is marked pending. Also: error code name is `RATE_LIMITED` in DEC-161 but `CHAT_RATE_LIMITED` in conventions §5; pick one | Align names; after user approval remove the Q-098 note | Open | Open |
| F-07 | conventions.md §5 | minor | Several codes have no copy key and the expected UI behaviour is described only loosely: TAKE_REQUIRED ("NA"), CONVERSATION_* ("composer switches mode / refetch"), FEEDBACK_* ("SERVER + refetch"), VALIDATION_FAILED ("per field, e.g."). QA cannot write a deterministic UI assertion without the field+rule to key table | Add a table `field + rule -> copy key` for VALIDATION_FAILED, and name the expected visible outcome for the "refetch" codes | Open | Open |
| F-08 | sprint-plan.md Sprint 0 exit; backlog FB-00 | minor | FB-00 has no pass thresholds; QA reviews the numbers against NFR-030 and the 3 GB memory budget but needs the expected budget stated (memory for API + embedded worker, Argon2 latency target) | State the numbers the spike is judged against, or state "report only, decision by Architect" | Open | Open |
| F-09 | backlog.md FB-19, FB-22, FB-23 | minor | FB-19 and FB-22 have two-line test lists; FB-23 has no pass criteria (suite results, load p95 < 500 ms, log scan clean, a11y scan clean) | FB-23: cite test-strategy §9 release-gate criteria. FB-19/22: QA test-plan §3a supplies named TCs; accept that mapping | Covered by test-plan §3a | Resolved by QA mapping |
| F-10 | definition-of-done.md A5, A6, B7 | minor | A6 and B7 (UI states, keyboard, 320 px) have no named test; accessibility scans are not mentioned (axe per screen state, TC-077 to TC-079) | Reference an automated axe scan per screen state in A6/B7 evidence | Open | Open |
| F-11 | backlog.md; DEC-149 | minor | Rate-limit values: ADR-016 values approved; DEC-149 (lookup, invitation, password-failure, body caps) and DEC-161 (chat) are pending. QA tests are parametrised, no blocker. Backlog FB-03 and FB-11 test lines should say "limit and limit+1 per key" (B4 style) | None needed beyond approval | Parametrised in test-cases.md | Open (pending user) |
| F-12 | browsers (DEC-146(3)) | minor | Neither sprint-plan nor DoD mentions manual Safari and Edge smoke, nor Playwright WebKit in CI | Add to Sprint 2, Sprint 5 and Sprint 6/Phase 7 exit; QA plan §6 defines journeys | QA plan updated | Open |
| F-13 | governance IDs | nit | DEC-146 cites RSK-054 for the browser risk but `risks.md` RSK-054 is the Q-098 risk. automation-framework.md uses Q-095 for the evaluation-set mix but Q-095 is the closed-ticket rating question | QA registered the browser risk as RSK-061 and the evaluation-set question as Q-103; Automation to renumber its reference | Done in QA docs | Open (Automation) |
| F-14 | sprint-plan.md Sprint 2 exit | nit | "US-064" and others listed Done in Sprint 2, while T-08 sweep (US-015 AC2) is FB-12; correctly tracked. Confirmed: no gap, only a reminder that TC-058 is executed in Sprint 3 | none | Noted | Closed |

## What is already good (no change needed)
- DoD A11 to A15 carry DEC-073(1)-(4) and DEC-076 verbatim with evidence columns that QA can check.
- Batches add RLS and data-layer tests with each new tenant-owned table (FB-10, 11, 13, 14, 16, 17, 20).
- Generic-response and byte-identical guarantees are listed and testable (conventions §5 last paragraph).
- Request-id header outside the body makes 404 byte-comparison feasible (conventions §3).
- `FakeProvider`, `FakeEmbedder`, controllable clock and trusted-peer hooks are planned (FB-16, FB-17, FB-03), which the rate-limit and AI T1 tests need.

## Verdict
**APPROVE WITH CHANGES.** Phase 5 planning is testable. Blocking before the Phase 5 gate is closed: F-01 (AI/browser gates in the DoD), F-02 (analytics codes), F-03 (QA evidence in Done), F-05 (Sprint 5 inputs). F-04 is a recommendation for the user's decision on DEC-160. All other findings can be fixed in the Tech Lead's v0.2 without re-review by QA.
