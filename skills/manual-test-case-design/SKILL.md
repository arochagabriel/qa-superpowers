---
name: manual-test-case-design
description: Use when writing formal test cases for a field, form, or workflow, downstream of a completed risk assessment - applies equivalence partitioning, boundary value analysis, decision tables, state transition testing, and error guessing to derive concrete cases. Triggers on "write test cases," "design test cases for this field/feature," or having a test scope memo ready to translate into a formal case list.
---

# Manual Test Case Design

## Overview

Ad hoc test-case writing produces coverage that depends on how much time a
tester had and what happened to come to mind — not on what the input space
actually contains. Five structured techniques exist because each exposes a
different class of defect the others miss: partitioning catches "wrong branch
entirely," boundary values catch off-by-one errors, decision tables catch
interacting conditions, state transition testing catches invalid transitions,
and error guessing catches whatever the rules above didn't anticipate.

**Core principle:** derive test cases systematically from the technique(s)
that match the shape of the input, then let error guessing catch what's left
over. Don't invent cases from memory.

**This is downstream of `manual-risk-based-test-planning`.** It consumes the
test scope memo (which risk areas are in scope, at what priority) and
produces a formal test-case table.

## When to Use

Use when:
- Writing formal test cases for a field, form, workflow, or stateful entity
- A test scope memo (or equivalent) already names what's in scope
- The behavior under test has a defined valid range, multiple interacting
  conditions, or state transitions

Don't use when:
- There's no clear spec to design formal cases against — hand off to
  `manual-exploratory-testing-charters` instead
- The risk memo marked the change Low band / smoke-only — formal case design
  is unwarranted overhead there

## The Five Techniques

Apply whichever technique(s) match the shape of what's under test. Below, all
five are applied to the **same shared example — an integer age field, valid
range 18-65 inclusive** — so their outputs sit side by side and a reader can
compare what each technique actually produces.

### Equivalence Partitioning

Equivalence partitioning divides the input space into classes where every
value in a class is expected to be handled identically, then tests one
representative value per class instead of every possible value in it. For the
age field, the classes are: below the valid range (0-17), within the valid
range (18-65), and above the valid range (66+). One representative per class:
**10** (below), **40** (within), **90** (above).

### Boundary Value Analysis (BVA)

BVA targets the edges of each class, because defects cluster at boundaries
(off-by-one errors, `<` vs `<=`) far more than in the middle of a class. For
the age field the boundary sits at 18 and 65, so BVA tests the values at and
immediately adjacent to each edge: **17** (just below the lower boundary,
invalid), **18** (lower boundary, valid), **65** (upper boundary, valid),
**66** (just above the upper boundary, invalid).

### Decision Table

A decision table enumerates every combination of two or more interacting
conditions and the expected outcome for each combination, including
combinations that should be rejected — it exists because testing each
condition in isolation misses defects that only surface when conditions
combine. Extending the age field with a second condition (terms accepted):
age valid AND terms accepted → accepted; age valid AND terms not accepted →
rejected; age invalid AND terms accepted → rejected; age invalid AND terms
not accepted → rejected.

### State Transition Testing

State transition testing models an entity with defined states and verifies
both the valid transitions between them and that invalid transitions are
correctly rejected. The age field becomes stateful once it gates a signup
application that moves through **draft → submitted → approved**: valid
transitions are draft → submitted (once age has passed validation) and
submitted → approved; an invalid transition to test is **approved → draft**
(an approved application should not revert to draft).

### Error Guessing

Error guessing draws on the tester's own experience of how implementations
typically break, adding cases no formal technique above would generate —
inputs a developer didn't think to guard against. For the age field:
non-numeric input (`"abc"`), negative number (`-5`), decimal (`18.5`),
leading zeros (`"018"`), empty string (`""`).

## Required Output: Test Case Table

Every use of this skill produces a table with exactly these columns:

```markdown
| ID | Technique | Input | Expected Result | Priority |
|---|---|---|---|---|
| TC-01 | ... | ... | ... | ... |
```

