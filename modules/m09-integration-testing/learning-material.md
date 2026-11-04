# M09 Learning Material — Integration Testing with Jest + Supertest

> **Companion to `brief.md` and `tasks.md`.** The brief tells you *what* to deliver; this document
> teaches the *concepts* you need to get there. It deliberately does **not** contain the finished
> lab: you still set up Jest and the test database, write your 25+ tests, add
> `PATCH /tasks/:id/complete` test-first, build the GitHub Actions workflow, and write your own
> isolated-test-database guide. All examples here use the made-up **library** (authors) from
> M06-M08, not your Task API. Read it, try the drills, then do the lab.

**Week 4 · Days 1-2 · ~8 hours**

## 0. How to use this material

| Section | Maps to Research bullet / Setup step | Suggested time |
| --- | --- | --- |
| 1. Testing strategy | Testing strategy | 15 min |
| 2. Toolchain: Jest 30, ESM, `@swc/jest` | Setup; transform in ESM mode; fallback order | 30 min |
| 3. Jest basics | Jest 30 basics | 30 min |
| 4. Supertest | Supertest | 25 min |
| 5. The test database | Test database strategy | 35 min |
| 6. What to cover | Build: what to test | 15 min |
| 7. Coverage and flaky tests | Coverage, flakiness | 25 min |
| 8. Mocking | Mocking at boundaries, ESM | 20 min |
| 9. The TDD mini-cycle | Build: test-first `PATCH` | 15 min |
| 10. CI | GitHub Actions workflow | 15 min |
| 11. Thinking about Task API v4 | Build | 10 min |
| 12. Guided practice | all | 30 min |
| 13. Knowledge check | all | 10 min |

That is about 4.6 hours of reading and practice, leaving around 3.4 for the lab. Skim what you know.

**Before you start (`tasks.md` Setup):** read the brief, have your M08 write-up (Task API v3) on hand since
you are testing it and shipping it as v4, and keep the branch → PR → merge habit for this Friday-gate
submission. Confirm the transform works in ESM mode **before** you write any real tests (§2).

**Learning outcomes.** After this module you can:

- Say what to test at which level, and why these tests use a real database.
- Configure Jest 30 for TypeScript and ESM, and state which fallback you need if the transform fails.
- Write async Jest tests with the right matchers, hooks and Arrange-Act-Assert shape.
- Drive an Express app with Supertest without opening a port.
- Isolate tests from each other: separate database, migrations, cleanup, and a run that survives `--randomize`.
- Read a coverage report and a failing threshold, and mock only at boundaries.
- Work test-first, and describe the CI steps.

**Verified on this toolchain.** Everything marked "observed" ran on **Jest 30.5.2**, Supertest 7.3.1,
`@swc/jest` 0.2.39, Express 5.3.0, Zod 4.6.7, Prisma 7.10.1 with `better-sqlite3`, TypeScript 7.0.2 and
Node 24.19 on Windows, in a throwaway project outside this repo with a library `authors` API. **Not
run, and labelled as documentation:** GitHub Actions (§10), the `ts-jest` and TypeScript 6 fallbacks
(§2.5) and other operating systems. Versions move, so trust your own output.

---

## 1. Testing strategy

| Level | What it checks | Speed | Typical cost |
| --- | --- | --- | --- |
| **Unit** | One function or class in isolation | Fastest | Many tests; they can pass while the parts don't fit |
| **Integration** | Several real parts together (route + validation + service + database) | Medium | Fewer tests; closer to production behaviour |
| **End-to-end** | The whole system through its real interface | Slowest | Few tests; the most brittle |

The classic **pyramid** has many unit tests at the base, fewer integration tests above, and few
end-to-end tests on top. For a small API like yours, the most valuable layer is the integration test: it
sends a real HTTP request to the real Express app, through real middleware, to a real SQLite database,
and checks the real response.

**Why a real database here, not mocks?** A mocked database returns what you told it to, so a test can
pass while the real query, constraint or migration is broken. In this stack the things most likely to go
wrong are exactly the things a mock hides: a unique constraint (409), a foreign key, a migration that
doesn't match the code, and a Prisma error code. SQLite is a file, so a real test database is cheap.

