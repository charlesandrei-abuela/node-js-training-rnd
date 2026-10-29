# M06 Learning Material — SQL Fundamentals with SQLite

> **Companion to `brief.md` and `tasks.md`.** The brief tells you *what* to deliver; this document
> teaches the *concepts* you need to get there. It deliberately does **not** contain the finished
> lab: you still design the `users`/`tasks`/`tags`/`task_tags` schema, write its DDL and seed, write
> your own 20+ graded queries, build the injection demo and its fix, and draw the ERD. All examples
> here use a made-up **library** (authors, books, members, loans, genres) so that the Task design
> stays yours. Read it, try the drills, then do the lab.

**Week 3 · Days 1-2 · ~6 hours**

## 0. How to use this material

| Section | Maps to Research bullet | Suggested time |
| --- | --- | --- |
| 1. The relational model | Relational model | 15 min |
| 2. SQLite specifics | SQLite specifics | 20 min |
| 3. DDL and constraints | DDL | 25 min |
| 4. DML and pagination | DML | 25 min |
| 5. Aggregates, joins, subqueries | Aggregates, joins, subqueries | 30 min |
| 6. Modelling relationships | 1:1, 1:N, M:N, normalisation | 20 min |
| 7. Indexes and `EXPLAIN QUERY PLAN` | Indexes | 20 min |
| 8. Transactions | Transactions/ACID | 15 min |
| 9. SQL injection | Injection and parameters | 20 min |
| 10. Mermaid ERD | ERD in Mermaid | 10 min |
| 11. Thinking about your schema | Build | 10 min |
| 12. Guided practice | all | 30 min |
| 13. Knowledge check | all | 10 min |

That is about 4 hours of reading and practice, leaving around 2 hours for the lab. Two hours is
tight for 20+ queries, so skim what you already know and reach the keyboard early.

**Before you read:** install the `sqlite3` CLI or DB Browser for SQLite (the `tasks.md` Setup step)
and have your M05 write-up on hand, since this schema replaces its in-memory store. Everything below is
meant to be typed into one of the SQLite tools.

**Learning outcomes.** After this module you can:

- Explain primary vs foreign keys and model 1:1, 1:N and M:N relationships.
- Write DDL with sensible constraints, and turn on foreign-key enforcement in SQLite.
- Write filtering, sorting, pagination, join, aggregate and subquery queries.
- Read `EXPLAIN QUERY PLAN` and say what an index is for.
- Use an explicit transaction.
- Show how string concatenation lets SQL injection in, and how parameters stop it.
- Document a schema as a Mermaid ERD.

**Verified on this toolchain.** There is no `sqlite3` CLI on the machine this was written on. Every
SQL statement below was run through Node 24.19's built-in `node:sqlite` module, which reported
**SQLite 3.53.3**, against throwaway in-memory databases. Your CLI or DB Browser may bundle a
different version, and where a feature depends on the version (`STRICT`, `RETURNING`,
`ALTER … DROP COLUMN`) it is flagged. One difference matters a lot and is in §2.3. If your output
differs from what is shown, trust your own and work out why.

---

## 1. The relational model

A **relational database** stores data in **tables**. A table has named **columns** (the shape) and
**rows** (the records). Each row represents one thing: one book, one member.

- A **primary key** (PK) is a column, or set of columns, that identifies a row uniquely and is never
  `NULL` in a well-formed table. `books.id` names one book.
- A **foreign key** (FK) is a column holding another table's primary key, which is how rows point at
  each other. `books.author_id` holds an `authors.id`.
- A FK is a *promise*: "this value exists over there". The database can enforce it (§2.3, §3.3).

```
authors                    books
+----+------+              +----+-------+-----------+
| id | name |              | id | title | author_id |
+----+------+              +----+-------+-----------+
|  1 | Ada  |  <---------  |  1 | A1    |     1     |
|  2 | Bo   |  <---------  |  3 | B1    |     2     |
+----+------+              +----+-------+-----------+
```

The point of splitting data over tables is to store each fact **once**. Change an author's name in
one row and every book sees it. Section 6 covers how to split well.

**Think about:** what would go wrong if each `books` row stored the author's name instead of an id?

## 2. SQLite specifics

### 2.1 One file, no server

A SQLite database is a single file (or `:memory:` for a throwaway one). There is no server process
to install or start; the `sqlite3` CLI and your later code open the file directly. This is why the
course uses it: zero setup, and the SQL you learn carries over to PostgreSQL.

