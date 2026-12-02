# Running the migration: `run`

This step validates every row of the file through your model and the limits of your table, writes the rows that pass,
and tells you, for every row that was not written, what was wrong with it. It doesn't need the earlier steps to have
been called.

## Words used here

- **Dry run:** `mode: :dry_run`. The same checks and the same writes as a run, inside one transaction that is rolled
  back at the end, so your tables are left as they were.
- **Chunk:** a group of rows read and processed together. Your block is called once for each chunk.
- **Row number:** the place of a data row in the file, counting from 1. The header, blank lines and rows whose cells are
  all empty are not counted, so it can differ from the line number.
- **Failed row:** a row that was not written, with its row number, what the record held, and its errors.
- **Origin:** who found a mistake: `schema` (Pipeforge's check of the table's limits), `model` (your model) or
  `database` (the database refused the write).

## What you give

```ruby
totals = migration.run(mode: :dry_run, mapped_columns: mapped_columns) do |chunk_result|
  chunk_result.failed_rows.each { |failed_row| puts failed_row.to_h }
end
```

| Argument | Meaning |
|---|---|
| `mode:` | `:dry_run` or `:run`. Nothing else is accepted: not `"dry_run"`, not `:dryrun`. |
| `mapped_columns:` | the same Hash as for [measuring values](measuring-values.md#what-you-give), with the same rules |
| `offset:` | data rows to skip before the first one processed; `0` by default. A whole number of at least 0. |
| `chunk_size:` | rows in a chunk; the `execution.chunk_size` setting (2000) by default. A whole number of at least 1. |
| block | optional; called with each chunk's result as soon as the chunk is done |

## What can go wrong before any row is read

The checks run in this order, and nothing is read, written or opened until they pass:

| Raised | When |
|---|---|
| `ArgumentError` | a wrong `mode`, `offset` or `chunk_size`. One message lists each wrong one, for example `mode must be :dry_run or :run, got :dryrun; offset must be a whole number of at least 0, got -1`. |
| `ArgumentError` | the mapped columns have the wrong shape ([the rules](measuring-values.md#what-can-go-wrong)) |
| `Pipeforge::InvalidMappedColumnsError` | the mapped columns don't fit the file or the table: `target_column_not_in_schema`, `column_missing_source_column`, `mapped_column_not_in_file`, `required_column_unmapped` |

## What can stop a run part of the way

| Raised | When | What stays in your table |
|---|---|---|
| `Pipeforge::Source::Error` | a row can't be parsed (`malformed_row`) or has more cells than the header (`source_row_too_long`), with its `line` | `:run`: every row written before it. `:dry_run`: nothing. |
| an exception from your block or your model | your code raised | the same as above |

A row that fails a check is never raised: it becomes a failed row and the run goes on.

## What you get back

`run` returns a `Pipeforge::RunProcessor::RunResult`. The block receives a `ChunkResult` for each chunk:

```text
RunResult (returned by run)
├── processed_rows_count     Integer
├── valid_rows_count         Integer, the rows written
└── failed_rows_count        Integer

ChunkResult (given to the block)
├── first_row_number         Integer, the row number of the chunk's first row
├── last_row_number          Integer, the row number of the chunk's last row
├── processed_rows_count     Integer
├── valid_rows_count         Integer
├── failed_rows_count        Integer
└── failed_rows              Array of FailedRow, in file order
    ├── row_number           Integer
    ├── attributes           Hash: column name => value, as JSON types
    └── errors               Array of ColumnError, at most one for each column
        ├── origin               Symbol: :schema, :model or :database
        ├── code                 Symbol, for example :value_too_long
        ├── kind                 Symbol or nil: which case of the code
        ├── target_column_name   String, or nil for the row as a whole and for any database error
        ├── message              String, for a person; its wording can change
        ├── details              Hash of facts, for example {length: 34, max_length: 20}
        └── value                the value that failed, as a JSON type, or nil
```

- `processed_rows_count` is always `valid_rows_count + failed_rows_count`: every row is accounted for.
- `attributes` is what your model's record held when the row failed: every column of the record, including those you
  did not map (the primary key shows as `nil`), cast to the column's type and after your callbacks. A decimal or a
  date is a text. A value the record couldn't be given is not here; it is in the error's `value`.
- `failed_row.to_h` and `chunk_result.to_h` give plain Hashes. Ruby keeps `origin`, `code` and `kind` as Symbols;
  `JSON.generate` turns them into text.

One failed row, as `failed_row.to_h` gives it (shortened):

```ruby
{
  row_number: 4,
  attributes: {"id" => nil, "email" => "ravi@example.com", "salary" => "8500000.0", "status" => "active"},
  errors: [
    {origin: :schema, code: :value_out_of_range, kind: :digits, target_column_name: "salary",
     message: "salary: the value has more than 6 digits before the point",
     details: {allowed_digits: 6}, value: "8500000.0"}
  ]
}
```

## What happens to each row

```mermaid
flowchart TB
    A["Row of the file"] --> B["1. Apply the mapped columns and value mappings.<br/>A blank result is left out, so the column's default fills it."]
    B --> C["2. Build a record of your model with the cast values.<br/>A value it can't be given becomes value_not_accepted."]
    C --> D["3. Preload the parents of the chunk's records (once per chunk)"]
    D --> E["4. Run your validations and callbacks: valid?"]
    E --> F["5. Check the table's limits on what the record holds now"]
    F --> G{"Any error?"}
    G -- yes --> H["Failed row"]
    G -- no --> I["6. save!(validate: false) in its own transaction"]
    I -- "database refuses" --> H
    I -- written --> J["Valid row"]
```

- Steps 4 to 6 run for one row before the next row starts, so your uniqueness validation also catches two rows of the
  file with the same value.
- Step 5 runs after your validations because callbacks and casting can change a value. A decimal rounded to its scale
  can gain a digit before the point.
- The first error of a column is kept and later ones for that column are dropped, so a failed row has at most one error
  for each column. The model's errors come before the schema's.
- When the database refuses a row, that row's errors are replaced by the database's one error.

## Reading an error

Build your code on `code` and `kind`. `message` is for a person and may be reworded. `details` holds the facts of the
mistake; its `native_message` is your model's or your database's own text.

| `code` | `kind` | Origin | Meaning | `details` |
|---|---|---|---|---|
| `value_missing` | | schema, model, database | required but empty: a NOT NULL column with no default, a presence validation, or an empty foreign key of a required `belongs_to` | `native_message` from model or database |
| `value_not_accepted` | `not_castable` | model | the column's type can't read the value (a date not in the calendar, a text that is not JSON in a json column) | |
| | `enum_label` | model | not a label of the model's enum (the stored number of a label is not a label) | |
| | `polymorphic_type` | model | the type column of a polymorphic association names no model of the application | |
| `value_too_long` | | schema, model, database | longer than the column or the length validation allows | `length`, `max_length` when known; `native_message` |
| `value_out_of_range` | `bytes` | schema | a whole number outside the column's size | `bytes` |
| | `digits` | schema | a decimal with too many digits before the point | `allowed_digits` |
| | `float` | schema | a float that is infinite or larger than the column holds | |
| | | database | the database refused the number as out of range | `native_message` |
| `value_not_allowed` | | schema | not a label of the enum. With the ActiveRecord adapter you will see `value_not_accepted` (`enum_label`) instead, because the record is never given such a value. | `labels` |
| `value_not_unique` | | model, database | a uniqueness validation, or a unique index, found the value in another row (including one written earlier in this run) | `native_message` |
| `parent_missing` | | model, database | a required `belongs_to` has a foreign key value that no parent row has, or the database's foreign key refused it | `native_message` |
| `value_invalid` | | model | any other validation of your model (a format, an inclusion, a custom rule), or a mistake on the record as a whole | `native_message`, `error_type` (the validation's type, such as `:inclusion`) |
| | `save_stopped` | model | a callback stopped the save (`throw :abort`) | `native_message` |
| `database_error` | | database | any other refusal, such as a check constraint | `native_message` |

An error with origin `database` never has a `target_column_name` or a `value`: the column is not worked out from the
database's message, which differs between databases. The model's error for the record as a whole (`errors.add(:base,
...)`) has no column either.

Two mistakes have different names here and in [measuring values](measuring-values.md#what-you-get-back): a value the
type can't read is `value_not_castable` there and `value_not_accepted` (`not_castable`) here, and a value that is not an
enum label is `value_not_allowed` there and `value_not_accepted` (`enum_label`) here.

## What this step promises

- Every processed row is either written or given to your block as a failed row.
- A dry run reports the same failed rows and the same totals as a run, for the same file, mapping and table.
- A dry run leaves your tables as they were.
- Rows are processed one at a time, in file order.
- One chunk is held in memory. Pipeforge writes no report and no file.

## Dry run and run

| | `:run` | `:dry_run` |
|---|---|---|
| Each row that passes | written and committed in its own transaction | written in a savepoint inside one outer transaction |
| A row the database refuses | undone alone; the run goes on | rolled back to its savepoint; the run goes on |
| At the end | the written rows stay | the outer transaction is rolled back |
| Inside a transaction you opened | each row is a savepoint in yours | the dry run is a savepoint in yours, and it is undone; what you wrote before it stays |

What a dry run still does:

- Your `before_save` and `after_save` callbacks run. A callback that calls another service really calls it.
- Your block runs inside the transaction that is rolled back. Anything it writes to the same database is rolled back
  too, or waits on the dry run's locks. Store failed rows somewhere else, or after `run` returns.
- The database still hands out ids, and a rollback doesn't give them back.
- The rows it writes, and the parent rows its foreign keys point to, stay locked until it ends. On a busy table, run it
  when traffic is low or in slices with `offset`.

## Continuing a run

Keep the last row number of each chunk. If the run stops, pass the last one you kept as `offset:`:

```ruby
last_row_number = 0
migration.run(mode: :run, mapped_columns: mapped_columns) do |chunk_result|
  last_row_number = chunk_result.last_row_number
end

# after a crash:
migration.run(mode: :run, mapped_columns: mapped_columns, offset: last_row_number)
```

Row numbers stay the same after a resume, because they count from the start of the file. Pipeforge doesn't check that
the file or the mapping is unchanged: that is yours to check. Rows are committed one at a time, so a run that stopped
inside a chunk has already stored some rows of it. When you continue, those fail as `value_not_unique` if your model or
table has a unique rule, and are stored twice if neither has one.

An `offset` past the end of the file is not an error: nothing is processed and the totals are 0.

## Limits of this step

- Rows are inserted, one at a time. Nothing is updated, and there is no batch loading yet.
- The parents of a chunk are loaded before any of its rows is written. With a required `belongs_to`, a row whose
  parent is written by an earlier row of the same chunk (a `manager_id` pointing at a manager in the same file) fails
  as `parent_missing`. A parent in an earlier chunk is found, so `chunk_size: 1` avoids it, at the cost of one preload
  for each row.
- The limits are checked before `save!`. A `before_save` callback that then sets a whole number too large for its
  column makes ActiveRecord raise `ActiveModel::RangeError`, which stops the run; it is not turned into a failed row.

## Using it well

- Dry run until the failed rows are the ones you expect, then run.
- Store failed rows in your block if a person needs to fix them. Pipeforge doesn't keep them. They hold the row's values, which
  can be personal data, so store them where such data may be kept.
- Use a smaller `chunk_size` to see progress sooner and to repeat less work after a crash.

Previous: [measuring values](measuring-values.md). Settings: [configuration](configuration.md). Every code:
[errors](errors.md).
