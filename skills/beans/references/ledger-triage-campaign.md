# Ledger-scale triage campaign

Read when triaging a whole ledger (every open entry at once) or
auditing a wave of closures. Ledger scale breaks the one-entry
workflow in specific ways; this is the campaign recipe and the laws
its steps carry.

## Shape of the campaign

- Batched read-only child wave: children of roughly four entries
  each, bounded wall time per child, driven by a marker-gated
  resumable driver so an interrupted wave restarts at the last
  marker, not at entry one.
- The parent is the sole writer: children report findings, the
  parent edits. Two writers on one ledger entry race and the loser's
  correction silently vanishes.
- Follow the fix pass with an independent verification wave and
  budget for a meaningful wrong-finding rate: the fixers and the
  verifiers must not share assumptions, or the verification
  rubber-stamps the same error twice.
- The ledger linter is the gate: no entry leaves the campaign while
  the linter reports it.
- Harden open questions into stamps: an open question that survives
  a campaign becomes a definite checked state or it re-opens the
  same debate next campaign.

## Stamps never outrun edits

A fix note describing the correction is not the correction: the
operative body text must change in the same pass, and a later wave
must prove the change landed. A stamp recorded while the body still
reads the old way produces a ledger where every record claims a fix
and nothing is fixed.

## Session-resume reconciliation

On resume, reconcile stale in-progress claims against merged
history before continuing: sweep same-title duplicates (a resume
that re-creates entries doubles the wave), read the landed-as
verdict for each claimed entry, and cite `git log -S` on the entry's
key symbol when the ledger record and the history disagree. The
ledger is a claim about history; history wins.

## Structural conformance campaigns (shape fixes)

- Probe ONE flip per class before bulk-running (`--parent`, `--tag`,
  status) and verify each on disk with `beans show --json` - the CLI
  echoes success on no-ops, so the echoed confirmation is not proof
  the flip landed.
- Feature-under-feature is illegal: a parentless feature whose scope
  is one chunk converts in place (`update -t task`) instead of hunting
  a parent that cannot take it.
- Run the repo's beans lint BEFORE the restructure's push: pre-push
  hooks commonly run it, and a lint rule staler than the owner's law
  blocks the push after the ledger is already edited. Conform the gate
  (delegated worker), not the ledger.
- After a squash-merge that carried ledger custody, master-side
  appends to the same bean file conflict on the next rebase -
  union-resolve both sides' sections and continue; neither side's
  content is optional.
- Owner structure directives land as: epic kinds ruled from body
  content, the milestone retitled to the owner's goal text, exactly
  one in-progress epic (the one whose tree holds the in-progress
  leaves), parentless leaves re-homed by content, terminal history
  downgraded to warnings.

## Owner shape redefinition

When the owner redefines the ledger shape (e.g. "one milestone, one goal -
<deliverable>"): retitle the milestone to the goal text and re-home the
epics; audit kind tags and parentage across the whole ledger before
restructuring; flip statuses so exactly ONE epic is in-progress - the one
whose tree holds the in-progress leaves.
