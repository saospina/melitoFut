---
name: tasks
description: Break a MelitoFut plan.md into tasks.md (small, verifiable, one commit each, failing tests first). Use after /plan. Step 3 of Spec-Driven Development.
argument-hint: FUT-XX
---

# /tasks FUT-XX: task breakdown

## Gate
`spec.md` is `Status: **Approved**` and `plan.md` exists. Otherwise stop and say which is missing.

## Write `specs/FUT-XX-<slug>/tasks.md`
Use `specs/FUT-02-base-repository/tasks.md` as the format reference. Header:

```
> Sources: `spec.md` (approved), `plan.md`, `specs/constitution.md`.
> Each task is one commit. Order: migrations and types → failing tests → implementation → deployment → closing.
```

Phases, in order:
1. **Migrations, types and setup.**
2. **Failing tests**: one or more tasks per acceptance criterion; each test must fail for the right reason before the code exists.
3. **Implementation**: the smallest code that makes the failing tests pass.
4. **Deployment and manual checks**: Meta, Vercel or GitHub settings, marked `(manual)` and owned by the organizer.
5. **Closing**: final verification (`pnpm lint && pnpm typecheck && pnpm test && pnpm build`) and Definition of Done sign-off.

Each task:
```
### [ ] T<n> · <title>
- **Covers:** AC numbers (and edge cases)
- **Work:** files and what changes
- **Verifies:** the command and the expected result (including "fails because …" for test tasks)
```

## Check before finishing
- Every AC in `plan.md` §10 appears in at least one task's **Covers**.
- No task is bigger than one reviewable commit.

Commit `FUT-XX: tasks`. Then run `/implement FUT-XX`.
