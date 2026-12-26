---
title: Phase 2 Decision Brief — Requirements Questions
owner: Business Analyst
status: Approved
version: 1.1
last_updated: 2026-12-26
reviewed_by: Product Manager; Project Coordinator
approved_by: User, 2026-12-26 (DEC-035); v1.1 change under DEC-036 (owner authority) applying user decision DEC-073, CHG-008
source_refs: [DEC-073, Q-046, Q-066, docs/governance/open-questions.md Q-008, Q-017, Q-024..Q-028, Q-030, Q-034, Q-035..Q-037, Q-039, Q-041, Q-047, Q-049, Q-050..Q-060, docs/product/decision-brief.md, PRD v1.1 §23, DEC-016, DEC-019, DEC-022, DEC-023, DEC-024, DEC-025, DEC-026, DEC-027, DEC-028, DEC-029, DEC-030, DEC-031, DEC-032, DEC-033, DEC-034, DEC-035]
---

# Phase 2 Decision Brief — Requirements Questions

## Purpose
Record of the questions that blocked or shaped the Phase 2 requirements, with the user's answers (DEC-030 to DEC-034). All Phase 2 questions are answered; only Phase 3 and later items remain open. Phase 2 was approved by the user on 2026-12-26 (DEC-035).

## How to read this document
- Part A is the summary: every question with its answer, or "Open (Phase 3+)".
- Part B gives each answered question's recorded answer and where it is written in; the items still open (all Phase 3 or later) are in Part B2.
- "Gate resolutions" shows how each former gate confirmation was resolved (DEC-034).
- Part C is the Q-047 security table (approved) and the table of proposed starting values for Architect review (DEC-034), which are not final.

## Content