### 2.2 Dynamic typing and type affinity

Most databases enforce a column's type. SQLite is looser: a column has a **type affinity** (a
preference), and a value carries its own type. Ran in `node:sqlite`:

```sql
create table a(x integer, y text, z real, w);       -- w has no declared type
insert into a values ('42', 42, '3.5', '7');
select typeof(x), typeof(y), typeof(z), typeof(w) from a;
-- integer | text | real | text
```

The strings `'42'` and `'3.5'` were converted because they look like numbers and the column prefers
numbers. Now the surprise:

```sql
insert into a(x) values ('abc');      -- succeeds
select x, typeof(x) from a where x = 'abc';   -- abc | text
```

An `integer` column happily stored the text `'abc'`, because it cannot convert it and does not
refuse. The declared type is a hint, not a rule.

**`STRICT` tables** (SQLite 3.37+) enforce the type:

```sql
create table s(x integer) strict;
insert into s values ('abc');   -- Error: cannot store TEXT value in INTEGER column s.x
insert into s values ('12');    -- OK: stored as the integer 12
```

Even `STRICT` still converts a clean `'12'`. Whether your CLI is new enough is something to check
with `select sqlite_version();`. If you don't use `STRICT`, use `CHECK` constraints (§3.2) when a
column's type matters.

### 2.3 `PRAGMA foreign_keys` — read this one twice

SQLite parses `REFERENCES` clauses, but by **documented default** it does not enforce them unless
you turn enforcement on, **per connection**:

```sql
pragma foreign_keys;        -- 0 or 1
pragma foreign_keys = on;
```

I could not run the `sqlite3` CLI here, so I cannot show you its default. What I did see:

- `node:sqlite` **enabled** foreign keys by default (`pragma foreign_keys` returned 1). Passing
  `{ enableForeignKeyConstraints: false }` gave 0, which is what SQLite's documentation says is the
  raw default.
- With enforcement off, inserting a book with `author_id = 999` and no such author **succeeded**,
  leaving an orphan row.
- `pragma foreign_keys = on` works as a statement but is a **silent no-op inside a transaction**:
  after `begin; pragma foreign_keys = on;` it still returned 0.

So: the first thing to run in every new CLI session against your database is
`pragma foreign_keys = on;`, then confirm it with `pragma foreign_keys;`. The setting is not saved in
the database file; it lives on the connection. Anything that connects later (including your code in
M07) must turn it on or confirm that its driver does.

### 2.4 `INTEGER PRIMARY KEY` and rowids

A column declared exactly `integer primary key` becomes an alias for SQLite's internal row id and is
filled in automatically when you omit it. One observation worth knowing:

```sql
create table r(id integer primary key, n text);
insert into r(n) values ('a'), ('b');   -- ids 1, 2
delete from r where id = 2;
insert into r(n) values ('c');          -- gets id 2 again
```

Without `AUTOINCREMENT`, SQLite may **reuse** the highest id after it is deleted. That's fine for
most uses; just never assume an id is permanently retired. Also note a quirk: a non-integer primary
key such as `k text primary key` **allowed a `NULL`** key in my run, so add `not null` explicitly.

## 3. DDL and constraints

**DDL** (Data Definition Language) defines the structure: `CREATE`, `ALTER`, `DROP`.

### 3.1 Creating a table

```sql
create table authors (
  id   integer primary key,
  name text not null unique,
  born integer check (born > 0)
);

create table books (
  id        integer primary key,
  title     text    not null,
  author_id integer not null references authors(id) on delete restrict,
  year      integer,
  copies    integer not null default 1 check (copies >= 0)
);
```

Use `create table if not exists` to make a script re-runnable, and `drop table if exists` when you
want to start clean while experimenting. `DROP TABLE` deletes the table and its data with no undo.

### 3.2 Constraints and what each failure looks like

| Constraint | Meaning | Message observed |
| --- | --- | --- |
| `PRIMARY KEY` | Unique row identity | — |
| `NOT NULL` | A value is required | `NOT NULL constraint failed: authors.name` |
| `UNIQUE` | No two rows share the value | `UNIQUE constraint failed: authors.name` |
| `CHECK (expr)` | A rule on the row | `CHECK constraint failed: born > 0` |
| `DEFAULT v` | Value used when omitted | (inserting without `copies` gave 1) |
| `FOREIGN KEY` | Value must exist elsewhere | `FOREIGN KEY constraint failed` |

