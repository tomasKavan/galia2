# User Roles & Stories

_Status: roles draft complete — use cases and stories not started_

---

## Roles & Personas

### Role overview

| Role | Type | Stacks on |
|------|------|-----------|
| Employee | Internal | — |
| Team Lead / Line Manager | Internal | Employee |
| Project Manager | Internal | Employee |
| HR Planner | Internal | — |
| Controller / Accountant | Internal | — |
| Supplier | External | — |
| Supplier Handler | Internal | Team Lead (supplier-scoped variant) |
| Jira Admin | Internal / Technical | Employee or System Admin |

> **Multi-role note:** Users commonly hold more than one role (e.g. a Team Lead is also an Employee; a PM may also manage a team). The system must support role stacking per user.

---

### Employee

**Who:** Regular internal staff member — developer, designer, analyst, etc.

**What they care about:** Getting their time and absence reporting done quickly with minimal friction. Having a clear view of their own situation (contracts, vacation balance, salary).

**Frequency:** Daily to weekly.

**Technical comfort:** Mixed — interface must be simple and self-explanatory.

**Key capabilities from brainstorm:**
- View and report time against projects and work items
- Manage shifts and absences (view, request)
- Track vacation balance and other absence types
- View contract details 
- See salary processing state and payment status _(flagged: likely later phase)_
- Submit other requests (tax forms, hardware, etc.) _(flagged: likely later phase)_
- Travel requests, per diems, cost reimbursement _(flagged: likely later phase)_

---

### Team Lead / Line Manager

**Who:** Manager of an internal team. Also an Employee themselves.

**What they care about:** Team visibility — who is available, what work is in progress, where are the bottlenecks. Approving requests without friction.

**Frequency:** Daily.

**Technical comfort:** Moderate.

**Key capabilities from brainstorm:**
- Team overview (members, current assignments, absences)
- Team capacity and absence planning
- Approve/reject absence requests and other employee requests
- Team reports and insights
- Team salary overview and history _(flagged: sensitive data — access control critical)_ _(flagged: likely later phase)_
- Team budget consumption _(flagged: likely later phase)_
- Travel approvals _(flagged: likely later phase)_

---

### Project Manager

**Who:** Internal PM responsible for one or more projects. Likely also an Employee.

**What they care about:** Budget control, forecasting, and cost visibility at the project level. Knows what was planned, what is actual, and what the forecast looks like.

**Frequency:** Weekly to monthly.

**Technical comfort:** Moderate to high.

**Key capabilities from brainstorm:**
- Project dashboard — budget, actuals, forecast (FC)
- Approve or constrain work item allocations
- Internal project reallocation
- Drill-down into project cost details
- Travel cost approvals _(flagged: likely later phase)_

---

### HR Planner

**Who:** HR professional responsible for workforce capacity, compliance, and payroll.

**What they care about:** Complete and accurate view across all employees — shift coverage, absence patterns, legal compliance, payroll readiness.

**Frequency:** Daily to weekly.

**Technical comfort:** Moderate.

**Key capabilities from brainstorm:**
- Shift, capacity, and absence overview across all employees
- Verify fulfilment of legal/labour requirements _(flagged: likely later phase)_
- Holiday consumption overview
- Payroll export

---

### Controller / Accountant

**Who:** Finance professional with oversight across a business area or division.

**What they care about:** Actuals vs. budget vs. forecast at the BA/division level. Completeness of reporting. Export to Hexagon PRO.

**Frequency:** Weekly to monthly (higher around reporting periods).

**Technical comfort:** Moderate.

