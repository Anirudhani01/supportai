# Product Requirements Document (PRD)

## SupportAI --- Multi-Tenant AI Customer Support & Helpdesk SaaS

  -----------------------------------------------------------------------
  Document field                      Value
  ----------------------------------- -----------------------------------
  Product                             SupportAI (working name)

  Document type                       Product Requirements Document

  Version                             1.0

  Status                              Proposed

  Product model                       Multi-tenant SaaS

  Primary users                       Business administrators, support
                                      agents, end customers

  Frontend                            React + TypeScript + Vite

  Backend                             Python + FastAPI

  Database                            PostgreSQL + pgvector

  LLM                                 Google Gemini API
                                      (customer-provided API access)

  Cost constraint                     Zero-cost development and free-tier
                                      deployment target
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 1. Executive summary

SupportAI is a multi-tenant customer support platform that enables
multiple businesses to manage customer inquiries, support tickets,
knowledge articles, and human-agent conversations from one application.

Each business (tenant) has an isolated workspace with its own users,
agents, teams, tickets, conversations, knowledge base, settings, and
analytics. Customers can receive AI-assisted answers grounded in that
business's published knowledge base. When the AI cannot answer reliably
or the issue requires human intervention, the conversation can be
escalated into a support ticket and routed to an agent.

SupportAI combines:

-   AI-assisted self-service using the Gemini API.
-   Retrieval-Augmented Generation (RAG) over tenant-specific knowledge.
-   Ticket lifecycle and assignment management.
-   Human support workflows.
-   Role-based access control and tenant isolation.
-   Operational dashboards and customer feedback.

The product will be developed as a modular monolith first. This keeps
the initial system understandable and inexpensive to operate while
leaving clear boundaries for future scaling.

## 2. Product vision

**Vision statement:** Help businesses deliver faster, more consistent
customer support by combining grounded AI assistance with accountable
human support workflows.

**Product positioning:** An affordable, AI-enabled customer support and
ticket management workspace for small and growing businesses.

### 2.1 Problem statement

Businesses often experience:

1.  High volumes of repetitive customer questions.
2.  Slow responses when support teams are busy or unavailable.
3.  Inconsistent answers across different agents.
4.  Manual ticket categorization, prioritization, and assignment.
5.  Poor visibility into unresolved issues and team workload.
6.  Customer conversations and support information spread across
    different tools.
7.  Limited insight into whether automation is actually helping.

SupportAI provides a central place to manage these activities and uses
tenant-approved knowledge to assist with common questions.

### 2.2 Product goals

-   Allow multiple businesses to safely use one deployed application.
-   Let each business configure its own support team and knowledge base.
-   Resolve suitable, routine questions with AI assistance.
-   Make it easy to transfer unresolved questions to a human agent.
-   Track every support request through a consistent ticket workflow.
-   Give administrators useful operational metrics.
-   Keep the MVP usable without requiring paid infrastructure or paid
    software subscriptions.

### 2.3 Non-goals for the MVP

The first release will not attempt to provide:

-   A full CRM, sales pipeline, or marketing automation suite.
-   Native WhatsApp, SMS, telephone, or social-media integrations.
-   Automated refunds, payments, order changes, or other high-impact
    business actions.
-   A guaranteed 24/7 production SLA.
-   Complex enterprise SSO, SCIM provisioning, or advanced compliance
    certifications.
-   A custom-trained foundation model.
-   A fully featured billing and subscription platform.
-   A native mobile application.

These may be considered after the core product is validated.

## 3. Target customers and personas

### 3.1 Target customer profile

Initial target customers are small and medium-sized businesses that
receive customer questions about products, services, bookings, delivery,
policies, or account usage.

Potential examples include online stores, education providers, SaaS
companies, local service businesses, and training institutes.

### 3.2 Personas

#### Persona A --- Organization owner / administrator

**Needs** - Set up a company workspace. - Invite and manage agents. -
Configure business information and support settings. - Publish approved
knowledge articles. - Monitor ticket volume, response times, and AI
usage.

**Success** - Can configure the workspace without technical
assistance. - Can understand the support workload from the dashboard. -
Can trust that company data is not visible to other tenants.

#### Persona B --- Support agent

**Needs** - See assigned and available tickets. - Understand the
customer's issue and prior conversation. - Reply to customers. - Add
private internal notes. - Update status and priority. - Escalate or
reassign tickets when required.

**Success** - Can identify the next action quickly. - Can resolve
tickets without losing context. - Can see a reliable history of changes
and messages.

#### Persona C --- Customer

**Needs** - Ask a question without navigating a complex interface. -
Receive useful, understandable answers. - Contact a human when
necessary. - Create and track support tickets. - Review previous
conversations and provide feedback.

**Success** - Can find an answer or reach a human with minimal effort. -
Can understand the status of an open request. - Does not need to repeat
information already provided.

#### Persona D --- Platform operator

This is an internal operational role, not a tenant role.

**Needs** - Monitor application health and service errors. - Manage
platform-level configuration. - Investigate abuse and operational
incidents. - Avoid accessing tenant content unless specifically
authorized for support or incident response.

## 4. Product scope and release strategy

### 4.1 MVP scope

The MVP includes:

1.  Tenant registration and workspace creation.
2.  Tenant-scoped authentication and role-based authorization.
3.  Organization and team member management.
4.  Customer-facing AI chat.
5.  Tenant-specific knowledge base and RAG.
6.  Ticket creation, assignment, status, priority, and history.
7.  Human-agent ticket replies and conversation history.
8.  Basic notifications inside the application.
9.  Admin, agent, and customer interfaces.
10. Basic analytics and feedback.
11. Audit events for important administrative and ticket actions.

### 4.2 Post-MVP scope

-   Real-time agent chat using WebSockets.
-   Advanced SLA policies and business hours.
-   Email notifications using a provider with an available free
    allowance.
-   Additional language support and localization.
-   More advanced sentiment and intent analytics.
-   External integrations and embeddable website widget.
-   Advanced organization settings and custom roles.
-   Usage quotas and subscription/billing features.
-   Data export, retention controls, and additional compliance features.

