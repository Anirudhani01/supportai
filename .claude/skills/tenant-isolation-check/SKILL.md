---
name: tenant-isolation-check
description: Verify that a SupportAI design, diff, or feature cannot leak or modify data across tenants or roles. Use for every change touching tenant-owned data (PRD §5.3–5.4, §17.3, §21) — in architecture review, code review, and test design.
---

# Tenant isolation check

## For each tenant-owned resource touched
1. **Scope source:** active `organization_id` comes from a verified, active membership — not from a path/body field alone.
2. **Queries:** every read/write/count/aggregate/vector search filters by `organization_id` (and publication state for knowledge).
3. **References:** foreign keys/composite constraints prevent linking records across organizations (e.g. assigning a ticket to another tenant's membership).
4. **Role scope:**
   - Customer → only their own tickets/conversations, public messages only.
   - Agent → assigned tickets / authorised queues only.
   - Admin/owner → own tenant only.
   - Platform operator → no unrestricted tenant content.
5. **Visibility:** internal notes excluded from every customer-facing read path (lists, details, notifications, analytics, AI context shown to customer).
6. **Inactive membership:** denied.
7. **Non-disclosure:** another tenant's resource returns a consistent not-found/forbidden — no existence leak.
8. **Side channels:** notifications, analytics, file downloads, AI retrieval, logs, error messages.

## Required tests (PRD §17.3)
For each resource: as Org A member, attempt read/update/delete on Org B resource IDs → rejected, no data leaked. Plus: customer cannot read internal notes; inactive membership blocked.

## Output
Pass/fail per check with file:line evidence, appended to the code or architecture review record. Any fail = blocker.
