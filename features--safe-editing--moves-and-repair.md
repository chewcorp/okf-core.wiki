# Moves and repair
Active contributors: Russell

Concept relocation coordinates link rewrites, a physical move and existing-directory index refreshes. Repair handles already-broken concept links through an optional resolver hook; neither operation is a multi-file transaction or a universal recovery mechanism.

## Purpose and scope

`plan_move_concept` / `move_concept` in `src/okf_core/moves.py` prevent a deliberate move from leaving known referring concept links stale. `plan_graph_repair` / `repair_graph` in `src/okf_core/repair.py` address links whose old concept target is already gone.

These two source modules contain **545 physical lines**; `tests/test_moves.py` and `tests/test_repair.py` contain **1,005**, a **1.84 test/source line ratio**. Source-and-test history on `origin/main` has **1 unique human committer**, deduplicating Russell's aliases and excluding automated identities; the two source modules alone have no human-attributed commits. See [Safe editing](features--safe-editing) for the whole subsystem's scope and filesystem guarantees.

## Planning a concept move

`MovePreparation` in `src/okf_core/moves.py` contains a `file_move_plan` and per-path `link_rewrite_plans`. Relative source/destination arguments are bundle-root-relative; `path_to_concept_id` in `src/okf_core/paths.py` validates concept shape, containment and reserved filenames. The original argument is not prematurely resolved before the lower-level symlink checks. See `src/okf_core/moves.py` (lines 57–175,284–303).

A same-location plan skips graph/link work. Otherwise planning scans the bundle, builds a graph and rejects `path-error`, `read-error`, `decode-error` or `parse-error` problems, because backlink completeness cannot be trusted. Stable-ID-only annotations do not block relocation. This distinction comes from `SCAN_FAILURE_KINDS` in `src/okf_core/graph.py` (lines 119–126).

The planner gathers:

- Resolved inbound concept links to the source.
- Self-links inside the moving file, calculated relative to its **destination** location.
- Resolved outbound links from the moving file to other concepts, recalculated from that destination.

Each referring file gets one destination-rewrite plan; repeated hrefs collapse to one requested rewrite but all their occurrences are changed. Rewritten hrefs retain relative versus root-anchored style, query and fragment. Planning failures from different referring files are collected and reported together before apply begins. See `src/okf_core/moves.py` (lines 110–172), [Content patches](features--safe-editing--content-patches) and `tests/test_moves.py`.

“All links” here means the configured graph's resolved concept links. Graph extraction ignores images, external URLs, fragment-only links and non-Markdown destinations; reserved index/log documents are ordinarily not concept graph nodes. Existing broken outbound links are not returned by the resolved `links_from` query and are not automatically rebased. This is not a repository-wide text replacement or a scan of arbitrary excluded files. See `src/okf_core/graph.py` (lines 167–221,310–319,616–669).

## Apply order and physical move

```mermaid
flowchart TD
    A["Plan source/destination and graph-derived rewrites"] --> B["Apply each referring-file plan"]
    B --> C["Re-plan source hash after possible self/outbound edits"]
    C --> D["Create missing destination directories"]
    D --> E["os.link source to destination"]
    E --> F["Unlink original source"]
    F --> G["Rescan and refresh existing source/destination directory indexes"]
    G --> H["Return MoveResult"]
    H -. "separate caller action" .-> I["Optionally record move in root log.md"]
```

`move_concept` applies rewrites first, then re-plans the physical move so a rewritten source's hash is current. It does **not** simply apply the original preparation's move plan. After relocation it regenerates only existing `index.md` files in the source/destination parent directories, sorted and deduplicated. It does not create indexes, refresh every ancestor index or run profile/taxonomy validation as part of this refresh. Index changes use ordinary document plans. See `src/okf_core/moves.py` (lines 179–281).

`apply_file_move` in `src/okf_core/change_envelope.py` (lines 386–468) checks source hash, destination absence, bundle write safety and destination-parent resolution. Missing destination directories are created, with parent-location checks before/after creation. `os.link` creates the destination without replacing a concurrently appearing entry; only then is the source unlinked. This requires hard-link support and the same filesystem.

This is not an atomic rename: both paths briefly exist. If source unlink fails, both paths remain and `DocumentChangeApplyError` explains manual cleanup. If directory creation succeeds but a later step fails, directories can remain. Source hashing and path checks are optimistic, not locks against mutation in every subsequent race window.

## Partial progress and retry boundaries

`MoveResult` in `src/okf_core/moves.py` reports `source_path`, `dest_path`, `moved`, sorted `updated_files` and `regenerated_indexes` **only on success**. Exceptions do not return a structured ledger of already-completed steps.

