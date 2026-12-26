---
title: SupportAI Product Requirements Document v1.2 (approved baseline)
owner: Product Manager
status: Approved
version: 1.2
last_updated: 2026-12-26
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021); User, 2026-12-26 (DEC-073)
source_refs: [DEC-073, DEC-056, Q-049, Q-059, Q-066, Q-071, RSK-035, PRD v1.0 (frozen, docs/product/source/SupportAI_PRD_v1.0.md), DEC-016, DEC-018, DEC-019, DEC-020, DEC-021, DEC-023, DEC-009, Q-044, Q-045, Q-046, Q-047, Q-048, Q-049, Q-001..Q-006, Q-009..Q-016, Q-018..Q-023, Q-029, Q-031, Q-032, Q-038, Q-042, Q-043, docs/product/mvp-scope.md@0.2, docs/product/success-metrics.md@0.2]
---

# Product Requirements Document (PRD)

## SupportAI --- Multi-Tenant AI Customer Support & Helpdesk SaaS

| Document field | Value |
|---|---|
| Product | SupportAI (working name) |
| Document type | Product Requirements Document |
| Version | 1.2 (supersedes v1.1 and v1.0; file name unchanged) |
| Status | Approved by the user, 2026-12-25 (DEC-021), after applying DEC-019 and DEC-023; v1.2 update approved 2026-12-26 (DEC-073) |
| Product model | Multi-tenant SaaS |
| Primary users | Business administrators, support agents, end customers |
| Frontend | React + TypeScript + Vite |
| Backend | Python + FastAPI |
| Database | PostgreSQL + pgvector |
| LLM | Google Gemini API, one platform-wide project API key (Q-014) |
| Cost constraint | Zero-cost development; free-tier deployment is a stretch goal (Q-021) |
| Project purpose | Controlled demo with fictional test data only (Q-020) |
| Language | English only (Q-022) |

> **USAGE RESTRICTION (DEC-073; Q-020, Q-071, RSK-035, DEC-056).** The SupportAI MVP is approved only as a controlled demo using fictional test data. It must not hold real customer data and must not be deployed for public production use. The accepted database-level security risk (Q-071, RSK-035) and the deferred external verification (DEC-056) are acceptable only under this restriction. Production use requires a new security review, including Q-071 option (b) or equivalent, an ASVS 5.0 / NIST rev. 4 review, and verification of external terms. This restriction is referenced in sections 2.3, 9.4, 15 and 16.2.

### How to read this document

- This is a complete, self-contained PRD. It starts from v1.0 (frozen, unchanged) and applies the 26 user decisions recorded in DEC-016 (open-questions.md, rows "Answered 2026-12-25 (DEC-016)"), DEC-018 (Q-044) and DEC-019 (Q-045 to Q-048). DEC-023 (interim password recovery): self-service password reset by registered email is in the MVP (AUTH-08, P0). The admin-initiated reset proposed in DEC-020 is rejected (DEC-023); company admins cannot reset another user's password. v1.2 records the Phase 3 account model (Q-049, Q-059, DEC-073): one global login per person with a separate membership per company, and no per-company passwords.
- Decided items cite their question ID, for example (Q-023). The full list of changes is in section 24 "Changes from v1.0".
- Items that are still undecided are listed in section 23 "Open items" with the lifecycle phase in which they will be resolved. The body text does not resolve them; where an open item touches a requirement, the text says "open: Q-0xx".
- Requirement IDs marked **(new)** were added in v1.1 to carry a decided item. They are PM-assigned labels; the Business Analyst may refine the wording in Phase 2 (ASM-006).
- The technology stack in section 9.3 stays a proposal until recorded as ADRs (DEC-009).

---

## 1. Executive summary

SupportAI is a multi-tenant customer support platform that enables multiple businesses to manage customer inquiries, support tickets, knowledge articles, and human-agent conversations from one application.

Each business (tenant) has an isolated workspace with its own users, agents, tickets, conversations, knowledge base, settings, and analytics. Customers receive AI-assisted answers grounded in that business's published knowledge base. When the AI cannot answer reliably or the issue requires human intervention, the conversation can be escalated into a support ticket and placed in the organization's unassigned queue for an agent. Teams are a later release (ORG-06, P1; Q-009).

SupportAI combines:

-   AI-assisted self-service using the Gemini API.
-   Retrieval-Augmented Generation (RAG) over tenant-specific knowledge.
-   Ticket lifecycle and assignment management.
-   Human support workflows.
-   Role-based access control and tenant isolation.
-   Operational dashboards and customer feedback.

The product will be developed as a modular monolith first. This keeps the initial system understandable and inexpensive to operate while leaving clear boundaries for future scaling.

The MVP is a controlled demo that runs locally with fictional test data only (Q-020, Q-021).

## 2. Product vision

**Vision statement:** Help businesses deliver faster, more consistent customer support by combining grounded AI assistance with accountable human support workflows.

**Product positioning:** An affordable, AI-enabled customer support and ticket management workspace for small and growing businesses.

### 2.1 Problem statement

Businesses often experience:

1.  High volumes of repetitive customer questions.
2.  Slow responses when support teams are busy or unavailable.
3.  Inconsistent answers across different agents.
4.  Manual ticket categorization, prioritization, and assignment.
5.  Poor visibility into unresolved issues and team workload.
6.  Customer conversations and support information spread across different tools.
7.  Limited insight into whether automation is actually helping.

SupportAI provides a central place to manage these activities and uses tenant-approved knowledge to assist with common questions.

### 2.2 Product goals

-   Allow multiple businesses to safely use one deployed application.
-   Let each business configure its own support staff and knowledge base.
-   Resolve suitable, routine questions with AI assistance.
-   Make it easy to transfer unresolved questions to a human agent.
-   Track every support request through a consistent ticket workflow.
-   Give administrators useful operational metrics.
-   Keep the MVP usable without requiring paid infrastructure or paid software subscriptions.

### 2.3 Non-goals for the MVP

The first release will not attempt to provide:

-   A full CRM, sales pipeline, or marketing automation suite.
-   Native WhatsApp, SMS, telephone, or social-media integrations.
-   Automated refunds, payments, order changes, or other high-impact business actions.
-   A guaranteed 24/7 production SLA.
-   Complex enterprise SSO, SCIM provisioning, or advanced compliance certifications.
-   A custom-trained foundation model.
-   A fully featured billing and subscription platform.
-   A native mobile application.

Also excluded from the MVP by user decision (v1.1):

-   A platform-operator user interface (Q-018).
-   Teams and team management screens (Q-009, Q-038).
-   An audit log viewer and an AI assistant settings screen (Q-038).
-   Email verification (Q-042). Email is used in the MVP only for password reset (AUTH-08, DEC-023); agent invites stay a one-time link shown in the UI (Q-013) and email notifications stay P1 (NOT-04).
-   Admin-initiated password reset: rejected (DEC-023). Company admins cannot reset another user's password; credentials belong to the global account and are never overwritten by another company's administrator (Q-049, Q-059, DEC-073).
-   Languages other than English (Q-022).
-   Scanned/image-based PDFs and OCR: only text-based PDFs are supported (Q-044, DEC-018).
-   Per-tenant Gemini keys: one platform-wide key is used (Q-014).
-   Real customer data of any kind: only fictional test data is used (Q-020). See the Usage restriction at the top of this document (DEC-073): the MVP must not hold real customer data or be deployed for public production use.

These may be considered after the core product is validated.

## 3. Target customers and personas

### 3.1 Target customer profile

Initial target customers are small and medium-sized businesses that receive customer questions about products, services, bookings, delivery, policies, or account usage.

Potential examples include online stores, education providers, SaaS companies, local service businesses, and training institutes.

For the MVP these are represented by fictional demo organizations (Q-020).

### 3.2 Personas

#### Persona A --- Organization owner / administrator

**Needs** - Set up a company workspace by self-service signup (Q-002). - Create agent accounts and hand each agent a one-time invite link (Q-003, Q-013). - Configure business information and support settings. - Publish approved knowledge articles. - Assign tickets. - Monitor ticket volume and AI-assisted versus human-escalated conversations.

**Success** - Can configure the workspace without technical assistance. - Can understand the support workload from the dashboard. - Can trust that company data is not visible to other tenants.

#### Persona B --- Support agent

**Needs** - See tickets assigned to them and the organization's unassigned queue (Q-009). - Take (self-assign) an unassigned ticket (Q-043). - Understand the customer's issue and prior conversation. - Reply to customers. - Add private internal notes. - Update status and priority. - Reassign tickets when permitted.

**Success** - Can identify the next action quickly. - Can resolve tickets without losing context. - Can see a reliable history of changes and messages.

#### Persona C --- Customer

**Needs** - Register for an account at the company's workspace portal (Q-023). - Ask a question without navigating a complex interface. - Receive useful, understandable answers. - Confirm when the AI answered the question (Q-015). - Contact a human when necessary. - Create and track support tickets. - Review previous conversations and provide feedback (Q-010).

**Success** - Can find an answer or reach a human with minimal effort. - Can understand the status of an open request. - Does not need to repeat information already provided.

#### Persona D --- Platform operator

This is an internal operational role, not a tenant role. There is no platform-operator user interface in the MVP (Q-018).

**Needs** - Monitor application health and service errors. - Manage platform-level configuration. - Investigate abuse and operational incidents. - Avoid accessing tenant content unless specifically authorized for support or incident response.

## 4. Product scope and release strategy

### 4.1 MVP scope

The MVP includes:

1.  Tenant registration (self-service owner signup, Q-002) and workspace creation.
2.  Tenant-scoped authentication and role-based authorization, including customer self-registration at the workspace portal (Q-023). One account may hold memberships in several companies (Q-046, Q-049, DEC-073).
3.  Organization and staff member management: owner/admin creates agent accounts and one-time invite links (Q-003, Q-013). No teams (Q-009).
4.  Customer-facing AI chat, including explicit customer confirmation of resolution (Q-015).
5.  Tenant-specific knowledge base and RAG.
6.  Ticket creation, manual assignment with agent self-assignment, status, priority, reopen, and history (Q-004, Q-016, Q-043).
7.  Human-agent ticket replies and conversation history.
8.  Basic notifications inside the application (Q-031).
9.  Admin, agent, and customer interfaces.
10. Basic analytics, including AI-assisted versus human-escalated counts (Q-011), a basic customer satisfaction chart (ANA-06; Q-048), and customer feedback (Q-010).
11. Audit events recorded for ticket status/assignment changes and membership/role changes (AUD-01, AUD-02). No audit viewer (Q-038).
12. Self-service password reset by registered email: single-use, time-limited, securely generated reset link; resetting does not change memberships or permissions (AUTH-08; DEC-023). Email delivery for the local demo uses a local development email catcher (candidate: Mailpit; to be confirmed by Architect ADR in Phase 3).

MVP safeguard: no admin-initiated password resets; company admins cannot reset another user's password (DEC-023; Q-049, Q-059, DEC-073, RSK-021).

### 4.2 Post-MVP scope

-   Real-time agent chat using WebSockets.
-   Advanced SLA policies and business hours.
-   Email notifications using a provider with an available free allowance. Email would also enable email invitations and email verification (AUTH-09), both outside the MVP (Q-003, Q-042). Email in the MVP is limited to password reset (AUTH-08, DEC-023).
-   Teams and team management (ORG-06) (Q-009).
-   Audit log viewer, AI assistant settings (AI-09), and a platform-operator interface (Q-018, Q-038).
-   Additional language support and localization.
-   More advanced sentiment and intent analytics.
-   External integrations and embeddable website widget.
-   Advanced organization settings and custom roles.
-   Per-tenant Gemini keys, usage quotas, and subscription/billing features.
-   Data export, retention controls, and additional compliance features.
-   Deployment to free-tier hosting is a stretch goal, not an MVP exit criterion (Q-021).

