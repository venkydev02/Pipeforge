# Pipeforge

Pipeforge loads a CSV file into the table of a model in your Ruby application, and tells you what will happen before it writes a row. It matches the file's columns to the table's columns, lists the values that will not fit, and runs the whole load as a rehearsal first.

It is a library that you call. It has no screens and runs nothing by itself: each answer comes back as plain data, and you decide what to do with it.

Use it when someone hands you an export from another system, and you need to know which rows will fail, and why, before they reach your database.

## What you get

| Your question | The call | The guide |
|---|---|---|
| Which column of the file goes where? | `analyze_headers` | [Matching columns](guides/matching-columns.md) |
| Which values will not fit, and which need translating? | `analyze_column_values` | [Measuring values](guides/measuring-values.md) |
| Which rows will fail, and why? Then load them. | `run` | [Running the migration](guides/running-the-migration.md) |

Your model stays in charge. Rows go through its validations and callbacks, and its way of casting values, so a dry run fails in the same places a real run would. Pipeforge adds the checks of the table itself, so a value that is too long is reported even when no validation mentions it.

## Install

You need Ruby 3.3 or later, ActiveRecord 8 and PostgreSQL. Add the gem to your `Gemfile`:

```ruby
gem "pipeforge", "~> 0.1.0"
```

Pipeforge does not install ActiveRecord or the `pg` driver. A Rails application on PostgreSQL has both; elsewhere, add them yourself. Bundler requires the gem for you; without Bundler, write `require "pipeforge"`.

Your database connection is the one ActiveRecord already uses. Pipeforge never asks for credentials.

## Settings

Behaviour that stays the same across migrations goes in `config/pipeforge.yml`. The file is optional, and a setting you leave out keeps its default. These are the defaults:

```yaml
execution:
  chunk_size: 2000          # rows read, checked and given to your block at a time
recommendation:
  inclusion_threshold: 55   # the lowest score a pair of columns needs to be a match
  reorder_penalty: 10       # points taken off (0 to 100) when matched words are in another order
target:
  adapter: activerecord     # the only adapter so far
```

The `recommendation` settings decide which columns are [matched](guides/matching-columns.md#how-a-score-is-worked-out). The file is read once, when the gem is required, from the directory the program runs in. A file with a mistake stops the application at boot with one `ArgumentError` that lists every mistake.

## Words used below

- Migration: here, moving the data of a file into a table, done by a `Pipeforge::Migration`. It is not a Rails database migration, which changes the structure of the database.
- Target model: the model the rows are loaded through, given by its name, for example `"Employee"`. Its table is the target table.
- Source column: a column of your CSV file, named by its header.
- Mapped columns: a Hash you write that says which source column fills which column of the table.
- Value mapping: part of one entry of the mapped columns. It rewrites values of the file before they are loaded, for example `"Left"` to `"inactive"`.
- Dry run: the same checks and writes as a real run, inside one transaction that is rolled back at the end.
- Failed row: a row that was not loaded, with its row number and the reason for each mistake.

## A migration, start to finish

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

Pipeforge looks for the model among the classes already loaded. Rails in development loads a model the first time your code refers to it, so refer to `Employee` before you create the migration.

Match the columns:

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

Write the mapped columns, adding the one that was not matched, and measure the values:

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
salary.compatible.map { |listed| [listed.value, listed.casted_to] }
# => [["85000.00", "85000.0"], ["N/A", "0.0"], ["72000.00", "72000.0"]]
```

Look at the last line. ActiveRecord turns `N/A` in a number column into `0.0`, so it counts as fitting and would give Arjun a salary of zero. `casted_to` is how you see it.

Map the old words to your own:

```ruby
mapped_columns[:status][:value_mapping] = {"Working" => "active", "On Leave" => "on_leave", "Left" => "inactive"}
mapped_columns[:salary][:value_mapping] = {"N/A" => nil}
```

Rehearse, then run:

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

Row 4 has a salary too large for the column, and row 5 is the same person as row 1. Change the mode to `:run` and you get the same two failed rows, and `Employee.count` is 3.

## Limits

- One run loads one model. Rows are inserted; nothing is updated.
- The source is a CSV file and the database is PostgreSQL.
- Rows are written one at a time. This gives exact row numbers, and is slower than loading in batches, which is not built.
- The primary key is filled by the database, so you cannot keep the ids of the old system by mapping them.
- Array columns, generated columns and columns the model ignores are not offered. A composite foreign key is loaded like any other column, without being described as a foreign key.
- Parent rows are never looked up by name. If the file says `Engineering` and the table needs an id, map the value yourself.

The two analysis steps read only the file and the structure of your model. They read no rows of your tables.

## More

- [Changelog](CHANGELOG.md)
- [How column names are matched](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/docs/architecture/recommendation-name-matching.md)
- [Architecture overview](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/docs/architecture/overview.md)
- [Design decisions and their reasons](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/docs/decisions/adrs.md)
- [Contributing](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/CONTRIBUTING.md)

## License

MIT. See [LICENSE](LICENSE).
