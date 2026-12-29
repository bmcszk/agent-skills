# Stacked PRs (GitHub native)

GitHub native stacked PRs (public preview since 2026-07): an ordered chain
of PRs where each PR targets the branch of the PR below it and the bottom
PR targets the trunk. Every layer keeps its own focused diff; branch
protection, required checks, and CI run as if each layer targeted the
trunk, so no workflow changes are needed.

## The house law

- The agent opens, refreshes, and readies layers; ONLY the human merges.
  Never run `gh stack merge` (same rule as `gh pr merge`).
- Continuous work rides the stack: cut each new layer from the current
  top layer's branch while lower layers await merge. No human action is
  needed between layers; the merge is the only human gate.
- Never merge the trunk into a stacked layer: a merge commit on a layer
  breaks the stack's required linear history. Restack with the Rebase
  stack button in the merge box (server-side cascading rebase) or
  `gh stack rebase` then `gh stack push`.
- Keep trunk-side pushes to zero while a stack is open (ledger custody
  and chore commits ride the open layer's branch). A trunk move makes the
  whole stack non-linear until a cascading rebase.
- Stack merges are bottom-up and atomic downward: merging the top layer
  lands every layer below it in one operation. With the squash method the
  history is identical to merging each PR individually, bottom first.
  Merging a mid-stack layer lands the layers below and the ones above
  stay open, retargeting the trunk automatically.
- API merges of a stack MUST use the asynchronous merge endpoint; the
  legacy synchronous merge endpoints refuse stacks. UI merges are
  unaffected.

## CLI (the github/gh-stack extension)

```bash
gh extension install github/gh-stack   # once per machine
gh stack link <bottom-pr> <top-pr>     # register existing PRs, bottom to top
                                       # args: PR numbers, PR URLs, or branch
                                       # names; branch args push atomically;
                                       # branches with open PRs reuse those PRs
gh stack view                          # current-branch based: run it from a
                                       # stack branch, not the trunk
gh stack rebase && gh stack push       # restack after a trunk move or a
                                       # lower-layer change
gh stack checkout <pr-number>          # navigate to a layer's branch
gh stack submit                        # push all layers and open the PR chain
```

## Validation

The GraphQL stack field returns null for PRs whose base chain is not yet
registered as a stack - base chaining alone does NOT create one; register
with `gh stack link` (or the web UI). Verified shapes:

```graphql
query { repository(owner: "O", name: "R") { pullRequest(number: N) {
  stack { entries(first: 10) { nodes { pullRequest {
    number title state baseRefName
  } } } }
} } }
```

REST: `gh api repos/<owner>/<repo>/stacks/<n>` returns the stack object
(base ref, open flag, the PR list). Creating a stack prints its URL
(`https://github.com/<owner>/<repo>/stack/<n>`).

## Known limits

- Same-repo branches only; cross-fork stacks are unsupported.
- Not supported in GitHub Desktop.
- Public preview: behavior can change; re-verify the CLI flags before a
  bulk adoption (a flag checked at adoption time may rename).
- Auto-merge applies to the whole group below and including the layer it
  is set on.
- Bypass rules can merge only the bottom PR; a stack never merges with
  bypass as a whole.
