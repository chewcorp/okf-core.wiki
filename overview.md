# okf-core

okf-core is a Python library and command-line tool for working with Open Knowledge Format bundles: local Markdown files with YAML frontmatter. It discovers concepts, checks their metadata and links, builds context, and applies planned file changes without requiring a hosted knowledge service or model API (`README.md`, `pyproject.toml`).

## Start here

- [Getting started](overview--getting-started): install the package and inspect a small bundle.
- [Architecture](overview--architecture): follow the read, write, and cache paths.
- [Features](features): find the capability you want to use or change.
- [Contributing](how-to-contribute): follow the repository's test and review workflow.
- [Configuration](reference--configuration): define bundles, profiles, and optional extensions.
- [Glossary](overview--glossary): understand the vocabulary used by the code.

## The working model

A bundle is a directory tree. A normal concept is a UTF-8 `.md` file whose YAML frontmatter includes a non-empty string `type`. Its concept ID is its bundle-relative path without the extension: `topics/example.md` becomes `topics/example`. Configured reserved names, initially `index.md` and `log.md`, are not concepts (`src/okf_core/documents.py`, `src/okf_core/paths.py`, `src/okf_core/config.py`).

The package is library-first. The public facade in `src/okf_core/__init__.py` exposes configuration, scanning, validation, graphs, context packs, cache inspection, and plan/apply APIs. The Click entry point in `src/okf_core/cli.py` adapts those operations to the `okf` command declared in `pyproject.toml`.

## Capabilities

| Task | Entry point |
| --- | --- |
| Discover concepts and check conformance | [Discovery and validation](features--discovery-and-validation) |
| Maintain reserved navigation and history files | [Indexes and logs](features--indexing-and-logs) |
| Follow links and assemble bounded context | [Graphs and context](features--graphs-and-context) |
| Search text and add selected missing links | [Search and linking](features--search-and-linking) |
| Inspect graph topology and emit diagnostics | [Graph reports](features--graph-reports) |
| Change content, provenance, or paths safely | [Safe editing](features--safe-editing) |
| Extend scan and graph behavior | [Plugin hooks](systems--hooks) |

## Boundaries

This repository ships one package, not a web service or a multi-application platform (`pyproject.toml`). SQLite is an optional embedded cache and search index; Markdown remains the source of truth (`src/okf_core/cache_db.py`, `src/okf_core/search.py`). Local experiments in `spike/` and `scripts/spikes/` are not additional production engines.

The code targets OKF v0.2. The package version is 0.5.1 at this snapshot, but `CHANGELOG.md` also records unreleased changes, so the checked-out source can contain behavior beyond the last published artifact (`pyproject.toml`, `src/okf_core/versions.py`).

Read the [design decisions](background) before changing serialization or cache ownership. In particular, preserving document meaning does not promise byte-for-byte formatting preservation.
