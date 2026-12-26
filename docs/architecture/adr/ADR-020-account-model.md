---
title: "ADR-020: Account model across companies (Q-049, Q-059)"
owner: Solution Architect
status: Accepted — user decision DEC-073 (Q-049 = option A; Q-059 confirmed)
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead, DevOps (Phase 3 reviews)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.1, §12.2, Q-046, Q-049, Q-059, Q-066, DEC-019, DEC-022..025, DEC-027, DEC-028, DEC-030..033, DEC-057, DEC-073, RSK-021, RSK-023, RSK-024, RSK-026, RSK-027, docs/architecture/account-model.md]
---

# ADR-020: Account model across companies

## Context
Q-049: one global identity across companies, or separate credentials per company? Q-059: does "separate credentials per company" survive DEC-024(1)? The full analysis is in `docs/architecture/account-model.md`.

## Decision
**Accepted by the user (DEC-073): option A.** Each person has **one global login** (one email, one password, one `users` row). They hold a **separate membership per company** (`memberships(organization_id, user_id, role, status)`, at most one per company and account). Every request takes its tenant authority from the active membership for the target company (ADR-013).

**Q-059 (confirmed by the user, DEC-073):** per-company passwords are ruled out. Credentials belong to the global account. They are **never** created, overwritten or changed by another company's administrator, or by any invitation, registration or join flow (DEC-022, DEC-024(1), BR-026, BR-140). The only ways to change a credential are the holder's self-service reset by emailed token and the holder's own change with the current password (account-model.md S1).

Safeguards S1–S9 (account-model.md §5) are part of this decision.

**Q-066 follow-ups (user, DEC-073):**
- Staff with more than one active staff membership get a workspace chooser after login. There is no in-app switcher.
- An existing account may create a company.
- A customer's workspace comes from the portal URL. There is no customer switcher.

## Alternatives considered
See account-model.md §3. B (per-company identities) was rejected by the user's Q-059 answer. C (organization-bound sessions) adds friction for little gain, because S6 already re-verifies membership on every request. D (one membership per account) would remove approved cross-company behaviour (US-067, US-068).

## Consequences
- data-model.md applies as drafted for option A. Its §9 "deltas for other options" is kept only as history.
- The [HOLD-049] criteria in the requirements are active. Q-049 "subject to" markers in the architecture documents are removed.
- Account-wide effects are expected and documented: a reset or soft lock applies to every company the person uses (NFR-091, NFR-098 notes; RSK-030).
- RSK-021 is mitigated by design. The data-layer residual is RSK-035, which the user accepted for the fictional-data demo only (Q-071, DEC-073).

## Verification
The cross-tenant credential tests in account-model.md §7 are part of the Definition of Done for auth stories (S9). They are also in the data-layer and API suites (tenant-isolation.md §5). The shared-person fixture holds memberships in both test organizations. No external facts are used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR (pending user decision) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073: option A, Q-059 confirmed (no per-company passwords, credentials never overwritten by another company's admin), Q-066 answers recorded; HOLD markers resolved | Solution Architect |
