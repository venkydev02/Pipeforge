# Measuring values: `analyze_column_values`

This step answers "will the values in each column fit, and which ones need translating?" It reads the whole file once,
measures every mapped column the way your model would load it, and writes nothing.

## Words used here

- **Mapped columns:** a Hash you write that says which source column fills which target column.
- **Value mapping:** part of one entry of the mapped columns. It rewrites values of the file before they are loaded,
  for example `{"Left" => "inactive"}`.
- **Mapped value:** what a value of the file becomes after the value mapping: what the mapping gives, or the value
  itself when the mapping has no entry for it.
- **Cast:** what your model turns a mapped value into for the column's type, for example `"31"` into `31`.
- **Distinct value:** one different text of a column, with how many times it appears.
- **Compatible:** a value the column accepts: the model can cast it and the cast value is within the column's limits.

## What you give

```ruby
mapped_columns = {
  email: {source_column_name: "Email"},
  status: {source_column_name: "Status", value_mapping: {"Working" => "active", "Left" => "inactive"}},
  salary: {source_column_name: "Salary", value_mapping: {"N/A" => nil}}
}
analysis = migration.analyze_column_values(mapped_columns: mapped_columns)
```

The rules of `mapped_columns`, which `run` follows too:

- The keys are target column names, as Symbols or Strings. A Hash read back with `JSON.parse` works as it is.
- Each entry has `source_column_name:` and, if you want one, `value_mapping:`. Any other key is a mistake, so a typo
  such as `value_maping:` is reported and not silently ignored.
- `value_mapping: nil` and leaving the key out both mean no mapping.
- The keys of a value mapping are values as they appear in the file, compared as text after the cell is trimmed. A key
  written as `1` is read as `"1"`. Case counts: `"left"` doesn't match `Left`. When two keys give the same text, the
  later one is used.
- A value mapping may give any value: a text, a number, `true` or `false`, `nil`, a Hash or an Array (for a JSON
  column).
- One source column may fill several target columns. It is measured once for each.
- Every required target column needs an entry. A column is required when it is NOT NULL and has no default, in the
  table or in the model; the timestamps that Rails fills itself are not required.
- Your Hash is never changed.

### What can go wrong

The shape is checked first, then the fit with the file and the table. Nothing is read until both pass.

| Raised | Code | When |
|---|---|---|
| `ArgumentError` | — | `mapped_columns` is not a Hash (reported alone) |
| `ArgumentError` | — | a key is not a Symbol or a String, an entry is not a Hash, an entry has a key other than `source_column_name` and `value_mapping`, or a `value_mapping` is neither a Hash nor `nil`. Every such mistake is in one message. |
| `Pipeforge::InvalidMappedColumnsError` | `target_column_not_in_schema` | the key is not a target column (it does not exist, or it is the primary key, an ignored, generated or array column). Field: `target_column_name`. |
| | `column_missing_source_column` | an entry has no `source_column_name`. Field: `target_column_name`. |
| | `mapped_column_not_in_file` | the source column is not in the header. Fields: `target_column_name`, `source_column_name`. |
| | `required_column_unmapped` | a required target column has no entry. Field: `target_column_name`. |
| `Pipeforge::Source::Error` | `malformed_row` | a row can't be parsed, for example an unclosed quote. Field: `line`. |
| | `source_row_too_long` | a row has more cells than the header. Field: `line`. |

The mistakes of `InvalidMappedColumnsError` are collected: for each entry in your order, the target column, then its
source column; then every required column with no entry. `error.codes` lists them and `error.errors` gives the fields
of each, so you can fix them all in one round.

## What you get back

A `Pipeforge::ColumnValueAnalyzer::Result`:

```text
ColumnValueAnalyzer::Result
├── row_count                   Integer, the data rows read
└── column_summaries            Hash, keyed by the target column name as a String, in the order of your entries
    └── one ColumnSummary per mapped column
        ├── source_column_name      String
        ├── position                Integer, the source column's place in the header, starting at 1
        ├── empty                   Integer, the cells counted as empty
        ├── value_mapping           Hash, the mapping that was applied, with text keys ({} for none)
        └── distinct_values
            ├── compatible              Array of CompatibleValue, most frequent first
            │   ├── value                 the text in the file
            │   ├── count                 how often it appears
            │   ├── mapping_applied       whether your mapping had an entry for it
            │   ├── mapped_value          what would be loaded, before the cast
            │   └── casted_to             what the model makes of mapped_value, in JSON types
            ├── incompatible            Array of IncompatibleValue, most frequent first
            │   └── the same fields, and
            │       └── reason            Symbol, one of the codes below
            ├── compatible_count        Integer, the sum of the counts of compatible
            └── incompatible_count      Integer, the sum of the counts of incompatible
```

`analysis.to_h` gives the same data as plain Hashes, Arrays and text, ready for JSON.

