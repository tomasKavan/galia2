# Integrations

_Status: in progress_

## Overview

| System | Direction | Purpose |
|--------|-----------|---------|
| ABRA Flexi | Flexi → Galia 2 (master) | Contracts, payroll, invoicing |
| Jira | Bidirectional | Work items sync |
| Microsoft O365 | O365 → Galia 2 | Identity (SSO), calendar |
| GitLab | GitLab → Galia 2 (read-only) | Timesheet suggestions |

## Data ownership

Flexi is the master for employee contracts — changes flow from Flexi into Galia 2, not the other way.
O365 is the identity provider — all authentication flows through Azure AD.
GitLab activity is a suggestion source only — user must confirm before it counts as logged time.

## Integration patterns

TBD — webhook vs. polling, error handling, retry strategy.

---

## ABRA Flexi

**Purpose:** Contracts, payroll, invoicing  
**Auth:** TBD  
**Base URL:** TBD  
**Key entities:** TBD (contracts, employees, payroll records)

---

## Jira

**Purpose:** Work items sync  
**Auth:** TBD (likely OAuth 2.0 / API token)  
**Key entities:** Issues, projects, worklogs

---

## Microsoft O365

**Purpose:** Calendar integration, identity / SSO  
**Auth:** Azure AD / MSAL (OAuth 2.0)  
**Key entities:** Users, calendar events

---

## GitLab

**Purpose:** Timesheet suggestions (derive logged time from commit/MR activity)  
**Auth:** TBD (personal access token or OAuth)  
**Key entities:** Commits, merge requests, pipelines
