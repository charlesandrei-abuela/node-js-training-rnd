# M07 Learning Material — Prisma ORM & Migrations

> **Companion to `brief.md` and `tasks.md`.** The brief tells you *what* to deliver; this document
> teaches the *concepts* you need to get there. It deliberately does **not** contain the finished
> lab: you still translate your M06 schema into Prisma, create the migrations (including the
> hand-edited one), build the service layer, the list endpoint, the seed script and the error
> mapping, and write the add-a-column guide yourself. All examples here use a made-up **library**
> (authors, books, genres), not your Task schema. Read it, try the drills, then do the lab.

**Week 3 · Days 2-4 · ~8 hours**

## 0. How to use this material

| Section | Maps to Research bullet | Suggested time |
| --- | --- | --- |
| 1. What an ORM is | ORM trade-offs | 15 min |
| 2. Setup: Prisma 7 + SQLite | Setup (Scope) | 30 min |
| 3. The schema language | Schema language | 25 min |
| 4. Migrations | Migration commands; never edit; required columns | 40 min |
| 5. Prisma Client | Client fundamentals | 45 min |
| 6. Prisma error codes | Error codes | 15 min |
| 7. TypeScript with Prisma | TypeScript with Prisma | 20 min |
| 8. Seeding and Studio | Seeding, Studio | 10 min |
| 9. Concept only: Postgres, Mongo, Prisma 8 | Concept-only | 10 min |
| 10. Thinking about Task API v2 | Build | 10 min |
| 11. Guided practice | all | 40 min |
| 12. Knowledge check | all | 10 min |

That is about 4.5 hours of reading and practice, leaving around 3.5 for the lab. Skim what you know.

**Before the lab:** have your M05 write-up (the API and the central error handler) and your M06
write-up (the schema and ERD) at hand. You are translating the second into Prisma and plugging it
into the first.

**Learning outcomes.** After this module you can:

- Say what an ORM buys you, what it costs, and when to use raw SQL.
- Install and configure Prisma 7 with the SQLite driver adapter, keeping the `^7` pin.
- Write a Prisma schema with models, relations, indexes and `onDelete`.
- Create, hand-edit, apply and inspect migrations, and explain `migrate dev` vs `migrate deploy`.
- Query with the typed client: filter, sort, paginate, include, aggregate and use transactions.
- Recognise `P2002`, `P2025` and `P2003` and route them through an existing error handler.

**Verified on this toolchain.** Everything marked "observed" ran on **Prisma 7.10.1**
(`prisma`, `@prisma/client`, `@prisma/adapter-better-sqlite3`), `better-sqlite3`, TypeScript, `tsx`
and Node 24.19 on Windows, in a throwaway project outside this repo with a library schema. Not run, and
labelled as documentation where they appear: `migrate reset` (§4.6), Prisma Studio (§8), PostgreSQL,
MongoDB and Prisma 8 (§9). Versions move, so trust your own output.

---

## 1. What an ORM is

An **ORM** (object-relational mapper) lets you describe tables as models in code and query them with
method calls instead of hand-written SQL. Prisma is a "schema-first" one: you write `schema.prisma`,
and Prisma generates a typed client from it.

| You gain | You pay |
| --- | --- |
| Types that follow the schema, so typos fail at compile time | An abstraction between you and the SQL |
| Migrations generated from schema changes | A tool to learn, with its own limits |
| Less repetitive CRUD code | Generated queries you didn't write (check them with query logging, §5.9) |
| A single source of truth for the model | A generate step that can go stale (§2.5) |

**Drop to raw SQL** when the ORM can't express the query cleanly (complex reporting, window
functions), when you need a database feature it doesn't model, or when a generated query is slow and you
have a better one. The M06 skills are what let you judge this. An ORM doesn't remove the need to
understand SQL; it hides it until the day it matters.

## 2. Setup: Prisma 7 with SQLite

### 2.1 The version rule

Prisma is **always `@7`** in this program. On 29 October 2026 the registry's `latest` dist-tag for
`prisma` was `8.0.0-rc.28`, a release candidate. So an unversioned `npx prisma` or
`npm install prisma` picks the wrong major. The rules:

- Install with an explicit range: `npm install prisma@^7 @prisma/client@^7`, and keep both `^7` in
  `package.json`.
