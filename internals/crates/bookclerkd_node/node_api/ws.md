# bookclerkd_node::node_api::ws

The branch-node socket: `GET /api/node/v1/connect` (H-4 design, section 3).

The route sits outside the cookie and operator auth layers and is never
disabled by `auth.enabled = false`: the node's enrolled Ed25519 key is
the credential. Order of checks:

1. [`super::transport::classify_transport`](../../bookclerkd_core/node_transport.md#classify_transport), before the upgrade.
2. The client must offer the [`SUBPROTOCOL`](../../bookclerk_node_proto/README.md#subprotocol) subprotocol.
3. hello → challenge → auth. The owner always sends a challenge, so an
   unknown node id and a bad signature look the same from outside; every
   authentication failure closes with [`CLOSE_AUTH_FAILED`](../../bookclerk_node_proto/README.md#close_auth_failed) and the one
   reason `AUTH_FAILED_REASON`. A valid signature from a revoked
   credential closes with [`CLOSE_REVOKED`](../../bookclerk_node_proto/README.md#close_revoked). Each failure writes a log
   line with the detailed reason and a `security_audit_events` row, at
   most `AUDIT_ROWS_PER_KEY` per peer, claimed node and reason, and
   `AUDIT_ROWS_PER_WINDOW` in all, per `AUDIT_WINDOW`, so
   unauthenticated peers cannot grow the table without bound.
   The connection is registered for `node.revoked` wakes before its
   credential is stamped, so a revoke during the handshake still closes
   it.
4. At most `MAX_PENDING_HANDSHAKES` upgraded connections may be in the
   handshake at once; each holds a permit until `welcome` or refusal,
   and an upgrade beyond that answers 503 `handshakes_busy`.

After `welcome` (and `resumed`, when the hello listed fences the host
still holds; see `super::work::resume`), the session pings every
[`PING_INTERVAL_SECS`](../../bookclerk_node_proto/README.md#ping_interval_secs), closes after [`IDLE_TIMEOUT_SECS`](../../bookclerk_node_proto/README.md#idle_timeout_secs) without an
inbound frame, re-reads the credential on every ping tick, and closes
with [`CLOSE_REVOKED`](../../bookclerk_node_proto/README.md#close_revoked) as soon as a `node.revoked` wake arrives
([`close_node_sessions`](../../bookclerkd_core/node_sessions.md#close_node_sessions)). Binary frames and malformed frames close with
[`CLOSE_PROTOCOL`](../../bookclerk_node_proto/README.md#close_protocol).

Request frames are served by `super::work` (heartbeat, job claim,
renew, complete, fail, token write-back) and the host's `node.<id>`
queue is forwarded as `wake` frames by `super::wakes`. Everything the
owner sends goes through one bounded queue of [`SEND_QUEUE_FRAMES`](../../bookclerk_node_proto/README.md#send_queue_frames)
frames drained by a writer task: wakes are only claimed when the queue
has room, and an answer that cannot be queued within
[`IDLE_TIMEOUT_SECS`](../../bookclerk_node_proto/README.md#idle_timeout_secs) (the host stopped reading) ends the connection.
Nothing is released when a connection ends: job leases expire on their
own unless the host resumes them. The one exception is a `work` answer
produced after the connection was told to close (a newer connection
superseded it, or the node was revoked) or that cannot be queued: the
host never sees that job, so its claim is given back unspent at once.

A newer connection for the same host shares the shared node's wake
catalog row with the one it supersedes. Promoting a welcomed connection
to live with enabling the row, and unregistering one with disabling it,
run under one lock, and only the connection still live disables the row,
so a superseded session ending late never switches off the live
session's wakes.

## Re-exports

- [`bookclerkd_core::node_sessions::*`](../../bookclerkd_core/node_sessions.md)

## Functions

### get_connect

```rust
pub async fn get_connect(__arg0: State<Arc<AppState>>, request: Request) -> Response
```

`GET /api/node/v1/connect`: upgrade to the branch-node socket after the
transport check. 403 `transport_insecure` for a refused connection,
400 `subprotocol_required` without [`SUBPROTOCOL`](../../bookclerk_node_proto/README.md#subprotocol).
