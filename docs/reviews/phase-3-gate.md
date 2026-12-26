---
title: Phase 3 Gate Review — Architecture
owner: Project Coordinator
status: Approved
version: 1.0
approved_by: User, 2026-12-26 (DEC-073, DEC-074, DEC-076)
last_updated: 2026-12-26
source_refs: [docs/architecture/*@0.2–0.3, ADR-001–ADR-021, docs/reviews/phase-3-tech-lead-review.md@0.3, docs/reviews/phase-3-devops-review.md, DEC-039–DEC-072]
---

# Phase 3 Gate Review — Architecture

## Deliverables checklist
| Deliverable | Version | Result |
|---|---|---|
| overview.md, data-model.md, tenant-isolation.md, security.md, ai-rag-design.md, deployment-topology.md, nfr-mapping.md (74/74 NFRs mapped), account-model.md, architecture-questions.md | 0.2–0.3, In Review | Pass |
| ADR-001–ADR-021 | 13 accepted by the Architect (user may override); the rest Proposed | Pass |
| Diagrams (8, Mermaid; published as the "SupportAI Architecture" artifact) | v0.2 | Pass |

## Review history
- **Tech Lead:** REQUEST CHANGES (2 blockers, 5 majors) → v0.2 REQUEST CHANGES (narrow: R-01 blocker, R-02 major) → v0.3 **APPROVE**. Two Phase 5 coding-standard notes (N-01, N-02).
- **DevOps:** APPROVE WITH CHANGES (0 blockers, 6 majors). All 6 majors addressed in v0.2. DevOps did not re-review. Coordinator spot check: client IP/trusted proxy, embedded worker mode with memory limit, migrate service, FakeEmbedder, backup with roles, and the cookie rule are all present in the documents.
- **BA follow-ups:** requirements v1.1 (DEC-059–061) and stories v1.2 (DEC-071).

## Decisions made by each role (user may override)
| Role | Decisions |
|---|---|
| Solution Architect | DEC-039 stack and modular monolith baseline. DEC-040 MiniLM-L6-v2, 384-dim. DEC-041 RAG parameters (chunk 200/overlap 40, top-k, threshold). DEC-042 Gemini behind an LLMProvider interface plus a fake. DEC-043 Mailpit. DEC-044 polling notifications every 30 s. DEC-045 PostgreSQL job queue. DEC-046 load-test profile. DEC-047 5 MB = 5 MiB, email normalisation. DEC-064 transaction/connection model. DEC-068 operability. DEC-070 data-model refinements, incl. accepting the Tech Lead's F-16 simplification |
| Business Analyst | DEC-059 applies DEC-057. DEC-060 invite vs existing membership, member-list names. DEC-061 field-length limits. DEC-071 async publish and failed re-index behaviour |
| Coordinator | DEC-058 routing of review findings |

## Decisions awaiting user approval (DEC-037: security, privacy, legal, scope or cost)
| Item | Decision(s) |
|---|---|
| **Q-049 account model** | ADR-020. Architect recommends **A: one global login per person, with one membership per company**, plus safeguards |
| **Q-059** | Architect recommends **(a): separate per-company credentials ruled out** under DEC-024(1) |
| **Q-071 data-layer residual (RSK-035)** | Architect and Tech Lead recommend **(a): accept for the fictional-data demo**, now that R-01/R-02 are fixed. Option (b): a dedicated auth DB role, at least 1–2 days |
| Q-007 token design | DEC-049 |
| Q-061 tenant isolation DB layer | DEC-050, revised by DEC-062 and DEC-072 |
| Verified-email mechanism | DEC-063 |
| Q-034 rate limits, anti-lockout, verification code | DEC-051, DEC-052, DEC-066 |
| Q-062 uploads | DEC-053, amended by DEC-065. TXT is never narrowed below 5 MiB. An unusual PDF within 5 MiB may be rejected |
| Q-063 | DEC-048 Argon2id, DEC-054 audit logging, DEC-055 AI safety safeguards |
| Local cookie rule | DEC-067 |
| Backup, secrets, logs | DEC-069 |
| Separate worker for non-local deployments | DEC-072 |
| Q-033 pass criterion | ≥ 90% of answerable questions correctly cited; 100% on decline, cross-tenant and prompt-injection probes |
| Q-064 | Pin ASVS 4.0.3; accept the listed deviations for the demo |
| Q-066 (if Q-049 = A) | Workspace chooser for staff in more than one company; an existing account may create an organization |
| Q-067 | Stay local-only for now; Gemini free tier acceptable only with fictional data |
| Q-068 | No in-app "password changed" notice in the MVP |

## Overridden decisions
None. The Architect/Tech Lead disagreement on F-16 (ticket-domain DB triggers) was resolved by the Architect accepting the Tech Lead's position (DEC-070). No role overrode another role's or the user's decision.

## Open risks and unresolved dependencies
- RSK-035 data-layer residual (waits on Q-071). In embedded worker mode the worker's DB credentials are also held by the API process (local demo only).
- RSK-028 external facts unverified (DEC-056; verify before release).
- RSK-021/023/024/026/027/033 mitigated by design; tests needed in Phase 5/6.
- RSK-029 cross-site cookies on hosted deployment. RSK-036 hosted Postgres must support the role model. RSK-010 embedding RAM on free hosts. All three apply only to the stretch goal.
- The PostgreSQL behaviours relied on (RLS, column grants, default privileges) must be proven by the Phase 6 data-layer test suite.

## Impact on subsequent phases
- **Phase 4 (UX):** a workspace chooser if Q-049 = A (Q-066). Verification-code entry screens for invites. "Indexing" and "Not live — update failed" article states. Notification polling. Field-length validation messages. Category picker on escalation.
- **Phase 5 (Tech Lead/DevOps/QA):**
  - API contract from the ADRs.
  - Coding standards including N-01/N-02.
  - Compose with a migrate service, `.env.example` and memory limits.
  - CI with FakeEmbedder, a cached real-model job, function-permission and role-membership checks.
  - A test plan including the data-layer suite and the Q-033 evaluation set.
- **Phase 6:** a Sprint 0 spike (torch on multi-arch, memory measurement), then the security migrations, which are forward-only.
- **Phase 8:** verify all UNVERIFIED citations and terms (DEC-056). Separate worker mode for any non-local deployment.

## Recommendation
**READY WITH CONDITIONS.** Architecture approved once the user answers Q-049, Q-059 and Q-071 and approves (or amends) the proposed security decisions above.

## Gate outcome (2026-12-26)
**APPROVED.** Q-049 = one global login + membership per company; Q-059 no per-company passwords; Q-071 (a) accepted for fictional-data demo only; all security proposals approved plus four user security requirements (DEC-073); Q-064 final — V2.5.5 accepted deviation, 12–128 Argon2id a project choice (DEC-074); DEC-075 definer-function self-validation acknowledged, app must verify current password before change_own_password (DEC-076). Architecture and ADRs v1.0 Approved; PRD v1.2 (usage restriction); requirements cleaned of Q-049 holds (DEC-077).
