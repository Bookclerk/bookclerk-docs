# bookclerkd_link::library_link

This daemon as a branch node of libraries (H-4 design, steps 7-8).

Every active `library_links` row in this install's database gets one
[`HostClient`]: it connects to the owner's node socket under the
transport policy and the link's SPKI pin, authenticates with the node
keys sealed at enrollment, heartbeats, acks the wakes a subscriber
received (one none receives stays unacked on the owner), and resumes
held fences across reconnects. A database swap on config reload stops
every client and starts one per active link of the new store, so no
client keeps dialing with the previous store's links and keys. A link
joined while the daemon runs gets a client at once for a join through
this daemon ([`start_link_now`](#start_link_now), the SPA's Join wizard and invite tab),
and within `LINK_POLL` for one the CLI recorded. A link
that stops being active while its client runs (Leave library or
`bookclerk libraries leave`, which also delete its keys) stops the client
within [`consent::CONSENT_POLL`](consent.md#consent_poll); [`leave_link`](#leave_link) tells the owner first
(`node.leaving`) and stops the client at once. A link re-enrolled as
another node (`bookclerk libraries join` again) stops the client of the
previous node the same way, and once it and its consent supervisor have
exited a client is started for the new node.

Each link also runs a [`consent::LinkSupervisor`]: it reads what the
owner deployed here, records each plugin's request in
`remote_plugin_consents`, materializes and configures only what this
host's operator approved (`bookclerk libraries approve`), and tells the
client which plugin keys it may claim jobs for. The client sends that
set with every claim, so the owner never hands it a job for a plugin
this host has not consented to; a revoke cancels and gives back held
jobs of that plugin.

A claimed job runs through a [`JobTransport`](../../bookclerkd_core/job_handler.md#jobtransport) ([`TransportRunner`](#transportrunner)) with
the owner's handed secrets and token write-back on [`JobExecCtx::host`](../../bookclerkd_core/job_handler.md#jobexecctx)
and the guest's `CONFIG`, `SECRETS` and store credentials on
`JobExecCtx::host_bindings` ([`remote_bindings::host_job_bindings`](../../bookclerkd_core/remote_bindings.md#host_job_bindings)).
The transport is [`host_jobs::HostJobTransport`]: it spawns the owner's
plugin jailed under the consented grant and returns a scan's rows in
fenced results batches, or streams an acquire's files to the owner
(step 9). Scans and acquires run on a host ([`HOST_RUNNABLE_KINDS`](#host_runnable_kinds)).
The in-process transport refuses host jobs outright, since it would run
them against this install's own library.

Every running link holds a share of this machine ([`capacity`](../../bookclerkd_core/capacity.md)): the
branch's own work first, then equal shares within each link's cap. The
client claims no more than its share, and its heartbeat reports the
owner only that part of the machine's CPU and memory.

Each link's [`window::WindowReader`](window.md#windowreader) reads the library's books, marked
where they are this install's person's, into Library → "Books in other
libraries". The link's "Keep copies on this computer" setting decides
only whether the branch takes the library's copies of its person's
books; it takes the library's work either way.

A close with 4403 (this node revoked) marks the link `revoked`, cancels
held work, and stops that client; the link is not dialed again.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TransportRunner`](#transportrunner) | struct | Runs jobs a library handed this host through a `JobTransport`, the same path the daemon's own workers take. |
| [`is_link_running`](#is_link_running) | function | True while a client for `library_id` runs in this process (tests). |
| [`start_link_now`](#start_link_now) | function | Starts a client for `library_id` now (a join through this daemon), with no restart: the supervisor started by `spawn_library_links` is woken to start the link, and this waits up to `START_NOW_TIMEOUT` for a client running as the link's current node. A client of an enrollment the join replaced is stopped first (within `consent::CONSENT_POLL`), so a join over a still-active link can take that long. |
| [`leave_link`](#leave_link) | function | Leave library: tells the owner (`node.leaving`, through the running client of the node the link names or, when none runs here as that node, a short connection with the link's keys), then marks that node's link `left`, deletes its node keys, and stops the client. A link a join enrolled as another node meanwhile is not left (an error). |
| [`spawn_library_links`](#spawn_library_links) | function | Starts the library-link supervisor: one host client per active link of the live library, restarted on the new store whenever `AppState::library_swaps` changes. |
| [`HOST_MAX_JOBS`](#host_max_jobs) | constant | The most jobs one host client holds at once; its share of the machine (`capacity`) is usually smaller. |
| [`HOST_RUNNABLE_KINDS`](#host_runnable_kinds) | constant | Job kinds a host claims: a scan returns its rows in fenced results batches, an acquire streams its files to the owner. |
| [`INVALID_HANDED_JOB`](#invalid_handed_job) | constant | Error kind for a handed job this daemon cannot decode. |
| [`LEAVE_NOTICE_TIMEOUT`](#leave_notice_timeout) | constant | How long Leave library waits for the owner to answer `node.leaving`. |

## Re-exports

- [`bookclerkd_core::capacity`](../../bookclerkd_core/capacity.md)
- [`bookclerkd_core::remote_bindings`](../../bookclerkd_core/remote_bindings.md)

## Modules

- [`api`](api.md): Operator API for host consent (H-4 design, step 8):
- [`catalog_lookup`](catalog_lookup.md): On a branch: answering the catalog questions of the library it joined (`control_plane::catalog_lookup`).
- [`catalog_sync`](catalog_sync.md): On a branch: sharing this library's books with the library it joined (branches of branches).
- [`connections`](connections.md): Store connections across the libraries this install is a branch of ("Accounts on every instance" in the library catalog network ADR).
- [`consent`](consent.md): Host consent for owner plugins, per library link (H-4 design, section 5; step 8).
- [`host_jobs`](host_jobs.md): How a host runs a job a library handed it (H-4 step 9).
- [`join`](join.md): Operator API for joining a library from the web UI, and for leaving one (the welcome screen, the Join wizard and its "I have an invite" tab, and Settings → Branches → Leave library).
- [`keeper`](keeper.md): A branch keeping its person's single-keeper store accounts fresh in the libraries it shares them with ("one refresh keeper" in the library catalog network ADR; `bookclerk_control_plane::apply_keeper_update` is the library's side).
- [`linked_feed`](linked_feed.md): On a branch: trading Discover feeds for its Owner with the library it joined (`docs/adr/person-state.md`, *Linked recommendations*).
- [`offered_chapters`](offered_chapters.md): The chapters a copy offer carries beside its files.
- [`person_sync`](person_sync.md): On a branch: keeping its Owner's own state in step with the library it joined (`docs/adr/person-state.md`).
- [`requests`](requests.md): On a branch: taking the interlibrary requests of the library it joined (`control_plane::branch_requests`).
- [`window`](window.md): On a branch: reading the books of the library a link joined (`control_plane::window_books`).

## Structs

### TransportRunner

```rust
pub struct TransportRunner<T> {
    /* private fields */
}
```

Runs jobs a library handed this host through a [`JobTransport`](../../bookclerkd_core/job_handler.md#jobtransport),
the same path the daemon's own workers take.

#### TransportRunner::new

```rust
pub fn new(transport: T, catalog: Arc<RemoteCatalog>) -> Self
```

A runner over `transport` for the instances in `catalog`.

Implements: `HostJobRunner`

## Functions

### is_link_running

```rust
pub fn is_link_running(library_id: &str) -> bool
```

True while a client for `library_id` runs in this process (tests).

### start_link_now

```rust
pub async fn start_link_now(state: &Arc<AppState>, library_id: &str) -> bool
```

Starts a client for `library_id` now (a join through this daemon), with
no restart: the supervisor started by [`spawn_library_links`](#spawn_library_links) is woken
to start the link, and this waits up to `START_NOW_TIMEOUT` for a
client running as the link's current node. A client of an enrollment
the join replaced is stopped first (within [`consent::CONSENT_POLL`](consent.md#consent_poll)),
so a join over a still-active link can take that long.

#### Returns

Whether a client for the link's current enrollment runs.

### leave_link

```rust
pub async fn leave_link(
    state: &Arc<AppState>,
    library_id: &str,
    node_id: Option<&str>,
) -> Result<Option<(LibraryLink, bool)>>
```

Leave library: tells the owner (`node.leaving`, through the running
client of the node the link names or, when none runs here as that node,
a short connection with the link's keys), then marks that node's link
`left`, deletes its node keys, and stops the client. A link a join
enrolled as another node meanwhile is not left (an error).

#### Arguments

* `node_id` - when set, the node the caller means to leave: a link now
  enrolled as another node is kept and the answer is `None`.

#### Returns

The link as it now stands and whether the owner accepted the notice;
`None` when there is no such link, or it names another node than
`node_id`.

#### Errors

Returns the read or write error of the local leave.

### spawn_library_links

```rust
pub fn spawn_library_links(state: Arc<AppState>)
```

Starts the library-link supervisor: one host client per active link of
the live library, restarted on the new store whenever
`AppState::library_swaps` changes.

## Constants

### HOST_MAX_JOBS

```rust
pub const HOST_MAX_JOBS: usize = capacity::MAX_MACHINE_SLOTS;
```

The most jobs one host client holds at once; its share of the machine
([`capacity`](../../bookclerkd_core/capacity.md)) is usually smaller.

### HOST_RUNNABLE_KINDS

```rust
pub const HOST_RUNNABLE_KINDS: &[&str] = _;
```

Job kinds a host claims: a scan returns its rows in fenced results
batches, an acquire streams its files to the owner.

### INVALID_HANDED_JOB

```rust
pub const INVALID_HANDED_JOB: &str = "invalid_job";
```

Error kind for a handed job this daemon cannot decode.

### LEAVE_NOTICE_TIMEOUT

```rust
pub const LEAVE_NOTICE_TIMEOUT: Duration = _;
```

How long Leave library waits for the owner to answer `node.leaving`.
