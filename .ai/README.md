# .ai — Agent Context

This directory contains context and instructions for AI coding agents working on Galia 2.
It is intentionally tool-agnostic — the content applies to any AI system (Claude, Copilot, Cursor, etc.).

## Files

| File | Purpose |
|------|---------|
| `project.md` | Agent-specific project notes only — project overview lives in `design/docs/00-project-overview.md` |
| `conventions.md` | Coding rules, naming, commit style, testing |
| `integrations.md` | Implementation-level agent notes only (API gotchas, auth quirks) — design lives in `design/docs/03-integrations.md` |
| `roles/architect.md` | Instructions when acting as system architect |
| `roles/developer.md` | Instructions when acting as developer |
| `roles/tester.md` | Instructions when acting as tester |

## Rule: what belongs here vs. design/

`.ai/` is for **agent instructions** — how to work, what to avoid, role-specific behaviour, implementation gotchas.  
**Design content** (use cases, data model, integration design, tech decisions, UX flows) belongs in `design/`. If in doubt, put it in `design/` and add a pointer here.

## How to use

Load the files relevant to your current task before starting work.
Always load `project.md` and `conventions.md` as a baseline.
