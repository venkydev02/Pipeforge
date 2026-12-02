# The ActiveRecord adapter

Pipeforge's core knows no database library. It reaches your database through an **adapter**, and the only adapter is
the one for ActiveRecord. This page says what that adapter reads from your model, how it casts values, how it turns
your model's errors and your database's refusals into Pipeforge's error codes, and how it uses transactions. It matters
when a result surprises you.

## Words used here

- **Model:** your ActiveRecord class, such as `Employee`. Its **table** is `Employee.table_name`.
- **Attribute type:** the type ActiveRecord uses to read and write one column (`Employee.type_for_attribute("salary")`).
  A model can change it with `attribute :salary, :decimal`.
- **Cast:** what an attribute type turns a value into: `"31"` becomes `31` in an integer column.
- **Record:** one unsaved instance of your model, built for one row of the file.
- **Target:** the adapter's object for one model. Each `Pipeforge::Migration` has one.

## Requirements

- ActiveRecord `>= 8.0, < 9`, which your application brings. Pipeforge does not depend on it.
- PostgreSQL. SQLite is not supported: it accepts values its declared column types forbid (`"abcdef"` in a
  `varchar(3)`), so Pipeforge's checks and the dry run would disagree with what SQLite does. MySQL is not tested yet.
- The connection is ActiveRecord's, the model's own: a model kept in another database is read and written there.

## Finding the model

`Pipeforge::Migration.new(..., target_model_name: "Employee")` looks for a class with exactly that name among the
classes that inherit from `ActiveRecord::Base` and are already loaded.

- An abstract class is not a model of a table, so it is not found.
- A class under single-table inheritance is used as named: `"Manager"` loads through `Manager`, with its own
  validations.
- The adapter never loads a class. In Rails development, mention the class before you build the migration.
- No class with that name: `TargetSchemaError` with `model_not_found`.
- The model's table doesn't exist (a migration that hasn't run): `TargetSchemaError` with `target_table_not_found`.

## What the schema holds

The schema is the list of **target columns**: the columns of the table you can give a source column to. It is read
from the model and the table's structure, never from rows.

**Left out**, so they can't be matched or mapped (a mapping to one is `target_column_not_in_schema`):

| Column | Why |
|---|---|
| the primary key (every column of a composite one) | the database fills it |
| the columns the model ignores (`ignored_columns`) | the model doesn't know them |
| generated columns | the database computes them |
| array columns, such as `integer[]` | ActiveRecord reports them as their element type, so their limits can't be checked yet |

**The fields of each column:**

| Field | Where it comes from |
|---|---|
| `type` | the model's attribute type, so an `attribute` override counts |
| `sql_type` | the table's column, as the database writes it (`character varying(255)`) |
| `limit` | for a column that is not text: bytes of an integer, significand bits of a float |
| `max_length` | for a string or text column: its length limit in characters |
| `precision`, `scale` | the attribute type's |
| `is_signed` | `true` for an integer column, `false` for ActiveRecord's unsigned integer type (MySQL's `unsigned`), `nil` for other columns |
| `default` | the model's `column_defaults`: a default set only in the model counts, and an enum shows its label |
| `enum_labels` | the labels of the model's `enum` for the column, as text |
| `required` | see below |
| `foreign_key` | for the foreign key column of a `belongs_to` with one parent table: the association's name and the parent's table |
| `polymorphic` | for the id and type columns of a polymorphic `belongs_to`: the association's name and the role `"id"` or `"type"` |

**A column is required** when the database refuses an empty value in it (NOT NULL) and it has no default: not in the
table (a value or a function such as `now()`) and not in the model. The timestamps a model fills itself
(`created_at`, `updated_at` when the model records timestamps) count as having a default. Your model's presence
validations are not looked at: a column that accepts NULL is never required, even if a validation needs it. Such a row
fails in the run with `value_missing` from your model instead.

**Things to know:**

- A model that re-declares a column's type with no size (`attribute :short_name, :string` on a `varchar(5)`) drops the
  size: the schema has no `max_length`, so Pipeforge doesn't check it, and the database refuses the long value at the
  write (`value_too_long`, origin `database`). That is how your application would load it too.
- A composite foreign key is not described as a foreign key. Its columns are ordinary columns.
- A PostgreSQL native enum (`CREATE TYPE ... AS ENUM`) is not a model enum: its labels are unknown, and a wrong label is
  refused by the database as `database_error`.
- Validators, unique indexes and virtual attributes are not read.

## How a value is cast

