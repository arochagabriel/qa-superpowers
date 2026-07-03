---
name: sdet-dispatching-parallel-test-agents
description: Use when a QA/testing task decomposes into N independent, non-overlapping units of work - N independent page flows to spec, N independent modules for exploratory charters, N independent API resources to automate. Invoked from within manual-test-case-design, manual-api-test-design, sdet-playwright-test-authoring, sdet-api-test-automation, or manual-exploratory-testing-charters whenever those skills' work is parallelizable, not as a standalone entry point. Triggers on "these N independent pages/flows/modules," or noticing a test-design or automation task splits cleanly with no shared state between the parts.
---

# SDET Dispatching Parallel Test Agents

## Overview

A test-design or automation task that decomposes into independent units
wastes time worked sequentially — spec'ing Profile, then Notifications, then
Billing, one at a time, when none of them depends on the others' output.
But the same fan-out that saves time on independent units actively breaks
work that shares mutable state: two agents editing the same config file, or
two agents driving the same browser session, will race, overwrite, or
corrupt each other's output no matter how carefully each is briefed.

**Core principle:** dispatch one agent per independent unit, give each its
own isolated data/fixtures/files, then reconcile all results into one
suite or report after every agent returns. When units share mutable state
instead of being independent, do not parallelize — work sequentially, or
use a single agent, instead.

**This is invoked from within other QA/SDET skills** — `manual-test-case-design`,
`manual-api-test-design`, `sdet-playwright-test-authoring`,
`sdet-api-test-automation`, `manual-exploratory-testing-charters` — whenever
their work decomposes into independent units. It is not a standalone entry
point: the calling skill still owns the technique (equivalence partitioning,
red-green loop, exploratory charter design, etc.); this skill only governs
*how the work for N independent units gets split, isolated, and merged back*.

## When to Use

Use when:
- The task names N independent, non-overlapping units — e.g. "generate specs
  for these 5 settings pages," "run exploratory charters across these 4
  modules," "automate these 3 unrelated API resources"
- Each unit can be understood and completed without reading another unit's
  output first
- No unit's work touches a file, browser context, session, or test-data
  record that another unit also touches

Don't use when:
- The units share mutable state (see Anti-Pattern below) — work sequentially
  or with a single agent instead
- The units are actually one task artificially split (e.g. "half the test
  cases for this one form") — a single agent with full context produces more
  coherent coverage than two agents each missing half the picture
- There's only one unit — there's nothing to fan out

## Isolation Rule

**Each dispatched agent owns its own test data, fixtures, and files. Never
share a mutable browser context, session, or file across parallel agents.**

Concretely, before dispatching, confirm each agent gets:
- Its own output file(s) — e.g. `profile.spec.ts` vs. `notifications.spec.ts`,
  never two agents writing into the same spec file
- Its own test data/fixtures — its own seeded account, cart, record, or API
  fixture, never a record another agent also reads or writes
- Its own browser context/session if the work touches a running app — never
  two agents driving the same `page`/`context`/logged-in session, where one
  agent's navigation or logout invalidates the other's in-flight work

If an agent's prompt can't state a unit's isolated inputs and outputs up
front, that unit isn't actually independent — stop and re-scope before
dispatching.

## Reconciliation Step

**After all agents return, merge their results into one suite or report and
dedupe overlapping findings before handing back.**

1. Read every agent's summary before touching any output.
2. Merge outputs into the single deliverable the calling skill expects — one
   test-case table, one spec suite, one exploratory-testing report — rather
   than handing back N separate fragments.
3. Dedupe: if two agents independently flagged the same defect, named the
   same missing case, or produced overlapping coverage (e.g. both touched a
   shared component both pages render), collapse it to one entry and note
   which units it affects.
4. Check for conflicts an isolated dispatch can still produce indirectly —
   e.g. two specs both assuming default browser viewport, or two charters
   both assuming a fixture user is fresh. Resolve before handing back.
5. Only the merged, deduped result goes back to the invoking skill — not the
   raw per-agent outputs.

## Anti-Pattern: Shared Mutable State

**Do not parallelize when the units share mutable state.** Independence
means no unit's work can invalidate another's inputs or outputs. Two
concrete cases that look parallelizable but are NOT:

- **Multiple agents editing the same `playwright.config.ts`.** "5 agents
  need to add 5 different browser projects to `playwright.config.ts`" is
  NOT parallelizable — all 5 agents would read, edit, and write the same
  file concurrently, and whichever agent saves last silently discards the
  other four's edits. Recommend: one agent adds all 5 projects in a single
  pass, or the edits happen sequentially with each agent starting from the
  previous agent's saved file.
- **Multiple agents targeting the same test data record.** "5 agents test
  different validation rules against the same seeded `user-42` account" is
  NOT parallelizable — one agent's edit to that record (a status change, a
  field update) changes what every other agent observes, producing flaky,
  order-dependent results. Recommend: give each agent its own seeded record,
  or run the validations sequentially against the shared one.

