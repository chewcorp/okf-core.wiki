# Search and linking
Active contributors: Russell

Lexical search finds candidate concepts through an optional SQLite FTS5 overlay. Title-mention discovery builds on that infrastructure to propose explicit links, while selection and plan/apply APIs keep discovery separate from document mutation.

## Purpose

`search_concepts` in `src/okf_core/search.py` answers text queries over one configured bundle. `find_unlinked_mentions` in `src/okf_core/graph.py` discovers source/target pairs where a target title's terms occur in another concept's visible prose without an existing internal link to that target. Neither feature calls a model service or performs semantic/vector search.

The scoped implementation comprises two source files, **1,177 physical lines**, plus three focused test files, **920 lines**, giving a **0.78 test/source line ratio**. Counts include comments/blanks at `origin/main` commit `01d080bf27d7155ad52f75543821ccc6c1474942`; the whole shared `graph.py` is counted, so these totals overlap [graphs and context](features--graphs-and-context). Scoped source/test Git author history yields **one unique human**, after deduplicating Russell's aliases and excluding agents and bots. Shared cache and CLI tests are additional, not included in that denominator.

## Layout and key abstractions

| Abstraction | Contract |
| --- | --- |
| `SearchConfigError`, `src/okf_core/search.py` | Unavailable/unsupported cache configuration or search infrastructure; not an empty successful match set. |
| `SearchResult` / `BundleSearchResults`, `src/okf_core/search.py` | Concept identity/path, title, description, score/snippets, plus refresh/listing problems. |
| `LinkSuggestion` / `UnlinkedMentionsResult`, `src/okf_core/graph.py` | Candidate pair, paths, target title and matched snippet, with graph-shaped problems. |
| `SuggestionSelection`, `src/okf_core/graph.py` | Explicit selected suggestions and unmatched requested pairs. |
| `LinkSuggestionApplyPreparation` / `LinkSuggestionApplyResult`, `src/okf_core/graph.py` | Per-source document plans, then changed file paths and supplied suggestions. |

Database schema classification, migrations and connection ownership are documented in [SQLite cache](systems--cache). The editing envelope's concurrency, path, version and canonicalization rules belong to [safe editing](safe-editing/index.md).

## Cache requirements and refresh

Unlike ordinary graph/context reads, search and mention discovery require bundle-level `okf_cache_dir`. They open the cache before scanning; missing configuration, unusable files, unsupported schema versions or absent FTS5 support can raise `SearchConfigError`. Existing outdated databases are not silently migrated: follow the explicit `okf migrate-db` instruction (`src/okf_core/search.py`).

The default `refresh=True` scans the bundle and creates a content-bearing listing. Search can reuse an explicitly supplied manifest. The derived persistent FTS index is then created/refreshed inside a write transaction: current listing rows replace prior entries and obsolete IDs are removed. Refresh/listing problems remain available even when the query produces no results (`src/okf_core/search.py`).

With `refresh=False`, exposed as `--no-refresh` on the corresponding CLI workflows, no scan or persistent FTS rebuild occurs. Existing indexed rows are used as-is, potentially stale; a never-built index returns zero matches. **This is not a universal zero-write mode:** opening a missing base cache still initializes its current schema. `tests/test_search.py` explicitly checks that the base `concepts` table exists while `concept_fts` does not after such a no-refresh call.

## Lexical matching

`_build_fts_query` in `src/okf_core/search.py` extracts Unicode word terms, quotes them, and joins them with `AND`. User punctuation is not passed through as arbitrary FTS operator syntax. All extracted terms must match, but the query is not an exact phrase or a guarantee of original token order.

Search indexes title, description, flattened listing fields and raw Markdown body using SQLite's `unicode61` tokenizer. Nested mapping keys/values and collection values are flattened deterministically; concept ID and stored relative path are unindexed metadata. Results sort by ascending SQLite BM25 rank, then concept ID, and default to at most **10** entries. The score is the raw BM25 result, not confidence or a calibrated similarity percentage (`src/okf_core/search.py`).

