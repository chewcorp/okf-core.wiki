# Development workflow

The repository separates planning, implementation quality, acceptance verification, and human merge approval. Follow the issue's scope and accepted decisions first; the milestone automation adds a bounded delivery loop, not authority to bypass those gates.

## Start from a fresh issue branch

`AGENTS.md` makes three rules explicit for automated agents:

1. **Do not merge pull requests.** Do not call any PR merge API or CLI command; the human reviewer approves and merges manually.
2. **Do not force-push**, using either `git push --force` or `--force-with-lease`. Push new commits when updates are needed.
3. **Start each issue on its own branch**, freshly created from `origin/main`, rather than reusing another issue's feature branch:

```sh
git fetch origin main
git checkout -b <branch-name> origin/main
```

These are agent-only restrictions, not a prohibition on normal human Git workflows (`AGENTS.md`). An implementor fixing review findings continues on the existing issue branch and makes new commits instead of amending past rounds (`.claude/agents/milestone-implementor.md`).

## Plan against decisions and current code

Read `AGENTS.md` and `docs/decisions/README.md` before architectural choices. Accepted ADRs are binding; a proposed section is not. Divergence from accepted decisions is a review finding, not implementor discretion (`.claude/agents/milestone-reviewer.md`). Historical evidence can explain a choice without describing today's implementation; use [design decisions](background) and the current [Markdown engine](systems--markdown-engine) together.

The planner reads the issue, comments, prerequisites, relevant source, and the editing requirements registered in `docs/decisions/references.md`. Its output identifies blockers, ordered subtasks, likely files, acceptance criteria, and resolved questions. Public API, CLI, configuration, or on-disk-format changes require two genuine alternative designs and a concrete explanation of the rejected tradeoff; a change without that public-contract surface explicitly notes why alternatives are omitted (`.claude/agents/milestone-planner.md`).

Implement with focused helpers and thin CLI adapters, checking complexity while restructuring is still cheap (`AGENTS.md`). For actual behavior delivery, align tests, user documentation, and the changelog, then run the applicable checks described in [testing](how-to-contribute--testing) and [tooling](how-to-contribute--tooling).

## Understand the milestone loop

`.claude/skills/deliver-milestone/SKILL.md` is for driving a whole named milestone, not a single one-off issue. It refreshes open issues and dependencies before every issue and works exactly one issue through merge before starting another branch or PR. If no issue is eligible, it reports the dependency blockage.

Its ordered gates are:

1. Planner establishes the approach and criteria.
2. Implementor changes the issue branch and returns branch, commits, summary, and check results.
3. A nonempty file-scoped diff in `src/okf_core/patching.py` triggers an extra concurrency review before normal review. Despite that narrow automatic trigger, ordinary review covers the envelope and its callers wherever the code now lives, including `src/okf_core/change_envelope.py` (`.claude/agents/milestone-reviewer.md`).
4. Reviewer checks correctness, architecture, tests, documentation, and CI.
5. Approver independently fetches the issue and verifies each acceptance criterion, rather than rubber-stamping the plan or review (`.claude/agents/milestone-approver.md`).
6. Open the PR, address feedback, and wait for confirmed human-approved merge.

## Bound repeated review failures

`request_changes` sends concrete findings back to the implementor, with a five-round cap before escalation. The supervisor tracks each round's bug categories in context only. A category repeated in adjacent rounds triggers a diagnostic that recommends a shared root cause and structural fix, not code; the skill requires surfacing this before the five-round cap (`.claude/skills/deliver-milestone/SKILL.md`).

The human chooses whether to restructure. Approval returns to planning with the recommendation and resets round history. Declining continues the existing loop under its cap without repeatedly asking about the same category. A structural-fix re-review must inspect sibling code paths, not just the previously reported site (`.claude/agents/milestone-reviewer.md`).

Separately, the reviewer alone appends one line per `request_changes` round to `docs/decisions/failure-ledger.md`: `date | issue | round | bug_category | one-line finding`. This is the reviewer's sole write exception. A category's third occurrence across issues triggers a structural issue rather than another isolated point-fix (`docs/decisions/failure-ledger.md`).

## Hand off without claiming merge

PR bodies explicitly connect issues, and agent/Copilot approval never replaces the human gate (`AGENTS.md`). Incoming review comments receive delegated investigation before a fixed/not-fixed verdict; silence is not merge evidence. The milestone loop only advances after GitHub reports merge, discards that issue's working detail, and rediscovers scope (`.claude/skills/deliver-milestone/SKILL.md`). Release work is a separate human-merged PR; see [releases](deployment).
