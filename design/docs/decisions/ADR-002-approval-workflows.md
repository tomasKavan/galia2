# ADR-002: Configurable approval workflows

**Date:** 2026-06-04  
**Status:** accepted

## Context

Galia 2 handles multiple types of requests that require approval — absence requests, capacity allocation, expense claims, and others. Different request types have different approval chains, different numbers of approvers, and different rules for when escalation or parallel approval is needed. These rules may also vary by team, project, or company policy.

A hardcoded approval model (e.g. "Team Lead always approves absences") would be too rigid and would require code changes to accommodate policy changes.

## Options considered

### Option A — Hardcoded approval chains per request type
Each request type has a fixed approval path defined in code.

**Pros:** Simple to implement, easy to reason about  
**Cons:** Inflexible; policy changes require deployments; cannot accommodate variations by team or project

### Option B — Configurable approval workflows
Approval paths are defined as configurable workflows. Each request type has an associated workflow that specifies: who approves (by role), in what order (sequential or parallel), and what conditions trigger escalation or automatic approval/rejection.

**Pros:** Flexible; policy changes are configuration, not code; supports complex real-world approval chains  
**Cons:** More complex to design and implement; requires a workflow configuration UI

## Decision

Option B — configurable approval workflows.

Approval paths must be configurable per request type, with support for: single approver, sequential multi-step approval, parallel approval, and condition-based routing (e.g. absence over N days requires additional HR approval).

## Consequences

- A workflow configuration model is needed in the data model
- An admin interface for defining approval workflows is required
- Every approvable request type must be registered against a workflow
- Team Lead, HR, PM and others act as approval participants in workflows — their role is defined by the workflow, not hardcoded
- Audit trail must record each approval step and decision
