---
name: beans
description: >-
  Beans task management CLI: create, list, update, close tasks/bugs/features
  alongside your code. Flat-file issue tracker for humans and agents. Every
  new bean starts as `draft` and must pass deep-research triage before
  promotion to `todo`. If you find a bug, document it as a draft, triage
  first, do not patch first. Tree structure: milestone (optional) -> epic
  (kinds goal, bugs, tooling; one in progress at a time) -> feature (use
  case) -> task (one worker chunk); bugs are leaves. Rule: cite
  beans by title in every human-facing artifact (chat, commits, PRs, docs);
  bean IDs appear only inside CLI commands. Use when you need to track work
  items, create tasks, manage bugs, organize epics, or query project state
  from the CLI.
metadata:
  risk: none
  source: community
  date_added: '2026-05-12'
---
# Beans - Task Management

> CLI-based, flat-file issue tracker. Tasks live in `.beans/` as Markdown files, version-controlled alongside your code.

**Repo:** <https://github.com/hmans/beans>

Install, `beans init`, and agent-integration steps live in
[`references/setup.md`](references/setup.md).

## When to Use This Skill

- Managing project tasks, bugs, features from the CLI
- Letting coding agents track their work
- Creating, listing, updating, and closing beans
- Organizing work with milestones, epics, features, tags, priorities
- Querying project state with `beans list` filters

## Referencing beans (binding: chat, commits, docs)

Never write a bean ID as bare text in user communication, commit messages,
PR bodies, or any documentation. IDs are opaque to readers, titles are not.

- Text and docs: bean title ("OAuth login with PKCE"); the ID may appear
  only inside a link href
  (`[OAuth login with PKCE](.beans/myproj-a3x1--oauth-login-with-pkce.md)`).
- Commit trailer: `Refs: "OAuth login with PKCE"`
- A rule recorded as chat-only leaks into docs on the next file-writing
  task: apply it to EVERY artifact in one motion, and grep the touched
  tree for the ID pattern before pushing to catch stragglers.

## Workflow Model

The lifecycle has levels (milestone → epic → feature → task/bug,
milestone optional) and a strict status progression. Read this
section before creating beans.

### Tree structure

Bean `type` values are `milestone` / `epic` / `feature` / `task` / `bug`.

| Level | What it represents | Bean `type` | Children |
|---|---|---|---|
| **Milestone** (optional) | Groups epics. Holds at most one epic of each kind. Root only. | `milestone` | epics |
| **Epic** | Required parent of every feature, bug, and task. Parentless only when there is no milestone. Carries one kind tag. | `epic` | features, bugs, tasks |
| **Feature** | A business requirement written as a use case or user story. | `feature` | tasks |
| **Task** | A dev chunk for one worker agent (coding, testing). Acceptance criteria are checkboxes inside it. | `task` | none |
| **Bug** | A defect fixed directly as one chunk. | `bug` | none |

Epic kinds, set at create time with `--tag`:

- `goal`: the project goal. Holds features, which hold tasks. Its
  `## DECIDED` section records program-level re-scope rules, never a
  milestone or a side file.
- `bugs`: holds bugs and tech-debt tasks. A bug too big for one chunk
  becomes a feature in this epic.
- `tooling`: holds tasks for tool, skill, and process improvements.

The CLI does not enforce one epic per kind per milestone. Check before
you create one: `beans list -q --parent <milestone-id> -t epic --tag
<kind>` prints 0 or 1 ids.

Which type to pick:

- Business requirement or user story: `feature` under the goal epic.
- Defect: `bug` under the bugs epic. Too big for one chunk: `feature`.
- Dev chunk for one worker agent: `task`.
- Tech debt: `task` under the bugs epic.
- Tool, skill, or process improvement: `task` under the tooling epic.