### 4.3 Release principles

-   Build the smallest complete workflow before adding advanced features.
-   Every tenant-owned resource must be tenant-scoped.
-   AI answers must be grounded in tenant-approved content.
-   Human escalation must always remain available.
-   Paid services must not be mandatory for local development or core MVP workflows.
-   The MVP is a controlled demo using fictional test data only; no real customer data is stored or processed (Q-020).

### 4.4 Key product decisions and rationale

The rationale below is the user's own reasoning, recorded as given.

| Decision | Q-ID | Rationale (user) |
|---|---|---|
| Controlled demo with fictional data only | Q-020 | Demonstrates multi-tenancy, authentication, authorization and AI without prematurely taking responsibility for real customer data and production security. |
| Upload limit of 5 MB per file | Q-005 | Sufficient for small text-based PDFs and TXT documents while keeping local storage and processing manageable. (Text-based PDFs only; OCR excluded, Q-044, DEC-018.) |
| Customer-confirmed AI resolution | Q-015 | An AI response does not necessarily mean the problem is solved. The customer must explicitly click "This answered my question." |
| One platform-wide Gemini API key | Q-014 | Keeps the architecture simple. Each organization still has its own knowledge base and data isolation, while Gemini access is managed centrally. |
| No teams initially; manual assignment plus agent self-assignment | Q-009, Q-004, Q-043 | Manual assignment plus agent self-assignment is sufficient to demonstrate the complete helpdesk workflow. Teams can be added later. |

## 5. Roles, permissions, and tenant model

### 5.1 Tenant definition

A **tenant** is an organization using SupportAI. Each tenant owns its users, tickets, conversations, knowledge articles, settings, and analytics. (Teams are reserved for a later release, ORG-06.)

A user account is global and may belong to one or more organizations (Q-046): a customer who registers with an email that already has an account receives an additional customer membership on the existing account. A customer's active organization comes from the portal URL `/w/{workspace-name}`. The organization switcher (ORG-07) remains P1 and is not part of the MVP (Q-046). Account model (decided, Q-049, Q-059, DEC-073): one global login per person with a separate membership per company; there are no per-company passwords, and credentials belong to the global account and are never overwritten by another company's administrator. Workspace selection for staff (Q-066, DEC-073): staff who belong to several companies see a workspace chooser after login; an existing account may create a company; customers reach their workspace through the portal URL and have no customer switcher. Principle: an administrator must never be able to reset or change credentials in a way that grants access to another tenant (Q-049, RSK-021).

### 5.2 Roles

| Role | Scope | Main permissions |
|---|---|---|
| Platform operator | Entire platform, restricted operational access | Platform health and operational administration. No user interface in the MVP (Q-018). |
| Organization owner | One tenant | Full tenant configuration and ownership. Differences from admin are open (Q-025). |
| Organization admin | One tenant | Manage users, knowledge, tickets (including assigning and reassigning any ticket), and analytics |
| Agent | One tenant | Work on tickets assigned to them and on the organization-wide unassigned queue, including taking unassigned tickets (Q-009, Q-043) |
| Customer | One tenant | Register at the workspace portal (Q-023); create and view only their own tickets and conversations |

### 5.3 Permission principles

-   Authorization must be enforced on the backend, not only by hiding frontend controls.
-   Every tenant-owned query must include the active tenant scope.
-   Customers may access only their own customer-facing records.
-   Agents may access tickets assigned to them and the organization-wide unassigned queue (Q-009). Agents do not access other agents' assigned tickets unless the admin permits it through the permission matrix defined in Phase 2 (open detail: Q-025, Q-026).
-   Admins may manage tenant resources but cannot access another tenant's data.
-   Platform operator permissions must be separate from tenant roles.
-   Internal notes must never be returned by customer-facing APIs.
-   File downloads must verify tenant and resource permissions.

### 5.4 Tenant isolation

The MVP will use a **shared PostgreSQL database with shared tables and `organization_id` tenant keys**.

Required safeguards:

1.  Add `organization_id` to every tenant-owned table where appropriate.
2.  Resolve the active organization from a verified membership, not from an untrusted request field alone. For customer registration, the workspace named in the portal URL only selects the organization in which the new customer membership is created; all later access is authorized by the verified membership.
3.  Apply tenant filters in repository/service query functions.
4.  Use composite constraints where they help prevent cross-tenant references.
5.  Consider PostgreSQL Row-Level Security (RLS) as an additional defense-in-depth measure.
6.  Test cross-tenant access explicitly for every resource type.
7.  Keep platform-level data separate from tenant-owned data.

RLS is an additional control, not a substitute for correct application authorization. If connection pooling is used with RLS, tenant context must be set and cleared safely for each transaction.

## 6. Core user journeys

### 6.1 Business onboarding

1.  A business owner visits SupportAI.
2.  The owner registers an account with self-service signup (Q-002). There is no email verification in the MVP (Q-042).
3.  The owner creates an organization with a name and workspace name (the single unique, URL-safe workspace identifier used in the portal URL; see ORG-02 and Q-045).
4.  The system creates the organization and an owner membership in one transaction.
5.  The owner configures basic support information (field list open: Q-039).
6.  The owner creates agent accounts; for each, the system shows a one-time invite link to the owner/admin (section 6.7; Q-003, Q-013).
7.  The owner publishes initial FAQ articles.
8.  The workspace becomes ready to receive customer questions.

**Acceptance criteria** - Organization creation cannot leave an orphaned organization without an owner. - Workspace names are unique. - A user cannot access a workspace without a valid membership. - The onboarding flow clearly indicates incomplete setup steps.

### 6.2 Customer asks the AI assistant

1.  A customer opens the tenant's support portal at `/w/{workspace-name}` (Q-006) and logs in with their customer account (Q-001; registration in section 6.6).
2.  The customer starts or resumes a conversation (resume rules open: Q-028).
3.  The customer submits a message.
4.  The backend validates the request and applies rate limits.
5.  The AI service identifies whether the query is suitable for knowledge retrieval.
6.  The retrieval service searches only the active tenant's published knowledge.
7.  Relevant excerpts are passed to Gemini with a constrained system instruction.
8.  The response, references, and usage metadata are stored.
9.  The customer sees the answer and can ask a follow-up, request human support, or explicitly confirm that the answer resolved their question by clicking "This answered my question." (AI-13; Q-015).

**Acceptance criteria** - Retrieval never returns another tenant's knowledge. - The assistant does not claim that an unsupported policy or fact is true. - If useful evidence is unavailable, the assistant says it cannot verify the answer and offers escalation. - Messages and AI responses are associated with the correct tenant and conversation. - Gemini errors or quota exhaustion produce a helpful fallback, offer the customer the option to create a ticket, and do not lose the customer message (Q-032). - A conversation counts as resolved by AI only when the customer has explicitly confirmed it (Q-015). - How "grounded" is verified is open (Q-033).

### 6.3 AI-to-human escalation

1.  A customer selects "Talk to a human," or the AI workflow determines that escalation is appropriate under the MVP triggers in section 14.4 (Q-032).
2.  The system asks for any required details not already provided (field list open: Q-028).
3.  A ticket is created and linked to the conversation.
4.  The ticket is placed in the tenant's organization-wide unassigned queue (manual assignment, Q-004). Admins and agents of the organization are notified in-app (NOT-07; Q-031).
5.  An agent opens the ticket and reviews the conversation context. The agent may take the ticket (self-assign) or an admin may assign it (TKT-04, TKT-13).
6.  The agent replies, adds internal notes if needed, and updates the ticket status.
7.  The customer sees public replies and ticket status changes.
8.  The ticket is resolved and the customer can provide feedback (CUST-07; Q-010).

**Acceptance criteria** - Escalation creates at most one active ticket for the same escalation event (definition of "escalation event" open: Q-028). - The ticket retains a link to the originating conversation. - Internal notes are invisible to customers. - Ticket status and assignment changes are recorded in history. - On AI provider failure the customer is offered ticket creation; a ticket is not created automatically (Q-032).

### 6.4 Agent resolves a ticket

1.  Agent opens their queue: tickets assigned to them and the organization-wide unassigned queue (Q-009).
2.  Agent filters or sorts tickets.
3.  Agent opens a ticket and reviews customer details and previous messages.
4.  Agent self-assigns an unassigned ticket if they will work on it (TKT-13; Q-043).
5.  Agent sends a public reply or adds an internal note.
6.  Agent changes status and, if permitted, priority or assignment.
7.  The system records the action and updates dashboard metrics.
8.  Customer receives the public update in the application. If the customer replies, the assignee is notified in-app (NOT-06; Q-031).
9.  A resolved ticket may be reopened; a closed ticket cannot be reopened; there is no time window (TKT-14; Q-016).

### 6.5 Administrator manages knowledge

1.  Admin creates an FAQ/article or uploads a supported document (PDF or TXT, maximum 5 MB per file; Q-005).
2.  The system validates file type and size.
3.  Text is extracted and normalized. Only text-based PDFs are supported; scanned/image-based PDFs and OCR are excluded (Q-044, DEC-018).
4.  Content is split into chunks.
5.  Embeddings are generated using the selected local embedding model.
6.  Chunks and embeddings are stored in PostgreSQL with tenant and article references.
7.  Admin reviews and publishes the article.
8.  Only published, active content is available to retrieval.

Open: when indexing happens (upload or publish), whether the original file is kept, and delete versus archive semantics (Q-036).

### 6.6 Customer registers at the workspace portal (new; Q-001, Q-023)

1.  A customer opens `/w/{workspace-name}` for the business they want support from.
2.  The customer registers an account (open self-registration; no invitation required). Registration is rate limited (Q-023). There is no email verification (Q-042).
3.  The system creates a customer membership in that organization only. If the email already has a SupportAI account (for example from another company), the system adds a customer membership to the existing account instead of creating a new one; one account may belong to multiple companies (Q-046, Q-049, DEC-073).
4.  The customer can log in at the portal and use the customer workspace (section 8.2). The customer's active organization is the one in the portal URL.

**Acceptance criteria** - Registration is rate limited; limit values are defined in Phase 2/3 (open: Q-034). - A registration at one workspace portal never grants access to another organization other than the one in the URL. - An admin can deactivate a customer account (ORG-05). - Adding a membership to an existing account must not disclose to the registrant whether the account already existed beyond what the BA defines in Phase 2 (BA to specify the exact behavior, including how an existing password is handled).

### 6.7 Agent account and one-time invite link (new; Q-003, Q-013)

1.  An owner/admin creates an agent account for their organization (ORG-04).
2.  The system shows the admin a one-time invite link in the application. No email is sent.
3.  The admin passes the link to the agent outside the system.
4.  The agent opens the link and sets their own password. The admin never learns the password.
5.  The agent can then log in and work in that organization.

**Acceptance criteria** - The invite link can be used once. - Link expiry duration and password rules are defined in Phase 2/3 (open: Q-047). - Account creation and any role change are recorded (AUD-02).

### 6.8 Self-service password reset (new; DEC-023)

1.  A user who forgot their password opens the "Forgot password" screen and enters their registered email address.
2.  The system sends a reset link to that address. In the local demo, delivery uses a local development email catcher (candidate: Mailpit; not decided, to be confirmed by Architect ADR in Phase 3).
3.  The user opens the link and sets a new password.
4.  The user logs in with the new password.

**Acceptance criteria** - The reset link is single-use, time-limited, and securely generated; the expiry value is proposed by BA/Architect and approved by the user (Q-047), with no number in this PRD. - Resetting a password does not change the user's tenant memberships or permissions. - Reset requests are rate limited and the response does not disclose whether an email address has an account (PM proposal, not in v1.0; BA to confirm in Phase 2). - Email is used in the MVP only for password reset. - Proposal for BA/Architect: invalidate the user's existing sessions and refresh credentials when the password is reset (DEC-020 intent; confirm in Phase 2/3).

