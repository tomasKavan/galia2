# Project Overview

## What is this

Galia 2 is an employee self-service hub covering:
- Shift tracking
- Absence requests
- Time reporting
- Manager layer for team and project oversight

It is a ground-up rewrite and significant expansion of Galia 1. We are not inheriting Galia 1's codebase or data model.

## Goals

- Replace Galia 1 with a broader, more capable system
- Integrate with corporate tooling (Flexi, Jira, O365, GitLab)
- Ship an MVP as early as possible with a small team using agentic coding heavily

See [../plans/mvp-scope.md](../plans/mvp-scope.md) for MVP scope definition.

## Non-goals (v1)

- Multi-tenancy / SaaS offering (may be considered later)

## Team

- **Tomas Kavan** — system architect (`tomas.kavan@hexagon.com`)
- 1 developer (TBD)
- 1 tester (TBD)

## Integrations

| System | Purpose |
|--------|---------|
| ABRA Flexi | Contracts, payroll, invoicing |
| Jira | Work items sync |
| Microsoft O365 | Calendar, identity (SSO) |
| GitLab | Timesheet suggestions |

See [03-integrations.md](03-integrations.md) for detailed integration design.

## Current phase

Design — defining user roles, use cases, system design, data model, and tech stack.

