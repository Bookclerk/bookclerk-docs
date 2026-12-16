# bookclerk_observability::settings

The library's observability settings document (`core.observability`).

One library-wide document, shaped like the `observability` block of a
Cloudflare Workers Wrangler file, says which signals are recorded and
which observability destinations receive them. It lives in the database
like all other configuration; there is no TOML table or environment
variable for it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ObservabilitySettingsV1`](#observabilitysettingsv1) | struct | Typed `core.observability` document, schema version 1. |
| [`TailConsumer`](#tailconsumer) | struct | One tail consumer (`tail_consumers` entry), shaped as Wrangler's. |
| [`LogsSettings`](#logssettings) | struct | The logs signal: invocation logs, custom logs and errors. |
| [`TracesSettings`](#tracessettings) | struct | The traces signal: spans of the host's units of work. |
| [`MetricsSettings`](#metricssettings) | struct | The metrics signal: built-in metrics collected every interval. |
| [`DestinationOptions`](#destinationoptions) | struct | Options for one destination. |
| [`InvalidSettings`](#invalidsettings) | struct | A rejected settings document. |
| [`TargetDirective`](#targetdirective) | struct | One parsed `logs.targets` directive. |
| [`DestinationsByName`](#destinationsbyname) | struct | Destination instances by destination name, with the names more than one instance answers to set apart: a route to such a name is ambiguous, so it reaches neither instance. |
| [`MetricsDestination`](#metricsdestination) | enum | One entry of `metrics.destinations`. |
| [`Temporality`](#temporality) | enum | Metrics temporality a destination entry asks for. |
| [`Redaction`](#redaction) | enum | Redaction level of one destination. |
| [`LogLevel`](#loglevel) | enum | A log severity, least to most severe. |
| [`parse_directive`](#parse_directive) | function | Parses one `target=level` directive. |
| [`destination_name`](#destination_name) | function | The destination name of a plugin instance: its display name, or its plugin's id for the default instance (which has none). |
| [`check_destinations`](#check_destinations) | function | Refuses a document that names a destination no installed observability destination instance answers to, or routes a signal to one whose plugin does not carry it. |
| [`parse_settings`](#parse_settings) | function | Parses and validates a settings document as an operator or the database hands it over: JSON with only the documented keys, none repeated, inside the document's bounds. |
| [`OBSERVABILITY_NAMESPACE`](#observability_namespace) | constant | Namespace of the library-scoped observability document. |
| [`OBSERVABILITY_SCHEMA_VERSION`](#observability_schema_version) | constant | Schema version of `ObservabilitySettingsV1`. |
| [`MIN_METRICS_INTERVAL_SECS`](#min_metrics_interval_secs) | constant | Fewest seconds between two metrics collections. |
| [`MAX_METRICS_INTERVAL_SECS`](#max_metrics_interval_secs) | constant | Most seconds between two metrics collections. |
| [`MAX_SIGNAL_DESTINATIONS`](#max_signal_destinations) | constant | Most destinations one signal may name. |
| [`MAX_TARGET_DIRECTIVES`](#max_target_directives) | constant | Most `logs.targets` directives. |
| [`MAX_DESTINATION_OPTIONS`](#max_destination_options) | constant | Most entries in the `destinations` options table. |
| [`MAX_NAME_BYTES`](#max_name_bytes) | constant | Longest destination name, service name or environment, in bytes. |
| [`SETTING_KEYS`](#setting_keys) | constant | The keys `ObservabilitySettingsV1::set_key` accepts, besides `destinations.<name>.<option>`. |

## Structs

### ObservabilitySettingsV1

```rust
pub struct ObservabilitySettingsV1 {
    pub enabled: bool,
    pub head_sampling_rate: f64,
    pub logs: LogsSettings,
    pub traces: TracesSettings,
    pub metrics: MetricsSettings,
    pub tail_consumers: Vec<TailConsumer>,
    pub destinations: BTreeMap<String, DestinationOptions>,
}
```

Typed `core.observability` document, schema version 1.

Every field has a default, so `{}` is a valid document: observability
off, nothing sent anywhere.

**Fields**

- `enabled`: Master switch. While `false` nothing is recorded for any destination,
  whatever the signal blocks say.
- `head_sampling_rate`: Share of units of work (0.0 to 1.0) whose logs and traces are kept,
  unless a signal sets its own rate.
- `logs`: The logs signal.
- `traces`: The traces signal.
- `metrics`: The metrics signal.
- `tail_consumers`: Tail consumers, as Wrangler's `tail_consumers`: destinations that
  receive every finished unit of work with the logs and exceptions
  recorded while it ran. Head sampling does not apply; the logs level
  filter does. Delivery is bounded: an item keeps at most 1,000 lines
  and fits the plugin's `max_record_bytes`, so lines and exceptions
  can be cut (the item is then marked `truncated`), and an item too
  large even without them is dropped.
- `destinations`: Per-destination options, keyed by destination name. A destination
  with no entry uses `DestinationOptions::default`.

#### ObservabilitySettingsV1::validate

```rust
pub fn validate(&self) -> Result<(), InvalidSettings>
```

Rejects values outside the document's bounds.

Destination names are only checked for shape here; whether a name
matches a destination plugin instance that carries the signal is
checked by the caller, which knows the installed plugins.

##### Errors

Returns an error naming the first field out of range.

#### ObservabilitySettingsV1::options_for

```rust
pub fn options_for(&self, name: &str) -> DestinationOptions
```

The options for destination `name`, or the defaults.

#### ObservabilitySettingsV1::logs_rate

```rust
pub fn logs_rate(&self) -> f64
```

The logs sampling rate in effect.

#### ObservabilitySettingsV1::traces_rate

```rust
pub fn traces_rate(&self) -> f64
```

The traces sampling rate in effect.

#### ObservabilitySettingsV1::referenced_destinations

```rust
pub fn referenced_destinations(&self) -> BTreeSet<&str>
```

Every destination name the signal blocks reference, once each.

#### ObservabilitySettingsV1::set_key

```rust
pub fn set_key(&mut self, key: &str, value: &str) -> Result<(), InvalidSettings>
```

Sets one dotted key from text, as `bookclerk observability set`
takes it. Lists are comma-separated; an empty value clears a list or
an optional field. A metrics destination is `name` or
`name:delta` / `name:cumulative`. The result is not validated: call
[`Self::validate`](#observabilitysettingsv1validate) after.

##### Errors

Returns an error for an unknown key or a value of the wrong type.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`, `ToSchema`

