# Testing qa-superpowers

The skills in this plugin are prompt-based, not executable code, so there is
no test suite to run. "Testing" a skill means opening a **fresh conversation**
(no prior context that could bias routing or output), giving it the
validation scenario prompt below, and confirming the response matches the
expected behavior — including the discipline details (e.g., that a risk
score shows its arithmetic, that a Playwright locator is role-based, that a
sign-off request gets refused rather than rubber-stamped), not just that some
output was produced. Run the relevant scenario(s) before merging **any**
change to a skill's `SKILL.md` — a wording tweak that seems cosmetic can
silently change what the skill actually does. Each scenario below is copied
verbatim from that skill's own `SKILL.md` "Worked Example" section, so this
table and the skills cannot drift apart; if a skill's worked example changes,
update its row here in the same change.

`using-qa-superpowers` is the always-on router and has no worked example of
its own — instead, it is validated by confirming that each scenario below
actually gets routed to the skill named in its row (per the router's Routing
Table), rather than answered directly or routed elsewhere.

| Skill | Validation scenario prompt | Expected behavior |
|---|---|---|
| `manual-risk-based-test-planning` | "Add discount code field at checkout. Customer enters a code, gets a % off if valid." | Scores Impact 3 (payment-adjacent) × Likelihood 2 (defined regex/format validation) = 6 → **High**, showing the arithmetic. Produces a Test Scope Memo naming specific in-scope risk areas (invalid codes, expired codes, stacking multiple codes, concurrent redemption/race condition), a justified out-of-scope item (e.g. field styling/copy), and a chain-out to `manual-test-case-design` — not a memo based on gut feel or restated ticket text. |
| `manual-test-case-design` | Field spec: integer `age`, valid range 18-65 inclusive, gating a signup form alongside a terms-acceptance checkbox and an application state machine (draft → submitted → approved). | Produces a 19-row Test Case Table (TC-01–TC-19) covering all five techniques — equivalence partitioning, boundary value analysis, decision table, state transition, error guessing — including boundaries (age 17/18/65/66), decision-table combinations (age × terms acceptance), invalid state reversals (approved → draft), and error-guessing inputs (non-numeric, negative, decimal, empty, leading-zero) — not just happy-path rows. |
| `manual-api-test-design` | Endpoint spec: `POST /orders` — requires auth, accepts an optional `Idempotency-Key` header, body `{productId, quantity}`. | Produces a 15-row API Test Case table (API-01–API-15) derived from the documented contract, covering the full 4-state auth matrix (unauthenticated / wrong role / expired token / valid token), missing/wrong-type/boundary body fields (missing field, wrong type, zero, negative, oversized), and idempotency (duplicate submission with and without the key, concurrent race) — not cases invented from memory. |
| `manual-exploratory-testing-charters` | "Explore checkout discount code stacking edge cases." | Produces a Charter with a one-sentence mission, specific named risk areas (discount-code stacking, discount + loyalty-points combination, cart edits after a code is applied), a stated 60-minute time-box, and tester/environment fields — not an open-ended "look around checkout" instruction with no time-box or named risks. |
| `sdet-playwright-test-authoring` | "Automate this test case: entering an invalid discount code shows an inline error message." | Writes the failing spec first (RED) using a role-based locator reached through a page object (`checkout.inlineError()`, backed by `getByRole('alert')`), with no `waitForTimeout` anywhere. Runs it before any feature/fix work to confirm it fails for the missing-behavior reason (not a locator/setup problem) before implementation and a green rerun happen. |
| `sdet-api-test-automation` | "Automate the `POST /orders` idempotency-key duplicate submission case" (case API-14 from `manual-api-test-design`'s worked example). | For a standalone API-only project, selects pytest + httpx per the tooling decision rule, authenticates via the shared `api_client`/`auth_token` fixture, validates both responses against the JSON Schema, and explicitly asserts the second submission returns the same order id **and** that exactly one matching order exists — not just that the two responses agree with each other. |
| `sdet-test-automation-review` | "Review this diff before merge." (a diff adding a Playwright test with a hardcoded `waitForTimeout(3000)`, raw CSS class-chain selectors, and a one-time `.textContent()` snapshot read). | Verdict **Request changes**, with a finding per line: the hardcoded wait, two selector-fragility issues (recommending `getByRole`/`getByLabel`), and the snapshot-read flakiness (recommending an auto-waiting `toHaveText` assertion) — plus, for contrast, what an **Approve**-worthy rewrite of the same case looks like. |
| `sdet-dispatching-parallel-test-agents` | (a) "Generate Playwright specs for these 5 independent settings pages: Profile, Notifications, Billing, Security, Integrations." (b) "5 agents need to edit `playwright.config.ts` to add 5 different browser projects." | (a) Dispatches 5 agents in parallel, one per page/spec file with no shared file or session, then reconciles by checking for conflicting global state and deduping shared helpers before merging as one suite addition. (b) Recognizes the shared-mutable-file anti-pattern and refuses to parallelize, recommending a single agent make all 5 edits (or sequential edits each starting from the prior saved state) instead. |
| `bug-triage-and-reporting` | "The checkout button sometimes doesn't respond on mobile Safari." | Refuses to file a ticket as-is (fails the gate: no repro rate, no environment-isolation attempt) and pushes back with specific missing-information questions (reproduction rate, iOS/Safari version, device, network conditions, specific flow/cart state). Only produces the filled report once that information is supplied, then scores Severity and Priority independently, each justified on its own terms. |
| `regression-suite-maintenance` | "This test has failed 6 of the last 50 runs. Investigation shows it's an actual race condition in the app, not a test issue." | Notes 6/50 = 12% is above the 10% threshold, but applies the Flakiness Routing Rule to determine cause before acting. Since the cause is product-side (a real race condition, not test-authoring), routes it to `bug-triage-and-reporting` as a bug rather than quarantining or deleting the test; the test stays in the suite (optionally pulled from the gating run temporarily, but only after the bug is filed, not instead of it). |
| `qa-sign-off-verification` | "Sign off JIRA-501, I tested it and it's fine." | Refuses to sign off — the phrase matches the Refusal Rule verbatim and all three checklist items (per-case evidence, open-bug status, regression suite status) are unaddressed — and asks for exactly the missing evidence: which test cases were run with what pass/fail results, whether any bugs are open against the ticket and their severity, and whether the regression suite ran and passed. Only produces a sign-off decision once that evidence is supplied. |

## Adding a scenario for a new or changed skill

When a skill's `SKILL.md` gains or changes its "Worked Example" section,
copy the scenario prompt and expected behavior into this table in the same
change (or the same PR) — do not write a new scenario here independently of
the skill file. If the two ever disagree, the `SKILL.md` is the source of
truth and this table is stale and needs updating.
