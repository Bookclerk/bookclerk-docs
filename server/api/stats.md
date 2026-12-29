# Stats

What patrons listened to and what the library holds, added up, and the goals set for it.

Back to the [web API reference](README.md).

## `GET /api/stats/me`

Shows the caller's own listening: totals, streaks, a calendar, when they
listen, who they hear most, their goal and their records. It covers
everything the library recorded, players' offline sessions and an
Audiobookshelf server's included.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `period` (query) *string* — What the page covers: `week` (the last 7 days), `month` (the last 30 days, the default), `year` (this calendar year) or `all`.
- `tz` (query) *string* — IANA name of the zone days are counted in; the caller's saved zone when absent, or UTC.

### Responses

- `200` — The caller's listening. Body: [`MyStats`](schemas.md#mystats) (`application/json`)
  - `span` *[`SpanJson`](schemas.md#spanjson)*, **required** — The days the totals are over.
  - `listened_ms` *integer (int64)*, **required** — Time heard, in milliseconds. At least 0.
  - `listened_before_ms` *integer (int64) or null* — The same over the stretch before: as many days, or the same days of last year. Absent for the whole history. At least 0.
  - `finished` *integer*, **required** — How many books they finished. At least 0.
  - `finished_before` *integer or null* — The same over the stretch before. At least 0.
  - `days` *integer (int32)*, **required** — How many days the period has had so far. At least 0.
  - `days_listened` *integer*, **required** — On how many of them they listened for a minute or more. At least 0.
  - `current_run` *[`RunJson`](schemas.md#runjson) or null* — Days in a row up to today, or up to yesterday while today has none.
  - `calendar` *array of [`HeardDay`](schemas.md#heardday)*, **required** — The days of the last 53 weeks with listening, in order.
  - `months` *array of [`HeardMonth`](schemas.md#heardmonth)*, **required** — Every month since the first with listening, those without included.
  - `hours` *array of integer (int64)*, **required** — Time heard in each hour of the day in the period, from midnight: 24 values, in milliseconds.
  - `weekdays` *array of integer (int64)*, **required** — Time heard on each day of the week in the period, from Monday: 7 values, in milliseconds.
  - `goal` *[`GoalJson`](schemas.md#goaljson) or null* — Their goal for the year; absent when they set none.
  - `authors` *array of [`HeardName`](schemas.md#heardname)*, **required** — The authors they heard most in the period.
  - `narrators` *array of [`HeardName`](schemas.md#heardname)*, **required** — The narrators they heard most in the period.
  - `genres` *array of [`HeardName`](schemas.md#heardname)*, **required** — The broad genres they heard most in the period.
  - `records` *[`RecordsJson`](schemas.md#recordsjson)*, **required** — Their records over the whole history.
  - `year` *[`YearJson`](schemas.md#yearjson)*, **required** — Their calendar year.
  - `works` *array of [`WorkSummaryJson`](schemas.md#worksummaryjson)*, **required** — The works named above, each once.
- `400` — The period or the zone does not exist. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended since the request was admitted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/stats/me' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/me' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/stats/me",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/me", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/stats/me")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The caller's listening.

```json
{
  "span": {
    "period": "week",
    "from": "2026-01-01",
    "to": "2026-12-23",
    "time_zone": "Europe/Paris"
  },
  "listened_ms": 54000000,
  "listened_before_ms": 39600000,
  "finished": 2,
  "finished_before": 1,
  "days": 30,
  "days_listened": 21,
  "current_run": {
    "from": "2026-07-16",
    "days": 24
  },
  "calendar": [
    {
      "day": "2026-12-22",
      "listened_ms": 5400000
    }
  ],
  "months": [
    {
      "month": "2026-12",
      "listened_ms": 54000000
    }
  ],
  "hours": [
    0,
    0,
    0,
    0,
    0,
    0,
    900000,
    1800000,
    600000,
    0,
    0,
    0,
    0,
    0,
    0,
    0,
    0,
    1200000,
    0,
    0,
    0,
    2700000,
    1500000,
    0
  ],
  "weekdays": [
    3600000,
    0,
    5400000,
    1800000,
    0,
    7200000,
    2700000
  ],
  "goal": {
    "kind": "books",
    "target": 12,
    "done": 7
  },
  "authors": [
    {
      "name": "Ursula K. Le Guin",
      "listened_ms": 72000000,
      "works": 4
    }
  ],
  "narrators": [
    {
      "name": "Ursula K. Le Guin",
      "listened_ms": 72000000,
      "works": 4
    }
  ],
  "genres": [
    {
      "name": "Ursula K. Le Guin",
      "listened_ms": 72000000,
      "works": 4
    }
  ],
  "records": {
    "sitting": {
      "started_at": "2026-01-18T21:15:00Z",
      "listened_ms": 12300000,
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
    },
    "fastest": {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "days": 2
    },
    "longest_work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
    "run": {
      "from": "2026-07-16",
      "days": 24
    }
  },
  "year": {
    "year": 2026,
    "listened_ms": 720000000,
    "finished": 11,
    "work_ids": [
      "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
    ],
    "run": {
      "from": "2026-07-16",
      "days": 24
    }
  },
  "works": [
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
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `GET /api/stats/me`.",
  "required": [
    "span",
    "listened_ms",
    "finished",
    "days",
    "days_listened",
    "calendar",
    "months",
    "hours",
    "weekdays",
    "authors",
    "narrators",
    "genres",
    "records",
    "year",
    "works"
  ],
  "properties": {
    "span": {
      "type": "object",
      "description": "The days the totals are over.",
      "required": [
        "period",
        "to",
        "time_zone"
      ],
      "properties": {
        "period": {
          "type": "string",
          "description": "What was asked for.",
          "enum": [
            "week",
            "month",
            "year",
            "all"
          ]
        },
        "from": {
          "type": [
            "string",
            "null"
          ],
          "format": "date",
          "description": "Its first day; for the whole history the first day anything was\nheard or added, absent when nothing was.",
          "example": "2026-01-01"
        },
        "to": {
          "type": "string",
          "format": "date",
          "description": "Its last day: today where the reader is.",
          "example": "2026-12-23"
        },
        "time_zone": {
          "type": "string",
          "description": "IANA name of the zone the days are counted in.",
          "example": "Europe/Paris"
        }
      }
    },
    "listened_ms": {
      "type": "integer",
      "format": "int64",
      "description": "Time heard, in milliseconds.",
      "example": 54000000,
      "minimum": 0
    },
    "listened_before_ms": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int64",
      "description": "The same over the stretch before: as many days, or the same days of\nlast year. Absent for the whole history.",
      "example": 39600000,
      "minimum": 0
    },
    "finished": {
      "type": "integer",
      "description": "How many books they finished.",
      "example": 2,
      "minimum": 0
    },
    "finished_before": {
      "type": [
        "integer",
        "null"
      ],
      "description": "The same over the stretch before.",
      "example": 1,
      "minimum": 0
    },
    "days": {
      "type": "integer",
      "format": "int32",
      "description": "How many days the period has had so far.",
      "example": 30,
      "minimum": 0
    },
    "days_listened": {
      "type": "integer",
      "description": "On how many of them they listened for a minute or more.",
      "example": 21,
      "minimum": 0
    },
    "current_run": {
      "oneOf": [
        {
          "type": "object",
          "description": "Days in a row up to today, or up to yesterday while today has none.",
          "required": [
            "from",
            "days"
          ],
          "properties": {
            "from": {
              "type": "string",
              "format": "date",
              "description": "The first of them.",
              "example": "2026-07-16"
            },
            "days": {
              "type": "integer",
              "format": "int32",
              "description": "How many.",
              "example": 24,
              "minimum": 0
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "calendar": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One day of the calendar.",
        "required": [
          "day",
          "listened_ms"
        ],
        "properties": {
          "day": {
            "type": "string",
            "format": "date",
            "description": "The day.",
            "example": "2026-12-22"
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard on it, in milliseconds.",
            "example": 5400000,
            "minimum": 0
          }
        }
      },
      "description": "The days of the last 53 weeks with listening, in order."
    },
    "months": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One month of the history.",
        "required": [
          "month",
          "listened_ms"
        ],
        "properties": {
          "month": {
            "type": "string",
            "description": "The year and month.",
            "example": "2026-12"
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard in it, in milliseconds.",
            "example": 54000000,
            "minimum": 0
          }
        }
      },
      "description": "Every month since the first with listening, those without included."
    },
    "hours": {
      "type": "array",
      "items": {
        "type": "integer",
        "format": "int64",
        "minimum": 0
      },
      "description": "Time heard in each hour of the day in the period, from midnight:\n24 values, in milliseconds.",
      "example": [
        0,
        0,
        0,
        0,
        0,
        0,
        900000,
        1800000,
        600000,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        1200000,
        0,
        0,
        0,
        2700000,
        1500000,
        0
      ]
    },
    "weekdays": {
      "type": "array",
      "items": {
        "type": "integer",
        "format": "int64",
        "minimum": 0
      },
      "description": "Time heard on each day of the week in the period, from Monday: 7\nvalues, in milliseconds.",
      "example": [
        3600000,
        0,
        5400000,
        1800000,
        0,
        7200000,
        2700000
      ]
    },
    "goal": {
      "oneOf": [
        {
          "type": "object",
          "description": "Their goal for the year; absent when they set none.",
          "required": [
            "kind",
            "target",
            "done"
          ],
          "properties": {
            "kind": {
              "type": "string",
              "description": "What it counts.",
              "enum": [
                "books",
                "hours"
              ]
            },
            "target": {
              "type": "integer",
              "format": "int32",
              "description": "How many they aim for.",
              "example": 12,
              "minimum": 0
            },
            "done": {
              "type": "integer",
              "format": "int64",
              "description": "How many they have: books finished, or whole hours listened.",
              "example": 7,
              "minimum": 0
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "authors": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One name of a list with what was heard of it.",
        "required": [
          "name",
          "listened_ms",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator or genre.",
            "example": "Ursula K. Le Guin"
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard, in milliseconds. A book with several authors counts in\nfull for each.",
            "example": 72000000,
            "minimum": 0
          },
          "works": {
            "type": "integer",
            "description": "How many books that was.",
            "example": 4,
            "minimum": 0
          }
        }
      },
      "description": "The authors they heard most in the period."
    },
    "narrators": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One name of a list with what was heard of it.",
        "required": [
          "name",
          "listened_ms",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator or genre.",
            "example": "Ursula K. Le Guin"
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard, in milliseconds. A book with several authors counts in\nfull for each.",
            "example": 72000000,
            "minimum": 0
          },
          "works": {
            "type": "integer",
            "description": "How many books that was.",
            "example": 4,
            "minimum": 0
          }
        }
      },
      "description": "The narrators they heard most in the period."
    },
    "genres": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One name of a list with what was heard of it.",
        "required": [
          "name",
          "listened_ms",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator or genre.",
            "example": "Ursula K. Le Guin"
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard, in milliseconds. A book with several authors counts in\nfull for each.",
            "example": 72000000,
            "minimum": 0
          },
          "works": {
            "type": "integer",
            "description": "How many books that was.",
            "example": 4,
            "minimum": 0
          }
        }
      },
      "description": "The broad genres they heard most in the period."
    },
    "records": {
      "type": "object",
      "description": "Their records over the whole history.",
      "properties": {
        "sitting": {
          "oneOf": [
            {
              "type": "object",
              "description": "The longest sitting.",
              "required": [
                "started_at",
                "listened_ms"
              ],
              "properties": {
                "started_at": {
                  "type": "string",
                  "format": "date-time",
                  "description": "When it began, to the quarter hour (RFC 3339).",
                  "example": "2026-01-18T21:15:00Z"
                },
                "listened_ms": {
                  "type": "integer",
                  "format": "int64",
                  "description": "Time heard in it, in milliseconds.",
                  "example": 12300000,
                  "minimum": 0
                },
                "work_id": {
                  "type": [
                    "string",
                    "null"
                  ],
                  "description": "The book most of it went to; absent when the caller may not see it\nor the library no longer has it.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "fastest": {
          "oneOf": [
            {
              "type": "object",
              "description": "The fastest finish, of the books at least half of which was heard\nwhere the library saw it.",
              "required": [
                "work_id",
                "days"
              ],
              "properties": {
                "work_id": {
                  "type": "string",
                  "description": "The book.",
                  "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                },
                "days": {
                  "type": "integer",
                  "format": "int32",
                  "description": "Days from the first one it was heard on to the one it was finished\non, both included.",
                  "example": 2,
                  "minimum": 0
                }
              }
            },
            {
              "type": "null"
            }
          ]
        },
        "longest_work_id": {
          "type": [
            "string",
            "null"
          ],
          "description": "The longest book they finished.",
          "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
        },
        "run": {
          "oneOf": [
            {
              "type": "object",
              "description": "The most days in a row.",
              "required": [
                "from",
                "days"
              ],
              "properties": {
                "from": {
                  "type": "string",
                  "format": "date",
                  "description": "The first of them.",
                  "example": "2026-07-16"
                },
                "days": {
                  "type": "integer",
                  "format": "int32",
                  "description": "How many.",
                  "example": 24,
                  "minimum": 0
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
    "year": {
      "type": "object",
      "description": "Their calendar year.",
      "required": [
        "year",
        "listened_ms",
        "finished",
        "work_ids"
      ],
      "properties": {
        "year": {
          "type": "integer",
          "format": "int32",
          "description": "The year.",
          "example": 2026
        },
        "listened_ms": {
          "type": "integer",
          "format": "int64",
          "description": "Time heard in it, in milliseconds.",
          "example": 720000000,
          "minimum": 0
        },
        "finished": {
          "type": "integer",
          "description": "How many books they finished in it.",
          "example": 11,
          "minimum": 0
        },
        "work_ids": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "description": "Up to 100 of those the caller may see, the last finished first.",
          "example": [
            "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          ]
        },
        "run": {
          "oneOf": [
            {
              "type": "object",
              "description": "The most days in a row in it.",
              "required": [
                "from",
                "days"
              ],
              "properties": {
                "from": {
                  "type": "string",
                  "format": "date",
                  "description": "The first of them.",
                  "example": "2026-07-16"
                },
                "days": {
                  "type": "integer",
                  "format": "int32",
                  "description": "How many.",
                  "example": 24,
                  "minimum": 0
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
    "works": {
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
      "description": "The works named above, each once."
    }
  }
}
```

Status `400`: The period or the zone does not exist.

```json
{
  "error": "a period is week, month, year or all"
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

Status `401`: The session ended since the request was admitted.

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

Status `403`: The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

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

## `GET /api/stats/patrons`

Shows the patrons' listening to each other: who listens now, a
leaderboard, the latest listens, awards, books read together and what
everyone adds up to this year. Only patrons who show their listening are
in it, by name or in a total, and a caller who hides theirs, or a
library that turned it off, gets nobody (`state`).

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `period` (query) *string* — What the page covers: `week` (the last 7 days), `month` (the last 30 days, the default), `year` (this calendar year) or `all`.
- `tz` (query) *string* — IANA name of the zone days are counted in; the caller's saved zone when absent, or UTC.

### Responses

- `200` — The patrons' listening, or why there is none to show. Body: [`PatronStats`](schemas.md#patronstats) (`application/json`)
  - `state` *[`PatronStatsState`](schemas.md#patronstatsstate)*, **required** — Whether patrons are listed, and why not.
  - `notice` *boolean*, **required** — Whether to tell the caller that patrons see each other's listening: true until they have answered.
  - `span` *[`SpanJson`](schemas.md#spanjson)*, **required** — The days the leaderboard is over.
  - `patrons` *array of [`QueueWisher`](schemas.md#queuewisher)*, **required** — The patrons who show their listening, the caller included.
  - `board` *array of [`BoardRow`](schemas.md#boardrow)*, **required** — How each of them did in the period, the most time heard first.
  - `now` *array of [`NowPlaying`](schemas.md#nowplaying)*, **required** — Who is listening right now.
  - `latest` *array of [`ListenEvent`](schemas.md#listenevent)*, **required** — The latest listens of the last 30 days, the newest first.
  - `awards` *array of [`AwardJson`](schemas.md#awardjson)*, **required** — Awards for the last 30 days; one nobody earned is left out.
  - `together` *array of [`TogetherJson`](schemas.md#togetherjson)*, **required** — Books the caller is in the middle of together with others.
  - `year` *[`SharedYear`](schemas.md#sharedyear)*, **required** — This calendar year, over all of them.
  - `works` *array of [`WorkSummaryJson`](schemas.md#worksummaryjson)*, **required** — The works named above, each once.
- `400` — The period or the zone does not exist. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended since the request was admitted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/stats/patrons' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/patrons' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/stats/patrons",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/patrons", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/stats/patrons")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The patrons' listening, or why there is none to show.

```json
{
  "state": "on",
  "notice": false,
  "span": {
    "period": "week",
    "from": "2026-01-01",
    "to": "2026-12-23",
    "time_zone": "Europe/Paris"
  },
  "patrons": [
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
  "board": [
    {
      "user_id": 7,
      "listened_ms": 54000000,
      "finished": 2,
      "longest_run": 9,
      "new_authors": 3
    }
  ],
  "now": [
    {
      "user_id": 7,
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "chapter": 12
    }
  ],
  "latest": [
    {
      "user_id": 7,
      "kind": "started",
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "at": "2026-01-18T21:15:00Z",
      "day": "2026-01-18"
    }
  ],
  "awards": [
    {
      "kind": "night_owl",
      "user_id": 7,
      "listened_ms": 15120000,
      "count": 6
    }
  ],
  "together": [
    {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "edition_id": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f",
      "places": {
        "enabled": true,
        "sharing": true,
        "chapters": 34,
        "you": {
          "finished": false,
          "comparable": true
        },
        "safe_chapters": 3,
        "patrons": []
      }
    }
  ],
  "year": {
    "listened_ms": 1260000000,
    "goal_hours": 500,
    "may_set_goal": false,
    "most_played": [
      {
        "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
        "patrons": 4
      }
    ]
  },
  "works": [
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
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `GET /api/stats/patrons`.",
  "required": [
    "state",
    "notice",
    "span",
    "patrons",
    "board",
    "now",
    "latest",
    "awards",
    "together",
    "year",
    "works"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "Whether patrons are listed, and why not.",
      "enum": [
        "on",
        "hidden",
        "off"
      ]
    },
    "notice": {
      "type": "boolean",
      "description": "Whether to tell the caller that patrons see each other's listening:\ntrue until they have answered.",
      "example": false
    },
    "span": {
      "type": "object",
      "description": "The days the leaderboard is over.",
      "required": [
        "period",
        "to",
        "time_zone"
      ],
      "properties": {
        "period": {
          "type": "string",
          "description": "What was asked for.",
          "enum": [
            "week",
            "month",
            "year",
            "all"
          ]
        },
        "from": {
          "type": [
            "string",
            "null"
          ],
          "format": "date",
          "description": "Its first day; for the whole history the first day anything was\nheard or added, absent when nothing was.",
          "example": "2026-01-01"
        },
        "to": {
          "type": "string",
          "format": "date",
          "description": "Its last day: today where the reader is.",
          "example": "2026-12-23"
        },
        "time_zone": {
          "type": "string",
          "description": "IANA name of the zone the days are counted in.",
          "example": "Europe/Paris"
        }
      }
    },
    "patrons": {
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
      "description": "The patrons who show their listening, the caller included."
    },
    "board": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One patron's place on the leaderboard.",
        "required": [
          "user_id",
          "listened_ms",
          "finished",
          "longest_run",
          "new_authors"
        ],
        "properties": {
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "The patron (`user_id` in `patrons`).",
            "example": 7
          },
          "listened_ms": {
            "type": "integer",
            "format": "int64",
            "description": "Time heard in the period, in milliseconds.",
            "example": 54000000,
            "minimum": 0
          },
          "finished": {
            "type": "integer",
            "description": "Books finished in it.",
            "example": 2,
            "minimum": 0
          },
          "longest_run": {
            "type": "integer",
            "format": "int32",
            "description": "The most days in a row with listening in it, by the patron's own\ndays.",
            "example": 9,
            "minimum": 0
          },
          "new_authors": {
            "type": "integer",
            "description": "Authors they first heard in it.",
            "example": 3,
            "minimum": 0
          }
        }
      },
      "description": "How each of them did in the period, the most time heard first."
    },
    "now": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Somebody listening right now.",
        "required": [
          "user_id",
          "work_id"
        ],
        "properties": {
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "The patron.",
            "example": 7
          },
          "work_id": {
            "type": "string",
            "description": "The book.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "chapter": {
            "type": [
              "integer",
              "null"
            ],
            "description": "The number of the chapter that plays, from 1; absent when the\nrecording has none, or the patron or the caller hides their place in\na book.",
            "example": 12,
            "minimum": 0
          }
        }
      },
      "description": "Who is listening right now."
    },
    "latest": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "One of the latest listens.",
        "required": [
          "user_id",
          "kind",
          "work_id",
          "at"
        ],
        "properties": {
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "The patron.",
            "example": 7
          },
          "kind": {
            "type": "string",
            "description": "What they did.",
            "enum": [
              "started",
              "halfway",
              "finished",
              "reviewed"
            ]
          },
          "work_id": {
            "type": "string",
            "description": "The book.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "at": {
            "type": "string",
            "format": "date-time",
            "description": "When, to the quarter hour (RFC 3339). With a `day` it only puts the\nevent in order: the last they heard of the book that day, or the\nstart of the day.",
            "example": "2026-01-18T21:15:00Z"
          },
          "day": {
            "type": [
              "string",
              "null"
            ],
            "format": "date",
            "description": "The day by the patron's own calendar, when no more than that is\nknown: they finished the book where the library did not see it.",
            "example": "2026-01-18"
          }
        }
      },
      "description": "The latest listens of the last 30 days, the newest first."
    },
    "awards": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "An award for the last 30 days.",
        "required": [
          "kind",
          "user_id"
        ],
        "properties": {
          "kind": {
            "type": "string",
            "description": "What for.",
            "enum": [
              "night_owl",
              "longest_sitting",
              "explorer",
              "on_a_roll"
            ]
          },
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "Who has it.",
            "example": 7
          },
          "listened_ms": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "Time heard, in milliseconds, for `night_owl` and `longest_sitting`.",
            "example": 15120000,
            "minimum": 0
          },
          "count": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int32",
            "description": "How many genres for `explorer`, or days for `on_a_roll`.",
            "example": 6,
            "minimum": 0
          }
        }
      },
      "description": "Awards for the last 30 days; one nobody earned is left out."
    },
    "together": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A book the caller and others are in the middle of.",
        "required": [
          "work_id",
          "edition_id",
          "places"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The book.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "edition_id": {
            "type": "string",
            "description": "The edition the caller plays, which the places are counted in.",
            "example": "7c1d2e3f-4a5b-4c6d-8e7f-9a0b1c2d3e4f"
          },
          "places": {
            "type": "object",
            "description": "How far each of them is, and which chapters are safe to talk about.",
            "required": [
              "enabled",
              "sharing",
              "patrons"
            ],
            "properties": {
              "enabled": {
                "type": "boolean",
                "description": "Whether the library lets patrons see each other's place. When false\nnobody is listed.",
                "example": true
              },
              "sharing": {
                "type": "boolean",
                "description": "Whether the caller shows theirs. When false nobody is listed.",
                "example": true
              },
              "chapters": {
                "type": [
                  "integer",
                  "null"
                ],
                "description": "How many chapters this edition has; null when it has none.",
                "example": 34,
                "minimum": 0
              },
              "you": {
                "oneOf": [
                  {
                    "type": "object",
                    "description": "How far the caller is; null before they have started.",
                    "required": [
                      "finished",
                      "comparable"
                    ],
                    "properties": {
                      "finished": {
                        "type": "boolean",
                        "description": "Whether they finished the book, in any edition or elsewhere.",
                        "example": false
                      },
                      "comparable": {
                        "type": "boolean",
                        "description": "Whether their place can be put on this edition's timeline; the\nfields below are null when it cannot (an abridged or dramatised\nedition, or one cut into other chapters).",
                        "example": true
                      },
                      "chapter": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "description": "The number of the chapter they are in, from 1; null for one who\nfinished, or when the edition has no chapters.",
                        "example": 7,
                        "minimum": 0
                      },
                      "chapters_heard": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "description": "How many chapters they have heard to the end, counted from the\nfirst; null when the edition has no chapters.",
                        "example": 6,
                        "minimum": 0
                      },
                      "position_ms": {
                        "type": [
                          "integer",
                          "null"
                        ],
                        "format": "int64",
                        "description": "The furthest place they have heard, in milliseconds on this\nedition's timeline; its end for one who finished, null when that is\nnot known.",
                        "example": 8540000,
                        "minimum": 0
                      }
                    }
                  },
                  {
                    "type": "null"
                  }
                ]
              },
              "safe_chapters": {
                "type": [
                  "integer",
                  "null"
                ],
                "description": "How many chapters, counted from the first, the caller and everybody\nlisted with a place have heard to the end: what is safe to talk\nabout with all of them. Null when nobody is listed with a place or\nthe edition has no chapters.",
                "example": 3,
                "minimum": 0
              },
              "patrons": {
                "type": "array",
                "items": {
                  "type": "object",
                  "description": "One other patron in the book.",
                  "required": [
                    "patron",
                    "place"
                  ],
                  "properties": {
                    "patron": {
                      "type": "object",
                      "description": "Who, with what their picture is made from.",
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
                    "place": {
                      "type": "object",
                      "description": "How far they are.",
                      "required": [
                        "finished",
                        "comparable"
                      ],
                      "properties": {
                        "finished": {
                          "type": "boolean",
                          "description": "Whether they finished the book, in any edition or elsewhere.",
                          "example": false
                        },
                        "comparable": {
                          "type": "boolean",
                          "description": "Whether their place can be put on this edition's timeline; the\nfields below are null when it cannot (an abridged or dramatised\nedition, or one cut into other chapters).",
                          "example": true
                        },
                        "chapter": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "description": "The number of the chapter they are in, from 1; null for one who\nfinished, or when the edition has no chapters.",
                          "example": 7,
                          "minimum": 0
                        },
                        "chapters_heard": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "description": "How many chapters they have heard to the end, counted from the\nfirst; null when the edition has no chapters.",
                          "example": 6,
                          "minimum": 0
                        },
                        "position_ms": {
                          "type": [
                            "integer",
                            "null"
                          ],
                          "format": "int64",
                          "description": "The furthest place they have heard, in milliseconds on this\nedition's timeline; its end for one who finished, null when that is\nnot known.",
                          "example": 8540000,
                          "minimum": 0
                        }
                      }
                    }
                  }
                },
                "description": "The other patrons who have started the book, furthest first; those\nwith no comparable place are last."
              }
            }
          }
        }
      },
      "description": "Books the caller is in the middle of together with others."
    },
    "year": {
      "type": "object",
      "description": "This calendar year, over all of them.",
      "required": [
        "listened_ms",
        "may_set_goal",
        "most_played"
      ],
      "properties": {
        "listened_ms": {
          "type": "integer",
          "format": "int64",
          "description": "Time heard, in milliseconds.",
          "example": 1260000000,
          "minimum": 0
        },
        "goal_hours": {
          "type": [
            "integer",
            "null"
          ],
          "format": "int32",
          "description": "The hours the library aims for in the year; absent with no goal.",
          "example": 500,
          "minimum": 0
        },
        "may_set_goal": {
          "type": "boolean",
          "description": "Whether the caller may change that goal (`PUT /api/stats/goal`).",
          "example": false
        },
        "most_played": {
          "type": "array",
          "items": {
            "type": "object",
            "description": "A book several patrons played this year.",
            "required": [
              "work_id",
              "patrons"
            ],
            "properties": {
              "work_id": {
                "type": "string",
                "description": "The book.",
                "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
              },
              "patrons": {
                "type": "integer",
                "description": "How many patrons.",
                "example": 4,
                "minimum": 0
              }
            }
          },
          "description": "The books the most patrons played, of those more than one did."
        }
      }
    },
    "works": {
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
      "description": "The works named above, each once."
    }
  }
}
```

Status `400`: The period or the zone does not exist.

```json
{
  "error": "a period is week, month, year or all"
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

Status `401`: The session ended since the request was admitted.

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

Status `403`: The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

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

## `GET /api/stats/taste`

Shows the patrons whose taste is closest to the caller's, and books
others finished that fit it. Only patrons who show their listening are
in it, and a caller who hides theirs, or a library that turned it off,
gets nobody (`state`). Both lists are empty until the caller has a taste
of their own.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Responses

- `200` — The closest patrons and the books, or why there are none. Body: [`TasteStats`](schemas.md#tastestats) (`application/json`)
  - `state` *[`PatronStatsState`](schemas.md#patronstatsstate)*, **required** — Why patrons are listed, or not.
  - `closest` *array of [`AlikeJson`](schemas.md#alikejson)*, **required** — Up to 3 patrons whose taste has the most in common with the caller's, the closest first.
  - `fitting` *array of [`FittingJson`](schemas.md#fittingjson)*, **required** — Up to 4 books other patrons finished and the caller has not started, the best match first.
  - `patrons` *array of [`QueueWisher`](schemas.md#queuewisher)*, **required** — The patrons named above, each once.
  - `works` *array of [`WorkSummaryJson`](schemas.md#worksummaryjson)*, **required** — The books named above, each once.
- `401` — The session ended since the request was admitted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `500` — The library could not be read. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/stats/taste' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/taste' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/stats/taste",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/taste", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/stats/taste")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The closest patrons and the books, or why there are none.

```json
{
  "state": "on",
  "closest": [
    {
      "user_id": 7,
      "alike": 84,
      "genre": "Gothic"
    }
  ],
  "fitting": [
    {
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "finished_by": [
        7,
        9
      ]
    }
  ],
  "patrons": [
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
  "works": [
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
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `GET /api/stats/taste`.",
  "required": [
    "state",
    "closest",
    "fitting",
    "patrons",
    "works"
  ],
  "properties": {
    "state": {
      "type": "string",
      "description": "Why patrons are listed, or not.",
      "enum": [
        "on",
        "hidden",
        "off"
      ]
    },
    "closest": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A patron whose taste is close to the caller's.",
        "required": [
          "user_id",
          "alike"
        ],
        "properties": {
          "user_id": {
            "type": "integer",
            "format": "int64",
            "description": "The patron (`user_id` in `patrons`).",
            "example": 7
          },
          "alike": {
            "type": "integer",
            "format": "int32",
            "description": "How alike the two tastes are, from 0 to 100.",
            "example": 84,
            "minimum": 0
          },
          "genre": {
            "type": [
              "string",
              "null"
            ],
            "description": "The genre both finished the most books of; absent when there is none\nwith two books or more of each.",
            "example": "Gothic"
          }
        }
      },
      "description": "Up to 3 patrons whose taste has the most in common with the\ncaller's, the closest first."
    },
    "fitting": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A book others finished that fits the caller's taste.",
        "required": [
          "work_id",
          "finished_by"
        ],
        "properties": {
          "work_id": {
            "type": "string",
            "description": "The book. Its `taste_match` in `works` says how well it fits.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "finished_by": {
            "type": "array",
            "items": {
              "type": "integer",
              "format": "int64"
            },
            "description": "The patrons who finished it, the last to do so first.",
            "example": [
              7,
              9
            ]
          }
        }
      },
      "description": "Up to 4 books other patrons finished and the caller has not started,\nthe best match first."
    },
    "patrons": {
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
      "description": "The patrons named above, each once."
    },
    "works": {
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
      "description": "The books named above, each once."
    }
  }
}
```

Status `401`: The session ended since the request was admitted.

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

Status `403`: The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`.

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

## `GET /api/stats/library`

Shows what the library holds: how much, when it was added, its genres,
people and lengths, and which series it could finish. A patron's answer
covers the books they may see. The period does not change it.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Parameters

- `period` (query) *string* — What the page covers: `week` (the last 7 days), `month` (the last 30 days, the default), `year` (this calendar year) or `all`.
- `tz` (query) *string* — IANA name of the zone days are counted in; the caller's saved zone when absent, or UTC.

### Responses

- `200` — What the library holds. Body: [`LibraryHoldings`](schemas.md#libraryholdings) (`application/json`)
  - `books` *integer*, **required** — How many books the library holds. At least 0.
  - `minutes` *integer (int64)*, **required** — Minutes of audio in them: each counts its longest recording once. At least 0.
  - `added_lately` *integer*, **required** — How many were added in the last 30 days. At least 0.
  - `authors` *integer*, **required** — How many authors wrote them. At least 0.
  - `narrators` *integer*, **required** — How many narrators read them. At least 0.
  - `series` *integer*, **required** — How many series they are from. At least 0.
  - `added` *array of [`AddedMonth`](schemas.md#addedmonth)*, **required** — Books added in each of the last 12 months, this one last.
  - `genres` *array of [`HeldName`](schemas.md#heldname)*, **required** — The broad genres with the most books. A book can be in several.
  - `decades` *array of [`DecadeJson`](schemas.md#decadejson)*, **required** — When the books came out, by decade, in order. Books whose date no source gave are left out, and so are the decades without any.
  - `lengths` *array of [`LengthJson`](schemas.md#lengthjson)*, **required** — How long the books are. Books of unknown length are left out.
  - `top_authors` *array of [`HeldName`](schemas.md#heldname)*, **required** — The authors with the most books.
  - `top_narrators` *array of [`HeldName`](schemas.md#heldname)*, **required** — The narrators with the most books.
  - `sources` *array of [`HeldName`](schemas.md#heldname)*, **required** — The stores the books came from, by plugin id, the most books first.
  - `longest` *array of string*, **required** — The longest books, the longest first.
  - `newest` *array of string*, **required** — The books added last, the newest first.
  - `open_series` *array of [`OpenSeriesJson`](schemas.md#openseriesjson)*, **required** — Series to finish: those that lack the fewest books first.
  - `readers` *[`ReadersJson`](schemas.md#readersjson) or null* — What patrons played and liked of it. Absent while the library or the caller hides patrons' listening, and for the operator.
  - `works` *array of [`WorkSummaryJson`](schemas.md#worksummaryjson)*, **required** — The works named above, each once.
- `400` — The period or the zone does not exist. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended since the request was admitted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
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
$ curl 'http://127.0.0.1:8787/api/stats/library' \
    -H 'Authorization: Bearer <operatorToken>'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/library' `
    -Headers @{ Authorization = 'Bearer <operatorToken>' }
```

```python
import requests

response = requests.get(
    "http://127.0.0.1:8787/api/stats/library",
    headers={"Authorization": "Bearer <operatorToken>"},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/library", {
  headers: { Authorization: "Bearer <operatorToken>" },
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .get("http://127.0.0.1:8787/api/stats/library")
    .header("Authorization", "Bearer <operatorToken>")
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: What the library holds.

```json
{
  "books": 214,
  "minutes": 133440,
  "added_lately": 3,
  "authors": 96,
  "narrators": 120,
  "series": 38,
  "added": [
    {
      "month": "2026-12",
      "works": 3
    }
  ],
  "genres": [
    {
      "name": "Fantasy",
      "works": 42
    }
  ],
  "decades": [
    {
      "decade": 1990,
      "works": 12
    }
  ],
  "lengths": [
    {
      "from_hours": 6,
      "to_hours": 12,
      "works": 31
    }
  ],
  "top_authors": [
    {
      "name": "Fantasy",
      "works": 42
    }
  ],
  "top_narrators": [
    {
      "name": "Fantasy",
      "works": 42
    }
  ],
  "sources": [
    {
      "name": "Fantasy",
      "works": 42
    }
  ],
  "longest": [
    "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
  ],
  "newest": [
    "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
  ],
  "open_series": [
    {
      "series_id": "ser_923b1b33f6d5e7adca185a308b05436c",
      "name": "The Expanse",
      "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
      "held": 7,
      "known": 9
    }
  ],
  "readers": {
    "played": 61,
    "waiting": [
      "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
    ],
    "loved": [
      {
        "work_id": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b",
        "rating": 4.75,
        "ratings": 4
      }
    ]
  },
  "works": [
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
  ]
}
```

Schema:

```json
{
  "type": "object",
  "description": "Answer of `GET /api/stats/library`.",
  "required": [
    "books",
    "minutes",
    "added_lately",
    "authors",
    "narrators",
    "series",
    "added",
    "genres",
    "decades",
    "lengths",
    "top_authors",
    "top_narrators",
    "sources",
    "longest",
    "newest",
    "open_series",
    "works"
  ],
  "properties": {
    "books": {
      "type": "integer",
      "description": "How many books the library holds.",
      "example": 214,
      "minimum": 0
    },
    "minutes": {
      "type": "integer",
      "format": "int64",
      "description": "Minutes of audio in them: each counts its longest recording once.",
      "example": 133440,
      "minimum": 0
    },
    "added_lately": {
      "type": "integer",
      "description": "How many were added in the last 30 days.",
      "example": 3,
      "minimum": 0
    },
    "authors": {
      "type": "integer",
      "description": "How many authors wrote them.",
      "example": 96,
      "minimum": 0
    },
    "narrators": {
      "type": "integer",
      "description": "How many narrators read them.",
      "example": 120,
      "minimum": 0
    },
    "series": {
      "type": "integer",
      "description": "How many series they are from.",
      "example": 38,
      "minimum": 0
    },
    "added": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Books added in one month.",
        "required": [
          "month",
          "works"
        ],
        "properties": {
          "month": {
            "type": "string",
            "description": "The year and month.",
            "example": "2026-12"
          },
          "works": {
            "type": "integer",
            "description": "How many books.",
            "example": 3,
            "minimum": 0
          }
        }
      },
      "description": "Books added in each of the last 12 months, this one last."
    },
    "genres": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Something the library holds a number of books of.",
        "required": [
          "name",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator, genre or store.",
            "example": "Fantasy"
          },
          "works": {
            "type": "integer",
            "format": "int64",
            "description": "How many books.",
            "example": 42,
            "minimum": 0
          }
        }
      },
      "description": "The broad genres with the most books. A book can be in several."
    },
    "decades": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Books first published in one decade.",
        "required": [
          "decade",
          "works"
        ],
        "properties": {
          "decade": {
            "type": "integer",
            "format": "int32",
            "description": "Its first year.",
            "example": 1990
          },
          "works": {
            "type": "integer",
            "description": "How many books.",
            "example": 12,
            "minimum": 0
          }
        }
      },
      "description": "When the books came out, by decade, in order. Books whose date no\nsource gave are left out, and so are the decades without any."
    },
    "lengths": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Books of about one length.",
        "required": [
          "from_hours",
          "works"
        ],
        "properties": {
          "from_hours": {
            "type": "integer",
            "format": "int64",
            "description": "The hours the shortest of them has, included.",
            "example": 6,
            "minimum": 0
          },
          "to_hours": {
            "type": [
              "integer",
              "null"
            ],
            "format": "int64",
            "description": "The hours they are all shorter than; absent for the longest group.",
            "example": 12,
            "minimum": 0
          },
          "works": {
            "type": "integer",
            "description": "How many books.",
            "example": 31,
            "minimum": 0
          }
        }
      },
      "description": "How long the books are. Books of unknown length are left out."
    },
    "top_authors": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Something the library holds a number of books of.",
        "required": [
          "name",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator, genre or store.",
            "example": "Fantasy"
          },
          "works": {
            "type": "integer",
            "format": "int64",
            "description": "How many books.",
            "example": 42,
            "minimum": 0
          }
        }
      },
      "description": "The authors with the most books."
    },
    "top_narrators": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Something the library holds a number of books of.",
        "required": [
          "name",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator, genre or store.",
            "example": "Fantasy"
          },
          "works": {
            "type": "integer",
            "format": "int64",
            "description": "How many books.",
            "example": 42,
            "minimum": 0
          }
        }
      },
      "description": "The narrators with the most books."
    },
    "sources": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "Something the library holds a number of books of.",
        "required": [
          "name",
          "works"
        ],
        "properties": {
          "name": {
            "type": "string",
            "description": "The author, narrator, genre or store.",
            "example": "Fantasy"
          },
          "works": {
            "type": "integer",
            "format": "int64",
            "description": "How many books.",
            "example": 42,
            "minimum": 0
          }
        }
      },
      "description": "The stores the books came from, by plugin id, the most books first."
    },
    "longest": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The longest books, the longest first.",
      "example": [
        "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
      ]
    },
    "newest": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "description": "The books added last, the newest first.",
      "example": [
        "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
      ]
    },
    "open_series": {
      "type": "array",
      "items": {
        "type": "object",
        "description": "A series the library holds some books of but not all.",
        "required": [
          "series_id",
          "name",
          "work_id",
          "held",
          "known"
        ],
        "properties": {
          "series_id": {
            "type": "string",
            "description": "The series.",
            "example": "ser_923b1b33f6d5e7adca185a308b05436c"
          },
          "name": {
            "type": "string",
            "description": "Its name.",
            "example": "The Expanse"
          },
          "work_id": {
            "type": "string",
            "description": "One of its books the library holds, for its cover.",
            "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
          },
          "held": {
            "type": "integer",
            "description": "How many of its books the library holds, as the series' page counts\nthem.",
            "example": 7,
            "minimum": 0
          },
          "known": {
            "type": "integer",
            "description": "How many books it is known to have, as the series' page counts them.",
            "example": 9,
            "minimum": 0
          }
        }
      },
      "description": "Series to finish: those that lack the fewest books first."
    },
    "readers": {
      "oneOf": [
        {
          "type": "object",
          "description": "What patrons played and liked of it. Absent while the library or the\ncaller hides patrons' listening, and for the operator.",
          "required": [
            "played",
            "waiting",
            "loved"
          ],
          "properties": {
            "played": {
              "type": "integer",
              "description": "How many of the books at least one of them played or finished.",
              "example": 61,
              "minimum": 0
            },
            "waiting": {
              "type": "array",
              "items": {
                "type": "string"
              },
              "description": "Up to 12 books none of them has, the newest first.",
              "example": [
                "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
              ]
            },
            "loved": {
              "type": "array",
              "items": {
                "type": "object",
                "description": "A book patrons rated.",
                "required": [
                  "work_id",
                  "rating",
                  "ratings"
                ],
                "properties": {
                  "work_id": {
                    "type": "string",
                    "description": "The book.",
                    "example": "0b8f6a52-3c1d-4e2f-9a7b-6c5d4e3f2a1b"
                  },
                  "rating": {
                    "type": "number",
                    "format": "double",
                    "description": "The mean of the ratings, up to 5.",
                    "example": 4.75
                  },
                  "ratings": {
                    "type": "integer",
                    "description": "How many patrons rated it.",
                    "example": 4,
                    "minimum": 0
                  }
                }
              },
              "description": "The books they rated highest, from 4 up, of those at least three of\nthem rated."
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "works": {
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
      "description": "The works named above, each once."
    }
  }
}
```

Status `400`: The period or the zone does not exist.

```json
{
  "error": "that is not the name of a time zone"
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

Status `401`: The session ended since the request was admitted.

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

## `PATCH /api/stats/settings`

Changes what the caller set for their stats: the zone their days are
counted in, their goal for the year, and whether they answered the note
about sharing. A field left out stays as it is.

**Access:** The operator, or any library session, including a library card (refused with 403 `transport_insecure` off loopback without TLS, or `clerk_sign_in_unavailable` where remote installs are not served).

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`StatsSettingsBody`](schemas.md#statssettingsbody)

- `time_zone` *string or null* — IANA name of the zone the caller's days are counted in, as their browser reports it.
- `goal` *[`GoalBody`](schemas.md#goalbody) or null* — Their goal for the year; `null` to have none.
- `notice_seen` *boolean or null* — `true` once they answered the note that patrons see each other's listening; `false` changes nothing.

### Responses

- `200` — The settings after the change. Body: [`StatsSettingsJson`](schemas.md#statssettingsjson) (`application/json`)
  - `time_zone` *string or null* — IANA name of the zone their days are counted in when others see them; absent until a browser has reported one.
  - `goal` *[`ListeningGoal`](schemas.md#listeninggoal) or null* — Their goal for the year.
  - `notice_seen` *boolean*, **required** — Whether they answered the note that patrons see each other's listening.
- `400` — The zone does not exist, or the goal is out of range. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — The session ended since the request was admitted. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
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
$ curl 'http://127.0.0.1:8787/api/stats/settings' \
    -X PATCH \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/settings' `
    -Method Patch `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{}'
```

```python
import requests

response = requests.patch(
    "http://127.0.0.1:8787/api/stats/settings",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/settings", {
  method: "PATCH",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .patch("http://127.0.0.1:8787/api/stats/settings")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The settings after the change.

```json
{
  "time_zone": "Europe/Paris",
  "goal": {
    "kind": "books",
    "target": 12
  },
  "notice_seen": true
}
```

Schema:

```json
{
  "type": "object",
  "description": "What a patron set for their stats.",
  "required": [
    "notice_seen"
  ],
  "properties": {
    "time_zone": {
      "type": [
        "string",
        "null"
      ],
      "description": "IANA name of the zone their days are counted in when others see\nthem; absent until a browser has reported one.",
      "example": "Europe/Paris"
    },
    "goal": {
      "oneOf": [
        {
          "type": "object",
          "description": "Their goal for the year.",
          "required": [
            "kind",
            "target"
          ],
          "properties": {
            "kind": {
              "type": "string",
              "description": "What it counts.",
              "enum": [
                "books",
                "hours"
              ]
            },
            "target": {
              "type": "integer",
              "format": "int32",
              "description": "How many, from 1 to [`MAX_GOAL_TARGET`].",
              "example": 12,
              "maximum": 8784,
              "minimum": 1
            }
          }
        },
        {
          "type": "null"
        }
      ]
    },
    "notice_seen": {
      "type": "boolean",
      "description": "Whether they answered the note that patrons see each other's\nlistening.",
      "example": true
    }
  }
}
```

Status `400`: The zone does not exist, or the goal is out of range. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a goal is from 1 to 8784"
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

Status `401`: The session ended since the request was admitted.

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

Status `403`: The caller is the operator, who has no listening. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `422`: The JSON does not fit the body.

```text
Failed to deserialize the JSON body into the target type: goal.kind: unknown variant `pages`, expected `books` or `hours` at line 1 column 23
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

## `PUT /api/stats/goal`

Sets how many hours the library's patrons aim to listen to together in
a calendar year, or clears it. Only the operator, an Owner, or an
Administrator whom an Owner lets set patron limits may call it.

**Access:** The operator, a signed-in Owner, or a signed-in Administrator whose switch for it is on.

**Credentials:** `operatorToken` or `operatorSession` or `portalSession` or `clerkToken`

### Request body

`application/json`: [`SharedGoalBody`](schemas.md#sharedgoalbody)

- `hours` *integer (int32) or null*, **required** — Hours of listening in a calendar year, over every patron who shares theirs; `null` to have no shared goal. At least 1; at most 1000000.

### Responses

- `200` — The goal after the change. Body: [`SharedGoalJson`](schemas.md#sharedgoaljson) (`application/json`)
  - `hours` *integer (int32) or null* — Hours of listening in a calendar year; absent with no goal. At least 0.
- `400` — The goal is out of range. As `text/plain`, when the body is not syntactically valid JSON. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`); string (`text/plain`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `401` — No one is signed in. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `403` — The caller is not an Administrator, or an Owner turned off setting patron limits for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused. Body: [`ErrorMessage`](schemas.md#errormessage) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) or [`ErrorJson`](schemas.md#errorjson) (`application/json`)
- `409` — The goal kept changing underneath the write; retry. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `413` — The body is larger than 2 MB. Body: string (`text/plain`)
- `415` — The request did not declare a JSON body. Body: string (`text/plain`)
- `422` — The JSON does not fit the body. Body: string (`text/plain`)
- `500` — The goal could not be saved. Body: [`ErrorMessage`](schemas.md#errormessage) (`application/json`)
  - `error` *string*, **required** — What went wrong, as the handler describes it.
- `503` — The sign-in could not be checked because the library did not answer in time (`session_check_unavailable`). The response carries `Retry-After`; ask again rather than treating the caller as signed out. Body: [`ErrorJson`](schemas.md#errorjson) (`application/json`)
  - `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
  - `message` *string*, **required** — Operator-facing explanation.
  - `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.
- `504` — The request ran past the API's time budget. Body: string (`text/plain`)

### Example request

```console
$ curl 'http://127.0.0.1:8787/api/stats/goal' \
    -X PUT \
    -H 'Authorization: Bearer <operatorToken>' \
    -H 'Content-Type: application/json' \
    -d '{"hours": 500}'
```

```powershell
Invoke-RestMethod -Uri 'http://127.0.0.1:8787/api/stats/goal' `
    -Method Put `
    -Headers @{ Authorization = 'Bearer <operatorToken>' } `
    -ContentType 'application/json' `
    -Body '{"hours": 500}'
```

```python
import requests

response = requests.put(
    "http://127.0.0.1:8787/api/stats/goal",
    headers={"Authorization": "Bearer <operatorToken>"},
    json={"hours": 500},
)
print(response.status_code, response.text)
```

```javascript
const response = await fetch("http://127.0.0.1:8787/api/stats/goal", {
  method: "PUT",
  headers: { Authorization: "Bearer <operatorToken>", "Content-Type": "application/json" },
  body: JSON.stringify({"hours": 500}),
});
console.log(response.status, await response.text());
```

```rust
let client = reqwest::Client::new();
let response = client
    .put("http://127.0.0.1:8787/api/stats/goal")
    .header("Authorization", "Bearer <operatorToken>")
    .json(&serde_json::json!({"hours": 500}))
    .send()
    .await?;
println!("{} {}", response.status(), response.text().await?);
```

### Example response

Status `200`: The goal after the change.

```json
{
  "hours": 500
}
```

Schema:

```json
{
  "type": "object",
  "description": "The library's shared goal.",
  "properties": {
    "hours": {
      "type": [
        "integer",
        "null"
      ],
      "format": "int32",
      "description": "Hours of listening in a calendar year; absent with no goal.",
      "example": 500,
      "minimum": 0
    }
  }
}
```

Status `400`: The goal is out of range. As `text/plain`, when the body is not syntactically valid JSON.

```json
{
  "error": "a shared goal is from 1 to 1000000 hours"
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

Status `403`: The caller is not an Administrator, or an Owner turned off setting patron limits for them. A signed-in user who must enroll a second factor first gets `mfa_enrollment_required`. A library card sent over plain HTTP from another machine gets `transport_insecure`. A library card sent where the node API is not mounted gets `clerk_sign_in_unavailable`. A write sent with a session cookie but without a matching `Origin` or `Referer` is refused.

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

Status `409`: The goal kept changing underneath the write; retry.

```json
{
  "error": "core.listening_goal kept changing; retry"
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
Failed to deserialize the JSON body into the target type: missing field `hours` at line 1 column 2
```

Schema:

A `text/plain` body: a string.

Status `500`: The goal could not be saved.

```json
{
  "error": "the goal could not be saved"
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
