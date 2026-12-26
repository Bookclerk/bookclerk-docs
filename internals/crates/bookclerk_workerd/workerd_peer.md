# bookclerk_workerd::workerd_peer

Accepts only this launcher's own workerd on the sockets made for it.

The egress relay and the granted-capability socket are abstract sockets on
Linux. Their names are random, but `/proc/net/unix` lists every abstract
name to every process in the network namespace, and abstract sockets have
no file permissions. Without a check, any process of any user on the
machine could dial the relay and use the plugin's approved network.

The kernel records the process that dialed a Unix socket, so the launcher
compares it with the workerd it spawned and drops every other connection
before reading a byte.

| Item | Kind | Summary |
| --- | --- | --- |
| [`WorkerdPeer`](#workerdpeer) | struct | The process id of the workerd this launcher currently runs, shared with every listener made for it. |
| [`WorkerdListener`](#workerdlistener) | struct | A Unix listener that yields only connections dialed by the current workerd. |

## Structs

### WorkerdPeer

```rust
pub struct WorkerdPeer {
    /* private fields */
}
```

The process id of the workerd this launcher currently runs, shared with
every listener made for it.

#### WorkerdPeer::new

```rust
pub fn new() -> Self
```

Starts with no workerd, so listeners hold connections back until
[`Self::set`](#workerdpeerset).

#### WorkerdPeer::set

```rust
pub fn set(&self, pid: Option<u32>)
```

Records the workerd that was just spawned.

##### Arguments

* `pid` - Its process id, or `None` when it has already been reaped.

#### WorkerdPeer::clear

```rust
pub fn clear(&self)
```

Forgets the current workerd. Call before its process id can be reused
and before spawning another.

Implements: `Clone`, `Debug`, `Default`

### WorkerdListener

```rust
pub struct WorkerdListener {
    /* private fields */
}
```

A Unix listener that yields only connections dialed by the current
workerd.

#### WorkerdListener::new

```rust
pub fn new(listener: UnixListener, peer: WorkerdPeer, name: &'static str) -> Result<Self>
```

Wraps a bound socket.

##### Arguments

* `listener` - The bound and listening socket.
* `peer` - The workerd that may connect.
* `name` - What the socket is called in logs.

##### Errors

When the socket cannot be made non-blocking or registered with the
runtime.

##### Panics

When called outside a Tokio runtime.

#### WorkerdListener::accept

```rust
pub async fn accept(&self) -> Result<UnixStream>
```

Waits for the next connection from workerd, dropping all others.

##### Errors

When accepting on the socket fails.

Implements: `Debug`, `GrantedListener`
