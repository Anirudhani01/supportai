---
title: Account Model Decision Brief (Q-049, Q-059)
owner: Solution Architect
status: Approved
version: 1.0
last_updated: 2026-12-26
reviewed_by: Tech Lead (Phase 3 reviews)
approved_by: User, 2026-12-26 (DEC-073)
source_refs: [PRD §5.1, §5.4, §12.1, §12.2, Q-046, Q-049, Q-059, Q-024, DEC-019, DEC-022, DEC-023, DEC-024, DEC-025, DEC-027, DEC-028, DEC-029, DEC-030, DEC-031, DEC-032, DEC-033, DEC-036, RSK-021, RSK-023, RSK-024, RSK-026, RSK-027, BR-004, BR-007, BR-008, BR-022, BR-024, BR-025, BR-026, BR-140..BR-146, NFR-026, NFR-091, NFR-098, US-001, US-002, US-004, US-007..US-009, US-014..US-019, US-058, US-065, US-067, US-068, P-02, P-07..P-09, P-65, P-66, ADR-020]
---

# Account Model Decision Brief (Q-049, Q-059)

> **Decided by the user (DEC-073, 2026-12-26):**
> - **Q-049 = option A.** Each person has one global login and a separate membership per company.
> - **Q-059 confirmed.** Per-company passwords are ruled out. Credentials belong to the global account and are never overwritten by another company's administrator.
> - **Q-066 accepted.** Staff with more than one company get a workspace chooser after login. An existing account may create a company. Customers get their workspace from the portal URL, and there is no customer switcher.
>
> The decision is recorded in ADR-020 (Accepted). The analysis below is kept as the rationale. Options B, C and D and §6 are history only.

## 1. The question in plain language
When the same person (same email address) deals with two companies on SupportAI, for example as a customer of Company A and an agent of Company B, should they have:
- **one login** (one email, one password) that holds a membership in each company; or
- **a separate login per company**, each with its own password?

The user's security principle (DEC-022): *an administrator must never be able to reset or change credentials in a way that grants access to another tenant.*

**Q-059** asks whether "separate credentials per company" (Outcome B) is even still possible, because DEC-024(1) says: if an invited email already belongs to an account, **no new password is created** and the existing account is not modified.

## 2. Fixed points: decisions any option must respect
| Decision | What it requires | Notes |
|---|---|---|
| DEC-022 / DEC-023 | No admin-initiated reset; only self-service reset by email; admins can never change another user's credential | Already enforced by design (BR-026, ADR-013 DB guards) in every option |
| DEC-024(1) | Invitation for an existing account never creates or overwrites a password and never modifies the account | The reading of "account" decides Q-059 |
| DEC-024(2) / DEC-025 | Email alone never associates; an existing account joins only after the holder logs in and clicks "Join this workspace" | Assumes accounts exist across companies |
| DEC-027 / DEC-030 (Q-050, Q-051 confirmed) | Existing-email registration creates nothing; invite for an existing account stays inert until the holder logs in and accepts | Same |
| DEC-028 / DEC-030 / DEC-031 | Admin never activates an agent or sets their password; the link alone is not enough; email code to the invited address | Independent of the account model |
| DEC-029 | Enumeration accepted for the demo, with rate limits | Exists *because* of the global-account flows |
| DEC-032 | Customer flow: existing email → log in + Join; no invitations for customers | Assumes a global account |
| DEC-019 (Q-046) | One account may belong to several companies | Confirmed by Q-049 = A (DEC-073) |

## 3. Options

### Option A — Global identity with per-organization memberships (PRD §12.2 as written)
One `users` row per email (one credential). `memberships(organization_id, user_id, role, status)`, at most one per (organization, user). Each request's tenant authority comes from the membership for the target organization (ADR-013).

### Option B — Per-company identities (separate credentials per company)
`users` becomes tenant-owned: unique (organization_id, email). The same person has independent accounts, passwords, lockouts and sessions in each company. Login, reset and invitation always happen in one workspace's context. There is no "Join this workspace" across companies; a person registers separately at each company.

### Option C — Global identity with organization-bound sessions (hardened A)
As A, but every session or token is bound to one organization: working in another company requires a fresh login in that company's context. The credential is still shared, so a reset still affects all companies.

### Option D — Global identity, one membership per account in the MVP (defer multi-company)
The global `users` table is kept (future-proof), but the MVP allows at most one membership per account. Existing-email registration elsewhere creates nothing (as now), and "Join this workspace" or accepting an invitation from a second company is refused with "this account already belongs to a workspace".

## 4. Analysis

