# Webhook Contract Testing in Postman (Mock Server)

I put together `lis-webhook-collection.json` to test the LIS-to-MIS lab results webhook (`POST /api/v1/webhook/lab-results`) and give developers and QA a working reference for headers, payloads, and error handling.

## What's Inside

* **Variables:** `baseUrl`, `authToken`, `messageId` (event UUID), and `iln` (12-digit sample/order ID).
* **Pre-request Script:** generates a fresh `X-Request-ID` on every HTTP attempt to trace individual retries, while keeping `X-Idempotency-Key` (`{{messageId}}`) fixed so the MIS can catch and reject duplicate deliveries.
* **Response Assertions (Tests):** checks that the HTTP status matches the OpenAPI spec and that the response body parses as valid JSON.
* **Saved Examples (Mock Responses):** `200`, `400`, `401`, `404`, `409`, and `500`.

## How to Run It

1. Import `lis-webhook-collection.json` into Postman (**Import**).
2. Spin up a Mock Server from the collection (**More → Mock collection**) and paste the generated URL into `baseUrl`.
3. Run `Send Validated Lab Results (Webhook)` — you should get `200 OK` with both assertions passing (`2/2`).
4. To test error responses, add the `x-mock-response-code` header with `400`, `401`, `404`, `409`, or `500`.

## Test Run Screenshots

**Happy path delivery (`200 OK`):**
![Postman 200 OK](postman-200-ok.png)

**Duplicate retry rejected via `X-Idempotency-Key` (`409 Conflict`):**
![Postman 409 Conflict](postman-409-conflict.png)
