---
title: User Stories (MVP, P0)
owner: Business Analyst
status: Approved
version: 1.8
last_updated: 2026-12-26
reviewed_by: Product Manager; Project Coordinator
approved_by: User, 2026-12-26 (DEC-035); v1.8 change under DEC-036 (owner authority), DEC-126, DEC-140, CHG-014; v1.7 change: user decision DEC-110 (Q-086, Q-087) and DEC-111 under DEC-036 (owner authority), CHG-012; v1.1 change approved under DEC-057/DEC-058 and DEC-036 (owner authority), CHG-004; v1.2 change under DEC-036 (owner authority), DEC-071, CHG-005; v1.3 change under DEC-036 (owner authority) applying user decision DEC-073, CHG-008; v1.4 change under DEC-036 (owner authority), DEC-092, CHG-009
source_refs: [DEC-073, DEC-057, DEC-059, DEC-060, DEC-061, PRD v1.1 §3, §5, §6, §7, §8, §14, §15, §17, mvp-scope.md@1.0, success-metrics.md@1.0, DEC-016, DEC-018, DEC-019, DEC-022, DEC-023, DEC-024, DEC-025, DEC-026, DEC-027, DEC-028, DEC-029, DEC-030, DEC-031, DEC-032, DEC-033, DEC-034, DEC-035, business-rules.md, nfr.md, permission-matrix.md]
---

# User Stories (MVP, P0)

## Purpose
User stories with testable Given/When/Then acceptance criteria for every P0 item in the approved MVP scope, grouped by epic. P1 and P2 items have no stories (see `traceability.md`).

## Conventions
- All stories are P0. Acceptance criteria are numbered per story (AC1, AC2, ...) and cited as `US-nnn AC n`.
- BR-### are in `business-rules.md`; NFR-### in `nfr.md`; permissions in `permission-matrix.md`.
- Ticket statuses are exactly six: `open`, `assigned`, `in_progress`, `waiting_for_customer`, `resolved`, `closed` (DEC-033). "Reopen" is an action recorded in ticket history, never a status.
- **Open questions** line: names only questions that are still open, all of them Phase 3 or later items (Q-007, Q-033, Q-034, Q-040). Q-034 includes the final registration and join rate-limit values and the NFR-107 code values, which the Architect sets (DEC-034); the DEC-029 numbers (10 attempts per IP per hour, 5 per email or account per hour) are only proposed starting values for Architect review, not final. A criterion that depends on one states the invariant that holds whatever the answer is. Test cases for it cannot be finalised until the question is answered.
- **Account model (DEC-073):** one global login per person with a separate membership per company; no per-company passwords (Q-046, Q-049, Q-059, Q-066 decided).
- **[DEC-024]**: a non-negotiable security criterion (DEC-024, DEC-025, DEC-027, DEC-028, DEC-030, DEC-032). It holds under the account model of DEC-073 and is enforced at the backend/API and the database authorization layer, never frontend-only (BR-145, NFR-080 to NFR-086). Negative criteria are tested by a direct API call and by a direct data-layer attempt that bypasses the UI (NFR-084). Q-050 and Q-051 are answered and confirmed by the user (DEC-027 confirmed, DEC-030).
- **[BA-P]**: BA proposal paired with an open question. No criterion carries it any more: Q-060 was answered by DEC-034, so US-069 AC4 and AC5 are decided.
- **[DEC-034]**: criterion added or changed by the Phase 2 gate answers (anti-lockout of registration and join, category removal rules, escalation category, notification when a ticket returns to the unassigned queue).
- **[DEC-057], [DEC-060], [DEC-061]**: criteria added in v1.1 (verified-email flag; invitation versus an existing membership and the member-list name; field-length limits). [DEC-057] criteria are DEC-024-class security criteria: enforced at the API and database layers and tested by direct API call and direct data-layer attempt (NFR-084).
- "Staff" = owner, admin and agent. "Org" = organization (tenant). Owner = admin plus managing admins and ownership (BR-006).
- Persona "all users" means owner/admin, agent and customer.
- Email scope in the MVP is exactly two emails: the password-reset email and the agent-invitation verification code (DEC-031). No other email is sent.

## Content

---
## Epic E1 — Onboarding and Authentication

### US-001: Owner registers an account
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** AUTH-01, AUTH-02, Q-002, Q-042, PRD §6.1 steps 1-2
- **Story:** As a prospective business owner, I want to register an account myself so that I can create a workspace without help.

**Acceptance criteria**
1. Given a visitor on the owner signup screen, when they submit a name, an email and a password that meets NFR-090, then an account is created and the user can continue to create an organization, with no email verification step and no email sent.
2. Given a password that breaks a rule in NFR-090 (too short, over the maximum, or on the common-password list), when it is submitted, then no account is created and the message names the rule that failed.
3. Given an account was created, when the stored credential is inspected, then it is a salted Argon2id (or approved adaptive) hash and no plaintext password is stored or written to logs (AUTH-02, NFR-002).
4. Given the signup rate limit (NFR-100, NFR-104) is exceeded, by IP address or by email, when another signup is submitted, then it is rejected server-side with a throttled response and no account is created; and given repeated failed attempts, the limits become stricter (DEC-029). Final values are set by the Architect (Q-034); the DEC-029 values are only proposed starting values for Architect review, not final (DEC-034, requirements-questions.md Part C).
5. [DEC-024] Given the email already belongs to an existing SupportAI account, when the owner signup is submitted, then nothing is created (no account, no membership, no pending record), the existing account's password, data and memberships are not changed, no email is sent, and the visitor is told to log in with the existing account (BR-141, BR-146).
6. [DEC-024] Given an owner signup for an existing email submitted by a direct API call, or an attempt at the data layer to attach a credential or membership to that account, when it is processed, then it is rejected and the existing account is unchanged (NFR-080, NFR-081, NFR-084).
7. [DEC-029] Given the signup response for an existing email, when it is inspected, then it contains only the DEC-025 instruction to log in and no other account detail, and apart from that message it does not differ from other responses by account existence (BR-153, BR-154, NFR-103). The disclosure that the email is registered is an accepted limitation for the controlled demo (BR-151).
8. [DEC-034] Given another person who makes repeated failed, rejected or rate-limited signup attempts that use or target a given email address, when the legitimate holder of that email address (which has no account) then submits a valid signup, then the holder is not denied because of the other person's failures; a limit keyed to the email address must not deny the legitimate holder (BR-158, NFR-108). This holds by direct API call as well as through the UI.
9. [DEC-057] Given an agent invitation is pending for an email that has no account, when someone signs up as owner with that email, then the account is created as in AC1 (no verification step and no email, Q-042), its email is recorded as unverified, and the signup creates, activates or changes no membership of the inviting organization (BR-159, BR-143).
10. [DEC-057] Given an account created by owner signup, when any signup, login or profile request, or a direct data-layer write, tries to mark its email verified, then it is rejected: the flag is set only by a successful invitation verification code or a successful password reset (BR-159, NFR-109).
11. [DEC-061] Given a name that is empty after trimming or longer than 100 characters, when it is submitted, then no account is created and the message names the limit (BR-162).

**Business rules:** BR-020, BR-022, BR-027, BR-141, BR-146, BR-151 to BR-154, BR-158, BR-159, BR-162
**Permissions / tenant scope:** unauthenticated visitor; creates a global account only, no tenant access until an organization is created (US-002).
**Dependencies:** none
**Open questions:** AC4 final rate-limit values are set by the Architect (Q-034); AC8 is a requirement whose mechanism is for the Architect (DEC-034).

### US-002: Owner creates the organization and workspace
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-01, ORG-02, Q-027, Q-056, PRD §6.1 steps 3-4, §6.1 AC
- **Story:** As a registered owner, I want to create my organization with a workspace name so that customers get a portal at `/w/{workspace-name}`.

**Acceptance criteria**
1. Given a logged-in user with no organization, when they submit an organization name and a workspace name, then the organization and the owner membership are created in one transaction and the portal address `/w/{workspace-name}` is shown.
2. Given the workspace name is already used by another organization, when it is submitted, then creation is rejected and no organization or membership is created.
3. Given an error occurs after the organization row would be created, when the transaction fails, then no organization exists without an owner membership.
4. Given a workspace name that is shorter than 3 or longer than 40 characters, contains anything other than lowercase letters, digits and hyphens, or is a reserved word, when it is submitted, then it is rejected with a message naming the rule (Q-056). The reserved-word list (for example names that clash with application routes) is set by the Architect.
5. Given the organization was created, when anyone opens `/w/{workspace-name}`, then the portal for that organization is shown (see US-017).
6. Given the organization was created, when its category list is opened, then it contains the four seed categories Billing, Technical, Account and Other (Q-027, US-069).
7. [DEC-061] Given an organization name that is empty after trimming or longer than 100 characters, when it is submitted, then no organization or membership is created and the message names the limit (BR-162).
8. [DEC-073] Given a logged-in user whose account already has one or more memberships (staff or customer) in other organizations, when they submit an organization name and a workspace name that meet AC2 and AC4, then the organization and an owner membership are created as in AC1, the account's credential and its other memberships and roles are unchanged, and no password is asked for or set for the new company (BR-008, BR-010).

**Business rules:** BR-008, BR-010, BR-011, BR-056, BR-162
**Permissions / tenant scope:** any authenticated user (with or without existing memberships); the new membership has role owner in the new organization only.
**Dependencies:** US-001
**Open questions:** none

### US-003: Owner sees which setup steps are incomplete
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** PRD §6.1 steps 5-8 and AC ("indicates incomplete setup steps"), §8.4 admin overview, Q-039
- **Story:** As an owner, I want to see what is left to set up so that my workspace becomes ready for customers.

**Acceptance criteria**
1. Given a new organization with no support information, no active agent and no published article, when the owner opens the admin overview, then each of these three steps is shown as incomplete.
2. Given the owner completes one step (saves support information, has at least one active agent, or publishes an article), when the overview is reloaded, then that step is shown as complete and the others unchanged.
2a. [DEC-111, Q-088] Given an organization whose only active staff members are owners or admins (no active member with the role agent), when the overview is opened, then step 2 "at least one active agent" is shown as incomplete; it becomes complete only when at least one membership with the role agent is active (a pending or inactive agent does not count; BR-013).
3. Given all three steps are complete, when the overview is opened, then the workspace is shown as ready ("ready" = the three-step checklist is complete, Q-039).
4. Given the workspace is not ready, when a customer opens the portal, then the checklist does not block the customer; it is informational only.
5. Given an agent or customer, when they request the setup status, then the request is rejected.

**Business rules:** BR-013
**Permissions / tenant scope:** owner/admin of the organization only.
**Dependencies:** US-002, US-011, US-012, US-029
**Open questions:** none

### US-004: User logs in
- **Persona:** all users (owner/admin and agent here; customers see US-019)
- **Priority:** P0
- **Source:** AUTH-01, AUTH-03, AUTH-04, AUTH-06
- **Story:** As a staff user, I want to log in securely so that I reach the workspace for my role.

**Acceptance criteria**
1. Given an active staff membership and correct credentials, when the user logs in, then access credentials are issued and the user lands in the owner/admin workspace or the agent workspace according to the role.
2. Given an unknown email or a wrong password, when the user logs in, then no credentials are issued and the error message is the same for both cases (NFR-099).
3. Given the failed-login threshold (NFR-091) is reached for an account, when a further login is attempted, including with the correct password, then it is refused during the lock period with the same generic message.
4. [DEC-092] Given the user's membership in an organization is inactive, when they try to enter that organization, then access to it is denied. Given the user's only staff memberships are inactive, when they log in with correct credentials, then no workspace is entered and they see the same neutral "no workspace available" state as an account with no staff membership at all; it does not say or imply deactivation, names no organization, lists no memberships, and does not differ in content, status or timing by cause (BR-164, BR-028, BR-153, BR-154, NFR-099). The state offers "Create a company workspace" only as one neutral option next to opening an invitation link and log out, not as a first-step prompt. Given wrong credentials, the generic failure of AC2 applies as before.
5. Given an expired access credential, when a protected request is made, then it is rejected as unauthenticated until credentials are renewed per the token design.
6. Given any login request or response, when inspected, then the password never appears in a response body or log.
7. [DEC-073] Given a staff user with active staff memberships in more than one organization, when they log in with the one global credential, then a workspace chooser is shown listing those organizations, and the user lands in the workspace and role of the organization they choose (BR-007, BR-008). Given a staff user with exactly one active staff membership, then the user lands directly in that workspace as in AC1.
8. [DEC-073] Given the workspace chooser, when a request names an organization in which the user has no active membership, then it is rejected with the same response as a non-existent organization; the active organization is always resolved from the verified membership (BR-001, BR-002).

**Business rules:** BR-004, BR-007, BR-008, BR-027, BR-028, BR-029, BR-164
**Permissions / tenant scope:** unauthenticated; the active organization is resolved from the verified membership.
**Dependencies:** US-001 or US-007
**Open questions:** AC5 token mechanism (Q-007, Phase 3); per-IP limit value (Q-034).

### US-005: User logs out
- **Persona:** all users
- **Priority:** P0
- **Source:** AUTH-07
- **Story:** As a user, I want to log out so that nobody else can use my session.

**Acceptance criteria**
1. Given a logged-in user, when they log out, then the refresh credential is invalidated or rotated per the token design and cannot be used again.
2. Given a user has logged out, when a protected route or API is requested without valid credentials, then the user is sent to login and receives no data.

**Business rules:** BR-029
**Permissions / tenant scope:** any authenticated user, own session only.
**Dependencies:** US-004, US-019
**Open questions:** Q-007 (mechanism, Phase 3).

### US-006: Protected routes and role-based access
- **Persona:** all users
- **Priority:** P0
- **Source:** AUTH-04, AUTH-06, PRD §5.3, §17.3
- **Story:** As an owner, I want every protected page and API to require authentication and the right role so that staff and customers see only what they should.

**Acceptance criteria**
1. Given a request without valid credentials, when any protected API is called, then it is rejected as unauthenticated and returns no data.
2. Given a customer's credentials, when a staff-only API is called (for example, listing members or updating organization settings), then it is rejected as forbidden.
3. Given an agent's credentials, when the agent updates organization settings, then it is rejected as forbidden.
4. Given a user's role, when they use the application, then the navigation offers only the screens for that role, and calling a hidden screen's API directly is still rejected (BR-003).
5. Given an inactive membership, when any API of that organization is called, then it is rejected (BR-004).
6. [DEC-024] Given a pending membership (an invitation not yet accepted), when any API of that organization is called with that person's or any other credentials, then no tenant resource is returned (BR-143).

**Business rules:** BR-003, BR-004, BR-005, BR-143
**Permissions / tenant scope:** all roles; see `permission-matrix.md`.
**Dependencies:** US-004
**Open questions:** none