The column values stage and the run cast every value the same way:

| Column | How the value is read |
|---|---|
| an enum column | not cast: the value is checked against the labels as it is |
| a json or jsonb column, given a text | decoded as JSON, so `{"a":1}` is stored as an object; a text that isn't JSON can't be cast |
| a json or jsonb column, given a Hash or an Array (from a value mapping) | used as it is |
| any other column | the attribute type's `cast`. A value it reads as `nil` (a date not in the calendar, a uuid or inet that isn't one) can't be cast |

The cast is ActiveRecord's own, so it is lenient: `abc` in an integer column is `0`, `1,000` is `1`, `no` in a boolean
column is `true`. Pipeforge doesn't reject these, because your application would load them the same way. It shows what
each value becomes (`casted_to`) in [measuring values](measuring-values.md#the-cast-is-your-models). On PostgreSQL, a
`money` column reads `$12.50` as 12.5, an `interval` column reads only ISO 8601 text (`P1D`, not `1 day`), and a range
column reads text that isn't a range as an unbounded range.

## How a record is built

For each row, the adapter builds an unsaved record with the row's cast values. A value the record can't hold is **not
given to it**. The record gets an error for that column instead, so that neither your validations nor the parent
preload can raise on it:

| The value | Error |
|---|---|
| can't be cast | `value_not_accepted`, kind `not_castable` |
| is not a label of the column's enum | `value_not_accepted`, kind `enum_label` |
| is in the type column of a polymorphic association and names no model (a class below `ActiveRecord::Base`, not abstract) | `value_not_accepted`, kind `polymorphic_type` |

The error's `value` shows what was given. The row also gets your model's own error about the parent, `parent_missing`
on the id column, when the association is required.

## How your model's errors are named

After `valid?`, each error your validations add becomes one Pipeforge error with origin `model`. The first error of a
column is kept.

| Your model's error | Pipeforge code | Column |
|---|---|---|
| `blank` on an attribute | `value_missing` | the attribute |
| `blank` on a `belongs_to` whose foreign key is empty | `value_missing` | the foreign key column |
| `blank` on a `belongs_to` whose foreign key has a value ("must exist") | `parent_missing` | the foreign key column |
| `too_long` | `value_too_long`, with `max_length` and `length` | the attribute |
| `taken` (uniqueness) | `value_not_unique` | the attribute |
| any other type (`inclusion`, `format`, a custom rule) | `value_invalid`, with `error_type` | the attribute |
| an error on `:base` | the code its type gives | none |

Every one keeps your model's own sentence as `details[:native_message]`.

## How a row is written

A row that passes every check is saved with `save!(validate: false)` inside `transaction(requires_new: true)`: a real
transaction in a run, a savepoint inside a dry run's outer transaction or one you opened. Your validations already ran,
so they're skipped; your callbacks run. When the save fails, only that row is undone, its earlier errors are replaced
by one error, and the run goes on:

| Raised by the save | Pipeforge code | Origin |
|---|---|---|
| `ActiveRecord::RecordNotUnique` (a unique index) | `value_not_unique` | `database` |
| `ActiveRecord::InvalidForeignKey` | `parent_missing` | `database` |
| `ActiveRecord::NotNullViolation` | `value_missing` | `database` |
| `ActiveRecord::ValueTooLong` | `value_too_long` | `database` |
| `ActiveRecord::RangeError` (the database refused a number) | `value_out_of_range` | `database` |
| any other `ActiveRecord::StatementInvalid` (a check constraint, a native enum) | `database_error` | `database` |
| `ActiveRecord::RecordNotSaved` (a callback stopped the save) | `value_invalid`, kind `save_stopped` | `model` |

A database error has no column and no value: the column is not worked out from the database's message, which differs
between databases. The message is kept in `details[:native_message]`.

## Parents and transactions

- **Parents** are loaded once for each chunk, with one query for each `belongs_to` (one for each parent class of a
  polymorphic one), so your `belongs_to` checks don't query once for each row.
- **The dry run's transaction** is opened on your model's connection with `requires_new: true` and rolled back at the
  end. Inside a transaction you already opened, it is a savepoint, so the rollback really undoes it and keeps what you
  wrote before.

## Rows it reads and writes

| Operation | Reads rows of your database? | Writes? |
|---|---|---|
| finding the model, reading the schema, casting | no (structure only) | no |
| preloading parents | the parent rows of the chunk | no |
| your validations | whatever they read (a uniqueness validation reads the table) | no |
| saving a row | — | that row |
