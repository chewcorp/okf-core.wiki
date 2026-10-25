# Safe editing
Active contributors: Russell

okf-core separates proposing a change from installing it, with inspectable content, SHA-256 baselines and bundle write gates. These are optimistic, primarily single-file safeguards, not a locked or rollback-capable bundle transaction.

## Purpose

Use this subsystem when changing existing knowledge documents, recording provenance, relocating concepts or repairing their links. Start here for the filesystem contract, then follow:

1. [Content patches](features--safe-editing--content-patches): sections, appends, link destinations and YAML merges.
2. [Provenance and lifecycle](features--safe-editing--provenance-and-lifecycle): source identities, generation, verification and lifecycle fields.
3. [Moves and repair](features--safe-editing--moves-and-repair): graph-driven coordination and partial-progress recovery.

`src/okf_core/change_envelope.py` owns the content-independent machinery; `src/okf_core/patching.py` re-exports it and adds format-aware planners. [Change plans](primitives--change-plans) describes their common data shapes; this page describes execution.

## Layout and abstractions

| Layer | Responsibility |
| --- | --- |
| `src/okf_core/write_safety.py` | Root `index.md` compatibility preconditions |
| `src/okf_core/change_envelope.py` | Document replacements, file relocation and concurrency checks |
| `src/okf_core/patching.py` | Markdown/YAML transformations and metadata convenience wrappers |
| `src/okf_core/moves.py`, `src/okf_core/repair.py` | Multi-file orchestration using those primitives |

At `origin/main` commit `01d080bf27d7155ad52f75543821ccc6c1474942`, these **5 source files contain 3,256 physical lines**. Ten focused test files contain **5,676 lines**, a **1.74 test/source line ratio**; comments and blank lines are included. The test scope is the nine files named in the source table below plus `tests/test_markdown_canonical_roundtrip.py`; integration tests for CLI, logs and graph suggestions are additional. Source-path Git history has **1 unique human committer**, after merging Russell's name/email aliases and excluding automated identities. These are scope counts, not coverage measurements.

## Planning from the same read

`plan_document_change` in `src/okf_core/change_envelope.py` accepts a complete replacement string. For a transformation derived from existing content, use `plan_document_change_from_reader` from that same file: its callback receives `(resolved_path, original_content)` from the exact byte read used to establish the baseline.

Do not read a document, calculate an edit, then call the complete-replacement planner to read it again. An intervening edit could become the *second* read's accepted baseline while the proposal still reflects the first, allowing a later hash check to pass despite lost content. Format-specific planners use the shared callback machinery, directly or through its private implementation. Non-string proposals and unencodable UTF-8 raise structured planning errors. See `src/okf_core/change_envelope.py` (lines 162–234,471–509) and single-read assertions in `tests/test_section_patching.py`, `tests/test_frontmatter_patching.py`, `tests/test_source_upsert.py` and `tests/test_stamping.py`.

```mermaid
flowchart TD
    A["Resolve target and check bundle write safety"] --> B["Read original bytes once"]
    B --> C["Build proposal from that read"]
    C --> D["Inspect contents, hashes and changed"]
    D --> E["Apply: check bundle root, safety and current baseline"]
    E --> F{"Changed?"}
    F -- No --> G["Return unchanged result"]
    F -- Yes --> H["Write and fsync same-directory temporary file"]
    H --> I["Recheck target hash or continued absence"]
    I --> J["Install using os.replace"]
```

`DocumentChangePlan` in `src/okf_core/change_envelope.py` stores `bundle_root`, `path`, both content strings, both SHA-256 hashes and `original_exists`. Its `changed` property compares hashes, not document semantics or existence. Consequently, an absent target proposed as `""` is unchanged and is **not created**. `allow_missing=True` still requires an existing parent directory. See `tests/test_patching.py` (lines 415–497).

`DocumentChangeResult` in `src/okf_core/change_envelope.py` reports `path`, `original_sha256`, `resulting_sha256` and `changed`. `FileMovePlan` in that file stores `bundle_root`, `source_path`, `dest_path` and `source_sha256`; `noop` means the resolved paths are equal. `FileMoveResult` reports both paths and `moved`. The [move flow](features--safe-editing--moves-and-repair) explains their distinct installation primitive.

## Containment and compatibility