**What to test in an API:** the contract. Status codes, body shape, headers, error cases and side effects
on the database, not how the handler is written inside. If a refactor changes nothing a client can see,
no test should break.

## 2. Toolchain: Jest 30, ESM and `@swc/jest`

### 2.1 The pieces

- **Jest** runs the tests. Import `describe`, `it`, `expect` and `jest` from **`@jest/globals`**, not from
  the global scope, so TypeScript knows where they come from.
- **`@swc/jest`** transforms your `.ts` files. It **strips types and does not check them**: a test with a
  type error still runs (observed: a test assigning `5` to a `string` passed under Jest, while `tsc
--noEmit` reported `TS2322`). So type safety comes from **`tsc --noEmit`** (your `typecheck` script), locally
  and in CI. This is the same "runners don't check types" lesson from M04.
- **ESM mode.** The project is ESM (`"type": "module"`), and Jest's ESM support is experimental, so the
  brief's script is:

```text
node --experimental-vm-modules node_modules/jest/bin/jest.js --runInBand
```

Running Jest through `node` with that flag, instead of the `jest` command, is what makes it
cross-platform. Node prints `ExperimentalWarning: VM Modules is an experimental feature`; that is expected.

### 2.2 What must be configured

I'm not giving you a finished `jest.config.js`: confirming the transform works is the Setup step. Things the
configuration has to say, which I found by making it work:

- the **test environment** is `node`;
- `.ts` files are treated as **ESM** (`extensionsToTreatAsEsm`);
- `.ts` files go through the `@swc/jest` **transform**, parsing TypeScript and targeting a modern ES version;
- a `globalSetup` and any `setupFiles` for the test database (§5);
- optionally `collectCoverageFrom` and `coverageThreshold` (§7).

### 2.3 It worked, with a catch: import specifiers

With `@swc/jest`, the Prisma-generated client (generated as TypeScript source) and `.ts` import specifiers
(`import { app } from "../src/app.ts"`), the suite ran in ESM mode on this machine with **no fallback
needed**: 6 tests passed in about 2 seconds, and `tsc --noEmit` exited 0 with
`allowImportingTsExtensions`.

The catch is the architecture doc's proposed import convention. When I changed one import in the app to
`./db.js` (a `.js` specifier for a `.ts` file), Jest failed the suite with:

```text
Cannot find module './db.js' from 'src/app.ts'
```

So `.js` specifiers need extra mapping in Jest (a `moduleNameMapper`), and `.ts` specifiers don't. This is
the same import-extension tension from M04 and M07's `importFileExtension` option. Whatever you chose
earlier, the tests have to follow it.

### 2.4 Why `@swc/jest` and not `ts-jest`

The architecture doc gives the reason: TypeScript 7 has no stable programmatic API, which `ts-jest` relies
on. `@swc/jest` just strips types and is fast. That is why a separate `typecheck` step is not optional.

### 2.5 The fixed fallback order

Per the brief, if the transform does not cooperate with the Prisma-generated client in ESM mode on your
machine, apply these **in this order**, don't mix them and don't skip ahead, and record which one you
ended up needing and why:

1. `ts-jest` with its documented TypeScript 7 side-by-side setup.
2. Pin TypeScript 6 for the test toolchain only (the rest stays on 7).
3. Compile the project as CommonJS by dropping `"type": "module"`.

I did not need any of them and did not run them, so all three are from the brief. If you hit a failure,
write down the exact error text before you change anything, because the write-up asks for it.

## 3. Jest basics

```ts
import { describe, it, expect, beforeAll, beforeEach, afterEach, afterAll, jest } from "@jest/globals";
```

### 3.1 Structure and Arrange-Act-Assert

```ts
it("returns 404 for an unknown author", async () => {
  // Arrange: nothing to set up, the table is empty
  // Act
  const res = await request(app).get("/authors/999");
  // Assert
  expect(res.status).toBe(404);
});
```

