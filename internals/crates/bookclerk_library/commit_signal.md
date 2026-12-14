# bookclerk_library::commit_signal

Post-commit signals: in-process wake-ups for the host's background
workers when a write they care about commits.

The job workers, the event dispatcher and delivery workers, the
placement scheduler and the link supervisors used to poll the database
every few seconds to find new work. An idle install spent most of its
database requests on those polls. Instead, each worker now waits on a
[`CommitWatch`](#commitwatch) for its [`CommitTopic`](#committopic) and keeps a long backstop poll
(about a minute) for what no signal reaches: another node's writes, a
lost signal, and work that comes due with time.

## Where signals come from

The library database host calls [`signal_committed`](#signal_committed) after a request it
sent the database plugin succeeded, and a [`PendingCommit`](#pendingcommit) holds the
topics of an open transaction until it commits. A statement signals its
table's topic only when it changed a row, so a pass that finds nothing
to do does not wake anyone, including itself.

The table a statement writes is read from its text by
[`written_table`](#written_table), a lexical check of the leading `INSERT`, `UPDATE`,
`DELETE` or `REPLACE`. A write it cannot place (a `WITH … INSERT`)
signals every topic: a spurious wake costs one pass, a missed one costs
up to a backstop.

## Other sources

[`signal`](#signal), [`signal_tables`](#signal_tables) and [`signal_channels`](#signal_channels) are the entry
points for any other source of commit news. A database with native
subscriptions (PostgreSQL `LISTEN`/`NOTIFY`) carries other nodes'
commits: the host attaches [`commit_notices`](#commit_notices) to each library write,
so the adapter publishes the topics a commit changed, and the daemon's
commit feed hands the channels it hears to [`signal_channels`](#signal_channels). Every
worker on this node then wakes as it does for a local write. Nothing
here depends on where the news came from.

## Other processes on this node

A `bookclerk` CLI command writes the same database from its own
process, so its commits signal only its own (empty) watches. Every
local commit, from [`signal_committed`](#signal_committed) or [`PendingCommit::committed`](#pendingcommitcommitted),
is also recorded for [`take_local_commits`](#take_local_commits). The CLI drains that after
a write and sends the topics to the node's `bookclerkd` over the
operator-authenticated loopback wake route, whose handler hands them to
[`signal`](#signal) like any other commit news. The daemon never forwards what
it receives, so news cannot loop.

## Guarantees

A signal is a hint, never a message: a worker that wakes re-reads the
database and may find nothing, and signals sent while it was busy fold
into one wake. The signals are process-wide, so two stores in one
process (tests, a library and a joined branch) wake each other's
workers; that costs only a pass.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CommitTopics`](#committopics) | struct | A set of `CommitTopic`s, as one bit per topic. |
| [`CommitWatch`](#commitwatch) | struct | A worker's view of one topic's signals. |
| [`WakeRequest`](#wakerequest) | struct | The body of the daemon's local wake route (`POST /api/local/wake`): the topics a local process committed, whose workers should look for work now. |
| [`PendingCommit`](#pendingcommit) | struct | The topics an open transaction has written so far, signalled when it commits and dropped when it rolls back. |
| [`CommitTopic`](#committopic) | enum | What a background worker waits for: a family of tables whose committed writes may give it work. |
| [`subscribe`](#subscribe) | function | A watch on `topic`. It waits for signals sent after this call. |
| [`generation`](#generation) | function | The topic's current generation: a counter that every signal of it moves on. A cache keyed by it is stale once the value changed. Only equality between two reads is meaningful. |
| [`signal`](#signal) | function | Wakes every watch on each topic in `topics`. |
| [`signal_topic`](#signal_topic) | function | Wakes every watch on `topic`: for news of a commit that arrived some other way than a table write (a node message saying another node changed the control plane). |
| [`signal_tables`](#signal_tables) | function | Wakes the watches of the topics `tables` belong to. The entry point for a source of commit news other than this process's own requests (a database's change feed that reports tables); see the module docs. |
| [`written_table`](#written_table) | function | The table a write statement names first after its verb: `INSERT [OR <action>] INTO <table>`, `REPLACE INTO <table>`, `UPDATE [OR <action>] <table>` or `DELETE FROM <table>`, matched without regard to case. |
| [`statement_topics`](#statement_topics) | function | The topics a statement signals once it commits, given what it did. |
| [`request_topics`](#request_topics) | function | The topics a committed request signals: those of each statement, read against its result in `reply`. |
| [`signal_committed`](#signal_committed) | function | Signals the topics of a request that committed on its own (not inside an open transaction). Call it only once the database answered success. |
| [`parse_wake_request`](#parse_wake_request) | function | Reads a local wake request body from its raw bytes, the way the daemon's route reads it: JSON into `WakeRequest` (the route uses the JSON extractor on the same type). For the `local_wake_request` fuzz target and its replay test. |
| [`take_local_commits`](#take_local_commits) | function | The topics this process's own commits signalled since the last call, and forgets them. A short-lived writer (the `bookclerk` CLI) sends them to the node's daemon so its workers wake for the CLI's writes; see the module docs. Outside news handed to `signal`, `signal_topic` or `signal_tables` is never included. |
| [`topic_channels`](#topic_channels) | function | Every topic's channel, in `CommitTopic::ALL` order: what a node subscribes to so it hears other nodes' commits. |
| [`commit_notices`](#commit_notices) | function | The commit notices to attach to `request` for a database with native subscriptions: for each topic, the indexes of the statements that write its tables. The adapter publishes a topic's channel when the request's transaction commits and one of those statements changed a row, the same rule `statement_topics` applies to this node's own signals. |
| [`signal_channels`](#signal_channels) | function | Wakes the watches of the topics other nodes' commits wrote, as a database subscription reported them: outside news, so it is not recorded for `take_local_commits`. Channels that name no topic are ignored. |

## Structs

### CommitTopics

```rust
pub struct CommitTopics(/* private */);
```

A set of [`CommitTopic`](#committopic)s, as one bit per topic.

#### CommitTopics::all

```rust
pub fn all() -> Self
```

Every topic.

#### CommitTopics::insert

```rust
pub fn insert(&mut self, topic: CommitTopic)
```

Adds `topic`.

#### CommitTopics::extend

```rust
pub fn extend(&mut self, other: Self)
```

Adds every topic of `other`.

#### CommitTopics::contains

```rust
pub fn contains(self, topic: CommitTopic) -> bool
```

Whether `topic` is in the set.

#### CommitTopics::is_empty

```rust
pub fn is_empty(self) -> bool
```

Whether the set is empty.

#### CommitTopics::iter

```rust
pub fn iter(self) -> impl Iterator<Item = CommitTopic>
```

The topics in the set, in [`CommitTopic::ALL`](#committopicall) order.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### CommitWatch

```rust
pub struct CommitWatch {
    /* private fields */
}
```

A worker's view of one topic's signals.

#### CommitWatch::changed

```rust
pub async fn changed(&mut self)
```

Waits until the topic is signalled after this watch last returned
(or was made). Signals sent in between fold into one return.

Cancel safe: dropping the future loses no signal.

#### CommitWatch::mark_seen

```rust
pub fn mark_seen(&mut self)
```

Forgets signals sent so far, so the next [`Self::changed`](#commitwatchchanged) waits
for a new one. For a worker about to re-read the database anyway.

Implements: `Clone`, `Debug`

### WakeRequest

```rust
pub struct WakeRequest {
    pub topics: Vec<CommitTopic>,
}
```

The body of the daemon's local wake route (`POST /api/local/wake`):
the topics a local process committed, whose workers should look for
work now.

**Fields**

- `topics`: The topics to wake. Repeats fold into one; an empty list wakes
  nothing.

#### WakeRequest::topic_set

```rust
pub fn topic_set(&self) -> CommitTopics
```

The request's topics as one set.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`, `ToSchema`

### PendingCommit

```rust
pub struct PendingCommit {
    /* private fields */
}
```

The topics an open transaction has written so far, signalled when it
commits and dropped when it rolls back.

#### PendingCommit::record

```rust
pub fn record(&self, request: &ExecuteRequest, reply: &ExecuteReply)
```

Records a request that ran inside the open transaction.

#### PendingCommit::committed

```rust
pub fn committed(&self)
```

The transaction committed: signals what it wrote and starts over.

#### PendingCommit::discarded

```rust
pub fn discarded(&self)
```

The transaction rolled back (or never committed): forgets what it
wrote.

Implements: `Debug`, `Default`

## Enums

### CommitTopic

```rust
pub enum CommitTopic {
    Jobs,
    Events,
    Deliveries,
    Control,
    Links,
    Person,
}
```

What a background worker waits for: a family of tables whose committed
writes may give it work.

**Variants**

- `Jobs`: `jobs`: a job was queued, released, finished or rescheduled. The
  job workers wait for it.
- `Events`: `domain_events`: an event or queue message was published or
  dispatched. The event dispatcher waits for it.
- `Deliveries`: `event_deliveries`: a delivery was written, released, retried or
  resumed. The delivery workers wait for it.
- `Control`: The control plane: plugin instances, deployments, placements,
  installs, versions, nodes and configuration documents. The
  placement scheduler and the configuration caches wait for it.
- `Links`: `library_links` and `remote_plugin_consents`: a link to another
  library or a consent for its plugins changed. The link supervisors
  wait for it.
- `Person`: `person_changes` and `person_outbox`: a person's own state changed
  or a record waits to go out on a link. The person exchanges wait
  for it (`docs/adr/person-state.md`).

#### CommitTopic::ALL

```rust
pub const ALL: [Self; 6] = _
```

Every topic, in a fixed order (the index of each in the signal
table).

#### CommitTopic::for_table

```rust
pub fn for_table(table: &str) -> Option<Self>
```

The topic a committed write to `table` signals, or `None` for a
table no worker waits on. `table` is matched without regard to
case.

#### CommitTopic::as_str

```rust
pub fn as_str(self) -> &'static str
```

The topic's name on the wire (the daemon's local wake route):
`jobs`, `events`, `deliveries`, `control`, `links` or `person`.

#### CommitTopic::from_name

```rust
pub fn from_name(name: &str) -> Option<Self>
```

The topic [`Self::as_str`](#committopicas_str) names, or `None` for any other text
(matched exactly).

#### CommitTopic::channel

```rust
pub fn channel(self) -> SubscriptionChannel
```

The topic as a database subscription channel: the same name as
[`Self::as_str`](#committopicas_str). A database with native subscriptions publishes it
when a commit writes the topic's tables, and other nodes hear it.

#### CommitTopic::from_channel

```rust
pub fn from_channel(channel: &SubscriptionChannel) -> Option<Self>
```

The topic a subscription channel names, or `None` for any other
channel.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `ToSchema`

## Functions

### subscribe

```rust
pub fn subscribe(topic: CommitTopic) -> CommitWatch
```

A watch on `topic`. It waits for signals sent after this call.

### generation

```rust
pub fn generation(topic: CommitTopic) -> u64
```

The topic's current generation: a counter that every signal of it
moves on. A cache keyed by it is stale once the value changed. Only
equality between two reads is meaningful.

### signal

```rust
pub fn signal(topics: CommitTopics)
```

Wakes every watch on each topic in `topics`.

### signal_topic

```rust
pub fn signal_topic(topic: CommitTopic)
```

Wakes every watch on `topic`: for news of a commit that arrived some
other way than a table write (a node message saying another node
changed the control plane).

### signal_tables

```rust
pub fn signal_tables<I, S>(tables: I)
where
    I: IntoIterator<Item = S>,
    S: AsRef<str>,
```

Wakes the watches of the topics `tables` belong to. The entry point for
a source of commit news other than this process's own requests (a
database's change feed that reports tables); see the module docs.

### written_table

```rust
pub fn written_table(sql: &str) -> Option<&str>
```

The table a write statement names first after its verb:
`INSERT [OR <action>] INTO <table>`, `REPLACE INTO <table>`,
`UPDATE [OR <action>] <table>` or `DELETE FROM <table>`, matched without
regard to case.

#### Returns

`None` when `sql` does not start with one of those forms (a read, a
`WITH` prefix, a comment first), or the table name is not a plain
identifier.

### statement_topics

```rust
pub fn statement_topics(
    statement: &TypedDbStatement,
    result: Option<&StatementResult>,
) -> CommitTopics
```

The topics a statement signals once it commits, given what it did.

A read signals nothing. A write signals its table's topic when it
changed a row (`rows_affected`, or a returned row). A write whose table
[`written_table`](#written_table) cannot read signals every topic, when it changed a
row.

### request_topics

```rust
pub fn request_topics(request: &ExecuteRequest, reply: &ExecuteReply) -> CommitTopics
```

The topics a committed request signals: those of each statement, read
against its result in `reply`.

### signal_committed

```rust
pub fn signal_committed(request: &ExecuteRequest, reply: &ExecuteReply)
```

Signals the topics of a request that committed on its own (not inside
an open transaction). Call it only once the database answered success.

### parse_wake_request

```rust
pub fn parse_wake_request(body: &[u8]) -> Result<CommitTopics>
```

Reads a local wake request body from its raw bytes, the way the
daemon's route reads it: JSON into [`WakeRequest`](#wakerequest) (the route uses the
JSON extractor on the same type). For the `local_wake_request` fuzz
target and its replay test.

#### Arguments

* `body` - The request body.

#### Returns

The topics it names.

#### Errors

Returns [`crate::LibraryError::Invalid`](README.md#libraryerror) for a body that is not a JSON
object whose only field, written once, is `topics`, an array of topic
names ([`CommitTopic::as_str`](#committopicas_str)).

### take_local_commits

```rust
pub fn take_local_commits() -> CommitTopics
```

The topics this process's own commits signalled since the last call,
and forgets them. A short-lived writer (the `bookclerk` CLI) sends them
to the node's daemon so its workers wake for the CLI's writes; see the
module docs. Outside news handed to [`signal`](#signal), [`signal_topic`](#signal_topic) or
[`signal_tables`](#signal_tables) is never included.

### topic_channels

```rust
pub fn topic_channels() -> Vec<SubscriptionChannel>
```

Every topic's channel, in [`CommitTopic::ALL`](#committopicall) order: what a node
subscribes to so it hears other nodes' commits.

### commit_notices

```rust
pub fn commit_notices(request: &ExecuteRequest) -> Vec<DbCommitNotice>
```

The commit notices to attach to `request` for a database with native
subscriptions: for each topic, the indexes of the statements that write
its tables. The adapter publishes a topic's channel when the request's
transaction commits and one of those statements changed a row, the same
rule [`statement_topics`](#statement_topics) applies to this node's own signals.

Reads and row locks are left out. A write whose table
[`written_table`](#written_table) cannot read is listed under every topic.

### signal_channels

```rust
pub fn signal_channels(channels: &[SubscriptionChannel])
```

Wakes the watches of the topics other nodes' commits wrote, as a
database subscription reported them: outside news, so it is not
recorded for [`take_local_commits`](#take_local_commits). Channels that name no topic are
ignored.