Negative limits raise `ValueError`. A zero limit, punctuation-only query or absent index yields an empty result; refresh can still have occurred first. Snippets mark matches with `[` and `]`. `tests/test_search.py` covers field/body matching, changed/deleted documents, stale reads, infrastructure errors and stable ties.

## Title-mention discovery

```mermaid
flowchart LR
    Index["Indexed concept IDs and titles"] --> Read["Read current concept bodies"]
    Read --> Prose["Visible prose and existing linked pairs"]
    Prose --> Match["Temporary body-only FTS"]
    Match --> Select["Select requested pairs"]
    Select --> Plan["Plan one section edit per source"]
    Plan --> Apply["Apply document changes"]
```

Mention discovery uses the persistent index to identify concepts/titles, but reads those concepts' current files to collect visible prose and already-linked pairs. Even no-refresh discovery can therefore read files; its stale index controls membership and target titles, not a frozen prose snapshot. Read, decode and parse failures are reported only for indexed concepts encountered in that pass (`src/okf_core/graph.py`).

Matching uses a temporary, body-only FTS table. Titles, frontmatter, code blocks, inline code, images and destination metadata are excluded from the prose being searched. Displayed text of a Markdown link remains eligible, including text linking to an external website. Excluded inline code/images leave separators so adjacent text is not accidentally fused into a new token (`tests/test_unlinked_mentions.py`).

Each nonempty target title becomes the same AND-of-terms query used by search, not an exact literal-title substring test. Self-matches and already-linked directed source/target pairs are suppressed. Existing pairs come from parsed body links, not frontmatter links. Results are unique per pair and sort by source then target ID; `matched_text` is a snippet, not an edit position (`src/okf_core/graph.py`).

## Selecting and applying links

`select_link_suggestions` in `src/okf_core/graph.py` accepts requested `(source, target)` IDs. `pairs=None` selects every discovered suggestion; an empty sequence selects none. Repeated requested pairs are processed once, explicit pair order is retained, and unknown pairs appear in `unmatched_pairs`. Library callers must decide whether unmatched requests should block their operation.

`plan_link_suggestions_apply` in `src/okf_core/graph.py` is read-only. It groups suggestions by source file and plans one section append per file, sorting bullets by source/target IDs. Defaults are heading **See also**, level **2**. It appends Markdown bullets rather than rewriting the prose occurrence inline.

`link_suggestion_href` in `src/okf_core/graph.py` computes percent-encoded, POSIX-style relative destinations. Link labels are rendered using shared engine primitives from `src/okf_core/markdown_engine.py`, including literal-title escaping. Existing section targets suppress duplicate bullets; focused repeat-apply and property-based label round-trip tests live in `tests/test_link_suggestion_apply.py`.

`apply_link_suggestions` in `src/okf_core/graph.py` plans first, then applies each file's document change. `updated_files` includes only changed files; `applied_suggestions` is the sorted supplied set, not a count of newly inserted bullets. Per-file guards do not imply an atomic multi-file transaction or full rollback. A genuine edit can canonicalize document serialization; inspect plans and the [safe-editing contract](safe-editing/index.md) before automated application.

## Integration and modification points

Change lexical query construction or indexed content in `search.py`, checking stale/no-index behavior alongside positive matches. Change mention exclusions and pair suppression in `graph.py`, checking code, images, link destinations and displayed labels separately. Extend application through existing section planners instead of introducing a second writer or Markdown escaping implementation.

| Key source file | Responsibility |
| --- | --- |
| `src/okf_core/search.py` | Cache-backed lexical query and refresh pipeline. |
| `src/okf_core/graph.py` | Mention discovery, selection and section-append coordination. |
| `tests/test_search.py` | Refresh, query, limit and error behavior. |
| `tests/test_unlinked_mentions.py` | Prose eligibility and pair suppression. |
| `tests/test_link_suggestion_apply.py` | Selection, grouping, idempotence and rendering. |

Related: [context assembly](features--graphs-and-context), [Markdown engine](systems--markdown-engine), [CLI](features--cli).
