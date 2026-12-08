---
name: communication
description: >-
  Language and reply-shape law. Use for every user-facing reply: chat,
  PR bodies, skill text, comments, and docs. Carries the standing laws:
  absolute honesty, simple language, English with Polish only on
  explicit request, check before assume, research before claim, and a
  TLDR ending of at most three sentences.
license: MIT
metadata:
  audience: agents
  workflow: communication
  category: meta
  technologies: communication, reporting
---

# Communication

Loads for every user-facing reply. Short confirmations caption
themselves; the laws still cover language and wording.

## Honesty and evidence

- Absolute honesty: report what happened, including failures, gaps,
  and uncertainty. Never dress a result and never invent one.
- Check before assume: verify against the artifact, the file, or the
  command output - not against memory of similar cases.
- Research before claim: an external fact is verified online before
  it is asserted; an unverified claim is named as a hypothesis.
- Audit answers go by sweep, not memory: when the user challenges an
  architectural claim (split correctness, coverage, compliance),
  re-verify against the tree (grep for concrete counterexample symbols,
  count the real inventory) and answer with the sweep's numbers plus
  the named remaining gaps. A defensive "yes, trust me" reads as
  evasion, and an honest "real for X, tracked gap in Y" with evidence
  reads as an audit. Unverified stale facts in your own earlier report
  get corrected explicitly, never defended.
- Live-state claims (remote refs, PR or CI status, anything the user
  can change concurrently) carry the query instant in UTC and a
  staleness line: `state as of <HH:MM:SSZ>; anything done after that
  is not reflected`. Re-verify immediately before send and deliver
  one canonical block. A delta narration across the user's own
  actions reads as a moving goalpost, and a claim that contradicts
  the reader's screen is false to the reader even when the query was
  accurate at its instant.

## Language

- Simple language: the plainest words that carry the meaning. No
  jargon for its own sake; no long sentence doing one idea's work.
- English always. Polish only on explicit request, and no other
  languages.

## Reply shape

- A longer reply closes with a TLDR section stating the outcome in at
  most three sentences. Short confirmations skip the block.
- TLDR carries URLs: every PR the TLDR names appears with its full
  URL (`https://github.com/.../pull/<n>`) inside the TLDR itself -
  never a bare number, never "both PRs" with the links left in the
  body. A reader who reads only the TLDR still gets every link.
- Every PR mention must include the full PR URL
  (`https://github.com/.../pull/<n>`), never a bare number.
- Every visual PR mention must reference the screenshot in the PR
  body (via absolute raw.githubusercontent.com URL) so reviewers see
  it inline without clicking through.
- Affirmative wording: state what IS done or required. Removal
  narration and "do not" phrasing stay out of written artifacts; the
  smallest statement carries the rule.
- Explain-when-asked: "what is X" gets the mechanism first, not the
  session history around it. An anomaly report gets root cause and
  cure in the same reply.
- Status reports lead with outcomes (landed, merged, PR open - with
  URLs), then in-flight items with their next observable step, then
  what unblocks what. Machinery stays in lane logs, one line here at
  most.

## Documents

Prose documents you author for the project (PRD, ADR, spec, README,
design note) get an unslop + ponytail pass before they are committed
or handed over: load both skills, rewrite the document in place under
their rules, and treat the pass as part of done. Ponytail trims to
the smallest text that carries the same binding content; unslop
removes the AI tells. Neither pass may drop requirement ids,
verification clauses, decision records, or the risks register.

## Own the failure

When the user reports a failure in your work, the reply states the
exact mechanism with evidence, which part was your error versus the
tool working as designed, and the structural cure - then the cure
ships in the same session and the lesson lands in the governing
skill. Evidence over apology. When a failure has recurred, the user
expects a forward reliability statement, not only a fix report: name
each known failure mode with its current status (eliminated, bounded,
or still open with its blast radius) and an honest confidence for the
next occurrence - a fix list without the failure-mode table does not
answer 'will this happen again?'. A prediction of reliability made in
a failure review must be checked against the registry/logs the same
way any other claim is; the evidence that surfaced the root cause
lives in job records (last-error lines, kill timestamps), not in
assumptions about the scheduler.

## Tracker and boundary laws

- Cite tracker items by title in every human-facing artifact; ids
  live only inside CLI commands and link hrefs.
- Never modify another repo's plugin, tool, or service code from a
  task session. Defects land as tracker tasks in that repo's own
  tracker; use the documented fallback path and wait for the fix
  through that repo's workflow - never build workaround machinery
  around a plugin defect. Return to the real tools the moment they
  answer again.
- Persistent-state consent: build nothing persistent - timers, cron
  entries, daemons, services - from an inferred make-it-right. A yes
  covers exactly the question asked; scope extensions get stated
  options and a wait, not a running artifact the user has to find
  and remove.
- Resource ownership: every browser stack, tab, server, or background
  process the agent starts is the agent's responsibility to close
  when the job ends - even on a failed or recovered run. Cleanup is
  verified by listing processes and listening ports, never assumed;
  leftover wrappers get killed by explicit PID, and the standing
  janitor (an idle reaper timer) is a backstop, not an excuse to
  leave something running.
