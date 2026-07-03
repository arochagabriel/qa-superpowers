---
name: manual-api-test-design
description: Use when writing test cases for a REST/HTTP API endpoint, downstream of a completed risk assessment - applies a status-code checklist, schema/contract validation, a 4-state auth matrix, negative/boundary analysis, and idempotency checks to derive concrete API test cases. Triggers on "write API test cases," "design test cases for this endpoint," or having a test scope memo ready to translate into a formal API case list.
---

# Manual API Test Design

## Overview

API test cases written from the happy path alone verify that the demo works,
not that the endpoint is correct. Most production API defects live outside
the 200 response: an undocumented 500 on bad input, a 401 that's actually a
500, an optional field silently dropped, a POST that creates two records
when the client retries. Five checklist areas exist because each exposes a
different class of API defect the others miss: status codes catch
undocumented or wrong response codes, schema validation catches contract
drift, the auth matrix catches authorization bugs, negative/boundary catches
input-handling gaps, and idempotency catches retry/concurrency bugs.

**Core principle:** derive test cases systematically from the endpoint's
documented contract (status codes, schema, auth requirement, request shape),
covering all five checklist areas, rather than testing only the documented
success case.

**This is downstream of `manual-risk-based-test-planning`.** It consumes the
test scope memo (which endpoints/risk areas are in scope, at what priority)
and produces a formal API test-case table.

## When to Use

Use when:
- Writing formal test cases for a REST/HTTP API endpoint
- A test scope memo (or equivalent) already names the endpoint(s) in scope
- The endpoint has a documented contract: method, auth requirement, request
  schema, and expected status codes

Don't use when:
- There's no documented contract to test against — hand off to
  `manual-exploratory-testing-charters` instead
- The risk memo marked the endpoint Low band / smoke-only — formal case
  design is unwarranted overhead there
- The target is a UI form or workflow rather than an API — use
  `manual-test-case-design` instead

## The Five Checklist Areas

Apply all five areas to every endpoint in scope. Below, all five are applied
to the **same shared example — `POST /orders`, which requires auth, accepts
an optional `Idempotency-Key` header, and takes body `{productId, quantity}`**
— so their outputs sit side by side and a reader can compare what each area
actually produces.

### Status Codes

Verify every documented 2xx/4xx/5xx response for the endpoint, not just the
200/201 path. For `POST /orders`: **201** (order created), **400** (malformed
body), **401** (missing/invalid auth), **403** (wrong role), **404**
(`productId` doesn't exist), **409** (duplicate submission, if the API
signals conflicts this way), **422** (semantically invalid body, e.g.
negative quantity). If the API spec documents a code, a case must exercise
it — an untested documented code is exactly the kind of case that quietly
regresses to 500 in production.

### Schema/Contract Validation

Verify required vs. optional fields, correct types, and that the response
doesn't silently drop or coerce undocumented fields. For `POST /orders`:
`productId` and `quantity` are required — omitting either must be rejected,
not defaulted; `quantity` must reject a non-integer type (e.g. `"5"` or
`5.5`) rather than silently coercing it; the `Idempotency-Key` header is
optional — its absence must not change the response schema; an extra
undocumented field in the body (e.g. `{productId, quantity, note}`) must be
either explicitly accepted per spec or explicitly rejected — never silently
dropped without that being the documented behavior.

### Auth Matrix

For every endpoint, test these four states as four distinct cases — never
collapse "requires auth" into a single case:

| Auth State | Meaning | Expected for `POST /orders` |
|---|---|---|
| Unauthenticated | No credentials supplied | 401 |
| Wrong role | Valid credentials, insufficient permission | 403 |
| Expired token | Credentials that were valid but have expired | 401 |
| Valid token | Correct credentials, sufficient permission | 201 (proceeds to normal processing) |

All four states must be tested per endpoint even when they seem redundant
across endpoints — authorization bugs are frequently endpoint-specific (an
endpoint can correctly reject unauthenticated calls while still failing to
check role).

### Negative/Boundary

Covers malformed and edge-of-range input the happy path never exercises:
missing required field (`productId` omitted, `quantity` omitted), wrong
field type (`quantity: "abc"`, `quantity: 5.5`), oversized payload (a body
far larger than any legitimate order, or an absurdly long string field),
and pagination limits where the endpoint paginates (`limit=0`,
`limit=-1`, `limit=<max+1>`). For `POST /orders`, the boundary case lands on
`quantity`: **0** (rejected — zero is not a valid order size), **-1**
(rejected — negative), and a very large value such as **2147483648** /
`Number.MAX_SAFE_INTEGER` (rejected or explicitly capped — verify which).

### Idempotency

Repeat the same POST/PUT/DELETE and verify the system's actual behavior
matches its documented guarantee — both with and without an idempotency key
where supported, and under concurrent identical requests. For
`POST /orders`: submitting the identical request twice **without** an
`Idempotency-Key` is expected to create two separate orders (no dedup
guarantee without the key); submitting it twice **with the same**
`Idempotency-Key` is expected to create exactly one order, with the second
response returning the original order (200/201 with identical body, or 409,
per spec — verify which the contract promises); firing the same request with
the same `Idempotency-Key` **concurrently** (two in-flight requests racing)
must still resolve to exactly one order, not two — this is the case that
exposes idempotency implemented via a check-then-insert without a unique
constraint or lock.

