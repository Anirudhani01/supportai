---
title: "ADR-001: Modular monolith with a separate SPA frontend"
owner: Solution Architect
status: Accepted (Architect decision DEC-039, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §1, §9.1, §9.2, §10, §15.5, NFR-035, NFR-050, DEC-009, DEC-036, DEC-039]
---

# ADR-001: Modular monolith with a separate SPA frontend

## Context
PRD §9.1 proposes a modular monolith: one FastAPI application, one PostgreSQL database, domain modules, a separate React frontend, and an optional lightweight worker. The MVP is a local controlled demo for one part-time developer (Q-020, Q-021). NFR-050 asks for modular backend domains; NFR-035 asks that ingestion not block request handling.

## Decision
- One backend codebase, deployed as **two process types from the same image**: `api` (FastAPI/Uvicorn) and `worker` (background jobs, ADR-019). On a constrained host, the worker can run embedded in the API process (`WORKER_MODE=embedded`) so the embedding model is loaded only once.
- One PostgreSQL database (with pgvector). No Redis, no message broker, no object storage.
- Backend domain modules (PRD §10): `auth`, `accounts` (users, sessions, reset tokens), `organizations` (orgs, memberships, invitations, categories), `tickets`, `conversations`, `knowledge`, `ai`, `notifications`, `analytics`, `audit`, `platform` (rate limiting, security events, jobs, email outbox). `teams` stays reserved.
- Module rules: each module owns its tables and exposes a service interface. Other modules call that service and never import its repositories. Cross-module side effects (for example ticket created → notifications plus audit) are explicit service calls inside the same database transaction. No event bus in the MVP.
- Frontend: a separate SPA (ADR-002). In local development and in any deployment it is served same-site with the API (ADR-014).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Microservices | Independent scaling | Operational cost, distributed transactions, conflicts with zero-cost goal | Not needed at demo scale |
| Single process with no worker | Simplest | Ingestion of a 5 MB document blocks requests (NFR-035) | Worker is cheap; embedded mode keeps the single-process option |
| Monolith with no module boundaries | Faster start | Weak testability, isolation reviews harder | NFR-050 |

## Consequences
- Positive: one deployable unit; atomic transactions across modules (for example a ticket, its history, audit and notifications commit together).
- Negative: module boundaries are a convention. The Tech Lead enforces them with import-lint rules (Phase 5).
- Follow-up: the Tech Lead defines the folder layout and import rules; DevOps defines the Compose services (deployment-topology.md).

## Verification
Import-lint check in CI; architecture review; the worker starts and processes a job in both modes. No external facts used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as Phase 3 baseline by the user (DEC-073); to be validated through implementation and tests | Solution Architect |
