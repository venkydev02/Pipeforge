# Running the migration: `run`

This step loads the rows, and tells you for every row that was not loaded what was wrong with it. It does not need the earlier steps to have been called.

## Terms

- Dry run: the same checks and writes as a real run, inside one transaction that is rolled back at the end.
- Chunk: a group of rows that are read and processed together.
- Failed row: a row that was not loaded.

## What you give

```ruby
totals = migration.run(mode: :dry_run, mapped_columns: mapped_columns) do |chunk_result|
  chunk_result.failed_rows.each { |failed_row| puts failed_row.to_h }
end
```

| Argument | Meaning |
|---|---|
| `mode:` | `:dry_run` or `:run` |
| `mapped_columns:` | as for [measuring values](measuring-values.md) |
| `offset:` | rows to skip before the first one processed; 0 by default |
| `chunk_size:` | rows in a chunk; the `execution.chunk_size` setting (2000) by default |
| block | called with the result of each chunk; optional |

A wrong `mode`, `offset` or `chunk_size` raises one `ArgumentError` that names each of them. The mapped columns are checked next. Nothing is read or written until both pass.

## What you get back

`run` returns a `Pipeforge::RunProcessor::RunResult`. The block receives a `ChunkResult` for each chunk, as soon as the chunk is done:

```text
RunResult (returned by run)
├── processed_rows_count     Integer
├── valid_rows_count         Integer, the rows loaded
└── failed_rows_count        Integer

ChunkResult (given to the block)
├── first_row_number         Integer, the first data row of the chunk
├── last_row_number          Integer, the last data row of the chunk
├── processed_rows_count     Integer
├── valid_rows_count         Integer
├── failed_rows_count        Integer
└── failed_rows              Array of FailedRow, in file order
    ├── row_number           Integer
    ├── attributes           Hash: column name => value, after casting and callbacks;
    │                        every column of the record, also those you did not map
    └── errors               Array of ColumnError, at most one for each column
        ├── origin               Symbol: :schema, :model or :database
        ├── code                 Symbol, for example :value_too_long
        ├── kind                 Symbol, or nil
        ├── target_column_name   String, or nil for the row as a whole and for a database error
        ├── message              String, for a person; its wording can change
        ├── details              Hash of facts, for example {length: 34, max_length: 20}
        └── value                the value that failed, or nil
```

Ruby holds `origin`, `code` and `kind` as Symbols. `to_h` keeps the Symbols, and JSON turns them into text. `failed_row.to_h` is what you store.

A row number counts data rows from the start of the file, the first one being 1. The header, blank lines and rows with only empty cells are not counted, so it can differ from the line number.

## What the step promises

- Every processed row is either loaded or given to your block as a failed row.
- A dry run reports the same failed rows and totals as a real run, for the same data and the same table.
- A dry run leaves your tables as they were.
- Rows are processed one at a time, in file order, so your uniqueness validation also catches two rows of the file with the same value.
- One chunk is held in memory. Pipeforge writes no report file.

## What happens to a row

1. Your value mapping is applied. A column whose value is empty is left out, so the column's default fills it.
2. The values are cast and given to a new record of your model. A value the model cannot be given is an error for its column.
3. Your validations and callbacks run (`valid?`).
4. The limits of the table are checked on what the record now holds.
5. A row with no error is saved with `save!(validate: false)` in its own transaction. A row the database refuses becomes a failed row, and the run goes on.

Parent rows are loaded once for each chunk, so `belongs_to` checks do not query once for each row.

## Reading an error

Each error has seven fields: `origin`, `code`, `kind`, `target_column_name`, `message`, `details` and `value`.

| `origin` | Who refused the row |
|---|---|
| `schema` | Pipeforge, from the table and your enums |
| `model` | your model, when building, validating or saving the record |
| `database` | the database, when writing |

| `code` | Meaning | `kind` |
|---|---|---|
| `value_missing` | required but empty | |
| `value_not_accepted` | the model cannot be given the value | `not_castable`, `enum_label`, `polymorphic_type` |
| `value_too_long` | longer than allowed | |
| `value_out_of_range` | outside what the column holds | `bytes`, `digits`, `float` |
| `value_not_unique` | a row with the same value exists | |
| `parent_missing` | the parent row does not exist | |
| `value_invalid` | another validation refused it | `save_stopped` when a callback stopped the save |
| `database_error` | any other refusal of the database | |

Some mistakes have another name here than in the value analysis: a text the type cannot read is `value_not_castable` there and `value_not_accepted` here, and so is a value that is not an enum label (`value_not_allowed` there).

Build your code on `code` and `kind`. `message` is for a person and its wording can change. `details` holds the facts, and `native_message` in it is your model's or your database's own text.

An error from the database has no `target_column_name`.

## Errors that stop the run

| Raised | When |
|---|---|
| `ArgumentError` | a wrong `mode`, `offset` or `chunk_size`, or mapped columns of the wrong shape |
| `Pipeforge::InvalidMappedColumnsError` | the mapped columns do not fit the file or the table |
| `Pipeforge::Source::Error` | a row cannot be parsed or has more cells than the header |

A bad row of the file can stop a run part of the way. In a `:run`, the rows of earlier chunks stay in the table. In a dry run, nothing stays.

## Continuing a run

Keep the last row number of each chunk. If the run stops, pass the last one you kept as `offset:`:

```ruby
last_row_number = 0
migration.run(mode: :run, mapped_columns: mapped_columns) do |chunk_result|
  last_row_number = chunk_result.last_row_number
end

migration.run(mode: :run, mapped_columns: mapped_columns, offset: last_row_number)
```

Rows are committed one at a time, so a run stopped inside a chunk has already stored some rows of it. When you continue, those fail as repeats if your model or table has a unique rule, and are stored twice if neither has one.

## What a dry run still does

- Your `before_save` and `after_save` callbacks run. A callback that calls another service will really call it.
- Your block runs inside the transaction that is rolled back, so anything it writes to the database is rolled back too.
- The database still hands out ids, which are not given back by a rollback.

## Getting the most from it

- Dry run until the failed rows are the ones you expect, then run.
- Store failed rows in your block if a person needs to fix them; they are not kept for you.
- Use a smaller `chunk_size` to see progress sooner and to lose less work if a run stops.

Previous: [measuring values](measuring-values.md).
