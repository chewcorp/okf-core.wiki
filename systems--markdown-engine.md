# Markdown engine
Active contributors: Russell

The shared Markdown engine supplies token parsing, rendering, and literal-content builders beneath format-specific index, log, and editing code. Its preservation contract is semantic canonicalization, not original-source byte identity (`src/okf_core/markdown_engine.py`).

## Purpose

`src/okf_core/markdown_engine.py` centralizes decisions about Markdown escaping and reconstruction. New literal titles or destinations must not acquire a second escaping implementation in a caller. The index heading walk and the log date-section state machine remain separate because they describe different formats; they share the lower-level engine rather than one universal structural parser (`src/okf_core/index.py`, `src/okf_core/logs.py`).

The focused scope is **1 source file and 5 integration/property-test files**, with 263 source lines and 2,327 test lines: **8.85 test/source lines**. Tests counted are `tests/test_markdown_canonical_roundtrip.py`, `tests/test_index_span.py`, `tests/test_log_writing.py`, `tests/test_section_patching.py`, and `tests/test_link_rewrite_patching.py`. They also cover caller behavior, so this is not isolated engine coverage. Counts include comments and blank lines at the documented snapshot. Source-path `origin/main` history has **1 unique human committer**, excluding automation and deduplicating human aliases.

## Layout and abstractions

Everything lives in the flat production module `src/okf_core/markdown_engine.py`:

| Abstraction | Contract |
| --- | --- |
| `MARKDOWN` | One CommonMark parser with the built-in table rule enabled |
| `render_markdown_tokens(tokens, env=None)` | Canonical renderer for balanced document or fragment token sequences |
| `text_children(content)` | Literal text token, not parsed Markdown |
| `link_children(href, text, title=None)` | Link tokens with literal label text; destination is not automatically normalized |
| `parse_inline_children(text)` | Interpret input as Markdown source |
| `render_inline_children(children)` | Render inline tokens, removing the renderer's final newline |
| `render_span(children)` | Recover already-parsed spans while preserving embedded link formatting |
| `token_line(token)` | One-based source line, or `None` |

The parser uses `MarkdownIt("commonmark").enable("table")`. Rendering uses `mdformat.renderer.MDRenderer`, its registered `tables` extension from `mdformat-gfm`, and `wrap="keep"`; enabling table parsing alone would not supply the renderer's table rules (`src/okf_core/markdown_engine.py`).

## How it works

Choose the input boundary first. A user-supplied literal label belongs in `text_children` or `link_children`; existing Markdown such as `**bold**` belongs in `parse_inline_children`. Treating parsed formatting as a fresh literal string escapes its delimiters and changes its meaning. `render_span` specifically retains the original inner tokens of embedded links instead of flattening formatted labels (`src/okf_core/markdown_engine.py`).

The renderer owns escaping and destination presentation. The explicit shared exception is `_link_title_attr`: it pre-escapes title backslashes before mdformat handles quotation marks. Falsy titles are omitted. If destination normalization is required, the caller uses `MARKDOWN.normalizeLink`; `link_children` intentionally passes the supplied href through (`src/okf_core/markdown_engine.py`).

Document parsing may populate an environment with reference definitions. Pass that same mapping to `render_markdown_tokens` when rendering the document or its fragments; a fresh mapping is suitable only when there are no relevant references. This engine capability does **not** mean every editing API supports reference-style links: the link rewriter explicitly rejects a body containing reference definitions (`src/okf_core/markdown_engine.py`, `src/okf_core/patching.py`).

## Integration and preservation boundaries

Section and link editing parse the concept body, retain the frontmatter prefix separately, and render changed Markdown through the engine. A real edit may canonicalize the entire body, including otherwise untouched formatting. Section replacement compares canonical section bodies to recognize semantic no-ops; link rewriting returns original content when no match is found. Do not infer one universal no-op rule from the renderer itself (`src/okf_core/patching.py`).

Frontmatter is outside the engine. Delimiter splitting and PyYAML consumption belong to `src/okf_core/documents.py`; focused YAML mutation uses ruamel.yaml in `src/okf_core/patching.py`. Markdown canonicalization does not authorize converting YAML through Markdown tokens.

Index and log construction use shared token builders, while graph suggestions and graph-report text also reuse literal rendering (`src/okf_core/index.py`, `src/okf_core/logs.py`, `src/okf_core/graph.py`, `src/okf_core/graph_report.py`).

## Modification points

Change escaping or token reconstruction in `src/okf_core/markdown_engine.py`, then check both literal-value round trips and parse/render idempotence. The Hypothesis tests compare recovered destination values after parser normalization, not incidental quote or bracket choices (`tests/test_markdown_canonical_roundtrip.py`). Keep format-specific section selection in its owning caller. File-installation and concurrency mechanics belong in [Safe editing](features--safe-editing).

## Key source files

| File | Role |
| --- | --- |
| `src/okf_core/markdown_engine.py` | Shared parser, renderer, builders |
| `src/okf_core/patching.py` | Body edits and YAML boundary |
| `src/okf_core/index.py` | Index structural parser and writer |
| `src/okf_core/logs.py` | Log structural parser and writer |
| `tests/test_markdown_canonical_roundtrip.py` | Semantic round-trip properties |

## Related

- [Indexes and logs](features--indexing-and-logs)
- [Bundles and concepts](primitives--bundles-and-concepts)
- [Design decisions](background)
