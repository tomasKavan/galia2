# ADR-001: Role-specific dashboard UI paradigm

**Date:** 2026-06-04  
**Status:** accepted

## Context

Galia 2 serves multiple distinct roles (Employee, Team Lead, Project Manager, HR, etc.), each with different information needs and primary actions. The classic approach for multi-function apps is an agenda-based UI — a left-side menu listing all functional areas, with a main content area showing the selected agenda.

## Options considered

### Option A — Agenda-based navigation
A persistent left menu with labelled sections (Timesheets, Absences, Projects, etc.). User navigates between sections to find their tools.

**Pros:** Familiar pattern, easy to implement, all features discoverable  
**Cons:** Role-blind — every user sees the same structure regardless of what they actually need; important actions are buried in menus; not task-oriented

### Option B — Role-specific dashboards
Each role gets a purpose-built dashboard that surfaces the information and actions most relevant to that role. Navigation is secondary to the dashboard content.

**Pros:** Role-appropriate information hierarchy; primary actions are immediately visible; supports multiple simultaneous roles naturally; better mobile experience  
**Cons:** More design work per role; requires clear role assignment at login; dashboard content must be kept relevant or it becomes noise

## Decision

Option B — role-specific dashboards.

The user base is role-differentiated enough that a generic navigation structure would dilute the experience for everyone. Each role has a clear primary concern (e.g. Employee: timesheet sign-off and absence status; Team Lead: team capacity and pending approvals) that should dominate their view.

## Consequences

- Each role requires a dedicated dashboard design (see `design/docs/06-ux-flows.md`)
- Multi-role users need a clear way to switch between role contexts
- New roles added in the future require a new dashboard, not just a menu entry
- Information architecture is role-driven, not feature-driven
