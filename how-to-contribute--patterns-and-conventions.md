# Patterns and conventions

Contributions should keep behavior deterministic, reusable through Python, and explicit about failures. `AGENTS.md` defines the contributor rules; accepted decisions under `docs/decisions/README.md` explain choices that should not be reopened without new evidence.

## Library first, CLI second

Put traversal, matching, parsing, and content generation in library modules. CLI commands should parse options, make a small number of library calls, format output, and set an exit code (`AGENTS.md`, `src/okf_core/cli.py`).

Public consumers import the facade in `src/okf_core/__init__.py`. A new public symbol often needs changes there, tests, README/API examples, CLI help if exposed, and the embedded orientation guide if its discoverability changes (`AGENTS.md`, `.github/scripts/check_readme_exports.py`).

## Keep failure channels explicit

| Situation | Preferred shape | Example |
| --- | --- | --- |
| A collection/output can be partly useful | Named result dataclass with `.problems` | `BundleManifest` in `src/okf_core/manifest.py` |
| Failure invalidates the operation | Domain-specific exception | `ConfigError` in `src/okf_core/config.py` |
| Optional cache cannot participate | Separate cache-problem channel | `CacheProblem` in `src/okf_core/cache_db.py` |
| Caller explicitly requests observation | Hook or callback with documented behavior | `OkfSpec` in `src/okf_core/hooks.py` |

Do not make `print`, warnings, or diagnostic logging the primary library problem channel. Do not turn a requested mutation that cannot be represented into a claim that an otherwise valid bundle is nonconformant (`AGENTS.md`).

Collection pipelines should delegate item-specific branching to helpers and aggregate the results. A stage comment that introduces its own local state is often a sign that the block should be a named function (`AGENTS.md`).

## Preserve meaning, not incidental formatting

Accepted ADR-0001 and ADR-0002 changed the editing contract from preserving original bytes to parse, mutate, and render a documented canonical form (`docs/decisions/0001-supersede-round-trip-refactor-descope.md`, `docs/decisions/0002-canonical-serialization-form.md`).

Use the shared parser and renderer in `src/okf_core/markdown_engine.py`. Do not add another hand-written Markdown escaping/unescaping implementation. YAML frontmatter mutation belongs to the ruamel-backed path in `src/okf_core/patching.py`; general document consumption remains in `src/okf_core/documents.py`.

A first real edit can normalize a whole document. Tests should check the data-model contract, no-op contract, and canonical fixed-point behavior appropriate to the operation, rather than assuming every historical snapshot is a correctness requirement. See [Markdown engine](systems--markdown-engine).

## Plan before applying

Use the envelope in `src/okf_core/change_envelope.py` for document writes and relocations. When proposed content is derived from existing content, prefer `plan_document_change_from_reader` so the proposal and hash baseline come from the same read. A caller that reads separately before creating a plan can reintroduce a time-of-check/time-of-use bug.

Keep bundle-root containment, symlink checks, version guards, and conflict checks intact. Composed operations can have partial progress; do not document them as a single atomic database transaction. See [safe editing](features--safe-editing) and [change plans](primitives--change-plans).

## Keep extensions optional

Global defaults stay compatible with the base format. Bundle-only settings such as `stable_id_field` must not silently become global requirements (`AGENTS.md`, `src/okf_core/config.py`). Unknown concept frontmatter should remain available unless an operation explicitly targets it.

Hooks use `okf_verb_noun` names (`src/okf_core/hooks.py`):

- `start`, `end`, and `abort` describe a whole operation.
- `fetch` substitutes a result and can bypass core computation.
- `enter` and `exit` observe individual work items.

See [plugin hooks](systems--hooks) for actual registration behavior and current extension limits.

## Tests and checks

Use decomposed tests, parametrization, and explicit negative cases. Markdown interpolation needs Hypothesis round-trip property tests; date-boundary tests must freeze time (`AGENTS.md`, `tests/conftest.py`, `tests/test_index_span.py`, `tests/test_log_writing.py`).

Ruff's complexity ceiling is 14. New complexity suppressions require a concrete justification, not a bare `noqa`. Black formatting and mypy/Ruff checks are part of the documented workflow (`pyproject.toml`, `justfile`).

Follow the [testing guide](how-to-contribute--testing) for narrow checks and the 90% changed-line coverage gate. Follow the [development workflow](how-to-contribute--development-workflow) for human review and merge requirements.
