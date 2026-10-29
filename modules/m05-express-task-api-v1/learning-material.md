# M05 Learning Material — Express: Routing, Middleware & Error Handling

> **Companion to `brief.md` and `tasks.md`.** The brief tells you *what* to deliver; this document
> teaches the *concepts* you need to get there. It deliberately does **not** contain the finished
> lab: you still build the Task API, your `AppError` hierarchy, the central error handler, the
> middleware, the validation and the Bruno collection, and you write your own explanation of why
> Express 5 needs no try/catch wrapper. Read it, try the drills, then do the lab.

**Week 2 · Days 3-5 · ~12 hours · the Week 2 Friday gate**

## 0. How to use this material

| Section | Maps to brief Scope bullet | Maps to Definition of done | Suggested time |
| --- | --- | --- | --- |
| 1. HTTP and REST refresher | HTTP and REST refresher | — | 40 min |
| 2. Setup in TypeScript | Setup in TypeScript | — | 35 min |
| 3. Routing | Routing | — | 35 min |
| 4. Express 5 changes | Express 5 changes | Explain async handlers | 40 min |
| 5. Middleware | Middleware | — | 45 min |
| 6. Error handling | Error handling | Exact error envelope | 40 min |
| 7. Operations | Operations | — | 30 min |
| 8. Bruno | Bruno | Bruno collection passes | 20 min |
| 9. Hand-written validation | Deliverable | — | 15 min |
| 10. Thinking about the Task API | Deliverable | v1 merged by PR | 15 min |
| 11. Guided practice | all | — | 60 min |
| 12. Knowledge check | all | — | 20 min |

That is about 6.5 hours of reading and practice. The rest of your 12 hours, around 5.5, is the lab, the
biggest build so far. Skim what you already know and come back as you need it.

**Before the lab:** have your M04 write-up and Task domain types at hand, and re-read the two
**fixed contracts** in `brief.md`: the error envelope and the Task field/scope list. Those are
implemented, not redesigned.

**Learning outcomes.** After this module you can:

- Choose correct HTTP methods and status codes for a REST resource.
- Structure an Express 5 app in TypeScript with `app.ts` separate from `server.ts`.
- Write routers, typed handlers and middleware, and explain why order matters.
- Explain what changed in Express 5, especially async error handling.
- Route every failure through one central handler that returns one JSON shape.
- Start and stop a server cleanly, and test an API with Bruno.

**Verified on this toolchain.** The behaviours in sections 2, 4, 5, 6 and 7 were run with Express
5.3.0, `@types/express` 5.0.6, TypeScript 7.0.2, `tsx` and Node 24.19, using a throwaway "notes" API,
not the Task API. Versions move, so if something differs, trust your own output.

---

## 1. HTTP and REST refresher

### 1.1 Methods and idempotency

| Method | Typical use | Safe (no change) | Idempotent (repeat = same result) |
| --- | --- | --- | --- |
| `GET` | Read a resource or list | Yes | Yes |
| `POST` | Create, or trigger an action | No | **No** |
| `PUT` | Replace a whole resource | No | Yes |
| `PATCH` | Change part of a resource | No | Usually |
| `DELETE` | Remove a resource | No | Yes |

Idempotent means doing it twice leaves the system in the same state as doing it once. It matters for
retries (M02): a retried `POST` can create duplicates; a retried `PUT` or `DELETE` cannot.

### 1.2 Status codes you need

| Code | Meaning | Use for |
| --- | --- | --- |
| 200 OK | Success with a body | `GET`, `PATCH` |
| 201 Created | A resource was created | `POST` (add a `Location` header) |
| 204 No Content | Success, no body | `DELETE` |
| 400 Bad Request | Malformed request | Invalid JSON, bad input |
| 401 Unauthorized | Not authenticated | Missing or bad credentials |
| 403 Forbidden | Authenticated but not allowed | Permission failures |
| 404 Not Found | Resource or route doesn't exist | Unknown id, unmatched path |
| 409 Conflict | Clashes with current state | Duplicate unique value |
| 422 Unprocessable Content | Well-formed but semantically invalid | Some teams use it for validation |
| 500 Internal Server Error | Unexpected server failure | Bugs |

400 vs 422 is a team convention. The brief's envelope has a `VALIDATION_ERROR` code but doesn't pick
the status for you, so choose one, apply it consistently and write the choice down.

