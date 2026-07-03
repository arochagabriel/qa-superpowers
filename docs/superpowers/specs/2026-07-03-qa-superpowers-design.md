# QA Superpowers — Design Spec

Date: 2026-07-03
Status: Approved for planning

## Purpose

`qa-superpowers` is a Claude Code plugin that gives QA professionals — manual
testers, SDETs, or people who wear both hats — the same kind of disciplined,
phase-based methodology that `obra/superpowers` gives software developers.
Where `superpowers` chains skills like brainstorming → writing-plans → TDD →
debugging → code-review → verification-before-completion for building
software, `qa-superpowers` chains an analogous set of skills for testing
software: risk-based planning → test case design → exploratory testing /
automation authoring → bug triage → test code review → regression
maintenance → sign-off verification.

The plugin is meant to be installed by any QA engineer, not just its author.
It must work whether the installer is purely manual QA, purely SDET, or both.

## Non-goals (v1)

- Performance testing is explicitly out of scope for v1. The author has no
  performance testing tool/stack chosen yet (candidates like k6 or Locust are
  unevaluated). Adding a `performance-test-planning` (or similarly named)
  skill is deferred until a tool is chosen, to avoid encoding guidance around
  a stack that doesn't exist yet.
- No CI/pipeline integration skill in v1 (e.g., wiring Playwright suites into
  a specific CI provider). This can be added later as its own skill if
  needed.

## Architecture

Repo layout, mirroring `obra/superpowers`'s structure:

```
qa-superpowers/
  .claude-plugin/
    plugin.json          # name, version, description, author
    marketplace.json      # enables `/plugin marketplace add <repo>`
  skills/
    using-qa-superpowers/SKILL.md
    manual-risk-based-test-planning/SKILL.md
    manual-test-case-design/SKILL.md
    manual-api-test-design/SKILL.md
    manual-exploratory-testing-charters/SKILL.md
    sdet-playwright-test-authoring/SKILL.md
    sdet-api-test-automation/SKILL.md
    sdet-test-automation-review/SKILL.md
    sdet-dispatching-parallel-test-agents/SKILL.md
    bug-triage-and-reporting/SKILL.md
    regression-suite-maintenance/SKILL.md
    qa-sign-off-verification/SKILL.md
  docs/
    testing.md
    superpowers/specs/
    superpowers/plans/
  README.md
```

Key decisions:

- **Flat `skills/` directory with naming prefixes** (`manual-*`, `sdet-*`, no
  prefix for cross-cutting skills) rather than nested subfolders per track.
  `obra/superpowers` itself uses a flat `skills/` directory; nested
  subdirectories under `skills/` are not confirmed to work with Claude Code's
  plugin skill discovery. Prefixing gives the same visual/logical grouping
  without that risk. This should be verified during implementation; if nested
  folders do turn out to work, switching to them is a low-risk cosmetic
  change.
- Each skill is a self-contained unit: its own folder, its own `SKILL.md`,
  single clear trigger and purpose — same isolation principle as the original
  superpowers skills.
- All repo content (skill names, `SKILL.md` bodies, docs, README) is written
  in English, regardless of the language used to design it.
- The repo name `qa-superpowers` is a placeholder the author is not fully
  happy with; renaming later is a low-cost, non-blocking change and does not
  affect this design.

## Skill inventory

### Manual track

1. **manual-risk-based-test-planning** — Trigger: at the start of work on a
   new ticket/feature, before writing any test case. Analyzes acceptance
   criteria plus risk (impact × likelihood) to decide test scope and depth —
   what gets deep coverage vs. light-touch coverage.
2. **manual-test-case-design** — Trigger: when writing formal test cases.
   Applies structured techniques (equivalence partitioning, boundary value
   analysis, decision tables, state transition testing, error guessing) so
   coverage isn't limited to the happy path.
3. **manual-api-test-design** — Trigger: when designing test cases for an
   API endpoint/contract, before automating them. Covers status codes,
   schema/contract validation, auth/authorization matrices, negative and
   boundary cases, and idempotency — the API-specific counterpart to
   `manual-test-case-design`.
4. **manual-exploratory-testing-charters** — Trigger: session-based
   exploratory testing, including manual exploration of APIs (e.g. via
   Postman/curl). Defines a time-boxed charter (mission, risk areas) plus a
   structured note-taking template, so exploration produces a record of what
   was covered and found rather than being unstructured.

### SDET track

