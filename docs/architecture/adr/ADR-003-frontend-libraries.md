---
title: "ADR-003: Frontend libraries — Tailwind CSS, shadcn/ui, React Router, TanStack Query, React Hook Form + Zod, Fetch, Recharts"
owner: Solution Architect
status: Accepted (Architect decision DEC-039, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §8.5, §15.4, NFR-040, NFR-041, NFR-043, DEC-009, DEC-039, Q-040]
---

# ADR-003: Frontend libraries

## Context
PRD §9.3 lists one library per concern. Each row is recorded below as the baseline, with any concern.

## Decision
| Concern | Baseline (adopted) | Notes / concerns |
|---|---|---|
| Styling | Tailwind CSS | None |
| Components | shadcn/ui | Components are copied into the repo (not a runtime dependency) and built on Radix primitives with keyboard and ARIA support. That helps NFR-040; the formal standard is still Q-040 (Phase 4). |
| Routing | React Router | Route tree: public (`/`, `/login`, `/signup`, `/reset`, `/invite/:token`), portal (`/w/:workspace/...`), staff workspace. Route guards are UX only; the backend authorizes (BR-003). |
| Server state | TanStack Query | Also implements notification polling (ADR-017) through `refetchInterval`. |
| Forms | React Hook Form + Zod | Zod schemas mirror the backend Pydantic rules. The backend remains authoritative (NFR-006). |
| HTTP client | **Fetch** (PRD says "Axios or Fetch") | Native Fetch with a thin wrapper: adds the bearer token, retries once after `/auth/refresh` on 401, and sends `credentials: 'include'` only to the refresh/logout endpoints. No extra dependency. |
| Charts | Recharts | ANA-01, ANA-05, ANA-06. Charts also need a text or table alternative for accessibility (Phase 4). |

The access token is held **in memory only**, never in localStorage or sessionStorage (NFR-003, ADR-014).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Axios | Interceptors | Extra dependency for features Fetch covers | PRD allows either; fewer dependencies (NFR-014) |
| Redux / Zustand for server data | Familiar | Duplicates TanStack Query | Not needed; `stores/` stays for UI-only state |

## Consequences
Fewer dependencies to scan. The Fetch wrapper must be unit-tested (refresh flow, concurrent 401s refresh only once).

## Verification
Vitest tests for the HTTP wrapper and form schemas. Accessibility checks follow Q-040 (Phase 4). No external facts used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073) | Solution Architect |
