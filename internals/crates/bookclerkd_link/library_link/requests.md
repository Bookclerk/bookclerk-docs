# bookclerkd_link::library_link::requests

On a branch: taking the interlibrary requests of the library it joined
(`control_plane::branch_requests`).

One [`RequestTaker`](#requesttaker) runs beside each link's client. On every welcomed
connection, on each `requests.queued` wake, and every [`REQUEST_POLL`](#request_poll),
it claims the requests waiting for this branch (`requests.claim`) and
answers each (`requests.finish`):

- **Accepted** when this branch still lists the requested edition to
  that library ([`title_for_request`]: the owner's books always, the
  members' while the link's "List my members' books" setting is on and
  they did not opt out, and nothing while "Share this branch's books"
  is off). The book is recorded as requested by that library
  ([`record_link_request`](../../bookclerk_library/control_plane.md#record_link_request)), so the catalog sync sends it there although
  it is a member's, and a book not yet downloaded is queued as an
  ordinary acquire in this install's own library, on the account here
  that holds it. A branch fulfils automatically for anything it listed:
  its listing settings are where it draws the edge.
- **Not listed** when it does not, which the library records for good.
- **Failed** when a local read or write failed; the library retries.

The book itself goes up with the catalog sync's next pass, as the
owner's own books do. Nothing of the request names an account, user or
other library, and the library never learns which person's copy was
sent.

| Item | Kind | Summary |
| --- | --- | --- |
| [`RequestAcquirer`](#requestacquirer) | trait | Queues the download of a book this branch accepted a request for. |
| [`DaemonAcquirer`](#daemonacquirer) | struct | The daemon's `RequestAcquirer`: an ordinary acquire job, with the daemon's own authority (the request was accepted under the link's listing settings, which the branch's operator chose). |
| [`RequestTaker`](#requesttaker) | struct | Takes one link's interlibrary requests. |
| [`TakeReport`](#takereport) | struct | What one pass did. |
| [`REQUEST_POLL`](#request_poll) | constant | Between claims while connected, in case a wake was missed. |

## Traits

### RequestAcquirer

```rust
pub trait RequestAcquirer: Send + Sync + 'static {
    fn acquire(&self, title: &AcquireTitle) -> impl Future<Output = Result<()>> + Send;
}
```

Queues the download of a book this branch accepted a request for.

#### RequestAcquirer::acquire

```rust
fn acquire(&self, title: &AcquireTitle) -> impl Future<Output = Result<()>> + Send
```

Queues an acquire of `title` in this install's own library, on the
account that holds it.

Implemented by: `DaemonAcquirer`

## Structs

### DaemonAcquirer

```rust
pub struct DaemonAcquirer {
    pub state: Arc<AppState>,
}
```

The daemon's [`RequestAcquirer`]: an ordinary acquire job, with the
daemon's own authority (the request was accepted under the link's
listing settings, which the branch's operator chose).

**Fields**

- `state`: The branch daemon whose job queue takes the acquire.

Implements: `RequestAcquirer`

### RequestTaker

```rust
pub struct RequestTaker<A> {
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
    pub acquirer: A,
}
```

Takes one link's interlibrary requests.

**Fields**

- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.
- `acquirer`: Queues the downloads.

#### RequestTaker::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs passes until `shutdown` turns true.

#### RequestTaker::take_once

```rust
pub async fn take_once(&self) -> Result<TakeReport>
```

Claims and answers request batches until none is left (or
`MAX_BATCHES_PER_PASS`).

##### Errors

Returns an error when the library cannot be reached or refuses, or
the link cannot be read.

### TakeReport

```rust
pub struct TakeReport {
    pub accepted: usize,
    pub not_listed: usize,
    pub failed: usize,
}
```

What one pass did.

**Fields**

- `accepted`: Requests accepted.
- `not_listed`: Requests answered "not listed".
- `failed`: Requests that failed here.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Constants

### REQUEST_POLL

```rust
pub const REQUEST_POLL: Duration = _;
```

Between claims while connected, in case a wake was missed.
