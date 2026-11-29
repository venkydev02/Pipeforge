# Changelog

The versions follow [Semantic Versioning](https://semver.org). While the version starts with 0, a new minor version may change
the interface.

## 0.1.0 (unreleased)

The first release.

- Match the columns of a CSV file to the columns of a model's table, by name.
- Measure the values of each mapped column against the table: empty, compatible and incompatible values, with a value mapping.
- Load the rows through the application's model, as a dry run or a run, in chunks, with the failed rows and their error codes.
- Settings in `config/pipeforge.yml`.
- An adapter for ActiveRecord 8, on PostgreSQL.
