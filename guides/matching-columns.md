# Matching columns: `analyze_headers`

This step answers "which column of the file goes into which column of my table?" It compares names only.

## Terms

- Source column: a column of the CSV file, named by its header.
- Target column: a column of the target model's table that can be loaded.
- Score: a number from 0 to 100 for how alike two names are.
- Match: a target column and the source column that scored best for it.

## Starting a migration

Every step starts from a `Pipeforge::Migration`, created for one file and one model:

```ruby
migration = Pipeforge::Migration.new(source_io: File.open("employees.csv"), target_model_name: "Employee")
```

`source_io` is an open file, or any object with `read`, `rewind` and `seek`. Creating it reads the header of the file and the structure of the model's table, once. It reads no row of your table.

What you can rely on:

- A file that cannot be used stops here, before the database is asked anything: no header (`source_empty`), a blank header cell (`source_header_blank`) or a name used twice (`source_header_duplicated`). The first data row is read together with the header, so a broken first row (`malformed_row`, `source_row_too_long`) stops here too.
- A model that cannot be used raises `Pipeforge::TargetSchemaError`: `model_not_found` or `target_table_not_found`.
- An object without one of the three methods raises `ArgumentError`.

Pipeforge looks for the model among the classes already loaded and loads none itself. Rails in development loads a model the first time your code refers to it, so refer to the class before you create the migration.

## What you get back

`header_analysis` is a `Pipeforge::HeaderAnalyzer::Result`:

```text
HeaderAnalyzer::Result
├── target_table_name                String, for example "employees"
├── model_name                       String, for example "Employee"
├── matches                          Array of Hash, in table order
│   ├── target_column_name           String
│   ├── source_column_name           String
│   ├── score                        Float, from 0 to 100
│   ├── tied_source_column_names     Array of String, empty when nothing tied
│   └── metadata                     the target column, see below
├── unmatched_source_column_names    Array of String, in file order
└── unmatched_target_columns         Array of Hash, in table order
    ├── target_column_name           String
    └── metadata                     the target column, see below
```

The metadata of one target column, here `department_id`:

```text
metadata
├── type            "integer"
├── sql_type        "bigint"
├── limit           8                  bytes of an integer; significand bits of a float; nil for text
├── is_signed       true               false for an unsigned integer; nil for other types
├── max_length      nil                only for a text column
├── precision       nil                only for a decimal column
├── scale           nil                only for a decimal column
├── default         nil
├── enum_labels     nil                or the labels, for example ["active", "on_leave", "inactive"]
├── required        false
├── foreign_key     {association_name: "department", parent_table_name: "departments"}, or nil
└── polymorphic     nil, or {association_name: "commentable", role: "id"} (or role "type")
```

`header_analysis.to_h` gives the same data as plain Hashes, Arrays and text, ready for JSON.

`metadata` describes the target column: `type`, `sql_type`, `limit`, `is_signed`, `max_length`, `precision`, `scale`, `default`, `enum_labels`, `required`, `foreign_key` (the association and the parent table) and `polymorphic` (the association and whether the column is its id or its type).

`header_analysis.to_h` gives all of it as plain data, ready for JSON.

## What the step promises

- Only names are compared. Values, types and constraints never change a score, and no language model is involved.
- The same names and settings give the same result every time. The order of the columns in the file or the table does not change which columns are paired.
- No row of the file's data and no row of your table is looked at.
- A target column has at most one match.
- The primary key, columns your model ignores, generated columns and array columns are not offered.

## How a score is worked out

Each name is split into lowercase words at spaces and punctuation, at capital letters and between letters and digits:

| Name | Words |
|---|---|
| `Date of Joining` | `date`, `of`, `joining` |
| `DepartmentID` | `department`, `id` |
| `Address2` | `address`, `2` |

Two words score 1 when they are the same. When one is the beginning of the other, they score the shorter length divided by the longer (`f` and `first` score 0.2). Otherwise they score 0. A plural is not turned into its singular.

The score of two columns is twice the sum of the word scores, divided by the number of words on both sides, as a percentage. When the paired words are in a different order, the `reorder_penalty` is taken off.

| Target | Source | Score | Why |
|---|---|---|---|
| `first_name` | `First Name` | 100 | the same words |
| `first_name` | `Name First` | 90 | the same words, in another order |
| `email` | `Email Address` | 66.67 | one word of two on the source side |
| `company_id` | `Company` | 66.67 | `id` is missing |
| `first_name` | `F Name` | 60 | `f` is only a short beginning of `first` |
| `email` | `E-mail` | 13.33 | `E-mail` splits into `e` and `mail` |
| `joined_on` | `Date of Joining` | 0 | no word is the same or the beginning of another |

A pair needs a score of at least `inclusion_threshold` (55 by default) to be a match.

## How matches are chosen

Pairs are taken from the best score down.

- A target column keeps the first source column it gets.
- A source column used by a better pair is not used again for a weaker one.
- Two target columns with the same score for one source column both get it. You choose which one keeps it.
- When several source columns score the same for one target column, one becomes the match and the others are listed in `tied_source_column_names`.

## Getting the most from it

- Show `score` and `tied_source_column_names` to the person who reviews the matches, so that a doubtful pair is easy to see.
- Use `unmatched_target_columns` with `metadata[:required]` to show what must still be filled.
- Expect different words to stay unmatched (`Mail`, `Surname`, `Date of Joining`). Pairing them is the reviewer's job.
- If your files abbreviate heavily, lower `recommendation.inclusion_threshold` and review more carefully; raise it if you see matches you would not accept.

The reasons behind these rules are in [how column names are matched](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/docs/architecture/recommendation-name-matching.md).

Next: [measuring values](measuring-values.md).
