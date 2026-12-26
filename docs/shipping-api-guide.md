# Shipping Tracking API Reference (With Webhook Events)

??? info "About this sample (internal note)"

    - **Audience**: The intended readers are developers at an e-commerce merchant who want to use this API to track customers' shipment status.
    - **AI use:** I used AI to build the sample API and to edit this document for clarity.
    - **Hosting:** In a real company, IT would host this API on a company server and give developers its address. For this sample I ran the API on my own computer, so the screenshots show a local address (`127.0.0.1:8000`). The API code itself isn't shared.
    - **API reference:** Both reference pages come from a single OpenAPI file. One is built with Redoc and the other with Scalar, so you can compare two free tools on the same spec. The API isn't hosted, so there is no "try it" button. I turned it off in Scalar, and Redoc's free edition doesn't have one. I built the Redoc doc with Redocly CLI 2.98.0 (Redoc 3)

    **How I tested the webhooks**
    
    I used AI to create a mock merchant receiver to show the events a merchant would receive. The API ran in one command window and the receiver in another.

    ![Command window running the API, showing the simulation requests](images/APIreferencedoc3/shipping1.png)

    ![Command window running the mock receiver, showing a received event](images/APIreferencedoc3/shipping2.png)

Use this API to create shipments, check their status, and receive a webhook event when the status changes.

## Overview

Shipments move through these statuses, in order:

`created` > `picked_up` > `in_transit` > `delivered`

| Task | Request |
|---|---|
| Create a shipment | `POST /shipments` |
| Retrieve a shipment | `GET /shipments/{id}` |
| Simulate a status change (testing only) | `POST /simulate/{id}` |

## Create a Shipment

Send the recipient's name, the destination address, and a package description. All three are required.

![Swagger showing the post request to create a shipment](images/APIreferencedoc3/shipping3.png)

A `201` response returns the shipment with its `id` and the status `created`. Save the `id` for later requests.

![A 201 response for create shipment request in a local test](images/APIreferencedoc3/shipping4.png)

A missing or invalid field returns `422`.

## Retrieve a Shipment

Use the shipment ID from the create shipment response.

![Swagger showing the get request to retrieve a shipment](images/APIreferencedoc3/shipping5.png)

The response includes the shipment details and current status. An unknown ID returns `404`.

## Receive Webhook Events

The API sends a `POST` request to your webhook receiver when a shipment's status changes.

| Event | Meaning |
|---|---|
| `shipment.picked_up` | The package has been picked up. |
| `shipment.in_transit` | The package is on its way. |
| `shipment.delivered` | The package has been delivered. |

Example event:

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

!!! warning "Delivery"

    Each event is sent once, with no retries. If you miss an event, retrieve the shipment to check its status.

## Test Status Changes

Use `/simulate` to move a shipment to its next status and send the matching event.

![Post request to update status](images/APIreferencedoc3/shipping6.png)

`webhook_delivered: true` in the response means your receiver returned a `2xx` code.

![Response to update status](images/APIreferencedoc3/shipping7.png)

Repeat the request with `in_transit`, then `delivered`.

This screenshot from a local test shows events arriving at a mock merchant receiver:

![Command window of the mock merchant receiver showing shipping events](images/APIreferencedoc3/shipping8.png)

- A `409` response means the status doesn't follow the defined sequence. For example, you can't change a shipment from `created` straight to `delivered`.
- A `422` response means the status is missing or isn't an accepted value. For example, `returned` isn't accepted because it isn't a defined status.

!!! note

    The shipment status changes even if webhook delivery fails.

## Full API Reference

For all fields, examples, and responses, see:

- [Redoc reference](API3refdoc/redoc.html){target="_blank" rel="noopener"}
- [Scalar reference](API3refdoc/scalar.html){target="_blank" rel="noopener"}

??? info "About these two references (internal note)"

    - I documented the three webhook events in the FastAPI code using OpenAPI webhooks. So, the code and API reference are maintained in one place.
    - Both references are generated from the API's OpenAPI file, which FastAPI produces from the Python code. So, the reference docs and the code come from one source. After each code change I exported a fresh `openapi.json` and rebuilt Redoc. Scalar reads the file directly.
    - After reviewing the first draft of the reference, I replaced the default FastAPI 422 examples (such as `"msg": "string"` and `"type": "string"`) with actual examples from my testing, such as a missing `package_description` field. I also removed a 422 response listed on `GET /shipments/{id}` that could never occur.
    - The webhook sections in the reference ask for any `2xx` response from the merchant's server, because the API accepts any success code and ignores the response body. The reference lists 200 as the typical code.
    
    **Version 1 limitations**

    - No authentication.
    - Events aren't signed, so your receiver can't verify who sent them.
    - One merchant, with a fixed webhook URL and no registration.
    - Webhooks are sent once, with no retries.