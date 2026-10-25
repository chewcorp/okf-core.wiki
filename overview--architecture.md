# Architecture

The package separates file discovery, domain operations, and writes. A thin CLI calls the same library functions available to Python consumers; optional cache hooks can substitute work without changing Markdown's role as the authoritative input (`src/okf_core/cli.py`, `src/okf_core/__init__.py`, `src/okf_core/hooks.py`).

## Components

```mermaid
graph TD
    Caller["Python caller or okf CLI"] -->|resolve configuration| Config["BundleConfig and profiles"]
    Config -->|select root and globs| Scan["Manifest scan"]
    Files["Markdown and YAML files"] -->|read snapshots| Scan
    Scan -->|concepts and problems| Validate["Validation and listings"]
    Scan -->|shared manifest| Graph["Links and graph"]
    Graph -->|seeds and neighborhoods| Context["Context packs"]
    Graph -->|portable projection| Reports["Graph analysis and reports"]
    Config -->|optional cache directory| Hooks["pluggy hooks"]
    Hooks <-->|cached concepts and links| Cache["Embedded SQLite"]
    Hooks -.->|substitute or observe| Scan
    Hooks -.->|substitute or observe| Graph
```

| Layer | Source | Responsibility |
| --- | --- | --- |
| Interface | `src/okf_core/cli.py` | Click options, output contracts, and exit codes |
| Configuration | `src/okf_core/config.py` | Resolve TOML, profiles, defaults, and named bundles |
| Discovery | `src/okf_core/manifest.py`, `src/okf_core/listing.py` | Sorted manifests and discoverable concept metadata |
| Conformance | `src/okf_core/documents.py`, `src/okf_core/validation.py`, `src/okf_core/attribution.py` | Document parsing, findings, reserved-file checks, and citations |
| Graph/query | `src/okf_core/graph.py`, `src/okf_core/context.py`, `src/okf_core/search.py` | Links, traversal, ranking, context, and FTS search |
| Diagnostics | `src/okf_core/graph_model.py`, `src/okf_core/graph_analysis.py`, `src/okf_core/graph_report_run.py` | Portable graph snapshots and report orchestration |
| Mutation | `src/okf_core/change_envelope.py`, `src/okf_core/patching.py`, `src/okf_core/moves.py`, `src/okf_core/repair.py` | Plan changes, check safety, and coordinate writes |
| Shared infrastructure | `src/okf_core/markdown_engine.py`, `src/okf_core/hooks.py`, `src/okf_core/cache_db.py`, `src/okf_core/cache.py` | Parsing/rendering, extension hooks, and cache ownership |

## Read path

`load_config` in `src/okf_core/config.py` discovers `okf-core.toml` upward from the current directory unless an explicit path is supplied. Without a file it resolves built-in defaults and a `default` bundle.

`scan_bundle` in `src/okf_core/manifest.py` walks included paths within the resolved bundle, skips reserved files, tries substitution hooks, and otherwise parses concept content. It returns sorted entries and structured problems. Scan-time content/body snapshots let downstream graph and context work reuse the same read rather than silently observing a different file version.

`validate_bundle` in `src/okf_core/validation.py` combines document/profile checks with attribution, committed-index drift, and existing-log conformance. Query features consume the manifest or graph rather than replacing those contracts. See [discovery and validation](features--discovery-and-validation) and [graphs and context](features--graphs-and-context).

## Write path

```mermaid
graph LR
    Request["Requested edit"] -->|read once| Planner["Format-specific planner"]
    Planner -->|content and baseline| Plan["DocumentChangePlan"]
    Plan -->|apply later| Guard["Version, path, symlink and hash checks"]
    Guard -->|accepted| Write["Install changed content"]
    Guard -->|rejected| Problem["Domain exception"]
```

The plan/apply envelope in `src/okf_core/change_envelope.py` is content-agnostic. Format-specific code in `src/okf_core/patching.py` builds section, link, frontmatter, source, and lifecycle edits above it. Root-version guards live in `src/okf_core/write_safety.py`.

Canonical rendering belongs to one [Markdown engine](systems--markdown-engine). YAML mutation uses ruamel.yaml; Markdown mutation uses markdown-it-py tokens and mdformat rendering. A real edit can normalize formatting outside the directly targeted span. Multi-file operations must not be described as a fully atomic transaction; their sequencing and partial-failure behavior are documented under [safe editing](features--safe-editing).

## Optional cache

`src/okf_core/cache_db.py` owns the database filename, schema classification, connection setup, and migration registry. `src/okf_core/cache.py` implements the hook-backed scan/link cache; `src/okf_core/search.py` owns the derived FTS overlay.

An outdated cache is not a malformed bundle. Optional reads carry a separate `cache_problems` channel and can proceed without it, while search requires a usable cache. Existing outdated schemas require explicit migration. See [SQLite cache](systems--cache).

## Size and dependencies

At this snapshot, production code has 29 Python modules and 15,610 physical lines. Tracked Python, including tests and prototypes, totals 44,313 lines; the repository also contains Markdown documentation, YAML workflows, TOML configuration, and one shell bootstrap hook. See [by the numbers](by-the-numbers) for definitions and collection date.

Runtime dependencies provide the CLI, configuration models, YAML handling, Markdown handling, and hook dispatch. No remote database, message broker, or mandatory LLM SDK is configured (`pyproject.toml`). See [dependencies](reference--dependencies).
