---
name: sdet-test-automation-review
description: Use when reviewing a pull request that adds or changes Playwright or API test code before it merges. Applies a 5-point checklist (flakiness, coverage, over-mocking, selector fragility, redundancy) as concrete greppable checks, requires an explicit approve-or-request-changes verdict with line-referenced comments, and routes any real product bug found during review to bug-triage-and-reporting instead of just commenting on the PR. Triggers on "review this test PR," "review this Playwright spec," "review this API test," or a PR produced by sdet-playwright-test-authoring / sdet-api-test-automation ready for review before merge.
---

# SDET Test Automation Review

## Overview

A test-code review that reads the diff, thinks "looks fine," and approves has
checked nothing. Test code has failure modes invisible to a casual skim: a
`waitForTimeout` that only flakes under CI load, a selector that breaks the
next time a class is renamed, a mock so complete the test would pass even if
the endpoint under test were deleted. None of these show up as a compile
error or a failing assertion today — they show up months later as a flaky
build, a silent coverage gap, or a green suite sitting on top of broken
behavior.

**Core principle:** review test code against five concrete, greppable
failure modes — never a vague "does this look okay" pass — and end with an
explicit verdict: approve, or request changes with comments that name the
exact line and the exact defect. If the review turns up a real product bug
rather than a test-code problem, that bug gets routed to
`bug-triage-and-reporting`, not left as a PR comment for someone to notice.

**This is downstream of `sdet-playwright-test-authoring` and
`sdet-api-test-automation`.** It consumes the test file(s) those skills
produce and decides whether the automation itself is sound — it does not
re-litigate which cases should have been automated (that was decided
upstream by `manual-test-case-design` / `manual-api-test-design`).

## When to Use

Use when:
- A PR adds or modifies a Playwright spec, page object, API test, or test
  fixture, and needs review before merge
- Auditing an existing test file for flakiness or brittleness even outside a
  PR (e.g. as part of triaging a flaky CI run)

Don't use when:
- The diff only touches application code with no test changes — that's a
  regular code review, not this skill
- No test case has been designed or automated yet — that's
  `sdet-playwright-test-authoring` or `sdet-api-test-automation`, not review

## The 5-Point Checklist

Run all five checks against every changed test file. Each one is a concrete
thing to search for, not a general impression.

### 1. Flakiness

Grep for and flag each of these on sight:

- **`waitForTimeout`, `sleep(`, `time.sleep(`, or any other hardcoded
  numeric delay.** A fixed sleep is never correct — flag the exact call,
  e.g. "line 12: `await page.waitForTimeout(3000);` — replace with a
  web-first auto-waiting assertion (`expect(locator).toBeVisible()` /
  `.toHaveText()`), since a fixed delay either wastes time or still races
  the UI under load."
- **Execution-order dependence.** Look for `test.describe.serial`, tests
  that reference state only a previous test's UI action would have created,
  or assertions that only hold if the file runs top-to-bottom. Flag: "test
  at line N only passes if the test above it ran first and created X —
  each test must pass alone, in isolation, and in any order."
- **A fixture mutated by one test and read by another.** Look for a
  module-level `let`/`var` (not inside a `beforeEach`/fixture scope)
  assigned in one `test()` body and referenced in a different `test()`
  body. Flag the exact variable and both line numbers: "line 8 declares
  `let orderId;` at module scope; line 15 assigns it inside test A; line 27
  reads it inside test B — test B silently depends on test A having run."

### 2. Coverage

For every new or changed source code path in the diff (new branch, new
endpoint, new error case, new UI state), check whether a corresponding test
exists at all:

- Diff a new `if`/`catch`/early-return branch against the test file — is
  there a test whose input actually drives execution down that branch?
- A new endpoint or page object method with zero references from any
  `test()` body is a coverage gap — flag it by name: "the diff adds
  `applyDiscountCode` handling for an expired code, but no test submits an
  expired code — this path has no test coverage."
- Absence of a test is itself a finding — don't wait for a bug report to
  raise it.

### 3. Over-Mocking

Grep for `jest.mock(`, `sinon.stub(`, `nock(`, `respx.mock(`,
`page.route(`, or any mock/stub setup, and check what it targets:

