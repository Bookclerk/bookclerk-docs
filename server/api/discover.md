# Discover

Recommendations, catalog search and title metadata.

Back to the [web API reference](README.md).

## `POST /api/discover/sync-listening`

Enqueues a listening-progress sync; 400 when no capable integrations are loaded.

**Access:** The operator, or a signed-in Administrator, Owner or user allowed to acquire.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The job was accepted. Body: [`ActionResponse`](schemas.md#actionresponse) (`application/json`)
  - `ok` *boolean*, **required** — True when the action was accepted or completed.
  - `message` *string*, **required** — Operator-facing status text.
  - `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
  - `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).
- `400` — No listening-capable integration is enabled. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `409` — The same job is already pending or running, or no node can run it. Body: [`ActionResponse`](schemas.md#actionresponse) (`application/json`)
  - `ok` *boolean*, **required** — True when the action was accepted or completed.
  - `message` *string*, **required** — Operator-facing status text.
  - `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
  - `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).
- `429` — The job queue is full. Body: [`ActionResponse`](schemas.md#actionresponse) (`application/json`)
  - `ok` *boolean*, **required** — True when the action was accepted or completed.
  - `message` *string*, **required** — Operator-facing status text.
  - `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
  - `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).
- `500` — The job could not be queued. Body: [`ActionResponse`](schemas.md#actionresponse) (`application/json`)
  - `ok` *boolean*, **required** — True when the action was accepted or completed.
  - `message` *string*, **required** — Operator-facing status text.
  - `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
  - `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).
- `503` — Job admission is paused. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ActionResponse`](schemas.md#actionresponse) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/sync-listening' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/sync-listening' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/sync-listening",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/sync-listening", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/sync-listening")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The job was accepted.

```json
{
  "job_id": "listen_sync-2b1a0f9e-8d7c-4b6a-9f5e-4d3c2b1a0f9e",
  "message": "listen_sync job listen_sync-2b1a0f9e-8d7c-4b6a-9f5e-4d3c2b1a0f9e accepted",
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "Generic mutation result with success flag, message, and optional job id.",
  "required": [
    "ok",
    "message",
    "job_id"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "True when the action was accepted or completed.",
      "example": true
    },
    "message": {
      "type": "string",
      "description": "Operator-facing status text.",
      "example": "scan queued"
    },
    "job_id": {
      "type": "string",
      "description": "Queued job id, or empty when the action is synchronous.",
      "example": "scan-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f"
    },
    "error": {
      "type": [
        "string",
        "null"
      ],
      "description": "Machine slug when admission failed (`conflict`, `queue_full`).",
      "example": "queue_full"
    }
  }
}
```

Status `400`: No listening-capable integration is enabled.

```text
no listening-capable integrations are enabled
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "forbidden",
  "message": "You do not have access to this resource.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `409`: The same job is already pending or running, or no node can run it.

```json
{
  "error": "conflict",
  "job_id": "listen_sync-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f",
  "message": "listen_sync already pending or running",
  "ok": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Generic mutation result with success flag, message, and optional job id.",
  "required": [
    "ok",
    "message",
    "job_id"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "True when the action was accepted or completed.",
      "example": true
    },
    "message": {
      "type": "string",
      "description": "Operator-facing status text.",
      "example": "scan queued"
    },
    "job_id": {
      "type": "string",
      "description": "Queued job id, or empty when the action is synchronous.",
      "example": "scan-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f"
    },
    "error": {
      "type": [
        "string",
        "null"
      ],
      "description": "Machine slug when admission failed (`conflict`, `queue_full`).",
      "example": "queue_full"
    }
  }
}
```

Status `429`: The job queue is full.

```json
{
  "error": "queue_full",
  "job_id": "",
  "message": "job queue is full",
  "ok": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Generic mutation result with success flag, message, and optional job id.",
  "required": [
    "ok",
    "message",
    "job_id"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "True when the action was accepted or completed.",
      "example": true
    },
    "message": {
      "type": "string",
      "description": "Operator-facing status text.",
      "example": "scan queued"
    },
    "job_id": {
      "type": "string",
      "description": "Queued job id, or empty when the action is synchronous.",
      "example": "scan-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f"
    },
    "error": {
      "type": [
        "string",
        "null"
      ],
      "description": "Machine slug when admission failed (`conflict`, `queue_full`).",
      "example": "queue_full"
    }
  }
}
```

Status `500`: The job could not be queued.

```json
{
  "error": "internal_error",
  "job_id": "",
  "message": "ORM / database plugin error: Connection Error: pool timed out while waiting for an open connection",
  "ok": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Generic mutation result with success flag, message, and optional job id.",
  "required": [
    "ok",
    "message",
    "job_id"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "True when the action was accepted or completed.",
      "example": true
    },
    "message": {
      "type": "string",
      "description": "Operator-facing status text.",
      "example": "scan queued"
    },
    "job_id": {
      "type": "string",
      "description": "Queued job id, or empty when the action is synchronous.",
      "example": "scan-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f"
    },
    "error": {
      "type": [
        "string",
        "null"
      ],
      "description": "Machine slug when admission failed (`conflict`, `queue_full`).",
      "example": "queue_full"
    }
  }
}
```

Status `503`: Job admission is paused. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "admission_paused",
  "job_id": "",
  "message": "job admission paused (database reload in progress)",
  "ok": false
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "Generic mutation result with success flag, message, and optional job id.",
      "required": [
        "ok",
        "message",
        "job_id"
      ],
      "properties": {
        "ok": {
          "type": "boolean",
          "description": "True when the action was accepted or completed.",
          "example": true
        },
        "message": {
          "type": "string",
          "description": "Operator-facing status text.",
          "example": "scan queued"
        },
        "job_id": {
          "type": "string",
          "description": "Queued job id, or empty when the action is synchronous.",
          "example": "scan-7d0c1e2f-3a4b-4c5d-8e6f-9a0b1c2d3e4f"
        },
        "error": {
          "type": [
            "string",
            "null"
          ],
          "description": "Machine slug when admission failed (`conflict`, `queue_full`).",
          "example": "queue_full"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/contributors/{id}/biography`

Writes this library's own biography of an author or narrator.

The person's page shows it instead of what the stores and metadata
providers say. Only the operator, an Owner, or an Administrator whom an
Owner lets fix the catalog may call it.

**Access:** The operator, a signed-in Owner, or a signed-in Administrator whose switch for it is on.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — The person's id, as their page gives it.

### Request body

`application/json`: [`BiographyBody`](schemas.md#biographybody)

- `text` *string*, **required** — The biography as plain text; paragraphs are separated by a blank line. At most 32,768 bytes once trimmed.

### Responses

- `204` — The biography is saved. No body.
- `400` — The text is blank, too long or has control characters. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator, or an Owner turned off fixing the catalog for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such person. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The biography could not be saved. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/contributors/<id>/biography' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/contributors/<id>/biography' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/contributors/<id>/biography",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/contributors/<id>/biography", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/contributors/<id>/biography")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The biography is saved. No body.

Status `400`: The text is blank, too long or has control characters. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a biography needs some text"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator, or an Owner turned off fixing the catalog for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such person.

```json
{
  "error": "person not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `text` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The biography could not be saved.

```json
{
  "error": "the biography could not be saved"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/contributors/{id}/biography`

Removes this library's own biography of an author or narrator, so their
page shows what the stores and metadata providers say again.

Also answers 204 when there was none. Only the operator, an Owner, or an
Administrator whom an Owner lets fix the catalog may call it.

**Access:** The operator, a signed-in Owner, or a signed-in Administrator whose switch for it is on.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `id` (path) *string*, **required** — The person's id, as their page gives it.

### Responses

- `204` — This library has no biography of its own for the person. No body.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator, or an Owner turned off fixing the catalog for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such person. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The biography could not be removed. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/contributors/<id>/biography' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/contributors/<id>/biography' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/contributors/<id>/biography",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/contributors/<id>/biography", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/contributors/<id>/biography")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: This library has no biography of its own for the person. No body.

Status `401`: No one is signed in.

```json
{
  "error": "sign in first"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller is not an Administrator, or an Owner turned off fixing the catalog for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "mfa_enrollment_required",
  "message": "This server requires a passkey or authenticator app. Set one up to continue, or log out and finish later.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: No such person.

```json
{
  "error": "person not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The biography could not be removed.

```json
{
  "error": "the biography could not be saved"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/discover/status`

Reports whether the caller's Discover shelves are stored yet, so
provisioning can wait for a new visitor's shelves before sending them in.

It also queues the caller's fetch or ranking when the stored data is
missing or stale, exactly as the Discover page read does.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — Stored Discover state of the caller's shelves. Body: [`DiscoverStatusResponse`](schemas.md#discoverstatusresponse) (`application/json`)
  - `subject` *string*, **required** — The caller's subject key (`operator`, `user:<id>`, `portal:<id>`).
  - `ready` *boolean*, **required** — True once the caller has stored shelves to show.
  - `scope` *string or null* — Seeds the stored feed was ranked from (`own` or `household`), when ranked.
  - `feed_computed_at` *string or null* — RFC 3339 time the stored feed was ranked, when ranked.
  - `candidates_fetched_at` *string or null* — RFC 3339 time the caller's last storefront fetch finished, when any.
  - `updating` *boolean*, **required** — True while a fetch or ranking for the caller is waiting or running.
- `401` — The caller has no portal identity. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The lookup failed. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/status' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/status' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/discover/status",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/status", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/discover/status")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Stored Discover state of the caller's shelves.

```json
{
  "subject": "user:2",
  "ready": true,
  "scope": "own",
  "feed_computed_at": "2026-11-06T00:30:00+00:00",
  "candidates_fetched_at": "2026-11-06T00:29:41+00:00",
  "updating": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Stored Discover state of the caller's shelves.",
  "required": [
    "subject",
    "ready",
    "updating"
  ],
  "properties": {
    "subject": {
      "type": "string",
      "description": "The caller's subject key (`operator`, `user:<id>`, `portal:<id>`).",
      "example": "user:2"
    },
    "ready": {
      "type": "boolean",
      "description": "True once the caller has stored shelves to show.",
      "example": true
    },
    "scope": {
      "type": [
        "string",
        "null"
      ],
      "description": "Seeds the stored feed was ranked from (`own` or `household`), when ranked.",
      "example": "own"
    },
    "feed_computed_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time the stored feed was ranked, when ranked.",
      "example": "2026-11-06T00:30:00+00:00"
    },
    "candidates_fetched_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time the caller's last storefront fetch finished, when any.",
      "example": "2026-11-06T00:29:41+00:00"
    },
    "updating": {
      "type": "boolean",
      "description": "True while a fetch or ranking for the caller is waiting or running.",
      "example": false
    }
  }
}
```

Status `401`: The caller has no portal identity.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The lookup failed.

```text
ORM / database plugin error: Connection Error: pool timed out while waiting for an open connection
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/refresh`

Queues a storefront fetch and ranking for the caller's shelves now, as
the Discover page's Refresh button asks. Unchanged store calls answer
from the day's cache, so a refresh is cheap; a fetch already waiting
absorbs the request.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — Stored Discover state of the caller's shelves, with `updating` set once the fetch is queued. Body: [`DiscoverStatusResponse`](schemas.md#discoverstatusresponse) (`application/json`)
  - `subject` *string*, **required** — The caller's subject key (`operator`, `user:<id>`, `portal:<id>`).
  - `ready` *boolean*, **required** — True once the caller has stored shelves to show.
  - `scope` *string or null* — Seeds the stored feed was ranked from (`own` or `household`), when ranked.
  - `feed_computed_at` *string or null* — RFC 3339 time the stored feed was ranked, when ranked.
  - `candidates_fetched_at` *string or null* — RFC 3339 time the caller's last storefront fetch finished, when any.
  - `updating` *boolean*, **required** — True while a fetch or ranking for the caller is waiting or running.
- `401` — The caller has no portal identity. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `429` — The job queue is full, so the fetch was not queued. Body: string (`text/plain`)
- `500` — The lookup failed, or the fetch could not be queued. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/refresh' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/refresh' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/refresh",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/refresh", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/refresh")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Stored Discover state of the caller's shelves, with `updating` set once the fetch is queued.

```json
{
  "subject": "user:2",
  "ready": true,
  "scope": "own",
  "feed_computed_at": "2026-11-06T00:30:00+00:00",
  "candidates_fetched_at": "2026-11-06T00:29:41+00:00",
  "updating": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Stored Discover state of the caller's shelves.",
  "required": [
    "subject",
    "ready",
    "updating"
  ],
  "properties": {
    "subject": {
      "type": "string",
      "description": "The caller's subject key (`operator`, `user:<id>`, `portal:<id>`).",
      "example": "user:2"
    },
    "ready": {
      "type": "boolean",
      "description": "True once the caller has stored shelves to show.",
      "example": true
    },
    "scope": {
      "type": [
        "string",
        "null"
      ],
      "description": "Seeds the stored feed was ranked from (`own` or `household`), when ranked.",
      "example": "own"
    },
    "feed_computed_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time the stored feed was ranked, when ranked.",
      "example": "2026-11-06T00:30:00+00:00"
    },
    "candidates_fetched_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time the caller's last storefront fetch finished, when any.",
      "example": "2026-11-06T00:29:41+00:00"
    },
    "updating": {
      "type": "boolean",
      "description": "True while a fetch or ranking for the caller is waiting or running.",
      "example": false
    }
  }
}
```

Status `401`: The caller has no portal identity.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `429`: The job queue is full, so the fetch was not queued.

```text
job queue is full
```

Schema:

A `text/plain` body: a string.

Status `500`: The lookup failed, or the fetch could not be queued.

```text
ORM / database plugin error: Connection Error: pool timed out while waiting for an open connection
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/discover/recommendations`

Returns the caller's stored Discover shelves; never builds them on the request.

Shelves are ranked by queued `discover_candidates` and `discover_feed`
jobs. This route reads the stored feed, drops the caller's hidden shelves,
and queues a fetch or ranking when the stored data is missing or stale:
`state` is `preparing` (no shelves yet), `refreshing` (stored shelves,
newer ones queued) or `ready`. Each shelf carries its first
`ROW_LEN` (20) titles and, in `total`, how many its See all page holds.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The caller's stored Discover feed. Body: [`DiscoverFeed`](schemas.md#discoverfeed) (`application/json`)
  - `shelves` *array of [`DiscoverShelf`](schemas.md#discovershelf)*, **required** — Ordered horizontal shelves that make up the Discover page.
  - `shelf_kinds` *array of [`ShelfKindInfo`](schemas.md#shelfkindinfo)* — Catalog of shelf kinds for ignore prefs (empty `disabled_shelves` = all on).
  - `state` *[`FeedState`](schemas.md#feedstate) or null* — Whether these are the caller's current shelves, set by the daemon's read of the stored feed. Absent in a stored feed and from the CLI.
  - `computed_at` *string or null* — RFC 3339 time the shelves were ranked; absent while `state` is `preparing`.
  - `visibility` *string or null* — Names what the caller may see, set by the daemon's read: it changes when the caller's scope or patron controls may have changed, or whether they see prices. Compare it for equality only. A page that keeps cards on screen replaces them when it differs from the one they were read under. Absent when there was nothing to recommend from, in a stored feed and from the CLI.
- `401` — The caller has no portal identity, or their session ended. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The lookup failed, or the caller's scope could not be read (no feed is shown unfiltered). Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/recommendations' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/recommendations' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/discover/recommendations",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/recommendations", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/discover/recommendations")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's stored Discover feed.

```json
{
  "shelves": [
    {
      "id": "author:ursula-k-le-guin",
      "title": "More from Ursula K. Le Guin",
      "subtitle": "Because you’ve liked their work",
      "items": [
        {
          "title": "The Left Hand of Darkness",
          "score": 120.87,
          "reasons": [
            "wishlisted by 3 people",
            "matches liked author (Ursula K. Le Guin)"
          ],
          "purchase_hints": [],
          "from_request": true
        }
      ],
      "total": 42
    }
  ],
  "shelf_kinds": [
    {
      "id": "finish_series",
      "label": "Finish these series"
    }
  ],
  "state": "ready",
  "computed_at": "2026-11-06T00:30:00Z",
  "visibility": "scope-12:prices"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Full Discover page payload: ordered shelves of personalized candidates.",
  "required": [
    "shelves"
  ],
  "properties": {
    "shelves": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One horizontal Discover row (series to finish, more by author, …).",
        "required": [
          "id",
          "title",
          "items"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Stable identifier for this item.",
            "example": "author:ursula-k-le-guin"
          },
          "title": {
            "type": "string",
            "description": "Display title as shown on the storefront or library card.",
            "example": "More from Ursula K. Le Guin"
          },
          "subtitle": {
            "type": [
              "string",
              "null"
            ],
            "description": "Optional subtitle when the catalog distinguishes it from the title.",
            "example": "Because you’ve liked their work"
          },
          "items": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One ranked recommendation (typically an unowned storefront title).",
              "required": [
                "title",
                "score",
                "reasons",
                "purchase_hints",
                "from_request"
              ],
              "properties": {
                "work_id": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
                  "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
                },
                "title": {
                  "type": "string",
                  "description": "Display title as shown on the storefront or library card.",
                  "example": "The Left Hand of Darkness"
                },
                "authors": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Comma-separated author names when the storefront provides them.",
                  "example": "Ursula K. Le Guin"
                },
                "narrators": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Comma-separated narrator names when known.",
                  "example": "George Guidall"
                },
                "series": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Series name when the title belongs to a named series.",
                  "example": "Hainish Cycle"
                },
                "series_index": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Position within the series (e.g. `1`, `1.5`) when known.",
                  "example": "4"
                },
                "asin": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
                  "example": "B002V0QK4C"
                },
                "isbn": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
                  "example": "9780441478125"
                },
                "score": {
                  "type": "number",
                  "format": "double",
                  "description": "Ranking score (higher is better); units are algorithm-specific.",
                  "example": 120.87
                },
                "reasons": {
                  "type": "array",
                  "items": {
                    "type": "string"
                  },
                  "description": "Short human-readable explanations for why this item was ranked here.",
                  "example": [
                    "wishlisted by 3 people",
                    "matches liked author (Ursula K. Le Guin)"
                  ]
                },
                "purchase_hints": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "description": "A purchase / catalog availability hint (optionally priced at view time).",
                    "required": [
                      "source",
                      "product_id"
                    ],
                    "properties": {
                      "source": {
                        "type": "string",
                        "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                        "example": "libro"
                      },
                      "product_id": {
                        "type": "string",
                        "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                        "example": "9780441478125"
                      },
                      "title": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Display title as shown on the storefront or library card.",
                        "example": "The Left Hand of Darkness"
                      },
                      "url": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Absolute HTTPS URL.",
                        "example": "https://libro.fm/audiobooks/9780441478125"
                      },
                      "price_cents": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                        "example": 1499
                      },
                      "currency": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                        "example": "USD"
                      },
                      "price_label": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Display string from the store (`$2.99`, `FREE`, …).",
                        "example": "$14.99"
                      },
                      "list_price_cents": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "Non-member / list price in integer cents when known.",
                        "example": 2999
                      },
                      "list_price_label": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Human-readable list price from the storefront.",
                        "example": "$29.99"
                      },
                      "member_price_cents": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "Member / credit price in integer cents when known.",
                        "example": 1499
                      },
                      "member_price_label": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Human-readable member price from the storefront.",
                        "example": "$14.99"
                      },
                      "regular_price_cents": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                        "example": 2999
                      },
                      "regular_price_label": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "The store's text for the usual price.",
                        "example": "$29.99"
                      },
                      "sale_ends_at": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "format": "date-time",
                        "description": "When the sale ends, when the store says.",
                        "example": "2027-01-02T23:59:59Z"
                      },
                      "credit_price": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "What the title costs in the store's credits, when it states that.",
                        "example": 1
                      },
                      "credits_accepted": {
                        "type": [
                          "boolean",
                          "null"
                        ],
                        "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                        "example": true
                      },
                      "priced_at": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "format": "date-time",
                        "description": "When the store quoted these prices.",
                        "example": "2026-12-27T17:30:00Z"
                      }
                    }
                  },
                  "description": "Buy / open-in-store links with optional member vs list pricing."
                },
                "from_request": {
                  "type": "boolean",
                  "description": "True when sourced from an open title request rather than storefront discovery.",
                  "example": true
                },
                "request_uuid": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Wishlist / title-request UUID when this card came from a request.",
                  "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
                },
                "recording": {
                  "oneOf": [
                    {
                      "type": "object",
                      "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
                      "required": [
                        "kind",
                        "abridged"
                      ],
                      "properties": {
                        "kind": {
                          "type": "string",
                          "description": "How the recording realises the work.",
                          "enum": [
                            "narration",
                            "dramatisation",
                            "original_audio",
                            "text",
                            "graphic"
                          ]
                        },
                        "abridged": {
                          "type": "boolean",
                          "description": "True for an abridged recording.",
                          "example": false
                        },
                        "language": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                          "example": "en"
                        }
                      }
                    },
                    {
                      "type": "null"
                    }
                  ]
                },
                "own_track_only": {
                  "type": "boolean",
                  "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
                  "example": false
                },
                "folded_request_uuids": {
                  "type": "array",
                  "items": {
                    "type": "string"
                  },
                  "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
                  "example": [
                    "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
                  ]
                },
                "candidate_source": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Storefront that proposed this title (`audible`, `libro`, …).",
                  "example": "libro"
                },
                "candidate_product_id": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Storefront product id of the edition that produced this card.",
                  "example": "9780441478125"
                },
                "store_editions": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "description": "One storefront edition of a work (for multi-store purchase links).",
                    "required": [
                      "source",
                      "product_id"
                    ],
                    "properties": {
                      "source": {
                        "type": "string",
                        "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                        "example": "libro"
                      },
                      "product_id": {
                        "type": "string",
                        "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                        "example": "9780441478125"
                      }
                    }
                  },
                  "description": "All known storefront editions (for multi-store purchase links)."
                },
                "seed_categories": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Categories/subjects copied from the taste seed that produced this hit.",
                  "example": "Science Fiction & Fantasy > Science Fiction"
                },
                "categories": {
                  "type": "array",
                  "items": {
                    "type": "string"
                  },
                  "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
                  "example": [
                    "finish_series",
                    "author"
                  ]
                },
                "work_key": {
                  "type": "string",
                  "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
                  "example": "isbn:9780441478125"
                },
                "cover_url": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
                  "example": "https://images.example.com/covers/9780441478125.jpg"
                },
                "cover_path": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
                  "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
                },
                "taste_match": {
                  "oneOf": [
                    {
                      "type": "integer",
                      "format": "int32",
                      "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
                      "example": 83,
                      "maximum": 100,
                      "minimum": 0
                    },
                    {
                      "type": "null"
                    }
                  ]
                },
                "subtitle": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
                  "example": "A Hainish Novel"
                },
                "description": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
                  "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
                },
                "publisher": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Publisher imprint as reported by the catalog.",
                  "example": "Blackstone Publishing"
                },
                "length_minutes": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Audiobook runtime in whole minutes when known.",
                  "example": 560
                },
                "published_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Publication date string from the catalog (ISO or storefront format).",
                  "example": "2005-06-21"
                },
                "genres": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Candidate genres (not taste-seed `seed_categories`).",
                  "example": "Science Fiction, Classics"
                },
                "language": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
                  "example": "en"
                },
                "is_explicit": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
                  "example": false
                },
                "wishers": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "description": "Compact wisher shown on the global queue (avatar + label).",
                    "properties": {
                      "user_id": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "First-party `users.id` when the portal identity is linked.",
                        "example": 7
                      },
                      "identity_id": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                        "example": 7
                      },
                      "display_name": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Display name, identity label, or `\"Operator\"`.",
                        "example": "Dana Reader"
                      },
                      "login_name": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Local login name when the first-party user has one.",
                        "example": "dana"
                      },
                      "operator": {
                        "type": "boolean",
                        "description": "True when the wish came from the operator token (no portal user).",
                        "example": false
                      },
                      "has_avatar": {
                        "type": "boolean",
                        "description": "True when an uploaded avatar file exists (filled by the daemon).",
                        "example": true
                      },
                      "avatar_source": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Explicit picture choice when the user has set one.",
                        "example": "upload"
                      },
                      "gravatar_hash": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "SHA-256 hex of the contact email for Gravatar.",
                        "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
                      },
                      "picture_url": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "HTTPS picture from the wishing identity, when any.",
                        "example": "https://accounts.example.com/u/dana/picture.png"
                      },
                      "picture_path": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                        "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
                      }
                    }
                  },
                  "description": "Distinct people who have this title on an open wishlist."
                },
                "wish_count": {
                  "type": "integer",
                  "format": "int64",
                  "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
                  "example": 3
                },
                "seed_title": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
                  "example": "Dune"
                },
                "starter_genre": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Starter genre this card was browsed from while the taste was thin.",
                  "example": "Science Fiction"
                },
                "available_through": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "description": "One branch a title is available through.",
                    "required": [
                      "work_id",
                      "node_id",
                      "store",
                      "product_id"
                    ],
                    "properties": {
                      "work_id": {
                        "type": "string",
                        "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                        "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                      },
                      "node_id": {
                        "type": "string",
                        "description": "The branch node id.",
                        "example": "node-7f3a"
                      },
                      "owner_name": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                        "example": "Riley"
                      },
                      "store": {
                        "type": "string",
                        "description": "The store the branch has the book from.",
                        "example": "audible"
                      },
                      "product_id": {
                        "type": "string",
                        "description": "The store's product id of the branch's copy.",
                        "example": "B002V0QK4C"
                      }
                    }
                  },
                  "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
                }
              }
            },
            "description": "Ordered collection of child entries for this response: the whole\nshelf when stored, the row (or one page of it) when read."
          },
          "total": {
            "type": "integer",
            "description": "How many titles the whole shelf holds, as its See all page shows\nthem; at least `items.len()`.",
            "example": 42,
            "minimum": 0
          }
        }
      },
      "description": "Ordered horizontal shelves that make up the Discover page."
    },
    "shelf_kinds": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A shelf kind the operator can ignore (all offered by default).",
        "required": [
          "id",
          "label"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Stable kind id (`finish_series`, `author`, `genre`, `from_store`, …).",
            "example": "finish_series"
          },
          "label": {
            "type": "string",
            "description": "Operator-visible label for this account or item.",
            "example": "Finish these series"
          }
        }
      },
      "description": "Catalog of shelf kinds for ignore prefs (empty `disabled_shelves` = all on)."
    },
    "state": {
      "oneOf": [
        {
          "type": "string",
          "description": "Whether these are the caller's current shelves, set by the daemon's\nread of the stored feed. Absent in a stored feed and from the CLI.",
          "enum": [
            "ready",
            "refreshing",
            "preparing"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "computed_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time the shelves were ranked; absent while `state` is `preparing`.",
      "example": "2026-11-06T00:30:00Z"
    },
    "visibility": {
      "type": [
        "string",
        "null"
      ],
      "description": "Names what the caller may see, set by the daemon's read: it changes\nwhen the caller's scope or patron controls may have changed, or\nwhether they see prices. Compare it for equality only. A page that\nkeeps cards on screen replaces them when it differs from the one\nthey were read under. Absent when there was nothing to recommend\nfrom, in a stored feed and from the CLI.",
      "example": "scope-12:prices"
    }
  }
}
```

Status `401`: The caller has no portal identity, or their session ended.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The lookup failed, or the caller's scope could not be read (no feed is shown unfiltered).

```text
ORM / database plugin error: Connection Error: pool timed out while waiting for an open connection
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/discover/shelves/{shelf_id}`

Returns one page of a stored Discover shelf, for its See all view; never
builds shelves on the request.

The shelf comes from the same stored feed `GET /api/discover/recommendations`
reads, filtered by the caller's scope and hidden shelves the same way,
then ordered by `sort` and cut to `offset..offset + limit`.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `shelf_id` (path) *string*, **required** — The shelf's id, as the feed gives it: 1 to 200 lowercase letters, digits, `:`, `_`, `-` or `.`.
- `offset` (query) *integer* — Titles to skip (default 0, at most 10000).
- `limit` (query) *integer* — Most titles to return (default 48; 0 reads as 1, more than 96 as 96).
- `sort` (query) *one of `best`, `newest`, `price`, `shortest`, `longest`* — How the titles are ordered (default `best`; `price` reads as `best` for a caller who may not see prices).

### Responses

- `200` — One page of the shelf. Body: [`DiscoverShelfPage`](schemas.md#discovershelfpage) (`application/json`)
  - `shelf` *[`DiscoverShelf`](schemas.md#discovershelf)*, **required** — The shelf, with this page's titles in `items` and how many it holds in `total`.
  - `next_offset` *integer or null* — The offset to ask for the next page; absent on the last page. At least 0.
  - `state` *[`FeedState`](schemas.md#feedstate) or null* — How current the stored feed the shelf comes from is.
  - `computed_at` *string or null* — RFC 3339 time that feed was ranked.
  - `revision` *string or null* — The shelf's order under this `sort` for this caller: pages with different revisions do not join up, because a newer ranking or a catalog refresh (a changed date or runtime) reordered the shelf between them. Absent when the caller has no stored feed.
- `400` — The shelf id or a query parameter is malformed: an unknown `sort`, a repeated parameter, a non-numeric `offset` or `limit`, or an `offset` past 10000. Body: string (`text/plain`)
- `401` — The caller has no portal identity, or their session ended. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The caller's stored feed has no such shelf (it was hidden, or a newer ranking replaced it). Body: string (`text/plain`)
- `500` — The lookup failed, or the caller's scope could not be read (no shelf is shown unfiltered). Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/shelves/<shelf_id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/shelves/<shelf_id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/discover/shelves/<shelf_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/shelves/<shelf_id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/discover/shelves/<shelf_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One page of the shelf.

```json
{
  "shelf": {
    "id": "author:ursula-k-le-guin",
    "title": "More from Ursula K. Le Guin",
    "subtitle": "Because you’ve liked their work",
    "items": [
      {
        "work_id": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c",
        "title": "The Left Hand of Darkness",
        "authors": "Ursula K. Le Guin",
        "narrators": "George Guidall",
        "series": "Hainish Cycle",
        "series_index": "4",
        "asin": "B002V0QK4C",
        "isbn": "9780441478125",
        "score": 120.87,
        "reasons": [
          "wishlisted by 3 people",
          "matches liked author (Ursula K. Le Guin)"
        ],
        "purchase_hints": [],
        "from_request": true,
        "request_uuid": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c",
        "recording": {
          "kind": "narration",
          "abridged": false
        },
        "own_track_only": false,
        "folded_request_uuids": [
          "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
        ],
        "candidate_source": "libro",
        "candidate_product_id": "9780441478125",
        "store_editions": [],
        "seed_categories": "Science Fiction & Fantasy > Science Fiction",
        "categories": [
          "finish_series",
          "author"
        ],
        "work_key": "isbn:9780441478125",
        "cover_url": "https://images.example.com/covers/9780441478125.jpg",
        "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
        "taste_match": 83,
        "subtitle": "A Hainish Novel",
        "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
        "publisher": "Blackstone Publishing",
        "length_minutes": 560,
        "published_at": "2005-06-21",
        "genres": "Science Fiction, Classics",
        "language": "en",
        "is_explicit": false,
        "wishers": [],
        "wish_count": 3,
        "seed_title": "Dune",
        "starter_genre": "Science Fiction",
        "available_through": []
      }
    ],
    "total": 42
  },
  "next_offset": 48,
  "state": "ready",
  "computed_at": "2026-12-03T10:30:00+00:00",
  "revision": "3f2a9c0e5b7d41a8c6e2f0b9d8a7c6e5"
}
```

Schema:

```json
{
  "type": "object",
  "description": "One page of a shelf's See all view.",
  "required": [
    "shelf"
  ],
  "properties": {
    "shelf": {
      "type": "object",
      "description": "The shelf, with this page's titles in `items` and how many it holds\nin `total`.",
      "required": [
        "id",
        "title",
        "items"
      ],
      "properties": {
        "id": {
          "type": "string",
          "description": "Stable identifier for this item.",
          "example": "author:ursula-k-le-guin"
        },
        "title": {
          "type": "string",
          "description": "Display title as shown on the storefront or library card.",
          "example": "More from Ursula K. Le Guin"
        },
        "subtitle": {
          "type": [
            "string",
            "null"
          ],
          "description": "Optional subtitle when the catalog distinguishes it from the title.",
          "example": "Because you’ve liked their work"
        },
        "items": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One ranked recommendation (typically an unowned storefront title).",
            "required": [
              "title",
              "score",
              "reasons",
              "purchase_hints",
              "from_request"
            ],
            "properties": {
              "work_id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
                "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
              },
              "title": {
                "type": "string",
                "description": "Display title as shown on the storefront or library card.",
                "example": "The Left Hand of Darkness"
              },
              "authors": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Comma-separated author names when the storefront provides them.",
                "example": "Ursula K. Le Guin"
              },
              "narrators": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Comma-separated narrator names when known.",
                "example": "George Guidall"
              },
              "series": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Series name when the title belongs to a named series.",
                "example": "Hainish Cycle"
              },
              "series_index": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Position within the series (e.g. `1`, `1.5`) when known.",
                "example": "4"
              },
              "asin": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
                "example": "B002V0QK4C"
              },
              "isbn": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
                "example": "9780441478125"
              },
              "score": {
                "type": "number",
                "format": "double",
                "description": "Ranking score (higher is better); units are algorithm-specific.",
                "example": 120.87
              },
              "reasons": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Short human-readable explanations for why this item was ranked here.",
                "example": [
                  "wishlisted by 3 people",
                  "matches liked author (Ursula K. Le Guin)"
                ]
              },
              "purchase_hints": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "A purchase / catalog availability hint (optionally priced at view time).",
                  "required": [
                    "source",
                    "product_id"
                  ],
                  "properties": {
                    "source": {
                      "type": "string",
                      "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                      "example": "libro"
                    },
                    "product_id": {
                      "type": "string",
                      "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                      "example": "9780441478125"
                    },
                    "title": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Display title as shown on the storefront or library card.",
                      "example": "The Left Hand of Darkness"
                    },
                    "url": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Absolute HTTPS URL.",
                      "example": "https://libro.fm/audiobooks/9780441478125"
                    },
                    "price_cents": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                      "example": 1499
                    },
                    "currency": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                      "example": "USD"
                    },
                    "price_label": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Display string from the store (`$2.99`, `FREE`, …).",
                      "example": "$14.99"
                    },
                    "list_price_cents": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Non-member / list price in integer cents when known.",
                      "example": 2999
                    },
                    "list_price_label": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Human-readable list price from the storefront.",
                      "example": "$29.99"
                    },
                    "member_price_cents": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Member / credit price in integer cents when known.",
                      "example": 1499
                    },
                    "member_price_label": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Human-readable member price from the storefront.",
                      "example": "$14.99"
                    },
                    "regular_price_cents": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                      "example": 2999
                    },
                    "regular_price_label": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "The store's text for the usual price.",
                      "example": "$29.99"
                    },
                    "sale_ends_at": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "format": "date-time",
                      "description": "When the sale ends, when the store says.",
                      "example": "2027-01-02T23:59:59Z"
                    },
                    "credit_price": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "What the title costs in the store's credits, when it states that.",
                      "example": 1
                    },
                    "credits_accepted": {
                      "type": [
                        "boolean",
                        "null"
                      ],
                      "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                      "example": true
                    },
                    "priced_at": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "format": "date-time",
                      "description": "When the store quoted these prices.",
                      "example": "2026-12-27T17:30:00Z"
                    }
                  }
                },
                "description": "Buy / open-in-store links with optional member vs list pricing."
              },
              "from_request": {
                "type": "boolean",
                "description": "True when sourced from an open title request rather than storefront discovery.",
                "example": true
              },
              "request_uuid": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Wishlist / title-request UUID when this card came from a request.",
                "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
              },
              "recording": {
                "oneOf": [
                  {
                    "type": "object",
                    "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
                    "required": [
                      "kind",
                      "abridged"
                    ],
                    "properties": {
                      "kind": {
                        "type": "string",
                        "description": "How the recording realises the work.",
                        "enum": [
                          "narration",
                          "dramatisation",
                          "original_audio",
                          "text",
                          "graphic"
                        ]
                      },
                      "abridged": {
                        "type": "boolean",
                        "description": "True for an abridged recording.",
                        "example": false
                      },
                      "language": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                        "example": "en"
                      }
                    }
                  },
                  {
                    "type": "null"
                  }
                ]
              },
              "own_track_only": {
                "type": "boolean",
                "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
                "example": false
              },
              "folded_request_uuids": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
                "example": [
                  "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
                ]
              },
              "candidate_source": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Storefront that proposed this title (`audible`, `libro`, …).",
                "example": "libro"
              },
              "candidate_product_id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Storefront product id of the edition that produced this card.",
                "example": "9780441478125"
              },
              "store_editions": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "One storefront edition of a work (for multi-store purchase links).",
                  "required": [
                    "source",
                    "product_id"
                  ],
                  "properties": {
                    "source": {
                      "type": "string",
                      "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                      "example": "libro"
                    },
                    "product_id": {
                      "type": "string",
                      "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                      "example": "9780441478125"
                    }
                  }
                },
                "description": "All known storefront editions (for multi-store purchase links)."
              },
              "seed_categories": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Categories/subjects copied from the taste seed that produced this hit.",
                "example": "Science Fiction & Fantasy > Science Fiction"
              },
              "categories": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
                "example": [
                  "finish_series",
                  "author"
                ]
              },
              "work_key": {
                "type": "string",
                "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
                "example": "isbn:9780441478125"
              },
              "cover_url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
                "example": "https://images.example.com/covers/9780441478125.jpg"
              },
              "cover_path": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
                "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
              },
              "taste_match": {
                "oneOf": [
                  {
                    "type": "integer",
                    "format": "int32",
                    "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
                    "example": 83,
                    "maximum": 100,
                    "minimum": 0
                  },
                  {
                    "type": "null"
                  }
                ]
              },
              "subtitle": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
                "example": "A Hainish Novel"
              },
              "description": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
                "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
              },
              "publisher": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publisher imprint as reported by the catalog.",
                "example": "Blackstone Publishing"
              },
              "length_minutes": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Audiobook runtime in whole minutes when known.",
                "example": 560
              },
              "published_at": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publication date string from the catalog (ISO or storefront format).",
                "example": "2005-06-21"
              },
              "genres": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Candidate genres (not taste-seed `seed_categories`).",
                "example": "Science Fiction, Classics"
              },
              "language": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
                "example": "en"
              },
              "is_explicit": {
                "type": [
                  "boolean",
                  "null"
                ],
                "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
                "example": false
              },
              "wishers": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "Compact wisher shown on the global queue (avatar + label).",
                  "properties": {
                    "user_id": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "First-party `users.id` when the portal identity is linked.",
                      "example": 7
                    },
                    "identity_id": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                      "example": 7
                    },
                    "display_name": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Display name, identity label, or `\"Operator\"`.",
                      "example": "Dana Reader"
                    },
                    "login_name": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Local login name when the first-party user has one.",
                      "example": "dana"
                    },
                    "operator": {
                      "type": "boolean",
                      "description": "True when the wish came from the operator token (no portal user).",
                      "example": false
                    },
                    "has_avatar": {
                      "type": "boolean",
                      "description": "True when an uploaded avatar file exists (filled by the daemon).",
                      "example": true
                    },
                    "avatar_source": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Explicit picture choice when the user has set one.",
                      "example": "upload"
                    },
                    "gravatar_hash": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "SHA-256 hex of the contact email for Gravatar.",
                      "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
                    },
                    "picture_url": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "HTTPS picture from the wishing identity, when any.",
                      "example": "https://accounts.example.com/u/dana/picture.png"
                    },
                    "picture_path": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                      "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
                    }
                  }
                },
                "description": "Distinct people who have this title on an open wishlist."
              },
              "wish_count": {
                "type": "integer",
                "format": "int64",
                "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
                "example": 3
              },
              "seed_title": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
                "example": "Dune"
              },
              "starter_genre": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Starter genre this card was browsed from while the taste was thin.",
                "example": "Science Fiction"
              },
              "available_through": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "One branch a title is available through.",
                  "required": [
                    "work_id",
                    "node_id",
                    "store",
                    "product_id"
                  ],
                  "properties": {
                    "work_id": {
                      "type": "string",
                      "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                      "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                    },
                    "node_id": {
                      "type": "string",
                      "description": "The branch node id.",
                      "example": "node-7f3a"
                    },
                    "owner_name": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                      "example": "Riley"
                    },
                    "store": {
                      "type": "string",
                      "description": "The store the branch has the book from.",
                      "example": "audible"
                    },
                    "product_id": {
                      "type": "string",
                      "description": "The store's product id of the branch's copy.",
                      "example": "B002V0QK4C"
                    }
                  }
                },
                "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
              }
            }
          },
          "description": "Ordered collection of child entries for this response: the whole\nshelf when stored, the row (or one page of it) when read."
        },
        "total": {
          "type": "integer",
          "description": "How many titles the whole shelf holds, as its See all page shows\nthem; at least `items.len()`.",
          "example": 42,
          "minimum": 0
        }
      }
    },
    "next_offset": {
      "type": [
        "integer",
        "null"
      ],
      "description": "The offset to ask for the next page; absent on the last page.",
      "example": 48,
      "minimum": 0
    },
    "state": {
      "oneOf": [
        {
          "type": "string",
          "description": "How current the stored feed the shelf comes from is.",
          "enum": [
            "ready",
            "refreshing",
            "preparing"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "computed_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "RFC 3339 time that feed was ranked.",
      "example": "2026-12-03T10:30:00+00:00"
    },
    "revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The shelf's order under this `sort` for this caller: pages with\ndifferent revisions do not join up, because a newer ranking or a\ncatalog refresh (a changed date or runtime) reordered the shelf\nbetween them. Absent when the caller has no stored feed.",
      "example": "3f2a9c0e5b7d41a8c6e2f0b9d8a7c6e5"
    }
  }
}
```

Status `400`: The shelf id or a query parameter is malformed: an unknown `sort`, a repeated parameter, a non-numeric `offset` or `limit`, or an `offset` past 10000.

```text
sort must be best, newest, price, shortest or longest
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller has no portal identity, or their session ended.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The caller's stored feed has no such shelf (it was hidden, or a newer ranking replaced it).