### TailConsumer

```rust
pub struct TailConsumer {
    pub service: String,
}
```

One tail consumer (`tail_consumers` entry), shaped as Wrangler's.

**Fields**

- `service`: The destination name of the instance that receives the items; its
  plugin must carry the `tail` signal.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### LogsSettings

```rust
pub struct LogsSettings {
    pub enabled: bool,
    pub head_sampling_rate: Option<f64>,
    pub invocation_logs: bool,
    pub level: LogLevel,
    pub targets: Vec<String>,
    pub persist: bool,
    pub destinations: Vec<String>,
}
```

The logs signal: invocation logs, custom logs and errors.

**Fields**

- `enabled`: Whether logs are recorded at all.
- `head_sampling_rate`: Share of units of work whose logs are kept; the top-level rate when
  absent. Decided once per unit of work, so a kept invocation keeps
  every one of its logs.
- `invocation_logs`: Whether each finished unit of work (a web request, a job, an event
  delivery, a scheduled pass, a plugin call) writes one invocation log
  with its outcome and duration.
- `level`: Least severe level sent.
- `targets`: Per-target overrides of `level`, each `target=level` (for example
  `bookclerk_library::jobs=debug`); the longest matching target prefix
  wins.
- `persist`: Keep logs in the local store when one is deployed.
- `destinations`: Destination names that receive logs.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`, `ToSchema`

### TracesSettings

```rust
pub struct TracesSettings {
    pub enabled: bool,
    pub head_sampling_rate: Option<f64>,
    pub persist: bool,
    pub destinations: Vec<String>,
}
```

The traces signal: spans of the host's units of work.

**Fields**

- `enabled`: Whether traces are recorded at all.
- `head_sampling_rate`: Share of traces kept; the top-level rate when absent. Decided once
  per trace at its root span.
- `persist`: Keep traces in the local store when one is deployed.
- `destinations`: Destination names that receive traces.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`, `ToSchema`

