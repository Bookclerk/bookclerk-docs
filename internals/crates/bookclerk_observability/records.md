# bookclerk_observability::records

The records encoding: logs as plain JSON records for destinations that
speak another protocol than OTLP (Loki, Splunk HEC, syslog, GELF).

A body is one JSON document:

```json
{
  "resource": { "service.name": "bookclerkd", "service.version": "1.2.3" },
  "records": [
    {
      "timeUnixNano": "1700000000000000000",
      "observedTimeUnixNano": "1700000000000000000",
      "severityNumber": 9,
      "severityText": "INFO",
      "body": "scan finished",
      "attributes": { "bookclerk.plugin": "audible" },
      "traceId": "0af7651916cd43dd8448eb211c80319c",
      "spanId": "b7ad6b7169203331",
      "scope": "bookclerk_library::scan"
    }
  ]
}
```

Each record mirrors the OTLP log data model. Times are decimal strings
(they pass 2^53); trace and span ids are lower-case hex and left out
when the record has none; attribute and body values are plain JSON
(strings, booleans, numbers, arrays and objects), an integer beyond
2^53 or a non-finite double as a string and bytes as hex. A key
repeated in one attribute list keeps its last value. `eventName` is
present only when the record names an event.

| Item | Kind | Summary |
| --- | --- | --- |
| [`records_body`](#records_body) | function | Encodes `logs` with `resource` as a records document. |
| [`record_size`](#record_size) | function | Bytes `log` adds to a records document, comma included, for budgeting. |

## Functions

### records_body

```rust
pub fn records_body(resource: &Resource, logs: &[ScopedLog]) -> Result<Vec<u8>, String>
```

Encodes `logs` with `resource` as a records document.

#### Errors

Returns an error when JSON serialization fails, which these types
never do in practice.

### record_size

```rust
pub fn record_size(log: &ScopedLog) -> usize
```

Bytes `log` adds to a records document, comma included, for budgeting.
