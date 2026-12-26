---
title: NFR to Architecture Mechanism Mapping
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1), DevOps (v0.1)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [docs/requirements/nfr.md v1.1 (NFR-001..NFR-110), PRD §15, ADR-001..ADR-021, DEC-039..DEC-075]
---

# NFR → Mechanism Mapping

Every NFR in `docs/requirements/nfr.md` v1.1 (74 NFRs, including NFR-109 and NFR-110 added by the BA under DEC-059/DEC-061) maps to a mechanism and a verification route. "P" marks a security mechanism that was proposed in Phase 3 and **approved by the user in DEC-073**. Unmarked rows are Architect-decided (confirmed as the baseline by DEC-073) or were already user-approved. DEC-075 (definer self-validation) awaits the user's acknowledgement. Approved for the fictional-data demo only (security.md, restriction at the top).

## Security (NFR-001..018)
| NFR | Mechanism | Component / doc | Verification |
|---|---|---|---|
| 001 HTTPS deployed | TLS at proxy/host, HSTS | deployment-topology §3, security §4 | Config review |
| 002 Argon2id, no plaintext | pwdlib Argon2id at approved params; no password logging (P DEC-048) | ADR-007 | Hash format test; log scan |
| 003 Short access + secure refresh | JWT 15 min in memory + HttpOnly rotating refresh (P DEC-049) | ADR-014 | Auth tests |
| 004 Backend RBAC every endpoint | Policy table per endpoint + TenantContext dependency | overview §5, tenant-isolation §2 | Per-endpoint permission tests from the matrix |
| 005 Tenant scope at API and DB | Repos + RLS + composite FKs (P DEC-050); app roles cannot bypass RLS (no ownership, BYPASSRLS, superuser or owner/definer membership; DEC-073(2)) | ADR-013, tenant-isolation §3.4a | API + data-layer cross-tenant suites (mandatory, DEC-073(1)); role checks in CI, post-restore and at startup |
| 006 Input validation, output encoding | Pydantic schemas; React escaping; plain-text AI output | ADR-004, ai-rag §5 | Negative tests |
| 007 CORS allowlist | `CORS_ORIGINS` config; same-site | security §4 | Config test |
| 008 Rate limiting | PostgreSQL counters per flow (P DEC-051) | ADR-016 | Rate-limit tests |
| 009 Upload PDF/TXT ≤5 MB, signature | Streamed 5 MiB cap, magic bytes, sandboxed parse (P DEC-053) | ADR-010 | Boundary/spoof tests |
| 010 Secrets outside source; clean logs | Env config, SecretStr, fail-fast key checks, allow-list log redaction, no body echo (P DEC-069) | ADR-004, ADR-018 | Repo/secret scan, log scan, startup tests |
| 011 Audit sensitive actions | audit_logs in same txn, append-only (P DEC-054) | ADR-018 | Audit tests |
| 012 Parameterized SQL | SQLAlchemy bound params; raw SQL lint | ADR-005 | Static analysis |
| 013 XSS / CSRF | CSP, React escaping, plain-text AI; CSRF header + SameSite=Strict on cookie endpoints | ADR-014, security §4 | Security tests |
| 014 Dependency checks | pip-audit, npm audit in CI | ADR-011 (DevOps) | CI |
| 015 No cross-tenant credential change | No admin endpoint; no UPDATE on password_hash; raw-token SECURITY DEFINER functions owned by `supportai_definer` (P DEC-050/DEC-062), each validating caller role, identity, membership and organization itself (DEC-073(3), DEC-075) | ADR-013, tenant-isolation §3.4 | Negative API + DB tests; per-function self-validation tests |
| 016 Internal notes never customer-facing | API filters + RESTRICTIVE RLS visibility policy (P DEC-062; bug-defense under T-DL) | tenant-isolation §3.2 | Customer read-path tests |
| 017 File download permission | No downloads exist (originals not kept) | ADR-010 | n/a; test if one is added |
| 018 Untrusted input to AI | Delimited data, fixed system prompt, schema validation (P DEC-055) | ai-rag §5–6 | Injection test set |