Constraints are your last line of defence: application code has bugs, a constraint doesn't forget.
That's why data rules belong in the schema as well as in validation code (M08).

### 3.3 `ON DELETE` actions

What happens to child rows when the parent row is deleted?

| Action | Effect |
| --- | --- |
| `RESTRICT` / `NO ACTION` (default) | The delete is refused while children exist |
| `CASCADE` | The children are deleted too |
| `SET NULL` | The child's FK becomes `NULL` (column must allow it) |
| `SET DEFAULT` | The child's FK becomes its default |

Observed with enforcement on: deleting an author who still had books under `on delete restrict`
failed with `FOREIGN KEY constraint failed`. In the other direction, a `cascade` delete only works
if *nothing else* refuses it: deleting a book that was cascading into its genre links also failed,
because a `loans` row referenced that book without `cascade`. Cascades are blocked by any other
restricting reference, so reason about the whole chain.

`CASCADE` is convenient and dangerous: one `DELETE` can remove far more than you expect. Choose each
action deliberately and be ready to say why.

### 3.4 `ALTER TABLE`

Observed on SQLite 3.53.3:

```sql
alter table r add column note text default 'x';     -- OK, existing rows get 'x'
alter table r rename column n to name;              -- OK
alter table r drop column note;                     -- OK
alter table r add column z text not null;           -- Error: Cannot add a NOT NULL column
                                                    --        with default value NULL
```

`ADD COLUMN NOT NULL` needs a default, since existing rows have to get something. `DROP COLUMN` needs
SQLite 3.35+. Older versions can't change or drop constraints on an existing table in place; the
classic workaround is to create a new table, copy the rows over and rename it. Getting the schema
right *before* you seed is easier than altering it afterwards.

## 4. DML and pagination

**DML** (Data Manipulation Language) changes and reads rows.

```sql
insert into authors(name, born) values ('Ada', 1815);
insert into authors(name) values ('Bo'), ('Cy');              -- several rows at once
update books set copies = copies - 1 where id = 3;
delete from loans where returned_on is not null;
select title, year from books where year >= 2000 order by year desc, title;
```

**Always check your `WHERE` before you run an `UPDATE` or `DELETE`.** Without one they hit every row.
A safe habit: write the `SELECT … WHERE` first, check the rows, then change `select` to `delete`.

### 4.1 Filtering and `NULL`

`NULL` means "unknown", and comparing anything to it is unknown, not true or false:

```sql
select (null = null), (null is null), (1 != null);    -- NULL | 1 | NULL
```

Use `IS NULL` / `IS NOT NULL`, never `= NULL`. Aggregates skip nulls: over the values `1, NULL, 3`,
`count(*)` was 3, `count(v)` was 2 and `avg(v)` was 2.

### 4.2 `RETURNING` and upsert

On SQLite 3.35+ a write can return the rows it touched:

```sql
insert into members(name) values ('R') returning id, name;
```

And `ON CONFLICT` turns a would-be unique violation into a no-op or an update:

```sql
insert into members(name) values ('R') on conflict(name) do nothing;
```

(That needed a unique index on `members.name`.) Both are conveniences; you can complete the lab
without them.

### 4.3 `LIMIT` / `OFFSET` pagination

```sql
select id from e order by ts, id limit 3 offset 6;     -- page 3 of size 3
```

Two rules. **Always `ORDER BY`** with a pagination query, since without it the row order isn't
guaranteed. And make the order **deterministic**: sort by a column that may repeat (`ts`) *plus* a
unique one (`id`) as a tie-breaker.

`OFFSET` has two problems. The database still walks past every skipped row, so deep pages get slower.
And pages drift when data changes. I paged an `id`-ordered table, read rows 4-6 on one page,
inserted a row with a lower id, and the "same" page then returned 3-5: row 4 and 5 showed up twice.

### 4.4 Keyset pagination (the idea)

Instead of "skip N rows", say "give me rows *after this one*", using the last row you returned:

```sql
select id, ts from e where (ts, id) > (?, ?) order by ts, id limit 3;
-- the two ? are the ts and id of the last row on the previous page
```