- Values with the same count are listed in the order they first appear, so the lists are the same on every run.
- The non-empty cells of a column are `compatible_count + incompatible_count`, and adding `empty` gives `row_count`.
- `casted_to` is in JSON types: a decimal is a text (`"85000.0"`), a date is `"2024-02-03"`, a time has its offset
  (`"2024-02-03T10:00:00.000+05:30"`). It is `nil` for the JSON `null` and for a value the type can't read.
- `reason` is one of:

| `reason` | Meaning |
|---|---|
| `value_not_castable` | the type can't read the value: a date not in the calendar (`2023-02-30`), a text that is not JSON in a json column |
| `value_too_long` | longer than the column's `max_length`, counted in characters |
| `value_out_of_range` | a whole number too large for the column's bytes (from 0 for an unsigned column), a decimal with more digits before the point than `precision - scale` once rounded to the scale, or a float past what the column holds (`1e9999` is infinity) |
| `value_not_allowed` | not one of the labels of the model's enum |

## How each value is measured

1. A cell that is empty, or only spaces, counts as `empty` and is not listed. An empty cell can't be mapped to a
   value.
2. The value mapping is applied. A value mapped to `nil`, an empty text or an empty collection counts as `empty`.
   `false` and `0` are values, not empty.
3. A value already listed is only counted again.
4. A new value is cast by your model's type for the column, through the adapter. A value it can't read is incompatible
   with `value_not_castable`.
5. The cast value is checked against the column's limits. Over a limit: incompatible, with that limit's code.
   Otherwise compatible.

Only the types below have limits; a boolean, a date, a time, a uuid or a json column has none, so any value the model
can read fits.

| Type | Limit checked |
|---|---|
| `string`, `text` | the length, when the column has a `max_length` |
| `integer` | the size in bytes (4 when the column gives none), signed or unsigned |
| `decimal` | digits before the point, after rounding to the scale |
| `float` | not infinite, and no larger than single precision (a `limit` of 24 or less) or double precision holds |
| an enum column | the value's text is one of the labels |

## The cast is your model's

Pipeforge casts a value the way your model would, so that this step and the run agree. ActiveRecord is lenient, and
some results may surprise you:

| Column type | Text in the file | What it becomes | Listed as |
|---|---|---|---|
| integer | `thirty` | 0 | compatible |
| integer | `1,000` | 1 | compatible |
| decimal | `N/A` | 0.0 | compatible |
| boolean | `no` | `true` | compatible |
| boolean | `false` | `false` | compatible |
| date | `Feb 3, 2024` | 2024-02-03 | compatible |
| date | `2023-02-30` | cannot be read | incompatible, `value_not_castable` |
| json | `{"a":1}` | the object `{"a" => 1}` | compatible |
| json | `null` | the JSON null, loaded as an empty column | compatible, `casted_to: nil` |
| json | `{oops` | cannot be read | incompatible, `value_not_castable` |

So a count of compatible values does not mean "loads as intended". Before you trust it, compare `value` with
`casted_to`:

```ruby
salary = analysis.column_summaries["salary"].distinct_values
salary.compatible.each { |listed_value| puts "#{listed_value.value} -> #{listed_value.casted_to}" }
# 85000.00 -> 85000.0
# N/A -> 0.0        <- would give a salary of zero
```

**Enums.** An enum column accepts its labels and nothing else. The number the database stores for a label, such as
`1`, is `value_not_allowed`. Map it to the label: `{"1" => "on_leave"}`.

**JSON columns.** A text is read as JSON, so the column stores the object and not a quoted string. To load the JSON
string `unknown`, map to `"\"unknown\""`. A Hash or an Array given by a value mapping is used as it is.

## What this step promises

- Each value is measured as what would be loaded: your mapping first, then your model's cast, then the column's
  limits. The run uses the same cast and the same limit checks, so the two can't disagree about a limit.
- Every distinct value is listed. The lists are never cut short.
- Only the file and the structure of your model are read. No row of your table is read and nothing is written.
- The file is read again on every call, so you can edit a mapping and measure again.
- A file with no data rows is not an error: every mapped column comes back with zero counts.

## What it does not check

It judges one value at a time against its column. It does not run your validations, look for repeated values, or check
that a parent row exists. A [dry run](running-the-migration.md) does all three.

## Using the result

- Every `incompatible` value needs a decision: map it to something that fits, or accept that its row will fail.
- An incompatible value with `mapping_applied: false` still needs a mapping. One with `mapping_applied: true` has a
  mapping that doesn't fit.
- Read the keys for your value mapping from `value`: it is the text exactly as the file has it.
- A file that names a parent (`Engineering`) where the table needs an id: map each name to the id yourself. Parents are
  never looked up by name.
- Mapping a value to `nil` on a column with a default loads the default, not an empty value.
- The lists hold real values of the file, which can be personal data (every name of a column of names). Pipeforge
  keeps them in memory only and sends them nowhere; treat the result as sensitive wherever you store or show it.
- Memory grows with the number of distinct values. A column of unique ids keeps one entry for each row, so leave out
  columns you don't need to inspect: `run` doesn't need this step.

Previous: [matching columns](matching-columns.md). Next: [running the migration](running-the-migration.md).
