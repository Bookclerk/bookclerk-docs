# bookclerk_plugin_database_postgres::budget

Connection budget of one node's PostgreSQL guest.

Every server connection the guest opens comes out of one
[`ConnectionBudget`](#connectionbudget), sized by `[database.postgres.connections]`
([`PostgresConnectionBudget`](../bookclerk_plugin_abi/db.md#postgresconnectionbudget)):

- The library pool holds `library` connections for the guest's life.
- `maintenance` connections are set aside for provisioning, dropping and
  staging restores; maintenance may also borrow unused binding room.
- `listener` connections are set aside for long-lived notification
  listeners ([`ConnectionBudget::try_listener_slot`](#connectionbudgettry_listener_slot)).
- Plugin database bindings share the rest (`PostgresConnectionBudget::binding_room`).
  Each binding's pool is opened lazily ([`BindingPool::lease`](#bindingpoollease)) with up to
  `per_binding` connections, fewer when the room is short. A binding pool
  with no lease, no checked-out connection and no open handle can be
  closed to make room for another binding, and reopens on its next use.

Because each pool's `max_connections` is the number of budget permits it
holds, the guest never has more than `max` server connections open, and a
binding waiting for room never waits on a connection held by its own
caller. Waits are bounded by `acquire_timeout_secs` (or the request's
deadline when that comes first) and fail with
`DbErr::ConnectionAcquire`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ConnectionBudget`](#connectionbudget) | struct | Connection budget shared by every pool one guest process opens. |
| [`MaintenanceConnection`](#maintenanceconnection) | struct | A maintenance pool held out of the budget until it is dropped. |
| [`ListenerConnection`](#listenerconnection) | struct | The listener's one-connection pool, held in the listener reserve until it is dropped. |
| [`BindingPool`](#bindingpool) | struct | One binding database's pool, opened on first use and closed when the budget needs its room back. |
| [`OpenPool`](#openpool) | struct | An open binding pool and the budget room it holds. |
| [`BindingLease`](#bindinglease) | struct | Keeps a binding pool open while held. |
| [`DEFAULT_APPLICATION_NAME`](#default_application_name) | constant | `application_name` the guest's connections report when the URL sets none, so operators can count them in `pg_stat_activity`. |

## Structs

### ConnectionBudget

```rust
pub struct ConnectionBudget {
    /* private fields */
}
```

Connection budget shared by every pool one guest process opens.

#### ConnectionBudget::new

```rust
pub fn new(
    settings: PostgresConnectionBudget,
    application_name: impl Into<String>,
) -> Result<Arc<Self>, DbErr>
```

Builds a budget from validated settings.

##### Arguments

* `settings` - The node's `[database.postgres.connections]`.
* `application_name` - Name set on connections whose URL names none
  (normally [`DEFAULT_APPLICATION_NAME`](#default_application_name)).

##### Errors

Returns `DbErr::Custom` when the settings fail
`PostgresConnectionBudget::validate`.

#### ConnectionBudget::settings

```rust
pub fn settings(&self) -> &PostgresConnectionBudget
```

The settings this budget enforces.

#### ConnectionBudget::acquire_timeout

```rust
pub fn acquire_timeout(&self) -> Duration
```

Longest any caller waits for a connection or budget room.

#### ConnectionBudget::deadline

```rust
pub fn deadline(&self, deadline_unix_ms: u64) -> Instant
```

When a wait that starts now must give up: after
[`Self::acquire_timeout`](#connectionbudgetacquire_timeout), or at `deadline_unix_ms` (Unix ms, `0` for
none) when that comes first.

#### ConnectionBudget::connect_library

```rust
pub async fn connect_library(&self, url: &str) -> Result<DatabaseConnection, DbErr>
```

Connects the library pool: `library` connections, opened as needed.

##### Errors

Returns when the URL is refused or cannot be mediated, or the first
connection fails.

#### ConnectionBudget::maintenance

```rust
pub async fn maintenance(
    self: &Arc<Self>,
    url: &str,
    schema: Option<String>,
    size: u32,
) -> Result<MaintenanceConnection, DbErr>
```

Opens a maintenance pool of `size` connections at `url`, held until
the returned value is dropped.

Takes a maintenance connection, or borrows binding room (closing an
idle binding pool if it must) when every maintenance connection is in
use.

##### Arguments

* `url` - Server URL as configured.
* `schema` - The one schema the connection resolves unqualified
  names in, if not the role's own search path.
* `size` - Connections the pool may hold: 1 for one statement at a
  time, [`MIN_POOL_CONNECTIONS`](../bookclerk_plugin_abi/db.md#min_pool_connections) for a pool that runs batches.

##### Errors

`DbErr::ConnectionAcquire` when no room frees up within
[`Self::acquire_timeout`](#connectionbudgetacquire_timeout) (or at once when the budget has no room for
maintenance at all), and connect errors.

#### ConnectionBudget::try_listener_slot

```rust
pub fn try_listener_slot(&self) -> Option<OwnedSemaphorePermit>
```

Takes a listener connection's place in the budget, if one is free.

The permit stands for one long-lived connection outside every pool;
hold it for as long as that connection is open.

#### ConnectionBudget::listener

```rust
pub async fn listener(&self, url: &str) -> Result<ListenerConnection, DbErr>
```

Opens the long-lived listener connection: one server connection
outside every pool, held in the budget's listener reserve until the
returned value is dropped.

##### Errors

`DbErr::ConnectionAcquire` at once when the listener reserve is
empty (`listener = 0`, or the one connection is already open), and
connect errors.

#### ConnectionBudget::binding

```rust
pub fn binding(self: &Arc<Self>, url: String) -> BindingPool
```

A lazily opened pool for the binding database at `url`.

Nothing connects until the first [`BindingPool::lease`](#bindingpoollease).

Implements: `Debug`

### MaintenanceConnection

```rust
pub struct MaintenanceConnection {
    /* private fields */
}
```

A maintenance pool held out of the budget until it is dropped.

#### MaintenanceConnection::connection

```rust
pub fn connection(&self) -> &DatabaseConnection
```

The connection.

#### MaintenanceConnection::close

```rust
pub async fn close(self)
```

Closes the connection and returns its room to the budget.

### ListenerConnection

```rust
pub struct ListenerConnection {
    /* private fields */
}
```

The listener's one-connection pool, held in the listener reserve until
it is dropped.

#### ListenerConnection::connection

```rust
pub fn connection(&self) -> &DatabaseConnection
```

The one-connection pool the listener connects and reconnects
through; the reserve permit stays held while this value lives.

### BindingPool

```rust
pub struct BindingPool {
    /* private fields */
}
```

One binding database's pool, opened on first use and closed when the
budget needs its room back.

#### BindingPool::lease

```rust
pub async fn lease(&self, deadline: Instant) -> Result<BindingLease, DbErr>
```

The pool, opening it first when it is closed.

While the returned lease is held the pool stays open. Opening takes
room from the budget (closing idle binding pools if it must), then
connects, pings and checks the server like the library open does.

##### Arguments

* `deadline` - When to give up waiting (see [`ConnectionBudget::deadline`](#connectionbudgetdeadline)).

##### Errors

`DbErr::ConnectionAcquire` when the pool cannot open by `deadline`,
and connect or readiness errors.

Implements: `Clone`, `Debug`

### OpenPool

```rust
pub struct OpenPool {
    /* private fields */
}
```

An open binding pool and the budget room it holds.

#### OpenPool::connection

```rust
pub fn connection(&self) -> &DatabaseConnection
```

The pool.

#### OpenPool::lanes

```rust
pub fn lanes(&self) -> &ConnectionLanes
```

Lanes sized to the pool.

#### OpenPool::size

```rust
pub fn size(&self) -> u32
```

How many connections the pool may hold.

### BindingLease

```rust
pub struct BindingLease {
    /* private fields */
}
```

Keeps a binding pool open while held.

Implements: `Deref`, `Drop`

## Constants

### DEFAULT_APPLICATION_NAME

```rust
pub const DEFAULT_APPLICATION_NAME: &str = "bookclerk";
```

`application_name` the guest's connections report when the URL sets none,
so operators can count them in `pg_stat_activity`.
