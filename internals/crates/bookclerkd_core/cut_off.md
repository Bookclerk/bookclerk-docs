# bookclerkd_core::cut_off

Connections a listener can end from its side.

`axum::serve` runs every connection in a task of its own that outlives
the listener: a graceful shutdown asks each to finish, and nothing ends
one that doesn't. That is fine for a process about to exit. A desktop
app that stops being a branch keeps running, so it wraps its connections
in [`CutStream`](#cutstream)s and cuts off what is still open once their time is up,
WebSockets included.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CutStream`](#cutstream) | struct | A connection that fails every read and write once its token is cancelled, which makes the HTTP server drop it. |
| [`CutListener`](#cutlistener) | struct | A TCP listener whose connections are cut off with its token. |

## Structs

### CutStream

```rust
pub struct CutStream<S> {
    /* private fields */
}
```

A connection that fails every read and write once its token is
cancelled, which makes the HTTP server drop it.

#### CutStream::new

```rust
pub fn new(inner: S, cut: Option<&CancellationToken>) -> Self
```

Wraps `inner`, cut off when `cut` is cancelled; never, given `None`.

#### CutStream::get_ref

```rust
pub fn get_ref(&self) -> &S
```

The connection itself.

Implements: `AsyncRead`, `AsyncWrite`

### CutListener

```rust
pub struct CutListener {
    /* private fields */
}
```

A TCP listener whose connections are cut off with its token.

#### CutListener::new

```rust
pub fn new(tcp: TcpListener, cut: Option<CancellationToken>) -> Self
```

Wraps `tcp`, whose connections end when `cut` is cancelled; never,
given `None`.

Implements: `Listener`
