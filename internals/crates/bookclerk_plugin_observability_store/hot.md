# bookclerk_plugin_observability_store::hot

The rows a store holds in memory before it pages them out to Parquet.

Each table has one [`HotTable`](#hottable). New batches join `pending`; a page-out
moves them to `paging` while their file is written, so queries keep
seeing them, and drops them once the file exists. A failed write puts
them back. Rows live either here or in a file, never both, except for
the in-flight files that [`HotSnapshot::paging_keys`](#hotsnapshot) names so a query
can skip them.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HotTable`](#hottable) | struct | The rows of one table not yet in a file. |
| [`HotSnapshot`](#hotsnapshot) | struct | What a query sees of one table's memory: every batch not yet in a file. |

## Structs

### HotTable

```rust
pub struct HotTable {
    /* private fields */
}
```

The rows of one table not yet in a file.

#### HotTable::push

```rust
pub fn push(&mut self, batch: RecordBatch, now_ms: u64)
```

Adds a batch that arrived at `now_ms`.

#### HotTable::is_paging

```rust
pub fn is_paging(&self) -> bool
```

Whether a page-out of this table is in flight.

#### HotTable::has_pending

```rust
pub fn has_pending(&self) -> bool
```

Whether rows wait to be paged out.

#### HotTable::bytes

```rust
pub fn bytes(&self) -> usize
```

Bytes held in memory, pending and in flight.

#### HotTable::due

```rust
pub fn due(&self, now_ms: u64, max_age_ms: u64, soft_cap: usize) -> bool
```

Whether a page-out is due at `now_ms`: rows have waited `max_age_ms`,
or memory passed `soft_cap` bytes.

#### HotTable::begin_paging

```rust
pub fn begin_paging(&mut self) -> Option<Vec<RecordBatch>>
```

Starts a page-out: the pending batches move in flight and are
returned for writing. `None` when nothing is pending or a page-out is
already running.

#### HotTable::set_paging_keys

```rust
pub fn set_paging_keys(&mut self, keys: Vec<String>)
```

Names the files the running page-out writes.

#### HotTable::end_paging

```rust
pub fn end_paging(&mut self, unwritten: Vec<RecordBatch>, first_ms: u64)
```

Ends the page-out. Rows whose file was written leave memory;
`unwritten` (the rows of the files that were not written, empty when
every file was) go back in front of anything newer, keeping the time
they first waited from `first_ms`.

#### HotTable::shed_to

```rust
pub fn shed_to(&mut self, cap: usize)
```

Drops the oldest pending batches until memory is at most `cap`
bytes, counting the records dropped. In-flight batches stay.

#### HotTable::shed_batches

```rust
pub fn shed_batches(&self) -> u64
```

How many pending batches were ever dropped; it only grows.

#### HotTable::take_dropped

```rust
pub fn take_dropped(&mut self) -> u64
```

Records dropped so far; the count starts again from zero.

#### HotTable::snapshot

```rust
pub fn snapshot(&self) -> HotSnapshot
```

The batches a query reads, with the in-flight file's key.

Implements: `Debug`, `Default`

### HotSnapshot

```rust
pub struct HotSnapshot {
    pub batches: Vec<RecordBatch>,
    pub paging_keys: Vec<String>,
}
```

What a query sees of one table's memory: every batch not yet in a file.

**Fields**

- `batches`: The batches, pending and in flight.
- `paging_keys`: The files being written now; a query reads their rows from
  `batches` and skips the files if it already lists them.

Implements: `Clone`, `Debug`, `Default`
