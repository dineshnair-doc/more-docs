# Shipping Tracking API Reference, Version 2 (With Webhook Events)

??? info "About this sample (internal note)"

    - **Audience**: Developers at an e-commerce merchant who want to use this API to track customers' shipment status.
    - **AI use:** I used AI to build the sample API and to edit this document for clarity.
    - **Hosting:** This is a fictional API and it isn't hosted, so the base URL in the references is only an example. I ran it on my own computer, so the screenshots show a local address. The code isn't shared.
    - **API reference:** Both reference pages come from a single OpenAPI file. One is built with Redoc (Redocly CLI) and the other with Scalar. There is no "try it" button.

    **How I tested**

    I used a mock merchant receiver, built with AI, running in a second command window. The API ran in one command window and the receiver in another.

    ![Command window running the API, showing the simulation requests](images/APIreferencedoc3v2/v2shipping1.png)

    ![Command window running the mock receiver, showing a received event](images/APIreferencedoc3v2/v2shipping2.png)

    - A real event is accepted and a fake one is rejected. The mock receiver implements the five verification steps and accepts an event only if it passes the checks.
    - With the test switch `FAIL_ONCE=1`, the receiver fails once per event. The API retried, and the receiver ignored the duplicate.
    - With the receiver stopped, the API made three attempts and reported that delivery failed.

    **Sample key and secret**

    For local testing, the API uses the sample key `test-key-123`. The API and the mock receiver both use the sample secret `test-webhook-secret`.

    ```python
    WEBHOOK_SECRET = os.getenv("WEBHOOK_SECRET", "test-webhook-secret")
    ```

    In a real service, keys and secrets aren't written in the code. The provider generates them for each merchant, and they are stored securely.

Use this API to create shipments, check their status, and receive a webhook event when the status changes.

