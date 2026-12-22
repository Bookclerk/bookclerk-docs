# bookclerk_plugin_observability_store::store

The store: receives batches, pages them out, keeps retention and answers
queries.

One [`Store`](#store) lives for the guest process and survives a re-open, so the
rows in memory are not lost when the host opens the entrypoints again;
the host keeps a store resident for the same reason. A background tick
(see [`spawn_ticker`](#spawn_ticker)) pages out rows that have waited long enough and
deletes files past retention once an hour.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Store`](#store) | struct | A local observability store. |
| [`MaintenanceReport`](#maintenancereport) | struct | What one maintenance pass did. |
| [`StoreEntrypoint`](#storeentrypoint) | struct | The `observabilityDestination` entrypoint over a store. |
| [`now_ms`](#now_ms) | function | Milliseconds since the Unix epoch now. |
| [`random_id`](#random_id) | function | A fresh id for file keys: 64 random bits, so two replicas that start in the same instant still write and mark their files apart (a writer's id), and no two attempts at a merge write the same key. The bits come from the standard library's per-process hash keys, which it seeds from the operating system's random source. |
| [`spawn_ticker`](#spawn_ticker) | function | Runs `Store::tick` every `TICK` until the store is dropped. |
| [`TICK`](#tick) | constant | How often the background tick runs. |
| [`MAX_QUERY_FILE_BYTES`](#max_query_file_bytes) | constant | Most compressed file bytes one query may read. Files another replica wrote its rows to for this query are left out when they would pass it; any other file refuses the query. |
| [`MAX_MERGE_DECODED_BYTES`](#max_merge_decoded_bytes) | constant | Most decoded bytes of rows one merge may hold, and so the most one written file decodes to: the merge holds them twice (as read and merged), so this is half of the largest query budget. A query's own budget is the `query_memory_mib` setting (compressed files can expand many times over, and DataFusion's memory cap does not count its inputs). |
| [`QUERY_DEADLINE`](#query_deadline) | constant | Longest a query may run, inside the host's 30-second call deadline, so a runaway query stops rather than hold up the batches behind it. |

## Structs

### Store

```rust
pub struct Store {
    /* private fields */
}
```

A local observability store.

#### Store::new

```rust
pub fn new(
    bucket: Option<Box<dyn Destination>>,
    settings: StoreSettings,
    writer: u64,
    cache_dir: Option<PathBuf>,
) -> Self
```

A store over `bucket` with `settings`, writing as `writer` and
caching files in `cache_dir` (`None` for no cache).

#### Store::rebind

```rust
pub fn rebind(&self, bucket: Option<Box<dyn Destination>>, settings: StoreSettings)
```

Takes the bucket and settings of a new open, keeping the rows.

#### Store::receive

```rust
pub async fn receive(
    &self,
    table: Table,
    batch: &ObservabilityBatch,
    now: u64,
) -> ObservabilityOutcome
```

Takes one batch of `table`'s signal that arrived at `now`.

#### Store::page_out

```rust
pub async fn page_out(&self, table: Table, now: u64) -> Result<(), String>
```

Writes `table`'s pending rows, one file per hour. A file that was
written stays and its rows leave memory; the rows of the files that
were not written stay in memory for the next try. Nothing is deleted,
so a row is never both in memory and in a file.

##### Errors

Why some rows could not be written.

#### Store::tick

```rust
pub async fn tick(&self, now: u64)
```

Pages out what is due at `now` and runs the maintenance pass when an
hour has passed since it last ran.

#### Store::maintain

```rust
pub async fn maintain(&self, now: u64) -> Result<MaintenanceReport, String>
```

The maintenance pass at `now`: deletes files past retention, past a
table's size cap, or covered by a merged file (or short) since a pass
at least [`maintenance::COVERED_GRACE_NS`](maintenance.md#covered_grace_ns) earlier,
then merges small files of closed hours and rolls old metrics up
(see [`maintenance`](maintenance.md)).

##### Errors

Why listing, reading, writing or deleting failed; the next pass
tries again.

#### Store::query

```rust
pub async fn query(
    &self,
    request: &ObservabilityQuery,
    now: u64,
) -> Result<ObservabilityRows, PluginError>
```

Answers `request` at `now`.

##### Errors

`invalid_params` for a bad request or query, or one that would read
more than [`MAX_QUERY_FILE_BYTES`](#max_query_file_bytes); `unavailable` when the bucket
cannot be read.

#### Store::hot_rows

```rust
pub async fn hot_rows(
    &self,
    request: &ObservabilityHotRequest,
    now: u64,
) -> Result<ObservabilityHotReply, PluginError>
```

Hands over the rows held in memory for `request` at `now`, as one
Parquet file per table, with the keys of files being written whose
rows they hold. When they do not fit `max_bytes` (or too many files
are in flight) the store pages the tables out instead and answers
[`ObservabilityHotReply::PagedOutFiles`](../bookclerk_plugin_abi_wire/generated.md#observabilityhotreply), naming the files.

##### Errors

`invalid_params` for an unknown table or a range that ends before it
starts; `unavailable` when the rows had to be paged out and could
not be written.

#### Store::flush

```rust
pub async fn flush(&self, now: u64)
```

Pages out every table, as the guest stops: waits for a page-out
already in flight, then writes what is still pending, until nothing
is left or a write fails. The caller bounds how long this may take.

#### Store::health

```rust
pub fn health(&self) -> HealthOk
```

The store's health: whether files can be written, and what is held.

### MaintenanceReport

```rust
pub struct MaintenanceReport {
    pub deleted: usize,
    pub merged: usize,
    pub skipped: usize,
}
```

What one maintenance pass did.

**Fields**

- `deleted`: Files deleted.
- `merged`: Merged files written.
- `skipped`: Merges left undone because their rows decode to more than
  [`MAX_MERGE_DECODED_BYTES`](#max_merge_decoded_bytes) (or fall outside their hour).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### StoreEntrypoint

```rust
pub struct StoreEntrypoint(pub Rc<Store>);
```

The `observabilityDestination` entrypoint over a store.

Implements: `ObservabilityDestination`

## Functions

### now_ms

```rust
pub fn now_ms() -> u64
```

Milliseconds since the Unix epoch now.

### random_id

```rust
pub fn random_id() -> u64
```

A fresh id for file keys: 64 random bits, so two replicas that start in
the same instant still write and mark their files apart (a writer's id),
and no two attempts at a merge write the same key. The bits come from
the standard library's per-process hash keys, which it seeds from the
operating system's random source.

### spawn_ticker

```rust
pub fn spawn_ticker(store: Weak<Store>)
```

Runs [`Store::tick`](#storetick) every [`TICK`](#tick) until the store is dropped.

## Constants

### TICK

```rust
pub const TICK: Duration = _;
```

How often the background tick runs.

### MAX_QUERY_FILE_BYTES

```rust
pub const MAX_QUERY_FILE_BYTES: u64 = _;
```

Most compressed file bytes one query may read. Files another replica
wrote its rows to for this query are left out when they would pass it;
any other file refuses the query.

### MAX_MERGE_DECODED_BYTES

```rust
pub const MAX_MERGE_DECODED_BYTES: usize = _;
```

Most decoded bytes of rows one merge may hold, and so the most one
written file decodes to: the merge holds them twice (as read and
merged), so this is half of the largest query budget. A query's own
budget is the `query_memory_mib` setting (compressed files can expand
many times over, and DataFusion's memory cap does not count its
inputs).

### QUERY_DEADLINE

```rust
pub const QUERY_DEADLINE: Duration = _;
```

Longest a query may run, inside the host's 30-second call deadline, so
a runaway query stops rather than hold up the batches behind it.
