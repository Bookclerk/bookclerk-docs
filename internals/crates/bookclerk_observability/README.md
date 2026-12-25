# bookclerk_observability

Observability for Bookclerk hosts, on the Cloudflare Workers model.

Three signals (logs, traces and metrics) go to observability
destinations: named instances of plugins that export the
`observabilityDestination` entrypoint. This crate holds everything
between the tap in `bookclerk_config::telemetry_tap` and those plugins,
and knows nothing about any platform:

| Module | Role |
| --- | --- |
| [`settings`](settings.md) | The library's `core.observability` document |
| [`plan`](plan.md) | That document resolved against the destinations running here |
| [`sampling`](sampling.md) | Head sampling, one decision per trace |
| [`record`](record.md) | OTLP log records, spans and invocation logs |
| [`encode`](encode.md) | OTLP export requests in JSON or protobuf |
| [`metrics`](metrics.md) | Built-in metrics |
| [`datasets`](datasets.md) | Custom metrics from plugins' `[[metrics.datasets]]` |
| [`exponential`](exponential.md) | Exponential histograms for those datasets |
| [`pipeline`](pipeline.md) | Lanes per destination and signal, batching and sending |

See `docs/adr/observability-destinations.md` and
`docs/server/observability.md`.

## Re-exports

- [`bookclerk_plugin_manifest::ObservabilityManifest`](../bookclerk_plugin_manifest/types.md#observabilitymanifest)
- [`encode::ResourceBase`](encode.md#resourcebase)
- [`pipeline::Pipeline`](pipeline.md#pipeline)
- [`pipeline::Sender`](pipeline.md#sender)
- [`plan::DestinationKey`](plan.md#destinationkey)
- [`plan::Plan`](plan.md#plan)
- [`plan::RunningDestination`](plan.md#runningdestination)
- [`settings::DestinationsByName`](settings.md#destinationsbyname)
- [`settings::InvalidSettings`](settings.md#invalidsettings)
- [`settings::ObservabilitySettingsV1`](settings.md#observabilitysettingsv1)

## Modules

- [`datasets`](datasets.md): Custom metrics: data points plugins write to their `[[metrics.datasets]]` bindings, aggregated into OTLP metrics.
- [`encode`](encode.md): OTLP export requests and their encodings.
- [`exponential`](exponential.md): Base-2 exponential histograms for the custom metrics datasets, as the OpenTelemetry SDKs build them.
- [`metrics`](metrics.md): Built-in metrics, the host's analog of Cloudflare's Workers metrics.
- [`pipeline`](pipeline.md): The pipeline from the tap to destination plugins.
- [`plan`](plan.md): The settings document resolved against the destination plugins running on this node.
- [`query_tables`](query_tables.md): Which of a local store's tables an observability query reads, so the node that takes the query asks the other replicas for their unwritten rows of just those tables.
- [`record`](record.md): OTLP records built from what the tap copies: log records from tracing events, spans from the OpenTelemetry SDK, and invocation logs from the spans that end a unit of work.
- [`records`](records.md): The records encoding: logs as plain JSON records for destinations that speak another protocol than OTLP (Loki, Splunk HEC, syslog, GELF).
- [`sampling`](sampling.md): Head sampling: one keep-or-drop decision per trace.
- [`settings`](settings.md): The library's observability settings document (`core.observability`).
- [`tail`](tail.md): Tail items for tail consumers: each finished unit of work with the logs recorded while it ran.
