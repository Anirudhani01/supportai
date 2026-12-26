---
title: Coding Standards (Python/FastAPI and TypeScript/React)
owner: Technical Lead
status: In Review
version: 1.0-rc
last_updated: 2026-12-26
reviewed_by: Solution Architect (docs/reviews/phase-5-architect-review.md F-07, F-08, F-17), QA Engineer (docs/reviews/phase-5-qa-review.md)
approved_by: (pending)
source_refs: [PRD §10, §11, §15.5, §17, §21, ADR-001..ADR-021, DEC-039, DEC-064, DEC-068, DEC-069, DEC-073, DEC-075, DEC-076, DEC-120, DEC-157, DEC-164..DEC-167, DEC-170, tenant-isolation.md §2-§5, security.md, docs/api/conventions.md, docs/reviews/phase-3-tech-lead-review.md N-01/N-02 (lines 174-175)]
---

# Coding Standards

## Purpose
How SupportAI code is written, laid out, checked and tested, for the backend (Python 3.12, FastAPI, SQLAlchemy 2.x sync, Alembic, PostgreSQL 16 + pgvector) and the frontend (React + TypeScript + Vite, Tailwind, shadcn/ui, React Router, TanStack Query, React Hook Form + Zod, Recharts). The stack is fixed by ADR-001..ADR-011; this file only adds conventions.

**The tool list below is approved (DEC-157, user approval DEC-170).** Each install is still asked for at execution time, and no config file is created before the Phase 6 scaffold batch (FB-01) is approved. Versions are pinned at scaffold time.

## Content

### 1. Repository layout (proposed; created in Phase 6 FB-01 only after approval, DEC-006)
```text
/backend
  pyproject.toml            # deps + ruff/mypy/pytest config
  alembic.ini
  app/
    main.py                 # app factory, routers, middleware
    core/                   # config (pydantic-settings, fail-fast), logging (allow-list redaction), errors (ErrorCode, envelope)
    db/                     # engine, sessionmakers (A: request UoW, C: independent), tenant_context hook (ONLY place calling set_config)
    dependencies/           # auth (C1), tenant (C2 TenantContext), permissions
    middleware/             # request id, client IP (DEC-066), body size caps
    modules/
      auth/ accounts/ organizations/ tickets/ conversations/ knowledge/ ai/ notifications/ analytics/ audit/ platform/
        api.py              # thin FastAPI router (HTTP only)
        schemas.py          # Pydantic request/response models (mirror openapi.yaml)
        service.py          # business rules, transactions, cross-module service calls
        repository.py       # tenant-scoped queries; every method takes TenantContext
        models.py           # SQLAlchemy models owned by this module
        policies.py         # permission rules for this module (permission-matrix P-IDs)
    workers/                # job runner (C3), job handlers, housekeeping
  migrations/               # Alembic versions (+ sql/ for policies, grants, definer functions)
  scripts/                  # bootstrap_roles.sql, seed (seed-demo, seed-load)
  tests/
    unit/  api/  data_layer/  isolation/  contract/  fixtures/
/frontend
  package.json  vite.config.ts  tsconfig.json
  src/
    app/        router.tsx, providers.tsx, guards.tsx
    api/        client.ts (fetch wrapper), generated/ (types from openapi.yaml), errors.ts (code → copy key)
    components/ ui/ (shadcn copies) layout/ shared/
    features/   auth/ portal/ chat/ tickets/ agent/ admin/ members/ categories/ knowledge/ notifications/ analytics/ settings/ profile/
    copy/       copy keys (exact strings from docs/designs)
    hooks/ lib/ styles/ (tokens)
  tests/ (Vitest + Testing Library; colocated *.test.tsx allowed)
/docs  (unchanged)
/infra (DevOps: compose, CI; owned by DevOps)
```
Module boundaries (ADR-001): a module never imports another module's `repository` or `models`; it calls the other module's `service`. Enforced by an import-contract check in CI (proposal: import-linter).