Structure law: run the tree as **milestone → epic(kind) → feature → task**, bugs as leaves. Every epic carries exactly one kind tag (`--tag goal|bugs|tooling` - an epic without one is a structural defect) and is parented under a milestone; every feature, bug, and task has a parent - a parentless leaf is a structural defect, and a feature is never a child of a feature (a completed `feature` that is really one chunk converts in place with `update -t task` to sit under its feature). An epic promoted to todo carries an `## Acceptance criteria` section (repo lints check for it). When the owner redefines the shape, restructure the whole ledger to the
new shape instead of keeping legacy eras as parallel active structure;
the restructure campaign procedure: [references/ledger-triage-campaign.md](references/ledger-triage-campaign.md).

The hierarchy is enforced by the `parent` field and by the CLI, which
REJECTS illegal parent/type combos at create time. Matrix from beans
v0.4.2 source (`ValidParentTypes` in `internal/beancore/links.go`; the
CLI error is ground truth over any documented convention, so probe one
throwaway create per level before a bulk import): `milestone` parent ∈
{} (root only); `epic` parent ∈ {milestone}; `feature` parent ∈
{milestone, epic}; `task`/`bug` parent ∈ {milestone, epic, feature}; a
`task`/`bug` can NEVER be a parent (a task under a bug is refused).
Probed: bug under epic OK, bug under feature OK, task under feature OK.
A flat task that later needs bean children converts in place: `beans
update <id> -t feature` flips the type and keeps id and history. Scrap
only dead goals.

Bulk-import recipe (ids are CLI-generated, so never assume them): create
ALL beans in pass 1 recording returned ids to a map; wire `--parent` /
`--blocked-by` in pass 2 from the map. If any type/parent error rejects
part of a batch, re-run as an idempotent repair script that reads the id
map and skips already-created beans.

```
milestone (optional, root)
├─ epic [goal]
│  └─ feature (use case)
│     └─ task (worker chunk)
├─ epic [bugs]
│  ├─ bug
│  ├─ task (tech debt)
│  └─ feature (bug too big for one chunk)
│     └─ task
└─ epic [tooling]
   └─ task
```

### Session law: one epic in progress

Only one epic is `in-progress` at a time. Loop on it until its goal is
reached or scrapped; `beans list --ready` is the heartbeat. A bug or
tooling idea found during work goes to the bugs or tooling epic of the
same milestone as a `draft` and waits. If that epic does not exist,
create it as a `draft` first. PR size follows the triage estimate (step
3 of Triage); the PR rule lives in the `git` skill.

### Status progression: every bean starts as `draft`

**Default initial status: `draft`.** No bean is created directly as
`todo`. A bean must pass triage (deep research) before it is
actionable.

```
draft  →  todo  →  in-progress  →  completed
                 ↘  scrapped
```

- **`draft`** - needs triage. Research it before promoting. The body
  holds the question, links, unknowns, and the result of triage research.
- **`todo`** - actionable. Triage answered: scope is clear, acceptance
  criteria are written, references exist. Ready to claim.
- **`in-progress`** - claimed. Exactly one agent or human at a time.
- **`completed`** - verified. Body has `## Summary of Changes` + `##
  Proof of Work`.
- **`scrapped`** - killed. Body has `## Reasons for Scrapping`.

`beans list --ready` returns `todo` and `in-progress` beans. If you
find yourself about to claim a `draft`, you skipped triage - go back.

### Triage = deep research

A `draft` bean is a hypothesis. Before flipping to `todo`, the agent
or human triaging it must:

1. **Re-read the original request** - what is actually being asked?
2. **Deep research** - read the affected code, relevant docs, spec,
   prior art. Use online research (web search, Context7, vendor docs)
   when in-repo evidence isn't enough. Cite sources in the body.
3. **Scope the work** - split into tasks. A requirement that is one fat
   bean is a smell; it should be a feature + child tasks. Write one line
   `Estimate: <N>h human dev` in the body of every bean you promote
   (task, bug, feature, epic). A feature or epic estimate is the sum of
   its children; update it when children change. A draft without the
   line is not ready for `todo`.
