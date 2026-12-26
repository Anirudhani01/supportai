---
name: decision-log
description: Record decisions, assumptions, risks, open questions, and baseline changes in SupportAI's governance logs in a consistent format. Use whenever any role makes a choice, assumes something, finds a risk, needs a user answer, or changes an approved artifact; also for writing ADRs.
---

# Decision log

## Where
| Item | File | ID |
|---|---|---|
| Decision | `docs/governance/decision-log.md` | DEC-### |
| Assumption | `docs/governance/assumptions.md` | ASM-### |
| Risk | `docs/governance/risks.md` | RSK-### |
| Open question | `docs/governance/open-questions.md` | Q-### |
| Change to approved artifact / PRD | `docs/governance/change-log.md` | CHG-### |
| Architecture decision | `docs/architecture/adr/ADR-###-<slug>.md` (template `docs/templates/adr.md`) | ADR-### |

## Rules
1. Read the file first; use the next free ID. **Append only** — never delete or rewrite rows. To change an entry, update its Status column and add a dated note.
2. Every entry: date (YYYY-MM-DD), owner role, source/reference (PRD §, US-, Q-).
3. A **decision** records who decided. Only the user decides product/scope matters; roles may only *propose*.
4. An **assumption** must name how and by when it will be validated.
5. A **risk** needs impact (Critical/High/Medium/Low), likelihood, mitigation, owner, status.
6. A **question** must state why it matters (what it blocks) and the options if known (PRD recommendations labelled as such).
7. When a question is answered, record the answer in the question row and create the resulting DEC entry.