- Run one-off commands as `npx prisma@7 …`, never bare `npx prisma`.
- Prisma's own CLI will even *suggest* the wrong thing: after `migrate dev` it printed a box saying
  "Update available 7.10.1 -> 8.0.0-rc.28 … `npm i --save-dev prisma@latest`". Ignore it.

### 2.2 What to install

```bash
npm install prisma@^7 @prisma/client@^7 @prisma/adapter-better-sqlite3@^7 better-sqlite3 dotenv
npx prisma@7 init --datasource-provider sqlite
```

In my run the adapter package pulled in its own copy of `better-sqlite3` (12.11.1) next to the one I
installed at the top level (13.0.3). It worked, but check `npm ls better-sqlite3` if something native
misbehaves.

`better-sqlite3` is a **native module**. It loaded here, but npm also printed an `allow-scripts`
warning about install scripts for `prisma`, `better-sqlite3` and `@prisma/engines` not being approved.
If it fails on your machine, the architecture doc's fallback is `@prisma/adapter-libsql`, which I did
not run. Windows build tools (or Xcode tools, or build-essential) are the usual fix.

### 2.3 What `init` creates

Observed on 7.10.1:

- `prisma/schema.prisma`: a generator and a datasource.
- **`prisma7.config.ts`**: the Prisma config file. The brief says `prisma.config.ts` on versions
  before 7.10 and `prisma7.config.ts` from 7.10, and that matched. It holds the schema path, the
  migrations path and the datasource URL (read from `DATABASE_URL`).
- `.env` with `DATABASE_URL="file:./dev.db"`, and a `.gitignore` that excludes `.env` and
  `/generated/prisma`.
- **Agent skill folders.** `init` also wrote `.claude/skills/`, `.windsurf/skills/`, `.agents/skills/`
  and a `skills-lock.json`. I wasn't expecting that: look at `git status` after `init` and decide what
  belongs in your repo.

Env variables in `.env` are **not** loaded for you. The generated config imports `dotenv/config`, which
is why `dotenv` is in the install line.

### 2.4 The generator and the driver adapter

```prisma
generator client {
  provider = "prisma-client"
  output   = "../generated/prisma"
}
datasource db {
  provider = "sqlite"
}
```

The generated client lands in `generated/prisma`. It is TypeScript source in your project, but it is
**git-ignored**, which is why you must regenerate it (§2.5).

In Prisma 7 the client needs a **driver adapter**; it no longer connects by itself:

```ts
import { PrismaBetterSqlite3 } from "@prisma/adapter-better-sqlite3";
import { PrismaClient } from "./generated/prisma/client.ts";

const prisma = new PrismaClient({ adapter: new PrismaBetterSqlite3({ url: "file:./dev.db" }) });
```

Without it I got `PrismaClientInitializationError: PrismaClient was instantiated without any options.
A driver adapter is required…`, and with `{}` a `PrismaClientConstructorValidationError`.

The file extension on that import is a project decision: the generated client's own relative imports
used `.ts` by default (`export * as $Enums from './enums.ts'`), and adding `importFileExtension = "js"`
to the generator switched them to `.js`. This is the M04 import-extension tension again: match whatever
convention your project chose.

### 2.5 `generate` is a separate step

`prisma generate` builds the client from the schema. Run it **after install, after every schema change,
and in CI**.

- After my first `migrate dev`, the `generated/` folder **did not exist**. Migrating does not generate.
- Later I added a column through a migration without regenerating. At runtime a create using the new
  field failed with a `PrismaClientValidationError`, and `tsc` said `'isbn' does not exist in type
  'BookCreateInput'`. After `npx prisma@7 generate` both passed.

Stale client = confusing errors. When a model "doesn't have" a field you just added, generate first.

## 3. The schema language

```prisma
model Author {
  id    Int    @id @default(autoincrement())
  name  String @unique
  books Book[]
}

model Book {
  id        Int      @id @default(autoincrement())
  title     String
  year      Int?                                     // ? means optional (NULL allowed)
  authorId  Int
  author    Author   @relation(fields: [authorId], references: [id], onDelete: Restrict)
  genres    Genre[]                                  // implicit many-to-many
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([authorId])
}

model Genre {
  id    Int    @id @default(autoincrement())
  name  String @unique
  books Book[]
}
```

