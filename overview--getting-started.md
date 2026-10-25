# Getting started

Use a local virtual environment to install the package, then run `okf` against a small directory of Markdown concepts. The normal runtime needs no account, API token, web server, or external database (`AGENTS.md`, `pyproject.toml`, `src/okf_core/config.py`).

## Prerequisites

- Python 3.11 or newer for contributor bootstrap. Installed-package runtime compatibility starts at Python 3.10 (`AGENTS.md`, `pyproject.toml`).
- Git for a source checkout.
- Optional `just` for the repository's command recipes (`justfile`).
- Docker only if you want the local Python-version test matrix (`.github/scripts/run_local_matrix.py`).

## Install from a checkout

From the repository root, the documented bootstrap is:

```sh
just install
```

It creates `.venv` and installs the editable package with test/development dependencies. It also installs the optional actionlint dependency when required by the recipe (`justfile`).

Without `just`, use the manual path from `AGENTS.md`:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e ".[test,dev]"
```

For workflow linting without a system actionlint executable, also install its optional group:

```sh
python -m pip install -e ".[actionlint]"
```

Some Debian/Ubuntu Python installations lack the `ensurepip` support needed by `python -m venv`. Repair the host's venv package, or, if `uv` is already installed, create the same isolated environment with:

```sh
uv venv --python python3 .venv
uv pip install --python .venv/bin/python -e ".[test,dev]"
. .venv/bin/activate
```

The `uv` sequence is an environment workaround, not a checked-in project requirement. Do not install dependencies into the system interpreter.

## First interaction

Once the environment is active:

```sh
okf --version
okf list-bundles
okf --help
```

Without `okf-core.toml`, `list-bundles` returns one `default` bundle rooted at the current directory. It needs no login or services (`src/okf_core/config.py`, `src/okf_core/cli.py`).

For a meaningful concept scan without scanning the source checkout, create a disposable directory while keeping the activated environment:

```sh
mkdir -p /tmp/okf-core-demo/knowledge/topics
cd /tmp/okf-core-demo
printf '%s\n' \
  '[bundles.demo]' \
  'bundle_root = "knowledge"' \
  > okf-core.toml
printf '%s\n' \
  '---' \
  'type: concept' \
  'title: Example' \
  '---' \
  '# Example' \
  'A small local knowledge concept.' \
  > knowledge/topics/example.md
okf list-bundles
okf scan --bundle demo
okf list-concepts --bundle demo
okf validate --bundle demo
```

The scan/listing identifies `topics/example`. Validation should have no error findings for this minimal concept; absent reserved index/log files do not by themselves create the checks for existing-file drift/conformance (`src/okf_core/paths.py`, `src/okf_core/documents.py`, `src/okf_core/validation.py`).

Commands generally emit JSON on stdout and a short human summary on stderr. Exit codes normally mean `0` success, `1` operation or validation failure, and `2` configuration/usage error. Command-specific exceptions and quiet behavior are described on the [CLI page](features--cli).

## Build and check

Return to the source checkout before running contributor commands. Recipes use the checkout's `.venv` directly (`justfile`):

```sh
just fmt
just lint
just lint-actions
just test
```

`just ci` is the documented pre-push command. It includes formatting checks, static analysis, workflow linting, README export validation, tests, and changed-line coverage. See [testing](how-to-contribute--testing) for the coverage gate and [tooling](how-to-contribute--tooling) for recipe/CI differences.

For a bounded collection check rather than test execution:

```sh
.venv/bin/python -m pytest --collect-only tests/test_paths.py
```

To reproduce distribution building from `.github/workflows/publish.yml`:

```sh
.venv/bin/python -m pip install build
.venv/bin/python -m build
```

If the environment was created by `uv` without pip, replace the installation
line with `uv pip install --python .venv/bin/python build`; the build command
itself stays the same.

## Next steps

- Add profiles or caches using the [configuration reference](reference--configuration).
- Follow [graphs and context](features--graphs-and-context) to retrieve related concepts.
- Read [safe editing](features--safe-editing) before changing bundle content.
- Use `okf orient` for the brief guide embedded in `src/okf_core/orientation.py`.
