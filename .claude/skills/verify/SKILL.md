---
name: verify
description: Verify a MelitoFut ticket against its spec before opening or merging the PR. Runs all checks, confirms every acceptance criterion has a passing test, and writes the PR checklist. Step 5 of Spec-Driven Development; also use to review an agent's PR.
argument-hint: FUT-XX
---

# /verify FUT-XX: check against the spec

## 1. Automated checks
Run, in order, and report each result:
```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```
Any failure means the ticket is not done.

## 2. Traceability
For each row of `plan.md` §10:
- The named test file exists.
- It contains a test that actually exercises that criterion (read it; a file name alone is not enough).
- The test passes.
Mark each criterion ✅ covered, ⚠️ weak (test exists but does not really check the criterion), ❌ missing, or 🖐 manual.

## 3. Constitution review of the diff (`git diff main...HEAD`)
- No secrets or real tokens; service role key only in server code; no `NEXT_PUBLIC_*` secrets.
- WhatsApp handling idempotent by `wa_message_id`; phones E.164; dates stored UTC.
- New tables have RLS enabled; schema changes only through new migrations.
- No `any`; no ESLint; Biome clean.
- All tasks in `tasks.md` are `[x]` except `(manual)` ones.
- Nothing outside the spec's scope was built.

## 4. Output
Put this in the PR description (create or update it):
- Checks table (lint, typecheck, test, build) with results.
- Traceability table with the marks above.
- **Organizer checklist**: every manual task (Meta test number, template approval, Vercel, branch protection) and Definition of Done items from `specs/constitution.md` §6.
- Any spec drift: if the code does something the spec does not say, list it and propose the spec update.

If anything is ❌ or a check fails, say so plainly at the top and do not call the ticket done.
