# Change plans
Active contributors: None recorded in the scoped source history after excluding bots and agents.

Change plans are inspectable records separating a proposed document replacement or relocation from its application. The shared envelope is content-agnostic; format-aware editing and composed move/repair operations build on it (`src/okf_core/change_envelope.py`, `src/okf_core/moves.py`, `src/okf_core/repair.py`).

## Purpose and scope

`src/okf_core/change_envelope.py` owns frozen plan/result records and optimistic-concurrency exceptions. `src/okf_core/patching.py` re-exports these primitives and adds Markdown/YAML proposals. This page describes the shared shapes; see [Safe editing](features--safe-editing) for installation mechanics and detailed operation limitations.

The focused scope is **3 source files and 4 test files**, 1,304 source lines and 1,871 test lines, a **1.43 test/source line ratio**. Sources are the envelope, moves, and repair modules; tests are `tests/test_patching.py`, `tests/test_file_move_patching.py`, `tests/test_moves.py`, and `tests/test_repair.py`. Physical lines include blanks/comments. Scoped `origin/main` author and committer history contains only excluded agents: **0 unique human committers**. This is a Git attribution statement, not a claim that humans did not review the work.

## Document plan and result fields

`DocumentChangePlan` in `src/okf_core/change_envelope.py` contains:

| Field | Meaning |
| --- | --- |
| `bundle_root: Path` | Resolved owning root |
| `path: Path` | Resolved target |
| `original_content: str` | UTF-8-decoded planning baseline |
| `proposed_content: str` | Complete replacement text |
| `original_sha256: str` | Hash of original bytes |
| `proposed_sha256: str` | Hash of proposed UTF-8 bytes |
| `original_exists: bool = True` | Distinguishes replacement from planning against absence |

Its `changed` property compares hashes, not parsed semantics. Semantic no-op recognition belongs to the format-specific proposal builder. A missing target planned with `allow_missing=True` has empty original content and an absence baseline; its parent directory must already exist. An empty proposal against an absent target has equal hashes, so applying that no-change plan does not create an empty file (`src/okf_core/change_envelope.py`).

`DocumentChangeResult` reports `path`, `original_sha256`, `resulting_sha256`, and `changed`. Even an unchanged plan is checked for root ownership, write safety, and a still-valid baseline before returning `changed=False`; no-op does not mean unchecked success (`src/okf_core/change_envelope.py`).

## Planning and application flow

`plan_document_change(bundle, path, proposed_content, *, allow_missing=False)` accepts already-built text. For proposals derived from existing content, prefer `plan_document_change_from_reader(bundle, path, build_proposed_content, *, allow_missing=False)`: the callback receives `(resolved_path, original_content)` from the exact read that establishes the hash baseline. A separate earlier read could otherwise generate stale replacement content while the plan hashes newer bytes (`src/okf_core/change_envelope.py`).

Planning returns data without changing the document; proposal values must be strings. Apply verifies current content or continued absence and refuses conflicting changes. The envelope is not a persistent job queue, filesystem lock, or bundle-wide transaction (`src/okf_core/change_envelope.py`).

## Move shapes

`FileMovePlan` carries `bundle_root`, `source_path`, `dest_path`, and `source_sha256`. Its `noop` property is exact resolved-path equality. `FileMoveResult` carries `source_path`, `dest_path`, and `moved`; a no-op still validates the source baseline before returning `moved=False` (`src/okf_core/change_envelope.py`).

The higher-level `MovePreparation` contains `file_move_plan` and `link_rewrite_plans: Mapping[Path, DocumentChangePlan]`. `MoveResult` contains `source_path`, `dest_path`, `moved`, `updated_files: tuple[Path, ...]`, and `regenerated_indexes: tuple[Path, ...]`. Rewrites and index regeneration are additional work, not fields hidden inside the primitive file-move plan (`src/okf_core/moves.py`).

Move preparation can include inbound links, self-links, and outbound links that need rebasing. Planning refuses scan failures that would make backlink discovery incomplete. Application is composed from individually applied steps and is not an atomic all-files commit (`src/okf_core/moves.py`).

## Repair shapes and unresolved outcomes

`RepairPreparation` contains `link_rewrite_plans`, `resolved_links: tuple[ConceptLink, ...]`, and `unresolved_links: tuple[UnresolvedBrokenLink, ...]`. `RepairResult` replaces the plans with `updated_files` and retains the two link collections. `UnresolvedBrokenLink` contains `link` and `reason` (`src/okf_core/repair.py`).

Unresolved outcomes include `not-concept-shaped`, `no-plugin-registered`, `unresolved`, `invalid-resolved-path: ...`, and `planning-failed: ...`. A failed rewrite proposal for one file can downgrade that file's links without aborting other proposals. Apply failures still raise; there is no result-level rollback promise or universal `changed` property on composed move/repair results (`src/okf_core/repair.py`).

## Error contracts and modification points

All envelope errors derive from `DocumentChangeError`, which stores `path`. The taxonomy in `src/okf_core/change_envelope.py` is:

- `DocumentChangePlanningError`: invalid target/proposal or unreadable planning input.
- `DocumentChangeSafetyError`: bundle metadata blocks writes.
- `DocumentChangeConflictError`: stale document/absence baseline; adds `expected_sha256` and `actual_sha256`, which may be `None`.
- `DocumentChangeApplyError`: validated change cannot be installed.
- `FileMoveConflictError`: changed source or destination state.

Keep format details outside the shared envelope, retain structured errors, and extend result shapes deliberately rather than returning unnamed tuples (`src/okf_core/change_envelope.py`, `src/okf_core/patching.py`).

## Key source files

| File | Responsibility |
| --- | --- |
| `src/okf_core/change_envelope.py` | Primitive records, errors, plan/apply |
| `src/okf_core/patching.py` | Re-exports and format-specific proposals |
| `src/okf_core/moves.py` | Composed relocation shapes |
| `src/okf_core/repair.py` | Repair shapes and unresolved reasons |

## Related

- [Safe editing](features--safe-editing)
- [Bundles and concepts](primitives--bundles-and-concepts)
- [Plugin hooks](systems--hooks)
