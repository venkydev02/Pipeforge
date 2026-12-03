# The journey: from an idea to the first release

This is how Pipeforge came to be. I made the first commit on 8 October 2026 and added the release workflow on
30 November 2026. In between there were 37 commits, pull requests #2 to #32, and 36 recorded decisions. I wrote it for
engineers who review the work and want to see what I tried, what I changed and why, what was hard, and how I kept the
quality up.

The decisions themselves are in [the ADRs](decisions/adrs.md). This page is about how they came about.

## Words used here

- **Consumer:** the developer who uses the library.
- **Stage:** one public call: `analyze_headers` (match columns by name), `analyze_column_values` (measure the values)
  and `run` (validate and load the rows).
- **Mapped columns:** the Hash the consumer writes to say which file column fills which table column, with an optional
  **value mapping** that rewrites values (`"Left" => "inactive"`).
- **Dry run:** the whole run inside a transaction that is rolled back.
- **Failed row:** a row that wasn't loaded, with its row number and errors.
- **Adapter:** the part that talks to one database library. The **core** is everything else.
- **ADR:** an architecture decision record. Pipeforge has ADR-01 to ADR-36 in [`decisions/adrs.md`](decisions/adrs.md).
- **Review file:** a local Markdown file that lists the cases a spec must cover, agreed before the spec is written.
- **Mutation check:** breaking a copy of the code on purpose, one small change at a time, to see whether a spec notices.

## Where it started

The journey started with a hunger to build something that solves a real problem, to feel what it is like to give
someone a medicine for their pain, and to get into open-source programming.

Before that, I was strengthening my fundamentals. I wanted a better mental model, so that I would be confident in what
I was building, why I chose something, and what the factors behind that choice were. I wanted to become an engineer who
solves problems in a pragmatic way. So I started with how a computer works: how the OS works and what it can do, and
what a program, a process, RAM and a hard disk are. Then I learnt how the internet works, and through that, protocols
and boundaries.

This taught me that the same patterns and solutions show up in different places. CPU scheduling relates to load
balancing, for example. It looks like the same idea, and it solves a problem in a different place. This is where I
understood that programming is not about inventing new things. It is about finding the pattern and using it for our
needs.

## The pain

One day I was thinking about the pain points of my previous role, and I found an interesting one in my migration work.

My day went in a loop. I got the source data from the customer and analysed it entity by entity: the volume, and how
compatible it was with the target entity. I did that with one-off scripts, by trial and error. After the first
analysis, I shared the findings with the customer support person. They talked to the customer and came back, and we
went back and forth until everything was unblocked. Then I set the ETA with the customer, based on the volume. After
the migration, I was the one who supported the post-go-live data discrepancies, and who made sure the customer didn't
feel they were using the product badly because of their data.

The same problems came up in almost every analysis:

- matching columns by their names
- enum labels that differ between the source and the target
- values that break a column's limits
- blind lenient casting (`N/A` quietly loaded as `0`), which led to the customer coming back and asking why a value
  looked the way it did
- trial and error in real production, and then fixing those scripts

So I thought about a migration engine that does all of this by itself, with minimal human interaction. I wanted its
results to be read by the customer support team, who know the source data. Not by a fellow developer, who needs the
support team to explain the data and causes the back-and-forth.

I had built features and refactored codebases in my previous work, but I had never built a serious project from
scratch. That meant a lot of failures, and those failures are most of what I learnt from this project.

## The first design, and the split

