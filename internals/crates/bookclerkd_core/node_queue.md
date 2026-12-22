# bookclerkd_core::node_queue

Consumer side of this node's `node.<node_id>` queue.

Deployment and configuration writes (from this daemon, another node, or
the CLI) publish a `NodeMessage` onto the target node's queue. The
daemon registers itself as that queue's only consumer, and each delivery
wakes the deployment or configuration reconciler instead of a fixed 5 s
re-read. Reconcilers still run one slow backstop pass so a message
dispatched while this node's catalog row was not live is not lost for
long.

| Item | Kind | Summary |
| --- | --- | --- |
| [`deployment_wakeup`](#deployment_wakeup) | function | Waits until a deployment wakeup arrives (a stored permit returns at once). |
| [`config_wakeup`](#config_wakeup) | function | Waits until a configuration wakeup arrives. |
| [`placement_wakeup`](#placement_wakeup) | function | Waits until a placement wakeup arrives. |
| [`requirements_wakeup`](#requirements_wakeup) | function | Waits until a requirements-sweep wakeup arrives. |
| [`wake_requirements_sweep`](#wake_requirements_sweep) | function | Asks for a requirements sweep soon (after a deployment write that this node made or learned of). |
| [`wake_for`](#wake_for) | function | Wakes the reconcilers a message concerns. `notify_one` stores a permit, so a wakeup that lands mid-pass runs one more pass afterwards. |
| [`node_id`](#node_id) | function | This node's id, or `None` when the identity file cannot be read. |
| [`consumer_id`](#consumer_id) | function | Catalog id this node claims its own queue's deliveries under. |
| [`upsert_catalog_row`](#upsert_catalog_row) | function | Heartbeats this node's consumer row: one subscription to `node.<node_id>`. |
| [`run_node_delivery`](#run_node_delivery) | function | Handles one claimed delivery for this node's consumer: wake the matching reconciler and ack. A body that is not a `NodeMessage` is dead-lettered (a newer node may publish a type this one does not know; the backstop pass still converges). A message whose payload the outbox has since cleared is expired: reconciliation read it before the clear and dispatched it after, and what it carried was only useful in flight. |
| [`spawn_woken_loop`](#spawn_woken_loop) | function | Runs `pass` now, then again after each wakeup or `RECONCILE_BACKSTOP`, as the background service `service`, each pass in a root span of its own. |
| [`deployment_wait`](#deployment_wait) | function | `deployment_wakeup` as a `WakeFuture`. |
| [`config_wait`](#config_wait) | function | `config_wakeup` as a `WakeFuture`. |
| [`WakeFuture`](#wakefuture) | type alias | Boxed wakeup future for `spawn_woken_loop`. |
| [`RECONCILE_BACKSTOP`](#reconcile_backstop) | constant | Backstop reconcile cadence when no node-queue wakeup arrives. |

## Functions

### deployment_wakeup

```rust
pub async fn deployment_wakeup()
```

Waits until a deployment wakeup arrives (a stored permit returns at once).

### config_wakeup

```rust
pub async fn config_wakeup()
```

Waits until a configuration wakeup arrives.

### placement_wakeup

```rust
pub async fn placement_wakeup()
```

Waits until a placement wakeup arrives.

### requirements_wakeup

```rust
pub async fn requirements_wakeup()
```

Waits until a requirements-sweep wakeup arrives.

### wake_requirements_sweep

```rust
pub fn wake_requirements_sweep()
```

Asks for a requirements sweep soon (after a deployment write that this
node made or learned of).

### wake_for

```rust
pub fn wake_for(message: &NodeMessage)
```

Wakes the reconcilers a message concerns. `notify_one` stores a permit,
so a wakeup that lands mid-pass runs one more pass afterwards.

### node_id

```rust
pub fn node_id(files_dir: &Path) -> Option<String>
```

This node's id, or `None` when the identity file cannot be read.

### consumer_id

```rust
pub fn consumer_id(files_dir: &Path) -> Option<String>
```

Catalog id this node claims its own queue's deliveries under.

### upsert_catalog_row

```rust
pub async fn upsert_catalog_row(library: &LibraryStore, files_dir: &Path)
```

Heartbeats this node's consumer row: one subscription to `node.<node_id>`.

### run_node_delivery

```rust
pub async fn run_node_delivery(
    library: &LibraryStore,
    event: &DomainEventRecord,
    delivery: &EventDeliveryRecord,
)
```

Handles one claimed delivery for this node's consumer: wake the matching
reconciler and ack. A body that is not a `NodeMessage` is dead-lettered
(a newer node may publish a type this one does not know; the backstop
pass still converges). A message whose payload the outbox has since
cleared is expired: reconciliation read it before the clear and
dispatched it after, and what it carried was only useful in flight.

### spawn_woken_loop

```rust
pub fn spawn_woken_loop<F, Fut>(
    service: &'static str,
    state: Arc<AppState>,
    wait: fn() -> WakeFuture,
    pass: F,
)
where
    F: FnMut(Arc<AppState>) -> Fut + Send + 'static,
    Fut: Future<Output = ()> + Send,
```

Runs `pass` now, then again after each wakeup or [`RECONCILE_BACKSTOP`](#reconcile_backstop),
as the background service `service`, each pass in a root span of its
own.

### deployment_wait

```rust
pub fn deployment_wait() -> WakeFuture
```

[`deployment_wakeup`](#deployment_wakeup) as a [`WakeFuture`](#wakefuture).

### config_wait

```rust
pub fn config_wait() -> WakeFuture
```

[`config_wakeup`](#config_wakeup) as a [`WakeFuture`](#wakefuture).

## Type aliases

### WakeFuture

```rust
pub type WakeFuture = Pin<Box<dyn Future<Output = ()> + Send>>;
```

Boxed wakeup future for [`spawn_woken_loop`](#spawn_woken_loop).

## Constants

### RECONCILE_BACKSTOP

```rust
pub const RECONCILE_BACKSTOP: Duration = _;
```

Backstop reconcile cadence when no node-queue wakeup arrives.
