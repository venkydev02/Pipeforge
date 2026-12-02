# Contributing

## Run the project

You need Ruby 3.3 or later and a running PostgreSQL with two empty databases, which you create once:

```sh
createdb pipeforge_test
createdb pipeforge_test_secondary
```

The second one is for the specs of a model kept in another database. The specs reach PostgreSQL through the Unix socket as the user who runs them; the `PG` environment variables (`PGHOST`, `PGUSER`, `PGPASSWORD`) apply when they are set.

From the repository root:

| Task | Command |
|---|---|
| Install dependencies | `bundle install` |
| Run the specs | `bundle exec rspec` |
| Run the linter (StandardRB) | `bundle exec standardrb` |
| Run the specs with coverage of `lib/` | `bundle exec ruby script/coverage.rb` |

## How the specs are organised

- `spec/unit` has one spec file for each class. Our own collaborators are replaced by doubles in the behaviour examples, and the real ones are used to check that the parts fit together.
- `spec/end_to_end` uses the gem as an application would: a separate program that requires it, reads its own settings file, has its own tables and calls only public methods.

Every line and branch of `lib/` is run by an example, and the coverage command reports any that is not. How a spec is written and checked (the three parts of a unit spec, real ActiveRecord instead of doubles, the mutation check) is in [docs/development/testing.md](docs/development/testing.md).

## Sending a change

Work on a branch and open a pull request into `master`. CI starts a PostgreSQL, then runs the linter and the specs.

A change that a user can notice gets a line in `CHANGELOG.md` in the same pull request.

## How the code is organised

The core has no database library. An adapter, in `lib/pipeforge/adapters/`, connects it to one ORM, and one gem carries them all. Each stage hands over a value object, and the stages do not depend on each other's output. The parts and their boundaries are drawn in [docs/architecture/overview.md](docs/architecture/overview.md). The reasons for these choices, decision by decision with each one's status, are told as one story in [docs/decisions/adrs.md](docs/decisions/adrs.md). What is deferred is in [docs/roadmap.md](docs/roadmap.md).