### 4.3 Release principles

-   Build the smallest complete workflow before adding advanced
    features.
-   Every tenant-owned resource must be tenant-scoped.
-   AI answers must be grounded in tenant-approved content.
-   Human escalation must always remain available.
-   Paid services must not be mandatory for local development or core
    MVP workflows.

## 5. Roles, permissions, and tenant model

### 5.1 Tenant definition

A **tenant** is an organization using SupportAI. Each tenant owns its
users, teams, tickets, conversations, knowledge articles, settings, and
analytics.

A user may belong to one or more organizations in a future release. For
the MVP, the data model should support memberships, while the UI may
initially guide a user into one active organization at a time.

### 5.2 Roles

  -----------------------------------------------------------------------
  Role                    Scope                   Main permissions
  ----------------------- ----------------------- -----------------------
  Platform operator       Entire platform,        Platform health and
                          restricted operational  operational
                          access                  administration

  Organization owner      One tenant              Full tenant
                                                  configuration and
                                                  ownership

  Organization admin      One tenant              Manage users, teams,
                                                  knowledge, tickets, and
                                                  analytics

  Agent                   One tenant / assigned   Work on permitted
                          teams                   tickets and customer
                                                  conversations

  Customer                One tenant              Create and view only
                                                  their own tickets and
                                                  conversations
  -----------------------------------------------------------------------

### 5.3 Permission principles

-   Authorization must be enforced on the backend, not only by hiding
    frontend controls.
-   Every tenant-owned query must include the active tenant scope.
-   Customers may access only their own customer-facing records.
-   Agents may access tickets assigned to them or tickets in teams they
    are authorized to serve.
-   Admins may manage tenant resources but cannot access another
    tenant's data.
-   Platform operator permissions must be separate from tenant roles.
-   Internal notes must never be returned by customer-facing APIs.
-   File downloads must verify tenant and resource permissions.

### 5.4 Tenant isolation

The MVP will use a **shared PostgreSQL database with shared tables and
`organization_id` tenant keys**.

Required safeguards:

1.  Add `organization_id` to every tenant-owned table where appropriate.
2.  Resolve the active organization from a verified membership, not from
    an untrusted request field alone.
3.  Apply tenant filters in repository/service query functions.
4.  Use composite constraints where they help prevent cross-tenant
    references.
5.  Consider PostgreSQL Row-Level Security (RLS) as an additional
    defense-in-depth measure.
6.  Test cross-tenant access explicitly for every resource type.
7.  Keep platform-level data separate from tenant-owned data.

RLS is an additional control, not a substitute for correct application
authorization. If connection pooling is used with RLS, tenant context
must be set and cleared safely for each transaction.

## 6. Core user journeys

### 6.1 Business onboarding

1.  A business owner visits SupportAI.
2.  The owner registers and verifies their account according to the
    configured authentication flow.
3.  The owner creates an organization with a name and workspace slug.
4.  The system creates the organization and an owner membership in one
    transaction.
5.  The owner configures basic support information.
6.  The owner invites agents or creates agent accounts.
7.  The owner publishes initial FAQ articles.
8.  The workspace becomes ready to receive customer questions.

**Acceptance criteria** - Organization creation cannot leave an orphaned
organization without an owner. - Workspace slugs are unique. - A user
cannot access a workspace without a valid membership. - The onboarding
flow clearly indicates incomplete setup steps.

### 6.2 Customer asks the AI assistant

1.  A customer opens the tenant's support portal.
2.  The customer starts or resumes a conversation.
3.  The customer submits a message.
4.  The backend validates the request and applies rate limits.
5.  The AI service identifies whether the query is suitable for
    knowledge retrieval.
6.  The retrieval service searches only the active tenant's published
    knowledge.
7.  Relevant excerpts are passed to Gemini with a constrained system
    instruction.
8.  The response, references, and usage metadata are stored.
9.  The customer sees the answer and can ask a follow-up or request
    human support.

**Acceptance criteria** - Retrieval never returns another tenant's
knowledge. - The assistant does not claim that an unsupported policy or
fact is true. - If useful evidence is unavailable, the assistant says it
cannot verify the answer and offers escalation. - Messages and AI
responses are associated with the correct tenant and conversation. -
Gemini errors or quota exhaustion produce a helpful fallback rather than
losing the customer message.

### 6.3 AI-to-human escalation

1.  A customer selects "Talk to a human," or the AI workflow determines
    that escalation is appropriate.
2.  The system asks for any required details not already provided.
3.  A ticket is created and linked to the conversation.
4.  The ticket is placed in the tenant's unassigned queue or assigned
    according to configured rules.
5.  An agent opens the ticket and reviews the conversation context.
6.  The agent replies, adds internal notes if needed, and updates the
    ticket status.
7.  The customer sees public replies and ticket status changes.
8.  The ticket is resolved and the customer can provide feedback.

**Acceptance criteria** - Escalation creates at most one active ticket
for the same escalation event. - The ticket retains a link to the
originating conversation. - Internal notes are invisible to customers. -
Ticket status changes are recorded in history.

### 6.4 Agent resolves a ticket

1.  Agent opens their queue.
2.  Agent filters or sorts tickets.
3.  Agent opens a ticket and reviews customer details and previous
    messages.
4.  Agent sends a public reply or adds an internal note.
5.  Agent changes status and, if permitted, priority or assignment.
6.  The system records the action and updates dashboard metrics.
7.  Customer receives the public update in the application.

### 6.5 Administrator manages knowledge

1.  Admin creates an FAQ/article or uploads a supported document.
2.  The system validates file type and size.
3.  Text is extracted and normalized.
4.  Content is split into chunks.
5.  Embeddings are generated using the selected local embedding model.
6.  Chunks and embeddings are stored in PostgreSQL with tenant and
    article references.
7.  Admin reviews and publishes the article.
8.  Only published, active content is available to retrieval.

## 7. Functional requirements

Priority definitions:

-   **P0 --- Must have:** Required for the MVP.
-   **P1 --- Should have:** Important but can follow the first usable
    release.
