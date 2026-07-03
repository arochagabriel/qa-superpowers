# QA Superpowers

A disciplined, phase-based testing methodology for QA engineers — manual,
SDET, or both — modeled on [obra/superpowers](https://github.com/obra/superpowers).
Where `superpowers` chains skills like brainstorming → writing-plans → TDD →
debugging → code-review → verification-before-completion for building
software, `qa-superpowers` chains an analogous set of skills for testing
software: risk-based planning → test case design → exploratory testing /
automation authoring → bug triage → test code review → regression
maintenance → sign-off verification. It's meant to be installed by any QA
engineer, whether they work purely manual, purely SDET, or both.

## Install

```
/plugin marketplace add https://github.com/arochagabriel/qa-superpowers
/plugin install qa-superpowers
```

## How it works

There are no commands to memorize and nothing to invoke by hand. Each skill's
frontmatter tells Claude the exact situation it applies to, and
`using-qa-superpowers` fires before any QA task to decide which skill (if
any) fits. You just describe what you're doing, in plain language.

A typical flow across a single ticket:

1. **"I just picked up JIRA-501: add a discount code field at checkout."**
   → `manual-risk-based-test-planning` scores risk (impact × likelihood),
   bands it, and returns a scope memo.
2. **"Design the test cases."**
   → `manual-test-case-design` applies equivalence partitioning, boundary
   value analysis, decision tables, and error guessing — a real case table,
   not just the happy path.
3. **"Automate the invalid-code case."**
   → `sdet-playwright-test-authoring` writes the test first, confirms it
   fails for the right reason, and follows role/label-based locators with no
   arbitrary sleeps.
4. **A PR adds that test.**
   → `sdet-test-automation-review` reviews it against a concrete checklist
   (flakiness, over-mocking, fragile selectors) — never a generic "looks
   fine."
5. **A bug turns up along the way.**
   → `bug-triage-and-reporting` requires repro steps and environment
   isolation before it's fileable — "sometimes it breaks" isn't enough.
6. **"Sign off the ticket."**
   → `qa-sign-off-verification` refuses to sign off on "I tested it, it's
   fine" — it asks for per-case pass/fail evidence and checks for open bugs
   first.

Every skill is a plain-Markdown `SKILL.md` file — no code runs on its own.
You're always the one driving; the skill just won't let the agent skip a
step or take a shortcut on your behalf.

## Skills

Every skill lives in `skills/` and is discovered automatically once the
plugin is installed. `using-qa-superpowers` is always active and routes to
the rest of the skills below based on the situation — pure manual testers
only ever land on `manual-*` skills plus the cross-cutting ones; pure SDET
engineers only ever land on `sdet-*` skills plus the cross-cutting ones.

### Manual track

- **manual-risk-based-test-planning** — At the start of work on a new
  ticket/feature, before writing any test case. Analyzes acceptance criteria
  plus risk (impact × likelihood) to decide test scope and depth — what gets
  deep coverage vs. light-touch coverage.
- **manual-test-case-design** — When writing formal test cases. Applies
  structured techniques (equivalence partitioning, boundary value analysis,
  decision tables, state transition testing, error guessing) so coverage
  isn't limited to the happy path.
- **manual-api-test-design** — When designing test cases for an API
  endpoint/contract, before automating them. Covers status codes,
  schema/contract validation, auth/authorization matrices, negative and
  boundary cases, and idempotency — the API-specific counterpart to
  `manual-test-case-design`.
- **manual-exploratory-testing-charters** — Session-based exploratory
  testing, including manual exploration of APIs (e.g. via Postman/curl).
  Defines a time-boxed charter (mission, risk areas) plus a structured
  note-taking template, so exploration produces a record of what was covered
  and found rather than being unstructured.

### SDET track

- **sdet-playwright-test-authoring** — Before writing or adding Playwright
  test code. TDD-style discipline (failing test first, from an acceptance
  criterion), page-object/locator conventions, anti-flakiness patterns (no
  arbitrary sleeps, proper waits, data isolation).
- **sdet-api-test-automation** — When automating API test cases already
  designed under `manual-api-test-design`. TDD-style authoring using
  Playwright's request context or Python/pytest, contract/schema validation
  in CI, handling auth/tokens in tests, mocking external dependencies.
- **sdet-test-automation-review** — When reviewing a PR that adds or
  modifies automated tests. Checklist focused on flakiness risk, coverage
  gaps, over-mocking, fragile selectors, and redundant tests — scoped
  specifically to test code, distinct from general code review.
- **sdet-dispatching-parallel-test-agents** — When a testing task splits
  into independent, parallelizable chunks (e.g., generating Playwright specs
  for several independent flows, or running exploratory charters across
  multiple modules at once). Pattern for fanning work out to subagents
  without shared-state conflicts, then reconciling results into one
  suite/report.

### Cross-cutting

- **bug-triage-and-reporting** — When a defect is found, from either track.
  Requires isolating root cause/repro before filing (same "investigate
  before acting" discipline as `systematic-debugging`, applied to
  "investigate before reporting"), classifies severity/priority, and
  produces a structured Jira report (steps to reproduce, expected vs.
  actual, environment, evidence).
- **regression-suite-maintenance** — Periodic, or ahead of a release.
  Decides what enters the regression suite vs. stays ad hoc, retires
  flaky/obsolete/redundant tests, and organizes the suite by risk area. Runs
  independently of any single ticket's workflow.
- **qa-sign-off-verification** — Before marking a ticket "QA passed" or
  signing off a release. Requires actual evidence of test execution (not
  "looks fine") before sign-off — a checklist of what evidence is required.
  Adapts `verification-before-completion` to QA sign-off.
- **using-qa-superpowers** — Router, always active. Evaluates which skill
  (if any) applies before responding to a QA task. If no skill applies, it
  does not force one — same principle as `using-superpowers`.

See [`docs/testing.md`](docs/testing.md) for how each skill is validated.

## Non-goals (v1)

- **Performance testing** is explicitly out of scope for v1. No performance
  testing tool/stack has been chosen yet (candidates like k6 or Locust are
  unevaluated). A `performance-test-planning` (or similarly named) skill is
  deferred until a tool is chosen, to avoid encoding guidance around a stack
  that doesn't exist yet.
- **CI/pipeline integration** (e.g., wiring Playwright suites into a
  specific CI provider) is not covered by a dedicated skill in v1. This can
  be added later as its own skill if needed.

## Contributing

To propose a new skill, open an issue or PR describing:

- **The trigger** — the specific situation/phrasing that should cause the
  skill to activate, and which track it belongs to (manual, SDET, or
  cross-cutting).
- **The required content** — the method/checklist the skill applies, its
  required output format, and what it chains into or out of, following the
  pattern used by the existing skills and documented in
  [`docs/superpowers/specs/`](docs/superpowers/specs/).
- **A validation scenario** — a worked example (prompt + expected behavior)
  to add to the skill's `SKILL.md` and to [`docs/testing.md`](docs/testing.md),
  per the existing skills' pattern.

A performance-testing skill is welcome once a performance testing tool is
chosen — see the Non-goals section above.

## License

MIT
