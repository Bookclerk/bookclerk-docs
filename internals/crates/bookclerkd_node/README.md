# bookclerkd_node

`bookclerkd-node`: the daemon's node API and relay ingress.

What belongs here: the node API that branches, clerks and hosts reach
(enrollment, the node socket, offers, copies, uploads, the node API's
TLS listener) and the relay ingress. It registers its own routes
(`routes::route_groups`; the node API's own router is `node_api::node_routes`);
the daemon composes them into its router, and the tests that drive that
router stay there (its `router` test target). The node-to-node frames and request bodies it
takes are decoded by sans-IO functions in `bookclerk-node-proto` and
`bookclerk-library`, which the fuzz targets in `fuzz/` drive.

It may depend on `bookclerkd-core`, `bookclerkd-auth`, `bookclerkd-works`
and `bookclerkd-media` (the daemon crates before it in the order
`docs/internals/architecture.md` gives under *Daemon crates*), never on
a crate after it.

## Modules

- [`ingress`](ingress.md): The library's public address from an ingress plugin (see `docs/adr/ingress-plugins.md` and `docs/server/ingress.md`).
- [`node_api`](node_api/README.md): Branch-node enrollment over HTTP.
- [`routes`](routes.md): The HTTP routes this crate serves, by who may call them.