```text
no such shelf
```

Schema:

A `text/plain` body: a string.

Status `500`: The lookup failed, or the caller's scope could not be read (no shelf is shown unfiltered).

```text
ORM / database plugin error: Connection Error: pool timed out while waiting for an open connection
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/purchase-hints`

Resolves storefront price/availability for one title, forcing server-side preferred stores.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`PurchaseHintsQuery`](schemas.md#purchasehintsquery)

- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `candidate_source` *string or null* — Storefront id of the edition that produced this card.
- `candidate_product_id` *string or null* — Storefront product id of the edition that produced this card.
- `store_editions` *array of [`StoreEdition`](schemas.md#storeedition)* — Known storefront editions already on the recommendation card.
- `region` *string or null* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `preferred_sources` *array of string* — Storefronts the caller has linked accounts for. Treated as **member** pricing when picking `best`; other stores are compared at list / non-member price. Every catalog match is still returned in `hints`.

### Responses

- `200` — Prices and availability. Body: [`PurchaseHintsResponse`](schemas.md#purchasehintsresponse) (`application/json`)
  - `hints` *array of [`PurchaseHint`](schemas.md#purchasehint)*, **required** — Resolved purchase hints for this query.
  - `best` *[`PurchaseHint`](schemas.md#purchasehint) or null* — Lowest-priced hint (or first catalog hit when no prices resolved).
  - `member_stores` *array of string* — Stores among `hints` the caller has an account at, in lower case: a member price is theirs only there, and elsewhere the list price is. Omitted when there are none.
  - `incomplete` *boolean* — True when a store in `unanswered` has not answered yet, or when the hints could not be checked against the card's recording in time: the hints here are good to show, but a cheaper one may be missing, so a client asks again shortly, which asks only the stores still missing. Until then any hint here may name another recording of the book, since the check may be what did not finish, also with stores in `unanswered`. Omitted (false) for a finished lookup.
  - `unanswered` *array of string* — The ids of the stores that have not answered for this title: out of time, failing, or paused after asking to slow down. A store that answered without a hint does not sell the title and is not named. Omitted when every store answered.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/purchase-hints' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"title": "The Left Hand of Darkness"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/purchase-hints' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"title": "The Left Hand of Darkness"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/purchase-hints",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"title": "The Left Hand of Darkness"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/purchase-hints", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"title": "The Left Hand of Darkness"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/purchase-hints")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"title": "The Left Hand of Darkness"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Prices and availability.

```json
{
  "hints": [
    {
      "source": "libro",
      "product_id": "9780441478125",
      "title": "The Left Hand of Darkness",
      "url": "https://libro.fm/audiobooks/9780441478125",
      "price_cents": 1499,
      "currency": "USD",
      "price_label": "$14.99",
      "list_price_cents": 2999,
      "list_price_label": "$29.99",
      "member_price_cents": 1499,
      "member_price_label": "$14.99",
      "regular_price_cents": 2999,
      "regular_price_label": "$29.99",
      "sale_ends_at": "2027-01-02T23:59:59Z",
      "credit_price": 1,
      "credits_accepted": true,
      "priced_at": "2026-12-27T17:30:00Z"
    }
  ],
  "best": {
    "source": "libro",
    "product_id": "9780441478125",
    "title": "The Left Hand of Darkness",
    "url": "https://libro.fm/audiobooks/9780441478125",
    "price_cents": 1499,
    "currency": "USD",
    "price_label": "$14.99",
    "list_price_cents": 2999,
    "list_price_label": "$29.99",
    "member_price_cents": 1499,
    "member_price_label": "$14.99",
    "regular_price_cents": 2999,
    "regular_price_label": "$29.99",
    "sale_ends_at": "2027-01-02T23:59:59Z",
    "credit_price": 1,
    "credits_accepted": true,
    "priced_at": "2026-12-27T17:30:00Z"
  },
  "member_stores": [
    "libro"
  ],
  "incomplete": false,
  "unanswered": [
    "chirp"
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Priced catalog matches for one title, sorted best-first.",
  "required": [
    "hints"
  ],
  "properties": {
    "hints": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A purchase / catalog availability hint (optionally priced at view time).",
        "required": [
          "source",
          "product_id"
        ],
        "properties": {
          "source": {
            "type": "string",
            "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
            "example": "libro"
          },
          "product_id": {
            "type": "string",
            "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
            "example": "9780441478125"
          },
          "title": {
            "type": [
              "string",
              "null"
            ],
            "description": "Display title as shown on the storefront or library card.",
            "example": "The Left Hand of Darkness"
          },
          "url": {
            "type": [
              "string",
              "null"
            ],
            "description": "Absolute HTTPS URL.",
            "example": "https://libro.fm/audiobooks/9780441478125"
          },
          "price_cents": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
            "example": 1499
          },
          "currency": {
            "type": [
              "string",
              "null"
            ],
            "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
            "example": "USD"
          },
          "price_label": {
            "type": [
              "string",
              "null"
            ],
            "description": "Display string from the store (`$2.99`, `FREE`, …).",
            "example": "$14.99"
          },
          "list_price_cents": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Non-member / list price in integer cents when known.",
            "example": 2999
          },
          "list_price_label": {
            "type": [
              "string",
              "null"
            ],
            "description": "Human-readable list price from the storefront.",
            "example": "$29.99"
          },
          "member_price_cents": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Member / credit price in integer cents when known.",
            "example": 1499
          },
          "member_price_label": {
            "type": [
              "string",
              "null"
            ],
            "description": "Human-readable member price from the storefront.",
            "example": "$14.99"
          },
          "regular_price_cents": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
            "example": 2999
          },
          "regular_price_label": {
            "type": [
              "string",
              "null"
            ],
            "description": "The store's text for the usual price.",
            "example": "$29.99"
          },
          "sale_ends_at": {
            "type": [
              "string",
              "null"
            ],
            "format": "date-time",
            "description": "When the sale ends, when the store says.",
            "example": "2027-01-02T23:59:59Z"
          },
          "credit_price": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "What the title costs in the store's credits, when it states that.",
            "example": 1
          },
          "credits_accepted": {
            "type": [
              "boolean",
              "null"
            ],
            "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
            "example": true
          },
          "priced_at": {
            "type": [
              "string",
              "null"
            ],
            "format": "date-time",
            "description": "When the store quoted these prices.",
            "example": "2026-12-27T17:30:00Z"
          }
        }
      },
      "description": "Resolved purchase hints for this query."
    },
    "best": {
      "oneOf": [
        {
          "type": "object",
          "description": "Lowest-priced hint (or first catalog hit when no prices resolved).",
          "required": [
            "source",
            "product_id"
          ],
          "properties": {
            "source": {
              "type": "string",
              "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
              "example": "libro"
            },
            "product_id": {
              "type": "string",
              "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
              "example": "9780441478125"
            },
            "title": {
              "type": [
                "string",
                "null"
              ],
              "description": "Display title as shown on the storefront or library card.",
              "example": "The Left Hand of Darkness"
            },
            "url": {
              "type": [
                "string",
                "null"
              ],
              "description": "Absolute HTTPS URL.",
              "example": "https://libro.fm/audiobooks/9780441478125"
            },
            "price_cents": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
              "example": 1499
            },
            "currency": {
              "type": [
                "string",
                "null"
              ],
              "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
              "example": "USD"
            },
            "price_label": {
              "type": [
                "string",
                "null"
              ],
              "description": "Display string from the store (`$2.99`, `FREE`, …).",
              "example": "$14.99"
            },
            "list_price_cents": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "Non-member / list price in integer cents when known.",
              "example": 2999
            },
            "list_price_label": {
              "type": [
                "string",
                "null"
              ],
              "description": "Human-readable list price from the storefront.",
              "example": "$29.99"
            },
            "member_price_cents": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "Member / credit price in integer cents when known.",
              "example": 1499
            },
            "member_price_label": {
              "type": [
                "string",
                "null"
              ],
              "description": "Human-readable member price from the storefront.",
              "example": "$14.99"
            },
            "regular_price_cents": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
              "example": 2999
            },
            "regular_price_label": {
              "type": [
                "string",
                "null"
              ],
              "description": "The store's text for the usual price.",
              "example": "$29.99"
            },
            "sale_ends_at": {
              "type": [
                "string",
                "null"
              ],
              "format": "date-time",
              "description": "When the sale ends, when the store says.",
              "example": "2027-01-02T23:59:59Z"
            },
            "credit_price": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "What the title costs in the store's credits, when it states that.",
              "example": 1
            },
            "credits_accepted": {
              "type": [
                "boolean",
                "null"
              ],
              "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
              "example": true
            },
            "priced_at": {
              "type": [
                "string",
                "null"
              ],
              "format": "date-time",
              "description": "When the store quoted these prices.",
              "example": "2026-12-27T17:30:00Z"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "member_stores": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Stores among `hints` the caller has an account at, in lower case: a\nmember price is theirs only there, and elsewhere the list price is.\nOmitted when there are none.",
      "example": [
        "libro"
      ]
    },
    "incomplete": {
      "type": "boolean",
      "description": "True when a store in `unanswered` has not answered yet, or when the\nhints could not be checked against the card's recording in time: the\nhints here are good to show, but a cheaper one may be missing, so a\nclient asks again shortly, which asks only the stores still missing.\nUntil then any hint here may name another recording of the book, since\nthe check may be what did not finish, also with stores in `unanswered`.\nOmitted (false) for a finished lookup.",
      "example": false
    },
    "unanswered": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The ids of the stores that have not answered for this title: out of\ntime, failing, or paused after asking to slow down. A store that\nanswered without a hint does not sell the title and is not named.\nOmitted when every store answered.",
      "example": [
        "chirp"
      ]
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `title` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/purchase-hints/batch`

Resolves up to 24 purchase-hint queries with caller-derived preferred stores.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`PurchaseHintsBatchBody`](schemas.md#purchasehintsbatchbody)

- `queries` *array of [`PurchaseHintsQuery`](schemas.md#purchasehintsquery)* — Per-title purchase-hint queries in this batch.

### Responses

- `200` — One result per query, in order. Body: [`PurchaseHintsBatchResponse`](schemas.md#purchasehintsbatchresponse) (`application/json`)
  - `results` *array of [`PurchaseHintsResponse`](schemas.md#purchasehintsresponse)*, **required** — One purchase-hint response per query, in request order.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — A lookup task was cancelled before it answered. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/purchase-hints/batch' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/purchase-hints/batch' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/purchase-hints/batch",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/purchase-hints/batch", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/purchase-hints/batch")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One result per query, in order.

```json
{
  "results": [
    {
      "hints": [
        {
          "source": "libro",
          "product_id": "9780441478125"
        }
      ],
      "best": {
        "source": "libro",
        "product_id": "9780441478125",
        "title": "The Left Hand of Darkness",
        "url": "https://libro.fm/audiobooks/9780441478125",
        "price_cents": 1499,
        "currency": "USD",
        "price_label": "$14.99",
        "list_price_cents": 2999,
        "list_price_label": "$29.99",
        "member_price_cents": 1499,
        "member_price_label": "$14.99",
        "regular_price_cents": 2999,
        "regular_price_label": "$29.99",
        "sale_ends_at": "2027-01-02T23:59:59Z",
        "credit_price": 1,
        "credits_accepted": true,
        "priced_at": "2026-12-27T17:30:00Z"
      },
      "member_stores": [
        "libro"
      ],
      "incomplete": false,
      "unanswered": [
        "chirp"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Parallel purchase-hint results aligned with the request queries.",
  "required": [
    "results"
  ],
  "properties": {
    "results": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Priced catalog matches for one title, sorted best-first.",
        "required": [
          "hints"
        ],
        "properties": {
          "hints": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A purchase / catalog availability hint (optionally priced at view time).",
              "required": [
                "source",
                "product_id"
              ],
              "properties": {
                "source": {
                  "type": "string",
                  "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                  "example": "libro"
                },
                "product_id": {
                  "type": "string",
                  "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                  "example": "9780441478125"
                },
                "title": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display title as shown on the storefront or library card.",
                  "example": "The Left Hand of Darkness"
                },
                "url": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Absolute HTTPS URL.",
                  "example": "https://libro.fm/audiobooks/9780441478125"
                },
                "price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                  "example": 1499
                },
                "currency": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                  "example": "USD"
                },
                "price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display string from the store (`$2.99`, `FREE`, …).",
                  "example": "$14.99"
                },
                "list_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Non-member / list price in integer cents when known.",
                  "example": 2999
                },
                "list_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable list price from the storefront.",
                  "example": "$29.99"
                },
                "member_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Member / credit price in integer cents when known.",
                  "example": 1499
                },
                "member_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable member price from the storefront.",
                  "example": "$14.99"
                },
                "regular_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                  "example": 2999
                },
                "regular_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The store's text for the usual price.",
                  "example": "$29.99"
                },
                "sale_ends_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the sale ends, when the store says.",
                  "example": "2027-01-02T23:59:59Z"
                },
                "credit_price": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "What the title costs in the store's credits, when it states that.",
                  "example": 1
                },
                "credits_accepted": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                  "example": true
                },
                "priced_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the store quoted these prices.",
                  "example": "2026-12-27T17:30:00Z"
                }
              }
            },
            "description": "Resolved purchase hints for this query."
          },
          "best": {
            "oneOf": [
              {
                "type": "object",
                "description": "Lowest-priced hint (or first catalog hit when no prices resolved).",
                "required": [
                  "source",
                  "product_id"
                ],
                "properties": {
                  "source": {
                    "type": "string",
                    "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                    "example": "libro"
                  },
                  "product_id": {
                    "type": "string",
                    "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                    "example": "9780441478125"
                  },
                  "title": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Display title as shown on the storefront or library card.",
                    "example": "The Left Hand of Darkness"
                  },
                  "url": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Absolute HTTPS URL.",
                    "example": "https://libro.fm/audiobooks/9780441478125"
                  },
                  "price_cents": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                    "example": 1499
                  },
                  "currency": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                    "example": "USD"
                  },
                  "price_label": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Display string from the store (`$2.99`, `FREE`, …).",
                    "example": "$14.99"
                  },
                  "list_price_cents": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Non-member / list price in integer cents when known.",
                    "example": 2999
                  },
                  "list_price_label": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Human-readable list price from the storefront.",
                    "example": "$29.99"
                  },
                  "member_price_cents": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Member / credit price in integer cents when known.",
                    "example": 1499
                  },
                  "member_price_label": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Human-readable member price from the storefront.",
                    "example": "$14.99"
                  },
                  "regular_price_cents": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                    "example": 2999
                  },
                  "regular_price_label": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The store's text for the usual price.",
                    "example": "$29.99"
                  },
                  "sale_ends_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "format": "date-time",
                    "description": "When the sale ends, when the store says.",
                    "example": "2027-01-02T23:59:59Z"
                  },
                  "credit_price": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "What the title costs in the store's credits, when it states that.",
                    "example": 1
                  },
                  "credits_accepted": {
                    "type": [
                      "boolean",
                      "null"
                    ],
                    "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                    "example": true
                  },
                  "priced_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "format": "date-time",
                    "description": "When the store quoted these prices.",
                    "example": "2026-12-27T17:30:00Z"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "member_stores": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Stores among `hints` the caller has an account at, in lower case: a\nmember price is theirs only there, and elsewhere the list price is.\nOmitted when there are none.",
            "example": [
              "libro"
            ]
          },
          "incomplete": {
            "type": "boolean",
            "description": "True when a store in `unanswered` has not answered yet, or when the\nhints could not be checked against the card's recording in time: the\nhints here are good to show, but a cheaper one may be missing, so a\nclient asks again shortly, which asks only the stores still missing.\nUntil then any hint here may name another recording of the book, since\nthe check may be what did not finish, also with stores in `unanswered`.\nOmitted (false) for a finished lookup.",
            "example": false
          },
          "unanswered": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of the stores that have not answered for this title: out of\ntime, failing, or paused after asking to slow down. A store that\nanswered without a hint does not sell the title and is not named.\nOmitted when every store answered.",
            "example": [
              "chirp"
            ]
          }
        }
      },
      "description": "One purchase-hint response per query, in request order."
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: queries: invalid type: integer `1`, expected a sequence at line 1 column 12
```

Schema:

A `text/plain` body: a string.

Status `500`: A lookup task was cancelled before it answered.

```text
purchase-hints batch task cancelled
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/price-history`

Returns what one title cost at each store since the library first saw a
price for it.

Reads only prices the library kept, so no store is asked. Prices are the
ones the caller pays: a member's where they have an account at the store.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`PurchaseHintsQuery`](schemas.md#purchasehintsquery)

- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `candidate_source` *string or null* — Storefront id of the edition that produced this card.
- `candidate_product_id` *string or null* — Storefront product id of the edition that produced this card.
- `store_editions` *array of [`StoreEdition`](schemas.md#storeedition)* — Known storefront editions already on the recommendation card.
- `region` *string or null* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `preferred_sources` *array of string* — Storefronts the caller has linked accounts for. Treated as **member** pricing when picking `best`; other stores are compared at list / non-member price. Every catalog match is still returned in `hints`.

### Responses

- `200` — One history per store; none when the caller may not see prices. Body: [`PriceHistory`](schemas.md#pricehistory) (`application/json`)
  - `stores` *array of [`StorePriceHistory`](schemas.md#storepricehistory)*, **required** — One history per store, in the order the library lists its stores. A store no price is known from is left out.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/price-history' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"title": "The Left Hand of Darkness"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/price-history' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"title": "The Left Hand of Darkness"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/price-history",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"title": "The Left Hand of Darkness"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/price-history", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"title": "The Left Hand of Darkness"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/price-history")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"title": "The Left Hand of Darkness"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One history per store; none when the caller may not see prices.

```json
{
  "stores": [
    {
      "source": "libro",
      "product_id": "9780441478125",
      "member": false,
      "currency": "USD",
      "periods": [
        {
          "from": "2026-11-24T09:00:00Z",
          "until": "2026-12-01T21:00:00Z",
          "price_cents": 499,
          "price_label": "$4.99"
        }
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "What a title cost at the stores since the library first saw a price.",
  "required": [
    "stores"
  ],
  "properties": {
    "stores": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "What one store asked for a title over time.",
        "required": [
          "source",
          "product_id",
          "member",
          "currency",
          "periods"
        ],
        "properties": {
          "source": {
            "type": "string",
            "description": "Storefront id.",
            "example": "libro"
          },
          "product_id": {
            "type": "string",
            "description": "The store's product the prices are for.",
            "example": "9780441478125"
          },
          "member": {
            "type": "boolean",
            "description": "Whether these are the prices the caller pays with their account at the\nstore: a member's, and everyone's while the store had no member price.",
            "example": false
          },
          "currency": {
            "type": "string",
            "description": "ISO 4217 code of every price here.",
            "example": "USD"
          },
          "periods": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A stretch of time in which a store's price stayed the same.",
              "required": [
                "from",
                "until",
                "price_cents",
                "price_label"
              ],
              "properties": {
                "from": {
                  "type": "string",
                  "format": "date-time",
                  "description": "When the store was first seen asking this.",
                  "example": "2026-11-24T09:00:00Z"
                },
                "until": {
                  "type": "string",
                  "format": "date-time",
                  "description": "When it was last seen asking this. Between this and the next period's\n`from` nobody looked.",
                  "example": "2026-12-01T21:00:00Z"
                },
                "price_cents": {
                  "type": "integer",
                  "format": "int64",
                  "description": "Price in minor units of the currency; `0` is free.",
                  "example": 499
                },
                "price_label": {
                  "type": "string",
                  "description": "The price as text.",
                  "example": "$4.99"
                },
                "regular_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "The usual price while this was a sale, in minor units.",
                  "example": 1999
                },
                "regular_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The usual price as text.",
                  "example": "$19.99"
                }
              }
            },
            "description": "The prices, oldest first, each for the time nothing changed."
          }
        }
      },
      "description": "One history per store, in the order the library lists its stores. A\nstore no price is known from is left out."
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `title` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/discover/search`

Runs a multi-store catalog search with a 15s wall budget and empty-query short circuit.

A patron only gets hits inside their scope: each hit's authors,
narrators, series, genres and explicit flag are checked against it.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `q` (query) *string* — Search text; queries shorter than two characters return an empty page. Rejected above 256 UTF-8 bytes as a downstream catalog-search limit (the HTTP query extractor has already materialized `q`).
- `limit` (query) *integer* — Alias for [`Self::page_size`] (typeahead / legacy).
- `page_size` (query) *integer* — Page size (1–48); falls back to `limit` then 24.
- `cursor` (query) *string* — Opaque cursor from a previous [`bookclerk_discover::CatalogSearchPage`].
- `sort` (query) *string* — `relevance` / `popularity` / `rating` / `title` / `author` / `price` / `length`, or `for_you`: each page of the stores' own order put in the order the caller's shelves would rank it, results whose match is not known last. It orders one page at a time, as the stores give them.
- `min_match` (query) *string* — `60` or `80`: leave out results whose `taste_match` is lower or not known. A page may then hold fewer than `page_size`, or none, while `has_more` is true.
- `sort_dir` (query) *string* — `asc` / `desc` (defaults per sort when omitted).
- `region` (query) *string* — Storefront region code (default `us`).
- `field` (query) *string* — Optional facet scope: `author` / `narrator` / `series` / `genre`.
- `lang` (query) *string* — Preferred / default content language (BCP-47 primary). When `language` is omitted and `all_languages` is not set, applied as a hard include.
- `language` (query) *string* — Comma-separated language codes to include (`en`, `zh`, …).
- `all_languages` (query) *boolean* — When true, do not hard-filter by language (soft prefer via `lang` only).
- `author` (query) *string* — Comma-separated include filters (OR within a kind).
- `narrator` (query) *string* — Comma-separated narrator include filters.
- `series` (query) *string* — Comma-separated series include filters.
- `genre` (query) *string* — Comma-separated genre include filters.
- `source` (query) *string* — Comma-separated store ids to include.
- `exclude_source` (query) *string* — Comma-separated store ids to exclude.
- `exclude_narrator` (query) *string* — Comma-separated narrator substrings to exclude (e.g. `Virtual Voice`).
- `min_rating` (query) *number (double)* — Minimum overall rating (0–5); missing ratings still pass.
- `min_length_minutes` (query) *integer (int64)* — Minimum runtime in minutes; values ≤ 0 are ignored.
- `max_length_minutes` (query) *integer (int64)* — Maximum runtime in minutes; values ≤ 0 are ignored.
- `rank` (query) *one of `meaning`, `store`* — How a page sorted by relevance is ordered: `meaning` (default) or `store`.

### Responses

- `200` — A page of catalog results. Body: [`CatalogSearchPage`](schemas.md#catalogsearchpage) (`application/json`)
  - `items` *array of [`CatalogSearchHit`](schemas.md#catalogsearchhit)*, **required** — Ordered collection of child entries for this response.
  - `page_size` *integer*, **required** — Maximum number of items returned in this page. At least 0.
  - `has_more` *boolean*, **required** — When true, another page is available via [`Self::next_cursor`].
  - `next_cursor` *string or null* — Opaque cursor for the next page; omit or `None` when exhausted.
  - `sort` *string*, **required** — Sort field applied to the merged result set.
  - `sort_dir` *string* — Ascending or descending order for [`Self::sort`].
  - `unanswered` *array of string* — The ids of the stores that were asked for this page and did not answer (out of time, or failing), so their titles may be missing. The pages after it do not ask them again; a new search does. Omitted when every store answered.
- `400` — The query is malformed or too large, or `min_match` is neither 60 nor 80. Body: string (`text/plain`)
- `401` — The caller's session ended. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The caller's scope could not be read; no results are shown unfiltered. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The stores did not answer within the search budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/search' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/search' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/discover/search",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/search", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/discover/search")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: A page of catalog results.

```json
{
  "items": [
    {
      "work_key": "isbn:9780441478125",
      "title": "The Left Hand of Darkness",
      "authors": "Ursula K. Le Guin",
      "narrators": "George Guidall",
      "series": "Hainish Cycle",
      "series_index": "4",
      "asin": "B002V0QK4C",
      "isbn": "9780441478125",
      "cover_url": "https://images.example.com/covers/9780441478125.jpg",
      "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
      "taste_match": 83,
      "store_editions": [
        {
          "source": "libro",
          "product_id": "9780441478125"
        }
      ],
      "sources": [
        "libro",
        "chirp"
      ],
      "subtitle": "A Hainish Novel",
      "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
      "publisher": "Blackstone Publishing",
      "length_minutes": 560,
      "published_at": "2005-06-21",
      "genres": "Science Fiction, Classics",
      "language": "en",
      "is_abridged": false,
      "is_explicit": false,
      "rating_overall": 4.5,
      "rating_count": 12840,
      "price_cents": 2499,
      "purchase_hints": [
        {
          "source": "libro",
          "product_id": "9780441478125"
        }
      ],
      "available_through": [
        {
          "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
          "node_id": "node-7f3a",
          "store": "audible",
          "product_id": "B002V0QK4C"
        }
      ],
      "in_library": "this_edition",
      "library_work_id": "0e9a4b2c-6d1f-4a8e-b3c5-7f2d1e0a9b84",
      "library_languages": [
        "en",
        "de"
      ]
    }
  ],
  "page_size": 20,
  "has_more": true,
  "next_cursor": "s1:4f1c9e2a-7b3d-4c8e-9a6f-0d2b1e3c5a7f",
  "sort": "relevance",
  "sort_dir": "desc",
  "unanswered": [
    "graphicaudio"
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Paged catalog-search response.",
  "required": [
    "items",
    "page_size",
    "has_more",
    "sort"
  ],
  "properties": {
    "items": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One autocomplete / results-page hit (possibly spanning multiple storefronts).",
        "required": [
          "work_key",
          "title",
          "store_editions",
          "sources"
        ],
        "properties": {
          "work_key": {
            "type": "string",
            "description": "Stable map key for this work (`isbn:…`, `asin:…`, or soft title+author).",
            "example": "isbn:9780441478125"
          },
          "title": {
            "type": "string",
            "description": "Display title as shown on the storefront or library card.",
            "example": "The Left Hand of Darkness"
          },
          "authors": {
            "type": [
              "string",
              "null"
            ],
            "description": "Comma-separated author names when the storefront provides them.",
            "example": "Ursula K. Le Guin"
          },
          "narrators": {
            "type": [
              "string",
              "null"
            ],
            "description": "Comma-separated narrator names when known.",
            "example": "George Guidall"
          },
          "series": {
            "type": [
              "string",
              "null"
            ],
            "description": "Series name when the title belongs to a named series.",
            "example": "Hainish Cycle"
          },
          "series_index": {
            "type": [
              "string",
              "null"
            ],
            "description": "Position within the series (e.g. `1`, `1.5`) when known.",
            "example": "4"
          },
          "asin": {
            "type": [
              "string",
              "null"
            ],
            "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
            "example": "B002V0QK4C"
          },
          "isbn": {
            "type": [
              "string",
              "null"
            ],
            "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
            "example": "9780441478125"
          },
          "cover_url": {
            "type": [
              "string",
              "null"
            ],
            "description": "HTTPS URL for cover art when the catalog exposes one.",
            "example": "https://images.example.com/covers/9780441478125.jpg"
          },
          "cover_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
            "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
          },
          "taste_match": {
            "oneOf": [
              {
                "type": "integer",
                "format": "int32",
                "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the result is\nserved, never stored.",
                "example": 83,
                "maximum": 100,
                "minimum": 0
              },
              {
                "type": "null"
              }
            ]
          },
          "store_editions": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One storefront edition of a work (for multi-store purchase links).",
              "required": [
                "source",
                "product_id"
              ],
              "properties": {
                "source": {
                  "type": "string",
                  "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                  "example": "libro"
                },
                "product_id": {
                  "type": "string",
                  "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                  "example": "9780441478125"
                }
              }
            },
            "description": "Per-storefront edition ids that collapsed into this work card."
          },
          "sources": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Storefronts that matched (deduped source ids).",
            "example": [
              "libro",
              "chirp"
            ]
          },
          "subtitle": {
            "type": [
              "string",
              "null"
            ],
            "description": "Optional subtitle when the catalog distinguishes it from the title.",
            "example": "A Hainish Novel"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
            "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
          },
          "publisher": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publisher imprint as reported by the catalog.",
            "example": "Blackstone Publishing"
          },
          "length_minutes": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Audiobook runtime in whole minutes when known.",
            "example": 560
          },
          "published_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publication date string from the catalog (ISO or storefront format).",
            "example": "2005-06-21"
          },
          "genres": {
            "type": [
              "string",
              "null"
            ],
            "description": "Genre labels from the catalog (comma-separated when multiple).",
            "example": "Science Fiction, Classics"
          },
          "language": {
            "type": [
              "string",
              "null"
            ],
            "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
            "example": "en"
          },
          "is_abridged": {
            "type": [
              "boolean",
              "null"
            ],
            "description": "When `Some(true)`, the edition is marked abridged by the storefront.",
            "example": false
          },
          "is_explicit": {
            "type": [
              "boolean",
              "null"
            ],
            "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said.",
            "example": false
          },
          "rating_overall": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "Aggregate listener rating on the storefront's scale when known.",
            "example": 4.5
          },
          "rating_count": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Number of ratings backing [`Self::rating_overall`] when known.",
            "example": 12840
          },
          "price_cents": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Catalog list/deal price in cents when the storefront provided it.",
            "example": 2499
          },
          "purchase_hints": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A purchase / catalog availability hint (optionally priced at view time).",
              "required": [
                "source",
                "product_id"
              ],
              "properties": {
                "source": {
                  "type": "string",
                  "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                  "example": "libro"
                },
                "product_id": {
                  "type": "string",
                  "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                  "example": "9780441478125"
                },
                "title": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display title as shown on the storefront or library card.",
                  "example": "The Left Hand of Darkness"
                },
                "url": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Absolute HTTPS URL.",
                  "example": "https://libro.fm/audiobooks/9780441478125"
                },
                "price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                  "example": 1499
                },
                "currency": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                  "example": "USD"
                },
                "price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display string from the store (`$2.99`, `FREE`, …).",
                  "example": "$14.99"
                },
                "list_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Non-member / list price in integer cents when known.",
                  "example": 2999
                },
                "list_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable list price from the storefront.",
                  "example": "$29.99"
                },
                "member_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Member / credit price in integer cents when known.",
                  "example": 1499
                },
                "member_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable member price from the storefront.",
                  "example": "$14.99"
                },
                "regular_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                  "example": 2999
                },
                "regular_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The store's text for the usual price.",
                  "example": "$29.99"
                },
                "sale_ends_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the sale ends, when the store says.",
                  "example": "2027-01-02T23:59:59Z"
                },
                "credit_price": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "What the title costs in the store's credits, when it states that.",
                  "example": 1
                },
                "credits_accepted": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                  "example": true
                },
                "priced_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the store quoted these prices.",
                  "example": "2026-12-27T17:30:00Z"
                }
              }
            },
            "description": "Buy / open-in-store links with optional member vs list pricing."
          },
          "available_through": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One branch a title is available through.",
              "required": [
                "work_id",
                "node_id",
                "store",
                "product_id"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                },
                "node_id": {
                  "type": "string",
                  "description": "The branch node id.",
                  "example": "node-7f3a"
                },
                "owner_name": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                  "example": "Riley"
                },
                "store": {
                  "type": "string",
                  "description": "The store the branch has the book from.",
                  "example": "audible"
                },
                "product_id": {
                  "type": "string",
                  "description": "The store's product id of the branch's copy.",
                  "example": "B002V0QK4C"
                }
              }
            },
            "description": "Branches of this library that currently list this title, matched\nthrough a store listing the library already holds. Filled by the\ndaemon after the search."
          },
          "in_library": {
            "oneOf": [
              {
                "type": "string",
                "description": "Whether the library already holds this edition or another edition\nof the book; absent when it holds neither. Filled by the daemon\nafter the search.",
                "enum": [
                  "this_edition",
                  "other_edition"
                ]
              },
              {
                "type": "null"
              }
            ]
          },
          "library_work_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "The library work this hit is a copy of, when the library holds that\nwork (whichever edition), so the hit's dialog can open the library's\nown record. Filled by the daemon after the search.",
            "example": "0e9a4b2c-6d1f-4a8e-b3c5-7f2d1e0a9b84"
          },
          "library_languages": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The languages the library holds that work in (normalized codes):\neach held edition's own language and every language its stored\naudio reads in, so a book held only as a second-language stream of\nanother file shows here. Empty when the work is not held or no\nlanguage is known. Filled by the daemon after the search.",
            "example": [
              "en",
              "de"
            ]
          }
        }
      },
      "description": "Ordered collection of child entries for this response."
    },
    "page_size": {
      "type": "integer",
      "description": "Maximum number of items returned in this page.",
      "example": 20,
      "minimum": 0
    },
    "has_more": {
      "type": "boolean",
      "description": "When true, another page is available via [`Self::next_cursor`].",
      "example": true
    },
    "next_cursor": {
      "type": [
        "string",
        "null"
      ],
      "description": "Opaque cursor for the next page; omit or `None` when exhausted.",
      "example": "s1:4f1c9e2a-7b3d-4c8e-9a6f-0d2b1e3c5a7f"
    },
    "sort": {
      "type": "string",
      "description": "Sort field applied to the merged result set.",
      "example": "relevance"
    },
    "sort_dir": {
      "type": "string",
      "description": "Ascending or descending order for [`Self::sort`].",
      "example": "desc"
    },
    "unanswered": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The ids of the stores that were asked for this page and did not\nanswer (out of time, or failing), so their titles may be missing. The\npages after it do not ask them again; a new search does. Omitted when\nevery store answered.",
      "example": [
        "graphicaudio"
      ]
    }
  }
}
```

Status `400`: The query is malformed or too large, or `min_match` is neither 60 nor 80.

```text
catalog query must be 256 bytes or fewer
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller's session ended.

```text
sign in again
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The caller's scope could not be read; no results are shown unfiltered.

```text
the library could not be read
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The stores did not answer within the search budget.

```text
catalog search timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/title-meta`

Resolves Audnexus-style title metadata for one query.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TitleMetaQuery`](schemas.md#titlemetaquery)

- `title` *string* — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `region` *string* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `store_editions` *array of [`StoreEdition`](schemas.md#storeedition)* — Store editions that listed this title (the search hit's or card's `store_editions`), at most 16. A sparse record is filled from each of these stores that declared `detailByProductId`, by the product id it gave the title, before the stores that declared `detailByIsbn` are asked by ISBN.

### Responses

- `200` — The metadata, or null when nothing matched. Body: [`TitleMeta`](schemas.md#titlemeta) or null (`application/json`)
  - `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
  - `title` *string or null* — Display title as shown on the storefront or library card.
  - `subtitle` *string or null* — Optional subtitle when the catalog distinguishes it from the title.
  - `authors` *string or null* — Comma-separated author names when the storefront provides them.
  - `narrators` *string or null* — Comma-separated narrator names when known.
  - `series` *string or null* — Series name when the title belongs to a named series.
  - `series_index` *string or null* — Position within the series (e.g. `1`, `1.5`) when known.
  - `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
  - `cover_url` *string or null* — HTTPS URL for cover art when the catalog exposes one.
  - `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
  - `description` *string or null* — Publisher or storefront synopsis; may be truncated for embeddings.
  - `publisher` *string or null* — Publisher imprint as reported by the catalog.
  - `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
  - `published_at` *string or null* — Publication date string from the catalog (ISO or storefront format).
  - `categories` *string or null* — Genre / subject tags as a single delimited string when known.
  - `language` *string or null* — BCP-47 / storefront language code (`en`, `de`, …) when known.
  - `is_abridged` *boolean or null* — `Some(true)` abridged / `Some(false)` unabridged when the storefront said so.
  - `genre_concepts` *array of [`WorkGenreJson`](schemas.md#workgenrejson)* — The genre vocabulary concepts [`Self::categories`] resolve to, most specific only, as a library work's details list them, so a dialog shows the same normalized genres for a store record as for a work.
  - `rating_overall` *number (double) or null* — Audible community overall rating (0–5).
  - `rating_performance` *number (double) or null* — Narration / performance sub-score when the storefront splits ratings.
  - `rating_story` *number (double) or null* — Story / content sub-score when the storefront splits ratings.
  - `rating_count` *integer (int64) or null* — Count of star ratings (Audible `num_ratings`).
  - `review_count` *integer (int64) or null* — Count of written reviews (Audible `num_reviews`).
  - `reviews` *array of [`TitleReview`](schemas.md#titlereview)* — Deprecated: reviews load via `/api/discover/title-reviews`. Kept empty for older clients; prefer the paginated reviews endpoint.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/title-meta' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/title-meta' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/title-meta",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/title-meta", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/title-meta")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The metadata, or null when nothing matched.

```json
{
  "asin": "B002V0QK4C",
  "title": "The Left Hand of Darkness",
  "subtitle": "A Hainish Novel",
  "authors": "Ursula K. Le Guin",
  "narrators": "George Guidall",
  "series": "Hainish Cycle",
  "series_index": "4",
  "isbn": "9780441478125",
  "cover_url": "https://images.example.com/covers/9780441478125.jpg",
  "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
  "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
  "publisher": "Blackstone Publishing",
  "length_minutes": 560,
  "published_at": "2005-06-21",
  "categories": "Science Fiction & Fantasy; Science Fiction",
  "language": "en",
  "is_abridged": false,
  "genre_concepts": [
    {
      "id": "epic-fantasy",
      "label": "Epic Fantasy",
      "facet": "genre"
    }
  ],
  "rating_overall": 4.5,
  "rating_performance": 4.7,
  "rating_story": 4.3,
  "rating_count": 12840,
  "review_count": 1932,
  "reviews": [
    {
      "id": "R3K2M9P1Q7X4Z",
      "title": "Still the best",
      "body": "Guidall's narration carries the quiet of Winter; I listened twice.",
      "author_name": "Dana",
      "overall_rating": 5,
      "performance_rating": 5,
      "story_rating": 4,
      "submitted_at": "2026-02-11"
    }
  ]
}
```

Schema:

```json
{
  "oneOf": [
    {
      "type": "object",
      "description": "Bibliographic fields suitable for an Audible-style detail panel.",
      "properties": {
        "asin": {
          "type": [
            "string",
            "null"
          ],
          "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
          "example": "B002V0QK4C"
        },
        "title": {
          "type": [
            "string",
            "null"
          ],
          "description": "Display title as shown on the storefront or library card.",
          "example": "The Left Hand of Darkness"
        },
        "subtitle": {
          "type": [
            "string",
            "null"
          ],
          "description": "Optional subtitle when the catalog distinguishes it from the title.",
          "example": "A Hainish Novel"
        },
        "authors": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated author names when the storefront provides them.",
          "example": "Ursula K. Le Guin"
        },
        "narrators": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated narrator names when known.",
          "example": "George Guidall"
        },
        "series": {
          "type": [
            "string",
            "null"
          ],
          "description": "Series name when the title belongs to a named series.",
          "example": "Hainish Cycle"
        },
        "series_index": {
          "type": [
            "string",
            "null"
          ],
          "description": "Position within the series (e.g. `1`, `1.5`) when known.",
          "example": "4"
        },
        "isbn": {
          "type": [
            "string",
            "null"
          ],
          "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
          "example": "9780441478125"
        },
        "cover_url": {
          "type": [
            "string",
            "null"
          ],
          "description": "HTTPS URL for cover art when the catalog exposes one.",
          "example": "https://images.example.com/covers/9780441478125.jpg"
        },
        "cover_path": {
          "type": [
            "string",
            "null"
          ],
          "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
          "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
        },
        "description": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
          "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
        },
        "publisher": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher imprint as reported by the catalog.",
          "example": "Blackstone Publishing"
        },
        "length_minutes": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int64",
          "description": "Audiobook runtime in whole minutes when known.",
          "example": 560
        },
        "published_at": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publication date string from the catalog (ISO or storefront format).",
          "example": "2005-06-21"
        },
        "categories": {
          "type": [
            "string",
            "null"
          ],
          "description": "Genre / subject tags as a single delimited string when known.",
          "example": "Science Fiction & Fantasy; Science Fiction"
        },
        "language": {
          "type": [
            "string",
            "null"
          ],
          "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
          "example": "en"
        },
        "is_abridged": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "`Some(true)` abridged / `Some(false)` unabridged when the storefront said so.",
          "example": false
        },
        "genre_concepts": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One genre vocabulary concept of a title.",
            "required": [
              "id",
              "label",
              "facet"
            ],
            "properties": {
              "id": {
                "type": "string",
                "description": "The concept's id, which `value` of `GET /api/library/works` takes\nfor the `genre` facet.",
                "example": "epic-fantasy"
              },
              "label": {
                "type": "string",
                "description": "The concept's name.",
                "example": "Epic Fantasy"
              },
              "facet": {
                "type": "string",
                "description": "The vocabulary facet the concept belongs to.",
                "enum": [
                  "genre",
                  "audience",
                  "form",
                  "theme"
                ]
              }
            }
          },
          "description": "The genre vocabulary concepts [`Self::categories`] resolve to, most\nspecific only, as a library work's details list them, so a dialog\nshows the same normalized genres for a store record as for a work."
        },
        "rating_overall": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Audible community overall rating (0–5).",
          "example": 4.5
        },
        "rating_performance": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Narration / performance sub-score when the storefront splits ratings.",
          "example": 4.7
        },
        "rating_story": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Story / content sub-score when the storefront splits ratings.",
          "example": 4.3
        },
        "rating_count": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int64",
          "description": "Count of star ratings (Audible `num_ratings`).",
          "example": 12840
        },
        "review_count": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int64",
          "description": "Count of written reviews (Audible `num_reviews`).",
          "example": 1932
        },
        "reviews": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One Audible customer review for the title detail panel.",
            "required": [
              "body"
            ],
            "properties": {
              "id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Stable identifier for this item.",
                "example": "R3K2M9P1Q7X4Z"
              },
              "title": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display title as shown on the storefront or library card.",
                "example": "Still the best"
              },
              "body": {
                "type": "string",
                "description": "Full review text from the storefront.",
                "example": "Guidall's narration carries the quiet of Winter; I listened twice."
              },
              "author_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display name of the review author on the storefront.",
                "example": "Dana"
              },
              "overall_rating": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Overall star rating for this review when present.",
                "example": 5
              },
              "performance_rating": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Narration sub-rating for this review when present.",
                "example": 5
              },
              "story_rating": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Story sub-rating for this review when present.",
                "example": 4
              },
              "submitted_at": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "When the review was submitted (storefront timestamp string).",
                "example": "2026-02-11"
              }
            }
          },
          "description": "Deprecated: reviews load via `/api/discover/title-reviews`. Kept empty\nfor older clients; prefer the paginated reviews endpoint."
        }
      }
    },
    {
      "type": "null"
    }
  ]
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: title: invalid type: integer `1`, expected a string at line 1 column 10
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/title-meta/batch`

Resolves up to 24 title-metadata queries without failing the whole batch on one error.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TitleMetaBatchBody`](schemas.md#titlemetabatchbody)

- `queries` *array of [`TitleMetaQuery`](schemas.md#titlemetaquery)* — Per-title metadata queries in this batch.

### Responses

- `200` — One result per query, in order. Body: [`TitleMetaBatchResponse`](schemas.md#titlemetabatchresponse) (`application/json`)
  - `results` *array of [`TitleMeta`](schemas.md#titlemeta) or null*, **required** — One optional metadata payload per query; enrichment errors become `None`.
  - `incomplete` *array of boolean*, **required** — Per query, in order: `true` when its result is not a final answer (the query failed or ran past the batch deadline, so its `null` is no answer, or a metadata provider or store failed or timed out while it resolved, so it may be missing details), so the client shows it but does not keep it and may ask again later.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/title-meta/batch' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/title-meta/batch' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/title-meta/batch",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/title-meta/batch", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/title-meta/batch")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One result per query, in order.

```json
{
  "results": [
    {
      "asin": "B002V0QK4C",
      "title": "The Left Hand of Darkness",
      "subtitle": "A Hainish Novel",
      "authors": "Ursula K. Le Guin",
      "narrators": "George Guidall",
      "series": "Hainish Cycle",
      "series_index": "4",
      "isbn": "9780441478125",
      "cover_url": "https://images.example.com/covers/9780441478125.jpg",
      "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
      "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
      "publisher": "Blackstone Publishing",
      "length_minutes": 560,
      "published_at": "2005-06-21",
      "categories": "Science Fiction & Fantasy; Science Fiction",
      "language": "en",
      "is_abridged": false,
      "genre_concepts": [
        {
          "id": "epic-fantasy",
          "label": "Epic Fantasy",
          "facet": "genre"
        }
      ],
      "rating_overall": 4.5,
      "rating_performance": 4.7,
      "rating_story": 4.3,
      "rating_count": 12840,
      "review_count": 1932,
      "reviews": [
        {
          "body": "Guidall's narration carries the quiet of Winter; I listened twice."
        }
      ]
    }
  ],
  "incomplete": [
    false,
    true
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Title-metadata results aligned with the request; failed items are `null`.",
  "required": [
    "results",
    "incomplete"
  ],
  "properties": {
    "results": {
      "type": "array",
      "items": {
        "oneOf": [
          {
            "type": "object",
            "description": "Bibliographic fields suitable for an Audible-style detail panel.",
            "properties": {
              "asin": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
                "example": "B002V0QK4C"
              },
              "title": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display title as shown on the storefront or library card.",
                "example": "The Left Hand of Darkness"
              },
              "subtitle": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Optional subtitle when the catalog distinguishes it from the title.",
                "example": "A Hainish Novel"
              },
              "authors": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Comma-separated author names when the storefront provides them.",
                "example": "Ursula K. Le Guin"
              },
              "narrators": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Comma-separated narrator names when known.",
                "example": "George Guidall"
              },
              "series": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Series name when the title belongs to a named series.",
                "example": "Hainish Cycle"
              },
              "series_index": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Position within the series (e.g. `1`, `1.5`) when known.",
                "example": "4"
              },
              "isbn": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
                "example": "9780441478125"
              },
              "cover_url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "HTTPS URL for cover art when the catalog exposes one.",
                "example": "https://images.example.com/covers/9780441478125.jpg"
              },
              "cover_path": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
                "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
              },
              "description": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
                "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
              },
              "publisher": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publisher imprint as reported by the catalog.",
                "example": "Blackstone Publishing"
              },
              "length_minutes": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Audiobook runtime in whole minutes when known.",
                "example": 560
              },
              "published_at": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Publication date string from the catalog (ISO or storefront format).",
                "example": "2005-06-21"
              },
              "categories": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Genre / subject tags as a single delimited string when known.",
                "example": "Science Fiction & Fantasy; Science Fiction"
              },
              "language": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
                "example": "en"
              },
              "is_abridged": {
                "type": [
                  "boolean",
                  "null"
                ],
                "description": "`Some(true)` abridged / `Some(false)` unabridged when the storefront said so.",
                "example": false
              },
              "genre_concepts": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "One genre vocabulary concept of a title.",
                  "required": [
                    "id",
                    "label",
                    "facet"
                  ],
                  "properties": {
                    "id": {
                      "type": "string",
                      "description": "The concept's id, which `value` of `GET /api/library/works` takes\nfor the `genre` facet.",
                      "example": "epic-fantasy"
                    },
                    "label": {
                      "type": "string",
                      "description": "The concept's name.",
                      "example": "Epic Fantasy"
                    },
                    "facet": {
                      "type": "string",
                      "description": "The vocabulary facet the concept belongs to.",
                      "enum": [
                        "genre",
                        "audience",
                        "form",
                        "theme"
                      ]
                    }
                  }
                },
                "description": "The genre vocabulary concepts [`Self::categories`] resolve to, most\nspecific only, as a library work's details list them, so a dialog\nshows the same normalized genres for a store record as for a work."
              },
              "rating_overall": {
                "type": [
                  "number",
                  "null"
                ],
                "format": "double",
                "description": "Audible community overall rating (0–5).",
                "example": 4.5
              },
              "rating_performance": {
                "type": [
                  "number",
                  "null"
                ],
                "format": "double",
                "description": "Narration / performance sub-score when the storefront splits ratings.",
                "example": 4.7
              },
              "rating_story": {
                "type": [
                  "number",
                  "null"
                ],
                "format": "double",
                "description": "Story / content sub-score when the storefront splits ratings.",
                "example": 4.3
              },
              "rating_count": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Count of star ratings (Audible `num_ratings`).",
                "example": 12840
              },
              "review_count": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Count of written reviews (Audible `num_reviews`).",
                "example": 1932
              },
              "reviews": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "One Audible customer review for the title detail panel.",
                  "required": [
                    "body"
                  ],
                  "properties": {
                    "id": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Stable identifier for this item.",
                      "example": "R3K2M9P1Q7X4Z"
                    },
                    "title": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Display title as shown on the storefront or library card.",
                      "example": "Still the best"
                    },
                    "body": {
                      "type": "string",
                      "description": "Full review text from the storefront.",
                      "example": "Guidall's narration carries the quiet of Winter; I listened twice."
                    },
                    "author_name": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Display name of the review author on the storefront.",
                      "example": "Dana"
                    },
                    "overall_rating": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Overall star rating for this review when present.",
                      "example": 5
                    },
                    "performance_rating": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Narration sub-rating for this review when present.",
                      "example": 5
                    },
                    "story_rating": {
                      "type": [
                        "integer",
                        "null"
                      ],
                      "format": "int64",
                      "description": "Story sub-rating for this review when present.",
                      "example": 4
                    },
                    "submitted_at": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "When the review was submitted (storefront timestamp string).",
                      "example": "2026-02-11"
                    }
                  }
                },
                "description": "Deprecated: reviews load via `/api/discover/title-reviews`. Kept empty\nfor older clients; prefer the paginated reviews endpoint."
              }
            }
          },
          {
            "type": "null"
          }
        ]
      },
      "description": "One optional metadata payload per query; enrichment errors become `None`."
    },
    "incomplete": {
      "type": "array",
      "items": {
        "type": "boolean"
      },
      "description": "Per query, in order: `true` when its result is not a final answer\n(the query failed or ran past the batch deadline, so its `null` is\nno answer, or a metadata provider or store failed or timed out while\nit resolved, so it may be missing details), so the client shows it\nbut does not keep it and may ask again later.",
      "example": [
        false,
        true
      ]
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: queries: invalid type: integer `1`, expected a sequence at line 1 column 12
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/title-reviews`

Fetches Audnexus reviews for an ASIN; rejects an empty ASIN with 400.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TitleReviewsQuery`](schemas.md#titlereviewsquery)

- `asin` *string*, **required** — Audible / Amazon ASIN when this edition is sold on Audible.
- `region` *string* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `page` *integer (int32)* — 1-based page index. At least 0.
- `page_size` *integer (int32)* — Page size (clamped server-side to 1..=20). At least 0.
- `sort_by` *string* — `MostHelpful` (default) or `MostRecent`.

### Responses

- `200` — A page of reviews. Body: [`TitleReviewsPage`](schemas.md#titlereviewspage) (`application/json`)
  - `asin` *string*, **required** — Audible / Amazon ASIN when this edition is sold on Audible.
  - `page` *integer (int32)*, **required** — 1-based page index for this reviews / list request. At least 0.
  - `page_size` *integer (int32)*, **required** — Maximum number of items returned in this page. At least 0.
  - `has_more` *boolean*, **required** — When true, another page is available by incrementing [`Self::page`].
  - `sort_by` *string*, **required** — Remote sort key for reviews (`MostHelpful` or `MostRecent`, as applied).
  - `reviews` *array of [`TitleReview`](schemas.md#titlereview)*, **required** — Review rows on this page.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/title-reviews' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"asin": "B002V0QK4C"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/title-reviews' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"asin": "B002V0QK4C"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/title-reviews",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"asin": "B002V0QK4C"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/title-reviews", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"asin": "B002V0QK4C"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/title-reviews")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"asin": "B002V0QK4C"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: A page of reviews.

```json
{
  "asin": "B002V0QK4C",
  "page": 1,
  "page_size": 10,
  "has_more": true,
  "sort_by": "MostHelpful",
  "reviews": [
    {
      "id": "R3K2M9P1Q7X4Z",
      "title": "Still the best",
      "body": "Guidall's narration carries the quiet of Winter; I listened twice.",
      "author_name": "Dana",
      "overall_rating": 5,
      "performance_rating": 5,
      "story_rating": 4,
      "submitted_at": "2026-02-11"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "One page of title reviews for infinite scroll.",
  "required": [
    "asin",
    "page",
    "page_size",
    "has_more",
    "sort_by",
    "reviews"
  ],
  "properties": {
    "asin": {
      "type": "string",
      "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
      "example": "B002V0QK4C"
    },
    "page": {
      "type": "integer",
      "format": "int32",
      "description": "1-based page index for this reviews / list request.",
      "example": 1,
      "minimum": 0
    },
    "page_size": {
      "type": "integer",
      "format": "int32",
      "description": "Maximum number of items returned in this page.",
      "example": 10,
      "minimum": 0
    },
    "has_more": {
      "type": "boolean",
      "description": "When true, another page is available by incrementing [`Self::page`].",
      "example": true
    },
    "sort_by": {
      "type": "string",
      "description": "Remote sort key for reviews (`MostHelpful` or `MostRecent`, as applied).",
      "example": "MostHelpful"
    },
    "reviews": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One Audible customer review for the title detail panel.",
        "required": [
          "body"
        ],
        "properties": {
          "id": {
            "type": [
              "string",
              "null"
            ],
            "description": "Stable identifier for this item.",
            "example": "R3K2M9P1Q7X4Z"
          },
          "title": {
            "type": [
              "string",
              "null"
            ],
            "description": "Display title as shown on the storefront or library card.",
            "example": "Still the best"
          },
          "body": {
            "type": "string",
            "description": "Full review text from the storefront.",
            "example": "Guidall's narration carries the quiet of Winter; I listened twice."
          },
          "author_name": {
            "type": [
              "string",
              "null"
            ],
            "description": "Display name of the review author on the storefront.",
            "example": "Dana"
          },
          "overall_rating": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Overall star rating for this review when present.",
            "example": 5
          },
          "performance_rating": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Narration sub-rating for this review when present.",
            "example": 5
          },
          "story_rating": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Story sub-rating for this review when present.",
            "example": 4
          },
          "submitted_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "When the review was submitted (storefront timestamp string).",
            "example": "2026-02-11"
          }
        }
      },
      "description": "Review rows on this page."
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `asin` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/works/{work_id}/reviews`

Reads what the library's other patrons wrote about a book.

Only written reviews are shared, with the stars their writers gave; a
rating with no text, shelves, dates and tags stay private. The caller's
own review is in `GET /api/library/works/{id}` instead. Nobody's review
is listed while the library shows none (`enabled`) or the caller hides
theirs (`sharing`), and a patron who hides theirs is in nobody's list:
see `GET /api/sharing`. A work outside the caller's scope reads as one
nobody reviewed.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `work_id` (path) *string*, **required** — The work's id, as a card or a Library row gives it.
- `page` (query) *integer* — 1-based page; the first when left out.
- `page_size` (query) *integer* — Reviews per page, at most 50; 10 when left out.

### Responses

- `200` — A page of reviews and the totals of all of them. Body: [`PatronReviewsJson`](schemas.md#patronreviewsjson) (`application/json`)
  - `enabled` *boolean*, **required** — Whether the library shows patrons each other's reviews; when false, nobody's are listed.
  - `sharing` *boolean*, **required** — Whether the caller shows the others theirs; when false, nobody's are listed. True for the operator, who has none.
  - `reviews` *array of [`PatronReviewJson`](schemas.md#patronreviewjson)*, **required** — This page's reviews, the newest first.
  - `total` *integer*, **required** — All of the book's patron reviews but the caller's own. At least 0.
  - `rating` *[`PatronRatingJson`](schemas.md#patronratingjson)*, **required** — The stars of all of them.
  - `page` *integer*, **required** — The 1-based page this is. At least 0.
  - `has_more` *boolean*, **required** — Whether a further page has more.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/works/<work_id>/reviews' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/works/<work_id>/reviews' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/works/<work_id>/reviews",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/works/<work_id>/reviews", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/works/<work_id>/reviews")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: A page of reviews and the totals of all of them.

```json
{
  "enabled": true,
  "sharing": true,
  "reviews": [
    {
      "author": {
        "user_id": 7,
        "identity_id": 7,
        "display_name": "Dana Reader",
        "login_name": "dana",
        "operator": false,
        "has_avatar": true,
        "avatar_source": "upload",
        "gravatar_hash": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5",
        "picture_url": "https://accounts.example.com/u/dana/picture.png",
        "picture_path": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
      },
      "title": "A quiet masterpiece",
      "text": "The narration carries every chapter.",
      "rating_overall": 4.5,
      "rating_performance": 4.0,
      "rating_story": 5.0,
      "written_at": "2026-02-03T10:15:00Z"
    }
  ],
  "total": 3,
  "rating": {
    "overall": 4.5,
    "performance": 4.0,
    "story": 5.0,
    "rating_count": 3,
    "performance_count": 3,
    "story_count": 4
  },
  "page": 1,
  "has_more": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "`GET /api/works/{work_id}/reviews` answer.",
  "required": [
    "enabled",
    "sharing",
    "reviews",
    "total",
    "rating",
    "page",
    "has_more"
  ],
  "properties": {
    "enabled": {
      "type": "boolean",
      "description": "Whether the library shows patrons each other's reviews; when false,\nnobody's are listed.",
      "example": true
    },
    "sharing": {
      "type": "boolean",
      "description": "Whether the caller shows the others theirs; when false, nobody's are\nlisted. True for the operator, who has none.",
      "example": true
    },
    "reviews": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One patron's review, as other patrons read it.",
        "required": [
          "author",
          "text",
          "written_at"
        ],
        "properties": {
          "author": {
            "type": "object",
            "description": "Who wrote it: a display name, when they set one, and a picture.",
            "properties": {
              "user_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "First-party `users.id` when the portal identity is linked.",
                "example": 7
              },
              "identity_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                "example": 7
              },
              "display_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display name, identity label, or `\"Operator\"`.",
                "example": "Dana Reader"
              },
              "login_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Local login name when the first-party user has one.",
                "example": "dana"
              },
              "operator": {
                "type": "boolean",
                "description": "True when the wish came from the operator token (no portal user).",
                "example": false
              },
              "has_avatar": {
                "type": "boolean",
                "description": "True when an uploaded avatar file exists (filled by the daemon).",
                "example": true
              },
              "avatar_source": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Explicit picture choice when the user has set one.",
                "example": "upload"
              },
              "gravatar_hash": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "SHA-256 hex of the contact email for Gravatar.",
                "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
              },
              "picture_url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "HTTPS picture from the wishing identity, when any.",
                "example": "https://accounts.example.com/u/dana/picture.png"
              },
              "picture_path": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
              }
            }
          },
          "title": {
            "type": [
              "string",
              "null"
            ],
            "description": "Its headline.",
            "example": "A quiet masterpiece"
          },
          "text": {
            "type": "string",
            "description": "Its text, plain.",
            "example": "The narration carries every chapter."
          },
          "rating_overall": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "The writer's overall rating, 0.5 to 5.",
            "example": 4.5
          },
          "rating_performance": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "The writer's narration rating, 0.5 to 5.",
            "example": 4.0
          },
          "rating_story": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "The writer's story rating, 0.5 to 5.",
            "example": 5.0
          },
          "written_at": {
            "type": "string",
            "description": "When the text last changed (RFC 3339).",
            "example": "2026-02-03T10:15:00Z"
          }
        }
      },
      "description": "This page's reviews, the newest first."
    },
    "total": {
      "type": "integer",
      "description": "All of the book's patron reviews but the caller's own.",
      "example": 3,
      "minimum": 0
    },
    "rating": {
      "type": "object",
      "description": "The stars of all of them.",
      "required": [
        "rating_count",
        "performance_count",
        "story_count"
      ],
      "properties": {
        "overall": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Mean overall rating, absent when fewer than three writers gave one.",
          "example": 4.5
        },
        "performance": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Mean narration rating, absent when fewer than three writers gave one.",
          "example": 4.0
        },
        "story": {
          "type": [
            "number",
            "null"
          ],
          "format": "double",
          "description": "Mean story rating, absent when fewer than three writers gave one.",
          "example": 5.0
        },
        "rating_count": {
          "type": "integer",
          "description": "How many writers `overall` averages; 0 while it is absent.",
          "example": 3,
          "minimum": 0
        },
        "performance_count": {
          "type": "integer",
          "description": "How many writers `performance` averages; 0 while it is absent.",
          "example": 3,
          "minimum": 0
        },
        "story_count": {
          "type": "integer",
          "description": "How many writers `story` averages; 0 while it is absent.",
          "example": 4,
          "minimum": 0
        }
      }
    },
    "page": {
      "type": "integer",
      "description": "The 1-based page this is.",
      "example": 1,
      "minimum": 0
    },
    "has_more": {
      "type": "boolean",
      "description": "Whether a further page has more.",
      "example": false
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/covers/{token}/{size}`

Serves one size of a cover the API linked to.

The path comes from a `cover_path` field in a Discover or catalog
response; append `/128`, `/240`, `/360`, `/540`, `/720`, `/1080` or
`/full`, the smallest that covers the pixels it is drawn on. The first request fetches the
image through the `media_download` plugin and re-encodes it in the confined media
worker; the first request for another size makes that one from the cached
image, and later ones are served from the node's cover cache. Responses are
immutable, since a path always names the same image, and carry an `ETag`
so a client revalidating anyway gets `304 Not Modified`.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `token` (path) *string*, **required** — Signed cover token from a `cover_path` field.
- `size` (path) *string*, **required** — Longest side in pixels: `128`, `240`, `360`, `540`, `720`, `1080` or `full`. A cover is never enlarged.

### Responses

- `200` — The cover as a JPEG. Body: binary (`image/jpeg`)
- `304` — `If-None-Match` names the current `ETag`; no body. No body.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The token was not issued by this node, the size is unknown, or the image host says the image does not exist. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `502` — The image could not be downloaded or is not a supported image. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `503` — This node cannot fetch or process covers right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/covers/<token>/<size>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/covers/<token>/<size>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/covers/<token>/<size>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/covers/<token>/<size>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/covers/<token>/<size>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The cover as a JPEG. The body is binary (`image/jpeg`).

Schema:

A `image/jpeg` body: binary bytes.

Status `304`: `If-None-Match` names the current `ETag`; no body. No body.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The token was not issued by this node, the size is unknown, or the image host says the image does not exist.

```json
{
  "error": "not_found",
  "message": "That page or resource was not found.",
  "status": 404
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `502`: The image could not be downloaded or is not a supported image.

```json
{
  "error": "bad_gateway",
  "message": "An upstream service failed.",
  "status": 502
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `503`: This node cannot fetch or process covers right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/images/{token}`

Serves a signed image that is not a cover as a 128 px JPEG.

The path comes from a `picture_path` or `logo` field: a sign-in
provider's profile picture or a plugin's remote logo. It is fetched and
processed like a cover, but answers with an hour-long browser cache
header instead of `immutable`, because the remote image can change at the
same address. Once upstream's freshness lifetime (one hour to seven
days) runs out, Bookclerk serves its cached copy while it checks with the
image host in the background.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `token` (path) *string*, **required** — Signed token from a `picture_path` or `logo` field.

### Responses

- `200` — The image as a JPEG. Body: binary (`image/jpeg`)
- `304` — `If-None-Match` names the current `ETag`; no body. No body.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The token was not issued by this node, or the image host says the image does not exist. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `502` — The image could not be downloaded or is not a supported image. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `503` — This node cannot fetch or process images right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/images/<token>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/images/<token>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/images/<token>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/images/<token>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/images/<token>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The image as a JPEG. The body is binary (`image/jpeg`).

Schema:

A `image/jpeg` body: binary bytes.

Status `304`: `If-None-Match` names the current `ETag`; no body. No body.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The token was not issued by this node, or the image host says the image does not exist.

```json
{
  "error": "not_found",
  "message": "That page or resource was not found.",
  "status": 404
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `502`: The image could not be downloaded or is not a supported image.

```json
{
  "error": "bad_gateway",
  "message": "An upstream service failed.",
  "status": 502
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `503`: This node cannot fetch or process images right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/stores/{id}/icon`

Serves a storefront's or integration's icon as a 128 px JPEG through the
cover service.

The icon is the one the plugin names for its sign-in button. A plugin
that is not deployed on this node, or names no icon, is a 404.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — Storefront or integration id (`audible`, `libro`, `audiobookshelf`, …).

### Responses

- `200` — The icon as a JPEG. Body: binary (`image/jpeg`)
- `304` — `If-None-Match` names the current `ETag`; no body. No body.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No deployed storefront or integration has this id, it names no icon, or the image host says the icon does not exist. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `502` — The icon could not be downloaded or is not a supported image. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `503` — This node cannot fetch or process images right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/stores/<id>/icon' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stores/<id>/icon' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/stores/<id>/icon",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stores/<id>/icon", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/stores/<id>/icon")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The icon as a JPEG. The body is binary (`image/jpeg`).

Schema:

A `image/jpeg` body: binary bytes.

Status `304`: `If-None-Match` names the current `ETag`; no body. No body.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No deployed storefront or integration has this id, it names no icon, or the image host says the icon does not exist.

```json
{
  "error": "not_found",
  "message": "That page or resource was not found.",
  "status": 404
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `502`: The icon could not be downloaded or is not a supported image.

```json
{
  "error": "bad_gateway",
  "message": "An upstream service failed.",
  "status": 502
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `503`: This node cannot fetch or process images right now. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/taste/radar`

Places one book on the caller's taste radar.

The axes are the caller's taste profile: their books and open wishes,
grouped by meaning as the library's embedding model reads them. Each
axis says how well the book fits it and names the nearest of its
works the caller may see. A book scores the same here as on the
caller's shelves for one `profile_revision`.
Send `work_id` for a library work, or what is known of a store title.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`RadarRequest`](schemas.md#radarrequest)

- `work_id` *string or null* — The library work to place. When set, the other fields are read as the store title they describe only when its text fields take at most 16,384 bytes together, and then: to measure the book while the work has no vector yet, while the library knows it by its title alone and they name a genre, a series or a synopsis, or when the caller may not see it and their taste holds no wish for it; and `genres` to pick spokes while neither the work nor a wish for it has genres. Otherwise the work waits for its own vector, or is refused.
- `title` *string or null* — Display title of a store title; required without `work_id`.
- `authors` *string or null* — Its authors, as one comma-separated line.
- `series` *string or null* — Its series names, as one comma-separated line.
- `genres` *string or null* — Its genres or categories, as one line.
- `description` *string or null* — Its synopsis, embedded in pieces of whole sentences of up to 1,600 characters, at most 16 pieces; the text fields take at most 16,384 bytes together.

### Responses

- `200` — The radar, or why it has no axes. Body: [`TasteRadar`](schemas.md#tasteradar) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` places the book; otherwise why it is empty.
  - `profile_revision` *string or null* — The revision of the caller's taste profile the book was measured against. A book's scores are the same wherever they are shown while this stays, for the same request: a work known by its title alone may be measured by the listing text sent with it, so its id sent alone can score otherwise. Absent unless `state` is `ready`.
  - `axes` *array of [`RadarAxis`](schemas.md#radaraxis)*, **required** — One to six spokes, each one interest or one of the book's genres. Four show the parts that weigh most in the caller's taste (`picked` `taste`): its broad groups shared out by weight, each group's spokes its interests that carry the book's genres first, then its heaviest. Then what the book is that those leave out (`picked` `book`): the interest it ranks by, interests that carry its genres wherever the book sits on them; up to two of its genres no spoke drawn stands for (`picked` `genre`); then interests where its `position` is above 0. An interest named after one work is a spoke only while the caller finished or rated that work, or when it is the one the book ranks by (`ranked_by` always names a spoke). Spokes of one broad group sit together, the heaviest group's first, genre spokes last. Empty unless `state` is `ready`.
  - `ranked_by` *string or null* — The id of the axis the book ranks by on the caller's shelves: the one of the largest `contribution`, which need not be the one of the largest `score`. Absent when the book fits no axis.
- `400` — Neither a work nor a title was sent, or the title's fields are too long. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller has no portal identity, or their session ended. Body: string (`text/plain`)
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such work. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The embedding model did not answer in time. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/radar' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/radar' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/taste/radar",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/radar", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/taste/radar")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The radar, or why it has no axes.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "interest": "ax_3f9c1d2e4a",
      "interest_name": "Cosy mysteries",
      "interests": 1,
      "name": "Science Fiction",
      "score": 0.72,
      "position": -0.35,
      "importance_factor": 1.0,
      "contribution": 0.61,
      "strength": 0.82,
      "share": 0.71,
      "book_share": 0.9,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "examples": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "held": true,
          "evidence": []
        }
      ],
      "picked": "taste"
    }
  ],
  "ranked_by": "ax_3f9c1d2e4a"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `POST /api/discover/taste/radar`.",
  "required": [
    "state",
    "axes"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` places the book; otherwise why it is empty.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the caller's taste profile the book was measured\nagainst. A book's scores are the same wherever they are shown\nwhile this stays, for the same request: a work known by its title\nalone may be measured by the listing text sent with it, so its id\nsent alone can score otherwise. Absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One spoke of a radar, with the book placed on it: one of the caller's\nfine interests, or one of the book's genres no spoke drawn stands\nfor (`picked` `genre`).",
        "required": [
          "id",
          "interest",
          "interest_name",
          "interests",
          "name",
          "score",
          "position",
          "importance_factor",
          "contribution",
          "strength",
          "share",
          "book_share",
          "confidence",
          "books",
          "provenance",
          "examples",
          "picked"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the spoke: the interest's `ax_` id, stable across\nrevisions of the caller's profile while the interest keeps it, or\nfor a genre spoke `genre:` and the genre's path in lower case.",
            "example": "ax_3f9c1d2e4a"
          },
          "interest": {
            "type": "string",
            "description": "The same as `id`: the fine interest whose numbers are given.",
            "example": "ax_3f9c1d2e4a"
          },
          "interest_name": {
            "type": "string",
            "description": "What that interest is called, as My Taste names it: the same as\n`name`.",
            "example": "Cosy mysteries"
          },
          "interests": {
            "type": "integer",
            "description": "How many fine interests the spoke is: 1, or 0 for a genre spoke.",
            "example": 1,
            "minimum": 0
          },
          "name": {
            "type": "string",
            "description": "What the axis's works have in common and the caller's other works\nlack: a genre, a series, a phrase their descriptions share, or\n\"Like\" and the title of the work at its middle, or the name the\ncaller gave the axis on their My Taste page. A caller who may not\nsee the work it is named after gets a name that does not carry its\ntitle.",
            "example": "Science Fiction"
          },
          "score": {
            "type": "number",
            "format": "float",
            "description": "How well the book fits the axis, 0 to 1: 0 is no closer than\nbooks that have nothing to do with it, 1 as close as the axis's\nown works sit to each other. A low score says little similarity\nwas found, not that the caller would dislike the book.",
            "example": 0.72
          },
          "position": {
            "type": "number",
            "format": "float",
            "description": "Where the book sits on the axis's scale before `score` clamps it\nto 0 to 1: 0 where a fit starts, 1 as close as the axis's own\nworks, below 0 the further the book's closeness falls below where\na fit starts. What the radar draws the book's shape with, so\na book that fits one axis still shows which of the others it leans\ntowards; nothing is ranked by it. On a spoke it is lifted by half\nthe share of the interest's weight that carries the book's genres,\nso a book filed with the interest's works moves out along it even\nwhere its text reads unlike them. 1 on a genre spoke.",
            "example": -0.35
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "What the caller asked of the axis, as the factor a ranking applies:\n0.5 for less, 1 for usual, 1.5 for more.",
            "example": 1.0
          },
          "contribution": {
            "type": "number",
            "format": "float",
            "description": "What the axis adds to the book's place on the caller's shelves:\n`score` times the axis's pull (half, and half of its strength)\ntimes `importance_factor`, so from 0 to 1.5. A ranking takes the\nlargest over the axes (`ranked_by`); `score` alone is the raw fit.",
            "example": 0.61
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. A property\nof the caller's taste, not of the book: a book that fits an axis\nin full need not reach its strength, and the two together are no\nmeasure of a match.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the spoke carries: the square root\nof the interest's part of the taste over the heaviest interest's,\nso the heaviest interest is 1. Each of the caller's works counts in\nfull in the interest it belongs to and is lent a little to the\nothers that carry its genres, and an interest's\npart is the sum of those shares by the works' weights. It grows\nwith the spoke's books, where `strength` is how much each weighs\non average; the radar draws and words the taste's shape from it. A\nproperty of the taste, not of the book, except on a genre spoke\n(`picked` `genre`): there it is the weight of the caller's works\nthat carry the genre, leaving out the book itself, so the book\nshown can change it; it may pass 1 where those works outweigh the\nheaviest interest.",
            "example": 0.71
          },
          "book_share": {
            "type": "number",
            "format": "float",
            "description": "How much of the book the spoke carries, on the same scale as\n`share` so the two compare directly: the book is shared out over\nthe caller's interests by how well it fits each (its position with\nthe genre lift, from 0 to 1, cubed) and over its genre spokes (1\neach), and its part here goes through the transform the taste's\ndoes (over the heaviest interest's part of the whole taste, square\nroot), then drawn with as much area as the taste's `share` over\nthe spokes drawn and times how near the book comes to the taste at\nall (its highest lifted position, 0 to 1), so a book unlike the\ntaste draws small. A book that is all of one interest reaches past a taste\nthat is partly of it; one that fits nothing is 0 on every spoke.\nAt most 1, the rim.",
            "example": 0.9
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8. Told to\nthe reader; it does not change the score.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis, over all of its\ninterests.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "examples": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One of the works on an axis.",
              "required": [
                "work_id",
                "title",
                "held",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its title proper: the display title without the subtitle its\ncover edition records (\"Path of Daggers\", not \"Path of Daggers:\nBook Eight of The Wheel of Time\").",
                  "example": "The Dispossessed"
                },
                "subtitle": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The subtitle taken off `title`, when the work's display title\ncarried its cover edition's subtitle.",
                  "example": "An Ambiguous Utopia"
                },
                "cover_path": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Same-origin path of the work's cover, when it has one: the\nlibrary's, or for a book it does not hold the wish's or a store's.",
                  "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
                },
                "held": {
                  "type": "boolean",
                  "description": "Whether the library holds the work where the caller may see it. A\nwish for a book the library does not have is not held; its page\n(`/books/{work_id}`) shows what the stores say of it.",
                  "example": true
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "The works of `interest` nearest the book asked about that the\ncaller may see, nearest first, without that book itself."
          },
          "picked": {
            "type": "string",
            "description": "Why the spoke is on this radar: `taste` for the parts that weigh\nmost in the caller's taste, on every book's radar; `book` for an\ninterest shown for this book that those do not show (the one it\nranks by, one carrying its genres even where it misses, or one it\nsits above 0 on); `genre` for a genre of the book's no spoke drawn\nstands for.",
            "enum": [
              "taste",
              "book",
              "genre"
            ]
          }
        }
      },
      "description": "One to six spokes, each one interest or one of the book's genres.\nFour show the parts that weigh most in the caller's taste\n(`picked` `taste`): its broad groups shared out by weight, each\ngroup's spokes its interests that carry the book's genres first,\nthen its heaviest. Then what the book is that those leave out\n(`picked` `book`): the interest it ranks by, interests that carry\nits genres wherever the book sits on them; up to two of its genres\nno spoke drawn stands for (`picked` `genre`); then interests where\nits `position` is above 0. An\ninterest named after one work is a spoke only while the caller\nfinished or rated that work, or when it is the one the book ranks\nby (`ranked_by` always names a spoke). Spokes of one broad group sit\ntogether, the heaviest group's first, genre spokes last. Empty\nunless `state` is `ready`."
    },
    "ranked_by": {
      "type": [
        "string",
        "null"
      ],
      "description": "The id of the axis the book ranks by on the caller's shelves: the\none of the largest `contribution`, which need not be the one of\nthe largest `score`. Absent when the book fits no axis.",
      "example": "ax_3f9c1d2e4a"
    }
  }
}
```

Status `400`: Neither a work nor a title was sent, or the title's fields are too long. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a radar needs a work_id or a title"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The caller has no portal identity, or their session ended.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such work.

```json
{
  "error": "work 0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: work_id: invalid type: integer `1`, expected a string at line 1 column 12
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The embedding model did not answer in time. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "the embedding model did not answer; try again shortly"
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/taste/matches`

Says how well each book of a list matches the caller's taste.

For the books a list shows without a `taste_match`: store results
never seen before have none until their text is embedded. The ones not
known yet are embedded here within a few seconds; `pending` says that
more will be known shortly. A book scores the same as on a shelf, on
its page and in the Library.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`MatchesRequest`](schemas.md#matchesrequest)

- `books` *array of [`RadarRequest`](schemas.md#radarrequest)*, **required** — At most 48 books, answered in this order. One that names neither a work nor a title, or whose text is too long for a radar, has no known match; the others are still answered.

### Responses

- `200` — Each book's match, in the order asked. Body: [`TasteMatches`](schemas.md#tastematches) (`application/json`)
  - `matches` *array of integer (int32) or null*, **required** — Each book's match with the caller's taste, 0 to 100, in the order asked; `null` where it is not known.
  - `pending` *boolean*, **required** — Whether some of the unknown ones are still being measured: ask again in a few seconds. `false` when the rest stay unknown.
- `400` — More than 48 books were sent. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller's session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The body is not a list of books. Body: string (`text/plain`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/matches' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"books": [{}]}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/matches' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"books": [{}]}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/taste/matches",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"books": [{}]},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/matches", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"books": [{}]}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/taste/matches")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"books": [{}]}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Each book's match, in the order asked.

```json
{
  "matches": [
    83,
    null,
    41
  ],
  "pending": false
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `POST /api/discover/taste/matches`.",
  "required": [
    "matches",
    "pending"
  ],
  "properties": {
    "matches": {
      "type": "array",
      "items": {
        "type": [
          "integer",
          "null"
        ],
        "format": "int32",
        "minimum": 0
      },
      "description": "Each book's match with the caller's taste, 0 to 100, in the order\nasked; `null` where it is not known.",
      "example": [
        83,
        null,
        41
      ]
    },
    "pending": {
      "type": "boolean",
      "description": "Whether some of the unknown ones are still being measured: ask\nagain in a few seconds. `false` when the rest stay unknown.",
      "example": false
    }
  }
}
```

Status `400`: More than 48 books were sent. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "at most 48 books are matched at once"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The caller's session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The body is not a list of books.

```text
Failed to deserialize the JSON body into the target type: missing field `books` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/discover/taste`

Shows the caller's taste: the axes of their taste profile with the
works that make each, how much each weighs, and their choices for
it.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The caller's taste, or why there is none to show. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/discover/taste",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/discover/taste")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste, or why there is none to show.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PATCH /api/discover/taste`

Sets whether the library's shelves may stand in for the caller's taste
while they have few books of their own. A change builds the taste
again.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TasteSettingsBody`](schemas.md#tastesettingsbody)

- `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.

### Responses

- `200` — The caller's taste after the change. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `400` — The body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body. Body: string (`text/plain`)
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"library_prior": "on"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"library_prior": "on"}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/discover/taste",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"library_prior": "on"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"library_prior": "on"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/discover/taste")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"library_prior": "on"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste after the change.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `400`: The body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body.