One behaviour per test, with a name that says what should happen. A failing test name should tell you what
broke before you open the file.

### 3.2 Hooks

Observed order for a file with `beforeAll`, `beforeEach`, `afterEach`, `afterAll` and 9 tests:
`beforeAll` ran **once**, then `beforeEach` and `afterEach` ran **around every test**, and `afterAll` ran
last. Use `beforeAll`/`afterAll` for expensive setup and teardown, and `beforeEach` for resetting state.

### 3.3 Matchers worth knowing

| Matcher | Use |
| --- | --- |
| `toBe` | Same value or reference (primitives). `expect({a:1}).toBe({a:1})` **fails** |
| `toEqual` | Deep equality of structure |
| `toMatchObject` | The object *contains* these fields; extras allowed. Works on nested arrays: `{ data: [{ name: "Ada" }] }` matched |
| `expect.objectContaining`, `expect.any(Number)` | Partial objects and type-only matches (`id: expect.any(Number)`) |
| `toHaveLength`, `toContain`, `toMatch` | Collections and strings (`/json/` against a content type) |
| `rejects` / `toThrow` | Promise rejection and thrown errors |

```ts
await expect(prisma.author.findUniqueOrThrow({ where: { id: 12345 } })).rejects.toThrow();
expect(() => z.string().parse(5)).toThrow(z.ZodError);   // pass a function, not its result
```

For responses you usually want `toMatchObject`: it keeps a test from breaking when an unrelated field is
added, and it still fails if a field you care about changes.

### 3.4 Async tests

Make the test function `async` and `await` the request. A test that forgets to `await` can pass before
its assertion runs, which is a classic source of tests that "pass" and prove nothing.

### 3.5 `test.each`

```ts
it.each([["", 400], ["  ", 400], ["Ok", 201]])("name %j -> %i", async (name, status) => {
  expect((await request(app).post("/authors").send({ name })).status).toBe(status);
});
```

Observed: three tests reported, titled from the table. A good fit for the same endpoint with different
inputs.

### 3.6 Snapshots, sparingly

`expect(res.body).toMatchSnapshot()` wrote a `.snap` file the first time (`1 snapshot written`) and
compared against it on later runs. In **CI mode** (`--ci`) with no snapshot present it did *not* write
one and failed with "New snapshot was not written". Snapshots lock in everything, including incidental
details, so use them for small stable output, not for whole API responses that contain ids or timestamps.

## 4. Supertest

```ts
import request from "supertest";
const res = await request(app).post("/authors").set("X-Test", "yes").query({ page: 2 }).send({ name: "Ada" });
```

- `request(app)` takes the **exported app**, not a server. In my runs no port was ever opened, which is
  why the architecture doc keeps `app.ts` apart from `server.ts`.
- Verbs: `.get`, `.post`, `.patch`, `.delete`, `.put`. Add `.send(body)`, `.set(header, value)` and
  `.query(obj)`.
- The result has `status`, `body` (parsed JSON), `headers` and `text`. Header names are lowercase
  (`res.headers["content-type"]`).
- Sending malformed JSON needs the content type set explicitly:
  `.set("content-type", "application/json").send("{bad")`. My app answered 400.
- **Agents** keep cookies between calls. A small test app that set a cookie: the same `request.agent(app)`
  sent `sid=abc` back on the next request, while separate `request(app)` calls did not. The Task API has
  no cookies, so you may never need this, but you should know the difference.

## 5. The test database

The brief's strategy, and the reasoning behind each part:

| Piece | Why |
| --- | --- |
| A separate `test.db` via `.env.test` | Tests delete data. They must never touch your development database |
| A Jest `globalSetup` that runs `prisma migrate deploy` | Builds the schema once, from your real migrations, so tests run against what production would |
| Clean tables in `beforeEach`, foreign-key safe order | Each test starts from a known empty state |
| `--runInBand` | SQLite allows a single writer |
| `afterAll(() => prisma.$disconnect())` | Closes the connection so Jest can exit cleanly |
| Factories / seed helpers | Create the rows a test needs without repeating setup |

