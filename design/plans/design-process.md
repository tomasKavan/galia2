# Design Process

This document is the living guide for Galia 2's design phase.
It tracks progress, records where artifacts live, and defines rules for how design sessions should proceed.

**Update this file** as steps are completed or the plan changes.

---

## Rules for proceeding

1. Always work one step at a time. Complete and document a step before moving to the next.
2. At the start of each session, read this file and orient the user: what was last completed, what is next.
3. Each step produces a concrete artifact (a section or document). Do not move on until the artifact is written.
4. If a decision has broader architectural impact, create an ADR in `design/docs/decisions/`.
5. It is always OK to revise a completed step — update the artifact and note what changed and why.
6. If scope or priorities shift, update this plan first, then proceed.
7. Keep `.ai/` files in sync when design decisions affect agent context (conventions, integration notes, etc.).

---

## Phases & steps

### Phase 0 — Foundation
_Goal: repo structure and design process in place._

| Step | Artifact | Status |
|------|----------|--------|
| Repo scaffold (.ai/, design/, CLAUDE.md) | Entire repo structure | ✅ done |
| Design process plan | This file | ✅ done |

---

### Phase 1 — Discovery & Requirements
_Goal: shared understanding of who uses the system, what they need, and what constraints apply._

| Step | Artifact | Status |
|------|----------|--------|
| 1.1 User roles & personas | `design/docs/01-roles-and-stories.md` § Roles | ✅ done |
| 1.2 Use cases (per role) | `design/docs/01-roles-and-stories.md` § Use cases | ✅ done |
| 1.3 User stories with acceptance criteria | `design/docs/01-roles-and-stories.md` § Stories | 🔲 not started |
| 1.4 Non-functional requirements | `design/docs/01-roles-and-stories.md` § NFRs | 🔲 not started |

**Next step: 1.3 — user stories with acceptance criteria.**

---

### Phase 2 — System Design
_Goal: overall architecture, boundaries, security model, and connected systems._

| Step | Artifact | Status |
|------|----------|--------|
| 2.1 Connected systems & data ownership | `design/docs/03-integrations.md` | 🔲 not started |
| 2.2 High-level architecture & deployment | `design/docs/02-system-design.md` § Architecture | 🔲 not started |
| 2.3 API boundaries | `design/docs/02-system-design.md` § API boundaries | 🔲 not started |
| 2.4 Security & access control model | `design/docs/02-system-design.md` § Security | 🔲 not started |
| 2.5 Audit trail requirements | `design/docs/02-system-design.md` § Audit | 🔲 not started |

---

### Phase 3 — Data Design
_Goal: domain model and schema that can support all stories and reporting needs._

| Step | Artifact | Status |
|------|----------|--------|
| 3.1 Domain model (entities & relationships) | `design/docs/04-data-model.md` § Domain model | 🔲 not started |
| 3.2 Reporting & analytics requirements | `design/docs/04-data-model.md` § Reporting | 🔲 not started |
| 3.3 Schema definition | `design/docs/04-data-model.md` § Schema | 🔲 not started |

---

### Phase 4 — Technical Design
_Goal: stack decisions, development rules, and API design locked in so coding can start._

| Step | Artifact | Status |
|------|----------|--------|
| 4.1 Technology stack decision | `design/docs/05-tech-stack.md` | 🔲 not started |
| 4.2 Development conventions & rules | `.ai/conventions.md` | 🔲 not started |
| 4.3 API design approach | `design/docs/02-system-design.md` § API design | 🔲 not started |

---

### Phase 5 — UX Design
_Goal: key workflows and screen flows defined for critical paths._

| Step | Artifact | Status |
|------|----------|--------|
| 5.1 Key workflows | `design/docs/06-ux-flows.md` § Workflows | 🔲 not started |
| 5.2 Screen flows for critical paths | `design/docs/06-ux-flows.md` § Screen flows | 🔲 not started |
| 5.3 Edge cases & error states | `design/docs/06-ux-flows.md` § Edge cases | 🔲 not started |

---

### Phase 6 — Delivery Planning
_Goal: MVP scope locked, milestones set, team ready to build._

| Step | Artifact | Status |
|------|----------|--------|
| 6.1 MVP scope definition | `design/plans/mvp-scope.md` | 🔲 not started |
| 6.2 Milestones & target dates | `design/plans/milestones.md` | 🔲 not started |
| 6.3 Migration / seed data strategy | `design/plans/mvp-scope.md` § Migration | 🔲 not started |