- **ID** — sequential identifier (TC-01, TC-02, ...)
- **Technique** — which of the five techniques generated this case
- **Input** — the concrete value(s) exercised
- **Expected Result** — what the system should do
- **Priority** — High/Medium/Low, carried from the risk band in the upstream
  test scope memo, not invented per-case

## Chain-Out Rule

- The completed test-case table is handed to **`sdet-playwright-test-authoring`**,
  which selects automation candidates from it — typically the High-priority
  boundary and decision-table rows.
- Anything the formal techniques don't cover (visual regression, usability,
  ambiguous or unanticipated interactions) is handed to
  **`manual-exploratory-testing-charters`** as a charter topic, rather than
  forced into a formal case that doesn't fit it.

## Worked Example

**Field:** integer age, valid range 18-65 inclusive, gating a signup form
alongside a terms-acceptance checkbox and an application state machine
(draft → submitted → approved).

| ID | Technique | Input | Expected Result | Priority |
|---|---|---|---|---|
| TC-01 | Equivalence Partitioning | age = 10 | Rejected — below valid range | Medium |
| TC-02 | Equivalence Partitioning | age = 40 | Accepted — within valid range | High |
| TC-03 | Equivalence Partitioning | age = 90 | Rejected — above valid range | Medium |
| TC-04 | Boundary Value Analysis | age = 17 | Rejected — one below lower boundary | High |
| TC-05 | Boundary Value Analysis | age = 18 | Accepted — lower boundary | High |
| TC-06 | Boundary Value Analysis | age = 65 | Accepted — upper boundary | High |
| TC-07 | Boundary Value Analysis | age = 66 | Rejected — one above upper boundary | High |
| TC-08 | Decision Table | age = 40, terms accepted | Accepted | High |
| TC-09 | Decision Table | age = 40, terms not accepted | Rejected — terms required | High |
| TC-10 | Decision Table | age = 10, terms accepted | Rejected — age invalid | Medium |
| TC-11 | Decision Table | age = 10, terms not accepted | Rejected — both conditions invalid | Low |
| TC-12 | State Transition | draft → submitted (age 40, valid) | Transition succeeds | Medium |
| TC-13 | State Transition | submitted → approved | Transition succeeds | Medium |
| TC-14 | State Transition | approved → draft | Transition rejected — invalid reversal | Medium |
| TC-15 | Error Guessing | age = "abc" | Rejected — non-numeric input | High |
| TC-16 | Error Guessing | age = -5 | Rejected — negative number | High |
| TC-17 | Error Guessing | age = 18.5 | Rejected — decimal not accepted | Medium |
| TC-18 | Error Guessing | age = "018" | Accepted if parsed as 18, else rejected — verify leading-zero handling explicitly | Medium |
| TC-19 | Error Guessing | age = "" | Rejected — empty input | High |

## Rules

1. **Don't design from memory.** Match the technique to the shape of the
   input — a range implies partitioning + BVA, interacting conditions imply a
   decision table, a stateful entity implies state transition testing — then
   always layer error guessing on top.
2. **BVA always accompanies a range.** If a field has a valid range, boundary
   values are mandatory, not optional; the partition case alone misses
   off-by-one defects.
3. **Decision tables must include rejected combinations.** A table listing
   only the all-conditions-pass row is a happy-path list, not a decision
   table.
4. **Priority comes from risk, not technique.** Carry priority from the
   upstream risk band; don't rank one technique's cases above another's by
   default.
5. **Error guessing is additive, not a substitute.** It supplements the
   formal techniques; it never replaces BVA or partitioning when a range
   exists.

## Red Flags — Stop and Reconsider

If you catch yourself:
- Writing only one or two happy-path rows for a field that has a defined
  valid range
- Skipping boundary values because "the partition case already covers it"
- Building a decision table with only the all-conditions-pass row
- Relying on error guessing as the only technique used

**All of these mean: go back and apply the missing technique(s) before
calling the case list done.**
