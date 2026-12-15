# bookclerk_plugin_observability_store

Local observability store: keeps logs, spans and metrics in the
operator's bucket as Parquet and answers read-only SQL over them.

The host routes every signal an operator marks `persist` to the store
(`[observability] store = true`). [`decode`](decode.md) turns each OTLP batch into
Arrow rows, [`hot`](hot.md) holds them in memory, [`files`](files.md) pages them out as
zstd Parquet files partitioned by table and hour (an hour too large for
one query's budget takes several files; [`pages`](pages.md) checks a file's page
headers before it is decoded), and [`query`](query.md) runs DataFusion over
memory and the files a query's range reaches, with the SQL functions in
[`functions`](functions.md); [`memory`](memory.md) hands what a query freed back to the system. [`store`](store.md) ties them
together and [`worker`](worker.md) serves it as the `observabilityDestination`
entrypoint.

## Modules

- [`cache`](cache.md): Copies of recent files on local disk, so most queries never wait on the bucket.
- [`decode`](decode.md): Turns one OTLP protobuf export request into an Arrow record batch.
- [`files`](files.md): Parquet files in the store's bucket: their keys, contents and ranges.
- [`functions`](functions.md): SQL functions the store adds to DataFusion's own.
- [`hot`](hot.md): The rows a store holds in memory before it pages them out to Parquet.
- [`maintenance`](maintenance.md): The hourly maintenance pass over one table's files: retention, the size cap, merging small files and rolling old metrics up to hourly points.
- [`memory`](memory.md): Hands memory the store has freed back to the system.
- [`pages`](pages.md): Checks the page headers of a Parquet file before it is decoded.
- [`query`](query.md): Runs one read-only SQL query over the store's tables with DataFusion.
- [`schema`](schema.md): The three tables the store keeps and the Arrow schema of each.
- [`settings`](settings.md): The store's settings, read from `CONFIG` and clamped to safe ranges.
- [`store`](store.md): The store: receives batches, pages them out, keeps retention and answers queries.
- [`worker`](worker.md): The plugin's root: describes it and opens the store's entrypoint.
