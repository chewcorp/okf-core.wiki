# Discovery and validation
Active contributors: Russell

Discovery turns a configured directory into deterministic concept records; validation adds base-format, profile, attribution, index, and log checks. These are separate layers, so successfully parsing a file does not imply that it is a valid listing candidate (`src/okf_core/manifest.py`, `src/okf_core/listing.py`, `src/okf_core/validation.py`).

## Purpose

Use `scan_bundle` for a detailed inventory, `list_concepts` for task-specific seed selection, and `validate_bundle` for conformance findings. All operate locally and expose structured problems rather than using diagnostic logging as the primary library error channel (`src/okf_core/manifest.py`, `src/okf_core/listing.py`, `src/okf_core/validation.py`).

**Scope:** 4 source files and 4 same-domain test files: 1,188 source lines, 2,420 test lines, and a **2.04 test/source line ratio**, counting physical lines including blanks/comments. The source/test history on `origin/main` identifies **1 unique human committer**, Russell, after alias deduplication and exclusion of agents and GitHub's merge identity. Shared document/profile primitives and CLI integration tests are outside this count.

## Layout and key abstractions

| Abstraction | Contract |
| --- | --- |
| `ConceptManifestEntry` in `src/okf_core/manifest.py` | Concept ID, resolved path/root, mtime, byte size, SHA-256, frozen frontmatter, optional stable ID, content/body snapshot |
| `BundleManifest` in `src/okf_core/manifest.py` | Sorted concepts, structured `.problems`, separate `.cache_problems` |
| `ConceptListing` / `BundleListing` in `src/okf_core/listing.py` | Valid seed candidates, selected metadata, optional content/graph metrics, problems and orphans |
| `ValidationFinding` in `src/okf_core/documents.py` | Severity, message, optional field and line |
| `FootnoteOccurrence` in `src/okf_core/attribution.py` | Recognized label, body-relative line, reference/definition distinction |

## How discovery works

`scan_bundle` resolves the bundle root, expands configured include globs, applies excludes, deduplicates resolved file paths, and ignores reserved concept filenames. Resolved files outside the root are excluded. A missing/non-directory root yields an empty manifest. Per-file helpers report path, read, UTF-8 decode, or document-parse problems instead of discarding failures silently (`src/okf_core/manifest.py`).

The scanner parses YAML/frontmatter but does **not** enforce the mandatory nonempty string `type`. A parseable concept with missing `type` can therefore appear in the manifest and later fail listing or validation. The scan hashes the same bytes whose decoded content and body it stores; normal scanned entries reuse that snapshot rather than re-reading files. Nested metadata is frozen, and date values become ISO strings (`src/okf_core/manifest.py`; `tests/test_manifest.py`).

Stable IDs are an optional, bundle-level extension, not a substitute for path-derived concept IDs. With `stable_id_field` configured, missing/null/blank-string values generate `stable-id-missing`; other values are stringified and stripped. Duplicate IDs generate `stable-id-conflict` problems on every participating path while retaining the entries (`src/okf_core/manifest.py`). Configuration and identity details belong in [Configuration](reference--configuration).

`list_concepts` accepts a supplied manifest, otherwise uses graph concepts when a graph is supplied, otherwise scans. Missing, non-string, or blank types become `missing-type` problems and are excluded from candidates. Unknown nonempty types and producer-defined frontmatter remain valid. Title/description are normalized to inline text; configured `listing_fields` are promoted without removing complete frontmatter (`src/okf_core/listing.py`; `tests/test_listing.py`).

With `with_content=True`, listing includes the Markdown **body**, not YAML. Supplying a graph enables link counts, PageRank, and the orphan summary; absent a graph, metrics remain `None` and orphans empty. Counts describe graph links, not necessarily unique target concepts (`src/okf_core/listing.py`). See [Graphs and context](features--graphs-and-context) for graph algorithms.

```mermaid
flowchart TD
    Config[Bundle configuration] --> Scan[Scan and parse snapshots]
    Scan --> Listing[Valid seed listing]
    Scan --> Rules[Base or profile validation]
    Rules --> Attribution[Attribution join]
    Scan --> Index[Committed index drift]
    Config --> Logs[Existing log conformance]
    Attribution --> Findings[Path-keyed findings]
    Index --> Findings
    Logs --> Findings
```

