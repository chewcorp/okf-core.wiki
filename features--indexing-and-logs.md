# Indexes and logs
Active contributors: Russell

`index.md` describes a directory's knowledge contents; `log.md` records dated changes. They are reserved documents rather than ordinary concepts, with structural parsing and generation in `src/okf_core/index.py` and `src/okf_core/logs.py`.

## Purpose

Keep navigation reproducible and record changes without making callers manage Markdown structure. Index generation is a pure library operation until a writer installs its result; log APIs offer separate planning and apply conveniences. Neither subsystem is diagnostic application logging (`src/okf_core/index.py`, `src/okf_core/logs.py`).

**Scope:** 2 source files, 7 focused test files; 2,231 source lines and 3,233 test lines, a **1.45 test/source line ratio**. Counts include physical comments/blanks and exclude CLI, validation, and shared-engine tests. Their `origin/main` source/test history contains **1 unique human committer**, Russell, after alias deduplication and exclusion of agents and GitHub's merge identity.

## Layout and abstractions

| Abstraction | Role |
| --- | --- |
| `GeneratedIndex` / `IndexProblem` in `src/okf_core/index.py` | Generated body plus explicit skipped-input/metadata problems |
| `ParsedIndex`, `IndexSection`, `IndexEntry` in `src/okf_core/index.py` | Heading-organized entries with title, link, optional description |
| `IndexParseProblem` in `src/okf_core/index.py` | Heading/line-aware malformed entry diagnostics |
| `ParsedLog`, `LogDateSection`, `LogEntry` in `src/okf_core/logs.py` | Optional title, ordered date sections, labeled or plain Markdown prose |
| `LogParseProblem` in `src/okf_core/logs.py` | Content the flat log model could not represent |
| `DocumentChangePlan` used by `src/okf_core/logs.py` | Read-only proposed log edit and concurrency baseline |

## Generating an index

`entries_for_directory` partitions a manifest into direct concepts and immediate child directories containing concepts at any depth. `concept_directories` includes the root and concept ancestors; recursive CLI generation uses this set rather than creating indexes for every empty directory (`src/okf_core/index.py`, `src/okf_core/cli.py`).

`generate_index` resolves paths, rejects out-of-scope entries with structured problems, and groups concepts by trimmed nonempty string `type`. Unknown valid types are accepted. Group keys sort deterministically; their headings use title case, and entries sort case-insensitively by title. Titles come from normalized frontmatter with file-stem fallback; descriptions are optional. Values such as `0` remain meaningful strings rather than disappearing as falsy values (`src/okf_core/index.py`; `tests/test_index.py`).

Child directories form a trailing `# Subdirectories` section with relative directory links ending in `/`. Each child's configurable metadata sidecar, default `_directory.yml`, can provide title and description. Missing/empty sidecars are tolerated; malformed YAML, non-mappings, non-string keys, and validation findings surface through `GeneratedIndex.problems`. Accepted metadata may still supply display values while reporting validation problems (`src/okf_core/index.py`; `tests/test_index_directory_metadata.py`).

Sidecar validation uses base/profile document rules. For directory metadata, underscore-prefixed system types bypass profile taxonomy, and concept-required/undocumented-field checks do not run. A supplied `describe_directory` callback fills a missing description and receives a resolved absolute path; it is an integration point, not a mandatory model service (`src/okf_core/index.py`, `src/okf_core/documents.py`).

Only the root index may receive version frontmatter through `render_index_document`. Explicit configured `okf_version` wins; otherwise a supported existing root declaration is preserved unless index `--force` drops it. Write safety is checked separately, so force does not authorize writing unsupported bundle versions (`src/okf_core/index.py`, `src/okf_core/cli.py`).

## Parsing and semantic drift

`parse_index` captures bullet entries under level-one headings, ignoring items before the first heading. Entry links must be first rendered content; malformed entries, nested title links, or trailing content outside a ` - description` suffix generate parse problems. Parsing and rendering use shared Markdown primitives rather than local escaping implementations (`src/okf_core/index.py`).

`diff_index` reparses the generated body and compares by **link**, independent of entry order. Missing links, obsolete entries, and changed heading/title/description yield warnings. Committed parse problems become unrecognized-content warnings. Duplicate links collapse to their last occurrence; this is content drift detection, not duplicate-entry hygiene (`src/okf_core/index.py`; `tests/test_index_drift.py`).

