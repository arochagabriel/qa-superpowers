---
name: regression-suite-maintenance
description: Use periodically or pre-release to decide what stays in, gets added to, or gets pulled from the regression suite - independent of any single ticket's flow. Applies explicit inclusion criteria, a concrete flakiness threshold for retirement/quarantine, a two-axis tagging scheme, and a before-release-or-monthly cadence. Routes flakiness that traces to a real product race condition to bug-triage-and-reporting instead of silently quarantining it. Triggers on "prune the regression suite," "is this test still worth keeping," "quarantine this flaky test," or any periodic/pre-release suite review.
---

# Regression Suite Maintenance

## Overview

A regression suite that only ever grows becomes slower and less trusted every
release, until people start skipping it or ignoring its failures. A suite
that gets pruned by gut feel loses coverage nobody notices was load-bearing.
Neither failure mode is fixed by "just be careful" — both need explicit,
repeatable criteria applied on a schedule, not whenever someone remembers.

**Core principle:** every test's presence in the suite must be justified
against explicit inclusion criteria, and every candidate for removal must be
checked against explicit retirement criteria — never a vague "this one feels
flaky" or "we probably don't need this anymore."

**This is the cross-cutting, schedule-driven skill.** Unlike the per-ticket
skills in this plugin, it does not run because a ticket arrived — it runs on
a standing cadence (see Cadence below), auditing the suite as a whole rather
than reacting to a single change.

## When to Use

Use when:
- Reviewing the regression suite before a release cutoff
- Running the periodic (at minimum monthly) suite health check
- Deciding whether a specific flaky or suspect test should be quarantined,
  fixed, or removed
- Deciding whether a newly-automated test (e.g. flagged as an automation
  candidate by `manual-risk-based-test-planning`) should be added to the
  suite

Don't skip when:
- The release is behind schedule and the audit "can wait until next time" —
  a skipped cycle is how a suite silently rots past the point anyone trusts it
- A test "has always been in the suite" — presence without justification is
  exactly what the inclusion criteria exist to catch
- A flaky test is inconvenient and quarantining it would be the fast path —
  fast is not the same as correct; the routing rule below exists for this
  exact temptation

## Inclusion Criteria

A test belongs in the regression suite if it meets **at least one** of the
following:

1. **It covers a previously-shipped bug.** A regression test exists
   specifically to catch that defect if it recurs.
2. **It covers a High-risk-band flow**, per `manual-risk-based-test-planning`'s
   Impact x Likelihood scoring (score 6-9, mapped to the High band).
3. **It has been stable — not flaky — over recent runs.** A test that
   reliably passes when the code under test is correct, and reliably fails
   when it isn't, earns its keep by being trustworthy signal.

A test meeting none of these three has no stated justification for being in
the suite — that's a flag to investigate it under the retirement criteria
below, not a reason to leave it in place by default.

## Retirement / Quarantine Criteria

A test is a candidate for quarantine or retirement if it meets **any** of the
following:

1. **Flaky above threshold, with no identified fix path.** Concretely: failed
   more than **10% of the last 50 runs** (more than 5 of the last 50), and
   investigation has not turned up a specific, actionable fix (see the
   Flakiness Routing Rule below — this criterion applies only after that
   investigation has ruled out a real product bug).
2. **Tests a feature that's been removed.** The flow the test exercises no
   longer exists in the product; the test is exercising dead code paths.
3. **Fully redundant with another test.** Same input, same path, no unique
   assertion or branch coverage — one of the two adds nothing the other
   doesn't already cover.

**Quarantine vs. retirement:** quarantine (move out of the blocking run,
keep the test file, track it) is the default action for #1 once a fix path
exists or is still being investigated. Retirement (delete the test) is
appropriate for #2 and #3, or for #1 once a fix has been abandoned with no
plan to revisit it.

## Flakiness Routing Rule

**Before quarantining any flaky test, determine whether the flakiness traces
to the test itself or to a real intermittent product bug.**

- **Test-side flakiness** (bad wait strategy, order dependence, shared
  mutable fixture, environment sensitivity in the test harness itself) →
  quarantine the test and hand it to `sdet-test-automation-review` to fix it
  properly before it re-enters the suite. It is not retired outright if it
  still covers a real inclusion-criteria reason (previously-shipped bug or
  High-risk flow) — it's fixed and returned, not deleted.
- **Product-side flakiness** — the test is intermittent because the
  *application* has a real race condition, timing bug, or other intermittent
  defect, not because the test is poorly written → this is a bug, not a test
  problem. Route it to `bug-triage-and-reporting` as its own item. **Do not
  silently quarantine it** — quarantining a test that's correctly detecting a
  real intermittent product bug hides the bug instead of surfacing it.

These two outcomes are not mutually exclusive with the retirement/quarantine
mechanics above: even when a test is pulled from the blocking run while the
product bug is fixed, the bug itself still gets its own report via
`bug-triage-and-reporting` — pulling the test from the gate is not a
substitute for reporting the defect it found.

