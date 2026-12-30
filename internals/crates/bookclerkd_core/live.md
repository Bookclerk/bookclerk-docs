# bookclerkd_core::live

The SPA's live socket, `GET /api/live` (H-4 design, step 10).

The SPA used to poll its status, jobs, nodes and consent routes on
timers. It now holds one WebSocket here and re-reads a route only when
the daemon says its topic changed. The socket carries topic names and
how far each has come, and nothing else: no row data, no ids, no secrets. Everything the SPA shows
still comes from the ordinary authorized routes.

**Admission.** In this order, each failure answering before the
upgrade:

1. `Origin` must match exactly ([`origin_allowed`](#origin_allowed)): the configured
   `integrations.public_origin` when it is set; otherwise
   `http://<Host>` for a loopback `Host` with no forwarding headers
   (the daemon's own page, or the Vite dev server proxying to it).
   Anything else, or no `Origin` at all, is 403 `origin_mismatch`. This
   holds with `auth.enabled = false` too, so no other site's page can
   open the socket (cross-site WebSocket hijacking).
2. The caller must be signed in, exactly as
   [`crate::auth::require_operator_or_user_auth`](auth.md#require_operator_or_user_auth) admits: the operator
   (token, session, or auth disabled) or a signed-in user.

**Topics.** The operator gets every `LiveTopic`. An Owner or
Administrator gets `library`, `jobs`, `deliveries`, `nodes`, `users`,
`discover`, `playback`, `notifications`, `accounts` and `theme`; any
other user gets `library`, `nodes`, `discover`, `playback`,
`notifications`, `accounts` and `theme` (the routes behind them are
scoped to the caller; `discover` to `accounts` say only that someone's
stored shelves, listening progress, inbox or store connections changed,
and each page re-reads its own; `theme` says the library's look
changed). `config`, `consents` and `libraries` are operator only.

**Frames** (server to client, JSON text):

| Frame | When |
|---|---|
| `{"v":1,"type":"hello","topics":[...],"marks":{...}}` | once, after the upgrade |
| `{"v":1,"type":"changed","topics":[...]}` | a topic's revision moved |

Changes are found by reading `live_revisions` every
[`POLL_INTERVAL`](#poll_interval) (the library database is shared by every shared node,
so this sees changes made on any of them) and by in-process pokes
([`poke`](#poke)) for immediate updates. The first read, the baseline, is
taken before `hello` is sent, so a write made once the client has
`hello` is always reported. `marks` holds that baseline, one opaque text
per topic; `GET /api/auth/me`, which the SPA asks before it shows a page,
carries the same marks in its [`MARKS_HEADER`](#marks_header-1) header. A page whose panels
all read after that answer re-reads at `hello` only the topics whose mark
moved in between, not every panel a second time. The client sends nothing; a binary
frame closes the socket (1003), and text is ignored. The session is
re-checked every [`REAUTH_INTERVAL`]: a signed-out, revoked or demoted
caller loses the socket (close 4401) or topics. The daemon pings every
20 s (browsers answer with a pong); 60 s without a frame from the
client closes it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`poke`](#poke) | function | Tells every open socket in this process that `topic` changed, without waiting for the next revision read. |
| [`origin_allowed`](#origin_allowed) | function | True when the request's `Origin` is exactly the origin this socket serves: `public_origin` when configured, or, when that is unset or itself a loopback address, `http://<Host>` for a loopback `Host` and no forwarding headers. |
| [`get_live`](#get_live) | function | `GET /api/live`. |
| [`marks_header`](#marks_header) | function | The `MARKS_HEADER` value for the caller behind `headers`: the marks of the topics its live socket would report. |
| [`operator_feed`](#operator_feed) | function | Feeds the operator's live frames to `send`, the socket's frames without the socket: the desktop window, whose requests are all the operator's and which has no WebSocket (see `crate::embedded`). |
| [`LIVE_PATH`](#live_path) | constant | Path of the socket. |
| [`LIVE_SUBPROTOCOL`](#live_subprotocol) | constant | Subprotocol a client may ask for (accepted, not required). |
| [`POLL_INTERVAL`](#poll_interval) | constant | How often revisions are read. |
| [`REAUTH_INTERVAL`](#reauth_interval) | constant | How often the caller's session is checked again. |
| [`CLOSE_UNAUTHORIZED`](#close_unauthorized) | constant | Close code: the session is no longer valid. |
| [`MARKS_HEADER`](#marks_header-1) | constant | Response header of `GET /api/auth/me` with the caller's live marks, as `topic=mark` pairs between commas. |

## Functions

### poke

```rust
pub fn poke(topic: LiveTopic)
```

Tells every open socket in this process that `topic` changed, without
waiting for the next revision read.

### origin_allowed

```rust
pub fn origin_allowed(headers: &HeaderMap, public_origin: Option<&str>) -> bool
```

True when the request's `Origin` is exactly the origin this socket
serves: `public_origin` when configured, or, when that is unset or itself a
loopback address, `http://<Host>` for a loopback `Host` and no forwarding
headers.

### get_live

```rust
pub async fn get_live(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`GET /api/live`.

### marks_header

```rust
pub async fn marks_header(state: &AppState, headers: &HeaderMap) -> Option<HeaderValue>
```

The [`MARKS_HEADER`](#marks_header-1) value for the caller behind `headers`: the marks of
the topics its live socket would report.

#### Arguments

* `state` - The host whose library is watched.
* `headers` - The request's headers, with the caller's session.

#### Returns

`None` when the caller is not signed in or the revisions could not be
read within a second; the page then refreshes everything at
`hello`.

### operator_feed

```rust
pub async fn operator_feed(state: Arc<AppState>, send: impl FnMut(String) -> bool + Send)
```

Feeds the operator's live frames to `send`, the socket's frames
without the socket: the desktop window, whose requests are all the
operator's and which has no WebSocket (see [`crate::embedded`](embedded.md)).

Sends `hello` with every topic once the baseline is read, then a
`changed` frame whenever a revision moves or a topic is poked, exactly
as [`get_live`](#get_live)'s socket does. There is no session to re-check and no
ping. Returns when `send` answers false, or when the process's pokes
end.

#### Arguments

* `state` - The host whose library is watched.
* `send` - Takes each frame's JSON text; false stops the feed.

## Constants

### LIVE_PATH

```rust
pub const LIVE_PATH: &str = "/api/live";
```

Path of the socket.

### LIVE_SUBPROTOCOL

```rust
pub const LIVE_SUBPROTOCOL: &str = "bookclerk-live.v1";
```

Subprotocol a client may ask for (accepted, not required).

### POLL_INTERVAL

```rust
pub const POLL_INTERVAL: Duration = _;
```

How often revisions are read.

### REAUTH_INTERVAL

```rust
pub const REAUTH_INTERVAL: Duration = _;
```

How often the caller's session is checked again.

### CLOSE_UNAUTHORIZED

```rust
pub const CLOSE_UNAUTHORIZED: u16 = 4401;
```

Close code: the session is no longer valid.

### MARKS_HEADER

```rust
pub const MARKS_HEADER: &str = "bookclerk-live-marks";
```

Response header of `GET /api/auth/me` with the caller's live marks, as
`topic=mark` pairs between commas.
