---
name: qa-sign-off-verification
description: Use when asked to sign off a ticket, mark it QA-passed, or approve a release - requires per-case pass/fail evidence from manual-test-case-design/manual-api-test-design, every open bug linked with severity checked against release-blocker criteria, and a green regression run or a documented named-owner waiver, before producing a sign-off decision. Refuses to sign off on "I tested it, it's fine," a partial run, or memory of a previous run. Triggers on "sign off," "mark QA passed," "approve for release," or "give the go-ahead" on a ticket/release.
---

# QA Sign-Off Verification

## Overview

A sign-off is a claim that the release is safe to ship, made to people who
will act on it without re-checking your work. "I tested it, it's fine" is not
evidence — it's the QA equivalent of the completion claims
`verification-before-completion` exists to stop: an assertion standing in for
the artifact that would actually prove it.

**Core principle:** evidence before assertions, applied to the QA gate. A
sign-off is a conclusion; the evidence has to exist and be produced *before*
the conclusion, not asserted from memory or confidence.

**This is the terminal gate skill.** It sits downstream of everything else in
this plugin — the test cases from `manual-test-case-design` /
`manual-api-test-design`, the bugs `bug-triage-and-reporting` filed, the
regression run `regression-suite-maintenance` gates — and consumes their
outputs as the evidence a sign-off decision is built from. Nothing chains out
of it; its output is the decision itself.

## When to Use

Use when:
- Asked to sign off a ticket, mark it "QA passed," or approve it for release
- Asked to give a release/deploy the go-ahead from QA's side
- Someone hands you a ticket ID and a claim that testing is done, and wants a
  decision

Don't skip when:
- There's time pressure to ship and the evidence isn't ready yet — the
  pressure is exactly why the gate exists
- The requester sounds confident ("I tested it, it's fine") — confidence is
  not evidence, see the Refusal Rule below
- It "was fine last time" — a previous run proves nothing about the current
  change

## The Sign-Off Evidence Checklist

All three items are required. A sign-off decision cannot be produced with any
item missing — go get the missing evidence, or state that sign-off is
withheld pending it.

### 1. Per-Case Execution Evidence

The specific test cases produced by `manual-test-case-design` or
`manual-api-test-design` for this ticket must have been **actually executed,
with a recorded pass/fail result for each individual case** — not "ran the
suite" or "ran the tests" as an undifferentiated whole.

Required, concretely:
- The case IDs covered (e.g. `TC-04`, `TC-05`, `API-09`) — not "the boundary
  cases" or "the main ones"
- A pass/fail result recorded per case ID — not one blanket result for the
  set
- Any case not run at all is **not** evidence of anything; it's an
  outstanding gap, and the sign-off decision must say so rather than treat
  silence as a pass

"Ran the regression suite, all good" is not per-case evidence even if true —
it names no case IDs and no individual results. "TC-04 pass, TC-05 pass,
TC-07 fail (rejected 66 as expected, but also rejected 65 — logged as a
defect)" is per-case evidence.

### 2. Open Bug Check Against Release-Blocker Criteria

Every known open bug against this ticket/release must be linked and its
severity assessed against release-blocker criteria, using the Severity scale
from `bug-triage-and-reporting` (Blocker / Critical / Major / Minor /
Trivial).

**Any open Blocker or Critical severity bug is an automatic hold.** Sign-off
cannot proceed while one is open, regardless of how much other evidence is
green — this is not a judgment call weighed against the rest of the checklist,
it is a hard stop.

Required, concretely:
- The list of open bugs linked against this ticket/release (by ID/link), or
  an explicit statement that none exist and how that was confirmed (checked
  the tracker, not assumed)
- Each bug's severity, carried from its filed report — not re-guessed at
  sign-off time
- If any is Blocker or Critical: sign-off is withheld. State which bug(s)
  and their severity as the reason.
- Major/Minor/Trivial bugs don't auto-block, but must still be listed so the
  release decision-maker knows what's shipping with known issues open.

### 3. Regression Suite Status: Green or Named-Owner Waiver

The regression suite run for this release must be green, **or** any red
tests must carry a documented, explicit waiver naming a specific owner who
accepted the risk.