## Required Output: API Test Case Table

Every use of this skill produces a table with exactly these columns:

```markdown
| ID | Endpoint+Method | Auth State | Input | Expected Result | Priority |
|---|---|---|---|---|---|
| API-01 | ... | ... | ... | ... | ... |
```

- **ID** — sequential identifier (API-01, API-02, ...)
- **Endpoint+Method** — e.g. `POST /orders`
- **Auth State** — one of Unauthenticated / Wrong Role / Expired Token /
  Valid Token; for cases where auth isn't the variable under test, record
  the state the case runs under (usually Valid Token)
- **Input** — the concrete request (headers relevant to the case, body)
- **Expected Result** — the documented status code and response behavior
- **Priority** — High/Medium/Low, carried from the risk band in the upstream
  test scope memo, not invented per-case

## Chain-Out Rule

- The completed API test-case table is handed to **`sdet-api-test-automation`**,
  which selects automation candidates from it — typically the auth-matrix and
  idempotency rows, since those are cheapest to regress and hardest to catch
  in manual spot-checks.
- Anything the checklist doesn't cover (performance under load, contract
  compatibility across API versions, ambiguous or unanticipated interactions)
  is handed to **`manual-exploratory-testing-charters`** as a charter topic,
  rather than forced into a formal case that doesn't fit it.

## Worked Example

**Endpoint:** `POST /orders` — requires auth, accepts an optional
`Idempotency-Key` header, body `{productId, quantity}`.

| ID | Endpoint+Method | Auth State | Input | Expected Result | Priority |
|---|---|---|---|---|---|
| API-01 | POST /orders | Unauthenticated | No Authorization header, valid body | 401 Unauthorized | High |
| API-02 | POST /orders | Wrong Role | Valid token, role without order-create permission, valid body | 403 Forbidden | High |
| API-03 | POST /orders | Expired Token | Expired token, valid body | 401 Unauthorized | High |
| API-04 | POST /orders | Valid Token | Valid token, valid body `{productId: "p1", quantity: 2}` | 201 Created — order returned | High |
| API-05 | POST /orders | Valid Token | Body missing `productId` | 400 Bad Request — required field | High |
| API-06 | POST /orders | Valid Token | Body missing `quantity` | 400 Bad Request — required field | High |
| API-07 | POST /orders | Valid Token | `productId` references a non-existent product | 404 Not Found | Medium |
| API-08 | POST /orders | Valid Token | `quantity: "abc"` (wrong type) | 400 Bad Request — invalid type | High |
| API-09 | POST /orders | Valid Token | `quantity: 0` | 422 Unprocessable Entity — boundary, zero not valid | High |
| API-10 | POST /orders | Valid Token | `quantity: -1` | 422 Unprocessable Entity — boundary, negative not valid | High |
| API-11 | POST /orders | Valid Token | `quantity: 999999999` (very large) | 422 Unprocessable Entity, or capped per spec — verify documented behavior | Medium |
| API-12 | POST /orders | Valid Token | Oversized body (extra multi-MB field) | 413 Payload Too Large, or 400 per spec | Low |
| API-13 | POST /orders | Valid Token | Identical valid body submitted twice, no `Idempotency-Key` | Two distinct orders created | Medium |
| API-14 | POST /orders | Valid Token | Identical valid body submitted twice with the same `Idempotency-Key` | Exactly one order created; second response returns original order | High |
| API-15 | POST /orders | Valid Token | Identical valid body + same `Idempotency-Key`, fired concurrently (race) | Exactly one order created, no duplicate under race | High |

## Rules

1. **Don't design from memory.** Derive cases from the documented contract
   (status codes, schema, auth requirement) — an endpoint with pagination
   implies pagination boundary cases, an endpoint that mutates state implies
   idempotency cases — then confirm every checklist area is represented.
2. **The auth matrix is mandatory per endpoint, not optional.** All four
   states (unauthenticated, wrong-role, expired-token, valid-token) get their
   own row; collapsing them loses the distinction between "rejects everyone"
   and "rejects the right people for the right reason."
3. **Idempotency cases require both the sequential-repeat and the concurrent
   variant.** A repeat-request case alone doesn't expose races in
   check-then-insert implementations — the concurrent case is what catches
   that.
4. **Status codes must trace to the documented contract.** Testing only 200
   and one error code is a happy-path list with a single guard rail, not
   status-code coverage.
5. **Priority comes from risk, not checklist area.** Carry priority from the
   upstream risk band; don't rank one checklist area's cases above another's
   by default.

## Red Flags — Stop and Reconsider

If you catch yourself:
- Writing only the 200/201 case and one generic "auth required" row
- Testing idempotency with only a sequential repeat and no concurrent case
- Skipping the wrong-role or expired-token states because "unauthenticated
  already covers auth"
- Testing a boundary field (like `quantity`) only at one edge (e.g. only
  negative, not also zero and very-large)

**All of these mean: go back and apply the missing checklist area(s) before
calling the case list done.**
