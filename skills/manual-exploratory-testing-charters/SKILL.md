---
name: manual-exploratory-testing-charters
description: Use when starting session-based exploratory testing, when a risk area has no clear spec to design formal cases against, or when picking up items left uncovered by manual-test-case-design / manual-api-test-design / a Low-band risk memo. Triggers on "explore X," "exploratory testing," "session-based testing," requests to "look into" an area with no formal spec, or needing to hand off a bug found mid-session to bug-triage-and-reporting.
---

# Manual Exploratory Testing Charters

## Overview

Exploratory testing without a charter degenerates into unstructured "clicking
around" — no stated goal, no time limit, no way to tell afterward what was
actually covered versus skipped. A session with no mission and no time-box
produces notes nobody can act on and can't be repeated or handed off.

**Core principle:** every exploratory session starts from a written charter
with a named mission, named risk areas, and a stated time-box — never an
open-ended "explore around" instruction. The session's output is a structured
note, not a narrative.

**This consumes risk areas left uncovered by the rest of the manual-QA
track.** It picks up what `manual-risk-based-test-planning` marked Low band,
what `manual-test-case-design` and `manual-api-test-design` couldn't fit into
a formal case (ambiguous behavior, usability, visual regression, unanticipated
interactions), and any area with no clear spec to design formal cases against.

## When to Use

Use when:
- A test scope memo marks an area Low band with no dedicated charter yet
  requested, or explicitly requests exploratory coverage
- `manual-test-case-design` or `manual-api-test-design` hand off something
  the formal techniques didn't cover (ambiguous interactions, usability,
  visual regression)
- There's no clear spec to design formal cases against, but the area still
  carries risk worth a time-boxed look
- Someone asks to "explore," "look into," or "poke at" a feature or area

Don't use when:
- A formal spec exists and the area is Medium/High band — use
  `manual-test-case-design` or `manual-api-test-design` instead; exploratory
  testing is not a substitute for systematic case design when one applies
- No time-box can be stated — see the Time-Box Rule below; if you can't name
  a duration, you're not ready to start the session

## Charter Template

Every exploratory session starts from a charter with exactly these fields,
filled in before testing begins:

```markdown
## Charter — [short title]

**Mission:** [one sentence — what this session is trying to find out]

**Areas/risk focus:**
- [Named risk area 1]
- [Named risk area 2]
- ...

**Time-box:** [duration, default 60-90 minutes if no other constraint applies]

**Tester:** [who is running the session]

**Environment:** [where this runs — staging URL, build/version, test account, API base URL, etc.]
```

- **Mission** is one sentence, not a restated ticket title — it states what
  the session is trying to learn ("find breakage in X under Y condition"),
  not "test the feature."
- **Areas/risk focus** is a bullet list of named risks, in the same spirit as
  a risk-based test scope memo's in-scope list — not "look around the
  checkout page."
- **Time-box** defaults to 60-90 minutes when nothing else constrains it; see
  the Time-Box Rule below.
- **Tester** and **Environment** are always recorded so results can be
  reproduced and attributed later.

## Session Note Template

Every session produces a note with exactly these fields, filled in during and
immediately after the session:

```markdown
## Session Notes — [charter title]

**Setup:** [what was configured/seeded before exploring — accounts, data, flags]

**Bugs found:**
- [Bug summary] → handed off to bug-triage-and-reporting
- (or: "None found this session")

**Questions/risks raised:**
- [Open question or newly surfaced risk, even if not a confirmed bug]

**Coverage notes:**
- Touched: [what was actually exercised]
- Not touched: [what the time-box didn't reach]

**Follow-up charters spawned:**
- [New charter title + one-line reason]
- (or: "None")
```

- **Bugs found** links each bug to `bug-triage-and-reporting` — a session
  does not just log a bug in prose and move on; the hand-off is explicit,
  and it can happen mid-session the moment a bug is found, not only at the
  end.
- **Coverage notes** must record both what was touched and what wasn't — a
  note that only lists what was tested silently hides what the time-box
  didn't reach.
- **Follow-up charters spawned** captures new risk areas discovered during
  the session that need their own time-boxed charter rather than being
  chased inside the current one.