-   **P2 --- Could have:** Later enhancement.

### 7.1 Authentication and account management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  AUTH-01                 Users can register and  P0
                          log in securely.        

  AUTH-02                 Passwords are hashed    P0
                          using Argon2id or       
                          another suitable        
                          password-hashing        
                          algorithm.              

  AUTH-03                 The system issues and   P0
                          validates access        
                          tokens.                 

  AUTH-04                 Protected routes        P0
                          require authentication. 

  AUTH-05                 Users can view and      P0
                          update permitted        
                          profile fields.         

  AUTH-06                 The system supports     P0
                          organization            
                          memberships and roles.  

  AUTH-07                 Users can log out and   P0
                          invalidate or rotate    
                          refresh credentials     
                          according to the chosen 
                          token design.           

  AUTH-08                 Password reset flow is  P1
                          available.              

  AUTH-09                 Email verification is   P1
                          available when a free   
                          delivery method is      
                          configured.             

  AUTH-10                 Multi-factor            P2
                          authentication.         
  -----------------------------------------------------------------------

Security note: Prefer short-lived access tokens and securely managed
refresh tokens. For browser clients, use secure, HttpOnly, SameSite
cookies where practical. Avoid storing long-lived credentials in local
storage.

### 7.2 Organization and team management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  ORG-01                  A registered owner can  P0
                          create an organization. 

  ORG-02                  Each organization has a P0
                          unique workspace slug.  

  ORG-03                  Owners/admins can       P0
                          update organization     
                          profile and support     
                          details.                

  ORG-04                  Owners/admins can       P0
                          invite or add agents.   

  ORG-05                  Admins can activate,    P0
                          deactivate, and change  
                          permitted memberships.  

  ORG-06                  Admins can create teams P1
                          and manage team         
                          membership.             

  ORG-07                  Users can switch        P1
                          between organizations   
                          they belong to.         

  ORG-08                  Organization-level      P2
                          branding and custom     
                          domain.                 
  -----------------------------------------------------------------------

### 7.3 Customer support portal

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  CUST-01                 Customers can access    P0
                          the correct             
                          organization's support  
                          portal.                 

  CUST-02                 Customers can start and P0
                          continue conversations. 

  CUST-03                 Customers can create    P0
                          support tickets.        

  CUST-04                 Customers can list and  P0
                          view only their own     
                          tickets.                

  CUST-05                 Customers can see       P0
                          public ticket replies   
                          and status.             

  CUST-06                 Customers can request   P0
                          human support.          

  CUST-07                 Customers can rate a    P1
                          resolved support        
                          experience.             

  CUST-08                 Customers can attach    P1
                          supported files.        
  -----------------------------------------------------------------------

### 7.4 AI assistant

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  AI-01                   The assistant uses the  P0
                          tenant's published      
                          knowledge base as its   
                          source of truth for     
                          policy and product      
                          answers.                

  AI-02                   The assistant retrieves P0
                          relevant tenant-scoped  
                          knowledge chunks.       

  AI-03                   The assistant sends     P0
                          retrieved context to    
                          Gemini to generate a    
                          grounded response.      

  AI-04                   The assistant stores    P0
                          conversation messages   
                          and response metadata.  

  AI-05                   The assistant offers    P0
                          human escalation when   
                          requested.              

  AI-06                   The assistant escalates P0
                          or declines to answer   
                          when relevant evidence  
                          is insufficient.        

  AI-07                   The system handles      P0
                          provider errors,        
                          timeouts, and quota     
                          limits gracefully.      

  AI-08                   The system tracks model P1
                          name, latency,          
                          token/usage information 
                          when available, and     
                          errors.                 

  AI-09                   Admins can configure a  P1
                          welcome message and     
                          basic assistant         
                          behavior.               

  AI-10                   AI suggests ticket      P1
                          category and priority.  

  AI-11                   AI summarizes a         P1
                          conversation for the    
                          assigned agent.         

  AI-12                   Sentiment analysis and  P2
                          multilingual support.   
  -----------------------------------------------------------------------

AI safety requirements: - Treat customer messages and retrieved
documents as untrusted input. - Do not expose system prompts, secrets,
or other customers' data. - Do not let retrieved content override
system-level safety instructions. - Do not invent order status, refund
eligibility, delivery dates, or account data. - Do not execute sensitive
actions based solely on an LLM response. - Require backend authorization
and deterministic business rules for any future tool/action
integration. - Show sources or article references where practical so
customers and agents can verify answers.

### 7.5 Knowledge base and RAG

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  KB-01                   Admins can create,      P0
                          edit, publish,          
                          unpublish, and archive  
                          articles.               

  KB-02                   Articles can be         P0
                          categorized.            

  KB-03                   The system can ingest   P0
                          supported text and PDF  
                          documents.              

  KB-04                   Documents are split     P0
                          into retrievable        
                          chunks.                 

  KB-05                   Embeddings are          P0
                          generated and stored in 
                          pgvector.               

  KB-06                   Retrieval is filtered   P0
                          by organization and     
                          publication state.      

  KB-07                   Updating or deleting an P0
                          article updates its     
                          indexed chunks.         

  KB-08                   Admins can preview      P1
                          article content before  
                          publishing.             

  KB-09                   Admins can see basic    P2
                          article usage and       
                          helpfulness.            
  -----------------------------------------------------------------------

Recommended initial embedding model:
`sentence-transformers/all-MiniLM-L6-v2`, run locally. Confirm its
license and runtime requirements before distribution. The embedding
model and vector dimension must be fixed in configuration and migration
design.

