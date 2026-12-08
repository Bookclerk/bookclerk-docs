# bookclerk_db_exec::notify

Publishing commit notices (`AdapterExecuteRequest.commitNotices`) on the
engine: PostgreSQL `NOTIFY` inside the request's own transaction, so the
server delivers it only if that transaction commits.

Each published notice names an engine channel built from the portable
channel ([`engine_channel`](#engine_channel)) and carries this process's
[`notify_origin`](#notify_origin) as its payload, so the process's own listener can drop
the echo of its own commits (they already woke its workers locally).
Other engines publish nothing here: SQLite serves one process, whose
commits wake its workers in process.

| Item | Kind | Summary |
| --- | --- | --- |
| [`engine_channel`](#engine_channel) | function | The engine channel `channel` is published and listened on. |
| [`channel_from_engine`](#channel_from_engine) | function | The portable channel behind an engine channel name, or `None` for a name that is not one of `engine_channel`'s. |
| [`notify_origin`](#notify_origin) | function | This process's notice origin (the payload of the notices it publishes). |
| [`ENGINE_CHANNEL_PREFIX`](#engine_channel_prefix) | constant | Prefix of every engine channel a portable channel maps to, so Bookclerk channels never collide with anyone else's on a shared server. |

## Functions

### engine_channel

```rust
pub fn engine_channel(channel: &SubscriptionChannel) -> String
```

The engine channel `channel` is published and listened on.

### channel_from_engine

```rust
pub fn channel_from_engine(name: &str) -> Option<SubscriptionChannel>
```

The portable channel behind an engine channel name, or `None` for a
name that is not one of [`engine_channel`](#engine_channel)'s.

### notify_origin

```rust
pub fn notify_origin() -> &'static str
```

This process's notice origin (the payload of the notices it publishes).

## Constants

### ENGINE_CHANNEL_PREFIX

```rust
pub const ENGINE_CHANNEL_PREFIX: &str = "bookclerk_";
```

Prefix of every engine channel a portable channel maps to, so Bookclerk
channels never collide with anyone else's on a shared server.