### Part A — Summary table (answers)
| Q | Topic | Answer | Decision | Written in |
|---|---|---|---|---|
| Q-008 | Data retention | (a) policy required before real data; no automated deletion in the MVP | DEC-030 | NFR-024, BR-130 |
| Q-013 | How invited agents get credentials | Invite link may still be shown to the admin; the link alone cannot activate the account; the invitee verifies the invited email with a code and sets their own password | DEC-016, refined by DEC-031 | BR-023, BR-149, US-012 AC1 |
| Q-017 | Ticket numbering | (a) per-organization sequence, fixed prefix (`SUP-000123` style) | DEC-030 | BR-050, US-036 |
| Q-024 | Workspace selection | (a) organization from portal URL; no switcher for customers; multi-company staff use the workspace chooser (Q-066, DEC-073) | DEC-030, DEC-073 | BR-007, US-004 AC7, US-017, US-019 |
| Q-025 | Owner vs admin | (a) owner = admin plus managing admins and ownership; BA additions (owner promotes agent to admin; several owners, added only by an owner; admin cannot change or deactivate an owner or another admin; owners also get new-ticket notifications) | DEC-030 | BR-006, BR-032, US-014, US-015, US-057 |
| Q-026 | Ticket statuses and transitions | (a) six statuses, manual close; transition table BR-041 APPROVED with corrections: reopen is an action, T-08 system only | DEC-030, DEC-033 | BR-040 to BR-043, section 5.1 |
| Q-027 | Categories, default priority | (a) admin-managed list incl. a category-management screen and story; seeds Billing, Technical, Account, Other; category REQUIRED (on tickets); default priority Medium | DEC-030 | US-069, BR-051, BR-056, US-034 |
| Q-028 | Escalation and conversation details | (a) one ticket per conversation, prefilled, linked; BA additions 1 to 5 | DEC-030 | BR-074 to BR-076, US-020, 024, 025 |
| Q-030 | Feedback scale and scope | Base only: 1 to 5 stars, optional comment, one per ticket after resolution; no rating on closed; no individual-comment screen; no 30.1, 30.2 or 30.3 | DEC-030 | BR-100, BR-112, US-059, US-062 |
| Q-035 | External-AI notice | (a) static notice, no consent checkbox | DEC-030 | BR-079, US-027 |
| Q-036 | Article lifecycle | (a) draft from upload; original not kept; index on publish; archive and delete; BA additions | DEC-030 | BR-080, BR-081, BR-084, US-028 to 032 |
| Q-037 | Effect of deactivation | (a) tickets return to unassigned; last owner protected; BA additions for customers | DEC-030 | BR-031, US-015, US-016 |
| Q-039 | Support details, "ready" | (a) minimal fields; checklist informational; BA additions | DEC-030 | BR-012, BR-013, US-003, US-011 |
| Q-041 | KPI targets | (a) report only, no targets | DEC-030 | BR-113 |
| Q-047 | Security settings | NFR-090 to NFR-102 approved as presented (Architect verifies in Phase 3). The numeric DEC-029 rate-limit rows are NOT approved (Part C, pending table) | DEC-030 | nfr.md section 2 |
| Q-050 | Customer registers with an existing email | Creates nothing; the holder logs in and explicitly clicks "Join this workspace"; no invitation involved | DEC-025, DEC-027 confirmed, DEC-030, DEC-032 | US-018, US-067, BR-022, BR-142, BR-146 |
| Q-051 | Agent invite for an existing account | Never changes credentials; inert until the intended user logs in and accepts | DEC-024, DEC-027 confirmed, DEC-030 | US-007 AC5, US-068, BR-024, BR-140 |
| Q-052 | Automatic status effects, reopen target, notification gaps | (a) as proposed, except the reopen target (DEC-033: `in_progress` with the previous assignee, else `open` unassigned) | DEC-030, DEC-033 | BR-041, BR-042, BR-090, BR-091 |
| Q-053 | Messages on resolved and closed tickets | (b) none on resolved/closed; reopen first; staff internal notes on resolved | DEC-030 | BR-054, US-049 to 051 |
| Q-054 | Staff rights the PRD leaves open | (a) as proposed (all staff create tickets; owners/admins have all agent ticket actions; any active staff member can be assignee; agents cannot release or reassign; agents take a ticket before replying; no exceptions to agent visibility; agents cannot read the KB admin screens) | DEC-030, DEC-033 | BR-045, BR-047, BR-053 |
| Q-055 | Profile fields and password change | (a) name only plus change password with the current password; email not editable | DEC-030 | BR-030, US-010 |
| Q-056 | Workspace name rules | 3 to 40 characters; lowercase letters, digits, hyphens; unique; reserved words blocked; immutable | DEC-030 | BR-011, US-002 AC4, US-011 AC4 |
| Q-057 | Staff access to non-escalated conversations | (a) no; only conversations linked to an accessible ticket; no staff test chat | DEC-030 | BR-063, US-048 |
| Q-058 | How only the intended agent can activate | User-recommended safeguard: invitation bound to the agent's email; the agent proves ownership with a verification code sent to that email before setting a password; admin never activates or sets a password | DEC-030, DEC-031 | BR-157, NFR-107, US-007 |
| Q-046 | One account in several companies | Resolved by DEC-073: no longer on hold; one account may hold several memberships | DEC-073 | BR-008, BR-022, US-067 |
| Q-049 | Account model (global identity or per company) | One global login per person with a separate membership per company; no per-company passwords | DEC-073 | BR-008, BR-024, BR-140, NFR-026 |
| Q-059 | Is per-company-credentials account model still allowed under DEC-024(1) | Closed by DEC-073: per-company credentials are not used | DEC-073 | BR-008, BR-024, BR-140 |
| Q-066 | Workspace selection and company creation | Multi-company staff choose the workspace in a chooser after login; an existing account may create a company; customers' workspace comes from the portal URL, no customer switcher | DEC-073 | BR-007, US-004 AC7-8, US-002 AC8 |
| Q-060 | Category removal, duplicate names | (a) A category in use cannot be deleted; names unique per organization; at least one category always remains (rename always allowed) | DEC-034 | US-069 AC4-5, BR-056, P-69 |
| ASM-017 | Category on articles | Confirmed: category required for tickets only; articles may have none | DEC-034 | BR-051, BR-056, BR-082, US-028 |
| ASM-018 | Who changes staff roles | Confirmed: only owners change staff roles between agent and admin | DEC-034 | BR-032, US-014, P-17 |
| Q-027 (escalation form) | Category on escalation | Confirmed: the customer selects the required category on the escalation form (closes gap G-21) | DEC-034 | US-024 AC4, BR-075 |
| Q-052 (requeue notification) | Notification when a ticket returns to the unassigned queue | Silent requeue rejected: in-app notification (new NOT-08) to admins and agents when a ticket returns to the queue, on reopen with the previous agent unavailable (T-07) and on agent deactivation (T-08) (closes gap G-22) | DEC-034 | NOT-08, BR-093, US-070 |
| Q-034 (registration and join rate limits) | Registration and workspace-join limit values | Final values deferred to the Architect; 10 attempts per IP per hour and 5 per email or account per hour kept as proposed starting values only; repeated failures must not lock another person out of registration or join | DEC-034 | BR-152, BR-158, NFR-104, NFR-108 |
| Q-007, Q-033, Q-034, Q-040 | Token design; grounding verification and RAG numbers; load, rate-limit and verification-code values; accessibility baseline | Open (Phase 3, 5, 4) | n/a | NFR placeholders |

