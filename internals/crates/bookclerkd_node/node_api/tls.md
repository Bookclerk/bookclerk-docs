# bookclerkd_node::node_api::tls

The built-in TLS listener for the node API (`[daemon.node_api] mode =
"acme" | "self_signed"`, H-4 design section 4 and decision 1).

- `acme`: certificates for `integrations.public_origin`'s host come from
  an ACME CA (Let's Encrypt by default) over TLS-ALPN-01, answered on
  this same listener, and are cached under `$BOOKCLERK_FILES_DIR/acme/`
  (mode 0700). Renewal is automatic.
- `self_signed`: a P-256 certificate generated once and kept under
  `$BOOKCLERK_FILES_DIR/node-api/self-signed/` (mode 0700). Its SPKI pin
  (base64url SHA-256 of the SubjectPublicKeyInfo) is written beside it
  and travels in enrollment links.

The listener serves HTTP/1.1 (so WebSocket upgrades work) and tags each
request [`ListenerKind::AcmeTls`](../../bookclerkd_core/node_transport.md#listenerkind) or [`ListenerKind::SelfSignedTls`](../../bookclerkd_core/node_transport.md#listenerkind) for
[`super::transport::classify_transport`](../../bookclerkd_core/node_transport.md#classify_transport). Given no router,
[`start_with`](#start_with) serves only the node API routes; the daemon passes its
whole web app,
because `integrations.public_origin` names this listener and a joining
branch's owner signs in there (Join a library: `/oidc/authorize`, the
consent page, sign-in), as user invites and SSO callbacks already
assume. The web app keeps its own authentication on every route.

[`NodeApiGate`](../../bookclerkd_core/node_gate.md#nodeapigate) keeps the node API unmounted, on every listener, until
the TLS listener is serving a certificate. If ACME fails, or the listener
cannot bind, every node API route answers 404 `node_api_unmounted`;
there is no plain-HTTP fallback. `[daemon.node_api]` is bootstrap
configuration: changing it needs a daemon restart.

| Item | Kind | Summary |
| --- | --- | --- |
| [`NodeApiTls`](#nodeapitls) | struct | The started (or refused) TLS listener. Dropping it leaves the listener running, for the life of the process. |
| [`start`](#start) | function | `start_with` serving only the node API routes (tests). |
| [`start_with`](#start_with) | function | Starts the TLS listener the configured mode needs, serving `web` (the daemon's whole router, which mounts the node API too) or, given none, only the node API routes. Never fails: a mode that cannot start reports `NodeApiStatus::Failed` and the node API stays unmounted. |

## Re-exports

- [`bookclerkd_core::node_gate::NodeApiGate`](../../bookclerkd_core/node_gate.md#nodeapigate)
- [`bookclerkd_core::node_gate::NodeApiStatus`](../../bookclerkd_core/node_gate.md#nodeapistatus)

## Structs

### NodeApiTls

```rust
pub struct NodeApiTls {
    pub gate: NodeApiGate,
    pub local: Option<SocketAddr>,
    /* private fields */
}
```

The started (or refused) TLS listener. Dropping it leaves the listener
running, for the life of the process.

**Fields**

- `gate`: Mount state for every listener.
- `local`: Bound address, when the listener is up.

#### NodeApiTls::stop

```rust
pub async fn stop(self, state: &AppState, drain: Duration)
```

Closes the TLS listener and stops renewing its certificate, for a
desktop app that is no longer a branch. Requests in flight have
`drain` to finish; what is still open then is cut off. Without a
listener it does nothing.

Implements: `Debug`

## Functions

### start

```rust
pub async fn start(state: &Arc<AppState>, cfg: &Config, files_dir: &Path) -> NodeApiTls
```

[`start_with`](#start_with) serving only the node API routes (tests).

### start_with

```rust
pub async fn start_with(
    state: &Arc<AppState>,
    cfg: &Config,
    files_dir: &Path,
    web: Option<Router>,
) -> NodeApiTls
```

Starts the TLS listener the configured mode needs, serving `web` (the
daemon's whole router, which mounts the node API too) or, given none,
only the node API routes. Never fails: a mode that cannot start reports
[`NodeApiStatus::Failed`](../../bookclerkd_core/node_gate.md#nodeapistatus) and the node API stays unmounted.
