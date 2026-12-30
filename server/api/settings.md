# Settings

Daemon settings and user preferences.

Back to the [web API reference](README.md).

## `GET /api/theme`

Describes the look the library uses now: its name, its logo and every
color, font and measure. A theme that can't be read is answered with the
classic look.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Responses

- `200` — The library's look. Body: [`ThemeJson`](schemas.md#themejson) (`application/json`)
  - `name` *string*, **required** — The theme's name.
  - `revision` *string*, **required** — Digest of the frozen theme; another value means another look.
  - `classic` *boolean*, **required** — True for the look built into Bookclerk.
  - `logos` *[`ThemeLogosJson`](schemas.md#themelogosjson) or null* — The library's logo; `null` to show Bookclerk's own.
  - `document` *object*, **required** — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/theme'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/theme'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/theme")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/theme");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/theme").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The library's look.

```json
{
  "name": "Reading room",
  "revision": "4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091",
  "classic": false,
  "logos": {
    "alt": "Reading room",
    "light": {
      "url": "/api/theme/logos/4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091/light",
      "width": 240,
      "height": 60
    },
    "dark": {
      "url": "/api/theme/logos/4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091/light",
      "width": 240,
      "height": 60
    }
  },
  "document": {
    "corners": "rounded",
    "dark": {
      "accent": "#5aa8a2",
      "accentText": "#7cc4be",
      "attention": "#e06a52",
      "attentionOnText": "#a33b28",
      "attentionText": "#ec8a75",
      "bar": "#182430",
      "card": "#1f2d3a",
      "cardInset": "#283746",
      "control": "#2b3a49",
      "page": "#121c26",
      "panel": "#1a2834",
      "panelStrong": "#243240",
      "scrim": "#000000",
      "scrimOpacity": 72,
      "text": "#f3e5c6",
      "textSoft": "#d4c4a0"
    },
    "email": {
      "accent": "#c84a34",
      "body": [
        "Source Sans 3",
        "-apple-system",
        "BlinkMacSystemFont",
        "Segoe UI",
        "Roboto",
        "Helvetica",
        "Arial",
        "sans-serif"
      ],
      "buttonBackground": "#0b3553",
      "buttonText": "#fbf7ee",
      "card": "#fffdf7",
      "heading": [
        "Literata",
        "Georgia",
        "Times New Roman",
        "serif"
      ],
      "line": "#e7d3ac",
      "mutedText": "#4a5d6b",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "text": "#0b3553"
    },
    "light": {
      "accent": "#3d7f7a",
      "accentText": "#2a635e",
      "attention": "#c84a34",
      "attentionOnText": "#ec8a6f",
      "attentionText": "#a33b28",
      "bar": "#fffefa",
      "card": "#fffefa",
      "cardInset": "#f6f1e4",
      "control": "#fffefa",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "panelStrong": "#e7d3ac",
      "scrim": "#0b3553",
      "scrimOpacity": 40,
      "text": "#0b3553",
      "textSoft": "#1a4a6b"
    },
    "name": "Bookclerk classic",
    "player": {
      "accent": "#ec8a6f",
      "bar": "#17222d",
      "mark": "#f4c95d",
      "page": "#0d1620",
      "panel": "#1d2a37",
      "text": "#fbf7ee",
      "textSoft": "#d9d3c4"
    },
    "schemaVersion": 1,
    "spacing": "comfortable",
    "typography": {
      "body": [
        "Source Sans 3",
        "Segoe UI",
        "Candara",
        "sans-serif"
      ],
      "heading": [
        "Literata",
        "Iowan Old Style",
        "Palatino Linotype",
        "Palatino",
        "serif"
      ]
    }
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "What a page needs to wear the library's look.",
  "required": [
    "name",
    "revision",
    "classic",
    "document"
  ],
  "properties": {
    "name": {
      "type": "string",
      "description": "The theme's name.",
      "example": "Reading room"
    },
    "revision": {
      "type": "string",
      "description": "Digest of the frozen theme; another value means another look.",
      "example": "4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091"
    },
    "classic": {
      "type": "boolean",
      "description": "True for the look built into Bookclerk.",
      "example": false
    },
    "logos": {
      "oneOf": [
        {
          "type": "object",
          "description": "The library's logo; `null` to show Bookclerk's own.",
          "required": [
            "alt",
            "light",
            "dark"
          ],
          "properties": {
            "alt": {
              "type": "string",
              "description": "Text to show or read out in its place.",
              "example": "Reading room"
            },
            "light": {
              "type": "object",
              "description": "The logo for light surfaces.",
              "required": [
                "url",
                "width",
                "height"
              ],
              "properties": {
                "url": {
                  "type": "string",
                  "description": "Path of the PNG on this server.",
                  "example": "/api/theme/logos/4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091/light"
                },
                "width": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Width in pixels.",
                  "example": 240,
                  "minimum": 0
                },
                "height": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Height in pixels.",
                  "example": 60,
                  "minimum": 0
                }
              }
            },
            "dark": {
              "type": "object",
              "description": "The logo for dark surfaces.",
              "required": [
                "url",
                "width",
                "height"
              ],
              "properties": {
                "url": {
                  "type": "string",
                  "description": "Path of the PNG on this server.",
                  "example": "/api/theme/logos/4e5f6a7b8c9d0e1f2a3b4c5d6e7f8091a2b3c4d5e6f708192a3b4c5d6e7f8091/light"
                },
                "width": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Width in pixels.",
                  "example": 240,
                  "minimum": 0
                },
                "height": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Height in pixels.",
                  "example": 60,
                  "minimum": 0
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
    "document": {
      "type": "object",
      "description": "Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.",
      "examples": [
        {
          "corners": "rounded",
          "dark": {
            "accent": "#5aa8a2",
            "accentText": "#7cc4be",
            "attention": "#e06a52",
            "attentionOnText": "#a33b28",
            "attentionText": "#ec8a75",
            "bar": "#182430",
            "card": "#1f2d3a",
            "cardInset": "#283746",
            "control": "#2b3a49",
            "page": "#121c26",
            "panel": "#1a2834",
            "panelStrong": "#243240",
            "scrim": "#000000",
            "scrimOpacity": 72,
            "text": "#f3e5c6",
            "textSoft": "#d4c4a0"
          },
          "email": {
            "accent": "#c84a34",
            "body": [
              "Source Sans 3",
              "-apple-system",
              "BlinkMacSystemFont",
              "Segoe UI",
              "Roboto",
              "Helvetica",
              "Arial",
              "sans-serif"
            ],
            "buttonBackground": "#0b3553",
            "buttonText": "#fbf7ee",
            "card": "#fffdf7",
            "heading": [
              "Literata",
              "Georgia",
              "Times New Roman",
              "serif"
            ],
            "line": "#e7d3ac",
            "mutedText": "#4a5d6b",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "text": "#0b3553"
          },
          "light": {
            "accent": "#3d7f7a",
            "accentText": "#2a635e",
            "attention": "#c84a34",
            "attentionOnText": "#ec8a6f",
            "attentionText": "#a33b28",
            "bar": "#fffefa",
            "card": "#fffefa",
            "cardInset": "#f6f1e4",
            "control": "#fffefa",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "panelStrong": "#e7d3ac",
            "scrim": "#0b3553",
            "scrimOpacity": 40,
            "text": "#0b3553",
            "textSoft": "#1a4a6b"
          },
          "name": "Bookclerk classic",
          "player": {
            "accent": "#ec8a6f",
            "bar": "#17222d",
            "mark": "#f4c95d",
            "page": "#0d1620",
            "panel": "#1d2a37",
            "text": "#fbf7ee",
            "textSoft": "#d9d3c4"
          },
          "schemaVersion": 1,
          "spacing": "comfortable",
          "typography": {
            "body": [
              "Source Sans 3",
              "Segoe UI",
              "Candara",
              "sans-serif"
            ],
            "heading": [
              "Literata",
              "Iowan Old Style",
              "Palatino Linotype",
              "Palatino",
              "serif"
            ]
          }
        }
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

## `GET /api/theme.css`

Serves the library's look as a style sheet: the web app's theme variables
for the light and the dark mode, and the look's `revision` as
`--library-theme`. It holds only the revision while the library uses the
classic look, which is built into the web app.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Responses

- `200` — The style sheet. Body: string (`text/css; charset=utf-8`)
- `304` — The caller's copy is current (`If-None-Match`). No body.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/theme.css'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/theme.css'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/theme.css")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/theme.css");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/theme.css").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The style sheet.

```text
:root {
  --library-theme: "ab12";
}
:root:root {
  --color-paper: #fbf7ee;
}

```

Schema:

A `text/css; charset=utf-8` body: a string.

Status `304`: The caller's copy is current (`If-None-Match`). No body.

Status `504`: The request ran past the API's time budget.

```text
request timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/theme/logos/{revision}/{slot}`

Serves one logo of a theme the library uses or used lately. The address
carries the theme's digest, so a browser may keep the image for good.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** none

### Parameters

- `revision` (path) *string*, **required** — The theme's `revision`.
- `slot` (path) *one of `light`, `dark`*, **required** — Which logo.

### Responses

- `200` — The logo. Body: [`BinaryBody`](schemas.md#binarybody) (`image/png`)
- `304` — The caller's copy is current (`If-None-Match`). No body.
- `400` — The slot is neither `light` nor `dark`. Body: string (`text/plain`)
- `404` — No stored theme with a logo has this revision. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/theme/logos/<revision>/<slot>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/theme/logos/<revision>/<slot>'
```

```python
import requests

response = requests.get("http://127.0.0.1:8787/api/theme/logos/<revision>/<slot>")
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/theme/logos/<revision>/<slot>");
console.log(response.status, await response.text());
```

```rust
let response = reqwest::get("http://127.0.0.1:8787/api/theme/logos/<revision>/<slot>").await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The logo. The body is binary (`image/png`).

Schema:

A `image/png` body: binary bytes.

Status `304`: The caller's copy is current (`If-None-Match`). No body.

Status `400`: The slot is neither `light` nor `dark`.

```text
Invalid URL: unknown variant `wide`, expected `light` or `dark`
```

Schema:

A `text/plain` body: a string.

Status `404`: No stored theme with a logo has this revision.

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

## `PATCH /api/sharing/library`

Changes what the library lets its patrons see of each other: with
`places` off, the player shows nobody where anybody else is in a book,
with `reviews` off a book's page shows nobody's review but the reader's
own, and with `stats` off the Stats page shows nobody anybody else's
listening, whatever each patron chose. A switch left out keeps its value.

**Access:** No auth layer. Routes that need a caller say so in `security`; the handler checks it.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Request body

`application/json`: [`PatchPatronSharing`](schemas.md#patchpatronsharing)

- `places` *boolean or null* — Whether places in a book are shown; left out or `null`, it keeps its value.
- `reviews` *boolean or null* — Whether written reviews are shown; left out or `null`, it keeps its value.
- `stats` *boolean or null* — Whether listening is shown on the Stats page; left out or `null`, it keeps its value.

### Responses

- `200` — The library's switches after the change. Body: [`PatronSharing`](schemas.md#patronsharing) (`application/json`)
  - `places` *boolean* — Whether the player shows where the other patrons are in a book.
  - `reviews` *boolean* — Whether a book's page shows the reviews the other patrons wrote.
  - `stats` *boolean* — Whether the Stats page shows the patrons' listening to each other.
- `400` — The body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The caller is not signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Owner or Administrator, or an Owner has turned off setting patron limits for them. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `409` — The switches kept changing underneath the write; retry. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The switches could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`); ask again after `Retry-After` seconds. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/sharing/library' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/sharing/library' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/sharing/library",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/sharing/library", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/sharing/library")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The library's switches after the change.

```json
{
  "places": true,
  "reviews": true,
  "stats": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "What the library lets its patrons see of each other.",
  "properties": {
    "places": {
      "type": "boolean",
      "description": "Whether the player shows where the other patrons are in a book.",
      "example": true
    },
    "reviews": {
      "type": "boolean",
      "description": "Whether a book's page shows the reviews the other patrons wrote.",
      "example": true
    },
    "stats": {
      "type": "boolean",
      "description": "Whether the Stats page shows the patrons' listening to each other.",
      "example": true
    }
  },
  "additionalProperties": false
}
```

