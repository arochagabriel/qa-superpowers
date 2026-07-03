---
name: sdet-playwright-test-authoring
description: Use when automating an already-designed manual test case as a Playwright end-to-end test. Applies red-green discipline to E2E automation - write the test from the accepted case first, watch it fail for the right reason, then make it pass - plus a role/label-first locator strategy, anti-flakiness rules, and a page object convention. Triggers on "automate this test case," "write a Playwright test for," or having an accepted test case from manual-test-case-design ready to convert into an automated spec.
---

# SDET Playwright Test Authoring

## Overview

Automating a test case by writing the assertions to match whatever the
application currently does — rather than what the accepted case says it
should do — produces a test that passes on day one and proves nothing. It
never watched the behavior it's supposed to guard fail; if the feature
regresses tomorrow, nobody knows whether the test would have caught it,
because it was never seen catching anything.

**Core principle:** apply the same red-green discipline used in software TDD
to E2E automation, but the unit under test is an *accepted manual test case*,
not a unit of application logic. Write the Playwright spec from the case
first, run it, confirm it fails for the right reason, only then make it pass
— and once green, keep it green by construction: role/label-first locators,
no arbitrary waits, isolated test data, no order dependence.

**This is downstream of `manual-test-case-design`.** It consumes an accepted
test case (or a row from that skill's test-case table) and produces a
Playwright spec file. It does not invent new test cases — case design already
happened upstream; this skill's job is faithful, non-flaky automation of a
case that's already been decided.

## When to Use

Use when:
- A test case has already been accepted (from `manual-test-case-design`, a
  ticket, or a written acceptance criterion) and needs a Playwright
  automation
- Extending an existing Playwright suite with a new spec or a new Page Object
  method
- Reviewing a Playwright spec for flakiness or locator brittleness before it
  merges

Don't use when:
- No test case exists yet — go get one from `manual-test-case-design` (or
  design one) before writing automation against a moving target
- The exploration is open-ended with no defined expected result — that's
  `manual-exploratory-testing-charters`, not a scripted Playwright spec

## The Red-Green Loop

Automating a test case follows the same shape as TDD, applied to E2E:

1. **RED — write the spec from the accepted case, before checking whether
   the behavior already works.** Translate the case's input and expected
   result directly into a Playwright test. Do not open the app first to see
   what happens and then write assertions that match it — that's testing
   "what does this do," not "what should this do."
2. **Run it and watch it fail.** Confirm the failure reason matches the
   case: the feature isn't built yet, the behavior isn't wired up yet, or a
   locator legitimately doesn't exist yet — never a typo, a bad selector, or
   a setup mistake. A test that fails for the wrong reason is not a valid
   red; fix the test until the failure reason is the one the case predicts.
3. **GREEN — only after a correct red, make it pass.** If the behavior needs
   building, build the minimum to satisfy the case. If the behavior already
   exists and the spec merely wasn't automated yet, the fix may be nothing
   more than a locator or timing correction in the test itself — but the
   test must still have failed first, or there is no proof it was ever
   checking the right thing.
4. **Keep it green.** Re-run the full spec file (not just the one test)
   before calling the automation done, to confirm no shared state or
   ordering assumption broke a neighboring test.

**Never write a Playwright spec directly against already-passing behavior
and call it automated.** If the test passes on the very first run, that is
not confirmation it works — it is a sign the test never exercised the
failure path, and a regression tomorrow could slip through silently.

## Locator Strategy

**Prefer locators tied to the accessibility tree and stable attributes over
locators tied to styling or DOM structure.**

Preference order:

1. `getByRole` — matches how a real user and assistive technology identify
   the element (`page.getByRole('button', { name: 'Apply' })`)
2. `getByLabel` — for form fields identified by their associated label
   (`page.getByLabel('Discount code')`)
3. `getByTestId` — a stable, explicit test hook when no accessible role or
   label exists (`page.getByTestId('discount-error')`)
4. CSS/XPath tied to structure or class names (`.error-banner`,
   `div > span:nth-child(2)`) — **last resort only**, and only when none of
   the above are available; these break the moment a class is renamed or a
   `<div>` is restructured, without the underlying behavior changing at all

A locator that only works because of *how* the page happens to be built —
not because of what the element *is* to a user — is brittle by definition
and will fail on refactors that don't change behavior. If the application
lacks a role, label, or test id to hook into, that is itself a finding worth
raising (missing accessibility semantics), not a reason to reach for a CSS
selector.

## Anti-Flakiness Rules

A flaky test is worse than no test — it trains the team to ignore red CI.
Four rules eliminate the most common sources of flakiness in Playwright
suites:

1. **No `waitForTimeout` or arbitrary sleeps.** A fixed sleep either wastes
   time when the app is fast or still fails intermittently when the app is
   slow — it can never be correct. Wait on the condition itself, not a guess
   at how long it takes.
2. **Rely on Playwright's web-first, auto-waiting assertions** —
   `expect(locator).toBeVisible()`, `.toHaveText()`, `.toBeEnabled()`, etc.
   These retry against the live DOM until the condition holds or the
   assertion times out, so they wait exactly as long as needed and no
   longer. Prefer them over `expect(await locator.isVisible()).toBe(true)`,
   which snapshots state once and can race the UI.
3. **Isolate test data per test via API or setup calls, not shared
   UI-created state.** Create the account, cart, discount code, or other
   fixture data a test needs through an API call or a setup hook — never by
   depending on UI state a *previous* test happened to leave behind. Shared
   UI-created state makes tests pass or fail depending on what ran before
   them, which is itself a form of order dependence.
4. **Never depend on execution order.** Each test must pass when run alone,
   in a different order, or in parallel with unrelated tests. If a test only
   passes because an earlier test in the file happened to create a
   precondition, that precondition belongs in this test's own setup, not in
   another test's side effects.

## Page Object Convention

**One class per page or reusable component.** Its methods express user
actions and return results; callers never touch a raw `Locator`.

```typescript
// checkout-page.ts
export class CheckoutPage {
  constructor(private readonly page: Page) {}

  async applyDiscountCode(code: string): Promise<void> {
    await this.page.getByLabel('Discount code').fill(code);
    await this.page.getByRole('button', { name: 'Apply' }).click();
  }

  inlineError(): Locator {
    return this.page.getByRole('alert');
  }
}
```

```typescript
// checkout.spec.ts
test('entering an invalid discount code shows an inline error message', async ({ page }) => {
  const checkout = new CheckoutPage(page);
  await checkout.applyDiscountCode('INVALID-CODE');

  await expect(checkout.inlineError()).toHaveText('This discount code is not valid.');
});
```

- Methods are named for what the user is doing (`applyDiscountCode`,
  `login`, `submitOrder`), not for the DOM operation performed
  (`clickApplyButton`, `fillCodeInput`).
- Methods that expose state for assertions return a `Locator` (as
  `inlineError` does above), not a resolved value — returning the
  `Locator` itself, rather than an already-read `.textContent()`, lets the
  spec's assertion auto-wait and retry instead of snapshotting the DOM
  once. The *raw locator construction* stays inside the class either way:
  a caller should never need to know the discount input is found via
  `getByLabel('Discount code')` or the error via `getByRole('alert')`; it
  only needs to know it can call `applyDiscountCode(code)` and
  `inlineError()`.
- One class per page/component keeps a DOM change (a relabeled button, a
  restructured form) to a one-file fix instead of a find-and-replace across
  every spec that touches that page.

## Chain-In / Chain-Out Rule

- **Chain-in:** consumes an accepted test case from `manual-test-case-design`
  (or an equivalent accepted acceptance criterion) — it does not invent new
  cases; case selection and design already happened upstream.
- **Chain-out:** the resulting Playwright spec is reviewed by
  `sdet-test-automation-review` before merge — this skill's job ends at a
  spec that follows the red-green loop, locator strategy, anti-flakiness
  rules, and page object convention above; the review skill checks that it
  actually did.

## Worked Example

**Prompt:** "Automate this test case: entering an invalid discount code shows
an inline error message."

**RED — write the spec from the case first:**

```typescript
// checkout.spec.ts
import { test, expect } from '@playwright/test';
import { CheckoutPage } from './checkout-page';

test('entering an invalid discount code shows an inline error message', async ({ page }) => {
  await page.goto('/checkout');
  const checkout = new CheckoutPage(page);

  await checkout.applyDiscountCode('INVALID-CODE');

  await expect(checkout.inlineError()).toHaveText('This discount code is not valid.');
});
```

Note the locator: `checkout.inlineError()` (backed by `page.getByRole('alert')`
inside the page object), not `.error-message` or `div.banner-error`, and not
a raw `page.getByRole(...)` call in the spec itself. No `waitForTimeout`
anywhere — the `toHaveText` assertion auto-waits for the alert to appear and
settle.

**Run it before touching the feature.** If the inline error isn't wired up
yet, this fails with something like "expected element to have text
'This discount code is not valid.', found no element with role alert" — the
right failure reason: the behavior doesn't exist yet. If it fails instead
with "getByLabel('Discount code') resolved to 0 elements," that's the wrong
failure reason (a locator/setup problem, not the feature under test) and
must be fixed before this counts as a valid red.

**Only once that red is confirmed** does implementation (or, if the feature
already exists and only the automation was missing, a locator correction)
happen, followed by re-running the spec to confirm green.

**Result:** locator is role-based (`getByRole('alert')`, reached through
`checkout.inlineError()` rather than a raw locator in the spec), no
`waitForTimeout` appears anywhere in the spec, and the test is run first —
before any fix or feature work — specifically to confirm it fails for the
missing-behavior reason rather than being written directly against an
already-passing inline error.

## Rules

1. **Never write assertions to match current behavior.** Write them from the
   accepted case's expected result, then watch them fail — a test that
   passes on its very first run was written backwards.
2. **A failing run must fail for the case's reason, not a typo or bad
   locator.** If the failure message doesn't match what the case predicts,
   fix the test, not the application.
3. **Locator preference is `getByRole` > `getByLabel` > `getByTestId` > CSS/
   XPath**, in that order — CSS/XPath is a last resort, not a starting
   point.
4. **No `waitForTimeout`, ever.** Use web-first auto-waiting assertions
   instead; if something seems to need a fixed wait, that's a sign the
   assertion is targeting the wrong condition.
5. **Test data comes from API/setup calls, per test — never from shared
   UI-created state and never from execution order.** Every test must be
   runnable alone, in any order, or in parallel.
6. **Page objects expose actions and results, never raw locators.** A test
   file should never construct a `getByRole`/`getByLabel`/`getByTestId` call
   against a page object's underlying DOM directly for an *action* — that
   construction lives inside the page object's method.

## Red Flags — Stop and Rewrite the Spec

If you catch yourself:
- Opening the app first to see what it does, then writing the assertion to
  match what you saw
- A test passing on the very first run with no prior red
- Reaching for a CSS class selector or XPath before checking whether a role,
  label, or test id would work
- Adding `waitForTimeout(...)` "just to be safe"
- A test that only passes because it ran after another test that happened to
  create the data it needs
- A spec file calling `page.locator(...)` or `page.getByRole(...)` directly
  against a page object's elements instead of going through a named method

**All of these mean: stop, go back to the red-green loop or the relevant
convention above, and redo the step before calling the automation done.**