## Tagging Scheme

Every test in the suite carries exactly two tags:

1. **Risk area / feature tag** — names the functional area the test
   belongs to, e.g. `@checkout`, `@auth`, `@discount-codes`, `@search`.
   Matches the risk area naming used upstream in
   `manual-risk-based-test-planning`'s Test Scope Memos, so a test can be
   traced back to the risk area that justified it.
2. **Speed tier tag** — names how expensive the test is to run, controlling
   which suite it's pulled into:
   - `@smoke` — fast, narrow, run on every commit/PR
   - `@full` — the complete regression suite, run before release or on the
     monthly cadence

A test's tags look like `@checkout @smoke` or `@discount-codes @full`. A
test with no risk-area tag can't be traced to the inclusion criteria that
justify it; a test with no speed-tier tag can't be routed to the right run,
so both tags are required, not optional metadata.

## Cadence

Run this review **before each release, or monthly — whichever is more
frequent.** If releases ship weekly, the review runs weekly (before each
one); if releases are quarterly, the review still runs monthly regardless of
the release schedule. The suite is never left unaudited for longer than a
month, even during a quiet release period.

## The Review Procedure

1. **Sweep for new inclusion candidates.** Any test added since the last
   review, or flagged as an automation candidate by
   `manual-risk-based-test-planning`, gets checked against the inclusion
   criteria and tagged before being added to the suite.
2. **Sweep existing tests for retirement/quarantine candidates.** Pull
   recent run history (last 50 runs per test) and check each test against
   the three retirement criteria.
3. **For every flaky candidate, apply the Flakiness Routing Rule** before
   taking any quarantine action — determine test-side vs. product-side
   before deciding what happens next.
4. **Confirm tagging is current** — risk area and speed tier for every test,
   including newly added ones.

## Worked Example: Validation Scenario

**Input:** "This test has failed 6 of the last 50 runs. Investigation shows
it's an actual race condition in the app, not a test issue."

**Walkthrough:**

- 6 of 50 runs failing is 12% — above the 10%-of-last-50-runs threshold, so
  this test is a candidate for the retirement/quarantine criteria on its
  face.
- But the Flakiness Routing Rule requires determining *why* it's flaky
  before acting. The investigation already answers that: it's a real race
  condition in the application, not a test-authoring problem (not a missing
  wait, not order dependence, not a shared fixture).
- This is product-side flakiness. The correct action is **not** to
  quarantine or delete the test — doing so would hide a real intermittent
  defect the test is correctly catching.
- **Route this to `bug-triage-and-reporting`** as its own bug report (repro
  steps: the 6 failing runs and whatever conditions correlate with them;
  environment-isolation attempt: whatever was done during the
  investigation that identified the race condition). The test itself stays
  in the suite — it's a High-value regression test precisely because it
  reliably catches this defect when the race condition triggers.
- If the test's above-threshold failure rate makes it too disruptive to
  keep in the blocking `@smoke`/`@full` run while the underlying race
  condition gets fixed, it may still be pulled from the gating run
  temporarily — but that is a scheduling decision made *after* filing the
  bug, not instead of filing it, and the test returns to the gate once the
  race condition is fixed rather than being deleted.

**Result:** routes to `bug-triage-and-reporting`, not to quarantine/deletion.

## Rules

1. **Inclusion requires at least one named criterion**, not "it's always
   been here." A test with no traceable justification is a retirement
   candidate, not a default keeper.
2. **The flakiness threshold is a number, not a feeling.** More than 10% of
   the last 50 runs (more than 5 of 50) failing, with no fix path, is the
   concrete bar — not "flaky sometimes."
3. **Every flaky test gets the routing check before any quarantine
   decision.** Determine test-side vs. product-side first; only test-side
   flakiness is quarantined-then-fixed via `sdet-test-automation-review`.
4. **Product-side flakiness is always routed to `bug-triage-and-reporting`,
   never silently quarantined.** Pulling a test from the gate does not
   substitute for filing the bug it's finding.
5. **Every test carries both tags** — risk area/feature and speed tier — no
   exceptions.
6. **The cadence is whichever is more frequent: before each release, or
   monthly.** A quiet release quarter does not exempt the suite from a
   monthly audit.

## Red Flags — Stop and Recheck

If you catch yourself thinking:
- "This test is annoying, let's just quarantine it" (without first checking
  whether the flakiness is product-side)
- "It's been in the suite forever, no need to justify it" (recheck against
  the three inclusion criteria)
- "We'll do the suite review after the release, we're busy this month"
  (cadence is before-release-or-monthly, whichever is sooner — not
  whenever there's spare time)
- "It only fails sometimes, not worth investigating why" (the routing rule
  exists precisely for intermittent failures — investigate before acting)
- Tagging a test with only a risk area or only a speed tier, not both

**All of these mean: stop, go back to the relevant criteria above, and redo
the check before taking action.**