`validate_bundle` compares existing indexes against each directory's own regeneration and does not complain about missing indexes. Warning-only drift does not fail `okf validate`. Formatting-only differences that normalize to the same parsed representation do not imply drift; byte identity is not the contract (`src/okf_core/validation.py`, `src/okf_core/index.py`). See [Discovery and validation](features--discovery-and-validation).

## Log structure and conformance

`parse_log` partitions shared-engine tokens into top-level blocks, then dispatches an explicit preamble/valid-section/skipped-section state machine. An initial `# Title` is optional; `## YYYY-MM-DD` starts a date section; each bullet becomes a `LogEntry`, optionally extracting a leading `**Kind**: ` label. Loose-item continuation paragraphs fold into the same entry. Invalid date headings and unsupported blocks inside valid sections produce parse problems (`src/okf_core/logs.py`; `tests/test_logs.py`).

Parsing preserves section order. `render_log` serializes the supplied title/sections/entries without inserting, sorting, or deduplicating. `log_conformance_findings` separately requires valid calendar dates and strictly decreasing newest-first headings; duplicate dates fail. It does **not** promote every stray/nested/empty-entry parse problem into a conformance error (`src/okf_core/logs.py`).

An important tolerance boundary: ordinary preamble content and non-heading content under invalid date sections are ignored by parsing, so semantic preservation does not promise recovery of arbitrary surrounding Markdown. Writers refuse **reported** parse problems, not every byte absent from the model (`src/okf_core/logs.py`).

## Appending and recording moves

```mermaid
flowchart LR
    Input[Content or move identity] --> Read[Read and hash log once]
    Read --> Parse[Parse and reject reported problems]
    Parse --> Insert[Dedup move if needed and insert by date]
    Insert --> Render[Render proposed log]
    Render --> Plan[Document change plan]
    Plan --> Apply[Guarded apply]
```

`plan_log_append` accepts clean nonempty prose and an optional clean single-line kind. A synthetic parse/render check requires one flat, unambiguous entry: multiblock content and a disguised label prefix are rejected. The entry is prepended to its date section, creating one if needed; sections sort newest-first, and the default date is **UTC today**. Repeating general prose records it again, deliberately without deduplication (`src/okf_core/logs.py`; `tests/test_log_append.py`).

`plan_log_concept_move` instead records a fixed `Moved` entry such as:

```md
* **Moved**: [topics/old](topics/new.md "moved to")
```

The anchor is the former concept ID; the destination is the new bundle-relative Markdown path, which must already exist. This API records a move rather than executing one. It deduplicates identical moves across **all** date sections and returns an unchanged plan when old/new resolve to the same path (`src/okf_core/logs.py`; `tests/test_log_writing.py`).

Both planners can create a missing root log and derive proposed content from the same read as the hash baseline. `log_append` and `log_concept_move` also apply the plan. Hash/continued-absence checks protect against concurrent edits; they do not turn composed multi-file moves into atomic transactions (`src/okf_core/logs.py`). See [Safe editing](safe-editing/index.md).

## Modification points and key files

Change grouping, sidecar handling, or drift in `src/okf_core/index.py`; change log structure, entry representability, or insertion in `src/okf_core/logs.py`. Keep escaping and inline reconstruction in the [Markdown engine](systems--markdown-engine), not new format-specific string helpers.

| Key source/test paths | Focus |
| --- | --- |
| `src/okf_core/index.py` | Index models, directory selection, generation, metadata, drift |
| `src/okf_core/logs.py` | Log state machine, rendering, conformance, append/move planning |
| `tests/test_index.py`, `tests/test_index_directory_metadata.py` | Generation, parsing, sidecars |
| `tests/test_index_span.py`, `tests/test_index_drift.py` | Semantic spans, round trips, drift |
| `tests/test_logs.py` | Structural parsing/rendering |
| `tests/test_log_append.py`, `tests/test_log_writing.py` | UTC dates, insertion, dedup distinctions, concurrency, property tests |

Related: [CLI](features--cli), [Graphs and context](features--graphs-and-context), [Configuration](reference--configuration), [SQLite cache](systems--cache).
