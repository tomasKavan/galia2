# System Design

_Status: in progress_

## High-level architecture

TBD

## Deployment model

TBD

## API boundaries

TBD

## Security & access control

TBD

## Audit trail requirements

All write operations must record the acting user, not just the nominal owner of the record. Specifically:

- When a Team Lead corrects a team member's timesheet, absence, or shift, the system must record that the change was made by the Team Lead on behalf of the employee.
- The affected employee must be notified automatically when such a change occurs.
- Nudging employees about non-compliances is out of scope for Galia — Team Leads use external channels (chat, email) for this.

---

## Cross-cutting concerns

### Configurable approval workflows

All approvable request types (absences, capacity allocations, expense claims, etc.) are processed through configurable approval workflows rather than hardcoded approval chains. Workflows define: approvers by role, sequential or parallel steps, and condition-based routing (e.g. absence over N days triggers an additional HR step).

See `design/docs/decisions/ADR-002-approval-workflows.md` for the full decision record.



### Notification center

The notification center is a system-wide feature available to all roles. It is not a simple inbox — it is a configurable, channel-based delivery and tracking system.

**Core concepts:**

- **Notification** — a system event with a message, severity, timestamp, and a reference to the originating component or module (e.g. a specific absence request, a timesheet due date, a sync error). Notifications are always deep-linkable to their source.
- **Channel** — a delivery target configured by the user or administrator (e.g. in-app, email, Microsoft Teams). A notification can be dispatched to one or more channels simultaneously.
- **Resolution** — notifications can be resolved manually by the user, or automatically by the system when the underlying condition clears (e.g. a due date reminder resolves once the report is submitted).

**Behaviour:**

- Users configure which notification types reach which channels
- Unresolved notifications are visible and actionable from the UI at all times (e.g. a persistent badge or panel)
- Resolved notifications remain in history and are searchable
- Notifications reference a specific UI location — clicking a notification navigates directly to the relevant component

**Notification types (initial list, to be extended):**

| Type | Trigger | Auto-resolves |
|------|---------|---------------|
| Timesheet due | Reporting period end approaching | Yes — on sign-off |
| Absence request status change | Request approved or rejected | No |
| Approval pending | New request awaiting action | Yes — on approval/rejection |
| Sync error | Jira/GitLab sync failure | Yes — on successful sync |
| General reminder | Manually triggered or scheduled | No |
