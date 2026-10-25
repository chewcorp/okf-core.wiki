# Tooling

The contributor command surface is the root justfile, backed by an isolated Python environment and GitHub Actions. Read the actual recipes when comparing local and CI results: local checks are intentionally a superset in some areas, not an identical workflow.

## Environment and packaging

`just install` creates `.venv` and installs editable test/development extras. The bootstrap requires Python 3.11+, though the package supports Python 3.10+ at runtime (`AGENTS.md`, `justfile`, `pyproject.toml`). Recipes invoke `.venv` Python directly; activate the environment only for interactive commands. Without just, the documented equivalent is:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e ".[test,dev]"
```

Workflow linting may additionally require the `actionlint` extra or an existing system binary (`justfile`). No setup command is implied to have run merely because a guide contains it.

The build backend is Hatchling, with `src/okf_core` selected for wheel packaging and `okf = "okf_core.cli:cli"` as the console entry point (`pyproject.toml`). `python -m build` is used for release artifacts by `.github/workflows/publish.yml`; the frontend is not in the declared test/dev extras, and there is no `just build` recipe. See [releases](deployment) and [dependencies](reference--dependencies) for packaging and dependency boundaries.

## Recipes and actual CI scope

The following table describes `justfile`, not an aspirational command list:

| Recipe | Actual work |
| --- | --- |
| `just fmt` | Black modifies `src tests`. |
| `just check` | Black checks `src tests` without formatting. |
| `just lint` | Ruff and mypy check `src tests .github/scripts/ scripts/`; mypy ignores missing imports. |
| `just lint-actions` | Checks the named publish/test workflow files, with a cloud fallback described below. |
| `just check-readme-exports` | Runs the README/public-facade drift checker. |
| `just test` | Plain pytest, without explicit coverage. |
| `just coverage-diff` | Explicit branch-aware coverage plus the changed-line gate when a comparable base exists. |
| `just ci` | `check`, `lint`, `lint-actions`, export checking, tests, and coverage-diff. |
| `just test-matrix` | Runs the Docker pytest matrix helper. |
| `just benchmark-search` | Runs the synthetic FTS benchmark. |

GitHub Actions' lint job checks `src tests .github/scripts/`, **not `scripts/`**, while its actionlint invocation covers `.github/workflows/*.yml`. Its tests run separately across Python 3.10–3.13; changed-line coverage runs only on PRs using Python 3.11 and the actual base branch (`.github/workflows/test.yml`). Local coverage compares to `origin/main` and can skip, so `just ci` is not proof that every hosted matrix job ran (`justfile`). See [testing](how-to-contribute--testing) for the 90% gate and branch-coverage limitations.

Ruff targets Python 3.10, adds C901/unused-argument checks, and sets maximum complexity 14; mypy enables exhaustive-match checking without a blanket strict configuration (`pyproject.toml`). Check complexity on a first draft rather than adding an unexplained suppression late in delivery (`AGENTS.md`).

## Workflow lint and session automation

Installation uses a system actionlint when available; otherwise the optional `actionlint-py` dependency supplies it. On POSIX, `CLAUDE_CODE_REMOTE=true` skips installing that extra, and workflow lint skips only when remote mode is set and the selected actionlint command cannot be found (`justfile`). This is an environment-specific fallback, not evidence workflows were validated; hosted CI installs the extra and runs actionlint (`.github/workflows/test.yml`).

`.claude/settings.json` registers `.claude/hooks/session-start.sh`. The hook exits outside Claude remote sessions, checks the project directory, then best-effort installs just through apt and runs `just install`, warning rather than aborting on installation failures. It is contributor bootstrap automation, not runtime behavior. The planner/reviewer/approver roles and milestone skill are documented in [development workflow](how-to-contribute--development-workflow).

## Dedicated helper scripts

`.github/scripts/check_readme_exports.py` compares references against `src/okf_core/__init__.py`'s `__all__`. It extracts dotted names, imports from Python fences, and signature spans in the README's Python Library API section, with documented hook/callback exclusions. It does not execute README examples or validate all prose, so passing it cannot establish behavioral correctness (`tests/test_check_readme_exports.py`).

`.github/scripts/run_local_matrix.py` parses versions from the workflow, requires Docker CLI and an accessible daemon, and sequentially runs `python:<version>-slim` containers with the repository mounted read-write at `/app`. Each installs `.[test]` and runs pytest; image pulls and dependency installation need access to their registries. It reports failing versions and exits unsuccessfully if any fail; it is not a sandboxed read-only repository inspection (`tests/test_run_local_matrix.py`).

## Benchmarks and prototype boundaries

`scripts/benchmark_search.py` seeds a synthetic corpus of 1,000 roughly 500-word concepts, measures cold build, no-op/incremental refresh, and 100 iterations each of common, medium, rare, and zero-match queries. It prints latency statistics and removes its temporary tree best-effort. This is a local diagnostic, not a CI performance gate or production-service SLO.

`scripts/spikes/strategy_a_mdformat.py`, `scripts/spikes/strategy_b_treesitter.py`, and `spike/yamlrocks/README.md` preserve experimental comparisons. Prototype requirements and historical test outcomes do not expand shipped dependencies or override accepted ADRs; notably the YAMLRocks README describes an older byte-level contract. Consult [design decisions](background) and the current [Markdown engine](systems--markdown-engine) before adopting any prototype technique.
