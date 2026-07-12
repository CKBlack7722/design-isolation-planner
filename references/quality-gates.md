# Quality Gates

Run these checks before finalizing a plan or allowing implementation to start.

## Spec Completeness

- Each requirement has a stable ID.
- Each requirement is observable or testable.
- User, goal, non-goals, and constraints are explicit.
- Ambiguous requirements are marked as assumptions or open questions.

## Design Feasibility

- Design is grounded in repository evidence when a repo exists.
- Interfaces, data flow, state, and error handling are described.
- Alternatives are recorded when the choice is not obvious.
- Migration, compatibility, security, and rollback are considered when relevant.

## Task Executability

- Each task is small and action-oriented.
- Each task cites one or more requirement IDs.
- Files or modules are named when discoverable.
- Verification steps are included.
- Test-first ordering is used when risk justifies it.

## Traceability

- Every requirement maps to design and tasks.
- Every high-risk task maps to a verification step.
- No implementation task exists without a requirement or explicit maintenance rationale.
- Open questions are not hidden inside tasks.

## Action Boundary

Block implementation and ask the user when:

- The target repo, branch, environment, account, or data set is unclear.
- The work can destroy, publish, deploy, bill, message users, or expose private data.
- Rollback is required but not defined.
- The plan depends on an external tool, credential, or service not available in the environment.

## Final Readiness

Use these statuses:

- `Ready`: requirements, design, tasks, tests, and boundaries are clear.
- `Ready with assumptions`: safe defaults are documented and low risk.
- `Blocked`: high-impact ambiguity or unsafe action boundary remains.
