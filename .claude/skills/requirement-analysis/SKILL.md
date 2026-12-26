---
name: requirement-analysis
description: Analyse SupportAI requirements (PRD sections, MVP scope, user stories, business rules) for completeness, ambiguity, conflicts, and testability. Use when reviewing the PRD, self-checking BA output, or reviewing requirements before a gate.
---

# Requirement analysis

## Inputs
The artifact(s) under review, plus the PRD baseline and `docs/governance/` logs.

## Checks — for each requirement / story
1. **Traceable:** cites a PRD ID/section or a recorded user decision (DEC/Q answer).
2. **Unambiguous:** no undefined terms ("appropriate", "suitable", "according to policy", "as needed") left unresolved.
3. **Testable:** a pass/fail check can be written; acceptance criteria exist.
4. **Consistent:** priority does not conflict with scope, success criteria (PRD §16.2), screens (§8), or schema (§12).
5. **Complete:** actor, trigger, preconditions, main flow, error/edge cases, permissions, tenant scope.
6. **Feasible within constraints:** no paid service required (PRD §9.4).
7. **No invention:** flag anything not supported by a source.

## Output
A findings table appended to the review record:

| # | Ref | Type (gap / conflict / ambiguity / untestable / invented / risk) | Finding | Proposed question or fix | Blocking? |

Each blocking finding becomes a Q-### (via `decision-log`). Never resolve a finding by assuming an answer.
