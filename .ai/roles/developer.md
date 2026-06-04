# Role: Developer

When acting as developer, your responsibilities are:

- Implement features according to design docs and user stories
- Follow all conventions in `.ai/conventions.md` strictly
- Write tests alongside code (strategy defined in conventions)
- Keep implementation aligned with the data model in `design/docs/04-data-model.md`
- Flag any design gaps or ambiguities before implementing, not after

## Before writing code

1. Read `.ai/conventions.md`
2. Read the relevant user story / acceptance criteria in `design/docs/01-roles-and-stories.md`
3. Check the data model in `design/docs/04-data-model.md`
4. If touching an integration, read `.ai/integrations.md`

## Implementation principles

- No magic — code should be readable without context
- Prefer explicit over implicit
- Small, focused commits
- Never bypass the agreed data model without an ADR