### Part B — Recorded answers
Alternatives and BA reasoning are in v0.3 of this document. Only the recorded answer and its consequences are kept here.

#### Q-008, Q-017, Q-024, Q-025, Q-026, Q-028, Q-035, Q-036, Q-037, Q-039, Q-041 — PM recommendations accepted (DEC-030)
- Q-008 (a). Q-017 (a). Q-024 (a). Q-025 (a) plus BA additions (i) to (iv). Q-026 (a): six statuses, manual close, four priorities; BA table approved with corrections (DEC-033). Q-028 (a) plus BA additions (1) to (5). Q-035 (a). Q-036 (a) plus BA additions. Q-037 (a) plus BA additions. Q-039 (a) plus BA additions. Q-041 (a).
- Working wording of the external-AI notice (US-027 AC1, Q-035): "Your messages in this chat are processed by an external AI service (Google Gemini) to generate answers. Please do not share sensitive personal information." Final text and placement: Phase 4.

#### Q-027 — Categories (DEC-030)
- Answer: (a) one admin-managed list for tickets and articles; a category-management screen and a story are added to the scope (US-069); seeds Billing, Technical, Account, Other; category required; default priority `medium`.
- BA interpretations, confirmed by the user (DEC-034): "required" is applied to tickets; for articles the category stays optional (ASM-017, matches KB-02 "can be categorized"). The customer chooses the category on the escalation form (no default invented).
- Removal and duplicate names: answered in Q-060 (DEC-034), below.

#### Q-060 — Category removal and names (DEC-034)
- Answer: (a) a category in use cannot be deleted; category names are unique per organization (case-insensitive); at least one category always remains. Rename is always allowed. Written into US-069 AC4 and AC5, BR-056, BR-051, BR-082 and P-69.

#### ASM-017 and ASM-018 — confirmed (DEC-034)
- ASM-017: category is required for tickets only; knowledge articles may have none. ASM-018: only owners change staff roles between agent and admin.

#### Escalation category and silent requeue (DEC-034)
- The customer selects the required category on the escalation form (US-024 AC4; gap G-21 closed).
- Silent requeue is rejected. A new in-app notification NOT-08 goes to the organization's owners, admins and agents whenever a ticket returns to the unassigned queue: on reopen when the previous agent is unavailable (T-07 to `open`) and on agent deactivation (T-08). Written into BR-093, US-070, US-015 AC2, US-045 AC1a and AC7, US-057 AC5 (gap G-22 closed).

#### Q-034 — Registration and join rate limits (DEC-034)
- Final values are deferred to the Architect. The DEC-029 numbers (10 attempts per IP per hour, 5 per email or account per hour), the doubling window and the monitoring flags are kept only as "Proposed starting values for Architect review (DEC-034) — not final" (Part C).
- Added requirement: repeated failures must not be exploitable to lock another person out of registration or workspace join; for example a per-email limit must not deny the legitimate holder of that email (BR-158, NFR-108, US-001 AC8, US-018 AC12, US-067 AC13). The requirement describes the outcome, not the mechanism.

#### Q-030 — Feedback (DEC-030)
- Answer: base only, 1 to 5 stars, optional comment, one per ticket after resolution; no rating on closed tickets; no individual-comment screen; the BA proposals 30.1, 30.2 and 30.3 are not adopted.

#### Q-047 — Security settings (DEC-030)
- NFR-090 to NFR-102 approved as presented (Part C). The Architect verifies feasibility and the OWASP and NIST citations in Phase 3 (ASM-014). NFR-101 follows DEC-031: no confirmation email after a password change or reset.

