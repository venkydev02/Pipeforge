# Architecture overview

This page shows how Pipeforge is put together: its parts, the boundaries between them, the patterns they follow and
how a call flows through them. It describes the code on `master` at version 0.1.0. The reasons for each choice are in
[the decisions](../decisions/adrs.md); what each call does, input by input, is in the [guides](../../guides/).

## Words used on this page

- **Consumer:** the developer who uses Pipeforge in their application.
- **Source:** the CSV file being migrated. A **source column** is one of its columns, named by its header.
- **Target model:** the application's model class whose table is loaded (`"Employee"`). Its table is the **target
  table**, and a **target column** is one of that table's columns that can be loaded.
- **Stage:** one public call: `analyze_headers`, `analyze_column_values` or `run`.
- **Mapped columns:** the Hash the consumer writes to say which source column fills which target column, with an
  optional **value mapping** for each (`{"Left" => "inactive"}`).
- **Value object:** an object that only holds data, can't be changed after it's built, and compares by its fields. Pipeforge
  builds them with Ruby's `Data.define`.
- **Core:** the code in `lib/pipeforge/` outside `adapters/`. It names no database library.
- **Adapter:** the code in `lib/pipeforge/adapters/<name>/` that talks to one database library. The only adapter is
  `activerecord`.
- **Target:** the adapter's object for one target model. The **target contract** is the list of methods the core
  calls on it.
- **Model record:** the target's object for one row: an unsaved record of the model, wrapped.
- **Chunk:** a group of rows read and processed together by `run`.
- **Dry run:** `run(mode: :dry_run)`: the same work as a run, inside one transaction that is rolled back at the end.

## The shape

```mermaid
flowchart TB
    subgraph consumer["Consumer's application"]
        code["Consumer code<br/>(review screen, job, script)"]
        model["Application models<br/>(validations, callbacks, enums)"]
        yml["config/pipeforge.yml"]
    end

    subgraph gem["The pipeforge gem"]
        subgraph core["Core: lib/pipeforge (no database library)"]
            migration["Migration<br/>entry point"]
            config["Configuration"]
            registry["AdapterRegistry"]
            reader["Source::CsvReader<br/>+ ReusableIO"]
            mapped["MappedColumns"]
            header["HeaderAnalyzer<br/>Tokenizer, PairScorer, Matcher"]
            values["ColumnValueAnalyzer<br/>ColumnSummaryBuilder, DistinctValues"]
            runp["RunProcessor<br/>ChunkProcessor, RowTransformer, SchemaChecker"]
            limits["ColumnLimitsChecker"]
            catalog["ErrorCatalog"]
        end
        subgraph adapter["Adapter: lib/pipeforge/adapters/activerecord"]
            target["ActiveRecordTarget"]
            schema["ActiveRecordSchemaReader"]
            record["ActiveRecordModelRecord"]
        end
    end

    csv[("CSV file")]
    db[("PostgreSQL")]

    code -->|"new, analyze_headers,<br/>analyze_column_values, run"| migration
    yml --> config
    config --> registry --> target
    migration --> reader --> csv
    migration --> mapped
    migration --> header
    migration --> values
    migration --> runp
    values --> limits
    runp --> limits
    limits --> catalog
    migration -->|"target contract"| target
    target --> schema
    target --> record
    target --> model
    record --> model
    model --> db
```

Read it from the top: the consumer calls only `Migration`. `Migration` holds a source reader and one target, and hands
the work to one module per stage. Everything in the adapter box knows ActiveRecord; nothing in the core box does.

## Boundaries

### Core and adapter

The core never names a database library or an ActiveRecord class. It talks to the adapter only through the target
contract (ADR-28):

| The target answers | Returns | Used by |
|---|---|---|
| `schema` | a `TargetSchema`: the table name, the model name and the columns that can be loaded | `Migration.new` |
| `cast_value(column_name:, value:)` | a `CastResult`: `castable`, the Ruby `cast_value`, and `json_value` | the column values stage |
| `build_record(attributes:)` | a model record | the run |
| `preload_parents(records:)` | nothing; loads the parents of a chunk's records, one query for each association | the run |
| `transaction(rollback_at_end:) { }` | the block's result; with `rollback_at_end` the transaction is undone | the dry run |

