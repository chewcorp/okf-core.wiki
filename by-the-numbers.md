# By the numbers

Collected **2026-10-25** from `origin/main` at `01d080bf27d7155ad52f75543821ccc6c1474942`. These are repository snapshot statistics, not a performance judgment of people, software speed, or quality. Read [Lore](lore) for the chronology behind the growth.

## Scope and counting rules

The inventory comes from `git ls-tree -r --name-only origin/main`; content comes from `git show origin/main:<path>`, not the working tree. A physical line is one element of decoded UTF-8 `splitlines()`, including comments, blank lines, and a final unterminated line. This is not executable-line counting.

Only tracked blobs count. Excluded output/state directories are `.git`, `.factory`, `droid-wiki`, `wiki-graph-out`, `dist`, `build`, `.venv`, `venv`, `__pycache__`, `.agent-cache`, `.pytest_cache`, `.mypy_cache`, and `.ruff_cache`. Tracked expected-output fixtures in `tests/goldens/graph_report/` remain test evidence, not generated working output. Historical experiments under `scripts/spikes/` and `spike/` count in repository totals but not production source.

| Inventory | Files | Physical lines |
| --- | ---: | ---: |
| All tracked files | 129 | 50,573 |
| Production Python, `src/okf_core/` | 29 | 15,610 |
| Test Python, `tests/` | 43 | 25,641 |
| Other Python: CI, benchmarks, experiments | 16 | 3,062 |
| Non-test TOML/YAML/JSON configuration | 4 | 277 |

The configuration rule includes `.claude/settings.json`, `.github/workflows/publish.yml`, `.github/workflows/test.yml`, and `pyproject.toml`. It excludes extensionless configuration such as `justfile` and `.gitignore`; it is not a count of every settings-bearing file.

There is **one shipped Python package**, `okf_core`, with no nested production subpackages and one `okf` console entry point (`pyproject.toml`). Python test/source lines are **1.64:1**; this measures volume, not coverage or the number of test cases.

## Language mix

Extension classification gives Python 88 files / 44,313 lines; Markdown 27 / 5,013; YAML 2 / 161; TOML 1 / 102; shell 1 / 35. Ten other files contribute 949 lines, including JSON fixtures, license and extensionless files.

```mermaid
xychart-beta horizontal
    title "Tracked physical lines by language"
    x-axis ["Python", "Markdown", "YAML", "TOML", "Shell"]
    y-axis "Physical lines" 0 --> 45000
    bar [44313, 5013, 161, 102, 35]
```

## File and directory scale

The average tracked file is **392.0 physical lines** and **15,168.3 UTF-8 bytes**. There are **19 distinct immediate parent directories containing tracked files**, counting the repository root but not empty/intermediate-only directories; their mean is 6.79 files. Immediate-parent grouping avoids counting nested files repeatedly.

| Directory | Direct files | Lines | Mean lines/file |
| --- | ---: | ---: | ---: |
| `src/okf_core/` | 29 | 15,610 | 538.3 |
| `tests/` | 43 | 25,641 | 596.3 |
| `docs/decisions/` | 7 | 850 | 121.4 |
| `docs/proposals/v0.5.0-replan/` | 4 | 932 | 233.0 |
| `.github/scripts/` | 3 | 473 | 157.7 |
| Repository root | 8 | 1,891 | 236.4 |

## Activity, not individual rankings

Full reachable history contains **576 commits**, including **111 merges** and **465 non-merge commits**, spanning **2026-06-19 through 2026-10-24**. Counts use `git log origin/main` without first-parent filtering: branch commits and their merge commits each count once. Trends use committer timestamps normalized to UTC, not author dates.

| Month | Commits |
| --- | ---: |
| 2026-06 | 268 |
| 2026-07 | 160 |
| 2026-08 | 124 |
| 2026-09 | 22 |
| 2026-10, through October 24 | 2 |

The last eight Monday-based weeks show the recent concentration. Intervals are start-inclusive/end-exclusive; the final week is partial at collection.

