---
name: sdet-api-test-automation
description: Use when automating an already-designed API test case into executable test code. Applies a tooling decision rule (reuse Playwright's APIRequestContext vs. standalone pytest+requests/httpx), JSON Schema contract validation, shared-vs-per-test auth fixture handling, and third-party mocking discipline. Triggers on "automate this API test case," "write an API test for," or having an accepted row from manual-api-test-design ready to convert into executable code.
---

# SDET API Test Automation

## Overview

An API test that asserts only the status code, checks response fields with
ad hoc `assert "productId" in body` lines scattered per test, or logs in
fresh for every single request, either misses contract drift the moment a
field is renamed or dropped, or drowns the suite in redundant auth traffic
that has nothing to do with what the test is actually checking. Worse: a
test that mocks the very endpoint it's supposed to be testing will pass
forever regardless of what the real API does — it stopped testing anything
the day it was written.

**Core principle:** automate each case against a JSON Schema contract (not
ad hoc field checks), authenticate through a shared fixture unless the case
is testing auth itself, mock only third-party dependencies the system under
test calls out to, and pick the tool that matches the repo's existing test
infrastructure rather than introducing a second runner by default.

**This is downstream of `manual-api-test-design`.** It consumes rows from
that skill's API test-case table — typically the auth-matrix and idempotency
rows, per that skill's own chain-out rule — and produces executable test
code. It does not invent new cases; case selection and design already
happened upstream.

## When to Use

Use when:
- An accepted API test case (or a row from `manual-api-test-design`'s table)
  needs to become executable test code
- Extending an existing API test suite with a new case
- Deciding whether new API tests should reuse an existing Playwright suite
  or stand up a separate API-only test project

Don't use when:
- No test case exists yet — go get one from `manual-api-test-design` before
  automating against a moving target
- The target is a UI workflow, not an API contract — use
  `sdet-playwright-test-authoring` instead
- The exploration has no defined expected result — that's
  `manual-exploratory-testing-charters`, not a scripted test

## Tooling Decision Rule

Pick the tool based on what the repo already runs, not personal preference:

- **If the repo already has a Playwright UI test suite** → reuse
  Playwright's `APIRequestContext` (the `request` fixture) for API tests.
  Keeping one test runner for both UI and API tests avoids maintaining two
  parallel toolchains, two CI configs, and two reporting setups for a single
  codebase.
- **If the project is API-only, with no existing Playwright suite** →
  prefer `pytest` + `requests`/`httpx`. Standing up a full browser-capable
  Playwright toolchain just to send HTTP requests adds dependency weight
  (browser binaries, browser contexts) with no corresponding benefit when
  nothing in the suite ever renders a page.

```typescript
// Repo already has a Playwright UI suite — reuse APIRequestContext.
import { test, expect } from '@playwright/test';

test('POST /orders returns 201 for a valid order', async ({ request }) => {
  const response = await request.post('/orders', {
    data: { productId: 'p1', quantity: 2 },
  });
  expect(response.status()).toBe(201);
});
```

```python
# Standalone API-only project, no existing Playwright suite — pytest + httpx.
import httpx

def test_orders_returns_201_for_a_valid_order(api_client):
    response = api_client.post("/orders", json={"productId": "p1", "quantity": 2})
    assert response.status_code == 201
```

Both branches still follow every rule below (schema validation, auth
handling, mocking discipline) — the tooling choice only decides which
runner and HTTP client wrap the same underlying test.

## Contract/Schema Validation

**Validate each response body against a JSON Schema file for that
endpoint's resource — never with ad hoc, field-by-field assertions.** Keep
one schema file per resource (e.g. `schemas/order.schema.json`) as the
single place the contract is defined, and validate every test against that
same file.

```json
// schemas/order.schema.json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["id", "productId", "quantity", "status", "createdAt"],
  "properties": {
    "id": { "type": "string" },
    "productId": { "type": "string" },
    "quantity": { "type": "integer", "minimum": 1 },
    "status": { "type": "string", "enum": ["created", "pending", "fulfilled"] },
    "createdAt": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

```python
import json
from pathlib import Path
from jsonschema import validate

ORDER_SCHEMA = json.loads(Path("schemas/order.schema.json").read_text())

def test_orders_response_matches_schema(api_client):
    response = api_client.post("/orders", json={"productId": "p1", "quantity": 2})
    validate(instance=response.json(), schema=ORDER_SCHEMA)
```

Ad hoc checks like `assert "productId" in response.json()` drift out of sync
with each other across test files, and don't catch an undocumented extra
field silently appearing in the response. A schema file with
`"additionalProperties": false` catches both required-field regressions and
contract drift in one assertion, and it's the same file every test against
that endpoint validates against — so an accepted contract change only ever
means editing one file, not hunting down every test that field-checks that
resource.

## Auth/Token Handling

Two distinct patterns, chosen by what the test is actually checking:

- **Default — shared fixture, one auth per run/tier, reused across tests.**
  Authenticate once (session- or module-scoped) and hand the resulting
  token to every test that isn't testing auth itself. Re-authenticating
  before every single test multiplies network calls and slows the suite for
  no benefit when the identity or permission level isn't the variable under
  test.
- **Exception, stated explicitly — testing the auth matrix itself requires
  per-test, fresh auth setup, not the shared fixture.** A case that verifies
  the unauthenticated, wrong-role, or expired-token state needs to construct
  that exact state itself; the shared fixture holds one valid,
  non-expired, correctly-scoped token by design; running an "expired token"
  or "wrong role" case through it is either impossible (it never expires
  during the run) or meaningless (it never has the wrong role).

```python
# conftest.py
import pytest
import httpx

BASE_URL = "https://api.example.com"

@pytest.fixture(scope="session")
def auth_token():
    """Authenticate once per test run and reuse the token for every test
    that is NOT exercising the auth matrix itself."""
    response = httpx.post(f"{BASE_URL}/auth/login",
                           json={"username": "test-user", "password": "test-pass"})
    response.raise_for_status()
    return response.json()["token"]

@pytest.fixture()
def api_client(auth_token):
    return httpx.Client(base_url=BASE_URL,
                         headers={"Authorization": f"Bearer {auth_token}"})

def issue_token(role="user", expires_in=3600):
    """Test-only helper that mints a token with the given claims — used only
    by cases that are exercising the auth matrix itself (see auth_token
    above for the shared, valid-token fixture used by every other test).
    Hits the same test-token-issuing endpoint the login flow uses, but lets
    the caller construct states the shared fixture can never produce: an
    expired token (expires_in <= 0) or a token scoped to a specific role."""
    response = httpx.post(f"{BASE_URL}/auth/test-tokens",
                           json={"username": "test-user", "role": role,
                                 "expires_in": expires_in})
    response.raise_for_status()
    return response.json()["token"]
```

```python
# test_auth_matrix.py — testing auth itself: per-test fresh setup,
# deliberately NOT using the shared `api_client`/`auth_token` fixtures above.
import httpx
from conftest import BASE_URL, issue_token  # issue_token: test-only helper that
                                             # mints a token with the given claims

def test_expired_token_is_rejected():
    expired_token = issue_token(expires_in=-1)  # constructs the exact state under test
    response = httpx.post(f"{BASE_URL}/orders",
                           json={"productId": "p1", "quantity": 2},
                           headers={"Authorization": f"Bearer {expired_token}"})
    assert response.status_code == 401

def test_wrong_role_is_forbidden():
    token = issue_token(role="viewer")  # a role without order-create permission
    response = httpx.post(f"{BASE_URL}/orders",
                           json={"productId": "p1", "quantity": 2},
                           headers={"Authorization": f"Bearer {token}"})
    assert response.status_code == 403
```

## Mocking Guidance

**Mock third-party APIs the system under test calls out to. Never mock the
system under test's own endpoints.**

- Mocking a payment gateway, email/SMS provider, or external pricing service
  that `POST /orders` calls internally is correct: those calls are outside
  the team's control, cost money or are rate-limited per call, and the
  test's job is to verify the system under test's behavior, not a third
  party's uptime.
- Mocking `/orders` itself — replacing the endpoint under test with a stub
  and asserting against the stub's canned response — defeats the point of
  the test. It will pass forever regardless of what the real endpoint does,
  because nothing in the test path ever reaches the real implementation.

```python
import respx
from httpx import Response

# assert_all_mocked=False: only the route(s) registered below are
# intercepted; any other request (including the /orders call to the
# system under test) passes through to the real API.
@respx.mock(assert_all_mocked=False)
def test_order_creation_charges_the_payment_gateway(api_client):
    # Mock only the third-party payment gateway the system calls out to.
    # /orders itself is never registered as a route here, so this
    # request reaches the real endpoint under test.
    respx.post("https://payments.example-gateway.com/charge").mock(
        return_value=Response(200, json={"status": "succeeded", "chargeId": "ch_123"})
    )

    response = api_client.post("/orders", json={"productId": "p1", "quantity": 2})

    assert response.status_code == 201
```

## Chain-In / Chain-Out Rule

- **Chain-in:** consumes accepted rows from `manual-api-test-design`'s API
  test-case table — typically the auth-matrix and idempotency rows, since
  that skill hands those off as the cheapest-to-regress, hardest-to-catch
  cases in manual spot-checks. It does not invent new cases; case design
  already happened upstream.
- **Chain-out:** the resulting test file is reviewed by
  `sdet-test-automation-review` before merge — this skill's job ends at
  test code that follows the tooling decision rule, schema validation, auth
  handling, and mocking discipline above; the review skill checks that it
  actually did.

## Worked Example

**Prompt:** "Automate the `POST /orders` idempotency-key duplicate
submission case" (case API-14 from `manual-api-test-design`'s worked
example: identical valid body submitted twice with the same
`Idempotency-Key` must create exactly one order, with the second response
returning the original order).

Assume a standalone API-only project with no existing Playwright suite, so
`pytest` + `httpx` applies per the tooling decision rule above.

```python
# test_orders_idempotency.py
import uuid
import json
from pathlib import Path
from jsonschema import validate

ORDER_SCHEMA = json.loads(Path("schemas/order.schema.json").read_text())

def test_duplicate_submission_with_same_idempotency_key_creates_one_order(api_client):
    idempotency_key = str(uuid.uuid4())
    body = {"productId": "p1", "quantity": 2}
    headers = {"Idempotency-Key": idempotency_key}

    # First submission: creates the order.
    first = api_client.post("/orders", json=body, headers=headers)
    assert first.status_code == 201
    validate(instance=first.json(), schema=ORDER_SCHEMA)
    first_order_id = first.json()["id"]

    # Second, identical submission with the SAME Idempotency-Key: must not
    # create a second order — it must return the original order.
    second = api_client.post("/orders", json=body, headers=headers)
    assert second.status_code in (200, 201)
    validate(instance=second.json(), schema=ORDER_SCHEMA)
    assert second.json()["id"] == first_order_id, (
        "second submission with the same Idempotency-Key returned a "
        "different order id — a duplicate order was created"
    )

    # Explicit no-duplicate check: exactly one order exists for this key,
    # not just that the two responses matched each other.
    matching_orders = api_client.get(
        "/orders", params={"productId": "p1"}
    ).json()
    matches = [o for o in matching_orders if o["id"] == first_order_id]
    assert len(matches) == 1, "duplicate submission created more than one order"
```

- **Authenticates via the fixture pattern:** `api_client` depends on the
  shared, session-scoped `auth_token` fixture defined above — this case is
  testing idempotency, not auth, so it reuses one token for the whole run
  rather than logging in fresh.
- **Asserts status code and schema:** both the first and second response
  are checked against `ORDER_SCHEMA`, not ad hoc field assertions.
- **Includes the second identical request:** the test explicitly re-sends
  the same body and `Idempotency-Key`, asserts the returned order id is
  unchanged, and then independently queries for orders on that product to
  confirm exactly one exists — not just that the two HTTP responses agreed
  with each other.

## Rules

1. **Tooling follows the repo, not preference.** Playwright UI suite exists
   → reuse `APIRequestContext`. API-only, no existing Playwright suite →
   `pytest` + `requests`/`httpx`.
2. **Contract checks go through a JSON Schema file per endpoint resource,
   never ad hoc field-by-field assertions.** One schema file is the single
   source of truth for that resource's shape.
3. **Auth is a shared, reused fixture by default — except when the case
   under test is the auth matrix itself, which requires fresh, per-test
   auth setup.** Never run an expired-token or wrong-role case through the
   shared valid-token fixture.
4. **Mock third-party dependencies the system under test calls out to.
   Never mock the system under test's own endpoint** — that produces a test
   that can never fail regardless of what the real implementation does.
5. **An idempotency-key case isn't done with one request.** It must send
   the identical request a second time and assert no duplicate resource was
   created — matching the case as designed upstream in
   `manual-api-test-design`.

## Red Flags — Stop and Reconsider

If you catch yourself:
- Field-checking a response body with scattered `assert "x" in body` lines
  instead of validating against a schema file
- Logging in fresh inside every single test when the test isn't testing
  auth at all
- Running an expired-token or wrong-role case through the shared
  `auth_token`/`api_client` fixture
- Mocking the system under test's own endpoint so the test always gets a
  canned response
- Standing up a second test runner (e.g. adding Playwright to a pure
  `pytest` API project, or vice versa) when the existing one already covers
  the need
- Automating an idempotency case with only the first request and no
  duplicate-submission assertion

**All of these mean: stop, go back to the relevant rule above, and redo the
step before calling the automation done.**
