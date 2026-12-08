<!--
Skeleton for coder dispatch contracts: branch check, operative rulings,
hard rules, incremental lane log, sentinel. Embed the Hard rules block
VERBATIM in every dispatch contract (tracker ban, git-reset ban,
TDD-first): a hand-written contract that drops the block hands workers
ledger access; the observed residue is worker self-closes without PoW
and junk `beans create` twins - a contract carrying the block verbatim
produced none (two waves compared in one session).
-->
# Coder dispatch contract (pi_launch wave template)

Copy per task; fill the <placeholders>. Dispatch shape that pairs with it:
`pi_launch(worker_type="coder", model="_worker", task_slug=<lane>-<task>[-attempt],
contract_path=<this file>, require_edit=<lane log>, require_sentinel=TASK-DONE,
min_tool_calls=15-20, max_nudges=3)`.

---

# Contract: <repo> wave <N> task <task title>

You are the coder for bean <bean title>. Branch: `<branch>` (stacked on <base> tip;
verify `git branch --show-current` + `git log --oneline -1`; STOP if anything else).

Read fully before editing:
- <each skill path from the bean's ## Skills for coder — pass the PATH and instruct
  "read fully before editing"; a summarized skill is a gap the linter cannot see>
- The bean `.beans/<file>.md` — its "Write-back rulings" / "Decision resolved"
  sections are OPERATIVE and override stale body text.
- The upstream wave logs your dependencies produced: `.hermes/lane/<epic>/<task>-wave.log`
  (their handoff sections are binding).

## Scope
1. <deliverable — each item carrying the governing ruling and concrete file anchors>

## Hard rules (binding)
- TDD RED-first (dated in the lane log before the fix goes green). No `//nolint`,
  no deleted assertions, no weakened budgets; errors wrapped with `%w`; interfaces
  declared at the consumer; no compile-time asserts; no mocks beyond the real
  injection seams; comments none by default.
- Do NOT edit `.beans/`, run any `beans` command (the PARENT closes the bean — a
  worker self-close is audited against the parent's own gate run and counts as a
  contract violation), edit LICENSE/COPYING/NOTICE/README, `.golangci.yml`,
  `.githooks`, or the repo's protected docs.
- `git reset` forbidden in any form. No force push, no amend of pushed commits.
- If the dirty-tree pre-push hook refuses on parent-owned `.beans/` dirt: stash
  EXACTLY those paths, push, pop, verify byte-identity — disclose the maneuver in
  the lane log (the stash-park maneuver).
- Checkpoint commits (conventional messages), gates green between them.

## Gates (record every run in the lane log — INCREMENTALLY, one section per slice)
1. RED dated → GREEN per behavior
2. `go build ./... && go vet ./... && golangci-lint run ./... (0 issues) && go test ./... -count=1` green
3. `git push -u origin <branch>`; `git ls-remote origin <branch>` == local HEAD

## Deliverable + sentinel
Append progress to `<lane log>` INCREMENTALLY (one section per slice, never one
giant append at the end — a worker that writes the whole log at the end loses the
record exactly when it dies). Finish by appending the single line `TASK-DONE` as
the last line.
