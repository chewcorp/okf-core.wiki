# CLI
Active contributors: Russell

The `okf` command is a Click adapter over the library, not a separate runtime. Its 21 registered commands cover discovery, validation, graphs, controlled document changes, and cache maintenance (`src/okf_core/cli.py`).

## Purpose

Use the CLI for interactive inspection and JSON-based automation; use library functions when composing operations inside Python. `src/okf_core/orientation.py` supplies the intentionally short `okf orient` onboarding guide, which starts with `list-concepts`, `validate`, and `scan`, then points to command help.

**Scope at the surveyed revision:** 2 source files, 2 focused test files; 2,317 source lines and 4,918 test lines, a **2.12 test/source line ratio**. These are physical lines including comments and blanks, counting `src/okf_core/cli.py`, `src/okf_core/orientation.py`, `tests/test_cli.py`, and `tests/test_cli_index_helpers.py`. Their `origin/main` history has **1 unique human committer**, after merging Russell aliases and excluding agents and GitHub's merge identity.

## Layout and abstractions

| Component | Responsibility |
| --- | --- |
| `cli` in `src/okf_core/cli.py` | Click group, `--help`, and `--version` |
| `_load` in `src/okf_core/cli.py` | Load configuration, resolve one named bundle, diagnose selection errors |
| Command adapters in `src/okf_core/cli.py` | Validate options, invoke library functions, serialize results, choose exit status |
| `_Encoder` and result helpers in `src/okf_core/cli.py` | Convert paths, frozen collections, and domain results into JSON |
| `ORIENTATION_GUIDE` in `src/okf_core/orientation.py` | Progressive-disclosure Markdown guide |

## Selecting configuration and bundles

Most commands accept command-local `--config PATH` and `--bundle NAME`, with bundle name `default`. Without `--config`, configuration discovery searches upward from the working directory; `_load` reports missing bundles with available names and exits 2 (`src/okf_core/cli.py`). Put these options after the command, for example:

```sh
okf list-bundles --config ./okf-core.toml
okf list-concepts --config ./okf-core.toml --bundle docs
okf validate --config ./okf-core.toml --bundle docs -q
```

`list-bundles` lists the configuration's bundles rather than selecting one. `graph-report` accepts repeatable `--bundle` and defaults to **all** configured bundles. Bare `stable-id` prints a UUID without loading a bundle; `orient` prints static guidance. See [Configuration](reference--configuration) for discovery, inheritance, and bundle-only extensions.

## Registered command families

All names and flags below are registered in `src/okf_core/cli.py`.

| Family | Commands and important behavior |
| --- | --- |
| Orientation and selection | `orient`, `list-bundles`; the group also exposes `--help` and `--version` |
| Discovery and conformance | `scan`, `validate`, `list-concepts`; listing supports `--with-content` and `--with-graph-counts` |
| Retrieval | `search QUERY` with `--limit` and `--no-refresh`; `unlinked-mentions` lists suggestions by default |
| Graph and context | `graph` with `--concept`, `--depth`, or `--broken`; `context` requires repeatable `--seed`, with depth, direction, and character budget |
| Generated diagnostics | `graph-report` writes report artifacts; `--output DIR` changes destination and `--json` requests a run-result object |
| Index generation | `index` writes `index.md`; `--directory` selects a contained directory and `--recurse` includes concept-bearing descendants |
| Stable identity | `stable-id [CONCEPT_ID]` retrieves or generates an ID; only `--write` persists it, and `--force` requests replacement |
| Relocation and repair | `move SOURCE DEST` moves concept **file paths**, not concept IDs; `graph-repair` consults registered moved-path hooks |
| Log and provenance | `log-append CONTENT` supports `--kind` and `--date`; `source-add PATH --resource RESOURCE` adds a provenance entry |
| Lifecycle metadata | `stamp-generated`, `stamp-verified`, `stamp-status`, `stamp-stale-after` mutate their corresponding frontmatter fields |
| Cache maintenance | `migrate-db` explicitly initializes or migrates the configured cache |

## Output and exit contracts

Ordinary structured commands print JSON to stdout and a human summary to stderr. Keep streams separate when parsing. Exceptions are deliberate: `orient` emits Markdown, `stable-id` emits a scalar ID, and `graph-report` emits only its stderr summary unless `--json` is present. Index generation can emit several per-directory diagnostic lines (`src/okf_core/cli.py`).

Do not treat every `.problems` array as a failing process:

* `scan` normally exits 0 even with manifest problems; **quiet scan exits 1** for those problems.
* `validate` exits 1 only for error-severity findings; attribution advisories and index drift warnings alone leave status 0.
* Listing, ordinary graph inspection, search, and mention discovery expose nonfatal problems without universally failing. `context` exits 1 for pack problems.
* `index` exits 1 for generation problems, scan problems, write conflicts, or write-safety refusal; recursive writes are not an all-or-nothing transaction.
* Configuration/usage failures generally exit 2; controlled write failures generally exit 1. Graph-report run problems exit 1, while its configuration/output-selection errors exit 2. Unresolved repair links are expected and do not fail the command.

These branches live in `src/okf_core/cli.py` and are exercised in `tests/test_cli.py`. Cache fallback diagnostics are a separate `cache_problems` channel and do not fail tolerant readers. Search and mention discovery instead exit 2 when a usable configured cache is unavailable.

`--quiet`/`-q` exists only on `scan`, `validate`, and `index`: it suppresses normal JSON and summaries, **not configuration/load errors**. Quiet indexing still writes. Quiet scan's stricter status is useful for automation (`tests/test_cli.py`).

## Flow, integration, and safe modification

```mermaid
flowchart LR
    Options[Click options] --> Load[Configuration and bundle selection]
    Load --> Domain[Library operation or plan/apply]
    Domain --> Output[JSON stdout and stderr diagnostics]
    Output --> Exit[Command-specific exit status]
```

Prefer `--dry-run` on `move`, `graph-repair`, `log-append`, `source-add`, all four stamp commands, and `migrate-db`. `unlinked-mentions` requires `--apply` to edit notes; pair it with repeatable `--select SOURCE_ID:TARGET_ID` because omitting selection applies every suggestion. `index` has no dry-run. Its `--force` drops an inherited root version declaration when configuration omits one; it does **not** bypass unsupported-version guards (`src/okf_core/cli.py`).

`--no-refresh` is not a universal zero-write guarantee: it avoids rebuilding persistent FTS, but a missing base cache may initialize. See [SQLite cache](systems--cache).

When adding commands, keep domain traversal out of adapters, update orientation/help when behavior changes, and add stdout/stderr/status assertions to `tests/test_cli.py`. Index adapter helpers have dedicated coverage in `tests/test_cli_index_helpers.py`.

## Key source files

| Path | Use |
| --- | --- |
| `src/okf_core/cli.py` | Complete registration, option, output, and exit authority |
| `src/okf_core/orientation.py` | Agent/developer onboarding content |
| `tests/test_cli.py` | Integration behavior and failure cases |
| `tests/test_cli_index_helpers.py` | Per-directory indexing diagnostics and write failures |

Related: [Discovery and validation](features--discovery-and-validation), [Indexes and logs](features--indexing-and-logs), [Graphs and context](features--graphs-and-context), [Safe editing](safe-editing/index.md).
