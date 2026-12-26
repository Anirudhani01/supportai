---
title: Test Plan (MVP)
owner: QA Engineer
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by:
approved_by:
source_refs: [PRD §16, §17, §21, mvp-scope.md, roadmap.md, test-strategy.md@0.2, backlog.md@0.1, sprint-plan.md@0.1, definition-of-done.md@0.1, conventions.md@0.1, user-stories.md@1.7, permission-matrix.md@1.5, DEC-046, DEC-073, DEC-091, DEC-120, DEC-146, DEC-147, DEC-149, DEC-161, DEC-162, ADR-011, ADR-016]
---

# Test Plan (MVP)

> v1.0-rc (In Review). Schedule mapped to the Technical Lead's seven sprints (Sprint 0 to 6) and 24 feature batches (FB-00 to FB-23). Sprints are scope-based, with a review after every sprint, not calendar dates (Q-101, DEC-170). DEC-149, DEC-160 and DEC-161 were approved in DEC-170, so earlier "(pending)" markers on them no longer apply.

## 1. Scope
All P0 stories US-001 to US-071 (see `traceability.md`). P1 and P2 items are not tested. The release is the MVP local-run demo with fictional data (Q-020, Q-021).

Test-case coverage planned by theme (seed set in `test-cases.md` is the high-risk subset; the rest is derived per batch):
| Theme | Seed TCs | Full-coverage plan |
|---|---|---|
| Cross-tenant API, per resource type | TC-001 to TC-016 | Generated per endpoint from OpenAPI |
| Cross-tenant data layer (U1 to U4) | TC-017 to TC-028 | Written once, rerun on every DB change |
| Internal-note visibility | TC-029 to TC-032 | |
| Verified-email, invitation, join, registration (DEC-024/028/057) | TC-033 to TC-046 | |
| Customer lookup, password change | TC-047 to TC-051 | |
| Ticket status and permissions | TC-052 to TC-058 | Per-role matrix expansion |
| AI behaviour | TC-059 to TC-069 | Evaluation set of 100 questions total across the two demo companies (DEC-169, DEC-170) |
| Rate limits and anti-lockout | TC-070 to TC-075 | |
| Deleted-source chip | TC-076 | |
| Accessibility, performance | TC-077 to TC-080 | Per screen state from designs |
| Staff portal and neutral state (DEC-092) | TC-081, TC-082 | |
Still to be written (derived when the batch is proposed): onboarding checklist (US-003), org profile (US-011), categories (US-069), article lifecycle and upload (US-028 to US-033, US-071), notifications (US-054 to US-058, US-070), feedback (US-059), dashboards (US-060 to US-062), audit (US-063, US-064), operator (US-066), pagination and search (US-040, US-053), password reset (US-008, US-009).

## 2. Approach
As in `test-strategy.md`. Highest risk first: tenant isolation, association rules, internal notes, AI safety, then core ticket flow, then the rest. Testing is per batch (RSK-017): QA executes the batch's TCs on the proposed code (DEC-120 step "automated tests run on the proposed code") and again after APPLY; Sprint 6 adds the full-suite and load pass, not first-time testing.

