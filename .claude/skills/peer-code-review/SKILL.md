---
name: peer-code-review
description: Tech Lead review of a proposed SupportAI code change (diff) before it is shown to the user for approval. Use for every backend, frontend, test, or infra diff in Phase 6+.
---

# Peer code review

## Inputs
The proposed diff, the backlog task / user story (US-###), API contract, accepted ADRs, coding standards.

## Checklist
**Correctness**
- [ ] Implements the task's acceptance criteria — nothing more, nothing less.
- [ ] Edge cases and error paths handled; status transitions validated by backend rules.

**Contract & architecture**
- [ ] Matches `docs/api/openapi.yaml` and accepted ADRs; no unapproved new dependency.
- [ ] Handlers thin, business rules in services, tenant-scoped repositories (PRD §10).

**Security & tenancy**
- [ ] Run `tenant-isolation-check` on any change touching tenant-owned data.
- [ ] Authorization enforced on the backend; internal notes never in customer responses.
- [ ] Input validation; no secrets or unnecessary PII in logs; no raw SQL string building.

**Tests**
- [ ] Unit/integration tests added for new behaviour, including negative/cross-tenant cases.
- [ ] Tests actually assert outcomes (no empty or skipped tests).

**Quality**
- [ ] Follows coding standards; readable; no dead code; migrations for schema changes.
- [ ] UI: loading/empty/error/success states; accessibility basics.

## Output
`docs/reviews/<task-id>-code-review.md`: findings (severity: blocker / major / minor / nit, file:line, fix) and verdict APPROVE / REQUEST CHANGES. Only APPROVE-d diffs are presented to the user.
