# bookclerkd_core::node_gate

The node API's mount gate and transport check, shared by every route a
node or a clerk reaches: [`NodeApiGate`](#nodeapigate) says whether the node API is
mounted (the TLS listener that publishes it lives in the daemon), and
`check_transport` runs it and [`crate::node_transport::classify_transport`](node_transport.md#classify_transport)
for a request.

| Item | Kind | Summary |
| --- | --- | --- |
| [`NodeApiGate`](#nodeapigate) | struct | Request extension every listener carries: whether the node API is mounted, and the `[daemon.node_api]` mode it was started for. Modes without a TLS listener are always mounted. |
| [`NodeApiStatus`](#nodeapistatus) | enum | Whether the node API is being served. |
| [`node_api_mounted`](#node_api_mounted) | function | True when the node API may serve a request in `mode` (the live config). Modes with a TLS listener need a gate reporting `NodeApiStatus::Ready`; a request without a gate is refused in those modes (fail closed). A gate started for another mode means `[daemon.node_api]` changed on reload: the listeners still match the old mode, so the node API stays unmounted until a restart. |

## Structs

### NodeApiGate

```rust
pub struct NodeApiGate {
    pub status: Receiver<NodeApiStatus>,
    pub mode: NodeApiMode,
    pub origin: Option<String>,
}
```

Request extension every listener carries: whether the node API is
mounted, and the `[daemon.node_api]` mode it was started for. Modes
without a TLS listener are always mounted.

**Fields**

- `status`: Status published by the TLS listener (or fixed at start).
- `mode`: The mode `start_with` ran for; a reloaded config naming another mode
  leaves the node API unmounted until the daemon restarts.
- `origin`: Canonical owner origin the TLS listener was started for (`acme` and
  `self_signed` only). Its certificate and the links already handed
  out name it, so a reload that changes it leaves the node API
  unmounted until a restart.

#### NodeApiGate::fixed

```rust
pub fn fixed(mode: NodeApiMode, status: NodeApiStatus) -> Self
```

A gate for `mode` fixed at `status`.

#### NodeApiGate::origin_matches

```rust
pub fn origin_matches(&self, live: Option<&str>) -> bool
```

True when `live` (the canonical owner origin in the current config)
is the one this gate's listener was started for, or the mode has no
TLS listener.

#### NodeApiGate::status

```rust
pub fn status(&self) -> NodeApiStatus
```

Current status.

#### NodeApiGate::settled

```rust
pub async fn settled(&mut self) -> NodeApiStatus
```

Waits until the status is no longer [`NodeApiStatus::Starting`](#nodeapistatus).

Implements: `Clone`, `Debug`

## Enums

### NodeApiStatus

```rust
pub enum NodeApiStatus {
    Starting,
    Ready,
    Failed,
}
```

Whether the node API is being served.

**Variants**

- `Starting`: The TLS listener has no certificate yet.
- `Ready`: Serving.
- `Failed`: The TLS listener could not start or obtain a certificate; the node
  API stays unmounted (ACME keeps retrying in the background).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### node_api_mounted

```rust
pub fn node_api_mounted(mode: NodeApiMode, gate: Option<&NodeApiGate>) -> bool
```

True when the node API may serve a request in `mode` (the live config).
Modes with a TLS listener need a gate reporting
[`NodeApiStatus::Ready`](#nodeapistatus); a request without a gate is refused in those
modes (fail closed). A gate started for another mode means
`[daemon.node_api]` changed on reload: the listeners still match the old
mode, so the node API stays unmounted until a restart.
