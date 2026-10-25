# Maintenance hotspots

The strongest maintenance opportunities are concentrated code, large integration tests, and small gaps between documented checks and enforced automation. These are scoped improvement candidates, not claims that exports are unused, dependencies are insecure, or historical review findings remain unfixed.

## Measured concentration

At `origin/main` commit `01d080bf27d7155ad52f75543821ccc6c1474942`, tracked production Python contains 15,610 physical lines across 29 files; `tests/` contains 25,641 Python lines across 43 files. The 1.64 test/source ratio counts comments and blanks and is **not** coverage. [By the numbers](by-the-numbers) defines the aggregate measurement.

| Source path | Physical lines | Maintenance focus |
| --- | ---: | --- |
| `src/okf_core/cli.py` | 2,251 | Keep adapters thin and output/exit behavior consistent |
| `src/okf_core/patching.py` | 1,871 | Separate transformation policy from serialization mechanics |
| `src/okf_core/logs.py` | 1,423 | Preserve explicit state and unsupported-content reporting |
| `src/okf_core/graph_report.py` | 948 | Keep rendering separate from output-path safety |
| `src/okf_core/change_envelope.py` | 759 | Keep shared concurrency guarantees in one place |

The first three account for 5,545 lines, about 35.5% of production Python. Size alone does not justify splitting them: the CLI contains many adapters, and the log state machine has real format structure. Extract a cohesive responsibility when a change demonstrates one, not a second implementation of shared escaping or write checks.

The scoped churn window, 2026-07-27 through 2026-10-24 UTC, adds useful context: `src/okf_core/patching.py` has 3,065 added/deleted lines across 17 non-merge touches, `src/okf_core/cli.py` 1,287 across 20, and `src/okf_core/graph_report.py` 1,060 across five. These are change-volume indicators, not bug counts; the tracked-history method and caveats appear in [By the numbers](by-the-numbers).

## Keep the test boundaries useful

`tests/test_cli.py` is 4,633 lines, compared with 2,251 in its adapter module. Smaller focused suites include `tests/test_frontmatter_patching.py` at 837 lines, `tests/test_patching.py` at 567, `tests/test_log_writing.py` at 559 and `tests/test_search.py` at 317. These physical counts identify review surfaces, not redundant assertions.

A safe contribution is to group a newly touched CLI command family into focused tests while preserving adapter-level JSON, stderr and exit assertions. Put transformation edge cases in the relevant library suite rather than repeating them through every command. `tests/test_cli_index_helpers.py` already demonstrates a narrower CLI helper boundary; `AGENTS.md` asks for focused cases, parameterization and negative coverage.

Before replacing parsing logic, retain characterization tests and distinguish deliberate formatting drift from semantic loss. Round-trip interpolation properties and frozen-time tests are explicit requirements in `AGENTS.md`; do not simplify them into a few convenient happy paths. See [Design decisions](background).

## Verified guardrail gaps

The tracked snapshot contains no dependency lockfile, pre-commit configuration, `CODEOWNERS`, or issue/pull-request templates. These are absences, not evidence that the equivalent repository-host settings or human practices are missing. `pyproject.toml` declares dependency ranges; exact resolved environments are not committed.

Possible bounded improvements:

- Add a reproducible contributor/release dependency-resolution policy without replacing the library's supported ranges in `pyproject.toml`.
- Decide whether local hooks are useful wrappers around existing `justfile` recipes, keeping CI authoritative rather than creating divergent checks.
- Add review routing or a compact PR checklist only if it captures actual ownership and `AGENTS.md` requirements. Do not invent multiple maintainers to populate it.

A concrete existing mismatch is worth addressing first: `justfile` runs Ruff and mypy over `scripts/` as well as source, tests and `.github/scripts/`; `.github/workflows/test.yml` omits `scripts/` from those commands. Black checks only source/tests in both. Align intended scopes explicitly, with the historical experiment directories considered separately, rather than claiming all local checks already run remotely.

## Safe entry points

Start from a narrow contract and its tests:

- Package-index formatting: `.github/scripts/gen_index.py` with `tests/test_gen_index.py`, whose API access can be stubbed.
- Literal Markdown handling: `src/okf_core/markdown_engine.py` with `tests/test_markdown_canonical_roundtrip.py` and relevant index/log property tests.
- Generated-output isolation: `src/okf_core/graph_report.py`, `src/okf_core/graph_report_run.py`, and `tests/test_graph_report_run.py`.
- Shared write safeguards: `src/okf_core/change_envelope.py` with `tests/test_patching.py` and `tests/test_file_move_patching.py`.

Respect the accepted boundaries: no new per-module Markdown escaping, no silent problem channels, and no promise of bundle-wide rollback merely because each file uses a guarded write (`AGENTS.md`, `src/okf_core/change_envelope.py`). See [Safe editing](features--safe-editing) before touching concurrency or relocation.

## Measure performance before changing it

`scripts/benchmark_search.py`, exposed by `just benchmark-search`, generates 1,000 approximately 500-word concepts with seed 42. It measures initial indexing, unchanged refresh, one-document incremental refresh, and four query-frequency cases with 100 timed iterations each. Queries use `refresh=False` and limit 10; printed result counts are capped returned rows, not total matching-document counts.

For a search/cache change, compare those phases separately under the same Python, SQLite, dependency and filesystem conditions. The benchmark prints latency statistics but defines no enforced performance threshold. It is not a graph-report, move or whole-corpus memory benchmark (`scripts/benchmark_search.py`).

No benchmark or test suite was executed for these documentation findings. Treat proposed refactoring benefits as hypotheses until a scoped change supplies correctness evidence and an appropriate before/after measurement.