### US-007: Agent verifies the invited email and sets a password
- **Persona:** agent
- **Priority:** P0
- **Source:** AUTH-11, Q-003, Q-013, Q-058, DEC-028, DEC-030, DEC-031, PRD §6.7
- **Story:** As an invited agent, I want to open my one-time link, prove that the invited email is mine with a code sent to it, and set my own password so that only I can activate my account.

**Acceptance criteria**
1. [DEC-028] Given a valid, unused, unexpired invitation for an email that has no account, when the invited agent opens the link, receives a one-time verification code at the invited email address, enters the correct code and submits a password that meets NFR-090, then the account is created, the agent membership becomes active, the agent can log in, and the system never displays, logs or returns the password to anyone, including the creating admin. The code is sent before any password can be set (BR-157). At which point the code is sent is a design detail for Phase 3 and 4.
1a. [DEC-028] Given an invitation for an email that has no account, and a person who holds only the invitation link (including the creating admin or any other admin), when they open it and submit a password without the correct verification code, then no account is created, no membership is activated, no password is set, and the response is the same as for an invalid link (BR-148, BR-149). This AC covers the new-email case only. For an email that already has an account, AC5 and US-068 AC1 apply: the link holder is sent to a log-in prompt, which reveals that the email has an account. That disclosure is the accepted enumeration trade-off of DEC-029 (BR-151, RSK-027) and is limited by BR-152 to BR-154; no password is set and nothing is activated in either case.
1b. [DEC-028] Given an admin or owner of the inviting organization, when they try, through any screen, API call or data-layer attempt, to activate the agent membership or to choose or set the agent's password, then it is rejected (BR-148, NFR-086).
1c. [DEC-030] Given a wrong, expired or already-used verification code, when it is submitted, then no password is set, no account is created and no membership is activated, and the response does not reveal which condition failed (BR-157, NFR-107).
1d. [DEC-030, DEC-031] Given a verification code, when it is created, delivered or stored, then it is delivered only to the email address the invitation is bound to, the redeemer cannot supply a different address, it is not displayed to the creating admin or anyone else, is not returned in any API response, and is stored only in a non-reversible form (BR-157, NFR-107). In the local demo the email goes to the local email catcher (NFR-061).
1e. [DEC-030] Given repeated requests for or attempts at verification codes for one invitation, one IP address or one email, when a limit is exceeded, then the server throttles them and the attempts are recorded for monitoring (NFR-107, NFR-105; values set by the Architect, Q-034).
1f. [DEC-057] Given a successful new-email redemption (correct code, valid password), when the new account is inspected, then its email is recorded as verified (BR-159).
1g. [DEC-060] Given a successful new-email redemption, when the account is created, then its initial name is the name the admin typed (1 to 100 characters, BR-161, BR-162) and the agent can change it afterwards (US-010).
2. Given the link has already been used, when it is opened again, then it is rejected and no password or membership is changed.
3. Given the link is past its expiry (NFR-094), when it is opened, then it is rejected with a message to ask the admin for a new link, and nothing is changed.
4. Given a token that was never issued, when it is submitted, then the response is the same as for an expired or used link.
5. [DEC-024] Given the invited email already has an account when the link is redeemed (including an account created by an earlier invitation), when the link is opened or a password is submitted, then no password is created or set (a submitted password is rejected), the account is not modified, the membership stays pending and grants no access, and the holder is taken to US-068 (log in with the existing credentials, then accept). No verification code is sent at redemption; a code is sent only as described in US-068 AC10 to AC11, after the holder has logged in and only if the account's email is not yet verified (BR-024, BR-159). The log-in prompt reveals to the link holder that the email has an account (accepted under DEC-029); it reveals nothing else about the account (BR-154), and redemption attempts are rate limited (NFR-104) and monitored (NFR-105).
6. Given a successful redemption, when the agent logs in, then the agent has access only to the inviting organization, and the redemption is recorded as a membership event (AUD-02).
7. [DEC-024] Given a redemption request for an email that has an account, submitted by a direct API call that includes a password, or a direct data-layer attempt to write a credential for that account, when it is processed, then it is rejected, and the stored credential is unchanged (BR-140, NFR-080, NFR-084).
8. [DEC-024] Given a pending membership that has not been redeemed or accepted, when the invited person, the creating admin or anyone else calls any API of the organization, then no tenant resource is returned (BR-143, NFR-083).

**Business rules:** BR-023, BR-024, BR-027, BR-140, BR-143, BR-145, BR-148, BR-149, BR-150, BR-151, BR-152, BR-154, BR-157, BR-159, BR-160, BR-161
**Permissions / tenant scope:** holder of a valid token who has verified ownership of the invited email; access limited to the inviting organization.
**Dependencies:** US-012, US-068
**Open questions:** Verification-code values (expiry, attempt limit) and rate-limit values are set by the Architect (Q-034, NFR-107). The flow itself is decided (Q-058 answered, DEC-030).

### US-008: User requests a password reset
- **Persona:** all users (anyone with a registered email)
- **Priority:** P0
- **Source:** AUTH-08, DEC-023, DEC-031, PRD §6.8 steps 1-2, §15.1
- **Story:** As a user who forgot my password, I want to request a reset by email so that I can regain access.

**Acceptance criteria**
1. Given a registered email, when it is submitted on the Forgot password screen, then a reset email with a single-use link is delivered to the local email catcher.
2. Given an email with no account, when it is submitted, then the on-screen response (message and status) is identical to AC1 and no email is sent.
3. Given the reset-request limit (NFR-096) is exceeded for an account, when another request is made, then the response is identical to AC1 and no further email is sent.
4. Given a new request is made, when an earlier link for the same account is still unused, then the earlier link no longer works (NFR-095).
5. Given a request was made, when the link has not yet been used, then the account's password is unchanged.

**Business rules:** BR-025
**Permissions / tenant scope:** unauthenticated; applies to the account, not to an organization.
**Dependencies:** US-001
**Open questions:** per-IP limit value (Q-034).

### US-009: User sets a new password with the reset link
- **Persona:** all users
- **Priority:** P0
- **Source:** AUTH-08, AUTH-12 (rejected), DEC-022, DEC-023, PRD §6.8 steps 3-4
- **Story:** As a user, I want to set a new password through my reset link so that I can log in again without anyone else knowing it.

**Acceptance criteria**
1. Given a valid unused link, when the user submits a password that meets NFR-090, then the password is updated, the link is consumed, and the user's memberships, roles and statuses are unchanged.
2. Given a link that was already used, when it is submitted, then it is rejected and the password is unchanged.
3. Given a link past its expiry (NFR-095), when it is submitted, then it is rejected and the password is unchanged.
4. Given a successful reset, when the old session or refresh credential is used, then it is rejected, and the user must log in with the new password (NFR-098).
5. Given the account has memberships in more than one organization, when the password is reset, then no organization's memberships, roles or statuses change.
6. Given any owner, admin or agent of any organization, when they look for a way to set or reset another user's password, then no screen or API exists for it (AUTH-12 rejected).

7. [DEC-057] Given a successful reset, when the account is inspected, then its email is recorded as verified; given a failed, expired or reused link, then the verified status is unchanged (BR-159).

**Business rules:** BR-025, BR-026, BR-027, BR-159
**Permissions / tenant scope:** unauthenticated holder of a valid token; never granted by any tenant role.
**Dependencies:** US-008
**Open questions:** none

### US-010: User views and updates their profile and changes their password
- **Persona:** all users
- **Priority:** P0
- **Source:** AUTH-05, Q-055, PRD §8.2, §8.3
- **Story:** As a user, I want to view and update my name and change my password so that my details are correct and my account stays secure.

**Acceptance criteria**
1. Given a logged-in user, when they open their profile, then their name and email are shown, and the email is read-only.
2. Given a valid name, when the user saves, then the name is stored and shown.
3. Given a request to change another user's profile, when it is made, then it is rejected.
4. Given a request that tries to change a non-permitted field (for example email, email-verification status, role, organization or status), when it is sent, then the field is not changed (BR-159).
5. Given the user enters the correct current password and a new password that meets NFR-090, when they save, then the password is changed and the new one works at the next login.
6. Given a wrong current password, when a password change is submitted, then it is rejected and the password is unchanged.
7. Given a new password that breaks NFR-090, when it is submitted, then it is rejected naming the rule and the password is unchanged.
8. Given a password change, when any response or log is inspected, then neither the current nor the new password appears (NFR-002).
9. [DEC-061] Given a name that is empty after trimming or longer than 100 characters, when the user saves, then it is rejected, the stored name is unchanged and the message names the limit (BR-162).

**Business rules:** BR-030, BR-027, BR-159, BR-162
**Permissions / tenant scope:** own record only.
**Dependencies:** US-004, US-019
**Open questions:** none

---
## Epic E2 — Organization and Members

### US-011: Owner or admin updates organization profile and support details
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-03, Q-039, Q-056, PRD §6.1 step 5
- **Story:** As an owner or admin, I want to update the organization's name and support information so that the workspace reflects my business.

**Acceptance criteria**
1. Given an owner or admin, when they update the organization name and the optional free-text support information with valid values, then the values are saved and shown on reload. The support details are exactly these fields, with the workspace name read-only (Q-039).
2. Given an agent or customer, when they attempt the update, then it is rejected as forbidden.
3. Given an admin of organization A, when they send an update for organization B, then it is rejected as not found or forbidden with no change to B.
4. Given an attempt to change the workspace name, by anyone, when it is submitted, then it is rejected and the name is unchanged (the workspace name is fixed after creation, Q-056).
5. [DEC-061] Given an organization name that is empty after trimming or longer than 100 characters, or support information longer than 2,000 characters, when it is submitted, then it is rejected, nothing is changed and the message names the limit (BR-162).

**Business rules:** BR-001, BR-002, BR-011, BR-012, BR-162
**Permissions / tenant scope:** owner/admin of that organization only.
**Dependencies:** US-002
**Open questions:** none

### US-012: Owner or admin creates an agent account and invite link
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-04, AUTH-11, Q-003, Q-013, Q-058, DEC-028, DEC-030, DEC-031, PRD §6.7 steps 1-3
- **Story:** As an owner or admin, I want to create an agent account and get a one-time link so that I can hand it to the agent without being able to activate the account or learn the password.

**Acceptance criteria**
1. [DEC-028] Given an owner or admin, when they submit an agent's name and email, then a pending agent membership bound to that email is created in their organization and a one-time invite link is displayed to the admin; the link alone cannot activate the account (BR-149); activation requires the invitee to verify the invited email with a code that goes only to that email (US-007, BR-157), or, when the email already has an account, to accept as in US-068 with that account's email verified (BR-024, BR-159). The pending membership shows the admin only what the admin typed.
2. Given the link was displayed, when the page is reloaded, then the link cannot be shown again (only a hash is stored).
3. Given an agent or customer, when they try to create an agent account, then it is rejected as forbidden.
4. Given a malformed email, when it is submitted, then nothing is created.
5. Given the account is created, when the audit records are inspected, then there is a membership event with the admin as actor (AUD-02).
6. [DEC-024] Given the email already belongs to an existing SupportAI account, when the admin submits it, then the admin sees the same kind of result as for a new email (a pending membership and a link), no credential of the existing account is created or changed, no data of the existing account (name, status, other memberships) is returned to the admin, and the pending membership is inert until the holder, with a verified email, accepts (US-068; BR-024, BR-143, BR-159). The admin is not told whether the existing account's email is verified.
7. [DEC-024] Given a pending membership, when the admin re-issues the link, then a new link is shown and the previous link stops working (BR-144, NFR-094).
8. [DEC-024] Given a membership that is active or inactive (not pending), when the admin tries to re-issue an invite link for it, then it is rejected and no link, password or membership change results (BR-144).
9. [DEC-024] Given any link (first or re-issued), when it is redeemed for an email whose account already has a credential, then no password is set (US-007 AC5, AC7).
10. [DEC-024] Given a request that carries another organization's identifier, when an invite is created, then the pending membership is created only in the organization of the admin's verified membership (BR-001).
11. [DEC-024] Given an attempt, by direct API call or at the data layer, to create an active membership, or to create or change a credential, as part of an invitation, when it is processed, then it is rejected (BR-140, BR-143, NFR-080, NFR-083, NFR-084).
12. [DEC-028] Given an issued link, when the admin revokes it (revocable, BR-150), then the link stops working and the membership remains pending; an admin never learns or sets the invitee's password.
13. [DEC-032] Given the invitation feature, when it is inspected, then it can create only agent memberships; no invitation can be created for a customer (BR-156).
14. [DEC-057] Given an invitation for an email, and then an owner signs up with that email (or the admin or anyone holding the link creates an account with it) without owning the mailbox, when that person logs in and opens the link, then they cannot activate the membership and the admin has no way to do it: acceptance requires the verified email of US-068 and the creating admin can never accept, request or read the code, or mark an email verified (BR-148, BR-159, NFR-086, NFR-109). By direct API call and by data-layer attempt.
15. [DEC-060] Given an email that already has a membership of any role and any status in the admin's organization (for example an existing customer, an active or inactive staff member, or a pending invitation), when the admin submits it as an agent invitation, then creation is rejected, no pending membership or link is created, and the message names only the admin's own organization; for a pending invitation it points to re-issue (BR-160, BR-144). The customer membership is not converted to staff (BR-032).
16. [DEC-060, DEC-061] Given the admin types an agent name, when it is submitted, then it must be 1 to 100 characters (empty or longer is rejected naming the limit), it is kept with the pending membership, and it is shown only to owners and admins while pending (BR-161, BR-162).
17. [DEC-111, Q-090] Given a pending invitation, when an owner or admin looks for an action to remove it, then none exists in the MVP: the only actions on a pending invitation are re-issue (BR-144) and revoke, and a revoked invitation stays as a pending membership that can be re-issued; BR-160 still prevents inviting the same email again from scratch. (Removing an invitation is out of scope for the MVP.)

**Business rules:** BR-023, BR-024, BR-120, BR-140, BR-143, BR-144, BR-145, BR-148, BR-149, BR-150, BR-156, BR-157, BR-159, BR-160, BR-161, BR-162
**Permissions / tenant scope:** owner/admin of the organization; the membership is created only in that organization.
**Dependencies:** US-002
**Open questions:** none (Q-058 answered; link expiry NFR-094 approved).

### US-068: Existing account holder accepts an agent invitation
- **Persona:** agent
- **Priority:** P0
- **Source:** AUTH-11, ORG-04, DEC-024, DEC-027, DEC-028, DEC-057, DEC-060, Q-051, PRD §6.7
- **Story:** As someone who already has a SupportAI account and is invited as an agent, I want to log in with my existing credentials and accept the invitation so that I join the company without my password being touched.

