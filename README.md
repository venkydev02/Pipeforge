# Pipeforge

**See what a data migration will do before it writes a single row.**

Pipeforge is a relational data migration library for Ruby. You give it a file and the name of a model in your
application. It matches the file's columns to your table's columns, shows how every value will be read, and loads the
rows through your own model: first as a dry run that changes nothing, then for real. Every answer comes back as plain
data you can show to the person who knows the file.

CSV is the source format today, ActiveRecord on PostgreSQL the target.

## Why use it

Someone hands you an export from another system and it has to be in your table by Friday. Before anything is loaded,
four questions need answers:

| Your question | The call | The guide |
|---|---|---|
| Which column of the file goes where? | `analyze_headers` | [Matching columns](guides/matching-columns.md) |
| Which values won't fit, and which need translating? | `analyze_column_values` | [Measuring values](guides/measuring-values.md) |
| Which rows will fail, and why? | `run(mode: :dry_run)` | [Running the migration](guides/running-the-migration.md) |
| Load them. | `run(mode: :run)` | the same |

What you can rely on:

- **The dry run tells the truth.** A dry run and a run share one code path; only the transaction differs. For the same
  data and table, they report the same failed rows and the same totals.
- **Your model stays in charge.** Every row goes through your validations, your callbacks and your model's way of
  casting values. Pipeforge adds the limits of the table itself, so a value that is too long is reported even when no
  validation mentions it.
- **Explainable matching, no guessing.** Columns are matched by their names with a fixed rule, so the same names always
  give the same result and every match can be explained. No language model is involved. Pipeforge never guesses a parent
  row from a name.
- **It never looks at your existing data to analyze.** The two analysis steps read only the file and the structure of
  your model. Only the run writes rows.
- **Every row is accounted for.** Each processed row is either written or reported with its row number and an error for
  each column, with a stable code your program can act on.
- **Plain data out.** Results are value objects with `to_h`, ready for JSON, a review screen or a ticket. Pipeforge
  has no screens and writes no files.

## Install

You need Ruby 3.3 or later, ActiveRecord 8 and PostgreSQL. Add the gem to your `Gemfile`:

```ruby
gem "pipeforge", "~> 0.1.0"
```

Pipeforge doesn't install ActiveRecord or the `pg` driver; a Rails application on PostgreSQL already has both.
Bundler requires the gem for you; without Bundler, write `require "pipeforge"`.

The database connection is the one ActiveRecord already uses. Pipeforge never asks for credentials.

## A migration, start to finish

### Words used below

- **Migration:** here, moving the data of a file into a table, done by one `Pipeforge::Migration`. It is not a Rails
  database migration, which changes the structure of the database.
- **Target model:** the model the rows are loaded through, named by its class, for example `"Employee"`.
- **Source column:** a column of the file, named by its header.
- **Mapped columns:** a Hash you write that says which source column fills which column of the table.
- **Value mapping:** part of one entry of the mapped columns. It rewrites values of the file before they are loaded,
  for example `"Left"` to `"inactive"`.
- **Dry run:** the same checks and writes as a real run, inside one transaction that is rolled back at the end.
- **Failed row:** a row that was not loaded, with its row number and the reason for each mistake.

### The file and the model

An old HR system exports `employees.csv`:

```csv
Email,Full Name,Status,Salary,Date of Joining,Department Id
priya@example.com,Priya Raman,Working,85000.00,2021-04-12,1
arjun@example.com,Arjun Mehta,On Leave,N/A,2022-01-03,1
meena@example.com,Meena Iyer,Left,72000.00,2019-07-22,1
ravi@example.com,Ravi Kumar,Working,8500000.00,2020-11-02,1
priya@example.com,Priya Raman,Working,85000.00,2021-04-12,1
```

Your application has this model. Its table has `salary` as `decimal(8, 2)`, and a `Department` with id 1 exists.

```ruby
class Employee < ActiveRecord::Base
  belongs_to :department, optional: true
  enum :status, {active: 0, on_leave: 1, inactive: 2}
  validates :email, presence: true, uniqueness: true
end
```

Pipeforge looks for the model among the classes already loaded. Rails in development loads a model the first time your
code mentions it, so mention `Employee` before you create the migration.

### 1. Match the columns

```ruby
migration = Pipeforge::Migration.new(source_io: File.open("employees.csv"), target_model_name: "Employee")

header_analysis = migration.analyze_headers
header_analysis.matches.each { |match| puts "#{match[:target_column_name]} <- #{match[:source_column_name]}" }
# email <- Email
# full_name <- Full Name
# status <- Status
# salary <- Salary
# department_id <- Department Id

header_analysis.unmatched_source_column_names  # => ["Date of Joining"]
```

`Date of Joining` shares no word with `joined_on`, so it is left for you to pair.

### 2. Measure the values

Write the mapped columns, adding the one that wasn't matched:

```ruby
mapped_columns = {
  email: {source_column_name: "Email"},
  full_name: {source_column_name: "Full Name"},
  status: {source_column_name: "Status"},
  salary: {source_column_name: "Salary"},
  joined_on: {source_column_name: "Date of Joining"},
  department_id: {source_column_name: "Department Id"}
}
analysis = migration.analyze_column_values(mapped_columns: mapped_columns)

status = analysis.column_summaries["status"].distinct_values
status.incompatible.map(&:value)  # => ["Working", "On Leave", "Left"]

salary = analysis.column_summaries["salary"].distinct_values
salary.incompatible.map(&:value)  # => ["8500000.00"]
salary.compatible.map { |listed_value| [listed_value.value, listed_value.casted_to] }
# => [["85000.00", "85000.0"], ["N/A", "0.0"], ["72000.00", "72000.0"]]
```

