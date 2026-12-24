# bookclerk_plugin_abi::listening_history

What the host takes from a `RemoteLibrary.listeningSessions` reply.

The reply comes from a jailed guest that copies a server's records, so
a session is read into values the host can count with: ids within
their bounds, times a calendar shows, and a length in whole
milliseconds. One session that says nothing usable is left out rather
than failing the page, because the guest would answer the same page
again for good.

| Item | Kind | Summary |
| --- | --- | --- |
| [`HeardSession`](#heardsession) | struct | One session as the host counts it. |
| [`HeardPage`](#heardpage) | struct | One page of a listening history as the host reads it. |
| [`read_listening_history`](#read_listening_history) | function | Reads one reply. |
| [`decode_listening_sessions_bytes`](#decode_listening_sessions_bytes) | function | Decodes a reply from its own message, for the fuzzer and its seeds. |
| [`encode_listening_sessions_bytes`](#encode_listening_sessions_bytes) | function | Encodes a reply as its own message, the inverse of `decode_listening_sessions_bytes`. |
| [`MAX_LISTENING_ID_BYTES`](#max_listening_id_bytes) | constant | Longest session or person id read, in bytes. |
| [`MAX_LISTENING_IDENTIFIER_BYTES`](#max_listening_identifier_bytes) | constant | Longest ASIN or ISBN read, in bytes; a longer one is taken as absent. |
| [`MAX_LISTENING_TIME_MS`](#max_listening_time_ms) | constant | Latest time read, in Unix milliseconds: the end of the year 9999. |

## Structs

### HeardSession

```rust
pub struct HeardSession {
    pub session_id: String,
    pub external_user_id: String,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub started_at_ms: i64,
    pub ended_at_ms: i64,
    pub listened_ms: u64,
}
```

One session as the host counts it.

**Fields**

- `session_id`: The server's id for the session; never empty.
- `external_user_id`: The server's id for the listener; never empty.
- `asin`: Amazon ASIN of the book when known.
- `isbn`: ISBN of the book when known.
- `started_at_ms`: When it began, in Unix milliseconds.
- `ended_at_ms`: When it last moved on; never before [`Self::started_at_ms`](#heardsession).
- `listened_ms`: Milliseconds heard; more than none, and no more than passed while it
  ran.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HeardPage

```rust
pub struct HeardPage {
    pub sessions: Vec<HeardSession>,
    pub cursor: String,
    pub more: bool,
}
```

One page of a listening history as the host reads it.

**Fields**

- `sessions`: The usable sessions, in the reply's order.
- `cursor`: The guest's mark after the page.
- `more`: Whether the guest has more right now.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### read_listening_history

```rust
pub fn read_listening_history(
    reply: ListeningSessionsResult,
) -> Result<HeardPage, PluginError>
```

Reads one reply.

#### Arguments

* `reply` - What the guest answered (untrusted).

#### Returns

The page, without the sessions that hold nothing to count.

#### Errors

Returns `invalid_params` for more than `MAX_LIST_PAGE` sessions or a
cursor over `MAX_SCALAR_BYTES` or with a NUL, which no database stores.

### decode_listening_sessions_bytes

```rust
pub fn decode_listening_sessions_bytes(bytes: &[u8]) -> Result<ListeningSessionsResult>
```

Decodes a reply from its own message, for the fuzzer and its seeds.

#### Arguments

* `bytes` - The unpacked message (untrusted).

#### Errors

Returns the Cap'n Proto error the framing or the codec reports.

### encode_listening_sessions_bytes

```rust
pub fn encode_listening_sessions_bytes(reply: &ListeningSessionsResult) -> Result<Vec<u8>>
```

Encodes a reply as its own message, the inverse of
[`decode_listening_sessions_bytes`](#decode_listening_sessions_bytes).

#### Errors

Returns the Cap'n Proto error the builder reports.

## Constants

### MAX_LISTENING_ID_BYTES

```rust
pub const MAX_LISTENING_ID_BYTES: usize = 200;
```

Longest session or person id read, in bytes.

### MAX_LISTENING_IDENTIFIER_BYTES

```rust
pub const MAX_LISTENING_IDENTIFIER_BYTES: usize = 64;
```

Longest ASIN or ISBN read, in bytes; a longer one is taken as absent.

### MAX_LISTENING_TIME_MS

```rust
pub const MAX_LISTENING_TIME_MS: u64 = 253_402_300_799_999;
```

Latest time read, in Unix milliseconds: the end of the year 9999.