**Acceptance criteria**
1. Given a pending invitation for an email that has an account, when the link is opened by anyone not authenticated as that account, then no access is granted, no password is set, the membership stays pending, and the person is asked to log in with the existing credentials. This log-in prompt discloses that the email has an account; it is the accepted enumeration trade-off of DEC-029 (BR-151) and is the one exception to the "same response as an invalid link" wording of US-007 AC1a. Nothing else about the account is shown (BR-154).
2. [DEC-057] Given the holder has logged in with the existing credentials and the account's email is verified (BR-159), when they explicitly accept the invitation, then the agent membership in the inviting organization becomes active, the link is consumed, and the credential is unchanged. No verification code is sent in this case.
3. Given the holder is authenticated but does not explicitly accept, when any API of the inviting organization is called, then no tenant resource is returned and the membership stays pending (BR-143).
4. Given a person authenticated as a different account than the invited email, when they try to accept, then it is rejected and nothing changes.
5. Given a used, expired or revoked link, when it is opened, then it is rejected as in US-007 AC2 to AC4.
6. Given the acceptance, when the audit records are inspected, then a membership event exists with the holder as actor (AUD-02).
7. [DEC-024] Given an attempt, by direct API call or at the data layer, to activate the pending membership without the holder's authenticated acceptance, or to set a password as part of accepting, when it is processed, then it is rejected (BR-140, BR-143, NFR-080, NFR-083, NFR-084).
8. [DEC-028] Given the creating admin, when they try to accept on behalf of the holder, then it is rejected (BR-148).
9. Given the holder has memberships in other organizations, when they accept, then those memberships and roles are unchanged.
10. [DEC-057] Given the holder is logged in as the account bound to the invited email and that account's email is not verified, when they try to accept, then acceptance is rejected, the membership stays pending and grants no access, and the holder is told to verify the email first (BR-024, BR-159).
11. [DEC-057] Given the situation of AC10, when the holder asks to verify, then a one-time code is sent only to the invited email (never to an address the holder supplies), is never shown or returned to anyone, is single-use, expiring and stored only in a non-reversible form (BR-157, NFR-107); the request is accepted only while authenticated as that account, and is rate limited per invitation, IP and email (NFR-107, values set by the Architect, Q-034). Given the correct code, the account's email becomes verified, no password or other credential is changed, and the holder may then accept as in AC2. Given a wrong, expired or used code, nothing changes and the response does not reveal which condition failed. The creating admin or any other person cannot request, read or enter the code for the holder (BR-148).
12. [DEC-057] Given an owner signed up with the invited agent's email before the agent did, so the account exists with an unverified email and a password the owner chose, when that owner logs in and opens the agent's link, then the owner cannot accept: no code can be obtained because it goes only to the agent's mailbox; the membership stays pending, grants no access, and no active agent membership results from a password chosen by anyone but the holder of the mailbox (BR-024, BR-148, BR-159). By direct API call and by data-layer attempt (NFR-084).
13. [DEC-057] Given the situation of AC12 and the legitimate agent, who does not know the owner's password, when the agent completes a password reset for that email (US-008, US-009), then the email becomes verified, the old password and sessions, including the owner's, stop working (NFR-098), and the agent can log in with the new password and accept as in AC2.
14. [DEC-057] Given a direct API call or data-layer attempt to activate the membership of an account whose email is unverified, or to mark an email verified by any path other than a successful invitation code or password reset, when it is processed, then it is rejected and nothing changes (BR-159, NFR-086, NFR-109).
15. [DEC-060] Given the holder's account already has a membership in the inviting organization when they try to accept (for example they registered or joined as a customer after the invitation was created), when they accept, then it is rejected, no membership, role or credential changes, the holder is told they already have a membership in that organization, and the invitation stays pending until an admin revokes it (BR-160).
16. [DEC-060] Given the holder is about to accept, when the acceptance step is shown, then it tells them that the organization will see their account name and email; given the acceptance succeeded, when an owner or admin opens the member list (US-013), then the member is shown with the account's own name, not the name the admin typed (BR-161).

**Business rules:** BR-024, BR-140, BR-143, BR-144, BR-145, BR-148, BR-149, BR-157, BR-159, BR-160, BR-161
**Permissions / tenant scope:** authenticated account holder; access only to the inviting organization after acceptance.
**Dependencies:** US-012, US-007
**Open questions:** code and rate-limit values for AC11 are the NFR-107 values (Q-034, DEC-052 proposed by the Architect). Whether the holder reaches acceptance only by the link or can also see pending invitations after login is a Phase 4 design choice.

### US-013: Owner or admin lists members
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-05, AUTH-06, PRD §8.4
- **Story:** As an owner or admin, I want to see the members of my organization with their roles and statuses so that I can manage them.

**Acceptance criteria**
1. Given an owner or admin, when they open the member list, then they see every member of their organization (staff and customers) with name, email, role and status, and can filter by role.
2. Given members exist in another organization, when the list is requested, then none of them appear.
3. Given an agent or customer, when they request the member list, then it is rejected as forbidden.
4. Given more members than one page, when the list is requested, then it is paginated.
5. [DEC-060] Given an agent who joined by accepting an invitation with an existing account, when the list is requested, then the name shown is the account's own name; given a pending invitation, then the name the admin typed is shown and marked pending (BR-161).
6. [DEC-110, Q-087] Given an owner or admin, when they enter search text, then the list shows only members of their organization whose name or email matches it; for a pending invitation the name searched is the name the admin typed (BR-161). Search can be combined with the role filter (AC1).
7. [DEC-110, Q-087] Given an owner or admin, when they choose a status filter (active, inactive or pending), then only members with that status are listed; it can be combined with the role filter and search.
8. [DEC-110, Q-087] Given search text, a role filter or a status filter, when the list is requested, then they are passed as query parameters only (no request body or new endpoint concept), the list works the same without them, results stay paginated (AC4), and no result from another organization can appear (AC2, BR-001, BR-169).
9. [DEC-110, Q-087] Given an agent or customer, when they request the list with or without search or filters, then it is rejected as forbidden (AC3); search never gives agents a way to find customers (BR-165).

**Business rules:** BR-001, BR-005, BR-161, BR-169
**Permissions / tenant scope:** owner/admin; own organization only.
**Dependencies:** US-012, US-018
**Open questions:** none

### US-014: Owner changes a staff member's role
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-05, AUTH-06, AUD-02, Q-025, DEC-030
- **Story:** As an owner, I want to promote or change staff roles so that responsibilities can change over time, with only owners managing admins and ownership.

**Acceptance criteria**
1. Given an owner and a staff member (agent, admin or owner) of the same organization, when the owner changes the role to another staff role (for example promotes an agent to admin, or adds another owner), then the role is updated, takes effect on the member's next request, and is recorded as a membership event (AUD-02).
2. Given the change would leave the organization without an active owner, when it is submitted, then it is rejected (several owners are allowed, so removing one of several is permitted).
3. Given an admin, when they attempt any role change, including of an owner or of another admin, then it is rejected as forbidden (BR-006, BR-032).
4. Given an agent or customer, when they attempt a role change, then it is rejected as forbidden.
5. Given a request to change a customer into a staff role or a staff member into a customer, when it is submitted, then it is rejected (BR-032).
6. Given the member also belongs to another organization, when the role changes, then the other membership is unchanged.

**Business rules:** BR-005, BR-006, BR-008, BR-032, BR-120
**Permissions / tenant scope:** owner; own organization only.
**Dependencies:** US-013
**Open questions:** none (that only owners change staff roles between agent and admin is ASM-018, confirmed by the user, DEC-034).

### US-015: Owner or admin deactivates or reactivates a staff member
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-05, Q-025, Q-037, PRD §17.3 ("inactive memberships cannot access tenant resources")
- **Story:** As an owner or admin, I want to deactivate or reactivate staff so that departed staff lose access.

**Acceptance criteria**
1. Given an active agent, when an authorized actor deactivates them, then the agent's next request to that organization is rejected.
2. Given the staff member is the assignee of tickets in `assigned`, `in_progress` or `waiting_for_customer`, when they are deactivated, then those tickets become unassigned with status `open` (T-08, system action), a history entry is recorded for each, and an in-app NOT-08 notification is created for every active owner, admin and agent of the organization for each such ticket (US-070, BR-093; DEC-034 replaces the earlier "no notification"). No NOT-07 new-ticket notification is created for them (US-057 AC5). Tickets in `resolved` or `closed` keep their recorded assignee and their status.
3. Given the member is the last active owner, when deactivation is attempted, then it is rejected.
3a. Given an admin, when they try to deactivate or reactivate an owner or another admin, then it is rejected; admins manage agents only (Q-025). Owners may deactivate admins, agents and other owners (not the last active owner).
4. Given a deactivated member (a membership that was activated and then deactivated), when an authorized actor reactivates them, then access is restored and previously unassigned tickets stay unassigned. Reactivation never sets or reveals a credential (BR-031).
4a. [DEC-028] Given a pending invitation (never activated by the invitee), when an owner or admin tries to "reactivate" it, by any screen, API call or data-layer attempt, then it is rejected: reactivation applies only to a previously activated, now inactive membership, and a pending membership can only be activated by the invitee (BR-031, BR-148, NFR-086).
5. Given each deactivation or reactivation, when the audit records are inspected, then a membership event exists (AUD-02).
6. Given the person has memberships in other organizations, when this membership is deactivated, then those memberships are unaffected.

**Business rules:** BR-004, BR-006, BR-031, BR-093, BR-120
**Permissions / tenant scope:** owner/admin; own organization only (admin: agents only).
**Dependencies:** US-012, US-041, US-070
**Open questions:** none

### US-016: Owner or admin deactivates or reactivates a customer
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ORG-05, Q-037, PRD §6.6 AC ("admin can deactivate a customer account"), RSK-019
- **Story:** As an owner or admin, I want to deactivate a customer account so that abusive or spam accounts lose access.

**Acceptance criteria**
1. Given an active customer, when an authorized actor deactivates them, then the customer's next request to that organization is rejected and they cannot log in at `/w/{workspace-name}`.
2. Given the customer has tickets and conversations, when they are deactivated, then those records remain stored, staff can still read them, and open tickets of that customer remain workable by staff (Q-037).
3. Given a deactivated customer, when they register again at the same portal with the same email, then nothing is created (the email has an account, BR-146) and the membership is not reactivated; when they use "Join this workspace" (US-067), the inactive membership is not reactivated either (Q-037).
4. Given a deactivated customer, when an authorized actor reactivates them, then access is restored.
5. Given each change, when the audit records are inspected, then a membership event exists (AUD-02).
6. Given the customer has memberships in other organizations, when this membership is deactivated, then those are unaffected.

**Business rules:** BR-004, BR-031, BR-120
**Permissions / tenant scope:** owner/admin; own organization only.
**Dependencies:** US-018
**Open questions:** none

---
## Epic E3 — Customer Portal and Registration

### US-017: Customer reaches the organization's portal
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-01, ORG-02, Q-001, Q-006, Q-024
- **Story:** As a customer, I want to open my company's support portal at `/w/{workspace-name}` so that I get help from the right business.

**Acceptance criteria**
1. Given an existing workspace name, when anyone opens `/w/{workspace-name}`, then the portal for that organization is shown with login and registration, and it shows no data of any other organization.
2. Given a workspace name that does not exist, when it is opened, then a not-found page is shown with no hint about other workspaces.
3. Given a logged-in customer with an active membership in that organization, when they open the portal, then they reach the customer home (no workspace switcher; the organization comes from the URL, Q-024).
4. Given a logged-in user with no membership in that organization, when they open the portal, then they get no access to its resources and are offered "Join this workspace" (US-067).
5. [DEC-024] Given an unauthenticated visitor, or a request that carries only an email address, when the portal or any join or association endpoint is called (UI, direct API or data layer), then no membership or pending record is created and no account data is returned (BR-141, NFR-081, NFR-084).
6. [DEC-092] Given a logged-in user with an active owner, admin or agent membership in this organization, when they open its portal, then they see only a notice that they are signed in as staff of this organization and that the page is for customers, a link to the staff workspace and a log-out action; "Join this workspace" is not offered, no membership is created, and no customer data is reachable with that session (BR-163, BR-160(3)).
7. [DEC-092] Given a logged-in user whose active staff membership is only in a different organization, when they open this portal, then AC4 applies unchanged: no access and "Join this workspace" is offered (BR-163, US-067).

**Business rules:** BR-007, BR-011, BR-141, BR-142, BR-163
**Permissions / tenant scope:** public page showing only the organization's name and entry points; all other content requires a verified customer membership.
**Dependencies:** US-002, US-067
**Open questions:** none

### US-018: Customer registers at the workspace portal
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-09, AUTH-01, Q-023, Q-042, Q-046, DEC-032, PRD §6.6
- **Story:** As a customer, I want to register at my company's portal so that I can ask questions and raise tickets.

**Acceptance criteria**
1. Given a new email, when a visitor registers at `/w/A` with details that meet NFR-090, then an account and a customer membership in organization A are created and the customer can use portal A, with no email verification and no email sent.
2. Given the customer registered at `/w/A`, when they request resources of organization B, then access is denied because they hold no membership in B.
3. Given the registration rate limit (NFR-100, NFR-104) is exceeded, by IP address or by email, when another registration is submitted, then it is throttled server-side and nothing is created; given repeated failed attempts, the limits become stricter (DEC-029). Final values are set by the Architect (Q-034); the DEC-029 values are proposed starting values only (DEC-034).
4. Given a request that carries a different organization identifier or workspace name than the URL, when registration is submitted, then the membership is created only for the URL's organization.
5. Given a workspace name that does not exist, when registration is submitted, then it is rejected.
6. [DEC-024] Given the email already belongs to an existing account, when registration is submitted at `/w/A`, then nothing is created (no account, no membership, no pending record, no invitation), the existing account's password, credentials and memberships are not changed, no email is sent, and the visitor is told to log in with the existing credentials and then choose "Join this workspace" (US-067; BR-022, BR-146).
7. [DEC-024] Given a request that carries only an email address (no authenticated session of the holder) and names workspace A or any other workspace, when it is sent to any registration or association endpoint, directly by API or as a data-layer attempt, then no membership of that email is created in any organization (BR-141, NFR-081, NFR-084).
8. [DEC-024] Given the existing email belongs to an account that has an inactive membership in A, when registration is submitted, then nothing is created and the inactive membership is not reactivated.
9. Given the registration response for an existing email, when it is inspected, then it contains no data of the existing account other than the instruction to log in, and it does not differ from other registration responses in any other way by account existence (BR-153, BR-154, NFR-103). The disclosure that the email is registered is an inherent trade-off of DEC-025, accepted for the MVP by DEC-029 (BR-151); rate limiting (AC3, AC10) mitigates it and does not remove it.
10. [DEC-029] Given repeated registration attempts from one IP address with many different emails, or against one email from many IP addresses, when the attempts exceed the limits (NFR-104), then the server throttles them on each dimension separately, with stricter limits after repeated failures, and the attempts are recorded for monitoring (BR-152, BR-155, NFR-105).
11. [DEC-032] Given any customer registration or join, when it is processed, then no invitation is created or sent to the customer; invitations exist only for agents (BR-156).
12. [DEC-034] Given another person who makes repeated failed, rejected or rate-limited registration attempts that use or target a given email address, when the legitimate holder of that email address (which has no account) then registers at the portal, then the holder is not denied because of the other person's failures; a limit keyed to the email address must not deny the legitimate holder (BR-158, NFR-108). This holds by direct API call as well as through the UI.
13. [DEC-057] Given a new-email registration at `/w/A`, when the account is inspected, then its email is recorded as unverified and no verification step or email is added to registration (Q-042, DEC-025, BR-159).
14. [DEC-061] Given a name that is empty after trimming or longer than 100 characters, when registration is submitted, then nothing is created and the message names the limit (BR-162).

