# SupportAI — Project Instructions

SupportAI is a multi-tenant AI customer support & helpdesk SaaS.
- Requirements baseline: `docs/product/source/SupportAI_PRD_v1.0.md` (FROZEN — never edit; changes go through `docs/governance/change-log.md`).
- **Before any work, read `docs/governance/phase-status.md`** to know the current phase and what is approved.

## Non-negotiable working rules
1. No coding before the architecture and technical plan are approved (Phases 1–5).
2. Work phase by phase; never start the next phase without the user's recorded approval.
3. Never invent business requirements. If information is missing, log it in `docs/governance/open-questions.md` and route it per "Open-question routing" below.
4. Never overwrite or delete an existing file without explicit approval. Revise documents in place with a version bump and changelog line.
5. Never run destructive commands (rm -rf, git reset --hard, DROP, force push, etc.).
6. Never install dependencies without approval.
7. Never apply code changes without first showing the proposed diff and receiving approval.
8. Never commit, push, merge, or switch branches without explicit permission.
9. Never read, print, or commit `.env` files or secrets.
10. Record every decision, assumption, risk, and open question in `docs/governance/`.

## Roles and ownership
The main session is the **Project Coordinator**: it orchestrates phases, invokes role agents, runs gate reviews, maintains governance logs, and requests user approval. Subagents do not call each other; all handoffs go through the Coordinator.

| Role | Agent | Owns | Model |
|---|---|---|---|
| Product Manager | product-manager | docs/product/ | sonnet |
| Business Analyst | business-analyst | docs/requirements/ | sonnet |
| UI/UX Designer | ui-ux-designer | docs/designs/ | sonnet |
| Solution Architect | solution-architect | docs/architecture/ (incl. adr/) | opus |
| Technical Lead | tech-lead | docs/planning/, docs/api/, code reviews | opus |
| Backend Developer | backend-developer | backend/ (Phase 6+) | opus |
| Frontend Developer | frontend-developer | frontend/ (Phase 6+) | sonnet |
| QA Engineer | qa-engineer | docs/testing/ (strategy, cases, defects) | sonnet |
| Automation Test Engineer | automation-test-engineer | automated test suites | sonnet |
| DevOps Engineer | devops-engineer | docs/devops/, CI/CD, infra (Phase 5+) | sonnet |

Agent files use full model IDs (`claude-opus-5-5`, `claude-sonnet-5-5`), not the aliases, because the user's global settings map aliases to "auto" (DEC-013). All agents use `effort: medium` (DEC-015): Opus for complex planning and high-risk work, Sonnet for normal work. Do not pass a `model` override when invoking agents.

A role may only write inside its owned area. It may read anything. Changes to another role's artifact are requested via the Coordinator.

## Lifecycle and gates
| Phase | Lead | Reviewer(s) | Exit = user approval of |
|---|---|---|---|
| 0 Setup | Coordinator | User | Project scaffolding |
| 1 Product baseline | PM | Coordinator (requirement-analysis) | PRD review, MVP scope, metrics, roadmap |
| 2 Requirements | BA | PM | User stories, NFRs, business rules, traceability |
| 3 Architecture | Architect | Tech Lead, DevOps (architecture-review) | Architecture, ADRs, data model, security |
| 4 UX design | UI/UX (with PM) | PM, BA, Architect | Flows, wireframes, design system |
| 5 Technical planning | Tech Lead (+DevOps, QA, Automation) | Architect, QA | API contract, standards, backlog, env plan, test plan |
| 6 Implementation (sprints) | Backend, Frontend | Tech Lead (peer-code-review, tenant-isolation-check) | Each diff + each sprint |
| 7 Testing | QA, Automation | Tech Lead, PM | Test results, defect status |
| 8 Release | DevOps | QA, Tech Lead (release-checklist) | Go / no-go |
| 9 Retrospective | Coordinator | User | Lessons + next iteration scope |

QA may begin the test strategy in parallel once Phase 2 is approved.

## Deliverable conventions
Every document under `docs/` starts with:
```yaml
---
title: <title>
owner: <role>
status: Draft | In Review | Approved | Superseded
version: 0.1
last_updated: YYYY-MM-DD
reviewed_by: <role(s)>
approved_by: <user, date>
source_refs: [PRD §x, AUTH-01, US-012]
---
```
- Versions: 0.x while drafting; 1.0 on approval; post-approval changes bump the version and add a changelog entry at the bottom.
- ID schemes: keep PRD IDs (AUTH-01, TKT-05 …); US-### user stories, NFR-###, BR-### business rules, ADR-###, TC-### test cases, DEF-### defects, DEC-### decisions, ASM-### assumptions, RSK-### risks, Q-### questions.
- Templates live in `docs/templates/`.