How I'd get there is for you to work out; what I observed along the way:

- **Environment.** `globalSetup` runs in the parent process, test files in workers. Setting
  `DATABASE_URL` for the test files (a `setupFiles` entry) and for the migrate command are two separate
  jobs. `migrate deploy` created `test.db` and applied the migrations, and the Prisma update banner
  appeared in the test output. The ordinary rule applies: `migrate deploy` is for pipelines, `migrate dev`
  is for you.
- **Cleanup order.** Delete children before parents (or the reverse, if your foreign keys cascade). A
  `Restrict` relation (M07) will refuse to delete a parent while children exist, so the order is not
  optional.
- **Without cleanup.** Three tests in a file with no `beforeEach` cleanup: the second test that created
  `"Ada"` got **409** instead of 201 because the first test's row was still there.

### 5.1 `--runInBand` and the shared file

I ran three copies of a file against the **same** `test.db` with three parallel workers
(`--maxWorkers=3`, no `--runInBand`): 72 tests. Three runs failed **2, 1 and 1 tests** out of 72, and a
fourth run failed too. The failing test I inspected received **409**: another worker had created a row
with the same unique name, and one worker's cleanup removes another's data. It is a **flaky** failure: it
depends on timing. With `--runInBand` the same 72 tests passed.

### 5.2 One database file per worker

The alternative in the brief is one file per worker using `JEST_WORKER_ID`. I made the test files choose
`test-${JEST_WORKER_ID}.db`, and had the `globalSetup` migrate `test-1.db` to `test-3.db`. The same 72
tests with three workers passed in four of four runs. Trade-offs: you must create as many files as
workers, and the setup is more to maintain. `--runInBand` is simpler, and for a small suite the time saved
by parallelism is small. Decide which, and write down why.

### 5.3 Factories and helpers

The idea: a function that creates a row with sensible defaults and lets a test override only what it cares
about. Tests then say what matters ("an author named X who has a book") and hide the rest. Design
questions are in §11.

## 6. What to cover

A map of the categories the brief names. Each is a *kind* of test; you write them for your own endpoints.

| Category | What a test asserts |
| --- | --- |
| Happy paths | Status, body shape, and the effect on the database |
| Validation failures | 400 with field-level `details` in the M05 envelope |
| 404 | Unknown id, and unknown route (the 404 handler) |
| 409 | A unique violation produces the conflict response |
| Malformed JSON | 400, not a 500 |
| Pagination, filter, sort | Right rows, right order, right `meta` |
| Middleware | Request-ID header present; the 404 handler's shape |
| No stack-trace leak | A forced 500 returns a generic body with no stack |

Every endpoint needs its happy path and each way it can fail. Think of the list as a checklist against your
route table. Also check that error responses *don't* contain what they shouldn't.

In my small `authors` app, one test per category above (create, 409, 400 with `details`, 404, malformed
JSON) was five tests; your Task API needs at least 25.

## 7. Coverage and flaky tests

### 7.1 Coverage

`--coverage` instruments the code and prints a table:

```text
File      | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
All files |   56.66 |    14.28 |    62.5 |   63.63 |
 app.ts   |      64 |     8.33 |   83.33 |   68.42 | 20-21,27-30
```

- Columns: **statements**, **branches** (each side of an `if`), **functions**, **lines**. The "Uncovered Line
  #s" column tells you where to add tests.
- `collectCoverageFrom` chooses what is measured, and files no test loads still show up, at 0%. In my run
  `clock.ts` and `stamp.ts` showed 0% because I listed `src/**/*.ts` and nothing imported them. (I did not
  run without it, so what Jest reports then is from its documentation.)
- A **threshold** turns coverage into a gate. With a 99% statements threshold and 56.66% measured, Jest
  printed `Coverage for statements (56.66%) does not meet "global" threshold (99%)` and exited with
  **code 1**. That non-zero exit is what fails CI.
- The brief asks for 80%+ on **routes and services**. Think about which paths to include in the
  measurement, and don't include generated code.
- Coverage is a floor, not a goal. A test that runs a line without asserting anything adds coverage and
  proves nothing.