4. **Write acceptance criteria** - `- [ ]` checkboxes an outside
   reviewer can independently verify. A task is one worker agent run,
   and each criterion has a check the worker can run. No fixed count.
   Split a task into sibling tasks under the same feature when its
   criteria serve different user goals, when the owner would rank them
   differently, when the worker cannot run one check for them, or when
   its estimate is too big for one run. A long list is a sign to look
   for a split, not a limit.
5. **Discover skills for the coding agent** - when the leaf will be
   implemented by a coder, scan the project's and the user's skill roots
   (`.agents/skills/`, `~/.agents/skills/`, and any agent-specific
   skill directory the runtime uses)
   and match by skill **description** to this stack and task. Write
   them into the bean body as:

   ```markdown
   ## Skills for coder

   - `~/.agents/skills/<name>/SKILL.md` - why this leaf needs it
   ```

   Do not hardcode a language or project pack. Re-discover per leaf.
   Coding tasks without this section are not ready for `todo`.
   Passing a skill means naming its PATH in the dispatch and instructing
   the worker to read it fully before editing. Summarizing the skill's
   rules into the task context is NOT passing it: the summary drops
   whatever the summarizer did not think to include, and that gap is
   how a purged rule class re-ships under green gates. Skill rules a
   gate must verify get copied into the contract as explicit checkable
   items - build/lint/gofmt stay green while style rules are violated,
   so an unchecked style rule ships broken.
6. **Identify blockers and dependencies** - `--blocked-by` on children
   that can't start yet.
7. **Promote** - `beans update <id> -s todo` only when the body is
   research-backed, acceptance criteria exist, skills for coder are
   listed when coding will happen, and the bean is small enough to claim.

A `draft` that surfaces unanswerable questions is scrapped with the
questions written into `## Reasons for Scrapping`.

#### Who triages (binding)

Triage is done by the **best available research subagent**, not by
whoever happens to be around and not by the main session skimming the
ticket:

- **Pick the strongest available model dynamically at triage time** - query the agent runtime's own model-selection mechanism (its model
  list, router, or provider catalog) for the best currently-reachable
  reasoning model, and delegate to it. Do not hardcode a model name:
  the best choice changes over time and what is reachable varies per
  setup.
- The triage subagent works **read-only on the repo** (research, not
  implementation) and writes its findings into the bean body.
- Triage output contract - the draft body must end up with:
  1. **Root cause / answer to the open question** - with file:line
     references or cited URLs; "unknown" is not a triage result.
  2. **Local research** - affected code paths, configs, contracts read
     and summarized with paths.
  3. **Online research** - upstream docs/issues/specs consulted when
     in-repo evidence is insufficient; links recorded.
  4. **Scope** - tasks split so one worker agent delivers each, with
     blockers wired via `--blocked-by`, and the estimate line.
  5. **Acceptance criteria** - `- [ ]` checkboxes, independently
     verifiable. When the change touches error handling or a fallback
     path, add a before/after table: each path that reaches the change,
     its result before, its result after. Add the criterion "every input
     that succeeded before still succeeds" unless the request says
     otherwise. When the change adds a side effect on shared state (a
     cache, an index, a queue, a file), list every other writer of that
     state, scheduled jobs included, and cite the config that shows
     which of them run in production.
  6. **Skills for coder** - when the leaf is for a coding agent:
     `## Skills for coder` with discovered skill paths (see triage
     step 5). Skip only for pure docs/ops leaves with no code edits.

Only when these are in the body may the triager run
`beans update <id> -s todo`. A `todo` bean whose body lacks root cause
or acceptance criteria is a triage failure - send it back to `draft`.
A coding leaf without `## Skills for coder` is also a triage failure.

### Found a bug (binding)

**If you find a bug, it needs to go through the correct beans process. It has to be documented, triaged first.**

Do not patch first. Do not jump to `todo` or `in-progress`. Do not "just fix it" because the test caught it.

1. **Stop coding.** Keep the evidence (httpyac logs, worker logs, failing test output).
2. **Document** - `beans create "<short title>" -t bug -s draft --parent <bugs-epic-id>` (no bugs epic in this milestone: create it first as a `draft`, see Session law). Body: what failed, expected vs actual, ids, times, stack, evidence paths.
3. **Triage** - deep research (code, contract, docs). Write acceptance criteria. Split if needed. Then `beans update <id> -s todo`.
4. **Claim** - only after triage: `beans update <id> -s in-progress`. Then implement.

