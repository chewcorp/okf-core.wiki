# Design decisions

The important background is a set of explicit contracts: preserve meaning rather than untouched bytes, centralize Markdown serialization, constrain attribution extraction, and migrate persistent caches deliberately. The accepted ADRs explain why these choices won; historical spikes remain evidence, not competing runtime implementations.

## Read the decision before the prototype

`docs/decisions/README.md` indexes four accepted ADRs and requires architecture work to consult them. A proposed section is discussion, not a binding rule. Each record includes rejected alternatives and a concrete revisit trigger, so a new contributor need not repeat an old comparison without changed evidence.

The documents describe the state at decision time. For example, ADR-0001 mentions a then-proposed Markdown decision that ADR-0002 subsequently accepts. Current source and the amended record take precedence over older snapshots. [Lore](lore) covers the chronological story; this page focuses on reasoning a future change must preserve.

## ADR-0001: semantics over untouched bytes

`docs/decisions/0001-supersede-round-trip-refactor-descope.md` supersedes the decision to retain hand-written splice engines. The decisive correction was separating a requirement from an implementation preference: OKF calls for preserving unknown keys and stable semantic identities, not byte-identical formatting in every untouched region.

The old comparison had treated formatter-induced churn as disqualifying. Under the corrected contract, accepting a conformant noncanonical document and converging it on its first real edit is useful behavior. That changes how the same spike measurements are scored; it does not require inventing a newly perfect serializer.

This also changes the meaning of tests. A byte-pinned snapshot can be a **drift oracle**, useful for exposing a deliberate behavior change, without being a **correctness oracle** that the new implementation must satisfy forever. `AGENTS.md` generalizes that lesson into characterization-first rules for parser/serializer deletions. Retiring a byte assertion is not permission to lose data.

## ADR-0002: one documented form

`docs/decisions/0002-canonical-serialization-form.md` accepts both format choices and their framework: semantic round trips, idempotent serialization, documented output, and convergence per document rather than a corpus-wide formatting precondition.

For YAML mutation, `ruamel.yaml` won because it preserves the relevant data model, key order and useful comments while supporting the package's Python range and date/datetime assignment. YAMLRocks' Python floor and assignment limitations mattered independently of its measured speed. Production `src/okf_core/patching.py` normalizes collections to block style with LF output on a real frontmatter change; semantic no-ops do not rewrite files, and alias-linked targeted changes are refused.

For Markdown, `mdformat` won over the tree-sitter prototype because byte-exact preservation was no longer the goal that justified native dependencies. The shared engine in `src/okf_core/markdown_engine.py` uses CommonMark plus GFM **tables**, not every GFM extension. Frontmatter stays outside that Markdown rendering boundary.

`AGENTS.md` extends this into the “one sanctioned Markdown engine” rule: use shared parse/render/escape primitives instead of adding another handwritten escaping implementation. This does **not** require one structural parser for everything. Heading-sectioned indexes and date-sectioned logs keep different structural walks in `src/okf_core/index.py` and `src/okf_core/logs.py`.

Changing canonical output later is a corpus-wide compatibility decision, not merely replacing a renderer. Consult [Markdown engine](systems--markdown-engine) and [Content patches](features--safe-editing--content-patches) before changing that contract.

## ADR-0003: narrow attribution deliberately

`docs/decisions/0003-attribution-footnote-label-charset.md` restricts recognized attribution labels to `[A-Za-z0-9-]+`. Earlier approaches tried to scan raw source and relocate code-span positions, repeatedly encountering interactions with Markdown parsing.

Current `src/okf_core/attribution.py` instead uses token scope and safe label characters. Code spans and blocks are excluded by token kind; images and alt text are deliberately outside the walk. A source cited only in image alt text can therefore be reported as unreferenced. That is a documented scope limit, not a reason to restore raw-position reconstruction.

The revisit trigger is actual demand for richer labels or alt-text attribution. See [Discovery and validation](features--discovery-and-validation) for the user-facing findings.

## ADR-0004: explicit cache migration

`docs/decisions/0004-cache-schema-versioning.md` moves database ownership into `src/okf_core/cache_db.py`. `PRAGMA user_version` and a migration registry replace per-open schema probing. Absent/uninitialized, current, outdated and unsupported-newer files are distinct states.

Ordinary opens can initialize a new/empty cache but do not migrate an existing outdated cache. `okf migrate-db` is the explicit upgrade surface. A branded `CacheDatabase` communicates that schema checking succeeded; cache problems remain separate from concept-validation problems.

The FTS index is a derived overlay, refreshed rather than treated as a core version step. Consequently, “no refresh” and “no filesystem writes” are not equivalent. [SQLite cache](systems--cache) explains the exact operational behavior.

## Evidence and learning

The replan family separates diagnosis, requirements, codebase analysis and execution plan: `docs/proposals/v0.5.0-replan/01-draft1-requirements-assessment.md`, `docs/proposals/v0.5.0-replan/02-editing-requirements.md`, `docs/proposals/v0.5.0-replan/03-codebase-analysis.md`, and `docs/proposals/v0.5.0-replan/04-milestone-plan-draft2.md`. Its historical inventory numbers are not current source measurements.

`docs/spikes/issue-117-yaml-frontmatter-editing.md` and `docs/spikes/149-markdown-round-trip.md` record experiments; `docs/spikes/148-round-trip-refactor-descope.md` records a superseded conclusion. `spike/yamlrocks/README.md`, `spike/patching_ruamel_prototype.py`, and `scripts/spikes/strategy_a_mdformat.py`/`scripts/spikes/strategy_b_treesitter.py` are comparison material, not supported alternate engines. `docs/spikes/177-postmortem-delivery-loop-design.md` remains design-only, not evidence that a scheduled postmortem service ships.

Finally, `docs/decisions/failure-ledger.md` is an append-only review-round log, not an ADR or open-defect inventory. Its third repeated bug category triggers structural investigation rather than another isolated patch. Use it to recognize recurring failure mechanisms; verify current source before presenting any recorded finding as still unresolved.
