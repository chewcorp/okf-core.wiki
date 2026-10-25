# Lore

okf-core grew from a local bundle reader into a library with graph discovery, controlled edits and diagnostic reports between **2026-06-19 and 2026-10-24**. This history follows full `origin/main` history at `01d080bf27d7155ad52f75543821ccc6c1474942`, collected **2026-10-25**; see [By the numbers](by-the-numbers) for measurement rules.

Dates below are Git committer dates unless identified as release dates. Commit chronology establishes when something changed, not why; rationale is attributed to checked-in decisions rather than inferred from timing.

## Six eras

### 2026-06-19–2026-06-22: establish the bundle toolkit

The first reachable commit is `2bd7388` on **2026-06-19**. Package scaffolding (`ed40bf4`), configuration loading (`8bb3336`), concept documents (`e1679d6`), path resolution (`3a7d1e3`) and manifest scanning (`6cd9c64`) all arrived that day. Validation followed on **2026-06-20** (`b651d9e`), and index parsing/generation on **2026-06-21** (`46bb11c`).

The **2026-06-22 v0.1.0** release assembled the original `scan`, `validate` and `index` CLI. Those responsibilities still have recognizable homes in `src/okf_core/config.py`, `src/okf_core/documents.py`, `src/okf_core/paths.py`, `src/okf_core/manifest.py`, `src/okf_core/validation.py`, and `src/okf_core/index.py` (`CHANGELOG.md`).

### 2026-06-23–2026-06-25: connect concepts and assemble context

Graph traversal (`5eca9aa`) and seed-based context assembly (`f3648e8`) entered history on **2026-06-23**, before the **2026-06-24 v0.2.0** release. That release also replaced the custom regex index parser with `markdown-it-py` token parsing and carried scan-time Markdown snapshots forward into graph/context work (`CHANGELOG.md`; `src/okf_core/graph.py`, `src/okf_core/context.py`, `src/okf_core/manifest.py`).

The **2026-06-24 v0.2.1** release exposed `okf context` and guarded index writes against unsupported root declarations. The **2026-06-25 v0.3.0** release added directory metadata, bundle discovery, content-bearing listings and the Python 3.12/3.13 CI expansion (`CHANGELOG.md`; `src/okf_core/listing.py`, `src/okf_core/index.py`, `.github/workflows/test.yml`).

### 2026-06-26–2026-07-11: optional persistence and link maintenance

SQLite caching (`f393a29`) and FTS search (`c5be3dc`) first appeared on **2026-06-26**. The **2026-06-28 v0.4.0** release grouped cache-backed discovery, search, unlinked-title suggestions, PageRank and opt-in stable IDs (`CHANGELOG.md`; `src/okf_core/cache.py`, `src/okf_core/search.py`, `src/okf_core/graph.py`).

The **2026-07-04 v0.4.1** release exposed orientation and unlinked mentions in the CLI. Move-with-inbound-link maintenance followed on **2026-07-05** (`1a1f4f4`; `src/okf_core/moves.py`). The **2026-07-11 v0.4.2** release changed cache transaction handling after nested scan/graph connections contended for write locks: writes were buffered and flushed at phase end (`CHANGELOG.md`; `src/okf_core/cache.py`). That is documented defect context, not a throughput benchmark.

### 2026-07-11–2026-08-19: replace byte preservation with canonical editing

A Markdown round-trip spike was recorded on **2026-07-11** (`6d0d994`; `docs/spikes/149-markdown-round-trip.md`). A descope record on **2026-08-10** (`2b15c4f`; `docs/spikes/148-round-trip-refactor-descope.md`) was superseded by the ADR mechanism established the same day (`aa27446`).

The recorded reason is unusually explicit: `docs/decisions/0001-supersede-round-trip-refactor-descope.md` identifies byte-identical preservation as a previously assumed implementation contract, not a traced OKF requirement. `docs/decisions/0002-canonical-serialization-form.md` replaces it with semantic preservation and convergence to documented output on first real edit.

Three implementation changes followed:

- **2026-08-10:** extract the content-agnostic plan/apply envelope (`643c237`; `src/okf_core/change_envelope.py`) and replace frontmatter span splicing with `ruamel.yaml` (`c06648f`; `src/okf_core/patching.py`).
- **2026-08-18:** replace Markdown section/link offset splicing with token-tree mutation and canonical rendering (`1aad39e`; `src/okf_core/patching.py`).
- **2026-08-19:** share Markdown parse/render/escape primitives across patching, indexes and logs (`5e63d6a`; `src/okf_core/markdown_engine.py`), retiring the former private `_markdown_inline` helper.

The **2026-08-19 v0.5.0** release also included provenance, trust/lifecycle stamping and applying link suggestions. **v0.5.1**, released the same day, raised the accepted OKF declaration to `0.2`; the changelog distinguishes this compatibility gate from v0.5.0's already-shipped v0.2 write primitives (`CHANGELOG.md`; `src/okf_core/versions.py`).

### 2026-08-27–2026-08-28: graph reporting becomes a separate pipeline