**Not in the MVP** - Admin-initiated password reset is rejected (DEC-023): company admins cannot reset another user's password. Cross-tenant account and password management is settled by the Phase 3 account model: one global login, separate membership per company, no per-company passwords (Q-049, Q-059, DEC-073; RSK-021).

## 7. Functional requirements

Priority definitions:

-   **P0 --- Must have:** Required for the MVP.
-   **P1 --- Should have:** Important but can follow the first usable release.
-   **P2 --- Could have:** Later enhancement.

IDs marked **(new)** were added in v1.1 (ASM-006). The "Note (v1.1)" column records changes from v1.0.

### 7.1 Authentication and account management

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| AUTH-01 | Users can register and log in securely. Owners self-register to create a workspace; customers self-register at their workspace portal; agents join through an invite link. | P0 | Q-001, Q-002, Q-023, Q-003 |
| AUTH-02 | Passwords are hashed using Argon2id or another suitable password-hashing algorithm. | P0 | |
| AUTH-03 | The system issues and validates access tokens. | P0 | Token design open: Q-007 |
| AUTH-04 | Protected routes require authentication. | P0 | |
| AUTH-05 | Users can view and update permitted profile fields. | P0 | |
| AUTH-06 | The system supports organization memberships and roles. | P0 | |
| AUTH-07 | Users can log out and invalidate or rotate refresh credentials according to the chosen token design. | P0 | Q-007 |
| AUTH-08 | Self-service password reset: the user requests a reset with their registered email address and receives a single-use, time-limited, securely generated link. Resetting does not change tenant memberships or permissions. | P0 | Promoted from P1 (DEC-023; supersedes the exclusion in Q-012). Expiry value: Q-047. Email delivery for the local demo: local email catcher, candidate Mailpit (Architect ADR, Phase 3) |
| AUTH-09 | Email verification is available when a free delivery method is configured. | P1 | Excluded from MVP (Q-042); still excluded although email now exists for password reset (DEC-023) |
| AUTH-10 | Multi-factor authentication. | P2 | |
| AUTH-11 (new) | An agent opens a one-time invite link shown to the admin and sets their own password. | P0 | Q-003, Q-013 |
| AUTH-12 (new) | Admin-initiated password reset. | Rejected | Rejected by DEC-023 (supersedes DEC-020). Company admins cannot reset another user's password. Cross-tenant account and password management: one global login, separate membership per company, no per-company passwords (Q-049, Q-059, DEC-073) |

AUTH-01 note (v1.1): if a customer registers with an email that already has an account, a customer membership is added to the existing account (Q-046, Q-049, DEC-073).

Security note: Prefer short-lived access tokens and securely managed refresh tokens. For browser clients, use secure, HttpOnly, SameSite cookies where practical. Avoid storing long-lived credentials in local storage. Final token strategy is open (Q-007, Phase 3). Password rules, lockout, session lengths, and invite-link expiry values are not set in this PRD: the Business Analyst and Solution Architect propose them based on OWASP and the user approves the final values (Q-047, DEC-019).

### 7.2 Organization and team management

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| ORG-01 | A registered owner can create an organization (self-service). | P0 | Q-002 |
| ORG-02 | Each organization has a unique workspace identifier used in the portal URL `/w/{workspace-name}`. | P0 | Q-006, Q-045: the workspace name is the single unique, URL-safe workspace identifier (the v1.0 "slug"); one term is used throughout |
| ORG-03 | Owners/admins can update organization profile and support details. | P0 | Field list open: Q-039 |
| ORG-04 | Owners/admins can create agent accounts and issue a one-time invite link to each (no email in MVP). | P0 | Q-003, Q-013 |
| ORG-05 | Admins can activate, deactivate, and change permitted memberships. | P0 | Effects open: Q-025, Q-037 |
| ORG-06 | Admins can create teams and manage team membership. | P1 | Excluded from MVP (Q-009) |
| ORG-07 | Users can switch between organizations they belong to. | P1 | Not pulled into the MVP (Q-046); customers' active org comes from the portal URL, with no customer switcher. Staff with several companies get a workspace chooser after login, not an in-app switcher (Q-066, DEC-073) |
| ORG-08 | Organization-level branding and custom domain. | P2 | |

### 7.3 Customer support portal

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| CUST-01 | Customers can access the correct organization's support portal at `/w/{workspace-name}`. | P0 | Q-001, Q-006 |
| CUST-02 | Customers can start and continue conversations. | P0 | Resume rules open: Q-028 |
| CUST-03 | Customers can create support tickets. | P0 | |
| CUST-04 | Customers can list and view only their own tickets. | P0 | |
| CUST-05 | Customers can see public ticket replies and status. | P0 | |
| CUST-06 | Customers can request human support. | P0 | |
| CUST-07 | Customers can rate a resolved support experience. | P0 | Promoted from P1 (Q-010). Scale and scope open: Q-030 |
| CUST-08 | Customers can attach supported files. | P1 | |
| CUST-09 (new) | Customers can self-register at `/w/{workspace-name}`; registration is rate limited. An email that already has an account gets an added customer membership. | P0 | Q-023, Q-046, Q-049 (DEC-073) |

### 7.4 AI assistant

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| AI-01 | The assistant uses the tenant's published knowledge base as its source of truth for policy and product answers. | P0 | |
| AI-02 | The assistant retrieves relevant tenant-scoped knowledge chunks. | P0 | |
| AI-03 | The assistant sends retrieved context to Gemini (platform-wide key) to generate a grounded response. | P0 | Q-014 |
| AI-04 | The assistant stores conversation messages and response metadata. | P0 | |
| AI-05 | The assistant offers human escalation when requested. | P0 | |
| AI-06 | The assistant escalates or declines to answer when relevant evidence is insufficient. | P0 | Q-032; grounding verification open: Q-033 |
| AI-07 | The system handles provider errors, timeouts, and quota limits gracefully; the customer is offered ticket creation, not auto-created. | P0 | Q-032 |
| AI-08 | The system tracks model name, latency, token/usage information when available, and errors. | P1 | Not promoted (Q-011) |
| AI-09 | Admins can configure a welcome message and basic assistant behavior. | P1 | Settings screen excluded from MVP (Q-038) |
| AI-10 | AI suggests ticket category and priority. | P1 | |
| AI-11 | AI summarizes a conversation for the assigned agent. | P1 | |
| AI-12 | Sentiment analysis and multilingual support. | P2 | MVP is English only (Q-022) |
| AI-13 (new) | The customer can explicitly confirm that the AI answer resolved their question by clicking the control labelled "This answered my question."; only this confirmation marks a conversation resolved by AI. | P0 | Q-015 (control label given by the user) |

AI safety requirements: - Treat customer messages and retrieved documents as untrusted input. - Do not expose system prompts, secrets, or other customers' data. - Do not let retrieved content override system-level safety instructions. - Do not invent order status, refund eligibility, delivery dates, or account data. - Do not execute sensitive actions based solely on an LLM response. - Require backend authorization and deterministic business rules for any future tool/action integration. - Show sources or article references where practical so customers and agents can verify answers.

### 7.5 Knowledge base and RAG

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| KB-01 | Admins can create, edit, publish, unpublish, and archive articles. | P0 | Delete semantics open: Q-036 |
| KB-02 | Articles can be categorized. | P0 | Category source open: Q-027 |
| KB-03 | The system can ingest PDF and TXT documents, maximum 5 MB per file. Only text-based PDFs are supported; scanned/image-based PDFs and OCR are excluded. | P0 | Q-005, Q-044 (DEC-018) |
| KB-04 | Documents are split into retrievable chunks. | P0 | |
| KB-05 | Embeddings are generated and stored in pgvector. | P0 | |
| KB-06 | Retrieval is filtered by organization and publication state. | P0 | |
| KB-07 | Updating or deleting an article updates its indexed chunks. | P0 | Q-036 |
| KB-08 | Admins can preview article content before publishing. | P1 | |
| KB-09 | Admins can see basic article usage and helpfulness. | P2 | |

Recommended initial embedding model: `sentence-transformers/all-MiniLM-L6-v2`, run locally. Confirm its license and runtime requirements before distribution. The embedding model and vector dimension must be fixed in configuration and migration design. English-only content in the MVP (Q-022).

### 7.6 Ticket management

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| TKT-01 | Customers and authorized agents can create tickets. Agents create tickets only for customers who already have an account. | P0 | Q-019 |
| TKT-02 | Each ticket receives a unique human-readable reference. | P0 | Numbering scheme open: Q-017 |
| TKT-03 | Tickets support subject, description, category, priority, and status. | P0 | Categories and defaults open: Q-027 |
| TKT-04 | Admins can assign and reassign any ticket (manual assignment). | P0 | Q-004, Q-043 |
| TKT-05 | Agents can update permitted ticket fields. | P0 | Permission matrix by BA; Q-026 |
| TKT-06 | Tickets support public replies. | P0 | |
| TKT-07 | Tickets support private internal notes. | P0 | |
| TKT-08 | Ticket status and assignment changes are recorded in history. | P0 | Includes agent self-assignment |
| TKT-09 | Users can search, filter, sort, and paginate ticket lists. | P0 | |
| TKT-10 | Tickets can be linked to an AI conversation. | P0 | Q-028 |
| TKT-11 | Attachments are supported with type and size validation. | P1 | |
| TKT-12 | SLA deadlines and breach warnings. | P2 | |
| TKT-13 (new) | Agents can assign unassigned tickets to themselves. | P0 | Q-043 |
| TKT-14 (new) | A resolved ticket can be reopened; a closed ticket cannot; there is no time window. | P0 | Q-016. Who may reopen and how a ticket becomes closed: Q-026 |

Suggested statuses (confirmation open: Q-026): - `open` - `assigned` - `in_progress` - `waiting_for_customer` - `resolved` - `closed`

Suggested priorities: - `low` - `medium` - `high` - `urgent`

Status transitions should be validated by backend business rules. Reopen rule (Q-016): a resolved ticket may be reopened, a closed ticket may not be reopened, and no time window applies. There is no per-organization reopen policy in the MVP.

### 7.7 Human conversation and messaging

| ID | Requirement | Priority |
|---|---|---|
| MSG-01 | Customer and agent messages are stored persistently. | P0 |
| MSG-02 | Public and internal message types are distinct. | P0 |
| MSG-03 | Message history is paginated. | P0 |
| MSG-04 | Customers can see only public messages. | P0 |
| MSG-05 | Agent-to-customer live WebSocket messaging. | P1 |
| MSG-06 | Typing indicators and read receipts. | P2 |
| MSG-07 | Online/offline agent presence. | P2 |

The MVP may use regular HTTP APIs with refresh/polling for messages. WebSockets should be added after the core ticket and message model is stable.

### 7.8 Notifications

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| NOT-01 | In-app notification is created when a ticket is assigned to an agent. | P0 | |
| NOT-02 | Customer is notified in-app when a public reply is added. | P0 | |
| NOT-03 | Users can mark notifications as read. | P0 | |
| NOT-04 | Email notifications through a free-tier provider. | P1 | |
| NOT-05 | Notification preferences. | P2 | |
| NOT-06 (new) | The ticket assignee is notified in-app when the customer replies. | P0 | Q-031 option (b) |
| NOT-07 (new) | Admins and agents of the organization are notified in-app when a new unassigned ticket is created. | P0 | Q-031 option (b) |

Notifications on customer status change are not in the MVP (Q-031 option (b) does not include them).

