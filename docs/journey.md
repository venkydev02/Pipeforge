# The journey: from an idea to the first release

This is the story of how Pipeforge was built, from the first commit on 8 October 2026 to the release workflow on
30 November 2026: 37 commits, pull requests #2 to #32, and 36 recorded decisions. It is written for engineers who
review the work and want to see the engineering: what was tried, what was changed and why, what was hard, and how the
quality was kept.

The decisions themselves are told in [the decisions](decisions/adrs.md). This page is about how they came about.

## Words used here

- **Consumer:** the developer who uses the library.
- **Stage:** one public call: `analyze_headers` (match columns by name), `analyze_column_values` (measure the values)
  and `run` (validate and load the rows).
- **Mapped columns:** the Hash the consumer writes to say which file column fills which table column, with an optional
  **value mapping** that rewrites values (`"Left" => "inactive"`).
- **Dry run:** the whole run inside a transaction that is rolled back.
- **Failed row:** a row that wasn't loaded, with its row number and errors.
- **Adapter:** the part that talks to one database library; the **core** is everything else.
- **ADR:** an architecture decision record. Pipeforge has ADR-01 to ADR-36 in [`decisions/adrs.md`](decisions/adrs.md).
- **Review file:** a local Markdown file that lists the cases a spec must cover, agreed before the spec is written.
- **Mutation check:** breaking a copy of the code on purpose, one small change at a time, to see whether a spec notices.

## The problem

A team receives a CSV export from another system and has to load it into a table of their Rails application. Before
any row is loaded, someone has to answer four questions: which column is which, which values won't fit, which cells
hold a name where the table needs an id, and which rows will fail. Usually a developer finds out by reading the
schema and the model and running a script until it stops complaining. The answers stay in that developer's head, and
the person who understands the data has to ask for them.

Pipeforge's goal was **minimal consumer effort**: the consumer says how a migration should behave, and the library does
the schema discovery, checks the data and loads it, and hands back every answer as data a screen can show.

## The timeline

| Date | Pull request | What changed |
|---|---|---|
| Oct 8 | (first commits) | The idea, the architecture overview, the MVP scope, ADR-01 to ADR-11; the gem skeleton with RSpec and StandardRB |
| Oct 9 | (CI commit) | CI on every pull request to `master` |
| Oct 10 | #2 | Matching by names only (ADR-12, ADR-13); the ADRs tracked in the repository |
| Oct 13 | (commit `574ae0c`) | First code: the value analyzer, the engine entry point, the configuration, value mappings; ADR-14 |
| Oct 15 | #4 | The runtime designed on paper: foreign keys as plain columns, one run entry point (ADR-15 to ADR-17) |
| Oct 24 | #5 | The header stage, the ActiveRecord adapter, and the core and adapter as two gems (ADR-18 to ADR-22) |
| Oct 25 | #6 | The fingerprints removed: the stages become independent |
| Nov 3 | #7 | `run`: the validation layer, then writing rows one at a time |
| Nov 3–4 | #8, #9 | One repository folder; the boundary specs replaced by review (ADR-23, ADR-24) |
| Nov 9 | #10 | The first unit specs written to the new discipline (the header stage) |
| Nov 10 | #11, #12 | The README rewritten for consumers; the target named by its model (ADR-26) |
| Nov 11 | #15 | The PostgreSQL audit's fixes: array columns, integer sizes |
| Nov 13–15 | #16, #17 | JSON columns fixed; the column values result reworked; enum labels; `is_signed` |
| Nov 16 | #18 | PostgreSQL only (ADR-27) |
| Nov 20 | #19 | One target per model, one error per column, one error catalog (ADR-28 to ADR-34) |
| Nov 21–26 | #20 to #27 | Unit specs for the adapter on real models, the run stage, the source readers, the mapped columns, the configuration |
| Nov 27 | #28, #29, #30 | `Engine.new` loads the header and the target; one gem with an adapter registry (ADR-35); end-to-end specs |
| Nov 29–30 | #31, #32 | `Engine` renamed `Migration` (ADR-36), version 0.1.0, guides, the release workflow |

Pull request numbers #1, #3, #13 and #14 do not appear in the subjects of `master`'s commits.

## Part 1. Designing on paper, and changing it three times in four days (October 8 to 11)

