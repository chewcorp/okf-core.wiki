# Configuration

`okf-core.toml` optionally defines named bundles and local validation profiles. Configuration is local filesystem policy, not a service connection: normal library and CLI use requires no login, API token, or mandatory environment-variable setup (`README.md`, `src/okf_core/config.py`).

## Discovery, roots, and precedence

`load_config(config_path=None, project_root=None, overrides=None)` and `discover_config(start_path=None)` are defined in `src/okf_core/config.py`. Resolution follows these rules:

1. An explicit `config_path` is expanded and resolved from the process working directory, loaded directly, and must be a file. It does not fall back to discovery.
2. Otherwise, search for `okf-core.toml` from `project_root`, or cwd when omitted, through successive parents. An existing file start uses its parent; a nonexistent start is treated as the requested directory. The nearest file wins.
3. When a configuration file is found, its parent becomes the resolved project root, even if `project_root` specified a different discovery start.
4. Without a file, use built-in defaults rooted at the normalized discovery/default root, or cwd. With no declared bundles, synthesize only `bundles["default"]`; with declarations, expose only those named bundles.

These cases, including nonexistent roots and file starts, have focused coverage in `tests/test_config.py`.

For inheritable settings, the effective order is **non-`None` API override > named bundle value > project default > built-in default**. Lists replace rather than merge; explicit `[]` is honored. Overrides also update matching fields on the returned defaults. `ConfigOverrides` accepts a model or validated dictionary; `None` means “do not override,” not “clear the file value.” It cannot override profile selection or taxonomy (`src/okf_core/config.py`).

Paths expand `~` and resolve non-strictly, so referenced bundle/cache directories need not exist. Relative `bundle_root` values resolve against the project root; relative `okf_cache_dir` resolves against the **effective bundle root**, including after overrides. Arbitrary environment-variable interpolation is not implemented (`src/okf_core/config.py`).

## Tables and keys

`ProjectDefaults` and `BundleConfig` in `src/okf_core/config.py` define the following settings. Types below describe TOML input; string arrays become tuples and path strings become `Path` objects.

| Key | Type | Built-in default | Scope and meaning |
| --- | --- | --- | --- |
| `bundle_root` | Path string | `"."` | Defaults/bundle; concept tree root |
| `include` | String array | `["**/*.md"]` | Defaults/bundle; scan globs relative to bundle |
| `exclude` | String array | `[]` | Defaults/bundle; excluded paths |
| `reserved_filenames` | String array | `["index.md", "log.md"]` | Defaults/bundle; excluded concept basenames, compared case-insensitively |
| `concept_path_strategy` | String | `"relative-path"` | Defaults/bundle; other strings parse but path APIs reject unsupported strategies |
| `listing_fields` | String array | `[]` | Defaults/bundle; extra frontmatter projected into listing fields |
| `directory_metadata_file` | String | `"_directory.yml"` | Defaults/bundle; simple filename, not a directory path |
| `okf_version` | String, omitted when unset | `None` | Defaults/bundle; supported `<major>.<minor>` declaration for root index generation |
| `profile` | String, omitted when unset | `None` | Bundle only; must name a declared profile |
| `okf_cache_dir` | Path string, omitted when unset | `None` | Bundle-only opt-in SQLite cache directory |
| `stable_id_field` | String, omitted when unset | `None` | Bundle-only opt-in metadata identity field; stripped and nonblank |

The strategy and reserved-name behavior comes from `src/okf_core/paths.py`; scan filtering is in `src/okf_core/manifest.py`. Stable metadata IDs do not replace path-derived concept IDs. Missing or duplicate configured IDs produce scan problems (`src/okf_core/manifest.py`).

All configuration models use Pydantic `frozen=True` and `extra="forbid"`: attribute reassignment is blocked and unknown keys are errors. This is not recursive immutability of nested dictionaries. Top-level keys are limited to `defaults`, `taxonomy`, `profiles`, and `bundles`; names are table keys, not `name` properties. Cache and stable-ID settings are rejected under `[defaults]`, and the obsolete `index_cache` key is rejected everywhere (`src/okf_core/config.py`, `tests/test_config.py`).