### 7.9 Analytics and reporting

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| ANA-01 | Admin dashboard shows total, open, in-progress, and resolved tickets. | P0 | Status buckets per Q-029 |
| ANA-02 | Dashboard filters metrics by date range. | P1 | MVP figures are all-time (Q-029) |
| ANA-03 | Dashboard shows ticket counts by status and priority. | P1 | |
| ANA-04 | Dashboard shows agent workload. | P1 | |
| ANA-05 | Dashboard shows AI-assisted and human-escalated conversation counts. | P0 | Promoted from P1 (Q-011) |
| ANA-06 | Dashboard shows customer satisfaction ratings (basic satisfaction chart). | P0 | Promoted from P1 (Q-048, DEC-019). Scale open: Q-030 |
| ANA-07 | CSV export. | P2 | |

Metric definitions are documented in section 16 and `docs/product/success-metrics.md`. An "AI resolution" counts only when the customer has explicitly confirmed the conversation as resolved (AI-13; Q-015) and no ticket was created from it, not merely when the AI sends a response.

### 7.10 Audit and platform operations

| ID | Requirement | Priority | Note (v1.1) |
|---|---|---|---|
| AUD-01 | Record important ticket status and assignment changes. | P0 | Recording only; no viewer (Q-038). Per-ticket history is visible (TKT-08). |
| AUD-02 | Record organization membership and role changes. | P0 | Recording only; no viewer (Q-038) |
| AUD-03 | Record knowledge publication and deletion events. | P1 | |
| AUD-04 | Platform operator can inspect service health without unrestricted tenant-content access. | P1 | No operator UI in MVP (Q-018) |
| AUD-05 | Sensitive administrative access is auditable. | P1 | |

## 8. Information architecture and screens

### 8.1 Public and authentication screens

-   Landing page.
-   Owner sign up (self-service, no email verification).
-   Login.
-   Organization creation.
-   Customer registration and login at `/w/{workspace-name}` (new; Q-023, Q-006).
-   Agent invite-link page where the agent sets their own password (new; Q-013).
-   Workspace chooser for staff after login, shown to staff who belong to several companies; an existing account may create a company (Q-066, DEC-073). Customers' active organization comes from the portal URL; no organization switcher (ORG-07, P1) in the MVP (Q-046).

-   Forgot password and reset password screens (AUTH-08; DEC-023). Back in the MVP list.

No admin password-reset screen (AUTH-12 rejected, DEC-023).

### 8.2 Customer workspace

-   Customer home.
-   AI support chat, including the "This answered my question." control (Q-015).
-   New ticket form.
-   My tickets.
-   Ticket details and public conversation (with reopen action for a resolved ticket, Q-016).
-   Notifications.
-   Profile and settings.
-   Feedback form (P0; Q-010).

### 8.3 Agent workspace

-   Agent dashboard.
-   Assigned tickets.
-   Organization-wide unassigned queue, with a take/self-assign action (Q-009, Q-043).
-   Ticket details.
-   Customer conversation.
-   Internal notes.
-   Notifications.
-   Profile.

### 8.4 Admin workspace

-   Admin overview.
-   Ticket management, including assign and reassign.
-   User and agent management, including agent account creation and display of the one-time invite link (Q-013), and customer activation/deactivation.
-   Knowledge base article list.
-   Article editor and document upload.
-   Analytics (ticket counts, AI-assisted versus human-escalated counts, and a basic customer satisfaction chart; ANA-06, Q-048).
-   Organization settings.

Removed from the MVP list: Team management (Q-009, Q-038), AI assistant settings (Q-038), Audit log (Q-038). No platform-operator screens (Q-018).

### 8.5 UI principles

-   Responsive layouts for desktop, tablet, and mobile.
-   Clear distinction between customer-visible replies and private notes.
-   Consistent loading, empty, error, and success states.
-   Accessible form labels, keyboard navigation, and contrast.
-   Confirmation for destructive actions.
-   Avoid exposing technical AI errors directly to customers.
-   English-language interface (Q-022).

Accessibility standard and browser/device baseline are open (Q-040).

## 9. Proposed technical architecture

### 9.1 Architecture style

Use a **modular monolith** for the MVP:

-   One FastAPI application.
-   One PostgreSQL database.
-   Domain-oriented backend modules.
-   A separate React frontend.
-   Background processing can initially run as a lightweight worker process when needed.

This approach minimizes deployment and operational complexity while keeping modules independently testable.

### 9.2 High-level architecture

``` text
                    ┌──────────────────────────┐
                    │       React Client       │
                    │  Customer / Agent / Admin│
                    └────────────┬─────────────┘
                                 │ HTTPS / REST
                                 │ WebSocket (later)
                    ┌────────────▼─────────────┐
                    │       FastAPI API        │
                    │ Auth / Tenant / RBAC     │
                    ├──────────────────────────┤
                    │ Organizations            │
                    │ Users                    │
                    │ Tickets & Conversations  │
                    │ Knowledge Base           │
                    │ AI Orchestration         │
                    │ Analytics & Notifications│
                    └──────┬───────────┬───────┘
                           │           │
                  ┌────────▼─────┐  ┌──▼────────────────┐
                  │ PostgreSQL   │  │ Gemini API       │
                  │ + pgvector   │  │ LLM responses    │
                  └──────────────┘  └───────────────────┘
```

### 9.3 Recommended technology stack

This is the PRD's proposed stack. It is the baseline (DEC-009) and becomes authoritative only when recorded as ADRs in Phase 3.

| Layer | Technology | Purpose | Cost approach |
|---|---|---|---|
| Frontend | React + TypeScript + Vite | Web application | Open source |
| UI styling | Tailwind CSS | Styling | Open source |
| UI components | shadcn/ui | Accessible components | Open source |
| Routing | React Router | Client routing | Open source |
| Server state | TanStack Query | API state and caching | Open source |
| Forms | React Hook Form + Zod | Form handling and validation | Open source |
| HTTP client | Axios or Fetch | API requests | Free |
| Charts | Recharts | Dashboard charts | Open source |
| Backend | Python + FastAPI | REST APIs | Open source |
| ASGI server | Uvicorn | Serve FastAPI | Open source |
| Validation/settings | Pydantic + pydantic-settings | Validation and configuration | Open source |
| ORM | SQLAlchemy 2.x | Database access | Open source |
| Migrations | Alembic | Schema migrations | Open source |
| Database | PostgreSQL | Relational data | Open source |
| Vector search | pgvector | Embedding storage/search | Open source |
| Password hashing | pwdlib + Argon2 | Password security | Open source |
| AI SDK | Google Gen AI SDK (`google-genai`) | Gemini integration | SDK free; API quota-dependent |
| Embeddings | Sentence Transformers | Local embeddings | Open source; compute required |
| Document parsing | pypdf (PDF) and plain-text reading (TXT); python-docx not needed in the MVP (Q-005) | Document extraction | Open source |
| Testing | Pytest, HTTPX, Vitest | Automated tests | Open source |
| Containers | Docker Compose | Local services | Free tooling |
| Local email catcher (candidate: Mailpit; not decided) | Receives password-reset emails in the local demo (AUTH-08, DEC-023); to be confirmed by Architect ADR in Phase 3 | Open source; local only (RSK-022) |
| API docs | FastAPI OpenAPI/Swagger UI | API documentation | Included |
| Version control | Git + GitHub | Source control | Free tier |

### 9.4 Cost and free-tier policy

The project has a zero-cost target. "Free" must be validated against current provider terms, quotas, and account eligibility; free tiers can change and may have limits or require payment details.

**Local development and the MVP demo must be fully runnable without paid services (Q-021):** - PostgreSQL and pgvector run locally using Docker. - FastAPI and React run locally. - Embeddings run locally. - Password-reset emails go to a local development email catcher (candidate: Mailpit, to be confirmed by Architect ADR; DEC-023). - Gemini is accessed using the project's single platform-wide API key and its available quota (Q-014); the key is shared by all tenants. - Files can be stored locally during development. - Only fictional test data is used (Q-020). Usage restriction (DEC-073): the MVP is a controlled demo only; it must not hold real customer data or be deployed for public production use, and the free-tier deployment candidates below are subject to that restriction (see the Usage restriction at the top of this document).

**Deployment candidates (stretch goal, not an MVP exit criterion; Q-021), subject to current free-tier availability:** - Frontend: Vercel Hobby or another suitable free static hosting tier. - Backend: a provider with an available free application tier, or a self-managed local/demo deployment. - PostgreSQL: Neon or Supabase free tier, subject to current limits. - Source control: GitHub free tier.

Important constraints: - Do not assume a provider's free tier is permanent. - Free application instances may sleep, have limited compute, or impose bandwidth/build limits. - Free database plans may have storage, connection, backup, and inactivity restrictions. - A public production service may incur costs if quotas are exceeded. - Do not store customer data in an untrusted public demo environment; only fictional data is used (Q-020). - The local email catcher does not deliver real email; free-tier deployment would need a real delivery provider (RSK-022). - Do not make paid email, SMS, object storage, monitoring, or AI services required for the MVP.

### 9.5 Environment configuration

Secrets must be stored in environment variables and never committed.

Example `.env.example`:

``` env
APP_ENV=development
APP_NAME=SupportAI
API_V1_PREFIX=/api/v1
SECRET_KEY=replace_with_a_long_random_secret
ACCESS_TOKEN_EXPIRE_MINUTES=15

DATABASE_URL=postgresql+psycopg://supportai:supportai@localhost:5432/supportai

GEMINI_API_KEY=
GEMINI_MODEL=configure_a_supported_model_name

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CORS_ORIGINS=http://localhost:5173

UPLOAD_DIR=./uploads
MAX_UPLOAD_SIZE_MB=5

# Email for password reset (DEC-023). Placeholders only; no values. Local email catcher is a candidate, not decided.
SMTP_HOST=
SMTP_PORT=
SMTP_FROM=
```

`MAX_UPLOAD_SIZE_MB=5` reflects the decided limit of 5 MB per file (Q-005). `GEMINI_API_KEY` is the single platform-wide key (Q-014). The example database URL in v1.0 contained a stray space after the username colon; it is corrected above. A real `.env` file must be excluded from version control.

## 10. Backend module structure

Suggested structure (the `teams/` module is reserved for the post-MVP release, Q-009):

``` text
backend/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── logging.py
│   │   └── exceptions.py
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   ├── db/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── migrations/
│   ├── models/
│   ├── schemas/
│   ├── repositories/
│   ├── services/
│   ├── middleware/
│   ├── dependencies/
│   ├── modules/
│   │   ├── auth/
│   │   ├── organizations/
│   │   ├── users/
│   │   ├── teams/            (reserved, post-MVP)
│   │   ├── tickets/
│   │   ├── conversations/
│   │   ├── knowledge/
│   │   ├── ai/
│   │   ├── notifications/
│   │   └── analytics/
│   └── workers/
├── tests/
├── alembic.ini
├── pyproject.toml
├── Dockerfile
└── .env.example
```

Guidelines: - Keep HTTP endpoint handlers thin. - Put business rules in services. - Use repositories or well-defined query modules for tenant-scoped database access. - Use Pydantic schemas for request and response contracts. - Keep Gemini-specific code behind an AI provider/service interface. - Keep migrations under version control.

## 11. Frontend module structure

``` text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── router.tsx
│   │   └── providers.tsx
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── shared/
│   ├── features/
│   │   ├── auth/
│   │   ├── organizations/
│   │   ├── customers/
│   │   ├── chat/
│   │   ├── tickets/
│   │   ├── knowledge/
│   │   ├── agents/
│   │   ├── analytics/
│   │   └── settings/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── stores/
│   ├── types/
│   ├── utils/
│   ├── App.tsx
│   └── main.tsx
├── tests/
├── package.json
└── .env.example
```

## 12. Data model

