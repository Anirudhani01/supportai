---
title: Review — Phase 2 requirements (scope alignment and decision fidelity)
owner: Product Manager
status: Draft
version: 0.2
last_updated: 2026-12-25
reviewed_by: Product Manager
source_refs: [re-review of docs/requirements/*@0.2, DEC-024..DEC-028, docs/requirements/user-stories.md@0.1, business-rules.md@0.1, permission-matrix.md@0.1, nfr.md@0.1, glossary.md@0.1, traceability.md@0.1, requirements-questions.md@0.1, docs/product/SupportAI_PRD_v1.1.md, docs/product/mvp-scope.md@1.0, docs/product/decision-brief.md, DEC-016..DEC-024, RSK-023, RSK-024]
---

# Review — Phase 2 requirements (scope alignment and decision fidelity)

- **Artifact(s):** the seven files in docs/requirements/ at version 0.1 (all Draft)
- **Author role:** Business Analyst
- **Reviewer role:** Product Manager
- **Skill(s) used:** requirement-analysis (scope and decision fidelity only; no technical design review)

## Summary of what was checked
- **P0 coverage (no dropped scope):** every P0 ID in mvp-scope.md sections 1 to 3 maps to at least one story (traceability section 1). Nothing P0 was found dropped or weakened. Minor scope observations are in F-16, F-17 and F-18.
- **DEC-016 to DEC-023 fidelity:** these hold.
  - No admin-initiated reset: US-009 AC6, BR-026, P-09, NFR-015. The exception is the re-issue gap in F-03.
  - Self-service reset by email only, with email limited to reset: US-001 AC1, US-012 AC1, NFR-061.
  - Invite link shown in the UI: US-012 AC1.
  - Text-only PDFs of at most 5 MB: US-030, BR-081, NFR-009.
  - Customer-confirmed resolution with the exact label "This answered my question.": US-025.
  - Agent self-assignment and no teams: US-042, US-038, glossary.
  - CUST-07, ANA-05 and ANA-06 are P0: US-059, US-061, US-062.
  - English only: NFR-045.
  - Q-049 is not resolved and is deferred to Phase 3. Q-046 stays on hold ([HOLD-049] tags, requirements-questions Part D).
- **DEC-024 (added mid-review):** it is not met. See F-01 to F-05.
- **Recommendation labels (requirements-questions.md):** the 13 "PM recommendation (from decision-brief)" rows match decision-brief.md (Q-008, 017, 024, 025, 026, 027, 028, 030, 035, 036, 037, 039, 041). No question is presented as decided. See F-10 to F-13 for label and bundling issues.
- **Spot-check:** about 40 stories and matrix rows were cross-checked across epics. This included tenant isolation (US-065, US-020, US-037, US-041, US-042, P-35, P-64) and internal-note visibility (US-040 AC5, US-051, US-052, US-055 AC2, US-026 AC5, BR-060, P-49, NFR-016). The internal-note and tenant-isolation rules are consistent and strong. Inconsistencies are listed below.

## Findings
| # | Location | Severity (blocker / major / minor / nit) | Finding | Recommended fix | Resolution | Status |
|---|---|---|---|---|---|---|
| F-01 | US-018 AC6; BR-022 ("Decided intent: add a customer membership to the existing account"); P-03 (Unauth "A ... Existing email: Q-050"); BR-021 | **blocker** | Violates DEC-024(2). AC6 says that when a registrant's email already has an account, "a membership is created only in organization A, in the way decided in Q-050". The membership creation is stated as the outcome and the verification as the open detail. A tester or developer can satisfy this AC by attaching the membership on the email alone. BR-022 calls "add a membership" the "decided intent". Q-046 is on hold, and DEC-024 says email knowledge alone must never authorize association. P-03 likewise grants unauthenticated registration on an existing email. | Rewrite AC6 as an invariant. Registration with an email that already has an account must not create, activate or modify any membership or credential. Association happens only through the DEC-025 method (holder logs in with existing credentials, then chooses "Join this workspace"; no email sent). See F-06. Until verified, no association exists. Change BR-022 and P-03 the same way. Add a negative AC: a request with only the email and a different workspace creates no membership. State that it is enforced at API and DB level (see F-05). Drop "decided intent" wording and say "on hold, Q-046/Q-049". | | Open |
| F-02 | BR-024 (Outcome B clause); BR-008 (Outcome B); Q-051 recommendation rationale ("works under both Q-049 outcomes ... under Outcome B the invitee always sets a company-specific password"); requirements-questions Part A Q-050 note on Outcome B | **blocker** | Violates DEC-024(1). The rule and the recommendation permit an invitee whose email already has an account to set a new password (a company-specific credential) when redeeming an invite. DEC-024 says no new password is created and the existing account is not modified. The recommendation therefore rests on a premise the user has now ruled out. | Remove "invitee always sets a company-specific password" from BR-024, BR-008 and the Q-051 text. State the invariant: redeeming an invite for an email that already has an account never creates or sets a password and never modifies that account. The holder authenticates with the existing credential and then accepts the membership. Ask the user, as part of Q-049, whether Outcome B remains viable at all given DEC-024. | | Open |
| F-03 | US-012 AC2; P-15; NFR-094 ("new link invalidates the previous"); US-007 AC1 and AC2 | **blocker** | Re-issuing an invite link is not restricted to memberships that are still pending (never redeemed). A new link for an already-active member, or for an email that has an account, would let the admin trigger a password set on an existing user. That is an admin-initiated credential change in effect, which DEC-023 and DEC-022 reject and DEC-024(1) forbids. US-007 AC5 only covers an account that "existed before the invite". An account created by the first redemption is not clearly covered. The re-issue feature has no Q of its own and is only mentioned under Q-047. | Add ACs. (a) Re-issue is allowed only for a membership still in pending state. (b) Redeeming any link never sets a password for an account that already has a credential, including one created by an earlier invite. (c) Re-issue for an active member is rejected. Raise the re-issue capability explicitly as a [BA-P] item with its own Q or fold it visibly into Q-051. | | Open |
| F-04 | US-012 AC1 and AC6; US-007 AC1 ("the creating admin never sees the password"); BR-023; BR-024; Q-051 | major | Two gaps in the invite design are unaddressed. (1) US-012 AC1 creates a pending membership attached to whatever email the admin types. If that email already has an account, the account is associated with company A without the holder's authenticated consent. This is the staff analogue of RSK-024. (2) "The admin never sees the password" is not enforced. For a new email, the admin who holds the link can redeem it first and set a password they know. The account then exists under that email, and the real owner's later sign-up or invite hits the account the admin controls. This is a cross-tenant takeover path (RSK-023). | Add to Q-051 and RSK-023 and to the DEC-024 verification. A pending membership must give no access and no visibility to the account until the holder authenticates and accepts. Ask how the invitee proves email ownership when the link is passed outside the system (for example, link plus verification at first login). Add an AC and a BR for this, and do not claim in US-007 AC1 that the admin cannot set the password unless it is enforced. | | Open |
| F-05 | nfr.md (NFR-005, NFR-015); business-rules.md (BR-001, BR-008, BR-026); user-stories.md (US-065 AC7) | major | DEC-024 requirements are not stated as explicit rules, NFRs and ACs. NFR-015 covers only admin-initiated reset. US-065 AC7 covers only that no other-organization membership is created or changed on invite or reset. Nothing states that (a) invite redemption never creates or overwrites a credential for an existing account, (b) email knowledge alone never authorizes association, (c) both are enforced at the backend/API and the database authorization layer and not only in the frontend, and (d) invitations and customer associations cannot bypass tenant isolation. NFR-005 does not mention DB-layer enforcement. | Add BR-### and NFR-### for each of (a) to (d), worded as requirements and not as technology (no RLS or other mechanism named). Add negative test criteria to US-007, US-012, US-017, US-018, US-019 and US-065, tested by direct API call and by direct data-layer attempt. Add both to the permission-matrix general rules and to the traceability gap report. | | Open |
| F-06 | requirements-questions.md Q-050; US-019 AC2; US-017 AC4; US-018; BR-022 | major | Checked against DEC-025 (ownership proven by logging in with existing credentials, then choosing "Join this workspace"; no verification email). Q-050 recommendation (b) matches the method, but the question is still written as open. Option (a), entering the existing password on the registration form, is not the DEC-025 method. It makes the registration form accept an existing account's credential, so drop it. Option (c) rejection conflicts with DEC-019/DEC-025. No story or AC defines the "Join this workspace" action itself. US-019 AC2 only says a "join path from Q-050 is offered". Nothing states that the join (1) requires an authenticated session of the account holder, (2) creates a customer membership only in the portal's organization, (3) is rate limited and audited (AUD-02), and (4) uses no email. | Update Q-050 to record DEC-025 as the method (the user decides the closing wording, not the BA). Add a story, or ACs in US-018/US-019: an authenticated holder opens `/w/{ws}` and chooses "Join this workspace", then an active customer membership is created for that organization only. An unauthenticated request, or one carrying only an email, creates nothing. State that no verification email is sent. Reword US-018 AC6 so registration with an existing email creates no membership and directs the user to log in and join. Add the join action to the traceability row for CUST-09. | | Open |
| F-07 | requirements-questions.md "How to answer" ("accept all") and Part A rows Q-050, Q-051 | minor | "Accept all" would decide Q-050 and Q-051 in one sentence. They are on hold with Q-049, and DEC-024 says their final flows are still open and the method needs clarification. Bundling BA-originated recommendations with PM-originated ones under one "accept all" also blurs which are PM recommendations. | Remove Q-050 and Q-051 from the "accept all" default. Offer separate shortcuts: "accept all PM recommendations", "accept all BA recommendations except Q-050/Q-051". Part A should say Q-050/Q-051 need a separate answer. | | Open |
| F-08 | business-rules.md BR-090 vs BR-091 and US-054 AC2 | major | Internal contradiction on self-assignment notification. BR-090 says NOT-01 is "a ticket is assigned (or self-assigned) to a staff member: the assignee is notified". BR-091 lists "self-assignment notifying the actor themselves" as a gap that is not notified, and US-054 AC2 says no notification on self-assignment. The two cannot both be tested. | Make BR-090 consistent: NOT-01 fires on assignment by another actor (admin or owner), and self-assignment gives no notification (Q-052 item 5). Keep the Q-052 flag. | | Open |
| F-09 | nfr.md NFR-098 reasoning ("DEC-020 intent carried into DEC-023"); US-008 AC4; BR-025 | minor | DEC-020 is superseded and DEC-023 does not carry the session-invalidation clause. Session invalidation on reset is a BA proposal (ASM-008), not a carried decision. US-008 AC4 ("an earlier link no longer works") is a BA proposal stated as a plain AC with no flag in its Open questions line. US-009 AC4 does carry the flag. | Remove "carried into DEC-023". Flag US-008 AC4 as [BA-P] / ASM-007 pending Q-047. | | Open |
| F-10 | requirements-questions.md Q-030 vs US-059 AC2, BR-100, PRD CUST-07 | minor | The Q-030 recommendation line is labelled "PM recommendation + BA additions", but the BA addition (allow rating when `resolved` or `closed`) changes the PM recommendation ("one per resolved ticket") and contradicts US-059 AC2 and BR-100 (resolved only). It is a change, not an addition. "Comments visible to owner/admin" (P-52) implies a screen for individual ratings that ANA-06's "basic chart" does not cover. | Split out the "resolved or closed" and "individual comments" items as separate BA proposals with their own labels. Note the scope impact of a comment viewer (PRD ANA-06 is a chart). Keep stories at "resolved only" until the user decides. | | Open |
| F-11 | requirements-questions.md Q-027 (a) | minor | An admin-managed category list implies an admin screen for managing categories. mvp-scope.md section 8 has no such screen and there is no story. If the user accepts (a), this is an unplanned scope addition. The seed values and default priority are rightly left to the user, but the BA's "default `medium`" is a BA addition and the PM recommendation said the user supplies it. | Add a line stating that accepting (a) adds a category-management screen and story, and ask the user to confirm that scope. Present "default medium" as a BA proposal only. | | Open |
| F-12 | US-014 AC5; US-015 AC6; US-016 AC6; US-009 AC5; US-058 AC4 | minor | These ACs assume one account can hold several memberships (Outcome A). Only some carry [HOLD-049]. US-014 AC5, US-015 AC6 and US-016 AC6 are not flagged. The assumption pre-empts the Q-049 answer. | Tag these ACs [HOLD-049] and add "if more than one membership exists". | | Open |
| F-13 | BR-022 vs Q-050 recommendation (b) | minor | BR-022 says the response to a registrant "must not reveal more than the minimum needed". The Q-050 recommendation (b) refuses with "log in instead", which discloses that the email exists. The Q-050 text admits the cost, but BR-022 and the recommendation disagree. | Reword BR-022 to match the chosen option once Q-050 is answered. Until then, mark the disclosure as an open trade-off in the rule. | | Open |
| F-14 | permission-matrix P-47 vs requirements-questions Q-054 item 5 | minor | P-47 gives an agent "C: in scope" for internal notes, and "in scope" includes unassigned tickets. The Q-054 recommendation (5) says agents cannot add notes or replies on an unassigned ticket without taking it. P-46 says "take it first"; P-47 does not. | Add the same condition to P-47, or note it as Q-054. | | Open |
| F-15 | US-030 AC4 vs NFR-009 / PRD §15.1 | minor | US-030 AC4 makes the file-signature check mandatory ("whose content signature does not match its extension ... rejected"). NFR-009 and the PRD say signature checks "where possible". The AC is stricter than the source. | Align the AC with the PRD wording, or mark it [BA-P]. | | Open |
| F-16 | mvp-scope.md section 8 vs user-stories | minor | Scope screens "landing" (PRD §8.1) and the customer home and agent dashboard contents have no story. G-10 covers the dashboards only. Not dropped scope, but it should be recorded in traceability. | Add a one-line note in traceability that the landing page is covered by NFR-040 and Phase 4 only, or add a minimal story. | | Open |
| F-17 | permission-matrix P-11 (agent read of organization profile) | nit | The row grants agents read-only access to the organization profile. No story or PRD line asks for it. It is marked as a BA proposal under Q-039 but is not a Q-039 question. | Remove it, or add the question to Q-054. | | Open |
| F-18 | US-066 / P-63 | nit | The US-066 AC4 health endpoint comes from PRD §18 Milestone 1 and is fine. P-63 gives the platform operator "A", but operator authentication is undefined and no tenant-free operator login exists. It is flagged as undefined elsewhere. | Add "operator access not defined, Q-018" to the row. | | Open |
| F-19 | requirements-questions.md Part A | nit | Q-047 (security table, Part C) has no row in the Part A summary table. The Q-024 row says "Recommended (a)" but BA text adds that Q-024 is decided with Q-049. | Add a Q-047 row pointing to Part C. | | Open |

## Checks on RSK-023 and RSK-024 (review item 6)
- **Surfacing:** both are logged in risks.md and surfaced as Q-051 (RSK-023) and Q-050 (RSK-024), with Q-049 for the account model. Both are on hold.
- **Current stories:** the invariants are stated in US-001 AC5, US-007 AC5, US-012 AC6, US-018 AC6 and US-065 AC7.
- **Gaps against DEC-024:** the stories do not clearly prevent the risky behavior.
  - Registration association on an email alone is not ruled out (F-01).
  - Setting a new password on an invite for an existing email is allowed under Outcome B (F-02).
  - Invite re-issue is unrestricted (F-03).
  - A pending membership can be created, and the admin can pre-redeem for a new email (F-04).
  - There are no explicit DEC-024 rules, NFRs or ACs (F-05).

## Counts
Blocker 3 (F-01, F-02, F-03); Major 4 (F-04, F-05, F-06, F-08); Minor 9 (F-07, F-09 to F-16, where F-16 is minor); Nit 3 (F-17, F-18, F-19).

## Verdict
**REQUEST CHANGES.**

The scope coverage is complete and the DEC-016 to DEC-023 decisions are respected. The blockers are all in the invite and registration account-association flows. They must be rewritten to meet DEC-024 before the gate. The BA should also add the DEC-024 rules, NFRs and negative ACs (F-05) and fix the BR-090 contradiction (F-08). The remaining findings can be fixed in the same pass.

---

## Re-review (v0.2)

Scope: the seven docs/requirements/ files at v0.2, DEC-024 to DEC-028, CLAUDE.md "Product guardrails". Each finding was checked in the cited stories, rules, NFRs and permission rows, not only in the "Review response" table.

### Finding-by-finding verification
| F-ID | Result | Note (where verified) |
|---|---|---|
| F-01 | Resolved | US-018 AC6-9, US-001 AC5-6, US-017 AC5: existing email creates no account, membership or pending record, no email, credentials unchanged; email-only request creates nothing (API and data layer). BR-022 and BR-146 rewritten with no "decided intent" wording. P-01 and P-03 say "creates nothing". |
| F-02 | Resolved | BR-024, BR-008, BR-140 and the Q-051 record no longer let an invitee set a password for an existing account. Whether Outcome B survives is asked as Q-059 (open-questions.md line 73). See N-04. |
| F-03 | Resolved | US-012 AC7-9 and BR-144: re-issue only while pending, rejected for active or inactive, never sets a password for an account that has a credential. P-15 and NFR-094 match. |
| F-04 | Resolved (requirements). Flow open | Part 1: BR-143 inert pending membership; US-006 AC6, US-007 AC8, US-012 AC6, NFR-083. Part 2: not invented; Q-058 and RSK-026 raised; BR-148 to BR-150, NFR-086, US-007 AC1a/1b/AC1 reworded. US-007 AC1 no longer claims the admin cannot learn the password except by "the system never shows it". The flow itself remains open (Q-058). |
| F-05 | Resolved | BR-140 to BR-150 (section 3a), NFR-005 (DB layer, invite and join actions), NFR-015, NFR-080 to NFR-086, negative ACs in US-001, 006, 007, 012, 017, 018, 019, 065 (AC8-10), 067, 068. Rules are worded without naming a technology. Permission-matrix general rule and G-17 added. |
| F-06 | Resolved | US-067 defines "Join this workspace": authenticated holder, own account, URL organization only, customer role only, no email, rate limited, audited, no reactivation. US-017 AC4, US-019 AC2/AC6 point to it. Q-050 option (a) dropped. CUST-09 traceability row updated. |
| F-07 | Resolved | requirements-questions.md "How to answer": no "accept all". Scoped shortcuts; Q-024, Q-027, Q-030 BA proposals, Q-047, Q-058, Q-049, Q-059 need their own answers. |
| F-08 | Resolved | BR-090 now fires NOT-01 only for assignment by another actor and states self-assignment gives no notification. Consistent with BR-091 and US-054 AC2. |
| F-09 | Resolved | NFR-098 no longer says "carried into DEC-023"; it is stated as a BA proposal (ASM-008). US-008 AC4 is tagged [BA-P] / ASM-007. |
| F-10 | Resolved | Q-030 split into the PM recommendation ("resolved only") and BA proposals 30.1 to 30.3, each needing its own answer; 30.2 states the comment-screen scope impact. Stories stay at "resolved only" (US-059 AC2, BR-100). |
| F-11 | Resolved | Q-027 states that option (a) adds a category-management screen and story, asks for scope confirmation, and shows "default medium" as a BA proposal only. |
| F-12 | Resolved | [HOLD-049] and "if more than one membership exists" on US-009 AC5, US-014 AC5, US-015 AC6, US-016 AC6, US-058 AC4, US-068 AC9. |
| F-13 | Resolved | BR-022 and US-018 AC9 state the disclosure trade-off and its mitigation (NFR-100); Q-050 record repeats it for the gate. |
| F-14 | Resolved | P-47 agent cell now says "unassigned ticket: take it first (Q-054)", matching P-46. |
| F-15 | Resolved | US-030 AC4 now says the signature check applies "where possible", as in PRD §15.1 and NFR-009. |
| F-16 | Resolved | G-16 in traceability covers the landing page (NFR-040 and Phase 4); G-10 covers the dashboards. |
| F-17 | Resolved | P-11 agent cell is D; the changelog records it. |
| F-18 | Resolved | P-63 says "operator access not defined, Q-018". |
| F-19 | Resolved | Q-047 row added to Part A; Q-024 row notes its multi-membership part waits for Q-049. |

Result: 19 of 19 resolved; none partial and none not resolved. F-04 is resolved as a requirements matter, but its flow decision (Q-058) is still open for the user.

### DEC-028 reflected
- BR-148 (no admin activation or password choice), BR-149 (link alone not enough), BR-150 (token properties), NFR-086, NFR-094, NFR-015.
- US-007 AC1a (link holder without the identity-verification step: nothing created) and AC1b (admin cannot activate or set a password by any path).
- US-012 AC1 ("the link alone cannot activate the account"), AC11 and AC12 (revoke).
- US-068 AC8 (admin cannot accept for the holder).
- P-14, P-66 and P-67 (D for every role). Q-058 is carried as an open question and is flagged on US-007, US-012 and the matrix. RSK-026 is referenced.

### Forbidden behaviors: sweep result
| Behavior | Found anywhere? | Where checked |
|---|---|---|
| Email-only association | No | US-001 AC5-6, US-017 AC5, US-018 AC6-8, US-019 AC6, US-067 AC3-4, US-065 AC9, BR-141, BR-146, NFR-081, P-03, P-65, P-68 |
| Credential overwrite on invite | No | US-007 AC5, AC7; US-012 AC9, AC11; US-068 AC2, AC7; BR-024, BR-140, BR-144; NFR-080, NFR-094 |
| Admin-triggered password set | No | BR-026, BR-148; NFR-015, NFR-086; P-09, P-14, P-67; US-009 AC6; reset only by the holder (BR-025) |
| Admin activating an agent account | No (see N-01 on the word "activate") | US-007 AC1b, US-012 AC1, US-068 AC8; BR-148; P-66, P-67 |
| Link-only activation | No | US-007 AC1, AC1a; US-012 AC1; BR-149; NFR-086, NFR-094; P-06 |

### US-067 and US-068 consistency
- **US-067 (join)** matches DEC-025: the holder authenticates first, no email is sent, and the membership is customer-only, for the portal's organization and for the authenticated user only. It also adds rate limiting and audit (NFR-085, BR-147). These are not in DEC-025 itself but follow from DEC-024 and PRD §15.1, and they are consistent with DEC-027. The whole story is [HOLD-049] because it assumes one account may hold several memberships; that is correctly flagged.
- **US-068 (accept agent invitation)** matches DEC-024(1), DEC-027 and DEC-028. It requires authentication with the existing credentials plus an explicit acceptance. An admin cannot accept (AC8), another account cannot accept (AC4), and no credential is touched (AC2, AC7). It stays inside the Q-058 flow boundary: it adds no email.
- The two stories are consistent with each other. In both, association is by the authenticated holder's explicit action and never by an email.

### New findings
| # | Location | Severity | Finding | Recommended fix | Status |
|---|---|---|---|---|---|
| N-01 | BR-031 ("activate"), BR-120 ("activation"), P-18, US-015 AC4 vs BR-148, P-67 | minor | "Activate" is used for two different things. BR-148 and P-67 forbid an admin from activating an agent account (first activation of an invited membership). BR-031 and P-18 let an admin "activate" (reactivate) a deactivated member. Read literally the two conflict, and a tester could fail either one. | State in BR-031 and P-18 that reactivation applies only to an already-activated membership that was deactivated, and that it never applies to a pending invitation, never sets a credential, and is audited. Use "reactivate" consistently. | Open |
| N-02 | US-007 AC1a vs AC5 and US-068 AC1 | minor | AC1a says a link holder who has not completed identity verification gets "the same response as for an invalid link". AC5 and US-068 AC1 send an unauthenticated link holder of an existing-account email to a login prompt, which reveals that the email has an account. The disclosure is acknowledged under Q-058 and US-068 but AC1a reads as absolute. | Scope AC1a to the new-email case, or say "same as an invalid link except for the log-in prompt of US-068, per Q-058". | Open |
| N-03 | requirements-questions.md Q-050/Q-051 "ANSWERED"; stories labelled "decided" | minor | DEC-027 is a Coordinator derivation of the user's DEC-024 to DEC-026, "confirm at gate", and not a direct user answer. The stories mark specifics (customer role only, audit, rate limit on join; re-issue limited to pending) as decided, and some are BA additions. The labels "[DEC-024]" on those ACs make them look user-decided. | Keep the "user may override at the gate" line and ensure the gate package lists Q-050/Q-051 as pending confirmation, not final. Tag the BA additions in US-067 (AC7 rate limit, AC9) as BA-derived. | Open (gate item) |
| N-04 | requirements-questions.md vs open-questions.md | nit | Q-059 appears only as a list item and a row in governance open-questions.md; requirements-questions.md has no Q-059 section. Q-058 has one. | Add a short Q-059 entry or a pointer so the user sees it in one place. | Open |

Counts: Blocker 0; Major 0; Minor 3 (N-01, N-02, N-03); Nit 1 (N-04).

### Gate dependencies (not defects of the requirements)
- **Q-058** (how only the intended agent can activate) is open. The test cases for US-007 AC1, US-012 AC1 and the invite flow cannot be finalised until the user answers. The non-negotiable parts (AC1a, AC1b) are testable now.
- **Q-049 and Q-059** (account model, whether Outcome B survives DEC-024(1)) are Phase 3.
- **Q-047** security table needs a separate approval.

### Updated verdict
**APPROVE WITH CHANGES.**

All 19 original findings are resolved in the files, DEC-024 to DEC-028 are reflected, and no story, rule or permission row allows email-only association, credential overwrite on invite, admin-triggered password setting, admin activation of an agent account, or link-only activation. The remaining changes are the four small items above (N-01 to N-04), which the BA can fix without a user decision. The user must still answer Q-058, confirm DEC-027 at the gate and approve Q-047 before the invite flow tests are final.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.2 | 2026-12-25 | Re-review of requirements v0.2 added; all 19 findings resolved; 4 new findings (3 minor, 1 nit); verdict APPROVE WITH CHANGES | Product Manager |
| 0.1 | 2026-12-25 | Initial review, including DEC-024 criterion | Product Manager |