| Failure phase | State that can remain |
| --- | --- |
| Rewrite apply | Earlier files already point to the future destination; source has not physically moved |
| Physical link/unlink | Rewrites already stand; source only, or both source/destination after unlink failure |
| Index refresh | Concept already relocated; some indexes refreshed, others stale or concurrently edited |
| Separate log write | Relocation/index work stands without the new log entry |

Evidence: `tests/test_moves.py` (lines 334–379,592–648) and the hard-link/unlink implementation in `src/okf_core/change_envelope.py`.

Do not read the broad resume claim in the `move_concept` docstring as guaranteed recovery at every phase. A tested partial application of simple inbound rewrites can be retried while the source still exists. But once relocation succeeds, repeating the original `(source, dest)` call fails because the source is missing, or the destination exists after a partial physical move. Rewritten self/outbound links in a still-unmoved source can also be interpreted from the old directory on a new graph scan; there is no persisted resume journal tracking their intended coordinate frame.

After a failure, inspect both paths and document changes before retrying. Repair any remaining indexes separately; do not expect automatic rollback or an original move invocation to resume post-move maintenance. Graph discovery and file plans are not one bundle-wide snapshot either: concurrent new links or new files are not protected by a graph-wide epoch check.

## Logging is a separate integration

`plan_log_concept_move` / `log_concept_move` in `src/okf_core/logs.py` (lines 1095–1185) record an old concept ID and an **already-existing** new concept path in root `log.md`. Neither `move_concept` nor its CLI adapter automatically invokes them (`src/okf_core/cli.py` (lines 1141–1168)).

The log planner validates the new path, deduplicates the same `(old, new)` across all date sections, and uses same-read planning with `allow_missing=True`. It refuses an existing log with parse problems rather than re-rendering away unrepresented content. Call it after a successful move if that record is wanted; it is another separately guarded write, not part of move atomicity. See [Indexes and logs](features--indexing-and-logs).

## Repair resolution and current limitations

`RepairPreparation` in `src/okf_core/repair.py` contains per-file rewrite plans plus resolved/unresolved link occurrences. Planning first applies the same scan-failure completeness check, then calls `okf_fetch_moved_concept_path` from `src/okf_core/hooks.py` once per distinct dead concept ID. It is a first-result hook returning `Path | None`.

A relative answer is bundle-root-relative. The normalized path must be a valid contained concept path and an existing file; it is not a full content/conformance check. Href rebuilding preserves style/query/fragment. Per-file rewrite planning failures become unresolved entries for **every affected occurrence in that file**, allowing other files to proceed. See `src/okf_core/repair.py` (lines 53–219) and `tests/test_repair.py`.

| Unresolved reason | Meaning |
| --- | --- |
| `not-concept-shaped` | Graph link has no usable dead concept ID |
| `no-plugin-registered` | No moved-path hook implementation |
| `unresolved` | An implementation exists but returned no path |
| `invalid-resolved-path: ...` | Invalid/outside/missing answer or unrepresentable anchored path |
| `planning-failed: ...` | The referring document cannot be rewritten, including unrelated reference definitions |

The default hook manager registers only the optional SQLite cache plugin; that plugin does **not** implement moved-path lookup. There is no automatic log-based resolver, stable-ID relocation lookup or plugin entry-point discovery here. `tests/test_repair.py` (lines 45–55) injects a resolving plugin by wrapping manager creation; merely implementing the hook on an unregistered object does nothing. See `src/okf_core/hooks.py` (lines 217–238) and `src/okf_core/cache.py`.

`repair_graph` applies plans sequentially and raises on apply conflicts/errors; earlier successful files remain changed. A normal repeat finds repaired links no longer broken, but there is no all-or-nothing result or fresh validation of every resolver target at installation time. Unresolved links are reported, not necessarily an operation failure; CLI unresolved results do not themselves force failure (`src/okf_core/cli.py` (lines 1790–1838)). Graph planning may write cache state even without changing concepts, as explained in [Safe editing](features--safe-editing).

## Modification entry points and key source files

| Source | Modify here for |
| --- | --- |
| `src/okf_core/moves.py` | Rewrite selection, ordering and affected-index refresh |
| `src/okf_core/repair.py` | Resolver validation, occurrence accounting and unresolved reasons |
| `src/okf_core/change_envelope.py` | Hard-link/no-clobber primitive and conflict checks |
| `src/okf_core/graph.py` | Which parsed links count as concept edges |
| `src/okf_core/logs.py`, `src/okf_core/hooks.py` | Explicit move records and optional resolution integration |
| `tests/test_moves.py`, `tests/test_repair.py` | Partial progress, containment, rebasing and resolver boundaries |

Related: [Markdown engine](systems--markdown-engine), [Change plans](primitives--change-plans), [Data models](reference--data-models), [Search and linking](features--search-and-linking).
