# Contributing

Pick up one clearly scoped change, preserve the library's contracts, and leave evidence that a human can review. This guide connects the repository's contributor rules to the implementation, testing, and troubleshooting pages.

## Pick up work deliberately

Start with `AGENTS.md`, the issue's full description and discussion, and its dependencies. For design work, read `docs/decisions/README.md` and the relevant accepted ADRs before choosing an approach. The milestone planner also requires reading the editing requirements identified through `docs/decisions/references.md`, even when the issue does not initially look serialization-related (`.claude/agents/milestone-planner.md`). See [design decisions](background) for context rather than treating historical spikes as current contracts.

An issue is not ready merely because it is open. Identify missing decisions and unmerged prerequisites, restate acceptance criteria, and report concrete blockers instead of silently dropping requirements. The milestone delivery skill refreshes its open-issue worklist before each issue and chooses work in dependency order; it does not carry a fixed queue throughout a milestone (`.claude/skills/deliver-milestone/SKILL.md`).

For automated agents, each new issue needs a fresh branch from `origin/main`; never extend another issue's branch. Review fixes stay on the branch already under review. Agents must neither merge PRs nor force-push, including `--force-with-lease`; humans are explicitly outside these agent-only restrictions (`AGENTS.md`). Follow the [development workflow](how-to-contribute--development-workflow) for the exact branch and review sequence.

## Find the right modification surface

Keep behavior in the library and CLI commands as thin adapters, as required by `AGENTS.md`. Use these focused guides to choose the boundary:

| Work | Starting point |
| --- | --- |
| Discovery, malformed documents, profiles | [Discovery and validation](features--discovery-and-validation) |
| Generated indexes and OKF logs | [Indexes and logs](features--indexing-and-logs) |
| Links, retrieval, and context | [Graphs and context](features--graphs-and-context), [search and linking](features--search-and-linking) |
| Document changes, moves, and repairs | [Safe editing](features--safe-editing) |
| Shared serialization and caching | [Markdown engine](systems--markdown-engine), [SQLite cache](systems--cache) |
| Public options and return values | [Configuration](reference--configuration), [data models](reference--data-models) |

The shared conventions matter across all these surfaces: deterministic processing, explicit problem channels, preservation of unknown untargeted frontmatter, and optional rather than mandatory bundle extensions (`AGENTS.md`). Read [patterns and conventions](how-to-contribute--patterns-and-conventions) instead of inventing a subsystem-specific exception to those rules.

## Prepare reviewable evidence

For behavior changes, write focused positive and negative tests and update `README.md`, `src/okf_core/orientation.py`, affected CLI help, and function docstrings in the same commit. Search those documentation surfaces for stale references; add the appropriate issue-linked `[Unreleased]` entry in `CHANGELOG.md` (`AGENTS.md`). New public imports also need checking against the facade in `src/okf_core/__init__.py`; the [tooling guide](how-to-contribute--tooling) explains the README export checker.

Use `.venv` for development. The documented bootstrap is `just install` with Python 3.11+, while runtime compatibility starts at Python 3.10 (`AGENTS.md`, `pyproject.toml`). For implementation work, `AGENTS.md` requires formatting before tests and `just ci` before pushing; actual recipe scope and CI differences are documented in [tooling](how-to-contribute--tooling). Report what actually ran, skipped, or failed. Collection alone is not a test pass, and generated-wiki-only work should validate its changed documentation rather than imply it requires or has passed the entire project suite.

## Human approval and definition of done

Updates to `main` go through PRs. Include explicit issue relationships such as `Closes #N`, `Refs #N`, or `Part of #N`; issue and PR numbers are not a matched numbering scheme. Copilot or agent review may supplement, but cannot replace, human approval. Do not close story issues before the implementation PR has been human-approved and merged (`AGENTS.md`).

A useful completion checklist is:

- The issue's supported acceptance criteria have evidence, with limitations identified.
- Behavior tests and applicable user-facing documentation are aligned (`AGENTS.md`).
- Relevant checks have actual results, not assumed success ([testing](how-to-contribute--testing)).
- The diff is scoped; no local `.agent-cache/` state is committed (`AGENTS.md`).
- Review findings are resolved or explicitly escalated, and a human has approved and merged before the issue is called delivered (`.claude/skills/deliver-milestone/SKILL.md`).

If a check or behavior is surprising, use [debugging](how-to-contribute--debugging) before broadening the change.
