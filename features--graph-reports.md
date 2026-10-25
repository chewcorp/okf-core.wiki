# Graph reports
Active contributors: None identified in scoped human-authored history.

Graph reporting converts the live bundle graph and listing into portable topology diagnostics and generated Markdown/JSON artifacts. These are knowledge-graph measurements and inspection prompts, not application telemetry, quality quotas or automatic note edits.

## Purpose

`run_graph_report` in `src/okf_core/graph_report_run.py` coordinates acquisition, analysis, rendering and guarded output for selected configured bundles. It uses library functions directly, never shells out to `okf`, and never merges bundle graphs.

This subsystem has **four source files / 2,363 physical lines** and **five direct test files / 3,623 lines**, a **1.53 test/source line ratio**. Counts include blanks/comments at `origin/main` commit `01d080bf27d7155ad52f75543821ccc6c1474942`, excluding shared graph/listing/cache/CLI coverage and golden data. Scoped source/test author history contains **zero identified human authors** after excluding Cursor, Claude, Copilot and other agents/bots; this is an authorship observation, not a claim that no human reviewed the work.

## Layout and abstractions

| Layer / abstraction | Role |
| --- | --- |
| `NormalizedBundleGraph`, `src/okf_core/graph_model.py` | Portable listed nodes, unique edges, self-links, broken/excluded links and nonfatal problems. |
| `BundleGraphAnalysis`, `src/okf_core/graph_analysis.py` | Overview, weak components, articulation points, rankings and diagnostics. |
| `GraphReportProvenance`, `src/okf_core/graph_report.py` | Caller-injected generation time, package version, optional Git revision and source commands. |
| `GraphSummaryRow`, `src/okf_core/graph_report.py` | One bundle's headline statistics, not a combined graph. |
| `GraphReportRunResult`, `src/okf_core/graph_report_run.py` | Selected names, subset flag, successful rows/writes and per-bundle failures. |

```mermaid
flowchart LR
    Manifest["One manifest per bundle"] --> Graph["Instance graph"]
    Manifest --> Listing["Graph-enriched listing"]
    Graph --> Normalize["Portable unique-edge model"]
    Listing --> Normalize
    Normalize --> Analyze["Topology and rankings"]
    Analyze --> Render["Markdown and JSON"]
    Render --> Guard["Guarded generated-output writes"]
```

## Portable normalization and edge categories

`acquire_normalized_graph` in `src/okf_core/graph_model.py` shares one scan between graph construction and a graph-enriched listing. An existing manifest skips that scan. `normalize_bundle_graph` in the same file accepts those typed in-process results, checks bundle identity, listing membership, required graph fields, instance counts and orphan consistency, then builds the report model.

Nodes come from the listing, not every raw manifest entry. A concept missing a usable `type` can exist in the graph but be absent from the listing; it remains represented through problems rather than an invented report node. Resolved links involving an unlisted endpoint become `excluded_links` with reason `unlisted-endpoint` (`src/okf_core/graph_model.py`; `tests/test_graph_model.py`).

The unique directed edge key is `(source_id, target_id)`. Repeated resolved instances collapse to one edge while retaining `instance_count` and deterministic link texts. Resolved self-links go into `self_links`, outside unique edges. Broken links are copied from the original broken-link collection and are never promoted merely because similar IDs appear elsewhere. Pure fragment targets are not recovered by reparsing bodies.

Node, source and problem path fields must resolve inside the bundle and become bundle-relative POSIX paths; escaping those paths raises `GraphModelError` in `src/okf_core/graph_model.py`. Broken or excluded **target** paths outside the bundle are legitimate diagnostics and can use portable `..` paths, with raw-href fallback where relative conversion cannot be represented. Raw hrefs and problem messages are retained evidence, not a general redaction service.

The model preserves original OKF inbound/outbound instance counts, PageRank and orphan status alongside unique-edge degrees. Thus a self-link-only node can have zero unique degree yet be neither orphan nor zero-inbound/outbound. That difference is intentional (`tests/test_graph_analysis.py`).

## Analysis rules

`analyze_normalized_graph` in `src/okf_core/graph_analysis.py` consumes the normalized model without recomputing PageRank or using NetworkX. Density is `|E| / (n * (n - 1))`, or zero for fewer than two nodes. Reciprocity is the fraction of unique directed edges having a reverse edge. Degree means/medians include every listed node and use unique degrees; empty models produce zeros.