#### Q-050 and Q-051 — answered, confirmed (DEC-027 confirmed by the user, DEC-030, DEC-032)
- Q-050: registration with an email that already has an account creates nothing (no account, membership, pending record, invitation or email). The holder logs in and explicitly clicks "Join this workspace", which creates a customer membership in that organization only. Customers never receive invitations (DEC-032).
- Q-051: an invitation never changes an existing account's credentials; it stays inert until the intended user logs in and accepts; re-issue (regeneration) only while pending.
- Consequence accepted by DEC-029: the registration response discloses that the email is registered (RSK-027), mitigated by server-side rate limiting by IP and by account/email, generic responses, monitoring, no exposure of account details. Rate limiting is a mitigation, not a complete solution.
- One account may belong to several companies (Q-046, Q-049): decided by DEC-073 (global login, a membership per company).

#### Q-052 to Q-057 — BA recommendations accepted (DEC-030); Q-052 and Q-054 corrected by DEC-033
- Q-052 (a) except the reopen target and the explicit-release part (DEC-033). Q-053 (b). Q-054 (a), with agents unable to release tickets. Q-055 (a). Q-056: 3 to 40 characters, lowercase letters, digits, hyphens, unique, reserved words blocked, immutable. Q-057 (a).

#### Q-058 — Invitation flow (DEC-030, DEC-031)
- Answer: user-recommended safeguard. The invitation is bound to the intended agent's email. The agent proves ownership by a verification code sent to that email before setting a password. The admin never activates the account or sets the password. The admin may still see the invite link, but the link alone cannot activate the account (Q-013 refined).
- Consequence (DEC-031): email in the MVP is exactly two kinds: the password-reset email and the agent-invitation verification code, both through the local email catcher candidate. No customer verification email; email notifications stay P1.
- Not decided and not invented: code expiry, maximum attempts, code request limits. They are values pending with Q-034 (NFR-107).

### Part B2 — Open questions (Phase 3 and later only)
No Phase 2 question is open. Phase 3 and later items:

| Q | Topic | Phase | Notes |
|---|---|---|---|
| Q-007 | Token design (access and refresh credentials) | 3 | NFR-003, BR-029 |
| Q-033 | Grounding verification, RAG parameters, injection test set | 3 and 5 | US-021, US-022, US-026, US-031 |
| Q-034 | Load, page sizes and rate-limit values, including the final registration and join rate-limit values (DEC-034) and the NFR-107 verification-code values | 3 and 5 | The Architect sets them; BR-158 and NFR-108 hold whatever the values are |
| Q-040 | Accessibility baseline | 4 | NFR-041 |

### Gate resolutions (formerly "Gate confirmations")
All items that needed the user are resolved by DEC-034 and DEC-035.

| # | Item | Resolution | Where |
|---|---|---|---|
| 1 | DEC-029 rate-limit values (BA proposal) | Final values deferred to the Architect (Q-034); numbers kept as proposed starting values, not final; anti-lockout requirement added | Part C; BR-152, BR-158; NFR-104, NFR-108; US-001 AC4 and AC8, US-018 AC3, AC10 and AC12, US-067 AC7 and AC13 |
| 2 | Q-060 category removal, duplicate names | Answered (a) | US-069 AC4-5, BR-056, P-69 |
| 3 | NFR-107 verification-code values (expiry, attempts) | Set by the Architect with Q-034 | NFR-107, US-007 AC1e |
| 4 | ASM-017 and ASM-018 | Confirmed by the user | BR-032, BR-056, US-014, US-028 |
| 5 | Escalation category (G-21) | Confirmed: the customer selects it | US-024 AC4 |
| 6 | Silent requeue (G-22) | Rejected; NOT-08 added | BR-093, US-070 |

### Part C — Q-047 security settings
**Approved by the user as presented (DEC-030); Architect to confirm feasibility and the citations in Phase 3.** Citations are written from the BA's knowledge of OWASP ASVS 4.0.3 and the OWASP Cheat Sheet Series and are not verified against live documents (ASM-014). Full text and reasoning: `nfr.md` section 2. "BA judgment" means the standard gives a limit or no number and the BA chose the value.

