# bookclerk_config::report_telemetry

The telemetry section of a diagnostics report: per-minute totals of the
units of work this process finished, and the failed and slowest ones.

The ring of log lines a report carries covers seconds when the process
is busy, and holds no durations. This window covers the last
[`WINDOW_MINUTES`](#window_minutes) minutes instead, at a cost of one short lock per
finished unit of work (a web request, a job, an event delivery, a
scheduled pass or a plugin call; see [`crate::invocation`](invocation.md)).

It keeps only what the built-in metrics keep as dimensions: the kind,
the outcome, the plugin key, the plugin method, the route template, the
job kind, the service and the HTTP status. Never a path, title, user or
account. Every string is redacted again when a report takes a snapshot.

[`crate::telemetry_tap::TapSpanProcessor`](telemetry_tap.md#tapspanprocessor) feeds it whether or not
observability is on, so a report has it even with no destination, but
only while reports can be sent ([`set_recording`](#set_recording)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ReportTelemetry`](#reporttelemetry) | struct | The section a report carries under `telemetry`. |
| [`MinuteRow`](#minuterow) | struct | The units of work that ended within one minute. |
| [`SeriesRow`](#seriesrow) | struct | Totals of one series (one combination of the dimensions) in a minute. |
| [`UnitRow`](#unitrow) | struct | One unit of work, with the ids that find its trace in the log lines. |
| [`operation`](#operation) | function | What a unit ran, by kind: `METHOD /route/{template}` for a web request, the method for a plugin call, the job kind for a job, and the service for a scheduled pass. Event deliveries have none (their plugin says it). |
| [`set_recording`](#set_recording) | function | Starts or stops recording (the diagnostics handle follows `diagnostics.share_reports` with it). Stopping empties the window, and units handed over while it was off are never added. |
| [`generation`](#generation) | function | The recorder's current generation: it changes each time recording starts or stops, so an upload that read it before copying the window can tell, just before it sends, whether sharing was turned off (or off and on again) since. |
| [`record`](#record) | function | Counts a finished span when it ends a unit of work and reports can be sent; any other span is ignored. |
| [`snapshot`](#snapshot) | function | The section for a report sent now, or `None` when no unit of work ended in the last `WINDOW_MINUTES` minutes. The window is copied under its lock; the section is built after the lock is released. |
| [`WINDOW_MINUTES`](#window_minutes) | constant | Minutes the window covers, the current one included. |
| [`MAX_SERIES_PER_MINUTE`](#max_series_per_minute) | constant | Most series one minute keeps; units past it only count as overflow. |
| [`MAX_FAILED_UNITS`](#max_failed_units) | constant | Most failed units (any outcome but `ok`) kept, newest first. |
| [`MAX_SLOWEST_UNITS`](#max_slowest_units) | constant | Most of the slowest units kept. |
| [`MAX_TELEMETRY_BYTES`](#max_telemetry_bytes) | constant | Most bytes the section's JSON may take in a report. Over it, the oldest minutes are left out first, then the oldest units. |

## Structs

### ReportTelemetry

```rust
pub struct ReportTelemetry {
    pub interval_ms: u64,
    pub minutes: Vec<MinuteRow>,
    pub failed: Vec<UnitRow>,
    pub slowest: Vec<UnitRow>,
    pub trimmed: bool,
}
```

The section a report carries under `telemetry`.

**Fields**

- `interval_ms`: Milliseconds one row of [`Self::minutes`](#reporttelemetry) covers (60 000).
- `minutes`: One row per minute that finished any unit of work, oldest first.
- `failed`: Units that did not end `ok`, newest first.
- `slowest`: The slowest units in the window, slowest first.
- `trimmed`: Whether failed or slowest rows were left out to keep the section
  within [`MAX_TELEMETRY_BYTES`](#max_telemetry_bytes), so an empty failed list does not mean
  every unit ended `ok`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`

### MinuteRow

```rust
pub struct MinuteRow {
    pub start_unix_ms: u64,
    pub series: Vec<SeriesRow>,
    pub overflow: u64,
}
```

The units of work that ended within one minute.

**Fields**

- `start_unix_ms`: Start of the minute, Unix milliseconds.
- `series`: One row per series, most units first.
- `overflow`: Units that ended this minute in a series past
  [`MAX_SERIES_PER_MINUTE`](#max_series_per_minute); they are in no row.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`

### SeriesRow

```rust
pub struct SeriesRow {
    pub kind: &'static str,
    pub outcome: &'static str,
    pub plugin: Option<String>,
    pub op: Option<String>,
    pub status: Option<u16>,
    pub count: u64,
    pub total_ms: u64,
    pub max_ms: u64,
    pub p50_ms: u64,
    pub p95_ms: u64,
}
```

Totals of one series (one combination of the dimensions) in a minute.

**Fields**

- `kind`: What kind of unit: `request`, `job`, `event`, `scheduled` or
  `plugin_call`.
- `outcome`: How they ended: `ok`, `exception`, `canceled` or `exceededDeadline`.
- `plugin`: The plugin key, for plugin calls and event deliveries.
- `op`: What ran (see [`operation`](#operation)).
- `status`: The HTTP status of web requests.
- `count`: Units in the series; at least 1.
- `total_ms`: Their summed duration, milliseconds.
- `max_ms`: The longest one, milliseconds.
- `p50_ms`: Median duration, milliseconds: the upper bound of the bucket it
  falls in, never above [`Self::max_ms`](#seriesrow).
- `p95_ms`: 95th percentile duration, milliseconds, estimated like
  [`Self::p50_ms`](#seriesrow).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`

### UnitRow

```rust
pub struct UnitRow {
    pub end_unix_ms: u64,
    pub kind: &'static str,
    pub outcome: &'static str,
    pub plugin: Option<String>,
    pub op: Option<String>,
    pub status: Option<u16>,
    pub duration_ms: u64,
    pub trace_id: String,
    pub span_id: String,
}
```

One unit of work, with the ids that find its trace in the log lines.

**Fields**

- `end_unix_ms`: When it ended, Unix milliseconds.
- `kind`: What kind of unit (as [`SeriesRow::kind`](#seriesrow)).
- `outcome`: How it ended (as [`SeriesRow::outcome`](#seriesrow)).
- `plugin`: The plugin key, when it has one.
- `op`: What ran (see [`operation`](#operation)).
- `status`: The HTTP status of a web request.
- `duration_ms`: How long it took, milliseconds.
- `trace_id`: Its trace id, 32 lower-case hex digits.
- `span_id`: Its span id, 16 lower-case hex digits.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`

## Functions

### operation

```rust
pub fn operation(kind: InvocationKind, span: &SpanData) -> Option<String>
```

What a unit ran, by kind: `METHOD /route/{template}` for a web request,
the method for a plugin call, the job kind for a job, and the service
for a scheduled pass. Event deliveries have none (their plugin says it).

#### Arguments

* `kind` - The unit's kind.
* `span` - The span that ended it.

#### Returns

The operation, or `None` when the span recorded none.

### set_recording

```rust
pub fn set_recording(on: bool)
```

Starts or stops recording (the diagnostics handle follows
`diagnostics.share_reports` with it). Stopping empties the window, and
units handed over while it was off are never added.

#### Arguments

* `on` - Whether reports can be sent from now on.

### generation

```rust
pub fn generation() -> u64
```

The recorder's current generation: it changes each time recording
starts or stops, so an upload that read it before copying the window
can tell, just before it sends, whether sharing was turned off (or off
and on again) since.

### record

```rust
pub fn record(span: &SpanData)
```

Counts a finished span when it ends a unit of work and reports can be
sent; any other span is ignored.

#### Arguments

* `span` - The finished span, as the OpenTelemetry SDK hands it over.

### snapshot

```rust
pub fn snapshot() -> Option<ReportTelemetry>
```

The section for a report sent now, or `None` when no unit of work ended
in the last [`WINDOW_MINUTES`](#window_minutes) minutes. The window is copied under its
lock; the section is built after the lock is released.

## Constants

### WINDOW_MINUTES

```rust
pub const WINDOW_MINUTES: u64 = 15;
```

Minutes the window covers, the current one included.

### MAX_SERIES_PER_MINUTE

```rust
pub const MAX_SERIES_PER_MINUTE: usize = 96;
```

Most series one minute keeps; units past it only count as overflow.

### MAX_FAILED_UNITS

```rust
pub const MAX_FAILED_UNITS: usize = 30;
```

Most failed units (any outcome but `ok`) kept, newest first.

### MAX_SLOWEST_UNITS

```rust
pub const MAX_SLOWEST_UNITS: usize = 20;
```

Most of the slowest units kept.

### MAX_TELEMETRY_BYTES

```rust
pub const MAX_TELEMETRY_BYTES: usize = _;
```

Most bytes the section's JSON may take in a report. Over it, the oldest
minutes are left out first, then the oldest units.
