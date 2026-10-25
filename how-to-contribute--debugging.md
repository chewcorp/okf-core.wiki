# Debugging

Start by identifying which layer reported the problem and whether the operation returned partial results or failed altogether. Preserve the input, effective configuration, exit status, and structured diagnostics before changing caches or retrying writes.

## Classify the failure channel

Collection-oriented APIs return named results with problems; a bad item need not invalidate every good item. Whole-operation failures instead raise domain exceptions, such as `ConfigError` in `src/okf_core/config.py` and `DocumentParseError` in `src/okf_core/documents.py`. This distinction is deliberate contributor policy, not something to replace with warning logs or silent skipping (`AGENTS.md`).

A manifest's `.problems` describe document/path failures; `.cache_problems` describe an unavailable optional cache. Keep them separate when reproducing an issue, because a stale cache must not turn valid documents into validation failures (`src/okf_core/manifest.py`, `src/okf_core/cache_db.py`). See [discovery and validation](features--discovery-and-validation) and [patterns and conventions](how-to-contribute--patterns-and-conventions).

Record a minimal reproduction containing the command or library call, current working directory, selected bundle, relevant configuration, input document, returned fields, and exception type. Prefer a temporary copied bundle for writes or potentially cache-writing reads.

## Check configuration before document logic

Without an explicit path, configuration discovery searches upward for `okf-core.toml`; an explicit config must be a file, and its parent determines the project root. Finding no config falls back to default configuration rather than inherently producing a missing-config error (`src/okf_core/config.py`). Use explicit `--config` and `--bundle` to remove ambiguity when diagnosing CLI behavior (`src/okf_core/cli.py`).

Inspect resolved roots, include/exclude patterns, profile, and cache directory before concluding a concept was lost. Bundle cache paths resolve relative to the bundle root, and `stable_id_field` is a bundle-level opt-in extension, not a global default (`src/okf_core/config.py`). The full precedence and valid tables are in [configuration](reference--configuration).

## Separate malformed input from conformance

The scan path reports `path-error`, `read-error`, `decode-error`, and `parse-error` rather than hiding unreadable documents (`src/okf_core/manifest.py`). Direct parsing rejects malformed frontmatter, including duplicate YAML keys, through `DocumentParseError`; unknown fields are not inherently invalid (`src/okf_core/documents.py`, `tests/test_documents.py`).

When stable IDs are enabled, inspect `stable-id-missing` and `stable-id-conflict` reports. Missing or blank-string values are reported; other values are stringified and stripped, not rejected by a UUID/type validator. Duplicate IDs produce problems for each conflicting path; a stable ID is not a replacement for the bundle-relative path concept ID (`src/okf_core/manifest.py`, `src/okf_core/paths.py`). See [bundles and concepts](primitives--bundles-and-concepts).

## Diagnose cache versions without erasing evidence

`src/okf_core/cache_db.py` classifies caches as absent, uninitialized, current, outdated, or unsupported-newer using `PRAGMA user_version` and legacy-table checks. Ordinary opens do not upgrade an existing outdated cache. `cache-needs-migration` directs users to explicit `okf migrate-db`; `cache-unsupported-version` asks for a newer okf-core, not a downgrade migration.

Scan, listing, graph, and context can report cache problems and continue uncached through the optional plugin path (`src/okf_core/hooks.py`, `src/okf_core/context.py`). Search and unlinked-mention discovery need a usable cache (`src/okf_core/search.py`, `src/okf_core/graph.py`). Investigate the selected bundle and reported database path before acting; [SQLite cache](systems--cache) explains inspection and migration.

Do not promise a zero-write reproduction merely because it is a preview. A graph-based preview can initialize or refresh the cache through graph acquisition, and search `--no-refresh` does not universally forbid missing base-cache initialization (`src/okf_core/moves.py`, `src/okf_core/repair.py`, `src/okf_core/search.py`, `src/okf_core/cache_db.py`).

## Treat write refusal as a safety signal

Conflict errors mean the planning baseline no longer matches, or a destination precondition changed; safety errors cover invalid targets and unsafe paths (`src/okf_core/change_envelope.py`). Re-read current files and re-plan after understanding competing changes rather than bypassing hashes or containment checks. Proposed content and baseline must derive from the same read; see [change plans](primitives--change-plans).

Writers inspect the bundle root `index.md` and refuse unsupported OKF declarations, unreadable metadata, or malformed version/frontmatter. Readers' tolerance of newer declarations is not permission to write them (`src/okf_core/write_safety.py`, `src/okf_core/versions.py`). Formatting changes after a real edit may be canonicalization rather than corruption; compare parsed meaning ([safe editing](features--safe-editing)).

For multi-file operations, inspect what actually completed. There is no full multi-file transaction or rollback guarantee; the move log is a separate step, and rerunning the original move cannot universally resume after relocation (`src/okf_core/moves.py`, `src/okf_core/repair.py`, `src/okf_core/logs.py`). Use [moves and repair](features--safe-editing--moves-and-repair) before recovery.

## Read CLI status and quiet mode together

The general pattern is JSON stdout, a stderr summary, and status 0/1/2 for success, operation failure, and usage/configuration failure, but individual commands matter (`src/okf_core/cli.py`):

- Normal `scan` can return 0 with document problems; `scan --quiet` returns 1 for manifest problems. Cache problems alone do not change scan status.
- `validate` returns 1 for error-severity findings; advisory warnings do not fail it, and quiet mode suppresses findings rather than changing that severity rule.
- `index --quiet` still writes and still returns 1 for detected problems or write refusal; it is not a dry-run switch.

Quiet mode does not suppress configuration/load errors. Re-run without quiet to capture details, and consult [CLI](features--cli) rather than treating all output-bearing statuses as equivalent.