### MetricsSettings

```rust
pub struct MetricsSettings {
    pub enabled: bool,
    pub interval: u32,
    pub built_in: bool,
    pub datasets: bool,
    pub persist: bool,
    pub destinations: Vec<MetricsDestination>,
}
```

The metrics signal: built-in metrics collected every interval.

Metrics have no head sampling: an aggregate costs the same however busy
the library is.

**Fields**

- `enabled`: Whether metrics are recorded at all.
- `interval`: Seconds between two collections, 10 to 3600.
- `built_in`: Whether the host's built-in metrics are recorded.
- `datasets`: Whether data points plugins write to their `[[metrics.datasets]]`
  bindings become metrics.
- `persist`: Keep metrics in the local store when one is deployed.
- `destinations`: Destinations that receive metrics: a bare name (cumulative
  temporality) or an object choosing the temporality.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### DestinationOptions

```rust
pub struct DestinationOptions {
    pub redaction: Redaction,
    pub service_name: Option<String>,
    pub environment: Option<String>,
    pub host_name: bool,
}
```

Options for one destination.

**Fields**

- `redaction`: How much is removed before records reach the destination.
- `service_name`: `service.name` sent to this destination; `bookclerkd` when absent.
- `environment`: `deployment.environment.name` sent to this destination, if any.
- `host_name`: Whether `host.name` is sent. Off by default: it can name a person's
  computer.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### InvalidSettings

```rust
pub struct InvalidSettings(pub String);
```

A rejected settings document.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### TargetDirective

```rust
pub struct TargetDirective {
    pub prefix: String,
    pub level: LogLevel,
}
```

One parsed `logs.targets` directive.

**Fields**

- `prefix`: Target prefix it applies to.
- `level`: Least severe level kept for that prefix.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DestinationsByName

```rust
pub struct DestinationsByName<T> {
    pub unique: BTreeMap<String, T>,
    pub ambiguous: BTreeSet<String>,
}
```

Destination instances by destination name, with the names more than one
instance answers to set apart: a route to such a name is ambiguous, so
it reaches neither instance.

**Fields**

- `unique`: Names exactly one instance answers to.
- `ambiguous`: Names two or more instances answer to.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `FromIterator<(String, T)>`, `PartialEq`

## Enums

### MetricsDestination

```rust
pub enum MetricsDestination {
    Name(String),
    Detailed { name: String, temporality: Option<Temporality> },
}
```

One entry of `metrics.destinations`.

**Variants**

- `Name`: A destination name; its plugin's declared temporality applies.
- `Detailed`: A destination name and the temporality it receives.
  - `name`: Destination name.
  - `temporality`: `cumulative` (Prometheus, Mimir, Grafana Cloud) or `delta`
    (Datadog, New Relic); the plugin's declared temporality when
    absent.

#### MetricsDestination::name

```rust
pub fn name(&self) -> &str
```

The destination name.

#### MetricsDestination::temporality

```rust
pub fn temporality(&self) -> Option<TemporalityKind>
```

The temporality this entry chooses, if it chooses one.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### Temporality

```rust
pub enum Temporality {
    Cumulative,
    Delta,
}
```

Metrics temporality a destination entry asks for.

**Variants**

- `Cumulative`: Running totals since the process started.
- `Delta`: Change since the previous collection.

#### Temporality::kind

```rust
pub fn kind(self) -> TemporalityKind
```

The manifest's spelling of this temporality.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### Redaction

```rust
pub enum Redaction {
    Secrets,
    Reports,
}
```

Redaction level of one destination.

**Variants**