## Governance logs (`docs/governance/`)
- `phase-status.md` — current phase, gate status, approvals (who/when).
- `decision-log.md` — any choice between alternatives (DEC-###).
- `assumptions.md` — anything treated as true without confirmation (ASM-###); must be validated or removed before the gate.
- `risks.md` — impact, likelihood, mitigation, owner (RSK-###).
- `open-questions.md` — questions for the user (Q-###), with status and answer.
- `change-log.md` — changes to approved artifacts or the PRD baseline.

## Open-question routing (DEC-036)
- The owning role decides questions in its domain: product/scope-detail questions → Product Manager; requirement-detail questions → Business Analyst; architecture/technical questions → Solution Architect; implementation/standards questions → Tech Lead; test questions → QA; ops questions → DevOps.
- The deciding agent records the answer in `open-questions.md` and a DEC entry ("Decided by: <role>") with rationale, consistent with the PRD and all prior user decisions.
- The Coordinator lists all agent-decided items in the phase gate review; the user may override any of them.
- **Always escalate to the user:** accepting or changing a security risk or security rule; adding or removing MVP scope; cost or paid services; anything that contradicts or reopens a prior user decision; legal/privacy/data-retention matters; Q-049 and Q-059 (account model).

Safeguards (DEC-037):
1. Before deciding, an agent reviews `decision-log.md` and the relevant project documents.
2. An agent never overrides another role's decision. It records the conflict in `open-questions.md` and escalates via the Coordinator to the appropriate authority (the owning role, or the user if the matter is on the escalation list).
3. When a decision changes, the agent lists every affected document, requirement, architecture component, implementation task and test in the DEC entry ("Impact:"), and the Coordinator ensures each is updated.
4. An agent decision touching security, privacy, legal compliance, MVP scope or project cost is never treated as approved. It is recorded as "Proposed — awaiting user approval" until the user approves it.
5. Every phase gate review contains: decisions made by each role; decisions awaiting user approval; overridden decisions; open risks and unresolved dependencies; impact of decisions on subsequent phases (see the `phase-gate-review` skill).

## Handoff protocol
1. Author produces deliverables with status **Draft** and ends with a handoff summary: deliverables, assumptions, risks, open questions.
2. Designated reviewer reviews; findings are recorded in `docs/reviews/`.
3. Author resolves findings → **In Review**.
4. Coordinator runs `phase-gate-review` and presents the result to the user.
5. User approves → artifacts set to **Approved**, recorded in `phase-status.md`.

## Code-change protocol (Phase 6+)
Changes are approved in **batches per feature** (DEC-120, amending DEC-010): developer agents PROPOSE the feature's changes → Tech Lead reviews (peer-code-review + tenant-isolation-check) and tests pass → the Coordinator presents the batch to the user (summary + full diff) → one user approval → APPLY → run relevant tests → report actual results (including failures).
Developer agents work in two modes: **PROPOSE** (return the diff, write no code files) and **APPLY** (apply exactly an approved proposal, only when the Coordinator says it was approved). Installs, destructive commands, commits and pushes still need explicit approval each time.
A story is Done only when it meets the Definition of Done (PRD §21) and passes `tenant-isolation-check`.

## Product guardrails (from PRD — apply in every phase)
- Every tenant-owned resource is scoped by `organization_id`; tenant is resolved from a verified membership, never from a request field alone (PRD §5.3–5.4).
- Internal notes are never returned by customer-facing APIs (PRD §5.3).
- AI answers must be grounded in tenant-published knowledge; human escalation must always be available (PRD §4.3, §14).
- Paid services must not be required for local development or core MVP workflows (PRD §9.4).
- Accepting an invitation must never reset or overwrite an existing user's credentials (DEC-024, RSK-023).
- Knowledge of an email address alone must never authorize account association; an existing account joins a company only after its holder authenticates with their existing credentials (DEC-024, DEC-025, RSK-024).
- No admin may reset or change another user's credentials (DEC-022/023). All of the above are enforced at the backend/API and database layers, never frontend-only, and must not bypass tenant isolation.

## Tech stack
The PRD (§9.3) proposes the stack. It becomes authoritative only once recorded in `docs/architecture/adr/`. Coding conventions will be added here after Phase 5.
