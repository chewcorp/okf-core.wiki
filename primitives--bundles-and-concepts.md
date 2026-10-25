# Bundles and concepts
Active contributors: Russell

A bundle is configured local storage; a concept's primary identity is its bundle-relative Markdown path without the extension. Configuration, document metadata, and optional stable IDs extend that model without replacing it (`src/okf_core/config.py`, `src/okf_core/paths.py`, `src/okf_core/manifest.py`).

## Purpose and scope

These primitives give discovery, validation, graph, and editing code a shared vocabulary. `src/okf_core/config.py` resolves project settings; `src/okf_core/paths.py` translates identity and location; `src/okf_core/documents.py` parses and validates metadata; `src/okf_core/versions.py` defines format compatibility.

This scope has **4 source files and 3 test files**, with 1,034 source lines and 1,460 test lines, a **1.41 test/source line ratio**. Tests counted are `tests/test_config.py`, `tests/test_paths.py`, and `tests/test_documents.py`; version behavior is also exercised through consumers outside this scope. Counts include blanks/comments. Source-path `origin/main` history records **1 unique human committer**, deduplicating aliases and excluding bots, agents, and GitHub's service identity.

## Configuration abstractions

The models below live in `src/okf_core/config.py`. They use frozen Pydantic models and reject unknown configuration keys; this is distinct from permissive concept metadata.

| Model | Role |
| --- | --- |
| `OkfConfig` | Project root/config path, defaults, taxonomy, named profiles and bundles |
| `ProjectDefaults` | Base layout and selection settings inherited by bundles |
| `BundleConfig` | Resolved name/root, include/exclude, reserved names, profile, version and optional extensions |
| `ConfigOverrides` | Explicit Python API overrides |
| `ProfileConfig`, `TypeFieldsConfig` | Profile-wide and additive type-specific field expectations |
| `TaxonomyConfig` | Known-type hints or allowed-type restrictions |

`discover_config` searches upward for `okf-core.toml`. Without a configuration file, loading still yields a default bundle. Resolution generally selects explicit overrides over bundle values over defaults. Bundle roots resolve relative to the project; relative cache directories resolve relative to the resolved bundle root (`src/okf_core/config.py`).

Defaults select `**/*.md`, reserve `index.md` and `log.md`, use `"relative-path"` identity, and name `_directory.yml` as the directory metadata file. `stable_id_field` and `okf_cache_dir` are bundle-level extensions, not `ProjectDefaults` fields. Explicit API overrides can opt a resolved bundle into them (`src/okf_core/config.py`).

## Identity and path safeguards

`concept_id_to_path("topics/example", bundle)` produces the contained `topics/example.md` path without requiring it to exist. IDs must be nonempty strings, use `/`, omit a file extension, and avoid empty, `.` or `..` segments, backslashes, and colon-containing path parts. Only `"relative-path"` is supported even though the configuration field itself is a string (`src/okf_core/paths.py`).

Resolution checks containment after filesystem resolution, so a symlink escape is not accepted as an in-bundle concept. Reserved filenames compare case-insensitively. `path_to_concept_id` requires a `.md` suffix and a contained, non-reserved path; a relative filesystem argument is resolved from the process working directory, unlike the bundle-relative IDs accepted by `concept_id_to_path` (`src/okf_core/paths.py`).

These are identity conversion safeguards, not all write-time protections. Apply-time symlink/concurrency checks are a separate boundary described in [Safe editing](features--safe-editing).

With `stable_id_field` enabled, scanning extracts an additional metadata identity and reports missing or duplicate values. Concepts still retain their path-derived `concept_id`; stable identity does not change filenames, reserved-document rules, or link-path semantics (`src/okf_core/config.py`, `src/okf_core/manifest.py`).

## Documents and validation flow

`ConceptDocument` contains mutable `frontmatter: dict[str, Any]` and `body: str`; it is not one of the frozen result records. `parse_concept_document` splits a leading exact `---` delimiter block, rejects unterminated frontmatter, and uses a safe YAML loader that rejects repeated explicit mapping keys. Metadata must be a mapping with string keys. A document without frontmatter still parses, leaving validation to report the missing required field (`src/okf_core/documents.py`).

Base conformance requires only a nonempty string `type`. Unknown metadata is retained and does not fail base validation. Profiles can require additional present/non-null fields and reject whitespace-only string values; this is not arbitrary rich-schema validation. Type-specific requirements add to, rather than remove, profile-wide requirements. Unknown fields under a profile produce warnings, while taxonomy `allowed_types` can produce errors and `known_types` produces warnings when no allow-list applies (`src/okf_core/documents.py`).

`serialize_concept_document` is a PyYAML serializer, not the specialized comment-aware mutation engine. For focused updates that preserve untargeted valid metadata, use editing APIs rather than assuming parse/serialize preserves original YAML presentation (`src/okf_core/documents.py`, `src/okf_core/patching.py`).

## Version split and modification points

OKF format compatibility is **0.2**, independent of the Python package release version. Version strings use strict `major.minor` syntax; configured versions newer than supported are rejected. YAML root-index declarations must be strings, so quote values such as `"0.2"` (`src/okf_core/versions.py`, `src/okf_core/config.py`).

Readers generally consume newer declarations best-effort, while writers consult root `index.md` and refuse unsupported or unreadable/malformed declarations. Do not confuse cache schema version 1 with either format or package versions (`src/okf_core/write_safety.py`, `src/okf_core/cache_db.py`).

## Key source files

| File | Modification responsibility |
| --- | --- |
| `src/okf_core/config.py` | Config fields, normalization and precedence |
| `src/okf_core/paths.py` | Identity/path conversion |
| `src/okf_core/documents.py` | Frontmatter parsing and base/profile findings |
| `src/okf_core/versions.py` | Format parsing/support checks |

## Related

- [Configuration reference](reference--configuration)
- [Discovery and validation](features--discovery-and-validation)
- [Markdown engine](systems--markdown-engine)
- [Change plans](primitives--change-plans)