Status `400`: The body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 1
```

Schema:

A `text/plain` body: a string.

Status `401`: The caller is not signed in.

```json
{
  "error": "unauthorized"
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

Status `403`: The caller is not an Owner or Administrator, or an Owner has turned off setting patron limits for them. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

```json
{
  "error": "forbidden"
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

Status `409`: The switches kept changing underneath the write; retry.

```json
{
  "error": "core.patron_sharing kept changing; retry"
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
Failed to deserialize the JSON body into the target type: places: invalid type: integer `1`, expected a boolean at line 1 column 11
```

Schema:

A `text/plain` body: a string.

Status `500`: The switches could not be written.

```json
{
  "error": "the patron's scope or controls could not be read or written"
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

Status `503`: The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`); ask again after `Retry-After` seconds.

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

## `GET /api/config/themes`

Lists the installed themes, each with every value for a preview, and says
which one the library uses.

**Access:** The operator, or a signed-in Administrator, Owner or user allowed to acquire.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Responses

- `200` — The themes and the choice. Body: [`ThemesResponse`](schemas.md#themesresponse) (`application/json`)
  - `selected` *[`SelectedThemeJson`](schemas.md#selectedthemejson) or null* — The theme in use; `null` for the classic look.
  - `classic` *object*, **required** — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.
  - `themes` *array of [`AvailableThemeJson`](schemas.md#availablethemejson)*, **required** — Every installed theme, by name.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The installed plugins could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/config/themes' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/config/themes' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/config/themes",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/config/themes", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/config/themes")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The themes and the choice.

```json
{
  "selected": {
    "key": "cargo:https://crates.io#bookclerk-theme-reading-room",
    "name": "Reading room",
    "version": "1.0.0",
    "unavailable": false
  },
  "classic": {
    "corners": "rounded",
    "dark": {
      "accent": "#5aa8a2",
      "accentText": "#7cc4be",
      "attention": "#e06a52",
      "attentionOnText": "#a33b28",
      "attentionText": "#ec8a75",
      "bar": "#182430",
      "card": "#1f2d3a",
      "cardInset": "#283746",
      "control": "#2b3a49",
      "page": "#121c26",
      "panel": "#1a2834",
      "panelStrong": "#243240",
      "scrim": "#000000",
      "scrimOpacity": 72,
      "text": "#f3e5c6",
      "textSoft": "#d4c4a0"
    },
    "email": {
      "accent": "#c84a34",
      "body": [
        "Source Sans 3",
        "-apple-system",
        "BlinkMacSystemFont",
        "Segoe UI",
        "Roboto",
        "Helvetica",
        "Arial",
        "sans-serif"
      ],
      "buttonBackground": "#0b3553",
      "buttonText": "#fbf7ee",
      "card": "#fffdf7",
      "heading": [
        "Literata",
        "Georgia",
        "Times New Roman",
        "serif"
      ],
      "line": "#e7d3ac",
      "mutedText": "#4a5d6b",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "text": "#0b3553"
    },
    "light": {
      "accent": "#3d7f7a",
      "accentText": "#2a635e",
      "attention": "#c84a34",
      "attentionOnText": "#ec8a6f",
      "attentionText": "#a33b28",
      "bar": "#fffefa",
      "card": "#fffefa",
      "cardInset": "#f6f1e4",
      "control": "#fffefa",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "panelStrong": "#e7d3ac",
      "scrim": "#0b3553",
      "scrimOpacity": 40,
      "text": "#0b3553",
      "textSoft": "#1a4a6b"
    },
    "name": "Bookclerk classic",
    "player": {
      "accent": "#ec8a6f",
      "bar": "#17222d",
      "mark": "#f4c95d",
      "page": "#0d1620",
      "panel": "#1d2a37",
      "text": "#fbf7ee",
      "textSoft": "#d9d3c4"
    },
    "schemaVersion": 1,
    "spacing": "comfortable",
    "typography": {
      "body": [
        "Source Sans 3",
        "Segoe UI",
        "Candara",
        "sans-serif"
      ],
      "heading": [
        "Literata",
        "Iowan Old Style",
        "Palatino Linotype",
        "Palatino",
        "serif"
      ]
    }
  },
  "themes": [
    {
      "key": "cargo:https://crates.io#bookclerk-theme-reading-room",
      "name": "Reading room",
      "description": "Oak and green baize, after a library reading room.",
      "version": "1.1.0",
      "in_use": true,
      "problem": null,
      "document": {
        "corners": "rounded",
        "dark": {
          "accent": "#5aa8a2",
          "accentText": "#7cc4be",
          "attention": "#e06a52",
          "attentionOnText": "#a33b28",
          "attentionText": "#ec8a75",
          "bar": "#182430",
          "card": "#1f2d3a",
          "cardInset": "#283746",
          "control": "#2b3a49",
          "page": "#121c26",
          "panel": "#1a2834",
          "panelStrong": "#243240",
          "scrim": "#000000",
          "scrimOpacity": 72,
          "text": "#f3e5c6",
          "textSoft": "#d4c4a0"
        },
        "email": {
          "accent": "#c84a34",
          "body": [
            "Source Sans 3",
            "-apple-system",
            "BlinkMacSystemFont",
            "Segoe UI",
            "Roboto",
            "Helvetica",
            "Arial",
            "sans-serif"
          ],
          "buttonBackground": "#0b3553",
          "buttonText": "#fbf7ee",
          "card": "#fffdf7",
          "heading": [
            "Literata",
            "Georgia",
            "Times New Roman",
            "serif"
          ],
          "line": "#e7d3ac",
          "mutedText": "#4a5d6b",
          "page": "#fbf7ee",
          "panel": "#f3e5c6",
          "text": "#0b3553"
        },
        "light": {
          "accent": "#3d7f7a",
          "accentText": "#2a635e",
          "attention": "#c84a34",
          "attentionOnText": "#ec8a6f",
          "attentionText": "#a33b28",
          "bar": "#fffefa",
          "card": "#fffefa",
          "cardInset": "#f6f1e4",
          "control": "#fffefa",
          "page": "#fbf7ee",
          "panel": "#f3e5c6",
          "panelStrong": "#e7d3ac",
          "scrim": "#0b3553",
          "scrimOpacity": 40,
          "text": "#0b3553",
          "textSoft": "#1a4a6b"
        },
        "name": "Bookclerk classic",
        "player": {
          "accent": "#ec8a6f",
          "bar": "#17222d",
          "mark": "#f4c95d",
          "page": "#0d1620",
          "panel": "#1d2a37",
          "text": "#fbf7ee",
          "textSoft": "#d9d3c4"
        },
        "schemaVersion": 1,
        "spacing": "comfortable",
        "typography": {
          "body": [
            "Source Sans 3",
            "Segoe UI",
            "Candara",
            "sans-serif"
          ],
          "heading": [
            "Literata",
            "Iowan Old Style",
            "Palatino Linotype",
            "Palatino",
            "serif"
          ]
        }
      },
      "logo": "data:image/png;base64,iVBORw0KGgo="
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The themes the library can choose from, and its choice.",
  "required": [
    "classic",
    "themes"
  ],
  "properties": {
    "selected": {
      "oneOf": [
        {
          "type": "object",
          "description": "The theme in use; `null` for the classic look.",
          "required": [
            "key",
            "name",
            "version",
            "unavailable"
          ],
          "properties": {
            "key": {
              "type": "string",
              "description": "Key of its package.",
              "example": "cargo:https://crates.io#bookclerk-theme-reading-room"
            },
            "name": {
              "type": "string",
              "description": "Its name.",
              "example": "Reading room"
            },
            "version": {
              "type": "string",
              "description": "Version it was chosen at.",
              "example": "1.0.0"
            },
            "unavailable": {
              "type": "boolean",
              "description": "True when the stored copy can't be read and the classic look shows in\nits place.",
              "example": false
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "classic": {
      "type": "object",
      "description": "Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.",
      "examples": [
        {
          "corners": "rounded",
          "dark": {
            "accent": "#5aa8a2",
            "accentText": "#7cc4be",
            "attention": "#e06a52",
            "attentionOnText": "#a33b28",
            "attentionText": "#ec8a75",
            "bar": "#182430",
            "card": "#1f2d3a",
            "cardInset": "#283746",
            "control": "#2b3a49",
            "page": "#121c26",
            "panel": "#1a2834",
            "panelStrong": "#243240",
            "scrim": "#000000",
            "scrimOpacity": 72,
            "text": "#f3e5c6",
            "textSoft": "#d4c4a0"
          },
          "email": {
            "accent": "#c84a34",
            "body": [
              "Source Sans 3",
              "-apple-system",
              "BlinkMacSystemFont",
              "Segoe UI",
              "Roboto",
              "Helvetica",
              "Arial",
              "sans-serif"
            ],
            "buttonBackground": "#0b3553",
            "buttonText": "#fbf7ee",
            "card": "#fffdf7",
            "heading": [
              "Literata",
              "Georgia",
              "Times New Roman",
              "serif"
            ],
            "line": "#e7d3ac",
            "mutedText": "#4a5d6b",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "text": "#0b3553"
          },
          "light": {
            "accent": "#3d7f7a",
            "accentText": "#2a635e",
            "attention": "#c84a34",
            "attentionOnText": "#ec8a6f",
            "attentionText": "#a33b28",
            "bar": "#fffefa",
            "card": "#fffefa",
            "cardInset": "#f6f1e4",
            "control": "#fffefa",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "panelStrong": "#e7d3ac",
            "scrim": "#0b3553",
            "scrimOpacity": 40,
            "text": "#0b3553",
            "textSoft": "#1a4a6b"
          },
          "name": "Bookclerk classic",
          "player": {
            "accent": "#ec8a6f",
            "bar": "#17222d",
            "mark": "#f4c95d",
            "page": "#0d1620",
            "panel": "#1d2a37",
            "text": "#fbf7ee",
            "textSoft": "#d9d3c4"
          },
          "schemaVersion": 1,
          "spacing": "comfortable",
          "typography": {
            "body": [
              "Source Sans 3",
              "Segoe UI",
              "Candara",
              "sans-serif"
            ],
            "heading": [
              "Literata",
              "Iowan Old Style",
              "Palatino Linotype",
              "Palatino",
              "serif"
            ]
          }
        }
      ]
    },
    "themes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One theme the library can choose.",
        "required": [
          "key",
          "name",
          "version",
          "in_use"
        ],
        "properties": {
          "key": {
            "type": "string",
            "description": "Key to choose it by.",
            "example": "cargo:https://crates.io#bookclerk-theme-reading-room"
          },
          "name": {
            "type": "string",
            "description": "Its name.",
            "example": "Reading room"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "What the package says about itself.",
            "example": "Oak and green baize, after a library reading room."
          },
          "version": {
            "type": "string",
            "description": "Version of the package.",
            "example": "1.1.0"
          },
          "in_use": {
            "type": "boolean",
            "description": "True when the library uses exactly this theme. False for the chosen\ntheme's package once it has another version to apply.",
            "example": true
          },
          "problem": {
            "type": [
              "string",
              "null"
            ],
            "description": "Why it can't be used; `null` when it can.",
            "example": null
          },
          "document": {
            "type": [
              "object",
              "null"
            ],
            "description": "Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256. `null` when the theme can't be used.",
            "examples": [
              {
                "corners": "rounded",
                "dark": {
                  "accent": "#5aa8a2",
                  "accentText": "#7cc4be",
                  "attention": "#e06a52",
                  "attentionOnText": "#a33b28",
                  "attentionText": "#ec8a75",
                  "bar": "#182430",
                  "card": "#1f2d3a",
                  "cardInset": "#283746",
                  "control": "#2b3a49",
                  "page": "#121c26",
                  "panel": "#1a2834",
                  "panelStrong": "#243240",
                  "scrim": "#000000",
                  "scrimOpacity": 72,
                  "text": "#f3e5c6",
                  "textSoft": "#d4c4a0"
                },
                "email": {
                  "accent": "#c84a34",
                  "body": [
                    "Source Sans 3",
                    "-apple-system",
                    "BlinkMacSystemFont",
                    "Segoe UI",
                    "Roboto",
                    "Helvetica",
                    "Arial",
                    "sans-serif"
                  ],
                  "buttonBackground": "#0b3553",
                  "buttonText": "#fbf7ee",
                  "card": "#fffdf7",
                  "heading": [
                    "Literata",
                    "Georgia",
                    "Times New Roman",
                    "serif"
                  ],
                  "line": "#e7d3ac",
                  "mutedText": "#4a5d6b",
                  "page": "#fbf7ee",
                  "panel": "#f3e5c6",
                  "text": "#0b3553"
                },
                "light": {
                  "accent": "#3d7f7a",
                  "accentText": "#2a635e",
                  "attention": "#c84a34",
                  "attentionOnText": "#ec8a6f",
                  "attentionText": "#a33b28",
                  "bar": "#fffefa",
                  "card": "#fffefa",
                  "cardInset": "#f6f1e4",
                  "control": "#fffefa",
                  "page": "#fbf7ee",
                  "panel": "#f3e5c6",
                  "panelStrong": "#e7d3ac",
                  "scrim": "#0b3553",
                  "scrimOpacity": 40,
                  "text": "#0b3553",
                  "textSoft": "#1a4a6b"
                },
                "name": "Bookclerk classic",
                "player": {
                  "accent": "#ec8a6f",
                  "bar": "#17222d",
                  "mark": "#f4c95d",
                  "page": "#0d1620",
                  "panel": "#1d2a37",
                  "text": "#fbf7ee",
                  "textSoft": "#d9d3c4"
                },
                "schemaVersion": 1,
                "spacing": "comfortable",
                "typography": {
                  "body": [
                    "Source Sans 3",
                    "Segoe UI",
                    "Candara",
                    "sans-serif"
                  ],
                  "heading": [
                    "Literata",
                    "Iowan Old Style",
                    "Palatino Linotype",
                    "Palatino",
                    "serif"
                  ]
                }
              }
            ]
          },
          "logo": {
            "type": [
              "string",
              "null"
            ],
            "description": "Its logo for light surfaces as a `data:` address; `null` without one.",
            "example": "data:image/png;base64,iVBORw0KGgo="
          }
        }
      },
      "description": "Every installed theme, by name."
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

Status `403`: The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`.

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

Status `500`: The installed plugins could not be read.

```json
{
  "error": "the themes could not be read"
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

## `PUT /api/config/themes`

Chooses the library's look for every patron's web app and for the email
Bookclerk sends, or goes back to the classic one. The theme is copied into
the library, so changing or updating its package changes nothing until it
is chosen again.

**Access:** The operator, or a signed-in Administrator, Owner or user allowed to acquire.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Request body

`application/json`: [`ChooseThemeBody`](schemas.md#choosethemebody)

- `theme` *[`ThemeChoice`](schemas.md#themechoice) or null* — The theme to use; `null` for the classic look.

### Responses

- `200` — The themes and the choice after the change. Body: [`ThemesResponse`](schemas.md#themesresponse) (`application/json`)
  - `selected` *[`SelectedThemeJson`](schemas.md#selectedthemejson) or null* — The theme in use; `null` for the classic look.
  - `classic` *object*, **required** — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.
  - `themes` *array of [`AvailableThemeJson`](schemas.md#availablethemejson)*, **required** — Every installed theme, by name.
- `400` — The theme breaks a rule of the format and can't be used. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller is no longer an active Owner or Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `404` — No such theme is installed. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `409` — The package has another version by now, or the choice kept changing; read the list again. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body. Body: string (`text/plain`)
- `500` — The choice could not be saved. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/config/themes' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/config/themes' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/config/themes",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/config/themes", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/config/themes")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The themes and the choice after the change.

```json
{
  "selected": {
    "key": "cargo:https://crates.io#bookclerk-theme-reading-room",
    "name": "Reading room",
    "version": "1.0.0",
    "unavailable": false
  },
  "classic": {
    "corners": "rounded",
    "dark": {
      "accent": "#5aa8a2",
      "accentText": "#7cc4be",
      "attention": "#e06a52",
      "attentionOnText": "#a33b28",
      "attentionText": "#ec8a75",
      "bar": "#182430",
      "card": "#1f2d3a",
      "cardInset": "#283746",
      "control": "#2b3a49",
      "page": "#121c26",
      "panel": "#1a2834",
      "panelStrong": "#243240",
      "scrim": "#000000",
      "scrimOpacity": 72,
      "text": "#f3e5c6",
      "textSoft": "#d4c4a0"
    },
    "email": {
      "accent": "#c84a34",
      "body": [
        "Source Sans 3",
        "-apple-system",
        "BlinkMacSystemFont",
        "Segoe UI",
        "Roboto",
        "Helvetica",
        "Arial",
        "sans-serif"
      ],
      "buttonBackground": "#0b3553",
      "buttonText": "#fbf7ee",
      "card": "#fffdf7",
      "heading": [
        "Literata",
        "Georgia",
        "Times New Roman",
        "serif"
      ],
      "line": "#e7d3ac",
      "mutedText": "#4a5d6b",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "text": "#0b3553"
    },
    "light": {
      "accent": "#3d7f7a",
      "accentText": "#2a635e",
      "attention": "#c84a34",
      "attentionOnText": "#ec8a6f",
      "attentionText": "#a33b28",
      "bar": "#fffefa",
      "card": "#fffefa",
      "cardInset": "#f6f1e4",
      "control": "#fffefa",
      "page": "#fbf7ee",
      "panel": "#f3e5c6",
      "panelStrong": "#e7d3ac",
      "scrim": "#0b3553",
      "scrimOpacity": 40,
      "text": "#0b3553",
      "textSoft": "#1a4a6b"
    },
    "name": "Bookclerk classic",
    "player": {
      "accent": "#ec8a6f",
      "bar": "#17222d",
      "mark": "#f4c95d",
      "page": "#0d1620",
      "panel": "#1d2a37",
      "text": "#fbf7ee",
      "textSoft": "#d9d3c4"
    },
    "schemaVersion": 1,
    "spacing": "comfortable",
    "typography": {
      "body": [
        "Source Sans 3",
        "Segoe UI",
        "Candara",
        "sans-serif"
      ],
      "heading": [
        "Literata",
        "Iowan Old Style",
        "Palatino Linotype",
        "Palatino",
        "serif"
      ]
    }
  },
  "themes": [
    {
      "key": "cargo:https://crates.io#bookclerk-theme-reading-room",
      "name": "Reading room",
      "description": "Oak and green baize, after a library reading room.",
      "version": "1.1.0",
      "in_use": true,
      "problem": null,
      "document": {
        "corners": "rounded",
        "dark": {
          "accent": "#5aa8a2",
          "accentText": "#7cc4be",
          "attention": "#e06a52",
          "attentionOnText": "#a33b28",
          "attentionText": "#ec8a75",
          "bar": "#182430",
          "card": "#1f2d3a",
          "cardInset": "#283746",
          "control": "#2b3a49",
          "page": "#121c26",
          "panel": "#1a2834",
          "panelStrong": "#243240",
          "scrim": "#000000",
          "scrimOpacity": 72,
          "text": "#f3e5c6",
          "textSoft": "#d4c4a0"
        },
        "email": {
          "accent": "#c84a34",
          "body": [
            "Source Sans 3",
            "-apple-system",
            "BlinkMacSystemFont",
            "Segoe UI",
            "Roboto",
            "Helvetica",
            "Arial",
            "sans-serif"
          ],
          "buttonBackground": "#0b3553",
          "buttonText": "#fbf7ee",
          "card": "#fffdf7",
          "heading": [
            "Literata",
            "Georgia",
            "Times New Roman",
            "serif"
          ],
          "line": "#e7d3ac",
          "mutedText": "#4a5d6b",
          "page": "#fbf7ee",
          "panel": "#f3e5c6",
          "text": "#0b3553"
        },
        "light": {
          "accent": "#3d7f7a",
          "accentText": "#2a635e",
          "attention": "#c84a34",
          "attentionOnText": "#ec8a6f",
          "attentionText": "#a33b28",
          "bar": "#fffefa",
          "card": "#fffefa",
          "cardInset": "#f6f1e4",
          "control": "#fffefa",
          "page": "#fbf7ee",
          "panel": "#f3e5c6",
          "panelStrong": "#e7d3ac",
          "scrim": "#0b3553",
          "scrimOpacity": 40,
          "text": "#0b3553",
          "textSoft": "#1a4a6b"
        },
        "name": "Bookclerk classic",
        "player": {
          "accent": "#ec8a6f",
          "bar": "#17222d",
          "mark": "#f4c95d",
          "page": "#0d1620",
          "panel": "#1d2a37",
          "text": "#fbf7ee",
          "textSoft": "#d9d3c4"
        },
        "schemaVersion": 1,
        "spacing": "comfortable",
        "typography": {
          "body": [
            "Source Sans 3",
            "Segoe UI",
            "Candara",
            "sans-serif"
          ],
          "heading": [
            "Literata",
            "Iowan Old Style",
            "Palatino Linotype",
            "Palatino",
            "serif"
          ]
        }
      },
      "logo": "data:image/png;base64,iVBORw0KGgo="
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "The themes the library can choose from, and its choice.",
  "required": [
    "classic",
    "themes"
  ],
  "properties": {
    "selected": {
      "oneOf": [
        {
          "type": "object",
          "description": "The theme in use; `null` for the classic look.",
          "required": [
            "key",
            "name",
            "version",
            "unavailable"
          ],
          "properties": {
            "key": {
              "type": "string",
              "description": "Key of its package.",
              "example": "cargo:https://crates.io#bookclerk-theme-reading-room"
            },
            "name": {
              "type": "string",
              "description": "Its name.",
              "example": "Reading room"
            },
            "version": {
              "type": "string",
              "description": "Version it was chosen at.",
              "example": "1.0.0"
            },
            "unavailable": {
              "type": "boolean",
              "description": "True when the stored copy can't be read and the classic look shows in\nits place.",
              "example": false
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "classic": {
      "type": "object",
      "description": "Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.",
      "examples": [
        {
          "corners": "rounded",
          "dark": {
            "accent": "#5aa8a2",
            "accentText": "#7cc4be",
            "attention": "#e06a52",
            "attentionOnText": "#a33b28",
            "attentionText": "#ec8a75",
            "bar": "#182430",
            "card": "#1f2d3a",
            "cardInset": "#283746",
            "control": "#2b3a49",
            "page": "#121c26",
            "panel": "#1a2834",
            "panelStrong": "#243240",
            "scrim": "#000000",
            "scrimOpacity": 72,
            "text": "#f3e5c6",
            "textSoft": "#d4c4a0"
          },
          "email": {
            "accent": "#c84a34",
            "body": [
              "Source Sans 3",
              "-apple-system",
              "BlinkMacSystemFont",
              "Segoe UI",
              "Roboto",
              "Helvetica",
              "Arial",
              "sans-serif"
            ],
            "buttonBackground": "#0b3553",
            "buttonText": "#fbf7ee",
            "card": "#fffdf7",
            "heading": [
              "Literata",
              "Georgia",
              "Times New Roman",
              "serif"
            ],
            "line": "#e7d3ac",
            "mutedText": "#4a5d6b",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "text": "#0b3553"
          },
          "light": {
            "accent": "#3d7f7a",
            "accentText": "#2a635e",
            "attention": "#c84a34",
            "attentionOnText": "#ec8a6f",
            "attentionText": "#a33b28",
            "bar": "#fffefa",
            "card": "#fffefa",
            "cardInset": "#f6f1e4",
            "control": "#fffefa",
            "page": "#fbf7ee",
            "panel": "#f3e5c6",
            "panelStrong": "#e7d3ac",
            "scrim": "#0b3553",
            "scrimOpacity": 40,
            "text": "#0b3553",
            "textSoft": "#1a4a6b"
          },
          "name": "Bookclerk classic",
          "player": {
            "accent": "#ec8a6f",
            "bar": "#17222d",
            "mark": "#f4c95d",
            "page": "#0d1620",
            "panel": "#1d2a37",
            "text": "#fbf7ee",
            "textSoft": "#d9d3c4"
          },
          "schemaVersion": 1,
          "spacing": "comfortable",
          "typography": {
            "body": [
              "Source Sans 3",
              "Segoe UI",
              "Candara",
              "sans-serif"
            ],
            "heading": [
              "Literata",
              "Iowan Old Style",
              "Palatino Linotype",
              "Palatino",
              "serif"
            ]
          }
        }
      ]
    },
    "themes": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One theme the library can choose.",
        "required": [
          "key",
          "name",
          "version",
          "in_use"
        ],
        "properties": {
          "key": {
            "type": "string",
            "description": "Key to choose it by.",
            "example": "cargo:https://crates.io#bookclerk-theme-reading-room"
          },
          "name": {
            "type": "string",
            "description": "Its name.",
            "example": "Reading room"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "What the package says about itself.",
            "example": "Oak and green baize, after a library reading room."
          },
          "version": {
            "type": "string",
            "description": "Version of the package.",
            "example": "1.1.0"
          },
          "in_use": {
            "type": "boolean",
            "description": "True when the library uses exactly this theme. False for the chosen\ntheme's package once it has another version to apply.",
            "example": true
          },
          "problem": {
            "type": [
              "string",
              "null"
            ],
            "description": "Why it can't be used; `null` when it can.",
            "example": null
          },
          "document": {
            "type": [
              "object",
              "null"
            ],
            "description": "Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256. `null` when the theme can't be used.",
            "examples": [
              {
                "corners": "rounded",
                "dark": {
                  "accent": "#5aa8a2",
                  "accentText": "#7cc4be",
                  "attention": "#e06a52",
                  "attentionOnText": "#a33b28",
                  "attentionText": "#ec8a75",
                  "bar": "#182430",
                  "card": "#1f2d3a",
                  "cardInset": "#283746",
                  "control": "#2b3a49",
                  "page": "#121c26",
                  "panel": "#1a2834",
                  "panelStrong": "#243240",
                  "scrim": "#000000",
                  "scrimOpacity": 72,
                  "text": "#f3e5c6",
                  "textSoft": "#d4c4a0"
                },
                "email": {
                  "accent": "#c84a34",
                  "body": [
                    "Source Sans 3",
                    "-apple-system",
                    "BlinkMacSystemFont",
                    "Segoe UI",
                    "Roboto",
                    "Helvetica",
                    "Arial",
                    "sans-serif"
                  ],
                  "buttonBackground": "#0b3553",
                  "buttonText": "#fbf7ee",
                  "card": "#fffdf7",
                  "heading": [
                    "Literata",
                    "Georgia",
                    "Times New Roman",
                    "serif"
                  ],
                  "line": "#e7d3ac",
                  "mutedText": "#4a5d6b",
                  "page": "#fbf7ee",
                  "panel": "#f3e5c6",
                  "text": "#0b3553"
                },
                "light": {
                  "accent": "#3d7f7a",
                  "accentText": "#2a635e",
                  "attention": "#c84a34",
                  "attentionOnText": "#ec8a6f",
                  "attentionText": "#a33b28",
                  "bar": "#fffefa",
                  "card": "#fffefa",
                  "cardInset": "#f6f1e4",
                  "control": "#fffefa",
                  "page": "#fbf7ee",
                  "panel": "#f3e5c6",
                  "panelStrong": "#e7d3ac",
                  "scrim": "#0b3553",
                  "scrimOpacity": 40,
                  "text": "#0b3553",
                  "textSoft": "#1a4a6b"
                },
                "name": "Bookclerk classic",
                "player": {
                  "accent": "#ec8a6f",
                  "bar": "#17222d",
                  "mark": "#f4c95d",
                  "page": "#0d1620",
                  "panel": "#1d2a37",
                  "text": "#fbf7ee",
                  "textSoft": "#d9d3c4"
                },
                "schemaVersion": 1,
                "spacing": "comfortable",
                "typography": {
                  "body": [
                    "Source Sans 3",
                    "Segoe UI",
                    "Candara",
                    "sans-serif"
                  ],
                  "heading": [
                    "Literata",
                    "Iowan Old Style",
                    "Palatino Linotype",
                    "Palatino",
                    "serif"
                  ]
                }
              }
            ]
          },
          "logo": {
            "type": [
              "string",
              "null"
            ],
            "description": "Its logo for light surfaces as a `data:` address; `null` without one.",
            "example": "data:image/png;base64,iVBORw0KGgo="
          }
        }
      },
      "description": "Every installed theme, by name."
    }
  }
}
```

Status `400`: The theme breaks a rule of the format and can't be used. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "theme `reading-room`: light.text on light.page: contrast 2.1, needs 4.5"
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

Status `403`: The caller is no longer an active Owner or Administrator. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `404`: No such theme is installed.

```json
{
  "error": "that theme is not installed"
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

Status `409`: The package has another version by now, or the choice kept changing; read the list again.

```json
{
  "error": "that theme is at version 1.2.0 now; look at it again"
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
Failed to deserialize the JSON body into the target type: missing field `theme` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The choice could not be saved.

```json
{
  "error": "the look could not be saved"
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

## `GET /api/settings`

Returns file-backed and runtime-effective Settings plus per-plugin groups.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Responses

- `200` — The settings. Body: [`SettingsResponse`](schemas.md#settingsresponse) (`application/json`)
  - `settings` *map of string to string*, **required** — Values as written in config.toml (and env overlays), plus `output.*` from the `core.output` database document.
  - `effective` *map of string to string*, **required** — Runtime-effective values after the last successful reload (auth, plugins).
  - `plugins` *array of [`PluginSettingsGroup`](schemas.md#pluginsettingsgroup)*, **required** — Per-plugin setting groups rendered by the Settings UI.
  - `host_cpu_cores_max` *number (double)*, **required** — Host max jail CPU in cores (2 d.p.; equals logical CPU count).
  - `jail_cpu_cores` *number (double) or null* — Optional global per-jail CPU ceiling in cores (from `[plugins.jail]`).
  - `output_revision` *integer (int64) or null* — Revision of the `core.output` document the `output.*` values in `settings` were read from; send it back as `expected_output_revision`. `effective["output.revision"]` is the revision this host has applied, which lags the document until the host's next wakeup.
  - `output_example` *[`OutputExample`](schemas.md#outputexample) or null* — Where a sample book would be saved under the `output.*` values in `settings`; absent when `core.output` could not be read.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `500` — The settings could not be read. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/settings' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/settings' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/settings",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/settings", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/settings")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings.

```json
{
  "settings": {
    "daemon.auth.enabled": "true",
    "daemon.listen": "127.0.0.1:8787,[::1]:8787",
    "library.auto_acquire": "false"
  },
  "effective": {
    "daemon.auth.enabled": "true",
    "daemon.listen": "127.0.0.1:8787,[::1]:8787",
    "library.auto_acquire": "false"
  },
  "plugins": [
    {
      "id": "libro",
      "family": "source",
      "plugin_key": "platform:bookclerk/bookclerk-plugin-source-libro#libro",
      "provenance": "platform_bundled",
      "logo": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ",
      "description": "Buys and downloads audiobooks from your Libro.fm account.",
      "name": "Libro.fm",
      "version": "0.2.0",
      "entrypoints": [
        "storefront"
      ],
      "settings": [
        {
          "key": "container",
          "label": "Container",
          "value": "m4b",
          "value_type": "string"
        }
      ],
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "display_name": "Libro.fm (household)",
      "is_default": true,
      "config_revision": 4,
      "deployment": {
        "deployment_id": "8c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
        "node_id": "node-7f3a9c",
        "desired": "present",
        "revision": 3,
        "status": "healthy",
        "detail": "",
        "applied_config_revision": 5,
        "observed_at": "2026-10-28T19:07:00Z"
      },
      "placement": {
        "replicas": 0,
        "constraints": [
          "target=linux-x64-gnu",
          "!drain"
        ],
        "revision": 2,
        "placed": 1,
        "detail": "",
        "scheduled_at": "2026-10-28T19:07:00Z",
        "updated_at": "2026-10-28T19:05:00Z"
      },
      "storage_sync": {
        "feed_state": "off",
        "feed_error": "the notification queue refused the request: access denied",
        "feed_checked_at": "2026-11-20T21:00:00Z",
        "listed_at": "2026-11-20T18:00:00Z",
        "next_listing_at": "2026-11-21T00:00:00Z",
        "listing_in_progress": false,
        "listing_error": "the listing missed 412 of 1832 known files; removals were not applied",
        "objects": 1832
      },
      "models": {
        "setting": "model",
        "chosen": "bekko-a8m",
        "memory_ceiling_bytes": 536870912,
        "models": []
      },
      "deliverability_check": true,
      "present_on": [
        "6d1f2e3a-4b5c-4d6e-8f7a-9b0c1d2e3f4a"
      ]
    }
  ],
  "host_cpu_cores_max": 8.0,
  "jail_cpu_cores": 2.0,
  "output_revision": 7,
  "output_example": {
    "folders": [
      "Jules Verne",
      "Extraordinary Voyages",
      "6 - Twenty Thousand Leagues Under the Seas"
    ],
    "file": "Twenty Thousand Leagues Under the Seas [7Q2MZ4] (en).m4b"
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "Settings page payload: file values, effective runtime, and plugin groups.",
  "required": [
    "settings",
    "effective",
    "plugins",
    "host_cpu_cores_max"
  ],
  "properties": {
    "settings": {
      "type": "object",
      "description": "Values as written in config.toml (and env overlays), plus `output.*`\nfrom the `core.output` database document.",
      "additionalProperties": {
        "type": "string"
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "daemon.auth.enabled": "true",
        "daemon.listen": "127.0.0.1:8787,[::1]:8787",
        "library.auto_acquire": "false"
      }
    },
    "effective": {
      "type": "object",
      "description": "Runtime-effective values after the last successful reload (auth, plugins).",
      "additionalProperties": {
        "type": "string"
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "daemon.auth.enabled": "true",
        "daemon.listen": "127.0.0.1:8787,[::1]:8787",
        "library.auto_acquire": "false"
      }
    },
    "plugins": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Settings UI group for one discovered or loaded plugin.",
        "required": [
          "id",
          "family",
          "settings"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Plugin id (`audible`, `sqlite`, and similar).",
            "example": "libro"
          },
          "family": {
            "type": "string",
            "description": "Handler family wire label (`source`, `integration`, `output`, `database`).",
            "example": "source"
          },
          "plugin_key": {
            "type": [
              "string",
              "null"
            ],
            "description": "Provenance-qualified PluginKey when this row came from a discovered install.",
            "example": "platform:bookclerk/bookclerk-plugin-source-libro#libro"
          },
          "provenance": {
            "type": [
              "string",
              "null"
            ],
            "description": "Host-evaluated provenance (`platform_bundled`, `verified_staged`, `installed`, …).",
            "example": "platform_bundled"
          },
          "logo": {
            "type": [
              "string",
              "null"
            ],
            "description": "Same-origin logo for Settings list rows: the plugin's embedded logo,\nor a 128 px copy of the remote logo its manifest names.",
            "example": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "What the plugin is for, as its installed manifest says; absent when\nthe manifest has no description or the plugin is not on this node.",
            "example": "Buys and downloads audiobooks from your Libro.fm account."
          },
          "name": {
            "type": [
              "string",
              "null"
            ],
            "description": "The plugin's own name, as its installed manifest says; absent when\nthe manifest names none or the plugin is not on this node.",
            "example": "Libro.fm"
          },
          "version": {
            "type": [
              "string",
              "null"
            ],
            "description": "The installed version; absent when the plugin is not on this node.",
            "example": "0.2.0"
          },
          "entrypoints": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "What the plugin provides, as the wire names of its entrypoints\n(`storefront`, `metadata`, `notifier`, and similar). Left out when the\nplugin is not on this node.",
            "example": [
              "storefront"
            ]
          },
          "settings": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One editable setting shown in the Settings UI.",
              "required": [
                "key",
                "label",
                "value",
                "value_type"
              ],
              "properties": {
                "key": {
                  "type": "string",
                  "description": "Dotted `config.toml` key for this option.",
                  "example": "container"
                },
                "label": {
                  "type": "string",
                  "description": "Operator-facing field caption.",
                  "example": "Container"
                },
                "value": {
                  "type": "string",
                  "description": "Current string form of the setting.",
                  "example": "m4b"
                },
                "value_type": {
                  "type": "string",
                  "description": "UI widget hint (`boolean`, `string`, `number`, `secret`, or\n`table`).",
                  "example": "string"
                },
                "choices": {
                  "type": [
                    "array",
                    "null"
                  ],
                  "items": {
                    "type": "object",
                    "description": "One selectable value for a Settings dropdown.",
                    "required": [
                      "value",
                      "label"
                    ],
                    "properties": {
                      "value": {
                        "type": "string",
                        "description": "Stored config value; empty string means use the plugin default.",
                        "example": "m4b"
                      },
                      "label": {
                        "type": "string",
                        "description": "Operator-facing choice caption.",
                        "example": "M4B"
                      }
                    }
                  },
                  "description": "Optional dropdown values; omitted for free-form fields."
                },
                "secret": {
                  "type": "boolean",
                  "description": "True for a `secret` setting: `value` is never the stored value.",
                  "example": false
                },
                "secret_set": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "For a secret setting, whether the instance document names a sealed value.",
                  "example": true
                },
                "columns": {
                  "type": [
                    "array",
                    "null"
                  ],
                  "items": {
                    "type": "object",
                    "description": "One column of a `table` setting in the Settings UI.",
                    "required": [
                      "key",
                      "label",
                      "value_type"
                    ],
                    "properties": {
                      "key": {
                        "type": "string",
                        "description": "Record field the column fills in each row.",
                        "example": "prefix"
                      },
                      "label": {
                        "type": "string",
                        "description": "Column heading.",
                        "example": "Storage key prefix"
                      },
                      "value_type": {
                        "type": "string",
                        "description": "UI widget hint (`boolean`, `string`, or `number`).",
                        "example": "string"
                      },
                      "choices": {
                        "type": [
                          "array",
                          "null"
                        ],
                        "items": {
                          "type": "object",
                          "description": "One selectable value for a Settings dropdown.",
                          "required": [
                            "value",
                            "label"
                          ],
                          "properties": {
                            "value": {
                              "type": "string",
                              "description": "Stored config value; empty string means use the plugin default.",
                              "example": "m4b"
                            },
                            "label": {
                              "type": "string",
                              "description": "Operator-facing choice caption.",
                              "example": "M4B"
                            }
                          }
                        },
                        "description": "Dropdown values of an `enum` column; omitted otherwise."
                      },
                      "default": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "String form of the value a new row starts with; omitted when there\nis no default.",
                        "example": ""
                      },
                      "required": {
                        "type": "boolean",
                        "description": "True when every row must have a value in this column.",
                        "example": true
                      }
                    }
                  },
                  "description": "Columns of a `table` setting, in display order; omitted for other\nkinds. `value` is then the rows as JSON text."
                }
              }
            },
            "description": "Editable options for this plugin, including `.enabled`."
          },
          "plugin_instance_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "Plugin instance this group edits; absent for a bootstrap database adapter.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "display_name": {
            "type": [
              "string",
              "null"
            ],
            "description": "Operator-facing instance name, when the operator set one.",
            "example": "Libro.fm (household)"
          },
          "is_default": {
            "type": "boolean",
            "description": "True when a bare plugin key or alias routes to this instance.",
            "example": true
          },
          "config_revision": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Instance document revision for compare-and-swap writes.",
            "example": 4
          },
          "deployment": {
            "oneOf": [
              {
                "type": "object",
                "description": "This node's deployment of the instance, when one exists.",
                "required": [
                  "deployment_id",
                  "node_id",
                  "desired",
                  "revision"
                ],
                "properties": {
                  "deployment_id": {
                    "type": "string",
                    "description": "Deployment row id.",
                    "example": "8c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                  },
                  "node_id": {
                    "type": "string",
                    "description": "Node the row targets.",
                    "example": "node-7f3a9c"
                  },
                  "desired": {
                    "type": "string",
                    "description": "What the row asks the node to do: `present` / `absent` from an\noperator, `placed` / `unplaced` from the scheduler.",
                    "enum": [
                      "present",
                      "absent",
                      "placed",
                      "unplaced"
                    ]
                  },
                  "revision": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Compare-and-swap revision of the desired row.",
                    "example": 3
                  },
                  "status": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Latest observation status from that node, when it reported one.",
                    "example": "healthy"
                  },
                  "detail": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Observation detail (error text, redacted).",
                    "example": ""
                  },
                  "applied_config_revision": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Document revision the running guest applied.",
                    "example": 5
                  },
                  "observed_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time of the observation.",
                    "example": "2026-10-28T19:07:00Z"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "placement": {
            "oneOf": [
              {
                "type": "object",
                "description": "Scheduler placement; absent when the instance is hand-managed (the\nEnabled switch applies only then).",
                "required": [
                  "replicas",
                  "constraints",
                  "revision",
                  "placed",
                  "detail",
                  "scheduled_at",
                  "updated_at"
                ],
                "properties": {
                  "replicas": {
                    "oneOf": [
                      {
                        "type": "integer",
                        "minimum": 0
                      },
                      {
                        "type": "string",
                        "enum": [
                          "all"
                        ]
                      }
                    ],
                    "description": "A replica count (0 stops every replica) or `\"all\"`."
                  },
                  "constraints": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Label constraints every chosen node must satisfy.",
                    "example": [
                      "target=linux-x64-gnu",
                      "!drain"
                    ]
                  },
                  "revision": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Compare-and-swap revision of the intent.",
                    "example": 2
                  },
                  "placed": {
                    "type": "integer",
                    "format": "int32",
                    "description": "Replicas the last scheduler pass placed.",
                    "example": 1,
                    "minimum": 0
                  },
                  "detail": {
                    "type": "string",
                    "description": "Why fewer than requested are placed; empty when satisfied.",
                    "example": ""
                  },
                  "scheduled_at": {
                    "type": "string",
                    "description": "RFC 3339 time the scheduler last changed the status.",
                    "example": "2026-10-28T19:07:00Z"
                  },
                  "updated_at": {
                    "type": "string",
                    "description": "RFC 3339 time of the last intent write.",
                    "example": "2026-10-28T19:05:00Z"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "storage_sync": {
            "oneOf": [
              {
                "type": "object",
                "description": "How outside changes at this destination are followed; absent for\nother plugins and before a destination's first sync pass.",
                "required": [
                  "feed_state",
                  "listing_in_progress",
                  "objects"
                ],
                "properties": {
                  "feed_state": {
                    "type": "string",
                    "description": "The change feed's state: `off` (no feed; listings alone), `healthy`,\n`gap` (the feed may have missed changes; a listing runs at once) or\n`failing` (reading the feed failed; listings cover it).",
                    "enum": [
                      "off",
                      "healthy",
                      "gap",
                      "failing"
                    ]
                  },
                  "feed_error": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The last feed failure.",
                    "example": "the notification queue refused the request: access denied"
                  },
                  "feed_checked_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the feed was last read.",
                    "example": "2026-11-20T21:00:00Z"
                  },
                  "listed_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the last listing finished.",
                    "example": "2026-11-20T18:00:00Z"
                  },
                  "next_listing_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the next scheduled listing is due.",
                    "example": "2026-11-21T00:00:00Z"
                  },
                  "listing_in_progress": {
                    "type": "boolean",
                    "description": "True while a listing is in progress (it continues on the next\npass).",
                    "example": false
                  },
                  "listing_error": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Why the last listing failed or its removals were held back.",
                    "example": "the listing missed 412 of 1832 known files; removals were not applied"
                  },
                  "objects": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Files the destination held after the last listing or feed page.",
                    "example": 1832,
                    "minimum": 0
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "models": {
            "oneOf": [
              {
                "type": "object",
                "description": "The models a model plugin offers and where each stands on this\nnode; absent for other plugins and while the plugin is not deployed\nhere.",
                "required": [
                  "setting",
                  "chosen",
                  "memory_ceiling_bytes",
                  "models"
                ],
                "properties": {
                  "setting": {
                    "type": "string",
                    "description": "Key of the instance setting that chooses the model.",
                    "example": "model"
                  },
                  "chosen": {
                    "type": "string",
                    "description": "The model the setting names now (the package's default when it\nnames none).",
                    "example": "bekko-a8m"
                  },
                  "memory_ceiling_bytes": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Memory the plugin may use on this node, in bytes.",
                    "example": 536870912,
                    "minimum": 0
                  },
                  "models": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "One model a model plugin offers.",
                      "required": [
                        "id",
                        "label",
                        "summary",
                        "download_bytes",
                        "memory_bytes",
                        "fits",
                        "state"
                      ],
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "The model id: the value the choosing setting takes.",
                          "example": "bekko-a8m"
                        },
                        "label": {
                          "type": "string",
                          "description": "Name shown in the picker.",
                          "example": "Bekko (fast)"
                        },
                        "summary": {
                          "type": "string",
                          "description": "One sentence on what the model is good for.",
                          "example": "Small and quick; good results in the seven supported languages."
                        },
                        "download_bytes": {
                          "type": "integer",
                          "format": "int64",
                          "description": "Bytes downloaded and kept on disk.",
                          "example": 140609206,
                          "minimum": 0
                        },
                        "memory_bytes": {
                          "type": "integer",
                          "format": "int64",
                          "description": "Memory the plugin needs while the model is loaded, in bytes.",
                          "example": 230686720,
                          "minimum": 0
                        },
                        "fits": {
                          "type": "boolean",
                          "description": "False when the model needs more memory than the plugin may use on\nthis node; the picker does not offer it.",
                          "example": true
                        },
                        "state": {
                          "type": "string",
                          "description": "Where the model stands on this node.",
                          "enum": [
                            "not_installed",
                            "checking",
                            "downloading",
                            "waiting",
                            "downloads_off",
                            "installed"
                          ]
                        },
                        "received_bytes": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Bytes on disk so far, while `state` is `downloading`.",
                          "example": 52428800,
                          "minimum": 0
                        },
                        "detail": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Why the last download failed, while `state` is `waiting`.",
                          "example": "the registry answered 503"
                        }
                      }
                    },
                    "description": "Every offered model, ascending by id."
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "deliverability_check": {
            "type": "boolean",
            "description": "True when the plugin is a notifier with a deliverability check\n(`[notifier].deliverability_check`), so the instance's settings offer\n`POST /api/notifications/notifiers/{id}/deliverability`.",
            "example": true
          },
          "present_on": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Nodes whose deployment of the instance is `present`.",
            "example": [
              "6d1f2e3a-4b5c-4d6e-8f7a-9b0c1d2e3f4a"
            ]
          }
        }
      },
      "description": "Per-plugin setting groups rendered by the Settings UI."
    },
    "host_cpu_cores_max": {
      "type": "number",
      "format": "double",
      "description": "Host max jail CPU in cores (2 d.p.; equals logical CPU count).",
      "example": 8.0
    },
    "jail_cpu_cores": {
      "type": [
        "number",
        "null"
      ],
      "format": "double",
      "description": "Optional global per-jail CPU ceiling in cores (from `[plugins.jail]`).",
      "example": 2.0
    },
    "output_revision": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int64",
      "description": "Revision of the `core.output` document the `output.*` values in\n`settings` were read from; send it back as `expected_output_revision`.\n`effective[\"output.revision\"]` is the revision this host has applied,\nwhich lags the document until the host's next wakeup.",
      "example": 7
    },
    "output_example": {
      "oneOf": [
        {
          "type": "object",
          "description": "Where a sample book would be saved under the `output.*` values in\n`settings`; absent when `core.output` could not be read.",
          "required": [
            "folders",
            "file"
          ],
          "properties": {
            "folders": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "The folders, outermost first. Empty when the naming writes none.",
              "example": [
                "Jules Verne",
                "Extraordinary Voyages",
                "6 - Twenty Thousand Leagues Under the Seas"
              ]
            },
            "file": {
              "type": "string",
              "description": "The audio file's name; the first chapter's for a file per chapter.",
              "example": "Twenty Thousand Leagues Under the Seas [7Q2MZ4] (en).m4b"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    }
  }
}
```

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route.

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

Status `500`: The settings could not be read.

```json
{
  "error": "internal_error",
  "message": "Something went wrong on the Bookclerk daemon.",
  "status": 500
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

## `PATCH /api/settings`

Validates, writes, and reloads allowlisted Settings keys under `reload_lock`.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Request body

`application/json`: [`PatchSettingsRequest`](schemas.md#patchsettingsrequest)

- `settings` *array of [`SettingsUpdate`](schemas.md#settingsupdate)*, **required** — Key/value pairs to validate, persist, and reload.
- `expected_output_revision` *integer (int64) or null* — `core.output` document revision the client read (`output_revision` in `GET /api/settings`). When set and stale, an `output.*` update is rejected with 409.

### Responses

- `200` — The settings after the change. Body: [`SettingsResponse`](schemas.md#settingsresponse) (`application/json`)
  - `settings` *map of string to string*, **required** — Values as written in config.toml (and env overlays), plus `output.*` from the `core.output` database document.
  - `effective` *map of string to string*, **required** — Runtime-effective values after the last successful reload (auth, plugins).
  - `plugins` *array of [`PluginSettingsGroup`](schemas.md#pluginsettingsgroup)*, **required** — Per-plugin setting groups rendered by the Settings UI.
  - `host_cpu_cores_max` *number (double)*, **required** — Host max jail CPU in cores (2 d.p.; equals logical CPU count).
  - `jail_cpu_cores` *number (double) or null* — Optional global per-jail CPU ceiling in cores (from `[plugins.jail]`).
  - `output_revision` *integer (int64) or null* — Revision of the `core.output` document the `output.*` values in `settings` were read from; send it back as `expected_output_revision`. `effective["output.revision"]` is the revision this host has applied, which lags the document until the host's next wakeup.
  - `output_example` *[`OutputExample`](schemas.md#outputexample) or null* — Where a sample book would be saved under the `output.*` values in `settings`; absent when `core.output` could not be read.
- `400` — A key is unknown or a value is invalid. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `409` — A stale or concurrent output update returns `revision_conflict` with the `current_revision` to retry. An update that would change the live database returns `migration_requires_exclusivity`. An eligible plugin enable that needs approval returns `consent_required`. An ambiguous plugin selection also returns a conflict. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The settings could not be written, or the daemon could not apply them. A refused reload returns `settings_reload_failed` and puts the previous `config.toml` back unless it changed meanwhile. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/settings' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"settings": [{"key": "library.auto_acquire", "value": "false"}]}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/settings' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"settings": [{"key": "library.auto_acquire", "value": "false"}]}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/settings",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"settings": [{"key": "library.auto_acquire", "value": "false"}]},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/settings", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"settings": [{"key": "library.auto_acquire", "value": "false"}]}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/settings")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"settings": [{"key": "library.auto_acquire", "value": "false"}]}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings after the change.

```json
{
  "settings": {
    "daemon.auth.enabled": "true",
    "daemon.listen": "127.0.0.1:8787,[::1]:8787",
    "library.auto_acquire": "false"
  },
  "effective": {
    "daemon.auth.enabled": "true",
    "daemon.listen": "127.0.0.1:8787,[::1]:8787",
    "library.auto_acquire": "false"
  },
  "plugins": [
    {
      "id": "libro",
      "family": "source",
      "plugin_key": "platform:bookclerk/bookclerk-plugin-source-libro#libro",
      "provenance": "platform_bundled",
      "logo": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ",
      "description": "Buys and downloads audiobooks from your Libro.fm account.",
      "name": "Libro.fm",
      "version": "0.2.0",
      "entrypoints": [
        "storefront"
      ],
      "settings": [
        {
          "key": "container",
          "label": "Container",
          "value": "m4b",
          "value_type": "string"
        }
      ],
      "plugin_instance_id": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b",
      "display_name": "Libro.fm (household)",
      "is_default": true,
      "config_revision": 4,
      "deployment": {
        "deployment_id": "8c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
        "node_id": "node-7f3a9c",
        "desired": "present",
        "revision": 3,
        "status": "healthy",
        "detail": "",
        "applied_config_revision": 5,
        "observed_at": "2026-10-28T19:07:00Z"
      },
      "placement": {
        "replicas": 0,
        "constraints": [
          "target=linux-x64-gnu",
          "!drain"
        ],
        "revision": 2,
        "placed": 1,
        "detail": "",
        "scheduled_at": "2026-10-28T19:07:00Z",
        "updated_at": "2026-10-28T19:05:00Z"
      },
      "storage_sync": {
        "feed_state": "off",
        "feed_error": "the notification queue refused the request: access denied",
        "feed_checked_at": "2026-11-20T21:00:00Z",
        "listed_at": "2026-11-20T18:00:00Z",
        "next_listing_at": "2026-11-21T00:00:00Z",
        "listing_in_progress": false,
        "listing_error": "the listing missed 412 of 1832 known files; removals were not applied",
        "objects": 1832
      },
      "models": {
        "setting": "model",
        "chosen": "bekko-a8m",
        "memory_ceiling_bytes": 536870912,
        "models": []
      },
      "deliverability_check": true,
      "present_on": [
        "6d1f2e3a-4b5c-4d6e-8f7a-9b0c1d2e3f4a"
      ]
    }
  ],
  "host_cpu_cores_max": 8.0,
  "jail_cpu_cores": 2.0,
  "output_revision": 7,
  "output_example": {
    "folders": [
      "Jules Verne",
      "Extraordinary Voyages",
      "6 - Twenty Thousand Leagues Under the Seas"
    ],
    "file": "Twenty Thousand Leagues Under the Seas [7Q2MZ4] (en).m4b"
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "Settings page payload: file values, effective runtime, and plugin groups.",
  "required": [
    "settings",
    "effective",
    "plugins",
    "host_cpu_cores_max"
  ],
  "properties": {
    "settings": {
      "type": "object",
      "description": "Values as written in config.toml (and env overlays), plus `output.*`\nfrom the `core.output` database document.",
      "additionalProperties": {
        "type": "string"
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "daemon.auth.enabled": "true",
        "daemon.listen": "127.0.0.1:8787,[::1]:8787",
        "library.auto_acquire": "false"
      }
    },
    "effective": {
      "type": "object",
      "description": "Runtime-effective values after the last successful reload (auth, plugins).",
      "additionalProperties": {
        "type": "string"
      },
      "propertyNames": {
        "type": "string"
      },
      "example": {
        "daemon.auth.enabled": "true",
        "daemon.listen": "127.0.0.1:8787,[::1]:8787",
        "library.auto_acquire": "false"
      }
    },
    "plugins": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Settings UI group for one discovered or loaded plugin.",
        "required": [
          "id",
          "family",
          "settings"
        ],
        "properties": {
          "id": {
            "type": "string",
            "description": "Plugin id (`audible`, `sqlite`, and similar).",
            "example": "libro"
          },
          "family": {
            "type": "string",
            "description": "Handler family wire label (`source`, `integration`, `output`, `database`).",
            "example": "source"
          },
          "plugin_key": {
            "type": [
              "string",
              "null"
            ],
            "description": "Provenance-qualified PluginKey when this row came from a discovered install.",
            "example": "platform:bookclerk/bookclerk-plugin-source-libro#libro"
          },
          "provenance": {
            "type": [
              "string",
              "null"
            ],
            "description": "Host-evaluated provenance (`platform_bundled`, `verified_staged`, `installed`, …).",
            "example": "platform_bundled"
          },
          "logo": {
            "type": [
              "string",
              "null"
            ],
            "description": "Same-origin logo for Settings list rows: the plugin's embedded logo,\nor a 128 px copy of the remote logo its manifest names.",
            "example": "/api/images/aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS9zMi9mYXZpY29ucz9kb21haW49bGlicm8uZm0mc3o9MTI4.N14rqh66Bok9-eCqJKBNoQ"
          },
          "description": {
            "type": [
              "string",
              "null"
            ],
            "description": "What the plugin is for, as its installed manifest says; absent when\nthe manifest has no description or the plugin is not on this node.",
            "example": "Buys and downloads audiobooks from your Libro.fm account."
          },
          "name": {
            "type": [
              "string",
              "null"
            ],
            "description": "The plugin's own name, as its installed manifest says; absent when\nthe manifest names none or the plugin is not on this node.",
            "example": "Libro.fm"
          },
          "version": {
            "type": [
              "string",
              "null"
            ],
            "description": "The installed version; absent when the plugin is not on this node.",
            "example": "0.2.0"
          },
          "entrypoints": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "What the plugin provides, as the wire names of its entrypoints\n(`storefront`, `metadata`, `notifier`, and similar). Left out when the\nplugin is not on this node.",
            "example": [
              "storefront"
            ]
          },
          "settings": {
            "type": "array",
            "items": {
              "type": "object",
              "description": "One editable setting shown in the Settings UI.",
              "required": [
                "key",
                "label",
                "value",
                "value_type"
              ],
              "properties": {
                "key": {
                  "type": "string",
                  "description": "Dotted `config.toml` key for this option.",
                  "example": "container"
                },
                "label": {
                  "type": "string",
                  "description": "Operator-facing field caption.",
                  "example": "Container"
                },
                "value": {
                  "type": "string",
                  "description": "Current string form of the setting.",
                  "example": "m4b"
                },
                "value_type": {
                  "type": "string",
                  "description": "UI widget hint (`boolean`, `string`, `number`, `secret`, or\n`table`).",
                  "example": "string"
                },
                "choices": {
                  "type": [
                    "array",
                    "null"
                  ],
                  "items": {
                    "type": "object",
                    "description": "One selectable value for a Settings dropdown.",
                    "required": [
                      "value",
                      "label"
                    ],
                    "properties": {
                      "value": {
                        "type": "string",
                        "description": "Stored config value; empty string means use the plugin default.",
                        "example": "m4b"
                      },
                      "label": {
                        "type": "string",
                        "description": "Operator-facing choice caption.",
                        "example": "M4B"
                      }
                    }
                  },
                  "description": "Optional dropdown values; omitted for free-form fields."
                },
                "secret": {
                  "type": "boolean",
                  "description": "True for a `secret` setting: `value` is never the stored value.",
                  "example": false
                },
                "secret_set": {
                  "type": [
                    "boolean",
                    "null"
                  ],
                  "description": "For a secret setting, whether the instance document names a sealed value.",
                  "example": true
                },
                "columns": {
                  "type": [
                    "array",
                    "null"
                  ],
                  "items": {
                    "type": "object",
                    "description": "One column of a `table` setting in the Settings UI.",
                    "required": [
                      "key",
                      "label",
                      "value_type"
                    ],
                    "properties": {
                      "key": {
                        "type": "string",
                        "description": "Record field the column fills in each row.",
                        "example": "prefix"
                      },
                      "label": {
                        "type": "string",
                        "description": "Column heading.",
                        "example": "Storage key prefix"
                      },
                      "value_type": {
                        "type": "string",
                        "description": "UI widget hint (`boolean`, `string`, or `number`).",
                        "example": "string"
                      },
                      "choices": {
                        "type": [
                          "array",
                          "null"
                        ],
                        "items": {
                          "type": "object",
                          "description": "One selectable value for a Settings dropdown.",
                          "required": [
                            "value",
                            "label"
                          ],
                          "properties": {
                            "value": {
                              "type": "string",
                              "description": "Stored config value; empty string means use the plugin default.",
                              "example": "m4b"
                            },
                            "label": {
                              "type": "string",
                              "description": "Operator-facing choice caption.",
                              "example": "M4B"
                            }
                          }
                        },
                        "description": "Dropdown values of an `enum` column; omitted otherwise."
                      },
                      "default": {
                        "type": [
                          "string",
                          "null"
                        ],
                        "description": "String form of the value a new row starts with; omitted when there\nis no default.",
                        "example": ""
                      },
                      "required": {
                        "type": "boolean",
                        "description": "True when every row must have a value in this column.",
                        "example": true
                      }
                    }
                  },
                  "description": "Columns of a `table` setting, in display order; omitted for other\nkinds. `value` is then the rows as JSON text."
                }
              }
            },
            "description": "Editable options for this plugin, including `.enabled`."
          },
          "plugin_instance_id": {
            "type": [
              "string",
              "null"
            ],
            "description": "Plugin instance this group edits; absent for a bootstrap database adapter.",
            "example": "3f9c2b7e-1d4a-4c8e-9b2f-6a7d8e9f0a1b"
          },
          "display_name": {
            "type": [
              "string",
              "null"
            ],
            "description": "Operator-facing instance name, when the operator set one.",
            "example": "Libro.fm (household)"
          },
          "is_default": {
            "type": "boolean",
            "description": "True when a bare plugin key or alias routes to this instance.",
            "example": true
          },
          "config_revision": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Instance document revision for compare-and-swap writes.",
            "example": 4
          },
          "deployment": {
            "oneOf": [
              {
                "type": "object",
                "description": "This node's deployment of the instance, when one exists.",
                "required": [
                  "deployment_id",
                  "node_id",
                  "desired",
                  "revision"
                ],
                "properties": {
                  "deployment_id": {
                    "type": "string",
                    "description": "Deployment row id.",
                    "example": "8c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
                  },
                  "node_id": {
                    "type": "string",
                    "description": "Node the row targets.",
                    "example": "node-7f3a9c"
                  },
                  "desired": {
                    "type": "string",
                    "description": "What the row asks the node to do: `present` / `absent` from an\noperator, `placed` / `unplaced` from the scheduler.",
                    "enum": [
                      "present",
                      "absent",
                      "placed",
                      "unplaced"
                    ]
                  },
                  "revision": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Compare-and-swap revision of the desired row.",
                    "example": 3
                  },
                  "status": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Latest observation status from that node, when it reported one.",
                    "example": "healthy"
                  },
                  "detail": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Observation detail (error text, redacted).",
                    "example": ""
                  },
                  "applied_config_revision": {
                    "type": [
                      "integer",
                      "null"
                    ],
                    "format": "int64",
                    "description": "Document revision the running guest applied.",
                    "example": 5
                  },
                  "observed_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time of the observation.",
                    "example": "2026-10-28T19:07:00Z"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "placement": {
            "oneOf": [
              {
                "type": "object",
                "description": "Scheduler placement; absent when the instance is hand-managed (the\nEnabled switch applies only then).",
                "required": [
                  "replicas",
                  "constraints",
                  "revision",
                  "placed",
                  "detail",
                  "scheduled_at",
                  "updated_at"
                ],
                "properties": {
                  "replicas": {
                    "oneOf": [
                      {
                        "type": "integer",
                        "minimum": 0
                      },
                      {
                        "type": "string",
                        "enum": [
                          "all"
                        ]
                      }
                    ],
                    "description": "A replica count (0 stops every replica) or `\"all\"`."
                  },
                  "constraints": {
                    "type": "array",
                    "items": {
                      "type": "string"
                    },
                    "description": "Label constraints every chosen node must satisfy.",
                    "example": [
                      "target=linux-x64-gnu",
                      "!drain"
                    ]
                  },
                  "revision": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Compare-and-swap revision of the intent.",
                    "example": 2
                  },
                  "placed": {
                    "type": "integer",
                    "format": "int32",
                    "description": "Replicas the last scheduler pass placed.",
                    "example": 1,
                    "minimum": 0
                  },
                  "detail": {
                    "type": "string",
                    "description": "Why fewer than requested are placed; empty when satisfied.",
                    "example": ""
                  },
                  "scheduled_at": {
                    "type": "string",
                    "description": "RFC 3339 time the scheduler last changed the status.",
                    "example": "2026-10-28T19:07:00Z"
                  },
                  "updated_at": {
                    "type": "string",
                    "description": "RFC 3339 time of the last intent write.",
                    "example": "2026-10-28T19:05:00Z"
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "storage_sync": {
            "oneOf": [
              {
                "type": "object",
                "description": "How outside changes at this destination are followed; absent for\nother plugins and before a destination's first sync pass.",
                "required": [
                  "feed_state",
                  "listing_in_progress",
                  "objects"
                ],
                "properties": {
                  "feed_state": {
                    "type": "string",
                    "description": "The change feed's state: `off` (no feed; listings alone), `healthy`,\n`gap` (the feed may have missed changes; a listing runs at once) or\n`failing` (reading the feed failed; listings cover it).",
                    "enum": [
                      "off",
                      "healthy",
                      "gap",
                      "failing"
                    ]
                  },
                  "feed_error": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "The last feed failure.",
                    "example": "the notification queue refused the request: access denied"
                  },
                  "feed_checked_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the feed was last read.",
                    "example": "2026-11-20T21:00:00Z"
                  },
                  "listed_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the last listing finished.",
                    "example": "2026-11-20T18:00:00Z"
                  },
                  "next_listing_at": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "RFC 3339 time the next scheduled listing is due.",
                    "example": "2026-11-21T00:00:00Z"
                  },
                  "listing_in_progress": {
                    "type": "boolean",
                    "description": "True while a listing is in progress (it continues on the next\npass).",
                    "example": false
                  },
                  "listing_error": {
                    "type": [
                      "string",
                      "null"
                    ],
                    "description": "Why the last listing failed or its removals were held back.",
                    "example": "the listing missed 412 of 1832 known files; removals were not applied"
                  },
                  "objects": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Files the destination held after the last listing or feed page.",
                    "example": 1832,
                    "minimum": 0
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "models": {
            "oneOf": [
              {
                "type": "object",
                "description": "The models a model plugin offers and where each stands on this\nnode; absent for other plugins and while the plugin is not deployed\nhere.",
                "required": [
                  "setting",
                  "chosen",
                  "memory_ceiling_bytes",
                  "models"
                ],
                "properties": {
                  "setting": {
                    "type": "string",
                    "description": "Key of the instance setting that chooses the model.",
                    "example": "model"
                  },
                  "chosen": {
                    "type": "string",
                    "description": "The model the setting names now (the package's default when it\nnames none).",
                    "example": "bekko-a8m"
                  },
                  "memory_ceiling_bytes": {
                    "type": "integer",
                    "format": "int64",
                    "description": "Memory the plugin may use on this node, in bytes.",
                    "example": 536870912,
                    "minimum": 0
                  },
                  "models": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "One model a model plugin offers.",
                      "required": [
                        "id",
                        "label",
                        "summary",
                        "download_bytes",
                        "memory_bytes",
                        "fits",
                        "state"
                      ],
                      "properties": {
                        "id": {
                          "type": "string",
                          "description": "The model id: the value the choosing setting takes.",
                          "example": "bekko-a8m"
                        },
                        "label": {
                          "type": "string",
                          "description": "Name shown in the picker.",
                          "example": "Bekko (fast)"
                        },
                        "summary": {
                          "type": "string",
                          "description": "One sentence on what the model is good for.",
                          "example": "Small and quick; good results in the seven supported languages."
                        },
                        "download_bytes": {
                          "type": "integer",
                          "format": "int64",
                          "description": "Bytes downloaded and kept on disk.",
                          "example": 140609206,
                          "minimum": 0
                        },
                        "memory_bytes": {
                          "type": "integer",
                          "format": "int64",
                          "description": "Memory the plugin needs while the model is loaded, in bytes.",
                          "example": 230686720,
                          "minimum": 0
                        },
                        "fits": {
                          "type": "boolean",
                          "description": "False when the model needs more memory than the plugin may use on\nthis node; the picker does not offer it.",
                          "example": true
                        },
                        "state": {
                          "type": "string",
                          "description": "Where the model stands on this node.",
                          "enum": [
                            "not_installed",
                            "checking",
                            "downloading",
                            "waiting",
                            "downloads_off",
                            "installed"
                          ]
                        },
                        "received_bytes": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "Bytes on disk so far, while `state` is `downloading`.",
                          "example": 52428800,
                          "minimum": 0
                        },
                        "detail": {
                          "type": [
                            "string",
                            "null"
                          ],
                          "description": "Why the last download failed, while `state` is `waiting`.",
                          "example": "the registry answered 503"
                        }
                      }
                    },
                    "description": "Every offered model, ascending by id."
                  }
                }
              },
              {
                "type": "null"
              }
            ]
          },
          "deliverability_check": {
            "type": "boolean",
            "description": "True when the plugin is a notifier with a deliverability check\n(`[notifier].deliverability_check`), so the instance's settings offer\n`POST /api/notifications/notifiers/{id}/deliverability`.",
            "example": true
          },
          "present_on": {
            "type": "array",
            "items": {
              "type": "string"
            },
            "description": "Nodes whose deployment of the instance is `present`.",
            "example": [
              "6d1f2e3a-4b5c-4d6e-8f7a-9b0c1d2e3f4a"
            ]
          }
        }
      },
      "description": "Per-plugin setting groups rendered by the Settings UI."
    },
    "host_cpu_cores_max": {
      "type": "number",
      "format": "double",
      "description": "Host max jail CPU in cores (2 d.p.; equals logical CPU count).",
      "example": 8.0
    },
    "jail_cpu_cores": {
      "type": [
        "number",
        "null"
      ],
      "format": "double",
      "description": "Optional global per-jail CPU ceiling in cores (from `[plugins.jail]`).",
      "example": 2.0
    },
    "output_revision": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int64",
      "description": "Revision of the `core.output` document the `output.*` values in\n`settings` were read from; send it back as `expected_output_revision`.\n`effective[\"output.revision\"]` is the revision this host has applied,\nwhich lags the document until the host's next wakeup.",
      "example": 7
    },
    "output_example": {
      "oneOf": [
        {
          "type": "object",
          "description": "Where a sample book would be saved under the `output.*` values in\n`settings`; absent when `core.output` could not be read.",
          "required": [
            "folders",
            "file"
          ],
          "properties": {
            "folders": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "The folders, outermost first. Empty when the naming writes none.",
              "example": [
                "Jules Verne",
                "Extraordinary Voyages",
                "6 - Twenty Thousand Leagues Under the Seas"
              ]
            },
            "file": {
              "type": "string",
              "description": "The audio file's name; the first chapter's for a file per chapter.",
              "example": "Twenty Thousand Leagues Under the Seas [7Q2MZ4] (en).m4b"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    }
  }
}
```

Status `400`: A key is unknown or a value is invalid. As `text/plain`, when the body is not syntactically valid JSON.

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

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `409`: A stale or concurrent output update returns `revision_conflict` with the `current_revision` to retry. An update that would change the live database returns `migration_requires_exclusivity`. An eligible plugin enable that needs approval returns `consent_required`. An ambiguous plugin selection also returns a conflict.

```json
{
  "error": "conflict",
  "message": "Conflict",
  "status": 409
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
Failed to deserialize the JSON body into the target type: missing field `settings` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The settings could not be written, or the daemon could not apply them. A refused reload returns `settings_reload_failed` and puts the previous `config.toml` back unless it changed meanwhile.

```json
{
  "error": "internal_error",
  "message": "Something went wrong on the Bookclerk daemon.",
  "status": 500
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

## `GET /api/diagnostics/reports`

Lists the diagnostics reports this install sent, newest first, with
the IDs the collector gave them.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Responses

- `200` — The install's sent reports, newest first. Body: [`DiagnosticsReportsResponse`](schemas.md#diagnosticsreportsresponse) (`application/json`)
  - `reports` *array of [`DiagnosticsReportView`](schemas.md#diagnosticsreportview)*, **required** — Sent reports, newest first (the last 200 are kept).
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/diagnostics/reports' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/diagnostics/reports' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/diagnostics/reports",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/diagnostics/reports", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/diagnostics/reports")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The install's sent reports, newest first.

```json
{
  "reports": [
    {
      "report_id": "0e9ced79-df3c-4dae-872b-2e5772b06e69",
      "trigger": "error_burst",
      "version": "0.4.0",
      "sent_at_unix_ms": 1763520000000,
      "access_code": "K7QM-3XRD-PW9T-H2CF",
      "deleted_at_unix_ms": null
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Body of `GET /api/diagnostics/reports`.",
  "required": [
    "reports"
  ],
  "properties": {
    "reports": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One diagnostics report this install sent.",
        "required": [
          "report_id",
          "trigger",
          "version",
          "sent_at_unix_ms"
        ],
        "properties": {
          "report_id": {
            "type": "string",
            "description": "The collector's ID for the report (a UUID). The GitHub issue filed\nfor it mentions this ID; search the issues for it or give it to a\nmaintainer.",
            "example": "0e9ced79-df3c-4dae-872b-2e5772b06e69"
          },
          "trigger": {
            "type": "string",
            "description": "Why it was sent: `crash`, `error_burst`, `slow_burst`, `job_failed`,\n`cli_error`, `cli_manual`, ….",
            "example": "error_burst"
          },
          "version": {
            "type": "string",
            "description": "The Bookclerk version that sent it.",
            "example": "0.4.0"
          },
          "sent_at_unix_ms": {
            "type": "integer",
            "format": "int64",
            "description": "When the collector accepted it, Unix milliseconds.",
            "example": 1763520000000,
            "minimum": 0
          },
          "access_code": {
            "type": [
              "string",
              "null"
            ],
            "description": "The code that reads the report back or deletes it, in groups of\nfour, or null when the collector issued none. With the ID it also\nopens the collector's public lookup page.",
            "example": "K7QM-3XRD-PW9T-H2CF"
          },
          "deleted_at_unix_ms": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "When this install deleted the collector's stored copy, Unix\nmilliseconds, or null while it is stored.",
            "example": null,
            "minimum": 0
          }
        }
      },
      "description": "Sent reports, newest first (the last 200 are kept)."
    }
  }
}
```

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route.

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

## `GET /api/diagnostics/reports/{id}`

Reads a sent report back from the collector with its access code: the
stored report (redacted, as sent), the GitHub issues tracking it and the
fix, if one is recorded.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Parameters

- `id` (path) *string*, **required** — The report's ID, from `GET /api/diagnostics/reports`.

### Responses

- `200` — The report as the collector holds it. Body: [`DiagnosticsReportLookup`](schemas.md#diagnosticsreportlookup) (`application/json`)
  - `report_id` *string*, **required** — The report's ID.
  - `received_at_unix_ms` *integer (int64)*, **required** — When the collector received it, Unix milliseconds. At least 0.
  - `deleted_at_unix_ms` *integer (int64) or null* — When its stored copy was deleted, Unix milliseconds, or null. At least 0.
  - `report` *[`StoredReportView`](schemas.md#storedreportview) or null* — The stored report, or null once deleted.
  - `issues` *array of [`ReportIssueView`](schemas.md#reportissueview)*, **required** — Issues tracking it, the tracking issue first.
  - `fix` *[`ReportFixView`](schemas.md#reportfixview) or null* — The tracking issue's fix, or null.
- `400` — The ID is not a version-4 UUID (`invalid_report_id`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `404` — This install has not sent that report (`report_unknown`), has no code for it (`no_access_code`), or the collector no longer has it (`report_not_found`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `429` — Too many lookups of this report lately; try again in a minute (`rate_limited`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `502` — The collector could not be reached or answered badly (`collector_error`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `503` — No collector is configured, or it offers no lookups (`lookup_unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/diagnostics/reports/<id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/diagnostics/reports/<id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/diagnostics/reports/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/diagnostics/reports/<id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/diagnostics/reports/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The report as the collector holds it.

```json
{
  "report_id": "3f2a9c4e-7b1d-4e8a-9c0f-1a2b3c4d5e6f",
  "received_at_unix_ms": 1763520000000,
  "deleted_at_unix_ms": null,
  "report": {
    "version": "0.9.0",
    "trigger": "error_burst",
    "os": "linux",
    "arch": "x86_64",
    "distro": "debian",
    "events": [
      {
        "ts_unix_ms": 1763519999000,
        "level": "ERROR",
        "target": "bookclerk_library::scan",
        "message": "scan failed",
        "fields": []
      }
    ]
  },
  "issues": [
    {
      "number": 1204,
      "title": "Scan fails with timeout",
      "state": "open",
      "url": "https://github.com/bookclerk/bookclerk/issues/1204"
    }
  ],
  "fix": {
    "pr_number": 1210,
    "pr_url": "https://github.com/bookclerk/bookclerk/pull/1210",
    "fixed_in": "0.9.1"
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "Body of `GET /api/diagnostics/reports/{id}`: the report as the collector\nholds it, and what became of it.",
  "required": [
    "report_id",
    "received_at_unix_ms",
    "issues"
  ],
  "properties": {
    "report_id": {
      "type": "string",
      "description": "The report's ID.",
      "example": "3f2a9c4e-7b1d-4e8a-9c0f-1a2b3c4d5e6f"
    },
    "received_at_unix_ms": {
      "type": "integer",
      "format": "int64",
      "description": "When the collector received it, Unix milliseconds.",
      "example": 1763520000000,
      "minimum": 0
    },
    "deleted_at_unix_ms": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int64",
      "description": "When its stored copy was deleted, Unix milliseconds, or null.",
      "example": null,
      "minimum": 0
    },
    "report": {
      "oneOf": [
        {
          "type": "object",
          "description": "The stored report, or null once deleted.",
          "required": [
            "version",
            "trigger",
            "os",
            "arch",
            "distro",
            "events"
          ],
          "properties": {
            "version": {
              "type": "string",
              "description": "The Bookclerk version that sent it.",
              "example": "0.9.0"
            },
            "trigger": {
              "type": "string",
              "description": "Why it was sent.",
              "example": "error_burst"
            },
            "os": {
              "type": "string",
              "description": "The sender's operating system.",
              "example": "linux"
            },
            "arch": {
              "type": "string",
              "description": "The sender's CPU architecture.",
              "example": "x86_64"
            },
            "distro": {
              "type": "string",
              "description": "The sender's Linux distribution, or empty.",
              "example": "debian"
            },
            "events": {
              "type": "array",
              "items": {
                "type": "object",
                "description": "One logged event in a stored report.",
                "required": [
                  "ts_unix_ms",
                  "level",
                  "target",
                  "message",
                  "fields"
                ],
                "properties": {
                  "ts_unix_ms": {
                    "type": "integer",
                    "format": "int64",
                    "description": "When it happened, Unix milliseconds, or `0` when the report had none.",
                    "example": 1763519999000,
                    "minimum": 0
                  },
                  "level": {
                    "type": "string",
                    "description": "Its severity.",
                    "enum": [
                      "ERROR",
                      "WARN",
                      "INFO",
                      "DEBUG",
                      "TRACE"
                    ]
                  },
                  "target": {
                    "type": "string",
                    "description": "Where it was logged (the tracing target).",
                    "example": "bookclerk_library::scan"
                  },
                  "message": {
                    "type": "string",
                    "description": "The message, redacted before the report was sent.",
                    "example": "scan failed"
                  },
                  "fields": {
                    "type": "array",
                    "items": {
                      "type": "object",
                      "description": "One field recorded with an event.",
                      "required": [
                        "name",
                        "value"
                      ],
                      "properties": {
                        "name": {
                          "type": "string",
                          "description": "The field's name.",
                          "example": "attempt"
                        },
                        "value": {
                          "type": "string",
                          "description": "Its value, redacted before the report was sent.",
                          "example": "2"
                        }
                      }
                    },
                    "description": "Fields recorded with it."
                  }
                }
              },
              "description": "Its events, oldest first."
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "issues": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A GitHub issue tracking the report.",
        "required": [
          "number",
          "title",
          "state",
          "url"
        ],
        "properties": {
          "number": {
            "type": "integer",
            "format": "int64",
            "description": "The issue number.",
            "example": 1204,
            "minimum": 0
          },
          "title": {
            "type": "string",
            "description": "Its title.",
            "example": "Scan fails with timeout"
          },
          "state": {
            "type": "string",
            "description": "Whether it is open.",
            "enum": [
              "open",
              "closed"
            ]
          },
          "url": {
            "type": "string",
            "description": "Its page (always `https://`).",
            "example": "https://github.com/bookclerk/bookclerk/issues/1204"
          }
        }
      },
      "description": "Issues tracking it, the tracking issue first."
    },
    "fix": {
      "oneOf": [
        {
          "type": "object",
          "description": "The tracking issue's fix, or null.",
          "properties": {
            "pr_number": {
              "type": [
                "integer",
                "null"
              ],
              "format": "int64",
              "description": "The pull request that fixed it, when known.",
              "example": 1210,
              "minimum": 0
            },
            "pr_url": {
              "type": [
                "string",
                "null"
              ],
              "description": "That pull request's page (`https://`), when known.",
              "example": "https://github.com/bookclerk/bookclerk/pull/1210"
            },
            "fixed_in": {
              "type": [
                "string",
                "null"
              ],
              "description": "The first release with the fix, when one has shipped.",
              "example": "0.9.1"
            }
          }
        },
        {
          "type": "null"
        }
      ]
    }
  }
}
```

Status `400`: The ID is not a version-4 UUID (`invalid_report_id`).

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

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route.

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

Status `404`: This install has not sent that report (`report_unknown`), has no code for it (`no_access_code`), or the collector no longer has it (`report_not_found`).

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

Status `429`: Too many lookups of this report lately; try again in a minute (`rate_limited`).

```json
{
  "error": "too_many_requests",
  "message": "Too many requests. Try again shortly.",
  "status": 429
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

Status `502`: The collector could not be reached or answered badly (`collector_error`).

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

Status `503`: No collector is configured, or it offers no lookups (`lookup_unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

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

## `DELETE /api/diagnostics/reports/{id}`

Deletes the collector's stored copy of a sent report. The collector keeps
its one-line index entry and issue links, so the report still counts;
the install's history notes the deletion.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Parameters

- `id` (path) *string*, **required** — The report's ID, from `GET /api/diagnostics/reports`.

### Responses

- `200` — The stored copy is gone (deleting again answers the same). Body: [`DiagnosticsReportDeleted`](schemas.md#diagnosticsreportdeleted) (`application/json`)
  - `report_id` *string*, **required** — The report's ID.
  - `deleted_at_unix_ms` *integer (int64)*, **required** — When its stored copy was deleted, Unix milliseconds. At least 0.
- `400` — The ID is not a version-4 UUID (`invalid_report_id`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `404` — This install has not sent that report (`report_unknown`), has no code for it (`no_access_code`), or the collector no longer has it (`report_not_found`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `429` — Too many attempts for this report lately; try again in a minute (`rate_limited`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `502` — The collector could not be reached, answered badly or could not delete the copy (`collector_error`). Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `503` — No collector is configured, or it offers no lookups (`lookup_unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/diagnostics/reports/<id>' \
    -X DELETE \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/diagnostics/reports/<id>' `
    -Method Delete `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.delete(
    "http://127.0.0.1:8787/api/diagnostics/reports/<id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/diagnostics/reports/<id>", {
  method: "DELETE",
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .delete("http://127.0.0.1:8787/api/diagnostics/reports/<id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The stored copy is gone (deleting again answers the same).

```json
{
  "report_id": "3f2a9c4e-7b1d-4e8a-9c0f-1a2b3c4d5e6f",
  "deleted_at_unix_ms": 1763600000000
}
```

Schema:

```json
{
  "type": "object",
  "description": "Body of `DELETE /api/diagnostics/reports/{id}`.",
  "required": [
    "report_id",
    "deleted_at_unix_ms"
  ],
  "properties": {
    "report_id": {
      "type": "string",
      "description": "The report's ID.",
      "example": "3f2a9c4e-7b1d-4e8a-9c0f-1a2b3c4d5e6f"
    },
    "deleted_at_unix_ms": {
      "type": "integer",
      "format": "int64",
      "description": "When its stored copy was deleted, Unix milliseconds.",
      "example": 1763600000000,
      "minimum": 0
    }
  }
}
```

Status `400`: The ID is not a version-4 UUID (`invalid_report_id`).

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

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `404`: This install has not sent that report (`report_unknown`), has no code for it (`no_access_code`), or the collector no longer has it (`report_not_found`).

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

Status `429`: Too many attempts for this report lately; try again in a minute (`rate_limited`).

```json
{
  "error": "too_many_requests",
  "message": "Too many requests. Try again shortly.",
  "status": 429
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

Status `502`: The collector could not be reached, answered badly or could not delete the copy (`collector_error`).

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

Status `503`: No collector is configured, or it offers no lookups (`lookup_unavailable`). When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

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

## `POST /api/database/migrate`

Previews the source row counts for a backend migration.

**Access:** The operator (token or session) only.

**Credentials:** `operatorToken` or `operatorSession`

### Request body

`application/json`: [`DatabaseMigrateRequest`](schemas.md#databasemigraterequest)

- `from` *string or null* — Source database adapter id. Defaults to the active `[database].plugin`.
- `to` *string*, **required** — Destination adapter id to resolve. The preview does not open or validate its database.
- `dry_run` *boolean* — Set to true to count source rows. A false or omitted value returns HTTP 409.
- `force` *boolean* — Legacy input. The preview ignores this flag.
- `apply` *boolean* — Legacy input. The preview ignores this flag and keeps the active database.

### Responses

- `200` — The preview counted source rows and resolved the destination adapter id. It did not open or validate the destination database. Body: [`ActionResponse`](schemas.md#actionresponse) (`application/json`)
  - `ok` *boolean*, **required** — True when the action was accepted or completed.
  - `message` *string*, **required** — Operator-facing status text.
  - `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
  - `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).
- `400` — The preview did not count the source. `error` is `invalid_adapter` (fix `from` or `to`), `source_missing` (the source database does not exist), or `source_unreadable` (it exists but cannot be opened read-only); `message` says what to change. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `409` — The adapters cannot exclude every writer through cutover. Body: [`ErrorDetail`](schemas.md#errordetail) (`application/json`)
  - `error` *string*, **required** — Stable machine slug clients branch on.
  - `detail` *string*, **required** — What went wrong, for the person reading the answer.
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
$ curl 'http://127.0.0.1:8787/api/database/migrate' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"to": "postgres"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/database/migrate' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"to": "postgres"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/database/migrate",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"to": "postgres"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/database/migrate", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"to": "postgres"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/database/migrate")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"to": "postgres"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The preview counted source rows and resolved the destination adapter id. It did not open or validate the destination database.

```json
{
  "job_id": "",
  "message": "Counted 1284 source rows in `sqlite`. The preview did not open or validate the destination database for `postgres`.",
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

Status `400`: The preview did not count the source. `error` is `invalid_adapter` (fix `from` or `to`), `source_missing` (the source database does not exist), or `source_unreadable` (it exists but cannot be opened read-only); `message` says what to change. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "source_missing",
  "message": "The `sqlite` source database does not exist. Check the source path or connection settings; the preview never creates a source.",
  "status": 400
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

Status `401`: The caller is not signed in, or the credential is wrong.

```json
{
  "error": "unauthorized",
  "message": "Operator authentication is required. Sign in with your operator token.",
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

Status `403`: The caller's role does not allow this route. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `409`: The adapters cannot exclude every writer through cutover.

```json
{
  "detail": "database migration requires exclusive access to every writer through copy, verification and cutover; the configured adapters cannot establish that guarantee",
  "error": "migration_requires_exclusivity"
}
```

Schema:

```json
{
  "type": "object",
  "description": "JSON error body with a machine slug and a longer explanation (`detail`).",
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
Failed to deserialize the JSON body into the target type: missing field `to` at line 1 column 2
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

## `GET /api/preferences`

Loads preferences for the caller with a 3s timeout, creating defaults when missing.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The caller's preferences. Body: [`PreferencesResponse`](schemas.md#preferencesresponse) (`application/json`)
  - `default_view` *string*, **required** — Landing view id (`library`, `discover`, …) after normalization.
  - `disabled_shelves` *array of string*, **required** — Lowercased Discover shelf ids the user has hidden.
  - `discover_sort` *string*, **required** — Discover sort key (`relevance`, `popularity`, …).
  - `discover_sort_dir` *string*, **required** — Discover sort direction (`asc` or `desc`).
  - `discover_language` *string or null* — Language of catalog search and the Discover shelves (`en`), or `__all__` for every language. `null` = the browser's language in search, and the languages the caller listens in on the shelves (English when none is known).
  - `discover_excluded_sources` *array of string*, **required** — Lowercased store ids hidden from Discover results.
  - `theme` *string*, **required** — Appearance preference (`system`, `light`, or `dark`).
  - `taste_chart` *[`TasteChart`](schemas.md#tastechart)*, **required** — The chart My Taste draws the taste as.
  - `library_layout` *[`LibraryLayout`](schemas.md#librarylayout)*, **required** — How the Library shows its titles.
  - `store_search_layout` *[`StoreSearchLayout`](schemas.md#storesearchlayout)*, **required** — How store search shows its results.
  - `discover_layout` *[`DiscoverLayout`](schemas.md#discoverlayout)*, **required** — How Discover shows its shelves.
  - `show_taste_match` *boolean*, **required** — Whether the web app shows how well books match the caller's taste. `taste_match` is sent either way.
- `401` — No signed-in caller. Body: string (`text/plain`)
- `403` — A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `500` — The request could not be read or written. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The preferences row did not load in time. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/preferences' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/preferences' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/preferences",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/preferences", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/preferences")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's preferences.

```json
{
  "default_view": "library",
  "disabled_shelves": [
    "feed",
    "from_store"
  ],
  "discover_sort": "relevance",
  "discover_sort_dir": "desc",
  "discover_language": "en",
  "discover_excluded_sources": [
    "chirp"
  ],
  "theme": "system",
  "taste_chart": "treemap",
  "library_layout": "shelves",
  "store_search_layout": "covers",
  "discover_layout": "spotlight",
  "show_taste_match": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "Normalized Discover/library preferences for the authenticated subject.",
  "required": [
    "default_view",
    "disabled_shelves",
    "discover_sort",
    "discover_sort_dir",
    "discover_excluded_sources",
    "theme",
    "taste_chart",
    "library_layout",
    "store_search_layout",
    "discover_layout",
    "show_taste_match"
  ],
  "properties": {
    "default_view": {
      "type": "string",
      "description": "Landing view id (`library`, `discover`, …) after normalization.",
      "example": "library"
    },
    "disabled_shelves": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Lowercased Discover shelf ids the user has hidden.",
      "example": [
        "feed",
        "from_store"
      ]
    },
    "discover_sort": {
      "type": "string",
      "description": "Discover sort key (`relevance`, `popularity`, …).",
      "example": "relevance"
    },
    "discover_sort_dir": {
      "type": "string",
      "description": "Discover sort direction (`asc` or `desc`).",
      "example": "desc"
    },
    "discover_language": {
      "type": [
        "string",
        "null"
      ],
      "description": "Language of catalog search and the Discover shelves (`en`), or\n`__all__` for every language. `null` = the browser's language in\nsearch, and the languages the caller listens in on the shelves\n(English when none is known).",
      "example": "en"
    },
    "discover_excluded_sources": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Lowercased store ids hidden from Discover results.",
      "example": [
        "chirp"
      ]
    },
    "theme": {
      "type": "string",
      "description": "Appearance preference (`system`, `light`, or `dark`).",
      "example": "system"
    },
    "taste_chart": {
      "type": "string",
      "description": "The chart My Taste draws the taste as.",
      "enum": [
        "treemap",
        "sunburst",
        "bubbles"
      ]
    },
    "library_layout": {
      "type": "string",
      "description": "How the Library shows its titles.",
      "enum": [
        "shelves",
        "covers",
        "list"
      ]
    },
    "store_search_layout": {
      "type": "string",
      "description": "How store search shows its results.",
      "enum": [
        "covers",
        "list",
        "prices"
      ]
    },
    "discover_layout": {
      "type": "string",
      "description": "How Discover shows its shelves.",
      "enum": [
        "spotlight",
        "shelves"
      ]
    },
    "show_taste_match": {
      "type": "boolean",
      "description": "Whether the web app shows how well books match the caller's taste.\n`taste_match` is sent either way.",
      "example": true
    }
  }
}
```

Status `401`: No signed-in caller.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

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

Status `500`: The request could not be read or written.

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

Status `504`: The preferences row did not load in time.

```text
preferences lookup timed out
```

Schema:

A `text/plain` body: a string.

## `PATCH /api/preferences`

Merges a preferences PATCH onto the caller’s stored row and writes it back.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`PatchPreferencesBody`](schemas.md#patchpreferencesbody)

- `default_view` *string or null* — Replacement landing view when set.
- `disabled_shelves` *array of string or null* — Replacement hidden-shelf list when set.
- `discover_sort` *string or null* — Replacement Discover sort key when set.
- `discover_sort_dir` *string or null* — Replacement Discover sort direction when set.
- `discover_language` *string or null* — Language of catalog search and the Discover shelves. Present with a value (a code, or `__all__` for every language) sets it; present as `null` clears it, so search uses the browser's and the shelves the languages the caller listens in (English when none is known); left out leaves it unchanged.
- `discover_excluded_sources` *array of string or null* — Replacement excluded-store list when set.
- `theme` *string or null* — Replacement appearance preference when set (`system`, `light`, `dark`).
- `taste_chart` *[`TasteChart`](schemas.md#tastechart) or null* — Replacement chart for My Taste when set.
- `library_layout` *[`LibraryLayout`](schemas.md#librarylayout) or null* — Replacement Library layout when set.
- `store_search_layout` *[`StoreSearchLayout`](schemas.md#storesearchlayout) or null* — Replacement store search layout when set.
- `discover_layout` *[`DiscoverLayout`](schemas.md#discoverlayout) or null* — Replacement Discover layout when set.
- `show_taste_match` *boolean or null* — Whether books show how well they match the caller's taste, when set.

### Responses

- `200` — The preferences after the change. Body: [`PreferencesResponse`](schemas.md#preferencesresponse) (`application/json`)
  - `default_view` *string*, **required** — Landing view id (`library`, `discover`, …) after normalization.
  - `disabled_shelves` *array of string*, **required** — Lowercased Discover shelf ids the user has hidden.
  - `discover_sort` *string*, **required** — Discover sort key (`relevance`, `popularity`, …).
  - `discover_sort_dir` *string*, **required** — Discover sort direction (`asc` or `desc`).
  - `discover_language` *string or null* — Language of catalog search and the Discover shelves (`en`), or `__all__` for every language. `null` = the browser's language in search, and the languages the caller listens in on the shelves (English when none is known).
  - `discover_excluded_sources` *array of string*, **required** — Lowercased store ids hidden from Discover results.
  - `theme` *string*, **required** — Appearance preference (`system`, `light`, or `dark`).
  - `taste_chart` *[`TasteChart`](schemas.md#tastechart)*, **required** — The chart My Taste draws the taste as.
  - `library_layout` *[`LibraryLayout`](schemas.md#librarylayout)*, **required** — How the Library shows its titles.
  - `store_search_layout` *[`StoreSearchLayout`](schemas.md#storesearchlayout)*, **required** — How store search shows its results.
  - `discover_layout` *[`DiscoverLayout`](schemas.md#discoverlayout)*, **required** — How Discover shows its shelves.
  - `show_taste_match` *boolean*, **required** — Whether the web app shows how well books match the caller's taste. `taste_match` is sent either way.
- `400` — The body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — No signed-in caller. Body: string (`text/plain`)
- `403` — A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the patch (a wrong type or an unknown shape). Body: string (`text/plain`)
- `500` — The request could not be read or written. Body: string (`text/plain`)
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The preferences row did not load or save in time. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/preferences' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/preferences' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/preferences",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/preferences", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/preferences")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The preferences after the change.

```json
{
  "default_view": "library",
  "disabled_shelves": [
    "feed",
    "from_store"
  ],
  "discover_sort": "relevance",
  "discover_sort_dir": "desc",
  "discover_language": "en",
  "discover_excluded_sources": [
    "chirp"
  ],
  "theme": "system",
  "taste_chart": "treemap",
  "library_layout": "shelves",
  "store_search_layout": "covers",
  "discover_layout": "spotlight",
  "show_taste_match": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "Normalized Discover/library preferences for the authenticated subject.",
  "required": [
    "default_view",
    "disabled_shelves",
    "discover_sort",
    "discover_sort_dir",
    "discover_excluded_sources",
    "theme",
    "taste_chart",
    "library_layout",
    "store_search_layout",
    "discover_layout",
    "show_taste_match"
  ],
  "properties": {
    "default_view": {
      "type": "string",
      "description": "Landing view id (`library`, `discover`, …) after normalization.",
      "example": "library"
    },
    "disabled_shelves": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Lowercased Discover shelf ids the user has hidden.",
      "example": [
        "feed",
        "from_store"
      ]
    },
    "discover_sort": {
      "type": "string",
      "description": "Discover sort key (`relevance`, `popularity`, …).",
      "example": "relevance"
    },
    "discover_sort_dir": {
      "type": "string",
      "description": "Discover sort direction (`asc` or `desc`).",
      "example": "desc"
    },
    "discover_language": {
      "type": [
        "string",
        "null"
      ],
      "description": "Language of catalog search and the Discover shelves (`en`), or\n`__all__` for every language. `null` = the browser's language in\nsearch, and the languages the caller listens in on the shelves\n(English when none is known).",
      "example": "en"
    },
    "discover_excluded_sources": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "Lowercased store ids hidden from Discover results.",
      "example": [
        "chirp"
      ]
    },
    "theme": {
      "type": "string",
      "description": "Appearance preference (`system`, `light`, or `dark`).",
      "example": "system"
    },
    "taste_chart": {
      "type": "string",
      "description": "The chart My Taste draws the taste as.",
      "enum": [
        "treemap",
        "sunburst",
        "bubbles"
      ]
    },
    "library_layout": {
      "type": "string",
      "description": "How the Library shows its titles.",
      "enum": [
        "shelves",
        "covers",
        "list"
      ]
    },
    "store_search_layout": {
      "type": "string",
      "description": "How store search shows its results.",
      "enum": [
        "covers",
        "list",
        "prices"
      ]
    },
    "discover_layout": {
      "type": "string",
      "description": "How Discover shows its shelves.",
      "enum": [
        "spotlight",
        "shelves"
      ]
    },
    "show_taste_match": {
      "type": "boolean",
      "description": "Whether the web app shows how well books match the caller's taste.\n`taste_match` is sent either way.",
      "example": true
    }
  }
}
```

Status `400`: The body is not syntactically valid JSON.

```text
Failed to parse the request body as JSON: expected value at line 1 column 10
```

Schema:

A `text/plain` body: a string.

Status `401`: No signed-in caller.

```text
Unauthorized
```

Schema:

A `text/plain` body: a string.

Status `403`: A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `422`: The JSON does not fit the patch (a wrong type or an unknown shape).

```text
Failed to deserialize the JSON body into the target type: theme: invalid type: integer `3`, expected a string at line 1 column 11
```

Schema:

A `text/plain` body: a string.

Status `500`: The request could not be read or written.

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

Status `504`: The preferences row did not load or save in time.

```text
preferences update timed out
```

Schema:

A `text/plain` body: a string.

## `GET /api/sharing`

Reads what patrons see of each other: the library's switches, and the
caller's own choices.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The library's switches and the caller's choices. Body: [`SharingJson`](schemas.md#sharingjson) (`application/json`)
  - `places` *[`SharedJson`](schemas.md#sharedjson)*, **required** — Each other's place in a book.
  - `reviews` *[`SharedJson`](schemas.md#sharedjson)*, **required** — The reviews they wrote.
  - `stats` *[`SharedJson`](schemas.md#sharedjson)*, **required** — Each other's listening on the Stats page.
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
$ curl 'http://127.0.0.1:8787/api/sharing' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/sharing' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/sharing",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/sharing", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/sharing")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The library's switches and the caller's choices.

```json
{
  "places": {
    "library": true,
    "me": true
  },
  "reviews": {
    "library": true,
    "me": true
  },
  "stats": {
    "library": true,
    "me": true
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "What patrons see of each other.",
  "required": [
    "places",
    "reviews",
    "stats"
  ],
  "properties": {
    "places": {
      "type": "object",
      "description": "Each other's place in a book.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
        }
      }
    },
    "reviews": {
      "type": "object",
      "description": "The reviews they wrote.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
        }
      }
    },
    "stats": {
      "type": "object",
      "description": "Each other's listening on the Stats page.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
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

## `PATCH /api/sharing/me`

Changes what the caller lets the other patrons see of them. Hiding is
mutual: with `places` false the others do not see where the caller is
in a book, and the caller does not see where they are; with `reviews`
false the same goes for written reviews; with `stats` false neither sees
the other's listening, and the caller's is left out of what the patrons
add up to. A choice left out keeps its value.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`PatchPatronSharing`](schemas.md#patchpatronsharing)

- `places` *boolean or null* — Whether places in a book are shown; left out or `null`, it keeps its value.
- `reviews` *boolean or null* — Whether written reviews are shown; left out or `null`, it keeps its value.
- `stats` *boolean or null* — Whether listening is shown on the Stats page; left out or `null`, it keeps its value.

### Responses

- `200` — The library's switches and the caller's choices after the change. Body: [`SharingJson`](schemas.md#sharingjson) (`application/json`)
  - `places` *[`SharedJson`](schemas.md#sharedjson)*, **required** — Each other's place in a book.
  - `reviews` *[`SharedJson`](schemas.md#sharedjson)*, **required** — The reviews they wrote.
  - `stats` *[`SharedJson`](schemas.md#sharedjson)*, **required** — Each other's listening on the Stats page.
- `400` — The body is not syntactically valid JSON. Body: string (`text/plain`)
- `401` — The session ended. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `500` — The choice could not be written. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/sharing/me' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/sharing/me' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/sharing/me",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/sharing/me", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/sharing/me")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The library's switches and the caller's choices after the change.

```json
{
  "places": {
    "library": true,
    "me": true
  },
  "reviews": {
    "library": true,
    "me": true
  },
  "stats": {
    "library": true,
    "me": true
  }
}
```

Schema:

```json
{
  "type": "object",
  "description": "What patrons see of each other.",
  "required": [
    "places",
    "reviews",
    "stats"
  ],
  "properties": {
    "places": {
      "type": "object",
      "description": "Each other's place in a book.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
        }
      }
    },
    "reviews": {
      "type": "object",
      "description": "The reviews they wrote.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
        }
      }
    },
    "stats": {
      "type": "object",
      "description": "Each other's listening on the Stats page.",
      "required": [
        "library"
      ],
      "properties": {
        "library": {
          "type": "boolean",
          "description": "Whether the library lets patrons see it of each other.",
          "example": true
        },
        "me": {
          "type": [
            "boolean",
            "null"
          ],
          "description": "Whether the caller shows theirs; null for an operator, who has\nnone.",
          "example": true
        }
      }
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

Status `403`: The session has no library user. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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
Failed to deserialize the JSON body into the target type: places: invalid type: integer `1`, expected a boolean at line 1 column 11
```

Schema:

A `text/plain` body: a string.

Status `500`: The choice could not be written.

```json
{
  "error": "the listening state could not be written"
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