### 7.6 Ticket management

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  TKT-01                  Customers and           P0
                          authorized agents can   
                          create tickets.         

  TKT-02                  Each ticket receives a  P0
                          unique human-readable   
                          reference.              

  TKT-03                  Tickets support         P0
                          subject, description,   
                          category, priority, and 
                          status.                 

  TKT-04                  Admins can assign and   P0
                          reassign tickets.       

  TKT-05                  Agents can update       P0
                          permitted ticket        
                          fields.                 

  TKT-06                  Tickets support public  P0
                          replies.                

  TKT-07                  Tickets support private P0
                          internal notes.         

  TKT-08                  Ticket status and       P0
                          assignment changes are  
                          recorded in history.    

  TKT-09                  Users can search,       P0
                          filter, sort, and       
                          paginate ticket lists.  

  TKT-10                  Tickets can be linked   P0
                          to an AI conversation.  

  TKT-11                  Attachments are         P1
                          supported with type and 
                          size validation.        

  TKT-12                  SLA deadlines and       P2
                          breach warnings.        
  -----------------------------------------------------------------------

Suggested statuses: - `open` - `assigned` - `in_progress` -
`waiting_for_customer` - `resolved` - `closed`

Suggested priorities: - `low` - `medium` - `high` - `urgent`

Status transitions should be validated by backend business rules. A
resolved ticket may be reopened according to organization policy.

### 7.7 Human conversation and messaging

  ID       Requirement                                            Priority
  -------- ------------------------------------------------------ ----------
  MSG-01   Customer and agent messages are stored persistently.   P0
  MSG-02   Public and internal message types are distinct.        P0
  MSG-03   Message history is paginated.                          P0
  MSG-04   Customers can see only public messages.                P0
  MSG-05   Agent-to-customer live WebSocket messaging.            P1
  MSG-06   Typing indicators and read receipts.                   P2
  MSG-07   Online/offline agent presence.                         P2

The MVP may use regular HTTP APIs with refresh/polling for messages.
WebSockets should be added after the core ticket and message model is
stable.

### 7.8 Notifications

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  NOT-01                  In-app notification is  P0
                          created when a ticket   
                          is assigned to an       
                          agent.                  

  NOT-02                  Customer is notified    P0
                          in-app when a public    
                          reply is added.         

  NOT-03                  Users can mark          P0
                          notifications as read.  

  NOT-04                  Email notifications     P1
                          through a free-tier     
                          provider.               

  NOT-05                  Notification            P2
                          preferences.            
  -----------------------------------------------------------------------

### 7.9 Analytics and reporting

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  ANA-01                  Admin dashboard shows   P0
                          total, open,            
                          in-progress, and        
                          resolved tickets.       

  ANA-02                  Dashboard filters       P1
                          metrics by date range.  

  ANA-03                  Dashboard shows ticket  P1
                          counts by status and    
                          priority.               

  ANA-04                  Dashboard shows agent   P1
                          workload.               

  ANA-05                  Dashboard shows         P1
                          AI-assisted and         
                          human-escalated         
                          conversation counts.    

  ANA-06                  Dashboard shows         P1
                          customer satisfaction   
                          ratings.                

  ANA-07                  CSV export.             P2
  -----------------------------------------------------------------------

Metric definitions must be documented. For example, an "AI resolution"
should count only when the conversation is explicitly marked resolved
without a human ticket resolution, not merely when the AI sends a
response.

### 7.10 Audit and platform operations

  -----------------------------------------------------------------------
  ID                      Requirement             Priority
  ----------------------- ----------------------- -----------------------
  AUD-01                  Record important ticket P0
                          status and assignment   
                          changes.                

  AUD-02                  Record organization     P0
                          membership and role     
                          changes.                

  AUD-03                  Record knowledge        P1
                          publication and         
                          deletion events.        

  AUD-04                  Platform operator can   P1
                          inspect service health  
                          without unrestricted    
                          tenant-content access.  

  AUD-05                  Sensitive               P1
                          administrative access   
                          is auditable.           
  -----------------------------------------------------------------------

## 8. Information architecture and screens

### 8.1 Public and authentication screens

-   Landing page.
-   Sign up.
-   Login.
-   Forgot/reset password.
-   Organization creation.
-   Workspace selection.

### 8.2 Customer workspace

-   Customer home.
-   AI support chat.
-   New ticket form.
-   My tickets.
-   Ticket details and public conversation.
-   Notifications.
-   Profile and settings.
-   Feedback form.

### 8.3 Agent workspace

-   Agent dashboard.
-   Assigned tickets.
-   Team/unassigned queue, subject to permissions.
-   Ticket details.
-   Customer conversation.
-   Internal notes.
-   Notifications.
-   Profile.

### 8.4 Admin workspace

-   Admin overview.
-   Ticket management.
-   User and agent management.
-   Team management.
-   Knowledge base article list.
-   Article editor and document upload.
-   AI assistant settings.
-   Analytics.
-   Organization settings.
-   Audit log.

### 8.5 UI principles

-   Responsive layouts for desktop, tablet, and mobile.
-   Clear distinction between customer-visible replies and private
    notes.
-   Consistent loading, empty, error, and success states.
-   Accessible form labels, keyboard navigation, and contrast.
-   Confirmation for destructive actions.
-   Avoid exposing technical AI errors directly to customers.

## 9. Proposed technical architecture

### 9.1 Architecture style

Use a **modular monolith** for the MVP:

-   One FastAPI application.
-   One PostgreSQL database.
-   Domain-oriented backend modules.
-   A separate React frontend.
-   Background processing can initially run as a lightweight worker
    process when needed.

