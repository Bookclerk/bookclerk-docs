# bookclerk_plugin_database_postgres

Optional PostgreSQL library database plugin.

Alternate `[database]` backend for a networked Postgres instance. Hosts call
[`open`](postgres.md#open) with the configured connection URL; every connection the guest
opens comes out of one [`ConnectionBudget`](budget.md#connectionbudget) (`[database.postgres.connections]`).
See `docs/server/database.md`.

## Re-exports

- [`budget::BindingLease`](budget.md#bindinglease)
- [`budget::BindingPool`](budget.md#bindingpool)
- [`budget::ConnectionBudget`](budget.md#connectionbudget)
- [`budget::ListenerConnection`](budget.md#listenerconnection)
- [`budget::MaintenanceConnection`](budget.md#maintenanceconnection)
- [`budget::OpenPool`](budget.md#openpool)
- [`budget::DEFAULT_APPLICATION_NAME`](budget.md#default_application_name)
- [`listener::Subscriptions`](listener.md#subscriptions)
- [`postgres::current_schema`](postgres.md#current_schema)
- [`postgres::drop_binding`](postgres.md#drop_binding)
- [`postgres::drop_staged_schema`](postgres.md#drop_staged_schema)
- [`postgres::open`](postgres.md#open)
- [`postgres::open_binding`](postgres.md#open_binding)
- [`postgres::open_binding_existing`](postgres.md#open_binding_existing)
- [`postgres::open_staged_schema`](postgres.md#open_staged_schema)
- [`postgres::postgres_tcp_target`](postgres.md#postgres_tcp_target)
- [`postgres::postgres_url_with_database`](postgres.md#postgres_url_with_database)
- [`postgres::swap_in_staged_schema`](postgres.md#swap_in_staged_schema)
- [`postgres::MIN_POSTGRES_MAJOR`](postgres.md#min_postgres_major)
- [`postgres::MIN_POSTGRES_VERSION_NUM`](postgres.md#min_postgres_version_num)
- [`postgres::STAGED_SCHEMA_PREFIX`](postgres.md#staged_schema_prefix)

## Modules

- [`budget`](budget.md): Connection budget of one node's PostgreSQL guest.
- [`listener`](listener.md): Commit-hint subscriptions on the library database (`subscribe` / `awaitNotifications` / `unsubscribe`), served by one PostgreSQL `LISTEN` connection per guest process.
- [`postgres`](postgres.md): PostgreSQL engine for the database plugin (SeaORM sqlx-postgres).
