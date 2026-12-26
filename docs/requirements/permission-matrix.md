---
title: Permission Matrix
owner: Business Analyst
status: Approved
version: 1.5
last_updated: 2026-12-26
reviewed_by: Product Manager; Project Coordinator
approved_by: User, 2026-12-26 (DEC-035); v1.5 change: user decision DEC-110 and DEC-111 under DEC-036 (owner authority), CHG-012; v1.1 change approved under DEC-057/DEC-058 and DEC-036 (owner authority), CHG-004; v1.2 change under DEC-036 (owner authority) applying user decision DEC-073, CHG-008
source_refs: [DEC-073, DEC-057, DEC-058, DEC-059, DEC-060, DEC-061, PRD v1.1 §5.2, §5.3, §5.4, §7, §8, §17.3, DEC-016, DEC-022, DEC-023, DEC-024, DEC-025, DEC-027, DEC-028, DEC-030, DEC-031, DEC-032, DEC-033, DEC-034, DEC-035, Q-009, Q-018, Q-025, Q-026, Q-043, business-rules.md, user-stories.md]
---

# Permission Matrix

## Purpose
Who may do what, per role, for every action and resource in the MVP. It is the input for backend authorization tests (NFR-004) and for the cross-tenant tests (NFR-005). The PRD (§5.3) says the matrix is defined in Phase 2.