### 7.2 `--randomize`

`--randomize` shuffles the order of tests within a file, and prints a `Seed`. I wrote a deliberately
order-dependent file (test 2 read the row that test 1 created):

```text
in order:           2 passed
--randomize seed 1: passed     seed 2: 1 failed
seed 3: passed      seed 4: 1 failed     seed 5: passed
```

The same seed reproduces the same order, so a failure is debuggable (`--randomize --seed=2`). A suite that
only passes in file order has a hidden dependency: that is a bug in your setup, not a reason to avoid the
flag. The usual cause is state left behind by an earlier test, which cleanup in `beforeEach` fixes.

### 7.3 Causes of flaky tests

| Cause | Example | Fix |
| --- | --- | --- |
| Shared state | Rows left by another test or worker (§5) | Cleanup per test; a database per worker |
| Order dependence | Test 2 uses what test 1 made (§7.2) | Each test creates what it needs |
| Time | `Date.now()` names, "created today", timeouts | Don't assert on exact time; control the clock |
| Unawaited promises | A forgotten `await` | Always `await`; use `async` tests |
| Leaked connections | No `$disconnect` | `afterAll` |

## 8. Mocking

**Mock only at boundaries**: things outside your process or out of your control (a payment API, the
clock, an email sender). Don't mock your own database in these tests (§1).

```ts
const spy = jest.spyOn(obj, "f").mockReturnValue("fake");
expect(spy).toHaveBeenCalledTimes(1);
spy.mockRestore();                      // put the real one back
```

Observed: `spyOn(...).mockReturnValue` replaced the method, the call count was 1, and `mockRestore()`
restored the original. `jest.fn()` creates a standalone mock function.

### 8.1 Mocking modules in ESM

In CommonJS, `jest.mock("./x")` is hoisted above the imports. **In ESM it isn't.** I tested a module
`stamp.ts` that imports `now()` from `clock.ts`:

```text
jest.mock("../src/clock.ts", () => ({ now: () => "mocked" }))   then import stamp
  → "at:real-time"        the mock had no effect
jest.unstable_mockModule("../src/clock.ts", () => ({ now: () => "mocked" }))   then await import(stamp)
  → "at:mocked"
```

So in ESM: call `jest.unstable_mockModule` **before** the module under test is loaded, and load it with a
**dynamic `import()`** afterwards. Static imports are evaluated first, so a mock registered after them is
too late. The name says "unstable", so the API may change.

## 9. The TDD mini-cycle

**Red → green → refactor**:

1. **Red.** Write a test for behaviour that doesn't exist yet. Run it and watch it **fail for the right
   reason** (a 404 where you expect 200, not a typo). A failure like
   `Expected: 201  Received: 409` tells you what is wrong.
2. **Green.** Write the minimum code to pass.
3. **Refactor.** Clean up with the tests as your safety net, re-running them.

The brief asks you to add `PATCH /tasks/:id/complete` this way, and the write-up asks what test-first
changed about how you wrote the handler. The point is to *see the red*: a test that has never failed has
not been shown to test anything. Doing it after the fact doesn't count.

Questions: what is the smallest first test? What does the first failure look like, and which of the
M05-M08 layers will it exercise? What should completing an already-completed task do?

## 10. CI with GitHub Actions

I could not run GitHub Actions here, so this section is from documentation, not observation.

A workflow is a YAML file in `.github/workflows/`. The brief fixes the steps:

```text
npm ci  →  prisma generate  →  typecheck  →  test
```

- `npm ci` installs exactly from the lockfile (M03). It is the CI-safe install.
- `prisma generate` is needed because the generated client is git-ignored (M07).
- `typecheck` is `tsc --noEmit`, since the Jest transform doesn't check types.
- `test` runs the suite, and with a coverage threshold a miss fails the job.

Also: a **status badge** goes in the README. The test database is created by `globalSetup`, so CI needs no
database service, but the native `better-sqlite3` module must install on the runner. Choose the Node
version deliberately and make it match your project.