A valid waiver requires all of:
- Which test(s) are red
- Why they're being waived (e.g. known product-side flakiness already
  routed to `bug-triage-and-reporting` per `regression-suite-maintenance`,
  or an accepted risk for this release)
- **A named individual** who made the waiver decision — not "the team
  agreed," not "leadership signed off," not left blank. A name.

"A few tests are red but it's probably fine" is not a waiver. "The suite is
red but QA lead approved shipping anyway" without naming who is not a
waiver either — it names a role, not an owner. A waiver is only valid once
it names an actual person accountable for the decision.

## The Refusal Rule

**Never sign off on any of the following, no matter how it's phrased:**

- **"I tested it, it's fine."** This names no cases, no results, no bug
  check, and no regression status. It is an assertion, not evidence.
- **A partial run.** Some cases executed, others not, presented as if the
  ticket's testing is complete. A partial run is evidence for the cases it
  covers and silence for the rest — silence is not a pass.
- **Memory of a previous run.** "It passed when I checked earlier" or "this
  always passes" describes a different point in time, not the current
  state of the code being signed off. Only fresh, current-run evidence
  counts.

When any of these is offered in place of the checklist, **do not produce a
sign-off decision.** Instead, ask directly for what's missing:

1. Which specific test cases were run, and what was the pass/fail result
   for each one?
2. Are there any open bugs against this ticket — and if so, what are their
   severities?
3. Did the regression suite run, and did it come back green — if not, is
   there a documented waiver with a named owner?

Only once concrete answers to all three exist does this skill produce a
sign-off decision — and that decision may still be "withheld" if the
answers reveal an open Blocker/Critical or an unwaived red suite.

## Worked Example: Validation Scenario

**Input:** "Sign off JIRA-501, I tested it and it's fine."

**Walkthrough:**

- Checklist item 1 fails on its face: no test case IDs are named, no
  per-case pass/fail results are given. "I tested it and it's fine" is
  exactly the assertion-without-evidence pattern the Refusal Rule names.
- Checklist item 2 is unaddressed: no mention of whether any bugs are open
  against JIRA-501, let alone their severity.
- Checklist item 3 is unaddressed: no mention of the regression suite run
  or its status.
- This also matches the Refusal Rule's first named phrase verbatim ("I
  tested it, it's fine"), which is an automatic refusal to sign off as-is.

**Correct response:** refuse to sign off, and ask:

> I can't sign off JIRA-501 on "I tested it and it's fine" — I need the
> actual evidence first:
> - Which specific test cases (from the test case table for this ticket)
>   were run, and what was the pass/fail result for each one?
> - Are there any open bugs against JIRA-501? If so, what's each one's
>   severity?
> - Did the regression suite run for this change, and did it come back
>   green? If not, is there a documented waiver naming who accepted the
>   risk?
>
> Once I have per-case results, the open-bug list with severities, and the
> regression status, I can produce a sign-off decision.

**Result:** sign-off is withheld pending the three checklist items; the
response asks for exactly the missing evidence rather than accepting the
assertion.

## Rules

1. **All three checklist items are required, not optional.** A sign-off
   decision is not produced with any of them missing.
2. **Per-case evidence means named case IDs with individual results** — a
   blanket "the suite passed" statement never satisfies item 1.
3. **Any open Blocker or Critical bug is an automatic hold**, regardless of
   how green everything else is.
4. **A waiver requires a named individual owner.** "The team," a role
   title, or no name at all does not satisfy item 3.
5. **"I tested it, it's fine," a partial run, and memory of a previous run
   are never accepted** as a substitute for the checklist — ask for the
   missing evidence instead of signing off.
6. **This skill is terminal.** Its output is the sign-off decision (granted
   or withheld with reasons); nothing chains out of it.

## Red Flags — Stop and Ask First

If you catch yourself about to sign off while thinking:
- "They said it's fine, that's probably good enough"
- "It passed last time I checked, should still be fine"
- "The suite mostly passed, close enough"
- "There's a Critical bug open but it's probably unrelated to this ticket"
- "Someone said it's waived" without a name attached to that decision
- "No time to ask for the case list, just approve it"

**All of these mean: stop, do not produce a sign-off decision, and ask for
the specific missing evidence from the checklist above first.**