## Privacy and data (NFR-020..026)
| NFR | Mechanism | Component | Verification |
|---|---|---|---|
| 020 Data minimisation | Minimal columns; no files kept; emails HMAC in security events | data-model | Model review |
| 021 No cross-tenant conversation exposure | Conversation scoping + RLS | tenant-isolation | Cross-tenant tests |
| 022 Minimal personal data to Gemini | Prompt has only typed text + KB excerpts (P DEC-055) | ai-rag §6 | Prompt-content test |
| 023 Static AI notice | Frontend component in chat (Phase 4 wording) | overview §7 | UI test |
| 024 Retention gate before real data | No automated deletion; release checklist gate | data-model §6 | Gate review |
| 025 Fictional data only | Seed script with fictional data. The accepted data-layer residual (Q-071 (a), DEC-073) is valid only with fictional data; production prerequisites are in security.md | deployment §2, security.md restriction | Seed review; release gate |
| 026 Identity supports Q-049 | Option A accepted (DEC-073): one global login, a separate membership per company | account-model, ADR-020 | Cross-tenant credential tests (account-model §7) |

## Performance and reliability (NFR-030..036)
| NFR | Mechanism | Component | Verification |
|---|---|---|---|
| 030 p95 < 500 ms modest load | Indexed tenant queries; no connection held across slow work (pattern B); pool sizing (ADR-005); profile per DEC-046, run with `LLM_PROVIDER=fake`, no concurrent indexing, host specs reported (DevOps F-15) | data-model §7, ADR-005 | Load test per DEC-046; pool-exhaustion test |
| 031 Pagination | Default 25, max 100; keyset or offset with stable order (DEC-046) | API contract (Phase 5) | API tests |
| 032 Indexes | Org-leading composite indexes | data-model §4, §7 | EXPLAIN review |
| 033 AI time measured separately | ai_usage_logs latency; excluded from p95 | ADR-008 | Metrics |
| 034 AI failure never blocks tickets | Ticket creation independent of provider; fallback offers ticket | ADR-008 | Failure-injection test |
| 035 Ingestion doesn't block API | Worker + job queue, async publish | ADR-019 | Concurrency test |
| 036 Gemini timeouts and quota | 15 s budget, no retry on 429, breaker | ADR-008 (DEC-042) | Fake-provider tests |

## Accessibility and usability (NFR-040..045)
| NFR | Mechanism | Component | Verification |
|---|---|---|---|
| 040 Semantic HTML, keyboard, responsive | shadcn/ui (Radix) + Tailwind; Phase 4 design | ADR-003 | UI review |
| 041 Accessibility standard | Pending Q-040 (Phase 4); no architecture impact beyond ADR-003 | — | — |
| 042 UTC timestamps | timestamptz; client-side local display | data-model §1 | Unit tests |
| 043 Loading/empty/error states | TanStack Query state handling | ADR-003 | UI tests |
| 044 No technical AI errors to customers | Fallback messages from a fixed catalogue | ADR-008 | UI test |
| 045 English only | Fixed English UI strings and prompt | ai-rag §5 | n/a |

## Maintainability, delivery and cost (NFR-050..071)
| NFR | Mechanism | Component | Verification |
|---|---|---|---|
| 050 Modular, TS, migrations, lint, env config | Module boundaries + import lint; Alembic; pydantic-settings | ADR-001, ADR-004, ADR-005 | CI |
| 051 Definition of Done | tenant-isolation-check + test suites per story | tenant-isolation §5 | Per-story review |
| 052 Core workflows tested | Pytest/HTTPX/Vitest; Mailpit API; fake provider | ADR-011 | Test inventory |
| 053 Runs locally, documented | Docker Compose with migrate one-shot, idempotent bootstrap, embedded worker default, baked model, RLS-compatible fictional seed (DEC-068) | deployment §2 | "Fresh clone to working demo" test |
| 060 No paid service required | Local Postgres, local embeddings, Mailpit, fake LLM option | deployment §2 | Dependency review |
| 061 Emails to local catcher | Mailpit + EmailSender + outbox | ADR-012 | Integration tests |
| 070 UUID PKs, timestamptz | Schema conventions | data-model §1 | Schema review |
| 071 Fixed embedding model and dimension | vector(384), startup dimension check | ADR-009 | Config test |

