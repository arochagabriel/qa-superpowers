---
name: using-qa-superpowers
description: Use before responding to ANY QA task - test planning, test case design, exploratory testing, automation authoring, test code review, bug reporting, regression suite maintenance, or QA sign-off - establishes how to find and route to the right qa-superpowers skill before acting
---

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a qa-superpowers skill applies to what you are doing, you ABSOLUTELY MUST invoke it.

IF A SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.
</EXTREMELY-IMPORTANT>

## The Rule

**Before responding to ANY QA task, check this routing table first** — including clarifying questions, opening a ticket, or looking at code. Match the situation, invoke the matching skill, then follow it.

## Routing Table

| Situation | Skill |
|---|---|
| New ticket/feature, deciding scope | `manual-risk-based-test-planning` |
| Writing formal UI/functional test cases | `manual-test-case-design` |
| Writing test cases for an API endpoint/contract | `manual-api-test-design` |
| Session-based or ad hoc exploration (UI or API) | `manual-exploratory-testing-charters` |
| Writing/adding Playwright UI test code | `sdet-playwright-test-authoring` |
| Automating API test cases | `sdet-api-test-automation` |
| Reviewing a PR that touches test code | `sdet-test-automation-review` |
| A testing task splits into independent parallel chunks | `sdet-dispatching-parallel-test-agents` |
| A defect/bug is found (any track, any time) | `bug-triage-and-reporting` |
| Periodic/pre-release suite cleanup | `regression-suite-maintenance` |
| Marking a ticket QA-passed or signing off a release | `qa-sign-off-verification` |

**Picking up a new ticket is planning, not writing.** "I picked up JIRA-123" or "add a checkbox to X" is a new-ticket situation, even if the change sounds small — route to `manual-risk-based-test-planning` first, not straight to test cases or automation. That skill's output tells you whether formal test cases, exploratory charters, or automation are warranted at all.

## Non-Forcing Rule

**If no skill in the table matches, do not force one.** Not every request is a QA task — plain questions, status updates, and non-testing work don't need a skill. Only route when the situation genuinely matches a row above.

## One Track or Both

Some QA engineers work exclusively manual, some exclusively SDET/automation. This router never forces the other track:

- **Pure manual** testers only ever land on `manual-*` skills plus the cross-cutting ones (`bug-triage-and-reporting`, `regression-suite-maintenance`, `qa-sign-off-verification`).
- **Pure SDET** engineers only ever land on `sdet-*` skills plus the same cross-cutting ones.
- Nothing in this table requires a manual tester to automate, or an automation engineer to write manual test cases. Route to the skill the situation calls for; if that skill belongs to a track the user doesn't work in, say so and ask rather than assuming they want it.

## Skill Priority

When a situation could match more than one row, prefer the earliest phase in the workflow: planning before design, design before automation, automation before review. Cross-cutting skills (`bug-triage-and-reporting`) fire immediately whenever their trigger condition is met, regardless of what phase the current chain is in.
