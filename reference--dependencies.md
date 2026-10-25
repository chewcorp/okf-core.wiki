# Dependencies

This page records declared package requirements, not versions observed in an installed environment. Runtime, optional development tools, build isolation, and release-job tools have different scopes (`pyproject.toml`, `.github/workflows/publish.yml`).

## Runtime requirements

`pyproject.toml` declares Python **`>=3.10`** and **nine direct runtime requirement strings**. Eight apply on Python 3.11 and later; the ninth is the conditional Python 3.10 TOML fallback. These counts exclude transitive packages and all optional extras.

| Package | Exact declared requirement | Role and source |
| --- | --- | --- |
| Click | `click >= 8, < 9` | CLI commands/options, `src/okf_core/cli.py` |
| markdown-it-py | `markdown-it-py >= 3, < 5` | CommonMark parsing, `src/okf_core/markdown_engine.py` |
| mdformat | `mdformat >= 1.0, < 2` | Canonical Markdown rendering, `src/okf_core/markdown_engine.py` |
| mdformat-gfm | `mdformat-gfm >= 1.0, < 2` | Registered table renderer extension, `src/okf_core/markdown_engine.py` |
| pluggy | `pluggy >= 1.0, < 2` | Lifecycle, substitution, observation hooks, `src/okf_core/hooks.py` |
| Pydantic | `pydantic >= 2, < 3` | Configuration models and validation, `src/okf_core/config.py` |
| PyYAML | `PyYAML >= 6, < 7` | Frontmatter parsing and basic serialization, `src/okf_core/documents.py` |
| ruamel.yaml | `ruamel.yaml >= 0.18, < 0.20` | Frontmatter mutation and canonical YAML emission, `src/okf_core/patching.py` |
| tomli | `tomli >= 2.0.0 ; python_version < "3.11"` | TOML fallback, `src/okf_core/config.py` |

All ranges in this table come directly from `pyproject.toml`. Parsing YAML and modifying YAML intentionally use different libraries. Likewise, Markdown parsing and rendering are separate responsibilities behind one shared engine; `mdformat-gfm` supplies table rendering through mdformat's plugin registry rather than an independent application. See [Markdown engine](systems--markdown-engine) and [plugin hooks](systems--hooks) for their integration boundaries.

The `okf` executable is the package entry point `okf_core.cli:cli`, not a separately deployed service (`pyproject.toml`). No mandatory model provider, agent orchestrator, HTTP service framework, or hosted database appears in the declared runtime list. Local bundle operations require no model API credential (`README.md`, `AGENTS.md`).

## Standard-library capabilities

On Python 3.11+, configuration imports standard-library `tomllib`; Python 3.10 uses `tomli` under the same local name after `ImportError`. Do not install the fallback unconditionally merely because it appears in the declaration list (`src/okf_core/config.py`, `pyproject.toml`).

The cache uses Python's standard-library `sqlite3`, not an additional declared Python database driver. Lexical search requires the linked SQLite build to provide **FTS5**. A Python version satisfying `>=3.10` does not by itself prove that capability is present; missing FTS5 produces `SearchConfigError`. Cache files and connections are owned by `src/okf_core/cache_db.py`, and FTS creation/querying by `src/okf_core/search.py`.

FTS is a derived overlay created on refresh, not an extra migration dependency or a separate network search server. The optional cache directory is a bundle configuration choice, even though the SQLite code ships with the package. See [SQLite cache](systems--cache) and [search and linking](features--search-and-linking).

## Optional requirement groups

These are the exact extras in `pyproject.toml`. A name without a specifier has no declared version bound; that is not an exact pin.

| Extra | Declared requirements | Count |
| --- | --- | --- |
| `test` | `pytest`; `pytest-cov`; `coverage`; `diff-cover >= 9, < 10`; `packaging >= 24`; `hypothesis >= 6, < 7`; `freezegun >= 1.5, < 2` | 7 |
| `dev` | `black >= 24, < 27`; `ruff >= 0.9, < 2`; `mypy >= 2, < 4` | 3 |
| `actionlint` | `actionlint-py >= 1.7, < 2` | 1 |

Test tools cover unit/property tests, frozen-time behavior, and coverage/diff coverage. Development tools cover formatting and static analysis; actionlint validates workflow files. These extras are opt-in for consumers, not prerequisites for reading a bundle (`pyproject.toml`, `AGENTS.md`).

CI installs `.[test]` for Python 3.10, 3.11, 3.12, and 3.13, and `.[test,dev,actionlint]` for the Python 3.11 lint job. The PR coverage job also uses Python 3.11 and test extras (`.github/workflows/test.yml`). Developer bootstrap requires Python 3.11+ even though consuming runtime support starts at 3.10; do not confuse those two requirements (`AGENTS.md`). See [testing](how-to-contribute--testing) and [tooling](how-to-contribute--tooling).

## Building and publishing

The build-system declaration is exactly `requires = ["hatchling >= 1.27.0"]` with backend `hatchling.build`; its wheel target packages `src/okf_core`. Hatchling is a build requirement rather than a tenth runtime dependency, and there is no declared upper bound on it (`pyproject.toml`).

Release jobs install **`build`** and, in the separate Cloudsmith job, **`cloudsmith-cli`**, without version bounds in those install commands. These are ephemeral publication tools, not project runtime dependencies or optional extras. Publishing runs on Python 3.11, uses GitHub release assets/Pages in one job, and Cloudsmith in the other. Its GitHub token and Cloudsmith secret/repository variable serve the publishing workflow, not ordinary library authentication (`.github/workflows/publish.yml`). See [releases](deployment) for that pipeline rather than copying its credentials into local bundle configuration.

## Reproducibility limits

There is **no committed lockfile** in this snapshot. The range declarations in `pyproject.toml` permit multiple valid resolutions; transitive dependency counts and exact selected versions therefore depend on interpreter, index state, resolver, and selected extras. A developer's environment or a successful historical CI run is not a lockfile.

For an integration requiring a reproducible environment, resolve and record it in the consuming project's own environment policy while preserving the distinction between that resolution and this library's declared compatibility ranges. This reference does not perform a dependency freshness or vulnerability audit, infer transitive pins, or claim every combination allowed by a broad range was tested. The checked-in CI matrix documents intended interpreter coverage, not an executed test result for this documentation batch (`pyproject.toml`, `.github/workflows/test.yml`).