Weakly connected components use an undirected projection of unique edges, collapsing reciprocal pairs and excluding self/excluded links. Isolates are size-one components. Components sort by descending size then smallest member ID; memberships sort by ID, and only components other than the largest appear in `other_memberships` (`src/okf_core/graph_analysis.py`).

Articulation points are cut vertices in that projection, detected with a Tarjan/Hopcroft walk. Their regions describe the pieces of the original component after removing the vertex. This is a structural bridge signal, not proof that a concept should be split or deleted.

Rankings use **verbatim OKF PageRank and inbound instance counts**, not unique degree, with descending value and ascending ID ties. Default `top_n` is **10**; nonnegative integers are required and booleans are rejected. Orphan/zero-inbound/zero-outbound lists use original OKF signals. Analysis tests cover cycles, stars, shared hubs, isolated nodes, repeated instances and ranking ties (`tests/test_graph_analysis.py`).

## Artifacts, provenance and determinism

The default generated tree is:

```text
<project-root>/wiki-graph-out/
  SUMMARY.md
  <bundle-slug>/
    GRAPH_REPORT.md
    graph.json
```

`render_graph_report` in `src/okf_core/graph_report.py` emits fixed sections: provenance, overview, graph health, high-centrality concepts, bridge concepts, suggested inspections and communities. Communities is explicitly a deferred placeholder. Labels/titles are literal inline text, not authoring links; absent titles fall back to IDs.

`render_graph_json` in `src/okf_core/graph_report.py` emits schema version **1**, containing `normalized_graph` and `analysis`. It uses sorted keys, two-space indentation, ASCII escaping, rejects nonfinite JSON floats and adds a final newline. Provenance, output directory and bundle root are not envelope fields.

Default run provenance uses UTC now, package version and no Git revision; the runner does not invoke Git. Callers can inject stable provenance. Markdown's body is stable for fixed model/analysis inputs apart from provenance, and end-to-end tests verify identical complete trees with injected provenance (`tests/test_graph_report.py`, `tests/test_graph_report_e2e.py`).

## Selected-only rollups and fail-closed output

Omitted bundle selection means all configured bundles, sorted by name; explicit selections are deduplicated and unknown names fail before writes. `SUMMARY.md` reports selected successful rows only, preserves the distinction between requested subset and failed selected bundles, and never computes cross-bundle connectivity. Its combined broken/problem column is `len(broken_links) + len(problems)`, not an excluded-link count (`src/okf_core/graph_report_run.py`).

Output cannot equal or sit inside any configured bundle root or `<project-root>/fleeting`. If a project-root bundle makes the default unsafe, pass `--output` outside authoring surfaces. Every artifact write/unlink uses `apply_graph_report_output_file` in `src/okf_core/graph_report.py`, checking the resolved final path is a strict output-directory descendant and outside forbidden roots. Leftover file/directory symlinks escaping those boundaries are refused, including during stale cleanup.

Cleanup removes only root `SUMMARY.md` and the two known artifact filenames in immediate child directories; it neither recurses nor removes directories. Consequently a subset run also clears prior known artifacts for unselected children. Model/analysis/render failures become per-bundle problems; path-safety failure aborts the run. Cleanup and sequential writes are not an atomic whole-tree transaction, and earlier removals/writes are not promised rollback (`src/okf_core/graph_report_run.py`; `tests/test_graph_report_run.py`).

## Modification points and key source files

| File | Modify here for |
| --- | --- |
| `src/okf_core/graph_model.py` | Portable path policy, edge classification and consistency checks. |
| `src/okf_core/graph_analysis.py` | Structural algorithms and diagnostic/ranking definitions. |
| `src/okf_core/graph_report.py` | Canonical artifact format, provenance and guarded file operations. |
| `src/okf_core/graph_report_run.py` | Bundle selection, cleanup, orchestration and failure reporting. |
| `tests/test_graph_model.py`, `tests/test_graph_analysis.py` | Normalization and metric semantics. |
| `tests/test_graph_report.py`, `tests/test_graph_report_run.py`, `tests/test_graph_report_e2e.py` | Goldens, provenance, output safety and complete flows. |

Preserve existing golden fixtures under `tests/goldens/graph_report/` deliberately when changing presentation. Related: [instance graphs](features--graphs-and-context), [trust boundaries](security), [CLI](features--cli), [testing](how-to-contribute--testing).