The row-value comparison `(ts, id) > (?, ?)` worked on 3.53.3 (row values need 3.15+). It stays fast
on deep pages when `(ts, id)` is indexed, doesn't drift when rows are inserted earlier, but cannot
jump to "page 17" directly. The trade is a good one for feeds and "load more", and a worse one when
users need page numbers. Be ready to say which you'd choose for the Task list and why.

## 5. Aggregates, joins and subqueries

The sample data for this section: three authors (Ada with 2 books, Bo with 3, Cy with none), five
books, two members, and some loans.

### 5.1 Aggregates

`count`, `sum`, `avg`, `min`, `max`, `group_concat`. With `GROUP BY` you get one result row per group.

```sql
select a.name, count(b.id) as n
from authors a left join books b on b.author_id = a.id
group by a.id order by a.id;
-- Ada 2 | Bo 3 | Cy 0
```

**`WHERE` filters rows before grouping; `HAVING` filters groups after.** Only `HAVING` can use an
aggregate:

```sql
... group by a.id having count(*) > 2;     -- only Bo
```

### 5.2 `INNER` and `LEFT` joins

An `INNER JOIN` keeps only rows that match on both sides. A `LEFT JOIN` keeps every row from the left
table and fills the right side with `NULL` when nothing matches.

Run the same count with an inner join and Cy **disappears**: only Ada and Bo came back, because Cy
has no books to match. Choose by asking "should authors with zero books appear?"

Two classics, both ran on the sample data:

- **Finding the unmatched:** `left join … where b.id is null` returned just Cy. This "anti-join" answers
  "which authors have no books?".
- **`WHERE` vs `ON` in a left join.** Filtering the right table in `WHERE` (`where b.year > 2005`)
  returned 2 rows and silently turned the left join into an inner one, since `NULL > 2005` is not
  true. Moving the same test into the join (`left join books b on b.author_id = a.id and b.year > 2005`)
  returned 4 rows, authors with no qualifying book included.

### 5.3 Subqueries

A query inside a query.

```sql
-- as a list
select title from books where author_id in (select id from authors where name = 'Bo');
-- as a single value
select title, year from books where year > (select avg(year) from books);
-- as an existence test
select name from members m
where exists (select 1 from loans l where l.member_id = m.id and l.returned_on is null);
```

**`NOT IN` and `NULL`.** If the subquery can return a `NULL`, `x NOT IN (…)` is never true, so you
get zero rows. I tested `id not in (select author_id from books union select null)` and the count was
0, though Cy has no books. Prefer `NOT EXISTS`, or the anti-join from §5.2.

Many subqueries can be written as a join and vice versa. Joins are usually clearer for combining
columns; subqueries for "is there a match" and for comparing to a computed value.

## 6. Modelling relationships

### 6.1 The three shapes

| Shape | Example | How it's stored |
| --- | --- | --- |
| **1:1** | member ↔ member profile | FK on one side, made `UNIQUE` (or share the same PK) |
| **1:N** | author → books | FK on the **many** side (`books.author_id`) |
| **M:N** | books ↔ genres | A **junction table** holding two FKs |

A book has many genres and a genre has many books, so neither table can hold the FK. The junction
table does:

```sql
create table book_genres (
  book_id  integer references books(id)  on delete cascade,
  genre_id integer references genres(id) on delete cascade,
  primary key (book_id, genre_id)
);
```

The composite primary key does two jobs. It identifies the row, and it **prevents duplicate links**:
inserting the same pair twice failed with `UNIQUE constraint failed: book_genres.book_id,
book_genres.genre_id`. Reading across it takes two joins:

```sql
select b.title, g.name
from books b
join book_genres bg on bg.book_id = b.id
join genres g       on g.id = bg.genre_id;
```

