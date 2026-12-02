# Settings: `config/pipeforge.yml`

Behaviour that stays the same across your migrations goes in one settings file, written once. Everything that belongs
to one migration (the file, the model, the mapped columns, the mode) goes in the call.

## Words used here

- **Setting:** one `name: value` line of the file, such as `chunk_size: 2000`.
- **Section:** a group of settings under a top-level name, such as `execution:`.
- **Default:** the value a setting has when the file doesn't give one.
- **Boot:** the moment your application starts and loads its gems.

## The file

The file is `config/pipeforge.yml`, relative to the directory your program runs in. In a Rails application that is the
application's root, when you run from the console, a runner, a rake task or the server. You pass no path, and there is
no environment variable or search.

The file is optional. These are the settings and their defaults, which is what you get with no file:

```yaml
execution:
  chunk_size: 2000          # rows read, checked and given to your block at a time by run
recommendation:
  inclusion_threshold: 55   # the lowest score a pair of columns needs to be a match
  reorder_penalty: 10       # points taken off when the matched words are in another order
target:
  adapter: activerecord     # the adapter that reaches your database; the only one so far
```

| Setting | Allowed values | Used by |
|---|---|---|
| `execution.chunk_size` | a whole number of at least 1 | `run`, when the call gives no `chunk_size:` |
| `recommendation.inclusion_threshold` | a whole number of at least 1 | `analyze_headers` ([how](matching-columns.md#how-matches-are-chosen)) |
| `recommendation.reorder_penalty` | a whole number from 0 to 100 | `analyze_headers` ([how](matching-columns.md#how-a-score-is-worked-out)) |
| `target.adapter` | `activerecord` | loading the gem |

"A whole number" means a YAML integer: `"10"` (a text), `10.0`, `true` and an empty value are refused.

A setting you leave out keeps its default, and so does a section you leave out or leave empty.

## When it is read

The file is read **once, when the gem is required**. With Bundler in a Rails application that happens at boot. Then:

1. The settings are read and checked.
2. The adapter named by `target.adapter` is loaded, along with its library (ActiveRecord, version 8).
3. The adapter is installed for every migration of the process.

So a mistake in the file, or a missing library, stops your application as it boots, not at the first migration. A
change to the file is seen only after a restart, and every migration in the process uses the same settings.

## Which value wins

| First | Then | Then |
|---|---|---|
| the argument of the call: `run(chunk_size: 500)` | the file: `execution.chunk_size` | the default: 2000 |

The argument changes only that one call. Only `chunk_size` has both a setting and an argument.

## Mistakes in the file

A file that can't be used raises one `ArgumentError` at boot.

**Mistakes that stop at once**, because nothing after them can be read:

| Mistake | Message |
|---|---|
| the file is not valid YAML | `config/pipeforge.yml: not valid YAML: <the parser's reason>` |
| the top level is not `name: value` entries (a list, a single text) | `config/pipeforge.yml: must be made of name: value entries at the top level` |

**Mistakes that are collected**, so you fix them all in one round:

| Mistake | Sentence |
|---|---|
| a top-level name that is not a section | `unknown section <name>` |
| a section that doesn't hold settings (`execution: 5`) | `section <name> must hold settings, each written as name: value` |
| a setting a section doesn't have | `unknown setting <name> in section <section>` |
| `chunk_size` or `inclusion_threshold` that is not a whole number of at least 1 | `execution.chunk_size must be a whole number of at least 1, got 0` |
| `reorder_penalty` that is not a whole number from 0 to 100 | `recommendation.reorder_penalty must be a whole number from 0 to 100, got 150` |
| an adapter the gem doesn't have | `target.adapter must be one of activerecord, got "sequel"` |

One mistake gives `config/pipeforge.yml: <sentence>`. Several give `config/pipeforge.yml has 3 errors:` followed by one
line for each.

A mistake in the file is a mistake in what you wrote, not in your data, so it is a plain `ArgumentError` with no error
code.

**A misspelled file name is not reported.** `config/pipeforge.yaml` or `config/pipeforge.yml` in another directory is
simply not found, and the defaults are used.

## The adapter and its library

Pipeforge doesn't install ActiveRecord or the PostgreSQL driver: your application brings them. The adapter states the
versions it supports (`activerecord >= 8.0, < 9`). When the library is missing or its version is out of range,
requiring Pipeforge raises a `LoadError` that names the adapter:

```text
cannot load the activerecord adapter of Pipeforge. Missing a gem it depends on? <the original reason>
```

## What is not a setting

- **The database connection and credentials.** Pipeforge uses the connection ActiveRecord already has, the model's own
  (a model kept in another database works). Pipeforge never asks for a password.
- **The source file, the model, the mapped columns, `mode` and `offset`.** These belong to one migration and go in the
  call.
- **The file's separator and encoding.** The CSV library detects the separator (a comma, a semicolon, a tab). The text
  is read in the encoding of the IO you pass, UTF-8 unless you opened it with another one
  (`File.open(path, "r:windows-1252")`).

Settings described in older design notes, such as `synonyms`, `column_aliases`, `strategy`, `skip_callbacks` or
`dry_run.lock_timeout`, are not built, and the file refuses them as unknown. See the
[roadmap](https://github.com/venkydev02/Pipeforge/blob/master/docs/roadmap.md).

## Reading a setting from code

```ruby
Pipeforge::Configuration.execution.chunk_size              # => 2000
Pipeforge::Configuration.recommendation.inclusion_threshold # => 55
Pipeforge::Configuration.target.adapter                     # => "activerecord"
```
