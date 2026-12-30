# bookclerkd_link::library_link::host_jobs

How a host runs a job a library handed it (H-4 step 9).

[`HostJobTransport`](#hostjobtransport) is the [`JobTransport`](../../bookclerkd_core/job_handler.md#jobtransport) behind every host client.
It never runs a job in process against this install's library: the
job's guest is the owner's plugin version materialized here, spawned
jailed under the grant this host's operator consented to (through the
mandatory `bookclerk-workerd` front door), opened with the bindings
[`super::remote_bindings::host_job_bindings`](../../bookclerkd_core/remote_bindings.md#host_job_bindings) built, and given only the
store credentials the owner handed with the job. Any failure to open it
fails the job; there is no fallback.

- **Scan.** The guest's rows come back unwritten
  ([`bookclerk_plugin_host::ExternalSource::scan_handed`](../../bookclerk_plugin_host/README.md#externalsourcescan_handed)) and go to the
  owner in fenced `scan.results` batches of at most
  [`MAX_SCAN_BATCH_ROWS`](../../bookclerk_node_proto/README.md#max_scan_batch_rows) rows and [`MAX_BATCH_BYTES`](#max_batch_bytes) (a row larger
  than [`MAX_SCAN_ROW_BYTES`](../../bookclerk_node_proto/README.md#max_scan_row_bytes) is skipped). The owner validates and
  writes them (decision 6). Each account's pass starts from the sync
  token the owner handed ([`bookclerk_node_proto::WorkJob::scan_tokens`](../../bookclerk_node_proto/README.md#workjob))
  and then reports the ids a delta pass found gone and how it ended
  (`scan.removed`, `scan.pass_end`), so the owner keeps the token and
  prunes after a complete full pass. The scan completes with `complete`.
- **Acquire.** The host asks the owner for the job's titles
  (`acquire.plan`, again until no new title comes back), acquires each
  into a per-title outbox under this host's files dir with one outbox
  destination per owner destination in the title's target set (the
  destinations whose filter takes it, as the plan lists them for each
  title; a title none takes fails here), each with that destination's own
  naming options, so every destination's keys come out as a local
  acquire on the owner would name them (the acquire pipeline runs
  against a scratch library
  opened through this host's database guest, seeded with the owner's
  row; media work stays in `bookclerk-media-worker`), copies the files
  to this host's own deployed destinations (H-2) when the title is the
  branch owner's (`bookclerk_node_proto::WorkJob::for_node_owner`) or
  the link's "Keep copies of other members' books" is on, and streams them to
  the owner as a copy offer (`copy.offer`, one `PUT` per file, then
  `commit`), which the owner takes through its own acquire. A title is
  offered only once every one of this host's own destinations has it; a
  failed copy fails the title, and so does any failure of its offer
  after the copies were written (the offer, a file, the commit, or a
  cancel), which removes those copies again. The job ends with
  `complete`, which the owner accepts only once every title of the job
  is acquired there.

**Cancellation.** The job's cancel flag (its fence lost, the operator's
cancel, or this host's consent revoked) stops every guest call within
[`CANCEL_POLL`]: the call is dropped, which shuts its guest down and
fences its host-side authority, so the guest stops using the handed
credentials. A title's upload is dropped the same way, and the owner
discards what that upload had written.

The guest work itself sits behind [`HostGuests`](#hostguests), so tests can stand in
a guest without spawning one; [`GuestHost`](#guesthost) is the daemon's.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HostGuests`](#hostguests) | trait | The guest work a host job does; the daemon's is `GuestHost`. |
| [`LocalKeeper`](#localkeeper) | trait | This install's own copy of a single-keeper account it keeps for the library a job came from (`OwnerWriteBack`). |
| [`HostScan`](#hostscan) | struct | What a host scan covers. |
| [`HostDestination`](#hostdestination) | struct | One output destination of the shared node an acquire was planned with. |
| [`HostTitle`](#hosttitle) | struct | One title an acquire fetches here. |
| [`AcquiredTitle`](#acquiredtitle) | struct | What acquiring one title left in its outbox. |
| [`OutboxCopyFile`](#outboxcopyfile) | struct | One file of the offered copy in a title's outbox (`AcquiredTitle::copy`). |
| [`CopyLedger`](#copyledger) | struct | Where a host records the copies it keeps on this install's own destinations: this install's own library (`bookclerk_control_plane::claim_link_copy`), for the library the job is for, by this node. |
| [`CopyAttempt`](#copyattempt) | struct | One title's copy attempt in a `CopyLedger`: every key it copies is claimed under it first, and the attempt is kept or given back as a whole. |
| [`OwnerTitleCopy`](#ownertitlecopy) | struct | A title of the branch owner's that the owner committed, as this host kept it (`HostGuests::import_owner_title`). |
| [`GuestHost`](#guesthost) | struct | The daemon's `HostGuests`: spawns the owner's plugin version materialized here as a jailed guest. |
| [`RequestTitle`](#requesttitle) | struct | The fields of a title an acquire request names it with, read from a holding (`AcquireTitle`): the owner's own, or on a host its scratch library's, so both name the title the same way. |
| [`HostJobTransport`](#hostjobtransport) | struct | The `JobTransport` for jobs a library handed this host. |
| [`OwnerWriteBack`](#ownerwriteback) | struct | Writes credentials a guest refreshed on this host back to the owner, under the job's fence (`HostJobCtx::write_back`), as the row the owner handed for the account. A failed write-back is logged; the job goes on with the refreshed credentials either way: one sink serves the whole job, so its later guests are sent them (`RefreshedCredentialSink::latest`). |
| [`PermissionNeeded`](#permissionneeded) | struct | A handed job failed because its guest needed an outside service the account's owner has not allowed. The job's runner reports it as `bookclerk_node_proto::ACCOUNT_PERMISSION_NEEDED`, and the library asks the owner. |
| [`KeptElsewhereFlag`](#keptelsewhereflag) | struct | Whether a guest of a job refused a sign-in a branch keeps, which marks the job's error `KeptElsewhereRefused`. |
| [`KeptElsewhereRefused`](#keptelsewhererefused) | struct | A handed job failed because its guest refused an expired sign-in the owner said a branch keeps (`refreshKeptElsewhere`). The job's runner reports it as `bookclerk_node_proto::REFRESH_KEPT_ELSEWHERE`, and the owner asks that branch to refresh. |
| [`KeptHere`](#kepthere) | enum | What became of a job's refresh of an account this install keeps (`LocalKeeper::keep`). |
| [`until_cancelled`](#until_cancelled) | function | Runs `work` until it ends or `cancel` turns true. On cancel the work is dropped (for the daemon's guests that shuts the guest down) and the answer is a `cancelled` error. Work that ends while `cancel` is set (a guest that stopped cooperatively, returning what it had so far) is answered `cancelled` too, never with its result. |
| [`destination_outbox`](#destination_outbox) | function | Where destination `index`'s files go inside a title's outbox. |
| [`scratch_book`](#scratch_book) | function | The title an acquire target names as a library insert: the target's store and account, and the owner's metadata. A date that does not parse as RFC 3339 is left out; it only names files. |
| [`acquire_request`](#acquire_request) | function | The acquire request for `title` named with `options`: what a host's acquire runs, and what the owner computes the title's key scope from (so both name the title the same way). |
| [`title_cache_dir`](#title_cache_dir) | function | Where the acquire pipeline downloads and packages a title fetched into `outbox`: beside its scratch library, inside the job dir, so a dropped acquire (a cancel, a lost fence) leaves nothing once the job dir is removed, and no other run (this host's own jobs, or a retry of the title) shares it. Only this daemon touches it; the guest fetches into its own plugin `tmp`. |
| [`source_outbox_index`](#source_outbox_index) | function | The place, among a title's outboxes, of the store-audio outbox: right after the destinations' own (`acquire_into`). |
| [`outbox_keys`](#outbox_keys) | function | Every finished file under `dir`, as storage keys relative to it (sorted; in-flight temp files are skipped). |
| [`target_set`](#target_set) | function | The destinations `target` is written and uploaded to: those of the plan its list names (`AcquireTarget::destinations`), in the plan's order, or every one when the owner sent no list (an owner that predates destination filters). |
| [`is_work_id`](#is_work_id) | function | True when `id` (a job or title id the owner sent) is safe as one path segment: non-empty, at most `MAX_WORK_ID_BYTES`, and only ASCII letters, digits, `-` and `_`, so no separator, `.` / `..`, drive or root prefix, or other special name can come through. |
| [`work_path`](#work_path) | function | `dir`'s child named by the owner-supplied `id`, refused unless `id` is one plain segment (`is_work_id`), so the host's job scratch (created, written and removed recursively) never leaves `dir`. |
| [`job_work_path`](#job_work_path) | function | The scratch dir of one fence generation of job `job_id` under `dir`: `<job_id>-g<fence>`, one plain segment. A stale run still unwinding after its lease expired and the replacement generation this host claimed never share it, so the stale run's cleanup removes only its own scratch. The name is unambiguous because `fence` is all digits: it is whatever follows the last `-g`. |
| [`copy_to_local_destinations`](#copy_to_local_destinations) | function | Copies one title's files (the primary destination's keys) to every one of this host's own destinations. Any failed copy fails the title. With an `attempt`, each key is claimed in this install's own library before it is written, and one another title's copy holds there fails the title instead of being overwritten. |
| [`remove_local_copies`](#remove_local_copies) | function | Deletes `copies` (the files one run wrote for a title) from this host's own destinations, best effort: a title the owner did not commit keeps no copy here. Skipped when `fence_lost`: the owner may have handed the job to a replacement run, here or elsewhere, that writes the same keys, and a host-side copy carries no writer identity to tell the two apart, so a stale run's cleanup could delete the replacement's file. The stale copy is left for the replacement to overwrite. |
| [`LocalDestination`](#localdestination) | type alias | One of this host's own destinations: its destination id (`local`, `s3`, ...) and backend. |
| [`LocalCopy`](#localcopy) | type alias | One file this run wrote to one of this host's own destinations: the destination handle it was written through and the key. The handle is kept rather than re-read from `HostGuests::local_destinations`, so a destination deployed or retired before cleanup cannot redirect the delete to a destination this run never wrote. |
| [`MAX_BATCH_BYTES`](#max_batch_bytes) | constant | Largest serialized `scan.results` batch (well under a frame). |
| [`CANCEL_POLL`](#cancel_poll) | constant | How often a running guest call or upload checks the job's cancel flag. |
| [`MAX_WORK_ID_BYTES`](#max_work_id_bytes) | constant | Longest owner-supplied id used as a path segment under the work dir. |

## Traits

### HostGuests

```rust
pub trait HostGuests: Send + Sync + 'static {
    fn scan(
        &self,
        bindings: &HostJobBindings,
        refreshed: Arc<dyn RefreshedCredentialSink>,
        scan: HostScan,
        cancel: Arc<AtomicBool>,
    ) -> impl Future<Output = Result<HandedScan>> + Send;
    fn acquire(
        &self,
        bindings: &HostJobBindings,
        refreshed: Arc<dyn RefreshedCredentialSink>,
        title: &HostTitle,
        outbox: &Path,
        cancel: Arc<AtomicBool>,
    ) -> impl Future<Output = Result<AcquiredTitle>> + Send;
    fn local_destinations(&self) -> impl Future<Output = Result<Vec<LocalDestination>>> + Send;
    fn local_key_held_elsewhere(
        &self,
        book: &NewBook,
        destination: &DestinationId,
        key: &str,
    ) -> impl Future<Output = Result<bool>> + Send;
    fn work_dir(&self) -> PathBuf;
    fn keeps_member_copies(&self) -> impl Future<Output = bool> + Send;
    fn import_owner_title(&self, copy: OwnerTitleCopy<'_>) -> impl Future<Output = ()> + Send;
    fn local_keeper(&self) -> Option<Arc<dyn LocalKeeper>>;
    fn copy_ledger(&self) -> impl Future<Output = Option<CopyLedger>> + Send;
}
```

The guest work a host job does; the daemon's is [`GuestHost`](#guesthost).

The transport drops a call once the job's cancel flag turns true (see
[`until_cancelled`](#until_cancelled)); `cancel` is the same flag, for guests that can
also stop cooperatively.

#### HostGuests::scan

```rust
fn scan(
    &self,
    bindings: &HostJobBindings,
    refreshed: Arc<dyn RefreshedCredentialSink>,
    scan: HostScan,
    cancel: Arc<AtomicBool>,
) -> impl Future<Output = Result<HandedScan>> + Send
```

Runs the job's guest scan with the handed credentials and answers
its rows unwritten; credentials the guest refreshes go to
`refreshed` ([`OwnerWriteBack`](#ownerwriteback)).

#### HostGuests::acquire

```rust
fn acquire(
    &self,
    bindings: &HostJobBindings,
    refreshed: Arc<dyn RefreshedCredentialSink>,
    title: &HostTitle,
    outbox: &Path,
    cancel: Arc<AtomicBool>,
) -> impl Future<Output = Result<AcquiredTitle>> + Send
```

Acquires `title` with the job's guest into `outbox`: destination
`i`'s files, named with its options, under
[`destination_outbox`](#destination_outbox)`(outbox, i)`. Credentials the guest
refreshes go to `refreshed` ([`OwnerWriteBack`](#ownerwriteback)).

#### HostGuests::local_destinations

```rust
fn local_destinations(&self) -> impl Future<Output = Result<Vec<LocalDestination>>> + Send
```

This host's own deployed output destinations (H-2: a host's local
outputs add to the library's); empty when none is deployed.

##### Errors

Returns an error when the deployed destinations cannot be used (two
of one kind), so no title is uploaded while this host would miss
its copy.

#### HostGuests::local_key_held_elsewhere

```rust
fn local_key_held_elsewhere(
    &self,
    book: &NewBook,
    destination: &DestinationId,
    key: &str,
) -> impl Future<Output = Result<bool>> + Send
```

True when this host keeping a file of `book` at `key` on its own
destination `destination` would replace another edition's file:
another live edition in this install's own library holds the key
(`edition_files`). A key the title's own edition here holds, or an
unrecorded one, is free.

##### Errors

Returns an error when this install's library cannot be read; the
caller then keeps no copy rather than risk another edition's file.

#### HostGuests::work_dir

```rust
fn work_dir(&self) -> PathBuf
```

Where per-job scratch lives (under this host's files dir).

#### HostGuests::keeps_member_copies

```rust
fn keeps_member_copies(&self) -> impl Future<Output = bool> + Send
```

True when the link's "Keep copies of other members' books" is on,
so a title acquired for another member is copied to this host's own
destinations too. False when the setting cannot be read.

#### HostGuests::import_owner_title

```rust
fn import_owner_title(&self, copy: OwnerTitleCopy<'_>) -> impl Future<Output = ()> + Send
```

Imports a title of the branch owner's that the owner committed into
this install's own library, with the copy this host kept
([`OwnerTitleCopy`](#ownertitlecopy)). Best effort: a failure is logged, never the
job's.

#### HostGuests::local_keeper

```rust
fn local_keeper(&self) -> Option<Arc<dyn LocalKeeper>>
```

This install's own copies of the single-keeper accounts it keeps for
the library ([`OwnerWriteBack`](#ownerwriteback)); `None` when it keeps none here.

#### HostGuests::copy_ledger

```rust
fn copy_ledger(&self) -> impl Future<Output = Option<CopyLedger>> + Send
```

Where this host records the copies it keeps on its own destinations
(#314, [`CopyLedger`](#copyledger)); `None` when it records none, and its copies
then overwrite as a local acquire's would.

Implemented by: `GuestHost`

### LocalKeeper

```rust
pub trait LocalKeeper: Send + Sync {
    fn keep<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
        &'life0 self,
        plugin_key: &'life1 str,
        account_id: &'life2 str,
        sent: &'life3 [u8],
        refreshed: &'life4 [u8],
    ) -> Pin<Box<dyn Future<Output = Option<KeptHere>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,;
}
```

This install's own copy of a single-keeper account it keeps for the
library a job came from ([`OwnerWriteBack`](#ownerwriteback)).

#### LocalKeeper::keep

```rust
fn keep<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
    &'life0 self,
    plugin_key: &'life1 str,
    account_id: &'life2 str,
    sent: &'life3 [u8],
    refreshed: &'life4 [u8],
) -> Pin<Box<dyn Future<Output = Option<KeptHere>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
```

Saves `refreshed` as this install's copy of the account while that
copy is still `sent` (the credentials the guest was given).

##### Returns

`None` when this install does not keep the account for the library
(the write-back goes to the owner); otherwise what became of the
refresh here (it never goes to the owner then).

## Structs

### HostScan

```rust
pub struct HostScan {
    pub accounts: Vec<String>,
    pub import_episodes: bool,
    pub import_plus_titles: bool,
    pub sync_tokens: HashMap<String, String>,
}
```

What a host scan covers.

**Fields**

- `accounts`: Account ids; empty means every handed account.
- `import_episodes`: Import podcast episodes (the owner's setting).
- `import_plus_titles`: Import subscription (Plus) titles (the owner's setting).
- `sync_tokens`: The owner's sync token per account, from its last complete pass;
  an account without one runs a full pass.

Implements: `Clone`, `Debug`, `Default`

### HostDestination

```rust
pub struct HostDestination {
    pub id: DestinationId,
    pub options: DownloadOptions,
}
```

One output destination of the shared node an acquire was planned with.

**Fields**

- `id`: Its id on the shared node (`local`, `s3`, ...).
- `options`: Its naming and packaging options.

#### HostDestination::from_plan

```rust
pub fn from_plan(plan: PlanDestination) -> Result<Self>
```

Parses a plan's destination; refuses an unknown kind or options
this host cannot read.

##### Errors

Returns an error naming the destination id.

Implements: `Clone`, `Debug`

### HostTitle

```rust
pub struct HostTitle {
    pub holding_id: String,
    pub book: NewBook,
    pub parent: Option<NewBook>,
    pub call_number: Option<String>,
    pub parent_call_number: Option<String>,
    pub destinations: Vec<HostDestination>,
}
```

One title an acquire fetches here.

**Fields**

- `holding_id`: The owner's account holding of the title (`holdings.id` there): the
  title this host's upload is granted and committed for.
- `book`: The title as the owner sent it, as a library insert under the
  holding id ([`scratch_book`](#scratch_book)): what the scratch library is seeded
  with and the branch's own library imports.
- `parent`: The title's podcast parent as the owner sent it, when it did;
  seeded into the scratch library so episodes are named as on the
  owner.
- `call_number`: The title's call number on the owner, which names its files here as
  there (this host's scratch library has its own edition ids).
- `parent_call_number`: The podcast parent's call number on the owner.
- `destinations`: The shared node's destinations in the title's target set
  ([`target_set`](#target_set)), the primary first; never empty.

Implements: `Clone`, `Debug`

### AcquiredTitle

```rust
pub struct AcquiredTitle {
    pub primary_key: String,
    pub pdf_key: Option<String>,
    pub keys: Vec<Vec<String>>,
    pub copy: Vec<OutboxCopyFile>,
    pub playing: Vec<String>,
    pub chapters: ListedChapters,
}
```

What acquiring one title left in its outbox.

**Fields**

- `primary_key`: Storage key of the primary audio file on the primary destination.
- `pdf_key`: Storage key of the companion PDF on the primary destination, when
  one was acquired.
- `keys`: Every file per destination (in [`HostTitle::destinations`](#hosttitle) order),
  as storage keys relative to [`destination_outbox`](#destination_outbox).
- `copy`: The copy a copy offer (`copy.offer`) carries, as the acquire
  recorded it, the primary audio first (`offered_source`): the
  primary destination's packaged copy, or the store's audio as
  delivered with that copy's companion files when packaging encoded it
  again. Empty when it was not recorded, and the title is then
  uploaded.
- `playing`: The audio keys the acquire recorded on the primary destination, in
  playing order.
- `chapters`: The chapters the store listed for the title, which an offer carries
  beside the files.

Implements: `Clone`, `Debug`

### OutboxCopyFile

```rust
pub struct OutboxCopyFile {
    pub outbox: usize,
    pub key: String,
    pub file: CopyFile,
}
```

One file of the offered copy in a title's outbox
([`AcquiredTitle::copy`](#acquiredtitle)).

**Fields**

- `outbox`: The outbox the file is in ([`destination_outbox`](#destination_outbox) `(outbox,
  index)`): a destination's place in [`HostTitle::destinations`], or
  the store-audio outbox after them ([`source_outbox_index`](#source_outbox_index)).
- `key`: Storage key relative to that outbox.
- `file`: What the file is, as the acquire recorded it; its size is filled in
  when it is offered.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### CopyLedger

```rust
pub struct CopyLedger {
    pub store: LibraryStore,
    pub library_id: String,
    pub node_id: String,
}
```

Where a host records the copies it keeps on this install's own
destinations: this install's own library
([`bookclerk_control_plane::claim_link_copy`](../../bookclerk_control_plane/README.md#claim_link_copy)), for the library
the job is for, by this node.

**Fields**

- `store`: This install's own library.
- `library_id`: The library the job acquires for.
- `node_id`: This node's id, which every attempt's writer starts with.

Implements: `Clone`

### CopyAttempt

```rust
pub struct CopyAttempt {
    /* private fields */
}
```

One title's copy attempt in a [`CopyLedger`]: every key it copies is
claimed under it first, and the attempt is kept or given back as a
whole.

#### CopyAttempt::new

```rust
pub fn new(ledger: &CopyLedger, call_number: Option<&str>, holding_id: &str) -> Self
```

A new attempt for the title the owner holds as `holding_id`, named
there by `call_number`.

### OwnerTitleCopy

```rust
pub struct OwnerTitleCopy<'a> {
    pub holding_id: &'a str,
    pub book: &'a NewBook,
    pub acquired: &'a AcquiredTitle,
    pub files: &'a [(DestinationId, String)],
}
```

A title of the branch owner's that the owner committed, as this host
kept it ([`HostGuests::import_owner_title`](#hostguestsimport_owner_title)).

**Fields**

- `holding_id`: The owner's account holding (`holdings.id`) of the title.
- `book`: The title as the owner sent it.
- `acquired`: The acquired files' keys.
- `files`: Every file this host holds on its own destinations:
  `(destination id, key)`.

Implements: `Clone`, `Copy`, `Debug`

### GuestHost

```rust
pub struct GuestHost {
    /* private fields */
}
```

The daemon's [`HostGuests`]: spawns the owner's plugin version
materialized here as a jailed guest.

#### GuestHost::new

```rust
pub fn new(state: Arc<AppState>, files_dir: PathBuf, library_id: &str) -> Self
```

Guests for the daemon at `state`, whose files dir is `files_dir`,
running the plugins of the library with `library_id`.

Implements: `HostGuests`

### RequestTitle

```rust
pub struct RequestTitle<'a> {
    pub product_id: &'a str,
    pub holding_id: Option<&'a str>,
    pub source: &'a str,
    pub account_id: &'a str,
    pub title: &'a str,
    pub authors: Option<&'a str>,
    pub narrators: Option<&'a str>,
    pub series: Option<&'a str>,
    pub series_index: Option<&'a str>,
}
```

The fields of a title an acquire request names it with, read from a
holding (`AcquireTitle`): the owner's own, or on a host its scratch
library's, so both name the title the same way.

**Fields**

- `product_id`: Store product id the guest downloads.
- `holding_id`: The account holding the pipeline records the acquire under, when
  known; without one it is recorded by product id and account.
- `source`: Display alias of the store plugin (`audible`, `libro`, ...).
- `account_id`: Store account that holds the title.
- `title`: Display title.
- `authors`: Author names, comma-separated.
- `narrators`: Narrator names, comma-separated.
- `series`: Series name.
- `series_index`: Position in the series, as the store writes it.

Implements: `Clone`, `Copy`, `Debug`, `From<&'a AcquireTitle>`

### HostJobTransport

```rust
pub struct HostJobTransport<G> {
    /* private fields */
}
```

The [`JobTransport`](../../bookclerkd_core/job_handler.md#jobtransport) for jobs a library handed this host.

#### HostJobTransport::new

```rust
pub fn new(guests: G) -> Self
```

A transport over `guests`.

Implements: `JobTransport`

### OwnerWriteBack

```rust
pub struct OwnerWriteBack {
    /* private fields */
}
```

Writes credentials a guest refreshed on this host back to the owner,
under the job's fence ([`HostJobCtx::write_back`](../../bookclerk_node_client/README.md#hostjobctxwrite_back)), as the row the owner
handed for the account. A failed write-back is logged; the job goes on
with the refreshed credentials either way: one sink serves the whole
job, so its later guests are sent them ([`RefreshedCredentialSink::latest`](../../bookclerk_plugin_host/README.md#refreshedcredentialsinklatest)).

When this install keeps the account for the library itself (a
single-keeper account its person brought here; [`LocalKeeper`](#localkeeper)), the
refresh is saved here instead and reaches the library as this branch's
next push: the library refuses write-backs of accounts a branch keeps.

Otherwise the owner replaces the account's row under the job's fence
without comparing it with what it handed, so a sign-in on the owner
during the job can be overwritten.

#### OwnerWriteBack::sink

```rust
pub fn sink(
    host: &Arc<HostJobCtx>,
    bindings: &HostJobBindings,
    local: Option<Arc<dyn LocalKeeper>>,
) -> Arc<Self>
```

The sink for the job `host` running `bindings`' plugin.

#### OwnerWriteBack::job_error

```rust
pub fn job_error(&self, err: Error) -> Error
```

`err` as the job's error, marked [`KeptElsewhereRefused`](#keptelsewhererefused) when a
guest of this job refused a sign-in a branch keeps, else
[`PermissionNeeded`](#permissionneeded) when one needed a service its owner has not
allowed.

#### OwnerWriteBack::flush

```rust
pub async fn flush(&self)
```

Saves, when the job ends, each refresh this install keeps whose save
failed and that no later refresh saved: the guests are gone, so this
is the last chance to keep their newest credentials.

Implements: `RefreshedCredentialSink`

### PermissionNeeded

```rust
pub struct PermissionNeeded(pub AccountPermissionGrant);
```

A handed job failed because its guest needed an outside service the
account's owner has not allowed. The job's runner reports it as
[`bookclerk_node_proto::ACCOUNT_PERMISSION_NEEDED`](../../bookclerk_node_proto/README.md#account_permission_needed), and the library asks
the owner.

Implements: `Debug`, `Display`

### KeptElsewhereFlag

```rust
pub struct KeptElsewhereFlag(/* private */);
```

Whether a guest of a job refused a sign-in a branch keeps, which marks
the job's error [`KeptElsewhereRefused`](#keptelsewhererefused).

#### KeptElsewhereFlag::record

```rust
pub fn record(&self)
```

Records a refusal.

#### KeptElsewhereFlag::mark

```rust
pub fn mark(&self, err: Error) -> Error
```

`err`, with [`KeptElsewhereRefused`](#keptelsewhererefused) as its context once a refusal
was recorded.

Implements: `Debug`, `Default`

### KeptElsewhereRefused

```rust
pub struct KeptElsewhereRefused;
```

A handed job failed because its guest refused an expired sign-in the
owner said a branch keeps (`refreshKeptElsewhere`). The job's runner
reports it as [`bookclerk_node_proto::REFRESH_KEPT_ELSEWHERE`](../../bookclerk_node_proto/README.md#refresh_kept_elsewhere), and the
owner asks that branch to refresh.

Implements: `Debug`, `Display`

## Enums

### KeptHere

```rust
pub enum KeptHere {
    Saved,
    Superseded,
    Failed,
}
```

What became of a job's refresh of an account this install keeps
([`LocalKeeper::keep`](#localkeeperkeep)).

**Variants**

- `Saved`: Saved as this install's copy, for its next push.
- `Superseded`: Not saved: a newer sign-in here won.
- `Failed`: Not saved: the write failed, so this install's copy is still the
  one the job was handed. The job's next refresh is compared with that
  one again, and the save is retried when the job ends.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### until_cancelled

```rust
pub async fn until_cancelled<T>(
    cancel: &AtomicBool,
    work: impl Future<Output = Result<T>>,
) -> Result<T>
```

Runs `work` until it ends or `cancel` turns true. On cancel the work is
dropped (for the daemon's guests that shuts the guest down) and the
answer is a `cancelled` error. Work that ends while `cancel` is set
(a guest that stopped cooperatively, returning what it had so far) is
answered `cancelled` too, never with its result.

#### Errors

Returns `work`'s error, or `cancelled`.

### destination_outbox

```rust
pub fn destination_outbox(outbox: &Path, index: usize) -> PathBuf
```

Where destination `index`'s files go inside a title's outbox.

### scratch_book

```rust
pub fn scratch_book(plugin_key: &str, account_id: &str, title: &TargetTitle) -> NewBook
```

The title an acquire target names as a library insert: the target's
store and account, and the owner's metadata. A date that does not parse
as RFC 3339 is left out; it only names files.

### acquire_request

```rust
pub fn acquire_request(
    cfg: &Config,
    title: RequestTitle<'_>,
    options: &DownloadOptions,
) -> AcquireRequest
```

The acquire request for `title` named with `options`: what a host's
acquire runs, and what the owner computes the title's key scope from
(so both name the title the same way).

### title_cache_dir

```rust
pub fn title_cache_dir(outbox: &Path) -> PathBuf
```

Where the acquire pipeline downloads and packages a title fetched into
`outbox`: beside its scratch library, inside the job dir, so a dropped
acquire (a cancel, a lost fence) leaves nothing once the job dir is
removed, and no other run (this host's own jobs, or a retry of the
title) shares it. Only this daemon touches it; the guest fetches into
its own plugin `tmp`.

### source_outbox_index

```rust
pub fn source_outbox_index(destinations: &[HostDestination]) -> usize
```

The place, among a title's outboxes, of the store-audio outbox: right
after the destinations' own (`acquire_into`).

### outbox_keys

```rust
pub async fn outbox_keys(dir: &Path) -> Result<Vec<String>>
```

Every finished file under `dir`, as storage keys relative to it
(sorted; in-flight temp files are skipped).

#### Errors

Returns an error when the directory cannot be read.

### target_set

```rust
pub fn target_set(
    target: &AcquireTarget,
    planned: &[PlanDestination],
    destinations: &[HostDestination],
) -> Result<Vec<HostDestination>>
```

The destinations `target` is written and uploaded to: those of the
plan its list names ([`AcquireTarget::destinations`](../../bookclerk_node_proto/README.md#acquiretarget)), in the plan's
order, or every one when the owner sent no list (an owner that predates
destination filters).

#### Arguments

* `target` - One title of the plan.
* `planned` - The plan's destinations as the owner sent them.
* `destinations` - The same destinations, parsed
  ([`HostDestination::from_plan`](#hostdestinationfrom_plan)), in the same order.

#### Errors

Returns an error when the list names a destination the plan lacks,
repeats or reorders one, or is empty (no destination accepts the
title).

### is_work_id

```rust
pub fn is_work_id(id: &str) -> bool
```

True when `id` (a job or title id the owner sent) is safe as one path
segment: non-empty, at most [`MAX_WORK_ID_BYTES`](#max_work_id_bytes), and only ASCII
letters, digits, `-` and `_`, so no separator, `.` / `..`, drive or
root prefix, or other special name can come through.

### work_path

```rust
pub fn work_path(dir: &Path, id: &str) -> Result<PathBuf>
```

`dir`'s child named by the owner-supplied `id`, refused unless `id` is
one plain segment ([`is_work_id`](#is_work_id)), so the host's job scratch (created,
written and removed recursively) never leaves `dir`.

#### Errors

Returns an error when `id` is not a usable segment.

### job_work_path

```rust
pub fn job_work_path(dir: &Path, job_id: &str, fence: i64) -> Result<PathBuf>
```

The scratch dir of one fence generation of job `job_id` under `dir`:
`<job_id>-g<fence>`, one plain segment. A stale run still unwinding
after its lease expired and the replacement generation this host
claimed never share it, so the stale run's cleanup removes only its own
scratch. The name is unambiguous because `fence` is all digits: it is
whatever follows the last `-g`.

#### Errors

Returns an error when `job_id` is not a usable segment ([`is_work_id`](#is_work_id)).

### copy_to_local_destinations

```rust
pub async fn copy_to_local_destinations<G: HostGuests>(
    guests: &G,
    book: &NewBook,
    book_uuid: &str,
    outbox: &Path,
    acquired: &AcquiredTitle,
    copied: &Mutex<Vec<LocalCopy>>,
    attempt: Option<&CopyAttempt>,
) -> Result<Vec<(DestinationId, String)>>
```

Copies one title's files (the primary destination's keys) to every one
of this host's own destinations. Any failed copy fails the title. With
an `attempt`, each key is claimed in this install's own library before
it is written, and one another title's copy holds there fails the title
instead of being overwritten.

No file is copied when any of them would replace another edition's
file in this install's own library
([`HostGuests::local_key_held_elsewhere`](#hostguestslocal_key_held_elsewhere)), or when that cannot be told:
the host then keeps no copy of the title (an empty answer), which is
still uploaded to the owner, and a title of the owner's is not imported
here. Each
copy this run created (its key was not there before) is put in `copied`
as soon as it is written, so the caller removes exactly what this run
created ([`remove_local_copies`](#remove_local_copies)) whether this fails or is dropped
mid-copy; a key that was already there is never deleted by it.

#### Returns

Every file now on this host's own destinations, created or overwritten:
`(destination id, key)`.

#### Errors

Returns an error when the destinations cannot be used or a copy fails.

### remove_local_copies

```rust
pub async fn remove_local_copies(book_uuid: &str, copies: &[LocalCopy], fence_lost: bool)
```

Deletes `copies` (the files one run wrote for a title) from this host's
own destinations, best effort: a title the owner did not commit keeps
no copy here. Skipped when `fence_lost`: the owner may have handed the
job to a replacement run, here or elsewhere, that writes the same keys,
and a host-side copy carries no writer identity to tell the two apart,
so a stale run's cleanup could delete the replacement's file. The
stale copy is left for the replacement to overwrite.

## Type aliases

### LocalDestination

```rust
pub type LocalDestination = (DestinationId, Box<dyn StorageBackend>);
```

One of this host's own destinations: its destination id (`local`,
`s3`, ...) and backend.

### LocalCopy

```rust
pub type LocalCopy = (Arc<dyn StorageBackend>, String);
```

One file this run wrote to one of this host's own destinations: the
destination handle it was written through and the key. The handle is
kept rather than re-read from [`HostGuests::local_destinations`](#hostguestslocal_destinations), so a
destination deployed or retired before cleanup cannot redirect the
delete to a destination this run never wrote.

## Constants

### MAX_BATCH_BYTES

```rust
pub const MAX_BATCH_BYTES: usize = _;
```

Largest serialized `scan.results` batch (well under a frame).

### CANCEL_POLL

```rust
pub const CANCEL_POLL: Duration = _;
```

How often a running guest call or upload checks the job's cancel flag.

### MAX_WORK_ID_BYTES

```rust
pub const MAX_WORK_ID_BYTES: usize = 128;
```

Longest owner-supplied id used as a path segment under the work dir.
