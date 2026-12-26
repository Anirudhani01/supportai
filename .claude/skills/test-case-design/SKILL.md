---
name: test-case-design
description: Derive SupportAI test cases from user stories and acceptance criteria and keep the traceability matrix current. Use when QA or Automation designs test cases or checks coverage.
---

# Test case design

## Steps
1. For each approved user story, take each acceptance criterion and derive:
   - Positive case(s)
   - Negative / validation cases
   - Boundary cases (only for limits that are defined; undefined limits → raise Q-###)
   - Permission cases per role (customer, agent, admin, owner, platform operator, inactive member)
   - Cross-tenant case if the story touches tenant-owned data (see `tenant-isolation-check`)
2. For AI stories also add: grounded answer with source; no evidence → decline + escalation offer; prompt injection inside a knowledge document; provider timeout/quota → helpful fallback, message not lost (PRD §6.2, §14).
3. Write each case with `docs/templates/test-case.md`: TC-###, US/AC ref, preconditions, steps, test data, expected result, priority, automation candidate (Y/N).
4. Update the traceability matrix: PRD ID → US → AC → TC.
5. Report coverage gaps: ACs without TCs, TCs without ACs.

Never invent expected results — if the requirement doesn't define the behaviour, log a question.