The first commits were documents, not code: an architecture overview, an MVP scope, and eleven ADRs. The first design
had three parts (ADR-01): a **Planner** that read the file and proposed a plan, a **Plan Builder** that checked the
consumer's decisions and built a `MigrationPlan`, and a **Runtime** that loaded the plan. The core was meant to know no
ORM, and consumers would write their own loaders (ADR-06, ADR-08). Validation had four states (ADR-05), and a failed
parent lookup produced an `UnresolvedReference` object (ADR-04).

The same dayer-column ali, ADR-11 turned the design around. A core that knows no ORM leaves every consumer to write connections,
parent lookups and loaders, which is the hardest part of a migration. So the library would use ActiveRecord directly.
To keep that power safe, one rule became a module boundary: **the analysis stages never read rows that are already in
the target database.** Only the loader writes rows. That rule shaped what came next.

If analysis can't look at the target's data, what ranks the columns? The first scoring weighted names 0.45, types 0.25,
values 0.20 and structure 0.10, with hard gates. Working through examples showed that a few dirty values could remove
the obviously right column, and that one number hid why a pair won. **ADR-12 (October 10) made names the only signal.**
Names are split into words, words score by prefix, and values never change a ranking. The reasoning was recorded as
sixteen small decisions, D1 to D16, now told under [ADR-12](decisions/adrs.md#adr-12-recommendations-are-ranked-by-column-names-only),
each with the alternatives that were considered: suffix matching, fuzzy scores, a built-in abbreviation dictionary.
All were rejected to keep every score explainable.

The review step changed three times in four days:

1. ADR-10: review is optional; the Planner's draft goes straight to the Builder.
2. ADR-13 (October 10): with names-only ranking, a plan can be wrong, so the Builder refuses a draft unless its
   `acknowledgement_flag` is `true`.
3. ADR-14 (October 11): the flag marked a review the library couldn't see, and any consumer could set it from code.
   It was removed. The design became **one method per stage**, each returning a value object, and the consumer's next
   call is the review.

ADR-14 also set the rule that has held since: **every stage boundary is a named contract**. Each stage takes and
returns value objects with documented fields that convert to plain JSON, and the consumer sends back only **state**
(the mapping), never **facts** (scores, counts), which are recomputed every time.

**Looking back:** this phase designed too much before anything ran. The first design was replaced within four days.
Building one end-to-end path first, and writing the decisions around it, would have been faster. But the documents
made each reversal cheap, explicit and recorded, and the habit of writing a decision down before changing a contract
stayed for the whole project.

## Part 2. The first code and the runtime on paper (October 13 to 15)

The first code (commit `574ae0c`) built the value analyzer, the engine's entry point and the configuration. Two habits
started here. **Configuration errors are collected**, so one error lists every mistake in the file. And **each error
has a stable code**, named as a subject plus what is wrong with it (`unknown_setting`). That naming rule is used for
every code in the library today.

PR #4 designed the runtime before writing it, in three decisions:

- **ADR-15: foreign keys are plain columns.** A parent lookup by name (`"Acme Corp"` → `42`) looked essential. But
  the consumer already edits value mappings, so they can map the name to the id themselves. The library can't create
  a missing parent, so a failed lookup is an error either way. The lookup added convenience, not capability, and it was
  the only part besides the loader that read target rows. Removing it also made ADR-03, ADR-04 and ADR-07 pointless.
- **ADR-16: a framework-agnostic core**, with the ActiveRecord adapter as a separate gem.
- **ADR-17: one runtime entry point** that takes the stage results, with a dry run and a run sharing one code path,
  a checkpoint to resume, and failed rows written to IO objects the consumer passes in.

## Part 3. The header stage, the adapter, and a fingerprint that had to go (October 24 to 25)

PR #5 was the largest change of the project. It moved the reading of the file into one shared class
(`Source::CsvReader`, ADR-19), so the rules about trimming, blank rows and row numbers hold in every stage. It built the
header stage and the ActiveRecord adapter as two gems (ADR-16). It named the target by its table (ADR-20), so that the
core knew no ActiveRecord idea.

It also revisited the question "when is a column required?" four times in two days (ADR-18 amendments of 23 and 24
October):

1. NOT NULL and no default in the database, because the database is the source of truth.
2. Then: the model decides, from its presence validations and its `belongs_to`, because the application loads
   through its model.
3. Then back: NOT NULL and no default, in the table or the model. A column is made NOT NULL on purpose, and validations
   with `if:` conditions aren't certain.
4. Then the exception that stands today: the timestamps a model fills itself count as a default, so a consumer never
   has to invent a source column for `created_at`.

Each reversal came from looking at a real model from the consumer's side.

PR #5 also added a **fingerprint**: a SHA-256 of the parsed rows, so a stage could tell whether the file changed since
an earlier stage. One day later, **PR #6 removed it**. A fingerprint made a later stage depend on an earlier result, and
forced a consumer who only wanted `run` to go through the other stages first. This was a turning point: from then on,
**the stages are independent public calls** (ADR-18 amendment of 25 October). Each one checks its own input against
the current file and schema, and whether the file changed between calls is the consumer's question.

## Part 4. Building `run` in layers (November 3)

PR #7 built `run` in two layers, in one pull request with a commit for each.

**The validation layer.** Each row is mapped (`RowTransformer`), given to a record built by the adapter, and checked on
two levels: the model's own `valid?`, and the core's checks of the table's limits (`SchemaChecker`), on the values the
record holds after the model's callbacks. Three decisions made in this layer shaped the rest of the project:

- **The core stopped judging types itself.** It had its own patterns for numbers, dates and booleans (`TypeChecker`).
  They were replaced by asking the adapter to cast the value the way the model would (`cast_text`, now `cast_value`).
  The column values stage and the run now see the same value.
- **The limits are written once,** in `ColumnLimitsChecker`, used by both stages, so they can't disagree about a
  limit.
- **The consumer's block gets each chunk's failed rows**, and the library writes no file. The IO objects of ADR-17 were
  dropped.

**Loading, one row at a time.** A row that passes is written before the next is looked at, in its own transaction, or a
savepoint inside a dry run's outer transaction. This has a consequence nobody planned for: the model's uniqueness
validation now sees earlier rows of the same file, so two rows with the same email are caught, in a dry run too. A row
the database refuses is undone alone and becomes a failed row with `origin: :database`.

Two things found while building it:

- **A typo was a real run.** `mode: :dryrun` (or the string `"dry_run"`) was read as "not a dry run" and wrote to the
  database. Now `mode`, `offset` and `chunk_size` are checked together, before anything is opened, and a wrong one
  raises one `ArgumentError` that lists them all.
- **Mistakes in the call are not data.** The configuration's eight error codes became a plain `ArgumentError`. A
  mistake in what the consumer wrote is fixed by editing code, not handled by their program. This became project rule
  23: data errors have codes, call and configuration errors are `ArgumentError`.

The same PR renamed the "value stage" to the **column values stage** and made it keep **every distinct value**. The
earlier cap of 1,000 values could hide the one value the consumer needed to map, and paging can't work when a value in
the last row still changes the lists. The cost, memory that grows with the number of distinct values, is documented
for the consumer.

## Part 5. One folder, and the boundary moves from specs to review (November 3 to 4)

PR #8 merged the two gem folders into one repository folder with one spec suite, and a gemspec for each adapter that
carried the core (ADR-23). Two specs enforced the core's independence: one loaded the core alone in a fresh process,
one scanned the core's code for `ActiveRecord` and `ActiveSupport`. PR #9 deleted both (ADR-24). They checked an
implementation rule, not anything a consumer sees, and the scan could only find the names it was given, never a call
such as `blank?`. In their place came a spec that runs a consumer's program in a new Ruby process and requires the gem
the way an application does.

## Part 6. A discipline for specs (November 9)

Until PR #10 the specs had grown with the code. PR #10 rewrote the header stage's specs to a written method, and every
later spec followed it. The method, which became [rule 27 of the project](development/testing.md):

1. **A review file first.** Before a spec is written, its cases are listed in a review file
   (`docs/planning/spec-cases/<module>.md`) and agreed.
2. **Three parts in each unit spec:** the promised contract, the behaviours for each kind of input (with our own
   collaborators replaced by verifying doubles with scripted answers), and the collaboration with the real
   collaborators, to prove the chain works.
3. **Never mock a third-party gem.** ActiveRecord is always real: real models on real PostgreSQL tables.
4. **Given, when, then in the names:** the condition is in the `context`, the outcome in the `it`.
5. **No duplicate examples:** the same kind of input with another value is one case.
6. **A mutation check** after the spec passes, recorded in the review file.

The effect shows in numbers. The tokenizer spec went from 22 examples to 10, and the pair scorer spec from 26 to 14,
because examples that took the same path as another were merged. At the same time, real gaps were closed. The pair
scorer had no example for "a penalty larger than the score gives 0" or "a token inside another but not at its start
scores 0". And in `ColumnLimitsChecker`, a mutation check showed that removing the conversion of an enum value to text
left every example passing, until an example with a Symbol label was added (PR #17).

The matcher spec also exposed a design smell. `Matcher.new` built its own tokenizer, so the spec couldn't replace it,
and the tokenizer became a keyword argument with no default. This pattern recurs through the project: writing the spec
showed the shape of the code, and the code was fixed first.

## Part 7. Naming the target, and the PostgreSQL audit (November 10 to 16)

**PR #12 reversed ADR-20 after 25 days** (ADR-26). The target was a table so that the core knew nothing of models, but
the model is what decides validations, enums and associations, and naming a table left two questions open: which
model to use when several share a table, and which class under single-table inheritance. Naming the class answered
both.

Then came a **PostgreSQL audit** (on the branch `audit-postgresql`). Every adapter spec was run on PostgreSQL, and
small probe tables were written to see what the adapter reports for each column type and each kind of database
refusal. It found:

- **F1, an array column crashed the engine.** ActiveRecord reports `integer[]` as `integer`. The cast gives an Array,
  and the integer limit check called `between?` on it. Both stages raised `NoMethodError` for the whole file. Array
  columns are now left out of the schema (PR #15, an amendment of ADR-22).
- **F2, JSON text was stored as a JSON string.** `{"a":1}` in a `jsonb` column was stored as the quoted string
  `"{\"a\":1}"`. The adapter now decodes the text as JSON (PR #16).
- **F4, `ActiveModel::RangeError` escaped `load`.** PR #15 first rescued it, then removed the rescue in the same PR: the
  limit checks before `load` already report the number, so the rescue answered the same case twice.
- **F8, SQLite refused valid `bigint` values.** It was fixed with a SQLite-only rule, and that raised a bigger
  question.

**ADR-27 (PR #18) dropped SQLite.** SQLite treats a column's declared type and size as a hint: it accepts `"abcdef"` in
a `varchar(3)` and `abc` in an integer column. Pipeforge reports what the declared schema forbids, so on SQLite it
would refuse rows that SQLite would load, and the dry run would no longer tell the truth. The specs and CI moved to
PostgreSQL only, with a second database for a model kept in another database. The SQLite rule and the sample console
built on SQLite were removed.

## Part 8. What a consumer reads in a result (November 13 to 15)

PRs #16 and #17 reworked the result of the column values stage around one question: what does a person building a
value mapping need to see?

- **`casted_to` on every listed value.** ActiveRecord casts `N/A` in a decimal column to `0.0` and `abc` in an integer
  column to `0`, and the row loads. Rejecting such values was considered and turned down: the dry run would then report
  something a real run wouldn't do. Instead every listed value shows what the model makes of it, and a person sees
  `N/A -> 0.0` before the run.
- **`mapped_value` and `mapping_applied`.** A value that doesn't fit and has no mapping still needs one. A value that
  doesn't fit and has a mapping has the wrong mapping.
- **`CastResult`.** The adapter answers whether it could cast a value, separately from the value. Without that, the
  JSON `null`, which casts to `nil`, couldn't be told apart from a text the type can't read.
- **Enums are labels.** ActiveRecord's enum cast turned the stored number `1` into the label `"placed"` but left the
  text `"1"` alone, so the same value showed two ways. Now an enum column accepts its labels only, in both stages.
- **`is_signed`** replaced `unsigned`, which was `false` for every column that isn't an integer and read as a fact about
  columns that have no sign.
- **`ResolvedMappedColumn`.** The engine used to write the type and limits into the consumer's own Hash. Now it builds
  a value object for each entry and never changes what the consumer gave.

## Part 9. The adapter, the errors and the names (November 17 to 20)

PR #19 carried seven decisions (ADR-28 to ADR-34). Each came from a concrete problem:

- **ADR-28: one target class.** The adapter was a shared object behind a module, and it handed out a second "model
  adapter" for each model, so the schema, the casting and the records of one model were split between two objects. Now
  each migration builds one target for its model.
- **ADR-29: a name ends in `_name`.** `source_column` held the text `"Mail"` while `target_column` held an object. Every
  public field was renamed once, before release (`target_model_name:`, `source_column_name:`).
- **ADR-30: a failed row shows what the record held.** It used to show the mapped text of the file, so a failed row
  could disagree with its own errors, which were found on the cast values. A wrapper class, `RowCandidate`, that
  repeated the record's methods was dissolved.
- **ADR-33: one error for each column.** A bad polymorphic type (a class name that is no model) raised `NameError` out
  of the parent preload and **aborted the whole run**. Now the target never gives the record a value it can't hold;
  it adds `value_not_accepted` instead, and one bad cell is one failed row.
- **ADR-34: one error catalog.** The sentences of a row's errors were written in four classes, and ActiveRecord's text
  was passed through as the message. Now every error comes from `ErrorCatalog::ERRORS`, has seven fields, and keeps the
  model's or database's text as `native_message`. PR #20 made the error a `ColumnError` that only the catalog can build.

PR #19 also fixed a bug that hit the central promise directly. **A dry run inside a transaction the consumer had
already opened left its rows behind.** The dry run's transaction only joined the consumer's, and ActiveRecord swallowed
the `Rollback` without undoing anything. Opening it with `requires_new: true` makes it a savepoint, so the undo is
real.

## Part 10. Unit specs everywhere (November 21 to 26)

PRs #20 to #27 moved every remaining spec to the method of Part 6, from the lowest component of each stage up.

- **The adapter on real models (#20).** A spec helper, `define_model`, creates a small table and a model inside each
  example, named for the one fact it shows (`ModelWithUnsignedInteger`). The first version used PostgreSQL temporary
  tables, but ActiveRecord doesn't find a temporary table among the database's tables and reads no primary key from it,
  so the helper makes ordinary tables and drops them. The old model record spec, which stubbed `save!` to fake database
  errors, was deleted. Each refusal (a unique index, NOT NULL, a foreign key, a check constraint) is now a real one.
- **The run stage (#21).** The collaboration part of `ChunkProcessor` runs a chunk of four real rows (one passes, one
  fails the schema, one fails the model, one fails the table) and compares the whole result. Writing the spec showed
  that a failed row hid columns an error could be about, and it was changed to show every column of the record (an
  amendment of ADR-31).
- **The source readers (#23, #24).** Writing the reader's spec found that a first data row with more cells than the
  header made `headers` return an invented Symbol such as `:column_3` among the names. Now it stops with
  `source_row_too_long`. Three source error classes with one shape became one class, `Source::Error`.
- **The mapped columns (#25).** One class, `MappedColumns`, replaced a validator and three engine helpers. Writing it
  found that a misspelled `value_maping:` key was silently ignored, and the mapping lost. Now a wrong shape is an
  `ArgumentError` that names every mistake.
- **The configuration (#26).** Every `ArgumentError` sentence moved to one place, `ArgumentMessages`, and the specs
  compare a message with the repository's call, so no sentence is copied into a spec.

One rule was retired along the way. A `# contract only` comment marked examples that no mutation failed, so that they
weren't deleted after a mutation check. PR #25 removed the mark: a mutation check only samples a spec and never decides
which examples exist.

## Part 11. Toward the release (November 22 to 30)

- **#22** removed `source_identifier` from the results: it only repeated what the consumer passed in.
- **#28** made `Engine.new` read the header and build the target once. Before, each stage did it on first use, which
  spread the same errors over three methods. A broken header now stops before the database is asked anything.
- **#29** shipped **one gem** with every adapter, the way ActiveRecord ships its database adapters (ADR-35). The
  setting `target.adapter` names the adapter, and it is loaded when the gem is required, so a missing library stops the
  application at boot.
- **#30** replaced the integration specs with **end-to-end specs**. A program in a new process requires the gem the way an
  application does, reads its own `config/pipeforge.yml`, creates its own tables, moves nine employees from an old HR
  export (with a salary two zeros too large, a date not in the calendar, a department that no longer exists, a
  duplicate, a missing email and an unknown status) and prints a JSON report that the spec reads. One spec first builds
  and installs the gem and runs a program against the installed copy, which catches a file missing from the package.
- **#31** renamed `Engine` to `Migration` (ADR-36): "engine" promised something that runs by itself, and Pipeforge is
  a library the consumer drives step by step. It set version 0.1.0, wrote a guide for each stage, and moved contributor
  notes to `CONTRIBUTING.md`.
- **#32** added the release workflow. It starts when a GitHub Release is published, checks that the tag is
  `v<version>` of the gem, runs the linter and the specs, waits for a reviewer's approval, and publishes through
  RubyGems trusted publishing, so no API key is stored in the repository.

## The hard problems

**Making the dry run tell the truth.** The central promise is that a dry run fails exactly where a run would. That
needed one code path with two transaction layouts, a savepoint for each row so that one refusal doesn't poison the
dry run's transaction, rows written as they pass so that uniqueness is seen, and `requires_new` so that a dry run
nested in the consumer's transaction really rolls back. It also meant **not** rejecting values that ActiveRecord would
load (`abc` → `0`), and showing them instead.

**Where the truth about a column lives.** The table says NOT NULL; the model says `validates :presence`; the model can
override a type with `attribute`; Rails fills timestamps itself. "Required" was decided four times before it settled.
The rule today: the column's own NOT NULL and default, plus the timestamps the model fills, and types from the model.

**Values that are not what they look like.** JSON text stored as a quoted string, enum labels against the numbers stored
for them, `1e9999` read as infinity, `999.999` rounded to `1000.00` in a column of scale 2 and gaining a digit, an
array column reported as its element type. Each was found by testing against a real PostgreSQL and fixed at the
adapter or in `ColumnLimitsChecker`.

**Keeping the core free of ActiveRecord.** It took five decisions (ADR-16, ADR-19, ADR-23, ADR-28, ADR-35) to settle the
form: one gem, a registry, a target class with a small contract. The goal never changed; the packaging did.

**Errors a program can trust.** Errors were scattered, worded differently for the same fault, and sometimes aborted the
run. The end state: one catalog, seven fields, at most one error for each column, stable codes, and raised data errors
kept apart from call mistakes.

## How quality was kept

- **Contract first.** A change to a contract came with an ADR or a dated amendment, and the docs and specs changed in
  the same pull request. During the build a decision was never rewritten: a later ADR said what it superseded, and
  the old one pointed to it. For the first release the record was retold as one story that matches the code, with
  each decision's status.
- **Structure before logic.** For a feature that adds classes or changes a contract, a plan file showed the signatures,
  the doc comments, the steps as pseudocode and a diagram of each flow, and was approved before any logic was written.
  Some of those plans were replaced by a better one before they were built (a `SetAside` object gave way to one error
  for each column).
- **Specs that check promises.** Review files, three parts in each unit spec, verifying doubles for our own classes,
  never a double for ActiveRecord, and mutation checks. 805 unit examples and 34 end-to-end examples today.
- **Full coverage as a floor, not a goal.** Every line (1044) and every branch (245) of `lib/` is run by an example,
  measured by `script/coverage.rb`. Coverage shows what isn't run; the mutation checks show what isn't checked.
- **CI on every pull request,** on PostgreSQL 18: StandardRB, then RSpec. `master` takes changes only through pull
  requests that pass.
- **Rules for the code** that a reviewer can check: keyword arguments everywhere, a text that names something ends in
  `_name`, one implementation for each check and each message, errors collected before raising, plain loops over clever
  chains, and comments that say why, never what.

On 23 November the suite had 936 examples, of which 412 were older specs still in `spec/pipeforge/`. As each component
got its unit spec, the old specs it replaced were deleted, and the last ones went in PR #30. At version 0.1.0 the
suite has 839 examples, every one in `spec/unit` or `spec/end_to_end`, with no failures.

## What would be done differently, and the real risks

- **Build the first end-to-end path sooner.** The first design was replaced within four days.
- **The central promise rests on a few data sets.** The dry run and the run are compared in the unit specs of the run
  and in one end-to-end story. More data shapes would make it stronger.
- **No users and no second adapter.** The target contract is a public API from the first release and has only been
  tested against ActiveRecord.
- **Name matching will miss things.** Determinism was chosen over recall, and how often that hurts hasn't been
  measured. The consumer-configured synonyms of ADR-12 aren't built yet.
- **The lenient cast is shown, not removed.** A careless review screen could still let `N/A` load as zero.
- **Row-by-row loading is slow,** and no speed has been measured. Batch loading is designed but not built.
- **PostgreSQL only** limits who can use it.

## Where to look

| To see | Open |
|---|---|
| The three public calls | `lib/pipeforge/migration.rb` |
| The row path shared by the dry run and the run | `lib/pipeforge/run_processor/chunk_processor.rb` |
| The limits shared by both stages | `lib/pipeforge/column_limits_checker.rb` |
| The error catalog | `lib/pipeforge/error_catalog.rb` |
| The only code that names ActiveRecord | `lib/pipeforge/adapters/activerecord/` |
| A unit spec in the three-part form | `spec/unit/run_processor/chunk_processor_spec.rb` |
| The end-to-end story | `spec/end_to_end/programs/full_migration.rb` |
| The coverage report | `script/coverage.rb` |
| Every decision | [decisions/adrs.md](decisions/adrs.md) |