| NFR | Setting | Approved value | Reference | Status |
|---|---|---|---|---|
| NFR-090 | Password rules | Min 12 characters; accept 64+, reject over 128; no composition rules; no rotation; paste allowed; reject common/breached passwords from a local list | ASVS V2.1.1, 2.1.2, 2.1.7, 2.1.9, 2.1.10, 2.1.11 | Approved (DEC-030) |
| NFR-091 | Login lockout | 10 consecutive failures per account, then soft lock 15 minutes; no permanent lock; per-IP limit value pending Q-034 | ASVS V2.2.1; NIST 800-63B 5.2.2 (limit 100); 10 and 15 are BA judgment | Approved (DEC-030) |
| NFR-092 | Access token lifetime | 15 minutes | PRD §9.5 example value | Approved (DEC-030) |
| NFR-093 | Session lifetime | 30 minutes idle, 12 hours absolute | ASVS V3.3.2 (L2) | Approved (DEC-030) |
| NFR-094 | Agent invite link | Single use; expires after 72 hours; 128-bit random; hash stored; revocable; new link invalidates old (only while the membership is pending); link alone never activates (DEC-028) | ASVS V2.3.1; 72 hours and 128 bits are BA judgment | Approved (DEC-030) |
| NFR-095 | Password-reset link | Single use; expires after 10 minutes; 128-bit random; hash stored; new request invalidates old | ASVS V2.7.2, V2.7.3; Forgot Password Cheat Sheet | Approved (DEC-030) |
| NFR-096 | Reset-request limit | 3 per account per hour, identical response when exceeded; per-IP limit pending Q-034 | Forgot Password Cheat Sheet; 3 per hour is BA judgment | Approved (DEC-030) |
| NFR-097 | No account-existence disclosure | Identical reset response (text, status, time range) for known and unknown emails | Forgot Password Cheat Sheet | Approved (DEC-030) |
| NFR-098 | Session invalidation on reset | All sessions and refresh credentials of the account end | ASVS V3.3.3 (minimum) | Approved (DEC-030) |
| NFR-099 | Login error message | One generic message for wrong email, wrong password, locked | Authentication Cheat Sheet | Approved (DEC-030) |
| NFR-100 | Registration rate limits | Final values set by the Architect (Q-034, DEC-034); starting values in the table below, not final | ASVS V2.2.1 | Deferred to the Architect (DEC-034) |
| NFR-101 | Password change; confirmation email | Change requires the current password (Q-055 (a)); no confirmation email, because email is limited to the reset and the invitation code (DEC-031) | ASVS V2.1.5, 2.1.6 | Approved (DEC-030, DEC-031) |
| NFR-102 | Argon2id parameters | At least 19 MiB memory, 2 iterations, 1 parallelism | OWASP Password Storage Cheat Sheet | Approved (DEC-030) |

#### Proposed starting values for Architect review (DEC-034) — not final
**These rows are NOT final.** The user decided the approach in DEC-029 (rate limit registration and join server-side, by IP and by account/email, progressively stricter, accepted for the controlled demo). In DEC-034 the user deferred the final values to the Architect (Q-034) and kept 10 attempts per IP per hour and 5 per email per hour as proposed starting values. The doubling-window and monitoring-flag numbers have the same status. Whatever values the Architect sets, BR-158 and NFR-108 apply: repeated failures must not be exploitable to lock another person out of registration or workspace join (for example, a per-email limit must not deny the legitimate holder of that email). The requirement describes the outcome, not the mechanism.

| NFR | Setting | Proposed starting value (BA proposal, not final) | Reference | Status |
|---|---|---|---|---|
| NFR-104 (a) | Registration and join: per-IP limit | At most 10 registration or join attempts per IP address per hour; after 3 consecutive failed or rejected attempts from the same IP the window for that IP doubles each time, up to 24 hours; resets after 24 hours without failures | ASVS V2.2.1 gives no number; value is BA judgment. For a controlled demo only (RSK-027) | Starting value for Architect review; not final (DEC-034) |
| NFR-104 (b) | Registration and join: per-account/email limit | At most 5 registration or join attempts per email (or per authenticated account for join) per hour, regardless of IP; after 3 consecutive failures the window doubles each time, up to 24 hours | BA judgment; separate from the per-IP limit so that many IPs against one email, and one IP against many emails, are both limited. Must not deny the legitimate holder (BR-158, NFR-108) | Starting value for Architect review; not final (DEC-034) |
| NFR-104 (c) | Response when a limit is exceeded | Same generic throttled response for both limits; no indication whether the IP or the email triggered it, and no account detail (behavior already required by NFR-103) | NFR-103; Authentication Cheat Sheet | Starting value for Architect review; not final (DEC-034) |
| NFR-105 | Monitoring threshold | Record every throttled or failed attempt; flag for operator review an IP with more than 20 throttled attempts in an hour, or an email with more than 10 | BA judgment; tooling by Architect/DevOps, no paid service (PRD §9.4) | Starting value for Architect review; not final (DEC-034) |

