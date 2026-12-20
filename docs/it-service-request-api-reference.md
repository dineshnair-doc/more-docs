# IT Service Request API Reference (With Redoc and Scalar)

??? info "About this sample (internal note)"

    - **AI use:** I used AI to build the sample API and to edit this document for clarity.
    - **Hosting:** In a real company, IT would host this API on a company server and give developers its address. For this sample I ran the API on my own computer, so the screenshots show a local address (`127.0.0.1:8000`) and demo keys. The API code itself isn't shared.
    - **API Keys:** The demo keys are predictable on purpose, so the steps are easy to follow. Real keys are long, random strings issued by the company.
    - **API reference:** Both reference pages come from a single OpenAPI file. One is built with Redoc and the other with Scalar, so you can compare two free tools on the same spec. The API isn't hosted, so there is no "try it" button. I turned it off in Scalar, and Redoc's free edition doesn't have one.

The IT Service Request API lets employees raise IT requests and lets IT staff manage them. It is for developers who want to build an IT service request management application, such as an internal website.

## Getting Started

In this guide, you use the API's interactive documentation page (Swagger UI) to:

- raise a request as an employee,
- take the request as an IT staff member, and
- update its status.

You also see how the API checks who is making each call.

### Before You Begin

You need two things from your IT team:

- The address of the API, for example `https://itrequestsAPI.example.com`
- An API key for each user you want to test with

This guide uses these sample keys:

| Key | User | Role |
|---|---|---|
| `emp001-demo-key` | EMP001 | Employee |
| `it001-demo-key` | IT001 | IT staff |
| `it002-demo-key` | IT002 | IT staff |

!!! warning "Sample API keys are for testing only"

    The examples use these three demo keys. In practice, each employee and IT staff member has their own API key, issued by IT.

### Open Swagger

#### 1. Open the Swagger Page

Open `/docs` on your API's address. In this guide, that is `http://127.0.0.1:8000/docs`.

The top of the page shows the API's name, version, and description, and the **Authorize** button.

![The top of the Swagger page, showing the API name, description, and the Authorize button.](images/APIreferencedoc2/swaggerhelpdesk0a.png)

Below that, the endpoints are listed under **Requests**. Select an endpoint to expand it and see its parameters, example body, and possible responses.

![The list of seven endpoints under Requests in Swagger UI.](images/APIreferencedoc2/swaggerhelpdesk0b_v2.png)

The API has seven endpoints:

| Method | Path | What it does | Who can use it |
|---|---|---|---|
| `GET` | `/requests` | Lists the requests you are allowed to see | Employee, IT staff |
| `POST` | `/requests` | Creates a request | Employee, IT staff |
| `GET` | `/requests/{request_id}` | Gets one request | Employee, IT staff |
| `PUT` | `/requests/{request_id}` | Replaces a request's details | IT staff |
| `DELETE` | `/requests/{request_id}` | Deletes a request | IT staff |
| `PATCH` | `/requests/{request_id}/status` | Changes a request's status | IT staff |
| `PATCH` | `/requests/{request_id}/assignee` | Assigns a request to yourself, or releases it | IT staff |

### Raise a Request as an Employee

#### 2. Authorize as an Employee

Every endpoint needs an API key. Swagger UI can send it for you on every call.

1. Select **Authorize** at the top right of the page.
2. In the **Value** box, enter `emp001-demo-key`.
3. Select **Authorize**, then **Close**.

![The Authorize dialog with the key emp001-demo-key entered in the Value box.](images/APIreferencedoc2/swaggerhelpdesk2.png)

The padlock icons next to the endpoints are now closed. Your calls are now made as employee EMP001.

#### 3. Create a Request

1. Expand **POST /requests**.
2. Select **Try it out**.
3. Leave the example body as it is. It already contains a sample request:

    ```json
    {
      "title": "Unable to access VPN",
      "description": "VPN connection fails during login.",
      "category": "Network",
      "priority": "High",
      "status": "Open",
      "requested_by": "EMP001"
    }
    ```

4. Select **Execute**.

The response code is `201`. The response body shows the new request. Note that the status is `Open` and `assigned_to` is `null`, because no IT staff member has taken the request yet.

![The response to POST /requests, showing code 201 and the new request REQ-0001.](images/APIreferencedoc2/swaggerhelpdesk5.png)

