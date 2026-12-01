# Workflow Patterns

Recipes for using beans. The rules, lifecycle, and closure gates live in
the parent `SKILL.md`; this file is the **how**.

## Start work on a bean

```bash
# 1. Find what's ready (post-triage)
beans list --json --ready

# 2. Claim
beans update myproj-a3x1 -s in-progress

# 3. Implement
# ...

# 4. Check off acceptance criteria
beans update myproj-a3x1 \
  --body-replace-old "- [ ] Write test" \
  --body-replace-new "- [x] Write test"

# 5. Append Proof of Work - the closure gate (required contents: SKILL.md)
beans update myproj-a3x1 --body-append "## Proof of Work

\
make vet   → 0\n\
make test  → PASS\n\
make lint  → 0 issues

Residual: none."

# 6. Close
beans update myproj-a3x1 -s completed
```

## Create an epic with features and tasks (draft-first)

Tree shape and epic kinds: parent `SKILL.md` (Tree structure). The
whole tree starts in `draft` and is triaged in waves: epic first
(research the goal), then each feature, then each task.

```bash
# Goal epic - starts in draft, tagged with its kind
beans create "Auth system overhaul" -t epic -p high -s draft --tag goal
# → myproj-auth1

# Feature (use case), then its tasks
beans create "User signs in with OAuth" -t feature -s draft --parent myproj-auth1
# → myproj-feat1
beans create "Add OAuth provider"  -t task -s draft --parent myproj-feat1
beans create "Wire auth into API"  -t task -s draft --parent myproj-feat1
```

**Rule:** scope each task so one entry-level worker agent completes it
without asking questions. If a task grows past ~3 acceptance criteria,
split it into sibling tasks under the same feature. Acceptance criteria
stay as checkboxes in the task body. The CLI rejects a task under a task
or under a bug.

## Retype an existing tree (house hierarchy changes)

When a bean `type` is retired (house rules evolve), migrate existing data
with the CLI, never by editing `.beans/*.md`: `beans update <id> -t <new-type>`
per bean, then `beans check` on every affected store and re-verify one
parent/child link per level (the link rules accept the new combo or they
don't. Check. If a type was also documented, update the
documentation and the data in the same change; a documented hierarchy that
the live store contradicts sends the next triage down the old path.

## Found a bug: document, then triage

Stop. Do not write a fix yet.

```bash
beans create "CRS pending OR completed matches 0" -t bug -s draft --parent <bugs-epic-id> --tag found-in-test
# → myproj-xxxx
# No bugs epic under the milestone yet? Create it first, as a draft:
#   beans create "Bugs" -t epic -s draft --tag bugs --parent <milestone-id>

beans show myproj-xxxx --body-only
```

Put in the draft body (via `--body-append` / `--body-replace-*`):

- Expected vs actual
- Stack, org, ids, times
- Evidence paths (`raw/NN-….log`, worker log)
- Open questions

Then triage (research the serving contract and the client) - delegate
to the best available research subagent with the strongest currently
reachable model (see **Who triages (binding)** in the parent
`SKILL.md`). Only then:

```bash
beans update myproj-xxxx -s todo
beans update myproj-xxxx -s in-progress
```

## Process-violation beans: root cause is the skipped step, not the symptom

When a shipped deliverable violates standing rules (style skills never
passed to the worker, comment rules breached), the cleanup bean records
BOTH layers:

- **Finding** - what shipped wrong, exact files.
- **Root cause** - which lifecycle step was skipped (usually: no
  `## Skills for coder` at triage, so the worker contract carried no rule
  paths and gates could not catch style).

Then close the loop on the artifact itself: triage read-only with the rules
skill LOADED so triage produces per-line verdicts (delete vs keep, and a
grep of sibling files to check whether the pattern is repo-wide local
style - local style wins over the abstract rule), promote, and dispatch
the coder with the skill path named as BINDING plus the verdict list.

The cleanup bean's PoW must include the rule-level check (e.g. a narration
grep returning 0), not just build/test gate colors - a style-cleanup bean
that only proves "tests pass" has not demonstrated its own AC.

## Find blocked work

```bash
beans list --json --is-blocked
```

## Slice close-out on a big task

When a task's ACs are too big for one burst, claim it `in-progress`, land
each independently-green slice as its own commit, and append a
`## Progress log` entry to the bean body per slice (what landed, gates
colors, what remains). The bean stays `in-progress`: a task closes only
when every AC checkbox is real or a superseded-AC note records where an
AC moved and why. A partial close buries which parity evidence exists; the
log keeps the next session's entry point exact.

## Releases and version checkpoints (`milestone`, optional)

The `milestone` type is a first-class ROOT: a shippable checkpoint ("v1
works as a user") that groups epics, at most one per kind (goal, bugs,
tooling). It is optional - use one when the project is a versioned
product; without one, the epics are parentless. Milestones cannot have
parents (CLI rejects any parent).

```bash
beans create "v1: game playable start-to-finish" -t milestone -s draft
beans create "v1 goal" -t epic --tag goal --parent <milestone-id>
beans create "v1 bugs" -t epic --tag bugs --parent <milestone-id>
beans create "v1 tooling" -t epic --tag tooling --parent <milestone-id>
beans list -q --parent <milestone-id> -t epic --tag bugs   # 0 or 1 ids
beans update myproj-a3x1 --tag rel-v1   # tags still fine for loose grouping
beans list --json -S "rel-v1"
```