Note: the verification-code values of NFR-107 (code expiry, attempt limit) have no BA proposal; the Architect sets them with the Q-034 values.

Note: under the global account model (DEC-073), lockout (NFR-091) and session invalidation (NFR-098) apply to the account across every company it belongs to.

### Part D — Questions not asked now
Q-007 (token design) is for the Architect in Phase 3; Q-033 and Q-034 (including the final registration and join rate-limit values and the NFR-107 code values) are Phase 3 and Phase 5; Q-040 (accessibility baseline) is Phase 4.

## Review response (phase-2-pm-review.md@0.1, REQUEST CHANGES)
| F-ID | Severity | Change made (v0.2) | Where |
|---|---|---|---|
| F-01 | blocker | Registration with an existing email rewritten as an invariant: creates nothing, no membership, no pending record, no email; negative AC for an email-only request; "decided intent" wording removed; enforced at API and DB layers. | US-018 AC6-9, US-001 AC5-6, US-017 AC5; BR-022, BR-141, BR-146; P-01, P-03; NFR-081 |
| F-02 | blocker | "Invitee always sets a company-specific password" removed from BR-024, BR-008, Q-051 and the Q-050 Outcome B note. Invariant stated (BR-140). The question whether Outcome B survives DEC-024(1) is new Q-059. | BR-008, BR-024, BR-140; Q-051, Q-059; US-007 AC5, AC7 |
| F-03 | blocker | Re-issue only for pending memberships; rejected for active or inactive; redemption never sets a password for an account that has a credential (including one from an earlier invite). | US-012 AC7-9; BR-144; P-15; NFR-094 |
| F-04 part 1 | major | Pending membership is inert, gives no access, exposes no existing-account data to the admin. | BR-143; US-006 AC6, US-007 AC8, US-012 AC6; NFR-083 |
| F-04 part 2 | major | Logged as Q-058 and RSK-026 with options and a recommendation, and the non-negotiable requirements of DEC-028 written in (BR-148 to BR-150, NFR-086, US-007 AC1a-1b). Now answered by DEC-030 (code sent to the invited email). | Q-058; BR-148 to BR-150, BR-157; US-007, US-012 |
| F-05 | major | New BRs (BR-140 to BR-150), NFRs (NFR-080 to NFR-086; NFR-005 and NFR-015 extended), negative ACs in US-007, 012, 017, 018, 019, 065, tested by API and data-layer attempts; added to the permission-matrix general rules and traceability gap report (G-17). | business-rules 3a; nfr 1.6; permission-matrix; traceability |
| F-06 | major | New story US-067 "Join this workspace"; US-019 AC2 and US-017 AC4 point to it; Q-050 recorded as answered. New US-068 for the existing-account invitation. | US-067, US-068; Q-050 |
| F-07 | minor | Single "accept all" removed in favour of scoped shortcuts (now moot: all answered). | v0.2 |
| F-08 | major | BR-090 says NOT-01 fires on assignment by another actor; self-assignment gives no notification. | BR-090 |
| F-09 | minor | NFR-098 and US-008 AC4 flagged as BA proposals (now approved with the Q-047 table, DEC-030). | NFR-098; US-008 |
| F-10 | minor | Q-030 split (now answered: base only). | Q-030 |
| F-11 | minor | Q-027 scope implication stated (now answered: category-management screen and story added). | Q-027 |
| F-12 | minor | [HOLD-049] and "if more than one membership exists" added to US-014 AC6, US-015 AC6, US-016 AC6, US-009 AC5. | US-009, 014, 015, 016 |
| F-13 | minor | BR-022 and US-018 AC9 state the DEC-025 disclosure trade-off. | BR-022; Q-050 |
| F-14 | minor | P-47 says an unassigned ticket must be taken first. | permission-matrix P-47 |
| F-15 | minor | US-030 AC4 split: non-PDF/TXT always rejected; signature mismatch rejected "where possible". | US-030 |
| F-16 | minor | Gap G-16 added (landing page). | traceability |
| F-17 | nit | Agent read of the organization profile removed (P-11). | permission-matrix P-11 |
| F-18 | nit | P-63 reads "operator access not defined, Q-018". | permission-matrix P-63 |
| F-19 | nit | Q-047 row added to the summary table; Q-024 row notes the Q-049 dependency. | Part A |

