# Features

The library's capabilities follow a small set of workflows: discover documents, understand their relationships, retrieve useful context, and maintain knowledge files. These pages connect user-facing commands to the library functions behind them (`src/okf_core/cli.py`, `src/okf_core/__init__.py`).

| Workflow | Page | Main source |
| --- | --- | --- |
| Find concepts and validate their content | [Discovery and validation](features--discovery-and-validation) | `src/okf_core/manifest.py`, `src/okf_core/validation.py` |
| Generate navigation and maintain chronological history | [Indexes and logs](features--indexing-and-logs) | `src/okf_core/index.py`, `src/okf_core/logs.py` |
| Follow links, rank concepts, and pack related text | [Graphs and context](features--graphs-and-context) | `src/okf_core/graph.py`, `src/okf_core/context.py` |
| Search content and add selected missing links | [Search and linking](features--search-and-linking) | `src/okf_core/search.py`, `src/okf_core/graph.py` |
| Analyze topology and write generated diagnostics | [Graph reports](features--graph-reports) | `src/okf_core/graph_analysis.py`, `src/okf_core/graph_report_run.py` |
| Plan and apply content, metadata, and path changes | [Safe editing](safe-editing/index.md) | `src/okf_core/change_envelope.py`, `src/okf_core/patching.py` |
| Use the same operations from a terminal | [CLI](features--cli) | `src/okf_core/cli.py`, `src/okf_core/orientation.py` |

Start with read-only discovery. Before making changes, understand the plan/apply contract and the distinction between semantic preservation and unchanged bytes. Cross-cutting implementation support is described under [systems](systems); shared domain objects are under [primitives](primitives).