Look at the last line. ActiveRecord turns `N/A` in a number column into `0.0`, so it counts as fitting and would give
Arjun a salary of zero. `casted_to` is how you see it before it happens.

Map the old words to yours, and measure again if you like:

```ruby
mapped_columns[:status][:value_mapping] = {"Working" => "active", "On Leave" => "on_leave", "Left" => "inactive"}
mapped_columns[:salary][:value_mapping] = {"N/A" => nil}
```

### 3. Rehearse, then run

```ruby
totals = migration.run(mode: :dry_run, mapped_columns: mapped_columns) do |chunk_result|
  chunk_result.failed_rows.each do |failed_row|
    puts "row #{failed_row.row_number}: #{failed_row.errors.map(&:code).inspect}"
  end
end
# row 4: [:value_out_of_range]
# row 5: [:value_not_unique]

totals
# => #<data Pipeforge::RunProcessor::RunResult processed_rows_count=5, valid_rows_count=3, failed_rows_count=2>
Employee.count  # => 0
```

Row 4 has a salary too large for `decimal(8, 2)`, and row 5 is the same person as row 1: rows are written one at a
time, so your uniqueness validation sees row 1. Change the mode to `:run` and you get the same two failed rows, and
`Employee.count` is 3.

## Settings

Behaviour that stays the same across migrations goes in `config/pipeforge.yml`. The file is optional; these are the
defaults:

```yaml
execution:
  chunk_size: 2000          # rows read, checked and given to your block at a time
recommendation:
  inclusion_threshold: 55   # the lowest score a pair of columns needs to be a match
  reorder_penalty: 10       # points taken off when matched words are in another order
target:
  adapter: activerecord     # the only adapter so far
```

The file is read once, when the gem is required, so a mistake stops your application at boot with one `ArgumentError`
that lists every mistake. More in [settings](guides/configuration.md).

## Limits

- One migration loads one model. Rows are inserted; nothing is updated or upserted.
- The source is a CSV file and the database is PostgreSQL. MySQL and other formats are not supported yet. SQLite is not
  supported, because it accepts values its declared column types forbid.
- Rows are written one at a time. That gives exact row numbers and lets one bad row fail alone, but it is slower than
  batch loading, which is not built. No speed has been measured.
- The primary key is filled by the database, so you can't keep the ids of the old system by mapping them.
- Array columns, generated columns and columns the model ignores are not offered. A composite foreign key is loaded as
  ordinary columns.
- Parent rows are never looked up by name. If the file says `Engineering` and the table needs an id, map the value
  yourself.
- Name matching misses synonyms and abbreviations (`qty` is not matched to `quantity`); a person pairs those.
- The column values step keeps every distinct value of every mapped column in memory.

The [roadmap](https://github.com/venkydev02/Pipeforge/blob/master/docs/roadmap.md) lists what is planned.

## Documentation

**Using Pipeforge.** The guides ship inside the gem:

| Guide | What it covers |
|---|---|
| [Matching columns](guides/matching-columns.md) | `Migration.new` and `analyze_headers`: the score, the choice of matches, the metadata |
| [Measuring values](guides/measuring-values.md) | `analyze_column_values`: the mapped columns, the cast, the limits, the lists |
| [Running the migration](guides/running-the-migration.md) | `run`: dry run and run, the row path, every error of a failed row, resuming |
| [Settings](guides/configuration.md) | `config/pipeforge.yml`, when it is read, its mistakes |
| [The ActiveRecord adapter](guides/activerecord-adapter.md) | what is read from your model, the cast, how errors are named, transactions |
| [Errors](guides/errors.md) | the three kinds of problem and every code |

**How it is built**, for reviewers and contributors:

| Document | What it covers |
|---|---|
| [Architecture overview](https://github.com/venkydev02/Pipeforge/blob/master/docs/architecture/overview.md) | the parts, the boundaries, the patterns, the flows, with diagrams |
| [The decisions](https://github.com/venkydev02/Pipeforge/blob/master/docs/decisions/adrs.md) | the 36 architecture decisions as one story, including those reversed |
| [The journey](https://github.com/venkydev02/Pipeforge/blob/master/docs/journey.md) | how the project went from an idea to the first release, PR by PR |
| [Testing](https://github.com/venkydev02/Pipeforge/blob/master/docs/development/testing.md) | how the specs are written and checked |
| [Roadmap](https://github.com/venkydev02/Pipeforge/blob/master/docs/roadmap.md) | what is deferred, and the open questions |
| [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) | setup, commands, how to send a change |

## Status

Version 0.1.0 is the first release: built, documented, and ready to publish through the release workflow.

- 839 RSpec examples (805 unit, 34 end-to-end), run on a real PostgreSQL with real ActiveRecord models. ActiveRecord is
  never replaced by a test double, so a change in a new ActiveRecord version shows up as a failing spec.
- Every line (1044) and every branch (245) of `lib/` is run by an example (`bundle exec ruby script/coverage.rb`).
- The end-to-end specs run a program in a new process that uses the gem the way an application does. One of them
  builds and installs the gem first, so a file missing from the package fails a spec.
- CI runs the linter (StandardRB) and the specs on every pull request.

There are no users and no second adapter yet, so the adapter contract has only been tested against ActiveRecord.

## License

MIT. See [LICENSE](LICENSE).