- **Is the system under test's own endpoint or module mocked?** If the
  test mocks `POST /orders` and then asserts against the mock's canned
  response, the test will pass forever regardless of what the real
  `/orders` implementation does — flag it by name: "line 6:
  `respx.post('/orders').mock(...)` mocks the endpoint under test itself;
  this test can never fail even if `/orders` is broken."
- **Is every dependency mocked, leaving no real code path exercised?** A
  test with a mock for the database, the API client, and the response
  parser has nothing left to actually run. Third-party dependencies the
  system under test calls out to (payment gateway, email/SMS provider) are
  fine to mock; the thing the PR is supposed to be testing is not.

### 4. Selector Fragility

Grep for raw CSS/XPath selectors in any spec or page object:

- `page.locator('.` / `page.locator('#` / `page.$(` / `//div` / `//span` /
  class-chain selectors (`.btn.btn-primary.submit-2`) / structural
  selectors (`nth-child`, `div > span`)
- Flag each one by exact string and line: "line 4:
  `page.locator('.btn.btn-primary.submit-2')` — tied to styling classes
  that can change on a CSS refactor with no behavior change; replace with
  `getByRole('button', { name: '...' })` or `getByTestId(...)`."
- A selector is acceptable only if it targets role, label, or test-id, per
  the locator preference order (`getByRole` > `getByLabel` > `getByTestId`
  > CSS/XPath) established in `sdet-playwright-test-authoring`. CSS/XPath
  present in a diff is a fragility finding unless the PR explains why none
  of the three preferred options exist — in which case the missing
  accessibility hook is itself worth flagging.

### 5. Redundancy

Compare the new test's input and assertions against every existing test in
the same file/suite:

- Does the new test exercise the same code path with an input the suite
  already covers, adding no new branch, boundary, or error case?
- Flag by name and cite the existing test: "the new test
  `'applying SAVE10 shows updated total'` at line 40 covers the same valid-
  code path as the existing `'valid discount code updates order total'` at
  line 12, with no new input or branch — either parametrize one test or
  explain what distinct path this covers."
- A near-duplicate test title is a signal to check, not proof by itself —
  confirm by comparing the actual input value and assertion, not just the
  name.

## Output Format

**Every review ends in exactly one of two states — never a general
impression:**

1. **Approve.** All five checks pass with no findings. State this
   explicitly: "Approve — no flakiness, coverage gaps, over-mocking,
   fragile selectors, or redundancy found."