| UTC week starting | Commits |
| --- | ---: |
| 2026-08-31 | 0 |
| 2026-09-07 | 0 |
| 2026-09-14 | 22 |
| 2026-09-21 | 0 |
| 2026-09-28 | 0 |
| 2026-10-05 | 0 |
| 2026-10-12 | 0 |
| 2026-10-19 | 2 |

### Explicit automation attribution

**290 / 576 commits (50.35%)** have an explicit AI identity in the Git author or a `Co-authored-by:` trailer. Each commit counts at most once, including merges. Observed AI identity families are Cursor Agent, Claude (including named model variants), Codex, Copilot Autofix and `copilot-swe-agent[bot]`. Matching also recognizes factory-droid, OpenAI, Anthropic, Aider and Devin identifiers, although these add no additional identity family in this snapshot.

The classifier is case-insensitive and checks author/trailer identity strings, not ordinary prose mentions or branch names. A separate general-bot rule recognizes `[bot]`, Dependabot, Renovate, GitHub Actions and bot identifiers. **No additional non-AI bot-attributed commit was found**, so the AI-or-bot union is also 290 / 576 (50.35%); this does not relabel dependency automation as AI.

This is a **lower-bound attribution proxy**, not measured AI-generated code: human-authored commits can contain uncredited assisted work, metadata can be incomplete, and an AI coauthor does not establish what fraction of a change was automated. No per-person rankings are inferred.

## Last 90 complete days: churn hotspots

Window: **2026-07-27 00:00:00 UTC through 2026-10-25 00:00:00 UTC**, excluding the endpoint. Method: `git log origin/main --no-merges --since=2026-07-27T00:00:00Z --until=2026-10-24T23:59:59Z --numstat --no-renames`. Rank by added plus deleted text lines; touches count non-merge commits modifying that path. Renames are delete/add, binary changes do not contribute line counts, and repeated edits count repeatedly.

| Repo-root path | Added | Deleted | Churn | Touches |
| --- | ---: | ---: | ---: | ---: |
| `src/okf_core/patching.py` | 1,652 | 1,413 | 3,065 | 17 |
| `tests/test_cli.py` | 2,306 | 20 | 2,326 | 23 |
| `src/okf_core/attribution.py` | 997 | 596 | 1,593 | 9 |
| `src/okf_core/cli.py` | 1,150 | 137 | 1,287 | 20 |
| `tests/test_attribution.py` | 985 | 165 | 1,150 | 8 |
| `tests/test_cache_db.py` | 1,010 | 91 | 1,101 | 8 |
| `src/okf_core/graph_report.py` | 1,004 | 56 | 1,060 | 5 |
| `tests/test_graph_model.py` | 1,007 | 13 | 1,020 | 4 |
| `tests/test_graph_report.py` | 980 | 12 | 992 | 5 |
| `tests/test_stamping.py` | 952 | 0 | 952 | 3 |

Churn identifies places to inspect, not defects or wasted effort. See [Maintenance hotspots](cleanup-opportunities).

## Imports and public surface

`src/okf_core/__init__.py` declares **172 explicit `__all__` entries**, counted with Python AST literal evaluation without importing the package. Export names include functions, models and exceptions; they are not 172 independent features. See [Data models](reference--data-models).

A static AST scan of the other **28 production modules** finds **98 unique directed internal-import edges**. It includes function-local and conditional imports, resolves relative imports and explicit `okf_core.<module>` imports, ignores third-party/stdlib imports, and excludes the root re-export facade to avoid treating API aggregation as implementation depth.

The longest **simple path** found is **16 modules / 15 edges**:

```text
graph_report_run → graph_report → graph_analysis → graph_model
→ listing → graph → patching → change_envelope → write_safety
→ index → manifest → hooks → cache → cache_db → config → versions
```

These names map to Python modules beneath `src/okf_core/`. This is not a runtime call stack or acyclic dependency-layer count. Static imports contain one ten-module strongly connected component: `cache`, `change_envelope`, `graph`, `hooks`, `index`, `listing`, `manifest`, `patching`, `search`, and `write_safety`. Local/conditional imports contribute to that cycle; the scan does not prove an import-time failure. Dynamic imports are outside this method. See [Architecture](overview--architecture) for the operational flows.
