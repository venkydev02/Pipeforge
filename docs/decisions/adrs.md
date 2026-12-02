# Pipeforge's decisions, as a story

This page tells the 36 architecture decisions (ADRs) of Pipeforge from the first design to the first release. For each
one it says what led to it, what was decided, and what it led to. Decisions that were later replaced or narrowed are
still here, because a reader can't see why the design looks the way it does without them.

This is the one decision record of the project, and it describes the library as it is built today. The original,
dated text of every decision and amendment, as it was written during the build, is kept in the
[`v0.1.0` version of this file](https://github.com/venkydev02/Pipeforge/blob/v0.1.0/docs/decisions/adrs.md).

A new decision is added here as a new numbered ADR, and the decisions it changes get a new status in the same change.

## Words used on this page

- **ADR** (architecture decision record): a short, numbered note of one decision: its context, the decision and its
  consequences. Pipeforge's ADRs are numbered 01 to 36.
- **Amendment**: a dated change to one part of an ADR, written below it. The rest of the ADR stands.
- **Supersede**: a later ADR replaces an earlier one, or part of it.
- **Consumer**: the developer who uses the library in their application.
- **Stage**: one public call of the library: `analyze_headers` (match the columns by name), `analyze_column_values`
  (measure the values) and `run` (validate and load the rows).
- **Source column**: a column of the CSV file, named by its header. **Target column**: a column of the table being
  loaded. **Target model**: the application's model class whose table is loaded, for example `"Employee"`.
- **Mapped columns**: the Hash the consumer writes to say which source column fills which target column.
- **Value mapping**: part of one entry of the mapped columns that rewrites values of the file, for example
  `"Left" => "inactive"`.
- **Adapter**: the part of the library that talks to one database library (ActiveRecord for now). **Core**: everything
  else, which names no database library.
- **Row-access boundary**: the rule that only the loading part of the adapter touches rows that are already in the
  target database (see ADR-11).
- **Dry run**: the whole run inside one database transaction that is rolled back at the end.

## How to read the status of a decision

| Status | Meaning |
|---|---|
| **In force** | The decision holds today, as written. |
| **In force, amended** | It holds, with the changes of its dated amendments, summarised under the decision. |
| **Partly superseded** | Some items were replaced by a later ADR; the rest holds. |
| **Superseded** | A later ADR replaced it. Kept as history. |
| **Overtaken** | No ADR replaced it by name, but a later decision removed the problem it solved. Nothing in the code follows it. |
| **Deferred** | Decided, or proposed, but not built for the first release. Listed in the [roadmap](../roadmap.md). |

## The decisions at a glance

The lines show which decision replaced or narrowed which. A decision with no line into it is still in force.

```mermaid
flowchart LR
    subgraph first["The first design (Oct 8)"]
        A01[01 Planner, Builder, Runtime]
        A03[03 Two-stage validation]
        A04[04 UnresolvedReference]
        A05[05 Four validation states]
        A06[06 Consumer-owned loaders]
        A07[07 Direct vs relationship mappings]
        A08[08 No ORM in the engine]
        A09[09 engine.yml]
        A10[10 PlanDraft, optional review]
    end

    A11[11 Built-in ActiveRecord access]
    A12[12 Names only]
    A13[13 Acknowledgement flag]
    A14[14 Staged methods]
    A15[15 FKs are plain columns]
    A16[16 Core gem + adapter gem]
    A17[17 One run entry point]
    A20[20 Target is a table]
    A21[21 config/pipeforge.yml]
    A23[23 One folder, gem per adapter]
    A24[24 Boundary kept by review]
    A26[26 Target is a model]
    A28[28 Target class]
    A35[35 One gem, adapter registry]
    A36[36 Pipeforge::Migration]

    A06 --> A11
    A08 --> A11
    A10 --> A13 --> A14
    A01 --> A14
    A14 --> A17
    A03 -.overtaken.-> A15
    A04 -.overtaken.-> A15
    A07 -.overtaken.-> A15
    A05 -.overtaken.-> A17
    A11 --> A15
    A11 --> A16 --> A23 --> A35
    A16 --> A28
    A23 --> A24
    A20 --> A26
    A09 --> A21 --> A36
```

### What holds today

If you read only one table, read this one. It names, for each topic, the decision that settles it now.

| Topic | Today | Settled by |
|---|---|---|
| Public entry point | `Pipeforge::Migration.new(source_io:, target_model_name:)` with three stages | ADR-14, ADR-36 |
| How columns are matched | By column names only, best score first, deterministic | ADR-12 (amended) |
| Review | The consumer's own step between calls; no flag and no build step | ADR-14, ADR-17 |
| Independence of the stages | Each stage checks its own input; `run` needs nothing from the others | ADR-18 (amendment of 2026-10-25) |
| Foreign keys | Ordinary columns holding the parent's id; names are mapped to ids with a value mapping | ADR-15 |
| Loading | One row at a time through the model, `save!(validate: false)` after validation | ADR-17 (amendments of 2026-11-02) |
| Dry run | The same path inside one transaction that is rolled back | ADR-17 |
| Types and limits | Read from the model and the table; casting is the model's own | ADR-18 (amendments) |
| Which columns can be loaded | Not the primary key, ignored, generated or array columns | ADR-22 (amended) |
| Failed rows | Row number, the record's attributes as JSON, at most one error for each column | ADR-30, ADR-31, ADR-33 |
| Error shape | Seven fields, built by one catalog | ADR-34 (amended) |
| Packaging | One gem with every adapter; the settings name the adapter | ADR-35 |
| Settings | `config/pipeforge.yml`, found by convention, read once at boot | ADR-21, ADR-36 |
| Database | PostgreSQL only for the first release | ADR-27 |
| Names in fields | A text that names something ends in `_name` | ADR-29 |

---

## Chapter 1. The first design (October 8)

The project started from one idea: a migration has to be planned before it runs, and a person has to review the
plan. The first nine decisions describe a planning tool with an engine behind it. Most of them were replaced within a
week, once the build started, but they explain the shape of what came after.

### ADR-01: Planner, Plan Builder and Runtime

**Status: superseded** (by ADR-10, ADR-13 and finally ADR-14).

- **Led to it:** mixing "what should be mapped" with "load the rows" couples a guess to a loop that writes data.
- **Decision:** three parts. A Planner recommends a plan, a Plan Builder checks the consumer's decisions and builds a
  `MigrationPlan`, and a Runtime streams the plan into the database.
- **Led to:** the idea that each step hands over an explicit object survived and became ADR-14's "every stage
  boundary is a contract". The plan object itself did not survive: the stage results became the plan.

### ADR-02: Bounded streaming in chunks

**Status: in force for the run; superseded for the column values stage** (ADR-18 amendment of 2026-11-02).

- **Led to it:** files with millions of rows can't be loaded into memory.
- **Decision:** read the source in chunks of a configurable size (2,000 by default), never the whole file.
- **Led to:** the run still holds one chunk at a time (`execution.chunk_size`). The column values stage gave up the
  memory bound on purpose: it keeps every distinct value, because a list cut short would hide values the consumer
  needs for a value mapping. The cost is documented for the consumer.

### ADR-03: Two-stage validation, before and after resolving references

**Status: overtaken** by ADR-15.

- **Decision:** check formats and types before looking up a parent row, and check foreign keys only after the lookup,
  so that `"Acme"` is not flagged as a bad integer for `company_id` before it was resolved.
- **Led to:** nothing. ADR-15 removed the lookup, so there is nothing to resolve and no second stage.

### ADR-04: An explicit `UnresolvedReference` instead of `NULL`

**Status: overtaken** by ADR-15.

- **Decision:** a failed lookup gives an `UnresolvedReference` object, so a missing parent is not confused with a
  missing value.
- **Led to:** the distinction survived as two error codes: `value_missing` for an empty foreign key and
  `parent_missing` for a value that no parent row has.

### ADR-05: Four validation states

**Status: overtaken.** Never built. The early protocols draft listed it as an open question; ADR-17 replaced it in practice with the
`origin` and `code` of each error.

- **Decision:** `VALID`, `HARD_FAILURE`, `DELEGATED` and `UNRESOLVED`, so that the engine does not reject a row that the
  application's own logic would accept.
- **Led to:** the concern behind it, "do not reject what the model would accept", became ADR-17's rule that the model's
  own validations run on every row and the core adds only the checks the table enforces.

### ADR-06: The loader belongs to the consumer

**Status: superseded** by ADR-11.

- **Decision:** the core defines a loading contract; ORM loaders are written by the consumer.

### ADR-07: Direct mappings and relationship mappings

**Status: overtaken** by ADR-15. Without lookups, every mapping is direct.

### ADR-08: No framework or ORM in the core

**Status: superseded** by ADR-11; its goal came back, narrowed, in ADR-16.

- **Decision:** a pure-Ruby core with no Rails or ActiveRecord dependency; ORM support is the consumer's code.

### ADR-09: Settings written once, in `engine.yml`

**Status: in force, renamed** (ADR-21: `config/pipeforge.yml`; ADR-36: no `engine:` key).

- **Led to it:** passing batch sizes and error policies on every call repeats them and lets them drift.
- **Decision:** the consumer writes the behaviour once in a settings file; a call can override a setting.
- **Led to:** the precedence rule that still holds: a call's argument, then the settings file, then the built-in
  default.

### ADR-10: One `PlanDraft` input, optional review, a state-only plan

**Status: partly superseded** (by ADR-12, ADR-13, then ADR-14).

- **Led to it:** the "consumer decisions" that the Plan Builder read had no defined shape.
- **Decision:** one input format, `PlanDraft`, with **state** (what the consumer may edit: mappings, defaults) and
  **facts** (scores, evidence, warnings). The Builder reads only state. Review is optional.
- **Still in force:** the split between state and facts. Facts are recomputed on every call and never read back; only
  the mapped columns and the value mappings are input. This is why the stage results today can be stored and shown,
  and why editing a fact has no effect.

---

## Chapter 2. The library reaches the database itself

### ADR-11: The engine uses ActiveRecord and has built-in target access

**Status: in force, narrowed** (by ADR-15 for lookups, by ADR-16 and later for packaging).

- **Led to it:** with ADR-06 and ADR-08, every consumer had to write connections, parent lookups and loaders. That
  is the hardest part of a migration, so the library saved the consumer almost nothing.
- **Decision:** depend on ActiveRecord and read the schema and the model metadata directly. Keep one rule as a module
  boundary, the **row-access boundary**: the analysis stages read only the source file and metadata (columns, types,
  keys, enums, associations), never rows of the target, value distributions or "is this table empty". Only the loader
  touches rows.
- **Led to:** ADR-12 (if analysis can't read target data, names must rank the columns), ADR-15 (the lookup was the
  only other part that read rows, and it was removed), and ADR-16 (keep the ORM out of the core even though the
  library uses one). Removed for good here: a consumer-supplied SQL executor, `unresolved_policy: defer`,
  whole-job transactions and concurrency above 1.

---

## Chapter 3. How columns are matched

### ADR-12: Recommendations are ranked by column names only

**Status: in force, amended** (2026-10-21 twice, 2026-10-23). How matching behaves today, with examples, is in
[matching columns](../../guides/matching-columns.md). The reasons behind each rule are below.

- **Led to it:** the first scoring weighed names 0.45, types 0.25, values 0.20 and structure 0.10, with hard gates on
  types and values. A few dirty values could remove the obviously right column, and one number hid why a pair won.
- **Decision:**
  - A name is split into lowercase words (at separators, camelCase, acronym runs and digits).
  - Two words score `shorter length / longer length` when the shorter is the start of the longer, otherwise 0.
  - Two columns score `2 × (sum of word scores) / (words on both sides)`, as a percentage, minus a fixed penalty when
    the matched words are in another order.
  - Pairs are taken best score first. Values never change a score.
  - Abbreviations and synonyms come from the consumer, not from a built-in dictionary.
- **Amendments:**
  - *2026-10-21:* plurals are no longer turned into singulars (no short rule list is right for English: `news`,
    `buses`). `name` against `names` scores 80 by the prefix rule. The removal of the table name from column names was
    built and taken out for the same reason.
  - *2026-10-21, then replaced on 2026-10-23:* tied pairs were briefly listed as "doubtful" and matched to nothing.
  - *2026-10-23:* the result is the matches by target column with the metadata of each target column. There is no
    doubtful list. A source column is shared by targets that tie on it, and the consumer chooses. Inside one target, a
    tie goes to the source name that sorts first and the others are listed in `tied_with` (now
    `tied_source_column_names`, ADR-29). A trailing `id` is an ordinary word.
- **Led to:** ADR-14 (if names alone decide matches, matching and value work can be separate steps) and ADR-25 (the
  shape of the matches).
- **Not built:** the consumer-configured synonyms and per-column aliases of item 4, and the safe value-mapping
  suggestions (exact matches to enum labels, a boolean word list). The settings file refuses `synonyms` and
  `column_aliases` today as unknown settings. Both are on the [roadmap](../roadmap.md).

#### Why each matching rule is what it is

ADR-12 was worked out as sixteen small decisions, D1 to D16, on 2026-10-09 and 2026-10-10. For each rule still in
force, the reason and the alternatives that were weighed:

| Rule | Decision | Why | Considered and not chosen |
|---|---|---|---|
| D1 Words | Split a name into lowercase words at separators, camelCase, acronym runs (`HTTPServer` → `http`, `server`) and digits. No stop words. | This is how identifier-splitting tools and schema-matching systems normalise names, and both sides must split the same way or words won't line up. Stop words (`no`, `of`, `number`) are easy to get wrong. | Turning plurals into singulars: no short rule list is right for English (`buses` → `buse`, `news` → `new`), and a wrong cut makes two different words equal. Removing the table name from column names: it also cut words that only start like the table name (`use_count` on `users`). Both were built and removed. |
| D2 Word score | Two words score `shorter / longer` when the shorter is the full start of the longer, otherwise 0 (`addr` against `address` is 57, `name` against `username` is 0). | It reproduces the first example the project started from (`First` against `F` is 20). Dividing by the longer word stops `name` scoring 100 against `namesake`; requiring a full start stops matches inside a word (`id` in `video`). | Suffix matching and fuzzy scores (n-grams, Jaro-Winkler): they catch typos and compounds but are hard to explain. |
| D3 Synonyms | No built-in abbreviation dictionary; synonyms and aliases come from the consumer (not built yet). | Abbreviations depend on the business. The importers surveyed (react-spreadsheet-import, tableflow, Dromo) all use alias lists declared by whoever owns the target, and none ships a general dictionary. | Mining abbreviations automatically: neither small nor deterministic. |
| D4 Column score | `2 × (sum of word scores) / (words on both sides)`; each source word is used once. | Counting only the target's words makes extra source words free, so `Name`, `User Name` and `Company Name` would all tie at 100 for `name`. The symmetric form keeps the ranking, stays between 0 and 100 and compares across targets. | Summing over the target's words only. |
| D5 Ties | Take pairs best score first; a source is shared only by targets that tie on it at the same score; inside one target the tie goes to the name that sorts first and the others are listed. | A plain `Name` scores 67 against `first_name`, `last_name` and `full_name`; ranking each target alone would give one source to all three. Best-first is deterministic and easy to explain: "the highest score claimed it first". | Optimal assignment (the Hungarian method): it can score higher in rare cases but is hard to explain. |
| D6 Names only | Values, types and constraints never remove a pair or change the ranking. | The consumer can reproduce every recommendation from the names alone, and one dirty value in a million (`twenty` in `Age`) can't demote the right column. Whether the data loads is answered by the dry run. | The weighted formula and the hard gates of the first design, and adjustments of about ±15 points from types and values. |
| D7 Every target visible | Every target column appears, either matched or unmatched; a pair under `recommendation.inclusion_threshold` (55) is not a match. | A target with no recommendation would look forgotten. | Listing weak pairs as "doubtful" guesses (D14, replaced on 2026-10-23). |
| D9 Word order | Matched words in another order lose a fixed `recommendation.reorder_penalty` (10 points) once per pair (`Birth Date` against `Date of Birth` is 70). | The same meaning is often written in another order, so a reordered name should still match, but the same-order column should win a tie. | Strict order: it would drop `Birth Date` against `Date of Birth` to 40, under the threshold. Ignoring order: a reordered name would tie with the exact one. |
| D10 Unwritable columns | Columns the database fills or refuses to write are never recommended; ADR-22 later left them out of the schema. | A generated column refuses every row, and an auto-numbered key can clash with ids the database hands out later. | |
| D11, D12 Values | The column values stage exists for value mappings and keeps every distinct value; whether data loads comes from the dry run. | Before value mappings are written, a "loadable" percentage on raw values misleads. A list cut short would hide values the consumer needs to map. | A cap of 1,000 values per column. |
| D13 Suggestions | Suggest a value mapping only when certain: an exact enum label ignoring case and punctuation, or a fixed yes/no word list (not built yet). | A wrong value mapping corrupts data silently; an unmapped value is visible and the dry run shows what happens to it. | Guessing by likeness ("`A` starts like `active`"). |
| D16 Reference columns | A foreign key column is ranked by name like any other; a trailing `id` is an ordinary word. | The names can't tell whether a source holds ids, codes or names, so no rule assumes it. The lookup by another column was replaced by ADR-15. | A marker that dropped `id` before scoring. |

D8 (the acknowledgement flag), D14 (the draft's layout) and D15 (the draft's JSON) described the plan draft, which
ADR-13, ADR-14 and ADR-17 replaced.

**Research sources:** [Cupid](https://www.microsoft.com/en-us/research/publication/generic-schema-matching-with-cupid/),
[COMA](https://old.dbs.uni-leipzig.de/file/vldb01.pdf), [Valentine benchmark](https://arxiv.org/pdf/2010.07386),
[XML matchers survey](https://arxiv.org/pdf/1407.2845),
[react-spreadsheet-import](https://github.com/UgnisSoftware/react-spreadsheet-import),
[tableflow csv-import](https://github.com/tableflowhq/csv-import),
[Dromo mapping guide](https://dromo.io/blog/data-mapping-best-practices-csv-imports),
[AMAP](https://sites.udel.edu/se-research/2008/05/05/amap-automatically-mining-abbreviation-expansions-in-programs/).

### ADR-25: The matches are a list of entries

**Status: in force** (field names renamed by ADR-29).

- **Led to it:** `matches` was a Hash keyed by target column while `unmatched_target_columns` was a list of
  `{name:, metadata:}`: one concept, two shapes.
- **Decision:** both are lists in table order, and each entry names its target column in a field.
- **Led to:** consumers read a match with `matches.find { |match| match[:target_column_name] == "email" }`. The
  `mapped_columns` input stays a Hash keyed by target column, because the consumer writes one entry for each target.

---

## Chapter 4. Where review happens

These three decisions were made in four days and show the design settling on the simplest form.

### ADR-13: An acknowledgement flag is required to build

**Status: superseded** by ADR-14.

- **Led to it:** with names-only ranking, a recommended plan can be wrong, so review mattered. A gate based on
  confidence tiers was judged complex and unreliable.
- **Decision:** the Planner returns one JSON draft (findings, draft plan, `acknowledgement_flag`), and the Builder
  refuses any draft whose flag is not `true`.
- **Led to:** the flag marked a review the library could not see, and a consumer could set it from code. ADR-14
  removed it a day later.

### ADR-14: Staged methods; every stage boundary is a contract

**Status: in force, partly superseded** (`build_plan` and `dry_run` removed by ADR-17; the staleness rule removed by
the ADR-18 amendment of 2026-10-25; amended 2026-11-26).

- **Led to it:** one draft mixed names, values and the flag, so the value scan ran before anyone knew whether the
  column mapping was right, and there was no clear place to see the facts again after an edit.
- **Decision:**
  - One method for each stage. A stage is a function of its arguments; the object keeps no stage state between calls.
  - Calling the next stage is the consumer's review. There is no flag.
  - Measuring again after an edit is the same method called again.
  - Every stage takes and returns a named value object with documented fields that converts to plain JSON (`to_h`).
- **Amendment (2026-11-26):** building the object reads the header and builds the target once, so an unusable header
  or a missing model is reported by `Migration.new` before any stage, and a bad header stops before the database is
  asked anything.
- **Led to:** ADR-17 (one runtime entry point that takes the mapped columns) and ADR-18 (each stage checks its input).
  The promise of a "hash constructor" for each result was not built; results give `to_h` only.

---

## Chapter 5. Foreign keys without lookups

### ADR-15: Foreign keys are plain columns; lookup deferred; rows are saved through the model

**Status: in force** (item 2 narrowed by ADR-17 to allow a future batch path; amended 2026-10-23).

- **Led to it:** the consumer already edits value mappings, so a name in the file (`"Acme Corp"`) can be mapped to the
  id of its parent row (`42`) with no new feature. The library cannot create a missing parent, so a failed lookup is
  an error whichever way it is done. The lookup added convenience, not capability, and it was the only part besides
  the loader that read target rows.
- **Decision:**
  - A foreign key column holds the parent's primary key; there is no lookup and no resolver.
  - Rows are saved through the model, so its validations run, including the check that a required parent exists.
  - The header result describes a foreign key from metadata only: the association and the parent table.
- **Led to:** ADR-03, ADR-04 and ADR-07 lost their purpose. The row-access boundary narrowed: only the loader writes
  rows, and the model's own validations read the parents and the values they check.
- **Deferred:** lookup by a parent column, creating missing parents, bulk loading.

---

## Chapter 6. The core, the adapter and the package

This chapter took five decisions to get right. The goal stayed the same: keep the core free of any database library
so that a second ORM could be added. The form changed four times.

### ADR-16: A framework-agnostic core; one distribution per adapter

**Status: partly superseded.** Item 1 (two gems) by ADR-23 then ADR-35; the 2026-10-17 amendment (`TargetAdapter`) by
ADR-28. The rule that the core never names an ActiveRecord class stands.

- **Led to it:** ADR-11 made the library use ActiveRecord, but Sequel or another ORM might follow.
- **Decision:** two gems from one repository, a core gem (`pipeforge`) and an adapter gem (`pipeforge-activerecord`).
  The adapter owns the schema, the loader, transactions and the mapping of database errors.
- **Amendments (2026-10-17):** the core reaches the adapter through a module, `TargetAdapter`, which the adapter gem
  installs; the two gems live in two folders.

### ADR-19: The source reader owns the source

**Status: in force, amended** (2026-10-18, 2026-11-24); its fingerprint parts were removed on 2026-10-25.

- **Led to it:** the three stages each read the file and would each repeat the reading rules.
- **Decision:** one class for each source format (`Source::CsvReader`) reads the file and gives the core the header
  names and the rows. Adapters give access to data and never validate; every check stays in the core.
- **Amendments:**
  - *2026-10-18:* the reader checks the header (empty file, blank or repeated names) and stops on a row with more cells
    than the header, because that is usually a broken file whose extra cells would otherwise vanish silently.
  - *2026-11-24:* the three source error classes become one, `Source::Error`, told apart by code; a source object
    without `read`, `rewind` or `seek` is a plain `ArgumentError`.

### ADR-23: One repository folder; each adapter is a gem that carries the core

**Status: superseded** by ADR-35.

- **Led to it:** nobody can use the core without an adapter, so publishing it alone added a release order and a
  version range that helped no one.
- **Decision:** one `lib`, one spec suite, one gemspec for each adapter, carrying the core.

### ADR-24: The core's independence is kept by review

**Status: in force.** Supersedes ADR-23 item 5.

- **Led to it:** two specs enforced the boundary: one loaded the core alone, one scanned the core's code for the words
  `ActiveRecord` and `ActiveSupport`. They checked an implementation rule, not something a consumer sees, and the scan
  could not find a call such as `blank?`.
- **Decision:** the rule stands, and the documentation and code review keep it. No spec checks it.

### ADR-28: The engine reaches the target through a target class

**Status: in force** (the method is `Migration.install_target` since ADR-36).

- **Led to it:** the adapter was a shared object behind the `TargetAdapter` module, and it handed out a second object
  (a "model adapter") for each model, so the schema, the casting and the records of one model were split between two
  objects. The check that an adapter is installed could never fail for a consumer.
- **Decision:** the adapter installs one **target class**. Each migration builds one target for its model. This is
  the **target contract**, a public API from the first release:
  - a target answers `schema`, `cast_value(column_name:, value:)`, `build_record(attributes:)`,
    `preload_parents(records:)` and `transaction(rollback_at_end:)`;
  - a record answers `valid?`, `errors`, `add_error`, `attributes`, `json_attributes` and `load`.
- **Led to:** the `target_adapter_not_installed` error and its class are gone.

### ADR-35: One gem with its adapters; a registry loads the one the settings name

**Status: in force.** Supersedes ADR-23.

- **Led to it:** a gem for each adapter means a gemspec and a release for each, and two adapters in one application
  would install the core twice. ActiveRecord itself ships its database adapters in one gem with a registry.
- **Decision:**
  - One gem, `pipeforge`, with the core and every adapter. The adapter's library is not a dependency of the gem.
  - `AdapterRegistry::ADAPTERS` maps each adapter name to its target class and file.
  - The setting `target.adapter` (default `activerecord`) names the adapter, which is loaded when the gem is
    required, so a missing library stops the application at boot.
  - The adapter's entry file states its library's version range (`activerecord >= 8.0, < 9`).
  - An adapter touches its library only inside methods, never while it loads.
- **Led to:** the first release's packaging. Still open: whether other gems may add adapters.

---

## Chapter 7. One runtime entry point

### ADR-17: One runtime entry point; checkpoints; dry run and run share one path

**Status: in force, heavily amended** (2026-10-29, 2026-11-02 twice). Supersedes ADR-13 and parts of ADR-14.

- **Led to it:** a separate `build_plan` step added a stage the consumer could not act on, because the header and
  value results already show the plan. A large file that fails part way needs a way to continue.
- **Decision (original):** `run(mode:, ...)` with `mode` `:dry_run` or `:run`. Check the input first and report every
  error at once. A dry run and a run share one code path and differ only in their transactions, so they report the same
  failures. Each error has a code that names a subject and what is wrong with it.
- **Amendment of 2026-10-29: build the run in layers, the validation layer first; the engine writes no file.**
  - `run` takes the same `mapped_columns` as the column values stage and nothing from an earlier stage.
  - The `failed_rows:` and `report:` IO arguments are removed: each chunk's result goes to the consumer's block, and
    what to do with failed rows is the consumer's choice.
  - Each row is checked on two levels: the model's own `valid?` through the adapter, then the core's schema checks
    (`SchemaChecker`) on the values the record holds after the model's callbacks.
  - The parents of a chunk are preloaded once.
  - `offset` is the number of data rows to skip; byte offsets are dropped (the CSV reader gives none).
- **Amendment of 2026-11-02: rows are written one at a time; transactions come from the target.**
  - A row that passes is written before the next row is looked at, in its own transaction (`requires_new`: a real
    one, or a savepoint inside a dry run's), with `save!(validate: false)`.
  - A row the database refuses is undone alone and becomes a failed row with `origin: :database`, and the run goes on.
  - The dry run wraps the whole run in `transaction(rollback_at_end: true)`.
  - Because rows are written as they pass, two rows of the file with the same unique value are now caught.
  - The error field `stage` is renamed `origin` (`schema`, `model`, `database`).
- **Amendment of 2026-11-02: `limit` is removed; `chunk_size` is an argument.**
  - Nobody asks for "only n rows of a CSV", and a resume needs only `offset`.
  - `mode`, `offset` and `chunk_size` are checked together. A wrong one is a plain `ArgumentError` listing each.
    Before this, a typo such as `:dryrun` ran as a real run and wrote to the database.
  - Configuration file mistakes become plain `ArgumentError` too, and the eight codes of `ConfigurationError` are
    removed: a mistake in what the consumer wrote is not data their program reacts to.
- **Cast behaviour (accepted):** ActiveRecord casts `"abc"` in an integer column to `0`, and the row loads. The adapter
  doesn't reject it, because rejecting it would make the dry run report something a real run would not do. The
  column values stage shows what each value becomes (`casted_to`) so a person sees it first.
- **Deferred:** the batch strategy (`insert_all!`, `strategy: auto | batch | per_record`, `skip_callbacks`), the dry
  run's `lock_timeout`, and a checkpoint written by the library. The consumer keeps the last row number of each chunk
  instead.

---

## Chapter 8. Each stage checks its input against the current truth

ADR-18 collected more amendments than any other decision. Each of them came from looking at a stage from the
consumer's side.

### ADR-18: Stage input is validated against the current file and schema; types come from the schema

**Status: in force, amended** (20 amendments, 2026-10-21 to 2026-11-24).

- **Led to it:** each request builds a new migration, so a stage's input is a Hash that the consumer may have edited,
  stored, or produced with an older version. The library must not trust types or facts sent back to it.
- **Decision:** the consumer sends state only (source column, value mapping). Types, limits and every fact are read
  again on each call. Unknown keys are rejected. Every stage uses one shared check.

The amendments, grouped by what they settle:

| Topic | What the amendments decided | Dates |
|---|---|---|
| Fingerprints | Removed. A stage compared fingerprints of the file and the schema with an earlier result, which forced a consumer who wanted only `run` through the other stages. The stages became independent public calls. | 2026-10-25 |
| The shape of `mapped_columns` | Keyed by target column; each entry has `source_column_name:` and an optional `value_mapping:`. Written with Symbols, a String key is read as the Symbol, so a mapping read back from JSON works. A wrong shape (an unknown key, an entry that is not a Hash) is an `ArgumentError`; a mistyped `value_mapping` key was silently ignored before. One source column may feed several targets. The consumer's Hash is never changed. | 10-21, 10-23, 10-24, 11-13, 11-24 |
| Data mistakes in the mapping | Four codes, all reported together: `target_column_not_in_schema`, `column_missing_source_column`, `mapped_column_not_in_file`, `required_column_unmapped`. | 10-23, 11-24 |
| What `required` means | After two reversals: a column is required when it is NOT NULL and has no default in the table or the model. The timestamps that a model fills itself count as a default, so a consumer never invents a source column for `created_at`. The model's presence validations are not consulted. | 10-23 (twice), 10-24 (twice) |
| Where types come from | The model's attribute types (`type_for_attribute`), so an `attribute` override counts. | 10-23, 10-24 |
| How a value is judged | The adapter casts it the way the model would (`cast_value`), and one class, `ColumnLimitsChecker`, checks the cast value against the column's limits. The run's `SchemaChecker` uses the same class, so the two stages can't disagree on a limit. The core's own patterns for numbers, dates and booleans (`TypeChecker`) are removed. | 10-29, 11-12, 11-13 |
| Integers and floats | Unsigned integers are handled (`unsigned`, later `is_signed`: `true`, `false`, or `nil` for a column with no sign). Floats respect their size; `1e9999` is infinity and out of range. A decimal is rounded to its scale before its digits are counted, as the database does. | 10-29, 11-15 |
| Every distinct value is kept | The column values stage reads row by row and keeps every distinct value; the 1,000-value cap and the `source` settings section are removed. A value missing from a list can't be mapped. | 11-02 |
| Stage name | "Value stage" becomes the **column values stage** (`analyze_column_values`, `ColumnValueAnalyzer`). | 11-02 |
| The listed values | Each distinct value has `value` (the text of the file), `count`, `mapping_applied`, `mapped_value` and `casted_to` (what the model makes of it, in JSON types), and `reason` when it doesn't fit. `type_compatibility` gives way to `compatible_count` and `incompatible_count`. | 11-12, 11-13 (twice) |
| JSON columns | A text in a json or jsonb column is decoded as JSON, so the column stores the object and not a quoted string. A text that is not JSON can't be cast. | 11-12 |
| Enums | An enum column is a set of labels. The stored numbers are not accepted, in both stages, with the same code. | 11-15 |
| Small renames | `columns` → `column_summaries`; `source_identifier` removed from the results. | 11-15, 11-23 |

---

## Chapter 9. Naming the target

### ADR-20: The target is a table name

**Status: superseded** by ADR-26 (its 2026-11-25 amendment, the code `model_not_found`, still holds).

- **Led to it:** a model class is an ActiveRecord idea; every database library has tables.
- **Decision:** the consumer names the table; the adapter finds a model for it.
- **Led to:** two open questions: which model to use when several share a table, and which class under single-table
  inheritance. ADR-26 answered both by reversing the decision.
- **Amendment (2026-11-25):** the code for a model that is not found is `model_not_found`, without an adapter
  prefix, because every ORM adapter has the concept of a model.

### ADR-26: The target is named by its model class

**Status: in force.**

- **Decision:** `target_model_name: "Employee"`. The adapter finds the loaded class by name and never loads one
  itself. A class under single-table inheritance is used as named. A missing table is `target_table_not_found`.
- **Led to:** the consumer names the class they already know. In Rails development, where models load on first
  reference, the consumer must refer to the class before creating the migration.

---

## Chapter 10. Settings

### ADR-21: The settings file is found by convention

**Status: in force** (the `engine:` key removed by ADR-36).

- **Led to it:** a path that every consumer passes is not a choice anyone makes usefully. RSpec and Bundler find their
  files by name and place.
- **Decision:** the file is `config/pipeforge.yml` relative to the working directory. A missing file is not an error:
  every setting has a default. The settings are read once, when the gem is required, so a bad file stops the
  application at boot.
- **Led to:** one configuration per process. A misspelled file name is silently ignored, which is the accepted cost of
  "no file means defaults".

---

## Chapter 11. What the schema offers

### ADR-22: The schema holds only the columns that can be given a source column

**Status: in force, amended** (2026-11-10).

- **Led to it:** the core only needs the columns it can match and load. Listing the others with a status only echoed
  knowledge of one adapter.
- **Decision:** the adapter leaves out the primary key, the columns the model ignores and generated columns.
  Timestamps stay.
- **Amendment (2026-11-10):** array columns are left out too. The PostgreSQL audit found that an `integer[]` column
  crashed both stages, because the adapter reports it as `integer` and the integer check was given an Array.
- **Led to:** a consumer can't keep the ids of the old system by mapping a source column to the primary key.

### ADR-32: Polymorphic association columns are described

**Status: in force.**

- **Led to it:** a polymorphic `belongs_to` uses an id column and a type column. Without a description, a mapping
  screen could not tell that they go together.
- **Decision:** `TargetColumn` has `polymorphic`: `nil` or `{association_name:, role:}` with role `"id"` or `"type"`.

---

## Chapter 12. What a result looks like

### ADR-29: A name ends in `_name`, an object has no suffix

**Status: in force.**

- **Led to it:** the same word held a text and an object: `source_column` was the text `"Mail"` next to
  `target_column`, a `TargetColumn` object. A reader had to find the line that made a value to know which it was.
- **Decision:** a text that names a column, table, model or association ends in `_name`; a list of names ends in
  `_names`. The public fields follow: `target_model_name:`, `source_column_name:`, `tied_source_column_names`,
  `unmatched_source_column_names`.

### ADR-30: A failed row shows the attributes of its model record

**Status: in force** (its narrowing to mapped columns by ADR-31 item 4 was undone by ADR-31's amendment).

- **Led to it:** a failed row showed the mapped text of the file, but the errors were found on what the record holds
  after casting, defaults and callbacks. A failed row could disagree with its own errors. A wrapper class,
  `RowCandidate`, repeated the record's methods.
- **Decision:** `FailedRow(row_number:, attributes:, errors:)`, where `attributes` is the record's values as JSON
  types. `RowCandidate` is removed.

### ADR-31: The run works on the resolved mapped columns

**Status: in force, amended** (2026-11-23).

- **Decision:** `run` resolves the mapped columns as the column values stage does (`ResolvedMappedColumn`), and the
  run's parts take those instead of the whole schema. The core's schema checks cover the mapped columns.
- **Amendment (2026-11-23):** a failed row shows every column of the record again, not only the mapped ones, because
  an error can be about a column that a callback filled.

---

## Chapter 13. Errors a consumer can build on

### ADR-33: The model record holds one error for each column

**Status: in force.**

- **Led to it:** a value the record can't hold (an unknown enum label, a text that is not JSON, a polymorphic type that
  names no model) was set aside and turned into an error later, and errors were merged by column and code in two
  places. A bad polymorphic type raised `NameError` and aborted the whole run.
- **Decision:**
  - The record keeps its errors in a Hash by column, and the first error of a column wins.
  - `build_record` doesn't give the record a value it can't hold; it adds `value_not_accepted` instead, so neither the
    preload nor the validation can raise on it.
  - One bad cell is one failed row.

### ADR-34: Every error of a row is built by one catalog

**Status: in force, amended** (2026-11-21).

- **Led to it:** a row's error sentences were written in four classes, the same code had different wording at
  different levels, and the text of ActiveRecord or the database was passed through as the message.
- **Decision:**
  - One Hash of functions, `ErrorCatalog::ERRORS`, keyed by code and kind (`:value_out_of_range_bytes`).
  - Every error has seven fields: `origin`, `code`, `kind`, `target_column_name`, `message`, `details` and `value`.
  - The message is always the library's own. The model's or database's text is the fact `native_message`.
  - A component's spec compares its error with the catalog's call, so each sentence is tested once.
- **Amendment (2026-11-21):** the catalog returns a `ColumnError` object that only the catalog can build
  (`private_constant`, private `new`). `add_error` refuses anything else.

---

## Chapter 14. One database

### ADR-27: PostgreSQL only for the first release

**Status: in force.**

- **Led to it:** SQLite treats a column's declared size and type as a hint. It accepts `"abcdef"` in a `varchar(3)`
  and `abc` in an integer column. Pipeforge reports what the declared schema forbids, so on SQLite it would refuse rows
  that SQLite would load, and the dry run would no longer tell the truth.
- **Decision:** PostgreSQL only. The specs and CI run on PostgreSQL with two databases (`pipeforge_test` and
  `pipeforge_test_secondary`). MySQL stays post-MVP.
- **Led to:** the sample console built on SQLite was removed, and so was the adapter's SQLite-specific integer rule.

---

## Chapter 15. The name

### ADR-36: The entry point is `Pipeforge::Migration`

**Status: in force.**

- **Led to it:** "engine" promises something that runs by itself, and in Rails it also means a mounted application.
  Pipeforge is a library its user drives step by step, with a review between the steps. Nothing was released, so a
  rename broke no user.
- **Decision:** `Pipeforge::Engine` becomes `Pipeforge::Migration`. One object is one migration of one source into
  one target model. The settings file loses its `engine:` key, and its sections are at the top level.
- **Led to:** "migration" in Rails usually means a schema change. The class is under `Pipeforge`, and the documents
  say which meaning they use.

---

## Decided, not built

These were decided or promised by a decision above, and are not in the first release. Each one is on the
[roadmap](../roadmap.md).

| Decision | What is not built |
|---|---|
| ADR-12 | Synonyms and per-column aliases set by the consumer; the settings file refuses `synonyms` and `column_aliases` as unknown settings. The safe value-mapping suggestions. |
| ADR-14 | A constructor that builds a result back from its Hash. Results give `to_h` only. |
| ADR-15, ADR-17 | Lookup of a parent by another column, creating missing parents, batch loading (`insert_all!`, a load strategy, `skip_callbacks`), the dry run's lock timeout, a checkpoint written by the library. |
| ADR-35 | Adapters added by other gems. The registry is a fixed list. |
