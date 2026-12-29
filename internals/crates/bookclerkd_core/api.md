# bookclerkd_core::api

The shared daemon state ([`AppState`](#appstate)) and the request helpers every
route handler uses: the API deadline middleware, trace continuation, and
small answers shared across handlers. The router itself is assembled in
the daemon.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AppState`](#appstate) | struct | Shared daemon state. |
| [`TrayHandoffTicket`](#trayhandoffticket) | struct | In-process tray Open Bookclerk ticket: hash of a one-time code plus expiry. |
| [`TrayHandoffHolder`](#trayhandoffholder) | enum | Whose browser may use a one-time sign-in code. |

## Structs

### AppState

```rust
pub struct AppState {
    pub config: Arc<RwLock<Config>>,
    pub library: Arc<RwLock<LibraryStore>>,
    pub database_registry: Arc<RwLock<DatabaseRegistry>>,
    pub job_notify: Arc<Notify>,
    pub capacity: Arc<CapacityShares>,
    pub job_runtime: Arc<RwLock<()>>,
    pub work_lock: Mutex<()>,
    pub discover_gate: Arc<Semaphore>,
    pub work_vectors: Arc<WorkVectors>,
    pub taste_jobs: TasteJobs,
    pub integrations: Arc<RwLock<IntegrationRegistry>>,
    pub sources: Arc<RwLock<SourceRegistry>>,
    pub destinations: Arc<RwLock<DestinationRegistry>>,
    pub auth: Arc<RwLock<Arc<OperatorAuthState>>>,
    pub reload_lock: Mutex<()>,
    pub listen_reload: Arc<Notify>,
    pub last_bound_listen: RwLock<Option<ListenAddrs>>,
    pub bound_addrs: RwLock<Vec<SocketAddr>>,
    pub tray: RwLock<Option<SharedTrayConfig>>,
    pub tray_handoff: Mutex<Option<TrayHandoffTicket>>,
    pub deployment_runtime: OnceLock<Arc<LiveDeploymentRuntime>>,
    pub node_api_tls_bound: Mutex<Option<SocketAddr>>,
    pub library_swaps: Sender<u64>,
    pub catalog_lease: Mutex<CatalogLease>,
    pub covers: Arc<CoverService>,
    pub samples: Arc<SampleService>,
    pub hooks: OnceLock<Arc<dyn DaemonHooks>>,
}
```

Shared daemon state.

**Fields**

- `config`: Live daemon config swapped under `reload_lock`; handlers clone then drop the read lock.
- `library`: Shared library store; clone the handle and drop the lock before awaiting DB I/O.
- `database_registry`: The database plugin guest loaded at startup. Reload refuses a config
  that names a different database target, so it is not replaced while
  the daemon runs.
- `job_notify`: Wakes the durable job worker when a new row is admitted.
- `capacity`: How this node splits its machine between its own work and each
  library it is a branch of ([`crate::library_link::capacity`](capacity.md)).
- `job_runtime`: Shared barrier covering admission, claim, and handler execution.
  
  Workers and admission hold a read permit. Reload no longer swaps the
  database, so the daemon itself never takes the write permit; tests
  take it to wait until no worker is between admission and claim.
- `work_lock`: Serialize scan/acquire work so jobs do not thrash the same accounts.
  
  This is about store rate limits and the shared `StorageIndex`, not about
  CPU: codec concurrency is bounded by the media worker pool instead.
  Letting independent books acquire in parallel needs a concurrency-safe
  storage index first.
- `discover_gate`: Cap concurrent discover/embed work so ONNX load + inference cannot saturate
  the Tokio blocking pool (and starve accept / `/health`) under page refresh.
- `work_vectors`: This node's in-memory index of the library's work vectors, read by
  search by meaning and "more like this".
- `taste_jobs`: The jobs Discover's event consumer last queued for a change the
  whole library reads.
- `integrations`: Loaded integration guests used by watchers, the portal, and listening sync.
- `sources`: Loaded storefront source guests used by scan, acquire, and discover.
- `destinations`: Loaded output destinations that receive acquire artifacts.
- `auth`: Operator auth runtime (enabled flag + token + sessions). Replaced on reload.
  
  Readers clone the inner [`Arc`](https://doc.rust-lang.org/stable/alloc/sync/struct.Arc.html) and drop the `RwLock` immediately so login /
  authorize paths never hold the writer out across handler `.await`s.
- `reload_lock`: Serializes config reload so candidate runtime swaps are not interleaved.
- `listen_reload`: Wakes the HTTP server to rebind when `daemon.listen` changes on config reload.
- `last_bound_listen`: Last successfully bound listen set; used to roll back a failed rebind.
- `bound_addrs`: Addresses the web listeners hold now, which can be fewer than
  configured: an address another program has is skipped. Decides where
  a sign-in link may point (see [`crate::origin::sign_in_origin`](origin.md#sign_in_origin)).
- `tray`: Optional tray handle so reload can refresh token / auth_enabled / listen.
- `tray_handoff`: Single-use tray Open Bookclerk ticket (hash + deadline). Replaced on prepare; restart clears it.
- `deployment_runtime`: Guest sessions for deployed instances. One map for the process lifetime.
- `node_api_tls_bound`: Where the node API's TLS listener is bound, while it is. That listener
  starts with the server and outlives config reloads, so a reload that
  turns auth off is checked against it as well as the new config.
- `library_swaps`: Counts replacements of [`Self::library`](#appstate); the library-link and clerk
  supervisors restart their host clients when it changes. Reload refuses
  a different database target, so the daemon does not bump it today.
- `catalog_lease`: Membership last verified against deployment and grant authority.
- `covers`: Signs cover URLs into same-origin paths and serves the processed
  images (`GET /api/covers/{token}/{size}`).
- `samples`: Signs store sample URLs into same-origin paths and keeps encoded
  book samples (`GET /api/samples/{token}`,
  `GET /api/library/editions/{id}/sample`).
- `hooks`: The daemon's behavior that feature crates start through the state
  (see [`crate::hooks`](hooks.md)); set by the daemon when it builds the state.
  A state without it takes no branch copy and reconciles nothing.

#### AppState::library_snapshot

```rust
pub async fn library_snapshot(&self) -> LibraryStore
```

Cheap clone of the live library handle; drop the read lock before awaiting DB I/O.

#### AppState::storage_registry

```rust
pub async fn storage_registry(&self) -> RwLockReadGuard<'_, DestinationRegistry>
```

The storage registry with every slot's role read again from its
stored `core.intake` document, for a routing decision (where an
acquire writes, which drop folders are listed): a role changed since
a guest started takes effect here, not at its next restart.

#### AppState::auth_snapshot

```rust
pub async fn auth_snapshot(&self) -> Arc<OperatorAuthState>
```

Clone the live operator auth `Arc` and drop the lock before further `.await`s.

#### AppState::deployment_runtime

```rust
pub fn deployment_runtime(&self) -> Arc<LiveDeploymentRuntime>
```

Reconciler session map for this process. The first call creates it.

### TrayHandoffTicket

```rust
pub struct TrayHandoffTicket {
    pub code_hash: String,
    pub deadline: Instant,
    pub holder: TrayHandoffHolder,
}
```

In-process tray Open Bookclerk ticket: hash of a one-time code plus expiry.

**Fields**

- `code_hash`: SHA-256 hex of the plaintext code returned to the tray (never the code itself).
- `deadline`: Instant after which GET must fail closed.
- `holder`: Whose browser may use the code.

## Enums

### TrayHandoffHolder

```rust
pub enum TrayHandoffHolder {
    AnyoneHere,
    DaemonUser,
}
```

Whose browser may use a one-time sign-in code.

**Variants**

- `AnyoneHere`: Whoever was given the code: `bookclerk login` printed it for someone
  who may open it in any browser on this computer.
- `DaemonUser`: Only a program of the user the daemon runs as: the tray opened that
  user's own browser, and the code may show in its command line.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