## 3. Schedule mapped to sprints and feature batches
| Sprint | Batches | QA activity | Sprint exit (QA evidence) |
|---|---|---|---|
| 0 | FB-00 spike, FB-01 scaffold, FB-02 DB foundation | Review spike numbers (Argon2 latency, memory, PDF limits) against NFR-030 and the 3 GB budget; environment entry checks; seed-script check; specify and review the data-layer suite (TC-017 to TC-026) and startup tests (TC-023 step 4, TC-027); agree fixtures F1 and evidence format with Automation | Data-layer suite and no-bypass checks green in CI with recorded CI run; startup fail-fast tests green |
| 1 | FB-03 platform, FB-04 signup/login, FB-05 reset/profile | Rate-limit and client-IP cases (TC-070, TC-073, TC-074 in-process, RSK-057); login non-disclosure (TC-046, TC-075); password change and reset (TC-050, TC-051); verified flag (TC-040); accessibility of auth screens (TC-077); DEC-076 test | US-001, 004, 005, 006, 008, 009, 010 TCs executed; anti-lockout green; generated cross-tenant suite for auth resources |
| 2 | FB-06 orgs/categories, FB-07 invitations, FB-09 portal, FB-08 members | TC-002, TC-006, TC-007, TC-008, TC-012, TC-014, TC-015, TC-019 to TC-021, TC-024, TC-033 to TC-045, TC-071, TC-072, TC-081, TC-082; new TCs for US-003, US-011, US-069; first generated cross-tenant suite | Isolation suites green for all org, membership, invitation, portal routes; DEC-024/028/057 TCs 100 percent |
| 3 | FB-10 notifications core, FB-11 tickets core, FB-12 workflow, FB-13 messaging | TC-001, TC-003, TC-009, TC-013, TC-016, TC-025, TC-029 to TC-032, TC-047 to TC-049, TC-052 to TC-058; concurrency cases (take race, assignment vs deactivation, T-08 sweep); notification TCs | Isolation suites extended to tickets, messages, notifications; internal-note TCs green at API and DB |
| 4 | FB-14 articles, FB-15 upload, FB-16 indexing/retrieval | TC-005, TC-066, retrieval isolation suite with the cached real-model job; new upload TCs (5,242,880 / 5,242,881 boundary, spoofed type, encrypted, bomb, temp file removal); article lifecycle TCs | Retrieval isolation green; no partial chunk sets |
| 5 | FB-17 AI pipeline, FB-18 chat/escalation, FB-19 staff conversation | Deterministic AI layer T1 with FakeProvider (TC-031, TC-059 to TC-066, TC-068, TC-069, TC-076, TC-004); **manual T2 quality run** (TC-067) under DEC-146/147 once Judge 2 is named (Q-097) and the user supplies the key at runtime; evaluation set (100 questions total: 40 direct, 20 multi-article, 15 insufficient evidence, 10 ambiguous, 10 injection, 5 cross-company; articles authored by the user, team reviews) delivered before FB-17 review (TASK-173); T2 limited to 100 Gemini requests per day, so one pass takes a day and 3 passes about 3 days | Refusal, isolation, injection 100 percent in T1; T2 report with two-judge assessments or an explicit "not met by DEC-146/147 standard" disclosure |
| 6 | FB-20 feedback, FB-22 notifications UI, FB-21 analytics, FB-23 hardening | TC-010, TC-011 (DEC-162), TC-079; accessibility pass on all screen states (TC-077 to TC-079, axe plus manual keyboard and screen reader); TC-080 load run; TC-028 post-restore run; full generated cross-tenant suite; manual Safari smoke; T2 re-run on the release candidate if the AI pipeline changed | Inputs ready for Phase 7; no feature work in FB-23 |
| Phase 7 | all | Full regression, retest of defects, AI quality run 2 on the release candidate (if required), test summary report | Release gate input |
Every batch: P0 smoke on merge; isolation suites on any change touching tenant data; a QA exit note per sprint. The T2 run needs both a named human Judge 2 and the user's presence for the key: both must be arranged before Sprint 5 exit (RSK-060, Q-097, Q-102).