| The model record answers | Returns |
|---|---|
| `valid?` | runs the model's validations and adds their errors; does not clear earlier errors |
| `errors` | a Hash of target column name to its one error (`nil` key for the record as a whole) |
| `add_error(error:)` | keeps the error unless its column already has one; refuses anything not built by `ErrorCatalog` |
| `attributes` / `json_attributes` | the values the record holds now, as Ruby values / as JSON types |
| `load` | writes the record in its own transaction or savepoint; `true`, or `false` with the database's error |

This boundary is kept by review, not by a spec (ADR-24). A second adapter would be a new folder under `adapters/`, a
target class that answers the same methods, and one line in `AdapterRegistry::ADAPTERS`. No second adapter exists, so
the contract hasn't been tested against another ORM.

### The row-access boundary

The library reads the target database. This boundary says which parts may read which data (ADR-11, narrowed by
ADR-15):

| Part | Source file | Schema and model metadata | Rows already in the target table | Writes rows |
|---|---|---|---|---|
| `Migration.new` | header and first row | yes | no | no |
| Header stage | no (header names only) | yes | no | no |
| Column values stage | every row, mapped columns only | yes (types, limits, enum labels) | no | no |
| Run: model's validations | — | — | only what the model's own validations read: parent rows, and the rows a uniqueness validation checks | no |
| Run: `load` | — | — | — | yes, one row at a time |

The analysis stages never look at what is already in the target. Their answers depend only on the file and the
structure of the model, so they're the same against an empty database and a full one.

### Consumer and library

| The library does | The consumer does |
|---|---|
| Reads the file, the schema and the model metadata | Chooses the file and the model |
| Recommends matches and measures values | Reviews them and writes the mapped columns and value mappings |
| Validates and writes rows, reports every failed row | Decides where failed rows go (a file, a table, a log) |
| Reports the last row number of each chunk | Stores it, and passes it as `offset:` to continue |
| — | Decides whether the file or the mapping changed between calls |

The library has no screens, prompts, progress bars or report files. Every answer is a value object with `to_h`.

### Credentials and personal data

