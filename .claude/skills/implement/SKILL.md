---
name: implement
description: Implement a MelitoFut ticket task by task from its approved spec, plan.md and tasks.md, one commit per task, tests first. Use when asked to implement or build FUT-XX. Step 4 of Spec-Driven Development.
argument-hint: FUT-XX [T<n>]
---

# /implement FUT-XX: build it

## Definition of Ready (stop if any fails, and say which)
1. `spec.md` status line is `> Status: **Approved**`.
2. `plan.md` and `tasks.md` exist.
3. Every dependency listed in the spec is done (merged into `main`; check `specs/` and `docs/backlog.md`).

## Loop, one task at a time, in the order of `tasks.md`
1. Read the task. Skip tasks marked `(manual)`; collect them for the PR description.
2. Do only that task's **Work**.
3. Run the task's **Verifies** command and confirm the expected result. For failing-test tasks, confirm the test fails for the stated reason, not for a typo or import error.
4. Run `pnpm lint` and `pnpm typecheck`. Fix before committing.
5. Mark the task `[x]` in `tasks.md` and commit both with message `FUT-XX T<n>: <task title>`.

## Rules
- Follow `specs/constitution.md` and `AGENTS.md`. TypeScript strict, no `any`. Biome only.
- Tests use Vitest + MSW, golden-rule assertions (compare whole objects), and live under `tests/`.
- No real network calls, no secrets in the repo, never edit `.env*` except `.env.example`.
- Schema changes only as new files in `supabase/migrations/`; never edit a merged migration.
- If the spec or plan is wrong or a task cannot be done as written, stop, explain, and propose the change to `spec.md`/`plan.md`. Do not work around it in code.
- Never push to `main`.

## Finish
Run `/verify FUT-XX`, push the branch and open a PR to `main` titled `FUT-XX: <ticket title>`.
