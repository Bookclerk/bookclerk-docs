# Accounts

Store accounts a library user connects (the Accounts page).

Back to the [web API reference](README.md).

## `POST /api/portal/redeem`

Redeems a claim ticket, optionally setting a first password, and sets the session cookie.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Request body

`application/json`: [`RedeemBody`](schemas.md#redeembody)

- `ticket` *string*, **required** — Raw claim-ticket token to redeem into a portal session.
- `nonce` *string*, **required** — Browser-generated one-time nonce persisted across HTTP retries.
- `password` *string or null* — Required when the linked local user has no password (invite / reset).

### Responses

- `200` — Signed in; the response sets the portal session cookie. Body: [`PortalOk`](schemas.md#portalok) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
- `400` — The ticket or nonce is invalid, used or expired, the ticket's integration is not deployed here, a first local claim needs a password of at least 8 characters, or the library refused the claim (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `429` — Too many tickets from this client did not redeem; try again after `Retry-After` seconds. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `503` — The library's atomic redeem did not answer in time or its reply was lost; redeem again with the same ticket and nonce. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/redeem' \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"ticket": "3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f2a4c6e8b0d1f3a", "nonce": "a7c3e9f1b5d2486e0f3a9c7b1d5e2f8a4c6b0d9e3f7a1c5b8d2e6f0a4c8b1d3e"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/redeem' `
    -Method Post `
    -ContentType 'application/json' `
    -Body '{"ticket": "3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f2a4c6e8b0d1f3a", "nonce": "a7c3e9f1b5d2486e0f3a9c7b1d5e2f8a4c6b0d9e3f7a1c5b8d2e6f0a4c8b1d3e"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/redeem",
    json={"ticket": "3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f2a4c6e8b0d1f3a", "nonce": "a7c3e9f1b5d2486e0f3a9c7b1d5e2f8a4c6b0d9e3f7a1c5b8d2e6f0a4c8b1d3e"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/redeem", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({"ticket": "3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f2a4c6e8b0d1f3a", "nonce": "a7c3e9f1b5d2486e0f3a9c7b1d5e2f8a4c6b0d9e3f7a1c5b8d2e6f0a4c8b1d3e"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/redeem")
    .json(&serde_json::json!({"ticket": "3f9a1c7e5b2d4a6f8e0c1b3d5f7a9c2e4b6d8f0a1c3e5b7d9f2a4c6e8b0d1f3a", "nonce": "a7c3e9f1b5d2486e0f3a9c7b1d5e2f8a4c6b0d9e3f7a1c5b8d2e6f0a4c8b1d3e"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Signed in; the response sets the portal session cookie.

```json
{
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a portal route that has nothing to report beyond success.",
  "required": [
    "ok"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    }
  }
}
```

Status `400`: The ticket or nonce is invalid, used or expired, the ticket's integration is not deployed here, a first local claim needs a password of at least 8 characters, or the library refused the claim (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "integration `audiobookshelf` is not deployed on this host"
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
Failed to deserialize the JSON body into the target type: missing field `ticket` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `429`: Too many tickets from this client did not redeem; try again after `Retry-After` seconds.

```json
{
  "error": "Too many failed sign-in attempts. Try again in 45 seconds."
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

Status `503`: The library's atomic redeem did not answer in time or its reply was lost; redeem again with the same ticket and nonce.

```json
{
  "error": "The library did not answer in time. Try again."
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

## `POST /api/portal/login/integration`

Authenticates against an enabled integration and mints a portal session.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Request body

`application/json`: [`IntegrationLoginBody`](schemas.md#integrationloginbody)

- `provider` *string*, **required** — Integration plugin id (must be enabled in config).
- `username` *string*, **required** — Provider login name forwarded to `authenticate_user`.
- `password` *string*, **required** — Provider password; never logged.

### Responses

- `200` — Signed in through the integration; the response sets the portal session cookie. Body: [`PortalOk`](schemas.md#portalok) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
- `400` — The integration is not deployed here, does not take a username and password, or refused them, or the library database refused the step. As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `429` — Too many failed attempts from this client or for this account; try again after `Retry-After` seconds. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `503` — The integration's system did not answer, which does not count as a failed attempt, or the library did not. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/login/integration' \
    -X POST \
    -H 'Content-Type: application/json' \
    -d '{"provider": "audiobookshelf", "username": "dana", "password": "correct horse battery staple"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/login/integration' `
    -Method Post `
    -ContentType 'application/json' `
    -Body '{"provider": "audiobookshelf", "username": "dana", "password": "correct horse battery staple"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/login/integration",
    json={"provider": "audiobookshelf", "username": "dana", "password": "correct horse battery staple"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/login/integration", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({"provider": "audiobookshelf", "username": "dana", "password": "correct horse battery staple"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/login/integration")
    .json(&serde_json::json!({"provider": "audiobookshelf", "username": "dana", "password": "correct horse battery staple"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Signed in through the integration; the response sets the portal session cookie.

```json
{
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a portal route that has nothing to report beyond success.",
  "required": [
    "ok"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    }
  }
}
```

Status `400`: The integration is not deployed here, does not take a username and password, or refused them, or the library database refused the step. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "The library could not complete the sign-in. Try again."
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
Failed to deserialize the JSON body into the target type: missing field `provider` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `429`: Too many failed attempts from this client or for this account; try again after `Retry-After` seconds.

```json
{
  "error": "Too many failed sign-in attempts. Try again in 45 seconds."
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

Status `503`: The integration's system did not answer, which does not count as a failed attempt, or the library did not.

```json
{
  "error": "The app this account belongs to did not answer. Try again later."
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

## `POST /api/portal/logout`

Revokes the portal session row and clears the session cookie.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Responses

- `200` — Signed out; the cookie is cleared. Body: [`PortalOk`](schemas.md#portalok) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/logout' \
    -X POST
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/logout' `
    -Method Post
```

```python
import requests

response = requests.post("http://127.0.0.1:8787/api/portal/logout")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/logout", {
  method: "POST",
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/logout")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Signed out; the cookie is cleared.

```json
{
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a portal route that has nothing to report beyond success.",
  "required": [
    "ok"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    }
  }
}
```

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/portal/me`

Returns the signed-in portal identity, or 401 when the cookie is missing or expired.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Responses

- `200` — The signed-in identity. Body: [`MeResponse`](schemas.md#meresponse) (`application/json`)
  - `provider` *string*, **required** — Identity provider id (`local` or an integration plugin id).
  - `external_user_id` *string*, **required** — Provider-scoped user id stored on the portal identity row.
  - `label` *string or null* — Optional display label from the identity row.
- `400` — The library database refused the lookup. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/me' \
    -b 'bookclerk_portal_session=<portalSession>'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/me' `
    -WebSession $session
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/portal/me",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/me", {
  headers: { Cookie: "bookclerk_portal_session=<portalSession>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/portal/me")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The signed-in identity.

```json
{
  "provider": "local",
  "external_user_id": "user:7",
  "label": "Dana Reader"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body for `GET /me`.",
  "required": [
    "provider",
    "external_user_id"
  ],
  "properties": {
    "provider": {
      "type": "string",
      "description": "Identity provider id (`local` or an integration plugin id).",
      "example": "local"
    },
    "external_user_id": {
      "type": "string",
      "description": "Provider-scoped user id stored on the portal identity row.",
      "example": "user:7"
    },
    "label": {
      "type": [
        "string",
        "null"
      ],
      "description": "Optional display label from the identity row.",
      "example": "Dana Reader"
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

## `GET /api/portal/sources`

Lists the deployed content sources (one per plugin, through its default
instance) with portal auth mode, config options, and brand colors.

Only storefronts an account can be connected to, unless
`include_catalog_only` is set.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `include_catalog_only` (query) *boolean* — Also list catalog-only storefronts (`auth` is `none`): they publish lists and prices but have no account to connect.

### Responses

- `200` — Deployed content sources. Body: [`SourcesResponse`](schemas.md#sourcesresponse) (`application/json`)
  - `sources` *array of [`SourceInfo`](schemas.md#sourceinfo)*, **required** — Enabled storefronts the SPA may offer for connect / login. A catalog-only storefront (no sign-in) is listed only when asked for.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/portal/sources")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/portal/sources").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Deployed content sources.

```json
{
  "sources": [
    {
      "id": "libro",
      "name": "Libro.fm",
      "auth": "password",
      "open_titles": false,
      "config_options": [
        {
          "key": "container",
          "label": "Container",
          "values": []
        }
      ],
      "brand": {
        "bg": "#1F4E3D",
        "fg": "#F4F1EA",
        "accent": "#2F6B53",
        "logo": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
      }
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body for `GET /sources`.",
  "required": [
    "sources"
  ],
  "properties": {
    "sources": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One enabled storefront as shown on the portal Accounts page.",
        "required": [
          "id",
          "name",
          "auth",
          "open_titles",
          "brand"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Source plugin id (`audible`, `libro`, …).",
            "example": "libro"
          },
          "name": {
            "type": "string",
            "description": "Operator-facing storefront name.",
            "example": "Libro.fm"
          },
          "auth": {
            "type": "string",
            "description": "Portal auth mode (`password` or `oauth`; catalog-only `none` stores\nare not listed).",
            "example": "password"
          },
          "open_titles": {
            "type": "boolean",
            "description": "Whether the store's titles are free and need no sign-in, so any of\nthem can be added with `POST /api/store-books/take`.",
            "example": false
          },
          "config_options": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One storefront config option (key, label, allowed values).",
              "required": [
                "key",
                "label",
                "values"
              ],
              "properties": {
                "key": {
                  "type": "string",
                  "description": "Config table key (for example `container`).",
                  "example": "container"
                },
                "label": {
                  "type": "string",
                  "description": "Operator-facing option name.",
                  "example": "Container"
                },
                "values": {
                  "type": "array",
                  "items": {
                    "type": "object",
                    "description": "One allowed value for a storefront config option.",
                    "required": [
                      "id",
                      "label"
                    ],
                    "properties": {
                      "id": {
                        "type": "string",
                        "description": "Stored option value (for example `m4b`).",
                        "example": "m4b"
                      },
                      "label": {
                        "type": "string",
                        "description": "Operator-facing value label.",
                        "example": "M4B"
                      }
                    }
                  },
                  "description": "Allowed values the SPA may offer for this option."
                }
              }
            },
            "description": "Store-specific knobs the SPA can present (omitted when empty)."
          },
          "brand": {
            "type": "object",
            "description": "Storefront colors and logo href for the Accounts UI.",
            "required": [
              "bg",
              "fg",
              "accent",
              "logo"
            ],
            "properties": {
              "bg": {
                "type": "string",
                "description": "Background color (`#RRGGBB`).",
                "example": "#1F4E3D"
              },
              "fg": {
                "type": "string",
                "description": "Foreground / text color (`#RRGGBB`).",
                "example": "#F4F1EA"
              },
              "accent": {
                "type": "string",
                "description": "Accent color (`#RRGGBB`).",
                "example": "#2F6B53"
              },
              "logo": {
                "type": "string",
                "description": "Same-origin logo image (a 128 px copy of the brand's icon), or empty\nwhen there is none.",
                "example": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
              }
            }
          }
        }
      },
      "description": "Enabled storefronts the SPA may offer for connect / login. A\ncatalog-only storefront (no sign-in) is listed only when asked for."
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

## `POST /api/portal/sources/{id}/login`

Connects a password storefront, upserts the account, and links it to the signed-in identity.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `id` (path) *string*, **required** — Source plugin id.

### Request body

`application/json`: [`PasswordLoginBody`](schemas.md#passwordloginbody)

- `email` *string*, **required** — Store account email / username.
- `password` *string*, **required** — Store account password; never logged.

### Responses

- `200` — The account was connected. Body: [`SourceConnected`](schemas.md#sourceconnected) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
  - `account_id` *string*, **required** — The store's id for the account.
  - `source` *string*, **required** — The source's id, as listed by `GET /api/portal/sources`.
  - `plugin_key` *string*, **required** — The plugin that owns the account.
- `400` — No deployed source has that id, the source signs in through OAuth or has no sign-in, or the store or the library database refused the step (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `409` — The account has no saved sign-in when the login links it: a refused login of the same store account, or a revoke, took it back meanwhile (or the store's login saved none). Signing in again connects it. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<id>/login' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"email": "reader@example.com", "password": "correct horse battery staple"}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<id>/login' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"email": "reader@example.com", "password": "correct horse battery staple"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<id>/login",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"email": "reader@example.com", "password": "correct horse battery staple"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<id>/login", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"email": "reader@example.com", "password": "correct horse battery staple"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<id>/login")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"email": "reader@example.com", "password": "correct horse battery staple"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The account was connected.

```json
{
  "ok": true,
  "account_id": "reader@example.com",
  "source": "libro",
  "plugin_key": "bookclerk:source-libro"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a connected store account.",
  "required": [
    "ok",
    "account_id",
    "source",
    "plugin_key"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    },
    "account_id": {
      "type": "string",
      "description": "The store's id for the account.",
      "example": "reader@example.com"
    },
    "source": {
      "type": "string",
      "description": "The source's id, as listed by `GET /api/portal/sources`.",
      "example": "libro"
    },
    "plugin_key": {
      "type": "string",
      "description": "The plugin that owns the account.",
      "example": "bookclerk:source-libro"
    }
  }
}
```

Status `400`: No deployed source has that id, the source signs in through OAuth or has no sign-in, or the store or the library database refused the step (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON.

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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `409`: The account has no saved sign-in when the login links it: a refused login of the same store account, or a revoke, took it back meanwhile (or the store's login saved none). Signing in again connects it.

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
Failed to deserialize the JSON body into the target type: missing field `email` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sources/{id}/oauth/start`

Starts interactive OAuth for an OAuth storefront and returns the browser login URL.

Once the person finishes in the browser, the account is linked to them
and a scan of it is queued. The URL opens the library's own page, which
names the plugin and leads on to its sign-in. The desktop app's window gets an address on
this computer to open in the system browser.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `id` (path) *string*, **required** — Source plugin id.

### Responses

- `200` — The browser login URL. Body: [`OAuthStartUrl`](schemas.md#oauthstarturl) (`application/json`)
  - `url` *string*, **required** — The page to open: the library's own, which names the plugin that runs the sign-in and leads on to it. A path on the library's origin, bound to this sign-in; started from the desktop app's window, an address on this computer for the system browser that works once, within two minutes.
- `400` — No deployed source has that id, the source signs in with a password or has no sign-in, the store produced no login URL in time, the login stopped before it produced one, or the library database refused the step. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `503` — The desktop app's window asked, and the app serves no address on this computer for the browser to open. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<id>/oauth/start' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<id>/oauth/start' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<id>/oauth/start",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<id>/oauth/start", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<id>/oauth/start")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The browser login URL.

```json
{
  "url": "/api/portal/sign-in/0f1e2d3c4b5a69788796a5b4c3d2e1f0"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of an OAuth start: the browser login URL to open.",
  "required": [
    "url"
  ],
  "properties": {
    "url": {
      "type": "string",
      "description": "The page to open: the library's own, which names the plugin that runs\nthe sign-in and leads on to it. A path on the library's origin, bound\nto this sign-in; started from the desktop app's window, an address on\nthis computer for the system browser that works once, within two\nminutes.",
      "example": "/api/portal/sign-in/0f1e2d3c4b5a69788796a5b4c3d2e1f0"
    }
  }
}
```

Status `400`: No deployed source has that id, the source signs in with a password or has no sign-in, the store produced no login URL in time, the login stopped before it produced one, or the library database refused the step.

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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `503`: The desktop app's window asked, and the app serves no address on this computer for the browser to open.

```json
{
  "error": "your browser can't open the sign-in yet, because this app isn't reachable at localhost; another program may be using its address. Try again in a moment"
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

## `POST /api/portal/libro/login`

**Deprecated.**

Legacy `POST /libro/login` alias that forwards to the Libro password-login handler.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Request body

`application/json`: [`PasswordLoginBody`](schemas.md#passwordloginbody)

- `email` *string*, **required** — Store account email / username.
- `password` *string*, **required** — Store account password; never logged.

### Responses

- `200` — The account was connected. Body: [`SourceConnected`](schemas.md#sourceconnected) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
  - `account_id` *string*, **required** — The store's id for the account.
  - `source` *string*, **required** — The source's id, as listed by `GET /api/portal/sources`.
  - `plugin_key` *string*, **required** — The plugin that owns the account.
- `400` — The Libro.fm source is not deployed here, or the store or the library database refused the step (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/libro/login' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"email": "reader@example.com", "password": "correct horse battery staple"}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/libro/login' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"email": "reader@example.com", "password": "correct horse battery staple"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/libro/login",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"email": "reader@example.com", "password": "correct horse battery staple"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/libro/login", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"email": "reader@example.com", "password": "correct horse battery staple"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/libro/login")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"email": "reader@example.com", "password": "correct horse battery staple"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The account was connected.

```json
{
  "ok": true,
  "account_id": "reader@example.com",
  "source": "libro",
  "plugin_key": "bookclerk:source-libro"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a connected store account.",
  "required": [
    "ok",
    "account_id",
    "source",
    "plugin_key"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    },
    "account_id": {
      "type": "string",
      "description": "The store's id for the account.",
      "example": "reader@example.com"
    },
    "source": {
      "type": "string",
      "description": "The source's id, as listed by `GET /api/portal/sources`.",
      "example": "libro"
    },
    "plugin_key": {
      "type": "string",
      "description": "The plugin that owns the account.",
      "example": "bookclerk:source-libro"
    }
  }
}
```

Status `400`: The Libro.fm source is not deployed here, or the store or the library database refused the step (the body carries its message). As `text/plain`, when the body is not syntactically valid JSON.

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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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
Failed to deserialize the JSON body into the target type: missing field `email` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/audible/start`

**Deprecated.**

Legacy `POST /audible/start` alias that forwards to Audible OAuth start.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Responses

- `200` — The browser login URL. Body: [`OAuthStartUrl`](schemas.md#oauthstarturl) (`application/json`)
  - `url` *string*, **required** — The page to open: the library's own, which names the plugin that runs the sign-in and leads on to it. A path on the library's origin, bound to this sign-in; started from the desktop app's window, an address on this computer for the system browser that works once, within two minutes.
- `400` — The Audible source is not deployed here, the store produced no login URL in time, the login stopped before it produced one, or the library database refused the step. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `503` — The desktop app's window asked, and the app serves no address on this computer for the browser to open. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/audible/start' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/audible/start' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/audible/start",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/audible/start", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/audible/start")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The browser login URL.

```json
{
  "url": "/api/portal/sign-in/0f1e2d3c4b5a69788796a5b4c3d2e1f0"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of an OAuth start: the browser login URL to open.",
  "required": [
    "url"
  ],
  "properties": {
    "url": {
      "type": "string",
      "description": "The page to open: the library's own, which names the plugin that runs\nthe sign-in and leads on to it. A path on the library's origin, bound\nto this sign-in; started from the desktop app's window, an address on\nthis computer for the system browser that works once, within two\nminutes.",
      "example": "/api/portal/sign-in/0f1e2d3c4b5a69788796a5b4c3d2e1f0"
    }
  }
}
```

Status `400`: The Audible source is not deployed here, the store produced no login URL in time, the login stopped before it produced one, or the library database refused the step.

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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: The library's administrator has not allowed the caller to connect store accounts here. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `503`: The desktop app's window asked, and the app serves no address on this computer for the browser to open.

```json
{
  "error": "your browser can't open the sign-in yet, because this app isn't reachable at localhost; another program may be using its address. Try again in a moment"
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

## `GET /api/portal/connections`

Lists store accounts linked to the signed-in identity, including disabled sources.

`signing_in` names the stores the caller has a browser sign-in open for on
this host. A store leaves it once that sign-in ends, and a connected
account is listed by then.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Responses

- `200` — Store accounts linked to the caller. Body: [`ConnectionsResponse`](schemas.md#connectionsresponse) (`application/json`)
  - `connections` *array of [`ConnectionInfo`](schemas.md#connectioninfo)*, **required** — Linked store accounts the SPA may show or revoke.
  - `signing_in` *array of string*, **required** — Ids of the stores the caller has a browser sign-in open for on this host, in order. A sign-in ends when it connects an account, fails or runs out of time (five minutes).
- `400` — The library database refused the lookup. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/connections' \
    -b 'bookclerk_portal_session=<portalSession>'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/connections' `
    -WebSession $session
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/portal/connections",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/connections", {
  headers: { Cookie: "bookclerk_portal_session=<portalSession>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/portal/connections")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: Store accounts linked to the caller.

```json
{
  "connections": [
    {
      "account_id": "reader@example.com",
      "source": "libro",
      "plugin_key": "platform:bookclerk/bookclerk-plugin-source-libro#libro",
      "label": "Household",
      "connection_status": "active",
      "source_enabled": true,
      "scan": {
        "enabled": true,
        "checked_at": "2026-12-23T15:00:00Z",
        "title_count": 42
      },
      "brand": {
        "bg": "#1F4E3D",
        "fg": "#F4F1EA",
        "accent": "#2F6B53",
        "logo": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
      },
      "pace": {
        "mode": "default",
        "downloads_per_day": 100,
        "min_gap_seconds": 30,
        "store_downloads_per_day": 100,
        "store_min_gap_seconds": 30,
        "custom_downloads_per_day": null,
        "custom_min_gap_seconds": null,
        "downloads_last_day": 12,
        "cooldown_until": null,
        "next_automatic_at": null
      },
      "personal_sync": {
        "enabled": true,
        "reads": [
          "position",
          "finished",
          "ratings",
          "review"
        ],
        "writes": [
          "position",
          "finished",
          "ratings",
          "review"
        ],
        "pulled_at": "2026-12-16T04:00:00Z",
        "pushed_at": "2026-12-16T04:01:00Z",
        "last_error": null
      },
      "permissions": [
        {
          "permission": "cover_lookup",
          "title": "Look up covers elsewhere",
          "description": "Sends the book's title to the service.",
          "service": "covers.example.com",
          "question": "6f1c1f0e-6f0b-4a53-9a51-0c6b7d6f3f0a",
          "answer": "asked"
        }
      ]
    }
  ],
  "signing_in": [
    "audible"
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body for `GET /connections`.",
  "required": [
    "connections",
    "signing_in"
  ],
  "properties": {
    "connections": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One linked store account on the portal Accounts page.",
        "required": [
          "account_id",
          "source",
          "plugin_key",
          "connection_status",
          "source_enabled",
          "scan",
          "pace",
          "permissions"
        ],
        "properties": {
          "account_id": {
            "type": "string",
            "description": "Store account id (unique within its source).",
            "example": "reader@example.com"
          },
          "source": {
            "type": "string",
            "description": "Source plugin id that owns this account.",
            "example": "libro"
          },
          "plugin_key": {
            "type": "string",
            "description": "Provenance-qualified PluginKey that owns the account.",
            "example": "platform:bookclerk/bookclerk-plugin-source-libro#libro"
          },
          "label": {
            "type": [
              "string",
              "null"
            ],
            "description": "Operator-facing account label when the store provided one.",
            "example": "Household"
          },
          "connection_status": {
            "type": "string",
            "description": "Connection state (`active`, revoked, …); defaults to `active` if the account row is missing.",
            "example": "active"
          },
          "source_enabled": {
            "type": "boolean",
            "description": "Whether `[sources.<id>] enabled` is currently true (new connects blocked when false).",
            "example": true
          },
          "scan": {
            "type": "object",
            "description": "How the account is checked for new books.",
            "required": [
              "enabled",
              "title_count"
            ],
            "properties": {
              "enabled": {
                "type": "boolean",
                "description": "Whether scheduled scans include the account.",
                "example": true
              },
              "checked_at": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "When a scan last read the account to its end (RFC 3339); absent before the first\none.",
                "example": "2026-12-23T15:00:00Z"
              },
              "title_count": {
                "type": "integer",
                "format": "int64",
                "description": "Titles the library holds through the account.",
                "example": 42,
                "minimum": 0
              }
            }
          },
          "brand": {
            "oneOf": [
              {
                "type": "object",
                "description": "Storefront or integration brand when a plugin or fallback palette is available.",
                "required": [
                  "bg",
                  "fg",
                  "accent",
                  "logo"
                ],
                "properties": {
                  "bg": {
                    "type": "string",
                    "description": "Background color (`#RRGGBB`).",
                    "example": "#1F4E3D"
                  },
                  "fg": {
                    "type": "string",
                    "description": "Foreground / text color (`#RRGGBB`).",
                    "example": "#F4F1EA"
                  },
                  "accent": {
                    "type": "string",
                    "description": "Accent color (`#RRGGBB`).",
                    "example": "#2F6B53"
                  },
                  "logo": {
                    "type": "string",
                    "description": "Same-origin logo image (a 128 px copy of the brand's icon), or empty\nwhen there is none.",
                    "example": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "pace": {
            "type": "object",
            "description": "How fast Bookclerk downloads from this account when it starts the\ndownloads itself.",
            "required": [
              "mode",
              "min_gap_seconds",
              "downloads_last_day"
            ],
            "properties": {
              "mode": {
                "type": "string",
                "description": "`default` (the store's pace), `custom` or `unlimited`.",
                "example": "default"
              },
              "downloads_per_day": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int32",
                "description": "Downloads allowed in any rolling 24 hours now in force; `null` for\nno daily budget.",
                "example": 100,
                "minimum": 0
              },
              "min_gap_seconds": {
                "type": "integer",
                "format": "int64",
                "description": "Seconds between two downloads now in force.",
                "example": 30,
                "minimum": 0
              },
              "store_downloads_per_day": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int32",
                "description": "The store's declared daily budget; `null` when it declares none or\nits plugin is not deployed here.",
                "example": 100,
                "minimum": 0
              },
              "store_min_gap_seconds": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int64",
                "description": "The store's declared gap in seconds; `null` when its plugin is not\ndeployed here.",
                "example": 30,
                "minimum": 0
              },
              "custom_downloads_per_day": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int32",
                "description": "Custom daily budget the operator set, when `mode` is `custom`.",
                "example": null,
                "minimum": 0
              },
              "custom_min_gap_seconds": {
                "type": [
                  "integer",
                  "null"
                ],
                "format": "int32",
                "description": "Custom gap the operator set, when `mode` is `custom`.",
                "example": null,
                "minimum": 0
              },
              "downloads_last_day": {
                "type": "integer",
                "description": "Downloads from this account in the last 24 hours, by hand or not.",
                "example": 12,
                "minimum": 0
              },
              "cooldown_until": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "End of the cool-down the store asked for (RFC 3339), when one is\nrunning.",
                "example": null
              },
              "next_automatic_at": {
                "type": [
                  "string",
                  "null"
                ],
                "description": "When the next automatic download may start (RFC 3339); `null` when\none may start now.",
                "example": null
              }
            }
          },
          "personal_sync": {
            "oneOf": [
              {
                "type": "object",
                "description": "The patron's own state that syncs with this account; absent when\nits store syncs none or its plugin is not deployed here.",
                "required": [
                  "enabled",
                  "reads",
                  "writes"
                ],
                "properties": {
                  "enabled": {
                    "type": "boolean",
                    "description": "Whether position, finished, ratings and reviews sync with the\naccount.",
                    "example": true
                  },
                  "reads": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "The fields Bookclerk reads from the store: `position`, `finished`,\n`ratings`, `review`.",
                    "example": [
                      "position",
                      "finished",
                      "ratings",
                      "review"
                    ]
                  },
                  "writes": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "The fields Bookclerk writes to the store. A review is written only\nwhen the patron ticks \"Also post on the store\" for it.",
                    "example": [
                      "position",
                      "finished",
                      "ratings",
                      "review"
                    ]
                  },
                  "pulled_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "When the last pull finished (RFC 3339).",
                    "example": "2026-12-16T04:00:00Z"
                  },
                  "pushed_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "When the last push finished (RFC 3339).",
                    "example": "2026-12-16T04:01:00Z"
                  },
                  "last_error": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Why the last sync failed, when it did.",
                    "example": null
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "permissions": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "Whether a store's plugin may use one outside service with one store\naccount (`docs/server/stores.md#outside-services`).",
              "required": [
                "permission",
                "title",
                "description",
                "service",
                "question",
                "answer"
              ],
              "properties": {
                "permission": {
                  "type": "string",
                  "description": "Key of the permission in the plugin's manifest; names it in the route\nthat answers it.",
                  "example": "cover_lookup"
                },
                "title": {
                  "type": "string",
                  "description": "The plugin's own short name for what it asks for.",
                  "example": "Look up covers elsewhere"
                },
                "description": {
                  "type": "string",
                  "description": "The plugin's own account of what the service gets and why.",
                  "example": "Sends the book's title to the service."
                },
                "service": {
                  "type": "string",
                  "description": "The outside service, as a plain name or a host name with an optional\nport; never a URL.",
                  "example": "covers.example.com"
                },
                "question": {
                  "type": "string",
                  "description": "Id of this question, to send back with the answer; new whenever the\nservice changes.",
                  "example": "6f1c1f0e-6f0b-4a53-9a51-0c6b7d6f3f0a"
                },
                "answer": {
                  "type": "string",
                  "description": "`asked` while the owner has not answered, then `allowed` or\n`refused`. The plugin may use the service only while it is `allowed`.",
                  "example": "asked"
                }
              }
            },
            "description": "The outside services a download from this account needed, each with\nits owner's answer; empty until a download needed one."
          }
        }
      },
      "description": "Linked store accounts the SPA may show or revoke."
    },
    "signing_in": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Ids of the stores the caller has a browser sign-in open for on this\nhost, in order. A sign-in ends when it connects an account, fails or\nruns out of time (five minutes).",
      "example": [
        "audible"
      ]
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

## `POST /api/portal/sources/{source}/connections/{account_id}/revoke`

Marks a store account revoked, signs it out, deletes its stored credentials, then unlinks it.

The account is addressed by `(source, account_id)`: the same store id may
exist under two plugins. `source` is the alias or plugin key of the link.

Links are exclusive (one identity per account), so the caller's link is
the account's only one and revoking it always clears the credentials.
Every step runs while the link still exists, in this order: the account
is marked revoked (which also turns scanning off, so no job picks it up
half-cleaned) and its holdings and scan checkpoints go; the plugin signs
it out at the store (for example, Audible deregisters its device), best
effort; then one atomic batch, guarded on the link and serialized with
logins of the same store account, marks it revoked again, deletes its
`encrypted_secrets` rows and removes the link. Any failed library step
answers 503 and keeps the link, so the same request retries the
cleanup. Already-acquired library rows stay (product policy).

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `source` (path) *string*, **required** — Source plugin id.
- `account_id` (path) *string*, **required** — Store account id.

### Responses

- `200` — The account was marked revoked, its stored credentials were deleted, and it was unlinked. Body: [`PortalOk`](schemas.md#portalok) (`application/json`)
  - `ok` *boolean*, **required** — Always `true`.
- `400` — The account is not linked to this identity (also when a concurrent revoke unlinked it first), or the library database refused to read this identity's links (the body carries its message). Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `503` — A cleanup step failed: marking the account revoked, or the batch that deletes its stored credentials and removes the link. The account stays linked, so repeating the request runs the cleanup again. When the cleanup task itself stopped, the daemon log names it; a repeat either finishes the cleanup or, if the unlink had already run, answers 400 `account not linked to this identity`. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/revoke' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/revoke' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' }
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/revoke",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/revoke", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/revoke")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The account was marked revoked, its stored credentials were deleted, and it was unlinked.

```json
{
  "ok": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON body of a portal route that has nothing to report beyond success.",
  "required": [
    "ok"
  ],
  "properties": {
    "ok": {
      "type": "boolean",
      "description": "Always `true`.",
      "example": true
    }
  }
}
```

Status `400`: The account is not linked to this identity (also when a concurrent revoke unlinked it first), or the library database refused to read this identity's links (the body carries its message).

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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `503`: A cleanup step failed: marking the account revoked, or the batch that deletes its stored credentials and removes the link. The account stays linked, so repeating the request runs the cleanup again. When the cleanup task itself stopped, the daemon log names it; a repeat either finishes the cleanup or, if the unlink had already run, answers 400 `account not linked to this identity`.

```json
{
  "error": "revoke cleanup failed: ORM / database plugin error: Execution Error: error returned from database: database is locked"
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

## `POST /api/portal/sources/{source}/connections/{account_id}/pace`

Changes how fast Bookclerk downloads from one of the caller's store
accounts when it starts the downloads itself, and returns the result.

The body sets `mode` (`default`, `custom` or `unlimited`); a custom pace
carries `downloads_per_day` (1 to 10000) and/or `min_gap_seconds` (0 to
86400). `clear_cooldown: true` also ends a cool-down the store asked
for. Downloads a person starts are never held, whatever the pace.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `source` (path) *string*, **required** — Source plugin id or PluginKey.
- `account_id` (path) *string*, **required** — Store account id.

### Request body

`application/json`: [`PaceRequestBody`](schemas.md#pacerequestbody)

- `mode` *[`PaceModeSchema`](schemas.md#pacemodeschema) or null* — `default`, `custom` or `unlimited`. Leave it out to only end the cool-down (then `clear_cooldown` must be `true`) and keep the stored pace.
- `downloads_per_day` *integer (int32) or null* — Custom downloads per rolling 24 hours; `custom` only. At least 1; at most 10000.
- `min_gap_seconds` *integer (int32) or null* — Custom seconds between downloads; `custom` only. At least 0; at most 86400.
- `clear_cooldown` *boolean or null* — Also end a cool-down the store asked for.

### Responses

- `200` — The pace was stored; the account's pace as it now stands. Body: [`PaceView`](schemas.md#paceview) (`application/json`)
  - `mode` *string*, **required** — `default` (the store's pace), `custom` or `unlimited`.
  - `downloads_per_day` *integer (int32) or null* — Downloads allowed in any rolling 24 hours now in force; `null` for no daily budget. At least 0.
  - `min_gap_seconds` *integer (int64)*, **required** — Seconds between two downloads now in force. At least 0.
  - `store_downloads_per_day` *integer (int32) or null* — The store's declared daily budget; `null` when it declares none or its plugin is not deployed here. At least 0.
  - `store_min_gap_seconds` *integer (int64) or null* — The store's declared gap in seconds; `null` when its plugin is not deployed here. At least 0.
  - `custom_downloads_per_day` *integer (int32) or null* — Custom daily budget the operator set, when `mode` is `custom`. At least 0.
  - `custom_min_gap_seconds` *integer (int32) or null* — Custom gap the operator set, when `mode` is `custom`. At least 0.
  - `downloads_last_day` *integer*, **required** — Downloads from this account in the last 24 hours, by hand or not. At least 0.
  - `cooldown_until` *string or null* — End of the cool-down the store asked for (RFC 3339), when one is running.
  - `next_automatic_at` *string or null* — When the next automatic download may start (RFC 3339); `null` when one may start now.
- `400` — The body breaks a rule, or the account is not linked to this identity. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `413` — The body is longer than 4096 bytes. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/pace' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/pace' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/pace",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/pace", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/pace")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The pace was stored; the account's pace as it now stands.

```json
{
  "mode": "default",
  "downloads_per_day": 100,
  "min_gap_seconds": 30,
  "store_downloads_per_day": 100,
  "store_min_gap_seconds": 30,
  "custom_downloads_per_day": null,
  "custom_min_gap_seconds": null,
  "downloads_last_day": 12,
  "cooldown_until": null,
  "next_automatic_at": null
}
```

Schema:

```json
{
  "type": "object",
  "description": "How fast Bookclerk downloads from one store account when it starts the\ndownloads itself, for the Accounts page.",
  "required": [
    "mode",
    "min_gap_seconds",
    "downloads_last_day"
  ],
  "properties": {
    "mode": {
      "type": "string",
      "description": "`default` (the store's pace), `custom` or `unlimited`.",
      "example": "default"
    },
    "downloads_per_day": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int32",
      "description": "Downloads allowed in any rolling 24 hours now in force; `null` for\nno daily budget.",
      "example": 100,
      "minimum": 0
    },
    "min_gap_seconds": {
      "type": "integer",
      "format": "int64",
      "description": "Seconds between two downloads now in force.",
      "example": 30,
      "minimum": 0
    },
    "store_downloads_per_day": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int32",
      "description": "The store's declared daily budget; `null` when it declares none or\nits plugin is not deployed here.",
      "example": 100,
      "minimum": 0
    },
    "store_min_gap_seconds": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int64",
      "description": "The store's declared gap in seconds; `null` when its plugin is not\ndeployed here.",
      "example": 30,
      "minimum": 0
    },
    "custom_downloads_per_day": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int32",
      "description": "Custom daily budget the operator set, when `mode` is `custom`.",
      "example": null,
      "minimum": 0
    },
    "custom_min_gap_seconds": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int32",
      "description": "Custom gap the operator set, when `mode` is `custom`.",
      "example": null,
      "minimum": 0
    },
    "downloads_last_day": {
      "type": "integer",
      "description": "Downloads from this account in the last 24 hours, by hand or not.",
      "example": 12,
      "minimum": 0
    },
    "cooldown_until": {
      "type": [
        "string",
        "null"
      ],
      "description": "End of the cool-down the store asked for (RFC 3339), when one is\nrunning.",
      "example": null
    },
    "next_automatic_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the next automatic download may start (RFC 3339); `null` when\none may start now.",
      "example": null
    }
  }
}
```

Status `400`: The body breaks a rule, or the account is not linked to this identity.

```json
{
  "error": "invalid input: pace body: a custom pace needs downloads_per_day or min_gap_seconds"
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `413`: The body is longer than 4096 bytes.

```json
{
  "error": "the body is at most 4096 bytes"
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

Status `415`: The request did not declare an `application/json` body.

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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sources/{source}/connections/{account_id}/personal-sync`

Turns the sync of the caller's own listening position, finished flags,
ratings and reviews with one of their store accounts on or off.

On by default for a store that declares personal-state fields; a review
is still posted only when the patron ticks "Also post on the store".

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `source` (path) *string*, **required** — Source plugin id or PluginKey.
- `account_id` (path) *string*, **required** — Store account id.

### Request body

`application/json`: [`PersonalSyncRequestBody`](schemas.md#personalsyncrequestbody)

- `enabled` *boolean*, **required** — Whether the account's position, finished, ratings and reviews sync.

### Responses

- `200` — The switch was stored; the account's sync as it now stands. Body: [`PersonalSyncView`](schemas.md#personalsyncview) (`application/json`)
  - `enabled` *boolean*, **required** — Whether position, finished, ratings and reviews sync with the account.
  - `reads` *array of string*, **required** — The fields Bookclerk reads from the store: `position`, `finished`, `ratings`, `review`.
  - `writes` *array of string*, **required** — The fields Bookclerk writes to the store. A review is written only when the patron ticks "Also post on the store" for it.
  - `pulled_at` *string or null* — When the last pull finished (RFC 3339).
  - `pushed_at` *string or null* — When the last push finished (RFC 3339).
  - `last_error` *string or null* — Why the last sync failed, when it did.
- `400` — The body is not `{"enabled": true|false}`, the account is not linked to this identity, or its store syncs no personal state. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `413` — The body is longer than 256 bytes. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/personal-sync' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"enabled": false}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/personal-sync' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"enabled": false}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/personal-sync",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"enabled": False},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/personal-sync", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"enabled": false}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/personal-sync")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"enabled": false}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The switch was stored; the account's sync as it now stands.

```json
{
  "enabled": true,
  "reads": [
    "position",
    "finished",
    "ratings",
    "review"
  ],
  "writes": [
    "position",
    "finished",
    "ratings",
    "review"
  ],
  "pulled_at": "2026-12-16T04:00:00Z",
  "pushed_at": "2026-12-16T04:01:00Z",
  "last_error": null
}
```

Schema:

```json
{
  "type": "object",
  "description": "The patron's own state that syncs with one store account, for the\nAccounts page (`docs/adr/store-personal-state.md`).",
  "required": [
    "enabled",
    "reads",
    "writes"
  ],
  "properties": {
    "enabled": {
      "type": "boolean",
      "description": "Whether position, finished, ratings and reviews sync with the\naccount.",
      "example": true
    },
    "reads": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The fields Bookclerk reads from the store: `position`, `finished`,\n`ratings`, `review`.",
      "example": [
        "position",
        "finished",
        "ratings",
        "review"
      ]
    },
    "writes": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The fields Bookclerk writes to the store. A review is written only\nwhen the patron ticks \"Also post on the store\" for it.",
      "example": [
        "position",
        "finished",
        "ratings",
        "review"
      ]
    },
    "pulled_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the last pull finished (RFC 3339).",
      "example": "2026-12-16T04:00:00Z"
    },
    "pushed_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When the last push finished (RFC 3339).",
      "example": "2026-12-16T04:01:00Z"
    },
    "last_error": {
      "type": [
        "string",
        "null"
      ],
      "description": "Why the last sync failed, when it did.",
      "example": null
    }
  }
}
```

Status `400`: The body is not `{"enabled": true|false}`, the account is not linked to this identity, or its store syncs no personal state.

```json
{
  "error": "invalid input: personal-sync body: invalid type: string \"yes\", expected a boolean at line 1 column 16"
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `413`: The body is longer than 256 bytes.

```json
{
  "error": "the body is at most 256 bytes"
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

Status `415`: The request did not declare an `application/json` body.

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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sources/{source}/connections/{account_id}/permissions/{permission}`

Answers whether a store's plugin may use an outside service with one of
the caller's own store accounts.

The answer covers the permission and the service shown on the account
only: another service is asked about again.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `source` (path) *string*, **required** — Source plugin id or PluginKey.
- `account_id` (path) *string*, **required** — Store account id.
- `permission` (path) *string*, **required** — Key of the permission, as the account lists it.
- `question` (query) *string*, **required** — The `question` the owner was shown. The answer is refused when the account is asked another one by now.

### Request body

`application/json`: [`PermissionRequestBody`](schemas.md#permissionrequestbody)

- `enabled` *boolean*, **required** — Whether the store's plugin may use the service with this account.

### Responses

- `200` — The answer was stored; the question as it now stands. Body: [`ConnectionPermissionView`](schemas.md#connectionpermissionview) (`application/json`)
  - `permission` *string*, **required** — Key of the permission in the plugin's manifest; names it in the route that answers it.
  - `title` *string*, **required** — The plugin's own short name for what it asks for.
  - `description` *string*, **required** — The plugin's own account of what the service gets and why.
  - `service` *string*, **required** — The outside service, as a plain name or a host name with an optional port; never a URL.
  - `question` *string*, **required** — Id of this question, to send back with the answer; new whenever the service changes.
  - `answer` *string*, **required** — `asked` while the owner has not answered, then `allowed` or `refused`. The plugin may use the service only while it is `allowed`.
- `400` — The body is not `{"enabled": true|false}`, the account is not linked to this identity, no download has needed the permission, or the question is now about another service. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `413` — The body is longer than 256 bytes. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/permissions/<permission>?question=string' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"enabled": true}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/permissions/<permission>?question=string' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"enabled": true}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/permissions/<permission>?question=string",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"enabled": True},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/permissions/<permission>?question=string", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"enabled": true}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/permissions/<permission>?question=string")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"enabled": true}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The answer was stored; the question as it now stands.

```json
{
  "permission": "cover_lookup",
  "title": "Look up covers elsewhere",
  "description": "Sends the book's title to the service.",
  "service": "covers.example.com",
  "question": "6f1c1f0e-6f0b-4a53-9a51-0c6b7d6f3f0a",
  "answer": "asked"
}
```

Schema:

```json
{
  "type": "object",
  "description": "Whether a store's plugin may use one outside service with one store\naccount (`docs/server/stores.md#outside-services`).",
  "required": [
    "permission",
    "title",
    "description",
    "service",
    "question",
    "answer"
  ],
  "properties": {
    "permission": {
      "type": "string",
      "description": "Key of the permission in the plugin's manifest; names it in the route\nthat answers it.",
      "example": "cover_lookup"
    },
    "title": {
      "type": "string",
      "description": "The plugin's own short name for what it asks for.",
      "example": "Look up covers elsewhere"
    },
    "description": {
      "type": "string",
      "description": "The plugin's own account of what the service gets and why.",
      "example": "Sends the book's title to the service."
    },
    "service": {
      "type": "string",
      "description": "The outside service, as a plain name or a host name with an optional\nport; never a URL.",
      "example": "covers.example.com"
    },
    "question": {
      "type": "string",
      "description": "Id of this question, to send back with the answer; new whenever the\nservice changes.",
      "example": "6f1c1f0e-6f0b-4a53-9a51-0c6b7d6f3f0a"
    },
    "answer": {
      "type": "string",
      "description": "`asked` while the owner has not answered, then `allowed` or\n`refused`. The plugin may use the service only while it is `allowed`.",
      "example": "asked"
    }
  }
}
```

Status `400`: The body is not `{"enabled": true|false}`, the account is not linked to this identity, no download has needed the permission, or the question is now about another service.

```json
{
  "error": "invalid input: permission body: invalid type: string \"yes\", expected a boolean at line 1 column 16"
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `413`: The body is longer than 256 bytes.

```json
{
  "error": "the body is at most 256 bytes"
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

Status `415`: The request did not declare an `application/json` body.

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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sources/{source}/connections/{account_id}/scan`

Sets whether one of the caller's own store accounts is checked for new
books.

An account that is not checked keeps its books and can still be scanned
by name. Turning the checks on starts no scan; the next scheduled one
includes the account.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `portalSession`

### Parameters

- `source` (path) *string*, **required** — Source plugin id or PluginKey.
- `account_id` (path) *string*, **required** — Store account id.

### Request body

`application/json`: [`ConnectionScanRequestBody`](schemas.md#connectionscanrequestbody)

- `enabled` *boolean*, **required** — Whether scheduled scans include the account.

### Responses

- `200` — The switch was stored; the account's checks as they now stand. Body: [`ConnectionScanView`](schemas.md#connectionscanview) (`application/json`)
  - `enabled` *boolean*, **required** — Whether scheduled scans include the account.
  - `checked_at` *string or null* — When a scan last read the account to its end (RFC 3339); absent before the first one.
  - `title_count` *integer (int64)*, **required** — Titles the library holds through the account. At least 0.
- `400` — The body is not `{"enabled": true|false}`, or the account is not linked to this identity or is signed out. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `401` — The caller is not signed in, or the portal session expired. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `403` — A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `413` — The body is longer than 256 bytes. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `415` — The request did not declare an `application/json` body. Body: [`PortalErrorBody`](schemas.md#portalerrorbody) (`application/json`)
  - `error` *string*, **required** — Operator-facing error text (no structured code).
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/scan' \
    -X POST \
    -b 'bookclerk_portal_session=<portalSession>' \
    -H 'Origin: http://127.0.0.1:8787' \
    -H 'Content-Type: application/json' \
    -d '{"enabled": false}'
```

```powershell
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession
$session.Cookies.Add((New-Object System.Net.Cookie('bookclerk_portal_session', '<portalSession>', '/', '127.0.0.1')))
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/scan' `
    -Method Post `
    -WebSession $session `
    -Headers @{ Origin = 'http://127.0.0.1:8787' } `
    -ContentType 'application/json' `
    -Body '{"enabled": false}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/scan",
    headers={"Cookie": "bookclerk_portal_session=<portalSession>", "Origin": "http://127.0.0.1:8787"},
    json={"enabled": False},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/scan", {
  method: "POST",
  headers: { Cookie: "bookclerk_portal_session=<portalSession>", Origin: "http://127.0.0.1:8787", "Content-Type": "application/json" },
  body: JSON.stringify({"enabled": false}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sources/<source>/connections/<account_id>/scan")
    .header("Cookie", "bookclerk_portal_session=<portalSession>")
    .header("Origin", "http://127.0.0.1:8787")
    .json(&serde_json::json!({"enabled": false}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The switch was stored; the account's checks as they now stand.

```json
{
  "enabled": true,
  "checked_at": "2026-12-23T15:00:00Z",
  "title_count": 42
}
```

Schema:

```json
{
  "type": "object",
  "description": "How one store account is checked for new books.",
  "required": [
    "enabled",
    "title_count"
  ],
  "properties": {
    "enabled": {
      "type": "boolean",
      "description": "Whether scheduled scans include the account.",
      "example": true
    },
    "checked_at": {
      "type": [
        "string",
        "null"
      ],
      "description": "When a scan last read the account to its end (RFC 3339); absent before the first\none.",
      "example": "2026-12-23T15:00:00Z"
    },
    "title_count": {
      "type": "integer",
      "format": "int64",
      "description": "Titles the library holds through the account.",
      "example": 42,
      "minimum": 0
    }
  }
}
```

Status `400`: The body is not `{"enabled": true|false}`, or the account is not linked to this identity or is signed out.

```json
{
  "error": "invalid input: scan body: invalid type: string \"yes\", expected a boolean at line 1 column 16"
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

Status `401`: The caller is not signed in, or the portal session expired.

```json
{
  "error": "not signed in"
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

Status `403`: A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `413`: The body is longer than 256 bytes.

```json
{
  "error": "the body is at most 256 bytes"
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

Status `415`: The request did not declare an `application/json` body.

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

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/portal/sign-in/{token}`

Serves the sign-in page at the token's own path, or, for the path a
started sign-in was handed out under, the library's own page that
introduces it.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The sign-in's token, 32 hexadecimal digits.

### Responses

- `200` — The library's own page that names the plugin and leads to its sign-in, for the path a started sign-in was handed out under, or a page of the store's sign-in, in a sandbox with no access to the library. Body: binary (`text/html`)
- `302` — A redirect within the sign-in, or to the store's own `https://` page. No body.
- `303` — The path was handed out for one use: the browser is sent on to the library's own page, and a second request gets 404. No body.
- `400` — The address is not part of the sign-in. Body: binary (`text/html`)
- `403` — The browser is neither signed in as the person who started the sign-in nor the one that opened its first page. Body: binary (`text/html`)
- `404` — No sign-in has this token, or it has ended. Body: binary (`text/html`)
- `502` — The store failed to answer, or answered something the library does not serve. Body: binary (`text/html`)
- `503` — The sign-in is still starting. Body: binary (`text/html`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sign-in/<token>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sign-in/<token>'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/portal/sign-in/<token>")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sign-in/<token>");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/portal/sign-in/<token>").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The library's own page that names the plugin and leads to its sign-in, for the path a started sign-in was handed out under, or a page of the store's sign-in, in a sandbox with no access to the library. The body is binary (`text/html`).

Schema:

A `text/html` body: binary bytes.

Status `302`: A redirect within the sign-in, or to the store's own `https://` page. No body.

Status `303`: The path was handed out for one use: the browser is sent on to the library's own page, and a second request gets 404. No body.

Status `400`: The address is not part of the sign-in.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>400 Bad Request · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">400 · Bad Request</p>
  <h1>Bad Request</h1>
  <p>The request could not be understood.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `403`: The browser is neither signed in as the person who started the sign-in nor the one that opened its first page.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>403 Forbidden · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">403 · Forbidden</p>
  <h1>Forbidden</h1>
  <p>You do not have access to this resource.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `404`: No sign-in has this token, or it has ended.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>404 Not Found · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">404 · Not Found</p>
  <h1>Not Found</h1>
  <p>That page or resource was not found.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `502`: The store failed to answer, or answered something the library does not serve.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>502 Bad Gateway · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">502 · Bad Gateway</p>
  <h1>Bad Gateway</h1>
  <p>An upstream service failed.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `503`: The sign-in is still starting.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>503 Service Unavailable · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">503 · Service Unavailable</p>
  <h1>Service Unavailable</h1>
  <p>The Bookclerk daemon is not ready to handle this request.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sign-in/{token}`

Takes a form the sign-in page posted to the token's own path.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The sign-in's token, 32 hexadecimal digits.

### Request body

The form as the page posted it, at most 1 MiB.

`application/x-www-form-urlencoded`: string

### Responses

- `200` — The next page of the store's sign-in. Body: binary (`text/html`)
- `302` — A redirect within the sign-in, or to the store's own `https://` page. No body.
- `303` — The next page is ready at the same address. A form from the sandbox carries no cookie, so the browser fetches the page with a request that does. No body.
- `400` — The address is not part of the sign-in. Body: binary (`text/html`)
- `403` — The browser is neither signed in as the person who started the sign-in nor the one that opened its first page. Body: binary (`text/html`)
- `404` — No sign-in has this token, or it has ended. Body: binary (`text/html`)
- `413` — The form is longer than 1 MiB. Body: binary (`text/html`)
- `502` — The store failed to answer, or answered something the library does not serve. Body: binary (`text/html`)
- `503` — The sign-in is still starting. Body: binary (`text/html`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sign-in/<token>' \
    -X POST \
    -H 'Content-Type: application/x-www-form-urlencoded' \
    --data-binary @file
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sign-in/<token>' `
    -Method Post `
    -ContentType 'application/x-www-form-urlencoded' `
    -InFile 'file'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sign-in/<token>",
    headers={"Content-Type": "application/x-www-form-urlencoded"},
    data=open("file", "rb"),
)
print(response.status_code, response.text)
```

```javascript
import { readFile } from "node:fs/promises";

const response = await fetch("http://127.0.0.1:8787/api/portal/sign-in/<token>", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: await readFile("file"),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sign-in/<token>")
    .header("Content-Type", "application/x-www-form-urlencoded")
    .body(std::fs::read("file")?)
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The next page of the store's sign-in. The body is binary (`text/html`).

Schema:

A `text/html` body: binary bytes.

Status `302`: A redirect within the sign-in, or to the store's own `https://` page. No body.

Status `303`: The next page is ready at the same address. A form from the sandbox carries no cookie, so the browser fetches the page with a request that does. No body.

Status `400`: The address is not part of the sign-in.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>400 Bad Request · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">400 · Bad Request</p>
  <h1>Bad Request</h1>
  <p>The request could not be understood.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `403`: The browser is neither signed in as the person who started the sign-in nor the one that opened its first page.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>403 Forbidden · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">403 · Forbidden</p>
  <h1>Forbidden</h1>
  <p>You do not have access to this resource.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `404`: No sign-in has this token, or it has ended.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>404 Not Found · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">404 · Not Found</p>
  <h1>Not Found</h1>
  <p>That page or resource was not found.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `413`: The form is longer than 1 MiB.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>413 Payload Too Large · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">413 · Payload Too Large</p>
  <h1>Payload Too Large</h1>
  <p>Payload Too Large</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `502`: The store failed to answer, or answered something the library does not serve.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>502 Bad Gateway · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">502 · Bad Gateway</p>
  <h1>Bad Gateway</h1>
  <p>An upstream service failed.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `503`: The sign-in is still starting.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>503 Service Unavailable · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">503 · Service Unavailable</p>
  <h1>Service Unavailable</h1>
  <p>The Bookclerk daemon is not ready to handle this request.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/portal/sign-in/{token}/{rest}`

Serves a page under the token's path (`rest` may span several segments).

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The sign-in's token, 32 hexadecimal digits.
- `rest` (path) *string*, **required** — The rest of the path, as the store's page names it; it may span several segments.

### Responses

- `200` — A page of the store's sign-in, in a sandbox with no access to the library. Body: binary (`text/html`)
- `302` — A redirect within the sign-in, or to the store's own `https://` page. No body.
- `400` — The address is not part of the sign-in. Body: binary (`text/html`)
- `403` — The browser is neither signed in as the person who started the sign-in nor the one that opened its first page. Body: binary (`text/html`)
- `404` — No sign-in has this token, or it has ended. Body: binary (`text/html`)
- `502` — The store failed to answer, or answered something the library does not serve. Body: binary (`text/html`)
- `503` — The sign-in is still starting. Body: binary (`text/html`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: A page of the store's sign-in, in a sandbox with no access to the library. The body is binary (`text/html`).

Schema:

A `text/html` body: binary bytes.

Status `302`: A redirect within the sign-in, or to the store's own `https://` page. No body.

Status `400`: The address is not part of the sign-in.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>400 Bad Request · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">400 · Bad Request</p>
  <h1>Bad Request</h1>
  <p>The request could not be understood.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `403`: The browser is neither signed in as the person who started the sign-in nor the one that opened its first page.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>403 Forbidden · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">403 · Forbidden</p>
  <h1>Forbidden</h1>
  <p>You do not have access to this resource.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `404`: No sign-in has this token, or it has ended.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>404 Not Found · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">404 · Not Found</p>
  <h1>Not Found</h1>
  <p>That page or resource was not found.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `502`: The store failed to answer, or answered something the library does not serve.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>502 Bad Gateway · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">502 · Bad Gateway</p>
  <h1>Bad Gateway</h1>
  <p>An upstream service failed.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `503`: The sign-in is still starting.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>503 Service Unavailable · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">503 · Service Unavailable</p>
  <h1>Service Unavailable</h1>
  <p>The Bookclerk daemon is not ready to handle this request.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `POST /api/portal/sign-in/{token}/{rest}`

Takes a form a sign-in page posted under the token's path.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `token` (path) *string*, **required** — The sign-in's token, 32 hexadecimal digits.
- `rest` (path) *string*, **required** — The rest of the path, as the store's page names it; it may span several segments.

### Request body

The form as the page posted it, at most 1 MiB.

`application/x-www-form-urlencoded`: string

### Responses

- `200` — The next page of the store's sign-in. Body: binary (`text/html`)
- `302` — A redirect within the sign-in, or to the store's own `https://` page. No body.
- `400` — The address is not part of the sign-in. Body: binary (`text/html`)
- `403` — The browser is neither signed in as the person who started the sign-in nor the one that opened its first page. Body: binary (`text/html`)
- `404` — No sign-in has this token, or it has ended. Body: binary (`text/html`)
- `413` — The form is longer than 1 MiB. Body: binary (`text/html`)
- `502` — The store failed to answer, or answered something the library does not serve. Body: binary (`text/html`)
- `503` — The sign-in is still starting. Body: binary (`text/html`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>' \
    -X POST \
    -H 'Content-Type: application/x-www-form-urlencoded' \
    --data-binary @file
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>' `
    -Method Post `
    -ContentType 'application/x-www-form-urlencoded' `
    -InFile 'file'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>",
    headers={"Content-Type": "application/x-www-form-urlencoded"},
    data=open("file", "rb"),
)
print(response.status_code, response.text)
```

```javascript
import { readFile } from "node:fs/promises";

const response = await fetch("http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>", {
  method: "POST",
  headers: { "Content-Type": "application/x-www-form-urlencoded" },
  body: await readFile("file"),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/portal/sign-in/<token>/<rest>")
    .header("Content-Type", "application/x-www-form-urlencoded")
    .body(std::fs::read("file")?)
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The next page of the store's sign-in. The body is binary (`text/html`).

Schema:

A `text/html` body: binary bytes.

Status `302`: A redirect within the sign-in, or to the store's own `https://` page. No body.

Status `400`: The address is not part of the sign-in.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>400 Bad Request · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">400 · Bad Request</p>
  <h1>Bad Request</h1>
  <p>The request could not be understood.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `403`: The browser is neither signed in as the person who started the sign-in nor the one that opened its first page.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>403 Forbidden · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">403 · Forbidden</p>
  <h1>Forbidden</h1>
  <p>You do not have access to this resource.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `404`: No sign-in has this token, or it has ended.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>404 Not Found · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">404 · Not Found</p>
  <h1>Not Found</h1>
  <p>That page or resource was not found.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `413`: The form is longer than 1 MiB.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>413 Payload Too Large · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">413 · Payload Too Large</p>
  <h1>Payload Too Large</h1>
  <p>Payload Too Large</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `502`: The store failed to answer, or answered something the library does not serve.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>502 Bad Gateway · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">502 · Bad Gateway</p>
  <h1>Bad Gateway</h1>
  <p>An upstream service failed.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `503`: The sign-in is still starting.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="theme-color" content="#0B3553" media="(prefers-color-scheme: light)"/>
<meta name="theme-color" content="#121c26" media="(prefers-color-scheme: dark)"/>
<title>503 Service Unavailable · Bookclerk</title>
<style>
:root {
  --ink: #0b3553;
  --ink-soft: #1a4a6b;
  --teal: #3d7f7a;
  --brick: #c84a34;
  --parchment: #f3e5c6;
  --fold: #e7d3ac;
  --paper: #fbf7ee;
  --font-display: "Literata", "Iowan Old Style", "Palatino Linotype", Palatino, serif;
  --font-sans: "Source Sans 3", "Segoe UI", Candara, sans-serif;
}
html { color-scheme: light; }
@media (prefers-color-scheme: dark) {
  :root {
    --ink: #f3e5c6;
    --ink-soft: #d4c4a0;
    --teal: #5aa8a2;
    --brick: #e06a52;
    --parchment: #1a2834;
    --fold: #243240;
    --paper: #121c26;
  }
  html { color-scheme: dark; }
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body {
  margin: 0;
  font-family: var(--font-sans);
  color: var(--ink);
  background:
    radial-gradient(1200px 600px at 10% -10%, #fff9ee 0%, transparent 55%),
    radial-gradient(900px 500px at 100% 0%, #e8f0ef 0%, transparent 50%),
    linear-gradient(180deg, var(--paper) 0%, #f0e6d4 100%);
  background-attachment: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.25rem;
}
@media (prefers-color-scheme: dark) {
  body {
    background:
      radial-gradient(1200px 600px at 10% -10%, #1a2834 0%, transparent 55%),
      radial-gradient(900px 500px at 100% 0%, #1a3a38 0%, transparent 50%),
      linear-gradient(180deg, var(--paper) 0%, #0d1620 100%);
  }
}
main {
  width: min(28rem, 100%);
  animation: fadeUp 420ms ease-out;
}
/* Match LoginPage: full-width wordmark (`w-full` + `mb-8`). */
.brand {
  margin: 0 0 2rem;
}
.brand svg {
  display: block;
  width: 100%;
  height: auto;
}
.brand .bookclerk-wordmark {
  fill: currentColor;
}
.status {
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: var(--brick);
  margin: 0 0 0.5rem;
}
h1 {
  font-family: var(--font-display);
  font-size: 1.85rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin: 0 0 0.65rem;
  line-height: 1.2;
}
p {
  margin: 0;
  font-size: 1rem;
  line-height: 1.5;
  color: color-mix(in srgb, var(--ink) 72%, transparent);
}
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  margin-top: 1.75rem;
}
a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.55rem 1rem;
  border-radius: 0.4rem;
  font-weight: 600;
  font-size: 0.95rem;
  text-decoration: none;
}
a.primary, button {
  background: var(--ink);
  color: var(--parchment);
}
a.primary:hover, button:hover { background: var(--ink-soft); }
form { margin: 0; }
button {
  padding: 0.55rem 1rem;
  border: 0;
  border-radius: 0.4rem;
  font: inherit;
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
}
a.secondary {
  background: color-mix(in srgb, var(--fold) 70%, var(--paper));
  color: var(--ink);
  border: 1px solid color-mix(in srgb, var(--fold) 80%, var(--ink));
}
a.secondary:hover { background: var(--fold); }
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>
<main>
  <div class="brand"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1800 600" role="img" aria-labelledby="title desc" xmlns:bx="https://boxy-svg.com">
  <title id="title">Bookclerk mark</title>
  <desc id="desc">An upright book, catalog card, ownership stamp, and audiobook waveform.</desc>
  <g transform="matrix(1, 0, 0, 1, -26.31971, 0)">
    <g transform="matrix(1, 0, 0, 1, 34.522438, 66.542427)">
      <g fill="#C84A34">
        <rect x="316" y="91" width="17" height="68" rx="8.5"/>
        <rect x="347" y="68" width="17" height="114" rx="8.5"/>
        <rect x="378" y="95" width="17" height="62" rx="8.5"/>
      </g>
      <g transform="matrix(1.106627, 0.015912, 0, 1.122187, -9.45863, -55.800747)" style="">
        <path style="paint-order: fill; fill: rgb(11, 53, 83); transform-origin: 38.351px 7.959px;" transform="matrix(0.964824, -0.262896, 0, 1.036458, -16.366029, 23.194865)" d="M 89.261 109.207 H 275.726 A 11 11 0 0 1 286.726 120.207 V 370.235 A 11 11 0 0 1 275.726 381.235 H 78.283 A 0 0 0 0 1 78.283 381.235 V 120.185 A 10.978 10.978 0 0 1 89.261 109.207 Z" bx:shape="rect 78.283 109.207 208.443 272.028 0 10.978 10.978 0 11 11 0 11 11 0 0 0 2@6d1dbdde"/>
        <path d="M 73.56 128.34 L 253.655 79.128 L 265.516 107.316 L 85.422 156.527 C 74.175 159.824 61.478 135.397 73.56 128.34 Z" style="fill: rgb(243, 229, 198);"/>
        <path d="M 60.287 131.989 C 60.316 143.026 73.602 162.178 79.141 163.708 L 79.141 157.958 L 269.639 106.051 C 275.501 104.454 280.252 108.264 280.252 114.561 L 280.252 373.704 C 280.252 380.001 275.501 386.4 269.639 387.997 L 79.141 439.904 L 79.141 439.306 C 73.633 438.01 60.472 418.917 60.287 407.17 L 60.287 131.989 Z" style="fill: rgb(11, 53, 83);"/>
        <path d="M 60.077 167.612 C 60.138 172.756 79.126 193.879 79.223 189.198 L 79.223 204.664 C 79.223 209.706 60.077 188.881 60.077 183.078 L 60.077 167.612 Z" style="fill: rgb(61, 127, 122);"/>
        <path d="M 60.12 191.873 C 60.181 197.017 79.169 218.14 79.266 213.459 L 79.266 228.925 C 79.266 233.967 60.12 213.142 60.12 207.339 L 60.12 191.873 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <path d="M 60.241 372.752 C 60.302 377.896 79.29 399.019 79.387 394.338 L 79.387 409.804 C 79.387 414.846 60.241 394.021 60.241 388.218 L 60.241 372.752 Z" style="stroke-width: 1; fill: rgb(61, 127, 122);"/>
        <rect x="77.294" y="140.303" width="188.266" height="244.258" style="fill: rgb(61, 127, 122);" transform="matrix(0.963635, -0.267223, 0, 1.037738, 15.497526, 44.395302)"/>
      </g>
      <path fill="#F3E5C6" d="M166 226c0-12 10-22 22-22h172l65 65v139c0 12-10 22-22 22H188c-12 0-22-10-22-22V226Z"/>
      <path fill="#E7D3AC" d="M360 204v47c0 10 8 18 18 18h47l-65-65Z"/>
      <path fill="none" stroke="#C84A34" stroke-linecap="round" d="M 204 222 L 204 417" style="stroke-width: 4px;"/>
      <path fill="none" stroke="#0B3553" stroke-linecap="round" stroke-width="8" d="M 219.347 277.797 L 358.042 277.797 M 219.347 318.891 L 343.332 318.891 M 219.347 359.985 L 301.303 359.985" style=""/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px;" cx="360.371" cy="373.694" rx="44.819" ry="44.819"/>
      <ellipse style="fill: none; stroke: rgb(200, 74, 52); stroke-width: 7px; stroke-dasharray: 70, 15; stroke-dashoffset: -4px;" cx="360.371" cy="373.694" rx="27.694" ry="27.694"/>
    </g>
    <path d="M 516.482 408.028 L 516.482 391.778 L 528.482 389.778 Q 533.232 389.028 534.732 386.528 Q 536.232 384.028 536.232 377.028 L 536.232 263.028 Q 536.232 256.528 534.607 254.153 Q 532.982 251.778 527.982 251.028 L 516.482 249.278 L 516.482 233.028 L 588.482 233.028 Q 611.982 233.028 626.357 237.778 Q 640.732 242.528 647.607 251.653 Q 654.482 260.778 654.482 274.028 Q 654.482 284.278 649.732 292.403 Q 644.982 300.528 636.857 306.028 Q 628.732 311.528 618.732 314.028 L 618.732 315.278 Q 640.482 317.528 652.482 328.153 Q 664.482 338.778 664.482 357.778 Q 664.482 373.528 656.107 384.778 Q 647.732 396.028 631.607 402.028 Q 615.482 408.028 591.732 408.028 Z M 587.982 389.028 Q 600.482 389.028 608.857 385.278 Q 617.232 381.528 621.732 374.153 Q 626.232 366.778 626.232 356.278 Q 626.232 345.778 621.732 339.278 Q 617.232 332.778 608.857 329.653 Q 600.482 326.528 588.232 326.528 Q 578.232 326.528 572.482 327.528 L 572.482 387.778 Q 575.482 388.278 579.357 388.653 Q 583.232 389.028 587.982 389.028 Z M 584.482 308.528 Q 594.982 308.528 602.232 304.903 Q 609.482 301.278 613.357 294.278 Q 617.232 287.278 617.232 277.528 Q 617.232 268.528 613.982 262.778 Q 610.732 257.028 603.732 254.278 Q 596.732 251.528 584.982 251.528 L 572.482 251.528 L 572.482 308.028 Q 574.982 308.278 577.732 308.403 Q 580.482 308.528 584.482 308.528 Z M 746.7 411.528 Q 726.45 411.528 711.825 403.903 Q 697.2 396.278 689.45 381.778 Q 681.7 367.278 681.7 346.778 Q 681.7 324.028 690.2 308.528 Q 698.7 293.028 714.45 285.028 Q 730.2 277.028 750.95 277.028 Q 770.2 277.028 784.575 284.278 Q 798.95 291.528 806.825 305.778 Q 814.7 320.028 814.7 341.278 Q 814.7 363.278 806.575 379.028 Q 798.45 394.778 783.2 403.153 Q 767.95 411.528 746.7 411.528 Z M 750.2 391.528 Q 759.7 391.528 765.825 386.403 Q 771.95 381.278 774.95 371.278 Q 777.95 361.278 777.95 346.528 Q 777.95 333.778 775.825 324.278 Q 773.7 314.778 769.7 308.653 Q 765.7 302.528 759.95 299.528 Q 754.2 296.528 747.2 296.528 Q 737.95 296.528 731.575 301.028 Q 725.2 305.528 721.7 314.778 Q 718.2 324.028 718.2 339.028 Q 718.2 356.028 721.825 367.653 Q 725.45 379.278 732.575 385.403 Q 739.7 391.528 750.2 391.528 Z M 899.452 411.528 Q 879.202 411.528 864.577 403.903 Q 849.952 396.278 842.202 381.778 Q 834.452 367.278 834.452 346.778 Q 834.452 324.028 842.952 308.528 Q 851.452 293.028 867.202 285.028 Q 882.952 277.028 903.702 277.028 Q 922.952 277.028 937.327 284.278 Q 951.702 291.528 959.577 305.778 Q 967.452 320.028 967.452 341.278 Q 967.452 363.278 959.327 379.028 Q 951.202 394.778 935.952 403.153 Q 920.702 411.528 899.452 411.528 Z M 902.952 391.528 Q 912.452 391.528 918.577 386.403 Q 924.702 381.278 927.702 371.278 Q 930.702 361.278 930.702 346.528 Q 930.702 333.778 928.577 324.278 Q 926.452 314.778 922.452 308.653 Q 918.452 302.528 912.702 299.528 Q 906.952 296.528 899.952 296.528 Q 890.702 296.528 884.327 301.028 Q 877.952 305.528 874.452 314.778 Q 870.952 324.028 870.952 339.028 Q 870.952 356.028 874.577 367.653 Q 878.202 379.278 885.327 385.403 Q 892.452 391.528 902.952 391.528 Z M 1111.785 410.778 Q 1105.035 410.778 1099.41 409.028 Q 1093.785 407.278 1088.535 403.028 Q 1083.285 398.778 1077.285 391.028 L 1040.785 343.028 L 1040.785 339.778 L 1076.785 307.028 Q 1080.285 304.028 1080.16 301.153 Q 1080.035 298.278 1076.535 297.778 L 1065.535 296.278 L 1068.285 280.528 L 1129.535 280.528 L 1129.535 296.528 L 1120.785 298.278 Q 1116.785 299.028 1112.91 301.028 Q 1109.035 303.028 1104.285 307.278 L 1073.535 334.278 L 1108.285 376.778 Q 1113.035 382.778 1117.035 385.903 Q 1121.035 389.028 1127.035 389.028 Q 1128.535 389.028 1130.66 388.528 Q 1132.785 388.028 1136.285 387.278 L 1139.535 400.028 Q 1134.535 404.778 1127.035 407.778 Q 1119.535 410.778 1111.785 410.778 Z M 984.535 408.028 L 984.535 392.028 L 996.535 390.028 Q 1001.035 389.278 1002.535 386.903 Q 1004.035 384.528 1004.035 377.778 L 1004.035 252.028 Q 1004.035 243.528 1002.285 240.653 Q 1000.535 237.778 994.035 237.028 L 984.285 235.528 L 985.785 218.278 L 1035.035 216.278 L 1038.535 219.028 L 1038.535 378.278 Q 1038.535 384.278 1039.785 386.653 Q 1041.035 389.028 1045.535 390.028 L 1053.285 391.778 L 1053.285 408.028 Z M 1202.423 411.528 Q 1183.173 411.528 1169.173 403.528 Q 1155.173 395.528 1147.798 380.903 Q 1140.423 366.278 1140.423 346.528 Q 1140.423 325.528 1148.423 309.903 Q 1156.423 294.278 1171.173 285.653 Q 1185.923 277.028 1206.423 277.028 Q 1221.173 277.028 1232.298 281.653 Q 1243.423 286.278 1249.423 293.903 Q 1255.423 301.528 1255.423 310.778 Q 1255.423 316.278 1253.298 320.528 Q 1251.173 324.778 1246.798 327.403 Q 1242.423 330.028 1235.923 330.028 Q 1227.923 330.028 1223.298 326.528 Q 1218.673 323.028 1218.673 316.528 Q 1218.673 313.778 1220.048 310.153 Q 1221.423 306.528 1225.173 300.278 Q 1220.923 297.528 1216.423 296.403 Q 1211.923 295.278 1205.423 295.278 Q 1196.673 295.278 1190.173 300.528 Q 1183.673 305.778 1179.923 315.778 Q 1176.173 325.778 1176.173 339.528 Q 1176.173 361.528 1185.548 373.528 Q 1194.923 385.528 1212.423 385.528 Q 1221.673 385.528 1229.923 382.653 Q 1238.173 379.778 1246.173 373.528 L 1256.673 386.528 Q 1247.673 397.528 1234.048 404.528 Q 1220.423 411.528 1202.423 411.528 Z M 1267.084 408.028 L 1267.084 391.778 L 1279.084 389.778 Q 1283.834 389.028 1285.209 386.653 Q 1286.584 384.278 1286.584 377.278 L 1286.584 252.278 Q 1286.584 243.528 1284.834 240.778 Q 1283.084 238.028 1276.334 237.028 L 1266.834 235.528 L 1268.584 218.278 L 1317.584 216.278 L 1321.084 219.278 L 1321.084 378.028 Q 1321.084 383.528 1322.334 386.278 Q 1323.584 389.028 1328.834 390.028 L 1340.584 392.028 L 1340.584 408.028 Z M 1414.997 411.528 Q 1394.747 411.528 1380.622 403.528 Q 1366.497 395.528 1358.997 380.903 Q 1351.497 366.278 1351.497 346.778 Q 1351.497 325.028 1359.872 309.403 Q 1368.247 293.778 1383.122 285.403 Q 1397.997 277.028 1417.497 277.028 Q 1433.247 277.028 1444.872 282.528 Q 1456.497 288.028 1462.747 298.653 Q 1468.997 309.278 1468.997 323.778 Q 1468.997 329.528 1468.247 335.903 Q 1467.497 342.278 1465.997 348.528 L 1387.747 348.528 Q 1388.247 360.528 1392.747 368.903 Q 1397.247 377.278 1404.997 381.653 Q 1412.747 386.028 1423.247 386.028 Q 1433.997 386.028 1442.997 382.278 Q 1451.997 378.528 1459.997 372.028 L 1470.997 384.528 Q 1461.747 396.528 1447.122 404.028 Q 1432.497 411.528 1414.997 411.528 Z M 1387.497 330.528 L 1434.997 330.528 Q 1435.497 327.778 1435.622 324.778 Q 1435.747 321.778 1435.747 318.778 Q 1435.747 307.028 1430.497 300.778 Q 1425.247 294.528 1415.247 294.528 Q 1406.747 294.528 1400.997 298.903 Q 1395.247 303.278 1391.872 311.278 Q 1388.497 319.278 1387.497 330.528 Z M 1486.582 408.028 L 1486.582 392.028 L 1497.332 390.028 Q 1501.332 389.278 1502.582 386.778 Q 1503.832 384.278 1503.832 377.778 L 1503.832 315.528 Q 1503.832 307.028 1502.457 304.028 Q 1501.082 301.028 1495.332 300.028 L 1484.582 298.528 L 1486.582 281.528 L 1528.582 278.528 L 1532.332 280.778 L 1534.832 303.278 L 1535.582 303.278 Q 1542.082 291.028 1552.207 284.028 Q 1562.332 277.028 1574.332 277.028 Q 1587.332 277.028 1595.082 284.153 Q 1602.832 291.278 1602.832 303.028 Q 1602.832 310.778 1600.457 316.028 Q 1598.082 321.278 1593.582 323.903 Q 1589.082 326.528 1582.582 326.528 Q 1574.082 326.528 1569.707 323.153 Q 1565.332 319.778 1565.332 314.278 Q 1565.332 312.278 1565.832 310.403 Q 1566.332 308.528 1567.332 305.903 Q 1568.332 303.278 1569.832 299.778 Q 1564.332 297.528 1558.832 299.153 Q 1553.332 300.778 1548.707 305.653 Q 1544.082 310.528 1541.207 317.403 Q 1538.332 324.278 1538.332 332.778 L 1538.332 378.278 Q 1538.332 384.528 1539.582 386.778 Q 1540.832 389.028 1545.082 389.528 L 1564.332 392.278 L 1564.332 408.028 Z M 1734.669 410.778 Q 1727.919 410.778 1722.294 409.028 Q 1716.669 407.278 1711.419 403.028 Q 1706.169 398.778 1700.169 391.028 L 1663.669 343.028 L 1663.669 339.778 L 1699.669 307.028 Q 1703.169 304.028 1703.044 301.153 Q 1702.919 298.278 1699.419 297.778 L 1688.419 296.278 L 1691.169 280.528 L 1752.419 280.528 L 1752.419 296.528 L 1743.669 298.278 Q 1739.669 299.028 1735.794 301.028 Q 1731.919 303.028 1727.169 307.278 L 1696.419 334.278 L 1731.169 376.778 Q 1735.919 382.778 1739.919 385.903 Q 1743.919 389.028 1749.919 389.028 Q 1751.419 389.028 1753.544 388.528 Q 1755.669 388.028 1759.169 387.278 L 1762.419 400.028 Q 1757.419 404.778 1749.919 407.778 Q 1742.419 410.778 1734.669 410.778 Z M 1607.419 408.028 L 1607.419 392.028 L 1619.419 390.028 Q 1623.919 389.278 1625.419 386.903 Q 1626.919 384.528 1626.919 377.778 L 1626.919 252.028 Q 1626.919 243.528 1625.169 240.653 Q 1623.419 237.778 1616.919 237.028 L 1607.169 235.528 L 1608.669 218.278 L 1657.919 216.278 L 1661.419 219.028 L 1661.419 378.278 Q 1661.419 384.278 1662.669 386.653 Q 1663.919 389.028 1668.419 390.028 L 1676.169 391.778 L 1676.169 408.028 Z" class="bookclerk-wordmark" fill="#0B3553" style="text-wrap-mode: nowrap;"/>
  </g>
</svg></div>
  <p class="status">503 · Service Unavailable</p>
  <h1>Service Unavailable</h1>
  <p>The Bookclerk daemon is not ready to handle this request.</p>
  <div class="actions">
    <a class="primary" href="/">Open library</a>
    <a class="secondary" href="javascript:history.back()">Go back</a>
  </div>
</main>
</body>
</html>

```

Schema:

A `text/html` body: binary bytes.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.
