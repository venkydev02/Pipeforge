# Testing Pipeforge

How the specs are organised, what each kind checks, how a spec is written, and how its strength is checked. A new spec
follows this page, and a review of a spec can be done against it. Setup and commands are in
[CONTRIBUTING.md](../../CONTRIBUTING.md).

## Words used here

- **Component:** a class or a module of `lib/`.
- **Collaborator:** a component that another component calls to do part of its work. `ChunkProcessor` calls
  `RowTransformer`, `SchemaChecker` and the target.
- **Double:** a stand-in for a collaborator, with its answer written in the spec. A **verifying double**
  (`instance_double`) also fails when the real class has no such method or takes other arguments.
- **Spy:** a real object that does its real work and is watched: `allow(real).to receive(:call).and_call_original`,
  then `expect(real).to have_received(:call).with(...)`.
- **Promise:** what a component says it does, in its doc comment and in the decisions of the project.
- **Review file:** a Markdown file that lists the cases of one spec, agreed before the spec is written.
- **Mutation check:** breaking a copy of `lib/` on purpose, one small change at a time, to see whether some example
  fails.

## Two kinds of spec

| Kind | Folder | Checks | How many |
|---|---|---|---|
| Unit | `spec/unit/`, mirroring `lib/pipeforge/` | one component: its contract, its behaviours, its collaboration | 805 examples |
| End-to-end | `spec/end_to_end/` | the gem as an application uses it, in a new process | 34 examples |

There are many unit specs and few end-to-end specs. A rule of one part (a cast, a limit, an argument check) belongs to
its unit spec, never to an end-to-end spec.

Components that are wired to each other get no spec file of their own. A `Data` class with no behaviour (`CastResult`,
`ListedValues`), or a constant, is covered by the spec of the component that builds it.

## A unit spec has three parts

For each public method, in this order:

1. **The contract.** What the component promises as a whole: what the method takes and what it gives back; building
   from a good input gives the object, from a bad one raises. A `respond_to` example is fine in the `.new` group,
   because it shows what building gives, and never in the group of a method: that group calls the method.
2. **The behaviours.** For each kind of input (a normal value, an empty one, a value on a boundary, a value of another
   kind), what comes back or happens. The rules that hold whatever the input ("the first error of a column is kept", "an
   empty value is never rejected", "building sends no statement") are behaviours too. Here **our own collaborators are
   verifying doubles with scripted answers**, so each example is about this component's own logic: what it does with
   each kind of answer. The arguments of the calls are not checked here.
3. **The collaboration.** The behaviours replaced the collaborators, so this part proves the real ones work together.
   It uses the **real collaborators** and checks the chain: each collaborator is called with arguments the real one
   accepts (a spy checks the call), the answer of one step is the input of the next, and the component acts correctly on
   each real answer. There is at least one example for each collaborator, and at least one with all of them chained.
   What an answer contains is the collaborator's own spec.

### Who owns an expectation

- A spec checks **only what its own component promises**. Before adding an example, name the component that promises
  it. If it is another one, the example goes in that component's spec.
- A collaborator that is **passed in**: its behaviour and errors are not this component's promise. Check the messages
  sent, their arguments and the use of the answers.
- A collaborator the component **creates itself**: it is responsible for it, so its calls and every error it promises
  to its caller are covered.
- An error is a case only when the collaborator really raises it: its code has the `raise`, or its doc has the
  `@raise`. A spec never scripts an error that can't happen.

## Third-party gems are never doubled

A component that talks to ActiveRecord is specified against real ActiveRecord: real models, real tables and real
`ActiveRecord::Type` objects on a real PostgreSQL database. A new ActiveRecord version that changes a behaviour shows as
a failing spec. A case the real gem can't produce, such as a feature only another database has, is not written and not
faked.

This rule replaced an earlier model record spec that stubbed `save!` to fake database errors. Each refusal is now a
real one: a unique index, a NOT NULL column, a foreign key and a check constraint.

### The test databases

- `pipeforge_test` and `pipeforge_test_secondary` on a local PostgreSQL, reached through the Unix socket, created once
  with `createdb`. The second is for a model kept in another database.
- In CI, a PostgreSQL 18 service with the same two databases.
- `spec/support/active_record_helper.rb` connects and creates the few tables that several specs share.
- `define_model` (`spec/support/define_model_helper.rb`) creates a table and a model inside one example, named for the
  fact it shows, and drops it afterwards:

  ```ruby
  model = define_model(name: "ModelWithEnum", columns: ->(table) { table.integer :status }) do
    enum :status, {active: 0, inactive: 1}
  end
  ```

  The table is an ordinary one, not a temporary one, because ActiveRecord doesn't find a PostgreSQL temporary table
  among the database's tables and reads no primary key from it.
- `SqlStatementsHelper` listens to ActiveRecord's `sql.active_record` events, so a spec can say "building a record sent
  no statement" or "the preload sent one query on `companies`". That is how the target's spec shows that casting and
  building read no rows.

## End-to-end specs

An end-to-end spec runs a **program** from `spec/end_to_end/programs/` in a new Ruby process, in an empty temporary
directory that stands for an application's root. The program:

- does `require "pipeforge"`;
- reads its own `config/pipeforge.yml`;
- creates its own tables and models;
- calls only public methods;
- prints a JSON report.

The spec reads only the report. The programs:

| Program | What it shows |
|---|---|
| `user_project.rb` | the user's project that the three programs below share: the tables, the models and the export of an old HR system |
| `full_migration.rb` | nine employees through every stage: matches, value mappings, a dry run, then a run |
| `chunked_dry_run.rb` | `execution.chunk_size` from the program's own `pipeforge.yml` takes effect when `run` gets no `chunk_size` |
| `resumed_run.rb` | a run stopped after its first chunk and continued with `offset:` stores each employee once |
| `loading.rb` | the gem loads, and from which folder; the specs around it give it a valid settings file, none, or a broken one |

`loading_the_gem_spec.rb` builds the gem and installs it in a temporary folder, then runs the program against the
installed gem, so a file missing from the package fails a spec.

## How an example is written

- **The condition is in the `context`, the outcome in the `it`,** and together they read as a sentence:
  `context "when the value is nil"`, `it "gives value_missing for the column"`. A modifier such as "only" sits next to
  what it limits.
- **Each context sets its own condition.** The `let` that makes a column required is inside
  `context "when the column is required"`. A top-level `let` holds only the mechanism (building the subject, scripting
  the doubles), never the fact a name states.
- **Name each `let` for what it holds:** `required_email_column`, `attributes_with_empty_email`, not `column` or
  `attributes`. The subject and inputs are built with `let` and `subject`, not with locals.
- **Assert only what the example checks.** One field per example. One example for each kind of object compares the
  whole object (`eq`), to show its shape.
- **Assert an error on its class or its code,** never on its wording. An `ArgumentError` sentence is compared with
  `ArgumentMessages`, the one place that writes it, through `argument_message_helper.rb`.
- **No duplicate examples.** The same kind of input with another value, and no break that tells them apart, is one
  case.
- **Loops are fine** when the input is large or there are many values; short cases are written out.
- **Comments** only for a choice that isn't obvious (a source column named unlike its target, so a read under the
  wrong key shows). None that restate the code.
