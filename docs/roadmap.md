# Roadmap and open questions

This page lists what Pipeforge 0.1.0 does not do, sorted by why: designed but not built, deliberately left for after
the first release, or excluded on purpose. It ends with the questions that are still open. Nothing here is a promise or
a date.

## Words used here

- **Deferred:** decided, or designed in an ADR, but not built for the first release.
- **Post-MVP:** wanted, but not designed yet. **MVP** (minimum viable product) is the scope of the first release.
- **Excluded:** left out on purpose, with a reason; it would take a new decision to add.

## What the first release is

One model per migration; a CSV source; ActiveRecord 8 on PostgreSQL; three stages (`analyze_headers`,
`analyze_column_values`, `run`); rows inserted one at a time through the model; a dry run that reports what a run
would; settings in `config/pipeforge.yml`; consumed as a Ruby library, with no command-line tool or screens.

## Deferred: designed, not built

| Item | Where it was decided | What it would do | Why it waits |
|---|---|---|---|
| Batch loading | ADR-17 items 7, 8, 11 | `insert_all!` for a chunk, a failed batch rolled back and its rows retried one by one; `strategy: auto \| batch \| per_record` and `skip_callbacks` | Row-by-row loading came first because it gives exact row numbers and runs the model's validations and callbacks. `insert_all!` skips both, so `auto` would pick it only for a model with no validators. |
| Dry-run lock timeout | ADR-17 item 13 | `dry_run.lock_timeout`, set on the dry run's transaction | Needs a PostgreSQL and a MySQL statement; for now the guides tell the consumer to run a dry run on a busy table at a quiet time or in slices with `offset`. |
| A checkpoint written by the library | ADR-17 items 4, 5 | the library records where a run stopped | The consumer keeps `ChunkResult#last_row_number` and passes it as `offset:`. Byte offsets were dropped because the CSV reader gives none. |
| Synonyms and column aliases | ADR-12 item 4, D3 | `recommendation.synonyms` (`qty: quantity`) and per-column aliases, configured by the consumer | Out of the box, abbreviations stay unmatched and a person pairs them. The settings file refuses both names today. |
| Value-mapping suggestions | ADR-12 item 4, D13 | suggest a mapping only when certain: a value equal to an enum label ignoring case and punctuation, or a fixed list of yes/no words | The consumer writes every value mapping. The exact boolean word list is still open. |
| Lookup of a parent by a column | ADR-15 | map `"Engineering"` to the id of the department named so | The consumer maps names to ids with a value mapping. A lookup is the only feature that would read business rows outside the loader, so it needs a new decision on the row-access boundary. |
| Creating missing parents | ADR-15 | | Same as above. |
| A hash constructor for each result | ADR-14 item 8 | rebuild a result object from its `to_h` | Results are read and stored as plain data; nothing takes them back as input. |

## Post-MVP

| Area | Items |
|---|---|
| Sources | JSON, Parquet, XML. A new format is a new reader class with the same interface as `Source::CsvReader`. |
| Databases | MySQL (the unsigned integer support is written but untested on MySQL), other ActiveRecord databases. |
| Adapters | Sequel or another ORM: a new folder under `lib/pipeforge/adapters/`, a target class, a line in the registry. Whether other gems may add adapters is open (ADR-35). |
| Schema | Composite keys described as keys, array columns (a limit for each element), CHECK constraints, partial indexes, many-to-many, native PostgreSQL enum labels (read from the catalog), triggers, partitions. |
| Loading | Upsert and update (today: insert only), keeping old primary keys. |
| Execution | Concurrency above 1, distributed runs. |
| Interaction | A command-line tool or rake tasks, an interactive reviewer, a web interface. |
| Developer tools | A sample console and data set, removed with SQLite (ADR-27), to come back. |

## Excluded

| Item | Why |
|---|---|
| Any language-model or AI-assisted matching | Correctness must be deterministic and explainable. A recommendation must be reproducible from the column names alone (ADR-12). |
| Ranking by values or types | A few dirty values must never remove or demote the obviously right column (ADR-12, D6). |
| Analysis that reads existing target rows | The row-access boundary (ADR-11). The analysis must give the same answer whatever is already in the table. |
| Retries beyond 0 | A failed row is reported, not retried. |
| A whole-job transaction for a real run | Only the dry run has an outer transaction (ADR-11, ADR-17). |
| `unresolved_policy: defer` | Removed with lookups (ADR-11, ADR-15). |
| Change detection by fingerprints | Whether the file or the table changed between calls is the consumer's question; fingerprints made the stages depend on each other (ADR-18, amendment of 2026-10-25). |
| SQLite | It accepts values its declared column types forbid, so the dry run could not tell the truth (ADR-27). |

## Known limitations of 0.1.0 worth fixing

From the PostgreSQL audit and from writing the specs:

| Limitation | Effect | Possible fix |
|---|---|---|
| A PostgreSQL native enum's labels are unknown | A wrong label is refused by the database as `database_error`, not reported before the run | Read the labels from the catalog (metadata, not rows) |
| `interval` reads ISO 8601 text only; a range column reads a non-range text as unbounded | Values that look wrong may load | Document per type, or reject in the adapter |
| A model that re-declares a column with no size (`attribute :name, :string`) drops the table's size | The limit is checked by the database at the write, not before | Decided not to fix: the load goes through the model, which behaves the same |
| A `before_save` callback that sets an out-of-range integer | `ActiveModel::RangeError` stops the run | Rescue it in `load`; it was rescued once and removed as unreachable through the checks |
| A parent written by an earlier row of the same chunk | A required `belongs_to` reports `parent_missing` | Preload per row for self-referencing models, or reload after writes |

## Open questions

| # | Question | Current thinking |
|---|---|---|
| 1 | Is the name `pipeforge` free on RubyGems? | To check before the first publish (ADR-35). |
| 2 | Should other gems be able to add adapters? | The registry is a constant today; no run-time registration (ADR-35). |
| 3 | A gap penalty in name matching | `birth date` scores 80 against both `birth of date` and `birth date of`, although the first has a gap. A `gap_penalty`, taken off once like `reorder_penalty`, would also lower `date of birth` against `birth date`. To decide with real column names, as a new ADR. |
| 4 | A spec of the header stage with real names | The unit specs of the header stage use doubles. Ties (`Phone 1`, `Phone 2`), sharing (`Name` for `last_name` and `full_name`) and the reorder penalty with real names are worth one spec through the real tokenizer, scorer and matcher. |
| 5 | Supported version floors | Ruby >= 3.3 and ActiveRecord >= 8.0, < 9. Floor = the later of the feature floor and the support floor; revisit at each end of life. CI tests one version, with no matrix. |
| 6 | A `version` field on stored results | Raised in ADR-14. Results are not taken back as input, so nothing needs it yet. |
| 7 | Measured speed | No benchmark exists. Needed before any claim about large files, and before batch loading is justified by numbers. |
