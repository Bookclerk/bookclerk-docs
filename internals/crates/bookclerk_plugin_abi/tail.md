# bookclerk_plugin_abi::tail

Tail items: the body of an `ObservabilityDestination.tail` batch.

A tail consumer (Cloudflare's Tail Workers, adapted) receives every
finished unit of work, a request, job, event delivery, scheduled pass or
plugin call, with the logs and exceptions recorded while it ran. The
host builds the items from the logs and spans it already taps, after
redaction; a batch body is a JSON array of [`TailItem`](#tailitem), whatever the
destination's encoding. The field names follow Cloudflare's `TailItem`
(`scriptName`, `event`, `eventTimestamp`, `logs`, `exceptions`,
`outcome`) where Bookclerk has the same thing.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TailItem`](#tailitem) | struct | One finished unit of work and what it logged. |
| [`TailEvent`](#tailevent) | struct | What started a unit of work; only the fields its kind has are set. |
| [`TailLog`](#taillog) | struct | One log line of a tail item. |
| [`TailException`](#tailexception) | struct | One error of a tail item. |
| [`TailEventKind`](#taileventkind) | enum | The kinds of work a tail item describes. |
| [`TailOutcome`](#tailoutcome) | enum | How a unit of work ended, in Cloudflare's words. |
| [`MAX_TAIL_ITEM_LOGS`](#max_tail_item_logs) | constant | Most log lines one tail item carries; later lines are dropped and the item is marked `TailItem::truncated`. |
| [`TAIL_HOST_SCRIPT_NAME`](#tail_host_script_name) | constant | `scriptName` of work the host itself ran (requests, jobs, passes). |

## Structs

### TailItem

```rust
pub struct TailItem {
    pub script_name: String,
    pub event: TailEvent,
    pub event_timestamp: u64,
    pub wall_time_ms: u64,
    pub outcome: TailOutcome,
    pub logs: Vec<TailLog>,
    pub exceptions: Vec<TailException>,
    pub trace_id: String,
    pub span_id: String,
    pub truncated: bool,
}
```

One finished unit of work and what it logged.

**Fields**

- `script_name`: Who ran it: [`TAIL_HOST_SCRIPT_NAME`](#tail_host_script_name) for the host, or the plugin's
  key for a plugin call.
- `event`: What started it.
- `event_timestamp`: When it started, in milliseconds since the Unix epoch.
- `wall_time_ms`: How long it ran, in milliseconds.
- `outcome`: How it ended.
- `logs`: The log lines recorded while it ran, oldest first, at most
  [`MAX_TAIL_ITEM_LOGS`](#max_tail_item_logs).
- `exceptions`: The errors it ended with or logged at `ERROR`, oldest first.
- `trace_id`: The W3C trace id, 32 lower-case hex digits.
- `span_id`: The span id of the unit of work, 16 lower-case hex digits.
- `truncated`: `true` when logs were dropped to keep the item within its caps.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### TailEvent

```rust
pub struct TailEvent {
    pub kind: TailEventKind,
    pub method: Option<String>,
    pub route: Option<String>,
    pub status: Option<u16>,
    pub job_kind: Option<String>,
    pub event_type: Option<String>,
    pub service: Option<String>,
    pub plugin: Option<String>,
    pub rpc_method: Option<String>,
}
```

What started a unit of work; only the fields its kind has are set.

**Fields**

- `kind`: The kind of work.
- `method`: The HTTP method of a request.
- `route`: The matched route template of a request (never the raw path).
- `status`: The HTTP status a request answered.
- `job_kind`: The kind of a job.
- `event_type`: The type of a delivered event.
- `service`: The service a pass belongs to.
- `plugin`: The plugin a delivery or call went to.
- `rpc_method`: The plugin method a call ran (Cloudflare's `rpcMethod`).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TailLog

```rust
pub struct TailLog {
    pub timestamp: u64,
    pub level: String,
    pub message: String,
    pub fields: Map<String, Value>,
}
```

One log line of a tail item.

**Fields**

- `timestamp`: When it was logged, in milliseconds since the Unix epoch.
- `level`: `TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR`.
- `message`: The message, after redaction.
- `fields`: The line's structured fields, after redaction.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### TailException

```rust
pub struct TailException {
    pub timestamp: u64,
    pub name: String,
    pub message: String,
}
```

One error of a tail item.

**Fields**

- `timestamp`: When it happened, in milliseconds since the Unix epoch.
- `name`: The error's kind (`error.type`), or `Error` when it has none.
- `message`: The error's message, after redaction.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### TailEventKind

```rust
pub enum TailEventKind {
    Request,
    Job,
    Event,
    Scheduled,
    PluginCall,
}
```

The kinds of work a tail item describes.

**Variants**

- `Request`: An HTTP request to the web API or the app.
- `Job`: A queued job.
- `Event`: One event delivered to one plugin.
- `Scheduled`: One pass of a background service or the scheduler.
- `PluginCall`: One call into a plugin.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TailOutcome

```rust
pub enum TailOutcome {
    Ok,
    Exception,
    ExceededDeadline,
    Canceled,
}
```

How a unit of work ended, in Cloudflare's words.

**Variants**

- `Ok`: It finished.
- `Exception`: It failed.
- `ExceededDeadline`: It ran past its deadline.
- `Canceled`: It was cancelled.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Constants

### MAX_TAIL_ITEM_LOGS

```rust
pub const MAX_TAIL_ITEM_LOGS: usize = 1_000;
```

Most log lines one tail item carries; later lines are dropped and the
item is marked [`TailItem::truncated`](#tailitem).

### TAIL_HOST_SCRIPT_NAME

```rust
pub const TAIL_HOST_SCRIPT_NAME: &str = "bookclerkd";
```

`scriptName` of work the host itself ran (requests, jobs, passes).
