# bookclerk_plugin_database_d1

Optional Cloudflare D1 library database plugin.

Alternate `[database]` backend for remote D1. Hosts call [`open`](d1.md#open) after
operator config supplies account/database credentials; see `docs/server/database.md`.
Atomic library writes use [`D1Proxy::run_typed_atomic`](d1.md#d1proxyrun_typed_atomic) rather than
interactive `BEGIN`.

## Re-exports

- [`d1::delete_database`](d1.md#delete_database)
- [`d1::ensure_database`](d1.md#ensure_database)
- [`d1::lookup_database`](d1.md#lookup_database)
- [`d1::open`](d1.md#open)
- [`d1::set_shared_proxy`](d1.md#set_shared_proxy)
- [`d1::shared_proxy`](d1.md#shared_proxy)
- [`d1::D1Proxy`](d1.md#d1proxy)

## Modules

- [`adapter`](adapter.md): The `AdapterDatabaseSession` the D1 guest serves.
- [`atomic`](atomic.md): Generic D1 HTTP `batch()` executor for host-authored SQL plans.
- [`d1`](d1.md): Cloudflare D1 HTTP API proxy for SeaORM.
- [`dump`](dump.md): Loading a D1 export dump into a local SQLite file.
- [`export`](export.md): D1 read views: a consistent export of the live database, loaded into a local SQLite file.
- [`provision`](provision.md): The D1 database's guided setup: with the operator's Cloudflare API token it finds (or creates) the library's D1 database and mints an account token that can use D1 and nothing else, for the host to keep.
- [`units`](units.md): D1 read views and staged restore units (`AdapterDatabaseSession` unit-handle methods).
