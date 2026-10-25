# Data models

The public Python facade groups deterministic readers, structured diagnostics, and inspectable write plans. This reference highlights payload fields and failure boundaries rather than reproducing every exported symbol or algorithm.

## Public surface and mutability

`src/okf_core/__init__.py` explicitly declares **172 unique `__all__` entries** at this snapshot. That includes functions, constants, exceptions, and classes, not 172 models. Import supported public names through `okf_core`; an implementation class being reachable inside a module does not automatically make it a facade export.

Most result dataclasses below are frozen, but frozen does not imply every nested object is immutable. `ConceptDocument` in `src/okf_core/documents.py` is deliberately mutable, with `frontmatter: dict[str, Any]` and `body: str`. Parsed YAML is not a frozen configuration schema. `ValidationFinding` is frozen and carries `severity`, `message`, optional `field`, and optional **1-based** `line`. Malformed frontmatter raises `DocumentParseError`, whereas base conformance returns findings; unknown producer fields are not parse errors.

Configuration uses frozen Pydantic models rather than these dataclasses. See [configuration](reference--configuration) for their input keys, inheritance, and validation.

## Discovery and content snapshots

| Family and defining source | High-signal fields | Interpretation |
| --- | --- | --- |
| `ConceptManifestEntry`, `src/okf_core/manifest.py` | `concept_id`, `path`, `bundle_root`, `mtime_ns`, `size`, `sha256`, `frontmatter`, optional `stable_id` | Filesystem identity and content evidence from scanning |
| `BundleManifest`, `src/okf_core/manifest.py` | `bundle_name`, `concepts`, `problems`, `cache_problems` | Sorted concepts plus distinct document/cache diagnostic channels |
| `ConceptListing`, `src/okf_core/listing.py` | `concept_id`, `path`, `type`, optional `title`/`description`, `fields`, `frontmatter`, optional `content` and graph metrics | Valid seed candidates, not all scan entries |
| `BundleListing`, `src/okf_core/listing.py` | `bundle_name`, `concepts`, `problems`, `orphans` | Graph annotations only when a graph was supplied |

Scanned manifest entries retain raw Markdown through `.content` and frontmatter-stripped Markdown through `.body`. Their recursively frozen metadata converts nested mappings to mapping proxies, sequences to tuples, and dates to ISO strings. Scanner-created entries cache content at scan time, so downstream graph/context work can reuse the same snapshot even after disk changes. Manually constructed entries without cached text lazily read on first access; they are not automatically scan-time snapshots (`src/okf_core/manifest.py`).

Listing `content` is the **body**, populated by `with_content=True`, unlike manifest raw `.content`. Inbound/outbound counts and PageRank are `None` without graph annotation; `orphans` is empty in that case, not proof that every concept is linked (`src/okf_core/listing.py`). Read, decode, and parse failures use path/kind/message problem records. See [discovery and validation](features--discovery-and-validation).

## Graph, context, and search

`MarkdownLink` in `src/okf_core/graph.py` carries `text`, raw `target`, and optional CommonMark `title`. `ConceptLink` adds source ID/path and resolved target path/optional target ID. `BundleGraph` separates resolved `links`, `broken_links`, graph `problems`, and `cache_problems`, retaining manifest concepts. A graph problem annotating a stable ID is not equivalent to a parse failure that prevented link extraction.

`ContextEntry` in `src/okf_core/context.py` carries `concept_id`, `path`, `title`, raw `content`, `selection_reason`, `graph_distance`, and `char_count`. Reasons are `seed`, `outbound-link`, or `backlink`. `ContextPack` contains resolved `seeds`, ordered `entries`, `omitted_concept_ids`, `problems`, and `cache_problems`. Budget omission is not itself an error; a read failure is both an omission and a problem. Character counts are not model token counts. See [graphs and context](features--graphs-and-context).

`SearchResult` in `src/okf_core/search.py` contains identity/path, optional title/description, numeric `score`, and snippet strings. `BundleSearchResults` adds `bundle_name`, `query`, `results`, and listing/refresh `problems`. `SearchConfigError` signals no configured cache, unusable schema/database, or missing SQLite FTS5 support.