Graph normalization work is visible on **2026-08-27** (`9063e90`, `7202a0d`; `src/okf_core/graph_model.py`). On **2026-08-28**, structural analysis (`d475dba`), deterministic rendering (`36b5c15`) and CLI orchestration (`e2835b9`) formed the graph-report pipeline (`src/okf_core/graph_analysis.py`, `src/okf_core/graph_report.py`, `src/okf_core/graph_report_run.py`).

Output-path hardening (`a89fdbb`, **2026-08-28**) and constructed-fixture integration tests (`cfe5dfa`, **2026-08-28**; `tests/test_graph_report_e2e.py`) followed. These remain **unreleased at the snapshot**, rather than being retroactively part of v0.5.1 (`CHANGELOG.md`). See [Graph reports](features--graph-reports).

### 2026-09-17–2026-10-24: make cache upgrades explicit, then repoint ownership

On **2026-09-17**, versioned cache classification/migration entered `src/okf_core/cache_db.py` (`bb6c5e3`), the plugin was routed through the new opener (`60cee24`), and `okf migrate-db` plus structured cache problems were exposed (`3a3cbc6`). The decision is `docs/decisions/0004-cache-schema-versioning.md` (`fbe1245`, **2026-09-17**), with follow-up error-path and documentation fixes through **2026-09-18**.

Also on **2026-09-17**, committed `log.md` heading/order validation was added (`ba0d29b`; `src/okf_core/validation.py`). On **2026-10-24**, self-references were repointed to `chewcorp` (`dc33750`, merged as `01d080b`). That last change establishes repository-reference chronology; it does not establish a new release or runtime architecture.

## The longest-standing features

These current files anchor features introduced in the first three days. “Later changes” means non-merge commits touching that exact path **after** its introduction, not function-level changes, rename-following history, effort, or a contributor score.

| Feature / current repo-root path | Introduced | Commit | Later changes |
| --- | --- | --- | ---: |
| Configuration, `src/okf_core/config.py` | 2026-06-19 | `8bb3336` | 23 |
| Concept paths, `src/okf_core/paths.py` | 2026-06-19 | `3a7d1e3` | 6 |
| Frontmatter documents, `src/okf_core/documents.py` | 2026-06-19 | `e1679d6` | 13 |
| Bundle manifests, `src/okf_core/manifest.py` | 2026-06-19 | `6cd9c64` | 30 |
| Validation, `src/okf_core/validation.py` | 2026-06-20 | `b651d9e` | 7 |
| Indexes, `src/okf_core/index.py` | 2026-06-21 | `46bb11c` | 43 |

Reproduction: `git log origin/main --no-merges --format='%h %cs %s' -- <path>`, count entries minus one, and inspect the oldest entry. Path age does not imply unchanged internals.

## Replaced approaches, not current promises

| Dated transition | Retired approach | Current replacement / evidence |
| --- | --- | --- |
| 2026-06-24, v0.2.0 | Regex-based index parsing | Markdown tokens; `CHANGELOG.md`, `src/okf_core/index.py` |
| 2026-08-10, `c06648f` | PyYAML composer spans for frontmatter mutation | `ruamel.yaml` canonical writes; `src/okf_core/patching.py`, `docs/decisions/0002-canonical-serialization-form.md` |
| 2026-08-11, `734189c` | Raw-source/code-span relocation for attribution | Restricted-label token scanning; `src/okf_core/attribution.py`, `docs/decisions/0003-attribution-footnote-label-charset.md` |
| 2026-08-18–2026-08-19, `1aad39e`, `5e63d6a` | Offset splicing and separate escaping helpers | Shared token parse/render engine; `src/okf_core/markdown_engine.py` |
| 2026-09-17, `bb6c5e3`, `60cee24` | Unstamped cache schema and column-probing repair on open | Version classification and explicit migration; `src/okf_core/cache_db.py`, `docs/decisions/0004-cache-schema-versioning.md` |

These are documented replacements, not a claim that every old API received a formal deprecation period. In particular, canonical edits preserve meaning rather than byte identity, and ordinary cache opens no longer upgrade an existing outdated database. See [Design decisions](background), [Safe editing](features--safe-editing), and [SQLite cache](systems--cache).

## Growth trajectory

Counts use tracked Python blobs at each tag, with the same physical-line rule as [By the numbers](by-the-numbers). Tags are the release anchors; the final row is the later `origin/main` snapshot.

| Snapshot | Date | Production Python files | Source lines | Test Python lines |
| --- | --- | ---: | ---: | ---: |
| v0.1.0 | 2026-06-22 | 8 | 1,488 | 2,254 |
| v0.2.0 | 2026-06-24 | 11 | 2,551 | 3,843 |
| v0.3.0 | 2026-06-25 | 13 | 3,210 | 5,232 |
| v0.4.0 | 2026-06-28 | 16 | 4,717 | 6,774 |
| v0.4.2 | 2026-07-11 | 17 | 5,114 | 7,337 |
| v0.5.0 | 2026-08-19 | 24 | 12,302 | 20,055 |
| v0.5.1 | 2026-08-19 | 24 | 12,302 | 20,101 |
| origin/main | 2026-10-24 | 29 | 15,610 | 25,641 |

`CHANGELOG.md` records a **2026-08-10 v0.5.0-alpha.1** release entry, but no corresponding tag exists in this clone's tag inventory; it is not silently treated as a measured tag snapshot. Repository size and activity describe this history, not software performance or individual productivity.
