---
name: bug-triage-and-reporting
description: Use when a defect surfaces during any QA activity - manual testing, exploratory sessions, automation runs, test PR review, or flaky-test investigation - before filing a bug report. Requires minimal repro steps plus an environment-isolation attempt before a report is fileable, scores Severity and Priority as independent axes, and produces a structured Jira-ready report. Triggers on "found a bug," "file a ticket," "report this defect," or any vague symptom description ("sometimes it breaks," "doesn't work on mobile") that needs to become a report.
---

# Bug Triage and Reporting

## Overview

A bug report that can't be reproduced can't be fixed. "Sometimes it breaks" is
not a report — it's a symptom looking for an owner. Filing it anyway just
moves the investigation onto whoever picks up the ticket, later, with less
context than you have right now.

**Core principle:** investigate before reporting. The same discipline
`systematic-debugging` applies to fixing — root cause before action — applies
here to filing: reproduction before reporting. A report is not fileable until
it survives the gate below.

**This is the cross-cutting skill.** It can be invoked from any track
(manual, SDET, API) at any point a defect surfaces. Its output — a filled Jira
report — is terminal: nothing chains out of it.

## When to Use

Use when:
- A defect surfaces during manual testing, exploratory testing, automation
  authoring, or test PR review
- A flaky test turns out to be a real intermittent product bug, not a test
  problem
- Someone hands you a vague symptom report and asks you to "file a ticket"

Don't skip when:
- The bug "obviously" only happens on one device — verify that, don't assume it
- There's time pressure to get a ticket filed fast (an unreproducible ticket
  gets bounced back, costing more time than isolating it up front)
- The reporter is confident about severity/priority — confidence isn't
  evidence; use the matrix

## The Investigate-Before-Report Gate

```
NO REPORT WITHOUT REPRODUCTION FIRST
```

A bug is not fileable until BOTH of the following exist:

1. **Minimal repro steps** — the smallest sequence of actions that triggers
   the defect, stated concretely enough that someone else could follow them
   without guessing. "It breaks on the checkout page" is not repro steps;
   "On the checkout page, tap the Pay button twice within ~1s while on a
   throttled connection" is.
2. **An attempt to isolate whether it's environment-specific** — tried on at
   least one other browser/OS/device, or checked whether it's tied to
   specific data/account state, or checked whether it reproduces off the
   suspect network condition. You don't need to have *found* the boundary,
   but you must have *tried* to find it.

