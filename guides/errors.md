# Errors

Pipeforge tells three kinds of problem apart, and each reaches you in a different way. This page explains the three,
lists every code with its message, and shows how to handle them in your program.

## Words used here

- **Raised:** stops the call with a Ruby exception, which you `rescue`.
- **Code:** a Symbol that names a mistake, such as `:mapped_column_not_in_file`. Codes are stable: build your program on
  them, not on the wording of a message, which may change.
- **Kind:** a second Symbol for one case of a code, for example `:bytes` for an integer too large for its column, or
  `nil`.
- **Origin:** who found a row's error: `:schema` (Pipeforge's check of the table's limits), `:model` (your model) or
  `:database`.
- **Failed row:** a row of the file that was not written. It isn't raised; it is given to your `run` block.

## The three kinds

| Kind of problem | How you get it | Has a code? |
|---|---|---|
| A mistake in your **call or settings**: a wrong argument, mapped columns of the wrong shape, a bad settings file, a source object missing a method | a plain `ArgumentError`, with every mistake in its message | no: fix the code you wrote |
| A problem with your **data**: the file, the mapping against the file and the table, the model | a `Pipeforge::Error`, raised | yes: `error.codes`, and `error.errors` with the fields of each |
| A **row** that can't be written | a `FailedRow` in your `run` block | yes: `code` and `kind` on each of its errors |