| Piece | Meaning |
| --- | --- |
| Scalar types | `String`, `Int`, `Boolean`, `DateTime`, `Float`, `Decimal`, `Json`, `BigInt`… |
| `?` / `[]` | Optional value / list of related records |
| `@id`, `@default(...)` | Primary key; default such as `autoincrement()`, `now()`, a literal |
| `@unique`, `@@unique([...])` | Uniqueness on one column or a combination |
| `@@index([...])` | A non-unique index |
| `@updatedAt` | Prisma sets it on every update (observed: it moved after an update) |
| `@relation(fields, references, onDelete)` | The foreign key side of a relation |

### 3.1 Relations

- **1:N.** The **many** side holds the foreign key field (`authorId`) and the `@relation`. The other
  side only has the list (`books Book[]`).
- **Implicit M:N.** Two models each with a list of the other (`Book.genres` and `Genre.books`) make
  Prisma create a hidden junction table. In the generated SQL it was `_BookToGenre`, with columns
  `A` and `B`, a unique index on the pair, and cascading foreign keys.
- An **explicit** junction model (your own model with two relations) is the alternative when the link
  needs its own columns. That's the choice your M06 `task_tags` design will inform.

### 3.2 `onDelete`

`Restrict`, `Cascade`, `SetNull`, `SetDefault`, `NoAction` mirror the M06 actions. In the migration SQL
the `Restrict` on `Book.authorId` became `ON DELETE RESTRICT ON UPDATE CASCADE`: `onUpdate` defaulted to
`Cascade` without being asked.

### 3.3 Things the schema does not capture

`@@index` names, `CHECK` constraints and `STRICT` tables are not expressible in the schema. Anything
beyond what the language models has to go into migration SQL by hand, which is one reason
`--create-only` (§4.4) exists. Compare what Prisma generated with your M06 DDL and note the gaps.

## 4. Migrations

A **migration** is a SQL file recording one schema change, kept in `prisma/migrations/`. The folder of
migrations is the history that can rebuild the database from nothing.

### 4.1 The commands

| Command | Use |
| --- | --- |
| `npx prisma@7 migrate dev --name x` | **Development.** Diffs the schema against the database, writes a new migration, applies it |
| `npx prisma@7 migrate dev --name x --create-only` | Writes the migration **without applying it**, so you can edit the SQL |
| `npx prisma@7 migrate status` | Lists migrations not yet applied |
| `npx prisma@7 migrate deploy` | **CI/production.** Applies pending migrations; never creates or resets |
| `npx prisma@7 migrate reset` | **Development only.** Drops the database, re-applies everything, runs the seed |
| `npx prisma@7 db push` | **Prototyping only.** Syncs the schema to the database with no migration file |

Observed: `migrate dev` created `prisma/migrations/20261029054104_init/migration.sql` and a
`migration_lock.toml`, and it created the `dev.db` file if it didn't exist. `migrate deploy` against a
brand-new database applied both migrations in order, and a second `deploy` said "No pending migrations
to apply". `db push` created a database from the schema with no migration folder involved.

**`migrate dev` vs `migrate deploy`**, in one line each: `dev` is for you, at your keyboard: it can
create migrations and may offer to reset the database. `deploy` is for pipelines: it only applies what
is already committed and never prompts or deletes. The write-up wants this in your own words, so don't
copy those lines.

### 4.2 Anatomy of `migration.sql`

For the library schema the first file contained plain SQL, each block labelled with a comment:

```sql
-- CreateTable
CREATE TABLE "Book" (
    "id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "title" TEXT NOT NULL,
    ...
    CONSTRAINT "Book_authorId_fkey" FOREIGN KEY ("authorId") REFERENCES "Author" ("id")
      ON DELETE RESTRICT ON UPDATE CASCADE
);
-- CreateIndex
CREATE INDEX "Book_authorId_idx" ON "Book"("authorId");
```

The applied migrations are recorded in a `_prisma_migrations` table in the database (its columns
include `migration_name` and `finished_at`). It is how Prisma knows what has run. Read the generated SQL
every time: it's your M06 skill, and it's where surprises show.

### 4.3 Never edit an applied migration

Prisma stores a checksum of each applied file. I appended a comment line to the first, already-applied
migration and ran `migrate dev`:

