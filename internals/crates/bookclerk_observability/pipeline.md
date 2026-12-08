# bookclerk_observability::pipeline

The pipeline from the tap to destination plugins.

The tap hands each log and finished span to [`Pipeline`](#pipeline), which samples
and filters it against the current [`Plan`](plan.md#plan) and copies it, at each
destination's redaction level, into a bounded in-memory lane per
destination and signal. One task per lane cuts batches to the plugin's
declared limits, encodes them once and sends them in order, one in
flight at a time. Nothing is written to the database: sending is best
effort with no backlog, and a lane that fills drops its oldest records
and reports how many in its next batch.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Sender`](#sender) | trait | Where batches go: the daemon's bridge to destination plugin instances. |
| [`Pipeline`](#pipeline) | struct | The host's observability pipeline. Install it as the tap's sink with `bookclerk_config::telemetry_tap::install_sink`. |
| [`LANE_BUFFER_BYTES`](#lane_buffer_bytes) | constant | Bytes a lane holds before it drops its oldest records: 8 MiB. |
| [`HOLD_WHILE_ASLEEP`](#hold_while_asleep) | constant | Longest a batch for a sleeping destination is held before it is sent anyway, waking the plugin. |
| [`MAX_ATTEMPTS`](#max_attempts) | constant | Most sends of one batch. |
| [`MAX_RETRY_AGE`](#max_retry_age) | constant | Oldest a batch's records may be for it to be sent again. |
| [`SEND_GUARD`](#send_guard) | constant | Longest the pipeline waits for one send, waking the plugin included: twice the ABI's call deadline, which the plugin host enforces on the handler call itself. |
| [`SHUTDOWN_FLUSH`](#shutdown_flush) | constant | Longest shutdown waits for lanes to empty. |

## Traits

### Sender

```rust
pub trait Sender: Send + Sync + 'static {
    fn send<'life0, 'life1, 'async_trait>(
        &'life0 self,
        destination: &'life1 DestinationKey,
        batch: ObservabilityBatch,
    ) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome, PluginError>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn is_awake(&self, destination: &DestinationKey) -> bool;
}
```

Where batches go: the daemon's bridge to destination plugin instances.

#### Sender::send

```rust
fn send<'life0, 'life1, 'async_trait>(
    &'life0 self,
    destination: &'life1 DestinationKey,
    batch: ObservabilityBatch,
) -> Pin<Box<dyn Future<Output = Result<ObservabilityOutcome, PluginError>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Calls the instance's handler for `batch.signal` and returns its
answer, or the error of the call.

#### Sender::is_awake

```rust
fn is_awake(&self, destination: &DestinationKey) -> bool
```

Whether the instance's plugin is running now. A sleeping one gets
batches only when they are full or [`HOLD_WHILE_ASLEEP`](#hold_while_asleep) old.

## Structs

### Pipeline

```rust
pub struct Pipeline {
    /* private fields */
}
```

The host's observability pipeline. Install it as the tap's sink with
[`bookclerk_config::telemetry_tap::install_sink`](../bookclerk_config/telemetry_tap.md#install_sink).

#### Pipeline::start

```rust
pub fn start(sender: Arc<dyn Sender>, resource: ResourceBase) -> Self
```

A pipeline that sends nothing until [`Self::apply`](#pipelineapply) gives it a plan,
with its metrics collector started. Call inside a Tokio runtime.

#### Pipeline::plan

```rust
pub fn plan(&self) -> Arc<Plan>
```

The plan in effect.

#### Pipeline::apply

```rust
pub fn apply(&self, plan: Plan)
```

Puts `plan` in effect: lanes for destinations it no longer names are
retired (what they hold is still sent), new ones are started and
kept ones take its limits.

#### Pipeline::shutdown

```rust
pub async fn shutdown(&self)
```

Sends what the lanes hold for at most [`SHUTDOWN_FLUSH`](#shutdown_flush), then stops
accepting records.

Implements: `Clone`, `Debug`, `TelemetrySink`

## Constants

### LANE_BUFFER_BYTES

```rust
pub const LANE_BUFFER_BYTES: usize = _;
```

Bytes a lane holds before it drops its oldest records: 8 MiB.

### HOLD_WHILE_ASLEEP

```rust
pub const HOLD_WHILE_ASLEEP: Duration = _;
```

Longest a batch for a sleeping destination is held before it is sent
anyway, waking the plugin.

### MAX_ATTEMPTS

```rust
pub const MAX_ATTEMPTS: u32 = 5;
```

Most sends of one batch.

### MAX_RETRY_AGE

```rust
pub const MAX_RETRY_AGE: Duration = _;
```

Oldest a batch's records may be for it to be sent again.

### SEND_GUARD

```rust
pub const SEND_GUARD: Duration = _;
```

Longest the pipeline waits for one send, waking the plugin included:
twice the ABI's call deadline, which the plugin host enforces on the
handler call itself.

### SHUTDOWN_FLUSH

```rust
pub const SHUTDOWN_FLUSH: Duration = _;
```

Longest shutdown waits for lanes to empty.
