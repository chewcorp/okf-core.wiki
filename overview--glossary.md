# Glossary

These terms describe the files, data structures, and operations used throughout okf-core. Definitions follow the current implementation rather than assuming every optional extension is part of the base OKF format.

| Term | Meaning and source |
| --- | --- |
| OKF | Open Knowledge Format, a convention for knowledge bundles made from Markdown and YAML frontmatter. The current compatibility ceiling is 0.2 (`src/okf_core/versions.py`). |
| Bundle | A configured root directory plus discovery and validation settings, resolved as `BundleConfig` (`src/okf_core/config.py`). |
| Concept | An addressable Markdown knowledge document with a non-empty string `type` frontmatter field (`src/okf_core/documents.py`). |
| Concept ID | Bundle-relative POSIX-style path without `.md`, such as `topics/example`. It is not an absolute path or metadata UUID (`src/okf_core/paths.py`). |
| Stable ID | Optional metadata identity selected by a bundle's `stable_id_field`. It can survive a rename, but does not replace the path-derived concept ID (`src/okf_core/config.py`, `src/okf_core/manifest.py`). |
| Frontmatter | The YAML mapping between opening and closing `---` lines; parsed separately from the document body (`src/okf_core/documents.py`). |
| Profile | Optional required/optional-field and taxonomy rules layered over base validation (`src/okf_core/config.py`). |
| Taxonomy | Known/allowed concept types, with project and profile configuration (`src/okf_core/config.py`). |
| Reserved file | A configured filename excluded from normal concept addressing, initially `index.md` and `log.md` (`src/okf_core/paths.py`). |
| Directory metadata | Optional sidecar data, normally `_directory.yml`, used by index generation (`src/okf_core/index.py`). |
| Manifest | Sorted discovered concepts with metadata/content snapshots and problems, returned as `BundleManifest` (`src/okf_core/manifest.py`). |
| Listing | A seed-discovery catalog with promoted metadata, optional body content and graph counts (`src/okf_core/listing.py`). |
| Finding | A validation result with severity, message, optional field, and optional source line (`src/okf_core/documents.py`). |
| Problem | Structured information about skipped, unreadable, inconsistent, or unresolved input. Each subsystem defines its own result type rather than hiding it in logging (`src/okf_core/manifest.py`, `src/okf_core/graph.py`). |
| Cache problem | A separate explanation of why optional SQLite participation was skipped; it does not mean the concept bundle failed conformance (`src/okf_core/cache_db.py`). |
| Bundle graph | Resolved directed concept links, broken links, problems, and associated concept data (`src/okf_core/graph.py`). |
| Normalized graph | Portable unique-edge projection used by graph analysis and reporting (`src/okf_core/graph_model.py`). |
| Context pack | Seed-first, deterministically expanded concept content bounded by a character budget (`src/okf_core/context.py`). |
| PageRank | A graph-derived ranking score, not application telemetry or product analytics (`src/okf_core/graph.py`). |
| FTS overlay | Derived SQLite full-text tables used for lexical search and link suggestions; separate from schema migration ownership (`src/okf_core/search.py`, `src/okf_core/cache_db.py`). |
| Change plan | Inspectable original/proposed content and concurrency baseline, created before application (`src/okf_core/change_envelope.py`). |
| Stale-content conflict | Rejection when the target no longer matches the content or absence captured by a plan (`src/okf_core/change_envelope.py`). |
| Canonical form | Documented normalized serialization that preserves the data model, not necessarily original formatting bytes (`docs/decisions/0002-canonical-serialization-form.md`). |
| Hook | A pluggy extension point: whole-phase lifecycle, first-result substitution, or per-item observation (`src/okf_core/hooks.py`). |

For deeper explanations, see [bundles and concepts](primitives--bundles-and-concepts), [change plans](primitives--change-plans), and the [data model reference](reference--data-models).