```text
The migration `20261029054104_init` was modified after it was applied.
We need to reset the SQLite database "dev.db" …
```

It refused to continue and wanted to wipe the database. Two details:

- `migrate status` **still said "Database schema is up to date!"** after the tamper. Only `migrate dev`
  caught it. Don't treat `status` as an integrity check.
- Removing the extra line made `migrate dev` say "Already in sync".

On a shared or production database a changed file means the history on disk and the history in the
database disagree. Fix mistakes with a **new** migration. Editing is only safe for a migration that
hasn't been applied anywhere yet.

### 4.4 `--create-only` and hand-editing

`--create-only` writes the SQL and stops. You may then edit it, and the next `migrate dev` applies it.
Typical reasons to edit:

- The change involves **existing data** (§4.5).
- You need SQL the schema can't express (§3.3), such as a `CHECK` or a data fix.
- You want to review what Prisma would do before it does it.

Your lab asks for one hand-edited migration. Choose a change where the generated SQL is wrong or
incomplete for a real reason, and write down what, and why `migrate dev` couldn't produce it.

### 4.5 Adding a required column to a table that has data

I added `isbn String` (required, no default) to `Book`, which held 5 rows, and ran `migrate dev`:

```text
⚠️ We found changes that cannot be executed:
  • Step 0 Added the required column `isbn` to the `Book` table without a default value.
    There are 5 rows in this table, it is not possible to execute this step.
```

It refuses, which is correct: existing rows would have nothing to put in the new column. Your options,
in principle:

1. Make the column **optional**, if "no value" is a legitimate state.
2. Give the column a **default** in the schema.
3. Use `--create-only` and edit the SQL so existing rows receive a computed value as the table is
   rebuilt. (On SQLite, Prisma's generated SQL for this change was a "RedefineTables" block: create
   `new_Book`, copy rows across, drop the old table, rename. What the copy step supplies for the new
   column is the part you control.)
4. Add the column as optional, backfill, then tighten it in a later migration.

An empty development database hides this problem and a production one doesn't. The lab write-up asks for
your add-a-column guide, so work through one of these on your own data and record the steps.

### 4.6 Reset (not run here)

`migrate reset` drops the database, replays all migrations and runs the seed. It is how the Definition
of done's "rebuilds the database from scratch, every time" is proved. I could **not** run it, and the
reason is worth knowing: when I tried, the Prisma CLI detected that it was being driven by an AI coding
agent and refused, printing that the command is dangerous and needs explicit user consent. I did not
work around it. So this section is from documentation, plus that observation. In your own terminal it
asks for confirmation as normal. Its safe-by-design partner is that `migrate reset` is for development
databases only.

### 4.7 Team conflicts

Two branches that each add a migration produce two new folders. Because migrations are ordered by their
timestamped names and each assumes the schema left by the one before, merging both can conflict, either
in `schema.prisma` or in the order of the SQL. The usual remedy is to rebase one branch, delete its
*unapplied* local migration, merge the schema changes, and generate a fresh migration on top. I didn't
simulate a team conflict, so this is the documented approach, not an observed one.

## 5. Prisma Client

All examples ran on the library schema.

### 5.1 One client

Create **one** `PrismaClient` for the process and export it (`db.ts`), instead of one per request. Each
client has its own connection handling.

### 5.2 CRUD

```ts
const ada = await prisma.author.create({ data: { name: "Ada" } });          // returns the row
await prisma.author.createMany({ data: [{ name: "Bo" }, { name: "Cy" }] });  // { count: 2 }
await prisma.book.findUnique({ where: { id: 1 } });          // by unique field; null if absent
await prisma.book.findUniqueOrThrow({ where: { id: 1 } });   // throws P2025 if absent
await prisma.book.findFirst({ where: { title: { contains: "A" } } });
await prisma.book.findMany({ where: { authorId: ada.id } });
await prisma.book.update({ where: { id: 1 }, data: { title: "New" } });
await prisma.genre.upsert({ where: { name: "sci" }, update: {}, create: { name: "sci" } });
await prisma.book.delete({ where: { id: 1 } });
```

Observed: `findUnique` for a missing id returned `null`; `findUniqueOrThrow` threw `P2025`. `update` and
`delete` on a missing row also threw `P2025`. `findUnique` only accepts unique fields.