- `Secrets`: Registered secrets, secret-looking fields and email addresses are
  removed; titles and paths are kept, as on stderr.
- `Reports`: Also hides titles, paths and account ids, as diagnostics reports do.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`, `ToSchema`

### LogLevel

```rust
pub enum LogLevel {
    Trace,
    Debug,
    Info,
    Warn,
    Error,
}
```

A log severity, least to most severe.

**Variants**

- `Trace`: Everything.
- `Debug`: Debug and above.
- `Info`: Info and above.
- `Warn`: Warnings and errors.
- `Error`: Errors only.

#### LogLevel::parse

```rust
pub fn parse(name: &str) -> Option<Self>
```

Parses a level name (`trace`, `debug`, `info`, `warn`, `error`).

#### LogLevel::admits

```rust
pub fn admits(self, level: Level) -> bool
```

Whether a `tracing` event at `level` passes this threshold.

#### LogLevel::of

```rust
pub fn of(level: Level) -> Self
```

The level of a `tracing` event.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `ToSchema`

## Functions

### parse_directive

```rust
pub fn parse_directive(raw: &str) -> Result<TargetDirective, InvalidSettings>
```

Parses one `target=level` directive.

#### Errors

Returns an error when the directive has no `=`, an empty or malformed
target, or an unknown level.

### destination_name

```rust
pub fn destination_name(display_name: &str, plugin_id: &str) -> String
```

The destination name of a plugin instance: its display name, or its
plugin's id for the default instance (which has none).

### check_destinations

```rust
pub fn check_destinations(
    settings: &ObservabilitySettingsV1,
    installed: &DestinationsByName<ObservabilityManifest>,
) -> Result<(), InvalidSettings>
```

Refuses a document that names a destination no installed observability
destination instance answers to, or routes a signal to one whose plugin
does not carry it.

#### Arguments

* `settings` - The document to check.
* `installed` - Each destination instance's `[observability]` table, by
  destination name, with the names several instances share.

#### Errors

Returns an error naming the first destination that does not fit.

### parse_settings

```rust
pub fn parse_settings(body: &[u8]) -> Result<ObservabilitySettingsV1, InvalidSettings>
```

Parses and validates a settings document as an operator or the
database hands it over: JSON with only the documented keys, none
repeated, inside the document's bounds.

#### Errors

Returns an error when the body is not such a document.

## Constants

### OBSERVABILITY_NAMESPACE

```rust
pub const OBSERVABILITY_NAMESPACE: &str = "core.observability";
```

Namespace of the library-scoped observability document.

### OBSERVABILITY_SCHEMA_VERSION

```rust
pub const OBSERVABILITY_SCHEMA_VERSION: i64 = 1;
```

Schema version of [`ObservabilitySettingsV1`](#observabilitysettingsv1).

### MIN_METRICS_INTERVAL_SECS

```rust
pub const MIN_METRICS_INTERVAL_SECS: u32 = 10;
```

Fewest seconds between two metrics collections.

### MAX_METRICS_INTERVAL_SECS

```rust
pub const MAX_METRICS_INTERVAL_SECS: u32 = 3600;
```

Most seconds between two metrics collections.

### MAX_SIGNAL_DESTINATIONS

```rust
pub const MAX_SIGNAL_DESTINATIONS: usize = 16;
```

Most destinations one signal may name.

### MAX_TARGET_DIRECTIVES

```rust
pub const MAX_TARGET_DIRECTIVES: usize = 64;
```

Most `logs.targets` directives.

### MAX_DESTINATION_OPTIONS

```rust
pub const MAX_DESTINATION_OPTIONS: usize = 64;
```

Most entries in the `destinations` options table.

### MAX_NAME_BYTES

```rust
pub const MAX_NAME_BYTES: usize = 128;
```

Longest destination name, service name or environment, in bytes.

### SETTING_KEYS

```rust
pub const SETTING_KEYS: &[&str] = _;
```

The keys [`ObservabilitySettingsV1::set_key`](#observabilitysettingsv1set_key) accepts, besides
`destinations.<name>.<option>`.
