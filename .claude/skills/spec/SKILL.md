---
name: spec
description: Write the spec.md for a MelitoFut ticket (FUT-XX) from docs/backlog.md. Use when asked to write, draft or update a spec. Step 1 of Spec-Driven Development; never writes code.
argument-hint: FUT-XX
---

# /spec FUT-XX: write the specification

Goal: a `spec.md` the organizer can approve without asking follow-up questions. This skill writes no code, no plan and no tasks.

## Inputs to read first
1. `specs/constitution.md` (rules, Definition of Ready, §7 spec template). The constitution wins over anything else.
2. The ticket's row and section in `docs/backlog.md` (story, acceptance criteria, dependencies).
3. `docs/architecture.md` sections that the ticket touches (data model, sequence, decisions).
4. Specs of the ticket's dependencies under `specs/`, to reuse names and decisions.
5. `specs/FUT-02-base-repository/spec.md` as the reference for tone and level of detail.

## Steps
1. Find the slug: short kebab-case of the ticket title. Folder: `specs/FUT-XX-<slug>/`. If a `spec.md` already exists, update it instead of starting over, and keep its status unless the organizer asked otherwise.
2. Write `spec.md` following constitution §7, with these sections in order: title, status line, User Story, Acceptance Criteria, Edge Cases, Out of Scope, Decisions, Dependencies, Open Questions.
3. Status line, exactly: `> Status: **Draft**. Waiting for organizer approval.`
4. Acceptance criteria:
   - Numbered `AC1`, `AC2`, … in Given/When/Then form.
   - Each one testable by an automated test, or explicitly marked `(manual)` with the reason (Meta dashboard, Vercel dashboard, real phone).
   - Cover the constitution rules the ticket touches: idempotency by `wa_message_id`, E.164, UTC storage and America/Bogota display, opt-in before any message, quiet hours 21:00–07:00, organizer-only commands, RLS, secrets only in Vercel.
5. Edge cases: duplicates, retries, invalid input, Meta errors, timezone boundaries, empty states.
6. Out of Scope: name what belongs to other tickets, with their FUT number.
7. Open Questions: every decision you could not make from the sources. Do not guess product behavior; ask here.

## Finish
- Commit as `FUT-XX: draft spec` on a branch (never `main`) and open a PR titled `FUT-XX: spec`.
- In the PR description, list the open questions and ask the organizer to approve by changing the status line to `> Status: **Approved**.`
- Stop. Do not run `/plan` until the spec is Approved.
