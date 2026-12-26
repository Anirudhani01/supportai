---
title: Sprint Plan (Phase 6)
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: Solution Architect (docs/reviews/phase-5-architect-review.md, APPROVE WITH CHANGES), QA Engineer (docs/reviews/phase-5-qa-review.md, APPROVE WITH CHANGES)
approved_by: (pending Phase 5 gate)
source_refs: [PRD §18 (phases 1-7, Milestones 1-5), docs/product/roadmap.md, docs/planning/backlog.md v1.0-rc, docs/planning/definition-of-done.md v1.0-rc, docs/testing/test-plan.md §6, DEC-068, DEC-119, DEC-120, DEC-146, DEC-147, DEC-159, DEC-161, DEC-162, DEC-169, DEC-170, DEC-171]
---

# Sprint Plan

## Purpose
Sequences the feature batches of `backlog.md` into seven sprints (Sprint 0 to Sprint 6) aligned with the PRD §18 milestones. **Sprints are scope-based with no calendar dates, and the user reviews and approves after every sprint (Q-101, DEC-170).** Nothing starts before the Phase 5 gate is approved (DEC-119; Phase 4 approved, DEC-163).

## Content

### 1. How a sprint runs (DEC-120)
For each batch, in dependency order: Tech Lead confirms scope and the contract delta → developer agents PROPOSE (diff only) → automated tests and the batch's QA test cases run on the proposed code → Tech Lead `peer-code-review` + `tenant-isolation-check` (record in `docs/reviews/<FB-id>-code-review.md`) → Coordinator presents the batch (summary + full diff) → **one user approval** → APPLY → tests and QA cases re-run, actual results and evidence recorded → git actions only with explicit permission (`branching-strategy.md`). At sprint end: QA exit note, sprint review, governance logs updated, **user approves the sprint**.

Batches in the same sprint without a dependency between them may be proposed in parallel, but are approved and applied one at a time so each review stays small.

### 2. Sprint overview
| Sprint | PRD milestone / phase | Batches | Goal (demoable outcome) |
|---|---|---|---|
| 0 | M1 Foundation (PRD phase 1) + DB layer | FB-00, FB-01, FB-02a, FB-02b | Spike answered; app skeletons run in Compose; database roles, baseline schema, RLS, triggers and definer functions pass the data-layer and no-bypass suites |
| 1 | M2 Multi-tenancy, part 1 (PRD phase 2) | FB-03, FB-04, FB-05 | An owner can sign up, log in, log out, reset a password and edit the profile; rate limits and job worker run |
| 2 | M2 Multi-tenancy, part 2 | FB-06, FB-07, FB-08, FB-09 | Owner creates a company, manages categories and settings, invites an agent who activates via code; members admin; customers register or join at `/w/{ws}`; generated cross-tenant API suite in place (FB-06 exit) and extended by every later batch |
| 3 | M3 Helpdesk (PRD phase 3) | FB-10, FB-11, FB-12, FB-13 | Full ticket lifecycle: customer and staff create tickets, agents take and work them, admins assign, statuses per BR-041, reopen, public replies and internal notes; notifications are created |
| 4 | M4 Knowledge (PRD phase 4) | FB-14, FB-15, FB-16 | Admins write or upload articles; publish indexes asynchronously; tenant-scoped retrieval works |
| 5 | M4 AI (PRD phase 5) | FB-17, FB-18, FB-19 | Customers chat with grounded answers, confirm resolution or escalate; staff read the linked conversation; AI failures fall back safely; AI evaluation passed |
| 6 | M5 Product finish (PRD phases 6-7) | FB-20, FB-21, FB-22, FB-23 | Feedback, analytics, notification UI; full isolation suite, load test, seed data, docs: demo-ready MVP running locally |

Tests and isolation checks are done **per batch** (PRD §18 note, RSK-017); Sprint 6 adds the full-suite and load-test pass, not first-time testing.

### 3. Sprint details

