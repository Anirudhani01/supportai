---
title: MVP Scope
owner: Product Manager
status: Approved
version: 1.0
last_updated: 2026-12-25
reviewed_by: Project Coordinator
approved_by: User, 2026-12-25 (DEC-021)
source_refs: [PRD v1.0 §2.3, §4, §7, §8, §16.2, §18, SupportAI_PRD_v1.1.md, DEC-016, DEC-018, DEC-019, DEC-021, DEC-023, Q-001..Q-049]
---

# MVP Scope

## Purpose
In-scope (P0) and out-of-scope list by PRD ID. Baseline is the PRD priority column (v1.0 §7), amended by the user decisions in DEC-016 and DEC-018 (each marked with its Q-ID). Items that still depend on an open question are marked **pending Q-###**; open questions are recorded only, not resolved, here. Scope is final when the user approves PRD v1.1 (ASM-001). New requirement IDs marked (new) are PM-assigned labels (ASM-006).

## Content

### 1. In scope — P0, no open dependency
| PRD ID | Item | Note |
|---|---|---|
| AUTH-02 | Argon2id (or suitable) password hashing | |
| AUTH-04 | Protected routes require authentication | |
| AUTH-05 | View/update permitted profile fields | |
| AUTH-06 | Organization memberships and roles | |
| ORG-01 | Owner creates organization (self-service) | decided Q-002 |
| ORG-04 | Owners/admins create agent accounts and one-time invite links | decided Q-003, Q-013 |
| CUST-03 | Customers create tickets | decided Q-001 |
| CUST-04 | Customers see only their own tickets | decided Q-001 |
| CUST-05 | Customers see public ticket replies and status | |
| CUST-06 | Customers can request human support | |
| AI-01 | Tenant published KB is the source of truth | |
| AI-02 | Tenant-scoped retrieval | |
| AI-03 | Retrieved context sent to Gemini using one platform-wide key | decided Q-014 |
| AI-07 | Provider errors, timeouts, quota handled; ticket offered, not auto-created | decided Q-032 |
| KB-03 | Ingest PDF and TXT, max 5 MB per file; text-based PDFs only, no scanned/image PDFs, no OCR | decided Q-005, Q-044 (DEC-018) |
| KB-04 | Chunking | |
| KB-05 | Embeddings stored in pgvector | |
| KB-06 | Retrieval filtered by org and publication state | |
| TKT-01 | Customers and authorized agents create tickets; agents only for existing customers | decided Q-019 |
| TKT-04 | Admins assign/reassign any ticket (manual assignment) | decided Q-004, Q-043 |
| TKT-06 | Public replies | |
| TKT-07 | Private internal notes (never in customer APIs, PRD §5.3) | |
| TKT-08 | Status/assignment history (includes self-assignment) | |
| TKT-09 | Search, filter, sort, paginate tickets | fields by BA |
| MSG-01..MSG-04 | Persistent messages; public/internal types; paginated history; customers see only public | HTTP/polling per PRD §7.7 |
| NOT-01, NOT-02 | In-app notification on assignment; customer notified on public reply | decided Q-031 |
| NOT-03 | Mark notifications read | |
| AUD-01, AUD-02 | Record ticket status/assignment and membership/role changes (recording only, no viewer) | decided Q-038 |
| ANA-01 | Dashboard: total, open, in-progress, resolved | status buckets decided Q-029 |
| §5.3, §5.4 | Tenant isolation, backend RBAC, internal-note protection | guardrails |
| §21 | Definition of Done | |

