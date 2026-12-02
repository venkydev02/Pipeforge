# Matching columns: `Migration.new` and `analyze_headers`

This step answers "which column of the file goes into which column of my table?" It compares names only, reads no
value of the file and no row of your database, and gives the same answer every time for the same names.

## Words used here

- **Source column:** a column of the CSV file, named by its header (`Full Name`).
- **Target model:** the model the rows are loaded through, named by its class (`"Employee"`). Its table is the
  **target table**.
- **Target column:** a column of the target table that can be loaded. The primary key, columns the model ignores,
  generated columns and array columns are not target columns.
- **Word:** a lowercase piece of a column name. `Date of Joining` has the words `date`, `of`, `joining`.
- **Score:** a number from 0 to 100 for how alike a target column's name and a source column's name are.
- **Match:** a target column and the source column chosen for it.

## Starting a migration

Every step starts from one `Pipeforge::Migration`, made for one file and one model:

```ruby
migration = Pipeforge::Migration.new(source_io: File.open("employees.csv"), target_model_name: "Employee")
```

| Argument | What it takes |
|---|---|
| `source_io:` | an open file, or any object that answers `read`, `rewind` and `seek` (a `StringIO` works). Pipeforge wraps it so the file can be read again on every call, and never closes it. |
| `target_model_name:` | the name of a model class that is already loaded, such as `"Employee"` or `"Admin::User"`. |

Building a migration does three things, once:

1. Reads the header line, and the first data row with it (the CSV library needs it).
2. Finds the model among the loaded classes and checks that its table exists.
3. Reads the structure of the table and the model (no rows).

The header is read first, so a broken file stops before the database is asked anything.

**Load the model first.** Pipeforge looks for the model among the classes already loaded and never loads one itself.
Rails in development loads a model the first time your code mentions it, so mention the class (for example `Employee`)
before you build the migration. In production, with eager loading, every model is already loaded.

### What can go wrong when you build it

| Raised | Code | When |
|---|---|---|
| `ArgumentError` | — | the source object lacks `read`, `rewind` or `seek` (the message names each missing method) |
| `Pipeforge::Source::Error` | `source_empty` | the file has no header line |
| | `source_header_blank` | a header cell is blank (field `position`, starting at 1) |
| | `source_header_duplicated` | a name appears more than once (field `source_column_name`) |
| | `malformed_row` | the first data row can't be parsed, for example an unclosed quote (field `line`) |
| | `source_row_too_long` | the first data row has more cells than the header (field `line`) |
| `Pipeforge::TargetSchemaError` | `model_not_found` | no loaded, non-abstract model has that name (field `model_name`) |
| | `target_table_not_found` | the model's table does not exist in the database (field `table_name`) |

Blank header cells and repeated names are collected: one `Source::Error` lists all of them. Every `Pipeforge::Error`
has `codes` (the code of each mistake, in order) and `errors` (one Hash for each mistake, with `code`, `message` and the
fields above). A file with a header and no data rows is not an error.

## Matching

```ruby
header_analysis = migration.analyze_headers
```

It takes no argument and raises nothing: the header and the schema were checked when the migration was built.

### What you get back

A `Pipeforge::HeaderAnalyzer::Result`:

```text
HeaderAnalyzer::Result
├── target_table_name                String, for example "employees"
├── model_name                       String, for example "Employee"
├── matches                          Array of Hash, in table order
│   ├── target_column_name           String
│   ├── source_column_name           String
│   ├── score                        Float, from 0 to 100, rounded to 2 decimals
│   ├── tied_source_column_names     Array of String, empty when nothing tied
│   └── metadata                     the target column, see below
├── unmatched_source_column_names    Array of String, in file order
└── unmatched_target_columns         Array of Hash, in table order
    ├── target_column_name           String
    └── metadata                     the target column, see below
```

Every target column is in exactly one of `matches` and `unmatched_target_columns`. Every source column is either the
`source_column_name` of at least one match or in `unmatched_source_column_names`.

The metadata of one target column, here `department_id`:

```text
metadata
├── type            "integer"          the model's type for the column
├── sql_type        "bigint"           the column's type as the database writes it
├── limit           8                  bytes of an integer; significand bits of a float; nil for text
├── is_signed       true               false for an unsigned integer; nil for a column that is not an integer
├── max_length      nil                characters, only for a string or text column
├── precision       nil                only for a decimal column
├── scale           nil                only for a decimal column
├── default         nil                as the model sees it; an enum shows its label
├── enum_labels     nil                or the labels of the model's enum, for example ["active", "on_leave", "inactive"]
├── required        false              true when the column is NOT NULL with no default
├── foreign_key     {association_name: "department", parent_table_name: "departments"}, or nil
└── polymorphic     nil, or {association_name: "commentable", role: "id"} (role "type" for the type column)
```

