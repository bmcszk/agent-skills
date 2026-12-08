<!--
Skeleton for coder dispatch contracts: branch check, operative rulings,
hard rules, incremental lane log, sentinel. Embed the Hard rules block
VERBATIM in every dispatch contract (tracker ban, git-reset ban,
TDD-first): a hand-written contract that drops the block hands workers
ledger access; the observed residue is worker self-closes without PoW
and junk `beans create` twins - a contract carrying the block verbatim
produced none (two waves compared in one session).

This is a project-coupled template: the dispatch invocation, lane log
paths, and gate commands are examples to adapt to the runner's own
delegation API and project gates.
-->
# Coder dispatch contract template

Copy per task; fill the <placeholders>. Adapt the dispatch invocation to
the runner's delegation API and the gate commands to the project's
checks.

---

# Contract: <repo> wave <N> task <task title>

You are the coder for bean <bean title>. Branch: `<branch>` (stacked on <base> tip;
verify `git branch --show-current` + `git log --oneline -1`; STOP if anything else).

Read fully before editing:
- <each skill path from the bean's ## Skills for coder - pass the PATH and instruct
  "read fully before editing"; a summarized skill is a gap the linter cannot see>
- The bean `<ledger>/<file>.md` - its "Write-back rulings" / "Decision resolved"
  sections are OPERATIVE and override stale body text.
- The upstream wave logs your dependencies produced: `<agent-state>/lane/<epic>/<task>-wave.log`
  (their handoff sections are binding).

## Scope
1. <deliverable - each item carrying the governing ruling and concrete file anchors>

## Hard rules (binding)
- TDD RED-first (dated in the lane log before the fix goes green). No lint
  suppressions, no deleted assertions, no weakened budgets; wrap errors per the
  project's convention; interfaces declared at the consumer; no compile-time
  asserts; no mocks beyond the real injection seams; comments none by default.
- Do NOT edit `<ledger>/`, run any tracker command (the PARENT closes the bean -
  a worker self-close is audited against the parent's own gate run and counts as
  a contract violation), edit LICENSE/COPYING/NOTICE/README, the lint config,
  `.githooks`, or the repo's protected docs.
- `git reset` forbidden in any form. No force push, no amend of pushed commits.
- If a dirty-tree pre-push hook refuses on parent-owned ledger dirt: stash
  EXACTLY those paths, push, pop, verify byte-identity - disclose the maneuver in
  the lane log (the stash-park maneuver).
- Checkpoint commits (conventional messages), gates green between them.

## Gates (record every run in the lane log - INCREMENTALLY, one section per slice)
1. RED dated, then GREEN, per behavior
2. build + vet + lint (0 issues) + full test suite green
3. `git push -u origin <branch>`; `git ls-remote origin <branch>` == local HEAD

## Deliverable + sentinel
Append progress to `<lane log>` INCREMENTALLY (one section per slice, never one
giant append at the end - a worker that writes the whole log at the end loses the
record exactly when it dies). Finish by appending the single line `TASK-DONE` as
the last line.
