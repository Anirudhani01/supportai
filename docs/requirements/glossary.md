---
title: Glossary
owner: Business Analyst
status: Approved
version: 1.2
last_updated: 2026-12-26
reviewed_by: Product Manager; Project Coordinator
approved_by: User, 2026-12-26 (DEC-035); v1.1 change approved under DEC-057/DEC-058 and DEC-036 (owner authority), CHG-004; v1.2 change under DEC-036 (owner authority) applying user decision DEC-073, CHG-008
source_refs: [DEC-073, DEC-057, DEC-059, DEC-060, DEC-061, PRD v1.1 §3, §5, §6, §7, §12, §14, §16, docs/product/success-metrics.md, DEC-016, DEC-019, DEC-023, DEC-024, DEC-025, DEC-027, DEC-028, DEC-029, DEC-030, DEC-031, DEC-032, DEC-033, DEC-034, DEC-035]
---

# Glossary

## Purpose
One meaning for each domain term, consistent with PRD v1.1. Where a term still depends on an open question, the entry says so and cites the question.

## Content

| Term | Definition | Source |
|---|---|---|
| Tenant / organization / workspace | A business using SupportAI. The PRD uses "tenant" for the isolation concept, "organization" for the record, and "workspace" for the customer-facing and staff area of one organization. They refer to the same unit: one isolated set of users, tickets, conversations, knowledge, categories and settings. Teams are not part of a tenant in the MVP. | PRD §5.1, §1 |
| Workspace name | The single unique, URL-safe identifier of an organization, used in the portal address `/w/{workspace-name}`. It is the v1.0 term "slug". 3 to 40 characters; lowercase letters, digits and hyphens only; unique; reserved words blocked; immutable after creation. | ORG-02, Q-045, Q-056 |
| Organization name | The display name of the organization. Distinct from the workspace name. | PRD §6.1 step 3 |
| Support information | The optional free-text support details an organization stores (with organization name and workspace name, the only profile fields). | ORG-03, Q-039 |
| Workspace ready | The state in which the three-step checklist (support information saved, at least one active agent, at least one published article) is complete. Informational only; it never blocks customers. | PRD §6.1, Q-039 |
| Portal | The customer-facing entry point of one organization at `/w/{workspace-name}`. | CUST-01, Q-006 |
| Account (user) | A person's global sign-in identity (email and credential). One account (one login) is shared across companies, with a separate membership per company and no per-company passwords (DEC-073). | PRD §12.1, §12.2, Q-046, DEC-073 |
| Membership | The link between an account and one organization, carrying one role and a status (pending, active or inactive). Tenant permissions come from the membership. | PRD §5.4, §12.1 |
| Active organization | The organization a request is for. For customers it comes from the portal URL and is authorized by the verified membership. There is no workspace switcher in the MVP. | PRD §5.1, §5.4, Q-024 |
| Owner | Tenant role: everything an admin can do, plus managing admins and ownership. An organization may have several owners, added only by an owner; the last active owner cannot be removed. | PRD §5.2, Q-025 |
| Admin | Tenant role that manages agents, customers, knowledge, categories, tickets (including assigning and reassigning any ticket) and analytics of one organization. Cannot change the role of, or deactivate, an owner or another admin. | PRD §5.2, Q-025 |
| Agent | Tenant role that works on tickets assigned to them and on the organization-wide unassigned queue, including taking unassigned tickets. Cannot release tickets to the unassigned queue. | PRD §5.2, Q-043, DEC-033 |
| Staff | Owner, admin and agent together (BA term). | BA |
| Customer | Tenant role of an end user who registers at the workspace portal (or joins it with an existing account) and sees only their own tickets and conversations. Customers are never invited. | PRD §5.2, Q-023, DEC-032 |
| Platform operator | Internal operational role, not a tenant role, with no user interface in the MVP. | PRD §3.2, Q-018 |
| Inactive member | A member whose membership status is inactive; they cannot access the organization's resources. | ORG-05, PRD §17.3 |
| Invite link | A single-use, expiring, revocable link shown to an owner/admin for one pending agent membership. The link alone never activates the account (DEC-028); the invitee must also verify the invited email with a code (DEC-030). Only a hash of the token is stored. Invitations exist only for agents. | Q-003, Q-013, AUTH-11, DEC-028, DEC-030, DEC-031, DEC-032 |
| Verification code | A one-time code sent only to the invited email address of an agent invitation. For a new email the invitee enters it before setting a password; for an existing account with an unverified email the holder enters it after logging in, before accepting (no password is set). It proves they own the mailbox. Never shown to the admin. | DEC-030 (Q-058), DEC-031, DEC-057 |
| Verified email | The state of an account whose email has been proven by a successful agent-invitation verification code or a successful password reset, and by nothing else. Owner signup and customer registration create unverified accounts. An existing account may accept an agent invitation only if its email is verified. | DEC-057, BR-159 |
| Pending membership (inert invitation) | A membership created by an invitation and not yet activated by the holder. It grants no access and creates no active membership (BR-143). | DEC-027 |
| Activation | The first activation of a pending membership by the invitee. An owner or admin can never do it (BR-148). | DEC-028 |
| Reactivation | An owner/admin action that restores access of a membership that was activated and then deactivated (inactive). It never applies to a pending invitation and never sets a credential (BR-031). | ORG-05, N-01 |
| Enumeration (account) | Learning whether an email is registered. The DEC-025 flow discloses it; accepted for the controlled demo (DEC-029, BR-151), mitigated by rate limiting, not eliminated. | DEC-029, RSK-027 |
| "Join this workspace" | The action by which an authenticated account holder, with no membership in an organization, creates their own customer membership in that organization only. No invitation, no email. | DEC-025, DEC-032 |
| Association | Linking an existing account to an organization by a membership. Never authorized by an email address alone (BR-141). | DEC-024 |
| Password reset link | A single-use, time-limited, securely generated link emailed to the registered address so the account holder can set a new password. | AUTH-08, DEC-023 |
| Email catcher | A local development service that receives the MVP's only two emails, the reset email and the agent-invitation verification code (candidate: Mailpit; Architect ADR). | DEC-023, DEC-031, RSK-022 |
| Conversation | A thread of messages between one customer and the AI assistant. At most one ticket is created from a conversation. An escalated or confirmed conversation is not continued with the assistant. | PRD §12.1, Q-028 |
| Message (conversation) | One entry in a conversation, from the customer or the assistant. | PRD §12.1 |
| Eligible conversation | A conversation with at least one customer message and one AI reply. | success-metrics, Q-029 |
| Ticket | A tracked support case with reference, subject, description, category (required), priority, status, customer and optional assignee. | PRD §7.6, Q-027 |
| Ticket reference | The unique human-readable identifier of a ticket: a fixed prefix plus a per-organization sequence number (style of `SUP-000123`). | TKT-02, Q-017 |
| Status | Position of a ticket in its lifecycle. Exactly six: `open`, `assigned`, `in_progress`, `waiting_for_customer`, `resolved`, `closed`. There is no other status. | PRD §7.6, Q-026, DEC-033 |
| Open (status) vs open tickets | `open` is one status (new or returned, unassigned). "Open tickets" or "open backlog" means every ticket not `resolved` or `closed`. | success-metrics, Q-029 |
| Priority | `low`, `medium`, `high`, `urgent`; default `medium`. | PRD §7.6, Q-027 |
| Category | A label for a ticket (required) or an article (optional), taken from the organization's admin-managed list. Seeds: Billing, Technical, Account, Other. | TKT-03, KB-02, Q-027 |
| Category management | The owner/admin screen to create, rename and remove categories. A category in use cannot be deleted; names are unique per organization; at least one category always remains. | Q-027, Q-060, DEC-030, DEC-034 |
| Unassigned queue | The organization-wide list of tickets with no assignee, visible to agents, admins and owners. | Q-009, Q-043 |
| Assignment / reassignment | Setting or changing the staff member responsible for a ticket. Admins and owners may assign any ticket manually; agents may only take unassigned tickets. | TKT-04, Q-004, Q-054 |
| Self-assignment (taking) | An agent assigning an unassigned ticket to themselves. | TKT-13, Q-043 |
| Unassignment | The system returning a ticket to `open` with no assignee when its assignee is deactivated. There is no manual release. | Q-037, DEC-033 |
| Reopen | An action (not a status) that takes a `resolved` ticket back into work: to `in_progress` with the previous assignee if still an active staff member, otherwise to `open` unassigned. Recorded in ticket history. A `closed` ticket cannot be reopened. No time window. | TKT-14, Q-016, DEC-033 |
| Public reply | A ticket message visible to the customer and to staff with access to the ticket. | TKT-06, MSG-02 |
| Internal note | A private ticket message visible only to staff with access to the ticket; never returned by customer-facing APIs. | TKT-07, PRD §5.3 |
| Visibility | The attribute of a ticket message: public or internal. | PRD §12.2 |
| Ticket history | The record of status and assignment changes (including reopen) of one ticket. | TKT-08 |
| Audit event | A recorded important action (ticket status/assignment change; membership/role change). Recorded only; no viewer in the MVP. | AUD-01, AUD-02, Q-038 |
| Escalation | Handing a conversation to a human by creating a ticket from it, when the customer asks, evidence is insufficient, the provider fails (customer offered a ticket) or the model says it cannot answer. | PRD §14.4, Q-032 |
| Escalation event | The single act (the customer's click on "Talk to a human", or the customer accepting the assistant's offer) that creates the ticket from a conversation. The AI never does it alone. | PRD §6.3 AC, Q-028 |
| AI resolution (resolved by AI) | A conversation the customer has confirmed by clicking "This answered my question." An AI reply alone is not a resolution. A confirmed conversation is closed. | AI-13, Q-015, Q-028 |
| Containment | Share of eligible conversations that were customer-confirmed resolved with no ticket created from them. | success-metrics, Q-029 |
| Human escalation rate | Share of conversations requiring support that have a ticket created by escalation. | success-metrics |
| Knowledge article | A tenant-authored piece of knowledge (FAQ or document-derived text) with a state (draft, published, archived) and optional category. | KB-01 |
| Published | An article state in which it is indexed and eligible for retrieval by the assistant. Draft, unpublished, archived and deleted content is never retrieved. | KB-06, PRD §14.3 |
| Archive / unpublish / delete | Lifecycle actions on articles. Archive hides the article from retrieval and keeps it; delete permanently removes the article and its chunks after confirmation. | KB-01, Q-036 |
| Chunk | A piece of an article's text stored with its embedding for retrieval, scoped to the organization and article. | KB-04, KB-05 |
| Embedding | A numeric vector of a chunk or question, generated locally and stored in pgvector, used for similarity search. | KB-05 |
| Retrieval / RAG | Searching the organization's published chunks and passing relevant excerpts to the model to answer. | AI-02, PRD §14.2 |
| Grounded answer | An answer based on retrieved tenant knowledge. How it is verified is open (Q-033). | PRD §6.2, Q-033 |
| Source reference | The article reference shown with an answer so it can be checked. | PRD §7.4 |
| Notification | An in-app message to a member about a trigger (NOT-01, NOT-02, NOT-06, NOT-07, NOT-08). | PRD §7.8, DEC-034 |
| NOT-08 notification | The in-app notification to every active owner, admin and agent of an organization whenever a ticket returns to the unassigned queue: on reopen when the previous assignee is unavailable (T-07 to `open`) and on deactivation of the assignee (T-08). A returned ticket is never requeued silently. | DEC-034, BR-093 |
| Feedback / rating | A customer's rating of a resolved ticket: 1 to 5 stars and an optional comment, one per ticket, not on closed tickets. | CUST-07, Q-030 |
| Satisfaction chart | The basic admin chart of ratings (ANA-06). | ANA-06, Q-048 |
| Open backlog | Count of tickets not `resolved` or `closed`. | success-metrics |
| Rate limiting / throttling | Rejecting requests above a limit to protect login, registration, join, verification codes, chat, upload and other expensive endpoints. Login and reset values are approved (NFR-091, NFR-096); final registration, join and monitoring values are set by the Architect (Q-034, DEC-034), and repeated failures must never lock another person out of registration or join (BR-158). | PRD §15.1, DEC-034 |