```text
Failed to deserialize the JSON body into the target type: library_prior: unknown variant `maybe`, expected `on` or `off` at line 1 column 25
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be read or written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PATCH /api/discover/taste/axes/{axis_id}`

Renames one axis of the caller's taste or sets how much it should
count. The axis must be on the caller's current profile. A name is
shown at once; how much an axis counts reaches the shelves at their
next ranking.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `axis_id` (path) *string*, **required** — The axis's id.

### Request body

`application/json`: [`AxisChoiceBody`](schemas.md#axischoicebody)

- `name` *string or null* — The caller's name for the axis, at most 60 characters; `null` gives back the profile's name.
- `importance` *[`TasteImportance`](schemas.md#tasteimportance) or null* — How much the axis should count.

### Responses

- `200` — The caller's taste after the change. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `400` — The name is empty, too long or holds control characters. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such axis on the caller's taste. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body. Body: string (`text/plain`)
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/axes/<axis_id>' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/axes/<axis_id>' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/discover/taste/axes/<axis_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/axes/<axis_id>", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/discover/taste/axes/<axis_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste after the change.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `400`: The name is empty, too long or holds control characters. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "an axis name has at most 60 characters"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such axis on the caller's taste.

```json
{
  "error": "no such axis on your taste"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body.

```text
Failed to deserialize the JSON body into the target type: importance: unknown variant `lots`, expected one of `less`, `usual`, `more` at line 1 column 21
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be read or written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/discover/taste/exclusions/{work_id}`

Leaves one work out of the caller's taste. The work must be on their
current profile and one they may see. The taste is built again
without it.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `work_id` (path) *string*, **required** — The work to leave out.

### Responses

- `200` — The caller's taste after the change. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `400` — The caller already leaves out as many works as a taste may. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such work on the caller's taste. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste after the change.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `400`: The caller already leaves out as many works as a taste may.

```json
{
  "error": "a taste leaves out at most 500 works"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such work on the caller's taste.

```json
{
  "error": "no such work on your taste"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read or written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/discover/taste/exclusions/{work_id}`

Takes a work the caller left out back into their taste. Taking back a
work that was not left out changes nothing.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `work_id` (path) *string*, **required** — The work to take back.

### Responses

- `200` — The caller's taste after the change. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The id is not a work id. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/discover/taste/exclusions/<work_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste after the change.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The id is not a work id.

```json
{
  "error": "no such work on your taste"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read or written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/discover/taste/choices`

Forgets every choice the caller made about their taste: names,
weights, works left out and the library setting. The taste is built
again when that changes what it is built from.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The caller's taste after the reset. Body: [`MyTaste`](schemas.md#mytaste) (`application/json`)
  - `state` *[`RadarState`](schemas.md#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
  - `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
  - `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
  - `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
  - `library_prior` *[`LibraryPrior`](schemas.md#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
  - `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
  - `axes` *array of [`MyTasteAxis`](schemas.md#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
  - `groups` *array of [`MyTasteGroup`](schemas.md#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
  - `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
  - `excluded` *array of [`TasteWork`](schemas.md#tastework)*, **required** — The works the caller left out, by title.
- `401` — The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body). Body: string (`text/plain`); [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/taste/choices' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/taste/choices' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/discover/taste/choices",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/taste/choices", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/discover/taste/choices")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's taste after the reset.

```json
{
  "state": "ready",
  "profile_revision": "9f2c4e6a8b0d1f35",
  "built_at": "2026-11-29T02:40:00Z",
  "up_to_date": true,
  "library_prior": "on",
  "uses_library": false,
  "axes": [
    {
      "id": "ax_3f9c1d2e4a",
      "name": "Cosy mysteries",
      "profile_name": "Mystery",
      "renamed": false,
      "importance": "less",
      "importance_factor": 1.5,
      "pull": 1.35,
      "strength": 0.82,
      "share": 0.71,
      "confidence": 0.8,
      "books": 9,
      "provenance": "own",
      "new": false,
      "works": [
        {
          "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
          "title": "The Dispossessed",
          "evidence": []
        }
      ]
    }
  ],
  "groups": [
    {
      "id": "gr_8a1f0c2d3e",
      "name": "Fantasy",
      "axes": [
        "ax_3f9c1d2e4a",
        "ax_7b2e9f0c1d"
      ],
      "share": 0.71
    }
  ],
  "unplaced": 2,
  "excluded": [
    {
      "work_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "title": "The Dispossessed",
      "evidence": [
        "finished"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of the My Taste routes.",
  "required": [
    "state",
    "up_to_date",
    "library_prior",
    "uses_library",
    "axes",
    "groups",
    "unplaced",
    "excluded"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "`ready` when `axes` holds the caller's taste; otherwise why it is\nempty. Never `embedding` for a work: the page asks about no book.",
      "enum": [
        "ready",
        "no_model",
        "embedding",
        "no_taste",
        "rebuilding"
      ]
    },
    "profile_revision": {
      "type": [
        "string",
        "null"
      ],
      "description": "The revision of the profile shown; absent unless `state` is `ready`.",
      "example": "9f2c4e6a8b0d1f35"
    },
    "built_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the taste shown was built (RFC 3339); absent with no taste.",
      "example": "2026-11-29T02:40:00Z"
    },
    "up_to_date": {
      "type": "boolean",
      "description": "`false` while a change to what the taste is built from (a work\nleft out or taken back, the library setting, a reset) is newer\nthan the taste shown: the next fetch builds it again.",
      "example": true
    },
    "library_prior": {
      "type": "string",
      "description": "Whether the library's shelves may stand in while the caller has\nfew books of their own.",
      "enum": [
        "on",
        "off"
      ]
    },
    "uses_library": {
      "type": "boolean",
      "description": "Whether any of the taste shown comes from the library's shelves\nrather than the caller's own books and wishes.",
      "example": false
    },
    "axes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One axis of the caller's taste, with their choices for it.",
        "required": [
          "id",
          "name",
          "profile_name",
          "renamed",
          "importance",
          "importance_factor",
          "pull",
          "strength",
          "share",
          "confidence",
          "books",
          "provenance",
          "new",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the axis, across revisions of the profile while the\nwork at its middle stays. Choices are kept by this id.",
            "example": "ax_3f9c1d2e4a"
          },
          "name": {
            "type": "string",
            "description": "What the axis is called: the caller's name for it when they gave\none, otherwise [`Self::profile_name`].",
            "example": "Cosy mysteries"
          },
          "profile_name": {
            "type": "string",
            "description": "What the profile calls the axis. A caller who may not see the work\nit is named after gets a name that does not carry its title.",
            "example": "Mystery"
          },
          "renamed": {
            "type": "boolean",
            "description": "Whether [`Self::name`] is the caller's own.",
            "example": false
          },
          "importance": {
            "type": "string",
            "description": "How much the caller wants the axis to count.",
            "enum": [
              "less",
              "usual",
              "more"
            ]
          },
          "importance_factor": {
            "type": "number",
            "format": "float",
            "description": "[`Self::importance`] as the factor a ranking applies: 0.5 for\nless, 1 for usual, 1.5 for more.",
            "example": 1.5
          },
          "pull": {
            "type": "number",
            "format": "float",
            "description": "What a ranking multiplies a book's fit on this axis by: half, and\nhalf of [`Self::strength`], times [`Self::importance_factor`], so\nfrom above 0.25 to 1.5. A book ranks by the axis where its fit\ntimes this is largest.",
            "example": 1.35
          },
          "strength": {
            "type": "number",
            "format": "float",
            "description": "How much the axis weighs in the caller's taste when shelves are\nranked, 0 to 1: 1 for the axis whose works weigh most. It says how\nstrong the interest is, not how well any book fits it.",
            "example": 0.82
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the axis carries, 0 to 1: 1 for the\nheaviest axis, and for the others the square root of their weight\n(all their works' weights together) over its. It grows with the\naxis's books, where [`Self::strength`] is how much each weighs on\naverage; the page's weight bar shows it.",
            "example": 0.71
          },
          "confidence": {
            "type": "number",
            "format": "float",
            "description": "How far the axis can be trusted as a lasting interest, 0 to below\n1: two equally weighted works give 0.5 and eight give 0.8.",
            "example": 0.8
          },
          "books": {
            "type": "integer",
            "description": "How many books and wishes make the axis.",
            "example": 9,
            "minimum": 0
          },
          "provenance": {
            "type": "string",
            "description": "Whose works make the axis.",
            "enum": [
              "own",
              "library",
              "mixed"
            ]
          },
          "new": {
            "type": "boolean",
            "description": "Whether the axis is a new interest: all of its works first showed\nup among the caller's newest, and the profile built before did not\nalready hold most of them. The page marks it \"new\" until newer\nworks push it back.",
            "example": false
          },
          "works": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One work on the page.",
              "required": [
                "work_id",
                "title",
                "evidence"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The work.",
                  "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                },
                "title": {
                  "type": "string",
                  "description": "Its display title.",
                  "example": "The Dispossessed"
                },
                "evidence": {
                  "type": "array",
                  "items": {
                    "type": "string",
                    "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
                    "enum": [
                      "finished",
                      "rated",
                      "listened",
                      "held",
                      "wished",
                      "household"
                    ]
                  },
                  "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
                }
              }
            },
            "description": "Up to 24 of its works the caller may see, heaviest first."
          }
        }
      },
      "description": "The axes, the one that weighs most first: the caller's fine\ninterests, each of which a ranking reads."
    },
    "groups": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One broad group of the caller's interests: what the taste radar draws\nas one axis.",
        "required": [
          "id",
          "name",
          "axes",
          "share"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "What identifies the group: the radar's axis id for it.",
            "example": "gr_8a1f0c2d3e"
          },
          "name": {
            "type": "string",
            "description": "What the profile calls the group. A caller who may not see the\nwork it is named after gets a name that does not carry its title.",
            "example": "Fantasy"
          },
          "axes": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The ids of its interests in [`MyTaste::axes`], heaviest first.",
            "example": [
              "ax_3f9c1d2e4a",
              "ax_7b2e9f0c1d"
            ]
          },
          "share": {
            "type": "number",
            "format": "float",
            "description": "How much of the caller's taste the group carries, 0 to 1, as the\nradar says it: 1 for the heaviest group, and for the others the\nsquare root of their weight over its.",
            "example": 0.71
          }
        }
      },
      "description": "The broad groups the axes are joined into, the heaviest first, as\nthe taste radar draws them. A taste of no more axes than a radar\ndraws has each axis a group of its own."
    },
    "unplaced": {
      "type": "integer",
      "description": "How many of the caller's works are on no axis yet: they show no\nleaning so far.",
      "example": 2,
      "minimum": 0
    },
    "excluded": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work on the page.",
        "required": [
          "work_id",
          "title",
          "evidence"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "title": {
            "type": "string",
            "description": "Its display title.",
            "example": "The Dispossessed"
          },
          "evidence": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work on a taste is evidence of. Kept on every member so a\nreader can tell a book someone finished from one that only sits in the\nhousehold's library.",
              "enum": [
                "finished",
                "rated",
                "listened",
                "held",
                "wished",
                "household"
              ]
            },
            "description": "Why the work is part of the caller's taste. `household` alone\nmarks a work that is the library's and not the caller's own."
          }
        }
      },
      "description": "The works the caller left out, by title."
    }
  }
}
```

Status `401`: The caller has no portal identity (plain text), or their session ended since the request was admitted (the standard error body).

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be read or written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/series/{id}`