### 5.3 Filtering and sorting

```ts
prisma.book.findMany({
  where: {
    AND: [{ year: { gte: 2000 } }, { NOT: { title: "D1" } }],
    OR:  [{ title: { in: ["A2", "D2"] } }],
  },
  orderBy: [{ year: "desc" }, { id: "asc" }],
});
```

Operators: `equals`, `not`, `in`, `notIn`, `lt`, `lte`, `gt`, `gte`, `contains`, `startsWith`,
`endsWith`, plus `AND`/`OR`/`NOT`. Observed on SQLite: `contains: "a"` matched `A1`, `A2`, `A3`, so
**`contains` was case-insensitive**. Sorting `year` descending put the book with a `NULL` year **last**.

### 5.4 Pagination

```ts
prisma.book.findMany({ orderBy: { id: "asc" }, skip: 2, take: 2 });   // rows 3-4
```

`skip`/`take` is `OFFSET`/`LIMIT` (the logged SQL ended `LIMIT ? OFFSET ?`), with the same M06
caveats: always order, break ties with a unique column, and deep pages cost more. To return a total,
you need a separate `count` with the same `where`.

### 5.5 `select` vs `include`

`select` returns **only** the fields you name; `include` returns **all scalar fields plus** the listed
relations. Observed keys: `include: { author: true }` gave `id, title, year, authorId, createdAt,
updatedAt, author`; `select: { title: true }` gave just `title`. You can't use both at the top level
of one query, but `select` can nest relations.

### 5.6 Nested writes and relations

```ts
await prisma.author.create({
  data: { name: "Di", books: { create: [{ title: "D1", year: 2001 }, { title: "D2" }] } },
  include: { books: { select: { title: true } } },
});
await prisma.book.update({
  where: { id: 1 },
  data: { genres: { connectOrCreate: { where: { name: "hist" }, create: { name: "hist" } },
                    connect: { name: "sci" } } },
});
```

A nested write runs as **one operation**. Use `create`, `connect`, `connectOrCreate`, `set`, `disconnect`
as the relation requires.

### 5.7 Aggregates

```ts
await prisma.book.count({ where: { year: { not: null } } });
await prisma.book.groupBy({ by: ["authorId"], _count: { _all: true },
                            having: { authorId: { _count: { gt: 1 } } } });
```

Observed: `groupBy` with `having` returned only authors with more than one book, as `{ _count: {
_all: 3 }, authorId: 1 }`. This is M06's `GROUP BY`/`HAVING` in object form.

### 5.8 Transactions

```ts
await prisma.$transaction([ prisma.author.create(...), prisma.author.create(...) ]);   // batch

await prisma.$transaction(async (tx) => {                                              // interactive
  await tx.author.create({ data: { name: "TxB" } });
  throw new Error("boom");
});
```

Observed: when the second create in a batch violated `@unique`, the first was **rolled back**; when an
interactive callback threw, its writes were rolled back too. An interactive transaction that ran longer
than its `timeout` option (I set 50 ms and slept 300 ms) failed with `P2028`. Inside the callback you
must use `tx`, not `prisma`, or the work escapes the transaction.

### 5.9 Raw SQL and logging

```ts
const year = 2000;
await prisma.$queryRaw`select count(*) as n from Book where year > ${year}`;   // parameterised
```

- The **tagged template** sends `${year}` as a parameter. Observed with the M06 injection string
  `x' or '1'='1` interpolated: it returned **0 rows**.
- `$queryRawUnsafe` takes a plain string, and when I built it by concatenating that same input it
  returned **all 4 rows**. It is the M06 injection, in Prisma. Don't concatenate into it.
- **BigInt.** `count(*)` came back as a JavaScript `bigint`, so `JSON.stringify` threw `Do not know how
  to serialize a BigInt`. Convert with `Number(...)` before returning it in a response.

Query logging: `new PrismaClient({ adapter, log: [{ emit: "event", level: "query" }] })` then
`prisma.$on("query", e => console.log(e.query))`. It logged 53 SQL statements for the run, and showing
generated SQL is how you check what an ORM call really does.

## 6. Prisma error codes

Database failures arrive as `PrismaClientKnownRequestError` with a `code`. Observed with enforcement on:

