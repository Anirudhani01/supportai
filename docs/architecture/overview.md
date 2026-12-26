---
title: Architecture Overview
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1, REQUEST CHANGES), DevOps (v0.1, APPROVE WITH CHANGES)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §1, §4, §5, §9, §10, §11, §13, §14, §15, DEC-009, DEC-036, DEC-037, DEC-039..DEC-055, DEC-073, DEC-074, DEC-075, ADR-001..ADR-021]
---

# Architecture Overview

## 1. Summary
SupportAI is a **modular monolith** (ADR-001): one FastAPI backend (API process plus a worker process, from one image), one PostgreSQL database with pgvector, and a React SPA served same-site. It runs fully locally under Docker Compose with no paid services. Gemini is the only external dependency, and it can be replaced by a fake provider for offline demos and CI (ADR-008).

**Fictional test data only:** this architecture is approved for the controlled local demo with fictional data. It is not suitable for production or real customer data until the items in security.md (restriction at the top) are done (DEC-073, Q-071, RSK-035).

Document map: data-model.md, tenant-isolation.md, ai-rag-design.md, security.md, deployment-topology.md, nfr-mapping.md, account-model.md (Q-049 brief, decided: option A), architecture-questions.md, adr/.

## 2. System context
```mermaid
flowchart TB
  Owner[Owner / Admin] -->|browser| SA
  Agent[Agent] -->|browser| SA
  Cust[Customer at /w/workspace] -->|browser| SA
  Op[Platform operator<br/>no UI in MVP] -.->|logs, SQL, health| SA
  SA[SupportAI]
  SA -->|HTTPS, platform key| Gemini[Google Gemini API]
  SA -->|SMTP, local only| Mail[Mailpit email catcher]
  HF[Hugging Face model hub] -.->|one-time model download at build| SA
```

## 3. Containers
```mermaid
flowchart LR
  subgraph Browser
    SPA[React + TS SPA<br/>TanStack Query, in-memory access token]
  end
  subgraph Host["Docker Compose (local)"]
    WEB[web: Vite dev server or static + api proxy]
    API[api: FastAPI + Uvicorn<br/>auth, tenancy, RBAC, modules<br/>embedded worker loop by default]
    WRK[worker: optional separate mode<br/>indexing, emails]
    MIG[migrate: one-shot bootstrap + Alembic]
    DB[(db: PostgreSQL 16 + pgvector<br/>RLS, triggers, definer functions)]
    MP[mailpit: SMTP 1025 / UI 8025]
    EMB[[embedding model MiniLM-L6-v2<br/>loaded once per process]]
  end
  SPA -->|HTTP localhost, same-origin api path| WEB --> API
  MIG -->|owner + superuser bootstrap| DB
  API -->|supportai_app and supportai_worker DSNs| DB
  WRK -->|supportai_worker DSN| DB
  API -->|SMTP from embedded worker| MP
  WRK -->|SMTP| MP
  API -->|google-genai| GEM[Gemini API or FakeProvider]
  API -.-> EMB
  WRK -.-> EMB
```
**`WORKER_MODE=embedded` is the local default** (DevOps F-02): the worker loop runs inside the API process, so the model is loaded once. `separate` is optional locally and the CI target; semantics are identical (ADR-019). The local start-up sequence is in deployment-topology.md §2.2.

## 4. Backend modules (ADR-001)
| Module | Owns (tables) | Responsibilities | Key rules |
|---|---|---|---|
| auth | auth_sessions | login, refresh, logout, JWT, CSRF | ADR-014 |
| accounts | users, password_reset_tokens | signup, profile, password change and reset, lockout | BR-020..030, ADR-007 |
| organizations | organizations, organization_counters, memberships, invitations, invitation_verification_codes, categories | org creation, members, roles, deactivation, invitations, join, categories, setup checklist | BR-006, BR-010..013, BR-031, BR-032, BR-056, BR-140..158 |
| tickets | tickets, ticket_messages, ticket_history, feedback | lifecycle (T-01..T-09), assignment, messages, visibility, reopen, feedback | BR-040..054, BR-060..062, BR-100 |
| conversations | conversations, conversation_messages, conversation_message_sources | chat, resume, confirm, escalate | BR-074..076 |
| knowledge | knowledge_articles, knowledge_chunks | articles, upload, publish/index, retrieval | BR-080..084, ADR-010, ADR-015 |
| ai | ai_usage_logs | provider abstraction, prompt, validation, fallback | ADR-008, DEC-055 |
| notifications | notifications | creation (same txn), list, mark read | BR-090..093, ADR-017 |
| analytics | (read-only) | ANA-01/05/06 aggregates per org | BR-110..112 |
| audit | audit_logs | AUD-01/02 writer | ADR-018 |
| platform | security_events, rate_limit_counters, jobs | rate limiting, monitoring, job queue, email outbox, health | ADR-016, ADR-019 |

