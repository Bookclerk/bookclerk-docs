# bookclerk_plugin_host::metrics_dataset

Host-served `[[metrics.datasets]]` bindings: a plugin writes data
points (Workers Analytics Engine's `writeDataPoint`) and the host turns
them into metrics.

A binding is handed out only when the manifest declares it and the
operator approved `metrics:<BINDING>`. Each call is checked against the
per-point limits and the per-call cap (the SDKs also count an
invocation's calls; the host bounds the rest with the per-minute
sampling below). Blobs past the declared names are dropped; text blobs
are redacted like any log field; byte blobs become lowercase hex. The points then go to the
observability tap ([`bookclerk_config::telemetry_tap`](../bookclerk_config/telemetry_tap.md)), which the daemon's
pipeline aggregates into OTLP metrics, or nowhere when no metrics
destination wants them.

One session keeps [`DATA_POINTS_PER_MINUTE`](../bookclerk_plugin_abi/metrics_datasets.md#data_points_per_minute) points a minute in full.
Past that it keeps an equitable sample per index (the point's sampling
key, never sent as an attribute): every index gets a fair share of the
minute, and a busy index keeps one point in each run of a power-of-two
interval, which the kept point carries as its weight. A hard cap of
[`HARD_CAP_FACTOR`](#hard_cap_factor) times the budget drops the rest of the minute.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HostDatasets`](#hostdatasets) | struct | The granted `[[metrics.datasets]]` bindings of one session. |
| [`HARD_CAP_FACTOR`](#hard_cap_factor) | constant | Past this many times `DATA_POINTS_PER_MINUTE`, the rest of the minute is dropped rather than sampled. |

## Structs

### HostDatasets

```rust
pub struct HostDatasets {
    /* private fields */
}
```

The granted `[[metrics.datasets]]` bindings of one session.

#### HostDatasets::new

```rust
pub fn new(
    plugin_key: &str,
    manifest: &PluginManifest,
    grant: &PluginGrant,
) -> Option<Self>
```

The bindings `grant` approves for `manifest`.

##### Arguments

* `plugin_key` - The plugin key, sent as the `bookclerk.plugin`
  attribute.
* `manifest` - The installed manifest.
* `grant` - The effective grant.

##### Returns

`None` when no dataset is declared and approved.

#### HostDatasets::bindings

```rust
pub fn bindings(&self) -> Vec<(String, Arc<dyn MetricsDataset>)>
```

One binding per granted dataset, by binding name.

Implements: `Clone`

## Constants

### HARD_CAP_FACTOR

```rust
pub const HARD_CAP_FACTOR: u32 = 4;
```

Past this many times [`DATA_POINTS_PER_MINUTE`](../bookclerk_plugin_abi/metrics_datasets.md#data_points_per_minute), the rest of the minute
is dropped rather than sampled.
