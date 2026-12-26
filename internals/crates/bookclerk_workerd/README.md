# bookclerk_workerd

Library surface for the pinned Cloudflare `workerd` helper and egress policy.

## Audience

The `bookclerk-workerd` launcher binary and host packaging (`cargo ensure-workerd`).
Guest authors do not link this crate; they run inside the isolate it configures.

See `docs/plugins/README.md` for jail / workerd isolation requirements.

## Re-exports

- [`bridge_http::generate_bridge_token`](bridge_http.md#generate_bridge_token)
- [`config::adapter_binding_plan`](config.md#adapter_binding_plan)
- [`config::generated_backend_proxy_plan`](config.md#generated_backend_proxy_plan)
- [`config::materialize_native_backend`](config.md#materialize_native_backend)
- [`config::BindingSpec`](config.md#bindingspec)
- [`config::BindingTarget`](config.md#bindingtarget)
- [`config::EntrypointSource`](config.md#entrypointsource)
- [`config::GeneratedConfig`](config.md#generatedconfig)
- [`config::ListenSpec`](config.md#listenspec)
- [`config::WORKERD_SERVE_EXPERIMENTAL`](config.md#workerd_serve_experimental)
- [`egress::EgressProxy`](egress.md#egressproxy)
- [`ensure::ensure_pyodide_bundle`](ensure.md#ensure_pyodide_bundle)
- [`ensure::ensure_workerd`](ensure.md#ensure_workerd)
- [`ensure::pyodide_bundle_dir`](ensure.md#pyodide_bundle_dir)
- [`ensure::workerd_bin_path`](ensure.md#workerd_bin_path)
- [`grant::OperatorGrantEnv`](grant.md#operatorgrantenv)
- [`pin::binary_name`](pin.md#binary_name)
- [`pin::pyodide_bundle_url`](pin.md#pyodide_bundle_url)
- [`pin::BUNDLED_WORKERD_COMPAT_DATE`](pin.md#bundled_workerd_compat_date)
- [`pin::PYODIDE_BUNDLE_DIR`](pin.md#pyodide_bundle_dir)
- [`pin::PYODIDE_BUNDLE_FILE`](pin.md#pyodide_bundle_file)
- [`pin::PYODIDE_BUNDLE_SHA256_HEX`](pin.md#pyodide_bundle_sha256_hex)
- [`pin::WORKERD_RELEASE_TAG`](pin.md#workerd_release_tag)
- [`pin::WORKERD_VERSION_STAMP`](pin.md#workerd_version_stamp)

## Modules

- [`bridge_addr`](bridge_addr.md): Where the launcher reaches workerd's bridge RPC socket, and the stream it gets.
- [`bridge_http`](bridge_http.md): Minimal HTTP/1.1 client for the workerd bridge (JSON control plane, Cap'n Proto `/invoke` bodies, and streamed object bodies).
- [`bridge_stdio`](bridge_stdio.md): Bookclerk Cap'n Proto stdio adapter over the workerd HTTP bridge.
- [`config`](config.md): Generate a real workerd Cap'n Proto config for one plugin isolate.
- [`control`](control.md): Control messages workerd writes on `--control-fd`: the port each socket bound.
- [`egress`](egress.md): Host egress policy for workerd guests (wraps shared `EgressPolicy`).
- [`egress_relay`](egress_relay.md): The launcher's egress relay: a workerd isolate's only way out of its jail.
- [`egress_starttls`](egress_starttls.md): The framed tunnel that lets a workerd plugin upgrade a `connect()` socket to TLS: `startTls()`, and `secureTransport: "on"`, for SMTP, Postgres and other protocols that do not speak HTTP.
- [`ensure`](ensure.md): Download / refresh the pinned Cloudflare `workerd` binary.
- [`grant`](grant.md): Operator consent grant overrides delivered to `bookclerk-workerd` via env.
- [`granted`](granted.md): Host-granted HTTP reverse channel for workerd isolates: `JobRunner.job` streams (`Source` / `Destination` / `ProgressSink`), the job's `Cancellation` long poll (`/cancel`), named database sessions (`/db/execute`, `/db/execute-streamed`), and the `EVENTS` outbox binding (`/events/publish`, `/events/read`), the `NOTIFY` binding (`/notify/raise`), `[[metrics.datasets]]` bindings (`/metrics/write`, parsed in `crate::granted_metrics`), the `AI` binding (`/ai/run`), and the `SOCKETS` broker binding (`/sockets/*`, parsed in `crate::granted_sockets`).
- [`granted_activity`](granted_activity.md): `POST /activity/<op>` and `POST /patrons/<op>` on the granted reverse channel: a workerd isolate's `env.ACTIVITY` and `env.PATRONS` calls, parsed and answered over plain byte slices.
- [`granted_bucket`](granted_bucket.md): `/bucket/<op>` on the granted reverse channel: a workerd isolate's `env.<BUCKET>` calls (`[[buckets]]`), parsed over plain byte slices.
- [`granted_http`](granted_http.md): Sans-IO HTTP/1.1 parsing for the granted reverse channel.
- [`granted_library`](granted_library.md): `POST /library/<op>` and `POST /discover/<op>` on the granted reverse channel: a workerd isolate's `env.LIBRARY` and `env.DISCOVER` calls, parsed and answered over plain byte slices.
- [`granted_metrics`](granted_metrics.md): The `/metrics/write` route body: data points an isolate writes through a `[[metrics.datasets]]` binding, parsed sans-IO so the fuzz target `metrics_data_point` and the route run the same code.
- [`granted_sockets`](granted_sockets.md): `POST /sockets/<op>` on the granted reverse channel: a workerd isolate's `env.SOCKETS` calls, parsed and answered over plain byte slices.
- [`granted_webhooks`](granted_webhooks.md): `POST /webhooks/<op>` on the granted reverse channel: a workerd isolate's `env.WEBHOOKS` calls, parsed and answered over plain byte slices.
- [`inherited_link`](inherited_link.md): Open a host-inherited sibling link (`fd:<n>` / `handle:<n>`) as a Tokio stream.
- [`invoke`](invoke.md): `POST /invoke`: the Cap'n Proto data plane between the launcher and the adapter isolate.
- [`pin`](pin.md): Pinned Cloudflare `workerd` release metadata shared with `bookclerk-dev`.
- [`python_snapshot`](python_snapshot.md): Python start-up snapshots for workerd isolates.
- [`socket_broker`](socket_broker.md): The socket broker: holds a plugin instance's WebSockets and raw TLS streams while its guest sleeps.
- [`socket_heartbeat`](socket_heartbeat.md): The timer of one heartbeat the socket broker sends, without I/O.
- [`socket_proxy`](socket_proxy.md): Host-mediated TCP proxy for native-behind-workerd guests.
- [`socket_table`](socket_table.md): The socket broker's bookkeeping, without I/O.
- [`state_sweep`](state_sweep.md): Removes isolate state directories that a killed launcher left behind.
- [`unix_bind`](unix_bind.md): Unix-domain listeners that stay under `sockaddr_un` limits.
- [`webhook_request`](webhook_request.md): Sans-IO checks for one request on the public webhook route (`POST /hooks/<token>/<name>`), in the order the route applies them.
- [`workerd_peer`](workerd_peer.md): Accepts only this launcher's own workerd on the sockets made for it.
