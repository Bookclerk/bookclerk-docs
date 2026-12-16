# bookclerkd_node::ingress

The library's public address from an ingress plugin (see
`docs/adr/ingress-plugins.md` and `docs/server/ingress.md`).

`DaemonIngress` is what the plugin host's deployment reconciler asks
before it runs an `ingress` instance ([`IngressHost`](../bookclerk_plugin_host/README.md#ingresshost)): the instance must
be the library's active ingress in `core.ingress`, an Owner must exist
and operator auth must be on. The origin the instance reports from
`start` is recorded in `core.ingress` and, once adopted, becomes the
runtime `integrations.ingress_origin` that
[`bookclerk_config::IntegrationsConfig::effective_public_origin`](../bookclerk_config/README.md#integrationsconfigeffective_public_origin) falls
back to.

`TunnelOrigin` serves a relay plugin's `ORIGIN` binding. Each request is
the `tunnel` transport: the path policy
([`bookclerk_node_proto::tunnel_refusal`](../bookclerk_node_proto/README.md#tunnel_refusal)) runs first, the operator's
credentials are refused, and the request reaches the same router as the
listeners with the public origin as its `Host`, the client address the
plugin reported as its peer and [`ListenerKind::Tunnel`](../bookclerkd_core/node_transport.md#listenerkind) as its listener.
The router runs on the daemon's runtime; the bodies cross between it and
the plugin's thread through channels. A WebSocket upgrade
(`Origin.connect`) passes the same rules and reaches the router over an
in-memory HTTP/1.1 connection (`tunnel_socket`); the plugin host holds
the socket for the plugin instance.