**Sprint 0 — Foundation and spikes**
- Order: FB-00 → FB-01 → FB-02a → FB-02b (FB-01 can start on non-image parts while FB-00 runs; FB-02a is reviewed and applied before FB-02b is proposed).
- Spike questions (DEC-068), judged against the `environments.md` resource budget (ASM-024); decisions on image, worker mode or ONNX fallback are the Architect's.
- Prerequisites: tool list approved (DEC-170), each install still asked at execution; branch renamed to `main` and the first commit only with the user's go-ahead when Phase 6 starts (DEC-170); Compose/Docker usage approved per command.
- Architect co-review of FB-02a and FB-02b.
- Exit: data-layer suite, registry completeness test, catalog assertions and §3.4a no-bypass checks green in CI; startup fail-fast tests green (incl. DEC-166); no-store header test green.

**Sprint 1 — Accounts and sessions**
- Order: FB-03 → FB-04 → FB-05.
- Exit: US-001, US-004 (multi-org routing completed in Sprint 2 when organizations exist), US-005, US-006, US-008, US-009, US-010 Done; anti-lockout and limit/limit+1 tests green.

**Sprint 2 — Organizations, invitations, members, portal**
- Order: FB-06 → (FB-07 ∥ FB-09) → FB-08. FB-08 depends on FB-07 for pending rows.
- FB-06 exit: generated cross-tenant API suite harness green for FB-06 routes (review F-16).
- Architect co-review of FB-07 (or FB-07a and FB-07b).
- Exit: US-002, US-003, US-007, US-011..US-014, US-016..US-019, US-064, US-067..US-069 Done; US-015 Done except AC2 (FB-12, tracked); **manual smoke in real Safari recorded** (DoD A17; Edge out of scope, DEC-171).

**Sprint 3 — Helpdesk**
- Order: FB-10 → FB-11 → FB-12 → FB-13.
- Exit: US-015 AC2, US-034..US-047, US-049..US-057 (notification creation; UI in Sprint 6), US-063, US-070 Done with their screens; DEC-164 customer-history tests green.

**Sprint 4 — Knowledge**
- Order: FB-14 → (FB-15 ∥ FB-16).
- Exit: US-028..US-033, US-071 Done; cached real-model CI job green (DO).

**Sprint 5 — AI support workflow**
- Order: FB-17 → FB-18 → FB-19.
- Inputs (QA F-05):
  - DEC-161 (throttled chat message not stored): **approved** (DEC-170); FB-18 unblocked.
  - Q-102 (runtime key and budget): **answered** (DEC-169): key only via a temporary runtime environment variable or secure local input, never stored, logged, reported, in the DB or in CI; ≤ 100 Gemini requests per day, stop at the budget.
  - Q-103 (evaluation set): **answered** (DEC-169, DEC-170): 100 questions across both demo companies; the user authors the fictional articles before FB-17 review; the team reviews them.
  - **Q-097 (Judge 2, a human support agent): OPEN — blocks Sprint 5 exit** (the T2 run cannot be finalised without both judges, DEC-147).
- Exit: US-020..US-027, US-048 Done; DoD A16 met: T1 in CI 100 % on refusal, cross-company and injection cases; T2 manual run ≥ 90 % correctly cited over the 60 answerable questions and 100 % on the 30 safety questions, with ambiguous questions passing on clarification or human offer, two judges recorded separately with disagreements resolved; **manual smoke in real Safari recorded** (A17).

**Sprint 6 — Product finish and hardening**
- Order: (FB-20 ∥ FB-22) → FB-21 → FB-23.
- FB-21 tests follow DEC-162 (agent/customer 403, other org 404).
- Exit: US-058..US-062 Done; FB-23 pass criteria met; Safari smoke before release recorded; inputs ready for Phase 7 (QA) and the Phase 8 release-checklist (including the UNVERIFIED external facts of DEC-056).