## Assumptions (ASM-IDs)
ASM-011, ASM-012, ASM-013, ASM-017 (confirmed, DEC-034), ASM-018 (confirmed, DEC-034).

## Risks (RSK-IDs)
none specific.

## Open questions (Q-IDs)
Q-033.

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 1.2 | 2026-12-26 | Post-approval change (CHG-008), status stays Approved: DEC-036 owner authority applying user decision DEC-073. Account term states the global account model; Outcome A / Outcome B term removed; Q-049 removed from open questions. | Business Analyst |
| 1.1 | 2026-12-26 | Post-approval change (Phase 3 feedback, CHG-004), status stays Approved: change approved under DEC-057 (user), DEC-058 and DEC-036 owner authority. New term Verified email; Verification code extended to the existing-account case. | Business Analyst |
| 1.0 | 2026-12-26 | Approved by the user (DEC-035), applying DEC-034. Category management (Q-060 decided), new term NOT-08 notification, Notification and Rate limiting terms updated. | Business Analyst |
| 1.0-rc | 2026-12-25 | Final pass before the Phase 2 gate. DEC-030 to DEC-033 applied: terms Verification code, Support information, Workspace ready, Category management, Unassignment; updated Workspace name, Owner, Admin, Agent, Customer, Invite link, Email catcher, Conversation, Status (six only), Reopen (an action, DEC-033), Priority, Category, Ticket reference, Escalation event, Archive/delete, Feedback, Rate limiting. | Business Analyst |
| 0.3 | 2026-12-25 | N-01: terms Activation and Reactivation; DEC-029: term Enumeration. | Business Analyst |
| 0.2 | 2026-12-25 | Response to PM review: F-05, F-06 (terms pending membership, "Join this workspace", association; invite link redefined per DEC-028). | Business Analyst |
| 0.1 | 2026-12-25 | Initial draft | Business Analyst |