2. **Request changes**, with one comment per finding, each comment naming:
   - the file and line number (or exact selector/string when line numbers
     aren't available, e.g. reviewing a pasted diff),
   - which of the five checklist categories it falls under,
   - the concrete fix.

**"Looks fine," "needs work," or "consider improving selectors" with no
specifics is never an acceptable output** — every finding must be traceable
to an exact line or exact string in the diff, and every request-changes
verdict must list at least one such finding.

## Bug-vs-Test-Code Routing Rule

**A test automation review only judges the test code. If it surfaces
evidence that the *product* is actually behaving wrong — not that the test
is written wrong — that is a bug, and it gets routed to
`bug-triage-and-reporting`, not left as a PR review comment.**

Signs the review has crossed from test-code quality into an actual product
bug:
- An assertion was written to match what the app currently does, and what
  the app currently does contradicts the accepted test case or acceptance
  criterion the automation was supposed to encode
- A "flaky" test turns out to be flaky because the *feature* has a real
  race condition, not because the test lacks an auto-waiting assertion
- Loosening a mock or fixture would reveal the real endpoint returns wrong
  data, a wrong status code, or a schema violation

When this happens: file it through `bug-triage-and-reporting` as its own
item, and still request changes on the PR for the test-code issue (e.g. "the
assertion at line 20 was written to match current behavior, which appears to
contradict the accepted case — filing this as a bug via
`bug-triage-and-reporting`; separately, this test still needs a real
`getByRole` locator instead of the `.error-msg` CSS selector at line 14").
The two are independent outputs — a bug report is not a substitute for the
test-code review verdict, and a PR comment is not a substitute for a bug
report.

## Chain-In / Chain-Out Rule

- **Chain-in:** consumes a PR's test file(s) produced by
  `sdet-playwright-test-authoring` or `sdet-api-test-automation` — it
  reviews the automation, it does not re-decide which cases should exist
  (that happened upstream in `manual-test-case-design` /
  `manual-api-test-design`).
- **Chain-out:** produces an approve or request-changes verdict on the PR.
  If the review surfaces an actual product bug rather than a test-code
  defect, that bug is additionally routed to `bug-triage-and-reporting` —
  the review verdict alone is not sufficient hand-off for a real bug found
  along the way.

## Worked Example

**Prompt:** "Review this diff before merge."

```diff
+ test('applying a valid discount code updates the order total', async ({ page }) => {
+   await page.goto('/checkout');
+   await page.fill('.discount-input', 'SAVE10');
+   await page.click('.btn.btn-primary.submit-2');
+   await page.waitForTimeout(3000);
+   expect(await page.locator('.order-total').textContent()).toBe('$90.00');
+ });
```

**Review:**

**Verdict: Request changes**

1. **Line 5 — Flakiness.** `await page.waitForTimeout(3000);` is a
   hardcoded delay. Replace it with an auto-waiting assertion on the total
   itself (see finding 4) — the fixed 3s wait either stalls the suite when
   the app responds faster, or still races the UI under load, and can never
   be correct either way.
2. **Line 4 — Selector fragility.** `.btn.btn-primary.submit-2` is a raw
   CSS class chain tied to styling, not to what the element is. Replace
   with `getByRole('button', { name: 'Apply' })` (or the button's actual
   accessible name) — this selector breaks the moment `btn-primary` is
   renamed in a CSS refactor with zero behavior change.
3. **Line 3 — Selector fragility.** `.discount-input` is also a raw CSS
   selector. Replace with `getByLabel('Discount code')` if the input has an
   associated label, per the locator preference order (`getByRole` >
   `getByLabel` > `getByTestId` > CSS/XPath).
4. **Line 6 — Flakiness (snapshot read).** `await
   page.locator('.order-total').textContent()` reads the DOM once and
   compares strings, instead of `await
   expect(page.locator('.order-total')).toHaveText('$90.00')`, which
   auto-waits and retries until the total settles — combined with removing
   the `waitForTimeout` above, this is what actually eliminates the race
   this test currently papers over with a fixed delay.

No coverage, over-mocking, or redundancy findings on this diff — the checks
still ran, they simply didn't surface anything.

**What an approve looks like**, for contrast — the same case written
following `sdet-playwright-test-authoring`'s conventions:

```typescript
test('applying a valid discount code updates the order total', async ({ page }) => {
  await page.goto('/checkout');
  const checkout = new CheckoutPage(page);

  await checkout.applyDiscountCode('SAVE10');

  await expect(checkout.orderTotal()).toHaveText('$90.00');
});
```

**Verdict: Approve.** Locators are role/label-based inside the page object
(no CSS class chains in the spec), no `waitForTimeout`, the assertion
auto-waits via `toHaveText` rather than snapshotting `.textContent()` once,
and this exercises a distinct input/path from any existing test in the
file.

## Rules

1. **Run all five checklist items on every review — flakiness, coverage,
   over-mocking, selector fragility, redundancy** — skipping one because
   the diff "looks small" is how the missed ones slip through.
2. **Every finding names an exact line or exact string.** A finding that
   can't be pointed at in the diff isn't a finding yet — keep looking until
   it can be.
3. **The verdict is always approve or request-changes, never a hedge.**
   "Mostly fine" or "a few nits" without an explicit verdict word is not an
   acceptable review output.
4. **A request-changes verdict requires at least one concrete finding.**
   If nothing concrete was found, the correct verdict is approve, not
   vague requested changes.
5. **A real product bug found during review is routed to
   `bug-triage-and-reporting`, in addition to, not instead of, the PR
   verdict.**

## Red Flags — Stop and Redo the Review

If you catch yourself:
- Writing "looks good" / "LGTM" / "needs some polish" without a line
  reference
- Approving a diff that still contains `waitForTimeout`, a hardcoded
  `sleep`, or a raw CSS/XPath selector you noticed but didn't flag
- Noticing a new code path with no test touching it and saying nothing
  because "the PR is small"
- Noticing the test mocks the exact endpoint the PR claims to be testing
  and approving anyway because "the mock returns a 201"
- Finding what looks like a real product bug and leaving it as a PR
  comment instead of routing it to `bug-triage-and-reporting`

**All of these mean: stop, go back to the 5-point checklist and the output
format above, and redo the review before posting a verdict.**