| Code | Meaning | Triggered by |
| --- | --- | --- |
| `P2002` | Unique constraint failed | Creating a second author with the same `name` |
| `P2003` | Foreign key constraint failed | A book with `authorId` 999; deleting an author whose books are restricted |
| `P2025` | Record required but not found | `update`/`delete` of a missing id; any `…OrThrow` miss |

The error's `meta` differs per code. `P2002` carried the model name and a `driverAdapterError` whose
cause named the constraint fields (`["name"]`); `P2025` carried `modelName` and `operation`; `P2003`
carried `modelName` and a `driverAdapterError` of kind `ForeignKeyConstraintViolation`. The `message`
property also contained a code excerpt, so don't send it to clients. Check `err instanceof
Prisma.PrismaClientKnownRequestError` and then switch on `code`.

Other classes you'll see: `PrismaClientValidationError` (a query that doesn't match the generated types,
for example a stale client) and `PrismaClientInitializationError`.

Your job in the lab is the mapping from these to HTTP statuses and to the M05 envelope, through the
handler you already have. Questions to settle first: what is the right status for a foreign-key
failure on create vs on delete? Should the client ever see the constraint name? What must a Prisma error
you *don't* recognise become?

## 7. TypeScript with Prisma

Everything below type-checked with `tsc` (exit 0) once the client had been regenerated.

```ts
import { Prisma } from "./generated/prisma/client.ts";

const data: Prisma.BookCreateInput = { title: "t", isbn: "i", author: { connect: { id: 1 } } };
const where: Prisma.BookWhereInput = { year: { gte: 2000 }, title: { contains: "a" } };