Relative targets are bundle-root-relative. Planning rejects a symlink supplied as the target itself, resolves ancestors, then requires the resulting path to remain inside the resolved bundle root. This is not a blanket ban on every pre-existing symlink ancestor: an ancestor resolving inside the bundle can be normalized into the plan. Apply verifies the plan belongs to the current resolved root and rejects targets or ancestors whose resolved location has changed, including a missing target under a swapped symlink ancestor. See `src/okf_core/change_envelope.py` (lines 512–585,617–720) and `tests/test_patching.py`.

`check_bundle_write_safety` in `src/okf_core/write_safety.py` reads a root `index.md` when it is a file. An absent/non-file index or missing declaration does not itself block writes; unreadable UTF-8, malformed frontmatter, a non-string declaration, invalid version syntax or a newer version does. `validate_supported_okf_version` in `src/okf_core/versions.py` accepts valid `major.minor` values at or below `(0, 2)`. The envelope repeats the safety check during apply, including before a no-op return. It does not offer a force bypass.

**Read/write split:** ordinary scanning, listing and graph building can consume a bundle declaring a future format best-effort. That does not authorize editing it. Root-declaration checks happen when constructing/applying write plans; even a read-only preview of a proposed write can therefore refuse. A graph inspection with no planned rewrites is not necessarily a write-gate invocation. Configuration's own supported-version validation is a separate concern. Evidence: `tests/test_cli.py` future-version scan/list/graph tests and index-force refusal; `tests/test_patching.py` (lines 344–358).

## Apply guarantees and limits

`apply_document_change` in `src/okf_core/change_envelope.py` checks current regular-file bytes and mode before proceeding. For a changed plan it verifies the proposal's hash, writes a `.okf-*.tmp` file in the target directory, handles partial writes, calls `fsync`, closes it, and sets the original permission mode, or `0644` for a new file. It rechecks the baseline, then installs with `os.replace`; failures attempt temporary-file cleanup. Supported local filesystems provide atomic **replacement of that one pathname**, not atomic multi-file visibility.

The implementation has **no filesystem lock**, no compare-and-swap replacement, no rollback journal and no directory `fsync`. There remains a check-to-install interval: even the missing-target path uses check-then-`os.replace`, not an atomic exclusive-create primitive. Do not equate its concurrent-create checks with the stronger no-clobber hard-link primitive used for moves. Mode preservation is not a promise to preserve ownership, ACLs, timestamps or every inode attribute. See `src/okf_core/change_envelope.py` (lines 240–318,723–755).

No-op apply still validates the root, safety and baseline, so a stale no-op can conflict. Low-level planning does not install documents; higher-level graph planners can open/populate a configured cache through `src/okf_core/hooks.py` and `src/okf_core/cache.py`. Thus “dry run” means no intended knowledge-document mutation, **not universally zero filesystem writes**. See [Cache](systems--cache).

## Failure channels

All envelope exceptions below derive from `DocumentChangeError` and carry a `path` (`src/okf_core/change_envelope.py` (lines 30–72)).

| Exception | Meaning |
| --- | --- |
| `DocumentChangePlanningError` | Invalid target, unsupported requested transformation, read/decode/encode failure during planning |
| `DocumentChangeSafetyError` | Bundle metadata disallows writes |
| `DocumentChangeConflictError` | Existing content/shape changed, or a missing target appeared; exposes `expected_sha256` and nullable `actual_sha256` |
| `FileMoveConflictError` | Source baseline, destination absence or destination-parent location no longer holds |
| `DocumentChangeApplyError` | Wrong plan root, invalid proposal hash or filesystem failure installing an otherwise validated operation |

## Modification entry points and key source files

Change path/concurrency guards in the envelope, transformations in patching, and coordination in moves/repair. Preserve single-read derivation and add negative-path tests when expanding an operation. Markdown serialization belongs in the [shared engine](systems--markdown-engine), under `docs/decisions/0001-supersede-round-trip-refactor-descope.md` and `docs/decisions/0002-canonical-serialization-form.md`.

| Source | Focused tests |
| --- | --- |
| `src/okf_core/change_envelope.py`, `src/okf_core/write_safety.py` | `tests/test_patching.py`, `tests/test_file_move_patching.py` |
| `src/okf_core/patching.py` | `tests/test_section_patching.py`, `tests/test_link_rewrite_patching.py`, `tests/test_frontmatter_patching.py`, `tests/test_source_upsert.py`, `tests/test_stamping.py` |
| `src/okf_core/moves.py` | `tests/test_moves.py` |
| `src/okf_core/repair.py` | `tests/test_repair.py` |

Related: [Data models](reference--data-models), [Search and linking](features--search-and-linking), [Indexes and logs](features--indexing-and-logs).