- **Credentials.** The library runs inside the consumer's application, with the application's ActiveRecord connection
  (the model's own). It holds no connection of its own and never reads or stores a password; `pipeforge.yml` has no
  database setting.
- **Least privilege.** A consumer who wants stricter isolation can run a migration under a database role that may only
  read the schema and the parent tables and insert into the target table. The library needs nothing more, apart from
  what the model's own validations and callbacks read and write.
- **Personal data.** Two results hold real values of the file and can hold personal data: the column values result,
  which lists every distinct value of each mapped column (for a column of unique names, every name in the file), and
  the failed rows, which hold what the record held. The library keeps them in memory only, logs nothing and sends
  nothing anywhere; where they are stored, and for how long, is the consumer's decision.
- **No outside service.** No source or target data is sent to an outside service, and none takes part in a result.

## Components

| Component | File | What it does | Calls |
|---|---|---|---|
| `Migration` | `migration.rb` | The entry point. Builds the reader and the target, checks `run`'s arguments, resolves the mapped columns, calls the stages. | `CsvReader`, target, `MappedColumns`, the three stage modules |
| `Configuration` | `configuration.rb` | Reads `config/pipeforge.yml` once at boot and checks it. | `AdapterRegistry` (for the names) |
| `AdapterRegistry` | `adapter_registry.rb` | Maps an adapter name to its target class and file; requires the file. | — |
| `Source::ReusableIO` | `source/reusable_io.rb` | Wraps the consumer's IO so it can be read many times (the CSV gem closes what it reads). | the IO |
| `Source::CsvReader` | `source/csv_reader.rb` | Reads and checks the header once; reads the rows again on each pass, one at a time or in chunks. | `smarter_csv` |
| `MappedColumns` | `mapped_columns.rb` | Checks the shape of the mapped columns (`ArgumentError`) and their fit with the file and the table (`InvalidMappedColumnsError`); gives `ResolvedMappedColumn`s. | — |
| `HeaderAnalyzer` | `header_analyzer.rb` | Builds the header result from the matcher's answer and the schema's metadata. | `Matcher` |
| `Tokenizer`, `PairScorer`, `Matcher` | `header_analyzer/` | Split names into words; score a pair of names; pick the matches. | each other |
| `ColumnValueAnalyzer` | `column_value_analyzer.rb` | Reads the file once and feeds each mapped column's cells to its builder. | `CsvReader`, `ColumnSummaryBuilder`, `ColumnLimitsChecker` |
| `ColumnSummaryBuilder`, `DistinctValues` | `column_value_analyzer/` | Count empty cells; cast each new distinct value once and list it as compatible or incompatible. | target (`cast_value`), `ColumnLimitsChecker` |
| `ColumnLimitsChecker` | `column_limits_checker.rb` | Checks a cast value against one column's limits; gives the catalog's error or `nil`. Shared by both stages. | `ErrorCatalog` |
| `RunProcessor` | `run_processor.rb` | Reads chunks, hands each to `ChunkProcessor`, adds up the totals, wraps a dry run in a rolled-back transaction. | `CsvReader`, `ChunkProcessor`, target |
| `RowTransformer` | `run_processor/row_transformer.rb` | Applies the column mapping and the value mapping to one row; leaves out blank values. | `Utilities.blank?` |
| `SchemaChecker` | `run_processor/schema_checker.rb` | Checks a record's attributes: required columns and the limits of the mapped columns. | `ColumnLimitsChecker` |
| `ChunkProcessor` | `run_processor/chunk_processor.rb` | Builds a record for each row, preloads parents, then validates and loads one row at a time. | `RowTransformer`, `SchemaChecker`, target, model records |
| `ErrorCatalog` | `error_catalog.rb` | The only place that builds a row's error (`ColumnError`). | — |
| `errors.rb` | `errors.rb` | `Pipeforge::Error` and its subclasses for raised data errors; `ArgumentMessages` for every `ArgumentError` sentence. | — |
| `Utilities` | `utilities.rb` | Helpers Ruby lacks: `blank?` (where `false` is not blank), whole-number checks, the largest float of a column. | — |
| `ActiveRecordTarget` | `adapters/activerecord/target.rb` | The target: finds the model, checks its table, casts, builds records, preloads, opens transactions. | `ActiveRecordSchemaReader`, `ActiveRecordModelRecord` |
| `ActiveRecordSchemaReader` | `adapters/activerecord/schema_reader.rb` | Builds the `TargetSchema` from the model: types, limits, defaults, `required`, enums, foreign keys, polymorphic columns. | ActiveRecord |
| `ActiveRecordModelRecord` | `adapters/activerecord/model_record.rb` | One record: maps the model's validation errors and the database's refusals to the shared codes. | ActiveRecord, `ErrorCatalog` |

## Patterns

### Value objects at every boundary

Every stage takes and returns value objects with documented fields (ADR-14). They can't be changed, they compare by
value, and `to_h` gives plain JSON types, so a consumer can store a result, show it in a screen, and send it on.

| Value object | Produced by | Holds |
|---|---|---|
| `TargetSchema`, `TargetColumn`, `ForeignKey`, `PolymorphicColumn` | the adapter's schema reader | metadata only: no rows, counts or cell values |
| `HeaderAnalyzer::Result` | `analyze_headers` | matches, unmatched source column names, unmatched target columns, with metadata |
| `ColumnValueAnalyzer::Result`, `ColumnSummary`, `DistinctValueLists`, `CompatibleValue`, `IncompatibleValue` | `analyze_column_values` | row count; per column: empty cells, listed values, counts, the value mapping used |
| `ResolvedMappedColumn` | `MappedColumns` | one mapped column after checking: source column name, value mapping with text keys, the `TargetColumn` |
| `CastResult` | the target's `cast_value` | `castable`, `cast_value`, `json_value` |
| `RunResult`, `ChunkResult`, `FailedRow` | `run` | totals; one chunk's counts and failed rows |
| `ErrorCatalog::ColumnError` | `ErrorCatalog` only | one error of a row, with seven fields |

**State and facts** (ADR-10, ADR-18). The consumer sends **state** only: which source column fills which target column,
and the value mappings. Everything else in a result is a **fact** (scores, metadata, counts, casts), recomputed on every
call and never read back. A stored result can be edited freely; only `mapped_columns` goes back in.

**The consumer's input is never changed.** `MappedColumns` makes a normalized copy (target names as Strings, entry keys
as Symbols, value-mapping keys as text), and the stages work on that copy.

### The target contract and the adapter registry

The gem loads in a fixed order, so a wrong setting or a missing library stops the application as it boots and not at
the first migration (ADR-35):

