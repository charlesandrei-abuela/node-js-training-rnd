# M08 Write-Up — Zod Validation & Type Inference (Task API v3)

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

For M08 I built the **learning material** that supports the stage, not Task API v3 itself:
`modules/m08-zod-validation/learning-material.md`. It is a companion to `brief.md` and `tasks.md` and
teaches the concepts a trainee needs before replacing the hand-written validation with Zod. It follows
the M01-M07 shape and is 642 lines:

- **Why runtime validation:** types are erased, and bodies, queries, params and env are untrusted.
- **Zod 4 basics:** primitives, the top-level `z.email()`/`z.uuid()`/`z.url()`, `z.object` vs
  `z.strictObject`, arrays, enums, unions and discriminated unions, optional/nullable/default, and
  `z.coerce` with its traps.
- **Parsing and errors:** `parse` vs `safeParse`, what a `ZodError` holds, the three formatters
  (`flattenError`, `treeifyError`, `prettifyError`) and the unified `error` parameter.
- **Refinements and transforms:** `.refine`, cross-field rules with a `path`, `.transform` and `.pipe`.
- **Type inference:** `z.infer`, `z.input`, `z.output`, and deriving create, update and query schemas
  with `pick`, `omit`, `partial` and `extend`.
- **Zod with Express 5:** the read-only `req.query`, what raw query and body inputs look like, and the
  options for where to put parsed values, as design questions.
- **Envelope, Prisma and env:** what a `ZodError` offers for the M05 `details` array, keeping a schema and
  a Prisma type aligned, and validating `process.env` once at startup.
- **Awareness only:** Zod Mini and `z.toJSONSchema`.
- **Exercises:** 10 sandbox drills and a 13-question knowledge check. Q1-Q10 have an answer key. Q11-Q13
  are "explain unaided" items and have none. The drill hints are collapsed.

I did **not** write the Task schemas, the typed `validate` middleware, the `ZodError` mapping into the
envelope or `config.ts`, and I did not remove any hand-written checks. So this write-up has no PR,
`tsc --noEmit` proof of `z.infer` handlers, grep result or 400 response to show. The M05 API, the M07
Prisma types and the envelope don't exist in this repo, so the material uses the made-up library.

I produced it with the Nexus E→P→A→V cycle: `/evaluate`, `/plan`, `/apply`, then `/validate`.

## Why it's built this way (key decisions)

- **A separate file, not edits to the brief.** The program is build-to-teach and `brief.md` has no
  lesson or answers, so the lesson lives in its own file.
- **Concepts without the lab answers.** The Express section shows the problem (a read-only `req.query`)
  and the options, but writes no middleware. The envelope section lists what a mapping must decide, and
  doesn't write it.
- **Run, not remembered.** I installed Zod 4.6.7 with Express 5.3.0 and TypeScript 7.0.2 in a scratch
  project outside the repo and ran each claim. That showed things worth warning about:
  - `z.coerce.number()` turns `""`, `null`, `true` and `[]` into `0` or `1`.
  - `z.coerce.boolean()` turns the string `"false"` into `true`.
  - `z.flattenError` is one level deep and lost a nested path.
  - Assigning to `req.query` throws a `TypeError`, and mutating it silently doesn't stick.
  - The Zod 3 style (`z.string().email()`, `{ message }`, `error.format()`) still ran on 4.6.7.
- **Alignment proved with the compiler.** I assigned a schema's output to a Prisma input type from the M07
  scratch client. A schema missing required fields gave TS2739, both with assignment and with `satisfies`.
- **Structure follows `tasks.md`.** The 10 Research bullets map to sections, and `/validate` cross-checked
  every Setup, Build, Verify and Write-up item, including the branch → PR → merge habit this time. The
  time table sums to 230 minutes (about 3.8 h), leaving about 2.2 h of the 6 for the lab.
- **Left `tasks.md` alone,** matching M01-M07.

## How to build it (teach it to the next trainee)

1. **Evaluate.** Run `/evaluate <module>`. Query the graph and read the brief, tasks, write-up
   template and arch-doc rows. Note what the module forbids answering (the middleware and the mapping).
2. **Plan.** Run `/plan`. Check the registry for the version and decide up front which behaviours must
   be run, especially coercion and error shapes.
3. **Apply.** Build a throwaway project outside the repo, run every schema and error shape you plan to
   describe, and write the file from the output. Reuse the earlier library domain.
4. **Validate.** Re-run any claim you only inferred, check the answer key, and cross-check the material
   against every `tasks.md` checklist item.
5. **Fill the write-up** last, from what the cycle actually produced, and say what was not built.

Reasoning: validation libraries have friendly defaults with sharp edges, such as coercion, so a run beats
memory. Checking every checklist item caught gaps in earlier modules that a read-through had missed.

## Concepts worth explaining

**Types vanish; schemas don't.** A TypeScript annotation on `req.body` is erased at compile time, so it
validates nothing. A Zod schema runs at runtime and also produces the type through `z.infer`. So the check
and the type come from one declaration and can't drift apart, which a hand-written `interface` plus
`if (!body.title)` checks can.

**`z.input` vs `z.output`.** `z.input` is what you may pass in, and `z.output` (the same as `z.infer`) is
what you get after parsing. They differ when a schema coerces, defaults or transforms. For
`page: z.coerce.number().default(1)`, the input may be a string or missing and the output is always a
number. A handler runs after parsing, so it wants the output type.

## What tripped me up

- **Coercion is not validation.** An empty `?page=` becomes `0` and `"false"` becomes `true`. The
  constraints (`.int().min(1)`) are what make the schema reject them.
- **A mutation that does nothing.** Setting a property on `req.query` didn't throw, but the property was
  gone on the next read, which is more confusing than the `TypeError` from reassigning it.
- **Formatters aren't interchangeable.** `flattenError` quietly dropped a nested path, and none of the
  three gives the M05 envelope.
- **A claim I hadn't tested.** I wrote that `req.body` and `req.params` were writable, then reworded it
  to "possibly writable" because I hadn't run it. The `satisfies` claim was caught the same way.
- **Unverified pieces.** I didn't build the typed middleware, and I ran only one Zod Mini parse. Those
  are labelled in the material.

## Checkpoint evidence

- **Learning material:** `modules/m08-zod-validation/learning-material.md`
  (642 lines, 17 sections).
- **Exercises:** 10 guided drills (§12) and a 13-question knowledge check (§13).
- **Validation result:** all 10 Research bullets, the Build, Verify and Write-up items, and the Setup
  items (including the branch → PR → merge line) were covered. Two issues were fixed (the `satisfies`
  claim and the untested writable-body claim). Behaviour was run on Zod 4.6.7, Express 5.3.0 and
  TypeScript 7.0.2.
- **Not applicable here:** v3 merged by PR, `tsc --noEmit` proving handlers use `z.infer`, no manual
  checks remaining, invalid input never reaching Prisma, and a 400 with the M05 `details` shape. Those
  belong to the trainee's lab.

## What I'd do differently

- Build a small typed `validate` middleware in the scratch project, so §6 isn't only design questions.
- Run drill 1 ("types vanish") so the opening example is observed.
- Test whether `req.body` and `req.params` can be reassigned, and replace the "possibly writable" note.
