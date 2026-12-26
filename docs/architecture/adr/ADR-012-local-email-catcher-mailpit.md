---
title: "ADR-012: Local email catcher — Mailpit, behind an EmailSender interface and outbox"
owner: Solution Architect
status: Accepted (Architect decision DEC-043, confirmed as Phase 3 baseline by the user, DEC-073)
version: 1.0
last_updated: 2026-12-26
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §4.1 item 12, §6.8, §9.3, §9.4, §9.5, AUTH-08, NFR-061, NFR-097, BR-025, BR-157, DEC-023, DEC-031, RSK-022, DEC-043]
---

# ADR-012: Local email catcher — Mailpit

## Context
The MVP sends exactly two emails: the password-reset link and the agent-invitation verification code (DEC-031). In the local demo they go to a local catcher; Mailpit was the candidate (DEC-023). NFR-097 needs reset responses whose timing does not depend on account existence.

## Decision
- **Mailpit** runs as a Compose service (SMTP on 1025, web UI on 8025, bound to localhost). It never delivers externally.
- The backend has an `EmailSender` interface with an `SmtpEmailSender` implementation configured by `SMTP_HOST/PORT/FROM` (PRD §9.5). Swapping in a real provider later is a config change (RSK-022).
- **Outbox through jobs (ADR-019):** the request handler enqueues `reset_request(email)` or `send_verification_code(invitation_id)` and returns. The worker resolves the account, generates the secret (storing only its hash/HMAC), renders a plain-text template and sends it. The plaintext secret exists only in worker memory and in the email, never in a DB row. The hash/HMAC is stored through the worker-only functions `issue_reset_token` / `issue_invitation_code` (ADR-013 v0.2), which the API role cannot call. **Recipient rule (DEC-075):** `issue_reset_token(email, token_hash)` and `issue_invitation_code(invitation_id, code_hmac)` look up the target themselves and return the stored address. The worker sends only to that returned address and never to an address taken from the job payload. Because the request does the same work for known and unknown emails, response timing is uniform (NFR-097).
- Link base URL from config (`PUBLIC_BASE_URL`).

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| MailHog | Familiar | Believed unmaintained (unverified) | Mailpit is the candidate |
| Log emails to console | Zero setup | Not demonstrable to users | Demo needs a UI |
| Real provider | Real delivery | Account/cost; outside MVP | RSK-022, PRD §9.4 |

## Consequences
The worker must be running for emails to be sent (embedded by default, so it runs whenever the API runs); `/api/v1/health/worker` reports its heartbeat. Mailpit shows links and codes in clear and must stay bound to 127.0.0.1 (DevOps F-09d).

## Verification
Integration tests read the messages through Mailpit's HTTP API. Assert the code or link reaches only the bound address, and that none of it appears in logs. Mailpit license (believed MIT) and ports are **UNVERIFIED** (RSK-028): https://mailpit.axllent.org, access date pending (Q-065).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR | Solution Architect |
| 0.2 | 2026-12-26 | Worker-only issuance functions (TL F-05); embedded worker and health endpoint (DevOps F-02, F-07); Mailpit local-only note (DevOps F-09) | Solution Architect |
| 1.0 | 2026-12-26 | Confirmed as baseline (DEC-073); recipient taken only from the issuance function's return value (DEC-075) | Solution Architect |