```mermaid
sequenceDiagram
    autonumber
    participant App as Application boot
    participant PF as lib/pipeforge.rb
    participant Cfg as Configuration
    participant Reg as AdapterRegistry
    participant AR as adapters/activerecord/adapter.rb
    participant Mig as Migration

    App->>PF: require "pipeforge"
    PF->>Cfg: load (reads config/pipeforge.yml, or defaults)
    Cfg-->>PF: settings, or one ArgumentError with every mistake
    PF->>Reg: resolve(name: Configuration.target.adapter)
    Reg->>AR: require the adapter's file
    AR->>AR: gem "activerecord", ">= 8.0", "< 9", then require "active_record"
    AR-->>Reg: loaded, or LoadError naming the adapter
    Reg-->>PF: Pipeforge::ActiveRecordTarget
    PF->>Mig: install_target(target_class:)
```

Each `Migration.new` then builds its own target with `target_class.new(target_model_name:)`. The target class keeps no
state, so many migrations can live in one process.

### Collaborators are passed in

A component receives what it works with as keyword arguments and doesn't build it itself (the reader, the target, the
transformer, the schema checker). That keeps each component testable alone. The specs replace our own collaborators
with verifying doubles, but never replace ActiveRecord (see [testing](../development/testing.md)).

### Streaming: chunks in the run, rows in the analysis

| | Column values stage | Run |
|---|---|---|
| How the file is read | one row at a time (`CsvReader#each_row`) | in chunks of `chunk_size` rows (`CsvReader#each_chunk`) |
| What stays in memory | every distinct value of every mapped column, with its count | one chunk, and three counters |
| Why | the lists are complete only after the last row; a value first seen at the end still changes them | a failed row is final as soon as it is found, so it goes to the block and is dropped |

The reader re-reads the file on each pass, so a consumer can edit a mapping and call a stage again. `ReusableIO`
exists because the CSV gem closes the IO it reads; the wrapper offers no `close`.

### Errors: two kinds, collected

Pipeforge separates a mistake in the consumer's **call or settings** from a problem in their **data** (rule 23 of the
project):

| Kind | Raised as | Has a code? | Examples |
|---|---|---|---|
| A wrong argument, a wrong shape of `mapped_columns`, a bad settings file, a source object missing a method | `ArgumentError`, with every mistake in one message | no | `mode must be :dry_run or :run, got :dryrun` |
| Data that does not fit: the file, the mapping against the file and the table, the target model | `Pipeforge::Error` subclasses: `Source::Error`, `InvalidMappedColumnsError`, `TargetSchemaError` | yes: `error.codes`, and `error.errors` with the fields that locate each mistake | `mapped_column_not_in_file` |
| A row that can't be loaded | not raised: a `FailedRow` with `ColumnError`s, given to the block | yes: `code` and `kind` | `value_too_long` |

**Collect, then stop.** A check keeps going after a mistake for as long as the next checks don't depend on it, then
raises one error with every mistake, so the consumer fixes them in one round. It stops at the first mistake only when
nothing after it can be checked: a settings file that is not YAML, mapped columns that are not a Hash, a file with no
header.

**One sentence, one place.** The sentences of raised errors are functions in `errors.rb` (`ENTRIES` of each class and
`ArgumentMessages::MESSAGES`); the sentences of row errors are functions in `ErrorCatalog::ERRORS`. A spec compares a
component's error with the catalog's call, so each sentence is written and tested once.

**Codes name a subject and what is wrong with it**, in words a person could say: `mapped_column_not_in_file`,
`source_row_too_long`, `value_not_unique`. Programs read `code` and `kind`; `message` is for people and may be
reworded.

### Settings: once, by convention, overridable per call

| Precedence | Where | Example |
|---|---|---|
| 1. The call's argument | `run(chunk_size: 500)` | changes that one call only |
| 2. The settings file | `config/pipeforge.yml` | `execution: {chunk_size: 1000}` |
| 3. The built-in default | `Configuration::DEFAULTS` | `chunk_size: 2000` |

Behaviour that stays the same across migrations goes in the file (chunk size, matching thresholds, the adapter). Input
that belongs to one migration goes in the call (the source, the model, the mapped columns, `mode`, `offset`).

## Flows

### Building a migration

```mermaid
flowchart LR
    A["Migration.new(source_io:, target_model_name:)"] --> B{"IO answers read,<br/>rewind, seek?"}
    B -- no --> E1["ArgumentError"]
    B -- yes --> C["CsvReader#headers:<br/>read header + first row"]
    C -- unusable --> E2["Source::Error<br/>source_empty, source_header_blank,<br/>source_header_duplicated,<br/>malformed_row, source_row_too_long"]
    C -- ok --> D["target_class.new:<br/>find the loaded model, check its table"]
    D -- fails --> E3["TargetSchemaError<br/>model_not_found, target_table_not_found"]
    D -- ok --> F["target.schema"] --> G["ready: header and schema kept"]
```

