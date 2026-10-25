# Trust boundaries

okf-core processes local Markdown, YAML, configuration and SQLite files with the invoking user's filesystem permissions. Its guards reduce accidental corruption and unsafe path use; they are not a sandbox for a hostile process that can concurrently modify the same directories.

## Local content is input

The package is a local library and CLI, with no required hosted model API or authentication service (`README.md`, `pyproject.toml`). A consuming application must decide which repositories, configurations and plugins it trusts. Documents may be malformed or machine-generated; successful parsing is not evidence that their claims or instructions are trustworthy.

`src/okf_core/config.py` searches upward for `okf-core.toml` unless given an explicit configuration path. That file controls bundle roots, include/exclude patterns and optional cache locations. For automation on an unfamiliar checkout, inspect the selected configuration and prefer an explicit path instead of assuming the current directory defines the whole scope. See [Bundles and concepts](primitives--bundles-and-concepts).

`src/okf_core/documents.py` parses frontmatter using a subclass of PyYAML's `SafeLoader`, rather than an arbitrary-object loader. It rejects repeated explicit mapping keys, requires a mapping at the top level and requires string top-level keys. YAML merge keys receive separate handling, so “duplicate keys are rejected” should not be expanded into a blanket ban on every inherited merge override. Unterminated frontmatter and invalid YAML raise `DocumentParseError`.

These are parsing controls, not a comprehensive content-security policy or resource-isolation mechanism. Base conformance primarily checks that `type` is a nonempty string; profiles add focused checks rather than a universal schema (`src/okf_core/documents.py`). Unknown frontmatter is not automatically malicious or discarded.

## Editing and interpretation

Frontmatter mutation has a narrower contract than permissive reading. `plan_frontmatter_merge` in `src/okf_core/patching.py` accepts documented YAML-oriented values, preserves untargeted metadata, and refuses targeted alias-linked fields whose shared meaning cannot be changed locally. Its round-trip loader is `ruamel.yaml`; it should not be confused with the SafeLoader consumption path in `src/okf_core/documents.py`.

Markdown edits use token parsing and shared rendering primitives in `src/okf_core/markdown_engine.py`. This prevents each caller inventing incompatible escaping rules, but it is not an HTML sanitizer for a consuming web application. A real edit can canonicalize an entire Markdown body or frontmatter block. Review the complete proposal, not only the intended field or link. See [Content patches](features--safe-editing--content-patches).

Provenance and verification stamps are stored metadata, not cryptographic signatures or proof of external identity (`src/okf_core/patching.py`). Attribution checks join safe-label footnotes to `sources[].id`; they do not establish that a source is true. Images, alt text and code are outside that extraction scope (`src/okf_core/attribution.py`). See [Provenance and lifecycle](features--safe-editing--provenance-and-lifecycle).

## Paths and version gates

`src/okf_core/paths.py` converts extension-free, bundle-relative concept IDs into Markdown paths. It rejects empty/dot/parent segments, backslashes, colon-containing parts, absolute forms and extensions, then checks resolved containment. Configured reserved filenames cannot be concepts. This is more specific than a generic “all relative paths are safe” rule.

The write envelope in `src/okf_core/change_envelope.py` separately rejects a target supplied as a symlink, resolves ancestors and requires the resulting location to remain inside the bundle. A pre-existing ancestor symlink that resolves inside the root can be normalized into a plan; the implementation does not ban every symlink everywhere. Apply checks the plan's root and detects changed path resolution, including ancestor swaps.

`src/okf_core/write_safety.py` checks the bundle-root `index.md` declaration before envelope writes. Unreadable or malformed frontmatter and invalid or unsupported version declarations block writing. A missing declaration, or an index that is absent/non-file, does not itself block writing. Readers can tolerate newer bundle declarations best-effort; that is not permission to edit them. This gate is compatibility protection, not an authorization system.

## Concurrency limits

For transformations derived from current text, use `plan_document_change_from_reader` in `src/okf_core/change_envelope.py`. It builds the proposal from the same read that supplies the hash baseline, avoiding the lost-update gap created by a separate preparatory read.

Apply verifies current content or continued absence, writes and fsyncs a same-directory temporary file, rechecks the baseline, and installs with `os.replace`. That is atomic single-path replacement on supported local filesystems, **not** locked compare-and-swap. A final check/install interval remains, including for newly created files. Path checks also do not eliminate every possible race against an adversarial directory writer (`src/okf_core/change_envelope.py`).

File moves instead use hard-link-then-unlink, so destination creation does not silently overwrite an existing file. They require the same filesystem; if source removal fails, both paths can remain. This stronger destination no-clobber behavior does not turn the complete move into a transaction (`src/okf_core/change_envelope.py`).

`src/okf_core/moves.py` applies referring-file rewrites before relocation, then refreshes affected existing indexes. Move logging is separate in `src/okf_core/logs.py` and `src/okf_core/cli.py`. There is no universal multi-file rollback. A failure after relocation cannot universally be recovered by simply repeating the original source/destination command, because planning still expects the original source to exist. Inspect actual paths and partial progress first. See [Moves and repair](features--safe-editing--moves-and-repair).

## Generated output and caches

`src/okf_core/graph_report_run.py` forbids report output inside configured bundle roots or project `fleeting/`. More importantly, `src/okf_core/graph_report.py` validates every final write/unlink target as a strict resolved descendant of the output directory and outside forbidden roots. This catches nested destinations and leftover symlinks that a directory-only check would miss.

Stale cleanup is limited to root `SUMMARY.md` and immediate-child `GRAPH_REPORT.md`/`graph.json`; it does not recursively delete unrelated files or remove directories. Report writes use ordinary filesystem calls after validation, not the document-change envelope or a multi-artifact transaction. Keep the output tree under trusted ownership (`src/okf_core/graph_report.py`, `src/okf_core/graph_report_run.py`).

“Preview” does not universally mean zero writes. Graph-backed planning can initialize or update an enabled cache through `src/okf_core/hooks.py` and `src/okf_core/cache.py`. `--no-refresh` avoids creating/rebuilding the FTS overlay, but a missing base database can still initialize (`src/okf_core/cache_db.py`, `src/okf_core/search.py`). Existing outdated caches require explicit migration; see [SQLite cache](systems--cache).

## Release credentials and assurance

`.github/workflows/publish.yml` uses `GITHUB_TOKEN` for release assets and Pages, plus `CLOUDSMITH_API_KEY` and `CLOUDSMITH_REPOSITORY` for Cloudsmith. Keep those credentials in their configured secret/variable channels, not knowledge files or diagnostic output. Index hashes in `.github/scripts/gen_index.py` provide artifact integrity references, not signed provenance.

`.github/workflows/test.yml` defines formatting, lint/type checks, workflow lint, tests and changed-line coverage. Those checks are not a dedicated security audit, SAST certification or proof of vulnerability absence. This page records source-level boundaries, not a penetration-test result. For operational checks and partial publication failures, see [Releases](deployment).
