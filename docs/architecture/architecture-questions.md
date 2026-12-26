---
title: Phase 3 Decision Brief — Architecture Questions
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (v0.1, REQUEST CHANGES; v0.2 re-review), DevOps (v0.1, APPROVE WITH CHANGES), Coordinator (gate)
approved_by: User, 2026-12-26 (DEC-073; Q-064 DEC-074)
source_refs: [docs/governance/open-questions.md Q-007, Q-033, Q-034, Q-040, Q-049, Q-059, Q-061..Q-072, docs/governance/decision-log.md DEC-036, DEC-037, DEC-039..DEC-075, docs/reviews/phase-3-tech-lead-review.md, docs/reviews/phase-3-devops-review.md, docs/architecture/account-model.md, ADR-001..ADR-021]
---

# Phase 3 Decision Brief — Architecture Questions

Routing per DEC-036/DEC-037:
- **Part 1** lists purely technical items the Architect decided. The user may override any of them.
- **Part 2** lists what needed the user: the account model, every security, privacy, cost or scope item, and anything else on the escalation list. All of it was answered in DEC-073/DEC-074.
- **Part 3** is the review response (every Tech Lead and DevOps finding → change or reason).

**Caveat:** web verification tools failed (RSK-028). External facts stay **UNVERIFIED** and are verified before release (DEC-056).

