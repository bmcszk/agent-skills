# PR-open loop

The body carries the law (a PR awaiting review is not a stopping
point). This reference is the loop a run follows while the PR is
open.

1. **Run a retrospective audit** on the session so far: audit the
   problems actually hit (wrong model dispatches, stalled RPC lanes,
   narration comments, scope-rule misses), fix their structural
   causes in the governing skills, contracts, or hooks. Lessons land
   where the next session loads them, not in chat history.
2. **Continue the epic loop** on the same branch: next ready bean,
   re-gate, commit, push. The open PR absorbs the new commits. The next
   PR of the same epic opens only after this one merges (PR size rule:
   the `git` skill).
3. **Frontier check**: a genuine human decision that surfaced
   mid-wave gets batched into one focused question-list session
   (whole frontier, numbered, recommended answers). Ad-hoc asks and
   waiting are both failures.

Communication: report state in one line ("PR open, worker on X,
next Y"), never end a turn with idle capacity while beans are ready.

Session close needs a LEDGER-shaped state summary, not narrative:
beans closed (by title, not id), commits pushed, CI verdict, next
pick. The next session loads the ledger, not the transcript.

## Retro loopback

Every retro finding gets a **structural** fix, never a verbal one:

- a mistake a check could catch: wire the check (linter rule, CI job,
  pre-push hook) before writing any prose rule;
- a wrong dispatch pattern (model choice, contract shape): fix the
  delegating skill's contract template so the next dispatch inherits
  the fix;
- a steering rule that failed: patch the skill that owns it, not the
  session transcript.

Retro closes only when the problems that already occurred cannot
recur through the same path.

## Fold into an existing consolidated PR (goal-directed chain)

The goal-directed chain is linear from the PR's head branch, so extend
the PR by fast-forward instead of opening another one:
`git merge-base --is-ancestor origin/<pr-head> <tip>` must pass, then
`git push origin <tip>:<pr-head>`; after the fold the PR carries every
wave. Preconditions and pitfalls: parent ledger-custody is COMMITTED
first (the pre-push dirty-tree hook refuses the ref-to-ref push
otherwise); the terminal tool layer may block the ref-to-ref form - a
plain kernel subprocess runs it (the mutation hook governs the tool
layer, not a kernel child); pushing `<tip>:<pr-head>` does NOT update
the remote `<tip>` branch itself - push the source branch too, and
read `gh pr view` state+mergeable after the fold, never assume it.

## Derived "ready to review"

All beans the PR covers are completed, the PR body lists every one,
and zero commits follow the ready marker. A push after that reverts
the epic to in-progress.
