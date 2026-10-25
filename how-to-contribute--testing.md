# Testing

Tests exercise the Python library, Click adapters, safe filesystem operations, and generated artifacts. Prefer small isolated examples plus explicit failure cases; deterministic output is a contract to explain, not an excuse to preserve every historical byte.

## Run the right scope

`pyproject.toml` configures pytest discovery under `tests` and places `src` on the Python path. Its test extras include pytest, pytest-cov, coverage, diff-cover, Hypothesis, and freezegun. Develop within `.venv`; `just test` invokes that environment's Python without collecting coverage by default (`AGENTS.md`, `justfile`).

For implementation work, start with a focused module or case before broader verification:

```sh
.venv/bin/python -m pytest --collect-only tests/test_paths.py
.venv/bin/python -m pytest tests/test_paths.py
.venv/bin/python -m pytest tests/test_documents.py -k invalid
```

The first command only discovers tests: it does not execute assertions or establish a pass. The others execute their selected scope; none proves the full suite or version matrix passed (`pyproject.toml`, `tests/test_paths.py`, `tests/test_documents.py`). Report those distinctions in review evidence. For generated documentation alone, validate sources, links, formatting, and examples appropriate to the change rather than suggesting every wiki update needs the full runtime suite.

## Keep fixtures isolated and deterministic

Build disposable bundles under pytest's `tmp_path`, with narrowly scoped helpers constructing `BundleConfig` and writing Markdown. `tests/test_link_rewrite_patching.py` demonstrates isolated documents and malformed rewrite inputs; `tests/test_graph_report_e2e.py` creates real multi-bundle projects and checks output trees and bundle contents. CLI tests use Click's `CliRunner` (`tests/test_graph_report_e2e.py`, `tests/test_cli.py`).

The autouse fixture in `tests/conftest.py` patches `Path.write_text` to default to LF unless the caller supplies another newline setting. It also loads the Hypothesis `ci` profile with deadlines disabled for the whole suite, not only inside GitHub Actions. Do not interpret that as a performance budget or as automatic clock freezing.

Follow `AGENTS.md` by decomposing independent cases and parametrizing input variants. Negative tests should cover malformed syntax, wrong types, missing data, expected domain exceptions, and safety failures rather than only successful output. `tests/test_documents.py` distinguishes permissive unknown metadata from malformed YAML; [debugging](how-to-contribute--debugging) explains how returned problems differ from raised failures.

## Test semantic round trips and time boundaries

Any dynamic value interpolated into Markdown link/reference syntax requires a Hypothesis parse-generate-reparse test recovering the original value, including brackets, parentheses, unbalanced parentheses, backslashes, and double quotes. Compare the recovered semantic model rather than the entire surrounding document's bytes (`AGENTS.md`, `tests/test_index_span.py`, `tests/test_log_writing.py`). See the [Markdown engine](systems--markdown-engine) for the canonicalization contract.

Date-boundary tests must explicitly freeze time. `test_plan_uses_real_today_by_default` in `tests/test_log_writing.py` freezes a timezone-aware instant in the last minute of a UTC day to exercise the default date. Reading the live clock before and after a call would not prove the boundary behavior (`AGENTS.md`).

Before deleting or replacing parsing/serialization code, land characterization tests in the same PR or earlier. Explain which assertions are drift oracles and which encode enduring correctness contracts; do not accidentally turn historical byte identity into a requirement (`AGENTS.md`).

## Use goldens for deliberate artifact contracts

`tests/test_graph_report.py` compares generated Markdown and JSON for healthy, fragmented, and empty graphs against `tests/goldens/graph_report/`, using fixed provenance. For example, `tests/goldens/graph_report/empty/GRAPH_REPORT.md` pins sections and empty-state wording. Changes to these files need an understood output-contract reason, not blind regeneration. Complement snapshots with the isolation and real-input checks in `tests/test_graph_report_e2e.py`; see [graph reports](features--graph-reports).

## Understand coverage enforcement

The documented policy is a 90% changed-line gate with branch coverage enabled. On PRs only, Python 3.11 collects branch-aware XML, then runs diff-cover against the PR's base branch (`.github/workflows/test.yml`):

```sh
pytest --cov=okf_core --cov-branch --cov-report=xml
diff-cover coverage.xml --compare-branch=origin/main --fail-under=90
```

The example's local comparison is `origin/main`; CI uses the actual base ref. Coverage source is only `src/okf_core` (`pyproject.toml`). This is not a 90% whole-project target or a separate guarantee that 90% of changed branches are covered: diff-cover gates changed lines using the XML report, so inspect missing branches explicitly. `.github/scripts/` and `scripts/` are outside that configured source scope.

`just coverage-diff` can skip when no comparable base exists; `just ci` includes it, but a skipped gate is not a measured pass (`justfile`). The independent pytest matrix runs Python 3.10–3.13. Locally, `just test-matrix` requires `.venv`, Docker CLI, an accessible daemon, and image/package access; it sequentially mounts the repository read-write into slim Python containers, installs `.[test]`, and runs pytest, not lint or coverage (`.github/scripts/run_local_matrix.py`). See [tooling](how-to-contribute--tooling) for operational details.