## Profiles and taxonomy

The remaining table schemas are defined by `TaxonomyConfig`, `ProfileConfig`, and `TypeFieldsConfig` in `src/okf_core/config.py`:

| Table | Keys | Type and default |
| --- | --- | --- |
| `[taxonomy]` | `known_types`, `allowed_types` | String arrays, each `[]` |
| `[profiles.<name>]` | `required_frontmatter`, `optional_frontmatter` | String arrays, each `[]` |
| `[profiles.<name>.taxonomy]` | `known_types`, `allowed_types` | String arrays, each `[]` |
| `[profiles.<name>.type_fields.<type>]` | `required_frontmatter`, `optional_frontmatter` | String arrays, each `[]`; type map defaults empty |

Base validation always requires a nonblank string `type`. Profile-required fields must exist, not be `None`, and not be blank strings; this is not rich schema validation. Type-specific requirements add to the profile baseline, never remove it. Optional fields add exemptions from unknown-frontmatter warnings, not defaults or required values. Unmatched types receive only profile-wide rules (`src/okf_core/documents.py`).

For each taxonomy list independently, a nonempty profile list wins; otherwise the project list is used. An effective nonempty `allowed_types` list produces errors for nonmembers and suppresses the advisory known-type check. Only without an allowlist does `known_types` warn about unfamiliar types. Empty profile lists therefore do not disable nonempty project lists. Bundle validation applies this taxonomy through a selected profile; project taxonomy alone does not activate profile checks (`src/okf_core/documents.py`, `src/okf_core/validation.py`).

## Complete named-bundle example

Save this as `okf-core.toml`. Both referenced names are declared, and the optional extensions are scoped explicitly:

```toml
[defaults]
include = ["**/*.md"]
exclude = ["**/drafts/**"]
listing_fields = ["owner"]
directory_metadata_file = "_directory.yml"
okf_version = "0.2"

[taxonomy]
known_types = ["concept", "platform-implementation"]

[profiles.editorial]
required_frontmatter = ["title"]
optional_frontmatter = ["owner", "id"]

[profiles.editorial.type_fields.platform-implementation]
required_frontmatter = ["platform"]

[profiles.editorial.type_fields.concept]
optional_frontmatter = ["platform"]

[bundles.docs]
bundle_root = "knowledge"
profile = "editorial"
okf_cache_dir = ".okf-cache"
stable_id_field = "id"

[bundles.notes]
bundle_root = "notes"
profile = "editorial"
exclude = []
```

Select `docs` or `notes`, not the undeclared `default`. With the file at `/project/okf-core.toml`, `docs` resolves to `/project/knowledge` and its cache to `/project/knowledge/.okf-cache`. A `platform-implementation` concept requires both `title` and `platform`; every `docs` concept additionally needs usable `id` metadata for its enabled stable-ID extension (`src/okf_core/config.py`, `src/okf_core/documents.py`, `src/okf_core/manifest.py`).

## Sidecars, versions, and cache caveats

A child directory may supply `_directory.yml` containing, for example, `type: _directory`, `title`, and `description` as ordinary YAML keys. Index generation uses these for the parent index's subdirectory entry. This is a local sidecar, not a TOML table or Markdown concept. Metadata validation still requires `type`, but skips profile required/unknown-field checks; underscore-prefixed system types bypass taxonomy. Malformed metadata is returned as generation problems (`src/okf_core/index.py`, `src/okf_core/documents.py`).

Configured versions accept `0.0`, `0.1`, and `0.2`, not newer declarations. Existing newer root declarations are best-effort readable but block writes. Unset version configuration normally preserves a supported root index declaration during generation (`tests/test_config.py`, `src/okf_core/index.py`, `src/okf_core/write_safety.py`).

A configured cache stores `okf-cache.db`; ordinary opens do not upgrade an outdated database. Search requires a usable cache. See [SQLite cache](systems--cache), [discovery and validation](features--discovery-and-validation), and [indexes and logs](features--indexing-and-logs) for behavior beyond configuration.
