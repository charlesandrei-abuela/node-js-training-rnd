# M08 Learning Material — Zod Validation & Type Inference

> **Companion to `brief.md` and `tasks.md`.** The brief tells you *what* to deliver; this document
> teaches the *concepts* you need to get there. It deliberately does **not** contain the finished
> lab: you still write the Task schemas (create, update, list query, params), the typed `validate`
> middleware, the mapping from `ZodError` into the M05 envelope's `details`, the `config.ts` env
> validation, and your own typed-validation-middleware guide. All examples here use the made-up
> **library** from M06/M07 (books, authors), not your Task API. Read it, try the drills, then do the lab.

**Week 3 · Days 4-5 · ~6 hours · the Week 3 Friday gate**

## 0. How to use this material

| Section | Maps to Research bullet | Suggested time |
| --- | --- | --- |
| 1. Why runtime validation | Why runtime validation | 10 min |
| 2. Zod 4 basics | Zod 4 basics | 30 min |
| 3. Parsing and errors | Parsing, error formatting, custom messages | 25 min |
| 4. Refinements and transforms | Refinements and transforms | 20 min |
| 5. Type inference and deriving schemas | Type inference | 25 min |
| 6. Zod with Express 5 | Read-only `req.query` | 25 min |
| 7. From `ZodError` to your envelope | Mapping into `details` | 15 min |
| 8. Zod and Prisma | Keeping Zod and Prisma aligned | 15 min |
| 9. Validating `process.env` | Env validation | 10 min |
| 10. Awareness only | Zod Mini, `z.toJSONSchema` | 5 min |
| 11. Thinking about Task API v3 | Build | 10 min |
| 12. Guided practice | all | 30 min |
| 13. Knowledge check | all | 10 min |

That is about 3.8 hours of reading and practice, leaving around 2.2 for the lab. Skim what you know.

**Before the lab:** have your M05 write-up (the error envelope and the hand-written validation you are
replacing) and your M07 write-up (the Prisma types) at hand. Keep the branch → PR → merge habit for this
module's submission, since it is the Week 3 Friday gate.

**Learning outcomes.** After this module you can:

- Explain why TypeScript types alone don't protect you from bad input.
- Write Zod 4 schemas for objects, arrays, enums, unions, optional/default values and coerced strings.
- Use `parse` and `safeParse`, and read and format a `ZodError`.
- Add cross-field rules and transforms, and say what `z.input` and `z.output` are.
- Derive create, update and query schemas from one base schema.
- Explain the `req.query` problem in Express 5 and the options for working around it.
- Keep a Zod schema and a Prisma type from drifting apart, and validate `process.env` at startup.

**Verified on this toolchain.** All behaviour marked "observed" ran on **Zod 4.6.7**, Express 5.3.0,
`@types/express` 5.0.6, TypeScript 7.0.2, `tsx` 4.23.15 and Node 24.19 on Windows, in a throwaway
project outside this repo using the library domain. Where I checked the M07 scratch client's types, I say
so. Zod's own documentation is the source for anything not marked observed. Versions move, so trust your
own output.

---

## 1. Why runtime validation

TypeScript types are **erased** when the code compiles (M04). A type annotation on `req.body` does not
check anything: it only tells the compiler what you hope the data looks like. The body of an HTTP
request, a query string, a path parameter and an environment variable are all **untrusted data** that
arrives at runtime as `unknown` text or JSON.

In M05 you wrote the checks by hand (`if (!body.title)` and friends). That works until it doesn't: the
checks drift from the types, they're easy to forget on a new route, and every one must produce the right
error. **Zod** gives you one declaration that does three jobs:

1. It **validates** at runtime.
2. It **produces** the TypeScript type (`z.infer`), so the type and the check can't disagree.
3. It produces **structured errors** you can map into your one error shape.

The goal of the lab is a structural guarantee: invalid input *cannot* reach your business logic or
Prisma, because a schema rejects it first, at the edge.

## 2. Zod 4 basics

```bash
npm install zod@^4
```

```ts
import { z } from "zod";
```

### 2.1 Primitives and top-level formats

```ts
z.string()  z.number()  z.boolean()  z.date()  z.null()  z.undefined()
z.email()   z.uuid()    z.url()      // top-level string formats in Zod 4
```

Observed failures, with the issue `code` and `message`:

