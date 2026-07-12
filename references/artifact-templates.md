# Artifact Templates

Use these templates when writing `planning/<slug>/` artifacts.

## explore.md

```markdown
# Explore: <title>

## Request
<one paragraph restating the user intent>

## Repository Evidence
- <file/path or source>: <fact learned>

## Problem Map
- Goal:
- Users:
- Current state:
- Constraints:
- Unknowns:

## Options
1. <option> - <tradeoff>
2. <option> - <tradeoff>

## Early Risks
- <risk and why it matters>
```

## grill.md

```markdown
# Grill: <title>

## High-Impact Questions
1. <question>
   - Default if unanswered:
   - Why it matters:

## Answers Received
- <answer or assumption>

## Decisions Locked
- <decision>

## Still Ambiguous
- <ambiguity and impact>
```

## spec.md

```markdown
# Spec: <title>

## Summary
<what and why, not implementation details>

## Requirements
- REQ-001: <testable requirement>
- REQ-002: <testable requirement>

## Acceptance Criteria
- AC-001: Given <state>, when <event>, then <observable result>.

## Non-Goals
- <explicit exclusion>

## Risks And Constraints
- <risk, constraint, or policy>
```

## design.md

~~~markdown
# Design: <title>

## Approach
<technical approach>

## Interfaces And Data Flow
<APIs, schemas, state, events, or UI flow>

## Diagram
```text
<ASCII diagram or mermaid if useful>
```

## Alternatives Considered
- <alternative>: rejected because <reason>

## Failure Modes
- <failure>: <handling>
~~~

## tasks.md

```markdown
# Tasks: <title>

## Implementation Tasks
- [ ] T001 [REQ-001] <small task>
  - Files:
  - Steps:
  - Verify:

## Test Tasks
- [ ] T900 [REQ-001] <test task>

## Worktree Recommendation
<yes/no and reason>
```

## traceability.md

```markdown
# Traceability: <title>

| Requirement | Design Section | Tasks | Tests | Status |
| --- | --- | --- | --- | --- |
| REQ-001 | <section> | T001 | T900 | planned |

## Gate Result
- Ambiguity:
- Coverage:
- Action boundary:
- Ready for implementation:
```
