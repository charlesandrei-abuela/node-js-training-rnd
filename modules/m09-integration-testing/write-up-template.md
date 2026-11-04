# M09 Write-Up — Integration Testing with Jest + Supertest (Task API v4)

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own. The M10 capstone has no reference material except what you write here, so be
> thorough.

## What I built

For M09 I built the **learning material** that supports the stage, not Task API v4 itself:
`modules/m09-integration-testing/learning-material.md`. It is a companion to `brief.md` and `tasks.md`
and teaches the concepts a trainee needs before writing the integration tests. It follows the M01-M08
shape and is 573 lines:

- **Testing strategy:** the pyramid, unit vs integration vs end-to-end, what to test in an API, and why a
  real database beats mocks here.
- **Toolchain:** Jest 30 in ESM mode with the brief's script, `@swc/jest` stripping types while
  `tsc --noEmit` checks them, the import-specifier question, and the fixed fallback order.
- **Jest basics:** `@jest/globals`, hooks, matchers, `test.each`, async tests and snapshots.
- **Supertest:** `request(app)` with no port, headers, query, malformed JSON and agents.
- **The test database:** a separate `test.db`, `globalSetup` with `migrate deploy`, cleanup order,
  `--runInBand` vs a database per `JEST_WORKER_ID`, and factories as an idea.
- **What to cover, coverage and flaky tests:** a category map, thresholds, `--randomize` and the causes
  of flakiness.
- **Mocking, TDD and CI:** mocking at boundaries, `unstable_mockModule` in ESM, red → green → refactor,
  and the GitHub Actions steps.
- **Exercises:** 10 sandbox drills and a 13-question knowledge check. Q1-Q10 have an answer key. Q11-Q13
  are "explain unaided" items and have none. The drill hints are collapsed.

I did **not** write the Task API tests, set up the real `globalSetup`, factories or workflow, add
`PATCH /tasks/:id/complete`, or get a green CI run. So this write-up has no PR, `--randomize` result
for the Task API, coverage report or test-first evidence of mine to show. The M08 API doesn't exist in
this repo either, so the material uses a made-up library `authors` API.

I produced it with the Nexus E→P→A→V cycle: `/evaluate`, `/plan`, `/apply`, then `/validate`.

## Why it's built this way (key decisions)

- **A separate file, not edits to the brief.** The program is build-to-teach and `brief.md` has no
  lesson or answers, so the lesson lives in its own file.
- **Concepts without the lab answers.** I ran a working `jest.config.js` and `globalSetup` in a scratch
  project, but the material describes what they must do and doesn't paste them, since those are the
  Setup and Build tasks. The test-database section gives the strategy and observations, and leaves the
  guide, and the choice between one file and a file per worker, to the trainee.
- **Run, not remembered.** I installed Jest 30.5.2, Supertest 7.3.1 and `@swc/jest` with Express 5, Zod 4
  and Prisma 7 in a scratch project outside the repo. That gave real results:
  - `@swc/jest` ran the Prisma-generated client in ESM mode with `.ts` imports and no fallback.
  - A `.js` import specifier failed with `Cannot find module './db.js'`.
  - Three workers on one `test.db` failed 1-2 of 72 tests with a 409, while a file per worker passed 4
    of 4 runs.
  - An order-dependent suite passed in file order and failed on `--randomize` seeds 2 and 4.
  - `jest.mock` did nothing in ESM, while `unstable_mockModule` plus a dynamic import worked.
  - An unmet coverage threshold exited with code 1.
- **Honesty about the fallbacks.** I didn't need `ts-jest`, TypeScript 6 or CommonJS, so I didn't run them.
  The material gives the brief's fixed order and tells the trainee to record the exact error first.
- **Structure follows `tasks.md`.** The 6 Research bullets map to sections, and `/validate` cross-checked
  every Setup, Research, Build, Verify and Write-up item. The time table sums to 275 minutes (about
  4.6 h), leaving about 3.4 h of the 8 for the lab.
- **Left `tasks.md` alone,** matching M01-M08.

## How to build it (teach it to the next trainee)

1. **Evaluate.** Run `/evaluate <module>`. Query the graph and read the brief, tasks, write-up
   template and arch-doc rows. Note the toolchain risk and what the module forbids answering.
2. **Plan.** Run `/plan`. Check the registry for the pinned packages and decide up front which behaviours
   must be run, especially the ESM and parallelism claims.
3. **Apply.** Build a throwaway project outside the repo with an exported app and a Prisma test database,
   and run every claim you plan to describe, including the failures. Write the file from what you saw.
4. **Validate.** Re-run any claim you only inferred, check the answer key, and cross-check the material
   against every `tasks.md` checklist item.
5. **Fill the write-up** last, from what the cycle actually produced, and say what was not built.

Reasoning: testing tools fail in ways that depend on timing and configuration, so deliberately causing the
failure (a missing cleanup, a shared file, a bad seed) taught more than reading about it.

## Concepts worth explaining

**Why a real database.** A mocked database returns what you tell it to, so a test can pass while the real
query, constraint or migration is broken. The failures most likely in this stack (a unique violation that
should be a 409, a foreign key, a migration that doesn't match the code) are exactly the ones a mock hides.
SQLite is a file, so a real test database is cheap.

**What `--randomize` tells you.** It shuffles test order and prints a seed. A suite that passes in file
order but fails for some seeds has a hidden dependency, usually state left by an earlier test. The same
seed reproduces the same order, so the failure can be debugged. The fix is to make each test create what
it needs, and clean up before it runs, not to stop using the flag.

## What tripped me up

- **A cleanup test that proved nothing.** My first "no cleanup" test passed, because a later test also
  expected the conflict. I had to design the failure to be visible: two tests that each create the same
  unique name.
- **Flakiness that isn't constant.** Parallel runs failed 2, 1 and 1 tests out of 72, not the same number
  each time.
- **Quoting in my own scripts.** A `$` and a backslash in the first generated seed file broke a Prisma
  seed in M07, and a heredoc broke a command earlier. I moved to the file-writing tool for test files.
- **Unverified pieces.** I couldn't run GitHub Actions, the three fallbacks or other operating systems, and
  I didn't run a red → green cycle on a route. Those are labelled in the material.

## Checkpoint evidence

- **Learning material:** `modules/m09-integration-testing/learning-material.md`
  (573 lines, 17 sections).
- **Exercises:** 10 guided drills (§12) and a 13-question knowledge check (§13).
- **Validation result:** all 6 Research bullets and the Setup, Build, Verify and Write-up items were
  covered. One issue was fixed (the type-error claim, which I ran: a test with a type error passed under
  Jest while `tsc --noEmit` reported TS2322). Behaviour was run on Jest 30.5.2, `@swc/jest` 0.2.39 and
  Node 24.19.
- **Not applicable here:** green CI on a PR, the Task API suite passing with `--randomize`, 80%+ coverage
  on routes and services, and `PATCH /tasks/:id/complete` added test-first. Those belong to the trainee's
  lab.

## What I'd do differently

- Run a real red → green cycle on a small made-up route, so §9 shows an observed failure instead of
  describing one.
- Test the `ts-jest` fallback so the first rung of the fixed order isn't documentation-only.
- Try a workflow in a throwaway GitHub repository, so §10 is observed.
- Test on macOS or Linux, since the architecture doc asks for a dry run on each OS.
