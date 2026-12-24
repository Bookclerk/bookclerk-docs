# bookclerkd_link::library_link::catalog_sync

On a branch: sharing this library's books with the library it joined
(branches of branches).

One [`CatalogSync`](#catalogsync) runs beside each link's client. On every welcomed
connection, every [`SYNC_INTERVAL`](#sync_interval), and when Settings → Branches changes
a setting ([`notify_sharing_changed`](#notify_sharing_changed)), it:

1. sends `catalog.begin` with the link's two settings ("Share this
   branch's books with *library*", "Include books from my own
   branches"); the library answers a fresh fence, where to resume, its
   ancestry (recorded on the link, so `info` and the join cycle check
   stay current), its destination ids, and titles whose files it still
   wants;
2. with sharing on, sends the titles after the cursor in fenced
   `catalog.sync` batches, in a stable order (last change, then id): the
   branch owner's own books acquired on this install (held by a store
   account connected here to its Owner, and not imported from that
   library, [`OwnerShareFilter`](../../bookclerk_control_plane/README.md#ownersharefilter)) and, with the second setting
   on, the titles this install's own branches shared with it and whose
   files arrived here. A title carries store, product id, metadata and
   its file manifest only ([`bookclerk_node_proto::CatalogTitle`](../../bookclerk_node_proto/README.md#catalogtitle)): no
   store account, user, or downstream branch is named;
3. offers the copy of every wanted title that this install's primary
   destination holds (`catalog.offer`: each recorded file with its
   role, playing order, size, digest and probe), streams its files to
   the library's upload endpoint (one `PUT` per file) and commits; the
   library keeps them aside and takes them through its own acquire,
   which names and stores every destination's copy itself
   (`docs/adr/copy-sources.md`).

The library keeps the cursor and the undelivered titles, so a sync cut
by a disconnect resumes where it stopped. Nothing of the library's work
is sent onward: this module only reads this install's own library.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BranchShelf`](#branchshelf) | trait | Where this install's own files are. |
| [`PrimaryShelf`](#primaryshelf) | struct | This install's primary output destination: what a title's files are recorded under and read from. |
| [`DaemonShelf`](#daemonshelf) | struct | The daemon's `BranchShelf`: its deployed destinations. |
| [`SyncReport`](#syncreport) | struct | What one pass did. |
| [`CatalogSync`](#catalogsync) | struct | The catalog sync of one link. |
| [`notify_sharing_changed`](#notify_sharing_changed) | function | Tells every running catalog sync to start a pass now. |
| [`SYNC_INTERVAL`](#sync_interval) | constant | Between catalog passes while connected. |

## Traits

### BranchShelf

```rust
pub trait BranchShelf: Send + Sync + 'static {
    fn primary(&self) -> impl Future<Output = Option<PrimaryShelf>> + Send;
}
```

Where this install's own files are.

#### BranchShelf::primary

```rust
fn primary(&self) -> impl Future<Output = Option<PrimaryShelf>> + Send
```

This install's primary output destination, when one is deployed.

Implemented by: `DaemonShelf`

## Structs

### PrimaryShelf

```rust
pub struct PrimaryShelf {
    pub id: String,
    pub backend: Box<dyn StorageBackend>,
}
```

This install's primary output destination: what a title's files are
recorded under and read from.

**Fields**

- `id`: The destination id its copies are recorded under, which need not
  be its backend's name.
- `backend`: Its storage.

### DaemonShelf

```rust
pub struct DaemonShelf {
    pub state: Arc<AppState>,
}
```

The daemon's [`BranchShelf`]: its deployed destinations.

**Fields**

- `state`: Daemon state.

Implements: `BranchShelf`

### SyncReport

```rust
pub struct SyncReport {
    pub shared: bool,
    pub sent: u64,
    pub upserted: u64,
    pub skipped: u64,
    pub delivered: u64,
}
```

What one pass did.

**Fields**

- `shared`: Sharing was on.
- `sent`: Titles sent.
- `upserted`: Titles the library recorded.
- `skipped`: Titles the library already held.
- `delivered`: Titles whose files were delivered.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### CatalogSync

```rust
pub struct CatalogSync<S> {
    pub shelf: S,
    pub unlisted_grace: Duration,
    pub relist: Mutex<BTreeSet<CatalogRef>>,
    /* private fields */
}
```

The catalog sync of one link.

**Fields**

- `shelf`: This install's files.
- `unlisted_grace`: How long a title may keep failing to list (`UNLISTED_GRACE`; a
  test shortens it).
- `relist`: Titles whose files changed after a pass listed them (a delivery
  found a file's size moved): the next pass sends each again, though
  the cursor is past it, so the library records the manifest the
  files now have before it asks for them. Kept for the process's
  life only: a restart's first pass is one from the start.

#### CatalogSync::new

```rust
pub fn new(
    library: LibraryStore,
    library_id: String,
    handle: HostClientHandle,
    shelf: S,
) -> Self
```

The catalog sync of the link to `library_id`, sharing from `shelf`.

##### Arguments

* `library` - This install's library.
* `library_id` - The library this install is a branch of.
* `handle` - The link's client.
* `shelf` - Where this install's files are.

#### CatalogSync::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs passes until `shutdown` turns true: on each welcomed
connection, every [`SYNC_INTERVAL`](#sync_interval), and on
[`notify_sharing_changed`](#notify_sharing_changed).

#### CatalogSync::entries

```rust
pub async fn entries(
    &self,
    include_branches: bool,
    members_books: bool,
) -> Result<Vec<Entry>>
```

Every title this install may share now, in sync order, one per
store, product id and marketplace (an own book wins over a
branch's).

Reads identity columns only, in keyset pages, so the pass's memory
and every read stay small however large the library is.

##### Errors

Returns the store error when a page of titles cannot be read.

#### CatalogSync::load

```rust
pub async fn load(&self, entry: &Entry) -> Result<Option<Loaded>>
```

The full row behind `entry`, or `None` when it is no longer
shareable (removed, no longer acquired, detached, or its files no
longer delivered) since [`Self::entries`](#catalogsyncentries) listed it.

##### Errors

Returns the read error.

#### CatalogSync::title

```rust
pub async fn title(
    &self,
    shelf: &dyn StorageBackend,
    entry: &Entry,
    loaded: &Loaded,
) -> Result<CatalogTitle>
```

The [`CatalogTitle`](../../bookclerk_node_proto/README.md#catalogtitle) of `entry` (its row read as `loaded`), its
files listed on `shelf`.

##### Errors

Returns the error when the title's files cannot be listed on `shelf`.

#### CatalogSync::sync_once

```rust
pub async fn sync_once(&self) -> Result<SyncReport>
```

One pass: open the session, send the titles after its cursor, and
deliver the files the library wants.

##### Errors

Returns an error when the library cannot be reached or refuses, or a
local read fails; the next pass resumes after what was accepted.

## Functions

### notify_sharing_changed

```rust
pub fn notify_sharing_changed()
```

Tells every running catalog sync to start a pass now.

## Constants

### SYNC_INTERVAL

```rust
pub const SYNC_INTERVAL: Duration = _;
```

Between catalog passes while connected.