Reads a series page: every entry the caller may see in reading order,
held ones from the Library and the rest as store cards, in one kind of
recording at a time.

A series that exists narrated and dramatised (or abridged, or in
another language) lists each as a track; the page shows the one
`track` names, or the one the library holds most of. Held, cards,
prices and wishes all count that kind of recording only.

Reads stored data only. When the series' store text is missing or more
than a week old, a catalog fill is queued and `store.filling` is true;
read the page again when the caller's jobs change.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — The series' id, as a card, a title or a browse list gives it; an id a merge retired reads the series it merged into.
- `track` (query) *string* — The `key` of one of the page's `tracks`; absent, unknown or blank opens the track the library holds most of.

### Responses

- `200` — The series page. Body: [`SeriesPageJson`](schemas.md#seriespagejson) (`application/json`)
  - `id` *string*, **required** — The series' id: the one asked for, or the one it merged into.
  - `name` *string*, **required** — Display name.
  - `authors` *array of [`EntityLinkJson`](schemas.md#entitylinkjson)*, **required** — The series' authors, most books first.
  - `narrators` *array of [`EntityLinkJson`](schemas.md#entitylinkjson)*, **required** — Who reads its books, most books first, at most 24.
  - `store` *[`StoreTextJson`](schemas.md#storetextjson)*, **required** — What a store says about the series.
  - `tracks` *array of [`SeriesTrackJson`](schemas.md#seriestrackjson)*, **required** — The kinds of recording the series exists in (narrated, dramatised, abridged, another language), by key; one per tab.
  - `track` *string or null* — The `key` of the track `entries` show; absent when the series has no recordings to split.
  - `entries` *array of [`SeriesEntryJson`](schemas.md#seriesentryjson)*, **required** — The entries the caller may see in the shown track, in reading order. An entry with no recording of that kind is left out.
  - `held` *integer*, **required** — How many of `books` the library holds (in the shown track). At least 0.
  - `books` *integer*, **required** — How many books the series has in the shown track, of those the caller may see. Two entries can be one book, so it can be less than `entries` lists. A box set is none, unless the series is sold only in box sets; the books only a held one contains count. A book that is not out yet is none until the library holds it. The library's statistics count the same way. At least 0.
  - `missing` *[`MissingPrice`](schemas.md#missingprice) or null* — What the `books` the library lacks cost together, from each one's cheapest store; absent when none has a price, or for a caller who may not see prices. An entry for a book that a held box set contains is not in it.
  - `follow` *[`Follow`](schemas.md#follow) or null* — The caller's follow of the series (and the track it keeps wishing in); absent when they do not follow it.
  - `taste_match` *[`MatchPercent`](schemas.md#matchpercent) or null* — How well the series' books go with the caller's taste together, 0 to 100: the average of the matches known among `entries`; absent when fewer than two are.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such series, or the caller's scope hides it. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/series/<id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/series/<id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/series/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/series/<id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/series/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The series page.

```json
{
  "id": "ser_923b1b33f6d5e7adca185a308b05436c",
  "name": "The Expanse",
  "authors": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse"
    }
  ],
  "narrators": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse"
    }
  ],
  "store": {
    "description": "Humanity has colonized the solar system.",
    "image_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
    "page_url": "https://www.audible.com/series/B0123",
    "source": "audible",
    "book_count": 9,
    "filling": false
  },
  "tracks": [
    {
      "key": "dramatisation:full:en",
      "recording": {
        "kind": "narration",
        "abridged": false,
        "language": "en"
      },
      "entries": 9,
      "held": 4
    }
  ],
  "track": "narration:full:en",
  "entries": [
    {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "position": "2",
      "held": {
        "id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
        "kind": "book",
        "title": "The Left Hand of Darkness",
        "authors": "Ursula K. Le Guin",
        "series": "Hainish Cycle",
        "series_position": "4",
        "cover_edition_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
        "cover_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
        "formats": [],
        "held_formats": [],
        "acquire_status": "not_acquired",
        "edition_count": 2,
        "holding_count": 3,
        "added_at": "2026-11-14T09:30:00.000000Z",
        "length_minutes": 1212,
        "purchased_at": "2024-03-02T18:04:11Z",
        "acquirable_editions": 1,
        "narrators": [
          "George Guidall"
        ],
        "stores": [
          "audible"
        ],
        "listening": {
          "is_finished": false,
          "is_started": true
        },
        "taste_match": 83
      },
      "card": {
        "work_id": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c",
        "title": "The Left Hand of Darkness",
        "authors": "Ursula K. Le Guin",
        "narrators": "George Guidall",
        "series": "Hainish Cycle",
        "series_index": "4",
        "asin": "B002V0QK4C",
        "isbn": "9780441478125",
        "score": 120.87,
        "reasons": [
          "wishlisted by 3 people",
          "matches liked author (Ursula K. Le Guin)"
        ],
        "purchase_hints": [],
        "from_request": true,
        "request_uuid": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c",
        "recording": {
          "kind": "narration",
          "abridged": false
        },
        "own_track_only": false,
        "folded_request_uuids": [
          "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
        ],
        "candidate_source": "libro",
        "candidate_product_id": "9780441478125",
        "store_editions": [],
        "seed_categories": "Science Fiction & Fantasy > Science Fiction",
        "categories": [
          "finish_series",
          "author"
        ],
        "work_key": "isbn:9780441478125",
        "cover_url": "https://images.example.com/covers/9780441478125.jpg",
        "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
        "taste_match": 83,
        "subtitle": "A Hainish Novel",
        "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
        "publisher": "Blackstone Publishing",
        "length_minutes": 560,
        "published_at": "2005-06-21",
        "genres": "Science Fiction, Classics",
        "language": "en",
        "is_explicit": false,
        "wishers": [],
        "wish_count": 3,
        "seed_title": "Dune",
        "starter_genre": "Science Fiction",
        "available_through": []
      },
      "wished": false
    }
  ],
  "held": 4,
  "books": 9,
  "missing": {
    "total_cents": 4497,
    "currency": "USD",
    "source": "audible",
    "priced": 3,
    "unpriced": 1
  },
  "follow": {
    "kind": "series",
    "id": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f",
    "name": "The Murderbot Diaries",
    "notify": true,
    "wish_track": "narration:full:en",
    "created_at": "2026-12-07T12:00:00Z"
  },
  "taste_match": 83
}
```

Schema:

```json
{
  "type": "object",
  "description": "`GET /api/series/{id}`.",
  "required": [
    "id",
    "name",
    "authors",
    "narrators",
    "store",
    "tracks",
    "entries",
    "held",
    "books"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "The series' id: the one asked for, or the one it merged into.",
      "example": "ser_923b1b33f6d5e7adca185a308b05436c"
    },
    "name": {
      "type": "string",
      "description": "Display name.",
      "example": "The Expanse"
    },
    "authors": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person, as a page links to it.",
        "required": [
          "id",
          "name"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The library's id for the series or person.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          }
        }
      },
      "description": "The series' authors, most books first."
    },
    "narrators": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person, as a page links to it.",
        "required": [
          "id",
          "name"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The library's id for the series or person.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          }
        }
      },
      "description": "Who reads its books, most books first, at most 24."
    },
    "store": {
      "type": "object",
      "description": "What a store says about the series.",
      "required": [
        "filling"
      ],
      "properties": {
        "description": {
          "type": [
            "string",
            "null"
          ],
          "description": "The store's description or biography, whole.",
          "example": "Humanity has colonized the solar system."
        },
        "image_path": {
          "type": [
            "string",
            "null"
          ],
          "description": "Same-origin path of the store's image (a series cover or a photo).",
          "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
        },
        "page_url": {
          "type": [
            "string",
            "null"
          ],
          "description": "The store's own page; absent for a caller who may not see store\nlinks.",
          "example": "https://www.audible.com/series/B0123"
        },
        "source": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront id of the store the text and the page are from, as a store\ncard's `source` names it, or its PluginKey when that store is no\nlonger registered here; absent when no store has said anything yet.",
          "example": "audible"
        },
        "book_count": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int32",
          "description": "How many books the store lists in the series (or by the person).",
          "example": 9,
          "minimum": 0
        },
        "filling": {
          "type": "boolean",
          "description": "True while a catalog fill queued for this page has not finished:\nread the page again when the caller's jobs change.",
          "example": false
        }
      }
    },
    "tracks": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One kind of recording a series exists in, as a series page's tab.",
        "required": [
          "key",
          "recording",
          "entries",
          "held"
        ],
        "properties": {
          "key": {
            "type": "string",
            "description": "Pass as `track` to open the page on this recording.",
            "example": "dramatisation:full:en"
          },
          "recording": {
            "type": "object",
            "description": "The kind of recording.",
            "required": [
              "kind",
              "abridged"
            ],
            "properties": {
              "kind": {
                "type": "string",
                "description": "How the recording realises the work.",
                "enum": [
                  "narration",
                  "dramatisation",
                  "original_audio",
                  "text",
                  "graphic"
                ]
              },
              "abridged": {
                "type": "boolean",
                "description": "True for an abridged recording.",
                "example": false
              },
              "language": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                "example": "en"
              }
            }
          },
          "entries": {
            "type": "integer",
            "description": "How many books the series has in this kind, before the caller's\nscope, counted as the page's `books`.",
            "example": 9,
            "minimum": 0
          },
          "held": {
            "type": "integer",
            "description": "How many of those the library holds in this kind.",
            "example": 4,
            "minimum": 0
          }
        }
      },
      "description": "The kinds of recording the series exists in (narrated, dramatised,\nabridged, another language), by key; one per tab."
    },
    "track": {
      "type": [
        "string",
        "null"
      ],
      "description": "The `key` of the track `entries` show; absent when the series has\nno recordings to split.",
      "example": "narration:full:en"
    },
    "entries": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One entry of a series page, in reading order.",
        "required": [
          "work_id",
          "wished"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The entry's work.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "position": {
            "type": [
              "string",
              "null"
            ],
            "description": "Position in the series, as the store gave it.",
            "example": "2"
          },
          "held": {
            "oneOf": [
              {
                "type": "object",
                "description": "The work as the Library lists it, when the library holds it.",
                "required": [
                  "id",
                  "kind",
                  "title",
                  "formats",
                  "held_formats",
                  "acquire_status",
                  "edition_count",
                  "holding_count",
                  "added_at",
                  "acquirable_editions",
                  "narrators",
                  "stores"
                ],
                "properties": {
                  "id": {
                    "type": "string",
                    "description": "Work id.",
                    "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                  },
                  "kind": {
                    "type": "string",
                    "description": "Book or podcast.",
                    "enum": [
                      "book",
                      "podcast"
                    ]
                  },
                  "title": {
                    "type": "string",
                    "description": "Display title.",
                    "example": "The Left Hand of Darkness"
                  },
                  "authors": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Authors (hosts for a podcast), joined for display.",
                    "example": "Ursula K. Le Guin"
                  },
                  "series": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "First series the work belongs to.",
                    "example": "Hainish Cycle"
                  },
                  "series_position": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Position in `series`, as the store gave it.",
                    "example": "4"
                  },
                  "cover_edition_id": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The edition whose cover the list shows.",
                    "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                  },
                  "cover_path": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Same-origin path of that cover, when it has one.",
                    "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
                  },
                  "formats": {
                    "type": "array",
                    "items": {
                      "type": "string",
                      "description": "What a work is read or listened to as: a tab of the Library, and a\nchoice on a book's page.",
                      "enum": [
                        "audiobook",
                        "podcast",
                        "ebook",
                        "comic",
                        "print"
                      ]
                    },
                    "description": "The formats the work exists in, as far as the library knows, in the\norder of the Library's tabs."
                  },
                  "held_formats": {
                    "type": "array",
                    "items": {
                      "type": "string",
                      "description": "What a work is read or listened to as: a tab of the Library, and a\nchoice on a book's page.",
                      "enum": [
                        "audiobook",
                        "podcast",
                        "ebook",
                        "comic",
                        "print"
                      ]
                    },
                    "description": "Those of `formats` the library has: someone holds an edition in it,\nor one was acquired."
                  },
                  "acquire_status": {
                    "type": "string",
                    "description": "The furthest acquire state any edition reached. A list asked for one\n`format` answers this, `acquirable_editions` and `length_minutes` for\nthe editions in it alone.",
                    "enum": [
                      "not_acquired",
                      "queued",
                      "downloading",
                      "acquired",
                      "error"
                    ]
                  },
                  "edition_count": {
                    "type": "integer",
                    "format": "int64",
                    "description": "How many editions the work has.",
                    "example": 2,
                    "minimum": 0
                  },
                  "holding_count": {
                    "type": "integer",
                    "format": "int64",
                    "description": "How many holdings the work's listings have.",
                    "example": 3,
                    "minimum": 0
                  },
                  "added_at": {
                    "type": "string",
                    "description": "RFC 3339 time of the newest holding.",
                    "example": "2026-11-14T09:30:00.000000Z"
                  },
                  "length_minutes": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Runtime in minutes of the longest held edition, when known.",
                    "example": 1212,
                    "minimum": 0
                  },
                  "purchased_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time of the newest purchase a store reported.",
                    "example": "2024-03-02T18:04:11Z"
                  },
                  "acquirable_editions": {
                    "type": "integer",
                    "format": "int64",
                    "description": "How many held editions an acquire would still queue: neither\nacquired, queued nor downloading. The library offers Acquire while\nit is above 0, even when `acquire_status` is `acquired` (an acquired\naudio edition beside a held ebook, or a second narration).",
                    "example": 1,
                    "minimum": 0
                  },
                  "narrators": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Narrators of the recordings the library holds, by name.",
                    "example": [
                      "George Guidall"
                    ]
                  },
                  "stores": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "The stores the work is held through: the id of the deployed\nstorefront (what store names and icons are looked up by), or the\nplugin key of one that is not deployed on this node.",
                    "example": [
                      "audible"
                    ]
                  },
                  "listening": {
                    "oneOf": [
                      {
                        "type": "object",
                        "description": "How far the caller is in the work; absent when they have not\nstarted it, and for a caller with no listening of their own.",
                        "required": [
                          "is_finished",
                          "is_started"
                        ],
                        "properties": {
                          "is_finished": {
                            "type": "boolean",
                            "description": "Whether they finished the work: marked so here, or finished in a\nconnected player and not marked unfinished since.",
                            "example": false
                          },
                          "is_started": {
                            "type": "boolean",
                            "description": "Whether they have played any of it, here or in a connected player.\nTrue without a `position_ms` when that player only told the share\nof the work they are through.",
                            "example": true
                          },
                          "position_ms": {
                            "type": [
                              "integer",
                              "null"
                            ],
                            "format": "int64",
                            "description": "Milliseconds from the start of the edition they last played to\nwhere they are; absent once they reached its end.",
                            "example": 5400000,
                            "minimum": 0
                          },
                          "duration_ms": {
                            "type": [
                              "integer",
                              "null"
                            ],
                            "format": "int64",
                            "description": "That edition's runtime in milliseconds, once a player reported it.",
                            "example": 40920000,
                            "minimum": 0
                          }
                        }
                      },
                      {
                        "type": "null"
                      }
                    ]
                  },
                  "taste_match": {
                    "oneOf": [
                      {
                        "type": "integer",
                        "format": "int32",
                        "description": "How well the work goes with the caller's taste, 0 to 100, as their\nshelves rank it; absent when that is not known.",
                        "example": 83,
                        "maximum": 100,
                        "minimum": 0
                      },
                      {
                        "type": "null"
                      }
                    ]
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "card": {
            "oneOf": [
              {
                "type": "object",
                "description": "The store card, when the library does not hold it.",
                "required": [
                  "title",
                  "score",
                  "reasons",
                  "purchase_hints",
                  "from_request"
                ],
                "properties": {
                  "work_id": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
                    "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
                  },
                  "title": {
                    "type": "string",
                    "description": "Display title as shown on the storefront or library card.",
                    "example": "The Left Hand of Darkness"
                  },
                  "authors": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Comma-separated author names when the storefront provides them.",
                    "example": "Ursula K. Le Guin"
                  },
                  "narrators": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Comma-separated narrator names when known.",
                    "example": "George Guidall"
                  },
                  "series": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Series name when the title belongs to a named series.",
                    "example": "Hainish Cycle"
                  },
                  "series_index": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Position within the series (e.g. `1`, `1.5`) when known.",
                    "example": "4"
                  },
                  "asin": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
                    "example": "B002V0QK4C"
                  },
                  "isbn": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
                    "example": "9780441478125"
                  },
                  "score": {
                    "type": "number",
                    "format": "double",
                    "description": "Ranking score (higher is better); units are algorithm-specific.",
                    "example": 120.87
                  },
                  "reasons": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Short human-readable explanations for why this item was ranked here.",
                    "example": [
                      "wishlisted by 3 people",
                      "matches liked author (Ursula K. Le Guin)"
                    ]
                  },
                  "purchase_hints": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "A purchase / catalog availability hint (optionally priced at view time).",
                      "required": [
                        "source",
                        "product_id"
                      ],
                      "properties": {
                        "source": {
                          "type": "string",
                          "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                          "example": "libro"
                        },
                        "product_id": {
                          "type": "string",
                          "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                          "example": "9780441478125"
                        },
                        "title": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Display title as shown on the storefront or library card.",
                          "example": "The Left Hand of Darkness"
                        },
                        "url": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Absolute HTTPS URL.",
                          "example": "https://libro.fm/audiobooks/9780441478125"
                        },
                        "price_cents": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                          "example": 1499
                        },
                        "currency": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                          "example": "USD"
                        },
                        "price_label": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Display string from the store (`$2.99`, `FREE`, …).",
                          "example": "$14.99"
                        },
                        "list_price_cents": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Non-member / list price in integer cents when known.",
                          "example": 2999
                        },
                        "list_price_label": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Human-readable list price from the storefront.",
                          "example": "$29.99"
                        },
                        "member_price_cents": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Member / credit price in integer cents when known.",
                          "example": 1499
                        },
                        "member_price_label": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Human-readable member price from the storefront.",
                          "example": "$14.99"
                        },
                        "regular_price_cents": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                          "example": 2999
                        },
                        "regular_price_label": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The store's text for the usual price.",
                          "example": "$29.99"
                        },
                        "sale_ends_at": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "format": "date-time",
                          "description": "When the sale ends, when the store says.",
                          "example": "2027-01-02T23:59:59Z"
                        },
                        "credit_price": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "What the title costs in the store's credits, when it states that.",
                          "example": 1
                        },
                        "credits_accepted": {
                          "type": [
                            "boolean",
                            "null"
                          ],
                          "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                          "example": true
                        },
                        "priced_at": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "format": "date-time",
                          "description": "When the store quoted these prices.",
                          "example": "2026-12-27T17:30:00Z"
                        }
                      }
                    },
                    "description": "Buy / open-in-store links with optional member vs list pricing."
                  },
                  "from_request": {
                    "type": "boolean",
                    "description": "True when sourced from an open title request rather than storefront discovery.",
                    "example": true
                  },
                  "request_uuid": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Wishlist / title-request UUID when this card came from a request.",
                    "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
                  },
                  "recording": {
                    "oneOf": [
                      {
                        "type": "object",
                        "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
                        "required": [
                          "kind",
                          "abridged"
                        ],
                        "properties": {
                          "kind": {
                            "type": "string",
                            "description": "How the recording realises the work.",
                            "enum": [
                              "narration",
                              "dramatisation",
                              "original_audio",
                              "text",
                              "graphic"
                            ]
                          },
                          "abridged": {
                            "type": "boolean",
                            "description": "True for an abridged recording.",
                            "example": false
                          },
                          "language": {
                            "type": [
                              "string",
                              "null"
                            ],
                            "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                            "example": "en"
                          }
                        }
                      },
                      {
                        "type": "null"
                      }
                    ]
                  },
                  "own_track_only": {
                    "type": "boolean",
                    "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
                    "example": false
                  },
                  "folded_request_uuids": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
                    "example": [
                      "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
                    ]
                  },
                  "candidate_source": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Storefront that proposed this title (`audible`, `libro`, …).",
                    "example": "libro"
                  },
                  "candidate_product_id": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Storefront product id of the edition that produced this card.",
                    "example": "9780441478125"
                  },
                  "store_editions": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "One storefront edition of a work (for multi-store purchase links).",
                      "required": [
                        "source",
                        "product_id"
                      ],
                      "properties": {
                        "source": {
                          "type": "string",
                          "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                          "example": "libro"
                        },
                        "product_id": {
                          "type": "string",
                          "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                          "example": "9780441478125"
                        }
                      }
                    },
                    "description": "All known storefront editions (for multi-store purchase links)."
                  },
                  "seed_categories": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Categories/subjects copied from the taste seed that produced this hit.",
                    "example": "Science Fiction & Fantasy > Science Fiction"
                  },
                  "categories": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
                    "example": [
                      "finish_series",
                      "author"
                    ]
                  },
                  "work_key": {
                    "type": "string",
                    "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
                    "example": "isbn:9780441478125"
                  },
                  "cover_url": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
                    "example": "https://images.example.com/covers/9780441478125.jpg"
                  },
                  "cover_path": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
                    "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
                  },
                  "taste_match": {
                    "oneOf": [
                      {
                        "type": "integer",
                        "format": "int32",
                        "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
                        "example": 83,
                        "maximum": 100,
                        "minimum": 0
                      },
                      {
                        "type": "null"
                      }
                    ]
                  },
                  "subtitle": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
                    "example": "A Hainish Novel"
                  },
                  "description": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
                    "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
                  },
                  "publisher": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Publisher imprint as reported by the catalog.",
                    "example": "Blackstone Publishing"
                  },
                  "length_minutes": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Audiobook runtime in whole minutes when known.",
                    "example": 560
                  },
                  "published_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Publication date string from the catalog (ISO or storefront format).",
                    "example": "2005-06-21"
                  },
                  "genres": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Candidate genres (not taste-seed `seed_categories`).",
                    "example": "Science Fiction, Classics"
                  },
                  "language": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
                    "example": "en"
                  },
                  "is_explicit": {
                    "type": [
                      "boolean",
                      "null"
                    ],
                    "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
                    "example": false
                  },
                  "wishers": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "Compact wisher shown on the global queue (avatar + label).",
                      "properties": {
                        "user_id": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "First-party `users.id` when the portal identity is linked.",
                          "example": 7
                        },
                        "identity_id": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                          "example": 7
                        },
                        "display_name": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Display name, identity label, or `\"Operator\"`.",
                          "example": "Dana Reader"
                        },
                        "login_name": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Local login name when the first-party user has one.",
                          "example": "dana"
                        },
                        "operator": {
                          "type": "boolean",
                          "description": "True when the wish came from the operator token (no portal user).",
                          "example": false
                        },
                        "has_avatar": {
                          "type": "boolean",
                          "description": "True when an uploaded avatar file exists (filled by the daemon).",
                          "example": true
                        },
                        "avatar_source": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Explicit picture choice when the user has set one.",
                          "example": "upload"
                        },
                        "gravatar_hash": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "SHA-256 hex of the contact email for Gravatar.",
                          "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
                        },
                        "picture_url": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "HTTPS picture from the wishing identity, when any.",
                          "example": "https://accounts.example.com/u/dana/picture.png"
                        },
                        "picture_path": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                          "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
                        }
                      }
                    },
                    "description": "Distinct people who have this title on an open wishlist."
                  },
                  "wish_count": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
                    "example": 3
                  },
                  "seed_title": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
                    "example": "Dune"
                  },
                  "starter_genre": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Starter genre this card was browsed from while the taste was thin.",
                    "example": "Science Fiction"
                  },
                  "available_through": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "One branch a title is available through.",
                      "required": [
                        "work_id",
                        "node_id",
                        "store",
                        "product_id"
                      ],
                      "properties": {
                        "work_id": {
                          "type": "string",
                          "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                          "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                        },
                        "node_id": {
                          "type": "string",
                          "description": "The branch node id.",
                          "example": "node-7f3a"
                        },
                        "owner_name": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                          "example": "Riley"
                        },
                        "store": {
                          "type": "string",
                          "description": "The store the branch has the book from.",
                          "example": "audible"
                        },
                        "product_id": {
                          "type": "string",
                          "description": "The store's product id of the branch's copy.",
                          "example": "B002V0QK4C"
                        }
                      }
                    },
                    "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "wished": {
            "type": "boolean",
            "description": "True when the caller has an open wish for the work that this\ntrack's recording answers (one for this kind of recording, or one\nnaming no edition); another patron's wish does not count.",
            "example": false
          }
        }
      },
      "description": "The entries the caller may see in the shown track, in reading order.\nAn entry with no recording of that kind is left out."
    },
    "held": {
      "type": "integer",
      "description": "How many of `books` the library holds (in the shown track).",
      "example": 4,
      "minimum": 0
    },
    "books": {
      "type": "integer",
      "description": "How many books the series has in the shown track, of those the\ncaller may see. Two entries can be one book, so it can be less than\n`entries` lists. A box set is none, unless the series is sold only\nin box sets; the books only a held one contains count. A book that\nis not out yet is none until the library holds it. The library's\nstatistics count the same way.",
      "example": 9,
      "minimum": 0
    },
    "missing": {
      "oneOf": [
        {
          "type": "object",
          "description": "What the `books` the library lacks cost together, from each one's\ncheapest store; absent when none has a price, or for a caller who\nmay not see prices. An entry for a book that a held box set contains\nis not in it.",
          "required": [
            "total_cents",
            "currency",
            "priced",
            "unpriced"
          ],
          "properties": {
            "total_cents": {
              "type": "integer",
              "format": "int64",
              "description": "The sum of each priced book's cheapest price, in minor units of\n`currency`.",
              "example": 4497
            },
            "currency": {
              "type": "string",
              "description": "ISO 4217 currency of `total_cents`.",
              "example": "USD"
            },
            "source": {
              "type": [
                "string",
                "null"
              ],
              "description": "The store every priced book's cheapest price is from; absent when\nthey come from more than one.",
              "example": "audible"
            },
            "priced": {
              "type": "integer",
              "description": "Books the sum covers.",
              "example": 3,
              "minimum": 0
            },
            "unpriced": {
              "type": "integer",
              "description": "Missing books with no current price (or one in another currency),\nleft out of the sum.",
              "example": 1,
              "minimum": 0
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "follow": {
      "oneOf": [
        {
          "type": "object",
          "description": "The caller's follow of the series (and the track it keeps wishing\nin); absent when they do not follow it.",
          "required": [
            "kind",
            "id",
            "name",
            "notify",
            "created_at"
          ],
          "properties": {
            "kind": {
              "type": "string",
              "description": "What is followed.",
              "enum": [
                "series",
                "person"
              ]
            },
            "id": {
              "type": "string",
              "description": "The `series` or `contributors` id followed (the survivor, when the\nid followed was merged since).",
              "example": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f"
            },
            "name": {
              "type": "string",
              "description": "Its name as the library keeps it.",
              "example": "The Murderbot Diaries"
            },
            "notify": {
              "type": "boolean",
              "description": "Whether a new title sends the person a notification. Only a person\nwith a patron account receives them; the operator and a sign-in\nwith no patron behind it get none.",
              "example": true
            },
            "wish_track": {
              "type": [
                "string",
                "null"
              ],
              "description": "For a series: the recording track key every entry is wished for in\n(`narration:full:en`); absent when the follow wishes for nothing.",
              "example": "narration:full:en"
            },
            "created_at": {
              "type": "string",
              "description": "RFC 3339 time the follow was made.",
              "example": "2026-12-07T12:00:00Z"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "taste_match": {
      "oneOf": [
        {
          "type": "integer",
          "format": "int32",
          "description": "How well the series' books go with the caller's taste together, 0 to 100:\nthe average of the matches known among `entries`; absent\nwhen fewer than two are.",
          "example": 83,
          "maximum": 100,
          "minimum": 0
        },
        {
          "type": "null"
        }
      ]
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such series, or the caller's scope hides it.

```json
{
  "error": "series not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/series/{id}/similar`

Lists the series most like one, and what it is known for.

Two series are alike when their books are, taken together, as the
library's embedding model reads them. The library's own series and
those of store books are listed together, closest first, each with the
genres and themes both are known for. Only books inside the caller's
scope count, and a series is never compared by name.

Slower than the series' own page, so ask for it after the page is
shown.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — The series' id; an id a merge retired reads the series it merged into.

### Responses

- `200` — What it is known for, and the similar series or why there are none. Body: [`SimilarEntitiesJson`](schemas.md#similarentitiesjson) (`application/json`)
  - `role` *[`PersonRoleJson`](schemas.md#personrolejson) or null* — What a person is compared as: the role with more of their books, author when both have as many. Absent for a series.
  - `known_for` *[`KnownFor`](schemas.md#knownfor)*, **required** — Genres and themes its books share, best first. Given whatever `state` is.
  - `state` *[`MeaningState`](schemas.md#meaningstate)*, **required** — `ready` when `similar` was looked up; otherwise why it is empty.
  - `pending` *boolean*, **required** — Whether store books are still being read by the model: asking again in a few seconds may list more.
  - `similar` *array of [`SimilarEntityJson`](schemas.md#similarentityjson)*, **required** — The most alike in the library and at the stores, closest first, at most 12.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such series, or the caller's scope hides it. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/series/<id>/similar' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/series/<id>/similar' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/series/<id>/similar",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/series/<id>/similar", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/series/<id>/similar")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: What it is known for, and the similar series or why there are none.

```json
{
  "role": "author",
  "known_for": {
    "genres": [
      {
        "id": "space-opera",
        "label": "Space Opera",
        "work_ids": [
          "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
        ]
      }
    ],
    "themes": [
      {
        "id": "space-opera",
        "label": "Space Opera",
        "work_ids": [
          "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
        ]
      }
    ]
  },
  "state": "ready",
  "pending": false,
  "similar": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "Red Rising",
      "authors": [
        {
          "id": "ser_923b1b33f6d5e7adca185a308b05436c",
          "name": "The Expanse"
        }
      ],
      "image_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
      "books": 6,
      "held": 2,
      "taste_match": 78,
      "covers": [
        {
          "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
          "title": "Leviathan Wakes"
        }
      ],
      "shared": [
        "Space Opera",
        "Military Science Fiction"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "What a series or person is known for, and the ones most like it.",
  "required": [
    "known_for",
    "state",
    "pending",
    "similar"
  ],
  "properties": {
    "role": {
      "oneOf": [
        {
          "type": "string",
          "description": "What a person is compared as: the role with more of their books,\nauthor when both have as many. Absent for a series.",
          "enum": [
            "author",
            "narrator"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "known_for": {
      "type": "object",
      "description": "Genres and themes its books share, best first. Given whatever\n`state` is.",
      "required": [
        "genres",
        "themes"
      ],
      "properties": {
        "genres": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A genre or theme the books of a series or person are known for.",
            "required": [
              "label",
              "work_ids"
            ],
            "properties": {
              "id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The genre concept's id, which `genre` of `GET /api/library/works`\ntakes; absent for a theme read from the books' descriptions.",
                "example": "space-opera"
              },
              "label": {
                "type": "string",
                "description": "The name shown.",
                "example": "Space Opera"
              },
              "work_ids": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "The works of the series or person that carry it.",
                "example": [
                  "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                ]
              }
            }
          },
          "description": "Genres, at most 4."
        },
        "themes": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A genre or theme the books of a series or person are known for.",
            "required": [
              "label",
              "work_ids"
            ],
            "properties": {
              "id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The genre concept's id, which `genre` of `GET /api/library/works`\ntakes; absent for a theme read from the books' descriptions.",
                "example": "space-opera"
              },
              "label": {
                "type": "string",
                "description": "The name shown.",
                "example": "Space Opera"
              },
              "work_ids": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "The works of the series or person that carry it.",
                "example": [
                  "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                ]
              }
            }
          },
          "description": "Themes, at most 6."
        }
      }
    },
    "state": {
      "type": "string",
      "description": "`ready` when `similar` was looked up; otherwise why it is empty.",
      "enum": [
        "ready",
        "no_model",
        "embedding"
      ]
    },
    "pending": {
      "type": "boolean",
      "description": "Whether store books are still being read by the model: asking again\nin a few seconds may list more.",
      "example": false
    },
    "similar": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person like the one asked about.",
        "required": [
          "id",
          "name",
          "authors",
          "books",
          "held",
          "covers",
          "shared"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The id its page is opened with.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "Red Rising"
          },
          "authors": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A series or person, as a page links to it.",
              "required": [
                "id",
                "name"
              ],
              "properties": {
                "id": {
                  "type": "string",
                  "description": "The library's id for the series or person.",
                  "example": "ser_923b1b33f6d5e7adca185a308b05436c"
                },
                "name": {
                  "type": "string",
                  "description": "Display name.",
                  "example": "The Expanse"
                }
              }
            },
            "description": "A series' authors, most books first; empty for a person."
          },
          "image_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Path of a person's picture on this server; absent for a series and\nwhen no source has one.",
            "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
          },
          "books": {
            "type": "integer",
            "description": "Its books the caller may see, in the library and at the stores.",
            "example": 6,
            "minimum": 0
          },
          "held": {
            "type": "integer",
            "description": "How many of those the library holds.",
            "example": 2,
            "minimum": 0
          },
          "taste_match": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int32",
            "description": "How well its books match the caller's taste, 0 to 100: the average\nof those of them with a known match; absent with fewer than two.",
            "example": 78,
            "minimum": 0
          },
          "covers": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A cover of a similar series' or person's books.",
              "required": [
                "work_id",
                "title"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The library's id of the work.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                },
                "title": {
                  "type": "string",
                  "description": "The book's title.",
                  "example": "Leviathan Wakes"
                },
                "cover_path": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Path of its cover on this server; absent when there is none.",
                  "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
                }
              }
            },
            "description": "Up to five of its books for their covers: a series' in reading\norder, a person's with the library's own first."
          },
          "shared": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Genres and themes both are known for, at most three: why they are\nalike. Empty when they are only close in meaning.",
            "example": [
              "Space Opera",
              "Military Science Fiction"
            ]
          }
        }
      },
      "description": "The most alike in the library and at the stores, closest first, at\nmost 12."
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such series, or the caller's scope hides it.

```json
{
  "error": "series not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/follows`

Lists what the caller follows.

A follow whose series or person the caller's scope now hides by name
is left out, as its page is; it can still be removed.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The caller's follows. Body: [`FollowsJson`](schemas.md#followsjson) (`application/json`)
  - `follows` *array of [`Follow`](schemas.md#follow)*, **required** — Everything the caller follows, series first, then authors, then narrators, each by name.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/follows' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/follows' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/follows",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/follows", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/follows")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's follows.

```json
{
  "follows": [
    {
      "kind": "series",
      "id": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f",
      "name": "The Murderbot Diaries",
      "notify": true,
      "wish_track": "narration:full:en",
      "created_at": "2026-12-07T12:00:00Z"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The caller's follows.",
  "required": [
    "follows"
  ],
  "properties": {
    "follows": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One follow, as the person sees it.",
        "required": [
          "kind",
          "id",
          "name",
          "notify",
          "created_at"
        ],
        "properties": {
          "kind": {
            "type": "string",
            "description": "What is followed.",
            "enum": [
              "series",
              "person"
            ]
          },
          "id": {
            "type": "string",
            "description": "The `series` or `contributors` id followed (the survivor, when the\nid followed was merged since).",
            "example": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f"
          },
          "name": {
            "type": "string",
            "description": "Its name as the library keeps it.",
            "example": "The Murderbot Diaries"
          },
          "notify": {
            "type": "boolean",
            "description": "Whether a new title sends the person a notification. Only a person\nwith a patron account receives them; the operator and a sign-in\nwith no patron behind it get none.",
            "example": true
          },
          "wish_track": {
            "type": [
              "string",
              "null"
            ],
            "description": "For a series: the recording track key every entry is wished for in\n(`narration:full:en`); absent when the follow wishes for nothing.",
            "example": "narration:full:en"
          },
          "created_at": {
            "type": "string",
            "description": "RFC 3339 time the follow was made.",
            "example": "2026-12-07T12:00:00Z"
          }
        }
      },
      "description": "Everything the caller follows, series first, then authors, then\nnarrators, each by name."
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `PUT /api/follows/{kind}/{id}`

Follows a series or a person, or changes how.

A person is followed for everything they write, host or read.

A new follow counts only titles the library learns from now on as
new. With `wish_track`, a series follow also keeps wishing for every
entry of that track: when the follow starts wishing in it (a new
follow, or a changed track), up to 100 entries not held are wished for
at once, and every new entry as the stores list it. Only entries the
caller's scope admits are wished for.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `kind` (path) *[`FollowKind`](schemas.md#followkind)*, **required** — What is followed.
- `id` (path) *string*, **required** — The series' or person's id, as its page gives it.

### Request body

`application/json`: [`FollowRequest`](schemas.md#followrequest)

- `notify` *boolean*, **required** — Whether a new title sends a notification (to the inbox, and to the addresses the caller chose for new titles). On unless false. Only a caller with a patron account receives them; the operator and a sign-in with no patron behind it get none.
- `wish_track` *string or null* — For a series: keep wishing for every entry in this recording track (a key from the series page's `tracks`). Ignored for a person; a blank key wishes for nothing.

### Responses

- `200` — The follow. Body: [`Follow`](schemas.md#follow) (`application/json`)
  - `kind` *[`FollowKind`](schemas.md#followkind)*, **required** — What is followed.
  - `id` *string*, **required** — The `series` or `contributors` id followed (the survivor, when the id followed was merged since).
  - `name` *string*, **required** — Its name as the library keeps it.
  - `notify` *boolean*, **required** — Whether a new title sends the person a notification. Only a person with a patron account receives them; the operator and a sign-in with no patron behind it get none.
  - `wish_track` *string or null* — For a series: the recording track key every entry is wished for in (`narration:full:en`); absent when the follow wishes for nothing.
  - `created_at` *string*, **required** — RFC 3339 time the follow was made.
- `400` — The caller follows too many already, or the series has no such recording track (JSON); a `kind` that is not `series` or `person`, or a body that is not the follow object, is refused as plain text. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such series or person, or the caller's scope hides it. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The library could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/follows/<kind>/<id>' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"notify": true}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/follows/<kind>/<id>' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"notify": true}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/follows/<kind>/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"notify": True},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/follows/<kind>/<id>", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"notify": true}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/follows/<kind>/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"notify": true}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The follow.

```json
{
  "kind": "series",
  "id": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f",
  "name": "The Murderbot Diaries",
  "notify": true,
  "wish_track": "narration:full:en",
  "created_at": "2026-12-07T12:00:00Z"
}
```

Schema:

```json
{
  "type": "object",
  "description": "One follow, as the person sees it.",
  "required": [
    "kind",
    "id",
    "name",
    "notify",
    "created_at"
  ],
  "properties": {
    "kind": {
      "type": "string",
      "description": "What is followed.",
      "enum": [
        "series",
        "person"
      ]
    },
    "id": {
      "type": "string",
      "description": "The `series` or `contributors` id followed (the survivor, when the\nid followed was merged since).",
      "example": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f"
    },
    "name": {
      "type": "string",
      "description": "Its name as the library keeps it.",
      "example": "The Murderbot Diaries"
    },
    "notify": {
      "type": "boolean",
      "description": "Whether a new title sends the person a notification. Only a person\nwith a patron account receives them; the operator and a sign-in\nwith no patron behind it get none.",
      "example": true
    },
    "wish_track": {
      "type": [
        "string",
        "null"
      ],
      "description": "For a series: the recording track key every entry is wished for in\n(`narration:full:en`); absent when the follow wishes for nothing.",
      "example": "narration:full:en"
    },
    "created_at": {
      "type": "string",
      "description": "RFC 3339 time the follow was made.",
      "example": "2026-12-07T12:00:00Z"
    }
  }
}
```

Status `400`: The caller follows too many already, or the series has no such recording track (JSON); a `kind` that is not `series` or `person`, or a body that is not the follow object, is refused as plain text. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a person follows at most 500 series and people"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such series or person, or the caller's scope hides it.

```json
{
  "error": "not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `notify` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `DELETE /api/follows/{kind}/{id}`

Stops following a series or a person.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `kind` (path) *[`FollowKind`](schemas.md#followkind)*, **required** — What is followed.
- `id` (path) *string*, **required** — The series' or person's id.

### Responses

- `204` — The follow is gone. No body.
- `400` — A `kind` that is not `series` or `person`, refused as plain text. Body: string (`text/plain`)
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The caller does not follow it. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/follows/<kind>/<id>' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/follows/<kind>/<id>' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/follows/<kind>/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/follows/<kind>/<id>", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/follows/<kind>/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The follow is gone. No body.

Status `400`: A `kind` that is not `series` or `person`, refused as plain text.

```text
Invalid URL: unknown variant `editor`, expected `series` or `person`
```

Schema:

A `text/plain` body: a string.

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The caller does not follow it.

```json
{
  "error": "not following"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/series/{id}/wish`

Wishes for a whole series, and keeps wishing.

Follows the series on one recording track (`track`, else the track the
series page opens on), wishes at once for up to 100 of its entries in
that track the library does not hold, and wishes for each new entry as
the stores list it. Only entries the caller's scope admits are wished
for, and wishes already open stay as they are, so asking again wishes
for the next ones. An existing follow keeps its notification choice; a
new one notifies.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — The series' id.

### Request body

The track to wish in; leave the body out for the track the series page opens on. Optional.

`application/json`: [`SeriesWishRequest`](schemas.md#serieswishrequest) or null

- `track` *string or null* — A key from the series page's `tracks`; the page's default track when absent or blank.

### Responses

- `200` — The follow, and how many entries were wished for now. Body: [`SeriesWishJson`](schemas.md#serieswishjson) (`application/json`)
  - `follow` *[`Follow`](schemas.md#follow)*, **required** — The follow, which keeps wishing for new entries.
  - `wished` *integer*, **required** — Entries wished for now that the caller did not wish for before. At least 0.
- `400` — The series has no such track, or none at all; or the caller follows too many already (remove a follow first). As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such series, or the caller's scope hides it. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request declared a `Content-Type` other than JSON; one without the header is read as having no body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The library could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/series/<id>/wish' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/series/<id>/wish' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/series/<id>/wish",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/series/<id>/wish", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/series/<id>/wish")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The follow, and how many entries were wished for now.

```json
{
  "follow": {
    "kind": "series",
    "id": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f",
    "name": "The Murderbot Diaries",
    "notify": true,
    "wish_track": "narration:full:en",
    "created_at": "2026-12-07T12:00:00Z"
  },
  "wished": 3
}
```

Schema:

```json
{
  "type": "object",
  "description": "A follow made, with what it wished for at once.",
  "required": [
    "follow",
    "wished"
  ],
  "properties": {
    "follow": {
      "type": "object",
      "description": "The follow, which keeps wishing for new entries.",
      "required": [
        "kind",
        "id",
        "name",
        "notify",
        "created_at"
      ],
      "properties": {
        "kind": {
          "type": "string",
          "description": "What is followed.",
          "enum": [
            "series",
            "person"
          ]
        },
        "id": {
          "type": "string",
          "description": "The `series` or `contributors` id followed (the survivor, when the\nid followed was merged since).",
          "example": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f"
        },
        "name": {
          "type": "string",
          "description": "Its name as the library keeps it.",
          "example": "The Murderbot Diaries"
        },
        "notify": {
          "type": "boolean",
          "description": "Whether a new title sends the person a notification. Only a person\nwith a patron account receives them; the operator and a sign-in\nwith no patron behind it get none.",
          "example": true
        },
        "wish_track": {
          "type": [
            "string",
            "null"
          ],
          "description": "For a series: the recording track key every entry is wished for in\n(`narration:full:en`); absent when the follow wishes for nothing.",
          "example": "narration:full:en"
        },
        "created_at": {
          "type": "string",
          "description": "RFC 3339 time the follow was made.",
          "example": "2026-12-07T12:00:00Z"
        }
      }
    },
    "wished": {
      "type": "integer",
      "description": "Entries wished for now that the caller did not wish for before.",
      "example": 3,
      "minimum": 0
    }
  }
}
```

Status `400`: The series has no such track, or none at all; or the caller follows too many already (remove a follow first). As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "the series has no such recording track"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such series, or the caller's scope hides it.

```json
{
  "error": "series not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request declared a `Content-Type` other than JSON; one without the header is read as having no body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: track: invalid type: integer `1`, expected a string at line 1 column 10
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be written.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/contributors/{id}`

Reads an author or narrator page: their held books, their series,
their other books the pool knows, which of all these are in languages
the caller does not read and, on an author page, the narrators
they work with (on a narrator page, the authors they read and the top
genres of their books).

Reads stored data only. When the person's store text is missing or more
than a week old, a catalog fill is queued and `store.filling` is true;
when the metadata providers were never asked about them, or more than a
month ago, a person lookup is queued and `about.filling` is true.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — The person's id, as a card, a title or a browse list gives it; an id a merge retired reads the person it merged into.

### Responses

- `200` — The person page. Body: [`PersonPageJson`](schemas.md#personpagejson) (`application/json`)
  - `id` *string*, **required** — The person's id: the one asked for, or the one it merged into.
  - `name` *string*, **required** — Display name.
  - `store` *[`StoreTextJson`](schemas.md#storetextjson)*, **required** — What a store says about the person.
  - `about` *[`PersonAboutJson`](schemas.md#personaboutjson)*, **required** — Their biography and picture, with where each came from.
  - `held` *array of [`WorkSummaryJson`](schemas.md#worksummaryjson)*, **required** — Their books the library holds, by title.
  - `series` *array of [`PersonSeriesJson`](schemas.md#personseriesjson)*, **required** — The series of their books, by name.
  - `others` *array of [`Recommendation`](schemas.md#recommendation)*, **required** — Their other books the pool knows, newest first. A book sold in one of the caller's languages is shown as sold in it.
  - `other_languages` *array of [`LanguageGroupJson`](schemas.md#languagegroupjson)*, **required** — The books of `held` and `others` in languages the caller does not read, one group a language, most books first. The caller's languages are those of their Discover shelves: the one chosen in Preferences, else the ones they listen in. A book in none of the groups is in one of them, or in a language no store gave.
  - `recordings` *array of [`WorkRecordingsJson`](schemas.md#workrecordingsjson)*, **required** — What the works of `held` and `others` are recorded as, by work id: each work is listed once above, whatever forms it comes in. A work whose recordings are of no known kind is left out.
  - `works` *array of [`PersonWorkJson`](schemas.md#personworkjson)*, **required** — What they did in each work of `held` and `others`, and the formats it comes in, by work id. A page sorts its books by these: what someone wrote, what they only read, and their comics and podcasts.
  - `read_by` *array of [`CollaboratorJson`](schemas.md#collaboratorjson)*, **required** — The narrators of the works they wrote, most works first, without themselves.
  - `reads` *array of [`CollaboratorJson`](schemas.md#collaboratorjson)*, **required** — The authors of the works they read, most works first, without themselves.
  - `genres` *array of [`GenreRowJson`](schemas.md#genrerowjson)*, **required** — The top genres of `others`, for someone who reads more than they write; empty for anyone else.
  - `follow` *[`Follow`](schemas.md#follow) or null* — The caller's follow of the person; absent when they do not follow them.
  - `taste_match` *[`MatchPercent`](schemas.md#matchpercent) or null* — How well the person's books go with the caller's taste together, 0 to 100: the average of the matches known among `held` and `others`; absent when fewer than two are.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such person, or the caller's scope hides them. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/contributors/<id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/contributors/<id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/contributors/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/contributors/<id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/contributors/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The person page.

```json
{
  "id": "ctb_5d1f0e4a",
  "name": "James S. A. Corey",
  "store": {
    "description": "Humanity has colonized the solar system.",
    "image_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
    "page_url": "https://www.audible.com/series/B0123",
    "source": "audible",
    "book_count": 9,
    "filling": false
  },
  "about": {
    "biography": {
      "text": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck.",
      "source": {
        "provider": "wikipedia",
        "name": "Wikipedia",
        "url": "https://en.wikipedia.org/w/index.php?title=James_S._A._Corey&oldid=1",
        "credit": "Gage Skidmore",
        "licence": "CC-BY-SA-4.0"
      }
    },
    "picture": {
      "image_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
      "source": {
        "provider": "wikipedia",
        "name": "Wikipedia",
        "url": "https://en.wikipedia.org/w/index.php?title=James_S._A._Corey&oldid=1",
        "credit": "Gage Skidmore",
        "licence": "CC-BY-SA-4.0"
      }
    },
    "filling": false,
    "editable": true
  },
  "held": [
    {
      "id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "kind": "book",
      "title": "The Left Hand of Darkness",
      "authors": "Ursula K. Le Guin",
      "series": "Hainish Cycle",
      "series_position": "4",
      "cover_edition_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "cover_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
      "formats": [
        "audiobook"
      ],
      "held_formats": [
        "audiobook"
      ],
      "acquire_status": "not_acquired",
      "edition_count": 2,
      "holding_count": 3,
      "added_at": "2026-11-14T09:30:00.000000Z",
      "length_minutes": 1212,
      "purchased_at": "2024-03-02T18:04:11Z",
      "acquirable_editions": 1,
      "narrators": [
        "George Guidall"
      ],
      "stores": [
        "audible"
      ],
      "listening": {
        "is_finished": false,
        "is_started": true,
        "position_ms": 5400000,
        "duration_ms": 40920000
      },
      "taste_match": 83
    }
  ],
  "series": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse",
      "work_ids": [
        "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
      ]
    }
  ],
  "others": [
    {
      "work_id": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c",
      "title": "The Left Hand of Darkness",
      "authors": "Ursula K. Le Guin",
      "narrators": "George Guidall",
      "series": "Hainish Cycle",
      "series_index": "4",
      "asin": "B002V0QK4C",
      "isbn": "9780441478125",
      "score": 120.87,
      "reasons": [
        "wishlisted by 3 people",
        "matches liked author (Ursula K. Le Guin)"
      ],
      "purchase_hints": [
        {
          "source": "libro",
          "product_id": "9780441478125"
        }
      ],
      "from_request": true,
      "request_uuid": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c",
      "recording": {
        "kind": "narration",
        "abridged": false,
        "language": "en"
      },
      "own_track_only": false,
      "folded_request_uuids": [
        "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
      ],
      "candidate_source": "libro",
      "candidate_product_id": "9780441478125",
      "store_editions": [
        {
          "source": "libro",
          "product_id": "9780441478125"
        }
      ],
      "seed_categories": "Science Fiction & Fantasy > Science Fiction",
      "categories": [
        "finish_series",
        "author"
      ],
      "work_key": "isbn:9780441478125",
      "cover_url": "https://images.example.com/covers/9780441478125.jpg",
      "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
      "taste_match": 83,
      "subtitle": "A Hainish Novel",
      "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
      "publisher": "Blackstone Publishing",
      "length_minutes": 560,
      "published_at": "2005-06-21",
      "genres": "Science Fiction, Classics",
      "language": "en",
      "is_explicit": false,
      "wishers": [
        {}
      ],
      "wish_count": 3,
      "seed_title": "Dune",
      "starter_genre": "Science Fiction",
      "available_through": [
        {
          "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
          "node_id": "node-7f3a",
          "store": "audible",
          "product_id": "B002V0QK4C"
        }
      ]
    }
  ],
  "other_languages": [
    {
      "language": "es",
      "work_ids": [
        "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
      ]
    }
  ],
  "recordings": [
    {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "recordings": [
        {
          "recording": {
            "kind": "narration",
            "abridged": false
          },
          "count": 2,
          "held": true,
          "other_language": false
        }
      ]
    }
  ],
  "works": [
    {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "roles": [
        "author"
      ],
      "formats": [
        "audiobook"
      ]
    }
  ],
  "read_by": [
    {
      "id": "ctb_5d1f0e4a",
      "name": "Jefferson Mays",
      "works": 9
    }
  ],
  "reads": [
    {
      "id": "ctb_5d1f0e4a",
      "name": "Jefferson Mays",
      "works": 9
    }
  ],
  "genres": [
    {
      "name": "Science Fiction",
      "work_ids": [
        "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
      ]
    }
  ],
  "follow": {
    "kind": "series",
    "id": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f",
    "name": "The Murderbot Diaries",
    "notify": true,
    "wish_track": "narration:full:en",
    "created_at": "2026-12-07T12:00:00Z"
  },
  "taste_match": 83
}
```

Schema:

```json
{
  "type": "object",
  "description": "`GET /api/contributors/{id}`.",
  "required": [
    "id",
    "name",
    "store",
    "about",
    "held",
    "series",
    "others",
    "other_languages",
    "recordings",
    "works",
    "read_by",
    "reads",
    "genres"
  ],
  "properties": {
    "id": {
      "type": "string",
      "description": "The person's id: the one asked for, or the one it merged into.",
      "example": "ctb_5d1f0e4a"
    },
    "name": {
      "type": "string",
      "description": "Display name.",
      "example": "James S. A. Corey"
    },
    "store": {
      "type": "object",
      "description": "What a store says about the person.",
      "required": [
        "filling"
      ],
      "properties": {
        "description": {
          "type": [
            "string",
            "null"
          ],
          "description": "The store's description or biography, whole.",
          "example": "Humanity has colonized the solar system."
        },
        "image_path": {
          "type": [
            "string",
            "null"
          ],
          "description": "Same-origin path of the store's image (a series cover or a photo).",
          "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
        },
        "page_url": {
          "type": [
            "string",
            "null"
          ],
          "description": "The store's own page; absent for a caller who may not see store\nlinks.",
          "example": "https://www.audible.com/series/B0123"
        },
        "source": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront id of the store the text and the page are from, as a store\ncard's `source` names it, or its PluginKey when that store is no\nlonger registered here; absent when no store has said anything yet.",
          "example": "audible"
        },
        "book_count": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int32",
          "description": "How many books the store lists in the series (or by the person).",
          "example": 9,
          "minimum": 0
        },
        "filling": {
          "type": "boolean",
          "description": "True while a catalog fill queued for this page has not finished:\nread the page again when the caller's jobs change.",
          "example": false
        }
      }
    },
    "about": {
      "type": "object",
      "description": "Their biography and picture, with where each came from.",
      "required": [
        "filling",
        "editable"
      ],
      "properties": {
        "biography": {
          "oneOf": [
            {
              "type": "object",
              "description": "The biography; absent when no source has one.",
              "required": [
                "text"
              ],
              "properties": {
                "text": {
                  "type": "string",
                  "description": "The biography as plain text; a blank line separates paragraphs.",
                  "example": "James S. A. Corey is the pen name of Daniel Abraham and Ty Franck."
                },
                "source": {
                  "oneOf": [
                    {
                      "type": "object",
                      "description": "Where it came from; absent for one this library wrote.",
                      "required": [
                        "provider"
                      ],
                      "properties": {
                        "provider": {
                          "type": "string",
                          "description": "PluginKey of the store or metadata provider that gave it.",
                          "example": "wikipedia"
                        },
                        "name": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Who wrote or publishes it, as the provider names them; for a store's\nown text, the store's name. Absent when that store is no longer\nregistered here.",
                          "example": "Wikipedia"
                        },
                        "url": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The page it was read from. A store's page is absent for a caller\nwho may not see store links.",
                          "example": "https://en.wikipedia.org/w/index.php?title=James_S._A._Corey&oldid=1"
                        },
                        "credit": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Who made the picture, when the source says; show it with the\npicture.",
                          "example": "Gage Skidmore"
                        },
                        "licence": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "The licence it is shared under: an SPDX identifier for a biography,\na plain name for a picture.",
                          "example": "CC-BY-SA-4.0"
                        }
                      }
                    },
                    {
                      "type": "null"
                    }
                  ]
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "picture": {
          "oneOf": [
            {
              "type": "object",
              "description": "The picture; absent when no source has one.",
              "required": [
                "image_path",
                "source"
              ],
              "properties": {
                "image_path": {
                  "type": "string",
                  "description": "Same-origin path of the picture.",
                  "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
                },
                "source": {
                  "type": "object",
                  "description": "Where it came from.",
                  "required": [
                    "provider"
                  ],
                  "properties": {
                    "provider": {
                      "type": "string",
                      "description": "PluginKey of the store or metadata provider that gave it.",
                      "example": "wikipedia"
                    },
                    "name": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Who wrote or publishes it, as the provider names them; for a store's\nown text, the store's name. Absent when that store is no longer\nregistered here.",
                      "example": "Wikipedia"
                    },
                    "url": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "The page it was read from. A store's page is absent for a caller\nwho may not see store links.",
                      "example": "https://en.wikipedia.org/w/index.php?title=James_S._A._Corey&oldid=1"
                    },
                    "credit": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "Who made the picture, when the source says; show it with the\npicture.",
                      "example": "Gage Skidmore"
                    },
                    "licence": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "The licence it is shared under: an SPDX identifier for a biography,\na plain name for a picture.",
                      "example": "CC-BY-SA-4.0"
                    }
                  }
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "filling": {
          "type": "boolean",
          "description": "True while a lookup queued for this page has not finished: read the\npage again when the caller's jobs change.",
          "example": false
        },
        "editable": {
          "type": "boolean",
          "description": "True when the caller may write this library's own biography\n(`PUT /api/contributors/{id}/biography`).",
          "example": true
        }
      }
    },
    "held": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One work in a page of `GET /api/library/works`.",
        "required": [
          "id",
          "kind",
          "title",
          "formats",
          "held_formats",
          "acquire_status",
          "edition_count",
          "holding_count",
          "added_at",
          "acquirable_editions",
          "narrators",
          "stores"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Work id.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "kind": {
            "type": "string",
            "description": "Book or podcast.",
            "enum": [
              "book",
              "podcast"
            ]
          },
          "title": {
            "type": "string",
            "description": "Display title.",
            "example": "The Left Hand of Darkness"
          },
          "authors": {
            "type": [
              "string",
              "null"
            ],
            "description": "Authors (hosts for a podcast), joined for display.",
            "example": "Ursula K. Le Guin"
          },
          "series": {
            "type": [
              "string",
              "null"
            ],
            "description": "First series the work belongs to.",
            "example": "Hainish Cycle"
          },
          "series_position": {
            "type": [
              "string",
              "null"
            ],
            "description": "Position in `series`, as the store gave it.",
            "example": "4"
          },
          "cover_edition_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "The edition whose cover the list shows.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "cover_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Same-origin path of that cover, when it has one.",
            "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
          },
          "formats": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work is read or listened to as: a tab of the Library, and a\nchoice on a book's page.",
              "enum": [
                "audiobook",
                "podcast",
                "ebook",
                "comic",
                "print"
              ]
            },
            "description": "The formats the work exists in, as far as the library knows, in the\norder of the Library's tabs."
          },
          "held_formats": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work is read or listened to as: a tab of the Library, and a\nchoice on a book's page.",
              "enum": [
                "audiobook",
                "podcast",
                "ebook",
                "comic",
                "print"
              ]
            },
            "description": "Those of `formats` the library has: someone holds an edition in it,\nor one was acquired."
          },
          "acquire_status": {
            "type": "string",
            "description": "The furthest acquire state any edition reached. A list asked for one\n`format` answers this, `acquirable_editions` and `length_minutes` for\nthe editions in it alone.",
            "enum": [
              "not_acquired",
              "queued",
              "downloading",
              "acquired",
              "error"
            ]
          },
          "edition_count": {
            "type": "integer",
            "format": "int64",
            "description": "How many editions the work has.",
            "example": 2,
            "minimum": 0
          },
          "holding_count": {
            "type": "integer",
            "format": "int64",
            "description": "How many holdings the work's listings have.",
            "example": 3,
            "minimum": 0
          },
          "added_at": {
            "type": "string",
            "description": "RFC 3339 time of the newest holding.",
            "example": "2026-11-14T09:30:00.000000Z"
          },
          "length_minutes": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Runtime in minutes of the longest held edition, when known.",
            "example": 1212,
            "minimum": 0
          },
          "purchased_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "RFC 3339 time of the newest purchase a store reported.",
            "example": "2024-03-02T18:04:11Z"
          },
          "acquirable_editions": {
            "type": "integer",
            "format": "int64",
            "description": "How many held editions an acquire would still queue: neither\nacquired, queued nor downloading. The library offers Acquire while\nit is above 0, even when `acquire_status` is `acquired` (an acquired\naudio edition beside a held ebook, or a second narration).",
            "example": 1,
            "minimum": 0
          },
          "narrators": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Narrators of the recordings the library holds, by name.",
            "example": [
              "George Guidall"
            ]
          },
          "stores": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The stores the work is held through: the id of the deployed\nstorefront (what store names and icons are looked up by), or the\nplugin key of one that is not deployed on this node.",
            "example": [
              "audible"
            ]
          },
          "listening": {
            "oneOf": [
              {
                "type": "object",
                "description": "How far the caller is in the work; absent when they have not\nstarted it, and for a caller with no listening of their own.",
                "required": [
                  "is_finished",
                  "is_started"
                ],
                "properties": {
                  "is_finished": {
                    "type": "boolean",
                    "description": "Whether they finished the work: marked so here, or finished in a\nconnected player and not marked unfinished since.",
                    "example": false
                  },
                  "is_started": {
                    "type": "boolean",
                    "description": "Whether they have played any of it, here or in a connected player.\nTrue without a `position_ms` when that player only told the share\nof the work they are through.",
                    "example": true
                  },
                  "position_ms": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Milliseconds from the start of the edition they last played to\nwhere they are; absent once they reached its end.",
                    "example": 5400000,
                    "minimum": 0
                  },
                  "duration_ms": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "That edition's runtime in milliseconds, once a player reported it.",
                    "example": 40920000,
                    "minimum": 0
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "taste_match": {
            "oneOf": [
              {
                "type": "integer",
                "format": "int32",
                "description": "How well the work goes with the caller's taste, 0 to 100, as their\nshelves rank it; absent when that is not known.",
                "example": 83,
                "maximum": 100,
                "minimum": 0
              },
              {
                "type": "null"
              }
            ]
          }
        }
      },
      "description": "Their books the library holds, by title."
    },
    "series": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series on a person page.",
        "required": [
          "id",
          "name",
          "work_ids"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The series' id.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          },
          "work_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The person's books in it that the page shows, each one of `held` or\n`others`.",
            "example": [
              "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
            ]
          }
        }
      },
      "description": "The series of their books, by name."
    },
    "others": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One ranked recommendation (typically an unowned storefront title).",
        "required": [
          "title",
          "score",
          "reasons",
          "purchase_hints",
          "from_request"
        ],
        "properties": {
          "work_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
            "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
          },
          "title": {
            "type": "string",
            "description": "Display title as shown on the storefront or library card.",
            "example": "The Left Hand of Darkness"
          },
          "authors": {
            "type": [
              "string",
              "null"
            ],
            "description": "Comma-separated author names when the storefront provides them.",
            "example": "Ursula K. Le Guin"
          },
          "narrators": {
            "type": [
              "string",
              "null"
            ],
            "description": "Comma-separated narrator names when known.",
            "example": "George Guidall"
          },
          "series": {
            "type": [
              "string",
              "null"
            ],
            "description": "Series name when the title belongs to a named series.",
            "example": "Hainish Cycle"
          },
          "series_index": {
            "type": [
              "string",
              "null"
            ],
            "description": "Position within the series (e.g. `1`, `1.5`) when known.",
            "example": "4"
          },
          "asin": {
            "type": [
              "string",
              "null"
            ],
            "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
            "example": "B002V0QK4C"
          },
          "isbn": {
            "type": [
              "string",
              "null"
            ],
            "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
            "example": "9780441478125"
          },
          "score": {
            "type": "number",
            "format": "double",
            "description": "Ranking score (higher is better); units are algorithm-specific.",
            "example": 120.87
          },
          "reasons": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Short human-readable explanations for why this item was ranked here.",
            "example": [
              "wishlisted by 3 people",
              "matches liked author (Ursula K. Le Guin)"
            ]
          },
          "purchase_hints": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A purchase / catalog availability hint (optionally priced at view time).",
              "required": [
                "source",
                "product_id"
              ],
              "properties": {
                "source": {
                  "type": "string",
                  "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                  "example": "libro"
                },
                "product_id": {
                  "type": "string",
                  "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                  "example": "9780441478125"
                },
                "title": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display title as shown on the storefront or library card.",
                  "example": "The Left Hand of Darkness"
                },
                "url": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Absolute HTTPS URL.",
                  "example": "https://libro.fm/audiobooks/9780441478125"
                },
                "price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                  "example": 1499
                },
                "currency": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                  "example": "USD"
                },
                "price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display string from the store (`$2.99`, `FREE`, …).",
                  "example": "$14.99"
                },
                "list_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Non-member / list price in integer cents when known.",
                  "example": 2999
                },
                "list_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable list price from the storefront.",
                  "example": "$29.99"
                },
                "member_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Member / credit price in integer cents when known.",
                  "example": 1499
                },
                "member_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Human-readable member price from the storefront.",
                  "example": "$14.99"
                },
                "regular_price_cents": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                  "example": 2999
                },
                "regular_price_label": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The store's text for the usual price.",
                  "example": "$29.99"
                },
                "sale_ends_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the sale ends, when the store says.",
                  "example": "2027-01-02T23:59:59Z"
                },
                "credit_price": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "What the title costs in the store's credits, when it states that.",
                  "example": 1
                },
                "credits_accepted": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                  "example": true
                },
                "priced_at": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "format": "date-time",
                  "description": "When the store quoted these prices.",
                  "example": "2026-12-27T17:30:00Z"
                }
              }
            },
            "description": "Buy / open-in-store links with optional member vs list pricing."
          },
          "from_request": {
            "type": "boolean",
            "description": "True when sourced from an open title request rather than storefront discovery.",
            "example": true
          },
          "request_uuid": {
            "type": [
              "string",
              "null"
            ],
            "description": "Wishlist / title-request UUID when this card came from a request.",
            "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
          },
          "recording": {
            "oneOf": [
              {
                "type": "object",
                "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
                "required": [
                  "kind",
                  "abridged"
                ],
                "properties": {
                  "kind": {
                    "type": "string",
                    "description": "How the recording realises the work.",
                    "enum": [
                      "narration",
                      "dramatisation",
                      "original_audio",
                      "text",
                      "graphic"
                    ]
                  },
                  "abridged": {
                    "type": "boolean",
                    "description": "True for an abridged recording.",
                    "example": false
                  },
                  "language": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                    "example": "en"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "own_track_only": {
            "type": "boolean",
            "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
            "example": false
          },
          "folded_request_uuids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
            "example": [
              "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
            ]
          },
          "candidate_source": {
            "type": [
              "string",
              "null"
            ],
            "description": "Storefront that proposed this title (`audible`, `libro`, …).",
            "example": "libro"
          },
          "candidate_product_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "Storefront product id of the edition that produced this card.",
            "example": "9780441478125"
          },
          "store_editions": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One storefront edition of a work (for multi-store purchase links).",
              "required": [
                "source",
                "product_id"
              ],
              "properties": {
                "source": {
                  "type": "string",
                  "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                  "example": "libro"
                },
                "product_id": {
                  "type": "string",
                  "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                  "example": "9780441478125"
                }
              }
            },
            "description": "All known storefront editions (for multi-store purchase links)."
          },
          "seed_categories": {
            "type": [
              "string",
              "null"
            ],
            "description": "Categories/subjects copied from the taste seed that produced this hit.",
            "example": "Science Fiction & Fantasy > Science Fiction"
          },
          "categories": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
            "example": [
              "finish_series",
              "author"
            ]
          },
          "work_key": {
            "type": "string",
            "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
            "example": "isbn:9780441478125"
          },
          "cover_url": {
            "type": [
              "string",
              "null"
            ],
            "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
            "example": "https://images.example.com/covers/9780441478125.jpg"
          },
          "cover_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
            "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
          },
          "taste_match": {
            "oneOf": [
              {
                "type": "integer",
                "format": "int32",
                "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
                "example": 83,
                "maximum": 100,
                "minimum": 0
              },
              {
                "type": "null"
              }
            ]
          },
          "subtitle": {
            "type": [
              "string",
              "null"
            ],
            "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
            "example": "A Hainish Novel"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
            "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
          },
          "publisher": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publisher imprint as reported by the catalog.",
            "example": "Blackstone Publishing"
          },
          "length_minutes": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Audiobook runtime in whole minutes when known.",
            "example": 560
          },
          "published_at": {
            "type": [
              "string",
              "null"
            ],
            "description": "Publication date string from the catalog (ISO or storefront format).",
            "example": "2005-06-21"
          },
          "genres": {
            "type": [
              "string",
              "null"
            ],
            "description": "Candidate genres (not taste-seed `seed_categories`).",
            "example": "Science Fiction, Classics"
          },
          "language": {
            "type": [
              "string",
              "null"
            ],
            "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
            "example": "en"
          },
          "is_explicit": {
            "type": [
              "boolean",
              "null"
            ],
            "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
            "example": false
          },
          "wishers": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "Compact wisher shown on the global queue (avatar + label).",
              "properties": {
                "user_id": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "First-party `users.id` when the portal identity is linked.",
                  "example": 7
                },
                "identity_id": {
                  "type": [
                    "integer",
                    "null"
                  ],
                  "format": "int64",
                  "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                  "example": 7
                },
                "display_name": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Display name, identity label, or `\"Operator\"`.",
                  "example": "Dana Reader"
                },
                "login_name": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Local login name when the first-party user has one.",
                  "example": "dana"
                },
                "operator": {
                  "type": "boolean",
                  "description": "True when the wish came from the operator token (no portal user).",
                  "example": false
                },
                "has_avatar": {
                  "type": "boolean",
                  "description": "True when an uploaded avatar file exists (filled by the daemon).",
                  "example": true
                },
                "avatar_source": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Explicit picture choice when the user has set one.",
                  "example": "upload"
                },
                "gravatar_hash": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "SHA-256 hex of the contact email for Gravatar.",
                  "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
                },
                "picture_url": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "HTTPS picture from the wishing identity, when any.",
                  "example": "https://accounts.example.com/u/dana/picture.png"
                },
                "picture_path": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                  "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
                }
              }
            },
            "description": "Distinct people who have this title on an open wishlist."
          },
          "wish_count": {
            "type": "integer",
            "format": "int64",
            "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
            "example": 3
          },
          "seed_title": {
            "type": [
              "string",
              "null"
            ],
            "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
            "example": "Dune"
          },
          "starter_genre": {
            "type": [
              "string",
              "null"
            ],
            "description": "Starter genre this card was browsed from while the taste was thin.",
            "example": "Science Fiction"
          },
          "available_through": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One branch a title is available through.",
              "required": [
                "work_id",
                "node_id",
                "store",
                "product_id"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                },
                "node_id": {
                  "type": "string",
                  "description": "The branch node id.",
                  "example": "node-7f3a"
                },
                "owner_name": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                  "example": "Riley"
                },
                "store": {
                  "type": "string",
                  "description": "The store the branch has the book from.",
                  "example": "audible"
                },
                "product_id": {
                  "type": "string",
                  "description": "The store's product id of the branch's copy.",
                  "example": "B002V0QK4C"
                }
              }
            },
            "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
          }
        }
      },
      "description": "Their other books the pool knows, newest first. A book sold in one\nof the caller's languages is shown as sold in it."
    },
    "other_languages": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "The books of a person page in one language the caller does not read.",
        "required": [
          "language",
          "work_ids"
        ],
        "properties": {
          "language": {
            "type": "string",
            "description": "Normalized language code.",
            "example": "es"
          },
          "work_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The works in it, each one of `held` or `others`, by id.",
            "example": [
              "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
            ]
          }
        }
      },
      "description": "The books of `held` and `others` in languages the caller does not\nread, one group a language, most books first. The caller's languages\nare those of their Discover shelves: the one chosen in Preferences,\nelse the ones they listen in. A book in none of the groups is in one\nof them, or in a language no store gave."
    },
    "recordings": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "What one work of a person page is recorded as, so its one card can name\nevery form of it.",
        "required": [
          "work_id",
          "recordings"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work, one of `held` or `others`.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "recordings": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One kind of recording of a work, with how many there are of it.",
              "required": [
                "recording",
                "count",
                "held",
                "other_language"
              ],
              "properties": {
                "recording": {
                  "type": "object",
                  "description": "The kind, whether it is abridged, and its language.",
                  "required": [
                    "kind",
                    "abridged"
                  ],
                  "properties": {
                    "kind": {
                      "type": "string",
                      "description": "How the recording realises the work.",
                      "enum": [
                        "narration",
                        "dramatisation",
                        "original_audio",
                        "text",
                        "graphic"
                      ]
                    },
                    "abridged": {
                      "type": "boolean",
                      "description": "True for an abridged recording.",
                      "example": false
                    },
                    "language": {
                      "type": [
                        "string",
                        "null"
                      ],
                      "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                      "example": "en"
                    }
                  }
                },
                "count": {
                  "type": "integer",
                  "description": "Recordings of the kind the library holds or a store sells: two\nnarrators' readings are two.",
                  "example": 2,
                  "minimum": 0
                },
                "held": {
                  "type": "boolean",
                  "description": "Whether the library holds one of them.",
                  "example": true
                },
                "other_language": {
                  "type": "boolean",
                  "description": "Whether it is in a language the caller does not read.",
                  "example": false
                }
              }
            },
            "description": "Its kinds of recording, the ones the library holds first."
          }
        }
      },
      "description": "What the works of `held` and `others` are recorded as, by work id:\neach work is listed once above, whatever forms it comes in. A work\nwhose recordings are of no known kind is left out."
    },
    "works": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A person's part in one work of their page.",
        "required": [
          "work_id",
          "roles",
          "formats"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The work, one of `held` or `others`.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "roles": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a person did in a work.",
              "enum": [
                "author",
                "narrator"
              ]
            },
            "description": "What they did in it; both for an author who reads their own book."
          },
          "formats": {
            "type": "array",
            "items": {
              "type": "string",
              "description": "What a work is read or listened to as: a tab of the Library, and a\nchoice on a book's page.",
              "enum": [
                "audiobook",
                "podcast",
                "ebook",
                "comic",
                "print"
              ]
            },
            "description": "The formats the library or a store has it in, in the order of the\nformat tabs; empty when none is known."
          }
        }
      },
      "description": "What they did in each work of `held` and `others`, and the formats it\ncomes in, by work id. A page sorts its books by these: what someone\nwrote, what they only read, and their comics and podcasts."
    },
    "read_by": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A person a page names with a count of shared books.",
        "required": [
          "id",
          "name",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The person's id.",
            "example": "ctb_5d1f0e4a"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "Jefferson Mays"
          },
          "works": {
            "type": "integer",
            "description": "Books on the page they are credited on.",
            "example": 9,
            "minimum": 0
          }
        }
      },
      "description": "The narrators of the works they wrote, most works first, without\nthemselves."
    },
    "reads": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A person a page names with a count of shared books.",
        "required": [
          "id",
          "name",
          "works"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The person's id.",
            "example": "ctb_5d1f0e4a"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "Jefferson Mays"
          },
          "works": {
            "type": "integer",
            "description": "Books on the page they are credited on.",
            "example": 9,
            "minimum": 0
          }
        }
      },
      "description": "The authors of the works they read, most works first, without\nthemselves."
    },
    "genres": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One genre row of a narrator's page.",
        "required": [
          "name",
          "work_ids"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The genre label.",
            "example": "Science Fiction"
          },
          "work_ids": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "The works of `others` in it, in their order there.",
            "example": [
              "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
            ]
          }
        }
      },
      "description": "The top genres of `others`, for someone who reads more than they\nwrite; empty for anyone else."
    },
    "follow": {
      "oneOf": [
        {
          "type": "object",
          "description": "The caller's follow of the person; absent when they do not follow\nthem.",
          "required": [
            "kind",
            "id",
            "name",
            "notify",
            "created_at"
          ],
          "properties": {
            "kind": {
              "type": "string",
              "description": "What is followed.",
              "enum": [
                "series",
                "person"
              ]
            },
            "id": {
              "type": "string",
              "description": "The `series` or `contributors` id followed (the survivor, when the\nid followed was merged since).",
              "example": "8f3c2a1e-5b7d-4c9a-9e2f-1a0b3c4d5e6f"
            },
            "name": {
              "type": "string",
              "description": "Its name as the library keeps it.",
              "example": "The Murderbot Diaries"
            },
            "notify": {
              "type": "boolean",
              "description": "Whether a new title sends the person a notification. Only a person\nwith a patron account receives them; the operator and a sign-in\nwith no patron behind it get none.",
              "example": true
            },
            "wish_track": {
              "type": [
                "string",
                "null"
              ],
              "description": "For a series: the recording track key every entry is wished for in\n(`narration:full:en`); absent when the follow wishes for nothing.",
              "example": "narration:full:en"
            },
            "created_at": {
              "type": "string",
              "description": "RFC 3339 time the follow was made.",
              "example": "2026-12-07T12:00:00Z"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "taste_match": {
      "oneOf": [
        {
          "type": "integer",
          "format": "int32",
          "description": "How well the person's books go with the caller's taste together, 0 to 100:\nthe average of the matches known among `held` and `others`; absent\nwhen fewer than two are.",
          "example": 83,
          "maximum": 100,
          "minimum": 0
        },
        {
          "type": "null"
        }
      ]
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such person, or the caller's scope hides them.

```json
{
  "error": "person not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/contributors/{id}/similar`

Lists the people most like one, and what their books are known for.

Two people are alike when the books they wrote are, taken together, as
the library's embedding model reads them. Someone with more books read
than written is measured by the ones they read, against other
narrators; `role` says which, and what they are known for is told from
the same books. Someone most of
whose books are also this person's is left out. Otherwise as
`GET /api/series/{id}/similar`.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `id` (path) *string*, **required** — The person's id; an id a merge retired reads the person it merged into.

### Responses

- `200` — What their books are known for, and the similar people or why there are none. Body: [`SimilarEntitiesJson`](schemas.md#similarentitiesjson) (`application/json`)
  - `role` *[`PersonRoleJson`](schemas.md#personrolejson) or null* — What a person is compared as: the role with more of their books, author when both have as many. Absent for a series.
  - `known_for` *[`KnownFor`](schemas.md#knownfor)*, **required** — Genres and themes its books share, best first. Given whatever `state` is.
  - `state` *[`MeaningState`](schemas.md#meaningstate)*, **required** — `ready` when `similar` was looked up; otherwise why it is empty.
  - `pending` *boolean*, **required** — Whether store books are still being read by the model: asking again in a few seconds may list more.
  - `similar` *array of [`SimilarEntityJson`](schemas.md#similarentityjson)*, **required** — The most alike in the library and at the stores, closest first, at most 12.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No such person, or the caller's scope hides them. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/contributors/<id>/similar' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/contributors/<id>/similar' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/contributors/<id>/similar",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/contributors/<id>/similar", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/contributors/<id>/similar")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: What their books are known for, and the similar people or why there are none.

```json
{
  "role": "author",
  "known_for": {
    "genres": [
      {
        "id": "space-opera",
        "label": "Space Opera",
        "work_ids": [
          "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
        ]
      }
    ],
    "themes": [
      {
        "id": "space-opera",
        "label": "Space Opera",
        "work_ids": [
          "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
        ]
      }
    ]
  },
  "state": "ready",
  "pending": false,
  "similar": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "Red Rising",
      "authors": [
        {
          "id": "ser_923b1b33f6d5e7adca185a308b05436c",
          "name": "The Expanse"
        }
      ],
      "image_path": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ",
      "books": 6,
      "held": 2,
      "taste_match": 78,
      "covers": [
        {
          "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
          "title": "Leviathan Wakes"
        }
      ],
      "shared": [
        "Space Opera",
        "Military Science Fiction"
      ]
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "What a series or person is known for, and the ones most like it.",
  "required": [
    "known_for",
    "state",
    "pending",
    "similar"
  ],
  "properties": {
    "role": {
      "oneOf": [
        {
          "type": "string",
          "description": "What a person is compared as: the role with more of their books,\nauthor when both have as many. Absent for a series.",
          "enum": [
            "author",
            "narrator"
          ]
        },
        {
          "type": "null"
        }
      ]
    },
    "known_for": {
      "type": "object",
      "description": "Genres and themes its books share, best first. Given whatever\n`state` is.",
      "required": [
        "genres",
        "themes"
      ],
      "properties": {
        "genres": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A genre or theme the books of a series or person are known for.",
            "required": [
              "label",
              "work_ids"
            ],
            "properties": {
              "id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The genre concept's id, which `genre` of `GET /api/library/works`\ntakes; absent for a theme read from the books' descriptions.",
                "example": "space-opera"
              },
              "label": {
                "type": "string",
                "description": "The name shown.",
                "example": "Space Opera"
              },
              "work_ids": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "The works of the series or person that carry it.",
                "example": [
                  "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                ]
              }
            }
          },
          "description": "Genres, at most 4."
        },
        "themes": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A genre or theme the books of a series or person are known for.",
            "required": [
              "label",
              "work_ids"
            ],
            "properties": {
              "id": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The genre concept's id, which `genre` of `GET /api/library/works`\ntakes; absent for a theme read from the books' descriptions.",
                "example": "space-opera"
              },
              "label": {
                "type": "string",
                "description": "The name shown.",
                "example": "Space Opera"
              },
              "work_ids": {
                "type": "array",
                "items": {
                  "type": "string"
                },
                "description": "The works of the series or person that carry it.",
                "example": [
                  "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                ]
              }
            }
          },
          "description": "Themes, at most 6."
        }
      }
    },
    "state": {
      "type": "string",
      "description": "`ready` when `similar` was looked up; otherwise why it is empty.",
      "enum": [
        "ready",
        "no_model",
        "embedding"
      ]
    },
    "pending": {
      "type": "boolean",
      "description": "Whether store books are still being read by the model: asking again\nin a few seconds may list more.",
      "example": false
    },
    "similar": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person like the one asked about.",
        "required": [
          "id",
          "name",
          "authors",
          "books",
          "held",
          "covers",
          "shared"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The id its page is opened with.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "Red Rising"
          },
          "authors": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A series or person, as a page links to it.",
              "required": [
                "id",
                "name"
              ],
              "properties": {
                "id": {
                  "type": "string",
                  "description": "The library's id for the series or person.",
                  "example": "ser_923b1b33f6d5e7adca185a308b05436c"
                },
                "name": {
                  "type": "string",
                  "description": "Display name.",
                  "example": "The Expanse"
                }
              }
            },
            "description": "A series' authors, most books first; empty for a person."
          },
          "image_path": {
            "type": [
              "string",
              "null"
            ],
            "description": "Path of a person's picture on this server; absent for a series and\nwhen no source has one.",
            "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
          },
          "books": {
            "type": "integer",
            "description": "Its books the caller may see, in the library and at the stores.",
            "example": 6,
            "minimum": 0
          },
          "held": {
            "type": "integer",
            "description": "How many of those the library holds.",
            "example": 2,
            "minimum": 0
          },
          "taste_match": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int32",
            "description": "How well its books match the caller's taste, 0 to 100: the average\nof those of them with a known match; absent with fewer than two.",
            "example": 78,
            "minimum": 0
          },
          "covers": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "A cover of a similar series' or person's books.",
              "required": [
                "work_id",
                "title"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The library's id of the work.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                },
                "title": {
                  "type": "string",
                  "description": "The book's title.",
                  "example": "Leviathan Wakes"
                },
                "cover_path": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "Path of its cover on this server; absent when there is none.",
                  "example": "/api/covers/eyJ1IjoiaHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGcifQ"
                }
              }
            },
            "description": "Up to five of its books for their covers: a series' in reading\norder, a person's with the library's own first."
          },
          "shared": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Genres and themes both are known for, at most three: why they are\nalike. Empty when they are only close in meaning.",
            "example": [
              "Space Opera",
              "Military Science Fiction"
            ]
          }
        }
      },
      "description": "The most alike in the library and at the stores, closest first, at\nmost 12."
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No such person, or the caller's scope hides them.

```json
{
  "error": "person not found"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/works/{work_id}/entities`

Reads the series, authors and narrators of one work, so a card or a
title can link its names to their pages.

Names the caller's scope hides are left out, and a work the scope hides
(a held work outside it, or an unheld one whose store card it refuses)
reads as three empty lists, as does a work with no names.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `work_id` (path) *string*, **required** — The work's id, as a card or a Library row gives it.

### Responses

- `200` — The work's series and people. Body: [`WorkEntitiesJson`](schemas.md#workentitiesjson) (`application/json`)
  - `series` *array of [`EntityLinkJson`](schemas.md#entitylinkjson)*, **required** — The work's series.
  - `authors` *array of [`EntityLinkJson`](schemas.md#entitylinkjson)*, **required** — Its authors (on the work, a recording or an edition).
  - `narrators` *array of [`EntityLinkJson`](schemas.md#entitylinkjson)*, **required** — Its narrators.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/works/<work_id>/entities' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/works/<work_id>/entities' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/works/<work_id>/entities",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/works/<work_id>/entities", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/works/<work_id>/entities")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The work's series and people.

```json
{
  "series": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse"
    }
  ],
  "authors": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse"
    }
  ],
  "narrators": [
    {
      "id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "`GET /api/works/{work_id}/entities`.",
  "required": [
    "series",
    "authors",
    "narrators"
  ],
  "properties": {
    "series": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person, as a page links to it.",
        "required": [
          "id",
          "name"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The library's id for the series or person.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          }
        }
      },
      "description": "The work's series."
    },
    "authors": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person, as a page links to it.",
        "required": [
          "id",
          "name"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The library's id for the series or person.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          }
        }
      },
      "description": "Its authors (on the work, a recording or an edition)."
    },
    "narrators": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series or person, as a page links to it.",
        "required": [
          "id",
          "name"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The library's id for the series or person.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Display name.",
            "example": "The Expanse"
          }
        }
      },
      "description": "Its narrators."
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/works/{work_id}/card`

Reads how the stores list a work, from the shared listing pool; no store
is asked.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `work_id` (path) *string*, **required** — The work's id, as a card or a wish gives it.

### Responses

- `200` — The work as the stores list it. Body: [`StoreBookJson`](schemas.md#storebookjson) (`application/json`)
  - `held` *boolean*, **required** — Whether the library holds the card's work (`card.work_id`), so the book has a library page (`GET /api/library/works/{id}`).
  - `recording_held` *boolean*, **required** — Whether the library holds the kind of recording the address names: false for a dramatised edition of a book held only as a narration, which can still be wished for. An address that names a work, or a recording whose kind is not known, answers the same as `held`.
  - `card` *[`Recommendation`](schemas.md#recommendation)*, **required** — The book as the stores list it, with the prices they gave.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No store lists the work, or it is outside the caller's scope. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/works/<work_id>/card' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/works/<work_id>/card' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/works/<work_id>/card",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/works/<work_id>/card", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/works/<work_id>/card")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The work as the stores list it.

```json
{
  "held": false,
  "recording_held": false,
  "card": {
    "work_id": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c",
    "title": "The Left Hand of Darkness",
    "authors": "Ursula K. Le Guin",
    "narrators": "George Guidall",
    "series": "Hainish Cycle",
    "series_index": "4",
    "asin": "B002V0QK4C",
    "isbn": "9780441478125",
    "score": 120.87,
    "reasons": [
      "wishlisted by 3 people",
      "matches liked author (Ursula K. Le Guin)"
    ],
    "purchase_hints": [
      {
        "source": "libro",
        "product_id": "9780441478125",
        "title": "The Left Hand of Darkness",
        "url": "https://libro.fm/audiobooks/9780441478125",
        "price_cents": 1499,
        "currency": "USD",
        "price_label": "$14.99",
        "list_price_cents": 2999,
        "list_price_label": "$29.99",
        "member_price_cents": 1499,
        "member_price_label": "$14.99",
        "regular_price_cents": 2999,
        "regular_price_label": "$29.99",
        "sale_ends_at": "2027-01-02T23:59:59Z",
        "credit_price": 1,
        "credits_accepted": true,
        "priced_at": "2026-12-27T17:30:00Z"
      }
    ],
    "from_request": true,
    "request_uuid": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c",
    "recording": {
      "kind": "narration",
      "abridged": false,
      "language": "en"
    },
    "own_track_only": false,
    "folded_request_uuids": [
      "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
    ],
    "candidate_source": "libro",
    "candidate_product_id": "9780441478125",
    "store_editions": [
      {
        "source": "libro",
        "product_id": "9780441478125"
      }
    ],
    "seed_categories": "Science Fiction & Fantasy > Science Fiction",
    "categories": [
      "finish_series",
      "author"
    ],
    "work_key": "isbn:9780441478125",
    "cover_url": "https://images.example.com/covers/9780441478125.jpg",
    "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
    "taste_match": 83,
    "subtitle": "A Hainish Novel",
    "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
    "publisher": "Blackstone Publishing",
    "length_minutes": 560,
    "published_at": "2005-06-21",
    "genres": "Science Fiction, Classics",
    "language": "en",
    "is_explicit": false,
    "wishers": [
      {
        "user_id": 7,
        "identity_id": 7,
        "display_name": "Dana Reader",
        "login_name": "dana",
        "operator": false,
        "has_avatar": true,
        "avatar_source": "upload",
        "gravatar_hash": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5",
        "picture_url": "https://accounts.example.com/u/dana/picture.png",
        "picture_path": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
      }
    ],
    "wish_count": 3,
    "seed_title": "Dune",
    "starter_genre": "Science Fiction",
    "available_through": [
      {
        "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
        "node_id": "node-7f3a",
        "owner_name": "Riley",
        "store": "audible",
        "product_id": "B002V0QK4C"
      }
    ]
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "The card of a book the stores sell.",
  "required": [
    "held",
    "recording_held",
    "card"
  ],
  "properties": {
    "held": {
      "type": "boolean",
      "description": "Whether the library holds the card's work (`card.work_id`), so the\nbook has a library page (`GET /api/library/works/{id}`).",
      "example": false
    },
    "recording_held": {
      "type": "boolean",
      "description": "Whether the library holds the kind of recording the address names:\nfalse for a dramatised edition of a book held only as a narration,\nwhich can still be wished for. An address that names a work, or a\nrecording whose kind is not known, answers the same as `held`.",
      "example": false
    },
    "card": {
      "type": "object",
      "description": "The book as the stores list it, with the prices they gave.",
      "required": [
        "title",
        "score",
        "reasons",
        "purchase_hints",
        "from_request"
      ],
      "properties": {
        "work_id": {
          "type": [
            "string",
            "null"
          ],
          "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
          "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
        },
        "title": {
          "type": "string",
          "description": "Display title as shown on the storefront or library card.",
          "example": "The Left Hand of Darkness"
        },
        "authors": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated author names when the storefront provides them.",
          "example": "Ursula K. Le Guin"
        },
        "narrators": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated narrator names when known.",
          "example": "George Guidall"
        },
        "series": {
          "type": [
            "string",
            "null"
          ],
          "description": "Series name when the title belongs to a named series.",
          "example": "Hainish Cycle"
        },
        "series_index": {
          "type": [
            "string",
            "null"
          ],
          "description": "Position within the series (e.g. `1`, `1.5`) when known.",
          "example": "4"
        },
        "asin": {
          "type": [
            "string",
            "null"
          ],
          "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
          "example": "B002V0QK4C"
        },
        "isbn": {
          "type": [
            "string",
            "null"
          ],
          "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
          "example": "9780441478125"
        },
        "score": {
          "type": "number",
          "format": "double",
          "description": "Ranking score (higher is better); units are algorithm-specific.",
          "example": 120.87
        },
        "reasons": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Short human-readable explanations for why this item was ranked here.",
          "example": [
            "wishlisted by 3 people",
            "matches liked author (Ursula K. Le Guin)"
          ]
        },
        "purchase_hints": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A purchase / catalog availability hint (optionally priced at view time).",
            "required": [
              "source",
              "product_id"
            ],
            "properties": {
              "source": {
                "type": "string",
                "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                "example": "libro"
              },
              "product_id": {
                "type": "string",
                "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                "example": "9780441478125"
              },
              "title": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display title as shown on the storefront or library card.",
                "example": "The Left Hand of Darkness"
              },
              "url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Absolute HTTPS URL.",
                "example": "https://libro.fm/audiobooks/9780441478125"
              },
              "price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                "example": 1499
              },
              "currency": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                "example": "USD"
              },
              "price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display string from the store (`$2.99`, `FREE`, …).",
                "example": "$14.99"
              },
              "list_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Non-member / list price in integer cents when known.",
                "example": 2999
              },
              "list_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Human-readable list price from the storefront.",
                "example": "$29.99"
              },
              "member_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Member / credit price in integer cents when known.",
                "example": 1499
              },
              "member_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Human-readable member price from the storefront.",
                "example": "$14.99"
              },
              "regular_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                "example": 2999
              },
              "regular_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The store's text for the usual price.",
                "example": "$29.99"
              },
              "sale_ends_at": {
                "type": [
                  "string",
                  "null"
                ],
                "format": "date-time",
                "description": "When the sale ends, when the store says.",
                "example": "2027-01-02T23:59:59Z"
              },
              "credit_price": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "What the title costs in the store's credits, when it states that.",
                "example": 1
              },
              "credits_accepted": {
                "type": [
                  "boolean",
                  "null"
                ],
                "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                "example": true
              },
              "priced_at": {
                "type": [
                  "string",
                  "null"
                ],
                "format": "date-time",
                "description": "When the store quoted these prices.",
                "example": "2026-12-27T17:30:00Z"
              }
            }
          },
          "description": "Buy / open-in-store links with optional member vs list pricing."
        },
        "from_request": {
          "type": "boolean",
          "description": "True when sourced from an open title request rather than storefront discovery.",
          "example": true
        },
        "request_uuid": {
          "type": [
            "string",
            "null"
          ],
          "description": "Wishlist / title-request UUID when this card came from a request.",
          "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
        },
        "recording": {
          "oneOf": [
            {
              "type": "object",
              "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
              "required": [
                "kind",
                "abridged"
              ],
              "properties": {
                "kind": {
                  "type": "string",
                  "description": "How the recording realises the work.",
                  "enum": [
                    "narration",
                    "dramatisation",
                    "original_audio",
                    "text",
                    "graphic"
                  ]
                },
                "abridged": {
                  "type": "boolean",
                  "description": "True for an abridged recording.",
                  "example": false
                },
                "language": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                  "example": "en"
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "own_track_only": {
          "type": "boolean",
          "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
          "example": false
        },
        "folded_request_uuids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
          "example": [
            "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
          ]
        },
        "candidate_source": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront that proposed this title (`audible`, `libro`, …).",
          "example": "libro"
        },
        "candidate_product_id": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront product id of the edition that produced this card.",
          "example": "9780441478125"
        },
        "store_editions": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One storefront edition of a work (for multi-store purchase links).",
            "required": [
              "source",
              "product_id"
            ],
            "properties": {
              "source": {
                "type": "string",
                "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                "example": "libro"
              },
              "product_id": {
                "type": "string",
                "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                "example": "9780441478125"
              }
            }
          },
          "description": "All known storefront editions (for multi-store purchase links)."
        },
        "seed_categories": {
          "type": [
            "string",
            "null"
          ],
          "description": "Categories/subjects copied from the taste seed that produced this hit.",
          "example": "Science Fiction & Fantasy > Science Fiction"
        },
        "categories": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
          "example": [
            "finish_series",
            "author"
          ]
        },
        "work_key": {
          "type": "string",
          "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
          "example": "isbn:9780441478125"
        },
        "cover_url": {
          "type": [
            "string",
            "null"
          ],
          "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
          "example": "https://images.example.com/covers/9780441478125.jpg"
        },
        "cover_path": {
          "type": [
            "string",
            "null"
          ],
          "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
          "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
        },
        "taste_match": {
          "oneOf": [
            {
              "type": "integer",
              "format": "int32",
              "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
              "example": 83,
              "maximum": 100,
              "minimum": 0
            },
            {
              "type": "null"
            }
          ]
        },
        "subtitle": {
          "type": [
            "string",
            "null"
          ],
          "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
          "example": "A Hainish Novel"
        },
        "description": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
          "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
        },
        "publisher": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher imprint as reported by the catalog.",
          "example": "Blackstone Publishing"
        },
        "length_minutes": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int64",
          "description": "Audiobook runtime in whole minutes when known.",
          "example": 560
        },
        "published_at": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publication date string from the catalog (ISO or storefront format).",
          "example": "2005-06-21"
        },
        "genres": {
          "type": [
            "string",
            "null"
          ],
          "description": "Candidate genres (not taste-seed `seed_categories`).",
          "example": "Science Fiction, Classics"
        },
        "language": {
          "type": [
            "string",
            "null"
          ],
          "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
          "example": "en"
        },
        "is_explicit": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
          "example": false
        },
        "wishers": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "Compact wisher shown on the global queue (avatar + label).",
            "properties": {
              "user_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "First-party `users.id` when the portal identity is linked.",
                "example": 7
              },
              "identity_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                "example": 7
              },
              "display_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display name, identity label, or `\"Operator\"`.",
                "example": "Dana Reader"
              },
              "login_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Local login name when the first-party user has one.",
                "example": "dana"
              },
              "operator": {
                "type": "boolean",
                "description": "True when the wish came from the operator token (no portal user).",
                "example": false
              },
              "has_avatar": {
                "type": "boolean",
                "description": "True when an uploaded avatar file exists (filled by the daemon).",
                "example": true
              },
              "avatar_source": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Explicit picture choice when the user has set one.",
                "example": "upload"
              },
              "gravatar_hash": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "SHA-256 hex of the contact email for Gravatar.",
                "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
              },
              "picture_url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "HTTPS picture from the wishing identity, when any.",
                "example": "https://accounts.example.com/u/dana/picture.png"
              },
              "picture_path": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
              }
            }
          },
          "description": "Distinct people who have this title on an open wishlist."
        },
        "wish_count": {
          "type": "integer",
          "format": "int64",
          "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
          "example": 3
        },
        "seed_title": {
          "type": [
            "string",
            "null"
          ],
          "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
          "example": "Dune"
        },
        "starter_genre": {
          "type": [
            "string",
            "null"
          ],
          "description": "Starter genre this card was browsed from while the taste was thin.",
          "example": "Science Fiction"
        },
        "available_through": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One branch a title is available through.",
            "required": [
              "work_id",
              "node_id",
              "store",
              "product_id"
            ],
            "properties": {
              "work_id": {
                "type": "string",
                "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
              },
              "node_id": {
                "type": "string",
                "description": "The branch node id.",
                "example": "node-7f3a"
              },
              "owner_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                "example": "Riley"
              },
              "store": {
                "type": "string",
                "description": "The store the branch has the book from.",
                "example": "audible"
              },
              "product_id": {
                "type": "string",
                "description": "The store's product id of the branch's copy.",
                "example": "B002V0QK4C"
              }
            }
          },
          "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
        }
      }
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: No store lists the work, or it is outside the caller's scope.

