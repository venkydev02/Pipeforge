# Measuring values: `analyze_column_values`

This step answers "will the values in each column fit, and which ones need translating?" It reads the whole file once and writes nothing.

## Terms

- Mapped columns: a Hash you write that says which source column fills which target column.
- Value mapping: part of one entry of the mapped columns. It rewrites values of the file before they are loaded.
- Cast: what your model turns a text into for a column's type, for example `"31"` into 31.
- Distinct values: each different text of a column, with how often it appears.

## What you give

```ruby
mapped_columns = {
  email: {source_column_name: "Email"},
  status: {source_column_name: "Status", value_mapping: {"Left" => "inactive"}},
  salary: {source_column_name: "Salary", value_mapping: {"N/A" => nil}}
}
analysis = migration.analyze_column_values(mapped_columns: mapped_columns)
```

- Keys are target column names, as Symbols or Strings. A Hash read with `JSON.parse` works as it is.
- Each entry has `source_column_name` and, if you want, `value_mapping`. Any other key is an error.
- The keys of a value mapping are texts as they appear in the file. A key such as `1` is read as `"1"`.
- One source column may fill several target columns.
- Every required target column needs an entry. A column is required when it is NOT NULL and has no default, in the table or the model; timestamps that Rails fills do not count.
- Your Hash is not changed.

## What you get back

`analysis` is a `Pipeforge::ColumnValueAnalyzer::Result`:

```text
ColumnValueAnalyzer::Result
├── row_count                   Integer, the data rows read
└── column_summaries            Hash, keyed by the target column name as a String
    └── one ColumnSummary per mapped column
        ├── source_column_name      String
        ├── position                Integer, starting at 1
        ├── empty                   Integer, the empty cells
        ├── value_mapping           Hash, the mapping that was applied
        └── distinct_values
            ├── compatible              Array of CompatibleValue, most frequent first
            │   ├── value                 the text in the file
            │   ├── count                 how often it appears
            │   ├── mapping_applied       whether your mapping had an entry for it
            │   ├── mapped_value          what would be loaded
            │   └── casted_to             what the model makes of mapped_value; nil for the JSON null
            ├── incompatible            Array of IncompatibleValue, most frequent first
            │   └── the same fields as a CompatibleValue, and also
            │       ├── casted_to         nil when the type cannot read the value
            │       └── reason            Symbol, one of the codes below
            ├── compatible_count        Integer, the sum of the counts of compatible
            └── incompatible_count      Integer, the sum of the counts of incompatible
```

`analysis.to_h` gives the same data as plain Hashes, Arrays and text, ready for JSON. The `reason` codes are:

| `reason` | Meaning |
|---|---|
| `value_not_castable` | the type cannot read it, for example a date that is not in the calendar |
| `value_too_long` | longer than the column's length, counted in characters |
| `value_out_of_range` | a number too large or too small for the column |
| `value_not_allowed` | not one of the labels of the enum |

## What the step promises

- Each value is measured as what would be loaded: your mapping first, then your model's cast, then the limits of the column.
- Every distinct value is listed. The lists are not cut short.
- A value that is empty, or that your mapping turns into `nil` or an empty text, counts as `empty` and is not listed. `false` and `0` are not empty.
- Only the file and the structure of your model are read. No row of your table is read and nothing is written.
- The file is read again on every call, so you can edit a mapping and measure again.
- Mistakes in the mapped columns are reported together, so you fix them in one round.

## What it does not check

It judges one value at a time against its column. It does not run your validations, look for repeated values, or check that a parent row exists. A [dry run](running-the-migration.md) does all three.

## The cast is your model's

Pipeforge casts a value the way your model would, so that this step and the run agree. ActiveRecord is lenient, and some results may surprise you:

| Column type | Text in the file | What it becomes |
|---|---|---|
| integer | `thirty` | 0 |
| integer | `1,000` | 1 |
| decimal | `N/A` | 0.0 |
| boolean | `no` | `true` |
| boolean | `false` | `false` |
| date | `Feb 3, 2024` | 2024-02-03 |
| date | `2023-02-30` | cannot be read |
| json | `{oops` | cannot be read |

The first four count as compatible. Before you trust a count, look for values where `casted_to` is not what the person who wrote the file meant:

```ruby
salary = analysis.column_summaries["salary"].distinct_values
salary.compatible.each { |listed| puts "#{listed.value} -> #{listed.casted_to}" }
```

An enum column accepts its labels and nothing else. The number the database stores for a label, such as `1`, is not accepted; map it to the label.

## Errors

| Raised | When |
|---|---|
| `ArgumentError` | the mapped columns have the wrong shape: not a Hash, an entry that is not a Hash, an unknown key, a value mapping that is not a Hash |
| `Pipeforge::InvalidMappedColumnsError` | `target_column_not_in_schema`, `column_missing_source_column`, `mapped_column_not_in_file`, `required_column_unmapped` |
| `Pipeforge::Source::Error` | a row cannot be parsed (`malformed_row`) or has more cells than the header (`source_row_too_long`) |

## Getting the most from it

- Build your value mappings from the lists: every `incompatible` value needs a decision.
- A value with `mapping_applied` false still needs a mapping. One with `mapping_applied` true has a mapping that does not fit.
- Map a column the file writes as `Engineering` to the parent's id yourself. Parents are never looked up by name.
- Mapping a text to `nil` on a column with a default means the default is loaded, not an empty value.
- For a JSON column, a mapped text is read as JSON. To load the JSON string `unknown`, map to `"\"unknown\""`.
- Memory grows with the number of distinct values, so leave out free-text columns you do not need to inspect.

Previous: [matching columns](matching-columns.md). Next: [running the migration](running-the-migration.md).
