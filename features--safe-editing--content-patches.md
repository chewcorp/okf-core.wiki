# Content patches
Active contributors: Russell

Format-aware planners turn section, link and frontmatter requests into ordinary document-change plans. A real change can canonicalize an entire Markdown body or YAML block; preserving untargeted meaning is not preserving source bytes.

## Purpose and abstractions

Use `src/okf_core/patching.py` instead of ad-hoc Markdown splices or YAML dumps when editing a bundle document. All planners inherit the [safe-editing envelope](features--safe-editing), including same-read proposal construction, compatibility checks and stale-content conflicts.

| Planner in `src/okf_core/patching.py` | Intended change |
| --- | --- |
| `plan_markdown_section_patch` | Replace a section's full body, or add the section |
| `plan_markdown_section_append` | Add content after a section's existing body |
| `plan_markdown_link_rewrite` | Change parsed link destinations |
| `plan_frontmatter_merge` | Shallowly replace/add top-level YAML fields |

Each returns a plan, not a write result. Inspect `proposed_content`/`changed`, then call `apply_document_change` from `src/okf_core/change_envelope.py`. Shared fields are cataloged in [Change plans](primitives--change-plans) and [Data models](reference--data-models).

## Replacing a section

`plan_markdown_section_patch(bundle, path, heading, body, *, level=1)` identifies a heading by **exact, case-sensitive parsed inline source content and level**. For example, `A *topic*` is not the same identity as `A topic`; this is not a rendered-text search. ATX and Setext headings are located through parser tokens; fenced-code heading lookalikes are not headings. Multiple matching headings are an error; same-name headings at another level are distinct. See `src/okf_core/patching.py` (lines 1208–1326) and `tests/test_section_patching.py` (lines 74–251).

The section runs from after the matched heading to the next heading of the same or higher level, or document end. Replacement therefore includes deeper subsections. An absent section is appended. The heading must be nonempty, single-line, have no surrounding whitespace and round-trip unambiguously as ATX; `level` must be an integer 1–6, not a boolean. A replacement body containing a heading at or above that level is rejected because it would become a section boundary on reparse. Deeper headings are allowed. See `src/okf_core/patching.py` (lines 1509–1553).

Before changing an existing section, the planner compares the canonical render of its old body with the requested body's canonical render. Equality returns the original complete content, avoiding formatting-only churn. Otherwise it renders the whole Markdown body: Setext becomes ATX, spacing/list markers/tables and body line endings converge to the canonical form. The original frontmatter prefix is kept outside that rendering. See `tests/test_section_patching.py` (lines 253–308) and [Markdown engine](systems--markdown-engine).

## Appending without replacing

`plan_markdown_section_append` in `src/okf_core/patching.py` (lines 262–317,1394–1506) retains the section's existing content and appends new parsed blocks. It creates an absent heading only when there is content to append.

- `lines` must be a sequence of strings, not a bare string/bytes. Elements are combined with `"".join(...)`, so callers must supply separators/newlines where needed.
- Each element is checked for headings at or above the target level.
- Deduplication compares the **set of distinct normalized link hrefs** in an element with hrefs already present anywhere in the section, including newly retained elements. An element with one distinct href already seen is skipped; zero or multiple distinct hrefs are not deduplicated. The implementation counts distinct targets, not link occurrences.
- All-deduplicated or empty input returns unchanged content. Retained text that collectively parses to no content, such as only whitespace, is a planning error.
- If new content parses as exactly one top-level bullet list and the section ends in a top-level bullet list, its items are merged into that list. Multiple lists, trailing prose or non-list blocks take the general append path.

These boundaries are exercised by `tests/test_section_patching.py` (lines 461–841). `plan_link_suggestions_apply` in `src/okf_core/graph.py` (lines 822–888) groups selected suggestions by source file and uses this operation, normally under `## See also`. Selection and suggestion generation belong in [Search and linking](features--search-and-linking), not this formatter.

## Rewriting destinations

`LinkRewrite(old_target, new_target)` in `src/okf_core/patching.py` describes an href mapping. `plan_markdown_link_rewrite` validates the sequence and rejects duplicate old targets after the Markdown parser's own link normalization. Both old and new destinations are normalized, covering percent encoding, spaces and non-ASCII values consistently.

