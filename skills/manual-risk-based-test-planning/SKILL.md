---
name: manual-risk-based-test-planning
description: Use before writing any test case, exploratory charter, or automation for a new ticket or feature - scores risk (Impact x Likelihood) to decide test scope and depth before any test is designed. Triggers on picking up a new ticket, being asked "what should QA cover here," or any request to scope/plan testing for a change.
---

# Manual Risk-Based Test Planning

## Overview

Testing everything with equal depth wastes effort on trivial changes and starves
real risk of attention. A payment-adjacent field and a label rename are not the
same testing problem, even if both arrive as "add a field to checkout."

**Core principle:** score risk before deciding scope. Depth of testing is a
function of the score, not of how much time is available or how the ticket
reads.

**This is the entry point of the manual-QA track.** It runs before any test
case, charter, or automation exists. Its output is a short memo that the next
skill in the chain consumes — it is not itself a test case or a charter.

## When to Use

Use when:
- Picking up a new ticket or feature, before writing any test case
- Asked to decide what QA should cover on a change
- Unsure whether a change warrants full test-case design, exploratory testing,
  or just a smoke check

Don't skip when:
- The ticket "sounds small" (small tickets can still touch high-risk paths)
- There's time pressure (skipping scoring produces either wasted effort or
  missed risk — both cost more than the few minutes scoring takes)
- The acceptance criteria look complete (AC completeness is not the same as
  risk — a fully-specified low-risk change still doesn't need deep coverage)

## The Method

### Step 1: Score Impact (1-3)

Impact is what happens if this breaks in production.

| Score | Meaning | Examples |
|---|---|---|
| 1 | Cosmetic / no functional or data consequence | Copy, styling, spacing, non-critical UI polish |
| 2 | Functional but contained; degrades a feature without broader harm | A secondary feature misbehaves, a non-critical workflow is annoying to use |
| 3 | Money, data integrity, security, or broad blast radius | Payment/pricing paths, auth, data loss/corruption, anything affecting all users or a compliance obligation |

### Step 2: Score Likelihood (1-3)

Likelihood is how probable a defect is, given what's actually changing.

| Score | Meaning | Examples |
|---|---|---|
| 1 | Well-trodden path, minimal new logic | Config-only change, copy change, a pattern used identically elsewhere in the codebase |
| 2 | New logic with defined rules, or a new input path into existing logic | New field with validation rules, new conditional branch, new integration point with a stable contract |
| 3 | New logic with edge cases, concurrency, external dependencies, or unclear/ambiguous rules | State machines, timing/concurrency, third-party integrations, ambiguous or incomplete AC |

### Step 3: Compute the risk score

```
Risk Score = Impact x Likelihood
```

Because both factors are 1-3, the only possible products are 1, 2, 3, 4, 6, 9
(never 5, 7, or 8).

### Step 4: Map to a band

| Score | Band |
|---|---|
| 1-2 | **Low** |
| 3-4 | **Medium** |
| 6-9 | **High** |

### Step 5: Map band to depth

| Band | Depth |
|---|---|
| **High** | Full `manual-test-case-design` coverage, plus flag as an automation candidate |
| **Medium** | `manual-test-case-design` only |
| **Low** | Smoke/happy-path check only; no dedicated exploratory charter unless specifically requested |

## Required Output: Test Scope Memo

Every use of this skill produces a short memo with exactly these sections:

```markdown
## Test Scope Memo — [ticket/feature]

**Risk score:** Impact [1-3] x Likelihood [1-3] = [score] → [Low/Medium/High]

**In-scope risk areas:**
- [Specific risk area 1]
- [Specific risk area 2]
- ...

**Out-of-scope:**
- [Item] — [one-line justification]
- [Item] — [one-line justification]

**Chain-out:** → [next skill]
```

Both sections are required. In-scope areas must be named, specific risks
(not "test the feature"). Out-of-scope items must be explicit — silence about
what's excluded is how untested risk sneaks through — and each needs a
one-line justification, not just a label.

## Chain-Out Rule

- **Medium or High** → hand off to `manual-test-case-design`
- **Low, or no clear spec to design formal cases against** → hand off to
  `manual-exploratory-testing-charters`
- **High** additionally gets flagged as an automation candidate (surfaced to
  the SDET track, not a formal hand-off performed by this skill)

## Worked Example

**Ticket:** "Add discount code field at checkout. Customer enters a code,
gets a % off if valid."

**Impact:** 3 — payment-adjacent (affects the amount charged)

**Likelihood:** 2 — new field with regex/format validation; defined rules,
not open-ended

**Risk score:** Impact 3 x Likelihood 2 = 6 → **High**

```markdown
## Test Scope Memo — Add discount code field at checkout

**Risk score:** Impact 3 x Likelihood 2 = 6 → High

**In-scope risk areas:**
- Invalid discount codes (malformed, non-existent, wrong format)
- Expired discount codes
- Stacking multiple discount codes on one order
- Concurrent redemption of a limited-use code (race condition on the same
  code, possibly the same order)

**Out-of-scope:**
- UI copy/styling of the discount code field — cosmetic, not risk-bearing

**Chain-out:** → manual-test-case-design (High band, full coverage) +
flagged as an automation candidate
```

## Rules

1. **Score before scoping.** Never decide depth from gut feel or from how the
   ticket is worded — compute Impact x Likelihood first.
2. **Every band decision must show its arithmetic.** "High risk" alone is not
   an output; "Impact 3 x Likelihood 2 = 6 → High" is.
3. **In-scope areas must be named risks, not restated ticket text.** "Test the
   discount code field" is not an in-scope risk area; "expired discount
   codes" is.
4. **Out-of-scope requires justification, not just a list.** A memo that
   omits the out-of-scope section, or lists items with no reason, is
   incomplete.
5. **Low band still gets a memo.** Low risk means light-touch depth, not "skip
   planning" — the memo and its chain-out still happen.

## Red Flags — Stop and Rescore

If you catch yourself thinking:
- "This is obviously important/unimportant, no need to score it"
- "Let's just test everything to be safe" (this skips the depth decision the
  score exists to make, and dilutes attention away from real risk)
- "The ticket doesn't say much so I'll guess at coverage" (ambiguous/missing
  AC is itself a Likelihood signal — score it, don't shrug at it)
- Writing an in-scope list of generic actions ("test the happy path", "test
  edge cases") instead of named risks specific to this change

**All of these mean: stop, go back to Step 1, and score properly.**