Questions to consider for your own design (you'll answer them in the lab write-up): does a junction
table need its own `id`? What should happen to the link rows when either side is deleted? Which of
its two columns will your queries start from?

### 6.2 Normalisation basics

Normalisation is the discipline of storing each fact once. Three levels, in plain words:

- **1NF** — each cell holds one value; no lists in a column (`genres = 'sci,hist'`), no repeating
  columns (`genre1`, `genre2`). The fix for a list is the junction table above.
- **2NF** — every non-key column depends on the *whole* key. It only matters for composite keys: a
  link row's extra columns must describe the *pair*, not just one half.
- **3NF** — non-key columns depend on the key and **nothing else**. If `books` stored `author_name`
  and `author_born` next to `author_id`, the author facts would depend on `author_id`, not on the book;
  they belong in `authors`.

The payoff is avoiding update anomalies: no row to forget when a fact changes. Normalisation can go
too far, and reporting tables are sometimes copied back together on purpose, but for this course
"3NF unless you can say why not" is the rule.

## 7. Indexes and `EXPLAIN QUERY PLAN`

An **index** is a separate sorted structure that lets the database find rows without reading the whole
table, like a book's index. The cost: extra disk space, and slower writes because the index must be
updated.

```sql
create index idx_loans_on on loans(loaned_on);
create unique index u_members_name on members(name);   -- also enforces uniqueness
```

`PRIMARY KEY` and `UNIQUE` constraints already create indexes. **Foreign-key columns are not indexed
automatically** in SQLite, which matters for joins and for the parent-row delete check.

### 7.1 Reading a query plan

Prefix a query with `EXPLAIN QUERY PLAN`. On a `loans` table with about 2,000 rows:

```text
select * from loans where loaned_on = '2025-03-05'
  before:  SCAN loans
  after:   SEARCH loans USING INDEX idx_loans_on (loaned_on=?)
select * from loans where id = 5
           SEARCH loans USING INTEGER PRIMARY KEY (rowid=?)
```

`SCAN` reads every row; `SEARCH … USING INDEX` jumps to matches. The `detail` text can vary between
SQLite versions, so learn the SCAN vs SEARCH idea, not the exact wording.

### 7.2 When an index does *not* help

All measured with plans on 3.53.3:

- **A function on the column** defeats it: `where substr(loaned_on, 1, 7) = '2025-03'` stayed a `SCAN`
  even with the index above.
- **A `LIKE 'prefix%'`** also stayed a `SCAN`; SQLite only uses an index for it under specific
  collation conditions. Don't count on it.
- **A composite index** `(member_id, returned_on)` was used for `member_id = ? and returned_on is null`.
  Filtering only on the second column (`returned_on is null and book_id = 3`) did **not** use it. The
  **leading column** must be filtered.
- **An index can serve `ORDER BY`**: `order by loaned_on limit 5` showed `SCAN loans USING INDEX …`
  with no extra sort step.

Rules of thumb: index columns you filter, join and sort on often; don't index everything; check the
plan instead of guessing. Be ready to say why you indexed each thing you indexed.

## 8. Transactions and ACID

A **transaction** groups statements into one all-or-nothing unit.

```sql
begin;
update loans set returned_on = '2025-05-01' where id = 2;
update books set copies = copies + 1 where id = 2;
commit;        -- or: rollback;  to undo everything since begin
```

**ACID** in one line each: **A**tomic (all or nothing), **C**onsistent (constraints hold before and
after), **I**solated (concurrent transactions don't see half-finished work), **D**urable (once
committed, it survives a crash).

Observed:

- After `begin; insert …;` the new row was visible to the same connection (count 3). After `rollback`
  it was gone (count 2).
- In a script `begin; insert A; insert B (violates UNIQUE); commit;`, the failure left the connection
  **still inside the transaction**. Nothing was undone until I ran `rollback`; then neither A nor B was
  there. Your code must roll back on error.
- Without `begin`, each statement is its own transaction. A two-statement script whose *second*
  statement failed still kept the *first* row.

SQLite allows one writer at a time, which is fine at this scale. You'll need transactions for real in
the M10 capstone; this module only asks for one explicit example.

## 9. SQL injection and parameterised queries

### 9.1 Why it happens

If you build a query by gluing user text into the SQL string, the text can contain SQL. The database
can't tell your code from the attacker's, because by the time it sees the string they're the same text.

This demo ran against a throwaway in-memory table `members(id, name, pin)` with two rows. It is *not*
your lab demo, only the mechanism:

```js
// VULNERABLE: string concatenation
const bad = (name) =>
  db.prepare("select id, name from members where name = '" + name + "'").all();

bad("Mia");                                   // [ { id: 1, name: "Mia" } ]
bad("x' OR '1'='1");                          // BOTH members: the condition is always true
bad("x' UNION SELECT id, pin FROM members --"); // rows whose "name" is each member's pin
bad("O'Brien");                               // syntax error near "Brien"
```

Two things to notice. A single quote in perfectly innocent input (`O'Brien`) already **breaks** the
query, so concatenation is a bug even without an attacker. And `--` starts a SQL comment, which
discards the rest of the original query.

### 9.2 The fix: parameters

```js
// SAFE: the value is sent separately from the SQL text
const good = (name) =>
  db.prepare("select id, name from members where name = ?").all(name);

good("Mia");                                  // [ { id: 1, name: "Mia" } ]
good("x' OR '1'='1");                         // []  — treated as a name nobody has
good("x' UNION SELECT id, pin FROM members --"); // []
```

With a placeholder (`?`, or a named one like `:n`), the SQL is parsed first and the value is bound
later as pure data. Quotes in it are just characters. The bound text of `o'brien` was shown, when
expanded for display, as `'o''brien'`.

### 9.3 Limits worth knowing

- **Parameters bind values, not identifiers.** `order by ?` with `"name"` did not sort by the column
  `name`: it was treated as the constant string `'name'`, and the rows came back in table order. You
  can't parameterise a table or column name. If one comes from user input, check it against an
  allow-list of known names.
- **Stacked statements depend on the driver.** `db.prepare()` compiled only the first statement and
  silently ignored the `; DROP TABLE …` after it, so the table survived. But `db.exec()` runs several
  statements, and an `exec` of `select …; delete from members …` did delete the rows. Never assume
  your driver is protecting you; use parameters.
- Parameters fix injection, not authorisation, and not storing PINs in plain text.

### 9.4 What you build in the lab

You must write a vulnerable, concatenated query, **show** a successful injection, fix it with
parameters, and **show** the same input failing. `tasks.md` Verify says the demo must "actually
succeed" and the fix "actually block" it, so decide before you start how each will be *visible*:
which input, which output, what a reader sees. Do it on your own Task data or a copy, never anything
you can't recreate.

(`node:sqlite` is used in these examples only because it ships with Node. The course's later driver
choices are in the architecture doc; here the CLI or DB Browser is your tool, and you can demonstrate
the same idea with parameters in either.)

## 10. Documenting an ERD with Mermaid

GitHub renders Mermaid diagrams written in a fenced code block tagged `mermaid`. An entity-relationship
diagram for the library:

````text
```mermaid
erDiagram
    AUTHORS ||--o{ BOOKS : writes
    BOOKS ||--o{ LOANS : "is borrowed in"
    MEMBERS ||--o{ LOANS : makes
    BOOKS ||--o{ BOOK_GENRES : has
    GENRES ||--o{ BOOK_GENRES : "tags"

    AUTHORS {
        integer id PK
        text name UK
        integer born
    }
    BOOKS {
        integer id PK
        text title
        integer author_id FK
        integer year
        integer copies
    }
    BOOK_GENRES {
        integer book_id PK, FK
        integer genre_id PK, FK
    }
```
````

Reading the line `AUTHORS ||--o{ BOOKS`: `||` on the left means "exactly one", and `o{` on the right
means "zero or more". So one author writes zero or more books. The marker symbols are `||` (exactly
one), `|o` (zero or one), `}o` / `o{` (zero or more) and `}|` / `|{` (one or more).

Things that catch people:

- The diagram has to **match the schema you built**, so draw it after the DDL settles, or re-check
  it against `.schema` at the end.
- A junction table appears as its own entity with two `FK` columns.
- I did not render the diagram here (no GitHub preview available), so check yours in the GitHub
  preview or the Mermaid live editor before relying on it.

## 11. Thinking about your schema and exercises

Questions only. Answer them on paper before writing DDL; they feed your write-up.

- For each of `users`, `tasks`, `tags`: what identifies a row, and which columns must be present,
  unique or restricted to certain values? Which `M05` fields and `status` values must the schema
  honour?
- `tasks` belong to a user, and tasks and tags relate many-to-many. Which side holds each foreign key,
  and what's the primary key of `task_tags`? What should happen to links when a task or tag goes?
- What should happen to a user's tasks when the user is deleted, and are you sure?
- How will you store dates, and what does `STRICT` or a `CHECK` buy you?
- Which queries will the API run most often? Those suggest what to index; check each with `EXPLAIN
  QUERY PLAN`.
- Your 20+ exercises must cover filtering/sorting/pagination, `INNER`/`LEFT` joins, `GROUP BY`/`HAVING`
  and a subquery. How will you make them *graded*, from easy to hard, and how will you note which one
  surprised you?
- Which exercise will use an explicit transaction, and what failure will it protect against?
- M07 will rebuild this schema in Prisma. Which parts of your design do you expect Prisma to model
  naturally, and which might it not?

## 12. Guided practice

Throwaway drills on the library data, not the Task schema. Each is short. Create the tables from §3.1
and §6.1 plus `members(id, name)` and `loans(id, book_id, member_id, loaned_on, returned_on)`, seed a
few rows and go. Hints are at the end of the section.

1. **Create and break.** Create `authors` and `books` with the constraints from §3.1. Trigger each of
   the five failure messages from the table in §3.2 on purpose.
2. **The foreign-key switch.** With enforcement *off*, insert a book for an author that doesn't exist.
   Turn it on, repeat, and compare. Then find out which of your tools starts with it on.
3. **Affinity.** Make a table with an `integer` column, insert `'42'`, `42` and `'abc'`, and check
   `typeof()` of each. Recreate it as `STRICT` and repeat.
4. **Delete behaviour.** Build a parent/child pair three times, with `restrict`, `cascade` and `set
   null`. Delete a parent each time and predict the result before you run it.
5. **Pages.** Generate 20 rows and fetch page 3 (size 3) with `OFFSET`; then fetch the page after a
   known last row with keyset. Insert a row before the page and see which approach changes.
6. **Join traps.** Count books per author with an inner and a left join. Then move a filter from `ON`
   to `WHERE` and explain the change in row counts.
7. **Many-to-many.** Add `genres` and `book_genres`. List every genre of a book and every book of a
   genre. Insert a duplicate link and read the error. Use `group_concat` to show one row per book.
8. **Plans.** Add ~2,000 loans, run `EXPLAIN QUERY PLAN` on a date filter, add an index, and run it
   again. Then wrap the column in a function and watch the plan.
9. **Rollback.** Begin a transaction, delete some rows, check, `rollback`, check again. Then make a
   script that fails halfway and see what is left.
10. **Break it, fix it.** Write a concatenated query on a throwaway table, inject a tautology, then
    fix it with a placeholder. (Not a substitute for your lab demo; do it on different data.)

<details>
<summary>Hints (open after trying)</summary>

1. NOT NULL: insert a null name. UNIQUE: insert the same name twice. CHECK: a negative `born`.
   FOREIGN KEY: a book with an unknown `author_id`. Run `pragma foreign_keys = on` first.
2. `pragma foreign_keys;` shows the current state. Remember it is per connection and does nothing
   inside a transaction.
3. A declared type is a preference; `STRICT` makes it a rule. Check your `sqlite_version()` first.
4. `set null` needs a column that allows `NULL`. `restrict` refuses; `cascade` follows children.
5. Order by a column plus `id`. A row inserted before your page shifts every `OFFSET` page after it.
6. A `WHERE` on the right table's column rejects the `NULL` rows the left join produced.
7. The composite primary key on the link table is what rejects the duplicate.
8. `SCAN` becomes `SEARCH … USING INDEX`; the function-wrapped column goes back to `SCAN`.
9. A failed statement inside `begin` doesn't end the transaction: you must roll back yourself.
10. Try `x' OR '1'='1` as the input. The fix passes it as a bound value instead of SQL.

</details>

## 13. Knowledge check

Answers are at the end for the multiple-choice questions only. The open questions are exactly what
`tasks.md` says you must explain unaided, so they're deliberately left without a key.

**Q1.** A column declared `integer` in a non-`STRICT` SQLite table is given `'abc'`. What happens?
(a) Error (b) Stored as 0 (c) Stored as the text `'abc'` (d) Stored as `NULL`

**Q2.** Which is true about `PRAGMA foreign_keys` in SQLite?
(a) Set once, it's saved in the file (b) It's per connection and must be enabled (c) It's only needed
for `CASCADE` (d) It can be turned on mid-transaction

**Q3.** `where x = null` returns:
(a) rows where `x` is null (b) no rows (c) every row (d) an error

**Q4.** You want every author, with a book count of 0 for authors with none. Use:
(a) `INNER JOIN` (b) `LEFT JOIN` from `authors` (c) `INNER JOIN` with `HAVING` (d) `LEFT JOIN` from `books`

**Q5.** `HAVING` differs from `WHERE` because it:
(a) filters rows before grouping (b) filters after grouping and can use aggregates (c) is faster
(d) only works with `LEFT JOIN`

**Q6.** In a `LEFT JOIN`, a test on the right-hand table placed in `WHERE` instead of `ON`:
(a) is identical (b) behaves like an inner join for unmatched rows (c) errors (d) keeps unmatched rows

**Q7.** Books and genres are many-to-many. The foreign keys live:
(a) on `books` (b) on `genres` (c) on a junction table (d) on neither; use a list column

**Q8.** Which query will **not** use an index on `loans(loaned_on)`?
(a) `where loaned_on = '2025-03-05'` (b) `order by loaned_on limit 5`
(c) `where substr(loaned_on, 1, 7) = '2025-03'` (d) `where loaned_on > '2025-03-05'`

**Q9.** `begin; insert A; insert B (fails); commit;` in a script. What should your code do?
(a) Nothing; it auto-rolls back (b) Run `rollback` (c) Run `commit` again (d) Retry B alone

**Q10.** Which stops `' OR '1'='1` from altering a query?
(a) Escaping quotes by hand (b) Parameter placeholders (c) Lower-casing the input (d) A longer password

**Open questions** (no key; write answers in your own words, then compare with your lab write-up):

- **Q11.** What is the difference between a primary key and a foreign key?
- **Q12.** What is an index for, and what does it cost?
- **Q13.** How do you model a 1:N relationship, and how does that differ from M:N?

<details>
<summary>Answers to Q1-Q10</summary>

Q1 c. Q2 b. Q3 b (comparison with `NULL` is never true; use `IS NULL`). Q4 b. Q5 b. Q6 b. Q7 c. Q8 c
(the others are equality, ordering and a range on the indexed column; I ran the range plan in (d) and
it showed `SEARCH … USING INDEX`). Q9 b. Q10 b.

</details>

## 14. Common pitfalls and errors

| Symptom | Likely cause |
| --- | --- |
| Orphan rows exist | `foreign_keys` was off on that connection |
| `FOREIGN KEY constraint failed` on a delete | A child row still references it (or a cascade chain is blocked) |
| `UNIQUE constraint failed: t.a, t.b` | Duplicate in a composite key |
| Integer column holds text | Non-`STRICT` table; add `STRICT` or a `CHECK` |
| Left join lost rows | Right-side filter in `WHERE`, not `ON` |
| `NOT IN` returned nothing | The subquery returned a `NULL` |
| Counts include nothing for a group | `COUNT(*)` on a left join counts the `NULL` row; count a right-side column |
| Page shows repeated rows | `OFFSET` while rows were inserted; consider keyset |
| Query still `SCAN`s with an index | Function on the column, or not the composite's leading column |
| `near "x": syntax error` from user input | Concatenated SQL with a quote in the value |
| Surprise mass delete or update | Missing `WHERE` |
| Changes disappeared | `rollback`, or never `commit`ted before closing |

## 15. Further reading

- SQLite documentation: datatypes (affinity), foreign keys, `ALTER TABLE`, query planner and
  `EXPLAIN QUERY PLAN`, transactions, and `STRICT` tables.
- DB Browser for SQLite's documentation, if that is your tool.
- Mermaid's entity-relationship diagram syntax page.
- OWASP's SQL injection and query-parameterisation cheat sheets.

I wrote this from what I ran on SQLite 3.53.3 via `node:sqlite` and from knowledge of the
documentation. I did not run the `sqlite3` CLI or DB Browser and did not render the Mermaid diagram,
so check those yourself.

## 16. Ready for the lab?

You're ready when you can, without notes:

- [ ] Explain primary vs foreign keys, and say how you'd model 1:N and M:N.
- [ ] Turn on foreign-key enforcement and show it working.
- [ ] Name what each constraint does and what each `ON DELETE` action does.
- [ ] Choose between `INNER` and `LEFT` joins, and between `WHERE` and `HAVING`.
- [ ] Write a deterministic paginated query and say when keyset is better.
- [ ] Read a query plan and say why an index is or isn't used.
- [ ] Use `begin`/`commit`/`rollback`, and say what must happen on an error.
- [ ] Show an injection working against concatenation and failing against a parameter.
- [ ] Write a Mermaid ERD that you can check against your real schema.

Then run through `tasks.md` Build in order: schema, DDL, seed, 20+ exercises, a transaction, the
injection demo and its fix, the ERD. Finish with the Definition of done in `brief.md` and your write-up.