## Time-Box Rule

**A charter always has a stated time-box. "Explore around" with no duration
is not a valid charter — it's an instruction to wander.**

- Default: **60-90 minutes** per session when no other constraint applies.
- If the risk area is narrow, a shorter time-box (e.g. 30 minutes) is fine —
  state it explicitly.
- If the area is large enough to need longer than 90 minutes, split it into
  multiple charters with named sub-focuses instead of writing one open-ended
  session.
- When the time-box expires, the session ends and produces its session note
  — even if the mission isn't "finished." Anything left is captured as a
  follow-up charter, not an excuse to keep going unbounded.

## UI vs. API Exploration

The same charter can be run against the UI, against the API directly
(Postman/curl), or both — the choice is about which surface is more likely to
surface the risk in the charter's mission, not about which is more
comfortable.

| Choose | When |
|---|---|
| **UI exploration** | The risk involves what a real user sees/does — visual state, client-side validation, multi-step workflows, interactions between UI components |
| **API exploration (Postman/curl)** | The risk involves data/logic reachable faster or only by bypassing the UI — request combinations the UI can't produce, response shape/contract oddities, sequencing edge cases (e.g. applying two things in an order the UI wouldn't normally allow) |
| **Both** | The mission spans a user-facing flow with a backend contract worth checking independently — e.g. confirming the UI's displayed total matches what the API actually computed |

**API exploration follows the same charter and session-note templates as UI
exploration** — same Mission/Areas/Time-box/Tester/Environment fields, same
Setup/Bugs found/Questions/Coverage notes/Follow-up charters fields, with
Environment naming the API base URL and auth context instead of a UI URL.
There is no separate "API charter" format.

## Chain-Out Rule

- Any bug found mid-session is handed off to **`bug-triage-and-reporting`**
  immediately, referenced by name in the session note's Bugs found field —
  the session continues afterward if time remains.
- Any new risk area surfaced but not reachable within the current time-box
  becomes a **follow-up charter**, recorded in the session note, not silently
  dropped.

## Worked Example

**Prompt:** "Explore checkout discount code stacking edge cases."

```markdown
## Charter — Discount code stacking edge cases

**Mission:** Find breakage in how the checkout discount system handles
multiple discount codes and other discount-affecting state applied together.

**Areas/risk focus:**
- Applying two discount codes to the same order (stacking)
- Discount code combined with loyalty points redemption
- Applying a discount code after the cart contents are edited
  (add/remove item, quantity change) post-application

**Time-box:** 60 minutes

**Tester:** [assigned tester]

**Environment:** Staging, build [current], test account with loyalty points
balance and two known-valid discount codes seeded
```

This is a charter: it names a one-sentence mission, three specific risk
areas (not "test discounts"), a stated 60-minute time-box, and the
tester/environment needed to reproduce it — not an open-ended instruction to
"look around checkout."

## Rules

1. **No charter without a time-box.** State a duration before starting;
   default to 60-90 minutes if nothing else constrains it.
2. **Areas/risk focus must name specific risks, not restate the ask.**
   "Discount code + loyalty points" is a risk area; "test discounts" is not.
3. **Bugs found link to `bug-triage-and-reporting` by name**, not just
   described in prose — the hand-off is explicit and can happen mid-session.
4. **Coverage notes always record both touched and not-touched.** Omitting
   what wasn't reached hides the gap the next charter needs to close.
5. **API exploration uses the same templates as UI exploration.** There is
   no separate format for Postman/curl sessions — only the Environment field
   changes in nature.

## Red Flags — Stop and Rewrite the Charter

If you catch yourself:
- Starting a session with no stated time-box ("just explore for a while")
- Writing a mission that restates the ticket ("test the checkout page")
  instead of naming what the session is trying to find out
- Listing areas as generic actions ("try some things", "poke around") instead
  of named risks
- Logging a bug in the session note without handing it to
  `bug-triage-and-reporting`
- Writing coverage notes that only list what was touched, with nothing on
  what wasn't

**All of these mean: stop, go back to the Charter Template, and fill in the
missing field(s) before continuing.**