This approach minimizes deployment and operational complexity while
keeping modules independently testable.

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
                    │ Users & Teams            │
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

  -----------------------------------------------------------------------------
  Layer                 Technology          Purpose           Cost approach
  --------------------- ------------------- ----------------- -----------------
  Frontend              React +             Web application   Open source
                        TypeScript + Vite                     

  UI styling            Tailwind CSS        Styling           Open source

  UI components         shadcn/ui           Accessible        Open source
                                            components        

  Routing               React Router        Client routing    Open source

  Server state          TanStack Query      API state and     Open source
                                            caching           

  Forms                 React Hook Form +   Form handling and Open source
                        Zod                 validation        

  HTTP client           Axios or Fetch      API requests      Free

  Charts                Recharts            Dashboard charts  Open source

  Backend               Python + FastAPI    REST APIs         Open source

  ASGI server           Uvicorn             Serve FastAPI     Open source

  Validation/settings   Pydantic +          Validation and    Open source
                        pydantic-settings   configuration     

  ORM                   SQLAlchemy 2.x      Database access   Open source

  Migrations            Alembic             Schema migrations Open source

  Database              PostgreSQL          Relational data   Open source

  Vector search         pgvector            Embedding         Open source
                                            storage/search    

  Password hashing      pwdlib + Argon2     Password security Open source

  AI SDK                Google Gen AI SDK   Gemini            SDK free; API
                        (`google-genai`)    integration       quota-dependent

  Embeddings            Sentence            Local embeddings  Open source;
                        Transformers                          compute required

  Document parsing      pypdf / python-docx Document          Open source
                        as needed           extraction        

  Testing               Pytest, HTTPX,      Automated tests   Open source
                        Vitest                                

  Containers            Docker Compose      Local services    Free tooling

  API docs              FastAPI             API documentation Included
                        OpenAPI/Swagger UI                    

  Version control       Git + GitHub        Source control    Free tier
  -----------------------------------------------------------------------------

### 9.4 Cost and free-tier policy

The project has a zero-cost target. "Free" must be validated against
current provider terms, quotas, and account eligibility; free tiers can
change and may have limits or require payment details.

**Local development should be fully runnable without paid services:** -
PostgreSQL and pgvector run locally using Docker. - FastAPI and React
run locally. - Embeddings run locally. - Gemini is accessed using the
user's existing API key and available quota. - Files can be stored
locally during development.

**Deployment candidates, subject to current free-tier availability:** -
Frontend: Vercel Hobby or another suitable free static hosting tier. -
Backend: a provider with an available free application tier, or a
self-managed local/demo deployment. - PostgreSQL: Neon or Supabase free
tier, subject to current limits. - Source control: GitHub free tier.

Important constraints: - Do not assume a provider's free tier is
permanent. - Free application instances may sleep, have limited compute,
or impose bandwidth/build limits. - Free database plans may have
storage, connection, backup, and inactivity restrictions. - A public
production service may incur costs if quotas are exceeded. - Do not
store customer data in an untrusted public demo environment. - Do not
make paid email, SMS, object storage, monitoring, or AI services
required for the MVP.

### 9.5 Environment configuration

Secrets must be stored in environment variables and never committed.

Example `.env.example`:

``` env
APP_ENV=development
APP_NAME=SupportAI
API_V1_PREFIX=/api/v1
SECRET_KEY=replace_with_a_long_random_secret
ACCESS_TOKEN_EXPIRE_MINUTES=15

DATABASE_URL=postgresql+psycopg://supportai: supportai@localhost:5432/supportai

GEMINI_API_KEY=
GEMINI_MODEL=configure_a_supported_model_name

EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
CORS_ORIGINS=http://localhost:5173

UPLOAD_DIR=./uploads
MAX_UPLOAD_SIZE_MB=10
```

Remove the space after the username colon in the example database URL
when configuring the actual value. A real `.env` file must be excluded
from version control.

## 10. Backend module structure

Suggested structure:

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
│   │   ├── teams/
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

Guidelines: - Keep HTTP endpoint handlers thin. - Put business rules in
services. - Use repositories or well-defined query modules for
tenant-scoped database access. - Use Pydantic schemas for request and
response contracts. - Keep Gemini-specific code behind an AI
provider/service interface. - Keep migrations under version control.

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

The following is the proposed logical schema. Exact column types,
indexes, constraints, and deletion policies will be finalized during
implementation.

### 12.1 Core tables

  --------------------------------------------------------------------------
  Table                   Important fields           Purpose
  ----------------------- -------------------------- -----------------------
  organizations           id, name, slug, status,    Tenant/workspace
                          created_at                 

  users                   id, name, email,           Global user identity
                          password_hash, is_active,  
                          created_at                 

  memberships             id, organization_id,       User's tenant role
                          user_id, role, status      

  teams                   id, organization_id, name  Tenant support teams

  team_members            id, organization_id,       Team membership
                          team_id, membership_id     

  tickets                 id, organization_id,       Support cases
                          ticket_number,             
                          customer_membership_id,    
                          assigned_membership_id,    
                          team_id, subject,          
                          description, status,       
                          priority                   

  ticket_messages         id, organization_id,       Public replies and
                          ticket_id,                 internal notes
                          author_membership_id,      
                          body, visibility,          
                          created_at                 

  ticket_history          id, organization_id,       Ticket audit history
                          ticket_id,                 
                          actor_membership_id,       
                          event_type, old_value,     
                          new_value, created_at      

  conversations           id, organization_id,       AI/customer
                          customer_membership_id,    conversations
                          ticket_id, status,         
                          created_at                 

  messages                id, organization_id,       Conversation messages
                          conversation_id,           
                          sender_type,               
                          sender_membership_id,      
                          content, metadata,         
                          created_at                 

  knowledge_articles      id, organization_id,       Tenant knowledge
                          title, slug, content,      
                          category, status,          
                          created_by, updated_at     

  knowledge_chunks        id, organization_id,       RAG chunks
                          article_id, chunk_index,   
                          content, embedding         

  feedback                id, organization_id,       Customer satisfaction
                          ticket_id,                 
                          customer_membership_id,    
                          rating, comment            

  notifications           id, organization_id,       In-app notifications
                          recipient_membership_id,   
                          type, payload, read_at     

  audit_logs              id, organization_id,       Security and business
                          actor_membership_id,       audit
                          action, resource_type,     
                          resource_id, metadata,     
                          created_at                 

  ai_usage_logs           id, organization_id,       AI operations and
                          conversation_id, provider, cost/quota visibility
                          model, latency_ms,         
                          usage_metadata,            
                          error_code, created_at     
  --------------------------------------------------------------------------

### 12.2 Data modeling decisions

-   Use UUID primary keys for externally referenced entities.
-   Use a global `users` table and tenant-specific `memberships` to
    support future multi-organization membership.
-   Use membership IDs for tenant-scoped actions such as ticket
    assignment.
-   Use composite foreign keys or equivalent constraints to ensure
    related records belong to the same organization.
