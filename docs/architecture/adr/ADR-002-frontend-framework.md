---
title: "ADR-002: Frontend framework — React + TypeScript + Vite"
owner: Solution Architect
status: Accepted (Architect decision DEC-039, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §11, §15.4, §15.5, NFR-040, NFR-050, DEC-009, DEC-039]
---

# ADR-002: Frontend framework — React + TypeScript + Vite

## Context
PRD §9.3 baseline: React + TypeScript + Vite. DEC-009: record the baseline and flag concerns; do not re-select.

## Decision
Adopt the baseline: a React SPA in strict-mode TypeScript, built with Vite. The Vite dev server proxies `/api` to the backend, so the browser sees one origin (needed for the cookie design in ADR-014). Production build: static assets served same-site with the API (deployment-topology.md).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Next.js (SSR) | SSR, routing built in | Needs a Node server, more hosting surface | Not needed; DEC-009 baseline |
| Vue / Svelte | Smaller bundles | Different ecosystem from baseline (shadcn/ui is React) | DEC-009 |

## Consequences
- No SSR: the public portal page `/w/{workspace-name}` is client-rendered. That is acceptable because SEO is not an MVP goal.
- **Concern flagged:** none blocking.

## Verification
`tsc --noEmit` strict in CI; Vitest suite (ADR-011). No external facts used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073) | Solution Architect |