A live mismatch is still a `draft` until triage says it is a real, scoped, actionable bug. Wrong env, empty data, or an unsupported type is not a silent code change.

Recipe: [`references/patterns.md`](references/patterns.md#found-a-bug-document-then-triage).
Reopen flow: [`references/reopen-pattern.md`](references/reopen-pattern.md).
Code-fix bean creation: [`references/all-code-delegated.md`](references/all-code-delegated.md).

## CLI Commands

Every subcommand and flag is documented in
[`references/cli.md`](references/cli.md). This section indexes the
four commands most sessions use.

| Command | When to reach for it |
|---|---|
| `beans prime` | Session start - load the project's current bean state. |
| `beans list --json` | Browse / filter. `--ready` for post-triage work, `-s draft` for triage queue, `--no-parent` for top-level (epics). |
| `beans create` | New bean. Default `-s draft`; promote with `update -s todo` after triage. |
| `beans update` | Claim, progress, append PoW, close. Use `--body-replace-old/new` for targeted edits, `--body-append` for `## Summary of Changes` and `## Proof of Work`. |
| `beans show` | Inspect. `--body-only` for piping, `--etag-only` for safe concurrent updates. |

On-disk file format (frontmatter, filename convention, field schema):
[`references/bean-file-format.md`](references/bean-file-format.md). The
CLI owns that file - never hand-edit `.beans/*.md`.

CLI failure modes: [references/failure-modes.md](references/failure-modes.md).
Ledger-scale triage (a whole ledger at once) or closure audits:
[references/ledger-triage-campaign.md](references/ledger-triage-campaign.md).

### Write-back comments (audit verdicts, review notes)

There is NO `beans comment` subcommand. Attach dated notes to a bean with
the CLI; patterns and wording: read
[`references/write-back-comments.md`](references/write-back-comments.md)
when writing audit verdicts or review notes back to a bean.

### Delegation patterns

When dispatching bean work to subagents (especially small or free models):

- **Short prompts.** One goal, exact commands, file paths. Inline design loses fidelity.
- **Design decisions go in the bean body.** Keep the full design inside the task via `--body-replace-old/new`; the bean is the single source of truth. Do not scatter design across scratch files.
- **One stall = change tactic.** Hangs and text-only returns are signals - do not retry with the same prompt. Switch task size, agent, or toolset. Two failures = stop delegating that step.
- **Bypass wrappers for diagnostics.** Use raw commands when reading exact errors or lint positions.
- **Read-only review dispatches inline their content.** A review child that must run repo commands burns its budget on tool loops; paste the diff or file text into the prompt and give a neutral working directory. Smoke-test a silent contract with a one-word prompt at the same cwd, and bisect a silent contract by halving it.
- **Parallel children get their own output files.** A shared result path is silent last-writer-wins loss; recover a lost child's findings from its live transcript instead of re-dispatching.
- **Judge verdict substance, not marker format**, before re-dispatching a worker.

### Agent Task Lifecycle

```
1. beans prime                          → Get project context
2. beans list --json -s draft           → Find beans awaiting triage
3. Research the draft, scope it, write  → Triage the bean
   acceptance criteria, then promote
   with `beans update <id> -s todo`
4. beans list --json --ready            → Find actionable work
5. beans update <id> -s in-progress     → Claim the task
6. ... implement the change ...
7. beans update <id> --body-replace-*   → Check off acceptance criteria
8. VERIFY: run the project's tests/build/lint and observe results   ← gate
9. beans update <id> --body-append      → Add ## Proof of Work (commands + results + residual)
10. beans update <id> -s completed      → Mark done (only after verify + proof are present)
```

The orchestrator, not the worker, owns steps 7-10: a worker report is a
claim. Re-run the gates, read the diff, write the PoW in the bean body -
a completion recorded only in chat is not in the tracker. Count parity
plus green gates prove coverage, not substance: re-read the diff of
every fixed file before closing a sweep.

A repo may add its own beans lint that checks more than the CLI; if it
has one, run it after every bean change. Its rules can be staler than
this skill; when a repo lint conflicts with the structure law, conform
the gate, never the ledger - the conformance procedure:
[references/closure-gates.md](references/closure-gates.md). Check that a
skill path exists on disk before writing it into a bean body.

When a triage verdict arrives AFTER a fix pass already shipped, append
it to the same bean body and run the delta as a follow-up pass under
that bean. Do not open a second bean for the same scope, and do not
drop the stricter verdicts because a first pass already went green.

For a bug, feature, or epic, steps 8-9 use that type's gate (see
**Closure gates (binding)**).

