# bookclerk_plugin_abi::db_notify

Post-commit wake-up hints between processes that share a database
(`AdapterDatabaseSession.subscribe` / `awaitNotifications`, and
`AdapterExecuteRequest.commitNotices`).

A host that writes the library asks the adapter, per request, to publish
a [`SubscriptionChannel`](#subscriptionchannel) when the request's transaction commits and one
of the listed statements changed a row ([`DbCommitNotice`](#dbcommitnotice)). Every other
host on the same database that [`subscribe`](README.md#adapterdatabasesessionsubscribe)d
to that channel hears it on its next `awaitNotifications`
([`DbNotifications`](#dbnotifications)). PostgreSQL realizes this with `LISTEN`/`NOTIFY`.

The hints are never messages: they fold together, they are lost when a
listener reconnects (the answer then says [`DbNotifications::resynced`](#dbnotifications)),
and a subscriber always re-reads the database it waits on.

Everything here is sans-IO, so the `abi_decode` fuzz target and the
host drive the same checks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SubscriptionChannel`](#subscriptionchannel) | struct | A validated subscription channel name: 1 to `MAX_SUBSCRIPTION_CHANNEL_BYTES` bytes of `a`-`z`, `0`-`9` and `_`, starting with a letter. |
| [`DbSubscriptionId`](#dbsubscriptionid) | struct | An opaque subscription id an adapter answered from `subscribe`, valid only on the session that opened it. |
| [`DbCommitNotice`](#dbcommitnotice) | struct | One wake-up hint to publish when an execute request's transaction commits (`DbCommitNotice` on the wire). |
| [`DbNotifications`](#dbnotifications) | struct | One `awaitNotifications` answer. |
| [`validate_subscribe_channels`](#validate_subscribe_channels) | function | Checks a `subscribe` channel list: 1 to `MAX_SUBSCRIPTION_CHANNELS` names, no repeats. |
| [`validate_commit_notices`](#validate_commit_notices) | function | Checks a request's commit notices against its statement count: at most `MAX_COMMIT_NOTICES_PER_REQUEST` notices, each with at least one statement index, every index below `statement_count`, and no channel twice. |
| [`fired_channels`](#fired_channels) | function | The channels of `notices` that fire for `results`, in notice order. |
| [`MAX_SUBSCRIPTION_CHANNEL_BYTES`](#max_subscription_channel_bytes) | constant | Longest `SubscriptionChannel`, in bytes. |
| [`MAX_SUBSCRIPTION_CHANNELS`](#max_subscription_channels) | constant | Most channels one `subscribe` names, and so most channels one `DbNotifications` answer may carry. |
| [`MAX_COMMIT_NOTICES_PER_REQUEST`](#max_commit_notices_per_request) | constant | Most `DbCommitNotice`s on one adapter execute request. |
| [`MAX_NOTIFICATION_WAIT_MS`](#max_notification_wait_ms) | constant | Longest wait one `awaitNotifications` may ask for, in milliseconds. |

## Structs

### SubscriptionChannel

```rust
pub struct SubscriptionChannel(/* private */);
```

A validated subscription channel name: 1 to
[`MAX_SUBSCRIPTION_CHANNEL_BYTES`](#max_subscription_channel_bytes) bytes of `a`-`z`, `0`-`9` and `_`,
starting with a letter.

The restricted alphabet lets an adapter build an engine channel name
from it without quoting.

#### SubscriptionChannel::parse

```rust
pub fn parse(name: &str) -> Result<Self>
```

Parses a channel name.

##### Errors

`invalid_params` when `name` is empty, too long, starts with
anything but `a`-`z`, or holds a byte outside `a`-`z`, `0`-`9`, `_`.

#### SubscriptionChannel::as_str

```rust
pub fn as_str(&self) -> &str
```

The channel name.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### DbSubscriptionId

```rust
pub struct DbSubscriptionId(pub String);
```

An opaque subscription id an adapter answered from `subscribe`, valid
only on the session that opened it.

#### DbSubscriptionId::as_str

```rust
pub fn as_str(&self) -> &str
```

The id text.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `PartialEq`

### DbCommitNotice

```rust
pub struct DbCommitNotice {
    pub channel: SubscriptionChannel,
    pub statements: Vec<u32>,
}
```

One wake-up hint to publish when an execute request's transaction
commits (`DbCommitNotice` on the wire).

**Fields**

- `channel`: The channel to publish.
- `statements`: Zero-based indexes of the request's statements whose changed rows
  fire the hint.

#### DbCommitNotice::fires

```rust
pub fn fires(&self, results: &[StatementResult]) -> bool
```

Whether this hint fires for a transaction whose statements answered
`results`: when a listed statement changed a row (reported rows
affected, or returned a row). Indexes past `results` never fire.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DbNotifications

```rust
pub struct DbNotifications {
    pub channels: Vec<SubscriptionChannel>,
    pub resynced: bool,
}
```

One `awaitNotifications` answer.

**Fields**

- `channels`: Subscribed channels another process published since the previous
  answer, each at most once.
- `resynced`: The adapter may have missed hints since the previous answer; the
  subscriber re-reads everything it waits on.

#### DbNotifications::admit

```rust
pub fn admit(self, subscribed: &[SubscriptionChannel]) -> Result<Self>
```

Admits an adapter's answer for a subscription to `subscribed`: every
channel is one of them, none appears twice.

The adapter is a confined helper, so the host checks its answer
before acting on it.

##### Errors

`internal` when the answer names an unsubscribed channel or repeats
one.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### validate_subscribe_channels

```rust
pub fn validate_subscribe_channels(channels: &[SubscriptionChannel]) -> Result<()>
```

Checks a `subscribe` channel list: 1 to [`MAX_SUBSCRIPTION_CHANNELS`](#max_subscription_channels)
names, no repeats.

#### Errors

`invalid_params` when the list is empty, too long or repeats a name.

### validate_commit_notices

```rust
pub fn validate_commit_notices(
    notices: &[DbCommitNotice],
    statement_count: usize,
) -> Result<()>
```

Checks a request's commit notices against its statement count: at most
[`MAX_COMMIT_NOTICES_PER_REQUEST`](#max_commit_notices_per_request) notices, each with at least one
statement index, every index below `statement_count`, and no channel
twice.

#### Errors

`invalid_params` naming the first problem.

### fired_channels

```rust
pub fn fired_channels<'a>(
    notices: &'a [DbCommitNotice],
    results: &[StatementResult],
) -> Vec<&'a SubscriptionChannel>
```

The channels of `notices` that fire for `results`, in notice order.

## Constants

### MAX_SUBSCRIPTION_CHANNEL_BYTES

```rust
pub const MAX_SUBSCRIPTION_CHANNEL_BYTES: u32 = crate::plugin_capnp::MAX_SUBSCRIPTION_CHANNEL_BYTES;
```

Longest [`SubscriptionChannel`](#subscriptionchannel), in bytes.

### MAX_SUBSCRIPTION_CHANNELS

```rust
pub const MAX_SUBSCRIPTION_CHANNELS: u32 = crate::plugin_capnp::MAX_SUBSCRIPTION_CHANNELS;
```

Most channels one `subscribe` names, and so most channels one
[`DbNotifications`](#dbnotifications) answer may carry.

### MAX_COMMIT_NOTICES_PER_REQUEST

```rust
pub const MAX_COMMIT_NOTICES_PER_REQUEST: u32 = crate::plugin_capnp::MAX_COMMIT_NOTICES_PER_REQUEST;
```

Most [`DbCommitNotice`](#dbcommitnotice)s on one adapter execute request.

### MAX_NOTIFICATION_WAIT_MS

```rust
pub const MAX_NOTIFICATION_WAIT_MS: u32 = crate::plugin_capnp::MAX_NOTIFICATION_WAIT_MS;
```

Longest wait one `awaitNotifications` may ask for, in milliseconds.