### 2. Tooling (approved list, DEC-157 / DEC-170; installs asked at execution)
| Concern | Backend | Frontend |
|---|---|---|
| Format | ruff format (line length 100) | Prettier (default, printWidth 100) |
| Lint | ruff (pyflakes, pycodestyle, isort, bugbear, bandit-subset `S`, pyupgrade, simplify) | ESLint + typescript-eslint (strict), eslint-plugin-react-hooks, eslint-plugin-jsx-a11y |
| Types | mypy `--strict` on `app/` (tests: non-strict) | `tsc --noEmit`, `strict: true`, `noUncheckedIndexedAccess: true` |
| Tests | pytest, pytest-cov, HTTPX/TestClient (ADR-011) | Vitest, @testing-library/react, @testing-library/user-event |
| Module boundaries | import-linter contracts | ESLint `no-restricted-imports` (features may not import other features' internals) |
| API types | FastAPI OpenAPI snapshot vs `docs/api/openapi.yaml` | openapi-typescript (types only, no runtime client) |
| Security | pip-audit, secret scan (DevOps choice) | npm audit, secret scan |
| Hooks | pre-commit (optional, local only) | same |
CI (DevOps, ADR-011) runs format check, lint, types, tests, import contracts, audits. A batch is not presented to the user with any of these failing.

### 3. Naming
- Python: modules/functions/variables `snake_case`; classes `PascalCase`; constants `UPPER_SNAKE`; Pydantic models `XxxRequest` / `XxxResponse` / `XxxOut`; services `TicketService.take(...)`; repository methods `get_*`, `list_*`, `insert_*`, `update_*` (no generic `save`).
- DB: tables plural `snake_case`; FKs `<entity>_id`; enums match API strings exactly (DEC-033: six ticket statuses, no `reopened`).
- API: JSON fields `snake_case`; paths plural nouns, actions as sub-resources (`/take`, `/publish`); error codes `UPPER_SNAKE` from the `ErrorCode` enum only.
- TypeScript: components `PascalCase.tsx`; hooks `useXxx`; files otherwise `kebab-case.ts`; types `PascalCase`; no `I` prefix; query keys as typed factories (`ticketKeys.detail(orgId, id)`).
- Copy keys: exactly as in the design files (`LOGIN_FAIL`, `TAKE_CONFLICT`, DEC-121 renames applied).

### 4. Backend rules
**4.1 Layers.** Routers are thin: parse, call one service method, map the result. Business rules live in services (PRD §10). The BR-041 transition table exists once, in `tickets/service.py` as data, and drives both validation and `allowed_status_targets`.

**4.2 Handlers and execution (ADR-004, ADR-005, DEC-064).** Handlers are plain `def` (threadpool). Pattern A (one unit of work) by default; pattern B for slow work — commit, release the connection, do Argon2id / embedding / PDF subprocess / Gemini call, open a new transaction (chat T1/T2/T3, login, upload). Pattern C (independent session) only for `rate_limit_counters`, login-failure counters and `security_events`. Never hold a DB connection across a provider call.

**4.3 Tenant isolation (ADR-013; non-negotiable).**
1. Tenant context comes only from C1 (auth dependency), C2 (TenantContext resolver: active membership in the path org), C3 (job runner). `set_config(` and `app.current_` appear only in `db/tenant_context.py` and policy migrations (CI lint). No session-level `SET`.
2. Every repository method on a tenant-owned table takes `TenantContext` as a required argument and filters `organization_id = ctx.org_id` explicitly, even though RLS also filters. No `select()`/`session.query` on tenant models outside repositories (lint).
3. Never read `organization_id`, `user_id`, role or membership from a request body or query. Creation uses `ctx`.
4. Rows outside the caller's scope or tenant, and any request to an org where the caller has no active membership → `NotFound` (identical 404 body). Role denial on an org-level collection or action the caller can know exists → `Forbidden` (403), exactly as listed per operation in `openapi.yaml` (DEC-151, DEC-162, ADR-013 R4; review F-07). Never return 404 where the contract says 403, or the reverse.
5. Pre-membership flows call the named SECURITY DEFINER functions only; no raw INSERT into `users` or activation UPDATEs from app code.
6. Customer-facing DTOs are separate Pydantic classes with no fields for notes, staff identity, `updated_at` or `is_active`, configured to forbid extra fields (`extra='forbid'`) to match the closed response schemas (DEC-165). Never reuse a staff DTO for a customer response; never filter fields with `exclude=` on a shared model. Assignment-driven status changes (T-01, T-09, T-08) are written as assignment history events with `customer_visible=false` and must not update `customer_activity_at` (DEC-164).
7. Internal-note queries for customers go through the customer repository method whose SQL includes `visibility = 'public'` (plus the RESTRICTIVE policy).

**4.4 Security coding rules.**
- **DEC-076 (mandatory):** `change_own_password` is called only after the service verifies `current_password` with Argon2id against the stored hash in the same request; a wrong current password raises `CURRENT_PASSWORD_INVALID` and makes no DB write. A unit and an API test prove the definer function is never reached without a correct current password. This limitation is documented (RSK-035) and is not acceptable for production without further review.
- **N-01 (phase-3-tech-lead-review.md):** guard trigger functions (`memberships` status guard, `invitations_guard`, and every other trigger function) are **SECURITY INVOKER**. A SECURITY DEFINER trigger owned by `supportai_definer` would make `current_user = 'supportai_definer'` true for every caller and silently disable the guard. CI asserts `pg_proc.prosecdef = false` for all trigger functions (alongside the R-02 ACL check and the DEC-075 `prosecdef` list check).
- **N-02 (phase-3-tech-lead-review.md):** the first migration uses the **global** form `ALTER DEFAULT PRIVILEGES FOR ROLE supportai_owner, supportai_definer REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC` (no `IN SCHEMA`), because per-schema default privileges cannot remove the built-in PUBLIC grant. Reviewers reject an `IN SCHEMA` variant.
- **Definer-call wrapper (Tech Lead rule):** every SECURITY DEFINER function is called through one wrapper per function in the owning service, which maps its exceptions to the generic API codes; no other code calls a definer function, and no definer result reaches the client unfiltered (e.g. `find_invitation` returns the org name, which the API withholds pre-authentication).
- **Secrets in memory only (Tech Lead rule):** raw invitation tokens, reset tokens, verification codes and refresh tokens are never logged, put in exceptions, job payloads, URLs or query strings; hashing/HMAC happens inside the definer function or `core/security.py`; comparisons use `hmac.compare_digest`.
- Passwords: pwdlib Argon2id at m=19456 KiB, t=2, p=1 (DEC-048) via the bounded hashing pool; dummy-hash verification for unknown emails; never trimmed.
- SQL: SQLAlchemy Core/ORM expressions or `text()` with bound parameters only; no f-string/`%` SQL (NFR-012). `ILIKE` patterns escape `%`, `_`, `\`.
- Logging: structured JSON via the central allow-list redactor; log identifiers (ids, request id, route template), never bodies, emails, names, tokens, codes or message content. Emails in security tables as HMAC.
- Config: pydantic-settings with `SecretStr`; fail-fast rules of ADR-004 (keys, `COOKIE_SECURE`, `TRUSTED_PROXY_CIDRS`; and DEC-166: refuse to start when `WORKER_MODE=separate` with `DATABASE_URL_WORKER` present in the API environment, or `APP_ENV=production` with `WORKER_MODE=embedded`).
- Response headers: one middleware sets `Cache-Control: no-store` and `Pragma: no-cache` on every `/api/v1` response (DEC-167); no route overrides it. No `.env` file is read, printed or committed by any agent (CLAUDE.md rule 9).
- AI: prompts built only by the prompt builder (DEC-055); customer text and chunks wrapped as untrusted data; output validated (cited IDs ⊆ retrieved IDs); no tool calling; no prompt text in `ai_usage_logs`.
- Uploads: never use the client filename as a path; parse PDFs only in the subprocess with limits (ADR-010); temp files deleted in `finally`.
- Errors: raise domain exceptions (`TicketStateChanged`, `TakeConflict`…) mapped to `ErrorCode` in one exception handler; never return provider or DB error text.

**4.5 Migrations (ADR-005, data-model §8).** One Alembic revision per batch where schema changes; security-relevant objects (policies, grants, triggers, definer functions) in forward-only revisions; plain schema revisions with a tested downgrade. Every new tenant-owned table: `organization_id NOT NULL`, `UNIQUE (organization_id, id)`, composite FKs, RLS ENABLE + FORCE, policies via `app_current_*()` helpers, column grants, BR-162 CHECKs, and a data-layer test. Definer functions: owner `supportai_definer`, `SET search_path = pg_catalog, public`, V1–V6 self-validation, EXECUTE revoked from PUBLIC then granted per tenant-isolation.md §3.4.

**4.6 Python style.** Type hints everywhere; no `Any` in service signatures; `from __future__ import annotations`; dataclasses or Pydantic for value objects; datetimes timezone-aware UTC (`datetime.now(UTC)`); no global mutable state except the documented in-process breaker/RPM state (DEC-068); no `print`; no bare `except`.

### 5. Frontend rules
- **Auth:** access token in memory only (a module-level store), never localStorage/sessionStorage (NFR-003); refresh-once-on-401 in the fetch wrapper; `credentials: 'include'` only for `/auth/refresh` and `/auth/logout`, with `X-SupportAI-CSRF: 1`.
- **Data:** all server state through TanStack Query; query keys include `orgId`; no server data in global stores. Polling only where the design says (notification summary 30 s visible + focus; article indexing 5 s then 15 s; DEC-141, DEC-142); analytics no polling.
- **Errors and copy:** UI text comes from `copy/` keys with exact design strings; API errors are mapped by `code` (never display `error.message`); every code in the `ErrorCode` type is mapped (exhaustive `switch` with `never` check).
- **Forms:** React Hook Form + Zod schemas mirroring the BR-162 limits from one shared constants file generated from/checked against openapi.yaml; the backend stays authoritative; counters from 80 % of a limit; no confirm-password field (DEC-084).
- **Route guards are UX only** (BR-003); hidden actions still assume the API will reject.
- **States:** every screen implements loading, empty, error, success (NFR-043, PRD §21).
- **Rendering:** never `dangerouslySetInnerHTML`; AI answers and messages rendered as text (DEC-055).
- **Accessibility:** WCAG 2.1 AA target (DEC-091): labels, focus management, live regions per `docs/designs/accessibility.md`; jsx-a11y lint clean.
- **Styling:** Tailwind with the design-system tokens as CSS variables; shadcn/ui components copied into `components/ui`; self-hosted fonts (verify licence, RSK-042).

### 6. Testing conventions
| Layer | Location | Must cover |
|---|---|---|
| Unit (backend) | `tests/unit/` | service rules (BR-041 table every cell, BR-056, BR-100, BR-162 boundaries), mappers, cursor signing |
| API (backend) | `tests/api/` | each operation: happy path, each documented error code, role matrix (permission-matrix P-IDs), limit and limit+1 |
| Data layer | `tests/data_layer/` | as `supportai_app` / `supportai_worker`: RLS, grants, triggers, definer V1–V6, no-bypass §3.4a (DEC-073(1)(2)(3)); mandatory for any migration/policy/grant/function change |
| Isolation | `tests/isolation/` | generated cross-tenant API suite from openapi.yaml with per-operation role expectations (harness lands in FB-06); identical 404 bodies; recursive forbidden-key check on customer and notification responses (DEC-165); `Cache-Control: no-store` on every response (DEC-167) |
| Contract | `tests/contract/` | generated OpenAPI (in-process `app.openapi()`) vs `docs/api/openapi.yaml`; responses validated strictly against closed schemas |
| Residuals | `tests/data_layer/residuals/` | known accepted residuals (RSK-035 session minting under T-DL) written as strict expected-failure tests that cite the RSK id; never skipped, so a behaviour change is noticed (review FB-02 item 6) |
| Frontend | `frontend/tests`, colocated | fetch wrapper refresh, guards, forms/limits, four states per screen, error-code mapping exhaustiveness |
Rules: tests run against real PostgreSQL + pgvector (no SQLite); `FakeProvider` and `FakeEmbedder` by default; no network calls to Gemini in CI; Mailpit API for email assertions; fixtures from tenant-isolation.md §5.1; names `test_<behaviour>_<condition>_<expected>`; every test asserts an outcome (no `pass`/skip without a linked Q-ID); time via an injectable clock; coverage is reported, not gated (no number invented), but every AC in the batch maps to at least one test (traceability in the review record).

### 7. Comments and documentation
Docstrings on public service methods citing the rule (`BR-041 T-05`). No commented-out code. Developer docs (`backend/README.md`, `frontend/README.md`, runbook by DevOps) updated in the batch that changes behaviour (PRD §21).

## Assumptions (ASM-IDs)
- ASM-043: Python 3.12 and Node.js LTS are acceptable runtimes (not fixed by an ADR); confirmed at scaffold approval.

## Risks (RSK-IDs)
- RSK-052: strict typing and lint gates slow the first batches; mitigation: configs land in FB-01 with the scaffold so every batch starts clean.

## Open questions (Q-IDs)
None. Tool list approved (DEC-170).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Technical Lead |
| 0.2 | 2026-12-26 | Phase 5 review fixes: 403 role-denial rule next to the 404 rule (Architect F-07); DEC-164 history rule and DEC-165 forbid-extra DTOs; DEC-166 worker-mode fail-fast; DEC-167 no-store middleware; isolation and contract test rows extended; residual expected-failure tests | Technical Lead |
| 1.0-rc | 2026-12-26 | Status In Review; tool list approved (DEC-157 via DEC-170), installs still asked at execution | Technical Lead |