## Account association and invitation security (NFR-080..086, NFR-103..108)
| NFR | Mechanism | Component | Verification |
|---|---|---|---|
| 080 Invite never touches existing credentials | No INSERT on users / no UPDATE on password_hash for runtime roles; INSERT-only definer account creation (P DEC-062) | ADR-013 | API + DB negative tests |
| 081 Email alone never associates | Join requires session; accept requires session email + verified flag (raw token at the API only; no protection under T-DL, RSK-035) (P DEC-062/DEC-063) | ADR-013, ADR-021 | Negative tests |
| 082 No isolation bypass via association | Context org only; composite FKs; RESTRICTIVE membership INSERT policy; definer functions for every pre-membership flow (P) | tenant-isolation §3.3–3.5 | Cross-tenant tests |
| 083 Pending inert | Active-membership requirement in tenant resolution | tenant-isolation §2 R5 | Negative tests |
| 084 Tested via API and data layer | Two suites; data-layer suite written to the T-DL threat model (ASM-022) with residuals listed (RSK-035); mandatory CI and post-restore gate (DEC-073(1)) | tenant-isolation §5, ADR-013 | Test inventory |
| 085 Association actions rate limited + audited | ADR-016 + ADR-018 (P) | — | Rate + audit tests |
| 086 No admin activation; link alone insufficient; token properties | `current_user`-keyed status guard; worker-only code issuance; raw-token functions; hashed tokens; verified-email flag for existing accounts (P DEC-062/DEC-063) | ADR-013, ADR-021, DEC-052 | Negative tests incl. squatting |
| 103 Generic responses | Response catalogue; contract tests | security §3 | Known/unknown email comparison |
| 104 IP + email/account limits, progressive | ADR-016 (P DEC-051) | — | Rate tests |
| 105 Monitoring | security_events + flags (P DEC-054) | ADR-018 | Query tests |
| 106 Documented limitation | security §6; release checklist | — | Doc review |
| 107 Invitation code | DEC-052 values (P) | security §3 | Code tests |
| 108 No lockout of others | Escalation only on source keys; email key counts only existing-email responses; account-keyed join; validation errors never count; trusted-proxy client IP (P DEC-051/DEC-066) | ADR-016 | Anti-lockout tests |
| 109 Verified-email flag (BA DEC-059) | `users.email_verified_at` set only by `complete_invited_signup`, `verify_account_email`, `reset_password`; no runtime-role UPDATE; never in an API schema (P DEC-063) | ADR-021, data-model | API + data-layer tests (flag set only by the two paths; not readable/settable via API) |
| 110 Field limits enforced at API and DB (BA DEC-061) | Pydantic validators (trim, code-point length, reject) + DB CHECK constraints per BR-162 | data-model §1, §3–§4 | Boundary tests (limit, limit+1) at API and data layer |

## Security settings (NFR-090..102, approved values)
Mapped in security.md §3 (NFR-090 to NFR-102, each with its mechanism).

## Coverage check
NFR-001–018 (18), 020–026 (7), 030–036 (7), 040–045 (6), 050–053 (4), 060–061 (2), 070–071 (2), 080–086 (7), 090–102 (13, security.md), 103–110 (8) = **74 of 74 mapped**.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial draft | Solution Architect |
| 0.2 | 2026-12-26 | Aligned with requirements v1.1: NFR-109, NFR-110 added (74/74); rows updated for DEC-062..069 (TL F-02..F-06, DevOps F-01..F-05, F-09, F-10, F-15) | Solution Architect |
| 0.3 | 2026-12-26 | NFR-081 wording corrected (TL re-review R-04) | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073; "P" now means approved; NFR-005/015/025/026/084 updated for DEC-073 user requirements and Q-049 = A; DEC-075 referenced | Solution Architect |