| Input | Schema | Issue |
| --- | --- | --- |
| `"nope"` | `z.email()` | `invalid_format` — "Invalid email address" |
| `"123"` | `z.uuid()` | `invalid_format` — "Invalid UUID" |
| `5` | `z.string()` | `invalid_type` — "Invalid input: expected string, received number" |
| `undefined` | `z.string()` | `invalid_type` — "…received undefined" |
| `1.5` | `z.number().int()` | `invalid_type` — "expected int, received number" |
| `"ab"` | `z.string().min(3)` | `too_small` — "Too small: expected string to have >=3 characters" |

The older style `z.string().email()` **still worked** in 4.6.7 and gave the same message. Prefer the
top-level forms the brief asks for. Old tutorials use the Zod 3 API, so check which one an example uses.

### 2.2 Objects

```ts
const Book = z.object({
  title: z.string().min(1),
  year: z.number().int().optional(),
  tags: z.array(z.string()).default([]),
});
```

- `z.object` **strips unknown keys**: parsing `{ title: "A", extra: 1 }` returned `{ title: "A", tags: [] }`.
- `z.strictObject` **rejects** them: the same input failed with `unrecognized_keys` — `Unrecognized key:
  "extra"`. Choose deliberately: stripping is forgiving, strict is a way to catch client mistakes. A
  *mass-assignment* attempt (a client sending `role: "admin"`) is a reason to think about this.
- Errors carry a **path** to the failing value: `["title"]` for a missing field, `["a", 1, "n"]` for the
  `n` in the second element of array `a`.
- A `null` where an object was expected gave "expected object, received null".

### 2.3 Arrays, enums, literals and unions

```ts
const Status = z.enum(["todo", "doing", "done"]);       // Status.options is the array
z.literal("v1");
z.union([z.string(), z.number()]);
const Shape = z.discriminatedUnion("kind", [
  z.object({ kind: z.literal("a"), x: z.number() }),
  z.object({ kind: z.literal("b"), y: z.string() }),
]);
```

Observed: a bad enum value said `Invalid option: expected one of "todo"|"doing"|"done"`. A plain
`z.union` rejecting `true` gave just `invalid_union` — "Invalid input", with no hint of which branch
failed. A **discriminated** union checks the tag first: `{ kind: "c" }` gave a precise "Invalid
discriminator value. Expected 'a' | 'b'", and `{ kind: "a", x: "no" }` reported the error on path `["x"]`.
Use a discriminated union whenever a tag exists. The error is far better.

### 2.4 Optional, nullable and default

| Schema | `undefined` | `null` |
| --- | --- | --- |
| `z.string()` | rejected | rejected |
| `z.string().optional()` | **accepted** | rejected |
| `z.string().nullable()` | rejected | **accepted** |
| `z.string().default("d")` | becomes `"d"` | rejected |

Observed: `.optional()` rejected `null`, and `.nullable()` rejected `undefined`. A `default` fills in only
`undefined`, not `null`. These three mean different things, and they map to different Prisma ideas
(`String?` allows `NULL`).

### 2.5 Coercion — query strings and params arrive as text

Everything in `req.query` and `req.params` is a **string** (or an array of strings). `z.coerce.number()`
converts first, then validates. It is also where the surprises are. Observed, with `z.coerce.number()`:

| Input | Result |
| --- | --- |
| `"5"` | `5` |
| `"1e3"` | `1000` |
| `"0x10"` | `16` |
| `"abc"` | rejected ("received NaN") |
| `undefined` | rejected ("received NaN") |
| `""` | **`0`** |
| `" "` | **`0`** |
| `null` | **`0`** |
| `true` | **`1`** |
| `[]` | **`0`** |

An empty `?page=` becomes `0`, `null` becomes `0` and `true` becomes `1`. Coercion is a way to *parse*,
not a guarantee the input was sensible, so **add the constraints that say what you actually mean**
(`.int().min(1)`): in my test `z.coerce.number().int().positive()` correctly rejected `"-3"`, and
`.min(1)` rejected `""`.

The other coercions have traps too. `z.coerce.boolean()` turned the string `"false"` into **`true`**,
because any non-empty string is truthy. For `"true"`/`"false"` text use `z.stringbool()`, which
turned `"false"` into `false`. `z.coerce.date()` accepted `"2025-01-02"`.

## 3. Parsing and errors

### 3.1 `parse` vs `safeParse`

```ts
const book = Book.parse(input);          // returns the typed data, or THROWS a ZodError
const r = Book.safeParse(input);         // never throws
if (r.success) r.data; else r.error;     // r.data is typed, r.error is a ZodError
```

