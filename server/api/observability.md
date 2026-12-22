# Observability

Read-only SQL over the logs, spans and metrics the local observability store keeps.

Back to the [web API reference](README.md).

## `POST /api/observability/query`

`POST /api/observability/query`.

**Access:** The operator, or a signed-in Administrator, Owner or user allowed to acquire.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Request body

`application/json`: [`ObservabilityQueryRequest`](schemas.md#observabilityqueryrequest)

- `sql` *string*, **required** — One SQL `SELECT` over the `logs`, `spans` and `metrics` tables.
- `start` *string or null* — RFC 3339 time of the oldest record to read; an hour ago by default.
- `end` *string or null* — RFC 3339 time to read up to (exclusive); no limit by default.
- `max_rows` *integer (int32) or null* — Most rows to answer, 1 to 10000; 1000 by default. At least 0.
- `store` *string or null* — The store's destination name, when more than one runs here; the first by name otherwise.

### Responses

- `200` — The rows the store answered. Body: [`ObservabilityQueryResponse`](schemas.md#observabilityqueryresponse) (`application/json`)
  - `store` *string*, **required** — The store that answered, by destination name.
  - `partial` *array of [`PartialNode`](schemas.md#partialnode)*, **required** — Other nodes whose last minutes (the rows their stores had not yet written to files) the answer lacks: they did not answer in time, could not, run another Bookclerk version, or sent rows that did not fit what the query could still read after the store's own files and the other nodes' rows. Node `*` means the other replicas could not be listed, so none was asked. Empty when every eligible node's contribution was available.
- `400` — The SQL does not parse or plan, is not read-only, names a table the store does not keep, the range is not RFC 3339, or the range holds too many files. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No observability store runs on this node. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body: a missing field, a wrong type or an unknown shape. Body: string (`text/plain`)
- `502` — The store failed or answered something the host refused. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The store could not read its bucket, or stopped. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/observability/query' \
    -X POST \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"sql": "SELECT time, level, body FROM logs WHERE level = '\''ERROR'\'' ORDER BY time DESC"}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/observability/query' `
    -Method Post `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"sql": "SELECT time, level, body FROM logs WHERE level = ''ERROR'' ORDER BY time DESC"}'
```

```python
import requests

response = requests.post(
    "http://127.0.0.1:8787/api/observability/query",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"sql": "SELECT time, level, body FROM logs WHERE level = 'ERROR' ORDER BY time DESC"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/observability/query", {
  method: "POST",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"sql": "SELECT time, level, body FROM logs WHERE level = 'ERROR' ORDER BY time DESC"}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .post("http://127.0.0.1:8787/api/observability/query")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"sql": "SELECT time, level, body FROM logs WHERE level = 'ERROR' ORDER BY time DESC"}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The rows the store answered.

```json
{
  "columns": [
    "time",
    "level",
    "body"
  ],
  "rows": [
    [
      "2026-12-09T09:41:07.120000000Z",
      "ERROR",
      "scan failed"
    ]
  ],
  "truncated": false,
  "store": "store",
  "partial": [
    {
      "node": "6f1c2d3e-4b5a-6978-8a9b-0c1d2e3f4a5b",
      "reason": "did not answer within 8 s"
    }
  ]
}
```

Schema:

```json
{
  "allOf": [
    {
      "type": "object",
      "description": "The answer.",
      "required": [
        "columns",
        "rows",
        "truncated"
      ],
      "properties": {
        "columns": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Column names in result order.",
          "example": [
            "time",
            "level",
            "body"
          ]
        },
        "rows": {
          "type": "array",
          "items": {
            "type": "array",
            "items": {}
          },
          "description": "The rows, one string, number, boolean or null per column.\nTimestamps are RFC 3339 text in UTC.",
          "example": [
            [
              "2026-12-09T09:41:07.120000000Z",
              "ERROR",
              "scan failed"
            ]
          ]
        },
        "truncated": {
          "type": "boolean",
          "description": "Whether rows were left out (more matched than `max_rows`, or the\nanswer did not fit the store's reply).",
          "example": false
        }
      }
    },
    {
      "type": "object",
      "required": [
        "store",
        "partial"
      ],
      "properties": {
        "store": {
          "type": "string",
          "description": "The store that answered, by destination name.",
          "example": "store"
        },
        "partial": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A node whose rows the answer lacks, and why.",
            "required": [
              "node",
              "reason"
            ],
            "properties": {
              "node": {
                "type": "string",
                "description": "The node's id.",
                "example": "6f1c2d3e-4b5a-6978-8a9b-0c1d2e3f4a5b"
              },
              "reason": {
                "type": "string",
                "description": "Why its last minutes are missing.",
                "example": "did not answer within 8 s"
              }
            }
          },
          "description": "Other nodes whose last minutes (the rows their stores had not yet\nwritten to files) the answer lacks: they did not answer in time,\ncould not, run another Bookclerk version, or sent rows that did not\nfit what the query could still read after the store's own files and\nthe other nodes' rows. Node `*` means the other replicas could not\nbe listed, so none was asked. Empty when every eligible node's contribution was available."
        }
      }
    }
  ],
  "description": "Body of `POST /api/observability/query`."
}
```

Status `400`: The SQL does not parse or plan, is not read-only, names a table the store does not keep, the range is not RFC 3339, or the range holds too many files. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "no table `users`; the store keeps logs, spans and metrics"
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

Status `404`: No observability store runs on this node.

```json
{
  "error": "no observability store runs on this node"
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
Failed to deserialize the JSON body into the target type: missing field `sql` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `502`: The store failed or answered something the host refused.

```json
{
  "error": "the answer has 0 columns; 1 to 256 are allowed"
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

Status `503`: The store could not read its bucket, or stopped. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "could not list logs/2026/12/09/: unavailable"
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

## `GET /api/observability/traces/{trace_id}`

`GET /api/observability/traces/{trace_id}`.

**Access:** The operator, or a signed-in Administrator, Owner or user allowed to acquire.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession`

### Parameters

- `trace_id` (path) *string*, **required** — The trace id: 32 hex digits.
- `start` (query) *string* — RFC 3339 time of the oldest record to read; a day ago by default.
- `end` (query) *string* — RFC 3339 time to read up to (exclusive); no limit by default.
- `store` (query) *string* — The store's destination name, when more than one runs here.

### Responses

- `200` — The trace's spans and the log records written inside it. Body: [`TraceResponse`](schemas.md#traceresponse) (`application/json`)
  - `store` *string*, **required** — The store that answered, by destination name.
  - `spans` *[`QueryAnswer`](schemas.md#queryanswer)*, **required** — The trace's spans, oldest first.
  - `logs` *[`QueryAnswer`](schemas.md#queryanswer)*, **required** — The log records written inside the trace, oldest first.
  - `partial` *array of [`PartialNode`](schemas.md#partialnode)*, **required** — Other nodes whose last minutes the answer lacks, as in a query.
- `400` — The trace id is not 32 hex digits, or the range is not RFC 3339 or holds too many files. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The caller is not signed in, or the credential is wrong. Body: [`ApiError`](schemas.md#apierror) (`application/json`)
  - `error` *string*, **required** — Stable machine slug.
  - `message` *string* — Explanation for people.
  - `status` *integer* — The HTTP status, repeated.
- `403` — The caller's role does not allow this route. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `404` — No observability store runs on this node. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `502` — The store failed or answered something the host refused. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The store could not read its bucket, or stopped. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/observability/traces/<trace_id>' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/observability/traces/<trace_id>' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/observability/traces/<trace_id>",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/observability/traces/<trace_id>", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/observability/traces/<trace_id>")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The trace's spans and the log records written inside it.

```json
{
  "store": "store",
  "spans": {
    "columns": [
      "time",
      "level",
      "body"
    ],
    "rows": [
      [
        "2026-12-09T09:41:07.120000000Z",
        "ERROR",
        "scan failed"
      ]
    ],
    "truncated": false
  },
  "logs": {
    "columns": [
      "time",
      "level",
      "body"
    ],
    "rows": [
      [
        "2026-12-09T09:41:07.120000000Z",
        "ERROR",
        "scan failed"
      ]
    ],
    "truncated": false
  },
  "partial": [
    {
      "node": "6f1c2d3e-4b5a-6978-8a9b-0c1d2e3f4a5b",
      "reason": "did not answer within 8 s"
    }
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Body of `GET /api/observability/traces/{trace_id}`.",
  "required": [
    "store",
    "spans",
    "logs",
    "partial"
  ],
  "properties": {
    "store": {
      "type": "string",
      "description": "The store that answered, by destination name.",
      "example": "store"
    },
    "spans": {
      "type": "object",
      "description": "The trace's spans, oldest first.",
      "required": [
        "columns",
        "rows",
        "truncated"
      ],
      "properties": {
        "columns": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Column names in result order.",
          "example": [
            "time",
            "level",
            "body"
          ]
        },
        "rows": {
          "type": "array",
          "items": {
            "type": "array",
            "items": {}
          },
          "description": "The rows, one string, number, boolean or null per column.\nTimestamps are RFC 3339 text in UTC.",
          "example": [
            [
              "2026-12-09T09:41:07.120000000Z",
              "ERROR",
              "scan failed"
            ]
          ]
        },
        "truncated": {
          "type": "boolean",
          "description": "Whether rows were left out (more matched than `max_rows`, or the\nanswer did not fit the store's reply).",
          "example": false
        }
      }
    },
    "logs": {
      "type": "object",
      "description": "The log records written inside the trace, oldest first.",
      "required": [
        "columns",
        "rows",
        "truncated"
      ],
      "properties": {
        "columns": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Column names in result order.",
          "example": [
            "time",
            "level",
            "body"
          ]
        },
        "rows": {
          "type": "array",
          "items": {
            "type": "array",
            "items": {}
          },
          "description": "The rows, one string, number, boolean or null per column.\nTimestamps are RFC 3339 text in UTC.",
          "example": [
            [
              "2026-12-09T09:41:07.120000000Z",
              "ERROR",
              "scan failed"
            ]
          ]
        },
        "truncated": {
          "type": "boolean",
          "description": "Whether rows were left out (more matched than `max_rows`, or the\nanswer did not fit the store's reply).",
          "example": false
        }
      }
    },
    "partial": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A node whose rows the answer lacks, and why.",
        "required": [
          "node",
          "reason"
        ],
        "properties": {
          "node": {
            "type": "string",
            "description": "The node's id.",
            "example": "6f1c2d3e-4b5a-6978-8a9b-0c1d2e3f4a5b"
          },
          "reason": {
            "type": "string",
            "description": "Why its last minutes are missing.",
            "example": "did not answer within 8 s"
          }
        }
      },
      "description": "Other nodes whose last minutes the answer lacks, as in a query."
    }
  }
}
```

Status `400`: The trace id is not 32 hex digits, or the range is not RFC 3339 or holds too many files.

```json
{
  "error": "a trace id is 32 hex digits"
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

Status `404`: No observability store runs on this node.

```json
{
  "error": "no observability store runs on this node"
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

Status `502`: The store failed or answered something the host refused.

```json
{
  "error": "the rows are not a JSON array of arrays of scalars"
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

Status `503`: The store could not read its bucket, or stopped. When the sign-in could not be checked because the library did not answer in time, the answer is `session_check_unavailable` instead, with `Retry-After`; ask again rather than treating the caller as signed out.

```json
{
  "error": "could not list spans/2026/12/09/: unavailable"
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