### 4.1 Against decisions
| | A | B | C | D |
|---|---|---|---|---|
| DEC-022/023 (no admin credential change) | Met (no admin endpoint exists; DB has no UPDATE path, ADR-013) | Met | Met | Met |
| DEC-024(1) | Met: an existing account is never touched | **Met only under a per-company reading** of "account"; under the global reading it is violated (a second password is created for an email that already has an account) | Met | Met |
| DEC-024(2)/DEC-025 "log in, then Join" | Met naturally | **Moot/contradicted**: there is no cross-company account to log in with; registration at Company B with an email used at A would create a new account, contradicting DEC-032 "existing email creates nothing" under the global reading | Met | **Partly contradicted**: Join with an existing account in another company becomes impossible |
| DEC-027/DEC-030 (Q-050, Q-051) | Met | Must be re-read per company | Met | Q-051 accept path only for accounts without a membership |
| DEC-028/030/031 invitation code | Met | Met | Met | Met |
| DEC-029 enumeration | Accepted risk stays, platform-wide | Reduced: existence is only revealed per company | As A | As A |
| DEC-032 | Met | Contradicted under the global reading | Met | Partly (Join refused) |
| DEC-019 / Q-046 (on hold) | Confirms | Reverses | Confirms | Defers |

### 4.2 Against risks
| Risk | A | B | C | D |
|---|---|---|---|---|
| RSK-021 cross-tenant takeover through admin reset | Neutralized by the decided rule (no admin reset) plus DB guards; residual: a credential compromise affects all companies the person uses | Structurally eliminated | As A; a stolen session is limited to one org | Eliminated in the MVP (only one org per account) |
| RSK-023 invite overwrites an existing password | Eliminated by BR-140 and the DB guard (INSERT-only account creation) | Eliminated across companies; within one company the same rule applies | As A | As A |
| RSK-024 email-only association | Eliminated by Join-after-login | N/A (no association) | As A | Mostly N/A |
| RSK-026 admin impersonation through invite | Eliminated by the email code (DEC-030) | Same | Same | Same |
| RSK-027 enumeration | Accepted (DEC-029) | Smaller scope | As A | As A |
| New: lockout/DoS spill-over | A soft lock (NFR-091) applies in all companies (RSK-030) | Per company | As A | N/A |
| New: user confusion | Low: one password | Higher: several passwords per email; reset must name the workspace | Medium: repeated logins | Medium: "already belongs to a workspace" message |

### 4.3 Against affected stories and rules
| Item | A | B | C | D |
|---|---|---|---|---|
| US-001 owner signup (global account first) | As written | Rewrite: signup and org creation in one step, or signup inside a workspace | As written | As written |
| US-002 / P-02 second org for one account | Needs Q-066(b) | Each org has its own owner account | Needs Q-066(b) | Not allowed |
| US-004 staff with several staff memberships | Needs Q-066(a) (chooser) | N/A (login per workspace) | Login per org | N/A |
| US-007 AC5, US-012 AC6, US-068 (existing account accepts invite) | As written; US-068 AC9 active | US-068 only within one company; a cross-company invite becomes a new account | As written | Accept refused if the account already has a membership; US-068 shrinks |
| US-008/US-009 reset (US-009 AC5) | Reset is account-wide; AC5 active (memberships unchanged) | Reset needs workspace + email; AC5 moot | As A | Single membership |
| US-014/015/016 AC6 (other memberships unaffected) | Active, enforced per membership | Moot | Active | Moot |
| US-017 AC4, US-019 AC2, US-067 Join | As written | US-067 removed; US-018 creates a new account per company | As written | US-067 refused when the account has a membership elsewhere |
| US-058 AC4 notifications per active org | Active (notifications are per membership) | Moot | Active | Moot |
| US-065 AC7 | Active | Active | Active | Active |
| BR-004, BR-007, BR-008, BR-022, BR-024, BR-025, BR-026, BR-140, BR-142 | Keep; Outcome-B text deleted | Major rewrite | Keep | Rewrite BR-008/BR-142 |
| NFR-026, NFR-091 note, NFR-098 note | "Outcome A" notes apply | "Outcome B" notes apply | A notes | A notes |
| Requirement change volume | **None** (stories already written to work for A) | **High**: about 15 stories, about 12 BRs, PRD §5.1/§12.2, reverses DEC-019; needs change-log | Low (UX and session design only) | Medium (US-067, US-068, BR-142) |

### 4.4 Technical comparison
| | A | B | C | D |
|---|---|---|---|---|
| Data model | `users` global; memberships tenant-owned (as drafted) | `users` tenant-owned; sessions and reset tokens per org | As A + `auth_sessions.organization_id` | As A + unique(user_id) on memberships |
| RLS | `users` global (not under the tenant policy); memberships under tenant policy with an own-rows exception | Simpler: everything tenant-owned | As A | As A |
| Login UX | One login, then org from URL/chooser | Login must carry the workspace | Login per org | One login |
| Future (ORG-07 switcher) | Natural | Hard (identity merge) | Possible | Natural (lift the constraint) |