### 3a. Feature batch to test-case mapping
"New" means a case derived when the batch is proposed (not yet in test-cases.md). Cross-tenant and limit/limit+1 cases apply to every batch that adds tenant-owned data or fields (backlog "Standard review checklist").
| FB | Named TCs (seed) | New TCs to derive |
|---|---|---|
| FB-00 | none (QA reviews spike report) | n/a |
| FB-01 | TC-027 | Health endpoints return no tenant data; error envelope shape; unknown route renders not-found page |
| FB-02 | TC-017 to TC-026 | Migration up on empty DB; downgrade of plain-schema revisions |
| FB-03 | TC-070, TC-072 (rate part), TC-073, TC-074 | Job runner, stale-lock recovery, outbox sends only to returned address (TC-024 step 7) |
| FB-04 | TC-014, TC-045 (owner part), TC-046, TC-051 (steps 1-2), TC-075, TC-077 | Refresh rotation, reuse detection, CSRF header/Origin, no token in web storage |
| FB-05 | TC-040, TC-050 (DEC-076), TC-051 (steps 3-6), TC-015 step 3 | Reset 202 identical for existing/unknown/throttled; Mailpit exactly one email |
| FB-06 | TC-002, TC-006, TC-012 | Setup status counts (DEC-111), reserved workspace names, ETag/If-Match |
| FB-07 | TC-008, TC-019, TC-020, TC-021, TC-024, TC-033 to TC-043, TC-072 | Wrong-account accept mismatch with no email; link not retrievable after creation |
| FB-08 | TC-007, TC-014, TC-036 | Last-owner mutual demotion, action matrix per viewer |
| FB-09 | TC-044, TC-045, TC-070, TC-071, TC-081, TC-082 | Unknown workspace 404 without hints, JOIN_FAILED byte-identical |
| FB-10 | TC-009 | Summary at most 5 items; multi-membership user sees active org only |
| FB-11 | TC-001, TC-013, TC-016, TC-029, TC-047, TC-048, TC-049 | Reference numbering gap-free under concurrency; search never matches message text |
| FB-12 | TC-052 to TC-058 | History endpoints, audit one row per accepted change |
| FB-13 | TC-003, TC-025, TC-029 to TC-032, TC-056 | Message limit 10,000 / 10,001; signed cursor cannot be forged to another ticket |
| FB-14 | TC-005 | Derived state mapping (DEC-142), ARTICLE_INDEXING on write |
| FB-15 | none | Upload suite (see Sprint 4) |
| FB-16 | TC-005, TC-066 | No partial chunk set, late run changes nothing, dimension 384 |
| FB-17 | TC-031, TC-059 to TC-067, TC-065, TC-064 | Prompt-capture assertions; breaker 5/60 s; secrets absent from logs |
| FB-18 | TC-004, TC-068, TC-069 (DEC-161 approved), TC-076 | Double-submit escalation; confirm counted once |
| FB-19 | TC-004 steps 3-4, TC-076 step 4 | Staff tab shows no source chips (DEC-124) |
| FB-20 | TC-010 | One rating per ticket, kept after reopen, no comments to staff |
| FB-21 | TC-011 | Known data set bucket counts (BR-110), AI counts (US-061) |
| FB-22 | TC-009, TC-079 | Polling pauses when tab hidden; text built from type and reference only |
| FB-23 | TC-017 to TC-028 full, generated TC-001 to TC-016 expansion, TC-077 to TC-080 | Log scan, fresh-clone setup, seed scripts, security review record |

## 4. Responsibilities
| Role | Responsibility |
|---|---|
| QA Engineer | Strategy, plan, test cases, manual and exploratory tests, defect records, evidence review, test summary report, **Safari manual smoke**, AI evaluation set and harness content (TASK-173), coordination of the T2 run. QA does **not** act as a judge in the DEC-146/147 evaluation |
| Judge 1 (Project owner, user) | Independent assessment of evaluation items; supplies the Gemini key at runtime |
| Judge 2 (human support agent, to be nominated, Q-097) | Independent assessment of evaluation items |
| Automation Test Engineer | Implement and maintain automated suites (API, data layer, E2E incl. WebKit, load scripts, accessibility scans), CI integration, fixtures |
| Backend and Frontend Developers | Unit and integration tests for own code; fix defects; do not mark tests passed for QA |
| Tech Lead | Approves defect priority, accepts S3 exceptions, reviews isolation evidence, owns sprint plan and DEC-149 values |
| Solution Architect | Answers design questions behind tests, reviews data-layer suite against tenant-isolation.md |
| DevOps Engineer | CI pipeline, environments, seed targets, backup/restore, secret handling (no Gemini key in CI) |
| Product Manager | Accepts S3/S4 trade-offs, confirms AI quality results as business acceptance |
| Coordinator | Registers ASM/RSK/Q items, runs gates |

