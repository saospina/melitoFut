# MelitoFut

A WhatsApp bot that manages attendance for amateur soccer matches among a group of friends. It sends private invitations to each player (no WhatsApp group required), collects their responses via a single tap ("I'm in" / "I'm out" / "Maybe"), and provides the organizer with a list of confirmed players.

- Organizer: Anthony (the sole administrator).
- Scale: 10–25 players, 1–3 matches per week.
- Out of scope: pitch rental payments, WhatsApp groups, conversational AI.

## Stack

- **Next.js** (route handlers + dashboard) deployed on **Vercel**.
- **Supabase**: Postgres, Auth, and cron jobs.
- Official **WhatsApp Cloud API** by Meta (used solely for message transport).
- Strict TypeScript.

## Our Workflow: Spec-Driven Development

The specification takes precedence over the code. **Do not write code for a ticket without an approved `spec.md`.**

1. **Spec**: `specs/FUT-XX-<slug>/spec.md` containing the user story, Given/When/Then criteria, edge cases, and out-of-scope items. Linked to the ticket in `docs/backlog.md`.
2. **Plan**: `plan.md` outlining technical decisions (endpoints, affected database tables, Meta API payloads, environment variables).
3. **Tasks**: `tasks.md` broken down into small, verifiable steps. Each acceptance criterion must have at least one corresponding test.
4. **Implementation**: Executed according to the specification.
5. **Verification**: Acceptance tests must pass; the specification must be updated if any changes occurred.

Before starting a ticket, review its "Definition of Ready"; before closing it, ensure it meets the "Definition of Done" (both are defined in `specs/constitution.md`).

## Non-negotiable Rules

Full details can be found in `specs/constitution.md`. Key principles:

- All WhatsApp-related operations are **idempotent** (a given `wa_message_id` is processed only once).
- Phone numbers must be in **E.164** format (`+573001234567`).
- Dates are stored in **UTC** in the database and displayed in the **America/Bogota** timezone.
- Secrets are stored exclusively in Vercel environment variables; they must never be included in the repository.
- The webhook validates the `X-Hub-Signature-256` header and must return a 200 status code within 2 seconds.

## Project Documentation

- `@docs/architecture.md`: Covers architecture, infrastructure, match sequence, data model, and key design decisions.
- `@docs/backlog.md`: Contains 21 tickets (FUT-01 through FUT-21), including epics, priorities, dependencies, and acceptance criteria.
- The active project board is available on GitHub Projects under **MelitoFut** (https://github.com/users/saospina/projects/5). Each ticket is a GitHub issue (#4 to #24) titled `FUT-XX · <title>`. Its state is a label: `backlog` → `needs-spec` → `spec-review` → `ready` → `in-progress` → `done`; `manual` marks work only the organizer can do (Meta, Vercel). Labels do not start anything: the organizer runs the skills locally with Claude Code (for example `/spec FUT-03`) and updates the label by hand. The GitHub Actions agents in `.github/workflows/claude.yml` are disabled.

## Commands

```bash
pnpm install --frozen-lockfile
pnpm dev          # start the dev server
pnpm lint         # Biome (lint + format check); `pnpm format` writes fixes
pnpm typecheck    # next typegen && tsc --noEmit
pnpm test         # Vitest + MSW; run one file with `pnpm test tests/path/file.test.ts`
pnpm build        # production build
```

`supabase db reset` (rebuild the database from migrations) becomes available with FUT-03. Before opening a PR, `pnpm lint && pnpm typecheck && pnpm test && pnpm build` must pass; CI runs the same four steps.

## Agent workflow (skills)

Each step of the Spec-Driven workflow has a project skill in `.claude/skills/`. Use them in order; each one stops at its gate.

| Step | Skill | Output | Gate |
|---|---|---|---|
| 1 | `/spec FUT-XX` | `specs/FUT-XX-<slug>/spec.md` with `Status: Draft` | Organizer approves the spec (sets `Status: **Approved**`) |
| 2 | `/plan FUT-XX` | `plan.md` with a traceability table (criterion → test file) | Spec must be Approved |
| 3 | `/tasks FUT-XX` | `tasks.md`, one commit per task, failing tests before code | Plan exists |
| 4 | `/implement FUT-XX` | Commits task by task on a branch | Spec Approved, tasks exist, dependencies Done |
| 5 | `/verify FUT-XX` | Checks + traceability report in the PR description | All automated checks green |

Rules for agents:
- Never write code under `src/`, `tests/` or `supabase/` for a ticket whose `spec.md` is not `Status: **Approved**`. If it is not approved, stop and say so.
- Never mark a spec as Approved yourself; only the organizer does.
- Work on a branch and open a PR to `main`. Never push to `main`.
- Steps that need Meta or Vercel dashboards (app setup, template approval, test number checks, deploy settings) are manual. List them in the PR description as a checklist for the organizer instead of guessing.
- If the spec is wrong or incomplete, stop and propose the change to the spec; do not work around it in code.

## Current Status

- **Done:** FUT-02 (base repository): CI, env validation, server Supabase client, WhatsApp client (`sendTemplate`, `sendText`). See `specs/FUT-02-base-repository/`. Its manual tasks (T24 Vercel and branch protection, T25 first deploy, T27 sign-off) are still open.
- **Next:** FUT-03 (data model and migrations), which depends only on FUT-02. FUT-01 (Meta app and test number) is manual and owned by the organizer.
- The ticket order and dependencies are in `docs/backlog.md`.
