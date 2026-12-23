# bookclerkd_core::node_transport

Transport policy for the node API (H-4 design section 4, as amended by
decision 1: TLS everywhere except loopback).

[`classify_transport`](#classify_transport) is a pure function of the connection, the request
headers, and the bootstrap `[daemon.node_api]` settings. It runs before
every enroll (and, later, every node socket upgrade and upload). A
connection is allowed in exactly one mode:

- `acme`: it arrived on the built-in rustls listener with an ACME
  certificate (`[daemon.node_api] mode = "acme"`).
- `self_signed`: it arrived on the built-in rustls listener with a pinned
  self-signed certificate (`mode = "self_signed"`).
- `proxy`: plain HTTP from a peer in `daemon.trusted_proxies`, carrying
  exactly one `X-Forwarded-Proto: https`, with an https
  `integrations.public_origin` (`mode = "proxy"`).
- `tunnel`: it arrived through the library's active relay ingress
  plugin's `ORIGIN` binding (`mode = "tunnel"`), which marks every request
  [`ListenerKind::Tunnel`](#listenerkind). It never carries a loopback peer.
- `loopback`: both ends are loopback and no forwarding header is present.
  Allowed in every mode: the traffic never leaves the machine. In proxy
  mode a trusted proxy's connection is always checked as proxied, so a
  same-host proxy cannot relay a request as loopback.

Everything else is refused with 403 `transport_insecure`. Forwarding
headers from a peer that is not a trusted proxy are never believed, and
plain HTTP from any non-loopback peer (a private RFC 1918 address
included) is refused.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LocalAddr`](#localaddr) | struct | The local address of the connection a request arrived on, attached as a request extension by `ConnAddrsMakeService`. |
| [`ConnAddrsMakeService`](#connaddrsmakeservice) | struct | Make-service for `axum::serve` that records both ends of each accepted TCP connection: the peer as `ConnectInfo<SocketAddr>` (as `into_make_service_with_connect_info` would) and the socket's local address as `LocalAddr`. |
| [`ConnAddrsService`](#connaddrsservice) | struct | Per-connection service built by `ConnAddrsMakeService`. |
| [`ConnInfo`](#conninfo) | struct | What is known about one connection. |
| [`TransportConfig`](#transportconfig) | struct | Settings `classify_transport` reads. |
| [`ListenerKind`](#listenerkind) | enum | Which listener accepted the connection. The built-in TLS listener (`super::tls`) attaches its kind as a request extension; a request without one came through a plain `daemon.listen` listener. |
| [`AllowedMode`](#allowedmode) | enum | Mode a connection was allowed in. |
| [`RefusalReason`](#refusalreason) | enum | Why a connection was refused. |
| [`TransportDecision`](#transportdecision) | enum | Outcome of `classify_transport`. |
| [`classify_transport`](#classify_transport) | function | Classifies one node-API connection. Pure: no I/O, no clock. |
| [`refused_response`](#refused_response) | function | The 403 answer for a refused connection. |

## Structs

### LocalAddr

```rust
pub struct LocalAddr(pub SocketAddr);
```

The local address of the connection a request arrived on, attached as a
request extension by [`ConnAddrsMakeService`](#connaddrsmakeservice).

This is the accepted socket's own address, not the listener's bind
address: on a wildcard bind (`0.0.0.0` / `[::]`) a same-machine client
still shows a loopback local address here.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ConnAddrsMakeService

```rust
pub struct ConnAddrsMakeService {
    /* private fields */
}
```

Make-service for `axum::serve` that records both ends of each accepted
TCP connection: the peer as `ConnectInfo<SocketAddr>` (as
`into_make_service_with_connect_info` would) and the socket's local
address as [`LocalAddr`](#localaddr).

#### ConnAddrsMakeService::new

```rust
pub fn new(app: Router) -> Self
```

Wraps `app` so every connection's addresses reach its handlers.

##### Arguments

* `app` - The router to serve.

##### Returns

The make-service to hand to `axum::serve`.

Implements: `Clone`, `Service<IncomingStream<'_, CutListener>>`

### ConnAddrsService

```rust
pub struct ConnAddrsService {
    /* private fields */
}
```

Per-connection service built by [`ConnAddrsMakeService`](#connaddrsmakeservice).

Implements: `Clone`, `Service<Request<Body>>`

### ConnInfo

```rust
pub struct ConnInfo {
    pub peer: Option<SocketAddr>,
    pub local: Option<SocketAddr>,
    pub listener: ListenerKind,
}
```

What is known about one connection.

**Fields**

- `peer`: Remote peer, when the server recorded it.
- `local`: Local address of the connection, when the server recorded it.
- `listener`: Listener that accepted the connection.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### TransportConfig

```rust
pub struct TransportConfig<'a> {
    pub node_api: &'a NodeApiConfig,
    pub trusted_proxies: &'a [String],
    pub public_origin: Option<&'a str>,
}
```

Settings [`classify_transport`](#classify_transport) reads.

**Fields**

- `node_api`: `[daemon.node_api]`.
- `trusted_proxies`: `daemon.trusted_proxies`.
- `public_origin`: `integrations.public_origin`.

#### TransportConfig::from_config

```rust
pub fn from_config(cfg: &'a Config) -> Self
```

The policy inputs of a loaded [`bookclerk_config::Config`](../bookclerk_config/README.md#config).

Implements: `Clone`, `Copy`, `Debug`

## Enums

### ListenerKind

```rust
pub enum ListenerKind {
    Plain,
    AcmeTls,
    SelfSignedTls,
    Tunnel,
}
```

Which listener accepted the connection. The built-in TLS listener
(`super::tls`) attaches its kind as a request extension; a request
without one came through a plain `daemon.listen` listener.

**Variants**

- `Plain`: The plain-HTTP `daemon.listen` listener.
- `AcmeTls`: The built-in rustls listener serving an ACME certificate.
- `SelfSignedTls`: The built-in rustls listener serving the pinned self-signed
  certificate.
- `Tunnel`: The relay ingress plugin's `ORIGIN` binding: public `https` traffic
  the relay's edge terminated.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### AllowedMode

```rust
pub enum AllowedMode {
    Acme,
    Proxy,
    SelfSigned,
    Loopback,
    Tunnel,
}
```

Mode a connection was allowed in.

**Variants**

- `Acme`: Built-in listener, ACME certificate.
- `Proxy`: Trusted TLS-terminating proxy.
- `SelfSigned`: Built-in listener, pinned self-signed certificate.
- `Loopback`: Same machine, no proxy.
- `Tunnel`: The relay ingress plugin's `ORIGIN` binding.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### RefusalReason

```rust
pub enum RefusalReason {
    PlainHttp,
    UnknownPeer,
    UntrustedForwarding,
    ProxyProtoMissing,
    ProxyProtoAmbiguous,
    ProxyProtoNotHttps,
    PublicOriginNotHttps,
    ListenerModeMismatch,
    Misconfigured,
}
```

Why a connection was refused.

**Variants**

- `PlainHttp`: Plain HTTP from a peer that is not loopback and not a trusted proxy.
- `UnknownPeer`: The server did not record the peer or local address.
- `UntrustedForwarding`: Forwarding headers from a loopback peer that is not a trusted proxy.
- `ProxyProtoMissing`: A trusted proxy sent no `X-Forwarded-Proto`.
- `ProxyProtoAmbiguous`: A trusted proxy sent more than one forwarded protocol, or the
  `Forwarded` header disagrees.
- `ProxyProtoNotHttps`: A trusted proxy forwarded plain HTTP.
- `PublicOriginNotHttps`: Proxy mode needs an https `integrations.public_origin`.
- `ListenerModeMismatch`: A TLS listener or the tunnel carried the connection under a
  different mode.
- `Misconfigured`: `[daemon.node_api]` is incomplete for its mode.

#### RefusalReason::as_str

```rust
pub fn as_str(self) -> &'static str
```

Stable code for the response body and logs.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### TransportDecision

```rust
pub enum TransportDecision {
    Allowed(AllowedMode),
    Refused(RefusalReason),
}
```

Outcome of [`classify_transport`](#classify_transport).

**Variants**

- `Allowed`: Serve the request.
- `Refused`: Answer 403 `transport_insecure`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### classify_transport

```rust
pub fn classify_transport(
    conn: &ConnInfo,
    headers: &HeaderMap,
    cfg: &TransportConfig<'_>,
) -> TransportDecision
```

Classifies one node-API connection. Pure: no I/O, no clock.

### refused_response

```rust
pub fn refused_response(reason: RefusalReason) -> Response
```

The 403 answer for a refused connection.
