---
title: "ADR-021: Agent invitation redemption and the verified-email flag (DEC-057)"
owner: Solution Architect
status: Accepted — DEC-073 (DEC-063 implements user decision DEC-057; Q-072 approved). Function self-validation additions (DEC-075) await the user's acknowledgement
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (Phase 3 review and re-review)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [DEC-073, DEC-075, DEC-024, DEC-025, DEC-028, DEC-030, DEC-031, DEC-052, DEC-057, DEC-059 (BA), DEC-060 (BA), DEC-063, BR-159, BR-160, BR-161, NFR-109, P-71, US-001 AC9-10, US-012 AC14-16, US-068 AC10-16, BR-020, BR-024, BR-140..150, BR-157, NFR-086, NFR-094, NFR-107, US-001, US-007, US-008, US-012, US-068, RSK-026, RSK-032, RSK-033, TL review F-01, ADR-013, ADR-016]
---

# ADR-021: Agent invitation redemption and the verified-email flag

## Context
Tech Lead review F-01: owner signup has no email verification (BR-020), and an existing account accepted an invitation just by logging in (BR-024, US-068). Anyone holding the link could sign up with the invited email, log in, and accept, which bypasses DEC-028. The user decided (DEC-057) to add a verified-email flag: it is set only by a successful invitation verification code or a successful password reset; an existing account may accept an invitation only if its email is verified, otherwise it must first verify with a code sent to that email; enforced at API and DB layers. The BA has written this into requirements v1.1 (DEC-059: BR-159, NFR-109, P-71, US-001 AC9–10, US-012 AC14, US-068 AC10–14) and decided the related F-10 detail (DEC-060: BR-160, BR-161). This ADR implements both; it does not change them.

## Decision
1. **Column:** `users.email_verified_at timestamptz NULL`. Not writable by `supportai_app` or `supportai_worker` (no UPDATE grant). Set only by these definer functions (ADR-013, tenant-isolation.md §3.4):
   - `complete_invited_signup(raw_token, name, hash)`: new-account path, after the code was verified → `now()`.
   - `verify_account_email(raw_token, code_hmac)`: existing-account path, DEC-057 "verify first" step → `now()`.
   - `reset_password(raw_token, new_hash)`: a redeemed reset token proves inbox control → `coalesce(email_verified_at, now())`.
   Owner signup, customer registration, join, login, profile edits and every admin action leave it untouched (BR-159). No function clears it, and no API reads, sets or clears it (NFR-109): it is not part of any response schema. Emails cannot change in the MVP (BR-030), so the flag never needs clearing.