`parse` throws (observed: `e instanceof z.ZodError` was `true`), which suits a place where an error
handler already waits. `safeParse` returns a result object, which suits code that wants to branch. Both
return a **new** value: the parsed output, with defaults applied, transforms run and unknown keys
stripped. Use that value, not the original input.

### 3.2 What a `ZodError` contains

`error.issues` is an array. Each issue has a `code`, a `path` and a `message`, and extra fields for the
kind (the issues I printed also had `origin`, `format` and `pattern`). Everything else is built from
`issues`.

`error.message` was a 660-character JSON dump for a three-field form. **Don't send it to a client.**
Build the response from `issues` instead.

### 3.3 The three formatters

For `{ email: "x", age: 3, address: {} }` against a schema with `email`, `age` and a nested `address.city`:

```text
z.flattenError(err)
  { formErrors: [],
    fieldErrors: { email: ["Invalid email address"],
                   age: ["Too small: expected number to be >=18"],
                   address: ["Invalid input: expected string, received undefined"] } }

z.treeifyError(err)
  { errors: [], properties: { email: { errors: [...] }, age: { errors: [...] },
      address: { errors: [], properties: { city: { errors: [...] } } } } }

z.prettifyError(err)
  ✖ Invalid email address
    → at email
  ✖ Too small: expected number to be >=18
    → at age
  ✖ Invalid input: expected string, received undefined
    → at address.city
```

- `flattenError` is **one level deep**: the nested `address.city` error landed under `address` and lost its
  path. Fine for flat forms, lossy for nested bodies.
- `treeifyError` keeps the nesting.
- `prettifyError` is a human-readable string for logs and terminals, not for an API response.
- The Zod 3 style methods `error.format()` and `error.flatten()` still existed as functions in 4.6.7, but
  the `z.…Error(err)` forms above are the Zod 4 way.
- None of these produce your M05 envelope. §7 covers that.

### 3.4 Custom messages: the `error` parameter

In Zod 4 one parameter, `error`, replaces the old per-case options.

```ts
z.string({ error: "Need text" });                              // fixed message
z.string().min(3, { error: (iss) => `min ${iss.minimum}, got ${String(iss.input).length}` });
z.object({ t: z.string({ error: (i) => i.input === undefined ? "t is required" : "t must be a string" }) });
```

Observed: the three produced "Need text", "min 3, got 2" and "t is required". The function form receives the
issue, which lets you tell "missing" from "wrong type". The old `{ message: "…" }` option also still
worked in 4.6.7, but use `error`.

## 4. Refinements and transforms

### 4.1 `.refine` and cross-field rules

```ts
const Range = z.object({ from: z.number(), to: z.number() })
  .refine((v) => v.from <= v.to, { error: "from must be <= to", path: ["to"] });
```

`{ from: 5, to: 1 }` failed with code `custom` on path `["to"]`. Two things to know:

- **A refinement runs only if the base schema passed.** `{ from: "x", to: 1 }` reported only the type error
  on `from`; the refine didn't run. So a cross-field rule never has to defend against missing fields.
- `.superRefine((v, ctx) => ctx.addIssue({ code: "custom", path: [...], message: "…" }))` lets one check
  report several issues at chosen paths.

Use `path` so the error points at the field the client should fix. A rule on the object with no `path`
lands at the root.

### 4.2 `.transform` and `.pipe`

A transform changes the value after validation.

```ts
const Name = z.string().trim().min(1).transform((s) => s.toLowerCase());
Name.parse("  ADA ");      // "ada"
Name.safeParse("   ");     // too_small — the trim ran first, so whitespace-only is empty
```

Observed: `.trim()` runs *before* `.min(1)`, so a name of spaces was rejected. For simple cases the string
methods `.trim()`, `.toLowerCase()` and `.toUpperCase()` are built in (`"  MiXed "` became `"mixed"`).

`.pipe` feeds one schema's output into another:

```ts
const Num = z.string().transform(Number).pipe(z.number().int().min(1));
Num.parse("5");    // 5
Num.parse("0");    // too_small
Num.parse("abc");  // invalid_type: expected number, received NaN
```

A transform with no `pipe` can produce a value that nothing validates afterwards. Pipe it into a schema
that does.

Normalising input (trimming, casing, defaults) at the edge means the rest of your code only ever sees
clean data. Consider which fields of yours should be normalised and which must be left exactly as sent.

