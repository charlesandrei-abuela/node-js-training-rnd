# M07 Write-Up — Prisma ORM & Migrations (Task API v2)

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

For M07 I built the **learning material** that supports the stage, not Task API v2 itself:
`modules/m07-prisma-orm-migrations/learning-material.md`. It is a companion to `brief.md` and
`tasks.md` and teaches the concepts a trainee needs before moving the Task API onto Prisma. It follows
the M01-M06 shape and is 695 lines:

- **ORMs:** what they buy and cost, and when to drop to raw SQL.
- **Prisma 7 setup:** the `^7` pin and `npx prisma@7` rule, the SQLite driver adapter, what `init`
  creates (`prisma7.config.ts`), and why `generate` is a separate step.
- **Schema language:** models, scalars, `@id`, `@default`, `@unique`, `@@index`, `@updatedAt`, 1:N and
  implicit M:N relations and `onDelete`, taught on a library schema.
- **Migrations:** every command and when to use it, the anatomy of `migration.sql`, why you never edit
  an applied migration, `--create-only`, required columns on populated tables, and team conflicts.
- **Prisma Client:** the singleton, CRUD, filters, ordering, `skip`/`take`, `select` vs `include`,
  nested writes, `count`/`groupBy`, both transaction forms, `$queryRaw` and query logging.
- **Errors and types:** `P2002`, `P2025` and `P2003`, and the generated types, `GetPayload` and
  `satisfies … Select`.
- **Seeding, Studio and concept-only topics:** PostgreSQL, MongoDB and Prisma 8.
- **Exercises:** 10 sandbox drills and a 13-question knowledge check. Q1-Q10 have an answer key. Q11-Q13
  are "explain unaided" items and have none. The drill hints are collapsed.

I did **not** translate the M06 schema, create or hand-edit migrations for the Task API, build the
service layer or list endpoint, write the seed script, or map the Prisma errors into the M05 handler. So
this write-up has no `migrate reset` run, Bruno result, status-code mapping or `package.json` of mine to
show. The M05 API and M06 schema don't exist in this repo either, so the material uses a made-up library.

I produced it with the Nexus E→P→A→V cycle: `/evaluate`, `/plan`, `/apply`, then `/validate`.

## Why it's built this way (key decisions)

- **A separate file, not edits to the brief.** The program is build-to-teach and `brief.md` has no
  lesson or answers, so the lesson lives in its own file.
- **Concepts without the lab answers.** The material shows how a required column on a populated table
  fails and lists the ways out, but doesn't write the finished hand-edit. The error section explains
  each code and leaves the status-code mapping, and the add-a-column guide, to the trainee.
- **Run, not remembered.** I installed Prisma 7.10.1 in a scratch project outside the repo and ran the
  migrations, client calls, error codes, transactions, `db seed` and `tsc` before stating them. That
  showed things the brief only implies:
  - `latest` on the registry is `8.0.0-rc.28`, and the CLI itself suggests upgrading to it.
  - `migrate dev` doesn't regenerate the client, so adding a column left a stale one.
  - `migrate status` said "up to date" after I edited an applied migration, while `migrate dev` caught it.
  - `count(*)` through `$queryRaw` returns a `bigint`, which `JSON.stringify` can't serialize.
  - `Prisma.validator` doesn't exist in 7.10.1; `satisfies` does the job.
- **Structure follows `tasks.md`.** The 9 Research bullets map to sections, and `/validate` cross-checked
  every Setup, Build, Verify and Write-up item. The time table sums to 270 minutes (4.5 h), leaving
  about 3.5 h of the 8 for the lab.
- **Left `tasks.md` alone,** matching M01-M06.

## How to build it (teach it to the next trainee)

1. **Evaluate.** Run `/evaluate <module>`. Query the graph and read the brief, tasks, write-up
   template and arch-doc rows. Note the version rule and what the module forbids answering.
2. **Plan.** Run `/plan`. Check the registry for the pinned packages and decide up front which commands
   and behaviours must be run.
3. **Apply.** Build a throwaway project outside the repo, run every command you plan to describe, and
   write the file from the output. Use a different domain from the lab.
4. **Validate.** Re-run any claim you only inferred, check the answer key, and cross-check the material
   against every `tasks.md` checklist item, not just the Research bullets.
5. **Fill the write-up** last, from what the cycle actually produced, and say what was not built.

Reasoning: migration tooling changes between versions and errors out in surprising ways, so a run beats
memory. The cross-check in step 4 caught two gaps (the Bruno item and Prisma 8) that a read-through missed.

## Concepts worth explaining

**`migrate dev` vs `migrate deploy`.** `migrate dev` is for development. It compares the schema with the
database, writes a new migration file, applies it, and may ask to reset the database. `migrate deploy`
is for CI and production. It only applies migrations that are already committed, never creates one, and
never resets. So `dev` makes history and `deploy` replays it.

**The generated client is project code that goes stale.** `prisma generate` builds the typed client from
the schema into a git-ignored folder. Migrating doesn't rebuild it, so after a schema change the client
doesn't know the new field until you generate. The symptoms are a runtime validation error and a `tsc`
error. That's why `generate` runs after install, after each schema change and in CI.

## What tripped me up

- **A blocked `migrate reset`.** The Prisma CLI detected it was being run by an AI agent and refused to
  run `migrate reset`, asking for the user's explicit consent. I didn't work around it, so that section
  is from documentation plus that observation.
- **`init` added more than I expected.** It wrote agent skill folders and a `skills-lock.json` into the
  project.
- **A stale client looked like a bug.** My probe script failed on a field I had just added, until I
  regenerated.
- **My own seed script.** The first `db seed` failed because of an escaping mistake in the script I
  generated, and Prisma reported it as the seed command failing.
- **Unverified pieces.** I didn't launch Prisma Studio or run the libsql fallback, simulate a team
  migration conflict, or run PostgreSQL, MongoDB or Prisma 8. Those are labelled as documentation.

## Checkpoint evidence

- **Learning material:** `modules/m07-prisma-orm-migrations/learning-material.md`
  (695 lines, 16 sections).
- **Exercises:** 10 guided drills (§11) and a 13-question knowledge check (§12).
- **Validation result:** all 9 Research bullets, the Build and Write-up items and the `^7` pin were
  covered. Three gaps were fixed (the Bruno Verify item, the Prisma 8 bullet, and the M06 Setup line).
  The branch → PR → merge habit is not covered, here or in M06, since it's a process step. Behaviour was
  run on Prisma 7.10.1 and Node 24.19.
- **Not applicable here:** `migrate reset` plus the seed rebuilding the database, the M05 Bruno
  collection green against v2, the three codes mapping to status codes, and `package.json` locking
  `^7`. Those belong to the trainee's lab.

## What I'd do differently

- Run `migrate reset` in a terminal with the user's consent, so §4.6 isn't documentation-only.
- Launch Prisma Studio, and try the libsql fallback, so §2.2 and §8 are observed.
- Simulate a two-branch migration conflict and write down what actually happens.
- Add the branch → PR → merge line to every module's §0, if the checklist is meant to be followed.