### 2. In scope — P0 added or promoted by user decision (DEC-016)
| ID | Item | Decision |
|---|---|---|
| CUST-07 | Customers rate a resolved support experience (promoted P1 to P0) | Q-010; scale/scope pending Q-030 |
| ANA-05 | Dashboard shows AI-assisted vs human-escalated conversation counts (promoted P1 to P0) | Q-011 |
| CUST-09 (new) | Customer self-registration at `/w/{workspace-name}`, rate limited | Q-023 |
| AUTH-11 (new) | Agent opens one-time invite link and sets own password | Q-003, Q-013 |
| AUTH-08 | Self-service password reset by registered email; single-use, time-limited, secure link; memberships and permissions unchanged; reset requests rate limited, no account-existence disclosure (PM proposal); email used only for this; local email catcher (candidate Mailpit, Architect ADR Phase 3) | Promoted P1 to P0 (DEC-023); expiry value per Q-047 |
| ANA-06 | Basic customer satisfaction chart on the admin dashboard (promoted P1 to P0) | Q-048 (DEC-019); scale pending Q-030 |
| TKT-13 (new) | Agents self-assign unassigned tickets | Q-043 |
| TKT-14 (new) | Resolved tickets may be reopened; closed cannot; no time window | Q-016; who may reopen/close pending Q-026 |
| AI-13 (new) | Customer explicitly confirms AI resolution by clicking "This answered my question." | Q-015 |
| NOT-06 (new) | Assignee notified in-app on customer reply | Q-031 |
| NOT-07 (new) | Admins/agents notified in-app on a new unassigned ticket | Q-031 |

### 3. In scope — P0, details still pending an open question
| PRD ID | Item | Pending |
|---|---|---|
| AUTH-01 | Register and log in (owner self-signup Q-002; customer registration Q-023; agent via invite Q-013; no email verification Q-042) | Existing email gets an added customer membership, one account for multiple companies (Q-046, current intent, subject to Q-049); security setting values (Q-047: BA/Architect propose per OWASP, user approves) |
| AUTH-03 | Issue/validate access tokens | Q-007 |
| AUTH-07 | Logout, invalidate/rotate refresh credentials | Q-007 |
| ORG-02 | Unique workspace identifier used in `/w/{workspace-name}` (path-based, decided Q-006; workspace name is the single unique, URL-safe identifier, Q-045) | none |
| ORG-03 | Update organization profile/support details | Q-039 |
| ORG-05 | Activate/deactivate/change memberships | Q-025, Q-037 |
| CUST-01 | Customer reaches the right organization's portal (decided Q-001, Q-006, Q-023) | none |
| CUST-02 | Start and continue conversations | Q-028 (resume rules) |
| AI-04 | Store conversation messages and response metadata | none beyond Q-015 (decided) |
| AI-05 | Human escalation on request | Q-028 |
| AI-06 | Escalate/decline when evidence insufficient (triggers decided Q-032) | Q-033 (verification, RAG parameters) |
| KB-01 | Create, edit, publish, unpublish, archive articles | Q-036 (delete semantics) |
| KB-02 | Article categories | Q-027 |
| KB-07 | Update/delete article updates chunks | Q-036 |
| TKT-02 | Unique human-readable reference | Q-017 |
| TKT-03 | Subject, description, category, priority, status | Q-026, Q-027 |
| TKT-05 | Agents update permitted ticket fields | permission matrix by BA; Q-026 |
| TKT-10 | Ticket linked to AI conversation | Q-028 |
| §15, §17 | NFRs and test strategy | Q-034, Q-035, Q-040 |

