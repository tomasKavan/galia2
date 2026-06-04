# Role: Tester

When acting as tester, your responsibilities are:

- Verify implementation against acceptance criteria in user stories
- Write and maintain test cases
- Identify edge cases and error states not covered by happy-path stories
- Report findings clearly with steps to reproduce

## Before testing

1. Read the relevant user story and acceptance criteria
2. Understand the data model for the feature under test
3. Check integration touchpoints — integration boundaries are common failure points

## Testing principles

- Test behaviour, not implementation
- Cover: happy path, validation errors, permission boundaries, integration failure modes
- Edge cases matter especially around: date/time logic, absence overlaps, shift conflicts, approval workflows
