# Releases

okf-core ships as a Python library and the `okf` CLI, not a hosted service. Publishing builds distribution files, attaches them to a GitHub release, and distributes them through a GitHub Pages package index and a separate Cloudsmith job.

## What is released

`pyproject.toml` declares package `okf-core`, version `0.5.1`, Python `>=3.10`, the Hatchling build backend, and the `okf_core.cli:cli` console entry point. Its wheel target packages `src/okf_core`; experimental directories are not additional shipped engines.

This wiki describes `origin/main` at `01d080bf27d7155ad52f75543821ccc6c1474942`, which includes work listed under `[Unreleased]` in `CHANGELOG.md`. Do not assume that installing version 0.5.1 includes every feature described here: cache migration and graph-report additions are explicitly unreleased in that file.

`src/okf_core/__init__.py` obtains `__version__` from installed distribution metadata, falling back to `0.0.0-dev` when metadata is absent. `okf --version`, registered in `src/okf_core/cli.py`, therefore identifies the installed distribution, not the checkout's Git revision. Record both when reproducing a release problem.

## Release preparation

The release convention in `AGENTS.md` is to accumulate merged changes in `[Unreleased]`, then rename that block to the release version and date, add a fresh empty block above it, and update comparison links. Entries name the public change and closing issue, grouped under Keep a Changelog categories.

A merge to `main` does **not** automatically create a tag or publish a package. `.github/workflows/test.yml` runs on pull requests and pushes to `main`; `.github/workflows/publish.yml` instead starts on:

- A GitHub release's `published` event.
- Manual `workflow_dispatch`, requiring a `tag_name` destination for release assets.

Both publishing jobs exclude draft and prerelease events. The manual input supplies the upload destination; it is not passed as `ref` to checkout. For a manual recovery, verify the selected workflow ref, source revision, package version and target release all agree before running it. The workflow neither creates the release nor checks tag/version equality (`.github/workflows/publish.yml`).

## Two publishing paths

The `publish` job in `.github/workflows/publish.yml` uses Python 3.11, installs `build`, and runs `python -m build`. It then uploads `dist/*` to the release using `gh release upload ... --clobber`, generates a Pages tree, and deploys that tree to `gh-pages`. Its `GITHUB_TOKEN` needs the workflow's `contents: write` permission.

`.github/scripts/gen_index.py` builds a PEP 503 index:

1. Hash newly built package artifacts with SHA-256.
2. Load previous `hashes.json` from `gh-pages`, treating a missing file as an empty starting state.
3. Paginate GitHub releases, excluding drafts and prereleases.
4. Keep wheel and `.tar.gz` assets whose normalized distribution name is `okf-core`.
5. Write `simple/index.html`, `simple/okf-core/index.html`, `.nojekyll` and accumulated `hashes.json`.

The HTML points to release-asset download URLs rather than copying packages into Pages. Historical assets without known hashes remain valid links without hash fragments. Replacing an old asset under the same filename can leave its stored hash stale unless that artifact is freshly hashed in the run; the script documents this trade-off.

The independent `cloudsmith` job rebuilds the package and pushes each artifact with `--republish`. It requires secret `CLOUDSMITH_API_KEY` and repository variable `CLOUDSMITH_REPOSITORY` in `owner/repo` form, and explicitly fails if either is empty. It has `contents: read` permission and no dependency on the Pages job (`.github/workflows/publish.yml`).

## Installation and checks

`README.md` documents the self-hosted index, not PyPI publication:

```sh
pip install okf-core \
  --index-url https://xchewtoyx.github.io/okf-core/simple/ \
  --extra-index-url https://pypi.org/simple/
```

That is the URL recorded in the repository; deployment configuration and live reachability were not verified for this wiki. Use the documented dependency ranges in `pyproject.toml` when distinguishing package publication from dependency resolution failures.

For a failed release, inspect the **individual job and step** in the Publish run. Check build output and versioned filenames first, then release existence/upload permissions, then index-generation API access and Pages deployment. Check Cloudsmith credentials and destination independently. An upload can succeed before Pages fails, and one publishing job can succeed while the other fails; there is no cross-channel rollback (`.github/workflows/publish.yml`).

Publishing itself does not run the test matrix or declare a dependency on a successful Test workflow. Before publication, review the separate CI result; afterward, inspect release assets and index links rather than treating a successful build alone as proof of installability. `tests/test_gen_index.py` covers index helpers and stubbed integration, not the live hosting configuration.

See [Trust boundaries](security), [SQLite cache](systems--cache), and [Getting started](overview--getting-started) for runtime and compatibility details.
