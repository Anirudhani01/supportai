---
title: "ADR-011: Testing, containers, API docs and source control (Pytest, HTTPX, Vitest, Docker Compose, OpenAPI, Git/GitHub)"
owner: Solution Architect
status: Accepted (Architect decision DEC-039, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §9.3, §17, §21, NFR-005, NFR-051..053, NFR-084, DEC-009, DEC-039]
---

# ADR-011: Testing, containers, API docs and source control

## Decision
| Concern | Baseline (adopted) | Architecture notes |
|---|---|---|
| Backend tests | Pytest + HTTPX (FastAPI TestClient/AsyncClient) | Integration tests run against a real PostgreSQL+pgvector container (not SQLite), because RLS, triggers and composite FKs must be exercised. Two cross-tenant suites: API-level and **data-layer level** (connect as `supportai_app`, set another tenant's context or none, attempt reads/writes; NFR-084). `FakeProvider` for Gemini; `FakeEmbedder` for embeddings (ADR-009); the Mailpit HTTP API asserts emails. Role bootstrap runs in the test DB exactly as locally (same idempotent script). |
| CI shape (DevOps F-04; DevOps owns `ci-cd.md` in Phase 5) | GitHub Actions (free tier, UNVERIFIED) | Default job: lint, type-check, backend tests against a pgvector service container with `FakeEmbedder` and `FakeProvider`, frontend tests, secret scan, dependency audit, image build. **Separate cached job** (nightly or manual): real MiniLM model, dimension assertion, one retrieval smoke test; pip and HF caches. Cross-tenant suites run on every change touching tenant data. **No AI provider calls in CI.** Tool names (ruff, eslint, mypy …) are the Tech Lead's choice |
| Frontend tests | Vitest (+ Testing Library) | HTTP wrapper refresh logic, guards, forms. |
| Containers | Docker Compose | Services: `db`, `api`, `worker`, `web`, `mailpit` (deployment-topology.md). **Concern:** Docker Desktop licensing applies to larger organizations. For a personal/demo project, Podman or Colima are free alternatives that run the same Compose file. Noted, not a blocker. Target runtime: Docker Engine / Compose v2; Podman is best effort (DevOps F-14). |
| API docs | FastAPI OpenAPI/Swagger | Contract owner is the Tech Lead (Phase 5). Swagger UI is disabled outside development. |
| Source control | Git + GitHub free tier | No commits without user permission (CLAUDE.md). |

## Alternatives considered
SQLite for tests: rejected (no RLS, no pgvector). Testcontainers vs a Compose test DB: Tech Lead choice.

## Consequences
CI needs Docker. GitHub Actions free minutes are a cost dependency for CI only; local runs remain free.

## Verification
CI runs both cross-tenant suites on every change touching tenant data (`tenant-isolation-check`). Per user requirements DEC-073(1)–(3), the data-layer suite, the no-RLS-bypass role checks and the definer self-validation tests (tenant-isolation.md §3.4a, §5.3) are mandatory CI gates. External licensing facts are **UNVERIFIED** (RSK-028).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | DevOps F-04 (FakeEmbedder, CI shape, cached real-model job), F-14 (target runtime) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073); DEC-073(1)–(3) CI gates named | Solution Architect |