### Triage-to-claim (binding)

- A `draft` is **not** in `beans list --ready`. You cannot claim it.
- To work on it: triage first (research, scope, acceptance criteria,
  `--blocked-by` on children), then `beans update <id> -s todo`. Only
  then does it become claimable.
- Skipping triage to flip a bean straight to `todo` is a process
  violation - same category as marking `completed` without testing.

### Closure gates (binding)

Every `beans update -s completed` call needs a `## Proof of Work`
section in the body: commands run, observed results, type-specific
proof, and a `Residual:` line. A bean that fails its gate stays
`in-progress` (or `draft`/`todo` if triage never finished); `scrapped`
is the only honest exit when the work cannot be completed. No Proof of
Work, no `completed`. Section shapes and commands:
[`references/closure-gates.md`](references/closure-gates.md).

- **Task:** unit tests, lint, and the project's checks.
- **Bug:** the dev gates (a test that reproduces the bug, lint, the
  project's checks) and a manual or E2E proof that the bug is gone.
- **Feature:** all child tasks completed, and a manual test or an
  E2E/BDD test of the use case passing.
- **Epic:** no open child (`beans list --json --parent <epic-id>
  --no-status completed --no-status scrapped` prints nothing). A goal
  epic also needs the full suite and E2E that exercise the goal as a
  user would; no e2e harness means saying so under `Residual:`. A bugs
  or tooling epic needs nothing more, since each child has its own proof.
- **Milestone:** see the reference.

## Anti-Patterns

Process and CLI hygiene - not the closure rules, which live in
**Closure gates (binding)** above.

| Don't | Do |
|-------|-----|
| Skip `beans prime` at session start | Run it first, every session |
| Scripts without `--json` | `--json` for machine-readable output |
| Edit `.beans/` files directly | Use CLI commands |
| Ignore etag for concurrent updates | Use `--if-match` for safe concurrent edits |
| Use `--body-file` for small changes | Use `--body-replace-old/new` for targeted edits |
| Forget to update status when starting work | Set `-s in-progress` when claiming a task |
| Leave beans in `in-progress` when done | Always close with `-s completed` or `-s scrapped` |
| Two epics in progress at once | One epic in progress, loop until reached; park new ideas as drafts in the bugs or tooling epic |
| Bug found, patch immediately | `beans create -t bug -s draft --parent <bugs-epic-id>`, document, triage, claim |
| Close work leaving state artifacts behind, or set statuses without the CLI | Session-end sweep: PR title/body match HEAD, `beans list`, close or scrap every bean the work covers; epic title non-empty, no orphan drafts |
| Append `--body-append` PoW before checking the worker's claims | Parent re-runs gates + reads the diff FIRST; PoW records YOUR gate output, not the worker's report |
| Hand-edit `.beans/*.md` to attach a comment | `beans update --body-append "## LABEL (context): ..."` - no comment subcommand exists; the CLI owns the file |
| Create with only `-d` and fix the title later | Pass the title positionally at create - the filename slug is permanent, later `--title` edits don't rename it |

---

## References

- **Repo:** https://github.com/hmans/beans
- **Releases:** https://github.com/hmans/beans/releases
- **Docs (Context7):** https://context7.com/hmans/beans/llms.txt
