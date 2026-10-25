# Plugin hooks
Active contributors: Russell

Pluggy hooks separate whole-operation lifecycle, cached-result substitution, and per-item observation. The shipped manager registers the SQLite plugin when configured; it does not implement general plugin discovery (`src/okf_core/hooks.py`).

## Purpose and scope

`src/okf_core/hooks.py` defines the `"okf"` pluggy project, `hookspec`/`hookimpl` markers, `OkfSpec`, and `OkfPluginManager`. It lets a plugin participate in scans, graph builds, and moved-target lookup without replacing their orchestration.

The focused scope is **1 source file and 4 shared test files**, with 254 source lines and 2,064 test lines: **8.13 test/source lines**. Tests counted are `tests/test_cache.py`, `tests/test_manifest.py`, `tests/test_graph.py`, and `tests/test_repair.py`; these exercise broader consumers as well as hooks. Physical lines include comments/blanks. Source-path `origin/main` history has **1 unique human committer**, excluding all automation and deduplicating aliases.

## Layout and registration

`get_hook_manager(bundle)` constructs a fresh `OkfPluginManager("okf")`, adds `OkfSpec`, and, only when `bundle.okf_cache_dir` is configured and usable, registers `SqliteCachePlugin(bundle, db)`. Cache schema refusals or opening failures become `pm.cache_problems`, not general plugin-loading diagnostics (`src/okf_core/hooks.py`).

Custom objects can be registered with `pm.register(plugin)` and mark methods with `@hookimpl`. Hook implementations use the exact specified argument names; pluggy permits implementations to accept a subset, as the built-in cache's lifecycle methods do. However, the high-level scanner, graph builder, and repair planner each obtain managers internally. Registering on one separately created manager does not globally install a plugin into their future managers (`src/okf_core/hooks.py`, `src/okf_core/cache.py`, `src/okf_core/manifest.py`, `src/okf_core/graph.py`, `src/okf_core/repair.py`).

There is no configured plugin-module list, import-string loader, setuptools entry-point discovery, or shared global registration registry in `get_hook_manager`. The tests integrate custom plugins by wrapping/patching the manager factory; this demonstrates dispatch, not an advertised production configuration loader (`src/okf_core/hooks.py`, `tests/test_cache.py`, `tests/test_repair.py`).

## Hook signatures

The following are the specification signatures, omitting `self`. Types refer to the domain records imported by `src/okf_core/hooks.py`.

| Lifecycle hook | Arguments and return |
| --- | --- |
| `okf_start_scan`, `okf_abort_scan` | `(bundle: BundleConfig) -> None` |
| `okf_end_scan` | `(bundle: BundleConfig, manifest: BundleManifest) -> None` |
| `okf_start_graph`, `okf_abort_graph` | `(bundle: BundleConfig) -> None` |
| `okf_end_graph` | `(bundle: BundleConfig, graph: BundleGraph) -> None` |

All three fetch specifications in `src/okf_core/hooks.py` use `firstresult=True`:

| Fetch hook | Arguments | Return |
| --- | --- | --- |
| `okf_fetch_scan_concept` | `path: Path, root: Path, bundle: BundleConfig` | `ConceptManifestEntry \| None` |
| `okf_fetch_resolve_links` | `entry: ConceptManifestEntry, bundle: BundleConfig` | `Sequence[ConceptLink] \| None` |
| `okf_fetch_moved_concept_path` | `dead_concept_id: str, bundle: BundleConfig` | `Path \| None` |

`None` declines substitution and lets dispatch/core fallback continue; the first non-`None` result wins. An empty link sequence is a valid hit, not a miss. Fetch results are not aggregated across plugins (`src/okf_core/hooks.py`, `src/okf_core/graph.py`).

Observation signatures from `src/okf_core/hooks.py` all return `None`:

- `okf_enter_scan_concept(path: Path, root: Path, bundle: BundleConfig)`
- `okf_exit_scan_concept(entry: ConceptManifestEntry | None, problem: ManifestProblem | None, path: Path, root: Path, bundle: BundleConfig)`
- `okf_enter_resolve_links(entry: ConceptManifestEntry, bundle: BundleConfig)`
- `okf_exit_resolve_links(entry: ConceptManifestEntry, links: Sequence[ConceptLink] | None, problem: GraphProblem | None, bundle: BundleConfig)`

## Flow and integration

```mermaid
flowchart TD
    S[Start phase] --> E[Enter item]
    E --> F[Fetch substitution]
    F -->|None| C[Core computation]
    F -->|Result| X[Exit observation]
    C --> X
    X -->|More items| E
    X -->|Complete| D[End phase]
    S -. Operation exception .-> A[Abort phase]
```

Scan and graph callers emit enter/fetch/exit on cache hits and ordinary handled per-item failures. They call end after constructing the result and call abort on an escaping `Exception`. Observation symmetry is therefore not a `finally` guarantee if a plugin itself raises mid-item. Missing bundle roots return empty results before creating a manager (`src/okf_core/manifest.py`, `src/okf_core/graph.py`).

Graph construction without a supplied manifest can invoke a scan with its own manager. Do not assume one manager or SQL transaction spans both phases. Repair separately asks the moved-path hook once per distinct dead concept ID, validates returned paths, and records unresolved reasons rather than trusting arbitrary plugin locations (`src/okf_core/graph.py`, `src/okf_core/repair.py`).

## Modification points and key files

| File | Responsibility |
| --- | --- |
| `src/okf_core/hooks.py` | Specification and manager factory |
| `src/okf_core/manifest.py` | Scan dispatch |
| `src/okf_core/graph.py` | Link-resolution dispatch |
| `src/okf_core/cache.py` | Concrete lifecycle/fetch/exit consumer |
| `src/okf_core/repair.py` | Moved-target substitution |

Add new contracts to the specification and their owning orchestration together, preserving `okf_verb_noun` naming and explicit problem channels (`src/okf_core/hooks.py`).

## Related

- [SQLite cache](systems--cache)
- [Discovery and validation](features--discovery-and-validation)
- [Safe editing](features--safe-editing)
