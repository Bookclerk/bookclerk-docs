# Clerk sign-in

A clerk's sign-in as a person: redeem an approved code for a session token, and connect the person's store accounts with it.

Back to the [web API reference](README.md).

## `POST /api/clerk/v1/token`

`POST /api/clerk/v1/token`: redeem an approved clerk sign-in for a
session token. The code is spent by any attempt, matching or not.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Request body

`application/json`: [`ClerkTokenRequest`](schemas.md#clerktokenrequest)

- `code` *string*, **required** — The single-use code from the redirect.
- `code_verifier` *string*, **required** — The PKCE verifier whose S256 challenge the authorize request sent.
- `redirect_uri` *string*, **required** — The redirect URI the authorize request named.

### Responses

- `200` — The session token (shown once), this library's id, the signed-in user and how long the session stays signed in unused. Body: [`ClerkTokenAnswer`](schemas.md#clerktokenanswer) (`application/json`)
  - `token` *string*, **required** — The session token, sent as `Authorization: Bookclerk-Clerk <token>`. Shown once; the library keeps only its hash.
  - `library_id` *string*, **required** — The library id.
  - `user` *[`ClerkUser`](schemas.md#clerkuser)*, **required** — The signed-in person on that library.
  - `idle_secs` *integer (int64)*, **required** — Seconds the session stays signed in unused; each use resets it.
- `400` — The body is not a token request (`invalid_request`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The connection failed the transport policy (`transport_insecure`, with the check in `reason`), or the code does not redeem: blank, unknown, used, expired, another client's, a wrong verifier or redirect URI, or the user is no longer active (`sign_in_refused`). A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`NodeRefusal`](schemas.md#noderefusal) (`application/json`)
- `404` — The node API is not mounted on this listener (`node_api_unmounted`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 8 KiB. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `415` — The request is not `application/json`. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be read or recorded; try again (`unavailable`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/token' \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"code": "q8Zl0m3VnS2xR7bW4cYd1eTf6gUh9iJk5LoNpQrStUv", "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk", "redirect_uri": "http://127.0.0.1:41923/clerk/callback"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/token' `
    -Method Post `
    -ContentType 'application/json' `
    -Body '{"code": "q8Zl0m3VnS2xR7bW4cYd1eTf6gUh9iJk5LoNpQrStUv", "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk", "redirect_uri": "http://127.0.0.1:41923/clerk/callback"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/clerk/v1/token",
    json={"code": "q8Zl0m3VnS2xR7bW4cYd1eTf6gUh9iJk5LoNpQrStUv", "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk", "redirect_uri": "http://127.0.0.1:41923/clerk/callback"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/token", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({"code": "q8Zl0m3VnS2xR7bW4cYd1eTf6gUh9iJk5LoNpQrStUv", "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk", "redirect_uri": "http://127.0.0.1:41923/clerk/callback"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/clerk/v1/token")
    .json(&serde_json::json!({"code": "q8Zl0m3VnS2xR7bW4cYd1eTf6gUh9iJk5LoNpQrStUv", "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk", "redirect_uri": "http://127.0.0.1:41923/clerk/callback"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The session token (shown once), this library's id, the signed-in user and how long the session stays signed in unused.

```json
{
  "token": "Zm9vYmFyYmF6cXV4cXV1eGNvcmdlZ3JhdWx0Z2FycGx5",
  "library_id": "c1f2e3d4-5a6b-4c7d-8e9f-0a1b2c3d4e5f",
  "user": {
    "id": 7,
    "display_name": "Riley"
  },
  "idle_secs": 7776000
}
```

Schema:

```json
{
  "type": "object",
  "description": "`POST /api/clerk/v1/token` answer.",
  "required": [
    "token",
    "library_id",
    "user",
    "idle_secs"
  ],
  "properties": {
    "token": {
      "type": "string",
      "description": "The session token, sent as `Authorization: Bookclerk-Clerk <token>`.\nShown once; the library keeps only its hash.",
      "example": "Zm9vYmFyYmF6cXV4cXV1eGNvcmdlZ3JhdWx0Z2FycGx5"
    },
    "library_id": {
      "type": "string",
      "description": "The library id.",
      "example": "c1f2e3d4-5a6b-4c7d-8e9f-0a1b2c3d4e5f"
    },
    "user": {
      "type": "object",
      "description": "The signed-in person on that library.",
      "required": [
        "id"
      ],
      "properties": {
        "id": {
          "type": "integer",
          "format": "int64",
          "description": "The user's id on the library.",
          "example": 7
        },
        "display_name": {
          "type": [
            "string",
            "null"
          ],
          "description": "The user's display name on the library, when set.",
          "example": "Riley"
        }
      }
    },
    "idle_secs": {
      "type": "integer",
      "format": "int64",
      "description": "Seconds the session stays signed in unused; each use resets it.",
      "example": 7776000
    }
  }
}
```

Status `400`: The body is not a token request (`invalid_request`).

```json
{
  "error": "invalid_request"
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

Status `403`: The connection failed the transport policy (`transport_insecure`, with the check in `reason`), or the code does not redeem: blank, unknown, used, expired, another client's, a wrong verifier or redirect URI, or the user is no longer active (`sign_in_refused`). A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "sign_in_refused"
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "The connection failed the transport policy.",
      "required": [
        "error",
        "reason"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Always `transport_insecure`.",
          "example": "transport_insecure"
        },
        "reason": {
          "type": "string",
          "description": "The transport check that refused the connection (`plain_http`,\n`unknown_peer`, `untrusted_forwarding`, `proxy_proto_missing`,\n`proxy_proto_ambiguous`, `proxy_proto_not_https`,\n`public_origin_not_https`, `listener_mode_mismatch`,\n`node_api_misconfigured`).",
          "example": "plain_http"
        }
      }
    },
    {
      "type": "object",
      "description": "The session middleware's standard body (`error`, `message`, `status`).",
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
    },
    {
      "type": "object",
      "description": "The handler refused with a slug in `error`.",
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
      "description": "The handler refused with a slug in `error` and a sentence in `detail`.",
      "required": [
        "error",
        "detail"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Stable machine slug clients branch on.",
          "example": "invalid_request"
        },
        "detail": {
          "type": "string",
          "description": "What went wrong, for the person reading the answer.",
          "example": "the redirect URI must be loopback or https"
        }
      }
    }
  ],
  "description": "A `403` from a node API route: the transport policy's refusal, the standard body, or the handler's own error; the route's examples name each."
}
```

Status `404`: The node API is not mounted on this listener (`node_api_unmounted`).

```json
{
  "error": "node_api_unmounted"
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

Status `413`: The body is larger than 8 KiB.

```json
{
  "error": "request too large"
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

Status `415`: The request is not `application/json`.

```json
{
  "error": "expected application/json"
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

Status `503`: The sign-in could not be read or recorded; try again (`unavailable`).

```json
{
  "error": "unavailable"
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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/clerk/v1/sign-out`

`POST /api/clerk/v1/sign-out`: ends the session of the
`Authorization: Bookclerk-Clerk` token sent, a library card's or a
patron link's. An unknown or already ended token is answered the same,
so the caller learns nothing about other tokens.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `clerkToken`

### Responses

- `200` — The token's session is gone (or never was). Body: [`OkResponse`](schemas.md#okresponse) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`: a failure answers with an error status instead.
- `401` — No well-formed `Authorization: Bookclerk-Clerk` token was sent (`card_required`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The connection failed the transport policy (`transport_insecure`, with the check in `reason`). Body: [`NodeRefusal`](schemas.md#noderefusal) (`application/json`)
- `404` — The node API is not mounted on this listener (`node_api_unmounted`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The session could not be ended; try again (`unavailable`). Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/sign-out' \
    -X POST \
    -H 'Authorization: Bookclerk-Clerk <token>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/sign-out' `
    -Method Post `
    -Headers @{ Authorization = 'Bookclerk-Clerk <token>' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/clerk/v1/sign-out",
    headers={"Authorization": "Bookclerk-Clerk <token>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/sign-out", {
  method: "POST",
  headers: { Authorization: "Bookclerk-Clerk <token>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/clerk/v1/sign-out")
    .header("Authorization", "Bookclerk-Clerk <token>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The token's session is gone (or never was).

```json
{
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "Acknowledgement body (`{\"ok\": true}`) for actions with nothing else to report.",
  "required": [
    "ok"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`: a failure answers with an error status instead.",
      "example": true
    }
  }
}
```

Status `401`: No well-formed `Authorization: Bookclerk-Clerk` token was sent (`card_required`).

```json
{
  "error": "card_required"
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

Status `403`: The connection failed the transport policy (`transport_insecure`, with the check in `reason`).

```json
{
  "error": "transport_insecure",
  "reason": "plain_http"
}
```

Schema:

```json
{
  "anyOf": [
    {
      "type": "object",
      "description": "The connection failed the transport policy.",
      "required": [
        "error",
        "reason"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Always `transport_insecure`.",
          "example": "transport_insecure"
        },
        "reason": {
          "type": "string",
          "description": "The transport check that refused the connection (`plain_http`,\n`unknown_peer`, `untrusted_forwarding`, `proxy_proto_missing`,\n`proxy_proto_ambiguous`, `proxy_proto_not_https`,\n`public_origin_not_https`, `listener_mode_mismatch`,\n`node_api_misconfigured`).",
          "example": "plain_http"
        }
      }
    },
    {
      "type": "object",
      "description": "The session middleware's standard body (`error`, `message`, `status`).",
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
    },
    {
      "type": "object",
      "description": "The handler refused with a slug in `error`.",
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
      "description": "The handler refused with a slug in `error` and a sentence in `detail`.",
      "required": [
        "error",
        "detail"
      ],
      "properties": {
        "error": {
          "type": "string",
          "description": "Stable machine slug clients branch on.",
          "example": "invalid_request"
        },
        "detail": {
          "type": "string",
          "description": "What went wrong, for the person reading the answer.",
          "example": "the redirect URI must be loopback or https"
        }
      }
    }
  ],
  "description": "A `403` from a node API route: the transport policy's refusal, the standard body, or the handler's own error; the route's examples name each."
}
```

Status `404`: The node API is not mounted on this listener (`node_api_unmounted`).

```json
{
  "error": "node_api_unmounted"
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

Status `503`: The session could not be ended; try again (`unavailable`).

```json
{
  "error": "unavailable"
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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/clerk/v1/connect`

`GET /api/clerk/v1/connect`: upgrade to the clerk socket after the
transport check and the library card.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `clerkToken`

### Responses

- `101` — Switching to the clerk socket: `hello` and `changed` frames name the topics that changed, each `books` frame is answered with one page of the card's person's books (`books.page`), each `copy.grant` frame with the library's copy of that edition and a one-hour token for `GET /api/copies/v1/{copy_id}/files/{index}` (`copy.granted`), each `person.push` with `person.applied` once the card's person's records are stored, and each `person.pull` with the records waiting for that clerk (`person.records`). An ask that is not answered gets an `error` frame instead: `invalid` for a frame the library cannot read, `unavailable` when it cannot answer just now, for `copy.grant` `not_found` when the person may not take that edition or the library holds no copy of it, and for `person.push` `refused` when a record breaks a rule. No body.
- `400` — The request does not offer the `bookclerk-clerk.v1` subprotocol (`subprotocol_required`). Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `401` — No library card, or the card is not signed in (`unauthorized`). Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The transport is not allowed (`transport_insecure`), or the card's person must enroll a second factor first (`mfa_enrollment_required`). Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `404` — The node API is not mounted here (`node_api_unmounted`). Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `429` — The card already holds 8 clerk sockets, or its person's cards 32 together (`too_many_clerk_sockets`); retry after `Retry-After` seconds, once one has closed. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The card could not be checked yet (`session_check_unavailable`), or too many clerk sockets are open (`clerk_sockets_busy`); retry after `Retry-After` seconds. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/connect' \
    -H 'Authorization: Bookclerk-Clerk <token>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/connect' `
    -Headers @{ Authorization = 'Bookclerk-Clerk <token>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/clerk/v1/connect",
    headers={"Authorization": "Bookclerk-Clerk <token>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/connect", {
  headers: { Authorization: "Bookclerk-Clerk <token>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/clerk/v1/connect")
    .header("Authorization", "Bookclerk-Clerk <token>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `101`: Switching to the clerk socket: `hello` and `changed` frames name the topics that changed, each `books` frame is answered with one page of the card's person's books (`books.page`), each `copy.grant` frame with the library's copy of that edition and a one-hour token for `GET /api/copies/v1/{copy_id}/files/{index}` (`copy.granted`), each `person.push` with `person.applied` once the card's person's records are stored, and each `person.pull` with the records waiting for that clerk (`person.records`). An ask that is not answered gets an `error` frame instead: `invalid` for a frame the library cannot read, `unavailable` when it cannot answer just now, for `copy.grant` `not_found` when the person may not take that edition or the library holds no copy of it, and for `person.push` `refused` when a record breaks a rule. No body.

Status `400`: The request does not offer the `bookclerk-clerk.v1` subprotocol (`subprotocol_required`).

```json
{
  "error": "bad_request",
  "message": "The request could not be understood.",
  "status": 400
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

Status `401`: No library card, or the card is not signed in (`unauthorized`).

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

Status `403`: The transport is not allowed (`transport_insecure`), or the card's person must enroll a second factor first (`mfa_enrollment_required`).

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

Status `404`: The node API is not mounted here (`node_api_unmounted`).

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

Status `429`: The card already holds 8 clerk sockets, or its person's cards 32 together (`too_many_clerk_sockets`); retry after `Retry-After` seconds, once one has closed.

```json
{
  "error": "too_many_clerk_sockets"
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

Status `503`: The card could not be checked yet (`session_check_unavailable`), or too many clerk sockets are open (`clerk_sockets_busy`); retry after `Retry-After` seconds.

```json
{
  "error": "clerk_sockets_busy"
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

## `GET /api/clerk/v1/stores`

Lists the stores the library can connect accounts of and the accounts the
card's person has there, for a clerk's Accounts page.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `clerkToken`

### Responses

- `200` — The stores and the person's accounts. Body: [`ClerkStores`](schemas.md#clerkstores) (`application/json`)
  - `may_connect` *boolean*, **required** — Whether the library's administrator lets the person connect accounts.
  - `stores` *array of [`ClerkStore`](schemas.md#clerkstore)*, **required** — The stores, at most [`MAX_CLERK_STORES`].
  - `accounts` *array of [`ClerkStoreAccount`](schemas.md#clerkstoreaccount)*, **required** — The person's accounts, at most [`MAX_CLERK_STORE_ACCOUNTS`].
- `400` — The library database refused the lookup. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — No library card was sent, or it no longer works (`unauthorized`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `404` — The library does not serve clerks on this address (`node_api_unmounted`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `503` — The library could not check the card; try again (`session_check_unavailable`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/stores' \
    -H 'Authorization: Bookclerk-Clerk <token>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/stores' `
    -Headers @{ Authorization = 'Bookclerk-Clerk <token>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/clerk/v1/stores",
    headers={"Authorization": "Bookclerk-Clerk <token>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/stores", {
  headers: { Authorization: "Bookclerk-Clerk <token>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/clerk/v1/stores")
    .header("Authorization", "Bookclerk-Clerk <token>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The stores and the person's accounts.

```json
{
  "may_connect": true,
  "stores": [
    {
      "id": "audible",
      "name": "Audible",
      "auth": "browser",
      "signing_in": false
    }
  ],
  "accounts": [
    {
      "store": "audible",
      "account_id": "amzn1.account.AEXAMPLE",
      "label": "Riley",
      "active": true
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The stores a clerk may connect accounts of, and the accounts its card's\nperson has there.",
  "required": [
    "may_connect",
    "stores",
    "accounts"
  ],
  "properties": {
    "may_connect": {
      "type": "boolean",
      "description": "Whether the library's administrator lets the person connect accounts.",
      "example": true
    },
    "stores": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One store the library can connect accounts of.",
        "required": [
          "id",
          "name",
          "auth",
          "signing_in"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "The store's id ([`is_store_id`]).",
            "example": "audible"
          },
          "name": {
            "type": "string",
            "description": "The store's name.",
            "example": "Audible"
          },
          "auth": {
            "type": "string",
            "description": "How a person signs in to it.",
            "enum": [
              "browser",
              "password"
            ]
          },
          "signing_in": {
            "type": "boolean",
            "description": "Whether the card's person has a browser sign-in to it open now.",
            "example": false
          }
        }
      },
      "description": "The stores, at most [`MAX_CLERK_STORES`]."
    },
    "accounts": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One store account of the card's person.",
        "required": [
          "store",
          "account_id",
          "active"
        ],
        "properties": {
          "store": {
            "type": "string",
            "description": "The store's id.",
            "example": "audible"
          },
          "account_id": {
            "type": "string",
            "description": "The account's id at the store.",
            "example": "amzn1.account.AEXAMPLE"
          },
          "label": {
            "type": [
              "string",
              "null"
            ],
            "description": "The account's label, when it has one.",
            "example": "Riley"
          },
          "active": {
            "type": "boolean",
            "description": "Whether the library can use the account now; false once its sign-in\nended, until the person signs in again.",
            "example": true
          }
        }
      },
      "description": "The person's accounts, at most [`MAX_CLERK_STORE_ACCOUNTS`]."
    }
  }
}
```

Status `400`: The library database refused the lookup.

```json
{
  "error": "ORM / database plugin error: Execution Error: error returned from database: database is locked"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `401`: No library card was sent, or it no longer works (`unauthorized`).

```json
{
  "error": "unauthorized"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `403`: The connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`).

```json
{
  "error": "transport_insecure"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `404`: The library does not serve clerks on this address (`node_api_unmounted`).

```json
{
  "error": "node_api_unmounted"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `503`: The library could not check the card; try again (`session_check_unavailable`).

```json
{
  "error": "session_check_unavailable"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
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

## `POST /api/clerk/v1/stores/sign-in`

Starts a browser sign-in to a store for the card's person.

The answer is a path on this library's origin that works once, within two
minutes: the clerk opens it in the system browser, and the library's own
page says whose account the sign-in connects and leads on to it. The
account is linked, and a scan of it queued, as after
a sign-in started on the library's own Accounts page.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `clerkToken`

### Request body

`application/json`: [`ClerkStoreSignIn`](schemas.md#clerkstoresignin)

- `store` *string*, **required** — The store to sign in to.
- `app` *boolean*, **required** — Whether the clerk is an app that `bookclerk://` links open: the last page then offers the way back to it.

### Responses

- `200` — The one-use path to open. Body: [`ClerkSignInPage`](schemas.md#clerksigninpage) (`application/json`)
  - `path` *string*, **required** — The one-use path to open on the library's origin ([`is_sign_in_page_path`]).
- `400` — The body is not a valid request, no deployed store has that id, the store does not sign in through the browser, or it named no page in time. As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — No library card was sent, or it no longer works (`unauthorized`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the person to connect store accounts, the connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `404` — The library does not serve clerks on this address (`node_api_unmounted`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is longer than 16384 bytes. As `text/plain`, when the body is larger than 2 MB. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. As `text/plain`, when the request did not declare a JSON body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The library could not check the card; try again (`session_check_unavailable`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/stores/sign-in' \
    -X POST \
    -H 'Authorization: Bookclerk-Clerk <token>' \
    -H 'Content-Type: application/json' \
    -d '{"store": "audible", "app": true}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/stores/sign-in' `
    -Method Post `
    -Headers @{ Authorization = 'Bookclerk-Clerk <token>' } `
    -ContentType 'application/json' `
    -Body '{"store": "audible", "app": true}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/clerk/v1/stores/sign-in",
    headers={"Authorization": "Bookclerk-Clerk <token>"},
    json={"store": "audible", "app": True},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/stores/sign-in", {
  method: "POST",
  headers: { Authorization: "Bookclerk-Clerk <token>", "Content-Type": "application/json" },
  body: JSON.stringify({"store": "audible", "app": true}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/clerk/v1/stores/sign-in")
    .header("Authorization", "Bookclerk-Clerk <token>")
    .json(&serde_json::json!({"store": "audible", "app": true}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The one-use path to open.

```json
{
  "path": "/api/portal/sign-in/3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `POST` [`CLERK_STORE_SIGN_IN_PATH`].",
  "required": [
    "path"
  ],
  "properties": {
    "path": {
      "type": "string",
      "description": "The one-use path to open on the library's origin\n([`is_sign_in_page_path`]).",
      "example": "/api/portal/sign-in/3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e"
    }
  }
}
```

Status `400`: The body is not a valid request, no deployed store has that id, the store does not sign in through the browser, or it named no page in time. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "unknown source"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `401`: No library card was sent, or it no longer works (`unauthorized`).

```json
{
  "error": "unauthorized"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `403`: The library's administrator has not allowed the person to connect store accounts, the connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`).

```json
{
  "error": "this library's administrator hasn't allowed you to connect store accounts here"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `404`: The library does not serve clerks on this address (`node_api_unmounted`).

```json
{
  "error": "node_api_unmounted"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `413`: The body is longer than 16384 bytes. As `text/plain`, when the body is larger than 2 MB.

```json
{
  "error": "the body is at most 16384 bytes"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `415`: The request did not declare an `application/json` body. As `text/plain`, when the request did not declare a JSON body.

```json
{
  "error": "the body must be sent as application/json"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `store` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `503`: The library could not check the card; try again (`session_check_unavailable`).

```json
{
  "error": "session_check_unavailable"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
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

## `POST /api/clerk/v1/stores/password`

Signs in to a store that takes an email and a password, for the card's
person, and links the account to them.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `clerkToken`

### Request body

`application/json`: [`ClerkStorePassword`](schemas.md#clerkstorepassword)

- `store` *string*, **required** — The store to sign in to.
- `email` *string*, **required** — The account's email or user name at the store.
- `password` *string*, **required** — The account's password at the store; never logged.

### Responses

- `204` — The account was connected. No body.
- `400` — The body is not a valid request, no deployed store has that id, the store takes no password, or it refused the sign-in (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — No library card was sent, or it no longer works (`unauthorized`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the person to connect store accounts, the connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `404` — The library does not serve clerks on this address (`node_api_unmounted`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `409` — The account has no saved sign-in when the login links it: a revoke took it back meanwhile. Signing in again connects it. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is longer than 16384 bytes. As `text/plain`, when the body is larger than 2 MB. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. As `text/plain`, when the request did not declare a JSON body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `503` — The library could not check the card; try again (`session_check_unavailable`). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/clerk/v1/stores/password' \
    -X POST \
    -H 'Authorization: Bookclerk-Clerk <token>' \
    -H 'Content-Type: application/json' \
    -d '{"store": "libro", "email": "reader@example.com", "password": "correct horse battery staple"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/clerk/v1/stores/password' `
    -Method Post `
    -Headers @{ Authorization = 'Bookclerk-Clerk <token>' } `
    -ContentType 'application/json' `
    -Body '{"store": "libro", "email": "reader@example.com", "password": "correct horse battery staple"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/clerk/v1/stores/password",
    headers={"Authorization": "Bookclerk-Clerk <token>"},
    json={"store": "libro", "email": "reader@example.com", "password": "correct horse battery staple"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/clerk/v1/stores/password", {
  method: "POST",
  headers: { Authorization: "Bookclerk-Clerk <token>", "Content-Type": "application/json" },
  body: JSON.stringify({"store": "libro", "email": "reader@example.com", "password": "correct horse battery staple"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/clerk/v1/stores/password")
    .header("Authorization", "Bookclerk-Clerk <token>")
    .json(&serde_json::json!({"store": "libro", "email": "reader@example.com", "password": "correct horse battery staple"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `204`: The account was connected. No body.

Status `400`: The body is not a valid request, no deployed store has that id, the store takes no password, or it refused the sign-in (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "unknown source"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `401`: No library card was sent, or it no longer works (`unauthorized`).

```json
{
  "error": "unauthorized"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `403`: The library's administrator has not allowed the person to connect store accounts, the connection failed the transport policy (`transport_insecure`), or the person must enroll a second factor first (`mfa_enrollment_required`).

```json
{
  "error": "this library's administrator hasn't allowed you to connect store accounts here"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `404`: The library does not serve clerks on this address (`node_api_unmounted`).

```json
{
  "error": "node_api_unmounted"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `409`: The account has no saved sign-in when the login links it: a revoke took it back meanwhile. Signing in again connects it.

```json
{
  "error": "this account has no saved sign-in (it was disconnected while the sign-in finished); sign in again"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `413`: The body is longer than 16384 bytes. As `text/plain`, when the body is larger than 2 MB.

```json
{
  "error": "the body is at most 16384 bytes"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `415`: The request did not declare an `application/json` body. As `text/plain`, when the request did not declare a JSON body.

```json
{
  "error": "the body must be sent as application/json"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
    }
  }
}
```

Status `422`: The JSON does not fit the body: a missing field, a wrong type or an unknown shape.

```text
Failed to deserialize the JSON body into the target type: missing field `store` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `503`: The library could not check the card; try again (`session_check_unavailable`).

```json
{
  "error": "session_check_unavailable"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of every portal error response.",
  "required": [
    "error"
  ],
  "properties": {
    "error": {
      "type": "string",
      "description": "Operator-facing error text (no structured code).",
      "example": "not signed in"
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