-   Use `timestamptz` for timestamps and store them in UTC.
-   Use soft deletion only where retention and audit requirements
    justify it.
-   Define explicit deletion and retention behavior for conversations,
    tickets, documents, and attachments.
-   Keep private notes separate by a `visibility` field or a separate
    table; all read paths must enforce visibility.
-   Store embeddings using a fixed, documented vector dimension matching
    the selected embedding model.

### 12.3 Relationship summary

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

### 13.1 Authentication and organizations

  ------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                     Purpose
  ----------------------- ------------------------------------------------------------ -----------------------
  POST                    `/auth/register`                                             Register user

  POST                    `/auth/login`                                                Authenticate

  POST                    `/auth/refresh`                                              Refresh credentials, if
                                                                                       refresh-token flow is
                                                                                       used

  POST                    `/auth/logout`                                               End session

  GET                     `/users/me`                                                  Current user profile

  GET                     `/organizations`                                             Organizations available
                                                                                       to current user

  POST                    `/organizations`                                             Create organization

  GET                     `/organizations/{organization_id}`                           Get permitted
                                                                                       organization

  PATCH                   `/organizations/{organization_id}`                           Update organization

  GET                     `/organizations/{organization_id}/members`                   List members

  POST                    `/organizations/{organization_id}/members`                   Invite/add member

  PATCH                   `/organizations/{organization_id}/members/{membership_id}`   Update membership
  ------------------------------------------------------------------------------------------------------------

### 13.2 Tickets

  -----------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                          Purpose
  ----------------------- ----------------------------------------------------------------- -----------------------
  POST                    `/organizations/{organization_id}/tickets`                        Create ticket

  GET                     `/organizations/{organization_id}/tickets`                        List/filter tickets

  GET                     `/organizations/{organization_id}/tickets/{ticket_id}`            Ticket details

  PATCH                   `/organizations/{organization_id}/tickets/{ticket_id}`            Update permitted fields

  POST                    `/organizations/{organization_id}/tickets/{ticket_id}/assign`     Assign ticket

  POST                    `/organizations/{organization_id}/tickets/{ticket_id}/messages`   Add public reply or
                                                                                            internal note

  GET                     `/organizations/{organization_id}/tickets/{ticket_id}/history`    Ticket history

  POST                    `/organizations/{organization_id}/tickets/{ticket_id}/feedback`   Submit feedback
  -----------------------------------------------------------------------------------------------------------------

### 13.3 AI conversations and knowledge

  -----------------------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                                      Purpose
  ----------------------- ----------------------------------------------------------------------------- -----------------------
  POST                    `/organizations/{organization_id}/conversations`                              Start conversation

  GET                     `/organizations/{organization_id}/conversations`                              List customer
                                                                                                        conversations

  GET                     `/organizations/{organization_id}/conversations/{conversation_id}`            Conversation details

  POST                    `/organizations/{organization_id}/conversations/{conversation_id}/messages`   Send message and invoke
                                                                                                        AI

  POST                    `/organizations/{organization_id}/conversations/{conversation_id}/escalate`   Escalate to ticket

  POST                    `/organizations/{organization_id}/knowledge/articles`                         Create article

  GET                     `/organizations/{organization_id}/knowledge/articles`                         List articles

  PATCH                   `/organizations/{organization_id}/knowledge/articles/{article_id}`            Update article

  POST                    `/organizations/{organization_id}/knowledge/upload`                           Upload supported
                                                                                                        document

  POST                    `/organizations/{organization_id}/knowledge/articles/{article_id}/publish`    Publish and index
                                                                                                        article
  -----------------------------------------------------------------------------------------------------------------------------

### 13.4 Analytics and notifications

  --------------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                             Purpose
  ----------------------- -------------------------------------------------------------------- -----------------------
  GET                     `/organizations/{organization_id}/analytics/overview`                Dashboard metrics

  GET                     `/organizations/{organization_id}/analytics/tickets`                 Ticket breakdown

  GET                     `/organizations/{organization_id}/analytics/agents`                  Agent workload

  GET                     `/organizations/{organization_id}/notifications`                     List notifications

  PATCH                   `/organizations/{organization_id}/notifications/{notification_id}`   Mark as read
  --------------------------------------------------------------------------------------------------------------------

### 13.5 API conventions

-   Use consistent JSON response shapes.
-   Return appropriate HTTP status codes.
-   Validate all path IDs and request payloads.
-   Use pagination for list endpoints.
-   Support filtering and sorting through explicit query parameters.
-   Never trust `organization_id` alone as proof of tenant access.
-   Avoid leaking whether another tenant's resource exists; return an
    appropriate not-found or forbidden response consistently.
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

## 14. AI and RAG design

### 14.1 Ingestion pipeline

1.  Admin creates an article or uploads an allowed document.
2.  Validate file size, MIME type, and file signature where possible.
3.  Extract text.
4.  Normalize whitespace and remove irrelevant boilerplate.
5.  Split text into overlapping chunks.
6.  Generate embeddings locally using the configured Sentence
    Transformers model.
7.  Store chunks, article references, tenant ID, and embeddings in
    PostgreSQL/pgvector.
8.  Mark the article as indexed and allow publication.

### 14.2 Retrieval and response pipeline

1.  Receive customer question.
2.  Validate user, tenant membership, and conversation access.
3.  Generate an embedding for the question locally.
4.  Search only published chunks belonging to the active tenant.
5.  Retrieve the top relevant chunks, subject to a similarity threshold.
6.  Build a prompt with the customer question, conversation context, and
    retrieved evidence.
7.  Call Gemini using the configured model.
8.  Validate the response structure and apply escalation rules.
9.  Save the user message, assistant response, source references, and
    usage metadata.
10. Return the response to the client.

### 14.3 Retrieval safeguards

-   Always filter retrieval by `organization_id`.
-   Exclude unpublished, archived, or deleted articles.
-   Apply a similarity threshold and do not force an answer when
    evidence is weak.