```json
{
  "error": "no such book at the stores"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/store-books/{store}/{product_id}`

Reads one store's product as a book: from the shared listing pool, with
the other stores' prices for the same recording, or, for a product the
pool does not have, from the store itself. The store's answer then joins
the pool, so the card names a work whose authors, narrators and series
have pages.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `store` (path) *string*, **required** — The storefront's id, as a card's `candidate_source` gives it.
- `product_id` (path) *string*, **required** — The store's own id for the product.

### Responses

- `200` — The book as the stores list it. Body: [`StoreBookJson`](schemas.md#storebookjson) (`application/json`)
  - `held` *boolean*, **required** — Whether the library holds the card's work (`card.work_id`), so the book has a library page (`GET /api/library/works/{id}`).
  - `recording_held` *boolean*, **required** — Whether the library holds the kind of recording the address names: false for a dramatised edition of a book held only as a narration, which can still be wished for. An address that names a work, or a recording whose kind is not known, answers the same as `held`.
  - `card` *[`Recommendation`](schemas.md#recommendation)*, **required** — The book as the stores list it, with the prices they gave.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The store does not know the product, did not answer, or the book is outside the caller's scope. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/store-books/<store>/<product_id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/store-books/<store>/<product_id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/store-books/<store>/<product_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/store-books/<store>/<product_id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/store-books/<store>/<product_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The book as the stores list it.

```json
{
  "held": false,
  "recording_held": false,
  "card": {
    "work_id": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c",
    "title": "The Left Hand of Darkness",
    "authors": "Ursula K. Le Guin",
    "narrators": "George Guidall",
    "series": "Hainish Cycle",
    "series_index": "4",
    "asin": "B002V0QK4C",
    "isbn": "9780441478125",
    "score": 120.87,
    "reasons": [
      "wishlisted by 3 people",
      "matches liked author (Ursula K. Le Guin)"
    ],
    "purchase_hints": [
      {
        "source": "libro",
        "product_id": "9780441478125",
        "title": "The Left Hand of Darkness",
        "url": "https://libro.fm/audiobooks/9780441478125",
        "price_cents": 1499,
        "currency": "USD",
        "price_label": "$14.99",
        "list_price_cents": 2999,
        "list_price_label": "$29.99",
        "member_price_cents": 1499,
        "member_price_label": "$14.99",
        "regular_price_cents": 2999,
        "regular_price_label": "$29.99",
        "sale_ends_at": "2027-01-02T23:59:59Z",
        "credit_price": 1,
        "credits_accepted": true,
        "priced_at": "2026-12-27T17:30:00Z"
      }
    ],
    "from_request": true,
    "request_uuid": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c",
    "recording": {
      "kind": "narration",
      "abridged": false,
      "language": "en"
    },
    "own_track_only": false,
    "folded_request_uuids": [
      "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
    ],
    "candidate_source": "libro",
    "candidate_product_id": "9780441478125",
    "store_editions": [
      {
        "source": "libro",
        "product_id": "9780441478125"
      }
    ],
    "seed_categories": "Science Fiction & Fantasy > Science Fiction",
    "categories": [
      "finish_series",
      "author"
    ],
    "work_key": "isbn:9780441478125",
    "cover_url": "https://images.example.com/covers/9780441478125.jpg",
    "cover_path": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA",
    "taste_match": 83,
    "subtitle": "A Hainish Novel",
    "description": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender.",
    "publisher": "Blackstone Publishing",
    "length_minutes": 560,
    "published_at": "2005-06-21",
    "genres": "Science Fiction, Classics",
    "language": "en",
    "is_explicit": false,
    "wishers": [
      {
        "user_id": 7,
        "identity_id": 7,
        "display_name": "Dana Reader",
        "login_name": "dana",
        "operator": false,
        "has_avatar": true,
        "avatar_source": "upload",
        "gravatar_hash": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5",
        "picture_url": "https://accounts.example.com/u/dana/picture.png",
        "picture_path": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
      }
    ],
    "wish_count": 3,
    "seed_title": "Dune",
    "starter_genre": "Science Fiction",
    "available_through": [
      {
        "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
        "node_id": "node-7f3a",
        "owner_name": "Riley",
        "store": "audible",
        "product_id": "B002V0QK4C"
      }
    ]
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "The card of a book the stores sell.",
  "required": [
    "held",
    "recording_held",
    "card"
  ],
  "properties": {
    "held": {
      "type": "boolean",
      "description": "Whether the library holds the card's work (`card.work_id`), so the\nbook has a library page (`GET /api/library/works/{id}`).",
      "example": false
    },
    "recording_held": {
      "type": "boolean",
      "description": "Whether the library holds the kind of recording the address names:\nfalse for a dramatised edition of a book held only as a narration,\nwhich can still be wished for. An address that names a work, or a\nrecording whose kind is not known, answers the same as `held`.",
      "example": false
    },
    "card": {
      "type": "object",
      "description": "The book as the stores list it, with the prices they gave.",
      "required": [
        "title",
        "score",
        "reasons",
        "purchase_hints",
        "from_request"
      ],
      "properties": {
        "work_id": {
          "type": [
            "string",
            "null"
          ],
          "description": "Library `works.id` of the work the card's edition belongs to, when\nthe library's data model places it (a wish, or a store listing from\nthe shared listing pool). Cards for one work are one card.",
          "example": "5b7e2c1d-8a4f-4e3b-9c6d-2f1a0b9e8d7c"
        },
        "title": {
          "type": "string",
          "description": "Display title as shown on the storefront or library card.",
          "example": "The Left Hand of Darkness"
        },
        "authors": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated author names when the storefront provides them.",
          "example": "Ursula K. Le Guin"
        },
        "narrators": {
          "type": [
            "string",
            "null"
          ],
          "description": "Comma-separated narrator names when known.",
          "example": "George Guidall"
        },
        "series": {
          "type": [
            "string",
            "null"
          ],
          "description": "Series name when the title belongs to a named series.",
          "example": "Hainish Cycle"
        },
        "series_index": {
          "type": [
            "string",
            "null"
          ],
          "description": "Position within the series (e.g. `1`, `1.5`) when known.",
          "example": "4"
        },
        "asin": {
          "type": [
            "string",
            "null"
          ],
          "description": "Audible / Amazon ASIN when this edition is sold on Audible.",
          "example": "B002V0QK4C"
        },
        "isbn": {
          "type": [
            "string",
            "null"
          ],
          "description": "Canonical ISBN-13 (or ISBN-10 normalized) when published.",
          "example": "9780441478125"
        },
        "score": {
          "type": "number",
          "format": "double",
          "description": "Ranking score (higher is better); units are algorithm-specific.",
          "example": 120.87
        },
        "reasons": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Short human-readable explanations for why this item was ranked here.",
          "example": [
            "wishlisted by 3 people",
            "matches liked author (Ursula K. Le Guin)"
          ]
        },
        "purchase_hints": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A purchase / catalog availability hint (optionally priced at view time).",
            "required": [
              "source",
              "product_id"
            ],
            "properties": {
              "source": {
                "type": "string",
                "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                "example": "libro"
              },
              "product_id": {
                "type": "string",
                "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                "example": "9780441478125"
              },
              "title": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display title as shown on the storefront or library card.",
                "example": "The Left Hand of Darkness"
              },
              "url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Absolute HTTPS URL.",
                "example": "https://libro.fm/audiobooks/9780441478125"
              },
              "price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Primary / best known sell price in minor units (prefer member when dual).\n`0` = free.",
                "example": 1499
              },
              "currency": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "ISO 4217 currency code for price fields (`USD`, `EUR`, …).",
                "example": "USD"
              },
              "price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display string from the store (`$2.99`, `FREE`, …).",
                "example": "$14.99"
              },
              "list_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Non-member / list price in integer cents when known.",
                "example": 2999
              },
              "list_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Human-readable list price from the storefront.",
                "example": "$29.99"
              },
              "member_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Member / credit price in integer cents when known.",
                "example": 1499
              },
              "member_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Human-readable member price from the storefront.",
                "example": "$14.99"
              },
              "regular_price_cents": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "While a sale open to everyone runs, the usual price it lowers, in\nminor units.",
                "example": 2999
              },
              "regular_price_label": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The store's text for the usual price.",
                "example": "$29.99"
              },
              "sale_ends_at": {
                "type": [
                  "string",
                  "null"
                ],
                "format": "date-time",
                "description": "When the sale ends, when the store says.",
                "example": "2027-01-02T23:59:59Z"
              },
              "credit_price": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "What the title costs in the store's credits, when it states that.",
                "example": 1
              },
              "credits_accepted": {
                "type": [
                  "boolean",
                  "null"
                ],
                "description": "Whether the store sells the title for credits. Omitted when it does\nnot say, or has no credits.",
                "example": true
              },
              "priced_at": {
                "type": [
                  "string",
                  "null"
                ],
                "format": "date-time",
                "description": "When the store quoted these prices.",
                "example": "2026-12-27T17:30:00Z"
              }
            }
          },
          "description": "Buy / open-in-store links with optional member vs list pricing."
        },
        "from_request": {
          "type": "boolean",
          "description": "True when sourced from an open title request rather than storefront discovery.",
          "example": true
        },
        "request_uuid": {
          "type": [
            "string",
            "null"
          ],
          "description": "Wishlist / title-request UUID when this card came from a request.",
          "example": "7c1e5a2b-3d4f-4e6a-9b8c-0d1e2f3a4b5c"
        },
        "recording": {
          "oneOf": [
            {
              "type": "object",
              "description": "For a card that came from a request-queue entry, the kind of\nrecording the entry's wishes name; absent for a store card and for\nan entry of wishes for any recording.",
              "required": [
                "kind",
                "abridged"
              ],
              "properties": {
                "kind": {
                  "type": "string",
                  "description": "How the recording realises the work.",
                  "enum": [
                    "narration",
                    "dramatisation",
                    "original_audio",
                    "text",
                    "graphic"
                  ]
                },
                "abridged": {
                  "type": "boolean",
                  "description": "True for an abridged recording.",
                  "example": false
                },
                "language": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The recording's language, in the resolver's one spelling per\nlanguage (`en`); absent when no store said.",
                  "example": "en"
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "own_track_only": {
          "type": "boolean",
          "description": "For a card that came from a request-queue entry, true when only\nwishes naming [`Self::recording`] belong to it (see\n[`RankedQueueEntry::own_track_only`]).",
          "example": false
        },
        "folded_request_uuids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Wishes for other recordings of the card's work whose cards were\nfolded into this one (their `request_uuid`s): their wishers and\nreasons count toward the card, so the stored feed is stale once one\nof them is satisfied.",
          "example": [
            "9c1d4e2a-7b3f-4a6e-8d5c-1f0e2b3a4c5d"
          ]
        },
        "candidate_source": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront that proposed this title (`audible`, `libro`, …).",
          "example": "libro"
        },
        "candidate_product_id": {
          "type": [
            "string",
            "null"
          ],
          "description": "Storefront product id of the edition that produced this card.",
          "example": "9780441478125"
        },
        "store_editions": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One storefront edition of a work (for multi-store purchase links).",
            "required": [
              "source",
              "product_id"
            ],
            "properties": {
              "source": {
                "type": "string",
                "description": "Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).",
                "example": "libro"
              },
              "product_id": {
                "type": "string",
                "description": "Storefront-native product id (ASIN, ISBN, UUID, …).",
                "example": "9780441478125"
              }
            }
          },
          "description": "All known storefront editions (for multi-store purchase links)."
        },
        "seed_categories": {
          "type": [
            "string",
            "null"
          ],
          "description": "Categories/subjects copied from the taste seed that produced this hit.",
          "example": "Science Fiction & Fantasy > Science Fiction"
        },
        "categories": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Stable shelf-kind tags for prefs (`finish_series`, `author`, …).\nDynamic shelf titles stay in `build_discover_feed`; membership uses these.\nStore feed shelves are the exception: a card sits on one by the\nfeed's ranks of its store editions, and carries no `feed` tag.",
          "example": [
            "finish_series",
            "author"
          ]
        },
        "work_key": {
          "type": "string",
          "description": "Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).",
          "example": "isbn:9780441478125"
        },
        "cover_url": {
          "type": [
            "string",
            "null"
          ],
          "description": "Cover art URL when known from a storefront catalog hit or wishlist row.",
          "example": "https://images.example.com/covers/9780441478125.jpg"
        },
        "cover_path": {
          "type": [
            "string",
            "null"
          ],
          "description": "Same-origin path of this cover's processed images, set by the daemon\nwhen `cover_url` is an `https` URL. Append `/128`\n(thumbnail), `/360` (card) or `/full`, so a client can show covers\nwithout loading `cover_url` from another site.",
          "example": "/api/covers/aHR0cHM6Ly9pbWFnZXMuZXhhbXBsZS5jb20vYy5qcGc.q2fW1n4bJm0Rg9xV3kTzPA"
        },
        "taste_match": {
          "oneOf": [
            {
              "type": "integer",
              "format": "int32",
              "description": "How well the book goes with the caller's taste, 0 to 100, as its\nshelves rank it; absent when that is not known. Set when the card is\nserved, never stored.",
              "example": 83,
              "maximum": 100,
              "minimum": 0
            },
            {
              "type": "null"
            }
          ]
        },
        "subtitle": {
          "type": [
            "string",
            "null"
          ],
          "description": "Optional bibliographic extras from storefront catalog / Audnexus.",
          "example": "A Hainish Novel"
        },
        "description": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher or storefront synopsis; may be truncated for embeddings.",
          "example": "An envoy to the planet Gethen must win the trust of a people who have no fixed gender."
        },
        "publisher": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publisher imprint as reported by the catalog.",
          "example": "Blackstone Publishing"
        },
        "length_minutes": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int64",
          "description": "Audiobook runtime in whole minutes when known.",
          "example": 560
        },
        "published_at": {
          "type": [
            "string",
            "null"
          ],
          "description": "Publication date string from the catalog (ISO or storefront format).",
          "example": "2005-06-21"
        },
        "genres": {
          "type": [
            "string",
            "null"
          ],
          "description": "Candidate genres (not taste-seed `seed_categories`).",
          "example": "Science Fiction, Classics"
        },
        "language": {
          "type": [
            "string",
            "null"
          ],
          "description": "BCP-47 / storefront language code (`en`, `de`, …) when known.",
          "example": "en"
        },
        "is_explicit": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "When `Some(true)`, a storefront marks the edition explicit (adult)\ncontent; `None` when none said (a wishlist entry says nothing).",
          "example": false
        },
        "wishers": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "Compact wisher shown on the global queue (avatar + label).",
            "properties": {
              "user_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "First-party `users.id` when the portal identity is linked.",
                "example": 7
              },
              "identity_id": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "Portal identity that created the wish (dedupe for unlinked identities).",
                "example": 7
              },
              "display_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Display name, identity label, or `\"Operator\"`.",
                "example": "Dana Reader"
              },
              "login_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Local login name when the first-party user has one.",
                "example": "dana"
              },
              "operator": {
                "type": "boolean",
                "description": "True when the wish came from the operator token (no portal user).",
                "example": false
              },
              "has_avatar": {
                "type": "boolean",
                "description": "True when an uploaded avatar file exists (filled by the daemon).",
                "example": true
              },
              "avatar_source": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Explicit picture choice when the user has set one.",
                "example": "upload"
              },
              "gravatar_hash": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "SHA-256 hex of the contact email for Gravatar.",
                "example": "84d2a1a1d9ba6a4c2f4b9d0e7a7c6b5f3e2d1c0b9a8f7e6d5c4b3a2918f7e6d5"
              },
              "picture_url": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "HTTPS picture from the wishing identity, when any.",
                "example": "https://accounts.example.com/u/dana/picture.png"
              },
              "picture_path": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "Same-origin 128 px copy of `picture_url` for the web app to show\n(filled by the daemon; never stored).",
                "example": "/api/images/aHR0cHM6Ly9hY2NvdW50cy5leGFtcGxlLmNvbS91L2RhbmEvcGljdHVyZS5wbmc.N14rqh66Bok9-eCqJKBNoQ"
              }
            }
          },
          "description": "Distinct people who have this title on an open wishlist."
        },
        "wish_count": {
          "type": "integer",
          "format": "int64",
          "description": "Number of distinct users who wishlisted this title (may exceed `wishers.len()`).",
          "example": 3
        },
        "seed_title": {
          "type": [
            "string",
            "null"
          ],
          "description": "Title of the book or wish the storefront was asked about to find this\ncard, when it came from such an expansion.",
          "example": "Dune"
        },
        "starter_genre": {
          "type": [
            "string",
            "null"
          ],
          "description": "Starter genre this card was browsed from while the taste was thin.",
          "example": "Science Fiction"
        },
        "available_through": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "One branch a title is available through.",
            "required": [
              "work_id",
              "node_id",
              "store",
              "product_id"
            ],
            "properties": {
              "work_id": {
                "type": "string",
                "description": "This library's work the branch supplies: the `work_id` to send\n`POST /api/branch-requests` to ask the branch for it.",
                "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
              },
              "node_id": {
                "type": "string",
                "description": "The branch node id.",
                "example": "node-7f3a"
              },
              "owner_name": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "The branch owner's display name, for \"available through Riley's\nbranch\"; absent when the owner has none.",
                "example": "Riley"
              },
              "store": {
                "type": "string",
                "description": "The store the branch has the book from.",
                "example": "audible"
              },
              "product_id": {
                "type": "string",
                "description": "The store's product id of the branch's copy.",
                "example": "B002V0QK4C"
              }
            }
          },
          "description": "Branches of this library that currently list this title (they\nanswered a catalog lookup for its work). Filled when the feed is\nread, never stored with it."
        }
      }
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The store does not know the product, did not answer, or the book is outside the caller's scope.