2. **New-account path** (unchanged in substance): link → `find_invitation` says `new_account` → invitee asks for a code → worker job calls `issue_invitation_code` and emails the code to `invited_email` only → invitee enters it → `verify_invitation_code` → invitee sets name and password → `complete_invited_signup` creates the account (verified) and activates the membership.
3. **Existing-account path** (DEC-057):
   1. Link → `find_invitation` says `existing_account` → the holder logs in as that email (or uses password reset if they do not know the password; reset also sets the flag and revokes every other session, which ends a squatter's sessions).
   2. If the logged-in account's `email_verified_at` is NULL, the UI asks them to verify: a code is sent to `invited_email` (same job and DEC-052 limits), and the **logged-in** holder enters it → `verify_account_email`. The function requires the session user's email to equal `invited_email`, so the code is bound to the account being verified.
   3. `accept_invitation(raw_token)` requires the session user's email = `invited_email` **and** `email_verified_at IS NOT NULL`. It never touches the credential (BR-140, DEC-024(1)).
   Why the code is entered inside the session: a squatter who set the password can log in but cannot read the invited inbox, and the real holder cannot log in without the squatter's password until they reset it (which takes the account back). Entering the code outside a session would let the real holder verify an account whose password the squatter still knows.
4. **Same-org membership conflicts (DEC-060, BR-160):**
   - Creation: the invitation service rejects an `invited_email` that already has any membership (any role, any status, including pending) in the organization. DB backing: a BEFORE INSERT trigger on `memberships` (pending rows) rejects the row when a membership exists in the same org whose user email or pending `invited_email` equals it (the existing partial UNIQUE on pending `invited_email` covers the pending case). The rejection message names only the creator's own organization.
   - Acceptance: `complete_invited_signup` and `accept_invitation` re-check inside the function and refuse if a membership for that account or email appeared in the org after issue; nothing changes and the invitation stays pending until an admin revokes it. `UNIQUE (organization_id, user_id)` is the final backstop. No customer → agent conversion (BR-032).
   - Names (BR-161): `memberships.invited_name` holds the admin-typed name. It is shown only while the membership is pending, seeds `users.name` on a new-email redemption, and is ignored after an existing account accepts (the list shows `users.name`).
5. **Rate limits:** the existing DEC-052 code limits apply to both paths (6 digits, 10 min, 5 attempts, 3 sends per invitation per hour, 10 verify attempts per IP per hour, re-issue resets). `accept_invitation` keeps its DEC-051 limits (10/IP/hour, 5/account/hour).
   Residual (recorded on RSK-033): a squatter, or anyone holding the link and logged in as the invited email, can trigger code emails to the real agent's mailbox. This is bounded by the NFR-107 per-invitation limits (3 sends per hour, no escalation) and is a nuisance, not an access path.
6. **Non-disclosure to the admin (BR-143):** the admin never sees whether the path was new or existing, or whether the account was verified.
7. **Audit:** `invitation_code_sent`, `invitation_code_verified`, `account_email_verified`, `invitation_accepted` (AUD-02); failed codes go to `security_events`.
8. **Function self-validation (DEC-073(3), DEC-075):** each invitation function checks its own preconditions. It does not rely on the API route that normally calls it:
   - `verify_invitation_code` accepts only `new_account` codes, and `verify_account_email` accepts only `existing_account` codes;
   - `accept_invitation`, `complete_invited_signup` and `verify_account_email` refuse revoked, superseded, consumed or expired invitations and non-pending memberships;
   - the session-trusting functions (`verify_account_email`, `accept_invitation`) require a live `auth_sessions` row for the current user (`app_current_session()`);
   - `issue_invitation_code` works out the purpose itself and returns `invited_email`. The worker sends the code only to that returned address, never to an address from the job payload.

   Full contract V1–V6: tenant-isolation.md §3.4.

## Alternatives considered
| Option | Pros | Cons | Why not chosen |
|---|---|---|---|
| Always send the code on the existing-account path | Simplest | User chose the verified-flag option (DEC-057) | User decision |
| Accept the residual for the demo | No work | Leaves DEC-028 bypassable | User decision |
| Verify by code without requiring the session | Fewer steps | A squatter keeps a password on a now-verified account (see Decision 3) | Security |
| Separate `email_verifications` table | Audit trail per verification | More schema; audit_logs already records it | Simplicity |

## Consequences
- Requirements v1.1 (BA, DEC-059/DEC-060) already carry the rules; this ADR is aligned with BR-159, BR-160, BR-161, NFR-109 and P-71 and does not change requirements.
- UX (Phase 4): an extra "verify your email" step on the existing-account path, shown only when the account is unverified.
- RSK-033 is mitigated in the design. RSK-032(b) (squatting an unregistered email) remains for customer/owner flows, recoverable through reset.

## Verification
API and data-layer tests (tenant-isolation.md §5.2–5.3): the F-01 squatting scenario fails at accept; after `verify_account_email` by the logged-in holder with the right code, accept succeeds; reset sets the flag and revokes the squatter's sessions; `UPDATE users SET email_verified_at` as `supportai_app` is denied; `accept_invitation` on an unverified account is refused even when called directly; the code cannot be read from any table by `supportai_app`; no API response contains the flag; invitation creation for an email with any same-org membership is rejected; acceptance after a same-org customer membership appeared is rejected; member list shows `invited_name` while pending and `users.name` after accept (US-068 AC12–16, US-012 AC14–16, US-001 AC9–10). DEC-075 tests: wrong-purpose codes refused; revoked, superseded or expired invitation refused by every redeeming function; session-trusting functions refuse without a live session row; the code is sent only to the address returned by `issue_invitation_code`. No external facts used.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial ADR (TL F-01, DEC-057), aligned with requirements v1.1 (BA DEC-059, DEC-060: BR-159..161, NFR-109, P-71) | Solution Architect |
| 1.0 | 2026-12-26 | Accepted per DEC-073; Decision 8 adds function self-validation (code purpose binding, explicit invitation-state checks, session row check, recipient returned by `issue_invitation_code`) per DEC-073(3) / DEC-075 | Solution Architect |
