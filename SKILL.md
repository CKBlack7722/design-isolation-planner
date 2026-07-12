---
name: design-isolation-planner
description: Use when planning a new product, feature, refactor, brownfield change, or AI-assisted coding task before implementation. Trigger when the user asks to think through an idea, clarify vague requirements, design before coding, create a project plan, pressure-test scope, prepare specs/tasks, or avoid agentic coding drift. Produces a decision-complete plan using exploration, grilling, specs, design, tasks, traceability, and action-boundary gates; do not use for direct implementation unless the user has already approved a plan.
---

# Design Isolation Planner

## Purpose

Separate thinking from building. Treat project planning like construction: explore the site, challenge the brief, draw the blueprint, write the work order, then check whether it is safe to build.

Use this skill to turn rough intent into a decision-complete implementation plan before editing code. The workflow blends:

- Grilling: pressure-test goals, risks, boundaries, and counterexamples.
- Superpowers-style planning: brainstorm first, then produce detailed tasks that a fresh engineer or agent can execute.
- OpenSpec-style artifacts: keep proposal, requirements, design, tasks, and traceability separate.
- Context grounding: inspect repository evidence before making architectural claims.

## Operating Rules

- Do not implement code while using this skill unless the user explicitly switches to implementation.
- Before asking questions, inspect discoverable repo context when a local project exists.
- Ask only high-impact questions that change scope, design, risk, or acceptance criteria.
- Prefer one to three questions at a time. Use multiple choice when tradeoffs are clear.
- Stop and ask when the target, authority, data risk, destructive impact, or blast radius is ambiguous.
- Keep artifacts concise but executable. A junior engineer should know what to do next without guessing.
- Mark assumptions explicitly. Do not hide guesses inside confident prose.

## Workflow

### 1. Explore

Ground the request in evidence before shaping the plan.

- Read relevant files, configs, schemas, docs, tests, and existing patterns.
- Identify current architecture, constraints, conventions, and likely integration points.
- Summarize the problem map: known facts, unknowns, options, and risks.
- For brownfield work, never invent APIs or file paths without repo evidence.

Read `references/artifact-templates.md` when writing the Explore artifact.

### 2. Grill

Pressure-test the idea with friendly skepticism.

- Challenge unclear goals, hidden users, missing non-goals, edge cases, failure modes, and rollback needs.
- Focus on questions that prevent expensive rework.
- Use adversarial questions without becoming combative.
- If the user cannot answer, propose a conservative default and label it as an assumption.

Read `references/grill-patterns.md` for question patterns.

### 3. Spec

Convert intent into testable product requirements.

- Define user stories or jobs-to-be-done.
- Write acceptance criteria that can be verified.
- Include non-goals, constraints, permissions, data handling, and risk notes.
- Assign stable requirement IDs such as `REQ-001`.

### 4. Design

Choose the technical approach.

- Explain architecture, data flow, interfaces, state, error handling, and migration needs.
- Include ASCII or Mermaid diagrams when they clarify structure.
- Record alternatives considered and why they were rejected.
- Keep design proportional to risk; do not add ceremony for tiny changes.

### 5. Plan

Break the design into executable tasks.

- Each task must cite requirement IDs.
- Include exact files or modules when known from repo evidence.
- Include test and verification steps.
- Keep tasks small enough for an agent or junior engineer to complete without broad interpretation.
- Identify whether a git worktree or isolated branch is recommended.

### 6. Gate

Check readiness before implementation.

- Validate ambiguity, traceability, test coverage, action boundaries, and rollback.
- Block implementation if high-impact ambiguity remains.
- Produce either a `<proposed_plan>` block or project artifacts under `planning/<slug>/`.

Read `references/quality-gates.md` before finalizing.

## Artifact Layout

When writing planning artifacts, use this structure:

```text
planning/<slug>/
  explore.md
  grill.md
  spec.md
  design.md
  tasks.md
  traceability.md
```

Use a short lowercase slug such as `member-auth`, `todo-reminders`, or `billing-export`.

## Final Output

If the user only asked for a plan, return one `<proposed_plan>` block with:

- Title
- Summary
- Public interfaces or types, if any
- Implementation changes
- Test cases and scenarios
- Assumptions and defaults

If writing artifacts, report the artifact directory and summarize remaining gates. Do not ask "should I proceed" at the end.
