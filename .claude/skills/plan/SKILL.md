---
name: plan
description: Write plan.md (the technical how) for a MelitoFut ticket whose spec.md is Approved. Use when asked to plan a ticket. Step 2 of Spec-Driven Development; never writes code.
argument-hint: FUT-XX
---

# /plan FUT-XX: technical plan

## Gate
Open `specs/FUT-XX-*/spec.md`. If its status line is not `> Status: **Approved**`, stop and tell the organizer the spec needs approval first. Do not continue.

## Inputs
`spec.md`, `specs/constitution.md`, `docs/architecture.md`, existing code under `src/` and `supabase/`, and `specs/FUT-02-base-repository/plan.md` as the format reference.

## Write `specs/FUT-XX-<slug>/plan.md` with these sections
1. **Summary**: what changes, in a short numbered list. Header note: "Source of truth for behavior: `spec.md` (approved). This plan covers how, not what."
2. **Files and paths**: New / Changed / Unchanged.
3. **Data and migrations**: tables, columns, constraints, indexes, RLS policies, migration file names under `supabase/migrations/`. `supabase db reset` must rebuild everything.
4. **External contracts**: endpoints, Meta Cloud API payloads and responses, webhook shapes. Exact JSON where it matters.
5. **Environment variables**: names only, where each is checked (boot or where used).
6. **Decisions**: numbered `D1`, `D2`, … each with the alternative rejected and why.
7. **Technical risks**: numbered `R1`, … with mitigation; mark the ones the organizer must act on.
8. **Dependencies to add**: packages with reason, or "none".
9. **Testing strategy**: table of layer / what / tool. Vitest + MSW; unhandled HTTP fails. Golden-rule assertions (whole-object comparisons). List manual checks separately.
10. **Traceability**: table with one row per acceptance criterion: `AC# | criterion | plan section | automated test file`. Every AC needs a test file, or the word `manual` with the reason.
11. **Open items before implementation**.

## Rules
- Signatures and decisions only; no implementation code.
- If the plan needs behavior that the spec does not state, stop and propose a spec change instead.
- Reuse existing modules (`src/lib/env.ts`, `src/lib/whatsapp/*`, `src/lib/supabase/server.ts`) before adding new ones.

## Finish
Commit `FUT-XX: plan` on the ticket branch. Then run `/tasks FUT-XX`.
