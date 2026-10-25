# Reference

Use these pages to look up configuration keys, Python result contracts, and declared dependencies. They describe the repository snapshot rather than an installed environment's resolved package versions.

## Reference pages

| Page | Questions answered | Primary sources |
| --- | --- | --- |
| [Configuration](reference--configuration) | Where is configuration discovered? Which values win? Which settings belong to a bundle or profile? | `src/okf_core/config.py`, `tests/test_config.py`, `README.md` |
| [Data models](reference--data-models) | What does a scan, listing, graph, context pack, search, report, or edit return? Where are errors carried? | `src/okf_core/__init__.py` and the defining domain modules |
| [Dependencies](reference--dependencies) | What must be installed at runtime, for development, or to publish? Which constraints are ranges rather than pins? | `pyproject.toml`, `.github/workflows/test.yml`, `.github/workflows/publish.yml` |

## Choose the right contract

Start with configuration when an operation selects the wrong root, misses a named bundle, or rejects a table key. The resolved project and bundle models are separate: project discovery determines a base directory, then bundle-specific roots and extensions are resolved. Configuration is optional; the built-in fallback supplies a bundle named `default`. A named bundle is not automatically added alongside explicitly declared bundles. These distinctions are implemented in `src/okf_core/config.py`.

Use data models when integrating the library. The public import facade explicitly lists 172 unique exports, including functions, constants, exceptions, and result classes, in `src/okf_core/__init__.py`. That is not a count of dataclasses or a promise that every internal module symbol is public. The reference groups the important payload families instead of reproducing that export list. Prefer named result fields to positional unpacking so additions remain easy to accommodate.

Use dependencies when preparing an installation or checking supported interpreters. `pyproject.toml` declares Python `>=3.10`, nine runtime requirements including a Python-version-conditional TOML fallback, and separate `test`, `dev`, and `actionlint` extras. A package installed by a resolver is one selection from those constraints, not evidence that the project declares that exact version.

## Read results without hiding failures

Collection-producing operations commonly return useful data alongside structured problems. For example, a manifest contains concepts and scan problems, while its separate cache-problem channel describes an optional optimization that was unavailable. The distinction is explicit in `src/okf_core/manifest.py` and `src/okf_core/cache_db.py`: a skipped cache must not turn valid concepts into validation failures.

Other failures invalidate an entire operation and therefore raise exceptions. Configuration loading uses a domain error; content changes distinguish planning, safety, concurrency, and write failures. Do not build a generic “empty tuple means success” adapter across all APIs. The relevant definitions live in `src/okf_core/config.py` and `src/okf_core/change_envelope.py`.

For portable artifacts, use the graph model's explicit serializers rather than assuming every in-process dataclass is JSON-ready. Local scan and edit objects contain filesystem paths; normalized graph and analysis snapshots deliberately use portable representations. See `src/okf_core/graph_model.py` and `src/okf_core/graph_analysis.py`.

## Go from lookup to behavior

The reference records shapes and settings. Follow these pages for the workflows behind them:

- [Bundles and concepts](primitives--bundles-and-concepts) explains identity, containment, and version vocabulary.
- [Discovery and validation](features--discovery-and-validation) explains scan, listing, and finding production.
- [Graphs and context](features--graphs-and-context) covers traversal and context selection.
- [Search and linking](features--search-and-linking) covers the optional lexical index and suggestions.
- [Graph reports](features--graph-reports) explains normalized diagnostics and generated artifacts.
- [Safe editing](features--safe-editing) explains planning and applying changes.
- [SQLite cache](systems--cache) explains schema classification and explicit migration.