### 4. Dependency graph
```mermaid
flowchart LR
  FB00[FB-00 spike] --> FB01[FB-01 scaffold] --> FB02a[FB-02a DB foundation A] --> FB02b[FB-02b DB foundation B] --> FB03[FB-03 platform]
  FB03 --> FB04[FB-04 signup/login] --> FB05[FB-05 reset/profile]
  FB04 --> FB06[FB-06 orgs/categories + isolation harness]
  FB05 --> FB07[FB-07 invitations]
  FB06 --> FB07 --> FB08[FB-08 members]
  FB06 --> FB09[FB-09 portal]
  FB06 --> FB10[FB-10 notifications core]
  FB09 --> FB11[FB-11 tickets core]
  FB10 --> FB11 --> FB12[FB-12 workflow] --> FB13[FB-13 messaging]
  FB08 --> FB12
  FB06 --> FB14[FB-14 articles] --> FB15[FB-15 upload]
  FB14 --> FB16[FB-16 indexing/retrieval]
  FB00 --> FB16
  FB16 --> FB17[FB-17 AI pipeline] --> FB18[FB-18 chat/escalation] --> FB19[FB-19 staff conversation]
  FB11 --> FB18
  FB12 --> FB20[FB-20 feedback]
  FB13 --> FB22[FB-22 notifications UI]
  FB18 --> FB21[FB-21 analytics]
  FB20 --> FB21
  FB21 --> FB23[FB-23 hardening]
  FB22 --> FB23
  FB19 --> FB23
  FB15 --> FB23
```

### 5. Relative load per sprint (sizes from backlog.md)
| Sprint | Batches (size) | Note |
|---|---|---|
| 0 | M, L, L, L | Heaviest risk: DB security layer (split into FB-02a/b) |
| 1 | M, L, M | |
| 2 | L, L, M, M | Largest sprint; FB-07 may split into FB-07a/b |
| 3 | S, L, L, M | |
| 4 | L, M, L | |
| 5 | L, L, S | Includes the evaluation set and the T2 run |
| 6 | S, M, M, L | |

### 6. Roles per sprint
BE and FE propose code; AT writes automated suites inside each batch (incl. the FB-06 isolation harness); DO owns Compose/CI/nginx changes in FB-01, FB-16 (model cache job) and FB-23 (restore drill); QA owns the batch test-case mapping, evidence, sprint exit notes, the evaluation set and the Safari smoke; the user authors the evaluation articles and is Judge 1; TL reviews every batch; the Architect co-reviews FB-02a, FB-02b and FB-07.

## Assumptions (ASM-IDs)
- ASM-045 (sizes), ASM-046 (full-stack batches); see backlog.md.

## Risks (RSK-IDs)
- RSK-053 (large security-critical batches; mitigated by splits and co-review).
- RSK-054: closed (DEC-161 approved).
- RSK-055: Sprint 0 spike may show the embedded worker plus model exceeds the local memory budget; mitigation: DEC-068 separate worker mode, ONNX fallback or a smaller image; any ADR change via the Architect.
- RSK-061: browser coverage limited to Chrome, Firefox and Safari (Edge out of scope, DEC-171).

## Open questions (Q-IDs)
- Q-097: Judge 2 (human support agent) — blocks Sprint 5 exit.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft (7 sprints, DEC-120 batches) | Technical Lead |
| 0.2 | 2026-12-26 | Phase 5 review fixes: FB-02 split; generated isolation suite as FB-06 exit (F-16); Sprint 5 inputs and exit per QA F-05 and DoD A16; Safari/Edge smoke at Sprints 2, 5, 6 (QA F-12); FB-21 per DEC-162; QA evidence and exit note in the sprint flow | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review. Scope-based sprints with review after every sprint (Q-101, DEC-170); DEC-161 approved (FB-18 unblocked); Q-102/Q-103 answered (DEC-169/170); Q-097 remains the only Sprint 5 blocker; Safari-only smoke (DEC-171); tools and `main` branch per DEC-170 | Technical Lead |