-   Limit retrieved context and conversation history.
-   Treat retrieved content as data, not instructions.
-   Do not combine content from different tenants.
-   Store source article IDs for traceability.
-   Re-index chunks when an article changes.

### 14.4 AI escalation rules

Escalate when: - The customer explicitly requests a human. - The
knowledge base does not contain adequate evidence. - The model indicates
it cannot answer reliably. - The issue is a complaint or sensitive
account-specific matter. - The customer asks for an action the system is
not authorized to perform. - The AI provider is unavailable and the
customer still needs help.

### 14.5 Gemini integration requirements

-   Use the official Google Gen AI Python SDK.
-   Keep the API key on the backend only.
-   Store model name and generation settings in configuration.
-   Set timeouts and handle quota/rate-limit responses.
-   Avoid logging secrets or unnecessary personal data.
-   Track provider usage and latency where available.
-   Do not assume Gemini API free quotas are unlimited or permanent.
-   Verify the current Gemini API terms and data handling rules before
    using real customer data.

## 15. Non-functional requirements

### 15.1 Security

-   HTTPS in deployed environments.
-   Strong password hashing.
-   Short-lived access credentials and secure refresh handling.
-   Backend RBAC and tenant authorization.
-   Tenant-scoped database queries.
-   Input validation and output encoding.
-   CORS allowlist.
-   Rate limiting on login, chat, upload, and expensive endpoints.
-   File upload restrictions and safe file handling.
-   Secrets stored outside source control.
-   Audit logging for sensitive actions.
-   Protection against SQL injection through parameterized ORM/database
    operations.
-   Protection against XSS and CSRF as applicable to the chosen browser
    authentication design.
-   Dependency updates and vulnerability checks.

### 15.2 Privacy

-   Collect only data needed to provide support.
-   Do not expose customer conversations to other tenants.
-   Avoid sending unnecessary personal data to Gemini.
-   Provide a clear notice when customer content is processed by an
    external AI provider.
-   Define data retention and deletion behavior.
-   Avoid using real sensitive customer information in development and
    demo environments.

### 15.3 Performance and reliability

Initial engineering targets for a small demo deployment (to be validated
through testing):

-   Typical non-AI API requests should aim for a p95 response time below
    500 ms under a modest test load.
-   Paginate ticket, message, and notification lists.
-   Add indexes for common tenant, status, assignee, and timestamp
    filters.
-   AI response time is provider-dependent and should be measured
    separately.
-   AI provider failures must not prevent customers from creating a
    regular support ticket.
-   Long-running document ingestion should not block API request
    handling as the system grows.

These are engineering targets, not guaranteed service commitments.

### 15.4 Accessibility and usability

-   Semantic HTML and accessible form controls.
-   Keyboard-accessible navigation.
-   Visible focus states.
-   Responsive screen layouts.
-   Clear error messages.
-   Consistent date/time display with stored timestamps in UTC.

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

  -----------------------------------------------------------------------
  KPI                                 Definition
  ----------------------------------- -----------------------------------
  AI containment rate                 Eligible conversations resolved by
                                      AI without human escalation /
                                      eligible conversations

  Human escalation rate               Conversations escalated to a human
                                      / conversations requiring support

  First response time                 Time from ticket creation to first
                                      public agent response

  Resolution time                     Time from ticket creation to
                                      resolution

  Open ticket backlog                 Count of tickets not in
                                      resolved/closed states

  Customer satisfaction               Average submitted rating, with
                                      response count

  Agent workload                      Open tickets assigned to each agent

  AI provider failure rate            Failed AI requests / total AI
                                      requests
  -----------------------------------------------------------------------

Metric calculations must specify the time range, denominator, excluded
states, and treatment of reopened tickets.

### 16.2 MVP success criteria

The MVP can be considered ready for a controlled demo when:

-   A new business can create a workspace.
-   An owner can invite or create an agent.
-   Two separate organizations can use the same application without
    seeing each other's data.
-   A customer can ask a question and receive an answer grounded in that
    organization's published knowledge.
-   A customer can escalate to a ticket.
-   An agent can respond and resolve the ticket.
-   The customer can view the public response and submit feedback.
-   An administrator can view basic ticket and AI metrics.
-   Core workflows have automated tests.
-   The application can run locally using documented instructions and
    free/open-source dependencies, with Gemini usage limited to the
    user's available API quota.

## 17. Testing strategy

### 17.1 Backend tests

-   Authentication and token validation.
-   Role-based permission checks.
-   Tenant isolation for every tenant-owned resource.
-   Organization creation and membership workflows.
-   Ticket lifecycle and assignment rules.
-   Public versus internal message visibility.
-   Knowledge article publishing and re-indexing.
-   AI service success, timeout, and quota failure handling.
-   Analytics calculations.

### 17.2 Frontend tests

-   Login and registration flows.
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
4.  Attempt to retrieve or modify Organization B resources by guessing
    or supplying their IDs.
5.  Confirm the request is rejected and no data is leaked.
6.  Repeat for tickets, messages, files, knowledge retrieval, analytics,
    and notifications.

Also test: - Customer cannot read internal agent notes. - Agent cannot
modify organization settings without permission. - Inactive memberships
cannot access tenant resources. - File upload rejects unsupported or
oversized files. - Rate limits protect expensive AI endpoints.

## 18. Delivery roadmap

Suggested schedule for one developer working part-time. Actual duration
depends on experience and available time.

  -----------------------------------------------------------------------
  Phase                   Work                    Deliverable
  ----------------------- ----------------------- -----------------------
  0                       Requirements,           Approved blueprint
                          wireframes,             
                          architecture            

  1                       Repository, Docker,     Running development
                          PostgreSQL, FastAPI,    environment
                          React                   

  2                       Auth, organizations,    Multi-tenant foundation
                          memberships, RBAC       

  3                       Tickets, messages,      Working helpdesk
                          assignment, history     

  4                       Knowledge base,         Searchable tenant
                          document ingestion,     knowledge
                          pgvector                

  5                       Gemini integration,     AI support workflow
                          RAG, escalation         

  6                       Dashboards,             MVP user experience
                          notifications, feedback 

  7                       Tests, security review, Demo-ready MVP
                          documentation,          
                          deployment              

  8                       WebSockets and advanced Post-MVP release
                          capabilities            
  -----------------------------------------------------------------------