!!! note

    An employee can only create requests for their own ID. If you set `requested_by` to another employee, the API returns `403`.

### Handle the Request as IT Staff

#### 4. Switch to an IT Staff Member and List the Queue

1. Select **Authorize**, then **Logout**.
2. Enter `it001-demo-key` and select **Authorize**, then **Close**.
3. Expand **GET /requests** and select **Try it out**.
4. Set **unassigned** to `true`.
5. Select **Execute**.

The response lists requests that nobody has taken yet. REQ-0001 is in the list.

![The response to GET /requests with unassigned set to true, listing REQ-0001.](images/APIreferencedoc2/swaggerhelpdesk6.png)

#### 5. Take the Request

1. Expand **PATCH /requests/{request_id}/assignee** and select **Try it out**.
2. Enter `REQ-0001` as **request_id**.
3. Set the request body to:

    ```json
    {
      "assigned_to": "IT001"
    }
    ```

4. Select **Execute**.

The response shows that the status changed to `Assigned` and `assigned_to` is now `IT001`.

![The response to the assignee call, showing status Assigned and assigned_to IT001.](images/APIreferencedoc2/swaggerhelpdesk8.png)

IT staff can only assign requests to themselves.

#### 6. Try as Another IT Staff Member

Now see what a different staff member can do with this request.

1. Select **Authorize**, then **Logout**.
2. Enter `it002-demo-key` and select **Authorize**, then **Close**.
3. Expand **GET /requests/{request_id}** and select **Try it out**.
4. Enter `REQ-0001` and select **Execute**.

The response code is `403`:

![The 403 response when IT002 requests REQ-0001.](images/APIreferencedoc2/swaggerhelpdesk9.png)

The request is assigned to IT001, so IT002 cannot view or change it. IT staff see only the requests assigned to them and the unassigned queue.

#### 7. Update the Status

1. Log out and authorize again as `it001-demo-key`.
2. Expand **PATCH /requests/{request_id}/status** and select **Try it out**.
3. Enter `REQ-0001` as **request_id**.
4. Set the request body to:

    ```json
    {
      "status": "In Progress"
    }
    ```

5. Select **Execute**.

The response shows the new status and an updated `updated_at` time. Only the staff member a request is assigned to can change its status.

![The response to the status call, showing status In Progress.](images/APIreferencedoc2/swaggerhelpdesk10b.png)

#### 8. See How the Key was Sent

After you select **Execute**, Swagger UI shows the request it sent in the **Curl** box, above the response. Find the line that starts with `-H 'X-API-Key:`.

The API key travels in the `X-API-Key` header. It does not appear in the address, which is `/requests/REQ-0001/status`. This is how your application should send the key too: in the header on every request, never in the URL.

![The Curl box in Swagger UI, with the X-API-Key.](images/APIreferencedoc2/swaggerhelpdesk11.png)

## Full API Reference

For every endpoint, field, and error, see the full API reference:

- [API reference (Redoc)](API2refdoc/redoc.html){target="_blank" rel="noopener"}
- [API reference (Scalar)](API2refdoc/scalar.html){target="_blank" rel="noopener"}

??? info "About these two references (internal note)"

    - **Review:** I read the generated API reference pages section by section against the running API and flagged problems the code alone didn't show:
        - the sample request body for creating a request was in the wrong field order
        - a generic validation error appeared on endpoints that can't return one (get and delete a request)
        - there was no error example for a missing required field
        - the "release to queue" request sample rendered as an empty `{}`, so it was replaced with a code block in the endpoint description
        - response examples for unassigned requests were missing `assigned_to`. FastAPI drops null values when it generates the spec, so I had them restored in the examples
        - a parameter showed the same ID twice, once as an example and once in its description
        - the list example showed two near-identical requests (same title, description and employee), so it read like a duplicate; I replaced one with a clearly different request
    - **Resolving the problems found during review:** I reviewed and approved each fix, and AI applied the code changes.
    - **Maintenance:** Both references are generated from the API's OpenAPI file, which FastAPI produces from the Python code, so the reference docs and the code come from one source. After each code change I exported a fresh `openapi.json` and rebuilt Redoc. Scalar reads the file directly.
    - **Understanding "required":** In a request, a field marked *required* must be included. In a response, *required* means the field is always returned, so you can rely on it being there.