The header is read before the target is built, so a broken file stops before the database is asked anything.

### `analyze_headers`

```mermaid
flowchart LR
    H["header names"] --> T["Tokenizer: words"]
    S["schema column names"] --> T
    T --> P["PairScorer: every target × source pair"]
    P --> M["Matcher: drop pairs below the threshold,<br/>sort best first, walk and pick"]
    M --> R["HeaderAnalyzer::Result<br/>matches + metadata, unmatched both sides"]
```

It reads no value and no row. The same names and settings give the same result.

### `analyze_column_values(mapped_columns:)`

```mermaid
flowchart TB
    A["mapped_columns"] --> B["MappedColumns: shape (ArgumentError),<br/>then fit (InvalidMappedColumnsError)"]
    B --> C["one ColumnSummaryBuilder per mapped column"]
    C --> D["each row of the file"]
    D --> E{"cell empty, or<br/>mapped to blank?"}
    E -- yes --> F["empty += 1"]
    E -- no --> G{"already listed?"}
    G -- yes --> H["count += 1"]
    G -- no --> I["target.cast_value(mapped value)"]
    I -- not castable --> J["incompatible: value_not_castable"]
    I -- castable --> K["ColumnLimitsChecker"]
    K -- within limits --> L["compatible, with casted_to"]
    K -- over a limit --> M["incompatible: value_too_long,<br/>value_out_of_range, value_not_allowed"]
```

Each distinct value is cast once; repeats are only counted.

### `run(mode:, mapped_columns:, offset:, chunk_size:)`

```mermaid
flowchart TB
    A["run"] --> B["check mode, offset, chunk_size together<br/>(ArgumentError)"]
    B --> C["MappedColumns (as above)"]
    C --> D{"mode"}
    D -- ":dry_run" --> E["target.transaction(rollback_at_end: true)"]
    D -- ":run" --> F["no outer transaction"]
    E --> G
    F --> G["for each chunk of chunk_size rows, after skipping offset rows"]
    G --> H["RowTransformer + build_record for every row of the chunk"]
    H --> I["preload_parents once for the chunk"]
    I --> J["for each record, in file order"]
    J --> K["valid? (model's errors)<br/>then SchemaChecker on attributes"]
    K --> L{"any error?"}
    L -- yes --> N["FailedRow"]
    L -- no --> M["load: own transaction or savepoint"]
    M -- refused --> N
    M -- written --> O["valid row"]
    N --> P["ChunkResult to the block"]
    O --> P
    P --> G
    G -- end of file --> Q["RunResult: totals"]
```

Two orders here are deliberate:

- **A row is loaded before the next is validated**, so the model's uniqueness validation sees earlier rows of the same
  file.
- **The schema check runs after the model's validation**, on what the record holds, because callbacks and casting can
  change a value (a decimal rounded to its scale can gain a digit before the point).

The two modes differ only in their transactions:

| | `:run` | `:dry_run` |
|---|---|---|
| Outer transaction | none | one, rolled back when the last chunk is done |
| Each row | its own committed transaction | a savepoint inside the outer one |
| A row the database refuses | undone alone; the run goes on | rolled back to its savepoint; the run goes on |
| The consumer's block | runs once after each chunk, outside any transaction | runs once after each chunk, inside the outer transaction, so it must not write to the target database |
| A `Source::Error` in a later chunk | rows of earlier chunks stay written | nothing stays |
| What stays afterwards | every valid row | nothing, except sequence numbers handed out |

How the arguments change the path:

| Argument | Effect |
|---|---|
| `mode` | `:dry_run` adds the outer rolled-back transaction; `:run` does not. Anything else raises before any work. |
| `offset` | skips that many data rows; row numbers stay absolute (the first row processed is `offset + 1`). Past the end: no chunk, totals of zero. |
| `chunk_size` | rows per chunk, per `preload_parents` call and per block call; defaults to `execution.chunk_size`. |
| block | optional; given each `ChunkResult` as soon as its chunk is done. Without one, only the totals come back. |

## What is not built

These parts appear in the decisions but not in `lib/`. They're listed in the [roadmap](../roadmap.md): batch loading
(`insert_all!`, `strategy`, `skip_callbacks`), the dry run's lock timeout, a checkpoint written by the library,
consumer-configured synonyms and aliases, value-mapping suggestions, a second adapter, MySQL, other source formats and
a command-line tool.