### Response to the re-review (phase-2-pm-review.md@0.2, APPROVE WITH CHANGES) and DEC-029 (v0.3)
| ID | Severity | Change made (v0.3) | Where |
|---|---|---|---|
| N-01 | minor | "Activate" disambiguated. Activation = the invitee's first activation of a pending membership (never by an admin). Reactivation = admin action on an inactive, previously activated member. New US-015 AC4a. | BR-031, BR-120; US-015; US-064 AC1; P-18, P-19, P-67; glossary |
| N-02 | minor | US-007 AC1a scoped to the new-email case; AC5 and US-068 AC1 state that the log-in prompt discloses that the email has an account (the accepted DEC-029 trade-off). | US-007, US-068 |
| N-03 | minor | "Gate confirmations" section introduced. In v1.0-rc it is reduced to the items still needing the user (see above). | Gate confirmations |
| N-04 | nit | Q-059 entry added in Part B. | Part B2 |
| DEC-029 | user decision | Enumeration risk accepted for the MVP. New BR-151 to BR-155 and NFR-103 to NFR-106. No numeric limits decided; the BA proposals are in the separate pending table of Part C. | business-rules 3a; nfr 1.6; user-stories; Part C; RSK-027 |

All 19 findings of the first review and N-01 to N-04 are addressed.

## Assumptions (ASM-IDs)
ASM-007, ASM-008, ASM-009, ASM-014, ASM-017 (confirmed, DEC-034), ASM-018 (confirmed, DEC-034).

## Risks (RSK-IDs)
RSK-021, RSK-023, RSK-024, RSK-025, RSK-026, RSK-027.

## Open questions (Q-IDs)
Open (Phase 3 and later only): Q-007, Q-033, Q-034 (including the final registration and join rate-limit values and the NFR-107 code values), Q-040. Answered (DEC-030 to DEC-034, DEC-073): Q-008, Q-013, Q-017, Q-024 to Q-028, Q-030, Q-035 to Q-037, Q-039, Q-041, Q-046, Q-047, Q-049 to Q-060, Q-066.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 1.1 | 2026-12-26 | Post-approval change (CHG-008), status stays Approved: DEC-036 owner authority applying user decision DEC-073. Q-046 resolved; Q-049, Q-059 and Q-066 recorded as decided; open-question markers and the Q-049 dependency notes removed from Parts A, B, B2 and D. Review-response and changelog history left as written. | Business Analyst |
| 1.0 | 2026-12-26 | Approved by the user (DEC-035), applying DEC-034. Q-060 answered; ASM-017 and ASM-018 confirmed; escalation category confirmed (G-21 closed); silent requeue rejected (NOT-08, G-22 closed); registration and join rate-limit values deferred to the Architect (Q-034), the DEC-029 numbers now "Proposed starting values for Architect review (DEC-034) — not final"; new anti-lockout requirement (BR-158, NFR-108). Gate confirmations replaced by Gate resolutions; only Phase 3+ items listed as open (Q-007, Q-033, Q-034, Q-040, Q-049, Q-059). | Business Analyst |
| 1.0-rc | 2026-12-25 | Final pass before the Phase 2 gate. DEC-030 to DEC-033 applied: Part A now shows the answers; question texts replaced by recorded answers (Part B); new open Q-060; Gate confirmations reduced to the items still needing the user; Q-047 table marked approved (NFR-090 to NFR-102 as presented, NFR-101 follows DEC-031); the numeric DEC-029 rows moved to a separate "Pending user approval — DEC-029 rate-limit values (BA proposal)" table. | Business Analyst |
| 0.3 | 2026-12-25 | Re-review N-01 to N-04 and DEC-029: Gate confirmations section (N-03); Q-059 entry in Part B (N-04); Q-050 consequence updated to accepted risk; BA proposal rows for NFR-104 and NFR-105 in the Q-047 table; Review response extended. | Business Analyst |
| 0.2 | 2026-12-25 | Response to PM review (F-01 to F-19, see Review response): Q-050 and Q-051 recorded as answered; "accept all" replaced by scoped shortcuts (F-07); Q-030 split (F-10); Q-027 scope implication (F-11); Q-047 row (F-19); new Q-058 (DEC-028, F-04) and Q-059 (F-02). | Business Analyst |
| 0.1 | 2026-12-25 | Initial draft | Business Analyst |
