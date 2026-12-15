# bookclerk_plugin_observability_store::settings

The store's settings, read from `CONFIG` and clamped to safe ranges.

| Item | Kind | Summary |
| --- | --- | --- |
| [`StoreSettings`](#storesettings) | struct | How the store keeps what it receives. |
| [`MAX_CACHE_MIB`](#max_cache_mib) | constant | Largest `cache_mib`: below the host's largest disk grant (4096 MiB), with room for the rest of the plugin's folder. |

## Structs

### StoreSettings

```rust
pub struct StoreSettings {
    pub page_out_seconds: u64,
    pub memory_mib: u64,
    pub logs_days: u64,
    pub spans_days: u64,
    pub metrics_days: u64,
    pub data_points_days: u64,
    pub logs_max_mib: u64,
    pub spans_max_mib: u64,
    pub metrics_max_mib: u64,
    pub data_points_max_mib: u64,
    pub cache_mib: u64,
    pub query_memory_mib: u64,
    pub memory_only: bool,
}
```

How the store keeps what it receives.

**Fields**

- `page_out_seconds`: Longest rows wait in memory before they are written, in seconds.
- `memory_mib`: Memory each table may hold before rows are written early, and the
  oldest dropped if writing fails, in MiB.
- `logs_days`: Days log records are kept.
- `spans_days`: Days spans are kept.
- `metrics_days`: Days metric data points are kept.
- `data_points_days`: Days plugins' custom data points are kept as written.
- `logs_max_mib`: Most MiB of log files kept; the oldest hours go first. 0 for no cap.
- `spans_max_mib`: Most MiB of span files kept; 0 for no cap.
- `metrics_max_mib`: Most MiB of metric files kept; 0 for no cap.
- `data_points_max_mib`: Most MiB of custom data point files kept; 0 for no cap.
- `cache_mib`: Local disk the store may fill with copies of files it read or
  wrote, in MiB; 0 turns the cache off. It counts toward the plugin's
  disk grant, so the default leaves room under the host's default
  grant of 512 MiB, and it never passes [`MAX_CACHE_MIB`](#max_cache_mib).
- `query_memory_mib`: Most decoded rows one query may hold, in MiB; its operators (sorts,
  joins, aggregates) may hold half as much again.
- `memory_only`: Keep records in memory only: nothing is written to the `FILES`
  bucket (none need be granted), and past `memory_mib` per table the
  oldest records are dropped.

#### StoreSettings::from_config

```rust
pub fn from_config(config: &[u8]) -> Self
```

Reads the settings from the `CONFIG` document, keeping the default
for a key that is missing or not an integer and clamping the rest.

#### StoreSettings::retention_days

```rust
pub fn retention_days(&self, table: Table) -> u64
```

Days `table` is kept.

#### StoreSettings::max_bytes

```rust
pub fn max_bytes(&self, table: Table) -> Option<u64>
```

Most bytes of `table`'s files kept, `None` for no cap.

#### StoreSettings::cache_bytes

```rust
pub fn cache_bytes(&self) -> u64
```

Bytes the local file cache may hold; 0 when it is off.

#### StoreSettings::query_decoded_bytes

```rust
pub fn query_decoded_bytes(&self) -> usize
```

Decoded bytes of rows one query may hold.

#### StoreSettings::query_operator_bytes

```rust
pub fn query_operator_bytes(&self) -> usize
```

Memory one query's operators may hold: half its rows' budget.

#### StoreSettings::memory_bytes

```rust
pub fn memory_bytes(&self) -> usize
```

Memory each table may hold, in bytes.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Constants

### MAX_CACHE_MIB

```rust
pub const MAX_CACHE_MIB: u64 = 3_072;
```

Largest `cache_mib`: below the host's largest disk grant (4096 MiB),
with room for the rest of the plugin's folder.