The rewriter mutates actual `link_open` tokens across the body, including links in tables, lists and blockquotes. Images, escaped link lookalikes, code and frontmatter values are not link targets for this operation. Link text and titles survive semantically, but their quoting/escaping can change under canonical rendering. Any parsed reference definitions in the document cause a nonempty rewrite request to fail, **even if unrelated to the requested href**. An empty rewrite list returns the original content before parsing. See `src/okf_core/patching.py` (lines 328–480), `tests/test_link_rewrite_patching.py` and `tests/test_markdown_canonical_roundtrip.py`.

No matching href returns original content. There is a narrower current no-op caveat: matching `old_target` and `new_target` that normalize to the same href still marks the transformation as touched and renders the body. A noncanonical document may therefore change formatting; the rewriter does not implement a separate “matched but already equal” semantic short-circuit. See the href assignment and `changed = True` in `src/okf_core/patching.py` (lines 468–480).

`link_target_for_new_location` in `src/okf_core/patching.py` (lines 483–515) recalculates a moved target's path while retaining query, fragment and bundle-root-anchored `/...` versus relative style. Relative paths use the referring document's directory; generated paths use POSIX separators and percent encoding. [Moves and repair](features--safe-editing--moves-and-repair) chooses the correct referring location.

## Frontmatter mutation

`plan_frontmatter_merge` in `src/okf_core/patching.py` (lines 518–553,1556–1871) performs a **shallow** merge: a supplied nested mapping replaces the existing mapping, rather than recursively merging it. Missing keys append in update order. No deletion sentinel exists; `None` writes YAML null.

The flow is validate request → parse with `parse_concept_document` from `src/okf_core/documents.py` → load raw YAML with a fresh ruamel round-trip instance → compare/update keys → clear collection flow-style hints → dump → reparse the proposal. The ordinary document parser rejects duplicate keys; the final check verifies parseable mapping frontmatter, not full taxonomy/profile conformance.

Accepted requested values are exact builtin `str`, `bool`, `int`, finite `float`, `None`, date/datetime, and recursively plain lists/string-keyed dicts. Tuples, custom mapping subclasses, nonfinite floats, shared/cyclic requested containers and non-string nested keys are rejected. These mutation restrictions do not redefine what all OKF consumers may read. See `tests/test_frontmatter_patching.py` (lines 457–511).

Semantic equality is type-aware: `true` differs from `1`, and a YAML date differs from a quoted date string. Dict key order does not affect equality; list order does. If all values match, the original content survives intact. Empty updates even bypass target-frontmatter parsing. Otherwise, the whole YAML block converges to block style/LF; preserved keys retain order and attached comments, but targeted-value presentation is not guaranteed. The Markdown body is not re-rendered by this operation.

The alias guard rejects changes to a top-level field whose composed value node is shared with another top-level field, whether anchor-defining or aliasing. Equal-value requests skip that mutation. Untargeted aliases can survive; do not generalize this implementation into universal nested-alias mutation support. See `src/okf_core/patching.py` (lines 1796–1812) and `tests/test_frontmatter_patching.py` (lines 429–454).

## Integration and modification entry points

Change section boundaries/deduplication in patching's section helpers; change Markdown parse/render/escaping only in `src/okf_core/markdown_engine.py`. Change YAML convergence deliberately under `docs/decisions/0002-canonical-serialization-form.md`, not by restoring the retired byte-splice engine. Preserve single-read tests and semantic round-trip/idempotency properties.

| Key source file | Why read it |
| --- | --- |
| `src/okf_core/patching.py` | All transformations and request validators |
| `src/okf_core/markdown_engine.py` | Shared parser/renderer authority |
| `src/okf_core/documents.py` | Frontmatter split, ordinary parsing and duplicate-key handling |
| `src/okf_core/graph.py` | Suggestion-to-section integration |
| `tests/test_markdown_canonical_roundtrip.py` | Generated-input link/section fixed-point checks |
| `tests/test_frontmatter_patching.py` | Type distinctions, canonicalization, aliases and dump-failure isolation |

Related: [Provenance and lifecycle](features--safe-editing--provenance-and-lifecycle), [Safe editing](features--safe-editing).
