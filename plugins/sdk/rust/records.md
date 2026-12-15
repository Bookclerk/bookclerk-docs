# bookclerk_plugin_sdk::records

Helpers for observability destinations that take logs in the `records`
encoding (`[observability] encoding = "records"`) and speak a protocol
other than OTLP: Loki's push API, Splunk's HTTP Event Collector, syslog
(RFC 5424) and GELF.

A `records` batch body is one JSON document: a `resource` object of the
host's resource attributes and a `records` array, each record mirroring
the OTLP log data model with plain JSON values. [`parse_records`](#parse_records) reads
it; the format helpers turn it into each protocol's shape. They are pure
and match the TypeScript (`@bookclerk/plugin-sdk/records`) and Python
(`bookclerk_plugin_sdk.workerd`) helpers, which the shared fixture
`records-formats.json` checks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Attributes`](#attributes) | struct | Attributes in the order the document lists them; a repeated key keeps its last value at its first place, as JSON parsers in the other SDKs do. |
| [`LogRecordEntry`](#logrecordentry) | struct | One log record of a `records` batch. |
| [`RecordsDocument`](#recordsdocument) | struct | A parsed `records` batch body. |
| [`LokiOptions`](#lokioptions) | struct | Options for `loki_push`. |
| [`HecOptions`](#hecoptions) | struct | Options for `hec_events`. |
| [`SyslogOptions`](#syslogoptions) | struct | Options for `syslog_line`. |
| [`GelfOptions`](#gelfoptions) | struct | Options for `gelf_message`. |
| [`RecordsError`](#recordserror) | enum | Why a records body or a format option was refused. |
| [`parse_records`](#parse_records) | function | Parses a `records` batch body. |
| [`value_text`](#value_text) | function | A value as text. |
| [`body_text`](#body_text) | function | The text of a record's body; an absent body is empty. |
| [`syslog_severity`](#syslog_severity) | function | The syslog severity (RFC 5424, 0 emergency to 7 debug) of an OTel severity number: 7 for TRACE and DEBUG, 6 for INFO or unset, 4 for WARN, 3 for ERROR, 2 for FATAL. |
| [`level_name`](#level_name) | function | The lower-case level name of a record: its severity text, else the name of its severity number's range (`trace` to `fatal`, `unknown`). |
| [`record_time`](#record_time) | function | A record's time in nanoseconds: its own, else when the host saw it. |
| [`epoch_seconds`](#epoch_seconds) | function | Seconds since the Unix epoch with millisecond precision, as Splunk HEC and GELF take a timestamp. |
| [`loki_label_name`](#loki_label_name) | function | A name made safe for a Loki label or structured metadata key: every character outside `[A-Za-z0-9_]` becomes `_`, and a leading digit gets a `_` before it; `_` for an empty name. |
| [`loki_push`](#loki_push) | function | Turns a records document into a Loki push request (JSON). |
| [`hec_events`](#hec_events) | function | Turns a records document into Splunk HEC events, one per record. |
| [`hec_body`](#hec_body) | function | Joins HEC events into one request body, one JSON object per line. |
| [`syslog_sd_name`](#syslog_sd_name) | function | An SD-NAME: printable US-ASCII except `=`, space, `]` and `"`, at most 32 characters; others become `_`; `_` for an empty name. |
| [`syslog_timestamp`](#syslog_timestamp) | function | An RFC 3339 UTC time with microseconds, as RFC 5424 takes it (`YYYY-MM-DDTHH:MM:SS.ffffffZ`). |
| [`syslog_line`](#syslog_line) | function | Formats one record as an RFC 5424 syslog message. |
| [`syslog_frame`](#syslog_frame) | function | Frames a syslog message for a stream (RFC 6587 octet counting, as RFC 5425 requires over TLS): its length in bytes, a space, the message. |
| [`gelf_field_name`](#gelf_field_name) | function | A GELF additional field name for an attribute, with its leading `_`: characters outside `[A-Za-z0-9_.-]` become `_`; `id` (GELF reserves `_id`) becomes `id_`. |
| [`gelf_message`](#gelf_message) | function | Formats one record as a GELF 1.1 message. |
| [`SYSLOG_DEFAULT_MAX_BYTES`](#syslog_default_max_bytes) | constant | Default `SyslogOptions::max_bytes`, what RFC 5425 receivers should take. |
| [`SYSLOG_MIN_MAX_BYTES`](#syslog_min_max_bytes) | constant | Smallest `SyslogOptions::max_bytes`: room for the header. |
| [`SYSLOG_DEFAULT_SD_ID`](#syslog_default_sd_id) | constant | Default SD-ID (32473 is the private enterprise number for documentation). |

## Structs

### Attributes

```rust
pub struct Attributes(pub Vec<(String, Value)>);
```

Attributes in the order the document lists them; a repeated key keeps
its last value at its first place, as JSON parsers in the other SDKs do.

#### Attributes::get

```rust
pub fn get(&self, key: &str) -> Option<&Value>
```

The value of `key`, when present.

##### Arguments

* `key` - The attribute name.

##### Returns

The value, or `None` when the attributes do not carry `key`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`

### LogRecordEntry

```rust
pub struct LogRecordEntry {
    pub time_unix_nano: u64,
    pub observed_time_unix_nano: u64,
    pub severity_number: i64,
    pub severity_text: String,
    pub body: Value,
    pub attributes: Attributes,
    pub trace_id: Option<String>,
    pub span_id: Option<String>,
    pub scope: String,
    pub event_name: Option<String>,
}
```

One log record of a `records` batch.

**Fields**

- `time_unix_nano`: When the event happened, in nanoseconds since the Unix epoch.
- `observed_time_unix_nano`: When the host saw it, in nanoseconds since the Unix epoch.
- `severity_number`: OTel severity number: 1-4 TRACE, 5-8 DEBUG, 9-12 INFO, 13-16 WARN,
  17-20 ERROR, 21-24 FATAL; 0 unset.
- `severity_text`: Severity as the source spelled it (`INFO`); may be empty.
- `body`: The message: usually a string.
- `attributes`: The record's attributes.
- `trace_id`: Trace id as lower-case hex, when the record has one.
- `span_id`: Span id as lower-case hex, when the record has one.
- `scope`: Instrumentation scope (the source's module).
- `event_name`: The event the record names, when it names one.

Implements: `Clone`, `Debug`, `PartialEq`

### RecordsDocument

```rust
pub struct RecordsDocument {
    pub resource: Attributes,
    pub records: Vec<LogRecordEntry>,
}
```

A parsed `records` batch body.

**Fields**

- `resource`: The host's resource attributes (`service.name`, ...).
- `records`: The batch's records, in order.

Implements: `Clone`, `Debug`, `Default`, `PartialEq`

### LokiOptions

```rust
pub struct LokiOptions {
    pub labels: Vec<String>,
    pub structured_metadata: bool,
}
```

Options for [`loki_push`](#loki_push).

**Fields**

- `labels`: Attribute names to send as stream labels besides `service_name` and
  `level`, looked up on the record then the resource. Keep them few.
- `structured_metadata`: Whether to send the other attributes, the ids and the scope as
  structured metadata (Loki 3 and later).

Implements: `Clone`, `Debug`, `Default`

### HecOptions

```rust
pub struct HecOptions {
    pub index: Option<String>,
    pub host: Option<String>,
    pub source: Option<String>,
    pub sourcetype: Option<String>,
}
```

Options for [`hec_events`](#hec_events).

**Fields**

- `index`: The index; the token's default when `None`.
- `host`: `host`; default the resource's `host.name`, else
  `service.instance.id`.
- `source`: `source`; default the resource's `service.name`.
- `sourcetype`: `sourcetype`; default `bookclerk:log`.

Implements: `Clone`, `Debug`, `Default`

### SyslogOptions

```rust
pub struct SyslogOptions {
    pub facility: u8,
    pub hostname: Option<String>,
    pub app_name: Option<String>,
    pub msgid: Option<String>,
    pub structured_data_id: String,
    pub bom: bool,
    pub max_bytes: usize,
}
```

Options for [`syslog_line`](#syslog_line).

**Fields**

- `facility`: Facility, 0 to 23 (1, user-level, by default).
- `hostname`: HOSTNAME; default the resource's `host.name`, else
  `service.instance.id`.
- `app_name`: APP-NAME; default the resource's `service.name`.
- `msgid`: MSGID; default `-`.
- `structured_data_id`: SD-ID of the structured data element.
- `bom`: Whether MSG starts with a byte order mark, marking it UTF-8.
- `max_bytes`: Longest message in bytes, at least [`SYSLOG_MIN_MAX_BYTES`](#syslog_min_max_bytes).

Implements: `Clone`, `Debug`, `Default`

### GelfOptions

```rust
pub struct GelfOptions {
    pub host: Option<String>,
}
```

Options for [`gelf_message`](#gelf_message).

**Fields**

- `host`: `host`; default the resource's `host.name`, then
  `service.instance.id`, `service.name`, then `bookclerk`.

Implements: `Clone`, `Debug`, `Default`

## Enums

### RecordsError

```rust
pub enum RecordsError {
    Body(String),
    Option(String),
}
```

Why a records body or a format option was refused.

**Variants**

- `Body`: The body is not a records document.
- `Option`: A format option is out of range.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### parse_records

```rust
pub fn parse_records(body: &[u8]) -> Result<RecordsDocument, RecordsError>
```

Parses a `records` batch body.

#### Arguments

* `body` - The batch's `body`, at most `MAX_OBSERVABILITY_BATCH_BYTES`.

#### Returns

The document.

#### Errors

[`RecordsError::Body`](#recordserror) when the body is larger than a batch may be or is
not a records document.

### value_text

```rust
pub fn value_text(value: &Value) -> Option<String>
```

A value as text.

#### Arguments

* `value` - A plain JSON value.

#### Returns

A string as it is, `true`/`false`, a number in its shortest form, arrays
and objects as compact JSON, or `None` for `null`.

### body_text

```rust
pub fn body_text(record: &LogRecordEntry) -> String
```

The text of a record's body; an absent body is empty.

### syslog_severity

```rust
pub fn syslog_severity(severity_number: i64) -> u8
```

The syslog severity (RFC 5424, 0 emergency to 7 debug) of an OTel
severity number: 7 for TRACE and DEBUG, 6 for INFO or unset, 4 for
WARN, 3 for ERROR, 2 for FATAL.

### level_name

```rust
pub fn level_name(record: &LogRecordEntry) -> String
```

The lower-case level name of a record: its severity text, else the
name of its severity number's range (`trace` to `fatal`, `unknown`).

### record_time

```rust
pub fn record_time(record: &LogRecordEntry) -> u64
```

A record's time in nanoseconds: its own, else when the host saw it.

### epoch_seconds

```rust
pub fn epoch_seconds(nanos: u64) -> f64
```

Seconds since the Unix epoch with millisecond precision, as Splunk HEC
and GELF take a timestamp.

### loki_label_name

```rust
pub fn loki_label_name(name: &str) -> String
```

A name made safe for a Loki label or structured metadata key: every
character outside `[A-Za-z0-9_]` becomes `_`, and a leading digit gets
a `_` before it; `_` for an empty name.

### loki_push

```rust
pub fn loki_push(doc: &RecordsDocument, options: &LokiOptions) -> Value
```

Turns a records document into a Loki push request (JSON).

Each record becomes one line (its body text) in the stream of its
labels: `service_name` from the resource, `level` and any of
`options.labels` the record or resource carries. Other attributes,
`trace_id`, `span_id` and `scope_name` go into structured metadata.

#### Returns

`{"streams": [...]}`, streams in order of their first record.

### hec_events

```rust
pub fn hec_events(doc: &RecordsDocument, options: &HecOptions) -> Vec<Value>
```

Turns a records document into Splunk HEC events, one per record.

`fields` carries `severity` (the level name), `trace_id`, `span_id`,
`scope` and every attribute that is not `null`, each as text. Join them
with [`hec_body`](#hec_body).

### hec_body

```rust
pub fn hec_body(events: &[Value]) -> String
```

Joins HEC events into one request body, one JSON object per line.

### syslog_sd_name

```rust
pub fn syslog_sd_name(name: &str) -> String
```

An SD-NAME: printable US-ASCII except `=`, space, `]` and `"`, at most
32 characters; others become `_`; `_` for an empty name.

### syslog_timestamp

```rust
pub fn syslog_timestamp(nanos: u64) -> String
```

An RFC 3339 UTC time with microseconds, as RFC 5424 takes it
(`YYYY-MM-DDTHH:MM:SS.ffffffZ`).

### syslog_line

```rust
pub fn syslog_line(
    record: &LogRecordEntry,
    resource: &Attributes,
    options: &SyslogOptions,
) -> Result<String, RecordsError>
```

Formats one record as an RFC 5424 syslog message.

`<PRI>1 TIMESTAMP HOSTNAME APP-NAME - MSGID [SD] MSG`: one structured
data element with `trace_id`, `span_id`, `scope` and each attribute
(names made safe by [`syslog_sd_name`](#syslog_sd_name)); MSG the body text. A message
longer than `max_bytes` loses the end of MSG, then the structured data
if the header leaves no room for it. Frame it with [`syslog_frame`](#syslog_frame).

#### Errors

[`RecordsError::Option`](#recordserror) when `facility` is above 23 or `max_bytes` is
below [`SYSLOG_MIN_MAX_BYTES`](#syslog_min_max_bytes).

### syslog_frame

```rust
pub fn syslog_frame(line: &str) -> Vec<u8>
```

Frames a syslog message for a stream (RFC 6587 octet counting, as RFC
5425 requires over TLS): its length in bytes, a space, the message.

### gelf_field_name

```rust
pub fn gelf_field_name(name: &str) -> String
```

A GELF additional field name for an attribute, with its leading `_`:
characters outside `[A-Za-z0-9_.-]` become `_`; `id` (GELF reserves
`_id`) becomes `id_`.

### gelf_message

```rust
pub fn gelf_message(
    record: &LogRecordEntry,
    resource: &Attributes,
    options: &GelfOptions,
) -> Value
```

Formats one record as a GELF 1.1 message.

Additional fields: `_trace_id`, `_span_id`, `_scope`, `_severity` (the
level name) and each attribute, numbers as numbers and anything else as
text ([`gelf_field_name`](#gelf_field_name) names them).

## Constants

### SYSLOG_DEFAULT_MAX_BYTES

```rust
pub const SYSLOG_DEFAULT_MAX_BYTES: usize = 8192;
```

Default [`SyslogOptions::max_bytes`](#syslogoptions), what RFC 5425 receivers should take.

### SYSLOG_MIN_MAX_BYTES

```rust
pub const SYSLOG_MIN_MAX_BYTES: usize = 480;
```

Smallest [`SyslogOptions::max_bytes`]: room for the header.

### SYSLOG_DEFAULT_SD_ID

```rust
pub const SYSLOG_DEFAULT_SD_ID: &str = "bookclerk@32473";
```

Default SD-ID (32473 is the private enterprise number for documentation).