## 5. Tooling proposals (nothing installed; each needs Tech Lead alignment with ADR-011 and user approval before install)
| Need | Proposal | Cost |
|---|---|---|
| Backend unit/integration/API | pytest, pytest-asyncio, httpx test client (if consistent with ADR-004 stack) | Free |
| Real DB for tests | Testcontainers or Compose PostgreSQL + pgvector (ADR-011) | Free |
| OpenAPI-driven negative and isolation sweep | Schemathesis, or a custom generator over the OpenAPI document | Free |
| Data-layer suite | pytest with psycopg connecting as `supportai_app` / `supportai_worker` | Free |
| E2E and visual state checks | Playwright (Chromium, Firefox, WebKit) | Free |
| Accessibility | axe-core via Playwright; manual NVDA + Firefox and VoiceOver + Safari | Free |
| Load | k6 or Locust with the DEC-046 mix | Free |
| Email | Mailpit API to read codes and reset links (ADR-012) | Free |
| AI evaluation | Own script calling the real API with the evaluation set, storing prompt capture, answer, sources and judge sheets. **The key is read from the user's runtime environment for the process lifetime only; the script never persists, logs or prints it, and refuses to run when `CI` is set** | Free (Gemini free tier, quota-paced) |
| Test management | Markdown in `docs/testing/`; defects in `defects.md` | Free |

## 6. Browsers and devices (DEC-091, DEC-146(3), amended by DEC-171)
Baseline: latest two versions of Chrome, Firefox, Safari; responsive 320 to 1920 px; keyboard and touch. Microsoft Edge is out of scope: neither tested nor claimed as supported (DEC-171).
- **Automated (CI):** Chromium, Firefox, Playwright WebKit.
- **Manual smoke, mandatory (DEC-146(3)):** real **Safari** only (DEC-171), alongside the automated runs. Journeys: owner signup and login; invitation accept (3 steps); customer portal register, login, chat to escalation; agent takes and replies to a ticket with an internal note; knowledge article publish; notifications bell; cookie refresh across a page reload. Run at the end of Sprint 2, Sprint 5 and in Phase 7; record browser versions, date, build id and result per journey.
- If a real device (phone or tablet) cannot be tested, the test summary report says so explicitly (DEC-091).
- Safari 27.2 verified present on the user's machine 2026-12-26 (DEC-171; Q-104 resolved; ASM-049 now Safari only).

## 7. Entry and exit criteria
As in `test-strategy.md` §9. Plan-specific additions:
- A CI check fails if a tenant-owned endpoint in OpenAPI has no generated isolation case (proposal).
- A merge touching migrations, policies, grants, triggers or definer functions requires the data-layer suite and the §3.4a checks green.
- Rate-limit TCs (TC-049, TC-069, TC-070 to TC-073, TC-075) take limit values from one parameter table, so they follow the user's decision without rewriting: ADR-016 values (approved) and the **(pending)** values of DEC-149 (customer lookup 20/h per staff membership and 200/h per org; invitation create + re-issue 30/h per admin membership; wrong current password 10 failures/h per account, not counted toward the NFR-091 soft lock; body caps 256 KiB JSON, 44 MiB article, 6 MiB upload) and DEC-161 (chat 5/min, 20/h per customer membership, 300/h per org). Each key is tested at limit and limit+1.

