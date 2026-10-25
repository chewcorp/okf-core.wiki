# Primitives

These objects define the vocabulary shared across scanning, graph operations, validation, and editing. Configuration models, document identities, and change plans are useful starting points before reading an individual feature (`src/okf_core/config.py`, `src/okf_core/documents.py`, `src/okf_core/change_envelope.py`).

| Primitive family | What to learn |
| --- | --- |
| [Bundles and concepts](primitives--bundles-and-concepts) | Resolved roots, profiles, path-derived IDs, optional stable IDs, frontmatter, and format compatibility |
| [Change plans](primitives--change-plans) | Inspectable proposals, concurrency baselines, result fields, and conflict types |

See the [data model reference](reference--data-models) for the other public result families, and [safe editing](features--safe-editing) for the mechanics that consume change plans.