Questions: which triggers (push, pull request)? What does a failure look like to a reviewer? How will you
prove CI is green on a PR and not only on your machine?

## 11. Thinking about Task API v4

Questions only. Answer them on paper before you code; they feed the write-up.

- List your M08 endpoints and, for each, the success case and every way it can fail. Does that reach 25
  tests, and which error paths are easy to forget?
- How will your test database be created and reset: one file with `--runInBand`, or a file per worker? What
  breaks if you pick the other?
- In what order do your tables need to be cleaned? What would happen if you got it wrong?
- What would your factories create by default, and what would a test override?
- How will you assert that the error handler never leaks a stack trace, and that the request-ID header is
  present?
- How will you test pagination, filter and sort so a wrong order is caught?
- What will you mock, if anything, and why does it not include the database?
- Which routes and services does the 80% apply to, and how will you read the report to find the gaps?
- What is the first failing test for `PATCH /tasks/:id/complete`?
- Which toolchain problem might you hit, and what will you record if you do?

## 12. Guided practice

Throwaway drills on the library `authors` API in a scratch project, not your lab repo. Hints follow.

1. **Prove the transform.** Set up Jest with `@swc/jest` in ESM mode, run the brief's script on one trivial
   test, and read the experimental-warning line. Then add a type error to the test and show that it still
   runs, and that `tsc --noEmit` catches it.
2. **Specifier test.** Import a `.ts` file with a `.ts` specifier and then with a `.js` specifier. Read both
   results.
3. **First Supertest.** Test `POST` and `GET` against an exported Express app without ever calling `listen`.
4. **Table-driven.** Use `it.each` to cover a valid and two invalid request bodies.
5. **Database.** Create a separate test database with `migrate deploy` in `globalSetup`, and clean a table in
   `beforeEach`. Then remove the cleanup and see which test fails first.
6. **Randomize.** Write two tests where the second needs the first's data. Run with `--randomize --seed=N` for
   several seeds, find a failing one and reproduce it, then fix the dependency.
7. **Parallel.** Run several test files against one database file with several workers, then with
   `--runInBand`, then with one database per `JEST_WORKER_ID`. Compare.
8. **Coverage.** Run `--coverage`, find an uncovered line, add a test for it, and add a threshold that
   fails first.
9. **ESM mocking.** Make `jest.mock` on a module fail to take effect, then fix it with
   `unstable_mockModule` and a dynamic import.
10. **Red, green.** Add one tiny route test-first, watching the failure message before writing the route.

<details>
<summary>Hints (open after trying)</summary>

1. SWC strips types without checking them. `tsc --noEmit` is the checker.
2. The failure for the wrong specifier says "Cannot find module".
3. Pass the exported `app` to `request()`. No server is needed.
4. The table is an array of argument arrays; `%j` and `%i` format the title.
5. A unique field makes leftover rows visible as 409s.
6. The same seed gives the same order. Fix by creating data inside each test.
7. Look for a 409 in the shared-file run. Worker IDs start at 1.
8. A threshold above the measured number makes Jest exit non-zero.
9. Register the mock before the first `await import(...)` of the module under test.
10. Run the test before the route exists; the first failure should be a 404, not a crash.

</details>

## 13. Knowledge check

Answers are at the end for Q1-Q10 only. Q11-Q13 are things you must explain unaided, so they're left
without a key.

**Q1.** Why do these integration tests use a real database?
(a) Mocks are slow (b) Mocks hide broken constraints and migrations (c) SQLite can't be mocked
(d) Jest forbids mocks

**Q2.** `@swc/jest`, as configured here, does what with a type error in a test file?
(a) Fails the run (b) Ignores it and runs (c) Fixes it (d) Prints a warning only

**Q3.** What checks types in this project?
(a) Jest (b) `@swc/jest` (c) `tsc --noEmit` (d) Supertest

**Q4.** In ESM, `jest.mock("./x")` placed after the static imports:
(a) works as in CommonJS (b) has no effect on the already-loaded module (c) throws (d) mocks everything

**Q5.** `request(app)` needs:
(a) a running server on a port (b) the exported app (c) `server.ts` (d) Docker

