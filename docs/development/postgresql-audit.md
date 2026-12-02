# PostgreSQL audit of the ActiveRecord adapter

Date: 2026-11-10. Scope: the MVP supports PostgreSQL and SQLite (MySQL is post-MVP). Batch loading and the dry-run lock timeout are post-MVP and are not audited.

> [!NOTE]
> This is the record of the audit as it was run. Since then SQLite support was removed (ADR-27, 2026-11-16), so the SQLite rows and F6 and F8 no longer apply; the code `value_not_json` of F2 became `value_not_accepted` with kind `not_castable` (ADR-33, ADR-34); and the stage `precheck` is now the origin `schema`. F3 (native enum labels) is on the [roadmap](../roadmap.md). What the adapter does today is in [the ActiveRecord adapter guide](../../guides/activerecord-adapter.md).

## How it was done

- **Environment:** PostgreSQL 18.6, the database `pipeforge_test` (empty before the audit), reached through the Unix socket as the current user; `pg` 1.7.0; ActiveRecord 8.1.4; Ruby 3.4.11.
- **Step 1, the specs run on both databases.** `spec/support/active_record_helper.rb` chooses the database with `DATABASE` (`sqlite`, the default, or `postgresql`). The tables have the same names and columns in both (`users`, `companies` and the others); a PostgreSQL run starts by dropping its own tables.
- **Step 2, the existing adapter and engine-with-adapter specs on PostgreSQL:** `bundle exec env DATABASE=postgresql rspec spec/pipeforge/adapters/activerecord`.
- **Step 3, probes** (temporary `probe_*` tables, dropped at the end; scripts in the scratchpad, not in the repo): what the adapter reports for each PostgreSQL type, whether a sample text fits and can be written, each kind of database refusal, a dry run, and an array column through the real engine.

## 1. The existing specs on PostgreSQL: 167 examples, 5 failures

None of the five is a defect of the adapter: each spec has a SQLite-specific value written in.

| # | Example | PostgreSQL | Action |
|---|---|---|---|
| 1 | schema: the character limit of a string column | `sql_type` is `character varying(255)`, the spec expects `varchar(255)` | the spec states the database's own type name, so it needs one value for each database |
| 2 | schema: a column the model declares with another type than the table | `sql_type` is `character varying`, the spec expects `varchar` | same |
| 3 | model record: the native message of a unique index | `PG::UniqueViolation: ... duplicate key value violates unique constraint ...`, the spec expects SQLite's `UNIQUE constraint failed` | same (the code `value_not_unique` is right on both) |
| 4, 5 | run: an unsigned integer attribute (two examples) | PostgreSQL has no unsigned integers, so a signed `smallint` refuses 40,000 | the example imitates MySQL's unsigned columns; run it on SQLite only |

Everything else passes on PostgreSQL: the schema reading (types, limits, defaults, `required`, enums by the model, foreign keys, the ignored column, the generated column), the model checks, the writing, the error mapping, the dry run.

## 2. What the adapter reports for PostgreSQL types

| Column type | `type` the adapter gives | Notes | Status |
|---|---|---|---|
| smallint, integer, bigint | `integer`, limit 2, 4, 8 | the size is checked by the core | works |
| numeric(8,3) | `decimal`, precision 8, scale 3 | | works |
| double precision, real | `float`, limit nil and 24 | | works |
| varchar(5), char(3) | `string`, `max_length` 5 and 3 | PostgreSQL refuses a longer value (`value_too_long`) | works |
| text, boolean, date, time, bytea | `text`, `boolean`, `date`, `time`, `binary` | | works |
| timestamp, timestamptz | `datetime` (precision 6), `timestamptz` | | works |
| json, jsonb | `json`, `jsonb` | the adapter reads the text as JSON, so the column gets the object or list it describes; text that is not JSON does not fit in the column values stage, and in `run` the row fails with `value_not_json` (F2) | works |
| uuid | `uuid` | a text that is not a uuid is read as nil | works |
| inet | `inet` | a text that is not an address is read as nil | works |
| money | `money`, scale 2 | `$12.50` is read as 12.5; `abc` as 0.0 (the lenient cast) | works |
| **integer[] and other arrays** | `integer`, limit 4 (the array is lost) | **the core crashes (see F1)** | **bug** |
| text[] | `text` | the array is cast and written; no crash, no length check | works by luck |
| native enum (`CREATE TYPE ... AS ENUM`) | `enum`, `enum_values` nil | the labels are not known, so a wrong label is refused by the database as `database_error` (see F3) | limitation |
| interval | `interval` | a PostgreSQL text such as `1 day` is read as nil (only ISO 8601, `P1D`, is read) | limitation |
| int4range and other ranges | `int4range` | a text that is not a range is read as `nil..nil` and written as an unbounded range | limitation |
| serial, `gen_random_uuid()`, `now()` defaults | the column type; `required` false | the column can be mapped or left to its default | works |
| stored generated column, primary key | left out of the schema | | works |

## 3. Database errors on PostgreSQL