```json
{
  "error": "no such book at the stores"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `500`: The library could not be read.

```json
{
  "error": "the library could not be read"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/store-books/take`

Adds a free book from an open store to the library and downloads it.

Only a store whose titles are all free and need no sign-in takes this
(`open_titles` in the store list). The book is held through the
caller's own account at that store, made the first time, and its
download starts at once. Adding a book again starts its download again
when the library still has no copy. Members need to be allowed to
connect store accounts, since either way they bring books in.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TakeTitleBody`](schemas.md#taketitlebody)

- `store` *string*, **required** — The storefront's id, as a card's `candidate_source` gives it.
- `product_id` *string*, **required** — The store's own id for the product.

### Responses

- `200` — The book is in the library, and downloading unless a copy was there. Body: [`TitleTaken`](schemas.md#titletaken) (`application/json`)
  - `work_id` *string*, **required** — The book's work in the library (`GET /api/library/works/{id}`).
  - `job_id` *string or null* — The download, as `/api/jobs` lists it; absent when the library already has a copy.
- `400` — The store or product id is malformed, or the store's titles are not free to take. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller may not bring in books from stores. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — The store is not enabled here or does not have the book, or the book is outside the caller's scope. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `409` — No node can run the download. The book is in the library without a copy. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The library could not be read or written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The store did not answer, the job queue is full or admission is paused; try again later. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/store-books/take' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"store": "librivox", "product_id": "47"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/store-books/take' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"store": "librivox", "product_id": "47"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/store-books/take",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"store": "librivox", "product_id": "47"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/store-books/take", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"store": "librivox", "product_id": "47"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/store-books/take")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"store": "librivox", "product_id": "47"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The book is in the library, and downloading unless a copy was there.

```json
{
  "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
  "job_id": "acquire-3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
}
```

Schema:

```json
{
  "type": "object",
  "description": "`POST /api/store-books/take` answer.",
  "required": [
    "work_id"
  ],
  "properties": {
    "work_id": {
      "type": "string",
      "description": "The book's work in the library (`GET /api/library/works/{id}`).",
      "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
    },
    "job_id": {
      "type": [
        "string",
        "null"
      ],
      "description": "The download, as `/api/jobs` lists it; absent when the library\nalready has a copy.",
      "example": "acquire-3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
    }
  }
}
```

Status `400`: The store or product id is malformed, or the store's titles are not free to take. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "invalid input: invalid product_id"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The session ended.

```json
{
  "error": "sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `403`: The caller may not bring in books from stores. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "anyOf": [
    {
      "anyOf": [
        {
          "anyOf": [
            {
              "type": "object",
              "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
              "required": [
                "error"
              ],
              "properties": {
                "error": {
                  "type": "string",
                  "description": "What went wrong, as the handler describes it.",
                  "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
                }
              }
            },
            {
              "type": "object",
              "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
              "required": [
                "error",
                "message",
                "status"
              ],
              "properties": {
                "error": {
                  "type": "string",
                  "description": "Machine slug (same as [`ErrorBody::code`]).",
                  "example": "not_found"
                },
                "message": {
                  "type": "string",
                  "description": "Operator-facing explanation.",
                  "example": "That page or resource was not found."
                },
                "status": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Numeric HTTP status (duplicates the response status for clients).",
                  "example": 404,
                  "minimum": 0
                }
              }
            }
          ]
        },
        {
          "type": "object",
          "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
          "required": [
            "error",
            "message",
            "status"
          ],
          "properties": {
            "error": {
              "type": "string",
              "description": "Machine slug (same as [`ErrorBody::code`]).",
              "example": "not_found"
            },
            "message": {
              "type": "string",
              "description": "Operator-facing explanation.",
              "example": "That page or resource was not found."
            },
            "status": {
              "type": "integer",
              "format": "int32",
              "description": "Numeric HTTP status (duplicates the response status for clients).",
              "example": 404,
              "minimum": 0
            }
          }
        }
      ]
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `404`: The store is not enabled here or does not have the book, or the book is outside the caller's scope.

```json
{
  "error": "no such book at the stores"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `409`: No node can run the download. The book is in the library without a copy.

```json
{
  "error": "no node can run this job"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `store` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The library could not be read or written.

```json
{
  "error": "the book could not be added to the library"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: The store did not answer, the job queue is full or admission is paused; try again later. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "LibriVox did not answer; try again later"
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/title-ratings`

Reads how each store and book site rates a title.

Audible's public catalog, the stores that list the title and the
deployed metadata providers are asked together; one that does not say
how many people rated is left out, since the page weighs them by that.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TitleMetaQuery`](schemas.md#titlemetaquery)

- `title` *string* — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `region` *string* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `store_editions` *array of [`StoreEdition`](schemas.md#storeedition)* — Store editions that listed this title (the search hit's or card's `store_editions`), at most 16. A sparse record is filled from each of these stores that declared `detailByProductId`, by the product id it gave the title, before the stores that declared `detailByIsbn` are asked by ISBN.

### Responses

- `200` — One rating per source, the most rated first; empty when nobody rates the title. Body: [`TitleRatings`](schemas.md#titleratings) (`application/json`)
  - `sources` *array of [`SourceRating`](schemas.md#sourcerating)*, **required** — Each source that rates the title and says how many people did.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/title-ratings' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/title-ratings' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/title-ratings",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/title-ratings", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/title-ratings")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: One rating per source, the most rated first; empty when nobody rates the title.

```json
{
  "sources": [
    {
      "source": "audible",
      "name": "Audible",
      "overall": 4.6,
      "performance": 4.7,
      "story": 4.4,
      "rating_count": 12840,
      "review_count": 1932
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The ratings of one title, one per source, the most rated first.",
  "required": [
    "sources"
  ],
  "properties": {
    "sources": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "How one store or book site rates a title.",
        "required": [
          "source",
          "overall",
          "rating_count"
        ],
        "properties": {
          "source": {
            "type": "string",
            "description": "The storefront or metadata provider: its plugin id, which also names\nits icon (`/api/stores/{id}/icon`).",
            "example": "audible"
          },
          "name": {
            "type": [
              "string",
              "null"
            ],
            "description": "The plugin's display name, when it is deployed here.",
            "example": "Audible"
          },
          "overall": {
            "type": "number",
            "format": "double",
            "description": "Mean overall rating, above 0 and at most 5.",
            "example": 4.6
          },
          "performance": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "Mean narration rating, when the source splits its ratings.",
            "example": 4.7
          },
          "story": {
            "type": [
              "number",
              "null"
            ],
            "format": "double",
            "description": "Mean story rating, when the source splits its ratings.",
            "example": 4.4
          },
          "rating_count": {
            "type": "integer",
            "format": "int64",
            "description": "How many people rated it; at least 1.",
            "example": 12840
          },
          "review_count": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "How many wrote a review, when the source says.",
            "example": 1932
          }
        }
      },
      "description": "Each source that rates the title and says how many people did."
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: title: invalid type: integer `1`, expected a string at line 1 column 10
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/samples/{token}`

Plays a storefront's sample of a title.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `token` (path) *string*, **required** — Opaque token from a `sample_path`.
- `format` (query) *string* — `opus`, `aac` or `mp3` (the default): one of the `formats` the title-sample route offers.
- `Range` (header) *string or null* — One byte range (`bytes=A-B`, `bytes=A-` or `bytes=-N`) of the sample; anything else reads the whole sample. A range of a sample still being cut is answered as soon as its bytes are encoded; one whose source states no duration has no size yet and is always read whole.

### Responses

- `200` — The sample, re-encoded in the format asked for at the source's channels and about its bit rate. A sample not kept yet streams as the media worker encodes it, with the `Content-Length` its source's duration states (without one, and always in MP3, when the source states none). Body: [`BinaryBody`](schemas.md#binarybody) (`audio/mp4`); [`BinaryBody`](schemas.md#binarybody) (`audio/mpeg`)
- `206` — The requested byte range, with `Content-Range`. Body: [`BinaryBody`](schemas.md#binarybody) (`audio/mp4`); [`BinaryBody`](schemas.md#binarybody) (`audio/mpeg`)
- `400` — `format` names no format a sample is encoded in (`unknown_format`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — The token was not issued by this node (`unknown_sample`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `416` — The range starts at or past the end of the sample (`range_not_satisfiable`); `Content-Range` states the size. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `422` — The store's sample could not be downloaded or decoded (`no_sample`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — No `mediaDownload` plugin or confined media worker is available; retry (`unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/samples/<token>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/samples/<token>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/samples/<token>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/samples/<token>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/samples/<token>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The sample, re-encoded in the format asked for at the source's channels and about its bit rate. A sample not kept yet streams as the media worker encodes it, with the `Content-Length` its source's duration states (without one, and always in MP3, when the source states none). The body is binary (`audio/mp4`).

Schema:

A `audio/mp4` body: binary bytes.

Status `206`: The requested byte range, with `Content-Range`. The body is binary (`audio/mp4`).

Schema:

A `audio/mp4` body: binary bytes.

Status `400`: `format` names no format a sample is encoded in (`unknown_format`).

```json
{
  "error": "unknown_format"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `404`: The token was not issued by this node (`unknown_sample`).

```json
{
  "error": "unknown_sample"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `416`: The range starts at or past the end of the sample (`range_not_satisfiable`); `Content-Range` states the size.

```json
{
  "error": "range_not_satisfiable"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `422`: The store's sample could not be downloaded or decoded (`no_sample`).

```json
{
  "error": "no_sample"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "What went wrong, as the handler describes it.",
      "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
    }
  }
}
```

Status `503`: No `mediaDownload` plugin or confined media worker is available; retry (`unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "JSON error object with a single `error` message, written by handlers\nthat report a library or plugin error in their own words.",
      "required": [
        "error"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "What went wrong, as the handler describes it.",
          "example": "plugin instance 3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b not found"
        }
      }
    },
    {
      "type": "object",
      "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
      "required": [
        "error",
        "message",
        "status"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Machine slug (same as [`ErrorBody::code`]).",
          "example": "not_found"
        },
        "message": {
          "type": "string",
          "description": "Operator-facing explanation.",
          "example": "That page or resource was not found."
        },
        "status": {
          "type": "integer",
          "format": "int32",
          "description": "Numeric HTTP status (duplicates the response status for clients).",
          "example": 404,
          "minimum": 0
        }
      }
    }
  ]
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/discover/title-sample`

Finds the sample a title's details can play: one cut from the held
edition when this node can, else a storefront's.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`TitleSampleQuery`](schemas.md#titlesamplequery)

- `edition_id` *string or null* — The library edition the caller would hear a sample of (an `id` in a work's `editions`); the stores are asked only when this node cannot cut a sample from it.

### Responses

- `200` — The path of the sample to play (the held edition's, else a store's; neither when no sample can be played here: no confined media worker, or no source offers one) and the formats it plays in, best first. Body: [`TitleSampleJson`](schemas.md#titlesamplejson) (`application/json`)
  - `edition_sample_path` *string or null* — Same-origin path of a sample cut from the held edition (`GET /api/library/editions/{id}/sample`); present when the caller may hear that edition and this node reaches its audio.
  - `sample_path` *string or null* — Same-origin path of a storefront's sample of the title, to play with `GET`; absent when an edition sample is offered instead, or no store that lists the title offers one.
  - `formats` *array of [`SampleFormatJson`](schemas.md#sampleformatjson)* — The formats either path plays in, best first: a player takes the first its `canPlayType` accepts and adds `?format=` to the path. The last plays everywhere. Absent when no path is given.
- `400` — The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/discover/title-sample' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/discover/title-sample' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/discover/title-sample",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/discover/title-sample", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/discover/title-sample")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The path of the sample to play (the held edition's, else a store's; neither when no sample can be played here: no confined media worker, or no source offers one) and the formats it plays in, best first.

```json
{
  "edition_sample_path": "/api/library/editions/5d2c8e1a-7b3f-4a6e-9c0d-1e2f3a4b5c6d/sample",
  "sample_path": "/api/samples/aHR0cHM6Ly9zYW1wbGVzLmV4YW1wbGUvYS5tcDM.q2fW1n4bJm0Rg9xV3kTzPA",
  "formats": [
    {
      "format": "opus",
      "content_type": "audio/mp4; codecs=opus"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "`POST /api/discover/title-sample` answer. At most one path is given;\nnone means no sample can be played here, so the app shows no sample\ncontrol.",
  "properties": {
    "edition_sample_path": {
      "type": [
        "string",
        "null"
      ],
      "description": "Same-origin path of a sample cut from the held edition\n(`GET /api/library/editions/{id}/sample`); present when the caller\nmay hear that edition and this node reaches its audio.",
      "example": "/api/library/editions/5d2c8e1a-7b3f-4a6e-9c0d-1e2f3a4b5c6d/sample"
    },
    "sample_path": {
      "type": [
        "string",
        "null"
      ],
      "description": "Same-origin path of a storefront's sample of the title, to play\nwith `GET`; absent when an edition sample is offered instead, or no\nstore that lists the title offers one.",
      "example": "/api/samples/aHR0cHM6Ly9zYW1wbGVzLmV4YW1wbGUvYS5tcDM.q2fW1n4bJm0Rg9xV3kTzPA"
    },
    "formats": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One format a sample is offered in.",
        "required": [
          "format",
          "content_type"
        ],
        "properties": {
          "format": {
            "type": "string",
            "description": "The `format` to add to the sample path.",
            "example": "opus"
          },
          "content_type": {
            "type": "string",
            "description": "The `Content-Type` it is served with, to test with `canPlayType`. A\nsample whose source states no duration is served as `audio/mpeg`\ninstead, whichever format was asked for.",
            "example": "audio/mp4; codecs=opus"
          }
        }
      },
      "description": "The formats either path plays in, best first: a player takes the\nfirst its `canPlayType` accepts and adds `?format=` to the path.\nThe last plays everywhere. Absent when no path is given."
    }
  }
}
```

Status `400`: The query is malformed or too large. As `text/plain`, when the body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Sign in to use this, or check the credentials you sent.",
  "status": 401
}
```

Schema:

```json
{
  "type": "object",
  "description": "An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Stable machine slug.",
      "examples": [
        "not_found"
      ]
    },
    "message": {
      "type": "string",
      "description": "Explanation for people.",
      "examples": [
        "That page or resource was not found."
      ]
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status, repeated.",
      "examples": [
        404
      ]
    }
  }
}
```

Status `403`: A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "clerk_sign_in_unavailable",
  "message": "This library does not accept clerks on this address.",
  "status": 403
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `413`: The body is larger than 2 MB.

```text
Failed to buffer the request body: length limit exceeded
```

Schema:

A `text/plain` body: a string.

Status `415`: The request did not declare a JSON body.

```text
Expected request with `Content-Type: application/json`
```

Schema:

A `text/plain` body: a string.

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: invalid type: null, expected a map at line 1 column 4
```

Schema:

A `text/plain` body: a string.

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "session_check_unavailable",
  "message": "Your sign-in could not be checked yet. Try again in a moment.",
  "status": 503
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error object (`error`, `message`, numeric `status`) for API clients.",
  "required": [
    "error",
    "message",
    "status"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Machine slug (same as [`ErrorBody::code`]).",
      "example": "not_found"
    },
    "message": {
      "type": "string",
      "description": "Operator-facing explanation.",
      "example": "That page or resource was not found."
    },
    "status": {
      "type": "integer",
      "format": "int32",
      "description": "Numeric HTTP status (duplicates the response status for clients).",
      "example": 404,
      "minimum": 0
    }
  }
}
```

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.
