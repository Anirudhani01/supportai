---
title: Branching, Commit and Pull-Request Conventions
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: (pending) DevOps Engineer
approved_by: (pending Phase 5 gate)
source_refs: [CLAUDE.md rules 7-8 and "Code-change protocol", DEC-004, DEC-010, DEC-120, DEC-158, DEC-170, ADR-011]
---

# Branching, Commit and Pull-Request Conventions

## Purpose
How code will move from an approved feature batch into the repository once Phase 6 starts. **Nothing here is done now:** no branch, commit, push or merge happens without explicit user permission each time (CLAUDE.md rule 8, DEC-004). The Coordinator performs git actions; agents never do.

## Content

### 1. Current state and user decision
The repository is initialised with no commits; the current branch is `master`. **User decision (Q-100, DEC-170):** the primary branch is `main`; it is renamed before the first commit; the first commit happens only when Phase 6 starts and the user gives the go-ahead.

### 2. Model (DEC-158): trunk-based with short-lived batch branches
- One long-lived branch: `main`. It must always build and pass CI.
- One short-lived branch per **feature batch** (DEC-120): `batch/<FB-id>-<slug>`, for example `batch/FB-04-login-signup`. Spikes: `spike/<slug>`. Doc-only changes: `docs/<slug>`. Fixes after apply stay on the batch branch until merged; later defects: `fix/<DEF-id>-<slug>`.
- A batch branch lives only for that batch. No release branches in the MVP (local demo exit, Q-067); a release is a tag on `main`.

### 3. Flow per batch (maps the DEC-120 protocol to git)
1. User approves the batch (after Tech Lead review and QA evidence). 2. With permission, the Coordinator creates `batch/...` from `main`. 3. Developer agents APPLY the approved diff. 4. Tests run; results reported. 5. With permission, the Coordinator commits. 6. With permission, push and open a PR (if GitHub is used). 7. CI green + review record linked → with permission, merge (squash) to `main`. 8. Branch deleted after merge (with permission).

### 4. Commits: Conventional Commits
`<type>(<scope>): <summary>` - types `feat, fix, test, refactor, docs, chore, build, ci, perf, security`; scope = module (`tickets`, `auth`, `frontend-chat`, `db`). Summary imperative, ≤ 72 chars. Body: what and why, story IDs (`Refs: US-042, BR-046, FB-12`), migration note if any. Commit messages end with the attribution lines required by the session at that time. Never commit `.env`, secrets, keys, real data or large binaries (model weights are baked in the image, not the repo).

### 5. Pull requests
Title = batch id + name. Body: scope, stories and ACs, files, migrations (forward-only flag), tests run with actual results, links to `docs/reviews/<FB-id>-code-review.md` (peer-code-review + tenant-isolation-check) and the QA evidence, the user approval reference (date / DEC), risks. Merge method: squash. Required checks: CI lint, types, tests, data-layer suite, isolation suite, contract test, secret scan.

### 6. Tags and versions
Semantic versions on `main`: `v0.<sprint>.0` at each approved sprint, `v1.0.0` at the Phase 8 go decision. Tags only with user permission.

### 7. Protected actions (always ask)
Force push, history rewrite, branch deletion, `reset --hard`, rebase of shared branches: never without explicit permission; force push and `reset --hard` are denied by `.claude/settings.json` (DEC-005).

## Assumptions (ASM-IDs)
- ASM-044: GitHub is the remote once the user chooses to push (ADR-011 baseline); none is configured now.

## Risks (RSK-IDs)
None new.

## Open questions (Q-IDs)
None (Q-100 answered by DEC-170).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review. Q-100 decided (DEC-170): primary branch `main`, renamed before the first commit, first commit only when Phase 6 starts with user OK; QA evidence added to the batch flow and PR body | Technical Lead |