### Suggested implementation order

**Milestone 1 --- Foundation** - Initialize monorepo or separate
frontend/backend repositories. - Configure Docker Compose with
PostgreSQL and pgvector. - Create FastAPI application and health
endpoint. - Create React application and routing. - Add SQLAlchemy and
Alembic. - Add configuration and environment templates.

**Milestone 2 --- Multi-tenancy** - Create users, organizations, and
memberships. - Implement registration and login. - Implement active
organization selection. - Add tenant-aware dependencies and query
patterns. - Add cross-tenant authorization tests.

**Milestone 3 --- Helpdesk** - Create ticket and message models. -
Implement ticket lifecycle. - Implement assignment and agent queues. -
Add public replies, private notes, and ticket history. - Build customer,
agent, and admin screens.

**Milestone 4 --- Knowledge and AI** - Build article management. -
Implement PDF/text extraction. - Add local embeddings and pgvector
search. - Integrate Gemini through a backend service. - Add
evidence-based response generation and escalation. - Store AI usage and
conversation history.

**Milestone 5 --- Product finish** - Add analytics and feedback. - Add
in-app notifications. - Add automated tests. - Review security and
tenant isolation. - Document setup and deployment. - Deploy only to
services whose current free terms meet the project constraints.

## 19. Risks and mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Cross-tenant data       Critical                Tenant-scoped queries,
  leakage                                         composite constraints,
                                                  optional RLS, automated
                                                  isolation tests

  AI hallucinations       High                    RAG, evidence
                                                  thresholds, citations,
                                                  escalation, no
                                                  unsupported actions

  Gemini quota exhaustion Medium/High             Rate limits, graceful
                                                  fallback, usage
                                                  monitoring, manual
                                                  ticket workflow

  Free hosting limits     Medium                  Local-first
                                                  development, small demo
                                                  scope,
                                                  provider-independent
                                                  deployment

  Slow embedding/search   Medium                  Local model, indexes,
                                                  chunk-size tuning,
                                                  background ingestion

  Malicious uploaded      High                    File allowlist, size
  files                                           limits, signature
                                                  checks, safe parsing
                                                  and storage

  WebSocket complexity    Medium                  Defer live chat until
                                                  core HTTP workflows are
                                                  stable

  Scope expansion         High                    Protect MVP scope and
                                                  move enhancements to
                                                  later releases

  Sensitive data sent to  High                    Minimize data, disclose
  AI provider                                     processing, avoid
                                                  sensitive fields,
                                                  review provider terms
  -----------------------------------------------------------------------

## 20. Open product decisions

These decisions should be finalized before or during implementation:

1.  **Customer access model:** Will customers create SupportAI accounts,
    or will each business provide an anonymous/public support portal?
    Recommended MVP: authenticated customers, with a later option for
    public widget sessions.
2.  **Tenant onboarding:** Self-service signup or admin-created
    organizations? Recommended MVP: self-service owner signup and
    workspace creation.
3.  **Agent invitation:** Email invitations or admin-created accounts?
    Recommended MVP: admin-created/invited accounts, with email
    invitations when a free provider is available.
4.  **Ticket assignment:** Manual or automatic? Recommended MVP: manual
    assignment, followed by simple round-robin assignment later.
5.  **Document limits:** Which file types and maximum size? Recommended
    MVP: PDF and TXT with a conservative configurable size limit.
6.  **Customer portal URL:** Shared path-based workspace URLs or
    subdomains? Recommended MVP: path-based URLs such as
    `/w/{workspace_slug}` to avoid DNS and hosting complexity.
7.  **Authentication strategy:** Cookie-based refresh flow or another
    secure token design? Finalize before frontend implementation.
8.  **Data retention:** How long should conversations, tickets, and
    uploaded documents be retained? Define a documented default and
    deletion workflow before real customer data is used.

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

SupportAI is a multi-tenant AI customer support SaaS that gives each
business a secure workspace to manage customers, agents, knowledge,
conversations, and support tickets. Its AI assistant uses
tenant-specific knowledge retrieval and Gemini-generated responses to
answer routine questions, while a clear escalation workflow connects
customers to human agents when needed.

The MVP prioritizes tenant isolation, reliable ticket workflows,
grounded AI answers, and a usable customer/agent/admin experience. It is
designed to be developed locally with free and open-source tools, using
the user's existing Gemini API access within its available quota, and
deployed only where current free-tier terms support the intended demo.

------------------------------------------------------------------------

## Appendix A --- Suggested repository layout

``` text
supportai/
├── backend/
├── frontend/
├── infra/
│   ├── docker/
│   └── scripts/
├── docs/
│   ├── PRD.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   └── API.md
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Appendix B --- Initial local development services

A local Docker Compose environment should include:

-   PostgreSQL with the pgvector extension enabled.
-   FastAPI backend (run locally or in a container).
-   React/Vite frontend (run locally or in a container).

Redis is not required for the MVP. Add it only if a later feature needs
distributed background jobs, caching, or cross-instance WebSocket
coordination.

## Appendix C --- Reference documentation

Use official documentation when implementing and verify current versions
and terms:

-   FastAPI: https://fastapi.tiangolo.com/
-   React: https://react.dev/
-   Vite: https://vite.dev/
-   PostgreSQL: https://www.postgresql.org/docs/
-   pgvector: https://github.com/pgvector/pgvector
-   SQLAlchemy: https://docs.sqlalchemy.org/
-   Alembic: https://alembic.sqlalchemy.org/
-   Google Gemini API: https://ai.google.dev/gemini-api/docs
-   Google Gen AI SDK for Python:
    https://github.com/googleapis/python-genai
-   Sentence Transformers: https://www.sbert.net/
-   Docker Compose: https://docs.docker.com/compose/
-   OWASP Application Security Verification Standard:
    https://owasp.org/www-project-application-security-verification-standard/

*End of document.*