## 5. Type inference and deriving schemas

### 5.1 `z.infer`, `z.input`, `z.output`

```ts
const Create = z.object({ title: z.string().min(1), year: z.number().int().optional(), authorId: z.number().int() });
type CreateBook = z.infer<typeof Create>;      // the type you get AFTER parsing
```

`z.infer` is the same as `z.output`. `z.input` is the type you may **pass in**. They differ when the
schema changes the value. With `page: z.coerce.number().int().min(1).default(1)`:

```ts
type In  = z.input<typeof Query>;    // page may be a string (or missing)
type Out = z.output<typeof Query>;   // page is a number, always present
```

I checked this with `tsc --noEmit`: `{ page: "3" }` is a valid `In`, `{ page: 3 }` a valid `Out`, and
`const x: Out = { page: "x" }` is a compile error (exit 0 with the error expected). The same split holds
for transforms: for `z.string().transform(Number).pipe(...)`, input is `string` and output is `number`.

For handlers, you almost always want the **output** type, because by the time a handler runs, parsing is
done. It's a good habit to read "infer" as "what the handler receives".

### 5.2 Schemas first, types derived

Write the schema once and derive the type. Don't also write an `interface` for the same shape. That
second copy is exactly what drifts. The Build checklist's `tsc --noEmit` step is about proving no
hand-written interface is feeding your handlers.

### 5.3 Deriving create, update and query schemas

```ts
const Update  = Create.partial();                  // every field optional
const Title   = Create.pick({ title: true });
const NoAuthor = Create.omit({ authorId: true });
const WithIsbn = Create.extend({ isbn: z.string() });
```

Observed: the key sets were `pick → [title]`, `omit → [title, year]`, `extend → [title, year, authorId,
isbn]`. Details that catch people:

- `.partial()` makes every key optional but **still validates what is given**: `{ title: "" }` failed.
- `.partial()` accepts `{}`. An empty PATCH body therefore *passes*. If an empty update is a mistake in your
  API, add a rule for it (a refine on the number of keys).
- `z.strictObject(Create.shape)` rebuilds a strict version from the same fields, if the base is not
  strict.
- Deriving keeps one definition of each field's rules (`title` is non-empty everywhere).

Which fields should an update be *allowed* to change? Which should never be accepted from a client
(an id, a creation timestamp, an owner)? Decide this in the schema, not in the handler.

## 6. Zod with Express 5

The brief calls for a typed `validate({ body, params, query })` middleware. You write it. This section
gives you the facts you need.

### 6.1 `req.query` is read-only

I tried to write to it in an Express 5.3.0 handler:

```text
req.query = { page: 1 }
  → TypeError: Cannot set property query of #<IncomingMessage> which has only a getter
```

I also tried `req.query.extra = "mut"`. It did not throw, but the property **was not there** on the next
read, because the object is rebuilt each time it's accessed. So you can neither replace the parsed query
nor patch it in place.

### 6.2 What the raw inputs look like

All strings, never numbers. Observed:

- `?page=2` → `{ page: "2" }`.
- A **repeated key** `?status=a&status=b` → `{ status: ["a", "b"] }`, an array. A schema expecting one
  `z.enum` value will fail on it, which may be what you want.
- `?a[b]=1` → `{ "a[b]": "1" }`: no nesting by default.
- A request with a content type the JSON parser ignores (I sent `text/plain`) left `req.body` as
  `undefined`, so the schema got `undefined`, not `{}`. Remember that body parsing happens first.

### 6.3 Where do the parsed values go?

Your options (the brief names the first two):

