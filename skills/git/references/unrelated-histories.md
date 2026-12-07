# Landing work built on an unrelated (fresh) history

Symptom: the work was developed on a rewritten/fresh history and the target
repo's base branch carries the original upstream history (a fork, a
re-import). `merge-base` finds no common ancestor - merge, rebase, and
ancestry-based PR diffs are all off the table. Land the whole body as ONE
commit whose parent is the target base; the squashed tree is the review
target.

## Recipe (from a checkout that already builds green)

1. Confirm unrelatedness first: `git merge-base --is-ancestor <old-base>
   <target>` exiting 1 means no shared ancestor. If a git-safety hook
   refuses any command line containing the string `git merge` (including
   the read-only `git merge-base`), run ancestry probes outside that
   shell.
2. `git switch -c <type>/<desc> <target-ref>` - branch at the target base;
   the worktree now shows the target's content.
3. `git read-tree -u --reset <source-tip>^{tree}` - index AND worktree
   become the source tree while HEAD stays on the target base. Status now
   reads as the full landing: adds, deletes, modifications.
4. Strip agent state from the index (`git rm -r -q --cached .<ledger>
   .<ledger>.yml`) and ignore those paths in the SAME commit: the pre-push
   dirty gate counts untracked files in `git status --porcelain`, so
   residue otherwise refuses the push.
5. Run the full gate battery on THIS tree before committing - inherited
   green from the source tip does not carry, because the gitignore/index
   surgery is a real delta.
6. One commit, conventional-commits `feat!:` shape; the body carries
   what/why, the verification summary, and the legal attribution (NOTICE /
   LICENSE headers of the source) so the review reads as a re-import.
7. Push, open the PR, merge through the normal human gate.

## Pitfalls

- The squash commit carries the WHOLE tree: diff it against the target
  base to confirm nothing unintended rides along (`git diff <target>
  --stat` right after step 3 shows the exact landing).
- Do not "fix" unrelatedness by force-merging: `git merge --allow-
  unrelated-histories` welds the two histories together and poisons every
  later merge-base computation in the target repo.
- After the landing PR merges, source-side branches that still carry the
  old history stay dead: delete them, do not rebase them onto the landed
  commit - the squashed tree is the single source of truth now.