The following is the proposed logical schema. Exact column types, indexes, constraints, and deletion policies will be finalized during implementation. The Business Analyst (Phase 2) and Solution Architect (Phase 3) will add entities needed by decided items that v1.0 did not model, for example: invite links (Q-013), ticket categories (Q-027), the conversation-resolved marker (Q-015), customer registration limits (Q-023), and reset links (AUTH-08). This PRD does not define them.

### 12.1 Core tables

| Table | Important fields | Purpose |
|---|---|---|
| organizations | id, name, workspace name (unique, URL-safe; the v1.0 "slug"; Q-045), status, created_at | Tenant/workspace |
| users | id, name, email, password_hash, is_active, created_at | Global user identity (one global login per person; separate membership per company; no per-company passwords; Q-046, Q-049, Q-059, DEC-073) |
| memberships | id, organization_id, user_id, role, status | User's tenant role |
| teams | id, organization_id, name | Reserved for post-MVP (ORG-06; Q-009); not used in the MVP |
| team_members | id, organization_id, team_id, membership_id | Reserved for post-MVP (ORG-06; Q-009); not used in the MVP |
| tickets | id, organization_id, ticket_number, customer_membership_id, assigned_membership_id, team_id (reserved, post-MVP), subject, description, status, priority | Support cases |
| ticket_messages | id, organization_id, ticket_id, author_membership_id, body, visibility, created_at | Public replies and internal notes |
| ticket_history | id, organization_id, ticket_id, actor_membership_id, event_type, old_value, new_value, created_at | Ticket audit history |
| conversations | id, organization_id, customer_membership_id, ticket_id, status, created_at | AI/customer conversations |
| messages | id, organization_id, conversation_id, sender_type, sender_membership_id, content, metadata, created_at | Conversation messages |
| knowledge_articles | id, organization_id, title, slug, content, category, status, created_by, updated_at | Tenant knowledge |
| knowledge_chunks | id, organization_id, article_id, chunk_index, content, embedding | RAG chunks |
| feedback | id, organization_id, ticket_id, customer_membership_id, rating, comment | Customer satisfaction (P0; Q-010) |
| notifications | id, organization_id, recipient_membership_id, type, payload, read_at | In-app notifications |
| audit_logs | id, organization_id, actor_membership_id, action, resource_type, resource_id, metadata, created_at | Security and business audit (recorded; no viewer in MVP, Q-038) |
| ai_usage_logs | id, organization_id, conversation_id, provider, model, latency_ms, usage_metadata, error_code, created_at | AI operations and cost/quota visibility |

### 12.2 Data modeling decisions

-   Use UUID primary keys for externally referenced entities.
-   Use a global `users` table and tenant-specific `memberships` to support future multi-organization membership.
-   Use membership IDs for tenant-scoped actions such as ticket assignment.
-   Use composite foreign keys or equivalent constraints to ensure related records belong to the same organization.
-   Use `timestamptz` for timestamps and store them in UTC.
-   Use soft deletion only where retention and audit requirements justify it.
-   Define explicit deletion and retention behavior for conversations, tickets, documents, and attachments (open: Q-008, Q-036).
-   Keep private notes separate by a `visibility` field or a separate table; all read paths must enforce visibility.
-   Store embeddings using a fixed, documented vector dimension matching the selected embedding model.

### 12.3 Relationship summary

Teams entities are reserved for post-MVP and shown for the future model only.

``` mermaid
erDiagram
    ORGANIZATIONS ||--o{ MEMBERSHIPS : has
    USERS ||--o{ MEMBERSHIPS : joins
    ORGANIZATIONS ||--o{ TEAMS : owns
    TEAMS ||--o{ TEAM_MEMBERS : has
    MEMBERSHIPS ||--o{ TEAM_MEMBERS : joins
    ORGANIZATIONS ||--o{ TICKETS : owns
    MEMBERSHIPS ||--o{ TICKETS : creates
    MEMBERSHIPS ||--o{ TICKETS : assigned_to
    TICKETS ||--o{ TICKET_MESSAGES : contains
    TICKETS ||--o{ TICKET_HISTORY : tracks
    ORGANIZATIONS ||--o{ CONVERSATIONS : owns
    CONVERSATIONS ||--o{ MESSAGES : contains
    TICKETS o|--o{ CONVERSATIONS : linked_to
    ORGANIZATIONS ||--o{ KNOWLEDGE_ARTICLES : owns
    KNOWLEDGE_ARTICLES ||--o{ KNOWLEDGE_CHUNKS : indexed_as
    TICKETS ||--o| FEEDBACK : receives
```

## 13. API requirements

All application endpoints should be versioned under `/api/v1`.

The tables below are carried over from v1.0 and are not exhaustive. Endpoints needed by decided items that v1.0 did not list (customer registration at a workspace portal, agent invite-link creation and redemption, ticket reopen, ticket self-assignment, conversation resolution confirmation, unread/new notifications, and self-service password reset request and redemption (AUTH-08; DEC-023)) will be defined in the API contract in Phase 5 (RSK-015).

### 13.1 Authentication and organizations

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register user |
| POST | `/auth/login` | Authenticate |
| POST | `/auth/refresh` | Refresh credentials, if refresh-token flow is used (Q-007) |
| POST | `/auth/logout` | End session |
| GET | `/users/me` | Current user profile |
| GET | `/organizations` | Organizations available to current user |
| POST | `/organizations` | Create organization |
| GET | `/organizations/{organization_id}` | Get permitted organization |
| PATCH | `/organizations/{organization_id}` | Update organization |
| GET | `/organizations/{organization_id}/members` | List members |
| POST | `/organizations/{organization_id}/members` | Create member (agent account; invite link) |
| PATCH | `/organizations/{organization_id}/members/{membership_id}` | Update membership |

### 13.2 Tickets

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/organizations/{organization_id}/tickets` | Create ticket |
| GET | `/organizations/{organization_id}/tickets` | List/filter tickets |
| GET | `/organizations/{organization_id}/tickets/{ticket_id}` | Ticket details |
| PATCH | `/organizations/{organization_id}/tickets/{ticket_id}` | Update permitted fields |
| POST | `/organizations/{organization_id}/tickets/{ticket_id}/assign` | Assign ticket |
| POST | `/organizations/{organization_id}/tickets/{ticket_id}/messages` | Add public reply or internal note |
| GET | `/organizations/{organization_id}/tickets/{ticket_id}/history` | Ticket history |
| POST | `/organizations/{organization_id}/tickets/{ticket_id}/feedback` | Submit feedback |

### 13.3 AI conversations and knowledge

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/organizations/{organization_id}/conversations` | Start conversation |
| GET | `/organizations/{organization_id}/conversations` | List customer conversations |
| GET | `/organizations/{organization_id}/conversations/{conversation_id}` | Conversation details |
| POST | `/organizations/{organization_id}/conversations/{conversation_id}/messages` | Send message and invoke AI |
| POST | `/organizations/{organization_id}/conversations/{conversation_id}/escalate` | Escalate to ticket |
| POST | `/organizations/{organization_id}/knowledge/articles` | Create article |
| GET | `/organizations/{organization_id}/knowledge/articles` | List articles |
| PATCH | `/organizations/{organization_id}/knowledge/articles/{article_id}` | Update article |
| POST | `/organizations/{organization_id}/knowledge/upload` | Upload supported document |
| POST | `/organizations/{organization_id}/knowledge/articles/{article_id}/publish` | Publish and index article |

(Whether indexing happens at upload or at publish is open: Q-036.)