| Mistake | Exception | Code the adapter gives | Status |
|---|---|---|---|
| duplicate in a unique index | `PG::UniqueViolation` | `value_not_unique` | works |
| empty value in a NOT NULL column | `PG::NotNullViolation` | `value_missing` | works |
| a parent that does not exist | `PG::ForeignKeyViolation` | `parent_missing` | works |
| a text longer than varchar(n) or char(n) | `PG::StringDataRightTruncation` | `value_too_long` | works |
| a check constraint | `PG::CheckViolation` | `database_error` (native message kept) | works as designed |
| a label that the native enum does not have | `PG::InvalidTextRepresentation` | `database_error` | limitation (F3) |
| a number outside a smallint, integer or bigint | **`ActiveModel::RangeError`, raised by ActiveRecord before any SQL** | **none: the exception escapes `load`** | **hardening (F4)** |

The core's pre-check normally stops an out-of-range integer before it reaches `load` (`value_out_of_range`, stage `precheck`), so this exception is only reachable when the pre-check lets a value through.

## 4. The dry run on PostgreSQL

A dry run with one valid row, one row refused by a unique index and one more valid row: the refused row is `value_not_unique` (the savepoint of the row works, the transaction stays usable), the count is 3 inside the dry run and 1 afterwards, so nothing is kept. The sequence went from 6 to 9: the counters of a rolled-back dry run are not given back, the known exception in the docs. **Works.**

## 5. Findings

| # | Severity | Finding | Reachable by | Proposed action |
|---|---|---|---|---|
| F1 | **High** | **An array column crashes the engine.** The adapter reports `integer[]` as `integer`; the cast gives an Array; the integer limit check calls `between?` on it. `analyze_column_values` and `run` both raise `NoMethodError` for the whole file. Confirmed through the real engine. | PostgreSQL only (arrays) | **Fixed (2026-11-10):** the adapter leaves array columns out of the schema, so a mapping to one stops with `target_column_not_in_schema`; real array support is post-MVP. |
| F2 | **High** | **JSON text is stored as a JSON string.** `{"a":1}` in a `jsonb` column is stored as the string `"{\"a\":1}"`, and `{bad` is accepted too. ActiveRecord keeps an assigned String as a JSON string; only a Hash or an Array becomes an object. Confirmed by reading the stored type back. | PostgreSQL `json` and `jsonb`; also SQLite `json` | MVP. The adapter reads the text of a `json` or `jsonb` column as JSON (an invalid text is read as nil, so it does not fit). | **Fixed (2026-11-10):** `build_record` and `cast_text` parse the text of a json or jsonb column; text that is not JSON is `nil` (does not fit in the facts, loads as empty in a run).
| F3 | Medium | The labels of a **native PostgreSQL enum** are not offered, so a wrong label reaches the database and comes back as `database_error`, not `value_not_allowed`. | PostgreSQL only | Optional for the MVP. The labels can be read from the catalog (metadata, not rows) and given as `enum_values`. |
| F4 | Low | `ActiveModel::RangeError` can escape `load` (see section 3). | any database, if the pre-check lets a value through | Rescue it in `load` and report `value_out_of_range`. Small. |
| F5 | Low | Limitations of rarely used types: interval text, ranges. | PostgreSQL only | Document as limitations; post-MVP. |
| F6 | Spec | The 5 SQLite-specific examples of section 1. | | Give them one value for each database, or run them on SQLite only. |
| F7 | Info | The lenient cast (`abc` is 0, `maybe` is true, a bad date is nil and is written as NULL) is the same on both databases and is pinned by the design. | both | None. |
| F8 | Medium | **SQLite refused valid bigint values.** SQLite gives a `bigint` or `INTEGER` column no limit, and the core read that as 4 bytes, but ActiveRecord reads it as 8 (SQLite stores up to 8 bytes in every integer column). | SQLite only | **Fixed (2026-11-10):** the adapter gives 8 when a SQLite integer has no size; PostgreSQL and a declared `integer(2)` are unchanged. |
| F9 | Info | **A model that re-declares a column's type with no size drops the size the table has** (`attribute :small_age, :integer` on a `smallint` column gives no limit; `attribute :short_name, :string` on `varchar(5)` gives no `max_length`). Measured on SQLite and PostgreSQL. | both | **Decided (2026-11-10): not fixed.** The adapter depends on what ActiveRecord reports, because that is what a load through the consumer's own model does. A model that re-declares a column is the consumer's choice. |

## 6. Decisions needed

1. ~~**F1, arrays**~~ decided: refuse them in the MVP (done).
2. ~~**F2, JSON**~~ decided: read the text as JSON in the adapter (an invalid text does not fit in the column values stage, and is a failed row, `value_not_json`, in `run`; the JSON `null` loads with the column empty) (done 2026-11-11).
3. **F3, native enum labels:** in the MVP or later?
4. ~~**F4:** rescue `ActiveModel::RangeError` in `load`?~~ decided against (2026-11-11): the schema checks that run before `load` already report `value_out_of_range` for such a number, with the same limit ActiveRecord uses, so no row reaches `load` with one. An experiment that removed the rescue broke only the two examples that call `load` directly, none through `run`. The case that remains is a `before_save` callback of the model that writes an out-of-range number after the checks; it is not handled.
5. **F6:** how the five examples differ per database (a tag for the SQLite-only ones, and a value for each database for the `sql_type` and the native message).