## User answers (DEC-073 and DEC-074, 2026-12-26)
| Item | Answer |
|---|---|
| Q-049 | **Option A.** One global login per person, with a separate membership per company (ADR-020 Accepted) |
| Q-059 | **Confirmed (a).** No per-company passwords. Credentials belong to the global account and are never overwritten by another company's administrator |
| Q-071 | **(a), accepted ONLY for the controlled demo with fictional test data.** This is explicitly not approval for production use or real customer data. Before production: Q-071 (b) or an equivalent control, an ASVS 5.0 / NIST rev. 4 review, and external verification (DEC-056); full list in security.md (top) |
| Security proposals S-1 to S-13 | **All approved:** DEC-048–055, DEC-062, DEC-063, DEC-065–067, DEC-069, DEC-072; Q-007, Q-061, Q-034, Q-062, Q-063, Q-072 |
| Part 1 (Architect / BA / Tech Lead baseline) | **Accepted as the Phase 3 baseline:** DEC-039–047, DEC-059–061, DEC-064, DEC-068, DEC-070, DEC-071. To be validated through implementation and tests |
| Q-033 | Targets adopted as measurable test-suite acceptance criteria: ≥ 90% of answerable questions correctly cited; 100% on refusal, cross-company isolation and prompt-injection tests |
| Q-066 | Accepted: staff workspace chooser after login for multi-company staff; an existing account may create a company; a customer's workspace comes from the portal URL, with no customer switcher |
| Q-067 | Local-only hosting |
| Q-068 | No in-app password-changed notice |
| Q-064 | **Approved (DEC-074):** ASVS 4.0.3 baseline. Accepted ASVS 4.0.3 deviation: V2.5.5 (no password-changed notification). The 12–128-character password with Argon2id is an accepted project choice. It is not an ASVS 4.0.3 deviation and not a NIST SP 800-63B rev. 4 compliance claim. Both apply to the fictional-data demo, with a review against ASVS 5.0 / NIST rev. 4 before production |
| Additional user security requirements | (1) RLS and DB guards tested against cross-tenant access; (2) the app DB role cannot bypass RLS through ownership or elevated privileges; (3) definer functions validate authorization and tenant context themselves; (4) the local-only cookie exception stays development-only. Applied in security.md U1–U4, tenant-isolation.md §3.4, §3.4a and §5, and ADR-013/ADR-014. Item (3) led to design change DEC-075 (awaiting the user's acknowledgement) |

The original reply instructions are no longer needed and were removed in v1.0.

---

## Part 1 — Decided by Architect (confirmed as the Phase 3 baseline by the user, DEC-073)
| DEC | Topic | Decision (short) | ADR |
|---|---|---|---|
| DEC-039 | Architecture + stack baseline | Modular monolith (API + worker, one image), PostgreSQL 16 with pgvector/citext/pgcrypto, no Redis; PRD §9.3 stack as-is; Fetch over Axios; sync SQLAlchemy; exact vector search at demo scale | ADR-001..006, ADR-011 |
| DEC-040 | Embedding model / dimension | all-MiniLM-L6-v2 on CPU, vector(384), normalized cosine; revision pinned | ADR-009 |
| DEC-041 | Q-033 RAG parameters | Chunk 200/40; top-k 5; min similarity 0.40; ≤5 chunks; 6 turns / 2,000 chars; temp 0.2; JSON with validated citations | ADR-015 |
| DEC-042 | Gemini abstraction + failures | `LLMProvider` + fake; 15 s; 1 retry on timeout/5xx; no retry on 429; breaker 5/60 s; offer ticket, never auto-create | ADR-008 |
| DEC-043 | Email catcher | Mailpit + EmailSender; codes and reset links generated and sent inside the job (never stored in clear) | ADR-012 |
| DEC-044 | Notifications | Polling every 30 s (visible tab) | ADR-017 |
| DEC-045 | Background jobs | PostgreSQL job queue; async publish/indexing (ASM-021) | ADR-019 |
| DEC-046 | Q-034 load profile + pagination | 25 VUs ≈10 req/s for 10 min on 4-core/8 GB, 5 seeded orgs; page size 25 (max 100) | nfr-mapping |
| DEC-047 | Config details | 5 MB = 5 MiB; email normalisation; reserved workspace names; `SUP-` + 6 digits | data-model |
| **DEC-064** (new) | Transaction and connection model (TL F-06) | Patterns A (unit of work), B (commit, release, slow work, new transaction: chat, login, upload), C (independent short transactions for counters, lockout, security events); context re-applied from a contextvar at every begin; pool sizes from config | ADR-005 |
| **DEC-068** (new) | Operability (DevOps F-02, F-03, F-04, F-07, F-08, F-11) | `WORKER_MODE=embedded` local default; one-shot `migrate` with idempotent superuser bootstrap; RLS-compatible fictional seed through the service layer; model baked, forced offline; `FakeEmbedder` + cached real-model CI job; health split live/ready/worker; job heartbeat, dedupe, poll backoff; breaker/RPM in memory per process; latency via log fields | ADR-009, ADR-011, ADR-019, deployment-topology |
| **DEC-070** (new) | Data-model refinements and F-16 outcome | Ticket-domain triggers deferred (TL F-16 accepted); sources table `id` PK + cascade + chunk snapshot (F-08); concurrency locks and CAS finalisation (F-11); `last_assignee_membership_id` dropped (F-21); code invalidation on 5th failure (F-20); `worker_heartbeats`; `invited_name` (BA DEC-060); BR-162 CHECKs (BA DEC-061); email ≤ 254 | data-model |

Stack concerns flagged without replacing anything: PyTorch footprint (RSK-010, Sprint 0 spike); Docker Desktop licensing (Podman/Colima best effort); pwdlib defaults (explicit params).

### F-16 outcome (Tech Lead disagreement) — no user question needed
The Tech Lead proposed deferring the ticket-domain triggers. **The Architect accepts** the simplification. Reasons: BR-145 requires DB enforcement only for BR-140..BR-157; the ticket workflow rules already live in one place (the tickets service transition table) with tests; each trigger would duplicate them in PL/pgSQL with its own error mapping. The essential DB layer stays: enum, open ⇔ unassigned CHECK, composite FKs, UNIQUE `conversation_id`, append-only grants, workspace-name immutability, last-category and last-owner guards (org-level, not ticket workflow). This also resolves TL F-15. There is no remaining disagreement, so nothing is escalated.

---

## Part 2 — User decisions (answered; see the table above)

### 2.1 Q-049 — Account model across companies — **Answered: A (DEC-073)**
- **Options:** **A** global identity with memberships; **B** separate credentials per company; **C** global identity with organization-bound sessions; **D** global identity, one membership per account in the MVP.
- **Original Architect recommendation (adopted by the user, DEC-073): A**, with safeguards S1–S9 (account-model.md §5, updated v0.2 for DEC-057).
- **Why:** the only option consistent with all prior decisions with zero requirement changes. Full analysis: account-model.md.

### 2.2 Q-059 — Does "separate credentials per company" survive DEC-024(1)? — **Answered: (a) confirmed, per-company passwords ruled out (DEC-073)**
- **Original Architect recommendation (adopted by the user, DEC-073): (a) Outcome B is ruled out** (global reading of "account", as used by DEC-025, DEC-032 and the approved stories).

### 2.3 Q-071 — Data-layer residual — **Answered: (a), ONLY for the controlled demo with fictional test data; NOT for production or real customer data (DEC-073)**
- **What it is:** under the stated threat model (ADR-013 T-DL: arbitrary SQL as the API's DB role, without codes, reset tokens or keys), the DB guarantees the rules that need an emailed secret: a new agent account cannot be activated without the emailed code, and a password cannot be **reset** without a worker-issued token (these hold once the v0.3 grant fixes R-01/R-02 are in place). It cannot guarantee steps whose only proof is "the holder is logged in" (join, existing-account accept, own password change, verify account email, organization creation), nor tenant read isolation, because the database cannot check a password and must trust the application's session. The invitation link token is no obstacle here, because such SQL can create its own invitation. Concretely, such an attacker could **make any already-verified account an active agent of any organization**, and **mint a session for any user and change that user's password**. T-DL is SQL-level only: in the local embedded worker mode, shell access to the API container also yields the worker credentials (R-06). RSK-035.
- **Options:**
  - **(a)** Accept the residual for the controlled demo with fictional data; tenant RLS and these guards remain defense against application bugs; revisit before real data (release gate item).
  - **(b)** Harden now with a dedicated `supportai_auth` DB role used only by the auth module. It closes the residual for SQL injection **outside** the auth module only if: EXECUTE on **all five** current-user-trusting functions (`accept_invitation`, `join_workspace`, `change_own_password`, `verify_account_email`, `create_organization`) is revoked from `supportai_app` and granted only to `supportai_auth`; **and** INSERT/UPDATE on `auth_sessions` is likewise exclusive to `supportai_auth`; **and** the user-id context those functions trust is derived from a session row that only `supportai_auth` can write. Even then, SQL injection **inside** the auth module and tenant read isolation remain unprotected at the DB layer. Cost: about 1–2 developer days at the low end, plus a third runtime DSN in config, Compose and CI, and the grant tests.
  - **(c)** (b) plus moving login verification to a separate service (out of proportion for the MVP).
- **Original Architect recommendation (adopted by the user, DEC-073): (a)**, because an attacker with arbitrary SQL in a shared database can already read every tenant's data, and the MVP holds fictional data only. Choose (b) if you want the DB layer to resist SQL injection in non-auth endpoints for these steps too.

### 2.4 Q-066 — Follow-ups for Q-049 = A — **Answered: accepted (DEC-073); customers' workspace from the portal URL, no customer switcher**
- (a) Staff active in several companies → **rec:** post-login chooser only when more than one active staff membership; no in-app switcher.
- (b) May an account with a membership create an organization? **rec:** yes.

### 2.5 Security-mechanism proposals — **All approved (DEC-073)**
The "Recommendation" column shows the original recommendation. Every row was approved.

| # | DEC / Q | Proposal | Recommendation |
|---|---|---|---|
| S-1 | DEC-049 / **Q-007** token design | 15-min JWT in memory; rotating refresh cookie (HttpOnly, Secure, SameSite=Strict); server sessions idle 30 min / absolute 12 h; per-request session check; logout and reset immediate; password change ends other sessions; CSRF header + Origin; same-site deployment | Approve |
| S-2 | DEC-050 / **Q-061** RLS + DB guards | App scoping + composite FKs + RLS + DB guards; required for BR-145/NFR-084 | Approve (option a), with S-9 |
| S-3 | DEC-051 / **Q-034** rate limits + anti-lockout | Values as v0.1; a successful reset clears the soft lock | Approve |
| S-4 | DEC-052 code values | 6 digits, HMAC, 10 min, 5 attempts, 3 sends/hour, 10 verifies/IP/hour; re-issue resets | Approve |
| S-5 | DEC-053 + **DEC-065 (v0.2)** / **Q-062** upload limits | 5 MiB streamed cap; magic bytes; encrypted PDFs rejected; sandboxed PDF parsing 30 s / ~512 MB; **no TXT cap below the byte limit**; PDF text cap 10,485,760 characters; 300-page cap removed. **Plainly:** TXT is never narrowed; a pathological PDF within 5 MiB (decompression bomb or > 30 s parse) is rejected | Approve |
| S-6 | DEC-048 / Q-063 Argon2id | Explicit NFR-102 values; dummy-hash timing parity; pool of 4 | Approve |
| S-7 | DEC-054 / Q-063 audit + security events | Same-transaction audit, append-only; HMAC'd emails; no secrets in logs | Approve |
| S-8 | DEC-055 / Q-063 AI safeguards | Fixed instruction, delimited untrusted data, validated citations, no tools, minimal data to Gemini | Approve |
| S-9b | **DEC-072 (v0.3)** / Q-072 grant hardening | Column-limited INSERT on invitations/memberships + guard trigger; EXECUTE revoked from PUBLIC; set-once revocation; role-membership assertion; `WORKER_MODE=separate` required for any non-local deployment | Approve |
| S-9 | **DEC-062 (v0.2)** / Q-072 DB guard revision | RESTRICTIVE policies; column grants; status guard keyed on `current_user`; definer functions take raw tokens; `supportai_definer` (NOLOGIN, BYPASSRLS) owns them; `supportai_worker` role, the only one allowed to issue reset tokens and codes; exhaustive context sources with lint; T-DL threat model stated (residual in Q-071) | Approve |
| S-10 | **DEC-063 (v0.2)** / Q-072 DEC-057 implementation | `users.email_verified_at` set only by `complete_invited_signup`, `verify_account_email` (code entered by the logged-in holder) and `reset_password`; never exposed by the API; same-org conflict guard (BR-160); aligned with BA BR-159..161 | Approve |
| S-11 | **DEC-066 (v0.2)** / Q-072 client IP | Client IP from the socket, or right-to-left `X-Forwarded-For` only through `TRUSTED_PROXY_CIDRS`; validation errors never count as failures | Approve |
| S-12 | **DEC-067 (v0.2)** / Q-072 local-dev cookies | Secure stays on by default (Chromium/Firefox on localhost); `COOKIE_SECURE=false` only with `APP_ENV=development` (startup fails otherwise), web bound to 127.0.0.1; optional local TLS profile by DevOps | Approve |
| S-13 | **DEC-069 (v0.2)** / Q-072 backup, secrets, logs | Backups preserve roles/RLS/grants and pass a post-restore isolation check; keys backed up separately; forward-only security migrations; fail-fast secret checks; allow-list log redaction, no body echo; client IPs covered by the future retention policy | Approve |

### 2.6 Q-033 remainder — Grounding pass criterion — **Answered: adopted as measurable acceptance criteria (DEC-073)**
≥30 questions per demo org; ≥90% of answerable cite a correct article with no unsupported claim; 100% of unanswerable decline and offer escalation; 100% of cross-tenant and injection probes pass.

### 2.7 Q-064 — Security standard baseline — **Answered and approved (DEC-074)**
1. OWASP ASVS **4.0.3** is the security baseline. **Accepted ASVS 4.0.3 deviation:** V2.5.5. There is no in-app or email notification when a password changes in the MVP (Q-068).
2. The password policy is an accepted **project choice**: minimum 12 characters, maximum 128, Argon2id hashing (NFR-090, NFR-102). It is **not** an ASVS 4.0.3 deviation, because 12 meets ASVS 4.0.3. It is **not** a claim of compliance with NIST SP 800-63B rev. 4.
3. Both apply to the controlled fictional-data demo. The baseline must be reviewed against ASVS 5.0 / NIST rev. 4 before any production use (security.md §8). The BA owns the citation-text corrections.

### 2.8 Q-067 — Free-tier stretch: payment details and Gemini data terms — **Answered: local-only hosting (DEC-073)**
If hosting is reconsidered later, the target Postgres must allow the role model (RSK-036) or use the documented fallback. Terms must be verified first.

### 2.9 Q-068 — In-app "password changed" notice (ASVS V2.5.5) — **Answered: no notice in the MVP (DEC-073); deviation accepted (DEC-074)**

### 2.10 Not for the Architect
- Q-040 (accessibility): Phase 4/PM.
- ASM-021 and **ASM-023** (edited published article whose re-index fails is shown "not live — update failed"): confirmed by the BA (DEC-071).
- Q-065: deferred by the user (DEC-056).

---

## Part 3 — Review response

### 3.1 Tech Lead findings (docs/reviews/phase-3-tech-lead-review.md)
| ID | Sev. | Change made (or reason) | Where |
|---|---|---|---|
| F-01 | blocker | Fixed per user DEC-057 and BA DEC-059: `users.email_verified_at`; existing-account accept requires it; logged-in holder verifies by code; reset sets it; API and DB enforced | ADR-021 (new), data-model users, tenant-isolation §3.4–3.5, security §1.1 |
| F-02 | blocker | Fixed: RESTRICTIVE policies for membership INSERT and internal-note SELECT; `user_id` immutable (no grant + trigger); status guard keyed on `current_user`; no runtime-role writes to verification state; raw-token definer functions; one test per item (a)–(d) | ADR-013, tenant-isolation §3.2–3.5, §5.3, data-model |
| F-03 | major | Fixed: `supportai_definer` NOLOGIN BYPASSRLS owns definer functions; "works with no context" tests; seed through service layer under membership context | ADR-013, data-model §8, deployment-topology §2.4 |
| F-04 | major | Fixed: exhaustive context sources C1–C3; all pre-membership flows in definer functions; org/counter/category creation only via `create_organization`; job scope limited by worker-role grants; lint test | tenant-isolation §3.3, ADR-013 |
| F-05 | major | Fixed: T-DL threat model stated with guarantees G1–G6 and explicit non-guarantees; worker-only issuance closes the code/reset issuance gap; residual RSK-035 escalated (Q-071); data-layer suite written to T-DL | ADR-013, security §0, tenant-isolation §5.3 |
| F-06 | major | Fixed: transaction patterns A/B/C; contextvar re-application at every begin; pool settings and relation to threadpool; pool-exhaustion and counter-persistence tests | ADR-005, ai-rag §3, security §1.1 |
| F-07 | major | Fixed without scope change (DEC-058): TXT never capped below 5,242,880 code points; PDF text cap 10,485,760; page cap removed; residual stated plainly for Q-062 | ADR-010, data-model, ai-rag §1 |
| F-08 | minor | Fixed: sources `id` PK; article FK `ON DELETE CASCADE`; `chunk_id` snapshot (no FK); tests | data-model |
| F-09 | minor | Fixed: `app_current_org/user/role()` helpers with `nullif(…, true)` everywhere | ADR-013, tenant-isolation §3.2 |
| F-10 | minor | (a) `invited_name` added (BA DEC-060/BR-161); (b) revoke keeps membership pending, re-issue is the path, discard not added (no requirement); (c) BA DEC-060/BR-160 implemented (creation and acceptance rejected; trigger + function checks); (d) `worker_heartbeats` added | data-model, ADR-021 |
| F-11 | minor | Fixed: org-row `FOR UPDATE` in category and owner guards; `FOR SHARE` vs `FOR UPDATE` for assignment vs deactivation; CAS finalisation; concurrency tests | data-model, ADR-019, tenant-isolation §5.7 |
| F-12 | minor | Fixed: column-level grants for `users` and other tables; CI grant assertions. Optional RLS on `users` deferred (login needs by-email lookup), recorded as post-MVP hardening | ADR-013, tenant-isolation §3.4, data-model users |
| F-13 | minor | Fixed: "failure" defined (validation errors never count); trusted-proxy rule incl. local Compose and load test; BR-153 note | ADR-016 |
| F-14 | minor | Fixed: "not live — update failed" state (ASM-023 for BA); failed-version chunks deleted; lock heartbeat | ADR-019, ai-rag §1 |
| F-15 | minor | Resolved by F-16: the triggers are removed; BR-053/BR-054 stay service rules with tests | data-model |
| F-16 | minor | **Accepted** (see Part 1): ticket-domain triggers deferred; no escalation needed | data-model, Part 1 |
| F-17 | minor | Decided by BA (DEC-061, BR-162/NFR-110); applied as DB CHECKs; organization name CHECK added; markers removed | data-model, nfr-mapping |
| F-18 | nit | Multi-arch images, CPU torch, baked model, Sprint 0 spike | ADR-009, deployment-topology §2.3 |
| F-19 | nit | Reference fixed | ADR-005 |
| F-20 | nit | No CHECK; invalidate on 5th failure inside the function | data-model |
| F-21 | nit | Dropped `last_assignee_membership_id` | data-model |
| F-22 | nit | `pg_trgm` conditional in ADR-006 | ADR-006, data-model |
| F-23 | nit | Slug drop tied to ASM-015 | data-model |
| F-24 | nit | Note only; verification deferred to release (DEC-056) | — |

### 3.2 DevOps findings (docs/reviews/phase-3-devops-review.md)
| ID | Sev. | Change made (or reason) | Where |
|---|---|---|---|
| F-01 | major | Fixed: `TRUSTED_PROXY_CIDRS`, right-to-left XFF from trusted peers only, local Compose rule, spoof test (DEC-066, approved DEC-073) | ADR-016, security §4 |
| F-02 | major | Fixed: `WORKER_MODE=embedded` local default; identical semantics confirmed; memory budget, mem_limit proposal, minimum VM 4 GB (ASM-024), measured in Sprint 0 | deployment-topology §2.3, ADR-019 |
| F-03 | major | Fixed: one-shot `migrate`; idempotent superuser bootstrap; healthchecks and `depends_on`; start-up diagram; RLS-compatible, idempotent, fictional seed (demo and load targets, real Argon2, index jobs); model baked and forced offline | deployment-topology §2.1–2.4, ADR-005, ADR-009 |
| F-04 | major | Fixed: `Embedder` interface + `FakeEmbedder`; cached real-model CI job; CI shape | ADR-009, ADR-011 |
| F-05 | major | Fixed: backup/restore preserving roles, ownership, RLS, grants; post-restore isolation check; separate key backup; forward-only security migrations; head-check coupling; `down -v` user-run (DEC-069, approved DEC-073) | deployment-topology §6, data-model §8 |
| F-06 | major | Fixed: explicit local-dev cookie rule (DEC-067, approved DEC-073; development-only per DEC-073(4)) | ADR-014 |
| F-07 | minor | Fixed: live / ready / worker endpoints; worker command healthcheck | deployment-topology §5 |
| F-08 | minor | Fixed (architecture part): breaker/RPM in memory per process; latency log fields; runbook queries are DevOps Phase 5 | ADR-008, ADR-018, deployment-topology §5 |
| F-09 | minor | Fixed: allow-list redaction, no body echo, no query-string tokens, IP retention note, Mailpit local-only | ADR-018, data-model §6 |
| F-10 | minor | Fixed (architecture part): fail-fast config rule; env-only DB passwords; `.env.example` is DevOps Phase 5 | ADR-004, deployment-topology §2.5 |
| F-11 | minor | Fixed: housekeeping scheduler with `dedupe_key`; lock heartbeat; poll backoff; failed jobs visible | ADR-019, data-model jobs |
| F-12 | minor | Fixed: additions (a)–(g) reflected; pre-deploy checklist; RSK-036 added. RSK-004/012 updates stay with DevOps via the Coordinator | deployment-topology §3–4 |
| F-13 | minor | Answered: PostgreSQL 16; 127.0.0.1 binding; configurable ports; fake provider default; demo proxy is DevOps's choice (ops decision) | deployment-topology §2.1, ADR-006 |
| F-14 | nit | Docker Engine/Compose v2 target; Podman best effort | ADR-011 |
| F-15 | nit | Load test with fake provider, no concurrent indexing, host specs reported | nfr-mapping NFR-030 |

### 3.2a Tech Lead re-review of v0.2 (R-01..R-07)
| ID | Sev. | Change made (or reason) | Where |
|---|---|---|---|
| R-01 | blocker | Fixed: INSERT on `invitations` limited by column grant to `organization_id, membership_id, token_hash, created_by_membership_id`; `invitations_guard` trigger rejects non-null verification/acceptance/lifecycle columns unless definer and forces `expires_at = created_at + 72 h`; INSERT on `memberships` also column-limited; review of other INSERT grants; data-layer tests | tenant-isolation §3.4, §5.3; ADR-013 Decision 4(a)/(a2), Verification; data-model invitations, memberships |
| R-02 | major | Fixed: `ALTER DEFAULT PRIVILEGES … REVOKE EXECUTE ON FUNCTIONS FROM PUBLIC`, `REVOKE ALL … FROM PUBLIC` per function, explicit `GRANT EXECUTE` per "Callable by"; CI assertion over `pg_proc.proacl` | data-model §8; ADR-013 (a3), Verification; tenant-isolation §3.4 |
| R-03 | minor | Specified: CI and post-restore `pg_auth_members` assertion that app and worker roles cannot reach definer/owner; `SET ROLE` test (implemented Phase 5) | ADR-013 Verification; tenant-isolation §5.3; data-model §8; deployment-topology §4 checklist |
| R-04 | minor | Wording corrected: under T-DL the invitation token gives no protection; the code and verified flag do; any verified account can be associated | tenant-isolation §3.4 notes, §3.5; security §0, §3; nfr-mapping NFR-081; RSK-035; Q-071 |
| R-05 | minor | Fixed: `revoked_at`/`superseded_at` set-once via guard trigger; test | tenant-isolation §3.4, §5.3; ADR-013; data-model |
| R-06 | minor | Stated: T-DL is SQL-level only; embedded mode puts the worker DSN in the API process (local-demo residual on RSK-035); non-local deployment must use `WORKER_MODE=separate` (DEC-072, approved DEC-073) | ADR-013 T-DL; security §0; deployment-topology §4; RSK-035 |
| R-07 | nit | Q-071 option (b) completed: all five functions + `auth_sessions` writes exclusive to the auth role; remaining gaps (SQLi inside the auth module, tenant reads); cost caveat | §2.3 above; open-questions Q-071 (appended note) |

### 3.3 Coordinator requests
- Mermaid diagrams: no ";" in message or label text (tenant-isolation §2 fixed; ai-rag flowchart label fixed; new start-up diagram checked).
- RSK-033 status updated in risks.md to reflect BR-159 mitigation and the code-email nuisance residual.

---

## Impact on later phases
| Phase | Impact of these decisions |
|---|---|
| 4 UX design | Q-049 drives login, portal, join and chooser (Q-066). Invitation screens: new email (code → name/password); existing account (log in → verify-by-code step only when unverified → accept, with "the organization will see your name and email"). Async publish states incl. "Not live — update failed" (ASM-023). BR-162 field counters. Throttle and generic-error copy. Chat offer-ticket/offer-escalation states, plain-text answers |
| 5 Technical planning | API contract: org in path, 404 non-disclosure, fragment tokens, refresh/CSRF, flags, page sizes, BR-162 limits and error codes, invitation error cases (BR-160), no verified-flag field anywhere. Standards: TenantContext-only repositories, context-source lint, no session-level SET, no connection across slow work. **Sprint 0 / first sprint:** DB layer (bootstrap, four roles, RLS, RESTRICTIVE policies, grants, definer functions, data-layer suite), memory spike. DevOps: Compose per deployment-topology §2, CI per ADR-011, backup/restore scripts, runbook, `.env.example` (PROPOSE). QA: API + T-DL data-layer suites, squatting tests, anti-lockout, concurrency, post-restore check, RAG evaluation, DEC-046 load test |
| 6 Implementation | Migrations and definer functions are security-critical (tenant-isolation-check). Ticket rules in the service only (F-16). Every auth/invitation story includes credential-isolation and verified-flag tests |
| 7 Testing | NFR-084 dual-layer tests to the T-DL definition; residuals listed, not asserted; threshold calibration; p95 per DEC-046 |
| 8 Release | NFR-106 revisit; external verification (DEC-056); retention gate incl. IPs (NFR-024); same-site deployment; pre-deploy checklist incl. RSK-036 role check; Q-071 revisit before real data |
| Q-049 = A (decided) | No requirement rework needed |
| Q-071 = (a) (decided, demo only) | No `supportai_auth` role in the MVP. Adding it (Q-071 (b) or equivalent) is a **precondition for any production use or real data** (release gate) |
| DEC-073 user requirements + DEC-075 | Sprint 0 DB layer includes the §3.4a no-bypass checks (CI, post-restore, startup), `app_current_session()` and the V1–V6 self-validation in every definer function with per-function tests; startup test for the development-only cookie exception |

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial brief | Solution Architect |
| 0.2 | 2026-12-26 | Review response (Part 3, all TL and DevOps findings); new Part 1 DEC-064, DEC-068, DEC-070; F-16 accepted; new Part 2 Q-071 and S-9..S-13 (DEC-062, DEC-063, DEC-065..067, DEC-069); S-5 restated for F-07; impact refreshed | Solution Architect |
| 0.3 | 2026-12-26 | TL re-review R-01..R-07: review-response §3.2a; Q-071 text corrected and option (b) completed; S-9b (DEC-072) | Solution Architect |
| 1.0 | 2026-12-26 | Approved: user answers table (DEC-073, DEC-074); every Part 2 item marked answered; Q-064 final positions; impact table updated (Q-071 (b) as production precondition; DEC-073 requirements and DEC-075 in Sprint 0) | Solution Architect |