How the ActiveRecord adapter fills each field is in [the ActiveRecord adapter](activerecord-adapter.md#what-the-schema-holds).

`header_analysis.to_h` gives all of it as plain Hashes, Arrays, text, numbers and `nil`, ready for JSON.

## How a score is worked out

**1. Each name is split into words.** Pipeforge splits at spaces and punctuation, at a capital letter that follows a
lowercase letter or a digit, inside a run of capitals before a capitalized word, and where letters meet digits. Each
word is lowercased. A plural stays a plural.

| Name | Words |
|---|---|
| `Date of Joining` | `date`, `of`, `joining` |
| `DepartmentID` | `department`, `id` |
| `HTTPServer2` | `http`, `server`, `2` |
| `Address2` | `address`, `2` |
| `E-mail` | `e`, `mail` |

**2. Two words get a word score from 0 to 1.** Equal words score 1. When the shorter word is the start of the longer
one, they score the shorter length divided by the longer (`f` and `first` score 0.2, `name` and `names` score 0.8).
Otherwise they score 0 (`name` and `username`, `company` and `companies`).

**3. Words are paired, best word score first.** Each word is used once on each side.

**4. The score of two columns** is twice the sum of the word scores, divided by the number of words on both sides, as
a percentage. When the paired words come in a different order on the two sides, `recommendation.reorder_penalty` points
are taken off (10 by default), never going below 0.

| Target | Source | Score | Why |
|---|---|---|---|
| `first_name` | `First Name` | 100 | the same words |
| `company_id` | `Company Id` | 100 | the same words; `id` is an ordinary word |
| `first_name` | `Name First` | 90 | the same words, in another order |
| `name` | `names` | 80 | `name` is the start of `names` |
| `birth_date` | `Date of Birth` | 70 | 2 × 2 / 5 = 80, less 10 because the words are in another order |
| `email` | `Email Address` | 66.67 | 2 × 1 / 3: `address` has no partner |
| `company_id` | `Company` | 66.67 | `id` has no partner |
| `phone` | `Phone 1` | 66.67 | `1` has no partner |
| `first_name` | `F Name` | 60 | `f` is only a short start of `first` |
| `address` | `Addr` | 57.14 | `addr` is the start of `address` |
| `email` | `E-mail` | 13.33 | `E-mail` splits into `e` and `mail` |
| `joined_on` | `Date of Joining` | 0 | no word is equal to, or the start of, another |
| `company` | `companies` | 0 | `company` is not the start of `companies` |
| `quantity` | `qty` | 0 | an abbreviation that is not a start |

## How matches are chosen

Only a pair whose score is at least `recommendation.inclusion_threshold` (55 by default) can be a match. Those pairs
are sorted by score, best first. Pairs with the same score are ordered by target column name and then source column
name, so the result never depends on where a column sits in the file or the table. Then the pairs are taken in order:

1. A target column that already has a match is skipped.
2. A source column that was already matched **with a different score** is skipped. The target with the better score
   keeps it.
3. Any other pair is a match.

Two consequences follow, and both are left to you to decide:

- **A source column can be shared.** When several target columns have the same best score for one source column, each
  of them gets it. A file with a `Name` column scores 66.67 against both `last_name` and `full_name`, so both matches
  name `Name`, and you choose which one keeps it.
- **A tie inside one target is shown.** When several free source columns have the same score for one target column,
  the one whose name sorts first is the match and the others are listed in `tied_source_column_names`. `Phone 1` and
  `Phone 2` both score 66.67 for `phone`: the match is `Phone 1`, with `["Phone 2"]` tied.

## What this step promises

- Only names are compared. A value, a type or a constraint never changes a score or a match. No language model or
  outside service is involved.
- The same names and the same settings give the same result every time, whatever the order of the columns.
- A target column has at most one match. A source column can be in several matches only when their scores are equal.
- No row of your table is read, and no value of the file.
- The primary key, columns your model ignores, generated columns and array columns are never offered.

## Using the result

The result is for a person to review. Turn the matches into the mapped columns of the next steps:

```ruby
mapped_columns = {}
header_analysis.matches.each do |match|
  mapped_columns[match[:target_column_name]] = {source_column_name: match[:source_column_name]}
end
mapped_columns["joined_on"] = {source_column_name: "Date of Joining"} # names too different to match
```

- Show `score` and `tied_source_column_names` to the reviewer, so a doubtful pair is easy to spot.
- Check the matches that share a source column, and keep the one you mean.
- Use `unmatched_target_columns` and `metadata[:required]` to show which columns still need a source. A required
  column with no entry stops the next steps with `required_column_unmapped`.
- Expect columns with different words to stay unmatched (`Mail`, `Surname`, `Date of Joining`). Pairing them is the
  reviewer's job.
- If your files abbreviate a lot, lower `recommendation.inclusion_threshold` and review more carefully; raise it if you
  see matches you would not accept. See [settings](configuration.md).
- Show `metadata[:foreign_key]`: a file that holds a department's name where the table needs its id needs a value
  mapping in the next step.

The reasons behind each rule are in
[the decisions, ADR-12](https://github.com/venkydev02/Pipeforge/blob/master/docs/decisions/adrs.md#adr-12-recommendations-are-ranked-by-column-names-only).

Next: [measuring values](measuring-values.md).