const sel = { title: true, author: { select: { name: true } } } satisfies Prisma.BookSelect;
type Picked = Prisma.BookGetPayload<{ select: typeof sel }>;          // { title: string; author: { name: string } }
type WithAuthor = Prisma.BookGetPayload<{ include: { author: true } }>;
```

- **Return types follow `select`/`include`**, so a query selecting two fields has a type with two fields.
- `satisfies Prisma.BookSelect` checks the object against the allowed shape **without widening it**, so
  `typeof sel` stays specific. That is the same `satisfies` from M04.
- `Prisma.validator` is documented in older material, but in 7.10.1 `"validator" in Prisma` was
  `false`. Use `satisfies`.
- Prisma's types describe the **database** side. They are not request validation: that is Zod's job
  in M08.

## 8. Seeding and Prisma Studio

**Seed.** The config file takes a seed command, `migrations: { seed: "tsx seed.ts" }`, and
`npx prisma@7 db seed` runs it. Observed: it printed "Running seed command `tsx seed.ts` …" and ran the
script. (My first attempt failed because of a typo in the script, which Prisma reported as the command
failing.) `migrate reset` is documented to run the seed too, which I couldn't observe (§4.6).

Make a seed **idempotent** where you can (`upsert`) and decide what it does about existing data, because
"rebuild from scratch, every time" is the acceptance test. The brief also wants it behind an explicit
`npm run db:seed`.

**Prisma Studio** is a browser UI over your data (`npx prisma@7 studio`). `prisma --version` listed
Studio 0.33.0, but I did not launch it, so treat this as documentation.

## 9. Concept only: PostgreSQL, MongoDB and Prisma 8

No lab here; know the shape of the answer. All of this is from documentation, none run.

- **PostgreSQL.** Change the datasource `provider`, swap the adapter for `@prisma/adapter-pg`, and set
  up connection pooling since many app instances share a server. You get richer types (native enums,
  arrays, `jsonb`), real concurrent writers and stricter typing, and migrations are regenerated for the
  new SQL dialect.
- **MongoDB.** A document model: nested documents instead of joins and foreign keys, flexible shape
  instead of a rigid schema. Relationships are embedded or referenced by id. Joins and transactions work
  differently.
- **Prisma 8.** The shape of the answer to "what does Prisma 8 change?", as far as this program knows:
  - It was a release candidate when I checked (`8.0.0-rc.28`), yet already the registry's `latest`
    tag, so an unpinned install lands on it. That I observed.
  - Per the brief and architecture doc, its CLI does **not** read `schema.prisma` for this stack, and
    its SQLite support is still experimental.
  - So the program keeps you on 7 and uses `npx prisma@7`, `^7` pins and `/v7/` documentation URLs.
  - I did not install or run 8, so I can't list its other changes. For the write-up, be able to say
    what changes for *you* (the config and schema story) and why you're pinned.

## 10. Thinking about Task API v2

Questions only. Answer them on paper before you code; they feed the write-up.

- Which parts of your M06 schema translate directly, and which need decisions (types, defaults, `STRICT`
  or `CHECK`, the `task_tags` junction as implicit vs explicit)?
- What will your second migration add, and which of the §4.5 strategies applies if the table already has
  rows? What will you hand-edit with `--create-only`, and why couldn't `migrate dev` generate it?
- How will the service layer sit between the routes and Prisma, and what should it return so the
  handlers don't know Prisma exists?
- What shape does the list endpoint's `{ data, meta }` need, and how do `status`, `q`, sorting and
  `page`/`pageSize` become a `where`, an `orderBy`, `skip` and `take`?
- Which Prisma errors does your existing handler need a new branch for, and what stays in `AppError`?
- What proves "rebuild from scratch, every time", and when will you actually run it?
- Your M05 Bruno collection must still be green against v2. Which of its requests could Prisma change
  (status codes, error bodies, list shape, ordering), and how will you find out which one broke?
- Where does `prisma generate` happen in your scripts and in CI?

## 11. Guided practice

Throwaway drills on the library schema in a scratch project, not your lab repo. Hints follow.

1. **Set up.** Install Prisma 7 (with the `^7` range), the SQLite adapter and `better-sqlite3`; run
   `npx prisma@7 init`; check `git status` for what it added.
2. **First migration.** Write `Author`, `Book` and `Genre`, run `migrate dev --name init`, open the
   `migration.sql` and match each statement to a schema line.
3. **Stale client.** Add an optional column, migrate, and call the new field before and after
   `generate`. Read both failures.
4. **A required column.** Insert rows, then add a required column with no default. Read the refusal and
   resolve it one way from §4.5.
5. **Tamper.** Change an applied migration file, run `migrate dev` and `migrate status`, then undo it.
6. **Deploy.** Point `DATABASE_URL` at a new file and run `migrate deploy` twice.
7. **Queries.** Write one query each for: filtering with `AND`/`OR`, sorting plus `skip`/`take`, a
   `select` with a nested relation, and a `groupBy` with `having`.
8. **Errors.** Trigger `P2002`, `P2003` and `P2025` on purpose and print `code` and `meta`.
9. **Transactions.** Make a batch and an interactive transaction fail halfway and check what remains.
10. **Raw.** Run a `$queryRaw` that returns a count and make it JSON-safe. Then interpolate an injection
    string into a tagged query and into `$queryRawUnsafe`, and compare.

<details>
<summary>Hints (open after trying)</summary>

1. `init` may write more than a schema and a config. Keep only what you want.
2. Foreign key actions and the hidden `_BookToGenre` table both appear in the SQL.
3. A stale client fails at runtime with a validation error and at compile time in `tsc`.
4. Options: optional column, a default, or `--create-only` plus editing the SQL.
5. `migrate dev` is the command that notices; remove your edit to make it pass.
6. The second run should report nothing to apply.
7. `skip`/`take` need an `orderBy`. `groupBy` takes `by`, an aggregate and `having`.
8. Use a duplicate unique value, a non-existent foreign key, and an update of an id that doesn't exist.
9. In an interactive transaction, use `tx`, not the outer client.
10. `count(*)` is a `bigint`. The tagged template binds the value.

</details>

## 12. Knowledge check

Answers are at the end for Q1-Q10 only. Q11-Q13 are things you must explain unaided, so they're left
without a key.

**Q1.** Which command applies already-committed migrations in CI or production?
(a) `migrate dev` (b) `migrate deploy` (c) `migrate reset` (d) `db push`

**Q2.** Adding a required column with no default to a table that has rows, using `migrate dev`:
(a) fills `NULL` (b) is refused (c) deletes the rows (d) uses an empty string

**Q3.** After `migrate dev` changes the schema, the generated client:
(a) is always regenerated automatically (b) may be stale until you run `generate` (c) is not needed
(d) is regenerated only in CI

**Q4.** You edit a migration that has already been applied locally. `migrate dev`:
(a) ignores it (b) detects the change and asks to reset (c) rewrites it (d) applies it again

**Q5.** `prisma.book.findUnique({ where: { id: 99999 } })` with no such row returns:
(a) throws `P2025` (b) `null` (c) `undefined` (d) `[]`

**Q6.** An `update` of a record that doesn't exist throws:
(a) `P2002` (b) `P2003` (c) `P2025` (d) nothing

**Q7.** `$queryRaw` of `count(*)` on SQLite returned the value as a:
(a) `number` (b) `string` (c) `bigint` (d) `Decimal`

**Q8.** Which is injection-safe?
(a) `` $queryRaw`… ${name}` `` (b) `$queryRawUnsafe("… '" + name + "'")` (c) both (d) neither

**Q9.** `select` vs `include`:
(a) identical (b) `select` returns only named fields; `include` adds relations to all scalars
(c) `include` returns less (d) `select` only works on relations

**Q10.** Constructing `new PrismaClient()` in Prisma 7 with no adapter:
(a) uses SQLite by default (b) throws (c) reads `DATABASE_URL` (d) works but warns

**Open questions** (no key):

- **Q11.** Explain `migrate dev` vs `migrate deploy`.
- **Q12.** Why must you never edit an applied migration, and what do you do instead?
- **Q13.** How would you add a required column to a table that already has data?

<details>
<summary>Answers to Q1-Q10</summary>

Q1 b. Q2 b. Q3 b. Q4 b. Q5 b. Q6 c. Q7 c. Q8 a. Q9 b. Q10 b.

</details>

## 13. Common pitfalls and errors

| Symptom | Likely cause |
| --- | --- |
| Model "doesn't have" a field you added | Stale generated client: run `generate` |
| `migrate dev` refuses a column | Required column, no default, rows exist |
| "migration was modified after it was applied" | You edited an applied file |
| `status` says up to date after tampering | `status` doesn't re-check content; `migrate dev` does |
| `A driver adapter is required` | `PrismaClient` built without `adapter` |
| Wrong Prisma major | Bare `npx prisma` or unpinned install picked up 8 |
| `Do not know how to serialize a BigInt` | A raw `count` result in a JSON response |
| `P2003` on a delete | A child row still references it (or `Restrict`) |
| Env var not found | `.env` isn't loaded unless the config imports `dotenv/config` |
| Stray `.claude/` / `.agents/` folders | `prisma init` wrote agent skill files |
| `migrate reset` refused when run through an AI agent | The CLI guards destructive commands; run it yourself |
| Injection through `$queryRawUnsafe` | Concatenated input; use the tagged template |

## 14. Further reading

- The Prisma 7 documentation (use `/v7/` URLs, as the architecture doc says): schema reference,
  migrate, client API and error codes.
- The Prisma changelog for 7.10 (config file naming).
- Your M06 write-up and ERD, which this module builds on.

This was written from runs on Prisma 7.10.1, TypeScript, `tsx` and Node 24.19 on Windows, plus the
documentation for the parts I couldn't run (`migrate reset`, Studio, team conflicts, PostgreSQL,
MongoDB, Prisma 8, the libsql fallback).

## 15. Ready for the lab?

You're ready when you can, without notes:

- [ ] Explain what an ORM costs and when raw SQL is the better choice.
- [ ] Install Prisma 7 pinned to `^7` and run every command as `npx prisma@7`.
- [ ] Write a schema with a 1:N and an M:N relation, an index and an `onDelete`.
- [ ] Say what each migration command is for and explain `migrate dev` vs `migrate deploy`.
- [ ] Say why an applied migration is never edited, and how to add a required column to a populated table.
- [ ] Write the common queries: filter, sort, paginate, `select`/`include`, a nested write, `groupBy`.
- [ ] Name `P2002`, `P2025` and `P2003`, and say what status each maps to in your handler.
- [ ] Know when to run `prisma generate`.
- [ ] Say what you'll compare to prove the M05 Bruno collection is still green against v2.
- [ ] Give the short answers for the concept-only topics (PostgreSQL, MongoDB, Prisma 8).

Then run `tasks.md` Build in order: translate the schema, create the initial migration, add a column,
hand-edit one migration, build the service layer, implement the list endpoint, write the seed script
and map the Prisma errors. Finish with the Definition of done in `brief.md` and your write-up.