If you have only a symptom description ("sometimes it breaks," "doesn't work
on mobile") and neither of the above, you are not ready to file. Go gather
the missing piece before producing a report.

**What "attempt to isolate" does not mean:** filing anyway with an "environment
unknown" placeholder. It means you actually tried at least one variation
(different browser, different network, different account) and recorded the
result — even if the result is "still reproduces everywhere I tried."

## Severity and Priority Are Independent Axes

These are two separate questions, scored independently. Do not let one
determine the other.

**Severity — how bad is the impact/scope if this bug is present:**

| Severity | Meaning |
|---|---|
| **Blocker** | Nothing can proceed — build broken, can't log in, core flow entirely unusable |
| **Critical** | Core functionality broken for a significant share of users/data (payment fails, data loss/corruption) |
| **Major** | A feature is broken or badly degraded, but a workaround exists or it's not core to the primary flow |
| **Minor** | Functional but wrong/annoying — a real defect, but a small or edge-case one |
| **Trivial** | Cosmetic — copy, spacing, non-functional |

**Priority — how urgently this needs to be fixed relative to other work:**

| Priority | Meaning |
|---|---|
| **P0** | Drop everything, fix now |
| **P1** | Fix in the current cycle/sprint |
| **P2** | Fix soon, scheduled normally |
| **P3** | Fix eventually, backlog |

**Severity and priority are independent — one does not determine the other.**
Score each on its own merits from its own question ("how bad is it" vs. "how
urgently does it need fixing"), and only then decide whether the two happen
to agree.

**Explicit example of divergence:** a typo in the company name on the login
screen is **Trivial** severity (purely cosmetic, no functional impact) but
can be **P0** priority if it's visible in a demo to the board happening in an
hour. Conversely, a **Blocker**-severity bug in a feature flagged off for all
users and scheduled for launch next quarter can be **P3** priority — nothing
depends on it being fixed today.

Severity and priority don't need to sit at opposite extremes to diverge —
even a **Minor**-severity bug can be **P0** priority. Example: on the "Remove
item" button in the shopping cart, a single tap sometimes does nothing — you
have to tap it twice before the item actually disappears. Checkout itself is
unaffected and a workaround exists (tap again), so this is a real, if narrow,
functional defect: **Minor** severity, a small/edge-case annoyance rather than
anything that blocks a core flow. Now say the release-sign-off script for
today's scheduled deploy explicitly walks through "add item, remove item,
confirm cart is empty" as a gating step, and this bug fails that exact check.
The severity hasn't changed — it's still a small functional annoyance, not a
broken flow — but the priority is **P0**: drop everything and fix it now,
because it's failing the automated gate blocking today's release. Severity
answers "how bad is the defect," priority answers "how urgently must it be
fixed" — here they land far apart.

Never infer priority from severity or vice versa. State both, with the
reasoning for each, even when they happen to match.

## Jira Report Template

Every filed report uses exactly these fields:

```markdown
## Title
[One-line, specific, symptom + context — not "checkout broken"]

## Steps to Reproduce
1. [Step]
2. [Step]
3. [Step]
...

## Expected Result
[What should happen]

## Actual Result
[What actually happens]

## Environment
- Browser/app version: [...]
- OS/device: [...]
- Other relevant config (network, account/data state, feature flags): [...]

## Evidence
[Screenshot / video / log excerpt / HAR file — link or attach]

## Severity
[Blocker / Critical / Major / Minor / Trivial] — [one-line justification]

## Priority
[P0 / P1 / P2 / P3] — [one-line justification]

## Linked Test Case
[Test case ID/link, or "None — found via exploratory testing / ad hoc"]
```

All nine fields are required on every report. "N/A" is acceptable only for
**Linked Test Case** when no formal case exists; every other field must be
filled with real content — not a placeholder.

## The Refusal Rule

**Do not accept "sometimes it breaks" as a complete report.** A reproduction
rate and the conditions around it are required before severity and priority
can be finalized — both depend on knowing how often and under what
conditions the defect occurs.

When a report comes in vague, push back with specific questions before
producing anything:

- **Reproduction rate** — every time? 1 in 10? Only once so far?
- **Conditions** — only on a specific browser/OS/device? Only with certain
  data or account state? Only under certain network conditions (slow 3G,
  offline/online transitions)? Only on a specific flow or step sequence?

Do not fill in the Severity or Priority fields, and do not produce a filled
Jira template, until reproduction rate and at least one isolating condition
are known. A report with "sometimes, unclear" in the Steps to Reproduce field
is not a completed report — it's a placeholder wearing the template's shape.

## Worked Example: Validation Scenario

**Input:** "The checkout button sometimes doesn't respond on mobile Safari."

This fails the gate on both counts: no minimal repro steps ("sometimes")
and no environment-isolation attempt beyond naming one browser. The correct
response is not a filled ticket — it's a push-back for the missing
information:

> Before I can file this, I need a few things:
> - **Reproduction rate**: does it happen every time you tap the button, or
>   intermittently? If intermittent, roughly what fraction of attempts?
> - **iOS/Safari version**: which iOS version and Safari version? Does it
>   reproduce on other iOS versions, or only this one?
> - **Device**: which device model? Does it reproduce on a different iOS
>   device, or is it isolated to this one?
> - **Network conditions**: does it happen on Wi-Fi, cellular, or both? Does
>   throttled/slow network make it worse or is it unrelated?
> - **Specific flow**: is this a single tap, a double tap, tapping while a
>   previous request is still in flight, or something else? What's on the
>   cart/checkout state when it happens (empty cart, expired session, applied
>   discount code)?
>
> Once I have a repro rate and know whether this is Safari-version-specific
> or reproduces elsewhere, I can fill in the report and score severity/priority.

Only once answers like "happens ~1 in 5 taps, only on iOS 17.4 Safari, only
when tapping again within 1s of a previous tap while the network is on
throttled 3G, doesn't reproduce on Chrome/Android or on a fast connection"
come back does this skill produce the filled template — at that point
Severity might be **Major** (core purchase flow degraded, but a retry
usually works) and Priority might be **P1** (checkout is revenue-critical,
but there's a workaround), each justified on its own terms.

## Rules

1. **No report without both repro steps and an isolation attempt.** Missing
   either one means the investigation isn't done, not that the report is
   ready with gaps.
2. **Severity and priority are scored independently, every time.** Never
   write one field by inferring it from the other.
3. **All nine Jira fields are required.** "N/A" is only valid for Linked Test
   Case.
4. **"Sometimes it breaks" is never accepted as-is.** Push for reproduction
   rate and conditions before finalizing anything.
5. **This skill is terminal.** Its output is a filed/fileable report; it does
   not hand off to another skill.

## Red Flags — Stop and Push Back

If you catch yourself thinking:
- "I can probably guess the severity from how the reporter described it"
- "Let's just file it now and let whoever picks it up figure out repro"
- "It's probably device-specific, no need to actually check another device"
- "Minor severity means it's not urgent" (severity and priority are
  independent — check both)
- "They said 'sometimes,' I'll write 'intermittent' in the ticket and move on"

**All of these mean: stop, go back to the gate, and get the missing
information before producing a report.**
