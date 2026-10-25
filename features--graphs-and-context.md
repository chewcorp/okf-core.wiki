# Graphs and context
Active contributors: Russell

okf-core turns Markdown concept links into a deterministic, directed bundle graph, then uses that graph for traversal, ranking and bounded context selection. Context packs contain local document text, not model-generated summaries or embeddings.

## Purpose

Use graph queries when a task needs explicit relationships rather than lexical matches. Use context packing after selecting concept IDs to gather a predictable amount of related material. `build_bundle_graph` in `src/okf_core/graph.py` and `build_context_pack` in `src/okf_core/context.py` are library entry points; their results can be reused without going through the CLI.

The subsystem occupies two source files, 1,171 physical lines, and two directly scoped test files, 791 lines: a test/source line ratio of **0.68**. These counts include comments and blanks at `origin/main` commit `01d080bf27d7155ad52f75543821ccc6c1474942`; they exclude shared listing, cache and CLI tests. Scoped source/test author history identifies **one unique human**, deduplicating Russell's aliases and excluding agents and bots. The shared `graph.py` also contains the [link-suggestion workflow](features--search-and-linking), so subsystem totals overlap.

## Layout and key abstractions

| Abstraction | Role |
| --- | --- |
| `BundleGraph`, `src/okf_core/graph.py` | Frozen bundle result containing concepts, resolved link instances, broken links, graph problems and cache problems. |
| `MarkdownLink` and `ConceptLink`, `src/okf_core/graph.py` | Extracted link text/href/title, then source and resolved target identity/path. |
| `GraphProblem`, `src/okf_core/graph.py` | Structured failure or inherited scan annotation, distinct from a broken target. |
| `ContextPack` and `ContextEntry`, `src/okf_core/context.py` | Ordered selections with content, reason, distance, character count and omission/problem channels. |

`tests/test_graph.py` exercises extraction, path resolution and traversal. `tests/test_context.py` covers expansion, snapshots and budget boundaries. PageRank's listing integration is additionally checked in `tests/test_listing.py`.

## From Markdown to link instances

```mermaid
flowchart LR
    Scan["Manifest and content snapshots"] --> Build["Build bundle graph"]
    Build --> Links["Resolved and broken link instances"]
    Links --> Queries["Backlinks and neighborhood"]
    Links --> Expand["Directional context expansion"]
    Expand --> Pack["Seed-first budgeted entries"]
```

The builder accepts an existing manifest or scans the bundle, then parses concept bodies and extracts standard non-image Markdown links. Code is not treated as link-bearing prose, and frontmatter is outside the extraction scope. A nonexistent bundle directory returns an empty graph. Resolution operates on each href's URL path; schemes, network locations, pure fragments and non-`.md` paths are ignored (`src/okf_core/graph.py`).

Relative paths are based on the source document's directory; leading `/` means the bundle root, not the host filesystem root. A target such as `/root.md#intro` resolves to concept `root`: fragment existence is not checked. Percent encoding is decoded per path segment, allowing filenames containing spaces without turning `%2F` into a real path separator. Encoded separators and invalid filesystem characters can make a target ignored rather than recorded as broken. These distinctions are pinned in `tests/test_graph.py`.

Reserved files within the bundle, such as configured index/log filenames, are ignored. An otherwise eligible Markdown target outside the root is recorded as broken with no target concept ID; an absent in-root concept can retain its inferred ID. Classification into resolved versus broken links uses membership in the manifest concept set, not a second filesystem-existence test (`src/okf_core/graph.py`).

Resolved links remain **instances**. Two links from A to B remain two records, and self-links are retained. The separate [report model](features--graph-reports) collapses pairs and separates self-links; do not substitute its unique-edge degrees for raw graph link counts.

## Queries and ranking

`links_from` and `backlinks_to` in `src/okf_core/graph.py` filter resolved outbound and inbound instances respectively. `neighborhood` in that same file instead constructs a bidirectional adjacency projection and performs breadth-first traversal. It includes the starting concept, returns sorted IDs, supports depth zero, and rejects negative depth or an unknown starting ID.

`compute_pagerank` in `src/okf_core/graph.py` uses directed edges, uniform initialization, sink redistribution and sorted nodes/adjacency for reproducible iteration. Defaults are damping **0.85**, at most **100** iterations and an L1 convergence tolerance of **1e-6**. Empty node sets return an empty mapping; edges outside the supplied node set are ignored. Repeated edges are not deduplicated, so their multiplicity participates in transition weights.

`list_concepts` in `src/okf_core/listing.py` supplies manifest graph nodes and resolved link instances to PageRank when a graph is provided. It also computes inbound/outbound instance counts and orphan IDs. The symmetric two-node cycle and normalized scores are checked in `tests/test_listing.py`. These are knowledge-graph measurements, not application telemetry.

## Deterministic context packing

The context builder defaults to depth **1**, direction **both**, and no character budget. Direction can instead be outbound or inbound. Seeds are deduplicated in first-occurrence order; unknown IDs become `unknown-seed` problems rather than aborting otherwise useful selections (`src/okf_core/context.py`).

Multi-seed breadth-first expansion discovers each concept once. Valid seeds come first in input order, followed by expanded concepts sorted by distance and concept ID. Each entry records `seed`, `outbound-link` or `backlink` as its discovery reason. This reason identifies the discovery route, not every possible relationship to all seeds.

Budgeting counts `len(content)` of the full raw Markdown document, including frontmatter. It is a character proxy, not token accounting or rendered-text length. Packing stops at the first candidate that would exceed the cumulative budget: that candidate and every later candidate are omitted, even if a later document would fit. No document is truncated and no knapsack repacking occurs. Negative depth/budget and unsupported directions raise `ValueError` (`src/okf_core/context.py`; `tests/test_context.py`).

Content comes through manifest entries' `content` property, preserving scan-time snapshots when present. Tests deliberately delete or corrupt files after graph construction and still obtain the original cached snapshot. Uncached read/decode failures produce `read-error` problems and omitted IDs; unlike budget exhaustion, a read failure does not stop later candidates (`tests/test_context.py`).

## Integration and modification points

Graph building invokes lifecycle, substitution and observation hooks; see [plugin hooks](systems--hooks). Optional cache failures remain `cache_problems`, and context forwards that channel. Context does **not** copy graph problems into its own pack problems, so a caller requiring graph completeness must inspect the graph separately (`src/okf_core/graph.py`, `src/okf_core/context.py`).

Change resolution policy in `graph.py` with encoded-path/reserved/outside-root tests. Change traversal or packing in `context.py` with direction, duplicate-seed, snapshot and stable-prefix regressions. Keep ranking semantics distinct from [portable reports](features--graph-reports); use [search](features--search-and-linking) for lexical seed discovery.

## Key source files

| File | Responsibility |
| --- | --- |
| `src/okf_core/graph.py` | Extraction, resolution, instance graph, traversal and PageRank. |
| `src/okf_core/context.py` | Seed validation, expansion, ordering and character budgets. |
| `src/okf_core/listing.py` | Graph-derived listing counts, ranks and orphan integration. |
| `tests/test_graph.py`, `tests/test_context.py` | Direct graph/context contract coverage. |

Related: [bundle identity](primitives--bundles-and-concepts), [discovery and validation](features--discovery-and-validation), [CLI](features--cli).
