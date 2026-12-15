# bookclerkd_core::node_sessions

The table of node sessions this shared node holds: each node's live,
welcomed connection and those still in the handshake, with a way to ask
them to close ([`close_node_sessions`](#close_node_sessions)). The node socket in the daemon
registers and promotes connections here; the node queue closes a revoked
node's sessions.

| Item | Kind | Summary |
| --- | --- | --- |
| [`close_node_sessions`](#close_node_sessions) | function | Asks every connection of `node_id` on this node, live or still in the handshake, to close with `code`. Called for `node.revoked` wakes. |
| [`unregister`](#unregister) | function | Removes a connection's slot, pending or live, unless a newer connection replaced it. Returns `true` when the live slot was this connection's. |

## Functions

### close_node_sessions

```rust
pub fn close_node_sessions(node_id: &str, code: u16)
```

Asks every connection of `node_id` on this node, live or still in the
handshake, to close with `code`. Called for `node.revoked` wakes.

### unregister

```rust
pub fn unregister(node_id: &str, serial: u64) -> bool
```

Removes a connection's slot, pending or live, unless a newer connection
replaced it. Returns `true` when the live slot was this connection's.