- A spec helper that two spec files need goes in `spec/support/`. A helper with logic a spec relies on has its own
  spec in `spec/unit/support/` (today `define_model_helper.rb` and `sql_statements_helper.rb`).

A skeleton:

```ruby
RSpec.describe Pipeforge::RunProcessor::ChunkProcessor do
  describe ".call" do
    describe "the contract" do
      # takes the keywords, gives a ChunkResult
    end

    describe "a row that fails" do
      context "when a record has an error after the model's checks" do
        let(:record_with_a_model_error) { instance_double(...) }  # its answer scripted
        let(:chunk_result_with_one_failed_row) { ... }            # the whole expected object

        it "does not load the record and lists the row as failed" do
          expect(chunk_result).to eq(chunk_result_with_one_failed_row)
        end
      end
    end

    describe "collaboration" do
      describe "with the real SchemaChecker" do
        it "asks it with what the record holds and acts on its answer" do
          # a spy on the real schema checker, then the result
        end
      end

      describe "with all the real collaborators" do
        it "processes a chunk of four real rows" do
          # one passes, one fails the schema, one fails the model, one fails the table
        end
      end
    end
  end
end
```

## The workflow for one component

| Step | What it is |
|---|---|
| 1. Design pass | Read the public methods and report the shape problems first: arguments that aren't used, state that can be derived, Hash parameters that should be keywords, modules that only pass work on. Writing a spec has fixed the code more than once: `Matcher` built its own tokenizer, so it couldn't be replaced, and it became a keyword argument. |
| 2. Review file | `docs/planning/spec-cases/<path>.md`, at the module's path with `.md` for `.rb`. It lists the cases by part (contract, behaviours, collaboration) and the likely break points, and is agreed before the spec. |
| 3. Spec | `spec/unit/<path>_spec.rb`, written from the review file. |
| 4. Mutation check | Below. The results go in the review file's table. |
| 5. Pull request | One category per branch, from an up-to-date `master`: the unit specs of a stage from its lowest component up, then the end-to-end specs. |

The review files are kept locally (`docs/planning/` is not tracked).

## The mutation check

After a spec passes, a copy of `lib/` in a scratch folder is broken in small ways, one at a time: a comparison flipped,
a check removed, two arguments swapped, a collaborator not called, a conversion dropped. The spec runs against each
break. A break that no example fails is a gap: an example is added.

What the check found, for example:

- In `ColumnLimitsChecker`, removing the conversion of an enum value to text left every example passing; an example
  with a Symbol label was added.
- In the pair scorer, no example covered "a penalty larger than the score gives 0".

The check only samples a spec. It never decides which examples exist: the examples come from the component's promises.
An example isn't removed because another one fails the same break; only an example that repeats another's promise, or
checks another component, is removed.

## Coverage

```sh
bundle exec ruby script/coverage.rb
```

It runs the suite with Ruby's own `Coverage` and lists every line and every branch of `lib/` that no example runs. Today
every line (1044) and every branch (245) is run. Full coverage is a floor: it shows what isn't run, and the mutation
check shows what isn't checked.

## Before a pull request

1. `bundle exec standardrb` reports no offenses.
2. The doc comments of the changed code say what a class or method does, with no history; a choice that isn't obvious
   has a short inline comment saying why.
3. `bundle exec rspec` passes, and `script/coverage.rb` shows every line and branch run.

CI runs the same `standardrb` and `rspec` on every pull request to `master`, with PostgreSQL 18.

## What is not covered by a spec

- **The core never names ActiveRecord.** Two specs once checked it (one scanned the core's code, one loaded the core
  alone); both were removed (ADR-24) because the scan only found the names it was given. It is kept by review.
- **The row-access boundary** is shown by the target's spec (casting and building send no statement), and the rest is
  kept by review.
- **No version matrix.** CI tests one Ruby and one ActiveRecord.
- **No large data set or speed measurement.** The end-to-end story has nine rows.
