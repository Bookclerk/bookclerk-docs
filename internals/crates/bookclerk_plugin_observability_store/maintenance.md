# bookclerk_plugin_observability_store::maintenance

The hourly maintenance pass over one table's files: retention, the size
cap, merging small files and rolling old metrics up to hourly points.

[`plan`](#plan-1) is sans-IO: given what the bucket lists, it says what to delete
and what to merge; the store carries the plan out. Several stores may
share one bucket, and passes may overlap, so every step is safe to run
twice or side by side:

- A merge writes a new file that covers its writer's older files of the
  hour ([`crate::files::live_files`](files.md#live_files)); it deletes nothing itself. Two
  stores merging the same files write two covering files, under two
  keys, and the one with the higher sequence number (or later level)
  wins.
- Coverage cleanup deletes a covered file only in a pass that starts at least
  [`COVERED_GRACE_NS`](#covered_grace_ns) after an earlier pass's listing first showed it
  covered (so after the covering file was published), so a query that
  listed it before the covering file existed (queries end within 30
  seconds) has long finished reading it, even when one long pass runs
  straight into the next.
- Retention and the size cap delete by age and size alone, which every
  store computes the same way. They take no grace period, so they can
  delete a file a running query listed, and that query then fails. A
  merged file goes after the files it covers ([`Eviction`](#eviction)), and only
  once they are gone: were it deleted first and one of them left
  behind, that one's rows would be read again.
- The size cap drops whole hours, which another store may be merging
  at that moment. A merge therefore looks at the hour once more after
  it wrote its file, and takes the file back when an input is gone;
  an eviction looks at the hour once more after its deletes, and
  deletes a merged file that covers what it deleted. Whichever wrote
  last sees the other, so an evicted hour does not come back.
- A listed object whose size differs from the length its key names is
  a write that stopped short (or one still under way). It takes no part
  in coverage, merges or the cap, and is deleted the same way (seen so
  by an earlier pass at least [`COVERED_GRACE_NS`](#covered_grace_ns) before), or once it
  passes retention. A file that was short and is now whole but covered
  starts its grace again: until that listing a query could read it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Noted`](#noted) | struct | What a pass noted about a file it left for a later pass to delete. |
| [`Listed`](#listed) | struct | One file the bucket listed. |
| [`Merge`](#merge) | struct | One merge to run: these files of one writer and hour become one. |
| [`Eviction`](#eviction) | struct | One writer's files of one hour to delete now. |
| [`Plan`](#plan) | struct | What one pass over a table does. |
| [`Reason`](#reason) | enum | Why a file waits to be deleted. |
| [`Limit`](#limit) | enum | Why files are deleted without a grace. |
| [`plan`](#plan-1) | function | Plans one pass over `table`'s `listed` files at `now_ns`. |
| [`rollup_metrics`](#rollup_metrics) | function | Rolls metric `batches` of one hour up to one point per series. |
| [`Seen`](#seen) | type alias | Keys found covered or short, with what they were and since when. |
| [`MERGE_AFTER_NS`](#merge_after_ns) | constant | How long after an hour ends its files are merged, so late page-outs of that hour usually land first (a later one is merged by a later pass). |
| [`ROLLUP_AFTER_NS`](#rollup_after_ns) | constant | Metric points older than this are rolled up to one point per hour. |
| [`MAX_MERGE_BYTES`](#max_merge_bytes) | constant | Most compressed bytes one merge reads, so its decoded rows stay small beside the store's memory; a bigger group stays as it is. |
| [`COVERED_GRACE_NS`](#covered_grace_ns) | constant | How long after a pass's listing first shows a file covered (or short) a later pass may delete it. |
| [`MAX_MERGES_PER_PASS`](#max_merges_per_pass) | constant | Most merges one pass runs per table, so a backlog spreads over passes. |

## Structs

### Noted

```rust
pub struct Noted {
    pub reason: Reason,
    pub since_ns: i64,
}
```

What a pass noted about a file it left for a later pass to delete.

**Fields**

- `reason`: Why it goes.
- `since_ns`: When a pass's listing first showed it so, for this reason without a
  break, in nanoseconds since the epoch.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Listed

```rust
pub struct Listed {
    pub key: String,
    pub name: FileName,
    pub size: u64,
}
```

One file the bucket listed.

**Fields**

- `key`: Its key.
- `name`: What the key says.
- `size`: Its size in bytes.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Merge

```rust
pub struct Merge {
    pub level: Level,
    pub writer: u64,
    pub seq: u64,
    pub hour_ns: i64,
    pub keys: Vec<String>,
}
```

One merge to run: these files of one writer and hour become one.

**Fields**

- `level`: The level of the file it writes.
- `writer`: The writer whose files it merges, and of the new file.
- `seq`: The new file's sequence number: the highest it covers.
- `hour_ns`: The start of the hour, in nanoseconds.
- `keys`: The keys it reads, oldest sequence first.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Eviction

```rust
pub struct Eviction {
    pub limit: Limit,
    pub files: Vec<Listed>,
}
```

One writer's files of one hour to delete now.

**Fields**

- `limit`: Which limit they passed.
- `files`: The files, in the order to delete them: each after every file it
  covers. One that covers a file which could not be deleted stays, so
  the rows of that file are not read again.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Plan

```rust
pub struct Plan {
    pub delete: Vec<String>,
    pub evict: Vec<Eviction>,
    pub covered: Seen,
    pub merges: Vec<Merge>,
}
```

What one pass over a table does.

**Fields**

- `delete`: Keys to delete that no query reads: covered (or short) since a pass
  at least [`COVERED_GRACE_NS`](#covered_grace_ns) ago.
- `evict`: Files past retention or the size cap, oldest hours first.
- `covered`: Keys covered or incomplete now and kept for now, with when a pass
  first saw them so.
- `merges`: Merges to run.

Implements: `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### Reason

```rust
pub enum Reason {
    Covered,
    Incomplete,
}
```

Why a file waits to be deleted.

**Variants**

- `Covered`: A merged file covers it.
- `Incomplete`: Its size is not the one its key names, or it is a pending merge.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Limit

```rust
pub enum Limit {
    Retention,
    Size,
}
```

Why files are deleted without a grace.

**Variants**

- `Retention`: Their newest row is past the table's retention.
- `Size`: They are of the oldest hours of a table past its size cap.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### plan

```rust
pub fn plan(
    table: Table,
    listed: &[Listed],
    now_ns: i64,
    settings: &StoreSettings,
    covered_before: &Seen,
) -> Plan
```

Plans one pass over `table`'s `listed` files at `now_ns`.

#### Arguments

* `table` - The table the files hold.
* `listed` - Every file of the table the bucket lists.
* `now_ns` - The time now, in nanoseconds since the epoch.
* `settings` - Retention and size cap.
* `covered_before` - Keys the previous pass found covered or short, with
  when a pass first did.

### rollup_metrics

```rust
pub async fn rollup_metrics(batches: Vec<RecordBatch>) -> Result<RecordBatch, PluginError>
```

Rolls metric `batches` of one hour up to one point per series.

#### Errors

`internal` when the engine fails or answers columns that are not the
metrics table's, and when one series' point counts add up past
`u64::MAX` (a sum the rolled point could not hold, which the engine
would wrap): the merge then fails and the raw files stay.

## Type aliases

### Seen

```rust
pub type Seen = BTreeMap<String, Noted>;
```

Keys found covered or short, with what they were and since when.

## Constants

### MERGE_AFTER_NS

```rust
pub const MERGE_AFTER_NS: i64 = _;
```

How long after an hour ends its files are merged, so late page-outs of
that hour usually land first (a later one is merged by a later pass).

### ROLLUP_AFTER_NS

```rust
pub const ROLLUP_AFTER_NS: i64 = _;
```

Metric points older than this are rolled up to one point per hour.

### MAX_MERGE_BYTES

```rust
pub const MAX_MERGE_BYTES: u64 = _;
```

Most compressed bytes one merge reads, so its decoded rows stay small
beside the store's memory; a bigger group stays as it is.

### COVERED_GRACE_NS

```rust
pub const COVERED_GRACE_NS: i64 = _;
```

How long after a pass's listing first shows a file covered (or short)
a later pass may delete it.

### MAX_MERGES_PER_PASS

```rust
pub const MAX_MERGES_PER_PASS: usize = 8;
```

Most merges one pass runs per table, so a backlog spreads over passes.