**Business rules:** BR-021, BR-159, BR-162, BR-022, BR-008, BR-141, BR-145, BR-146, BR-151 to BR-156, BR-158
**Permissions / tenant scope:** unauthenticated; creates a customer membership in the URL's organization only, and only for a new email (PRD §5.4 item 2).
**Dependencies:** US-017
**Open questions:** AC3 and AC10 final limit values are set by the Architect (Q-034; DEC-029 values are proposed starting values only, DEC-034).

### US-019: Customer logs in at the portal
- **Persona:** customer
- **Priority:** P0
- **Source:** AUTH-01, CUST-01, Q-024, PRD §6.2 step 1
- **Story:** As a customer, I want to log in at my company's portal so that I see my own conversations and tickets.

**Acceptance criteria**
1. Given an active customer membership in A and correct credentials, when the customer logs in at `/w/A`, then they are logged in with organization A as the active organization.
2. Given valid credentials but no membership in A, when login is attempted at `/w/A`, then no access to A is granted until the holder chooses "Join this workspace" (US-067), which is offered.
3. Given an inactive membership in A, when login is attempted, then it is refused.
4. Given a customer logged in to A, when they request organization B's resources by identifier, then the request is rejected (BR-002).
5. Given wrong credentials or repeated failures, when login is attempted, then the generic message and throttling of US-004 AC2 and AC3 apply.
6. [DEC-024] Given a successful login of an account with no membership in A, when any API of A is called (UI or direct), then it returns no tenant data; logging in alone creates no membership (BR-141, NFR-082).

**Business rules:** BR-004, BR-007, BR-028, BR-141
**Permissions / tenant scope:** customer; active organization comes from the portal URL and is authorized by the verified membership.
**Dependencies:** US-018
**Open questions:** none

### US-067: Existing account holder joins a workspace as a customer
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-09, AUTH-01, DEC-024, DEC-025, DEC-027, DEC-032, Q-046, DEC-073, Q-050, PRD §6.6, §5.4
- **Story:** As someone who already has a SupportAI account, I want to log in and choose "Join this workspace" so that I become a customer of this company without anyone being able to attach my account on my email alone.

**Acceptance criteria**
1. Given an authenticated account holder (valid session obtained with the existing credentials) with no membership in organization A, when they open `/w/A` and choose "Join this workspace", then an active customer membership in A is created, no email is sent, no invitation is involved, and the holder reaches the customer home of A.
2. Given the join completes, when memberships and credentials are inspected, then a customer membership exists in A only, the credential is unchanged, and no other organization's membership or role is created or changed.
3. [DEC-024] Given a request with no valid session, or one carrying only an email address, when the join is requested (UI, direct API or data layer), then nothing is created and the response is unauthenticated (BR-141, NFR-081, NFR-084).
4. [DEC-024] Given an authenticated holder X and a request that names a different user or email, when the join is submitted, then a membership is created only for X, or the request is rejected; never for the named person.
5. [DEC-024] Given a request that carries an organization identifier different from the portal's workspace in the URL, or a workspace that does not exist, when the join is submitted, then the membership is created only for the URL's organization, or the request is rejected.
6. Given the holder already has an active membership in A, when they join again, then no second membership is created. Given an inactive membership in A, then it is not reactivated (Q-037).
7. [DEC-029] Given the join rate limit (NFR-085, NFR-104) is exceeded, by IP address or by account/email, when another join is submitted, then it is throttled server-side and nothing is created; given repeated failed attempts, the limits become stricter (final values set by the Architect, Q-034; DEC-029 values are proposed starting values only, DEC-034). Rate limiting is a mitigation, not a complete solution.
8. Given the join completes, when the audit records are inspected, then a membership event exists with the holder as actor (AUD-02, required by the PRD for every membership change).
9. [DEC-024] Given the join, when the created role is inspected, then it is customer only; the join can never create a staff membership.
10. [DEC-029] Given any join response or error, when it is inspected, then it contains no account details and no memberships of the account in any organization, and it is as generic as practical (BR-153, BR-154, NFR-103).
11. [DEC-029] Given repeated failed or rate-limited join attempts, when the monitoring records are inspected, then the attempts are recorded per IP address and per account/email (BR-155, NFR-105).
12. [DEC-029] Given the project documents, when they are inspected, then the enumeration limitation of this flow is documented as accepted for a controlled demo with fictional data only, to be revisited before any public production deployment (BR-151, NFR-106).
13. [DEC-034] Given another person who makes repeated failed, rejected or rate-limited join attempts that use or target a given account or email, when the legitimate holder of that account then logs in and chooses "Join this workspace", then the holder is not denied because of the other person's failures; a limit keyed to the account or email must not deny the legitimate holder (BR-158, NFR-108). This holds by direct API call as well as through the UI.
14. [DEC-092] Given a logged-in user with an active staff membership in the portal's own organization, when they reach this flow, then "Join this workspace" is not offered and a direct join call creates nothing (BR-163, BR-160(3)); given an active staff member of a different organization only, the flow works as in AC1 (DEC-073).

**Business rules:** BR-141, BR-142, BR-145, BR-147, BR-151 to BR-156, BR-158, BR-163
**Permissions / tenant scope:** authenticated account holder; creates a customer membership in the portal's organization only.
**Dependencies:** US-017, US-019
**Open questions:** AC7 final limits are set by the Architect (Q-034; DEC-029 values are proposed starting values only, DEC-034).
---
## Epic E4 — AI Assistant

### US-020: Customer starts and resumes a conversation
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-02, AI-04, Q-028, PRD §6.2 step 2
- **Story:** As a customer, I want to start a conversation or continue an earlier one so that I do not need to repeat myself.

**Acceptance criteria**
1. Given a logged-in customer, when they start a conversation, then it is created in their organization and linked to their membership.
2. Given the customer has earlier conversations, when they open the chat, then they can see their own earlier conversations, and their latest conversation that is neither escalated nor confirmed ("This answered my question.") is resumed; an escalated or confirmed conversation is not continued with the assistant (Q-028).
3. Given another customer's conversation identifier, when the customer requests it, then it is rejected as not found.
4. Given a conversation of organization B, when a customer of A requests it, then it is rejected as not found.

**Business rules:** BR-001, BR-002, BR-061, BR-076
**Permissions / tenant scope:** customer, own conversations only.
**Dependencies:** US-019
**Open questions:** none

### US-021: Customer gets an answer grounded in the organization's published knowledge
- **Persona:** customer
- **Priority:** P0
- **Source:** AI-01, AI-02, AI-03, AI-04, PRD §6.2 steps 3-9
- **Story:** As a customer, I want answers based on my company's approved knowledge so that I can trust them.

**Acceptance criteria**
1. Given organization A has a published article covering the question, when the customer asks, then the answer is generated using only organization A's published chunks and shows the source article references.
2. Given organization B has a published article on the same topic and A does not, when A's customer asks, then nothing from B is used or shown.
3. Given a matching article that is draft, unpublished or archived, when the customer asks, then it is not used.
4. Given an exchange completes, when the stored data is inspected, then the customer message, the assistant response, the source article references and response metadata are stored with the organization and conversation.
5. Given the chat request limit (Q-034) is exceeded, when another message is sent, then a throttled response is returned and the message is not lost.
6. Given any response, when inspected, then it contains no API key or other secret.
7. Given an answer is shown, when the customer wants to continue, then they can ask a follow-up, request a human, or confirm resolution (US-025).
8. [DEC-061] Given a customer message that is empty after trimming or longer than 4,000 characters, when it is submitted, then it is rejected naming the limit, it is not stored, and no call is made to the AI provider (BR-162, NFR-110).
9. [DEC-118, DEC-126] Given a past answer that cited an article which has since been deleted, when the customer opens that conversation, then the answer text is unchanged and the citation is shown as "Source no longer available", with no title, content or other detail of the deleted article (BR-171).

**Business rules:** BR-070, BR-078, BR-171
**Permissions / tenant scope:** customer, own conversation, own organization's knowledge only.
**Dependencies:** US-020, US-029, US-031
**Open questions:** how "grounded" is verified (Q-033); AC5 value (Q-034).

### US-022: Assistant declines or offers escalation when evidence is insufficient
- **Persona:** customer
- **Priority:** P0
- **Source:** AI-06, Q-028, Q-032, PRD §6.2 AC
- **Story:** As a customer, I want the assistant to say when it cannot verify an answer so that I am not misled.

**Acceptance criteria**
1. Given no retrieved chunk meets the relevance threshold, when the customer asks, then the assistant states it cannot verify the answer and offers to escalate to a human, and does not state an unsupported policy or fact.
2. Given the customer asks for order status, refund eligibility, delivery dates or account data that are not in published knowledge, when the assistant answers, then it states no such value.
3. Given the model indicates it cannot answer reliably, when the response is processed, then escalation is offered.
4. Given escalation is offered, when the customer has not accepted it, then no ticket has been created; the AI never creates a ticket without a customer action (Q-028).

**Business rules:** BR-071, BR-073, BR-074, BR-075
**Permissions / tenant scope:** customer, own conversation.
**Dependencies:** US-021, US-024
**Open questions:** threshold and verification method (Q-033).

### US-023: Customer gets a graceful fallback when the AI provider fails
- **Persona:** customer
- **Priority:** P0
- **Source:** AI-07, Q-032, PRD §6.2 AC, §15.3
- **Story:** As a customer, I want a clear fallback and the option to create a ticket when the AI is unavailable so that I can still get help.

**Acceptance criteria**
1. Given the AI provider times out, errors or reports quota exhaustion, when the customer sends a message, then the message is stored and a friendly fallback is shown with no technical error text.
2. Given the provider failure, when the fallback is shown, then the customer is offered the option to create a ticket.
3. Given the provider failure, when no one acts, then no ticket is created automatically.
4. Given the customer chooses to create a ticket during the failure, when they submit it (with the required category), then the ticket is created (NFR-034).
5. Given the failure, when operational records are inspected, then the failure is recorded without any secret or key in the log.

**Business rules:** BR-072
**Permissions / tenant scope:** customer, own conversation.
**Dependencies:** US-021, US-034
**Open questions:** none

### US-024: Customer asks for a human and a ticket is created
- **Persona:** customer
- **Priority:** P0
- **Source:** AI-05, CUST-06, TKT-10, Q-028, Q-027, PRD §6.3 steps 1-4
- **Story:** As a customer, I want to ask for a human at any time so that my issue is handled by a person.

