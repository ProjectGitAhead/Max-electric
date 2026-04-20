---
name: using-superpowers
description: Use when starting a task to enforce skill-first execution, explicit testing plans, and iterative verification.
---

# Using Superpowers

## When to Use

Use this skill at the start of each non-trivial request and whenever you are about to implement code changes.

## Workflow

1. Check whether any specialized skill applies before taking action.
2. State success criteria and define a concrete testing plan before editing code.
3. Implement in small, verifiable increments.
4. Run focused verification commands that prove the changed behavior.
5. Share concise evidence and update next steps if follow-up work remains.

## Best Practices

- Prefer deterministic checks over assumptions.
- Keep changes scoped to the user request.
- Avoid claiming completion without runtime evidence.
