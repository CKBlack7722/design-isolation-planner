# Grill Patterns

Use these questions to pressure-test a project idea before design. Pick only the patterns that materially affect the plan.

## Goal And User

- Who is the primary user, and what painful outcome are they trying to avoid?
- What must be true for this project to count as successful?
- What would make the project look successful but actually fail the user?
- Is this solving a workflow problem, a data problem, a trust problem, or a speed problem?

## Scope And Non-Goals

- What is explicitly out of scope for the first version?
- Which nice-to-have feature would create the most complexity?
- What existing behavior must not change?
- What should the system refuse to do?

## Counterexamples

- Give one example input that should work.
- Give one example input that should be rejected.
- Give one edge case that users will definitely try.
- What is the smallest version that still proves the idea?

## Data, Permissions, And Risk

- What sensitive data is read, stored, changed, deleted, exported, or sent externally?
- Who is authorized to perform the action?
- What audit trail is required?
- What is the rollback path if the agent or implementation does the wrong thing?

## Technical Boundaries

- Which subsystem owns the source of truth?
- Which existing API, schema, or UI pattern should be reused?
- What performance, latency, or reliability limit matters?
- What migration or compatibility constraint blocks naive implementation?

## Action Boundary Stop Signs

Stop and ask before planning implementation when:

- The target environment, account, repo, database, or branch is unclear.
- The request can delete, overwrite, migrate, publish, deploy, bill, email users, or expose secrets.
- The user asks for broad autonomous action without success criteria.
- The safest correct action depends on external authority or credentials.
