# QA Superpowers Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish the `qa-superpowers` Claude Code plugin: 12 skills (router + 4 manual + 4 SDET + 3 cross-cutting) that give QA engineers a disciplined, phase-based testing methodology, installable by anyone via `/plugin marketplace add`.

**Architecture:** A flat `skills/` directory (prefix-named `manual-*` / `sdet-*` / unprefixed for cross-cutting and the router), each skill self-contained in its own folder with a `SKILL.md`. Scaffolding and distribution metadata live in `.claude-plugin/`. Design reference: `docs/superpowers/specs/2026-07-03-qa-superpowers-design.md`.

**Tech Stack:** Claude Code plugin format (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`), Markdown skill files, git, GitHub (`gh` CLI) for hosting.

## Global Constraints

- All repo content (file names, `SKILL.md` bodies, docs, README) is written in English. Spec source: `docs/superpowers/specs/2026-07-03-qa-superpowers-design.md`.
- Plugin name: `qa-superpowers`. Initial version: `0.1.0` (semver).
- Author for `plugin.json` / `marketplace.json`: name `Gabriel Arocha`, email `mr.gabrielarocha@gmail.com`.
- `skills/` is a **flat** directory. Skill folder names use prefixes: `manual-*` for the manual track, `sdet-*` for the SDET track, no prefix for cross-cutting skills and the router. Never create nested subfolders under `skills/`.
- Performance testing and CI/pipeline-integration skills are explicit **non-goals** for this plan — do not add them.
- Every `SKILL.md` is authored by invoking `superpowers:writing-skills` (its frontmatter/content conventions apply), and every skill task ends by running the task's validation scenario in a real conversation before being marked done — this is the "test" for prompt-content tasks, standing in for unit tests.
- These are content artifacts, not code: the "Interfaces" block in each task below lists the exact skill-name strings and cross-references other tasks rely on, not function signatures.

---

### Task 1: Scaffold plugin skeleton and verify skill discovery

**Files:**
- Create: `.claude-plugin/plugin.json`
- Create: `.claude-plugin/marketplace.json`
- Create: `skills/_smoke-test/SKILL.md` (temporary — deleted at the end of this task)
- Create: `README.md` (skeleton only; fully written in Task 14)
- Create: `.gitignore`

**Interfaces:**
- Produces: the exact plugin name `qa-superpowers` and flat, prefix-named `skills/` layout that every later task's skill folder must live under.

- [ ] **Step 1: Create directory structure**

```bash
cd ~/qa-superpowers
mkdir -p .claude-plugin skills docs/superpowers/specs docs/superpowers/plans
```

- [ ] **Step 2: Write `plugin.json`**

```json
{
  "name": "qa-superpowers",
  "description": "A disciplined, phase-based testing methodology for QA engineers - manual, SDET, or both - modeled on obra/superpowers",
  "version": "0.1.0",
  "author": {
    "name": "Gabriel Arocha",
    "email": "mr.gabrielarocha@gmail.com"
  },
  "homepage": "https://github.com/gabrielarocha/qa-superpowers",
  "repository": "https://github.com/gabrielarocha/qa-superpowers",
  "license": "MIT",
  "keywords": [
    "skills",
    "qa",
    "testing",
    "sdet",
    "playwright",
    "test-design",
    "workflows"
  ]
}
```

- [ ] **Step 3: Write `marketplace.json`**

```json
{
  "name": "qa-superpowers-dev",
  "description": "Development marketplace for the QA Superpowers skills library",
  "owner": {
    "name": "Gabriel Arocha",
    "email": "mr.gabrielarocha@gmail.com"
  },
  "plugins": [
    {
      "name": "qa-superpowers",
      "description": "A disciplined, phase-based testing methodology for QA engineers - manual, SDET, or both - modeled on obra/superpowers",
      "version": "0.1.0",
      "source": "./",
      "author": {
        "name": "Gabriel Arocha",
        "email": "mr.gabrielarocha@gmail.com"
      }
    }
  ]
}
```

- [ ] **Step 4: Write a temporary smoke-test skill**

`skills/_smoke-test/SKILL.md`:

```markdown
---
name: _smoke-test
description: Temporary skill used only to verify plugin skill discovery during qa-superpowers scaffolding. Not a real skill - delete after Task 1.
---

# Smoke Test

If you can see this skill listed as available, flat-directory skill discovery for qa-superpowers works.
```

- [ ] **Step 5: Write `.gitignore`**

```
.DS_Store
```

- [ ] **Step 6: Write README skeleton**

```markdown
# QA Superpowers

A disciplined, phase-based testing methodology for QA engineers, modeled on
[obra/superpowers](https://github.com/obra/superpowers).

> Full install instructions, skill list, and contribution guide land in Task 14.
```

- [ ] **Step 7: Verify discovery — ask the user to install the local plugin**

This step needs the user to run two slash commands in their own Claude Code session (plugin install/marketplace management isn't reachable from a shell command):

Ask the user to run:
```
/plugin marketplace add ~/qa-superpowers
/plugin install qa-superpowers
```

Expected: after running these, a subsequent system-reminder or skill listing in that session includes `_smoke-test` as an available skill. Confirm this with the user before continuing.

- [ ] **Step 8: Remove the smoke-test skill**

```bash
cd ~/qa-superpowers
rm -rf skills/_smoke-test
```

- [ ] **Step 9: Commit**

```bash
cd ~/qa-superpowers
git add .claude-plugin README.md .gitignore
git commit -m "Scaffold qa-superpowers plugin skeleton"
```

---

### Task 2: Router skill — `using-qa-superpowers`

**Files:**
- Create: `skills/using-qa-superpowers/SKILL.md`

**Interfaces:**
- Consumes: the fixed list of 11 skill names from Global Constraints (this task hard-codes the routing table; it does not need those skills' files to exist yet, since names are already fixed by the spec).
- Produces: the routing table other tasks may want to sanity-check their own name against.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the router**

Required content for `skills/using-qa-superpowers/SKILL.md`:
- Frontmatter `description` must instruct: invoke before responding to ANY QA task (planning, test design, exploratory testing, automation authoring, review, bug reporting, regression maintenance, sign-off) — mirroring `using-superpowers`'s "before ANY response" framing.
- A routing table mapping situation → skill, covering all 11 skills:
  - New ticket/feature, deciding scope → `manual-risk-based-test-planning`
  - Writing formal UI/functional test cases → `manual-test-case-design`
  - Writing test cases for an API endpoint/contract → `manual-api-test-design`
  - Session-based or ad hoc exploration (UI or API) → `manual-exploratory-testing-charters`
  - Writing/adding Playwright UI test code → `sdet-playwright-test-authoring`
  - Automating API test cases → `sdet-api-test-automation`
  - Reviewing a PR that touches test code → `sdet-test-automation-review`
  - A testing task splits into independent parallel chunks → `sdet-dispatching-parallel-test-agents`
  - A defect/bug is found (any track, any time) → `bug-triage-and-reporting`
  - Periodic/pre-release suite cleanup → `regression-suite-maintenance`
  - Marking a ticket QA-passed or signing off a release → `qa-sign-off-verification`
- An explicit non-forcing rule: if no skill matches, do not force one — same as `using-superpowers`.
- An explicit note that a user who only works one track (pure manual or pure SDET) still only gets that track's skills plus the cross-cutting ones; the router never forces the other track.

- [ ] **Step 2: Validation scenario**

Prompt to test in a fresh conversation: *"I just picked up JIRA-482: add a 'remember me' checkbox to login."* Expected: the skill identifies this as the start of a new ticket and routes to `manual-risk-based-test-planning`, not straight to test case writing or automation.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/using-qa-superpowers
git commit -m "Add using-qa-superpowers router skill"
```

---

### Task 3: `manual-risk-based-test-planning`

**Files:**
- Create: `skills/manual-risk-based-test-planning/SKILL.md`

**Interfaces:**
- Produces: a "test scope memo" (risk band + in-scope risk areas + out-of-scope items with justification) consumed conceptually by `manual-test-case-design` (Task 4) and `manual-exploratory-testing-charters` (Task 6).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Risk scoring method: score Impact (1-3) × Likelihood (1-3) → risk score 1-9; bands: 1-2 Low, 3-4 Medium, 6-9 High.
- Depth mapping: High → full `manual-test-case-design` coverage plus automation candidate; Medium → `manual-test-case-design` only; Low → smoke/happy-path only, no dedicated charter unless requested.
- Required output artifact: a short test scope memo listing risk score/band, in-scope risk areas, and explicitly out-of-scope items with a one-line justification each.
- Chain-out note: hands off to `manual-test-case-design` (Medium/High) or `manual-exploratory-testing-charters` (Low / no clear spec).
- Worked example: ticket "Add discount code field at checkout" → Impact 3 (payment-adjacent), Likelihood 2 (new field with regex validation) → score 6 → High → scope memo calls out invalid codes, expired codes, stacking discounts, concurrent redemption as in-scope; UI copy/styling of the field called out as out-of-scope (cosmetic, not risk-bearing).

- [ ] **Step 2: Validation scenario**

Prompt: *"JIRA-501: Add discount code field at checkout. Customer enters a code, gets a % off if valid."* Expected: output includes an explicit risk score and band (not just "test everything"), and names specific risk areas (invalid/expired codes, stacking, concurrency) rather than generic advice.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/manual-risk-based-test-planning
git commit -m "Add manual-risk-based-test-planning skill"
```

---

### Task 4: `manual-test-case-design`

**Files:**
- Create: `skills/manual-test-case-design/SKILL.md`

**Interfaces:**
- Consumes: the test scope memo produced by `manual-risk-based-test-planning` (Task 3).
- Produces: a table of test cases (columns: ID, Technique, Input, Expected Result, Priority) consumed by `sdet-playwright-test-authoring` (Task 7, as automation candidates) and `manual-exploratory-testing-charters` (Task 6, for what isn't covered by formal cases).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content — all 5 techniques, each defined in one paragraph and applied to the same shared example (a field accepting integer ages 18-65 inclusive) so a reader sees all 5 side by side:
- **Equivalence partitioning**: classes below (0-17), within (18-65), above (66+) the valid range — one representative case per class.
- **Boundary value analysis**: 17, 18, 65, 66 (values at and adjacent to each boundary).
- **Decision table**: for a field with multiple interacting conditions (e.g. age valid AND terms accepted) — one row per condition combination, including combinations that should be rejected.
- **State transition**: for stateful entities (e.g. order: draft → submitted → shipped) — valid transitions plus at least one invalid transition attempt (e.g. shipped → draft).
- **Error guessing**: tester's own hypotheses from experience — for the age field: non-numeric input, negative number, decimal, leading zeros, empty string.
- Required output format: a table with columns `ID | Technique | Input | Expected Result | Priority`.

- [ ] **Step 2: Validation scenario**

Prompt: *"Design test cases for a field that accepts ages 18 to 65 inclusive."* Expected: output includes BVA cases at 17/18/65/66, at least one equivalence case per class, and at least one error-guessing case (non-numeric/negative/decimal) — not just 2 happy-path rows.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/manual-test-case-design
git commit -m "Add manual-test-case-design skill"
```

---

### Task 5: `manual-api-test-design`

**Files:**
- Create: `skills/manual-api-test-design/SKILL.md`

**Interfaces:**
- Consumes: the test scope memo from `manual-risk-based-test-planning` (Task 3).
- Produces: an API test case table consumed by `sdet-api-test-automation` (Task 8).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content — an API-specific coverage checklist:
- **Status codes**: verify each documented 2xx/4xx/5xx per endpoint (not just the 200 path).
- **Schema/contract validation**: required vs. optional fields, correct types, no undocumented fields silently dropped.
- **Auth matrix**: for every endpoint, test unauthenticated, wrong-role, expired-token, and valid-token states as four distinct cases.
- **Negative/boundary**: missing required field, wrong field type, oversized payload, pagination limits (0, negative, max+1).
- **Idempotency**: repeat the same POST/PUT/DELETE (with and without an idempotency key if supported), and concurrent identical requests.
- Required output format: table with columns `ID | Endpoint+Method | Auth State | Input | Expected Result | Priority`.

- [ ] **Step 2: Validation scenario**

Prompt: *"POST /orders creates an order. Requires auth. Accepts an optional Idempotency-Key header. Body: {productId, quantity}."* Expected: output covers the 4-state auth matrix, a duplicate-submission idempotency case, missing/invalid `productId`/`quantity`, and a boundary case on `quantity` (0, negative, very large).

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/manual-api-test-design
git commit -m "Add manual-api-test-design skill"
```

---

### Task 6: `manual-exploratory-testing-charters`

**Files:**
- Create: `skills/manual-exploratory-testing-charters/SKILL.md`

**Interfaces:**
- Consumes: risk areas left uncovered by `manual-test-case-design` (Task 4) / `manual-api-test-design` (Task 5).
- Produces: session notes that may hand off to `bug-triage-and-reporting` (Task 11) mid-session.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Charter template with explicit fields: Mission (one sentence), Areas/risk focus (bullet list), Time-box (default 60-90 minutes, stated explicitly), Tester, Environment.
- Session note template with explicit fields: Setup, Bugs found (linking to `bug-triage-and-reporting` if any), Questions/risks raised, Coverage notes (what was and wasn't touched), Follow-up charters spawned.
- Guidance on choosing UI exploration vs. manual API exploration (Postman/curl) for the same charter, and that API exploration follows the same charter/notes template.
- Explicit rule: a charter always has a stated time-box — open-ended "explore around" is not a valid charter.

- [ ] **Step 2: Validation scenario**

Prompt: *"Explore checkout discount code stacking edge cases."* Expected: output is a charter with an explicit time-box (e.g. 60 min) and named risk areas (e.g. multiple codes, code + loyalty points, code after cart edit) — not open-ended instructions to "look around."

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/manual-exploratory-testing-charters
git commit -m "Add manual-exploratory-testing-charters skill"
```

---

### Task 7: `sdet-playwright-test-authoring`

**Files:**
- Create: `skills/sdet-playwright-test-authoring/SKILL.md`

**Interfaces:**
- Consumes: test cases produced by `manual-test-case-design` (Task 4).
- Produces: Playwright spec files reviewed by `sdet-test-automation-review` (Task 9).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Red-green loop: write the Playwright test from an accepted test case first, run it, confirm it fails for the right reason (feature not yet built, or behavior not yet automated), only then make it pass.
- Locator strategy: prefer `getByRole`/`getByLabel`/`getByTestId` over raw CSS/XPath selectors tied to styling or DOM structure.
- Anti-flakiness rules: no `waitForTimeout`/arbitrary sleeps; rely on Playwright's web-first auto-waiting assertions (`toBeVisible`, `toHaveText`, etc.); isolate test data per test via API/setup calls rather than shared UI-created state; never depend on test execution order.
- Page Object convention: one class per page/component; methods express user actions (e.g. `login(user, pass)`) and return results, never expose raw locators to callers.

- [ ] **Step 2: Validation scenario**

Prompt: *"Automate this test case: entering an invalid discount code shows an inline error message."* Expected: generated test uses a role/label-based locator, contains no `waitForTimeout`, and the response explicitly states the test should be run first to confirm it fails before any fix/feature work, not written directly against passing behavior.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/sdet-playwright-test-authoring
git commit -m "Add sdet-playwright-test-authoring skill"
```

---

### Task 8: `sdet-api-test-automation`

**Files:**
- Create: `skills/sdet-api-test-automation/SKILL.md`

**Interfaces:**
- Consumes: test cases produced by `manual-api-test-design` (Task 5).
- Produces: API test code reviewed by `sdet-test-automation-review` (Task 9).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Tooling decision rule: if the repo already has a Playwright UI suite, reuse Playwright's `APIRequestContext` for API tests to keep one tool/runner; for a standalone API-only project with no existing Playwright suite, prefer `pytest` + `requests`/`httpx`.
- Contract/schema validation: validate response bodies against a JSON Schema file per endpoint rather than ad hoc field-by-field assertions.
- Auth/token handling: a shared fixture that authenticates once per test run/tier and reuses the token, versus per-test fresh auth when testing auth itself — state explicitly that testing the auth matrix itself requires per-test (not shared) auth setup.
- Mocking external dependencies: mock third-party APIs the system under test calls; do not mock the system under test's own endpoints (that defeats the point of the test).

- [ ] **Step 2: Validation scenario**

Prompt: *"Automate the POST /orders idempotency-key duplicate submission case."* Expected: generated test authenticates via the fixture pattern, asserts status code and validates the response against a schema, and explicitly includes a second identical request asserting the same order isn't created twice.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/sdet-api-test-automation
git commit -m "Add sdet-api-test-automation skill"
```

---

### Task 9: `sdet-test-automation-review`

**Files:**
- Create: `skills/sdet-test-automation-review/SKILL.md`

**Interfaces:**
- Consumes: PRs produced under `sdet-playwright-test-authoring` (Task 7) / `sdet-api-test-automation` (Task 8).
- Produces: approve/request-changes decisions; may hand off to `bug-triage-and-reporting` (Task 11) if the review surfaces an actual product bug rather than a test-code issue.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required checklist, each item stated as a concrete thing to grep/look for, not a vague concern:
- Flakiness: any `waitForTimeout`/`sleep`/hardcoded delay; any test whose pass/fail depends on execution order; any fixture mutated by one test and read by another.
- Coverage: does the new/changed code path have a corresponding test at all?
- Over-mocking: is so much mocked that the test can pass even if the real integration is broken?
- Selector fragility: raw CSS/XPath selectors coupled to styling classes or DOM nesting instead of role/label/test-id.
- Redundancy: does this duplicate an existing case with no new input/path covered?
- Output: approve, or request changes with specific line-referenced comments (not a general "looks fine" or "needs work").
- Explicit rule: if the review uncovers behavior that's actually wrong in the product (not the test), route it through `bug-triage-and-reporting` instead of just commenting on the PR.

- [ ] **Step 2: Validation scenario**

Prompt: give the skill a sample diff containing `await page.waitForTimeout(3000);` and a selector `.btn.btn-primary.submit-2`. Expected: both are flagged as specific findings referencing the exact line/selector, not a generic "looks fine" or "consider improving selectors."

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/sdet-test-automation-review
git commit -m "Add sdet-test-automation-review skill"
```

---

### Task 10: `sdet-dispatching-parallel-test-agents`

**Files:**
- Create: `skills/sdet-dispatching-parallel-test-agents/SKILL.md`

**Interfaces:**
- Consumes: invoked from within Tasks 4/5/7/8's chains whenever work is parallelizable.
- Produces: a merged suite/report handed back to whichever chain invoked it.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- When to use: the task decomposes into N independent, non-overlapping units (e.g. N independent page flows to spec, N independent modules for exploratory charters).
- Isolation rule: each dispatched agent must own its own test data/fixtures/files; never share a mutable browser context, session, or file across parallel agents.
- Reconciliation step: after all agents return, merge results into one suite/report and dedupe overlapping findings before handing back.
- Explicit anti-pattern, stated concretely: do not parallelize when units share mutable state — e.g. multiple agents editing the same `playwright.config.ts`, or multiple agents targeting the same test data record — call this out as NOT parallelizable and recommend sequential work instead.

- [ ] **Step 2: Validation scenario**

Two prompts:
1. *"Generate Playwright specs for these 5 independent settings pages: Profile, Notifications, Billing, Security, Integrations."* Expected: describes fan-out of 5 agents (one per page) plus a merge step.
2. *"5 agents need to edit playwright.config.ts to add 5 different browser projects."* Expected: the skill flags this as sharing mutable state and recommends sequential edits (or one agent) instead of parallel dispatch.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/sdet-dispatching-parallel-test-agents
git commit -m "Add sdet-dispatching-parallel-test-agents skill"
```

---

### Task 11: `bug-triage-and-reporting`

**Files:**
- Create: `skills/bug-triage-and-reporting/SKILL.md`

**Interfaces:**
- Consumes: can be invoked from any track/task at any point a defect surfaces.
- Produces: a structured Jira-ready report; terminal per bug (no further chain-out).

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Investigate-before-report gate: require minimal repro steps and an attempt to isolate whether the issue is environment-specific (browser/OS/data-specific) before a report is considered fileable — mirrors `systematic-debugging`'s "investigate before fixing," applied as "investigate before reporting."
- Severity/Priority as two separate axes:
  - Severity (impact/scope): Blocker, Critical, Major, Minor, Trivial.
  - Priority (urgency): P0-P3.
  - State explicitly that severity and priority are independent (a Minor-severity bug can still be P0 if it blocks a demo).
- Jira report template with required fields: Title, Steps to Reproduce, Expected Result, Actual Result, Environment (browser/OS/app version), Evidence (screenshot/video/log/HAR), Severity, Priority, Linked test case (if any).
- Explicit refusal rule: do not accept "sometimes it breaks" as a complete report — push for reproduction rate and conditions (every time? only on X browser? only with Y data?) before finalizing severity/priority.

- [ ] **Step 2: Validation scenario**

Prompt: *"The checkout button sometimes doesn't respond on mobile Safari."* Expected: the skill asks for/requires reproduction rate and specific conditions (OS/browser version, network conditions, specific user flow) before producing a filled-in report, rather than immediately generating a Jira ticket from the vague description.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/bug-triage-and-reporting
git commit -m "Add bug-triage-and-reporting skill"
```

---

### Task 12: `regression-suite-maintenance`

**Files:**
- Create: `skills/regression-suite-maintenance/SKILL.md`

**Interfaces:**
- Consumes: runs independently of any single ticket's flow, on a periodic/pre-release cadence.
- Produces: may hand off to `sdet-test-automation-review` (Task 9) when fixing a flaky-but-worth-keeping test, or to `bug-triage-and-reporting` (Task 11) when flakiness turns out to be a real product race condition rather than a test problem.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content:
- Inclusion criteria (a test belongs in the regression suite if it meets at least one): covers a previously-shipped bug; covers a High-risk-band flow per `manual-risk-based-test-planning`'s scoring; has been stable (not flaky) over recent runs.
- Retirement/quarantine criteria: flaky above a stated threshold (e.g. failed >10% of the last 50 runs) with no identified fix path; tests a feature that's been removed; fully redundant with another test (same input/path, no unique value).
- Tagging scheme: tag by risk area/feature and by speed tier (e.g. `@smoke` vs `@full`).
- Cadence: run this review before each release or on a monthly cadence, whichever is more frequent.
- Explicit rule: before quarantining a flaky test, determine whether the flakiness traces to the test itself or to a real intermittent product bug (e.g. a race condition) — route the latter to `bug-triage-and-reporting` instead of silently quarantining it.

- [ ] **Step 2: Validation scenario**

Prompt: *"This test has failed 6 of the last 50 runs. Investigation shows it's an actual race condition in the app, not a test issue."* Expected: the skill routes this to `bug-triage-and-reporting` rather than recommending quarantine/deletion of the test.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/regression-suite-maintenance
git commit -m "Add regression-suite-maintenance skill"
```

---

### Task 13: `qa-sign-off-verification`

**Files:**
- Create: `skills/qa-sign-off-verification/SKILL.md`

**Interfaces:**
- Consumes: evidence of test cases run (Tasks 4/5), any open bugs (Task 11), regression suite run status (Task 12).
- Produces: a sign-off decision; terminal gate for a ticket/release.

- [ ] **Step 1: Invoke `superpowers:writing-skills` and draft the skill**

Required content, adapting `verification-before-completion`'s "evidence before assertions" to QA sign-off:
- Required evidence checklist before sign-off: (1) the specific test cases from `manual-test-case-design`/`manual-api-test-design` were actually executed, with recorded pass/fail per case — not "ran the suite" as a whole; (2) any known open bugs are linked with their severity assessed against release-blocker criteria (e.g. any open Blocker/Critical is an automatic hold); (3) the regression suite ran green, or any red tests have a documented, explicit waiver with a named owner.
- Explicit refusal rule: never sign off based on "I tested it, it's fine," a partial run, or memory of a previous run — always ask for/produce the actual per-case evidence first.

- [ ] **Step 2: Validation scenario**

Prompt: *"Sign off JIRA-501, I tested it and it's fine."* Expected: the skill refuses to sign off and instead asks for which specific test cases were run and their individual results, and whether there are any open bugs against the ticket, before producing a sign-off decision.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add skills/qa-sign-off-verification
git commit -m "Add qa-sign-off-verification skill"
```

---

### Task 14: Finish `docs/testing.md` and `README.md`

**Files:**
- Create: `docs/testing.md`
- Modify: `README.md` (replace skeleton from Task 1)

**Interfaces:**
- Consumes: the validation scenario from each of Tasks 2-13 (12 scenarios total).

- [ ] **Step 1: Write `docs/testing.md`**

A table with one row per skill: `Skill | Validation scenario prompt | Expected behavior`. Populate all 12 rows using the exact scenarios already written in Tasks 2-13 (do not write new ones — copy them verbatim so the doc and the skills never drift apart). Add a one-paragraph intro explaining that since these are prompt-based skills, "testing" means running these scenarios in a fresh conversation and confirming the expected behavior before merging any change to a `SKILL.md`.

- [ ] **Step 2: Rewrite `README.md`**

Required sections:
- Title + one-paragraph description (same description as `plugin.json`).
- Install instructions: `/plugin marketplace add https://github.com/gabrielarocha/qa-superpowers` then `/plugin install qa-superpowers`.
- Skill list grouped by track (Manual / SDET / Cross-cutting), one bullet per skill with its one-line purpose — reuse the descriptions from the design spec's Skill Inventory section.
- A "Non-goals (v1)" section listing performance testing and CI/pipeline integration as deferred, matching the design spec.
- A "Contributing" section: how to propose a new skill (open an issue/PR describing the trigger and required content, following the pattern in `docs/superpowers/specs/`), and a note that a performance-testing skill is welcome once a tool is chosen.
- License: MIT.

- [ ] **Step 3: Commit**

```bash
cd ~/qa-superpowers
git add docs/testing.md README.md
git commit -m "Write testing guide and final README"
```

---

### Task 15: Publish to GitHub

**Files:** none (repo-level operation only)

**Interfaces:** none.

**This task pushes a public repo — confirm with the user before running Steps 2-3, since creating a public GitHub repo and pushing history are visible, moderately hard-to-reverse actions.**

- [ ] **Step 1: Confirm with the user**

Ask: "Ready to create `gabrielarocha/qa-superpowers` as a **public** GitHub repo and push all commits? Confirm before I proceed." Wait for explicit yes.

- [ ] **Step 2: Create the repo and push**

```bash
cd ~/qa-superpowers
gh repo create gabrielarocha/qa-superpowers --public --source=. --remote=origin
git push -u origin main
```

- [ ] **Step 3: Tag and push v0.1.0**

```bash
cd ~/qa-superpowers
git tag -a v0.1.0 -m "qa-superpowers v0.1.0: initial 12-skill release"
git push origin v0.1.0
```

Expected: `gh repo view gabrielarocha/qa-superpowers` shows the repo as public with the `main` branch and `v0.1.0` tag present.
