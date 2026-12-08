# Bean File Format

Beans are Markdown files in `.beans/` with YAML frontmatter. The CLI
owns this format - do not hand-edit the files; use `beans update`.

```markdown
---
title: Fix login redirect bug
status: in-progress
type: bug
priority: high
tags:
    - auth
    - security
created_at: 2025-01-10T08:00:00Z
updated_at: 2025-01-15T14:22:00Z
parent: myproj-epic-auth
blocking:
    - myproj-deploy1
blocked_by: []
---

## Problem

After OAuth login, users are redirected to `/` instead of the
originally requested URL.

## Acceptance Criteria

- [x] Capture redirect_uri in session
- [ ] Restore redirect after callback
- [ ] Write integration test
```

## Filename convention

`<prefix><id>--<slug>.md` - e.g., `myproj-a3x1--fix-login-redirect-bug.md`

## Metadata fields

| Field | Values | Description |
|---|---|---|
| `status` | `draft`, `todo`, `in-progress`, `completed`, `scrapped` | Bean lifecycle state |
| `type` | `milestone`, `epic`, `feature`, `task`, `bug` | Category of work |
| `priority` | `low`, `normal`, `high`, `critical` | Urgency level |
| `tags` | Any string, multiple allowed | Freeform categorization; epics carry one kind: `goal`, `bugs`, `tooling` |
| `parent` | Bean ID | Parent bean (tree rules in `SKILL.md`) |
| `blocking` | List of bean IDs | Beans this one blocks |
| `blocked_by` | List of bean IDs | Beans blocking this one |

See [`cli.md`](cli.md) for the update commands that mutate these fields.

## Parent/type enforcement matrix

The `parent` field is enforced by the CLI at create time (beans
v0.4.2 source, `ValidParentTypes` in `internal/beancore/links.go`;
the CLI error is ground truth over any documented convention, so
probe one throwaway create per level before a bulk import):

- `milestone` parent in {} (root only)
- `epic` parent in {milestone}
- `feature` parent in {milestone, epic}
- `task`/`bug` parent in {milestone, epic, feature}
- a `task`/`bug` can NEVER be a parent (a task under a bug is refused)

Probed: bug under epic OK, bug under feature OK, task under feature OK.

A flat task that later needs bean children converts in place:
`beans update <id> -t feature` flips the type and keeps id and
history. Scrap only dead goals.