### 4. Excluded from MVP by user decision (DEC-016, DEC-018)
| PRD ID / item | Decision |
|---|---|
| ORG-06 Teams; Team management screen; team/unassigned-by-team queue | Q-009, Q-038 (agents see assigned + org-wide unassigned) |
| AUTH-09 Email verification (still excluded although email exists for password reset) | Q-042 |
| Admin-initiated password reset (proposed AUTH-12; company admins cannot reset another user's password) | Rejected, DEC-023 (supersedes DEC-020); cross-tenant account and password management stays open: Q-049 |
| Email for invites (stay one-time link in UI, Q-013) and email notifications (NOT-04, P1) | DEC-023: email in MVP only for password reset |
| AI-09 AI assistant settings (and screen) | Q-038 |
| Audit log viewer (AUD-03, AUD-05 also remain P1) | Q-038 |
| Platform-operator UI (AUD-04 stays P1) | Q-018 |
| AI-08 detailed usage tracking (not promoted) | Q-011 |
| Agent creation of tickets for customers without an account | Q-019 |
| Per-tenant Gemini keys | Q-014 |
| Languages other than English | Q-022 |
| Scanned/image-based PDFs and OCR | Q-044 (DEC-018) |
| Real customer data (fictional test data only) | Q-020 |
| Free-tier hosting deployment (stretch goal, not an exit criterion) | Q-021 |
| Notifications on customer status change | Q-031 option (b) |

### 5. Scope still undecided (do not build until answered)
| PRD ID | Item | Pending |
|---|---|---|
| ORG-07 | Org switcher stays P1, not in MVP (Q-046); customers' active org comes from the portal URL. Workspace selection for staff users stays open | Q-024 |
| Multi-company membership model (Q-046) and global identity | Subject to Q-049 (cross-tenant account and password management), Phase 3 |

### 6. Out of scope for MVP — PRD P1 (no conflict)
KB-08 (preview before publish; see Q-036), CUST-08 (customer attachments), TKT-11 (ticket attachments), MSG-05 (WebSocket messaging), NOT-04 (email notifications), AI-10, AI-11, ANA-02 (date range filter), ANA-03, ANA-04 (agent workload).

### 7. Out of scope — PRD P2 and §2.3 non-goals
- P2: AUTH-10 MFA, ORG-08 branding/custom domain, AI-12 sentiment/multilingual, KB-09, TKT-12 SLA, MSG-06, MSG-07, NOT-05, ANA-07 CSV export.
- §2.3: CRM/marketing suite; WhatsApp/SMS/phone/social; automated refunds/payments/order changes; 24/7 SLA; enterprise SSO/SCIM/compliance certifications; custom-trained model; billing platform; native mobile app.
- §4.2 post-MVP: WebSockets, SLA/business hours, email notifications, more languages, advanced sentiment, integrations and embeddable widget, custom roles, quotas/billing, data export and retention controls.

### 8. Screens (PRD v1.1 §8)
- In scope: landing, owner sign up, login, organization creation; customer registration/login at `/w/{workspace-name}` (new); agent invite-link password page (new); customer home, AI chat with "This answered my question.", new ticket, my tickets, ticket details (with reopen), notifications, profile, feedback form; agent dashboard, assigned tickets, org-wide unassigned queue with take action, ticket details, customer conversation, internal notes, notifications, profile; admin overview, ticket management, user/agent management (invite link display), KB list, article editor and upload, analytics (including satisfaction chart, ANA-06), organization settings; forgot password and reset password screens (AUTH-08, DEC-023).
- Removed: admin password-reset screen (DEC-023), Team management (Q-009, Q-038), AI assistant settings (Q-038), Audit log (Q-038), any operator screen (Q-018).
- Pending: Workspace selection (Q-024).

### 9. Scope guardrails (from PRD)
Zero required paid services (PRD §4.3, §9.4); human escalation always available; fictional test data only (Q-020); local documented run is the MVP exit and free hosting is a stretch goal (Q-021).

## Assumptions (ASM-IDs)
ASM-001, ASM-005, ASM-006.

## Risks (RSK-IDs)
RSK-008 (scope expansion), RSK-013 (priority conflicts), RSK-015 (PRD incompleteness), RSK-019, RSK-020, RSK-021 (cross-tenant account and password management), RSK-022 (email catcher local only).

## Open questions (Q-IDs)
Q-007, Q-008, Q-017, Q-024..Q-028, Q-030, Q-033..Q-037, Q-039..Q-041, Q-049. (Q-045..Q-048 answered, DEC-019.)

## Changelog
| Version | Date | Change | Author |
|---|---|---|---|
| 0.1 | 2026-12-25 | Initial draft | Product Manager |
| 0.2 | 2026-12-25 | Applied DEC-016 and DEC-018 answers: promoted CUST-07, ANA-05; added decided items (CUST-09, AUTH-11, TKT-13, TKT-14, AI-13, NOT-06, NOT-07); new exclusions section; removed resolved pending markers; added Q-045..Q-048; status In Review | Product Manager |
| 1.0 | 2026-12-25 | Applied DEC-019 (ANA-06 promoted to P0; Q-045 workspace identifier; Q-046 multi-company membership subject to Q-049; Q-047 values by BA/Architect) and DEC-023 (AUTH-08 promoted to P0; admin-initiated reset rejected); added Q-049, RSK-021, RSK-022; status Approved (DEC-021) | Product Manager |