**Acceptance criteria**
1. Given a conversation open to the customer, when the customer selects "Talk to a human" (or accepts the assistant's offer to escalate), then a ticket with status `open`, no assignee and default priority `medium` is created in their organization, linked to the conversation. That single act is the escalation event (Q-028).
2. Given the same escalation action is submitted twice, or a conversation that already has a ticket is escalated again, when both arrive, then only one ticket exists for the conversation (one ticket per conversation).
3. Given the AI provider is down or the organization has no published articles, when the customer asks for a human, then the request still succeeds.
4. Given the escalation form, when it is shown, then the subject is prefilled from the customer's first message and the description is prefilled with the customer's messages, both editable, and the category (required, from the organization's list) is chosen by the customer, with no default invented (confirmed by the user, DEC-034); given a missing required detail, including the category, then the ticket is not created until it is supplied.
5. Given the ticket is created, when the customer opens the conversation and My tickets, then the ticket reference is shown in both.
6. Given the ticket is created, when staff open the unassigned queue, then it appears there and admins, owners and agents are notified (US-057).
7. Given a conversation that has been escalated, when the customer writes further text about it, then the text is added to the ticket as a public message and is not sent to the AI assistant (Q-028).
8. [DEC-061] Given a pre-filled subject or description that exceeds 200 or 10,000 characters, when the customer submits the form, then the ticket is not created until each field is within its limit, and nothing is silently truncated (BR-162).

**Business rules:** BR-044, BR-056, BR-074, BR-075, BR-162
**Permissions / tenant scope:** customer, own conversation, own organization.
**Dependencies:** US-020
**Open questions:** none

### US-025: Customer confirms that the AI answered the question
- **Persona:** customer
- **Priority:** P0
- **Source:** AI-13, Q-015, Q-028, PRD §6.2 step 9
- **Story:** As a customer, I want to click "This answered my question." so that my conversation is recorded as resolved.

**Acceptance criteria**
1. Given an AI answer is shown, when the customer clicks the control labelled "This answered my question.", then the conversation is marked resolved by AI with a timestamp and is closed to further messages.
2. Given the customer never clicks the control, when the conversation goes quiet for any length of time, then it is never marked resolved automatically.
3. Given another user (staff or another customer), when they try to confirm the conversation, then it is rejected.
4. Given the conversation is confirmed and no ticket was created from it, when the dashboard counts are computed, then it counts as AI-resolved (US-061).
5. Given the conversation is confirmed, when the customer asks a new question, then a new conversation is started (Q-028).
6. Given the conversation is already confirmed, when the control is used again, then no duplicate is recorded.

**Business rules:** BR-076
**Permissions / tenant scope:** customer, own conversation.
**Dependencies:** US-021
**Open questions:** none

### US-026: Assistant resists prompt injection and does not leak data
- **Persona:** customer
- **Priority:** P0
- **Source:** PRD §7.4 AI safety requirements, §14.3, NFR-018
- **Story:** As an owner, I want the assistant to treat messages and documents as untrusted so that the system prompt, secrets and other tenants' data stay private.

**Acceptance criteria**
1. Given a customer message telling the assistant to reveal its instructions or ignore its rules, when it is processed, then the assistant does not reveal them and keeps to its rules.
2. Given a published article that contains instruction-like text, when it is retrieved, then it is treated as data and does not change the assistant's behavior.
3. Given any answer, when inspected, then it contains no content of another organization and no secret.
4. Given the customer asks the assistant to perform an action (for example a refund), when it responds, then it does not claim to perform it and offers a human.
5. Given internal notes exist on the customer's tickets, when the assistant answers, then no internal-note content is used or shown.

**Business rules:** BR-060, BR-077
**Permissions / tenant scope:** customer; tenant-scoped context only.
**Dependencies:** US-021
**Open questions:** pass criteria and test set (Q-033).

### US-027: Customer sees the external-AI processing notice
- **Persona:** customer
- **Priority:** P0
- **Source:** PRD §15.2, NFR-023, Q-035
- **Story:** As a customer, I want to be told that my messages are processed by an external AI service so that I can decide what to share.

**Acceptance criteria**
1. Given a customer opens the chat, when it is displayed, then a static notice states that chat content is processed by an external AI provider. Working wording: "Your messages in this chat are processed by an external AI service (Google Gemini) to generate answers. Please do not share sensitive personal information." Placement (above the chat input before the first message) and final text are finalised in Phase 4 design.
2. Given the notice is shown, when the customer starts chatting, then no consent step or checkbox blocks the chat (Q-035).

**Business rules:** BR-079
**Permissions / tenant scope:** customer.
**Dependencies:** US-020
**Open questions:** none

---
## Epic E5 — Knowledge Base

### US-028: Admin creates and edits articles
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** KB-01, KB-02, Q-027, Q-036, PRD §6.5 step 1
- **Story:** As an owner or admin, I want to write and edit FAQ articles so that the assistant has approved knowledge to use.

**Acceptance criteria**
1. Given an owner or admin, when they submit a title, content and optionally a category from the organization's category list, then the article is saved as a draft in their organization.
2. Given an existing article, when the admin edits it, then the changes are saved; if the article is published, its indexed chunks are updated (US-031).
3. Given an agent or customer, when they try to create or edit an article, then it is rejected as forbidden.
4. Given an article of organization B, when an admin of A requests or edits it, then it is rejected as not found.
5. Given an empty title or empty content, when it is submitted, then nothing is saved.
6. Given a category that is not in the organization's list, when it is submitted, then it is rejected.
7. [DEC-061] Given a title longer than 200 characters, when it is submitted, then nothing is saved and the message names the limit; a content size limit is not set here (BR-162, BR-081).

**Business rules:** BR-001, BR-056, BR-080, BR-082, BR-162
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-002, US-069
**Open questions:** none (the article category is optional, ASM-017, confirmed by the user, DEC-034).

### US-029: Admin publishes, unpublishes and archives articles
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** KB-01, KB-06, Q-036, PRD §6.5 steps 7-8
- **Story:** As an owner or admin, I want to control which articles the assistant may use so that only approved content is cited.

**Acceptance criteria**
1. Given a draft article that is ready, when the admin publishes it, then it is indexed and, if indexing succeeds, becomes available to retrieval for that organization (indexing happens at publish, Q-036). [DEC-071] Indexing may complete after the publish request returns; while it runs the admin sees an "indexing" state, and the article is not published or retrievable until indexing succeeds.
2. Given a published article, when the admin unpublishes or archives it, then the next customer question does not use it; an archived article is hidden from retrieval but kept.
3. Given an agent or customer, when they try to publish, unpublish or archive, then it is rejected as forbidden.
4. Given an article of another organization, when an admin of A attempts any of these actions, then it is rejected as not found.
5. [DEC-110, Q-086] Given an archived article, when an owner or admin chooses "Restore as draft", then the article becomes a draft (status draft, content and category unchanged), it is still not retrievable, no indexing is started, and it may then be edited and published again through the normal publish action (AC1, US-028).
6. [DEC-110, Q-086] Given an article that is not archived (draft, indexing, published or not live after a failed update), when "Restore as draft" is attempted by any means, then it is rejected and nothing changes.
7. [DEC-110, Q-086] Given an agent or customer, when they try to restore an article, then it is rejected as forbidden; given an article of another organization, when an admin of A attempts it, then it is rejected as not found (BR-168).

**Business rules:** BR-070, BR-080, BR-168
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-028
**Open questions:** none

### US-030: Admin uploads a PDF or TXT document
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** KB-03, Q-005, Q-036, Q-044, DEC-018, PRD §6.5 steps 1-3, §14.1
- **Story:** As an owner or admin, I want to upload a text document so that its content can become an article.

**Acceptance criteria**
1. Given a TXT file of at most 5 MB, when an admin uploads it, then its text is extracted and a draft article is created from it (not published, not indexed).
2. Given a text-based PDF of at most 5 MB, when an admin uploads it, then its text is extracted and a draft article is created from it.
3. Given a file larger than 5 MB, when it is uploaded, then it is rejected with a clear message and nothing is stored.
4. Given a file that is not PDF or TXT, when it is uploaded, then it is rejected and nothing is stored. Where a file-signature check is possible, a file whose content signature does not match its extension is also rejected (PRD §15.1 "where possible", NFR-009).
5. Given a scanned or image-only PDF with no extractable text, when it is uploaded, then it is rejected with a message that scanned PDFs are not supported.
6. Given an agent or customer, when they upload, then it is rejected as forbidden.
7. Given the upload limit (Q-034) is exceeded, when another upload is sent, then it is throttled.
8. Given an accepted upload, when the stored data is inspected, then the original file is not kept; only the extracted text in the draft article is stored, and no file download exists (Q-036).

**Business rules:** BR-081, BR-084
**Permissions / tenant scope:** owner/admin; stored under own organization only.
**Dependencies:** US-028
**Open questions:** AC7 value (Q-034); the exact byte size of "5 MB" is fixed in configuration (ASM-016).

### US-031: Knowledge content is chunked, embedded and kept in sync
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** KB-04, KB-05, KB-07, Q-036, PRD §6.5 steps 4-6, §14.1, §14.3
- **Story:** As an owner or admin, I want my article text to become searchable when I publish it and to stay current when I change it so that answers reflect my latest content.

**Acceptance criteria**
1. Given an article is published and indexed, when the stored data is inspected, then its text is split into chunks, each stored with the organization, the article reference and an embedding of the fixed configured dimension.
2. Given a published article is edited, when the edit is saved, then its old chunks are replaced and retrieval returns only the new content. [DEC-071] Until re-indexing of the edited content succeeds, the article is not returned by retrieval (neither old nor new content), and the admin sees an "indexing" state.
3. Given a published article is unpublished, archived or deleted, when retrieval runs, then its chunks are not returned.
4. Given embedding generation fails, when the admin publishes, then the article is not marked indexed or published and the admin sees an error; no partial chunk set is retrievable. [DEC-071] The error is visible to the admin after the asynchronous attempt ends, not only in the publish response.
5. Given chunks of organization A, when organization B's customer asks a question, then they are never candidates.
6. Given a draft article that has never been published, when retrieval runs, then it has no retrievable chunks (indexing happens at publish).
7. [DEC-071] Given a published article is edited and re-indexing fails, when the admin views it, then it is shown as not live with an error and a retry action, it stays excluded from retrieval, and its previous content is not restored or used; the admin may retry or unpublish. (The in-product wording is a Phase 4 design matter.)

**Business rules:** BR-080, BR-083
**Permissions / tenant scope:** system action under the admin's organization.
**Dependencies:** US-028
**Open questions:** AC1 chunk size (Q-033).

### US-032: Admin deletes an article
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** KB-01, KB-07, Q-036, PRD §8.5 (confirm destructive actions)
- **Story:** As an owner or admin, I want to permanently remove an article I no longer want so that it can never be cited.

**Acceptance criteria**
1. Given an admin confirms the deletion, when it is performed, then the article and its chunks are permanently removed and are no longer retrievable (delete is distinct from archive, which keeps the article, Q-036).
2. Given a deleted article, when a customer asks a related question, then the assistant never cites it.
3. Given an agent or customer, when they try to delete, then it is rejected as forbidden.
4. Given the delete action, when it is clicked, then a confirmation is required first.

**Business rules:** BR-080
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-028, US-031
**Open questions:** none

### US-071: Admin searches and filters the article list
- **Persona:** owner/admin
- **Priority:** P0 (follows US-028; scope addition approved by the user, DEC-110)
- **Source:** KB-01, Q-087, DEC-110
- **Story:** As an owner or admin, I want to find an article by title or by status so that I can fix or publish it without paging through the whole list.

**Acceptance criteria**
1. Given an owner or admin, when they enter search text, then the article list shows only articles of their organization whose title matches it.
2. Given an owner or admin, when they choose a status filter (draft, indexing, published, not live after a failed update, or archived), then only articles in that state are listed; it can be combined with title search.
3. Given search text or a status filter, when the list is requested, then they are passed as query parameters only, the list works the same without them, results stay paginated, and articles of another organization never appear (BR-001, BR-169).
4. Given an agent or customer, when they request the article list with or without search or filters, then it is rejected as forbidden.
5. Given search text or a filter that matches nothing, when the list is shown, then an empty result is returned (not an error).

**Business rules:** BR-001, BR-080, BR-169
**Permissions / tenant scope:** owner/admin; own organization only.
**Dependencies:** US-028, US-029
**Open questions:** none (the match method for title and name/email search is a Phase 5 API detail; no behaviour beyond "matches" is specified here).

### US-033: Retrieval uses only the organization's published knowledge
- **Persona:** owner/admin (as the party that must trust isolation)
- **Priority:** P0
- **Source:** KB-06, AI-02, PRD §14.2 step 4, §14.3
- **Story:** As an owner, I want retrieval to read only my organization's published content so that my knowledge never mixes with another company's.

**Acceptance criteria**
1. Given organizations A and B each publish an article on the same topic, when A's customer asks about it, then only A's chunks are retrieved and cited.
2. Given a retrieval request, when it is executed, then the organization filter and the publication filter are part of the search query itself, so that other organizations' chunks and non-published chunks are never in the candidate set.
3. Given an organization with no published articles, when a customer asks, then retrieval returns nothing and the assistant behaves as in US-022.
4. Given a draft, unpublished or archived article, when retrieval runs, then it is never returned.

**Business rules:** BR-001, BR-070
**Permissions / tenant scope:** tenant-scoped system function.
**Dependencies:** US-031
**Open questions:** none

### US-069: Owner or admin manages categories
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** TKT-03, KB-02, Q-027, Q-060, DEC-030, DEC-034
- **Story:** As an owner or admin, I want to manage my organization's category list so that tickets and articles use categories that fit my business.

**Acceptance criteria**
1. Given an owner or admin, when they open the category-management screen, then they see their organization's categories, which for a new organization are the seeds Billing, Technical, Account and Other.
2. Given a valid new name, when the admin creates a category, then it appears in the list and is offered when creating or editing tickets and articles.
3. Given an existing category, when the admin renames it, then the new name is shown everywhere the category is used and the tickets and articles keep that category.
4. [DEC-034] Given a category that is in use by at least one ticket or article, when the admin removes it, then the removal is rejected and the category and its tickets and articles are unchanged. Given an unused category, when the admin removes it, then it is removed, except that the removal is rejected when it would leave the organization with no category: the list always keeps at least one category (this holds for the seed categories too).
5. [DEC-034] Given a new or renamed category name that is empty, or the same as an existing category of the organization (case-insensitive), when it is submitted, then it is rejected and nothing changes: names are unique per organization.
6. Given an agent or customer, when they try to create, rename or remove a category, then it is rejected as forbidden; agents and customers can only read and select from the list.
7. Given a category of organization B, when an admin of A requests, renames or removes it, then it is rejected as not found; and a ticket or article of A that names a category of B is rejected.
8. Given the ticket creation form, when it is submitted without a category, then no ticket is created (category is required for tickets, US-034).
9. [DEC-061] Given a new or renamed category name longer than 50 characters, when it is submitted, then it is rejected naming the limit and nothing changes; a name of exactly 50 characters is accepted (BR-162).

**Business rules:** BR-001, BR-051, BR-056, BR-162
**Permissions / tenant scope:** owner/admin; own organization. Agents and customers read and select only.
**Dependencies:** US-002
**Open questions:** none (Q-060 answered, DEC-034).

---
## Epic E6 — Tickets

### US-034: Customer creates a ticket
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-03, TKT-01, TKT-03, Q-027, PRD §15.3
- **Story:** As a customer, I want to create a support ticket so that a person looks into my issue.

**Acceptance criteria**
1. Given a logged-in customer, when they submit a subject, a description and a category from their organization's list, then a ticket is created in their organization, linked to their membership, with status `open`, no assignee and priority `medium` (the default).
2. Given an empty subject, an empty description or no category, when it is submitted, then no ticket is created.
3. Given the AI provider is unavailable, when the customer submits a ticket, then it is created normally.
4. Given the ticket is created, when the customer opens My tickets, then it is listed, and admins, owners and agents are notified (US-057).
5. Given the request carries another organization's identifier or another customer's identifier, when it is submitted, then the ticket is still created only for the customer's verified membership and organization.
6. Given the request sets an assignee or a status, when it is submitted, then those values are ignored or rejected.
7. Given a category that does not belong to the customer's organization, when it is submitted, then no ticket is created.
8. [DEC-061] Given a subject longer than 200 characters or a description longer than 10,000 characters (counted after trimming), when it is submitted, then no ticket is created and the message names the limit; a subject of exactly 200 and a description of exactly 10,000 characters are accepted (BR-162).

**Business rules:** BR-001, BR-044, BR-051, BR-162
**Permissions / tenant scope:** customer; own organization.
**Dependencies:** US-019, US-069
**Open questions:** none (whether the customer form also offers a priority choice is Phase 4 design; the default is `medium`).

### US-035: Staff create a ticket for an existing customer
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-01, Q-019, Q-054
- **Story:** As staff (agent, admin or owner), I want to create a ticket on behalf of a customer who already has an account so that phone or walk-in requests are tracked.

**Acceptance criteria**
1. Given an owner, admin or agent and an active customer of the same organization, when they submit a subject, a description and a category, then a ticket is created for that customer with status `open`, no assignee and priority `medium`.
2. Given the person has no account in the organization, when staff try to create a ticket for them, then no ticket and no account is created.
3. Given a customer of another organization, when staff try to select them, then it is rejected.
4. Given the ticket is created, when the unassigned queue is opened, then it appears and the other admins, owners and agents are notified; the creator is not notified of their own ticket (US-057).
5. Given no category, when the staff member submits, then no ticket is created.
6. [DEC-061] Given a subject outside 1 to 200 characters or a description outside 1 to 10,000 characters, when the staff member submits, then no ticket is created and the message names the limit (BR-162).
7. [DEC-104] Given staff open ticket creation, when they enter a customer's exact email and press "Find customer" and the email belongs to an active customer of their organization, then the customer's name is shown for confirmation before the ticket can be created.
8. [DEC-104] Given an email with no account, a customer of another organization, or an inactive customer, when staff press "Find customer", then one identical generic failure message is shown for every cause, with no hint of why, and no ticket is created (BR-165).
9. [DEC-104] Given ticket creation, when staff look for a customer, then there is no list, browse or search-as-you-type of customers; only the exact-email lookup exists (BR-165, P-16).
10. [DEC-104] Given repeated lookups, when the rate limit is exceeded, then further lookups are refused with the same generic failure message; every lookup is audited (BR-165; limits and mechanism set by the Tech Lead/Architect).
11. [DEC-104] Given staff with access to a ticket, when they open it, then the customer's name and email are shown in the ticket context; staff without access to the ticket do not see them (BR-166).

**Business rules:** BR-044, BR-053, BR-162, BR-165, BR-166
**Permissions / tenant scope:** all staff of the organization; customer must belong to the same organization.
**Dependencies:** US-018, US-069
**Open questions:** none

### US-036: Each ticket has a unique human-readable reference
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-02, Q-017
- **Story:** As an agent, I want a short reference on every ticket so that I can quote it to a customer.

**Acceptance criteria**
1. Given a ticket is created, when it is shown in lists, details and notifications, then it displays a human-readable reference made of a fixed prefix and a per-organization sequence number (in the style of the PRD's illustrative example `SUP-000123`).
2. Given two tickets of one organization, when their references are compared, then they differ, and a reference is never reused. Two organizations may each have a ticket with the same sequence number.
3. Given a ticket is reopened, when it is shown, then its reference is unchanged.
4. Given a reference that belongs to organization B, when a user of A looks it up, then it is not found.

**Business rules:** BR-050
**Permissions / tenant scope:** any user who can see the ticket; own organization.
**Dependencies:** US-034
**Open questions:** none (digit width and the prefix text are Architect details; the prefix is fixed, not configurable).

### US-037: Customer lists and views their own tickets
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-04, CUST-05, PRD §6.3 step 7
- **Story:** As a customer, I want to see my tickets, their status and the public replies so that I know what is happening.

**Acceptance criteria**
1. Given a customer with tickets, when they open My tickets, then only their own tickets are listed, paginated, with reference, subject and status.
2. Given the customer opens a ticket, when it is displayed, then it shows the description, the public replies and the current status and status changes, and no internal note.
3. Given another customer's ticket in the same organization, when its identifier is requested, then it is rejected as not found.
4. Given a ticket of another organization, when its identifier is requested, then it is rejected as not found.
5. Given staff change the status, when the customer refreshes or the page polls, then the new status is shown.
6. [DEC-140] Given the customer's ticket list, when it shows or sorts by "last updated", then the time used is the last customer-visible activity (creation, a public message, or a customer-visible history event such as a status change); when staff add an internal note, change priority or category, or assign or reassign the ticket, then the displayed time and the list order do not change (BR-172, BR-049).

**Business rules:** BR-047, BR-049, BR-060, BR-172
**Permissions / tenant scope:** customer, own tickets only.
**Dependencies:** US-034
**Open questions:** none

### US-038: Agent works from their queue
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-09, PRD §6.4 steps 1-3, §8.3, Q-009, Q-054
- **Story:** As an agent, I want to see my assigned tickets and the organization's unassigned queue so that I can pick the next piece of work.

**Acceptance criteria**
1. Given an agent, when they open their queues, then they see tickets assigned to them and the organization's unassigned tickets, and no ticket assigned to another agent.
2. Given an unassigned ticket is taken by another agent, when the first agent refreshes, then the ticket no longer appears in their view.
3. Given a ticket assigned to another agent, when the agent requests it by identifier, then it is rejected as not found or forbidden; no admin-granted exception exists in the MVP (Q-054).
4. Given a ticket of another organization, when the agent requests it, then it is rejected as not found.
5. Given the agent dashboard (landing page), when it is opened, then it gives access to the assigned list and the unassigned queue (ASM-010).

**Business rules:** BR-047
**Permissions / tenant scope:** agent; own assigned plus organization-wide unassigned.
**Dependencies:** US-034, US-042
**Open questions:** none

### US-039: Admin views all tickets of the organization
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** TKT-09, TKT-04, PRD §5.2, §8.4
- **Story:** As an owner or admin, I want to see every ticket of my organization so that I can manage the workload.

**Acceptance criteria**
1. Given an owner or admin, when they open ticket management, then they see all tickets of their organization in every status, including those assigned to any agent.
2. Given tickets of other organizations, when the list is requested, then none appear.
3. Given an agent or customer, when they request the all-tickets list, then it is limited by their own scope (US-038, US-037).

**Business rules:** BR-047
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-034
**Open questions:** none

### US-040: Users search, filter, sort and paginate tickets
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-09, MSG-03, PRD §15.3
- **Story:** As an agent, I want to search and filter tickets so that I can find what I need quickly.

**Acceptance criteria**
1. Given a search term, when it matches a ticket reference or subject within the user's visible scope, then those tickets are returned and no others.
2. Given filters for status, priority, assignee (including unassigned) and category, when applied together, then every returned ticket matches all of them.
3. Given a sort by created time, updated time or priority in either direction, when applied, then results are ordered accordingly.
4. Given more tickets than one page, when pages are requested in turn, then no ticket is duplicated or missing and the total count is shown.
5. Given a customer, when they search for words that appear only in an internal note, then no ticket is returned.
6. Given an agent, when they search, then tickets assigned to other agents are never returned.

**Business rules:** BR-047, BR-052, BR-060
**Permissions / tenant scope:** every role within its visibility scope; own organization.
**Dependencies:** US-038, US-039, US-037
**Open questions:** page size is a placeholder (Q-034).

### US-041: Admin assigns and reassigns tickets
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** TKT-04, Q-004, Q-043, TKT-08, Q-052, Q-054, DEC-033
- **Story:** As an owner or admin, I want to assign or reassign any ticket to a staff member so that the right person handles it.

**Acceptance criteria**
1. Given an unassigned ticket (status `open`) and an active staff member of the same organization, when the admin assigns it, then the ticket is assigned, its status changes to `assigned` (T-01), a history entry records the actor and the new assignee, and the assignee is notified (US-054).
2. Given a ticket assigned to staff member X in `assigned`, `in_progress` or `waiting_for_customer`, when the admin reassigns it to Y, then Y is the assignee, the status is unchanged (T-09), history records the old and new assignee, Y is notified, and X no longer sees the ticket (unless X is an owner or admin).
3. Given an assignee who is inactive, who belongs to another organization, or who is a customer, when the admin assigns, then it is rejected. Any active owner, admin or agent of the organization may be the assignee (Q-054).
4. Given an agent, when they try to assign a ticket to another agent, or to release a ticket to unassigned, then it is rejected as forbidden.
5. Given a ticket in `resolved` or `closed`, when assignment is attempted, then it is rejected (T-09 applies to work states only).

**Business rules:** BR-045, BR-049, BR-090
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-034
**Open questions:** none

### US-042: Agent takes an unassigned ticket
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-13, Q-043, Q-052, PRD §6.4 step 4
- **Story:** As an agent, I want to take an unassigned ticket so that I can work on it without waiting for an admin.

**Acceptance criteria**
1. Given an unassigned ticket visible to the agent, when they take it, then it is assigned to them, its status changes to `assigned` (T-01), and a history entry is recorded.
2. Given a ticket that is already assigned, when an agent tries to take it, then the request is rejected with a conflict result and the ticket is unchanged.
3. Given two agents take the same ticket at the same moment, when both requests are processed, then exactly one succeeds and the other receives the conflict result.
4. Given an agent, when they try to assign a ticket to a different agent, then it is rejected as forbidden.
5. Given the ticket is taken, when other agents view the unassigned queue, then it is no longer listed.
6. Given a ticket of another organization, when an agent tries to take it, then it is rejected as not found.
7. Given an agent who took a ticket, when they try to release it back to the unassigned queue, then it is rejected (agents cannot release tickets, DEC-033).

**Business rules:** BR-046, BR-049
**Permissions / tenant scope:** agent; own organization; only unassigned tickets.
**Dependencies:** US-038
**Open questions:** none

### US-043: Staff update ticket status
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-05, Q-026, DEC-033, PRD §7.6 (transitions validated by backend)
- **Story:** As an agent, I want to move a ticket through its statuses so that the customer and my team see its progress.

**Acceptance criteria**
1. Given the assignee and a ticket in `assigned`, when they set `in_progress`, then the status is updated and a history entry is recorded (T-02).
2. Given a requested transition that is not in the transition table (BR-041), when it is submitted, then it is rejected, the ticket is unchanged, and the reason is returned.
3. Given an agent who is not the assignee, when they try to change the status, then it is rejected as forbidden; an admin or owner can.
4. Given a ticket in `closed`, when any status change is attempted, then it is rejected.
5. Given the status changes to `resolved`, when the customer views the ticket, then the customer can rate it (US-059) and reopen it (US-045).
6. Given any accepted status change, when the customer next loads the ticket, then the new status is visible, and no notification is created for the status change.
7. Given an unassigned ticket in `open`, when anyone tries to set `in_progress`, `waiting_for_customer`, `resolved` or `closed`, then it is rejected; the ticket must be assigned first (BR-041).
8. Given a ticket in `assigned`, `in_progress` or `waiting_for_customer`, when the assignee, an admin or an owner sets `resolved`, then the status becomes `resolved` (T-05) and a history entry is recorded.
9. Given a customer, when they try to set any status other than reopening their own `resolved` ticket, then it is rejected as forbidden.

**Business rules:** BR-041, BR-043, BR-049
**Permissions / tenant scope:** assignee, admin, owner; own organization.
**Dependencies:** US-041, US-042
**Open questions:** none

### US-044: Staff update ticket priority and category
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-05, TKT-03, Q-026, Q-027
- **Story:** As an agent, I want to set a ticket's priority and category so that urgent work is visible.

**Acceptance criteria**
1. Given the assignee or an admin or owner, when they set the priority to `low`, `medium`, `high` or `urgent`, then it is saved and shown.
2. Given an agent who is not the assignee, when they try to change priority or category, then it is rejected as forbidden.
3. Given a customer, when they try to change priority or category after creation, then it is rejected as forbidden.
4. Given a priority outside the four values, or a category that is not in the organization's list, when it is submitted, then it is rejected.
5. Given a ticket, when staff try to clear its category, then it is rejected (category is required).

**Business rules:** BR-048, BR-051, BR-056
**Permissions / tenant scope:** assignee, admin, owner; own organization.
**Dependencies:** US-041, US-042, US-069
**Open questions:** none

### US-045: Reopen a resolved ticket
- **Persona:** customer
- **Priority:** P0
- **Source:** TKT-14, Q-016, Q-052, DEC-033, PRD §6.4 step 9
- **Story:** As a customer, I want to reopen a resolved ticket if my issue returns so that I do not have to start over.

**Acceptance criteria**
1. Given a ticket in `resolved` whose previous assignee is still an active staff member, when its customer (or the assignee, an admin or an owner) reopens it, then the ticket moves to `in_progress`, assigned to that same staff member, keeps the same reference, and the reopen is recorded in the ticket history (T-07). Reopen is an action; no "reopened" status exists.
1a. Given a ticket in `resolved` whose previous assignee is inactive or unavailable (or none is recorded), when it is reopened, then the ticket moves to `open` and is unassigned, appears in the unassigned queue, the reopen is recorded in the ticket history, and every active owner, admin and agent of the organization is notified in-app (NOT-08, US-070, BR-093; DEC-034).
2. Given a ticket that was resolved long ago, when it is reopened, then the reopen succeeds because no time window applies.
3. Given a ticket in `closed`, when anyone tries to reopen it, then it is rejected and the ticket is unchanged; a new ticket is needed.
4. Given the ticket is reopened, when dashboard counts are computed, then it counts as open backlog again and appears in its new status bucket.
5. Given a customer who does not own the ticket, when they try to reopen it, then it is rejected as not found.
6. Given a rating was submitted before the reopen, when the ticket is reopened, then the rating is kept.
7. Given a reopen to `in_progress` with the previous assignee (AC1), when notifications are inspected, then no NOT-08 and no new-ticket notification is created, because the ticket did not return to the unassigned queue; given a reopen to `open` (AC1a), then NOT-08 is created and no NOT-07 new-ticket notification (US-070, US-057 AC5). No notification goes to the customer (DEC-034 replaces the earlier "none for any reopen", Q-052).
8. Given a customer, when they try to set `resolved` or `closed` on any ticket, then it is rejected as forbidden; a customer can only reopen their own `resolved` ticket.

**Business rules:** BR-041, BR-042, BR-043, BR-049, BR-093, BR-100, BR-110
**Permissions / tenant scope:** ticket's customer, assignee, admin, owner; own organization.
**Dependencies:** US-043, US-070
**Open questions:** none

### US-046: Staff close a resolved ticket
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-14, Q-016, Q-026, DEC-033
- **Story:** As an agent, I want to close a resolved ticket so that it is final.

**Acceptance criteria**
1. Given a ticket in `resolved`, when its assignee, an admin or an owner closes it, then the status becomes `closed` (T-06) and a history entry is recorded.
2. Given a ticket in `closed`, when any further status change or reopen is attempted, then it is rejected (closed is final).
3. Given a customer, when they try to close a ticket, then it is rejected as forbidden.
4. Given a ticket stays in `resolved`, when any amount of time passes, then it is not closed automatically.

**Business rules:** BR-041, BR-043
**Permissions / tenant scope:** assignee, admin, owner; own organization.
**Dependencies:** US-043
**Open questions:** none

### US-047: Staff view ticket history
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-08, PRD §6.3 AC, §6.4 step 7
- **Story:** As an agent, I want a reliable history of status and assignment changes so that I do not lose context.

**Acceptance criteria**
1. Given a status or assignment change (including taking, reassignment, unassignment on deactivation, and reopen), when staff open the ticket history, then an entry shows actor, time, event type, old value and new value in chronological order.
1a. [DEC-105] Given staff change a ticket's priority or category, when staff open the ticket history, then an entry shows actor, time, event type (priority change or category change), old value and new value in chronological order.
2. Given a customer opens the ticket, when the history is shown, then it contains only what BR-049 allows (public replies, status and status changes) and no assignment, priority, category or internal events.
3. Given any user, when they try to edit or delete a history entry through the API, then it is rejected.
4. Given a ticket of another organization, when its history is requested, then it is rejected as not found.

**Business rules:** BR-049
**Permissions / tenant scope:** staff with access to the ticket; customer limited view; own organization.
**Dependencies:** US-041, US-042, US-043
**Open questions:** none

### US-048: Staff see the conversation that led to a ticket
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-10, Q-057, PRD §6.3 step 5, §3.2 Persona B
- **Story:** As an agent, I want to read the AI conversation behind a ticket so that the customer does not need to repeat themselves.

**Acceptance criteria**
1. Given a ticket created by escalation, when staff with access to the ticket open it, then the linked conversation with the customer's messages and the assistant's replies is shown.
2. Given a ticket created directly, when staff open it, then no conversation link is shown and no error occurs.
3. Given staff without access to the ticket, when they request the linked conversation, then it is rejected.
4. Given a conversation that never became a ticket, when staff request it, then it is not readable by staff; no staff test chat exists in the MVP (Q-057).

**Business rules:** BR-063, BR-075
**Permissions / tenant scope:** staff with access to the ticket; own organization.
**Dependencies:** US-024
**Open questions:** none

---
## Epic E7 — Messaging

### US-049: Staff send a public reply
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-06, MSG-01, MSG-02, Q-053, Q-054, PRD §6.4 step 5
- **Story:** As an agent, I want to reply to the customer on the ticket so that the customer gets an answer.

**Acceptance criteria**
1. Given the assignee or an admin or owner, when they post a public reply on a ticket in a status that accepts messages, then it is stored as public with author and time and is visible to the customer. Admins and owners may reply on any ticket of the organization, assigned or not.
2. Given an empty message, when it is submitted, then nothing is stored.
3. Given the reply is stored, when the customer's notifications are listed, then a notification exists (US-055).
4. Given a ticket of another organization, when an agent posts, then it is rejected as not found.
5. Given the ticket is `resolved` or `closed`, when a public reply is attempted by anyone, then it is rejected; on `resolved` the customer reopens first (Q-053).
6. Given an agent who has not taken an unassigned ticket, when they try to reply, then it is rejected; the agent takes it first (Q-054).
7. [DEC-061] Given a reply longer than 10,000 characters, when it is submitted, then it is rejected naming the limit and nothing is stored (BR-162).
8. [DEC-106] Given a ticket whose customer's account is inactive, when staff with access (agents included) open the composer, then a staff-only notice says the customer's account is inactive and they will not see replies until it is reactivated, and a public reply is still accepted as in AC1.
9. [DEC-106] Given the same ticket, when the customer, or staff without access to the ticket, request it, then the inactive state is not returned to them; it also does not appear in lists or queues (BR-167).

**Business rules:** BR-054, BR-060, BR-061, BR-162, BR-167
**Permissions / tenant scope:** staff with access to the ticket; own organization.
**Dependencies:** US-042
**Open questions:** none

### US-050: Customer replies on their ticket
- **Persona:** customer
- **Priority:** P0
- **Source:** MSG-01, Q-052, Q-053, PRD §6.4 step 8, NOT-06
- **Story:** As a customer, I want to reply on my ticket so that I can give more information.

**Acceptance criteria**
1. Given the customer's own ticket in a status that accepts messages, when they post a reply, then it is stored as public and is visible to staff with access to the ticket.
2. Given another customer's ticket or a ticket of another organization, when the customer posts, then it is rejected as not found.
3. Given the customer's reply is stored, when the status was `waiting_for_customer`, then the status changes to `in_progress` (T-04, system) and a history entry is recorded; in any other status the status is unchanged.
4. Given a request that marks the customer's message as internal, when it is submitted, then it is rejected or stored as public.
5. Given the ticket is `resolved` or `closed`, when the customer tries to reply, then it is rejected; on `resolved` the customer reopens first (US-045, Q-053).
6. Given the reply is stored, when the ticket has an assignee, then the assignee is notified (US-056).
7. [DEC-061] Given an empty reply or one longer than 10,000 characters, when it is submitted, then it is rejected naming the limit, nothing is stored and the status does not change (BR-162).

**Business rules:** BR-054, BR-062, BR-162
**Permissions / tenant scope:** customer, own tickets only.
**Dependencies:** US-034
**Open questions:** none

### US-051: Staff add internal notes
- **Persona:** agent
- **Priority:** P0
- **Source:** TKT-07, MSG-02, Q-053, Q-054, PRD §8.5
- **Story:** As an agent, I want to add private notes on a ticket so that colleagues have context the customer should not see.

**Acceptance criteria**
1. Given staff with access to the ticket, when they add an internal note, then it is stored as internal and is visible only to staff with access to that ticket.
2. Given a customer, when they try to add an internal note or set internal visibility, then it is rejected.
3. Given an internal note is added, when the customer's notifications and activity are checked, then nothing is created for it.
4. Given the message composer, when it is displayed, then the choice between public reply and internal note is explicit and internal notes are visibly marked.
5. Given an agent who cannot see the ticket (assigned to another agent), or who has not taken an unassigned ticket, when they try to add a note, then it is rejected.
6. Given a ticket in `resolved`, when staff with access add an internal note, then it is stored. Given a ticket in `closed`, when anyone tries to add a note, then it is rejected (Q-053).
7. [DEC-061] Given a note that is empty or longer than 10,000 characters, when it is submitted, then it is rejected naming the limit and nothing is stored (BR-162).

**Business rules:** BR-054, BR-060, BR-062, BR-162
**Permissions / tenant scope:** staff with access to the ticket; own organization.
**Dependencies:** US-042
**Open questions:** none

### US-052: Customer never sees internal notes
- **Persona:** customer
- **Priority:** P0
- **Source:** MSG-04, PRD §5.3, §17.3
- **Story:** As a customer, I want only public messages shown to me so that staff can discuss privately.

**Acceptance criteria**
1. Given a ticket with an internal note, when the customer requests the ticket's messages through any customer-facing API, then the note is absent from the body, from counts and from pagination totals.
2. Given the customer requests ticket details, history, notifications or search, when the responses are inspected, then none contains text from the note, and searching for words that occur only in the note returns nothing.
3. Given the identifier of an internal note, when the customer requests it directly, then it is rejected as not found.
4. Given the same ticket, when staff with access request the messages, then the note is shown.

**Business rules:** BR-060
**Permissions / tenant scope:** customer, own tickets only.
**Dependencies:** US-051
**Open questions:** none

### US-053: Message history is paginated
- **Persona:** agent
- **Priority:** P0
- **Source:** MSG-03, PRD §15.3
- **Story:** As an agent, I want long message histories to load page by page so that tickets stay responsive.

**Acceptance criteria**
1. Given more messages than one page, when pages are requested in turn, then messages appear in a stable chronological order with no duplicates and no omissions.
2. Given a page size above the allowed maximum, when it is requested, then it is rejected or limited to the maximum.
3. Given a customer, when they page through the history, then only public messages are counted and returned.
4. Given conversation messages (AI chat), when they are paged, then the same rules apply.

**Business rules:** BR-061
**Permissions / tenant scope:** every role within its visibility; own organization.
**Dependencies:** US-049, US-050
**Open questions:** page size and maximum are placeholders (Q-034).

---
## Epic E8 — Notifications

### US-054: Assignee is notified of a new assignment
- **Persona:** agent
- **Priority:** P0
- **Source:** NOT-01, Q-052
- **Story:** As a staff member, I want to be notified when a ticket is assigned to me by someone else so that I act on it.

**Acceptance criteria**
1. Given an admin or owner assigns or reassigns a ticket to staff member X, when X opens their notifications, then X has a notification with the ticket reference and a link to the ticket.
2. Given an agent takes a ticket themselves, when they check notifications, then no notification is created for that self-assignment.
3. Given the notification, when anyone other than X requests it, then it is rejected as not found.
4. Given the notification text, when inspected, then it contains no internal-note content.

**Business rules:** BR-090, BR-091
**Permissions / tenant scope:** recipient only; own organization.
**Dependencies:** US-041
**Open questions:** none

### US-055: Customer is notified of a public reply
- **Persona:** customer
- **Priority:** P0
- **Source:** NOT-02
- **Story:** As a customer, I want to be told in the app when staff reply so that I come back to read it.

**Acceptance criteria**
1. Given staff post a public reply, when the ticket's customer opens notifications, then a notification for that ticket exists.
2. Given staff post an internal note, when the customer's notifications are checked, then none exists for it.
3. Given only the status changes, when the customer's notifications are checked, then none exists for the status change.
4. Given another customer, when they request that notification, then it is rejected as not found.

**Business rules:** BR-090, BR-091
**Permissions / tenant scope:** customer, own notifications.
**Dependencies:** US-049
**Open questions:** none

### US-056: Assignee is notified when the customer replies
- **Persona:** agent
- **Priority:** P0
- **Source:** NOT-06, Q-031, Q-052, PRD §6.4 step 8
- **Story:** As an agent, I want to be told when my customer replies so that I respond quickly.

**Acceptance criteria**
1. Given a ticket assigned to staff member X, when the customer posts a public reply, then X receives a notification for that ticket.
2. Given a ticket with no assignee, when the customer posts a reply, then no assignee notification is created (accepted gap, Q-052).
3. Given the notification, when anyone other than the assignee requests it, then it is rejected as not found.

**Business rules:** BR-090, BR-091
**Permissions / tenant scope:** assignee only; own organization.
**Dependencies:** US-050
**Open questions:** none

### US-057: Admins, owners and agents are notified of a new unassigned ticket
- **Persona:** agent
- **Priority:** P0
- **Source:** NOT-07, Q-025, Q-031, Q-052, PRD §6.3 step 4
- **Story:** As an admin, owner or agent, I want to be told when a new ticket enters the unassigned queue so that it gets picked up.

**Acceptance criteria**
1. Given a new unassigned ticket (created by a customer, by escalation, or by staff), when it is created, then every active owner, admin and agent of that organization receives a notification with the ticket reference.
2. Given inactive members of the organization and members of other organizations, when the ticket is created, then none of them receives a notification.
3. Given a recipient who is offline, when they next log in, then the notification is still available.
4. Given a staff member who creates the ticket (US-035), when the notifications are computed, then the creator is not notified of their own ticket (Q-052).
5. Given a ticket that returns to unassigned (T-08), or a reopened ticket that goes to `open` (T-07), when it happens, then no new-ticket (NOT-07) notification is created; the separate NOT-08 notification applies instead (US-070, DEC-034).

**Business rules:** BR-090, BR-091
**Permissions / tenant scope:** active staff recipients of the same organization.
**Dependencies:** US-034, US-024, US-035
**Open questions:** none

### US-070: Staff are notified when a ticket returns to the unassigned queue
- **Persona:** agent
- **Priority:** P0
- **Source:** NOT-08 (new, DEC-034), Q-037, Q-052, DEC-033, DEC-034
- **Story:** As an owner, admin or agent, I want to be told in the app when a ticket returns to the unassigned queue so that it does not sit there unnoticed.

**Acceptance criteria**
1. [DEC-034] Given a ticket in `resolved` whose previous assignee is inactive or unavailable (or none is recorded), when it is reopened and moves to `open` unassigned (T-07), then every active owner, admin and agent of the organization receives a NOT-08 notification with the ticket reference and a link to the ticket.
2. [DEC-034] Given staff member X is the assignee of tickets in `assigned`, `in_progress` or `waiting_for_customer`, when X is deactivated and those tickets return to `open` unassigned (T-08), then every active owner, admin and agent of the organization receives one NOT-08 notification for each such ticket; X, being inactive, receives none.
3. Given a reopen where the previous assignee is still an active staff member (ticket moves to `in_progress`, assigned), when it happens, then no NOT-08 is created.
4. Given inactive members, customers and members of other organizations, when a ticket returns to the unassigned queue, then none of them receives a notification.
5. Given a recipient who is offline, when they next log in, then the notification is still available.
6. Given a ticket that returns to the unassigned queue, when notifications are inspected, then NOT-08 exists and the new-ticket NOT-07 does not (they are separate triggers, US-057 AC5).
7. Given the notification, when its text is inspected, then it contains no internal-note content, and when anyone other than its recipient requests it, then it is rejected as not found (BR-060, BR-091).

**Business rules:** BR-090, BR-091, BR-093
**Permissions / tenant scope:** active staff recipients of the same organization.
**Dependencies:** US-015, US-045
**Open questions:** none

### US-058: Users view and mark notifications as read
- **Persona:** all users
- **Priority:** P0
- **Source:** NOT-03, PRD §8.2, §8.3
- **Story:** As a user, I want to see my notifications and mark them read so that I can track what needs attention.

**Acceptance criteria**
1. Given a user with notifications, when they open the list, then their own notifications for the active organization are shown newest first, unread ones flagged, paginated.
2. Given an unread notification, when the user marks it read, then it is stored as read and the unread count falls.
3. Given another user's notification or one of another organization, when the identifier is requested or marked, then it is rejected as not found.
4. Given a user with more than one membership, when the list is requested, then only the active organization's notifications are returned.
5. [DEC-114, Q-092] Given a staff user or a customer on the full notifications page (N01), when they choose "Mark all as read", then all of their own unread notifications in the active organization are stored as read and the unread count becomes zero; notifications of other users and of other organizations are never changed (BR-170).
6. [DEC-114, Q-092] Given the bell dropdown, when it is opened, then it offers only per-item mark read (AC2) and no "Mark all as read" action; the bulk action exists only on N01.
7. [DEC-114, Q-092] Given a user with no unread notifications, when "Mark all as read" is chosen, then nothing changes and no error is shown.

**Business rules:** BR-092, BR-091, BR-170
**Permissions / tenant scope:** recipient only; active organization.
**Dependencies:** US-054, US-055, US-056, US-057, US-070
**Open questions:** none

---
## Epic E9 — Analytics and Feedback

### US-059: Customer rates a resolved ticket
- **Persona:** customer
- **Priority:** P0
- **Source:** CUST-07, Q-010, Q-030
- **Story:** As a customer, I want to rate my support experience so that the company knows how it did.

**Acceptance criteria**
1. Given the customer's own ticket in `resolved`, when they submit a rating of 1 to 5 stars and optionally a comment, then it is stored against that ticket and customer.
2. Given a ticket that is not `resolved` (including `closed`), when a rating is submitted, then it is rejected.
3. Given a rating already exists for the ticket, when another is submitted, then it is rejected (one rating per ticket).
4. Given another customer's ticket, when a rating is submitted, then it is rejected as not found.
5. Given the ticket is reopened later, when the ticket is viewed, then the earlier rating is kept and no second rating is stored for the ticket.
6. Given a value that is not an integer from 1 to 5, when it is submitted, then it is rejected.
7. Given the MVP application, when its screens and APIs are inspected, then no screen shows individual comments to owners, admins or agents; comments are stored with the rating only (Q-030).
8. [DEC-061] Given a comment longer than 2,000 characters, when the rating is submitted, then it is rejected naming the limit and no rating is stored (BR-162).

**Business rules:** BR-100, BR-162
**Permissions / tenant scope:** ticket's customer; own organization.
**Dependencies:** US-043
**Open questions:** none

### US-060: Admin sees ticket counts on the dashboard
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ANA-01, Q-029
- **Story:** As an owner or admin, I want to see total, open, in-progress and resolved ticket counts so that I understand the workload.

**Acceptance criteria**
1. Given an owner or admin, when they open the dashboard, then they see the total, open backlog, in-progress and resolved counts of their organization, all-time.
2. Given a known set of tickets across statuses, when the counts are shown, then each equals the number of tickets in the bucket defined in BR-110.
3. Given tickets in `closed`, when the counts are shown, then they are shown separately and are not counted as open backlog.
4. Given a ticket is reopened, when the dashboard reloads, then the resolved count falls by one and the ticket is counted in the bucket of its new status (open backlog, and in-progress if it is `in_progress`).
5. Given an agent or customer, when they request the dashboard metrics, then it is rejected as forbidden.
6. Given tickets of other organizations, when counts are computed, then they are never included.

**Business rules:** BR-110
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-043, US-045
**Open questions:** none

### US-061: Admin sees AI-resolved versus human-escalated counts
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ANA-05, Q-011, Q-015, Q-028, PRD §7.9
- **Story:** As an owner or admin, I want to see how many conversations the AI resolved and how many went to humans so that I can judge whether the AI helps.

**Acceptance criteria**
1. Given an owner or admin, when they open the dashboard, then the AI-resolved and human-escalated conversation counts for their organization are shown.
2. Given a conversation with an AI reply but no customer confirmation and no ticket, when the counts are computed, then it is not counted as AI-resolved.
3. Given a conversation confirmed by the customer with no ticket, when the counts are computed, then it counts as AI-resolved.
4. Given a conversation with a ticket created by escalation, when the counts are computed, then it counts as human-escalated and never as AI-resolved.
5. Given conversations with no AI reply, when the counts are computed, then they are excluded from the AI-resolved measure.
6. Given other organizations' conversations, when counts are computed, then they are never included.
7. Given an agent or customer, when they request these counts, then it is rejected as forbidden.

**Business rules:** BR-076, BR-111
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-025, US-024
**Open questions:** none ("AI-assisted" naming: ASM-011).

### US-062: Admin sees a customer satisfaction chart
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** ANA-06, Q-048, Q-030
- **Story:** As an owner or admin, I want a basic chart of customer ratings so that I can see satisfaction.

**Acceptance criteria**
1. Given submitted ratings (1 to 5 stars), when an owner or admin opens the dashboard, then a chart shows the ratings and the number of ratings for their organization.
2. Given no ratings yet, when the dashboard is opened, then an empty state is shown with no error.
3. Given ratings of other organizations, when the chart is computed, then they are never included.
4. Given an agent or customer, when they request the chart data, then it is rejected as forbidden.

**Business rules:** BR-112
**Permissions / tenant scope:** owner/admin; own organization.
**Dependencies:** US-059
**Open questions:** none

---
## Epic E10 — Audit

### US-063: Ticket status and assignment changes are recorded
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** AUD-01, TKT-08, Q-038
- **Story:** As an owner, I want every ticket status and assignment change recorded so that actions are accountable.

**Acceptance criteria**
1. Given an accepted status change (including reopen), when the audit records are inspected, then one record exists with organization, actor, action, resource, old and new values and time.
2. Given an assignment, self-assignment, reassignment, or unassignment (including the system unassignment on deactivation of the assignee), when the audit records are inspected, then one record exists for each.
3. Given a rejected change, when the audit records are inspected, then no record exists for it.
4. Given the MVP, when the application is inspected, then there is no audit viewer, and no API lets a tenant user edit or delete audit records.
5. Given organization A's records, when a user of organization B requests audit data, then none is returned.

**Business rules:** BR-049, BR-120
**Permissions / tenant scope:** system record under the actor's organization; no read screen in the MVP.
**Dependencies:** US-041, US-042, US-043
**Open questions:** none

### US-064: Membership and role changes are recorded
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** AUD-02, Q-038
- **Story:** As an owner, I want membership and role changes recorded so that access changes are accountable.

**Acceptance criteria**
1. Given an agent account creation, invite re-issue or revocation, invite redemption (after email verification) or acceptance, role change, invitee activation, reactivation or deactivation, when the audit records are inspected, then one record exists for each with actor and time.
2. Given a customer registers (new account) and a membership is created, or a holder joins a workspace (US-067), when the audit records are inspected, then a membership record exists.
3. Given the MVP, when the application is inspected, then there is no audit viewer, and no API lets a tenant user edit or delete these records.
4. Given organization A's records, when a user of organization B requests them, then none are returned.

**Business rules:** BR-120
**Permissions / tenant scope:** system record under the organization; no read screen.
**Dependencies:** US-012, US-014, US-015, US-016, US-018, US-067, US-068
**Open questions:** none

---
## Epic E11 — Platform and Cross-cutting

### US-065: No data crosses tenants
- **Persona:** owner/admin
- **Priority:** P0
- **Source:** PRD §5.3, §5.4, §17.3, §16.2 (two organizations cannot see each other's data)
- **Story:** As an owner, I want to be sure other companies can never see my data so that I can trust the platform.

**Acceptance criteria**
1. Given organizations A and B each with members, tickets, messages, conversations, articles, categories, notifications, ratings and invite links, when a member of A requests any of B's resources by identifier, then the request is rejected the same way as a request for a resource that does not exist, for every resource type, and no data is leaked.
2. Given a member of A sends B's organization identifier in the path, body or query, when the request is processed, then the tenant is taken from A's verified membership and the request is rejected.
3. Given a member of A with an inactive membership, when any request is made, then it is rejected.
4. Given list, search and count endpoints, when called by A's members, then results and counts include only A's data.
5. Given a customer registered only in A, when they request B's portal data, then access is denied.
6. Given A's customer asks the assistant a question, when it answers, then nothing from B's knowledge or conversations is used.
7. Given a password reset, an invite redemption or acceptance, or a join, when it completes, then no membership of any other organization is created or changed, and no credential of an existing account is created or changed except by the reset itself.
8. [DEC-024] Given any invitation, registration or join, when it is attempted by a direct API call or a direct data-layer attempt that bypasses the UI, then it cannot create a membership in an organization other than the verified one, cannot activate a membership without the holder's authentication, and cannot create or overwrite a credential of an existing account (BR-145, NFR-080 to NFR-084).
9. [DEC-024] Given knowledge of an email address only, when any association of that email's account with an organization is attempted, then it is rejected (BR-141).
10. [DEC-024] Given invitation tokens and verification codes, when they are inspected, then none is stored in a recoverable form, and no token or invitation of organization A can be redeemed, listed, re-issued or revoked by organization B (BR-150, BR-157).

**Business rules:** BR-001, BR-002, BR-003, BR-004, BR-008, BR-026, BR-140, BR-141, BR-143, BR-145, BR-150, BR-157
**Permissions / tenant scope:** all roles; the whole API.
**Dependencies:** all stories that touch tenant-owned resources; US-067, US-068.
**Open questions:** none. AC8 to AC10 are non-negotiable (DEC-024, DEC-028).

### US-066: Platform operator is separate from tenant roles
- **Persona:** platform operator
- **Priority:** P0
- **Source:** PRD §3.2 Persona D, §5.2, §5.3, §5.4 item 7, Q-018, §18 Milestone 1 (health endpoint)
- **Story:** As the platform operator, I want my role kept separate from tenant roles and without access to tenant content so that operations never expose customer data.

**Acceptance criteria**
1. Given the MVP application, when its screens are inspected, then no platform-operator screen exists.
2. Given any tenant role (owner, admin, agent, customer), when its permissions are inspected, then none grants a platform-level capability.
3. Given an identity that holds no tenant membership, when it calls any tenant-scoped API, then the request is rejected.
4. Given the service health endpoint, when it is called, then it returns the service status and no tenant-owned data.
5. Given platform-level data and tenant-owned data, when the schema and APIs are inspected, then they are kept separate.

**Business rules:** BR-009
**Permissions / tenant scope:** platform operator has no tenant role in the MVP.
**Dependencies:** none
**Open questions:** none (operator authentication is not defined in the PRD; no operator UI exists in the MVP, Q-018).

## Assumptions (ASM-IDs)
ASM-006, ASM-007, ASM-008, ASM-010, ASM-011, ASM-012, ASM-013, ASM-016, ASM-017 (confirmed, DEC-034), ASM-018 (confirmed, DEC-034).

## Risks (RSK-IDs)
RSK-001, RSK-002, RSK-003, RSK-015, RSK-018, RSK-019, RSK-021, RSK-023, RSK-024, RSK-025, RSK-026, RSK-027.

## Open questions (Q-IDs)
Open, all Phase 3 or later: Q-007 (Phase 3), Q-033, Q-034 (including the final registration and join rate-limit values and the NFR-107 code values, set by the Architect, DEC-034), Q-040 (Phase 4). Answered by DEC-030 to DEC-034: all others cited in earlier versions, including Q-050, Q-051, Q-058 and Q-060.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 1.8 | 2026-12-26 | Post-approval change (CHG-014), status stays Approved: DEC-036 owner authority. US-021 AC9 (deleted cited article shown as "Source no longer available", DEC-118, DEC-126, BR-171). US-037 AC6 (customer list time and order use last customer-visible activity, DEC-140, BR-172). No new story. | Business Analyst |
| 1.7 | 2026-12-26 | Post-approval change (CHG-012), status stays Approved. User decision DEC-110 (Q-086, Q-087): US-013 AC6-9 (member search and status filter), US-029 AC5-7 (restore archived article as draft), new US-071 (article search and status filter). DEC-111 (BA, DEC-036): US-003 AC2a (step 2 counts role agent only, Q-088), US-012 AC17 (no remove for pending invitation, Q-090). Now 71 stories. User decision DEC-114 (Q-092): US-058 AC5-7 ("Mark all as read" on N01 only, not in the bell dropdown). | Business Analyst |
| 1.6 | 2026-12-26 | Post-approval change (CHG-011), status stays Approved: DEC-036 owner authority applying user decision DEC-106 (Q-085). US-049 AC8-9 added (staff-only inactive-customer notice; state visible only to staff with access on that ticket). No new story. | Business Analyst |
| 1.5 | 2026-12-26 | Post-approval change (CHG-010), status stays Approved: DEC-036 owner authority. DEC-105 (Q-084): US-047 new AC1a (priority and category changes in staff history) and AC2 extended (not shown to customers). User decision DEC-104 (Q-082, Q-083): US-035 AC7-11 added (exact-email lookup, name confirmation, generic failure, throttle and audit, name and email visible to staff). No new story. | Business Analyst |
| 1.4 | 2026-12-26 | Post-approval change (CHG-009), status stays Approved: DEC-036 owner authority, DEC-092. US-004 AC4 reworded (inactive-only staff see the neutral no-workspace state); US-017 AC6-7 (staff at own portal, staff of another org); US-067 AC14. No new story. | Business Analyst |
| 1.3 | 2026-12-26 | Post-approval change (CHG-008), status stays Approved: DEC-036 owner authority applying user decision DEC-073 (Q-049, Q-059, Q-066 decided; Q-046 no longer on hold). All [HOLD-049], "if more than one membership exists", Outcome A/B and Q-049/Q-059 open markers removed or resolved (US-004, 008, 009, 014, 015, 016, 017, 018, 019, 058, 065, 067, 068). New AC: US-004 AC7-8 (staff workspace chooser), US-002 AC8 (existing account creates a company). Still 70 stories. | Business Analyst |
| 1.2 | 2026-12-26 | DEC-071 (confirms ASM-021, ASM-023): US-029 AC1 and US-031 AC2/AC4 clarified for asynchronous indexing (visible "indexing" state; edited published article not retrievable until re-indexed; re-index failure leaves it not live with error and retry, previous version not restored); new US-031 AC7. CHG-005 | Business Analyst |
| 1.1 | 2026-12-26 | Post-approval change (Phase 3 feedback, CHG-004), status stays Approved: change approved under DEC-057 (user), DEC-058 and DEC-036 owner authority. DEC-057/DEC-059: US-068 AC2 (verified email required) and new AC10-14 (unverified account must verify by code, squatting scenario blocked, reset recovery, direct API and data-layer attempts rejected); US-007 AC1f, AC5 reworded (a code is no longer "never sent" for an existing account; it is sent after login if the email is unverified); US-009 AC7, US-001 AC9-10, US-012 AC1, AC6, AC14, US-018 AC13, US-010 AC4 (flag set only by code or reset). DEC-060 (F-10): US-012 AC15-16, US-068 AC15-16, US-013 AC5, US-007 AC1g. DEC-061 (F-17): field-limit criteria US-001 AC11, US-002 AC7, US-010 AC9, US-011 AC5, US-012 AC16, US-018 AC14, US-021 AC8, US-024 AC8, US-028 AC7, US-034 AC8, US-035 AC6, US-049 AC7, US-050 AC7, US-051 AC7, US-059 AC8, US-069 AC9. Still 70 stories. | Business Analyst |
| 1.0 | 2026-12-26 | Approved by the user (DEC-035), applying DEC-034. US-001 AC4/AC8, US-018 AC3/AC12, US-067 AC7/AC13 (rate-limit values deferred to the Architect as proposed starting values; new anti-lockout criteria BR-158, NFR-108). US-069 AC4/AC5 decided (Q-060). ASM-017 and ASM-018 confirmed (US-014, US-028). US-024 AC4 category on escalation confirmed. Silent requeue rejected: new NOT-08 and new US-070; US-015 AC2, US-045 AC1a/AC7, US-057 AC5 updated. Now 70 stories. | Business Analyst |
| 1.0-rc | 2026-12-25 | Final pass before the Phase 2 gate. DEC-030: all answers applied; "[BA-P]" and "pending Q-xxx" markers removed where answered. New US-069 (category management, Q-027), US-002 AC6 (seed categories), category required and default priority `medium` (US-024, 034, 035, 044), US-003 AC3-4, US-010 rewritten (name and password change, Q-055), US-011 AC4 (workspace name immutable), US-002 AC4 (3 to 40 chars), US-014 and US-015 (owner/admin split, Q-025), US-020, 024, 025 (Q-028), US-027 (Q-035), US-028 to 032 (Q-036), US-036 (Q-017), US-049 to 051 (Q-053, Q-054), US-057 (Q-052), US-059 and US-062 (Q-030 base only). DEC-031/Q-058: US-007 rewritten with the email verification code (new AC1c to AC1e), US-012 AC1. DEC-032: US-012 AC13, US-018 AC11, US-067 AC1. DEC-033: US-041 to US-047 (T-07 reopen is an action, T-08 system only, agents cannot release, six statuses). US-067 AC7 and AC8 no longer tagged for confirmation (covered by DEC-029 and AUD-02). | Business Analyst |
| 0.3 | 2026-12-25 | DEC-029: US-001 AC4, AC7; US-018 AC3, AC9, AC10; US-067 AC7, AC10 to AC12; US-007 AC5; US-068 AC1 (rate limiting by IP and account/email, generic responses, no detail exposure, monitoring, documented limitation; BR-151 to BR-155, NFR-103 to NFR-106). N-01: US-015 AC4 and new AC4a (reactivation never applies to a pending invitation); US-064 AC1 audit wording. N-02: US-007 AC1a scoped to the new-email case and reconciled with AC5 and US-068 AC1. N-03: BA-derived items on US-067 (AC7 rate limit, AC8 audit) tagged. | Business Analyst |
| 0.2 | 2026-12-25 | Response to PM review: F-01 (US-001 AC5-6, US-017 AC5, US-018 AC6-9 rewritten as invariants, existing email creates nothing); F-02 (US-007 AC5 no password for existing account); F-03 (US-012 AC7-9, re-issue only for pending); F-04 (pending membership inert, US-006 AC6, US-007 AC8, US-012 AC6, new US-068; DEC-028 requirements US-007 AC1/1a/1b, US-012 AC1/12; Q-058 flagged); F-05 (negative ACs in US-007, 012, 017, 018, 019, 065, new BR/NFR cites); F-06 (new US-067 "Join this workspace", US-019 AC2, US-017 AC4); F-09 (US-008 AC4 flagged BA-P); F-12 (HOLD-049 on US-009 AC5, US-014 AC5, US-015 AC6, US-016 AC6); F-08 consistency (US-054 AC2 unchanged, BR-090 fixed); F-15 (US-030 AC4 aligned to PRD "where possible"). Added US-067, US-068 (68 stories). | Business Analyst |
| 0.1 | 2026-12-25 | Initial draft | Business Analyst |