## Base rules versus profiles

`validate_bundle` scans, converts manifest problems to error findings, selects the configured profile if any, then validates each entry's frozen frontmatter and scanned body. Base document validation requires only a nonempty string `type`; taxonomy and profile-required fields do not become mandatory globally (`src/okf_core/validation.py`, `src/okf_core/documents.py`).

Profile validation adds profile-wide and type-specific required fields additively. Requirements check presence, non-nullness, and nonblank strings rather than imposing a rich schema. Effective allowed types produce errors; a known-type list instead produces warnings for unfamiliar types. Undocumented metadata fields produce advisory warnings rather than deletion or rejection (`src/okf_core/documents.py`). See [Configuration](reference--configuration) for exact precedence and field lists.

## Attribution and line information

Attribution runs whether or not a profile is configured. Recognized footnote references **and definitions** must join exactly to a nonempty string `sources[].id`: unmatched occurrences are errors; declared IDs never cited are warnings (`src/okf_core/attribution.py`).

Recognition deliberately restricts labels to `[A-Za-z0-9-]+`, with a clean boundary after the closing bracket. Labels containing underscores or other characters are invisible to this checker; this is not a library-wide ban on source IDs. A source ID outside that charset can therefore be reported as unreferenced (`src/okf_core/attribution.py`).

Extraction walks CommonMark inline text tokens, recovering the specific `[^label](destination)` link shape where needed. Inline code, fenced/indented code, and **all image alt text** are excluded by token type/tree scope. Line numbers start at inline block maps and advance across breaks; they are **1-based body lines**, not whole-file lines including frontmatter. This is not the retired raw-position relocation algorithm (`src/okf_core/attribution.py`; `tests/test_attribution.py`). See [Markdown engine](systems--markdown-engine) for the broader parse/render architecture.

## Reserved-document checks and problem channels

Validation regenerates expectations for existing exact-name `index.md` files in the root/concept-bearing ancestor directories. It compares each directory's own entries and child directories, strips committed frontmatter, then checks semantic drift. Missing indexes are not findings; drift is warning-only. Every existing exact-name `log.md` under the root is checked, including directories without concepts, subject to excludes and containment. Invalid date headings, duplicate dates, or non-newest-first sections are errors; unrelated log parser problems are not all promoted to conformance errors (`src/okf_core/validation.py`, `src/okf_core/logs.py`).

Cache failures do not mean documents are invalid. `BundleManifest.cache_problems` is separate from manifest problems; `validate_bundle` does not turn it into conformance findings, and `BundleListing` itself has no cache-problem field. The CLI retains cache diagnostics from its manifest/graph acquisition for listing output (`src/okf_core/manifest.py`, `src/okf_core/validation.py`, `src/okf_core/listing.py`, `src/okf_core/cli.py`). See [SQLite cache](systems--cache).

## Modification and integration points

Change candidate selection in `src/okf_core/manifest.py`; change seed presentation in `src/okf_core/listing.py`; compose new bundle checks in `src/okf_core/validation.py`; change citation recognition in `src/okf_core/attribution.py`. Preserve deterministic sorting and explicit problem channels. Scan lifecycle/substitution hooks are documented under [Plugin hooks](systems--hooks).

| Key source/test paths | Coverage |
| --- | --- |
| `src/okf_core/manifest.py`, `tests/test_manifest.py` | Globs, snapshots, stable IDs, malformed documents |
| `src/okf_core/listing.py`, `tests/test_listing.py` | Type filtering, fields, graph/content enrichment |
| `src/okf_core/validation.py`, `tests/test_validation.py` | Profile composition and reserved-document checks |
| `src/okf_core/attribution.py`, `tests/test_attribution.py` | Source joins, line tracking, code/image boundaries |

Related: [CLI](features--cli), [Indexes and logs](features--indexing-and-logs), [Safe editing](safe-editing/index.md).