`LinkSuggestion` in `src/okf_core/graph.py` identifies source/target IDs and paths, `target_title`, and `matched_text`. That text is an annotated FTS excerpt, not a literal source-match range. `SuggestionSelection.unmatched_pairs` preserves selectors that found no suggestion. Suggestion preparation groups `section_plans` by source path; its apply result records `updated_files` and `applied_suggestions`. See [search and linking](features--search-and-linking).

## Portable graph and report payloads

`NormalizedBundleGraph` in `src/okf_core/graph_model.py` has `nodes`, unique directed `edges`, `self_links`, `broken_links`, `excluded_links`, and `problems`, plus `bundle_name`. Nodes retain original OKF counts/PageRank alongside unique-edge degrees; edge records retain `instance_count` and texts. These metrics are not interchangeable.

Paths become bundle-relative POSIX strings. Node, problem, or source paths escaping the root are errors; broken/excluded **target** paths may legitimately contain `..`. `to_portable_dict()` emits a JSON-ready model snapshot without analysis, timestamps, or absolute paths. Cross-payload disagreements raise `GraphModelError` rather than being silently normalized (`src/okf_core/graph_model.py`).

`BundleGraphAnalysis` in `src/okf_core/graph_analysis.py` separately contains `overview`, `components`, `articulation_points`, `top_by_pagerank`, `top_by_inbound`, and `diagnostics`. Component data includes count/sizes and memberships excluding the largest component. Diagnostics are signals, not conformance defects; its serializer is also portable.

`GraphReportProvenance` in `src/okf_core/graph_report.py` isolates injected `generated_at`, `okf_version`, optional `git_revision`, and `source_commands`. `BundleGraphArtifactPaths` names report/JSON files, while `GraphSummaryRow` holds headline per-bundle metrics. `GraphReportRunResult` in `src/okf_core/graph_report_run.py` records selected names, subset status, successful rows/written paths, and per-bundle problems. Reports do not merge bundle graphs. See [graph reports](features--graph-reports).

## Cache status and migration

`CacheSchemaStatus` in `src/okf_core/cache_db.py` has `db_path`, `state`, `found_version`, and `current_version`. Its state is absent, uninitialized, current, outdated, or unsupported-newer. `CacheProblem` has database path/kind/message and is kept out of concept validation failures.

`CacheDatabase.path` represents a verified current-schema file and supplies connections. `CacheMigrationPlan.status` exposes `would_initialize`/`would_change`; `CacheMigrationResult` retains status and `applied_versions`, deriving `changed`/`initialized`. `CacheSchemaError` carries its problem; migration failures use `CacheMigrationError`. See [SQLite cache](systems--cache), especially explicit migration and the distinction between a derived FTS index and versioned schema.

## Change plans, moves, and repair

`DocumentChangePlan` in `src/okf_core/change_envelope.py` contains root/path, original/proposed text and SHA-256 values, and `original_exists`. Its `changed` property compares hashes. Missing-target plans use empty original content and `original_exists=False`, allowing apply to detect a concurrent create. `DocumentChangeResult` records original/resulting hashes and actual `changed`. `FileMovePlan` instead stores source/destination paths and source hash; `noop` compares paths, while `FileMoveResult.moved` records application.

The same module defines `DocumentChangeError` with a path and planning, safety, conflict, and apply subclasses; `DocumentChangeConflictError` adds expected/actual hashes. File relocation conflicts use `FileMoveConflictError`. These primitives are re-exported through `src/okf_core/patching.py` and the facade.

`MovePreparation` in `src/okf_core/moves.py` groups a file-move plan with link-rewrite plans. `MoveResult` adds moved paths, `updated_files`, and `regenerated_indexes`. `RepairPreparation` and `RepairResult` in `src/okf_core/repair.py` expose resolved/unresolved links; each `UnresolvedBrokenLink` retains the original link and reason. An unresolved link is not a successful repair.

Plans are inspectable proposals, not locks or authorization tokens. Use reader-callback planning to bind proposed content to its concurrency baseline. Apply rechecks stale content, continued absence, containment, symlinks, and write safety; composing several changes is not an atomic multi-file transaction or complete rollback guarantee. See [change plans](primitives--change-plans) and [safe editing](features--safe-editing) for those mechanics.