### 1.3 Headers, JSON, naming, versioning

- Send and expect JSON: `content-type: application/json`. Always send the header with a JSON body.
- Name resources with **plural nouns**, not verbs: `/tasks`, `/tasks/42`, not `/getTask`.
- Put the version in the path: `/api/v1/tasks`. A breaking change becomes `/api/v2`.
- Pagination conventions (for later): `?page=2&limit=20` or cursor-based; return the total or a next
  link. You don't implement it in v1, but know the shape.

---

## 2. Setup in TypeScript

### 2.1 Install

```bash
npm i express@5
npm i -D typescript@7 tsx @types/node@24 @types/express
```

`@types/express` is separate from `express` itself. Check its major version matches Express's major
(5 and 5).

### 2.2 `app.ts` and `server.ts`

```ts
// app.ts — builds and exports the app. Never calls listen.
import express from "express";
export const app = express();
app.use(express.json());
// ...routes, middleware, error handler

// server.ts — the only file that calls listen
import { app } from "./app.ts";
const server = app.listen(3000);
```

Why split them? A test can import `app` and send requests straight to it **without opening a port**
(this is what M09's Supertest does). If `app.ts` called `listen`, every test import would start a
real server, and tests would collide on ports. The split also lets `server.ts` own process concerns
(signals, shutdown) that don't belong in the app definition.

> Import extensions: the `.ts` extension above works because the M04 setup enables
> `allowImportingTsExtensions`. Use whichever style your M04 config settled on.

### 2.3 Typing handlers

`Request` is generic: `Request<Params, ResBody, ReqBody, Query>`.

```ts
import type { Request, Response } from "express";

type Params = { id: string };
type Body = { title: string };
type Query = { page?: string };

app.patch("/things/:id", (req: Request<Params, { ok: boolean }, Body, Query>, res: Response<{ ok: boolean }>) => {
  req.params.id;      // string
  req.body.title;     // string
  req.query.page;     // string | undefined
  res.json({ ok: true });      // res.json({ ok: 1 }) is a compile error
});
```

Two things to know:

- Route params and query values are **always strings** at runtime. Convert them (`Number(...)`) and
  check the result.
- These generics are **promises, not checks**. Express does not validate that the body matches
  `Body`. Anything a client sends can arrive, so treat `req.body` as untrusted (section 9).

---

## 3. Routing

### 3.1 The basics

```ts
app.get("/things", listThings);
app.post("/things", createThing);
app.get("/things/:id", getThing);        // :id is a route parameter → req.params.id
app.patch("/things/:id", updateThing);
app.delete("/things/:id", deleteThing);
```

Query strings are in `req.query` (`/things?status=done` → `req.query.status`).

### 3.2 Responses

| Call | Effect |
| --- | --- |
| `res.json(obj)` | Sends JSON with the correct header (status 200 unless set) |
| `res.status(201).json(obj)` | Sets the status, then sends JSON |
| `res.sendStatus(204)` | Sends the status code with its standard text as the body |
| `res.status(204).end()` | Status with an empty body |
| `res.location("/things/1")` | Sets the `Location` header, useful after a `201` |

Send **exactly one response** per request. Calling `res.json` twice, or sending and then throwing,
leads to "headers already sent" errors.

### 3.3 Routers and file layout

```ts
// routes/things.ts
import { Router } from "express";
export const thingsRouter = Router();
thingsRouter.get("/", listThings);
thingsRouter.get("/:id", getThing);

// app.ts
app.use("/api/v1/things", thingsRouter);        // mounts the router under a prefix
```

Keep **routes** (which URL and method) separate from **handlers** (what to do). Small functions are
easier to read, reuse and test. The arch doc's reference layout puts these under `src/routes/`,
`src/middleware/` and `src/errors.ts`.

---

## 4. Express 5 changes

Read the official migration guide (linked in section 14). The rest of this section is what we saw
when we ran the changes on Express 5.3.0.

### 4.1 Rejected promises reach the error handler

In Express 4, an `async` handler that threw produced an unhandled rejection and a hung request unless you
wrapped it. In Express 5, a rejected promise from a handler is passed to the error-handling
middleware automatically. We confirmed that `app.get("/x", async () => { throw someError })` reached
the error handler with the thrown error, just like a synchronous `throw` or `next(err)`.

The Definition of done asks you to **explain this yourself**. To do that, work out: what did you have
to write in Express 4 for every async handler, what is Express 5 doing instead, and what still isn't
covered (hint: callbacks and event emitters inside a handler).

### 4.2 New path syntax

| Express 4 | Express 5 | Notes |
| --- | --- | --- |
| `"/files/*"` | `"/files/*splat"` | Wildcards must be **named**. `req.params.splat` is an **array** of segments |
| `"/opt/:id?"` | `"/opt{/:id}"` | Optional segments use braces |

We saw the old forms fail when the route is *defined*: `Missing parameter name at index 8: /files/*`
and `Unexpected ? at index 8: /opt/:id?`. A request to `/files/a/b/c` gave `splat: ["a","b","c"]`, and
`/opt` gave an undefined `id` while `/opt/7` gave `"7"`.

### 4.3 `req.body` is `undefined` without a parser

If no body parser ran, `req.body` is `undefined` (it used to be `{}`). So `req.body.title` throws a
`TypeError`. We saw `typeof req.body === "undefined"` on a route registered before `express.json()`,
and also for a form post when only `express.json()` was installed. Order matters (section 5).

### 4.4 `req.query` is read-only

Assigning to it throws: `TypeError: Cannot set property query of #<IncomingMessage> which has only
a getter`. Copy values out and validate them instead of overwriting the object. (This will matter
when you write validation middleware in M08.)

### 4.5 Removed deprecated signatures

The old `res.json(status, body)` form is gone, and it fails **silently**: calling
`res.json(201, { a: 1 })` answered **status 200** with the body `201`, ignoring the object. The type
system catches it, but a JavaScript caller won't. Use `res.status(201).json(obj)`. The arch doc says to
check solutions for removed Express 4 patterns, such as wildcard paths and this one.

---

## 5. Middleware

### 5.1 The pipeline

A middleware is a function `(req, res, next) => void`. Express runs them **in the order they are
registered**. Each one can do work, then:

- call `next()` to pass control on,
- call `next(err)` to jump to error handling,
- or send a response and stop the chain.

```
request → [request-id] → [logger] → [json parser] → [routes] → [404] → [error handler] → response
```

### 5.2 Why order matters

We ran both orders to see it: a route registered **before** `express.json()` saw
`req.body === undefined`; one registered after saw the parsed body. The same applies to any
middleware that sets something later code needs (request ID before the logger, logger before routes,
the 404 handler after all routes, the error handler **last**).

### 5.3 Levels

| Level | Registered with | Applies to |
| --- | --- | --- |
| App | `app.use(fn)` | Every request |
| Router | `router.use(fn)` | Requests through that router |
| Route | `app.get("/x", fn, handler)` | That route only |

### 5.4 Built-ins and third-party

| Middleware | Purpose |
| --- | --- |
| `express.json()` | Parse JSON bodies into `req.body` |
| `express.urlencoded({ extended: false })` | Parse HTML form bodies |
| `express.static("public")` | Serve files from a folder |
| `cors` | Set CORS headers (`@types/cors` for types) |
| `helmet` | Sensible security headers |
| `morgan` / `pino-http` | Request logging (`@types/morgan` for morgan) |

### 5.5 Custom middleware patterns

Typical custom middleware you'll write, described in words so you design them yourself:

- **Request ID:** give every request an id, make it available to later code and to the error
  response, and return it in a header. Where will you store it so the error handler can read it?
- **Timing/logging:** note the start time, and log method, URL, status and duration when the
  response finishes (hint: the response emits an event when done).
- **API-key auth:** read a header, compare with a configured value, and call `next()` or fail with
  the right status code.
- **404 handler:** registered after all routes, turns "no route matched" into your standard error.

---

## 6. Error handling

### 6.1 Operational vs programmer errors

| Kind | Examples | What to do |
| --- | --- | --- |
| **Operational** | Bad input, resource not found, conflict, upstream timeout | Expected: return a clear 4xx/5xx to the client |
| **Programmer** | `TypeError`, undefined property, logic bug | A bug: return a generic 500, log details, fix the code |

The client should never see internals (stack traces, SQL, file paths) for either kind. Log them
server-side instead.

### 6.2 The 4-argument handler

Express recognises error middleware by its **four parameters**:

```ts
import type { Request, Response, NextFunction } from "express";

app.use((err: unknown, req: Request, res: Response, next: NextFunction) => {
  // decide status + body from `err`, then respond
});
```

Even if you don't use `next`, keep all four parameters or Express treats it as ordinary
middleware. Register it **after** everything else. We confirmed that a synchronous `throw`, a rejected
`async` handler and `next(err)` all arrive here.

### 6.3 Custom error classes

The idea: a class per kind of failure (bad request, not found, conflict), each carrying the status
and a stable machine-readable `code`, so the central handler can map any error to a response without a
chain of special cases. Your handler needs three outcomes: *known app error*, *error from a library
that already has a status*, and *anything else → generic 500*.

Two things we hit that you should plan for:

- **Errors from Express itself.** Malformed JSON in a request body is rejected by `express.json()`
  with a `SyntaxError` whose message was `Expected property name or '}' in JSON at position 1…`.
  A handler that only recognises your own error class turned it into a **500**. That error object
  carries its own `status` and `type` properties, so inspect them and decide how your handler should
  treat it — it is a client mistake, not a server bug. An oversized body is similar (a
  `PayloadTooLargeError` with its own status), so "errors that aren't yours" is a category, not one case.
- **`erasableSyntaxOnly` (from M04).** Constructor *parameter properties* (`constructor(public status: number)`)
  are not erasable syntax: `tsc` reports `TS1294`. Declare the field explicitly instead.

### 6.4 The fixed envelope

Every error response in every endpoint uses the shape fixed in `brief.md`:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [{ "path": "title", "message": "Required" }],
    "requestId": "<from your request-ID middleware>"
  }
}
```

`details` appears only for validation errors. `code` is a stable string per error type; you choose
the set. "Every error path" includes: unknown ids, invalid bodies, **malformed JSON**, unmatched routes
(404) and unexpected throws. Build a checklist of paths and verify each one.

### 6.5 Production safety

Never send `err.stack` or raw `err.message` for unexpected errors; send a generic message and log the
detail. Consider what `NODE_ENV` should change, if anything.

---

## 7. Operations

### 7.1 Config from the environment

Read the port and other settings from `process.env` (M03), convert types (`Number(...)`), and supply
defaults. Use `node --env-file=.env` locally, and commit `.env.example`, not `.env`.

### 7.2 Graceful shutdown

When a process manager sends `SIGTERM`, finish in-flight requests, then exit:

```ts
const server = app.listen(port);
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));      // stops accepting; callback runs when connections end
});
```

Things to think about: idle keep-alive connections can keep `close` waiting
(`server.closeIdleConnections()` exists; in our test it closed immediately when idle), what to do if
shutdown takes too long, and the `listen` error case — starting a second server on a taken port emits
an `error` event with code `EADDRINUSE`. On Windows, a scripted `process.kill(pid, "SIGTERM")` does not
behave like on Linux/macOS, so test shutdown with a real terminal signal or on the cohort's reference
platform.

### 7.3 Health endpoint

A `GET /health` that answers quickly with a small JSON body lets monitors and load balancers check the
process is up. Decide what it reports, and keep it free of secrets.

### 7.4 CORS basics

Browsers block cross-origin requests unless the server allows them. The `cors` middleware sets the
headers. CORS is enforced by browsers only; Bruno and `curl` ignore it. Decide which origins to allow
rather than allowing everything by habit.

### 7.5 Rate limiting (stretch)

`express-rate-limit` caps requests per client per window. Only attempt it if time allows.

---

## 8. Bruno

Bruno is a plain-text API client; collections are files in your repo, so they review like code.

- A **collection** is a folder (commit it as `bruno/`) containing one file per request, plus
  **environments** for variables such as the base URL.
- Requests can carry **assertions** (for example on status code and on response fields) and scripts.
- The Definition of done needs assertions for **every endpoint and every error path**, including the
  envelope's fields.

This section comes from Bruno's documentation; Bruno was not run while writing this material. Open
its docs (section 14) and try the CLI runner so you can run the whole collection at once.

---

## 9. Hand-written validation

The brief makes you validate by hand, on purpose. Typical checks for a create request: is the body
present, is `title` a non-empty string, is `status` one of the allowed values, is `id` a valid number?

```ts
// the flavour of it — not the finished validation
if (typeof req.body?.text !== "string") { /* respond with a client error */ }
```

Things you'll notice, which is the point:

- The same kinds of checks repeat in each handler, with slightly different messages.
- It is easy to miss a case (`null`, an array, a number where a string belongs, extra fields).
- The TypeScript types from section 2.3 don't help, because they aren't checked at runtime.
- Collecting several problems into the envelope's `details` array takes extra code.

Write that down as you go. M08 replaces this with Zod schemas, and the contrast is the lesson.

---

## 10. Thinking about the Task API

Questions only — answers are your design.

**Structure**
- What lives in `app.ts` vs `server.ts`? Which files do routes, handlers, the store, errors and
  middleware go in?
- In what order do you register middleware, and what breaks if two are swapped?

**Endpoints** (`GET`/`POST /api/v1/tasks`, `GET`/`PATCH`/`DELETE /api/v1/tasks/:id`)
- For each endpoint: what are the success status and body? What are the failure cases?
- What is a valid `status` value, and what does `PATCH` do with an unknown field or an empty body?
- How do you generate ids in an in-memory store, and what happens on restart?

**Errors**
- Which error codes do you need? Which HTTP status for validation errors?
- How does your handler treat errors that aren't yours (malformed JSON, unexpected throws)?
- Where does the request ID come from when the error handler runs?

**Delivery**
- Plan your branch and Conventional Commits. Plan how each error path gets a Bruno assertion.

---

## 11. Guided practice (throwaway project)

Use a scratch folder with a made-up domain (books, notes), **not** the Task API:

```bash
mkdir express-sandbox && cd express-sandbox && npm init -y && npm pkg set type=module
npm i express@5 && npm i -D typescript@7 tsx @types/node@24 @types/express
```

### Drill 1 — Hello and split
Write `app.ts` exporting an app with `GET /ping`, and a separate `server.ts` that calls `listen`.
Import `app` in a tiny script and call it with `fetch` against `app.listen(0)` to see why the split
helps.

### Drill 2 — A router
Create a `books` router with list and get-by-id, mounted under `/api/v1/books`. Return 404 JSON for
an unknown id.

### Drill 3 — Types
Type a `PATCH` handler with `Request<Params, ResBody, ReqBody, Query>`. Introduce a mismatch in the
response body and read the compiler error.

### Drill 4 — Async errors
Make an `async` handler that throws. Add a 4-argument handler and watch it fire. Then add an
Express-4-style wrapper and decide what it adds.

### Drill 5 — Middleware order
Register a logger and `express.json()` in both orders. Print `typeof req.body` in a route and note
the difference.

### Drill 6 — Express 5 paths
Define `"/files/*"` and `"/opt/:id?"` and read the errors. Fix them with `"/files/*splat"` and
`"/opt{/:id}"`. What does `req.params.splat` contain?

### Drill 7 — Error shapes
Send malformed JSON to a JSON route and see what your error handler does with it. Make sure it responds
with a client error.

### Drill 8 — Shutdown
Add a `SIGTERM`/`SIGINT` handler that closes the server. Start a slow request, trigger shutdown, and
check the request still finishes.

### Drill 9 — Bruno
Create a collection for your sandbox API with an environment and assertions for a success and a
failure request. Run it from the command line.

---

## 12. Knowledge check

Answer without looking at the material first. Answers to questions 1–10 are at the end; questions
11–13 are open-ended and have **no answer key** because they feed your write-up.

### Multiple choice

**1.** Which method is both idempotent and used to replace a whole resource?
- a) `POST`  b) `PATCH`  c) `PUT`  d) `CONNECT`

**2.** Which status fits a successful `DELETE` with no body?
- a) 200  b) 201  c) 204  d) 404

**3.** Why keep `app.ts` separate from `server.ts`?
- a) Express requires two files
- b) Tests can import the app and send requests without opening a port
- c) `listen` must run in a different language
- d) It makes the app faster

**4.** In Express 5, what is `req.body` if no body parser ran?
- a) `{}`  b) `null`  c) `undefined`  d) An empty string

**5.** Which Express 5 route matches `/files/a/b/c` and exposes the rest of the path?
- a) `"/files/*"`  b) `"/files/*splat"`  c) `"/files/:rest?"`  d) `"/files/(.*)"`

**6.** Where must the error-handling middleware be registered?
- a) First  b) After all the routes and other middleware  c) Inside each route  d) Anywhere

**7.** How does Express recognise an error-handling middleware?
- a) Its name is `errorHandler`  b) It has four parameters  c) It returns a promise  d) It is registered with `app.error`

**8.** A route and `express.json()` are registered with the route first. What happens to a JSON body?
- a) It is parsed normally
- b) The route sees `req.body === undefined`
- c) Express throws at startup
- d) The body is parsed twice

**9.** What is true of `Request<Params, ResBody, ReqBody, Query>`?
- a) Express validates the body against `ReqBody`
- b) It tells the compiler the shapes, but nothing is checked at runtime
- c) It converts strings to numbers
- d) It only works with `interface`

**10.** In Express 5, what does `res.json(201, { a: 1 })` do?
- a) Responds 201 with the object
- b) Responds with status 200 and body `201`
- c) Throws at compile time in JavaScript
- d) Responds 500

### Short answer / explain

**11.** In your own words, explain why Express 5 no longer needs a try/catch wrapper around async
handlers, and what you would still have to handle yourself.

**12.** Using the bare `node:http` server from M03, list specific problems Express solved for you in
this module, and which one saved you the most effort.

**13.** Why does the brief ask you to hand-write validation in v1, and what did it cost you? What do you
expect Zod to improve in M08?

<details>
<summary>Answer key (questions 1–10 and drill hints only)</summary>

**Multiple choice:** 1-c, 2-c, 3-b, 4-c, 5-b, 6-b, 7-b, 8-b, 9-b, 10-b.

**Drill hints (verify by running them):**

- Drill 1: `app.listen(0)` picks a free port; read it from `server.address()`.
- Drill 4: the handler fires with no wrapper in Express 5.
- Drill 5: before the parser, `req.body` is `undefined`; after, it is the parsed object.
- Drill 6: the old forms throw when defined; `req.params.splat` is an array of segments.
- Drill 7: the parse error is not your own class, so check what properties it carries.
- Drill 8: `server.close` waits for in-flight requests; idle keep-alive connections may delay it.

</details>

---

## 13. Common pitfalls and errors

| Symptom | Likely cause / fix |
| --- | --- |
| `TypeError: Cannot read properties of undefined (reading 'x')` on `req.body` | No body parser ran, or it is registered after the route. |
| `Missing parameter name at index …` | Express 4 wildcard `*`; use `*splat`. |
| `Unexpected ? at index …` | Express 4 optional param; use `{}` syntax. |
| `Cannot set property query … which has only a getter` | Don't assign to `req.query`; copy and validate. |
| `ERR_HTTP_HEADERS_SENT` | You sent two responses; `return` after responding. |
| Client gets 500 for malformed JSON | Your handler only recognises your own errors; handle the parser's error. |
| Request hangs | A handler never responds or calls `next`. |
| `res.json(201, body)` returns status 200 | Removed signature; use `res.status(201).json(body)`. |
| `TS1294` on a constructor | Parameter properties aren't erasable syntax; declare fields explicitly. |
| `EADDRINUSE` | The port is taken; stop the other process or use another port. |
| Tests/imports start a server | `app.ts` is calling `listen`; move it to `server.ts`. |
| Stack trace visible to clients | The error handler is leaking `err.stack`; log it instead. |

## 14. Further reading

- Express 5 migration guide: <https://expressjs.com/en/guide/migrating-5.html>
- Express guide — routing, middleware, error handling: <https://expressjs.com/en/guide/routing.html>
- MDN — HTTP response status codes: <https://developer.mozilla.org/docs/Web/HTTP/Status>
- MDN — HTTP request methods: <https://developer.mozilla.org/docs/Web/HTTP/Methods>
- `@types/express`: <https://www.npmjs.com/package/@types/express>
- Bruno docs: <https://docs.usebruno.com>
- `helmet`, `cors`, `morgan`, `pino-http`, `express-rate-limit` on npm.

## 15. Ready for the lab?

Before starting the lab in `brief.md`, you should be able to:

- [ ] Pick the right method and status code for each endpoint.
- [ ] Explain why `app.ts` never calls `listen`.
- [ ] Write a typed router and explain why `req.body` can be `undefined`.
- [ ] Explain what a 4-argument handler is and where it goes.
- [ ] List the Express 5 changes and the Express 4 patterns that now fail.
- [ ] Describe how every failure will reach one handler that returns the fixed envelope.
- [ ] Shut a server down cleanly on `SIGTERM`.
- [ ] Have your M04 types, Bruno and the fixed contracts ready.

Then proceed to `tasks.md` and fill in `write-up-template.md` as you build.
