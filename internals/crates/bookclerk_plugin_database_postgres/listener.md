# bookclerk_plugin_database_postgres::listener

Commit-hint subscriptions on the library database (`subscribe` /
`awaitNotifications` / `unsubscribe`), served by one PostgreSQL
`LISTEN` connection per guest process.

The connection lives outside every pool, in the budget's listener
reserve ([`ConnectionBudget::listener`](budget.md#connectionbudgetlistener)). One task owns it: it runs
`LISTEN` for every channel any subscription names, and folds each
notification it hears into the pending set of the subscriptions that
name its channel. A notification whose payload is this process's own
origin ([`notify_origin`](../bookclerk_db_exec/notify.md#notify_origin)) is the echo of a commit this process made,
which already woke its own workers, and is dropped.

Hints are never messages. A subscription keeps a set of channels, not a
queue, so a burst of commits folds into one hint per channel and memory
stays bounded. When the connection is lost the task reconnects (with a
growing pause) and marks every subscription `resynced`, so each
subscriber re-reads the database: notifications sent while the
connection was down are gone.

The task reads a `Feed` that a `Connect` opens: a `PgListener` in
the guest, a scripted feed in the tests, so the reconnect and resync
paths are tested without a server.

Channels stay `LISTEN`ed after their last subscription ends; the set is
small (the host's handful of topics) and `UNLISTEN` would race a new
subscription to the same channel.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Subscriptions`](#subscriptions) | struct | Every subscription of the guest process and the task that feeds them. |
| [`MAX_SUBSCRIPTIONS`](#max_subscriptions) | constant | Most subscriptions one guest process keeps at once. The host opens one per library session; the bound keeps a misbehaving caller from growing the registry without end. |

## Structs

### Subscriptions

```rust
pub struct Subscriptions {
    /* private fields */
}
```

Every subscription of the guest process and the task that feeds them.

#### Subscriptions::new

```rust
pub fn new(budget: Arc<ConnectionBudget>, url: String) -> Self
```

Subscriptions on the library at `url`, listening through a
connection from `budget`'s listener reserve. Nothing connects until
the first [`Self::subscribe`](#subscriptionssubscribe).

#### Subscriptions::available

```rust
pub fn available(&self) -> bool
```

Whether this guest can serve subscriptions at all (its budget sets a
listener connection aside).

#### Subscriptions::subscribe

```rust
pub async fn subscribe(
    &self,
    channels: &[SubscriptionChannel],
) -> Result<DbSubscriptionId, PluginError>
```

Subscribes to `channels`, answering once each is `LISTEN`ed.

##### Errors

`unsupported` when the budget has no listener connection,
`unavailable` when [`MAX_SUBSCRIPTIONS`](#max_subscriptions) are open or the listener
cannot connect.

#### Subscriptions::wait

```rust
pub async fn wait(
    &self,
    id: &DbSubscriptionId,
    wait: Duration,
) -> Result<DbNotifications, PluginError>
```

Waits up to `wait` for hints on `id`, answering at once when some
are pending.

##### Errors

`not_found` for an unknown subscription.

#### Subscriptions::unsubscribe

```rust
pub fn unsubscribe(&self, id: &DbSubscriptionId)
```

Ends subscription `id`; unknown ids are success.

## Constants

### MAX_SUBSCRIPTIONS

```rust
pub const MAX_SUBSCRIPTIONS: usize = 64;
```

Most subscriptions one guest process keeps at once. The host opens one
per library session; the bound keeps a misbehaving caller from growing
the registry without end.