Cross-cutting: `core` (config, logging, errors), `db` (session, tenant context hook), `dependencies` (current user, `TenantContext`, permission checks).

## 5. Request lifecycle
1. **Edge:** proxy → FastAPI. Request id assigned, client IP derived via trusted proxies only (ADR-016), body size limit, CORS/headers.
2. **Rate limit** (endpoint-specific keys, independent short transaction, ADR-016 / ADR-005 pattern C).
3. **Authentication:** Bearer JWT → `user_id, sid`, stored in the request contextvar. At every transaction begin the hook applies it as `app.current_user_id` (transaction-local); the session and user are checked active (ADR-014).
4. **Tenant resolution:** path `{organization_id}` (or `/w/{workspace}` resolved by `portal_org_by_workspace`) plus an **active membership** of the user → `TenantContext(org, membership, role)` in the contextvar; the hook applies `app.current_org_id` and `app.current_role` at every begin. No membership → 404 (tenant-isolation.md §2–§3.3).
5. **Authorization:** permission-matrix policy for the endpoint (role + row rule: own, assigned or unassigned, any).
6. **Service:** business rules (ticket transition table in code, category rules, etc.). Side effects (history, audit, notifications) go in the same transaction. Slow work (provider call, Argon2id, embedding, PDF parsing) never holds a DB connection (ADR-005 pattern B).
7. **Repository:** queries include `organization_id`; RLS enforces it again; composite FKs prevent cross-tenant links.
8. **Commit;** the response is enveloped; errors are mapped to stable codes without internals.

Pre-membership flows (signup, customer registration, join, organization creation, reset, invitation lookup, code verification, invited signup, existing-account accept, portal name lookup) never set an org context in application code. They call narrow SECURITY DEFINER functions owned by `supportai_definer` (tenant-isolation.md §3.4).

## 6. Background work
PostgreSQL job queue (ADR-019): `index_article` (async publish, DEC-045), `reset_request`, `send_verification_code`, plus deduplicated housekeeping (pruning, stale-lock recovery). Jobs run on the `supportai_worker` DSN; only that role can issue reset tokens and invitation codes (ADR-013). Long jobs renew a lock heartbeat. The worker heartbeat is reported by `/api/v1/health/worker` (monitoring only; liveness and readiness are separate, deployment-topology.md §5).

## 7. Frontend structure (PRD §11)
Route areas: public (landing, signup, login, forgot/reset, invite), portal `/w/:workspace` (customer home, chat, tickets, notifications, profile), staff workspace (agent queues, ticket detail; admin overview, members, knowledge, categories, analytics, settings). Server state goes through TanStack Query; the access token is kept in memory; notifications are polled every 30 s (ADR-017). Route guards are UX only.

## 8. Local development topology
Compose services `db`, `migrate` (one-shot), `api` (with embedded worker), `web`, `mailpit`; optional `worker` (separate mode) and `seed`. Same-origin via the web `/api` proxy. Start-up diagram and rules: deployment-topology.md §2.2.

## 9. Decision status
All Phase 3 decisions were approved by the user on 2026-12-26 (DEC-073):
- **Architect, BA and Tech Lead baseline decisions, confirmed as the Phase 3 baseline:** DEC-039 to DEC-047, DEC-059 to DEC-061, DEC-064, DEC-068, DEC-070, DEC-071. They are to be validated through implementation and tests.
- **Security proposals, approved:** DEC-048 to DEC-055, DEC-062, DEC-063, DEC-065 to DEC-067, DEC-069, DEC-072.
- **User decisions:**
  - Q-049 option A and Q-059 (ADR-020);
  - Q-071 option (a), for the fictional-data demo only;
  - Q-033 targets, Q-066, Q-067 (local-only) and Q-068;
  - Q-064 baseline (DEC-074);
  - the four additional security requirements (security.md U1–U4).
- **Pending the user's acknowledgement:** DEC-075 (definer-function self-validation, which implements DEC-073(3); strengthening only).
- **Applied from other roles:** DEC-057 (user), DEC-059 to DEC-061 (BA).

Full list in architecture-questions.md.

## Assumptions (ASM-IDs)
ASM-019, ASM-020, ASM-021.

## Risks (RSK-IDs)
RSK-001, RSK-004, RSK-010, RSK-028, RSK-029, RSK-031, RSK-035, RSK-036, RSK-038.

## Open questions (Q-IDs)
All answered by DEC-073/DEC-074 except Q-065 (external verification, deferred to release by DEC-056) and Q-040 (accessibility, Phase 4).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | Containers diagram (migrate, embedded worker default, role DSNs); lifecycle updated for contextvar re-application, client IP, pattern B, definer functions for all pre-membership flows (TL F-03, F-04, F-06; DevOps F-01, F-02, F-03); decision status refreshed | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073; decision status and open questions updated; fictional-data-only note; DEC-075 listed | Solution Architect |