Pipeforge collects mistakes before it raises: one error lists every mistake it could find, so you fix them in one
round. It stops at the first mistake only when nothing after it can be checked (a settings file that isn't YAML,
mapped columns that aren't a Hash, a file with no header).

## Raised data errors

Every one is a `Pipeforge::Error`. It has `errors`, a list with one entry for each mistake, and `codes`, the codes in
order. Its message is the messages of its entries, joined with `"; "`.

```ruby
begin
  migration.run(mode: :dry_run, mapped_columns: mapped_columns)
rescue Pipeforge::InvalidMappedColumnsError => error
  error.codes   # => [:mapped_column_not_in_file, :required_column_unmapped]
  error.errors  # => [{code: :mapped_column_not_in_file, message: "email is mapped to the source column Mail, which is not in the file",
                #      target_column_name: "email", source_column_name: "Mail"}, ...]
  error.message # the messages of the entries joined with "; "
end
```

### `Pipeforge::Source::Error`

The source file can't be used. An unusable header is raised by `Migration.new`, before the database is asked anything.
A bad row is raised when the row is read, which can be part of the way through `analyze_column_values` or `run`
([what a stopped run leaves behind](running-the-migration.md#what-can-stop-a-run-part-of-the-way)).

| Code | Fields | Message |
|---|---|---|
| `source_empty` | | `the source has no header row to read` (a file with a header and no data rows is not an error) |
| `source_header_blank` | `position` | `header cell N is blank` |
| `source_header_duplicated` | `source_column_name` | `column name NAME appears N times` |
| `malformed_row` | `line` | `malformed CSV at line N: REASON`, for example a quote that is never closed |
| `source_row_too_long` | `line` | `the row at line N has more cells than the header`, usually an unquoted comma |

A row with fewer cells than the header is not an error: the missing cells are empty. More in
[matching columns](matching-columns.md#what-can-go-wrong-when-you-build-it).

### `Pipeforge::TargetSchemaError`

Raised by `Migration.new` when the target model can't be used.

| Code | Fields | Message |
|---|---|---|
| `model_not_found` | `model_name` | `no loaded model is named NAME; the model must be loaded before the schema is read` |
| `target_table_not_found` | `table_name` | `table TABLE of MODEL does not exist in the database` |

### `Pipeforge::InvalidMappedColumnsError`

Raised by `analyze_column_values` and `run` when the mapped columns don't fit the file or the table. Every mistake is
listed. More in [measuring values](measuring-values.md#what-can-go-wrong).

| Code | Fields | Message |
|---|---|---|
| `target_column_not_in_schema` | `target_column_name` | `NAME is not a column of the target table that can be loaded` (also a primary key, an ignored, generated or array column) |
| `column_missing_source_column` | `target_column_name` | `NAME has no source_column_name` |
| `mapped_column_not_in_file` | `target_column_name`, `source_column_name` | `NAME is mapped to the source column COLUMN, which is not in the file` |
| `required_column_unmapped` | `target_column_name` | `NAME is required but no source column is mapped to it` |

`analyze_headers` raises nothing: the header and the model were checked when the migration was built.

## Errors of a failed row

Each error of a failed row is a `ColumnError` with seven fields: `origin`, `code`, `kind`, `target_column_name`,
`message`, `details` and `value`. `details` holds the facts of the mistake; `native_message` in it is the text of the
model or the database. A failed row has at most one error for each column, and the first error found for a column is
the one kept.

| `code` | `kind` | Origin | Meaning |
|---|---|---|---|
| `value_missing` | | schema, model, database | the column needs a value and has none: a required column is empty, a presence validation, or NOT NULL |
| `parent_missing` | | model, database | the value points to a parent row that doesn't exist: a required `belongs_to`, or a foreign key |
| `value_not_unique` | | model, database | a row with this value exists, including one written earlier in the same run: a uniqueness validation, or a unique index |
| `value_too_long` | | schema, model, database | the text is longer than the column allows |
| `value_out_of_range` | `bytes` | schema | an integer doesn't fit the size of its column |
| `value_out_of_range` | `digits` | schema | a decimal has more digits before the point than `precision - scale` |
| `value_out_of_range` | `float` | schema | a float is infinite or larger than its column holds |
| `value_out_of_range` | | database | the database refused a number as out of range |
| `value_not_allowed` | | schema | the value is not one of the labels of an enum column |
| `value_not_accepted` | `not_castable` | model | the column's type can't read the value: a date that is not in the calendar, a text that is not JSON |
| `value_not_accepted` | `enum_label` | model | the value is not a label of an enum column |
| `value_not_accepted` | `polymorphic_type` | model | the type of a polymorphic association names no model of the application |
| `value_invalid` | | model | another validation of the model refused the value; `native_message` has its text |
| `value_invalid` | `save_stopped` | model | a callback of the model stopped the save |
| `database_error` | | database | the database refused the row for another reason; `native_message` has its text |

`target_column_name` is `nil` for an error about the row as a whole, and for every error the database reports, because
the database's message is not read to work out the column. The `details` of each code, and examples:
[reading an error](running-the-migration.md#reading-an-error). Which of your model's errors and which database
exceptions give which code: [the ActiveRecord adapter](activerecord-adapter.md).

## Reasons in the column values result

`analyze_column_values` writes nothing and raises nothing for a value that doesn't fit. Each listed value that doesn't
fit its column has a `reason`. The same value gives these errors in a run:

| `reason` | Meaning | The same value in a run |
|---|---|---|
| `value_not_castable` | the column's type can't read the text | `value_not_accepted`, kind `not_castable` |
| `value_too_long` | longer than the column allows | `value_too_long`, origin `schema` |
| `value_out_of_range` | a number the column can't hold | `value_out_of_range`, origin `schema`, with its kind |
| `value_not_allowed` | not one of the labels of the enum | `value_not_accepted`, kind `enum_label` |

More in [measuring values](measuring-values.md#what-you-get-back).

## `ArgumentError` messages

These have no code, because they are mistakes in the program that makes the call, not in your data. Several mistakes of
one call are listed in the same message, separated by `"; "`.

| Raised by | When | Message |
|---|---|---|
| `run` | `mode` is wrong | `mode must be :dry_run or :run, got :dryrun` |
| `run` | `offset` is wrong | `offset must be a whole number of at least 0, got -1` |
| `run` | `chunk_size` is wrong | `chunk_size must be a whole number of at least 1, got 0` |
| `analyze_column_values`, `run` | `mapped_columns` is not a Hash | `mapped_columns must be a Hash of target column name => entry, got Array` |
| the same | a key is not a Symbol or a String | `the key 1 of mapped_columns must be a Symbol or a String` |
| the same | an entry is not a Hash | `email must be given as {source_column_name: ...}, got String` |
| the same | an entry has an unknown key | `email has the unknown key :mapping; the keys are :source_column_name and :value_mapping` |
| the same | a `value_mapping` is not a Hash | `the value_mapping of email must be a Hash of value in the file => value to load, got String` |
| `Migration.new` | the source object lacks a method | `the source must respond to read, rewind, seek; it does not respond to seek` |
| `require "pipeforge"` | the settings file can't be used | see [settings](configuration.md#mistakes-in-the-file) |

`require "pipeforge"` can also raise a `LoadError` when the adapter's library is missing or its version is out of
range ([settings](configuration.md#the-adapter-and-its-library)). The run guide lists the argument checks of `run` in
[what can go wrong before any row is read](running-the-migration.md#what-can-go-wrong-before-any-row-is-read).

## Handling codes in your program

Write your handling on the code and the kind, never on the message:

```ruby
migration.run(mode: :dry_run, mapped_columns: mapped_columns) do |chunk_result|
  chunk_result.failed_rows.each do |failed_row|
    failed_row.errors.each do |error|
      case error.code
      when :value_not_unique then review_duplicate(failed_row)
      when :value_missing then ask_for_a_value(error.target_column_name)
      else keep_for_review(failed_row, error)
      end
    end
  end
end
```

`failed_row.to_h` and `error.to_h` give plain JSON types, ready to store. The Symbols become text when you write them
to JSON. Store the failed rows from inside the block: `run` returns only the totals.
