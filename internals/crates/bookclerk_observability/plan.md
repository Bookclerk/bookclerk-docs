# bookclerk_observability::plan

The settings document resolved against the destination plugins running
on this node.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DestinationKey`](#destinationkey) | struct | A destination plugin instance, by its stable instance id. |
| [`RunningDestination`](#runningdestination) | struct | A destination plugin instance running here, as `Plan::resolve` finds it by name. |
| [`DestinationPlan`](#destinationplan) | struct | One destination and what it receives. |
| [`Plan`](#plan) | struct | What the tap records and where it goes, for one node. |

## Structs

### DestinationKey

```rust
pub struct DestinationKey(pub String);
```

A destination plugin instance, by its stable instance id.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### RunningDestination

```rust
pub struct RunningDestination {
    pub key: DestinationKey,
    pub manifest: ObservabilityManifest,
}
```

A destination plugin instance running here, as [`Plan::resolve`](#planresolve) finds
it by name.

**Fields**

- `key`: Its instance id.
- `manifest`: Its plugin's `[observability]` table.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DestinationPlan

```rust
pub struct DestinationPlan {
    pub key: DestinationKey,
    pub name: String,
    pub manifest: ObservabilityManifest,
    pub options: DestinationOptions,
    pub logs: bool,
    pub traces: bool,
    pub metrics: Option<TemporalityKind>,
    pub data_points: bool,
    pub tail: bool,
}
```

One destination and what it receives.

**Fields**

- `key`: Its instance id.
- `name`: The name the settings document gives it.
- `manifest`: Its plugin's `[observability]` table.
- `options`: Its options from the settings document.
- `logs`: Whether it receives logs.
- `traces`: Whether it receives traces.
- `metrics`: The temporality it receives metrics in, when it receives metrics.
- `data_points`: Whether it receives plugins' custom data points as written: only a
  local store does, while `metrics.persist` and `metrics.datasets` are
  on.
- `tail`: Whether it is a tail consumer: it receives every finished unit of
  work with its logs, unsampled.

Implements: `Clone`, `Debug`, `PartialEq`

### Plan

```rust
pub struct Plan {
    pub level: LogLevel,
    pub directives: Vec<TargetDirective>,
    pub logs_rate: f64,
    pub traces_rate: f64,
    pub invocation_logs: bool,
    pub metrics_interval: Option<u32>,
    pub built_in_metrics: bool,
    pub dataset_metrics: bool,
    pub dataset_points: bool,
    pub destinations: Vec<DestinationPlan>,
    pub resource: ResourceBase,
}
```

What the tap records and where it goes, for one node.

**Fields**

- `level`: Least severe level kept, before `directives`.
- `directives`: Per-target overrides, longest prefix first.
- `logs_rate`: Share of units of work whose logs are kept.
- `traces_rate`: Share of traces kept.
- `invocation_logs`: Whether invocation logs are written.
- `metrics_interval`: Seconds between metrics collections, when metrics are collected.
- `built_in_metrics`: Whether built-in metrics are recorded.
- `dataset_metrics`: Whether plugins' custom data points become metrics.
- `dataset_points`: Whether some destination (a local store) keeps custom data points
  as written, whether or not they also become metrics.
- `destinations`: The destinations that receive something.
- `resource`: OTel resource facts about this node.

#### Plan::off

```rust
pub fn off(resource: ResourceBase) -> Self
```

A plan that records and sends nothing.

#### Plan::resolve

```rust
pub fn resolve(
    settings: &ObservabilitySettingsV1,
    resource: ResourceBase,
    find: impl Fn(&str) -> Option<RunningDestination>,
    stores: &[(String, RunningDestination)],
) -> (Self, Vec<String>)
```

Resolves `settings` against the destination instances running here.

A name with no running instance here is left out (it may run on
another node), as is a signal the instance's plugin does not carry.

##### Arguments

* `settings` - The validated settings document.
* `resource` - OTel resource facts about this node.
* `find` - The running destination instance a name refers to.
* `stores` - The local stores (`[observability] store = true`)
  running here, each by its destination name. Every signal whose
  `persist` setting is on goes to each of them, named in the
  document or not.

##### Returns

The plan, and one line per destination name left out and why.

#### Plan::sends_logs

```rust
pub fn sends_logs(&self) -> bool
```

Whether any destination receives logs.

#### Plan::sends_tail

```rust
pub fn sends_tail(&self) -> bool
```

Whether any destination is a tail consumer.

#### Plan::sends_traces

```rust
pub fn sends_traces(&self) -> bool
```

Whether any destination receives traces.

#### Plan::admits

```rust
pub fn admits(&self, level: Level, target: &str) -> bool
```

Whether a log at `level` from `target` passes the level filter.

Implements: `Clone`, `Debug`, `PartialEq`