## Legend
| Cell | Meaning |
|---|---|
| **A** | Allowed, within the tenant scope in the "Tenant scope" column |
| **D** | Denied |
| **O** | Own records only (the user's own account, own tickets, own conversations, own notifications) |
| **C: ...** | Allowed only under the stated condition |
| **Q-0xx** | Depends on a question that is still open; the cell text before it is the current rule |
| n/a | Not applicable to this actor |

General rules that apply to every row:
- Every tenant-owned resource is scoped by `organization_id`, resolved from a verified active membership (BR-001). A request for another organization's resource is denied identically to a missing resource (BR-002).
- "Inactive member" = a member whose membership in the organization is inactive. They are denied every tenant resource of that organization (BR-004). Their rights in other organizations are not affected.
- "Unauthenticated" = no valid credentials.
- "Platform operator" has no tenant membership and no UI in the MVP (BR-009, Q-018); it is denied every tenant resource.
- Owner = admin plus managing admins and ownership (BR-006, Q-025). Where a cell shows the same value for both, the two roles are treated the same; where they differ, the cell says so.
- Ticket statuses are the six of BR-040. "Reopen" is an action, not a status (DEC-033).
- Customer-facing APIs never return internal notes, for any role combination (BR-060).
- [DEC-024, DEC-028] Account association rules apply to every row that creates or activates a membership or touches a credential, and are enforced at the backend/API and the database authorization layer, never frontend-only (BR-145, NFR-080 to NFR-086): (1) knowledge of an email alone never authorizes association (BR-141); (2) redeeming or accepting an invitation never creates, sets or overwrites a credential of an existing account (BR-140); (3) a pending membership grants no access (BR-143); (4) no admin can activate an agent account or choose its password (BR-148); (5) possession of an invitation link alone never activates an account; the invitee must also verify the invited email with a code (BR-149, BR-157); (6) invitations and associations cannot bypass tenant isolation; (7) invitations exist only for agents, never for customers (BR-156); (8) an existing account's invitation can be accepted only if its email is verified, and the verified flag is set only by a successful invitation code or password reset, never by a role (BR-159, DEC-057).

## Content

### 1. Account and session (global, not tenant-owned unless stated)
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-01 | Register owner account | none (global account) | n/a | n/a | n/a | n/a | n/a | n/a | A (rate limited, NFR-100). Existing email: creates nothing (BR-146, DEC-025) |
| P-02 | Create organization and workspace | creates new tenant | A (own new org; an existing account with memberships elsewhere may also create one, DEC-073, US-002 AC8) | n/a | n/a | n/a | n/a | n/a | D (must be logged in) |
| P-03 | Self-register as customer at `/w/{ws}` | the organization in the URL only | n/a | n/a | n/a | n/a | n/a | D (registration does not reactivate, Q-037) | C: new email only (rate limited). Existing email: creates nothing, no membership, no pending record, no invitation, no email; the holder logs in and uses P-65 (BR-146, DEC-025, DEC-032) |
| P-04 | Log in | membership of the target organization | A | A | A | A (at the portal) | n/a | D (for that organization) | A with valid credentials; throttled (NFR-091) |
| P-05 | Log out | own session | O | O | O | O | n/a | O | n/a |
| P-06 | Redeem agent invite link (new email) | the inviting organization only | n/a | n/a | n/a | n/a | n/a | n/a | C: valid, unused, unexpired token AND the verification code sent to the invited email; a link alone never activates (BR-149, BR-157). Existing account: no password is set, the membership stays pending, and a verification code is sent only after login and only if the account's email is unverified, see P-66 (BR-140, BR-024, BR-159) |
| P-07 | Request password reset | the account (no tenant access granted) | A | A | A | A | n/a | A (cannot reactivate the membership) | A (identical response whether or not the email exists) |
| P-08 | Redeem password-reset link | the account; memberships unchanged | A | A | A | A | n/a | A | A with a valid token |
| P-09 | Reset, set, view or change another user's password or credentials | none | **D** | **D** | **D** | **D** | **D** | D | D (AUTH-12 rejected, DEC-023) |
| P-10 | View own profile, update own name, change own password (current password required); email not editable | own account | O | O | O | O | n/a | D | D (Q-055) |

### 2. Organization and members
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-11 | View organization profile and support details | own organization | A | A | D | C: only the name and portal content shown on the public portal | D | D | C: organization name on the public portal page only |
| P-12 | Update organization name and support information | own organization | A | A | D | D | D | D | D |
| P-13 | Change workspace name | none (immutable after creation, Q-056) | D | D | D | D | D | D | D |
| P-14 | Create agent account (pending membership) and issue invite link (agents only, never customers); rejected if the email already has a membership of any role or status in this organization (BR-160) | own organization | A (cannot activate or set the agent's password, BR-148) | A (same limit) | D | D | D | D | D |
| P-15 | Re-issue (invalidates the previous) or revoke an invite link | own organization | C: membership still pending only (BR-144) | C: pending only | D | D | D | D | D |
| P-16 | List members (staff and customers), with search by name or email and a status filter as query parameters (BR-169, DEC-110; no extra access) | own organization | A | A | D (least privilege; no list or browse of customers. Staff identify a customer only by exact-email lookup with a name preview, P-34, BR-165; ticket screens show the customer's name and email, P-35, BR-166; DEC-104) | D | D | D | D |
| P-17 | Change a member's role (among staff roles only: agent, admin, owner; never customer to staff or staff to customer) | own organization | A (not the last active owner, BR-006) | **D** (managing admins and ownership is owner-only, Q-025; ASM-018) | D | D | D | D | D |
| P-18 | Deactivate, or reactivate an inactive (previously activated) staff member; never a pending invitation, never sets a credential (BR-031) | own organization | A (not the last active owner) | C: agents only, never an owner or another admin (Q-025) | D | D | D | D | D |
| P-19 | Deactivate, or reactivate an inactive, previously activated customer | own organization | A | A | D | D | D | D | D |
| P-20 | Deactivate, demote or remove the last active owner | own organization | D | D | D | D | D | D | D (BR-006) |
| P-21 | View setup progress (onboarding checklist) | own organization | A | A | D | D | D | D | D |

### 3. Knowledge base and categories
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-22 | Create and edit articles (created as drafts) | own organization | A | A | D (PRD grants knowledge management to admins, §5.2) | D | D | D | D |
| P-23 | Publish (indexes), unpublish, archive articles | own organization | A | A | D | D | D | D | D |
| P-72 | Restore an archived article as a draft (same roles as archive; only from archived, never indexes; BR-168, DEC-110) | own organization | A | A | D | D | D | D | D |
| P-24 | Delete articles (permanent, after confirmation) | own organization | A | A | D | D | D | D | D |
| P-25 | Upload PDF/TXT (5 MB, text-based PDF); creates a draft | own organization | A | A | D | D | D | D | D |
| P-26 | Read article content in the admin screens, and list, search by title and filter articles by status (BR-169, US-071, DEC-110) | own organization | A | A | D (not in the PRD, Q-054) | D | D | D | D |
| P-27 | Retrieval of published chunks by the assistant | own organization's published chunks only | n/a | n/a | n/a | C: indirect, through their own conversation; sees answers and source references only, never raw unpublished content | D | D | D |
| P-28 | Download a stored knowledge file | none (the original file is not kept, Q-036) | D | D | D | D | D | D | D |
| P-69 | Manage categories: create, rename, remove (category-management screen). A category in use cannot be deleted; names are unique per organization; at least one category always remains (BR-056, DEC-034) | own organization | A | A | D | D | D | D | D |
| P-70 | Read the category list (to select or filter by category on tickets and articles) | own organization | A | A | A | A (to select a category when creating a ticket) | D | D | D |

### 4. Conversations (AI chat)
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-29 | Start a conversation and send messages to the assistant | own organization | D (no staff test chat in the MVP, Q-057) | D | D | O | D | D | D |
| P-30 | Read conversations | own organization | C: only conversations linked to a ticket (Q-057) | C: only conversations linked to a ticket | C: only the conversation linked to a ticket the agent can access | O | D | D | D |
| P-31 | Confirm "This answered my question." (closes the conversation) | own organization | D | D | D | O | D | D | D |
| P-32 | Request a human / escalate to a ticket (one ticket per conversation) | own organization | D | D | D | O | D | D | D |

### 5. Tickets and messages
Agent scope "in scope" = assigned to the agent, or unassigned, in the agent's organization (Q-009, Q-043). There is no admin-granted exception (Q-054).

| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-33 | Create a ticket for oneself (category required, default priority medium) | own organization | D | D | D | O | D | D | D |
| P-34 | Create a ticket for an existing customer (category required) | own organization; customer must belong to it | A | A | A (customer must have an active account in the organization, Q-019; customer identified by exact-email "Find customer" lookup showing the name for confirmation, one generic failure for every cause, rate-limited and audited, BR-165, DEC-104) | D | D | D | D |
| P-35 | List and view tickets (staff see the customer's name and email on ticket screens, BR-166, DEC-104; on a ticket they can access, staff incl. agents also see whether the customer's account is inactive, BR-167, DEC-106; P-16 unchanged) | own organization | A (all) | A (all) | C: in scope only | O | D | D | D |
| P-36 | Search, filter, sort, paginate tickets | within the viewer's scope | A | A | C: in scope only | O | D | D | D |
| P-37 | View full ticket history (status, assignment, priority and category events; DEC-105) | own organization | A | A | C: in scope only | C: limited customer view (public replies, status, status changes; BR-049) | D | D | D |
| P-38 | Assign or reassign a ticket (not in `resolved` or `closed`) | own organization; assignee must be an active owner, admin or agent of it | A | A | D | D | D | D | D |
| P-39 | Take (self-assign) an unassigned ticket | own organization | A (via P-38) | A (via P-38) | C: ticket must be unassigned | D | D | D | D |
| P-40 | Release a ticket to unassigned (explicit) | own organization | D (no explicit release exists; only the system unassigns, on deactivation of the assignee, T-08) | D | D | D | D | D | D |
| P-41 | Change status per the transition table (BR-041) | own organization | A | A | C: assignee only | D (except reopen, P-42) | D | D | D |
| P-42 | Reopen a `resolved` ticket (an action, recorded in history; result `in_progress` with the previous assignee, or `open` unassigned, BR-042) | own organization | A | A | C: assignee | O (own ticket) | D | D | D |
| P-43 | Close a `resolved` ticket | own organization | A | A | C: assignee | D (customers never resolve or close) | D | D | D |
| P-44 | Change priority and category (category must stay set; must be in the organization's list) | own organization | A | A | C: assignee | D | D | D | D |
| P-45 | Edit subject or description after creation | none | D | D | D | D | D | D | D (BR-048) |
| P-46 | Post a public reply (not on `resolved` or `closed`, Q-053) | own organization | A (any ticket) | A (any ticket) | C: in scope; an unassigned ticket must be taken first | O (own ticket; on `resolved` reopen first) | D | D | D |
| P-47 | Add an internal note (allowed on `resolved`; not on `closed`, Q-053) | own organization | A (any ticket) | A (any ticket) | C: in scope; an unassigned ticket must be taken first | D | D | D | D |
| P-48 | Read public messages | own organization | A | A | C: in scope | O | D | D | D |
| P-49 | Read internal notes | own organization | A | A | C: in scope | **D (never)** | D | D | D |
| P-50 | Read the AI conversation linked to a ticket | own organization | A | A | C: in scope | O (own conversation) | D | D | D |
| P-51 | Submit feedback (rating 1 to 5, optional comment; only while the ticket is `resolved`, not on `closed`) | own organization | D | D | D | O (own ticket, one per ticket) | D | D | D |
| P-52 | View individual ratings and comments (no screen in the MVP, Q-030) | own organization | D | D | D | O (own rating) | D | D | D |
| P-53 | Edit or delete messages or ticket history | none | D | D | D | D | D | D | D |

### 6. Notifications, analytics, audit, platform
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-54 | List and mark read own notifications, one by one or all at once on the full notifications page only (BR-170, DEC-114; own notifications only) (including NOT-08 for owners, admins and agents when a ticket returns to the unassigned queue, BR-093) | active organization | O | O | O | O | D | D | D |
| P-55 | Dashboard ticket counts (ANA-01) | own organization | A | A | D | D | D | D | D |
| P-56 | AI-resolved vs human-escalated counts (ANA-05) | own organization | A | A | D | D | D | D | D |
| P-57 | Customer satisfaction chart (ANA-06) | own organization | A | A | D | D | D | D | D |
| P-58 | Agent dashboard (assigned list and unassigned queue; ASM-010) | in scope | n/a | n/a | A | D | D | D | D |
| P-59 | Audit events written (AUD-01, AUD-02) | own organization | system | system | system | system | n/a | n/a | n/a |
| P-60 | View the audit log | none (no viewer in the MVP, Q-038) | D | D | D | D | D | D | D |
| P-61 | Edit or delete audit records | none | D | D | D | D | D | D | D |
| P-62 | Read any tenant content | none | n/a | n/a | n/a | n/a | **D** | n/a | n/a |
| P-63 | Service health endpoint (no tenant data) | platform | n/a | n/a | n/a | n/a | A (operator access not defined, Q-018) | n/a | C: who may call it is not defined (Architect/DevOps) |
| P-64 | Access any resource of another organization | none | **D** | **D** | **D** | **D** | **D** | **D** | **D** |

### 7. Account association (DEC-024, DEC-025, DEC-027, DEC-028, DEC-032)
| # | Action / resource | Tenant scope | Owner | Admin | Agent | Customer | Platform operator | Inactive member | Unauth |
|---|---|---|---|---|---|---|---|---|---|
| P-65 | "Join this workspace": create own customer membership at `/w/{ws}` (no invitation involved) | the portal's organization only; customer role only | C: authenticated holder with no membership in that organization (own account only) | same | same | same | D | D (an inactive membership is not reactivated, Q-037) | **D** (no session, or an email only: nothing created) |
| P-66 | Accept an agent invitation for an existing account | the inviting organization only | n/a | n/a | n/a | n/a | n/a | n/a | D: only the authenticated holder of the invited email's account, whose email is verified (BR-159; otherwise the holder must first verify with the code sent to that email), by an explicit action, and only if the account has no membership in that organization yet (BR-160); an admin can never accept for the holder (BR-148) |
| P-67 | Activate (first activation of a pending invitation) an agent membership or choose the agent's password on the agent's behalf; not the same as P-18 reactivation of an inactive member | none | **D** | **D** | **D** | **D** | **D** | D | D (DEC-028) |
| P-68 | Associate an existing account with an organization using an email alone | none | **D** | **D** | **D** | **D** | **D** | D | **D** (DEC-024) |
| P-71 | Mark an account's email verified, clear it, or read it for another account (the flag is set only as a result of a successful invitation verification code or password reset, never by a role's action) | none | **D** | **D** | **D** | **D** | **D** | D | D (DEC-057, BR-159) |

## Cells that depend on open questions
| Question | Rows affected |
|---|---|
| Q-018 operator access (no UI in the MVP) | P-63 |

All other open-question dependencies of v0.3 (Q-025, Q-026, Q-030, Q-036, Q-037, Q-039, Q-053 to Q-058) are answered by DEC-030 and DEC-033 and are applied above.

## Assumptions (ASM-IDs)
ASM-010, ASM-012, ASM-015, ASM-018 (confirmed by the user, DEC-034: only owners change staff roles between agent and admin, P-17).

## Risks (RSK-IDs)
RSK-001, RSK-021, RSK-023, RSK-024, RSK-026, RSK-027.

## Open questions (Q-IDs)
Q-018 (operator, no UI). Q-049, Q-059 and Q-066 are decided (DEC-073). Q-060 is answered (DEC-034).

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 1.5 | 2026-12-26 | Post-approval change (CHG-012), status stays Approved: user decision DEC-110 (Q-086, Q-087): new P-72 (restore archived article, same roles as archive), notes on P-16 and P-26 (search and status filters, no extra access). Now 72 rows. DEC-111 (Q-088, Q-090): no matrix change. DEC-114 (Q-092): P-54 note ("Mark all as read", own notifications, N01 only). | Business Analyst |
| 1.4 | 2026-12-26 | Post-approval change (CHG-011), status stays Approved: DEC-036 owner authority applying user decision DEC-106 (Q-085). P-35 note: inactive customer state visible to staff with access on that ticket only (BR-167). P-16 unchanged. Still 71 rows. | Business Analyst |
| 1.3 | 2026-12-26 | Post-approval change (CHG-010), status stays Approved: DEC-036 owner authority. P-37 lists priority and category history events (DEC-105, Q-084). User decision DEC-104 (Q-082, Q-083): P-16 note (no list or browse; exact-email lookup with name preview), P-34 (lookup, generic failure, throttle, audit), P-35 (customer name and email visible to staff). Still 71 rows. | Business Analyst |
| 1.2 | 2026-12-26 | Post-approval change (CHG-008), status stays Approved: DEC-036 owner authority applying user decision DEC-073. [HOLD-049] and Q-049 markers removed (P-09, P-65, dependency table, open questions); P-02 states an existing account may create a company. Still 71 rows. | Business Analyst |
| 1.1 | 2026-12-26 | Post-approval change (Phase 3 feedback, CHG-004), status stays Approved: change approved under DEC-057 (user), DEC-058 and DEC-036 owner authority. General rule (8) added; P-06 (a code can be sent for an existing account after login), P-66 (verified email and no existing membership required), P-14 (rejected for an existing membership in the organization, DEC-060); new P-71 (nobody sets or reads the verified flag). Now 71 rows. P-71 is numbered after P-70 although it sits in section 7. | Business Analyst |
| 1.0 | 2026-12-26 | Approved by the user (DEC-035), applying DEC-034. P-69 states the Q-060 rules (in-use categories cannot be deleted, unique names, at least one remains) and no longer depends on an open question; ASM-018 confirmed (P-17); P-54 notes NOT-08. Still 70 rows. | Business Analyst |
| 1.0-rc | 2026-12-25 | Final pass before the Phase 2 gate. DEC-030: Q-025 applied (P-17 owner-only, P-18 admin limited to agents), Q-054 applied (P-26, P-34, P-40, P-46, P-47), Q-055 (P-10), Q-056 (P-13 immutable, now D for all), Q-057 (P-29, P-30), Q-036 (P-24, P-28, P-23), Q-030 (P-51, P-52), Q-053 (P-46, P-47), Q-027 (new P-69 manage categories, P-70 read categories; P-33, P-34, P-44 category rules). DEC-031/Q-058: P-06 requires the verification code. DEC-032: P-03, P-14, P-65 state that invitations are agents-only. DEC-033: P-38, P-40 (no explicit release, all D), P-41 to P-43 (reopen is an action; customers never resolve or close). Now 70 rows. | Business Analyst |
| 0.3 | 2026-12-25 | N-01: P-18, P-19 say "reactivate" applies only to an inactive, previously activated member and never to a pending invitation; P-67 distinguishes first activation. DEC-029: no matrix change (P-03, P-65 remain rate limited; limits per BR-152, NFR-104). | Business Analyst |
| 0.2 | 2026-12-25 | Response to PM review: F-01 (P-01, P-03 existing email creates nothing); F-03 (P-15 pending only); F-04, DEC-028 (P-06, P-14, P-67); F-05 (general DEC-024 rule; P-65 to P-68; dependency table); F-06 (P-65 join, P-66 accept); F-14 (P-47 take it first); F-17 (P-11 agent read removed, now D); F-18 (P-63 operator access not defined, Q-018). Now 68 rows. | Business Analyst |
| 0.1 | 2026-12-25 | Initial draft | Business Analyst |