**Signal to watch for:** if isolating the units would require restating
"and don't touch what agent N is doing" in every prompt, the units are not
independent — the shared file or record is doing exactly that touching by
design. Fall back to sequential work or a single agent instead of dispatching
in parallel.

## Worked Examples

### Parallelizable: independent settings pages

**Prompt:** "Generate Playwright specs for these 5 independent settings
pages: Profile, Notifications, Billing, Security, Integrations."

Each page is its own route, own form fields, own spec file — no shared
file, session, or test data between them. Dispatch 5 agents in the same
turn, each scoped to one page:

```
Agent 1 → Automate Profile settings → writes profile.spec.ts
Agent 2 → Automate Notifications settings → writes notifications.spec.ts
Agent 3 → Automate Billing settings → writes billing.spec.ts
Agent 4 → Automate Security settings → writes security.spec.ts
Agent 5 → Automate Integrations settings → writes integrations.spec.ts
```

Each agent owns its own spec file and seeds its own test account/fixture
data — none reads or writes another's file or shares a login session.

**Reconciliation:** once all 5 return, read each summary, confirm no two
specs assume conflicting global state (e.g. both mutating the same shared
user), and merge the 5 spec files into the suite as one addition — not 5
disconnected PRs. Dedupe if two agents both proposed a helper for the same
shared page-object pattern (e.g. a settings-nav component both pages use).

### NOT parallelizable: shared config file

**Prompt:** "5 agents need to edit `playwright.config.ts` to add 5 different
browser projects."

This is the anti-pattern above: all 5 units write to the same file. Dispatching
5 agents in parallel means 5 concurrent edits to one file, with only the
last save surviving. **Do not dispatch in parallel.** Recommend instead:
one agent adds all 5 browser projects in a single pass, or the 5 edits are
made sequentially, each starting from the prior edit's saved state.

## Chain-In / Chain-Out Rule

- **Chain-in:** invoked from within `manual-test-case-design`,
  `manual-api-test-design`, `sdet-playwright-test-authoring`,
  `sdet-api-test-automation`, or `manual-exploratory-testing-charters` when
  those skills' work decomposes into independent units — it does not decide
  *what* technique to apply, only *how* to split, isolate, and reconcile the
  work.
- **Chain-out:** the merged, deduped result returns to whichever skill
  invoked this one, in the exact deliverable shape that skill expects (one
  test-case table, one spec suite, one report) — never as raw per-agent
  fragments.

## Red Flags — Stop and Reconsider Dispatch

- Two agents' prompts would both need to touch the same file
  (`playwright.config.ts`, a shared fixture file, a shared page object)
- Two agents' prompts would both need to touch the same test data record or
  the same logged-in session/browser context
- An agent's prompt can't state its own isolated inputs/outputs without
  referencing "what agent N is doing"
- Handing back N separate outputs without merging or deduping them into one
  suite/report

**All of these mean: don't dispatch in parallel as written — isolate the
units properly first, or fall back to sequential work / a single agent.**
