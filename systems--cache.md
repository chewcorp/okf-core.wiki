# SQLite cache
Active contributors: Russell

The cache is an optional per-bundle SQLite file with a versioned base schema and a separately derived search overlay. Ordinary opens initialize missing storage but never migrate an existing outdated cache (`src/okf_core/cache_db.py`, `src/okf_core/search.py`).

## Purpose and scope

`src/okf_core/cache_db.py` owns file location, connections, classification, and migrations. `src/okf_core/cache.py` implements row-level scan/graph caching; `src/okf_core/search.py` owns the FTS overlay.

This scope comprises **3 source files and 3 test files**, 1,145 source lines and 2,227 test lines, a **1.94 test/source line ratio**. The test scope is `tests/test_cache_db.py`, `tests/test_cache.py`, and `tests/test_search.py`; physical lines include blanks/comments. Source-path `origin/main` history contains **1 unique human committer**, after alias deduplication and excluding agents, bots, and GitHub's service identity.

## Schema states and initialization

The file is `okf_cache_dir / "okf-cache.db"`. Its schema version is `PRAGMA user_version`; `CURRENT_SCHEMA_VERSION = len(MIGRATIONS)`, currently **1**. `MIGRATIONS[target - 1]` supplies each ordered transition (`src/okf_core/cache_db.py`).

| State | Exact classification |
| --- | --- |
| `ABSENT` | File does not exist; found version is `None` |
| `UNINITIALIZED` | Version 0 without either `concepts` or `concept_fts`, including empty or unrelated-table databases |
| `CURRENT` | Version equals the supported version; classification trusts the stamp |
| `OUTDATED` | Positive version below current, or version 0 containing `concepts` or `concept_fts` |
| `UNSUPPORTED_NEWER` | Version exceeds current |

These are schema states, not a replacement for SQLite I/O errors: inspection of unreadable or corrupt storage can raise `sqlite3.Error` (`src/okf_core/cache_db.py`).

```mermaid
flowchart TD
    A[Absent or uninitialized] -->|open_cache initializes| C[Current]
    O[Outdated] -->|explicit migrate_cache| C
    O -->|ordinary open| R[Refuse cache use]
    N[Unsupported newer] --> R
    C -->|ordinary open| D[CacheDatabase]
```

`inspect_cache` reads version and table markers in one deferred snapshot without intentionally changing journal mode. `open_cache` returns directly for current storage; initialization reclassifies under `BEGIN IMMEDIATE` so concurrent first-time openers converge. Outdated/newer files raise `CacheSchemaError`. Explicit `plan_cache_migration` is read-only, while `migrate_cache` applies and stamps all needed steps in one locked transaction, without scans or hooks. Newer schemas are not downgraded (`src/okf_core/cache_db.py`).

## Abstractions and SQL discipline

`CacheDatabase(path)` is the branded handoff meaning the opener verified a current schema. Downstream cache plugins issue ordinary row SQL rather than probing columns or running migrations. Its configured connections use autocommit, a 30-second busy timeout, WAL, `synchronous=NORMAL`, and foreign keys. Writes use `_write_transaction`: explicit `BEGIN IMMEDIATE`, commit on success, rollback on failure (`src/okf_core/cache_db.py`).

The base schema contains `concepts`, `links`, and lookup indexes. Version 1 also supplies `ctime_ns`, including an upgrade for legacy concept tables. Links cascade when their source concept row is deleted (`src/okf_core/cache_db.py`).

## Cache flow and invalidation

`SqliteCachePlugin` opens a phase read connection, buffers concept/link writes, and flushes at successful phase end. Aborting discards buffers. Warm scans skip the write lock when there is nothing to flush; graph completion writes PageRank values only when they differ by more than `1e-12` (`src/okf_core/cache.py`).

Concept hits require relative path, `mtime_ns`, size, and `ctime_ns` to match. The stored SHA-256 is returned, **not recomputed** on a hit. Misses reparse; replacing a concept row resets resolved-link status and PageRank, and source-link rows cascade away. Scan completion prunes obsolete concept IDs. Stable-ID configuration changes are re-derived from cached metadata and can update only the stable-ID column, preserving graph values (`src/okf_core/cache.py`).

Cached links are reused only when `links_resolved` is set. Graph construction still classifies their targets against the current manifest; caching is not authority that a target currently exists (`src/okf_core/cache.py`, `src/okf_core/graph.py`).

## Consumer and error boundaries

`get_hook_manager` omits an unusable cache plugin and attaches `CacheProblem(db_path, kind, message)` records. Optional scan/list/graph/context workflows can continue uncached; `.cache_problems` stays separate from document `.problems`, avoiding invalidating good concepts because of stale infrastructure (`src/okf_core/hooks.py`, `src/okf_core/manifest.py`, `src/okf_core/listing.py`, `src/okf_core/graph.py`, `src/okf_core/context.py`).

Search and unlinked-mention discovery require usable cache storage and surface `SearchConfigError`. Their `concept_fts` overlay is not versioned base DDL: search creates/rebuilds it lazily during refresh. `refresh=False` queries existing rows, or returns no results if no index exists, without creating that persistent overlay. It is **not a universal zero-write promise**: opening a missing base cache can still initialize it (`src/okf_core/search.py`).

## Modification points and key files

| File | Change here for |
| --- | --- |
| `src/okf_core/cache_db.py` | New ordered schema migration or connection policy |
| `src/okf_core/cache.py` | Hit validation and buffered row updates |
| `src/okf_core/search.py` | Derived FTS refresh behavior |
| `tests/test_cache_db.py` | State, refusal, concurrency, migration checks |
| `tests/test_cache.py` | Metadata invalidation and phase behavior |

## Related

- [Plugin hooks](systems--hooks)
- [Search and linking](features--search-and-linking)
- [Debugging](how-to-contribute--debugging)
