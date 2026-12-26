---
name: release-checklist
description: Go/no-go checklist for a SupportAI release or demo deployment. Use at the Phase 8 gate, run by DevOps with QA and Tech Lead.
---

# Release checklist

## Quality
- [ ] Test summary report exists; all P0 test cases executed with evidence.
- [ ] Cross-tenant isolation suite passes for every resource type.
- [ ] No open Critical/High defects (or each explicitly accepted by the user).
- [ ] MVP success criteria (PRD §16.2) demonstrated.

## Security & privacy
- [ ] No secrets in repo; `.env.example` only; production secrets configured outside source control.
- [ ] HTTPS, CORS allowlist, rate limits configured.
- [ ] AI-processing notice shown to customers (PRD §15.2); no real sensitive data in demo environments.
- [ ] Dependency vulnerability check run; results recorded.

## Operations
- [ ] Migrations tested on a fresh DB and on upgrade.
- [ ] Health check endpoint verified.
- [ ] Runbook and rollback plan written and rehearsed.
- [ ] Free-tier limits re-verified (date + source) and documented.
- [ ] Backup/restore approach confirmed for the chosen DB tier.

## Documentation
- [ ] Setup and deployment docs current; release notes written; change log updated.

## Sign-offs
QA ☐  Tech Lead ☐  DevOps ☐  **User (go/no-go) ☐**

Output: `docs/reviews/release-<version>-checklist.md`. Never deploy before the user's explicit GO.