Version 2 adds API key authentication, signed webhooks and delivery retries. See the [version 1 guide](https://dineshnair-doc.github.io/more-docs/shipping-api-guide/){target="_blank" rel="noopener"} to compare.

## Overview

Shipments move through these statuses, in order:

`created` > `picked_up` > `in_transit` > `delivered`

| Task | Request |
|---|---|
| Create a shipment | `POST /shipments` |
| Retrieve a shipment | `GET /shipments/{id}` |
| Simulate a status change (testing only) | `POST /simulate/{id}` |

## Authentication

Send your API key in the `X-API-Key` header with every request.

```text
X-API-Key: YOUR_API_KEY
```
This request from local testing includes the header, with a sample key:

![A curl request in Swagger with the X-API-Key header](images/APIreferencedoc3v2/v2shipping3a.png)

The key shown is a sample; never share a real one.

A missing or wrong key returns `401`:

![A 401 response for a request with a wrong API key](images/APIreferencedoc3v2/v2shipping3.png)

!!! warning "Keep your key secret"

    Use it only from your server. Store it in an environment variable or a secrets manager, not in your code.

## Create a Shipment

Send the recipient's name, the destination address, and a package description. All three are required.

![Swagger showing the post request to create a shipment](images/APIreferencedoc3v2/v2shipping4.png)

A `201` response returns the shipment with its `id` and the status `created`. Save the `id` for later requests.

![A 201 response for a create shipment request in a local test](images/APIreferencedoc3v2/v2shipping5.png)

## Retrieve a Shipment

Use the shipment ID from the create shipment response.

![Swagger showing the get request to retrieve a shipment](images/APIreferencedoc3v2/v2shipping6.png)

The response includes the shipment details and current status.

![Swagger showing the get response](images/APIreferencedoc3v2/v2shipping7.png)

## Receive Webhook Events

The API sends a `POST` request to your webhook receiver when a shipment's status changes.

| Event | Meaning |
|---|---|
| `shipment.picked_up` | The package has been picked up. |
| `shipment.in_transit` | The package is on its way. |
| `shipment.delivered` | The package has been delivered. |

Example request headers and body:

```text
X-Webhook-Timestamp: 1768471200
X-Webhook-Signature: <64-character hex signature>
```

```json
{
  "event_id": "evt_5e6f7a8b",
  "event_type": "shipment.picked_up",
  "shipment_id": "shp_1a2b3c4d",
  "timestamp": "2026-01-15T10:00:00+00:00",
  "status": "picked_up"
}
```

Your receiver must return a `2xx` status code to confirm receipt. The response body is ignored.

### Test Status Changes

Use `POST /simulate/{id}` to move a shipment to its next status and send the matching event. In the response, `webhook_delivered` shows whether your receiver returned a `2xx` code, and `delivery_attempts` shows how many attempts were made.

![A picked_up event delivered on the first attempt](images/APIreferencedoc3v2/v2shippingteststatuschange.png)

### Verify the Signature

Each webhook event includes a signature, created using a secret that only you and the API know. The secret is never sent with the webhook. Use it to verify the signature and confirm that the request came from the API and wasn't changed on the way.

To verify a webhook:

1. Read the `X-Webhook-Timestamp` and `X-Webhook-Signature` headers, and the raw request body. Use the body exactly as received, before parsing the JSON.
2. Join the timestamp, a dot (`.`) and the raw body.
3. Calculate the HMAC-SHA256 of that text using your secret, as a lowercase hex string.
4. Compare it with the signature using a constant-time comparison.
5. Return `401` if they don't match, or if the timestamp (in Unix seconds) is more than 5 minutes from the current time.

??? example "Python example"

    ```python
    import hashlib
    import hmac
    import time


    def is_valid(secret: str, timestamp: str, body: bytes, signature: str) -> bool:
        message = timestamp.encode() + b"." + body
        expected = hmac.new(secret.encode(), message, hashlib.sha256).hexdigest()
        if not hmac.compare_digest(expected.encode(), signature.encode()):
            return False
        return timestamp.isdigit() and abs(time.time() - int(timestamp)) <= 300
    ```

!!! warning "Production use"

    Keep your webhook secret on your server, and use an HTTPS address for your receiver. This sample uses HTTP for local testing only.

This shows the mock receiver accepting a verified event:

![Mock receiver showing a verified event](images/APIreferencedoc3v2/v2shipping8b.png)

This curl command sends an event with a fake signature, and gets a `401` response:

![A curl request with a fake signature returning 401](images/APIreferencedoc3v2/v2shipping9a.png)

The mock receiver rejects it:

![Mock receiver rejecting an invalid signature](images/APIreferencedoc3v2/v2shipping9b.png)

## Retries and Duplicates

An attempt fails if your receiver returns a non-`2xx` code, can't be reached, or doesn't respond within 5 seconds. The API makes up to 3 attempts: the second is sent 1 second after the first fails, and the third 2 seconds after the second fails.

Because of retries, your receiver can get the same event two or three times. Use `event_id` to skip events you've already processed, and return `2xx` for them.

The mock receiver ignores a duplicate `in_transit` event. In this test, it processed the first attempt but replied `500` on purpose, so the API retried:

![Mock receiver ignoring a duplicate event after a retry](images/APIreferencedoc3v2/v2shipping10b.png)

The response shows two delivery attempts.

![Swagger response showing two delivery attempts](images/APIreferencedoc3v2/v2shipping10c.png)

!!! warning "Missed events"

    If all attempts fail, the event isn't sent again. The shipment status still changes, so use `GET /shipments/{id}` to check it.

The API window shows three failed attempts while the mock receiver was unavailable:

![Three failed attempts while the receiver is unavailable](images/APIreferencedoc3v2/v2shipping11cafterstoppingserver.png)

## Upgrading from Version 1

1. Use the new `/v2` base URL.
2. Send your API key in `X-API-Key`.
3. [Verify webhook signatures](#verify-the-signature).
4. [Ignore duplicate events](#retries-and-duplicates) using `event_id`.

## Changelog

### 2.0.0

- **Added:** API key authentication on all endpoints.
- **Added:** Webhook signature verification.
- **Added:** `delivery_attempts` in the `/simulate` response.
- **Changed:** Webhooks are sent with up to 3 attempts instead of one.
- **Changed:** The base URL ends in `/v2`.

## API Reference

For all fields, examples, and responses, see:

- [Redoc reference](API3refdoc-v2/redoc.html){target="_blank" rel="noopener"}
- [Scalar reference](API3refdoc-v2/scalar.html){target="_blank" rel="noopener"}

??? info "About the references and limitations (internal note)"

    - Both references are generated from the OpenAPI file, which FastAPI produces from the Python code, including the three webhooks.

    **Version 2 limitations**

    - One sample API key, with no way to create or replace keys.
    - One merchant, with a fixed webhook URL and no registration.
