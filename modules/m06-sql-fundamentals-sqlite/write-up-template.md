# M06 Write-Up — SQL Fundamentals with SQLite

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own. Your M07 self needs this schema and ERD, so write it like you'll need it again.

## What I built

For M06 I built the **learning material** that supports the stage, not the lab deliverables
themselves: `modules/m06-sql-fundamentals-sqlite/learning-material.md`. It is a companion to
`brief.md` and `tasks.md` and teaches the concepts a trainee needs before designing the Task schema.
It follows the M01-M05 shape and is 771 lines:

- **Relational model and SQLite specifics:** tables, primary and foreign keys, single-file storage,
  type affinity vs `STRICT`, `INTEGER PRIMARY KEY` and rowid reuse, and `PRAGMA foreign_keys`.
- **DDL and constraints:** each constraint with the error message it produces, the `ON DELETE`
  actions, and what `ALTER TABLE` can and can't do.
- **DML and pagination:** `NULL` semantics, `RETURNING` and upsert, `OFFSET` drift, and keyset
  pagination.
- **Aggregates, joins and subqueries:** `WHERE` vs `HAVING`, inner vs left joins, the anti-join, the
  `ON` vs `WHERE` trap and the `NOT IN` / `NULL` trap.
- **Modelling:** 1:1, 1:N, M:N with a junction table, and 1NF-3NF in plain words.
- **Indexes and transactions:** `EXPLAIN QUERY PLAN` before and after, cases where an index is
  ignored, `BEGIN`/`COMMIT`/`ROLLBACK` and ACID.
- **SQL injection:** a concatenated query attacked and a parameterised one that resists, plus the
  limits of parameters.
- **Mermaid ERD:** syntax and an example.
- **Exercises:** 10 sandbox drills and a 13-question knowledge check. Q1-Q10 have an answer key. Q11-Q13
  are the "explain unaided" items and are left without a key. The drill hints are collapsed.

I did **not** design the `users`/`tasks`/`tags`/`task_tags` schema, write its DDL or seed, write the
20+ graded queries, build the injection demo against Task data, or draw the Task ERD. So this
write-up has no schema, query list, ERD or injection demo of mine to show. All examples use a made-up
library domain.

I produced it with the Nexus E→P→A→V cycle: `/evaluate`, `/plan`, `/apply`, then `/validate`.

## Why it's built this way (key decisions)

- **A separate file, not edits to the brief.** The program is build-to-teach and `brief.md` has no
  lesson or answers, so the lesson lives in its own file.
- **Concepts without the lab answers.** The library domain (authors, books, members, loans, genres)
  teaches the same shapes, including a junction table, while §11 only asks questions about the
  trainee's own `task_tags` design. The injection demo is on a throwaway in-memory table.
- **Tested through `node:sqlite`.** There was no `sqlite3` CLI on this machine, so I ran every
  statement on Node 24.19's built-in `node:sqlite`, which reported SQLite 3.53.3. The material says
  that, and says what I couldn't compare against the CLI or DB Browser.
- **Observed behaviour replaced assumptions.** For example:
  - An `integer` column stored the text `'abc'` until the table was `STRICT`.
  - `pragma foreign_keys = on` did nothing inside a transaction.
  - An `ON DELETE CASCADE` delete was blocked by a different table's restricting reference.
  - A left join with the filter in `WHERE` lost the unmatched rows.
  - A failed statement inside `begin` left the transaction open.
- **Structure follows `tasks.md`.** The 9 Research bullets map to sections, and the time table sums to
  250 minutes (about 4.2 h), leaving about 2 h of the 6 for the lab. §0 says that is tight.
- **Left `tasks.md` alone,** matching M01-M05.

## How to build it (teach it to the next trainee)

1. **Evaluate.** Run `/evaluate <module>`. Query the graph and read the brief, tasks, write-up
   template and arch-doc row. Note what the module forbids you to answer (the schema, exercises and
   demo) and which tools the machine is missing.
2. **Plan.** Run `/plan`. Decide a different domain for the examples, and decide up front which claims
   must be run.
3. **Apply.** Write throwaway scripts in a scratch folder outside the repo, run every statement, and
   write the file from the output.
4. **Validate.** Re-run any claim you only inferred, check the answer key, grep for leaked lab names,
   and check that the time table adds up.
5. **Fill the write-up** last, from what the cycle actually produced, and say what was not built.

Reasoning: SQL looks simple, but the surprising behaviours (affinity, foreign keys off, `NULL`) are
exactly what a trainee will hit, so a run beats memory.

## Concepts worth explaining

**Foreign keys are a per-connection setting.** `REFERENCES` in the DDL is a declaration. Enforcement
is a separate switch, `pragma foreign_keys = on`, that belongs to the connection and isn't saved in the
file. With it off, an orphan row inserts without complaint. So every CLI session, and later every
driver connection, has to turn it on or confirm it is on.

**Parameters keep data out of the SQL.** With concatenation, `x' OR '1'='1` becomes part of the query
and every row matches. A placeholder sends the SQL and the value separately, so the same text is just a
name nobody has. Parameters can't stand in for table or column names, which need an allow-list.

## What tripped me up

- **The foreign-key default differs by tool.** `node:sqlite` had it on, while SQLite's documented
  default is off. I couldn't run the CLI to compare, so the material tells the trainee to check.
- **`prepare()` vs `exec()` and stacked statements.** `prepare()` ignored the `DROP TABLE` after a
  semicolon, but `exec()` ran the equivalent delete.
- **`order by ?`.** It sorted by the constant string `'name'`, not the column.
- **Unverified pieces.** I didn't run the `sqlite3` CLI or DB Browser, and I didn't render the Mermaid
  diagram. Those are labelled in the material.

## Checkpoint evidence

- **Learning material:** `modules/m06-sql-fundamentals-sqlite/learning-material.md`
  (771 lines, 17 sections).
- **Exercises:** 10 guided drills (§12) and a 13-question knowledge check (§13).
- **Validation result:** 7 of 7 criteria passed, with one issue fixed (the Q8d note). Behaviour was run
  on SQLite 3.53.3 via `node:sqlite` on Node 24.19.
- **Not applicable here:** the 20+ query exercises, the Task schema and its Mermaid ERD, and the
  injection demo succeeding then failing. Those belong to the trainee's lab.

## What I'd do differently

- Run the examples in the `sqlite3` CLI and DB Browser, so §2.3 states the default instead of
  describing a difference.
- Render the Mermaid example in a GitHub preview.
- Decide whether to mention `ALTER TABLE … ADD CONSTRAINT`, which worked on 3.53.3 but which I left out
  because I'm unsure of the version support.