**Q6.** Why is `--runInBand` used, or a database per worker?
(a) Faster startup (b) SQLite allows one writer and shared rows cause flakiness (c) Jest requires it
(d) Supertest requires it

**Q7.** A test that only passes in file order, and fails with `--randomize --seed=2`, has:
(a) a Jest bug (b) a hidden dependency between tests (c) a slow database (d) a Supertest bug

**Q8.** A coverage threshold that isn't met makes Jest:
(a) print and pass (b) exit non-zero (c) delete the report (d) skip the tests

**Q9.** The first step of red → green → refactor is:
(a) write the code (b) write a failing test and see it fail (c) refactor (d) merge

**Q10.** In CI, what must run before the type check because the client is git-ignored?
(a) `prisma generate` (b) `migrate dev` (c) `migrate reset` (d) `db push`

**Open questions** (no key):

- **Q11.** Why use a real database for integration tests instead of mocking it?
- **Q12.** What does `--randomize` tell you, and what do you do when it fails?
- **Q13.** What would break in your suite if you removed the per-test cleanup?

<details>
<summary>Answers to Q1-Q10</summary>

Q1 b. Q2 b. Q3 c. Q4 b. Q5 b. Q6 b. Q7 b. Q8 b. Q9 b. Q10 a.

</details>

## 14. Common pitfalls and errors

| Symptom | Likely cause |
| --- | --- |
| `Cannot find module './x.js'` | A `.js` specifier for a `.ts` file with no `moduleNameMapper` |
| Type errors but tests pass | `@swc/jest` doesn't type-check; run `tsc --noEmit` |
| Unexpected 409 on create | Rows left by an earlier test or another worker |
| Fails only with `--randomize` | Order dependence; reproduce with `--seed=N` |
| 1-2 random failures with several workers | A shared SQLite file |
| Jest doesn't exit / hangs | No `$disconnect()` in `afterAll` |
| `jest.mock` does nothing | ESM: use `unstable_mockModule` and a dynamic import |
| "New snapshot was not written" | `--ci` with no committed snapshot |
| Test passes but proves nothing | A missing `await`, or no assertion |
| Coverage misses files | `collectCoverageFrom` not set |
| Threshold fails the job | Exit code 1 is the intended gate |
| Experimental VM Modules warning | Expected with `--experimental-vm-modules` |
| Prisma update banner in test output | `migrate deploy` printing a notice; ignore it, stay on 7 |

## 15. Further reading

- The Jest 30 documentation: getting started, ESM, expect, mock functions, CLI options and configuration.
- The Supertest README (agents, assertions).
- The `@swc/jest` README and the Prisma 7 migrate documentation (`/v7/`).
- GitHub's workflow syntax and "building and testing Node.js" guides.
- Your M08 write-up, for the app you are about to test.

This was written from runs on Jest 30.5.2, Supertest 7.3.1, `@swc/jest` 0.2.39 and Node 24.19 on Windows,
plus documentation for the parts I did not run (GitHub Actions, the three fallbacks, other operating
systems).

## 16. Ready for the lab?

You're ready when you can, without notes:

- [ ] Say what an integration test covers that a unit test doesn't, and why the database is real.
- [ ] State which tool strips types and which checks them.
- [ ] Name the fallback order for a failing transform, and say you must record which you needed.
- [ ] Write an async test with `@jest/globals`, a hook and a matcher.
- [ ] Drive an exported Express app with Supertest, with no port.
- [ ] Describe how your test database is created, reset and disconnected, and why.
- [ ] Explain what `--randomize` exposes and how to reproduce a failing seed.
- [ ] Read a coverage table and a failed threshold.
- [ ] Say when to mock, and what `jest.mock` does and doesn't do in ESM.
- [ ] Describe red → green → refactor and the CI steps.

Then run `tasks.md` Build in order: happy paths, validation, 404 and 409, malformed JSON, pagination and
middleware tests, `PATCH /tasks/:id/complete` test-first, then the workflow and badge. Finish with the
Definition of done in `brief.md` and your write-up.
