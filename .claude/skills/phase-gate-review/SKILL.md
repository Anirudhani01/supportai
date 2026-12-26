---
name: phase-gate-review
description: Run the exit review for a SupportAI lifecycle phase before requesting user approval. Use when a phase's deliverables are complete and reviewed and the Coordinator is preparing a gate decision.
---

# Phase gate review

## Steps
1. Read `docs/governance/phase-status.md` and identify the phase and its expected deliverables (see CLAUDE.md lifecycle table).
2. For each expected deliverable, verify:
   - [ ] File exists at the expected path
   - [ ] Front-matter complete; status is `In Review`
   - [ ] Designated reviewer's findings exist in `docs/reviews/` and are all resolved or explicitly deferred
   - [ ] Every statement traces to the PRD, a prior approved artifact, or a recorded user decision
   - [ ] No unconfirmed assumptions that block the next phase
3. Check governance: open questions that block the next phase; new risks have owner + mitigation.
4. Write `docs/reviews/phase-<N>-gate.md`:
   - Deliverables checklist (pass/fail per item)
   - Blocking issues
   - Non-blocking issues carried forward
   - **Decisions made by each role** during the phase (DEC-IDs, grouped by role; agent decisions marked "user may override")
   - **Decisions awaiting user approval**, including every agent decision touching security, privacy, legal compliance, MVP scope or cost (never auto-approved, DEC-037)
   - **Overridden decisions** (what, by whom, the conflict record, and the impact list)
   - **Open risks and unresolved dependencies**
   - **Impact of this phase's decisions on subsequent phases**
   - Open questions requiring user answer
   - Recommendation: READY / READY WITH CONDITIONS / NOT READY
5. Present a concise summary to the user and ask for approval. Do NOT mark anything Approved or update `phase-status.md` until the user explicitly approves.