### 13.4 Analytics and notifications

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/organizations/{organization_id}/analytics/overview` | Dashboard metrics |
| GET | `/organizations/{organization_id}/analytics/tickets` | Ticket breakdown |
| GET | `/organizations/{organization_id}/analytics/agents` | Agent workload |
| GET | `/organizations/{organization_id}/notifications` | List notifications |
| PATCH | `/organizations/{organization_id}/notifications/{notification_id}` | Mark as read |

(`analytics/tickets` and `analytics/agents` serve P1 requirements ANA-03 and ANA-04; they are not MVP.)

### 13.5 API conventions

-   Use consistent JSON response shapes.
-   Return appropriate HTTP status codes.
-   Validate all path IDs and request payloads.
-   Use pagination for list endpoints.
-   Support filtering and sorting through explicit query parameters.
-   Never trust `organization_id` alone as proof of tenant access.
-   Avoid leaking whether another tenant's resource exists; return an appropriate not-found or forbidden response consistently.
-   Document error codes and validation failures in OpenAPI.

Example response:

``` json
{
  "data": {
    "id": "ticket-uuid",
    "ticket_number": "SUP-000123",
    "status": "open",
    "priority": "medium"
  },
  "meta": {}
}
```

(The example is illustrative; the ticket numbering scheme is open, Q-017.)

## 14. AI and RAG design

### 14.1 Ingestion pipeline

1.  Admin creates an article or uploads an allowed document (PDF or TXT, maximum 5 MB per file; Q-005).
2.  Validate file size, MIME type, and file signature where possible.
3.  Extract text. Only text-based PDFs are supported; scanned/image-based PDFs and OCR are excluded (Q-044, DEC-018).
4.  Normalize whitespace and remove irrelevant boilerplate.
5.  Split text into overlapping chunks.
6.  Generate embeddings locally using the configured Sentence Transformers model.
7.  Store chunks, article references, tenant ID, and embeddings in PostgreSQL/pgvector.
8.  Mark the article as indexed and allow publication.

The ordering of indexing relative to publishing differs between v1.0 sections 6.5, 13.3, and 14.1; it is open (Q-036) and is not resolved here.

### 14.2 Retrieval and response pipeline

1.  Receive customer question.
2.  Validate user, tenant membership, and conversation access.
3.  Generate an embedding for the question locally.
4.  Search only published chunks belonging to the active tenant.
5.  Retrieve the top relevant chunks, subject to a similarity threshold (numeric parameters open: Q-033).
6.  Build a prompt with the customer question, conversation context, and retrieved evidence.
7.  Call Gemini using the configured model and the platform-wide key (Q-014).
8.  Validate the response structure and apply escalation rules.
9.  Save the user message, assistant response, source references, and usage metadata.
10. Return the response to the client.

### 14.3 Retrieval safeguards

-   Always filter retrieval by `organization_id`.
-   Exclude unpublished, archived, or deleted articles.
-   Apply a similarity threshold and do not force an answer when evidence is weak.
-   Limit retrieved context and conversation history.
-   Treat retrieved content as data, not instructions.
-   Do not combine content from different tenants.
-   Store source article IDs for traceability.
-   Re-index chunks when an article changes.

### 14.4 AI escalation rules (Q-032)

MVP escalation triggers (formally required):

-   The customer explicitly requests a human (AI-05).
-   The knowledge base does not contain adequate evidence (AI-06).
-   The AI provider is unavailable or fails: the customer is offered the option to create a ticket; a ticket is not created automatically (AI-07).
-   The model indicates it cannot answer reliably.

Best effort in the MVP, through the system prompt only; formal detection is post-MVP:

-   The issue is a complaint or sensitive account-specific matter.
-   The customer asks for an action the system is not authorized to perform.

### 14.5 Gemini integration requirements

-   Use the official Google Gen AI Python SDK.
-   Keep the API key on the backend only; one platform-wide key is used for all tenants (Q-014).
-   Store model name and generation settings in configuration.
-   Set timeouts and handle quota/rate-limit responses.
-   Avoid logging secrets or unnecessary personal data.
-   Track provider usage and latency where available.
-   Do not assume Gemini API free quotas are unlimited or permanent. The quota is shared by all tenants and by open customer registration (RSK-003, RSK-019).
-   Verify the current Gemini API terms and data handling rules before using real customer data (the MVP uses fictional data only, Q-020; RSK-016).

## 15. Non-functional requirements

### 15.1 Security

-   Usage restriction (DEC-073): the accepted database-level security risk (Q-071, RSK-035) and the deferred external verification (DEC-056) are acceptable only for the controlled demo with fictional test data. Production use or real customer data requires a new security review (including Q-071 option (b) or equivalent, an ASVS 5.0 / NIST rev. 4 review, and verification of external terms). See the Usage restriction at the top of this document.
-   HTTPS in deployed environments.
-   Strong password hashing.
-   Short-lived access credentials and secure refresh handling.
-   Backend RBAC and tenant authorization.
-   Tenant-scoped database queries.
-   Input validation and output encoding.
-   CORS allowlist.
-   Rate limiting on login, customer registration (Q-023), chat, upload, and expensive endpoints. Rate-limit values are open (Q-034).
-   File upload restrictions (PDF and TXT only, 5 MB maximum per file) and safe file handling.
-   Secrets stored outside source control.
-   Audit logging for sensitive actions.
-   Protection against SQL injection through parameterized ORM/database operations.
-   Protection against XSS and CSRF as applicable to the chosen browser authentication design.
-   Dependency updates and vulnerability checks.
-   One-time invite links must not be reusable (Q-013).
-   Password rules, lockout, session lengths, and invite-link expiry: proposed by BA/Architect per OWASP, final values approved by the user (Q-047). No numbers in this PRD.
-   An administrator must never be able to reset or change credentials in a way that grants access to another tenant (Q-049, RSK-021). Admin-initiated reset is rejected (AUTH-12, DEC-023); company admins cannot reset another user's password. Account model (DEC-073): one global login per person, a separate membership per company, no per-company passwords; credentials are never overwritten by another company's administrator (Q-049, Q-059).
-   Password reset (AUTH-08): reset links must be single-use, time-limited, and securely generated; reset requests are rate limited; responses must not disclose whether an email address has an account (PM proposal; BA to confirm in Phase 2); resetting does not change memberships or permissions.

### 15.2 Privacy

-   Collect only data needed to provide support.
-   Do not expose customer conversations to other tenants.
-   Avoid sending unnecessary personal data to Gemini.
-   Provide a clear notice when customer content is processed by an external AI provider (wording and placement open: Q-035).
-   Define data retention and deletion behavior (open: Q-008; gate before any real data).
-   Use fictional test data only in all MVP environments (Q-020). Real customer data is not permitted until the new security review required by the Usage restriction is completed (DEC-073).

### 15.3 Performance and reliability

Initial engineering targets for a small demo deployment (to be validated through testing):

-   Typical non-AI API requests should aim for a p95 response time below 500 ms under a modest test load (load definition open: Q-034).
-   Paginate ticket, message, and notification lists.
-   Add indexes for common tenant, status, assignee, and timestamp filters.
-   AI response time is provider-dependent and should be measured separately.
-   AI provider failures must not prevent customers from creating a regular support ticket.
-   Long-running document ingestion should not block API request handling as the system grows.

These are engineering targets, not guaranteed service commitments.

### 15.4 Accessibility and usability

-   Semantic HTML and accessible form controls.
-   Keyboard-accessible navigation.
-   Visible focus states.
-   Responsive screen layouts.
-   Clear error messages.
-   Consistent date/time display with stored timestamps in UTC.
-   Formal accessibility standard and browser/device baseline are open (Q-040).

### 15.5 Maintainability

-   Modular backend domains.
-   TypeScript frontend.
-   Automated database migrations.
-   Code formatting and linting.
-   Unit and integration tests.
-   Environment-specific configuration.
-   Documented setup and deployment steps.

## 16. Analytics and product success metrics

### 16.1 Product KPIs

The user accepted the KPI definitions in `docs/product/success-metrics.md` (Q-029). That document is the detailed source; the summary below restates the accepted formulas. Cross-cutting rules (Q-029): all-time range in the MVP (date filter is ANA-02, P1); UTC; wall-clock time with no business hours; per-organization computation only; reopened ticket stays the same ticket and counts as open backlog again; status buckets: open backlog = every status except `resolved` and `closed`, "in-progress" = `in_progress` only.

| KPI | Definition (accepted, Q-029) | Shown in MVP dashboard? |
|---|---|---|
| AI containment rate | Eligible conversations explicitly confirmed resolved by the customer (Q-015) with no ticket created from them, divided by eligible conversations. Eligible = conversations with at least one customer message and one AI reply. | Counts via ANA-05 (P0); the rate itself is not a separate dashboard requirement |
| Human escalation rate | Conversations with a linked ticket created by escalation, divided by conversations requiring support (eligible conversations plus conversations where the customer requested a human). | Counts via ANA-05 (P0) |
| First response time | Time from ticket creation to the first public agent message; median and mean reported; tickets with no agent response excluded and shown as awaiting; never reset by reopen. | No dashboard requirement in MVP |
| Resolution time | Time from ticket creation to the first transition to `resolved`; tickets never resolved excluded; reopen count reported separately. | No dashboard requirement in MVP |
| Open ticket backlog | Count of tickets with status not in (`resolved`, `closed`). | Yes, ANA-01 (open and in-progress counts) |
| Customer satisfaction | Mean of submitted ratings with the number of ratings; one rating per ticket. Scale open (Q-030). | Yes, as a basic satisfaction chart (ANA-06, P0; Q-048) |
| Agent workload | Open tickets assigned to each agent (excluding unassigned tickets). | No (ANA-04 is P1) |
| AI provider failure rate | Requests with a non-null `error_code` in `ai_usage_logs`, divided by all AI requests that reached the provider call. | No dashboard requirement in MVP (AI-08 is P1) |

KPI target values are open (Q-041); until decided the KPIs are reported without targets.

### 16.2 MVP success criteria

The MVP can be considered ready for a controlled demo, run locally with fictional test data (Q-020, Q-021), when the following hold. Success under these criteria does not authorize real customer data or public production use (Usage restriction, DEC-073; production use requires a new security review).

-   A new business owner can self-register and create a workspace (Q-002).
-   An owner can create an agent account and give the agent a one-time invite link, and the agent can set their own password and log in (Q-003, Q-013).
-   A user who forgot their password can request a reset by registered email, receive the link in the local email catcher, set a new password, and log in; memberships and permissions are unchanged (AUTH-08; DEC-023).
-   A customer can register at the workspace portal `/w/{workspace-name}` (Q-023).
-   Two separate organizations can use the same application without seeing each other's data.
-   A customer can ask a question and receive an answer grounded in that organization's published knowledge (verification method open: Q-033).
-   A customer can explicitly confirm that the AI answer resolved their question (Q-015).
-   A customer can escalate to a ticket.
-   An agent can take an unassigned ticket (or an admin can assign it), respond, and resolve the ticket.
-   The customer can view the public response and submit feedback (Q-010).
-   An administrator can view basic ticket metrics, AI-assisted versus human-escalated conversation counts (Q-011), and a basic customer satisfaction chart (ANA-06; Q-048).
-   Core workflows have automated tests.
-   The application can run locally using documented instructions and free/open-source dependencies, with Gemini usage limited to the project's available API quota. Free-tier deployment is a stretch goal and not required (Q-021).

## 17. Testing strategy

### 17.1 Backend tests

-   Authentication and token validation.
-   Role-based permission checks.
-   Tenant isolation for every tenant-owned resource.
-   Organization creation and membership workflows.
-   Customer self-registration at a workspace portal, including rate limiting and that it grants access only to that organization.
-   Agent invite link: one-time use and password set by the agent.
-   Password reset: single-use and time-limited link, rate limiting, no account-existence disclosure, memberships and permissions unchanged, and an admin cannot reset another user's password (AUTH-08; DEC-023).
-   Ticket lifecycle and assignment rules, including agent self-assignment and reopen rules (resolved may reopen, closed may not).
-   Public versus internal message visibility.
-   Knowledge article publishing and re-indexing.
-   AI service success, timeout, and quota failure handling.
-   Customer confirmation of AI resolution.
-   Notification triggers (NOT-01, NOT-02, NOT-06, NOT-07).
-   Analytics calculations.

### 17.2 Frontend tests

-   Login and registration flows (owner, customer, agent invite).
-   Role-specific navigation.
-   Ticket creation and status display.
-   Chat message submission and history.
-   Admin knowledge article management.
-   Loading, empty, and error states.
-   Responsive behavior for important screens.

### 17.3 Integration and security tests

Critical cross-tenant test:

1.  Create Organization A and Organization B.
2.  Create separate users, tickets, conversations, and articles in each.
3.  Authenticate as a member of Organization A.
4.  Attempt to retrieve or modify Organization B resources by guessing or supplying their IDs.
5.  Confirm the request is rejected and no data is leaked.
6.  Repeat for tickets, messages, files, knowledge retrieval, analytics, and notifications.

Also test: - Customer cannot read internal agent notes. - Agent cannot modify organization settings without permission. - Inactive memberships cannot access tenant resources. - File upload rejects unsupported or oversized files (anything other than PDF/TXT, or over 5 MB). - Rate limits protect expensive AI endpoints and customer registration.

## 18. Delivery roadmap

Suggested schedule for one developer working part-time. Actual duration depends on experience and available time. The PRD's numbering below ("Phase" and "Milestone") is mapped to the project lifecycle phases in `docs/product/roadmap.md`.

| Phase | Work | Deliverable |
|---|---|---|
| 0 | Requirements, wireframes, architecture | Approved blueprint |
| 1 | Repository, Docker, PostgreSQL, FastAPI, React | Running development environment |
| 2 | Auth, organizations, memberships, RBAC | Multi-tenant foundation |
| 3 | Tickets, messages, assignment, history | Working helpdesk |
| 4 | Knowledge base, document ingestion, pgvector | Searchable tenant knowledge |
| 5 | Gemini integration, RAG, escalation | AI support workflow |
| 6 | Dashboards, notifications, feedback | MVP user experience |
| 7 | Tests, security review, documentation; deployment is a stretch goal (Q-021) | Demo-ready MVP running locally |
| 8 | WebSockets and advanced capabilities | Post-MVP release |

### Suggested implementation order

**Milestone 1 --- Foundation** - Initialize monorepo or separate frontend/backend repositories. - Configure Docker Compose with PostgreSQL and pgvector. - Create FastAPI application and health endpoint. - Create React application and routing. - Add SQLAlchemy and Alembic. - Add configuration and environment templates.

**Milestone 2 --- Multi-tenancy** - Create users, organizations, and memberships. - Implement owner registration and login, customer registration at the workspace portal, and agent invite-link acceptance. - Workspace selection: scope open (Q-024). - Add tenant-aware dependencies and query patterns. - Add cross-tenant authorization tests.

**Milestone 3 --- Helpdesk** - Create ticket and message models. - Implement ticket lifecycle, including reopen. - Implement manual assignment, agent self-assignment, and agent queues (assigned plus unassigned). - Add public replies, private notes, and ticket history. - Build customer, agent, and admin screens.

**Milestone 4 --- Knowledge and AI** - Build article management. - Implement PDF/text extraction. - Add local embeddings and pgvector search. - Integrate Gemini through a backend service. - Add evidence-based response generation, escalation, and customer resolution confirmation. - Store AI usage and conversation history.

**Milestone 5 --- Product finish** - Add analytics (including AI-assisted versus human-escalated counts) and feedback. - Add in-app notifications. - Add automated tests. - Review security and tenant isolation. - Document setup. - Deployment to free-tier services is a stretch goal and only to services whose current free terms meet the project constraints.

Note: the Definition of Done (section 21) requires automated tests and tenant-isolation verification for every feature, so tests and the security review are performed per feature, not only at the end (RSK-017).

## 19. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Cross-tenant data leakage | Critical | Tenant-scoped queries, composite constraints, optional RLS, automated isolation tests |
| AI hallucinations | High | RAG, evidence thresholds, citations, escalation, no unsupported actions |
| Gemini quota exhaustion (one platform-wide key shared by all tenants; Q-014) | Medium/High | Rate limits, graceful fallback, usage monitoring, manual ticket workflow |
| Free hosting limits | Medium | Local-first development, small demo scope, provider-independent deployment; deployment is a stretch goal (Q-021) |
| Slow embedding/search | Medium | Local model, indexes, chunk-size tuning, background ingestion |
| Malicious uploaded files | High | File allowlist (PDF, TXT), 5 MB limit, signature checks, safe parsing and storage |
| WebSocket complexity | Medium | Defer live chat until core HTTP workflows are stable |
| Scope expansion | High | Protect MVP scope and move enhancements to later releases |
| Sensitive data sent to AI provider | High | Fictional data only (Q-020), minimize data, disclose processing, review provider terms |
| Spam registrations and quota abuse from open customer registration without email verification (Q-023, Q-042; RSK-019) | Medium | Rate limiting, per-tenant AI limits, admin deactivation of customers |
| Locked-out users (RSK-020) | Medium | v1.0 baseline accepted no reset; superseded by self-service password reset in the MVP (AUTH-08, DEC-023) |
| Cross-tenant account and password management: an admin in Company A could affect an account also used in Company B (Q-049; RSK-021) | High | No admin-initiated password resets (DEC-023); decided in Phase 3: one global login with a separate membership per company, no per-company passwords (Q-049, Q-059, DEC-073) |
| Local email catcher works only for the local demo; the free-hosting stretch goal (Q-021) would need a real email delivery provider with cost/free-tier dependency (RSK-022) | Medium | Treat deployment as stretch; choose delivery provider only if deployment is pursued |
| No out-of-app alerts without email (RSK-014) | Medium | In-app notifications including NOT-06 and NOT-07 (Q-031); polling UI |

## 20. Product decisions

The eight open decisions of v1.0 section 20, with status.

| # | Decision | Status | Outcome |
|---|---|---|---|
| 1 | Customer access model | Decided (Q-001) | Authenticated customer accounts; customers self-register at the workspace portal (Q-023). A public widget is post-MVP. |
| 2 | Tenant onboarding | Decided (Q-002) | Self-service owner signup and workspace creation |
| 3 | Agent invitation | Decided (Q-003, Q-013) | Admin-created agent accounts with a one-time invite link shown to the admin; agent sets own password; email invitations post-MVP |
| 4 | Ticket assignment | Decided (Q-004, Q-043) | Manual assignment by admins; agents may self-assign unassigned tickets; round-robin later |
| 5 | Document limits | Decided (Q-005, Q-044) | PDF and TXT, maximum 5 MB per file; text-based PDFs only; scanned/image-based PDFs and OCR excluded (DEC-018) |
| 6 | Customer portal URL | Decided (Q-006) | Path-based `/w/{workspace-name}`. "workspace-name" is the single unique, URL-safe workspace identifier (Q-045) |
| 7 | Authentication strategy | Open (Q-007) | Phase 3, Solution Architect (ADR) |
| 8 | Data retention | Open (Q-008) | Phase 2. Because only fictional data is used (Q-020), a retention policy is required before any real data |

## 21. Definition of Done

A feature is complete only when:

-   Its user story and acceptance criteria are met.
-   Backend authorization is implemented and tested.
-   Tenant isolation is verified for tenant-owned data.
-   Request and response schemas are documented.
-   Relevant unit and integration tests pass.
-   Loading, empty, success, and failure states are handled in the UI.
-   Logs do not expose secrets or unnecessary personal information.
-   Database changes are represented by Alembic migrations.
-   Developer documentation is updated.

## 22. Final product statement

SupportAI is a multi-tenant AI customer support SaaS that gives each business a secure workspace to manage customers, agents, knowledge, conversations, and support tickets. Its AI assistant uses tenant-specific knowledge retrieval and Gemini-generated responses to answer routine questions, while a clear escalation workflow connects customers to human agents when needed.

The MVP prioritizes tenant isolation, reliable ticket workflows, grounded AI answers, and a usable customer/agent/admin experience. It is a controlled demo using fictional test data only, designed to be developed and run locally with free and open-source tools, using one platform-wide Gemini API key within its available quota. Deployment to free-tier hosting is a stretch goal, pursued only where current free-tier terms support the intended demo.

------------------------------------------------------------------------

## 23. Open items

These items are not decided in v1.1. They are listed with the lifecycle phase in which they will be resolved. PM recommendations for them are in `docs/product/decision-brief.md` and are not decisions. Detailed wording of each question is in `docs/governance/open-questions.md`.

| Q-ID | Open item | Resolve in phase | Touches |
|---|---|---|---|
| Q-007 | Authentication strategy (cookie-based refresh or other) | Phase 3 (Architect, ADR); must be final before frontend work | AUTH-03, AUTH-07, section 7.1 |
| Q-008 | Data retention for conversations, tickets, documents | Phase 2 | Section 15.2, 20.8; required before any real data |
| Q-017 | Ticket number sequence (per tenant or global) and prefix | Phase 2 | TKT-02 |
| Q-025 | Owner vs admin differences, multiple owners, last-owner protection, roles per membership | Phase 2 | Section 5.2, ORG-05 |
| Q-026 | Confirm the six ticket statuses, who may change them (including who may reopen), who closes a ticket | Phase 2 | Section 7.6, TKT-05, TKT-14 |
| Q-027 | Source of ticket/article categories and default priority | Phase 2 | TKT-03, KB-02 |
| Q-028 | Escalation details: required fields, definition of "escalation event", conversation lifecycle/resume, escalating twice | Phase 2 | Section 6.3, AI-05, TKT-10, CUST-02 |
| Q-030 | Feedback rating scale and scope | Phase 2 | CUST-07, KPI customer satisfaction |
| Q-033 | How "grounded answer" is verified; RAG numeric parameters | Phase 3 / Phase 5 | Section 6.2, 14.2 |
| Q-034 | Definition of "modest test load" and rate-limit values | Phase 3 / Phase 5 (NFRs from Phase 2) | Section 15.1, 15.3 |
| Q-035 | Wording and placement of the external-AI processing notice; consent | Phase 2 / Phase 4 | Section 15.2 |
| Q-036 | Article/document lifecycle: delete vs archive, keep original file, index at upload or publish, preview | Phase 2 / Phase 3 | KB-01, KB-07, section 6.5, 13.3, 14.1 |
| Q-037 | Effect of deactivating an agent or customer | Phase 2 | ORG-05 |
| Q-039 | What "support details" an organization stores | Phase 2 | ORG-03, section 6.1 step 5 |
| Q-040 | Accessibility standard and browser/device baseline | Phase 4 | Section 8.5, 15.4 |
| Q-041 | Numeric KPI targets | Phase 2 | Section 16.1 |

Resolved in v1.2 (no longer open): Q-049 and Q-059 (DEC-073): one global login per person with a separate membership per company; no per-company passwords; credentials belong to the global account and are never overwritten by another company's administrator. Q-046 is no longer on hold. Q-024 (workspace selection in the MVP) is fully resolved: its staff multi-company part was deferred to Q-049 (settled by DEC-073) and Q-066 decided the staff chooser. Q-066 (DEC-073): staff workspace chooser after login; an existing account may create a company; customers reach their workspace via the portal URL with no customer switcher.

Resolved since the previous draft (no longer open): Q-045 (workspace name is the single unique, URL-safe workspace identifier), Q-046 (add a customer membership to the existing account; confirmed by Q-049, DEC-073), Q-047 (BA and Architect propose OWASP-based security settings; the user approves final values; no numbers in the PRD), Q-048 (ANA-06 in the MVP). Values for password rules, lockout, session lengths, and invite-link and reset-link expiry remain to be proposed and approved in Phase 2/3.

Assumptions: ASM-005 validated (Q-045). ASM-006 remains (new requirement IDs are PM-assigned labels). Risks introduced: RSK-020 (to be reopened or closed by the Coordinator), RSK-021, RSK-022.

## 24. Changes from v1.0

v1.0 (`docs/product/source/SupportAI_PRD_v1.0.md`) is frozen and unchanged. Every change below is traceable to a user decision recorded in DEC-016. PM-initiated clarifications that are not user decisions are labeled "editorial".

| # | v1.0 section | Change in v1.1 | Q-ID |
|---|---|---|---|
| 1 | Header table | Status/version updated; LLM row changed from "customer-provided API access" to one platform-wide project key; cost row says deployment is a stretch goal; project purpose and language rows added | Q-014, Q-021, Q-020, Q-022 |
| 2 | 1 Executive summary | "Teams" removed from the tenant's contents (reserved for P1); escalation lands in the unassigned queue; MVP described as a local controlled demo | Q-009, Q-004, Q-020, Q-021 |
| 2a | 2.2 Product goals | "configure its own support team" reworded to "support staff" | Q-009 |
| 3 | 2.3 Non-goals | Added exclusions: operator UI, teams, audit viewer, AI settings screen, email verification, password reset, other languages, per-tenant Gemini keys, real customer data | Q-018, Q-009, Q-038, Q-042, Q-012, Q-022, Q-014, Q-020 |
| 4 | 3.1, 3.2 Personas | Demo organizations are fictional; owner creates agent accounts and invite links; agents see assigned plus unassigned and can self-assign; customers register, confirm AI resolution, give feedback; Persona D has no UI | Q-020, Q-013, Q-009, Q-043, Q-023, Q-015, Q-010, Q-018 |
| 5 | 4.1 MVP scope | Customer self-registration, no teams, invite links, resolution confirmation, self-assignment, reopen, extra notifications, feedback and AI counts added; audit limited to recording | Q-023, Q-009, Q-013, Q-015, Q-043, Q-016, Q-031, Q-010, Q-011, Q-038 |
| 6 | 4.2 Post-MVP scope | Added teams, email verification, password reset, audit viewer, AI settings, operator UI, per-tenant keys; free-tier deployment marked stretch goal | Q-009, Q-042, Q-012, Q-038, Q-018, Q-014, Q-021 |
| 7 | 4.3 Release principles | Added controlled-demo/fictional-data principle | Q-020 |
| 7a | New 4.4 | Key product decisions and rationale added (user's reasoning); control label "This answered my question." applied in AI-13, 6.2, 8.2 | Q-020, Q-005, Q-015, Q-014, Q-009 |
| 7b | 2.3 Non-goals, 6.5, 7.5 KB-03, 14.1, 20 item 5 | Q-044 answered (DEC-018): text-based PDFs only; scanned/image-based PDFs and OCR excluded; removed from open items | Q-044 |
| 8 | 5.1 Tenant definition | "teams" removed from tenant-owned items; workspace selection scope marked open | Q-009, Q-024 |
| 9 | 5.2 Roles | Agent scope changed from "assigned teams" to assigned plus unassigned queue; admin no longer manages teams; customer self-registers; operator has no UI; owner/admin difference marked open | Q-009, Q-043, Q-023, Q-018, Q-025 |
| 10 | 5.3 Permission principles | "teams they are authorized to serve" replaced by "the organization-wide unassigned queue" | Q-009 |
| 11 | 5.4 Tenant isolation | Added clarification (editorial) that the workspace in the portal URL only selects the registration target; access is from verified membership | Q-023 (editorial) |
| 12 | 6.1 Business onboarding | Step 2 reworded: no email verification; step 6 reworded: agent accounts with one-time invite link; "slug" replaced by workspace name (open Q-045) | Q-042, Q-003, Q-013, Q-045 |
| 13 | 6.2 Customer asks the AI | Portal URL, customer login, resolution confirmation (step 9), provider-failure fallback offers a ticket; AC added for confirmed resolution | Q-006, Q-001, Q-015, Q-032 |
| 14 | 6.3 AI-to-human escalation | Step 1 uses MVP triggers; step 4 reworded to the unassigned queue (no "configured rules"); notifications and self-assignment added; feedback marked P0; no auto-created ticket on failure | Q-032, Q-004, Q-031, Q-043, Q-010 |
| 15 | 6.4 Agent resolves a ticket | Queue is assigned plus unassigned; self-assign step; customer-reply notification; reopen rule | Q-009, Q-043, Q-031, Q-016 |
| 16 | 6.5 Administrator manages knowledge | PDF/TXT and 5 MB stated; text-based PDFs only, OCR excluded; lifecycle marked open | Q-005, Q-044, Q-036 |
| 17 | New 6.6 | Customer registration journey added | Q-001, Q-023, Q-042 |
| 18 | New 6.7 | Agent account and one-time invite link journey added | Q-003, Q-013 |
| 19 | 7.1 Authentication | AUTH-01 clarified; AUTH-08 and AUTH-09 marked excluded from MVP; AUTH-11 added | Q-001, Q-002, Q-023, Q-012, Q-042, Q-003, Q-013 |
| 20 | 7.2 Organization | ORG-02 uses workspace identifier in `/w/{workspace-name}`; ORG-04 reworded (agent accounts with invite link); ORG-06 excluded; ORG-07 scope open | Q-006, Q-045, Q-003, Q-013, Q-009, Q-024 |
| 21 | 7.3 Customer portal | CUST-07 promoted P1 to P0; CUST-09 added; CUST-01 URL stated | Q-010, Q-023, Q-006 |
| 22 | 7.4 AI assistant | AI-03 key ownership; AI-07 offer-not-auto-create; AI-13 added; AI-08 and AI-09 stated as not promoted/excluded screen | Q-014, Q-032, Q-015, Q-011, Q-038 |
| 23 | 7.5 Knowledge base | KB-03 PDF and TXT, 5 MB per file; text-based PDFs only, OCR excluded | Q-005, Q-044 |
| 24 | 7.6 Ticket management | TKT-01 existing customers only; TKT-04 admins assign any (manual); TKT-13 and TKT-14 added; reopen text replaced "according to organization policy" with a fixed rule | Q-019, Q-004, Q-043, Q-016 |
| 25 | 7.8 Notifications | NOT-06 and NOT-07 added | Q-031 |
| 26 | 7.9 Analytics | ANA-05 promoted P1 to P0; AI resolution definition set to customer confirmation; ANA-06 conflict logged | Q-011, Q-015, Q-048 |
| 27 | 7.10 Audit | AUD-01/02 recording only; no viewer; no operator UI | Q-038, Q-018 |
| 28 | 8.1 Public screens | Forgot/reset password removed; customer registration and agent invite screens added; workspace selection marked open | Q-012, Q-023, Q-013, Q-024 |
| 29 | 8.2 Customer workspace | Resolution confirmation control, reopen action, feedback form P0 | Q-015, Q-016, Q-010 |
| 30 | 8.3 Agent workspace | "Team/unassigned queue" replaced by organization-wide unassigned queue with self-assign | Q-009, Q-043 |
| 31 | 8.4 Admin workspace | Team management, AI assistant settings, Audit log removed; agent creation with invite link added | Q-009, Q-038, Q-013 |
| 32 | 8.5 UI principles | English-only added | Q-022 |
| 33 | 9.2 Architecture diagram | "Users & Teams" box changed to "Users" | Q-009 |
| 34 | 9.3 Technology stack | Document parsing row limited to PDF/TXT (python-docx not needed); stack remains a proposal | Q-005, DEC-009 |
| 35 | 9.4 Cost policy | Gemini uses one platform-wide key; deployment is a stretch goal; fictional data only | Q-014, Q-021, Q-020 |
| 36 | 9.5 Environment configuration | `MAX_UPLOAD_SIZE_MB` 10 changed to 5; stray space in database URL corrected (editorial) | Q-005 |
| 37 | 10 Backend structure | `teams/` module marked reserved | Q-009 |
| 38 | 12.1 Core tables | `teams`, `team_members`, `tickets.team_id` marked reserved for post-MVP; feedback and audit annotated; entities for decided items deferred to BA/Architect | Q-009, Q-010, Q-038 |
| 39 | 12.3 Relationship summary | Note that team entities are post-MVP | Q-009 |
| 40 | 13 API requirements | Note added that the tables are non-exhaustive for decided items; members endpoint purpose reworded | Q-013, Q-023 |
| 41 | 14.1 Ingestion pipeline | File type and size stated; text-based PDFs only (OCR excluded); Q-036 noted as open | Q-005, Q-036, Q-044 |
| 42 | 14.4 Escalation rules | Rewritten into four MVP triggers plus two best-effort prompt-based triggers | Q-032 |
| 43 | 14.5 Gemini integration | One platform-wide key; shared quota; fictional data | Q-014, Q-020 |
| 44 | 15.1 Security | Rate limiting extended to customer registration; upload restriction values; invite links one-time | Q-023, Q-005, Q-013 |
| 45 | 15.2 Privacy | Fictional data only | Q-020 |
| 46 | 16.1 Product KPIs | Accepted KPI definitions summarized and referenced to success-metrics.md | Q-029 |
| 47 | 16.2 MVP success criteria | Rewritten for local controlled demo, self-service owner signup, invite link, customer registration, confirmation, feedback, AI counts | Q-020, Q-021, Q-002, Q-003, Q-013, Q-023, Q-015, Q-010, Q-011 |
| 48 | 17 Testing strategy | Tests added for registration, invite links, self-assign, reopen, resolution confirmation, new notifications, upload limits | Q-023, Q-013, Q-043, Q-016, Q-015, Q-031, Q-005 |
| 49 | 18 Delivery roadmap | Phase 7 deployment and Milestone 5 deployment marked stretch goal; Milestone 2 and 3 and 4 reworded for decided flows; workspace selection open | Q-021, Q-023, Q-013, Q-043, Q-015, Q-024 |
| 50 | 19 Risks | Added open registration abuse, no password reset, no out-of-app alerts rows; gemini quota row notes shared key; upload row notes values | Q-023, Q-012, Q-031, Q-014, Q-005 |
| 51 | 20 Open product decisions | Renamed "Product decisions"; items 1-6 decided, 7 and 8 stay open | Q-001..Q-006 |
| 52 | 22 Final product statement | Reworded for platform key, controlled demo, stretch deployment | Q-014, Q-020, Q-021 |
| 53 | New 23, 24 | Open items and Changes from v1.0 added | DEC-016 |
| 54 | Appendices A-C | Unchanged | |
| 55 | Front matter, header table, "How to read" | Status Approved, version 1.1, approved_by User 2026-12-25 (DEC-021); DEC-019 and DEC-023 referenced | DEC-019, DEC-021, DEC-023 |
| 56 | 2.3 Non-goals, 4.2 Post-MVP | Password reset exclusion reduced: email verification stays excluded; email in MVP only for password reset; admin-initiated reset rejected | DEC-023, Q-042 |
| 57 | 4.1 MVP scope | Multi-company membership noted (subject to Q-049); ANA-06 satisfaction chart added to analytics; new item 12 self-service password reset; admin-reset safeguard stated | Q-046, Q-048, DEC-023, Q-049 |
| 58 | 5.1 Tenant definition | Global accounts with multiple memberships (Q-046); customers' active org from portal URL; ORG-07 stays P1; Q-024 open; subject to Q-049 | Q-046, Q-024, Q-049 |
| 59 | 6.1 step 3 | Workspace name defined as the single unique, URL-safe identifier | Q-045 |
| 60 | 6.6 Customer registration | Existing-email case adds a membership to the existing account; AC revised (BA to specify exact behavior) | Q-046 |
| 61 | New 6.8 | Self-service password reset journey added (local email catcher candidate, not decided) | DEC-023 |
| 62 | 7.1 Authentication | AUTH-08 promoted P1 to P0; AUTH-09 stays excluded; AUTH-12 admin-initiated reset recorded as Rejected; security-values note (no numbers; BA/Architect propose, user approves) | DEC-023, Q-042, Q-047 |
| 63 | 7.2, 7.3 | ORG-02 workspace name = unique URL-safe identifier; ORG-07 stays P1; CUST-09 existing-email behavior | Q-045, Q-046 |
| 64 | 7.9 Analytics | ANA-06 promoted P1 to P0 | Q-048 |
| 65 | 8.1, 8.4 | Forgot/reset password screens back in MVP; no admin reset screen; satisfaction chart in admin analytics; no org switcher | DEC-023, Q-048, Q-046 |
| 66 | 9.3, 9.4, 9.5 | Local email catcher as candidate local-dev service; SMTP placeholders with no values | DEC-023, RSK-022 |
| 67 | 12.1, 12.2 notes, 13 | `organizations` workspace name; `users` global/multi-company note; reset request/redemption endpoints noted for Phase 5 | Q-045, Q-046, DEC-023 |
| 68 | 15.1 Security | Q-047 values rule; admin-must-not-gain-cross-tenant-access principle; reset link properties; reset requests rate limited and no account-existence disclosure (PM proposal) | Q-047, Q-049, DEC-023 |
| 69 | 16.1, 16.2, 17.1 | Satisfaction KPI shown via ANA-06; success criteria and tests for reset and satisfaction chart | Q-048, DEC-023 |
| 70 | 19 Risks | Locked-out users row superseded by AUTH-08; added cross-tenant (RSK-021) and email catcher (RSK-022) rows | DEC-023, Q-049 |
| 71 | 23 Open items | Q-045 to Q-048 removed (answered); Q-049 added | DEC-019, Q-049 |
| 72 | Front matter, header table, new Usage restriction block, 2.3, 9.4, 15.1, 15.2, 16.2 | v1.2: explicit Usage restriction (controlled demo with fictional test data only; no real customer data; no public production use; accepted Q-071/RSK-035 risk and deferred DEC-056 verification valid only under it; production needs a new security review) added and referenced | DEC-073, Q-071, DEC-056, Q-020 |
| 73 | 1 How to read, 2.3, 4.1, 5.1, 6.6, 6.8, 7.1 (AUTH-01 note, AUTH-12), 7.2 (ORG-07), 7.3 (CUST-09), 8.1, 12, 12.1, 15.1, 19, 23 | v1.2: Phase 3 account model recorded (one global login per person, separate membership per company, no per-company passwords); "subject to Q-049" markers removed; Q-049 and Q-059 moved out of section 23 | Q-049, Q-059, DEC-073 |
| 74 | 5.1, 7.2 (ORG-07), 8.1, 23 | v1.2: staff workspace chooser after login, existing account may create a company, customers via portal URL with no customer switcher recorded | Q-066, DEC-073 |
| 75 | 23 Open items | v1.2: Q-024 removed (fully resolved: staff multi-company part deferred to Q-049, settled by DEC-073; Q-066 decided the staff chooser) | Q-024, Q-049, Q-066, DEC-073 |

*End of document.*

## Changelog

| Version | Date | Change | Author |
|---|---|---|---|
| 1.1-draft | 2026-12-25 | Applied DEC-016 and DEC-018 | Product Manager |
| 1.1 | 2026-12-25 | Applied DEC-019 (Q-045 to Q-048) and DEC-023 (self-service password reset AUTH-08 P0; admin-initiated reset rejected); added Q-049, RSK-021, RSK-022; status Approved (DEC-021) | Product Manager |
| 1.2 | 2026-12-26 | Content-only update per DEC-073: explicit Usage restriction (top, 2.3, 9.4, 15.1, 15.2, 16.2); account model recorded (Q-049, Q-059), "subject to Q-049" markers removed; Q-066 staff workspace chooser recorded; Q-049 and Q-024 removed from section 23; changes rows 72-75; CHG-007 | Product Manager |