| Option | Idea | Think about |
| --- | --- | --- |
| `res.locals` | Store parsed values on `res.locals` | It's untyped (`Record<string, any>`) unless you narrow it |
| A typed `req.valid` | Add a property of your own to the request | You must extend Express's `Request` type |
| Overwrite `req.body`/`req.params` | Possibly writable (I didn't test it) | `req.query` isn't, so one rule for all three inputs would be inconsistent |

I observed that parsing a query and reading the result from `res.locals` worked in a handler (values
came back coerced: `{ page: 3, status: "done" }`, with `page` defaulting to `1` when omitted). I didn't
build or test a typed middleware. That's the lab.

Design questions for your middleware:

- How do you make the handler's types follow from the schemas you passed in? What would generics over the
  `body`, `params` and `query` schemas look like?
- Does the middleware call `parse` (and let the error handler catch the throw) or `safeParse` and respond
  itself? I verified that an Express 5 handler that *throws* a `ZodError` is caught by a 4-argument error
  handler as a `ZodError` instance, but think about which fits your M05 handler.
- What happens when only some of `body`, `params`, `query` are given? What if a client sends the wrong
  content type?
- Can a route be written so that it forgets to validate? How would you make that hard?

## 7. From `ZodError` to your envelope

The shape of your 400 response is **fixed** by M05. What changes in M08 is where its `details` come from.
You write the mapping in your central handler. What you need to decide:

- Which of `issues`, `flattenError` or `treeifyError` best fits an array of field-level entries? `issues`
  already has `path` (an array that may contain numbers) and `message`; `flattenError` loses nesting.
- How will you turn a `path` like `["a", 1, "n"]` into whatever your envelope uses for a field name?
- A request can have errors in the body, the params and the query at once. Do you report all of them, and
  how does the client tell which part failed?
- Should Zod's default messages go to clients as they are ("Invalid input: expected number, received
  NaN"), or do you want your own wording (§3.4)?
- Which handler branch catches a `ZodError`, and where does it sit relative to your `AppError` branch and
  the Prisma branch from M07? What must an *unrecognised* error still become?

## 8. Zod and Prisma

Zod is the **request contract**: what a client may send. Prisma's generated types are the **persistence
contract**: what the database accepts. They are related but not the same, and raw `req.body` never goes
straight to Prisma.

### 8.1 Keeping them aligned with `satisfies` / assignment

On the M07 scratch client I wrote a create schema for the library `Book` and assigned its parsed output to
Prisma's unchecked create type:

```ts
const CreateBook = z.object({ title: z.string().min(1), year: z.number().int().optional(),
                              isbn: z.string(), authorId: z.number().int() });
const data: Prisma.BookUncheckedCreateInput = CreateBook.parse(input);   // compiles
```

Then I wrote a schema that forgot two required fields and assigned that:

```text
error TS2739: Type '{ title: string; }' is missing the following properties from type
'BookUncheckedCreateInput': isbn, authorId
```

That's what the brief means by keeping them aligned: when the database requires a field and your schema
doesn't produce it, the compiler tells you. The `satisfies Prisma.…CreateInput` form from M04/M07 checks
the same relationship: I ran `Good.parse(x) satisfies Prisma.BookUncheckedCreateInput` and it compiled, while
the same on the incomplete schema gave the identical TS2739 error. Which of Prisma's input types (`CreateInput` vs `UncheckedCreateInput`) matches
how you pass a foreign key?

### 8.2 What the alignment does not cover

- Types don't check **values**. A `title` of `""` is a `string` to both. Your Zod rules (`min(1)`) enforce it.
- A Zod schema can accept less than Prisma allows (good) or **more**, if the output type is wider, and
  the compiler only catches the second when types disagree.
- Responses matter too: use Zod to **shape** what you return and strip internal fields, so a database
  row is never serialised as-is.

## 9. Validating `process.env`

Environment variables are strings (or missing). Validate them **once**, at startup, and fail fast:

```ts
const Env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().min(1),
});
```

(Library-style example; yours lives in `config.ts` with your own variables.) Observed:

- `{ PORT: "abc" }` reported `PORT: ["…received NaN"]` and `DATABASE_URL: ["…received undefined"]` together,
  via `z.flattenError(err).fieldErrors`, which is the right shape for a startup message.
- `{ DATABASE_URL: "file:./dev.db", PORT: "8080" }` returned `PORT: 8080` as a **number**, with
  `NODE_ENV` defaulted.
- An **empty** `PORT=""` was rejected, because `.min(1)` on the coerced `0` caught it. Without the bounds
  it would have been `0`, so the coercion lesson from §2.5 applies here as well.

Questions to settle: what should the process do when validation fails (the message, the exit code)? Which
module is allowed to read `process.env` directly, and how do you stop others doing it?

## 10. Awareness only: Zod Mini and JSON Schema

You do not need either here.

- **Zod Mini** (`zod/mini`) is a smaller, function-based API aimed at bundle size: checks are passed in
  (`zm.string().check(zm.minLength(3))`). I ran one parse (a 2-character string failed). Zod's normal API
  is what this course uses.
- **`z.toJSONSchema(schema)`** exports a JSON Schema document. For the library create schema it produced
  a draft 2020-12 object with `required` and `additionalProperties: false`, and `year` as an integer with
  wide min/max bounds. It's how you'd feed schemas to API docs or other tools.

## 11. Thinking about Task API v3

Questions only. Answer them on paper before you code; they feed the write-up.

- For each endpoint, which of `body`, `params` and `query` need a schema, and what do the create, update,
  list-query and params schemas share? What is derived from what?
- What do the list endpoint's `page`, `pageSize`, `status` and `q` need so that `?page=`, `?page=0`,
  `?status=a&status=b` and `?pageSize=100000` all behave sensibly?
- Which fields should a create accept, and which must a client never be able to set?
- Which hand-written checks from v1/v2 exist today, and how will you **find every one** (the Verify step
  suggests grep) so none survives beside the Zod layer?
- How will you prove invalid input *never* reaches Prisma? What test or experiment shows it?
- What will `tsc --noEmit` show if a handler's input still comes from a hand-written interface?
- How will the 400 `details` for a body error, a params error and a query error look, and how will your
  Bruno or Supertest checks assert it?
- What does your `config.ts` do on a bad environment, and how will you demonstrate it?

## 12. Guided practice

Throwaway drills on the library domain in a scratch project, not your lab repo. Hints follow.

1. **Types vanish.** Write a function typed to take `{ title: string }`, call it with `JSON.parse('{"title":5}')`,
   and watch the type system say nothing. Then validate the same input with Zod.
2. **Formats and failures.** Parse a bad email, UUID and URL with the top-level helpers. Print `code`, `path`
   and `message` for each.
3. **Strip vs strict.** Parse an object with an extra key through `z.object` and `z.strictObject`, and
   compare the outputs.
4. **Optional, nullable, default.** Fill in the §2.4 table yourself by running each schema on `undefined`
   and `null`.
5. **Coercion.** Run `z.coerce.number()` on `""`, `null`, `true`, `"abc"` and `"0x10"`. Then add `.int().min(1)`
   and run them again. Also try `z.coerce.boolean()` on `"false"`.
6. **Formatters.** Parse a nested bad input and print `flattenError`, `treeifyError` and `prettifyError`.
   Find the formatter that loses the nested path.
7. **Refine and transform.** Write a `from <= to` rule with a `path`, then a trimming/lower-casing name
   schema and a `transform(...).pipe(...)`.
8. **Infer.** Derive create, update and query schemas from one base. Use `z.input` and `z.output` on a
   schema with a coercion and a default, and show with `tsc --noEmit` that they differ.
9. **Read-only query.** In a tiny Express 5 app, try to assign `req.query`, then read the parsed value from
   a place you choose. Hit it with `fetch`.
10. **Drift.** Assign a schema's output to a Prisma-style input type with a required field missing, and
    read the compiler error. Then validate an env object that fails in two places.

<details>
<summary>Hints (open after trying)</summary>

1. Use `unknown` for parsed JSON, and `safeParse` to narrow it.
2. Issues have `code`, `path` and `message`. The top-level helpers are `z.email()`, `z.uuid()`, `z.url()`.
3. One drops unknown keys, the other reports them.
4. `.optional()` and `.nullable()` are different questions.
5. `""`, `null` and `[]` all survive coercion to `0`. `"false"` is a non-empty string.
6. One of the three flattens one level only.
7. A refine only runs after the base schema passes. `trim()` runs before `min()`.
8. `z.infer` equals `z.output`. A coerce or default makes input and output differ.
9. Express 5's `req.query` has only a getter. Run `tsx` on the file.
10. Env values come in as strings. `z.flattenError(err).fieldErrors` lists each failing key.

</details>

## 13. Knowledge check

Answers are at the end for Q1-Q10 only. Q11-Q13 are things the brief expects you to explain, so they have
no key.

**Q1.** Why can't a TypeScript type on `req.body` protect you?
(a) It can, if `strict` is on (b) Types are erased at runtime (c) Express overwrites it
(d) Only for JSON bodies

**Q2.** `z.object({ a: z.string() }).parse({ a: "x", b: 1 })` returns:
(a) throws (b) `{ a: "x", b: 1 }` (c) `{ a: "x" }` (d) `{ a: "x", b: undefined }`

**Q3.** `z.strictObject` differs from `z.object` by:
(a) requiring all fields (b) rejecting unknown keys (c) trimming strings (d) coercing types

**Q4.** `z.coerce.number()` on `""` gives:
(a) a failure (b) `NaN` (c) `0` (d) `undefined`

**Q5.** `z.coerce.boolean()` on the string `"false"` gives:
(a) `false` (b) `true` (c) a failure (d) `null`

**Q6.** For a query schema with `page: z.coerce.number().default(1)`, the type of `page` in `z.output` is:
(a) `string | undefined` (b) `unknown` (c) `number` (d) `number | undefined`

**Q7.** In Express 5, which statement about `req.query` is true?
(a) You can reassign it (b) Assigning to it throws a `TypeError` (c) It's already parsed to numbers
(d) It's `undefined` without a parser

**Q8.** A `.refine` on an object runs:
(a) always (b) only if the object's base schema passed (c) before the base schema
(d) only when `strict`

**Q9.** Which formatter keeps nested paths as a tree?
(a) `z.flattenError` (b) `z.prettifyError` (c) `z.treeifyError` (d) `error.message`

**Q10.** Assigning a Zod output to a Prisma create type that needs a field your schema lacks:
(a) fails at runtime only (b) fails in `tsc` (c) is silently fixed (d) is always allowed

**Open questions** (no key):

- **Q11.** Why do you need runtime validation when you already have TypeScript?
- **Q12.** What is the difference between `z.input` and `z.output`, and which do handlers want?
- **Q13.** How would you stop invalid input reaching Prisma, and prove it?

<details>
<summary>Answers to Q1-Q10</summary>

Q1 b. Q2 c. Q3 b. Q4 c. Q5 b. Q6 c. Q7 b. Q8 b. Q9 c. Q10 b.

</details>

## 14. Common pitfalls and errors

| Symptom | Likely cause |
| --- | --- |
| Empty `?page=` becomes page 0 | `z.coerce.number()` coerces `""` to `0`: add `.int().min(1)` |
| `"false"` parsed as `true` | `z.coerce.boolean()`; use `z.stringbool()` |
| Unknown keys silently disappear | `z.object` strips them; use `z.strictObject` if you want an error |
| Nested error lost its path | `flattenError` is one level; use `treeifyError` or `issues` |
| Sending `error.message` to clients | It's a long JSON dump; build from `issues` |
| `TypeError … only a getter` | Assigned `req.query` in Express 5 |
| Schema gets `undefined` for the body | Parser didn't run for that content type, or ran after the route |
| Repeated query key fails an enum | Express gives an array for `?k=a&k=b` |
| PATCH `{}` is accepted | `.partial()` allows all-optional |
| Types say `string`, value is a number | Using `z.input` where you wanted `z.output` |
| Old tutorial doesn't compile or warns | Zod 3 API (`message:`, `.email()`, `.format()`) |
| Hand-written checks still there | A second layer beside Zod, not a replacement |

## 15. Further reading

- Zod's documentation (zod.dev): basics, string formats, error customization, error formatting,
  refinements, codecs/pipes and the Zod 4 migration guide.
- Express 5's migration notes, for the `req.query` change.
- Your M05 write-up for the envelope, and your M07 write-up for Prisma's types.

This was written from runs on Zod 4.6.7, Express 5.3.0, TypeScript 7.0.2 and Node 24.19 on Windows, plus
the documentation for the parts I did not run (Zod Mini's wider API, codecs, and any typed middleware).

## 16. Ready for the lab?

You're ready when you can, without notes:

- [ ] Explain why a TypeScript type is not input validation.
- [ ] Write schemas with objects, arrays, enums, unions, optional/nullable/default and coercion.
- [ ] Say what `z.coerce.number()` does to an empty string, and how you'd guard against it.
- [ ] Choose between `parse` and `safeParse`, and read a `ZodError`'s `issues`.
- [ ] Add a cross-field rule with a `path`, and a transform with a `pipe`.
- [ ] Derive create, update and query schemas, and explain `z.input` vs `z.output`.
- [ ] Explain what is wrong with assigning to `req.query` in Express 5 and name two ways round it.
- [ ] Say what your envelope's `details` needs from a `ZodError`.
- [ ] Say how you'd keep a schema and a Prisma type aligned, and validate env once at startup.

Then run `tasks.md` Build in order: schemas, the typed middleware, wiring it into every route and removing
the hand-written checks, the `ZodError` mapping, env validation, and the `tsc --noEmit` check. Finish with
the Definition of done in `brief.md` and your write-up.