**Key capabilities from brainstorm:**
- Costs, forecast, and budget draft view per BA/division
- Completeness report (who hasn't reported, what is missing)
- Hexagon PRO export _(flagged: integration dependency )_

---

### Supplier

**Who:** External supplier or contractor with a formal contract. Accesses the system via a limited external-facing portal.

**What they care about:** Reporting delivery accurately, tracking invoice status, getting paid.

**Frequency:** Weekly to monthly.

**Technical comfort:** Mixed — onboarding must be simple; they are not daily users.

**Key capabilities from brainstorm:**
- View contract details and reporting requirements
- Delivery reporting and reporting history
- Notify delivery interruption
- Invoice overview and payment status _(flagged: likely later phase)_
- Submit invoices _(flagged: likely later phase)_

> **Note:** Supplier is an external user. But his users are handled by our internal Identity provider.

---

### Supplier Handler

**Who:** Internal person responsible for managing one or more supplier relationships. Likely also an Employee, possibly a Team Lead.

**What they care about:** Visibility of supplier delivery, approvals, and budget exposure.

**Frequency:** Weekly.

**Technical comfort:** Moderate.

**Key capabilities from brainstorm:**
- Same structure as Team Lead but scoped to supplier relationships instead of internal team members
- Supplier delivery overview and reporting visibility
- Approve/reject supplier-related requests
- Supplier budget exposure

> **Decision:** Supplier Handler is a supplier-scoped variant of Team Lead, not a separate role. Implemented as Team Lead with supplier scope permissions.

---

### Jira Admin

**Who:** Internal technical user responsible for the Jira integration — keeping the connection healthy and the work item sync accurate.

**What they care about:** The Jira↔Galia 2 sync working correctly. Knowing which projects are connected, which work item types are mapped, and catching sync errors before they affect reporting.

**Frequency:** Infrequent for configuration; periodic check-ins on sync health.

**Technical comfort:** High.

**Key capabilities:**
- Manage Jira connection configuration (credentials, project mappings)
- Set up work item types and hierarchy levels per project
- Dedicated sync dashboard — overview of connected projects, sync status, errors and warnings
- Trigger manual re-sync if needed

> **Decision:** Jira Admin is a real persona with a dedicated dashboard. Not a permission flag — a distinct role.

---

## Deferred / flagged items

The following appeared in the brainstorm but are likely **later-phase** features:

| Feature | Mentioned under |
|---------|----------------|
| Travel requests, per diems, cost reimbursement | Employee, Team Lead, PM |
| Salary processing state and payment status | Employee |
| Team salary overview and history | Team Lead |
| Team budget consumption | Team Lead |
| Travel approvals | Team Lead, PM |
| Invoice overview and payment status | Supplier |
| Submit invoices | Supplier |
| Verify fulfilment of legal/labour requirements | HR Planner |
| Hexagon PRO export | Controller |
| Tax processing requests | Employee |
| Other requests (hardware, etc.) | Employee |
| Shift requests / reservations | Employee |

These are noted here so they don't get lost, but they should not drive MVP scope.

---

## Use cases

_Use case IDs are stable references for user stories and acceptance criteria._

### Employee

| ID | Use case |
|----|----------|
| UC-E1 | View timesheet — time spent per work item and project over a period |
| UC-E2 | Review and sign off a pre-populated time report (suggested from GitLab / Jira / O365 activity) |
| UC-E3 | Adjust a suggested time report before signing off |
| UC-E4 | View work time insights — breakdown by project, work item type, trends |
| UC-E5 | View assigned shift schedule (strict shifting) |
| UC-E6 | Indicate planned working hours (flexible shifting) |
| UC-E7 | Request an absence (holiday, sick day, other) |
| UC-E8 | View absence and holiday budget — remaining days, spent, planned |
| UC-E9 | View status of submitted requests (absence requests, other) |
| UC-E10 | View and act on notifications and due date reminders |

---

### Team Lead / Line Manager

_Applies equally to Supplier Handler, scoped to supplier subordinates instead of internal team members._

| ID | Use case |
|----|----------|
| UC-TL1 | View team capacity plan — availability and absences over a foreseeable future horizon |
| UC-TL2 | Initiate or respond to a capacity allocation request with a PM (offer, accept, reject, counter-offer) |
| UC-TL3 | Act as an approver in a configurable approval workflow (absence, capacity, or other request types) with team plan visible in context |
| UC-TL4 | View team non-compliances — overdue timesheets, holiday budget over/underdrafts, missing reports |
| UC-TL5 | View details of a team member's timesheets, shifts, absences, and requests |
| UC-TL6 | Correct a team member's timesheet, shift, absence, or request on their behalf (system records the actor; employee is notified automatically) |
| UC-TL7 | View team reports and insights |

---

### Project Manager

| ID | Use case |
|----|----------|
| UC-PM1 | View project dashboard — budget, actuals, forecast |
| UC-PM2 | Approve or constrain work item allocations |
| UC-PM3 | Reallocate costs between internal projects |
| UC-PM4 | Drill down into project cost details |

---

### HR Planner

| ID | Use case |
|----|----------|
| UC-HR1 | View shift, capacity, and absence overview across all employees |
| UC-HR2 | View holiday consumption overview |
| UC-HR3 | Export payroll data |

---

### Controller / Accountant

| ID | Use case |
|----|----------|
| UC-CA1 | View costs, forecast, and budget draft per BA/division |
| UC-CA2 | View completeness report — who hasn't reported, what is missing |

---

### Supplier

| ID | Use case |
|----|----------|
| UC-S1 | View contract details and reporting requirements |
| UC-S2 | Submit a delivery report |
| UC-S3 | View delivery reporting history |
| UC-S4 | Notify a delivery interruption |

---

### Supplier Handler

| ID | Use case |
|----|----------|
| UC-SH1 | View supplier delivery overview and reporting status |
| UC-SH2 | Approve or reject supplier-related requests |
| UC-SH3 | View supplier budget exposure |

---

### Jira Admin

| ID | Use case |
|----|----------|
| UC-JA1 | Manage Jira connection configuration (credentials, project mappings) |
| UC-JA2 | Configure work item types and hierarchy levels per project |
| UC-JA3 | Monitor sync status — connected projects, errors, warnings |
| UC-JA4 | Trigger a manual re-sync |

---

### Cross-cutting

| ID | Use case |
|----|----------|
| UC-X1 | Log in via O365 SSO |
| UC-X2 | Receive, view, and act on notifications via configured channels (see `design/docs/02-system-design.md` § Notification center) |

---

## User stories

_Not started._

---

## Non-functional requirements

_Not started._
