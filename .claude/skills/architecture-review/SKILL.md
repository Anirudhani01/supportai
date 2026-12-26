---
name: architecture-review
description: Review SupportAI architecture documents and ADRs against requirements, NFRs, tenant isolation, AI safety, security, cost, and operability. Use for the Phase 4 gate, Tech Lead/DevOps reviews of the architecture, or any proposed architectural change.
---

# Architecture review

## Checklist
**Requirements fit**
- [ ] Every P0 requirement and NFR maps to a component/mechanism (`nfr-mapping.md`).
- [ ] No open product decision (PRD §20) is pre-empted without a user answer.

**Tenant isolation (PRD §5.4)**
- [ ] Tenant resolved from verified membership; never from request field alone.
- [ ] `organization_id` on every tenant-owned table; composite constraints prevent cross-tenant references.
- [ ] RLS decision recorded (ADR) incl. connection-pool context handling if used.
- [ ] Vector search filtered by tenant and publication state.

**AI / RAG (PRD §14)**
- [ ] Provider behind an interface; timeouts, quota/rate-limit handling, fallback to ticket.
- [ ] Retrieved content treated as data; prompt-injection mitigations; similarity threshold.
- [ ] Minimal personal data sent to provider; usage logged without secrets.

**Security (PRD §15.1)**
- [ ] Token/cookie design, CSRF/XSS approach, rate limits, upload validation, secrets handling.

**Cost & operability (PRD §9.4)**
- [ ] Local dev requires no paid services.
- [ ] Free-tier constraints assessed with cited, dated sources (memory for embeddings, storage persistence, sleep, connection limits).
- [ ] Health checks, logging, migrations, backup approach.

**ADR quality**
- [ ] Context, decision, alternatives considered, consequences, status.

## Output
`docs/reviews/<artifact>-architecture-review.md` using `docs/templates/review-record.md`, verdict: APPROVE / APPROVE WITH CHANGES / REJECT.
