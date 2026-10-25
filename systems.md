# Systems

These modules provide infrastructure shared by several features. They control Markdown interpretation, optional cached work, and extension dispatch rather than defining separate applications (`src/okf_core/markdown_engine.py`, `src/okf_core/cache.py`, `src/okf_core/hooks.py`).

| System | Responsibility | Source |
| --- | --- | --- |
| [Markdown engine](systems--markdown-engine) | Shared token parsing, literal builders, canonical rendering, and escaping | `src/okf_core/markdown_engine.py` |
| [SQLite cache](systems--cache) | Schema ownership, explicit migration, cached concepts/links, and derived search data | `src/okf_core/cache_db.py`, `src/okf_core/cache.py` |
| [Plugin hooks](systems--hooks) | Lifecycle, substitution, and per-item observation hooks | `src/okf_core/hooks.py` |

The [architecture](overview--architecture) shows where these systems enter the read and write paths. Feature pages describe their consumers without repeating the implementation details here.
