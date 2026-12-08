# Closure gates contract

Read when closing any bean (`beans update -s completed`) or when a
closure was rejected. The body lists the gate per type; this file
carries the worked contract: exact section shapes, commands, and the
type-specific proof.

## Proof of Work shape (every type)

A bean cannot close without a `## Proof of Work` section in its body.
The section is the evidence the verify gate ran, separate from
`## Summary of Changes` (which records what changed). It contains, at
minimum:

- The exact commands run (build, test, lint, smoke check -
  whatever applies).
- The observed result for each command (exit status, key signal:
  counts, pass/fail, output fingerprint).
- The type-specific proof below, in addition to the project's own gates.
- A `Residual:` line - named leftovers, or `none`.

## Type-specific proof

- **Task:** at least one working unit test covering the behavior the
  bean changed, shown with its pass output. Plus lint and the project's
  checks.
- **Bug:** two parts. Dev gates: a test that reproduces the bug (red
  before the fix, green after), lint, and the project's checks. Bug
  gone: a manual check or an E2E test of the original failure, shown
  with its output. A bug is a leaf and closes as one chunk.
- **Feature:** every child task is `completed` or `scrapped` (same
  command as the epic check below), and the Proof of Work shows a
  manual test or an E2E/BDD test of the use case passing (scenarios in
  Given/When/Then naming or structure).
- **Epic:** see "Epic closure" below.
- **Milestone:** every epic under it is `completed` or `scrapped`
  (`beans list --json --parent <milestone-id> --no-status completed
  --no-status scrapped` prints nothing), and the Proof of Work names
  the shippable checkpoint check that passed.

If `## Proof of Work` is missing, the closure is rejected. Append it
first, then mark completed:

```bash
beans update myproj-a3x1 --body-append "## Proof of Work
<build>    → exit 0
<test>     → PASS (148s)

Residual: none."
beans update myproj-a3x1 -s completed
```

Placeholders stand for the project's own entry points; an example
never presumes a stack. The verify gate itself stays binding: red
gate = fix the root cause; cannot verify = leave `in-progress`.

## Epic closure

An epic cannot be closed while any of its features, bugs, or tasks
are still open. A goal epic also cannot be closed without full
end-to-end tests plus `## Proof of Work`. A bugs or tooling epic closes
once all children are closed, each with its own proof; it needs no extra
E2E run. Gate:

- **No open children.** Every feature, bug, and task under the epic
  must be `completed` or `scrapped` before the epic itself can move to
  `completed`. Check with:

  ```bash
  # Find any non-terminal child of the epic
  beans list --json --parent myproj-epic --no-status completed --no-status scrapped
  # Empty output → safe to close the epic.
  ```

- **Goal epic only: full end-to-end tests + `## Proof of Work`.** The epic's proof
  is integration-level: evidence the goal as a whole was reached
  end-to-end. Append a `## Proof of Work` section whose commands
  cover:

  - The full test suite (unit + integration + e2e, where they
    exist).
  - End-to-end / smoke checks that exercise the goal as a user
    would (browser, CLI invocation, API roundtrip, etc.).
  - For build/deploy epics, the live artifact and its reachable URL
    or version.

A goal that says "ships feature X" without exercising X end-to-end
is not proven. No e2e harness exists? Say so under `Residual:` with
the reason - silent omission is a violation.

## Repo lint conformance (gate restructure)

A repo beans lint written before the milestone layer or the epic kind
tags rejects a conformed ledger and, wired into a pre-push hook, blocks
the ledger push itself after the restructure. When the structure law
conflicts with a repo lint rule: delegate a worker to rewrite the gate
to the law (keep every unrelated check - this is gate conformance, not
suppression) and downgrade violations on terminal (completed/scrapped)
beans to warnings - history must never block a push. Diff the gate
change yourself before committing it.
