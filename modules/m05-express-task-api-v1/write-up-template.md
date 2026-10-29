# M05 Write-Up — Express: Routing, Middleware & Error Handling (Task API v1)

> Fill this in as you go, not after the fact. Write it so a trainee starting this stage next cohort
> could follow your path on their own. This write-up is also your own reference for M07-M09 — write it
> like you'll need it again, because you will.

## What I built

For M05 I built the **learning material** that supports the stage, not Task API v1 itself:
`modules/m05-express-task-api-v1/learning-material.md`. It is a companion to `brief.md` and
`tasks.md` and teaches the concepts a trainee needs before building the API. It follows the M01-M04
shape and is 644 lines:

- **HTTP and REST:** methods and idempotency, the status codes the brief lists, headers, resource
  naming, `/api/v1` versioning, pagination conventions.
- **Setup in TypeScript:** `express@5` with `@types/express`, why `app.ts` never calls `listen`, and
  typing handlers with `Request<Params, ResBody, ReqBody, Query>`.
- **Routing and middleware:** methods, routers, responses, the pipeline and why order matters, the
  levels, and the built-in and third-party middleware.
- **Express 5 changes:** rejected promises forwarded to the error handler, the `*splat` and `{}` path
  syntax, `req.body` being `undefined`, the read-only `req.query`, and removed signatures.
- **Error handling:** operational vs programmer errors, the 4-argument handler, and the brief's fixed
  envelope.
- **Operations and tooling:** environment config, graceful shutdown, a health endpoint, CORS, and Bruno.
- **Exercises:** 9 sandbox drills and a 13-question knowledge check with an answer key for the
  multiple-choice questions and drill hints only.

I did **not** build the Task API, the `AppError` hierarchy, the central error handler, the middleware,
the validation or the Bruno collection. So this write-up has no PR, no error-path results and no Bruno
run to show. The M04 Task types also don't exist in this repo, so the material uses a made-up notes API.

I produced it with the Nexus E→P→A→V cycle: `/evaluate`, `/plan`, `/apply`, then `/validate`.

## Why it's built this way (key decisions)

- **A separate file, not edits to the brief.** The program is build-to-teach and `brief.md` has no
  lesson or answers, so the lesson lives in its own file.
- **Concepts without the lab answers.** The material explains the mechanism of the error handler, but
  gives no `AppError` classes and no handler. It shows the fixed envelope as the brief defines it, and
  its Task API section asks design questions instead of answering them.
- **Behaviour was run, not assumed.** The registry has Express 5.3.0 and `@types/express` 5.0.6, so I
  ran a throwaway notes API under TypeScript 7.0.2 on Node 24.19 and stated only what I observed:
  - Async rejections, sync throws and `next(err)` all reach the 4-argument handler.
  - `req.body` is `undefined` without a parser or when the route comes first.
  - The old `*` and `:id?` paths fail when defined; `*splat` gives an array.
  - `res.json(201, body)` silently answers 200 with body `201`.
- **Two findings written up as warnings.** Malformed JSON and oversized bodies arrive as errors with their
  own `status` and `type`, and a handler that only knows its own error class turns them into 500s.
  Constructor parameter properties also fail `tsc` with `TS1294` under M04's `erasableSyntaxOnly`.
- **Hand-written validation explained as the point.** §9 describes why the brief withholds a library
  here, so M08's Zod lands as a contrast.
- **Structure follows `tasks.md`,** and the time budget was checked to add up (about 6.6 h of reading
  and practice in a 12 h module).
- **Left `tasks.md` alone,** matching M01-M04.

## How to build it (teach it to the next trainee)

1. **Evaluate.** Run `/evaluate <module>`. Query the graph and read the brief, tasks, write-up
   template and arch-doc rows. Note the fixed contracts and the dependency on earlier modules' code.
2. **Plan.** Run `/plan`. Check the registry for the pinned packages and decide up front which claims
   must be tested.
3. **Apply.** Build a small throwaway app outside the repo and probe it in-process, with a script that
   starts the app, calls it with `fetch` and closes the server. Write the material from what you
   observed.
4. **Validate.** Re-run any claim you only inferred, check the answer key, and look for places where
   the material could leak a lab answer.
5. **Fill the write-up** last, from what the cycle actually produced, and say what was not built.

Reasoning: framework behaviour changes between major versions, and the Express 5 changes are exactly the
kind of detail that is easy to get subtly wrong from memory.

## Concepts worth explaining

**Middleware pipeline and order.** Express runs middleware in the order it is registered. Each one can
call `next()`, call `next(err)` to jump to error handling, or send a response. Order changes behaviour:
a route registered before `express.json()` sees `req.body === undefined`, and the error handler must
come last or it never receives the errors.

**Operational vs programmer errors.** Operational errors are expected failures such as bad input, a
missing resource or a conflict, and they get a clear 4xx. Programmer errors are bugs such as a
`TypeError`, and they get a generic 500 with the detail logged server-side. A central handler needs a
third path for errors from libraries that already carry a status, which is how malformed JSON and
oversized bodies behave.

## What tripped me up

- **`res.json(201, body)` fails silently.** It returned status 200 with the body `201`, not an error.
- **Parser errors are not your errors.** Malformed JSON became a 500 until I looked at the `status` and
  `type` the parser attaches.
- **`erasableSyntaxOnly` and error classes.** Constructor parameter properties are rejected by `tsc`,
  which affects how an `AppError` class has to be written.
- **A blocked cleanup command.** My first test run tried to kill `node.exe` by name to stop a test
  server, and the permission check denied it. I switched to an in-process probe that closes its own
  server.
- **Unverified pieces.** I didn't run Bruno or test `SIGTERM` shutdown on Windows, so those sections
  come from documentation and are labelled that way.

## Checkpoint evidence

- **Learning material:** `modules/m05-express-task-api-v1/learning-material.md`
  (644 lines, 15 sections).
- **Exercises:** 9 guided drills (§11) and a 13-question knowledge check (§12).
- **Validation result:** 8 of 8 criteria passed, with one issue fixed (the malformed-JSON wording and the
  oversized-body case). Behaviour was run on Express 5.3.0, TypeScript 7.0.2 and Node 24.19.
- **Not applicable here:** Task API v1 merged by PR, every error path returning the fixed envelope, and
  the Bruno collection passing. Those belong to the trainee's lab.

## What I'd do differently

- Run Bruno and its CLI runner so §8 isn't documentation-only.
- Test `SIGTERM` shutdown with a real terminal signal on Windows.
- Add a short note on pagination and a 404 for static files, which the material skips.
- Say earlier in the material that the trainee's M04 Task types are needed, since they don't exist in
  this repo.