My first commits were documents, not code: an architecture overview, an MVP scope, and eleven ADRs. The idea was
simple. The consumer gives the source file, the model and some settings for how the engine should behave, and that's
it. The first design had three parts ([ADR-01](decisions/adrs.md#adr-01-planner-plan-builder-and-runtime)): a **Planner** that read the file and proposed a plan, a **Plan
Builder** that checked the plan and built a `MigrationPlan`, and a **Runtime** that loaded it. Review was optional
([ADR-10](decisions/adrs.md#adr-10-one-plandraft-input-optional-review-a-state-only-plan)), so the Planner's draft could go straight through, and a trigger started the migration.

On the same day, [ADR-11](decisions/adrs.md#adr-11-the-engine-uses-activerecord-and-has-built-in-target-access) turned one part around. I had wanted a core that knows no ORM, with consumers writing their own
loaders ([ADR-06](decisions/adrs.md#adr-06-the-loader-belongs-to-the-consumer), [ADR-08](decisions/adrs.md#adr-08-no-framework-or-orm-in-the-core)). But that leaves every consumer to write connections, parent lookups and loaders, which is the
hardest part of a migration. So the library would use ActiveRecord directly. To keep that power safe, I made one rule a
module boundary: **the analysis stages never read rows that are already in the target database.** Only the loader
writes rows.

Then I had to decide what ranks the columns, if the analysis can't look at the target's data. My first scoring weighted
names 0.45, types 0.25, values 0.20 and structure 0.10. Working through examples showed that a few dirty values could
remove the obviously right column, and that one number hid why a pair won. So **ADR-12 (October 10) made names the only
signal.** Names are split into words, words score by prefix, and values never change a ranking. I recorded the
reasoning as sixteen small decisions, D1 to D16, under
[ADR-12](decisions/adrs.md#adr-12-recommendations-are-ranked-by-column-names-only). I rejected suffix matching, fuzzy
scores and a built-in abbreviation dictionary, so that every score stays explainable.

Later, the "no human interaction" idea started to look like a way to an accident. The matching works on likelihood, so
we can't be sure every mapping is right. I needed a person to decide. The review step changed three times in four days:

1. ADR-10: review is optional.
2. [ADR-13](decisions/adrs.md#adr-13-an-acknowledgement-flag-is-required-to-build) (October 10): the Builder refuses a draft unless its `acknowledgement_flag` is `true`.
3. [ADR-14](decisions/adrs.md#adr-14-staged-methods-every-stage-boundary-is-a-contract) (October 11): the flag marked a review the library couldn't see, and any consumer could set it from code. I
   removed it.

This is where the major split came in. In the first design, the engine decided the mapping and then measured the
values, so a wrong mapping meant the value analysis was wasted CPU time. So ADR-14 split the work into **one method per
stage**: the header analysis recommends, a person decides the mapping, and only then are the values measured for the
columns the person mapped. The consumer reviews the recommendations before the next call. The [README](../README.md) shows the three calls
with the review in between.

This is what made it click for me: the engine recommends, but the person owns the mapping. ADR-14 also set a rule that
has held since: **every stage boundary is a named contract**.
Each stage takes and returns value objects with documented fields that convert to plain JSON. The consumer sends back
only **state** (the mapping), never **facts** (scores, counts), which are recomputed every time.

**Looking back:** I designed too much before anything ran, and the first design was replaced within four days. Building
one end-to-end path first would have been faster. But the documents made each reversal cheap, and I kept the habit of
writing a decision down before changing a contract. I never rewrote a decision: a later ADR says what it supersedes,
and the old one points to it.

## Building it, and changing my mind

The first code came on October 13 (commit `574ae0c`): the value analyzer, the entry point and the configuration. Two
habits started there. Configuration errors are collected, so one error lists every mistake in the file. And each error
has a stable code, named as a subject plus what is wrong with it (`unknown_setting`).

After that, most of my learning came from changing my mind. Each time, the reason came from looking at the problem from
the consumer's side:

- **Foreign keys became plain columns ([ADR-15](decisions/adrs.md#adr-15-foreign-keys-are-plain-columns-lookup-deferred-rows-are-saved-through-the-model), PR #4).** A parent lookup by name (`"Acme Corp"` → `42`) looked
  essential. But the consumer already edits value mappings, so they can map the name to the id themselves, and the
  library can't create a missing parent anyway. The lookup added convenience, not capability, and it was the only part
  besides the loader that read target rows.
- **"Required" was decided four times in two days ([ADR-18](decisions/adrs.md#adr-18-stage-input-is-validated-against-the-current-file-and-schema-types-come-from-the-schema)).** First NOT NULL and no default in the database. Then the
  model's validations. Then back to NOT NULL and no default, because `if:` conditions aren't certain. And finally the
  exception that stands today: the timestamps a model fills itself count as a default, so nobody has to invent a source
  column for `created_at`.
- **A fingerprint lived for one day (PRs #5 and #6).** I added a SHA-256 of the parsed rows, so a stage could tell
  whether the file had changed. But it made a later stage depend on an earlier result, and a consumer who only wanted
  `run` had to go through the other stages first. I removed it. From then on, **the stages are independent public
  calls**, and each one checks its own input.
- **Two gems, then one ([ADR-35](decisions/adrs.md#adr-35-one-gem-with-its-adapters-a-registry-loads-the-one-the-settings-name)).**
  I first made the core and the ActiveRecord adapter two gems
  ([ADR-16](decisions/adrs.md#adr-16-a-framework-agnostic-core-one-distribution-per-adapter),
  [ADR-23](decisions/adrs.md#adr-23-one-repository-folder-each-adapter-is-a-gem-that-carries-the-core)), to keep the core
  free of ActiveRecord. In the end I shipped one gem with every adapter, the way ActiveRecord ships its database
  adapters, and a registry loads the one the settings name.
- **The target became a model, not a table ([ADR-26](decisions/adrs.md#adr-26-the-target-is-named-by-its-model-class), PR #12).** Naming a table kept the core free of models, but the
  model is what decides validations, enums and associations. Naming the class answered which model to use, even under
  single-table inheritance.
- **SQLite was dropped ([ADR-27](decisions/adrs.md#adr-27-postgresql-only-for-the-first-release), PR #18).** SQLite treats a column's declared type and size as a hint. It accepts
  `"abcdef"` in a `varchar(3)`. Pipeforge reports what the declared schema forbids, so on SQLite the dry run would
  refuse rows that SQLite would load. The dry run would stop telling the truth, so it became PostgreSQL only.

Building `run` (PR #7, November 3) taught me the most about what "the dry run tells the truth" really needs. Each row is
mapped, given to a record built by the adapter, and checked twice: by the model's own `valid?`, and by the core's
checks of the table's limits. A row that passes is written at once, in its own transaction or a savepoint, before the
next row is checked. I didn't plan this, but it means the model's uniqueness validation sees the earlier rows of the
same file, so two rows with the same email are caught, in a dry run too.

Two mistakes from that week stayed with me:

- **A typo was a real run.** `mode: :dryrun` was read as "not a dry run", and it wrote to the database. Now `mode`,
  `offset` and `chunk_size` are checked together before anything is opened, and a wrong one raises one `ArgumentError`
  that lists them all.
- **Mistakes in the call are not data.** A mistake in what the consumer wrote is fixed by editing code, not handled by
  their program. So data errors have codes, and call and configuration errors are `ArgumentError` (project rule 23).

PR #19 (November 20) cleaned up the errors and the names in seven decisions ([ADR-28](decisions/adrs.md#adr-28-the-engine-reaches-the-target-through-a-target-class) to [ADR-34](decisions/adrs.md#adr-34-every-error-of-a-row-is-built-by-one-catalog)). The one I remember most
is [ADR-33](decisions/adrs.md#adr-33-the-model-record-holds-one-error-for-each-column). A bad polymorphic type raised `NameError` and **aborted the whole run**. Now one bad cell is one failed row,
and every error comes from one catalog (ADR-34). The same PR fixed a bug in the central promise: a dry run inside a
transaction the consumer had already opened left its rows behind, because ActiveRecord swallowed the `Rollback`.
Opening it with `requires_new: true` makes it a savepoint, so the undo is real.

## The testing journey

After building it, I still didn't have the confidence to release it to real consumers, because I hadn't tested it
properly. I knew unit specs, but I had never designed a testing setup for a project from scratch.

Until PR #10 (November 9), my specs had grown along with the code. Then I wrote down a method, and every later spec
followed it. It became [rule 27 of the project](development/testing.md):

1. **A review file first.** The cases are listed in a review file and agreed before the spec is written.
2. **Three parts in each unit spec:** the promised contract, the behaviours for each kind of input (with our own
   collaborators replaced by verifying doubles), and the collaboration with the real collaborators.
3. **Never mock a third-party gem.** ActiveRecord is always real: real models on real PostgreSQL tables.
4. **Given, when, then in the names:** the condition goes in the `context`, the outcome in the `it`.
5. **No duplicate examples:** the same kind of input with another value is one case.
6. **A mutation check** after the spec passes, recorded in the review file.

This gave me confidence that each module works. The tokenizer spec went from 22 examples to 10, and the pair scorer
spec from 26 to 14, because examples that took the same path were merged. At the same time, real gaps were closed. In
`ColumnLimitsChecker`, a mutation check showed that removing the conversion of an enum value to text left every example
passing, until I added an example with a Symbol label (PR #17).

Writing specs also showed me the shape of the code. `Matcher.new` built its own tokenizer, so the spec couldn't replace
it. So the tokenizer became a keyword argument, and I fixed the code before writing the spec. This happened again and
again.

A **PostgreSQL audit** found bugs that no example had shown. I wrote small probe tables to see what the adapter reports
for each column type. An array column (`integer[]`) crashed both stages with `NoMethodError` (fixed in PR #15). JSON
text in a `jsonb` column was stored as a quoted string (fixed in PR #16).

Then I wanted to confirm that all the modules work together from the consumer's point of view. That's what led me to
**end-to-end specs** (PR #30). A program runs in a separate process and requires the gem the way a real application
does. It reads its own `config/pipeforge.yml`, creates its own tables, and moves nine employees from an old HR export,
with a salary two zeros too large, a date not in the calendar, a department that no longer exists, a duplicate, a
missing email and an unknown status. One spec first builds and installs the gem, so a file missing from the package is
caught.

At version 0.1.0 the suite has 839 examples (805 unit and 34 end-to-end) with no failures. Every line (1044) and every
branch (245) of `lib/` is run by an example. I treat coverage as a floor, not a goal: coverage shows what isn't run,
and the mutation checks show what isn't checked.

## CI/CD and the release

CI came on October 9, the day after the first commit. It runs StandardRB, then RSpec, on PostgreSQL 18 for every pull
request, and `master` takes changes only through pull requests that pass.

For the release, `Engine` became `Migration` ([ADR-36](decisions/adrs.md#adr-36-the-entry-point-is-pipeforgemigration), PR #31), because "engine" promised something that runs by itself,
and Pipeforge is a library the consumer drives step by step. PR #31 also set version 0.1.0. PR #32 added the release
workflow: it starts when a GitHub Release is published, checks that the tag is `v<version>` of the gem, runs the linter
and the specs, waits for a reviewer's approval, and publishes through RubyGems trusted publishing, so no API key is
stored in the repository.

## The timeline

| Date | Pull request | What changed |
|---|---|---|
| Oct 8 | (first commits) | The idea, the architecture overview, the MVP scope, ADR-01 to ADR-11; the gem skeleton with RSpec and StandardRB |
| Oct 9 | (CI commit) | CI on every pull request to `master` |
| Oct 10 | #2 | Matching by names only (ADR-12, ADR-13); the ADRs tracked in the repository |
| Oct 13 | (commit `574ae0c`) | First code: the value analyzer, the engine entry point, the configuration, value mappings; ADR-14 |
| Oct 15 | #4 | The runtime designed on paper: foreign keys as plain columns, one run entry point (ADR-15 to [ADR-17](decisions/adrs.md#adr-17-one-runtime-entry-point-checkpoints-dry-run-and-run-share-one-path)) |
| Oct 24 | #5 | The header stage, the ActiveRecord adapter, and the core and adapter as two gems (ADR-18 to [ADR-22](decisions/adrs.md#adr-22-the-schema-holds-only-the-columns-that-can-be-given-a-source-column)) |
| Oct 25 | #6 | The fingerprints removed: the stages become independent |
| Nov 3 | #7 | `run`: the validation layer, then writing rows one at a time |
| Nov 3–4 | #8, #9 | One repository folder; the boundary specs replaced by review (ADR-23, [ADR-24](decisions/adrs.md#adr-24-the-cores-independence-is-kept-by-review)) |
| Nov 9 | #10 | The first unit specs written to the new discipline (the header stage) |
| Nov 10 | #11, #12 | The README rewritten for consumers; the target named by its model (ADR-26) |
| Nov 11 | #15 | The PostgreSQL audit's fixes: array columns, integer sizes |
| Nov 13–15 | #16, #17 | JSON columns fixed; the column values result reworked; enum labels; `is_signed` in place of `unsigned` |
| Nov 16 | #18 | PostgreSQL only (ADR-27) |
| Nov 20 | #19 | One target per model, one error per column, one error catalog (ADR-28 to ADR-34) |
| Nov 21–26 | #20 to #27 | Unit specs for the adapter on real models, the run stage, the source readers, the mapped columns, the configuration |
| Nov 27 | #28, #29, #30 | `Engine.new` reads the header and builds the target once; one gem with an adapter registry (ADR-35); end-to-end specs |
| Nov 29–30 | #31, #32 | `Engine` renamed `Migration` (ADR-36), version 0.1.0, guides, the release workflow |

## What I would do differently, and the real risks

- **Build the first end-to-end path sooner.** The first design was replaced within four days.
- **The central promise rests on a few data sets.** The dry run and the run are compared in the unit specs of the run
  and in one end-to-end story. More data shapes would make it stronger.
- **No users and no second adapter.** The target contract is a public API from the first release, and it has only been
  tested against ActiveRecord.
- **Name matching will miss things.** I chose determinism over recall, and I haven't measured how often that hurts. The
  consumer-configured synonyms of ADR-12 aren't built yet.
- **The lenient cast is shown, not removed.** Pipeforge shows the cast result for review (see
  [measuring values](../guides/measuring-values.md)), but a careless review
  screen could still let `N/A` load as zero.
- **Row-by-row loading is slow,** and I haven't measured it. Batch loading is designed but not built.
- **PostgreSQL only** limits who can use it.

## What I learnt

- **Design modules with their own responsibilities, so they are easy to test and extend.** When `Matcher.new` built
  its own tokenizer, the spec couldn't replace it. The spec showed me the design problem before any user did.
- **Testing is a bigger part of the work than building.** The PostgreSQL audit and the mutation checks found bugs that
  the code alone never showed me.
- **Start small and end to end, instead of planning for longer.** My first design was replaced within four days.
- **Think from the consumer's point of view.** Every change to "required", and the removal of the fingerprint, came
  from looking at the problem from the consumer's side.
- **CI/CD with GitHub Actions, and why versioning exists.** CI ran from the second day, and the release checks that the
  tag matches the gem's version.
- **Mainly, why things were invented and what pain they solve.** Knowing that helped me pick up CI/CD, versioning and
  type checking much faster.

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