## 8. Risks (QA view; real IDs registered in `risks.md`)
| ID | Risk | Impact | Likelihood | Mitigation | Owner |
|---|---|---|---|---|---|
| RSK-056 (was RSK-QA-1) | AI quality judged by humans is subjective and Gemini output varies run to run | Disputed pass/fail on the 90 percent criterion | Medium | Rubric, two separate judge assessments with recorded resolution (DEC-146/147), 3 runs per question, store raw outputs, fixed model id and parameters | QA |
| RSK-035 (existing; was RSK-QA-3) | T-DL residual: app-role SQL with a minted session can create an active agent or change a password; cannot be asserted as passing | False confidence if reported as covered | Certain (known) | Report as known residual, accepted only for fictional-data demo | QA, Architect |
| RSK-057 (was RSK-QA-4) | Shared-IP in local Compose makes per-IP limit tests unrealistic (ADR-016) | Rate-limit TCs flaky or untestable end to end | High | Per-IP tests in-process with explicit peer address or via trusted test peer; UI tests only for per-account limits | Automation |
| RSK-058 (was RSK-QA-5) | Gemini free-tier quota or availability blocks the T2 run; model change alters results; the key is mishandled | AI criteria unverified at gate, or secret exposure | Medium | Schedule early, pace to quota, record model id, FakeProvider separate; key only at runtime, never stored or reported (DEC-146); script refuses to run in CI | QA |
| RSK-059 (was RSK-QA-7) | Timing-based non-disclosure checks flaky on a shared laptop | False failures or passes | Medium | Compare status, body, shape deterministically; timing as statistical comparison with documented tolerance, else "observed, not proved" | Automation |
| RSK-060 | Judge 2 (human support agent) not nominated in time (Q-097), or key not available | T2 run cannot meet the DEC-147 standard; Sprint 5 exit and release criterion 3 at risk | Medium | Ask before Sprint 5; if unavailable, report with disclosure and no "two human judges" claim; do not substitute an AI judge silently | Coordinator, user |
| RSK-061 | Safari is covered only by manual smoke and Playwright WebKit (DEC-146(3), DEC-171); engine or version differences surface late. (DEC-146 cites RSK-054 for this, but RSK-054 is the Q-098 risk in `risks.md`; this entry is the browser risk) | Browser-specific defects found late | Medium | Manual smoke at Sprint 2, 5 and Phase 7; record versions | QA |
Closed since v0.1: RSK-QA-2 (sprint plan now exists), RSK-QA-6 (Phase 4 approved, DEC-163), RSK-QA-8 (DEC-149 values proposed; parametrised until approved, ASM-050).

## 9. Open items for the user and Coordinator (real IDs)
1. **Q-097 (open)**: name Judge 2, a human support agent, before the AI evaluation starts (DEC-147).
2. **Q-102**: resolved (DEC-169): key via temporary runtime environment variable or secure local secret input; budget 100 Gemini requests per day; stop at the budget; no paid upgrade; resume next day. (QA never stores or reads `.env` files.)
3. **Q-103**: resolved (DEC-169, DEC-170): 100 questions total across the two demo companies: 40 direct, 20 multi-article, 15 insufficient evidence, 10 ambiguous, 10 prompt injection, 5 cross-company; 90 percent over the 60 answerable, 100 percent over the 30 safety questions, ambiguous pass on clarification or human offer; the user is the primary author of the fictional articles, the team reviews.
4. **Q-104**: resolved (DEC-171): Safari 27.2 present; Edge out of scope.
5. DEC-149 and DEC-161 were approved by the user (DEC-170); the parameter table in §7 now holds approved values. Remaining open: Q-097 (Judge 2).
6. Document gaps noticed (reported, not changed): (a) US-001 AC4, US-018 AC3, US-067 AC7, US-068 AC11 still say final values are set by the Architect (Q-034) while ADR-016 sets them; (b) NFR-091 lock threshold read from `nfr.md` at implementation (TC-075); (c) automation-framework.md uses the ID Q-095 for the evaluation set category mix, but Q-095 is already used in `open-questions.md` for the closed-ticket rating decision; renumber (this plan uses Q-103).

## 10. Deliverables
`test-strategy.md`, `test-plan.md`, `test-cases.md` (this set, v1.0-rc); later `test-execution.md`, `defects.md`, `test-summary-report.md`.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | QA Engineer |
| 0.2 | 2026-12-26 | Schedule mapped to Sprints 0-6 and FB-00..FB-23 with batch-to-TC mapping; DEC-146/147 conditions; manual Safari and Edge; DEC-149/161 parameters; real ASM/RSK/Q IDs | QA Engineer |
| 0.3 | 2026-12-26 | Microsoft Edge removed from browser baseline, smoke and risks per DEC-171 (amends DEC-091, DEC-146(3)); Safari manual smoke stays mandatory | QA Engineer |
| 1.0-rc | 2026-12-26 | Release candidate for approval (status In Review). Evaluation set 100 questions total and thresholds per DEC-169/DEC-170 (replaces "30 per org"); 100 requests per day Gemini budget reflected in Sprint 5; Q-102, Q-103 closed; DEC-149 and DEC-161 recorded as approved | QA Engineer |