5. **sdet-playwright-test-authoring** — Trigger: before writing or adding
   Playwright test code. TDD-style discipline (failing test first, from an
   acceptance criterion), page-object/locator conventions, anti-flakiness
   patterns (no arbitrary sleeps, proper waits, data isolation).
6. **sdet-api-test-automation** — Trigger: when automating API test cases
   already designed under `manual-api-test-design`. TDD-style authoring using
   Playwright's request context or Python/pytest, contract/schema validation
   in CI, handling auth/tokens in tests, mocking external dependencies.
7. **sdet-test-automation-review** — Trigger: when reviewing a PR that adds
   or modifies automated tests. Checklist focused on flakiness risk, coverage
   gaps, over-mocking, fragile selectors, and redundant tests — scoped
   specifically to test code, distinct from general code review.
8. **sdet-dispatching-parallel-test-agents** — Trigger: when a testing task
   splits into independent, parallelizable chunks (e.g., generating
   Playwright specs for several independent flows, or running exploratory
   charters across multiple modules at once). Pattern for fanning work out to
   subagents without shared-state conflicts, then reconciling results into
   one suite/report.

### Cross-cutting

9. **bug-triage-and-reporting** — Trigger: when a defect is found, from
   either track. Requires isolating root cause/repro before filing (same
   "investigate before acting" discipline as `systematic-debugging`, applied
   to "investigate before reporting"), classifies severity/priority, and
   produces a structured Jira report (steps to reproduce, expected vs.
   actual, environment, evidence).
10. **regression-suite-maintenance** — Trigger: periodic, or ahead of a
    release. Decides what enters the regression suite vs. stays ad hoc,
    retires flaky/obsolete/redundant tests, and organizes the suite by risk
    area. Runs independently of any single ticket's workflow.
11. **qa-sign-off-verification** — Trigger: before marking a ticket "QA
    passed" or signing off a release. Requires actual evidence of test
    execution (not "looks fine") before sign-off — a checklist of what
    evidence is required. Adapts `verification-before-completion` to QA
    sign-off.
12. **using-qa-superpowers** — Router, always active. Evaluates which skill
    (if any) applies before responding to a QA task. If no skill applies, it
    does not force one — same principle as `using-superpowers`.

## Flow / how skills chain together

- **Manual chain**: `manual-risk-based-test-planning` →
  `manual-test-case-design` → (optionally) `manual-exploratory-testing-charters`
  for what formal cases don't cover.
- **SDET chain**: `sdet-playwright-test-authoring` (red-green per case) →
  `sdet-test-automation-review` once the PR is ready.
  `sdet-dispatching-parallel-test-agents` is invoked *within* either chain
  whenever the work at hand is parallelizable.
- **API chain**: `manual-api-test-design` → `sdet-api-test-automation` →
  `sdet-test-automation-review` — the same design → automate → review
  pattern as the UI chain, applied to APIs.
- **Convergence point**: a defect found in any chain triggers
  `bug-triage-and-reporting` — the only cross-cutting skill that fires
  mid-flow rather than at the start or end.
- **Closing gate**: `qa-sign-off-verification` gates sign-off, analogous to
  `verification-before-completion`. `regression-suite-maintenance` runs
  outside the per-ticket flow as periodic maintenance.
- **Edge case**: an installer who is purely manual QA or purely SDET only
  ever gets their track's skills plus the cross-cutting ones — the router
  never forces the other track.

## Validation approach

These are prompt-based skills, not executable code, so "testing" means:

- For each skill, 1–2 example scenarios (e.g., a sample Jira ticket, a sample
  Playwright PR) used to manually verify, in a real conversation, that Claude
  follows the intended discipline (e.g., that `manual-test-case-design`
  actually produces boundary-value/equivalence-partitioned cases instead of
  happy-path-only cases).
- Each `SKILL.md` is authored using the existing `superpowers:writing-skills`
  skill, which already encodes conventions for frontmatter, trigger phrasing,
  and content structure.
- `docs/testing.md` documents how to manually validate each skill before
  merging changes to it, mirroring the equivalent doc in `obra/superpowers`.

## Distribution

- Public GitHub repo.
- `.claude-plugin/plugin.json` (name, version starting at `0.1.0`,
  description, author) and `.claude-plugin/marketplace.json`, so other QAs
  can install it the same way the author installed `superpowers`:
  `/plugin marketplace add <repo>`.
- `README.md` covers install instructions, the skill list by track, and a
  contribution section (relevant once performance testing tooling is chosen
  and a corresponding skill is proposed).
- Semantic versioning starting at `0.1.0`.