## 5. Recommendation — accepted by the user (DEC-073)
**Q-049: Option A, global identity with per-organization memberships**, with these safeguards:
- **S1.** No credential-changing path except (a) self-service reset by emailed token and (b) own change with the current password. Enforced at the API and at the DB (no UPDATE privilege on `password_hash`; SECURITY DEFINER functions only, ADR-013).
- **S2.** Account creation is INSERT-only through definer functions (`create_account`, `register_customer`, `complete_invited_signup`). The unique email makes any invitation, registration or join path fail for an existing account (DEC-024(1) at the DB layer).
- **S3.** Pending→active membership only inside secret-checking definer functions (status-guard trigger keyed on `current_user`, ADR-013 v0.2); an existing account may accept only with a verified email (DEC-057, ADR-021); join only creates the caller's own customer membership (`join_workspace`). Data-layer limits of "logged-in" steps: RSK-035, accepted under Q-071 (a) for the fictional-data demo only (DEC-073).
- **S4.** Admins see only name, email, role and status of memberships in their own org; never other memberships, account status or login history (BR-154).
- **S5.** Deactivation is per membership; there is no tenant-level account disable. Account-level disable is platform-only (no UI).
- **S6.** Tokens carry no organization authority; every request re-verifies the membership for the path organization (ADR-014).
- **S7.** Reset and lockout effects are account-wide and documented as expected for a single credential (NFR-098, NFR-091 notes). Proposal: a reset clears the soft lock (DEC-051).
- **S8.** Account-level security events are recorded (ADR-018).
- **S9.** Cross-tenant credential tests (§7) are part of the DoD for auth stories.

**Why:** A is the only option consistent with **all** prior user decisions (DEC-019, DEC-024, DEC-025, DEC-027, DEC-030, DEC-032) without reinterpretation. It needs **no requirement changes**. The risk B would remove (RSK-021) is already neutralized by the decided "no admin credential change" rule, now enforced in the database. B would reverse several approved decisions; D removes approved behaviour (US-067/US-068 cross-company). C adds friction for little gain, because S6 already prevents stale or cross-org authority.

**Q-059: (a) — Outcome B is ruled out**, reading "account" in DEC-024(1) as the global account (the reading used by DEC-025/DEC-032 and the approved stories). If the user prefers B, DEC-024(1) has to be re-read per company and the changes in §6 apply.

**If Option A is chosen, two follow-ups need answers (Q-066):** (a) staff with several staff memberships: recommend a post-login chooser shown only when more than one active staff membership exists (no in-app switcher, ORG-07 stays P1); (b) whether an account that already has a membership may create an organization: recommend allowing it.

## 6. What would have changed if the user had not picked A (history only; A was chosen)
- **B:** change-log entries for PRD §5.1, §12.1–12.2; reverse DEC-019 (Q-046); rewrite US-001, US-002, US-004, US-008, US-009, US-017, US-018, US-019; remove US-067; rescope US-068; rewrite BR-007, BR-008, BR-020, BR-022, BR-024, BR-025, BR-140–142, BR-146; P-01–P-03, P-07, P-08, P-65, P-66; data model `users` becomes tenant-owned; ADR-014 login carries the workspace.
- **C:** ADR-014 adds an org-bound session; UX for re-login per org (Phase 4). No requirement changes.
- **D:** add `UNIQUE(user_id)` on memberships; US-067/US-068 and BR-142 gain a refusal case (requirement change via BA); Q-066 moot.

## 7. Tests required (Option A, decided)
1. A password reset by the user leaves all memberships, roles and statuses in all orgs unchanged (US-009 AC5).
2. An admin of A has no endpoint and no DB path to change B's members' credentials (data-layer test as the app role: UPDATE `users.password_hash` → permission denied).
3. Inviting an existing account (member of B) into A: no credential change, the membership stays pending, and only the holder's authenticated accept activates it, and only once the email is verified (US-068, DEC-057). Squatting scenario refused (US-068 AC12–14).
4. Deactivating the membership in A leaves B access intact (US-015/016 AC6).
5. A token obtained while working in A grants nothing in B unless an active membership in B exists (S6).
6. The admin member list of A never reveals the person's membership in B (BR-154).

## Assumptions (ASM-IDs)
None. The global reading of DEC-024(1) was confirmed by the user through Q-059 (DEC-073).

## Risks (RSK-IDs)
RSK-021, RSK-023, RSK-024, RSK-026, RSK-027, RSK-030.

## Open questions (Q-IDs)
All answered by DEC-073: Q-049 (A), Q-059 (confirmed), Q-066 (accepted).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-26 | Initial brief | Solution Architect |
| 0.2 | 2026-12-26 | S2/S3 and test 3 updated for ADR-013 v0.2 and DEC-057 (TL F-01, F-02); recommendation unchanged | Solution Architect |
| 1.0 | 2026-12-26 | Approved per DEC-073: Q-049 = A, Q-059 confirmed, Q-066 accepted; other options and §6 marked as history | Solution Architect |
