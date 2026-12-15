# bookclerk_plugin_abi::db

Database-adapter binding payloads (host connect params + public adapter config).

Guests such as `sqlite` / `postgres` implement the SeaORM proxy
boundary. The host never links SQL engines; it opens the library through
`PluginWorker.open` bindings + typed adapter sessions after Cap'n Proto
spawn.

The [`crate::BindingValues`](README.md#bindingvalues) handed to a `databaseAdapter` entrypoint carry
one of two bootstraps:

- `DbConnectParams` (feature `host`) — host-private serde type for
  first-party connect-param building; not public JSON RPC. Wire fields use
  camelCase; its `backend` tag is lowercase (`sqlite`, `postgres`).
- [`crate::DatabaseAdapterConfig`](../bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig) (public) — generic bootstrap for
  third-party adapters: the operator's granted `[database.<id>]` table plus
  the scoped data dir. Travels typed in [`crate::BindingValues::adapter`](README.md#bindingvalues);
  read it with [`database_adapter_config_from_bindings`](#database_adapter_config_from_bindings).

Semantic capability limits live in [`crate::DbCapabilities`](../bookclerk_plugin_abi_sql/db_execute.md#dbcapabilities)
(`crate::db_execute`); bootstrap metadata lives in [`crate::DbBootstrap`](../bookclerk_plugin_abi_sql/db_execute.md#dbbootstrap).

| Item | Kind | Summary |
| --- | --- | --- |
| [`PostgresConnectionBudget`](#postgresconnectionbudget) | struct | How many PostgreSQL connections one node's Postgres guest may open, and how long it keeps and waits for them (`[database.postgres.connections]`). |
| [`DbConnectParams`](#dbconnectparams) | enum | Host-private tagged connect params for first-party database guests. |
| [`binding_values_from_adapter_config`](#binding_values_from_adapter_config) | function | Builds `crate::BindingValues` carrying the public author-facing `crate::DatabaseAdapterConfig` (granted settings + data dir) in the typed `adapter` field; `config` stays empty so host-private connect params never reach third-party adapters. |
| [`database_adapter_config_from_bindings`](#database_adapter_config_from_bindings) | function | Decodes the public `crate::DatabaseAdapterConfig` from the bindings of a `databaseAdapter` open (third-party adapter bootstrap). |
| [`binding_values_from_params`](#binding_values_from_params) | function | Builds `crate::BindingValues` from host-internal connect params. |
| [`connect_params_from_bindings`](#connect_params_from_bindings) | function | Decodes host-internal connect params from `databaseAdapter` bindings. |
| [`GUEST_RECEIPT_RESULT_LOST`](#guest_receipt_result_lost) | constant | Error text when a guest-receipt batch committed but its replay payload was lost, so the original response cannot be returned. |
| [`GUEST_RECEIPT_CLAIM_LOST`](#guest_receipt_claim_lost) | constant | Error text when a concurrent attempt for the same operation id claimed the guest receipt after this attempt read it (#826). |
| [`SQLITE_PREVIEW_PATH_ENV`](#sqlite_preview_path_env) | constant | Host-only path passed to a first-party SQLite guest spawned for migration preview. This guest gets no writable SQLite path through its environment or bindings. |
| [`MIN_POOL_CONNECTIONS`](#min_pool_connections) | constant | Fewest connections any pool that runs batches may hold. |
| [`DATABASE_CONTEXT_MEDIA_TYPE`](#database_context_media_type) | constant | Media type for `crate::BindingValues::config` connect payloads. |

## Structs

### PostgresConnectionBudget

```rust
pub struct PostgresConnectionBudget {
    pub max: u32,
    pub library: u32,
    pub per_binding: u32,
    pub maintenance: u32,
    pub listener: u32,
    pub idle_timeout_secs: u64,
    pub acquire_timeout_secs: u64,
}
```

How many PostgreSQL connections one node's Postgres guest may open, and
how long it keeps and waits for them (`[database.postgres.connections]`).

Every connection the guest opens comes out of [`Self::max`]: the library
pool takes [`Self::library`](#postgresconnectionbudget), [`Self::maintenance`](#postgresconnectionbudget) and [`Self::listener`](#postgresconnectionbudget)
are set aside, and plugin database bindings share what is left, each pool
holding at most [`Self::per_binding`](#postgresconnectionbudget). The budget is per node: a library
served by several hosts (shared branches, the CLI beside the daemon) can
open up to the sum of their budgets.

**Fields**

- `max`: Most server connections the guest holds at once, every pool and
  reserve included. At least `library + maintenance + listener`.
- `library`: Size of the library pool (at least [`MIN_POOL_CONNECTIONS`](#min_pool_connections)).
- `per_binding`: Most connections one plugin database binding's pool holds (at least
  [`MIN_POOL_CONNECTIONS`](#min_pool_connections)). A binding gets fewer, never below the
  minimum, when the shared remainder is short.
- `maintenance`: Connections set aside for maintenance: creating and dropping binding
  databases and staging restores. Maintenance may also borrow unused
  binding room.
- `listener`: Connections set aside for long-lived notification listeners (one
  serves every subscription of the guest; 0 turns subscriptions off).
- `idle_timeout_secs`: Seconds an idle connection is kept before it is closed; `0` keeps
  idle connections open.
- `acquire_timeout_secs`: Seconds a caller waits for a connection or for room in the budget
  before it fails with `unavailable` (at least 1).

#### PostgresConnectionBudget::binding_room

```rust
pub fn binding_room(&self) -> u32
```

Connections left for plugin database binding pools once the library
pool and both reserves are taken out of [`Self::max`](#postgresconnectionbudget).

#### PostgresConnectionBudget::validate

```rust
pub fn validate(&self) -> Result<(), String>
```

Checks that the budget can be honoured.

##### Errors

Returns a message naming the first setting that is out of range:
`library` or `per_binding` below [`MIN_POOL_CONNECTIONS`](#min_pool_connections),
`acquire_timeout_secs` below 1, or `library + maintenance + listener`
above `max`.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### DbConnectParams

```rust
pub enum DbConnectParams {
    Sqlite { plugin_data_dir: String, sqlite_path: Option<String>, binding: Option<String>, provision: bool },
    Postgres { plugin_data_dir: String, url: String, binding: Option<String>, database: Option<String>, provision: bool, connections: PostgresConnectionBudget },
}
```

Host-private tagged connect params for first-party database guests.

Travels only inside [`crate::BindingValues::config`](README.md#bindingvaluesconfig) built by the
host ([`binding_values_from_params`](#binding_values_from_params)); not part of the public plugin
author ABI. Discriminant is wire field `backend` with lowercase tags.
SQLite guests open `library.db` at [`Self::Sqlite::sqlite_path`](#dbconnectparams) (also
injected as `BOOKCLERK_SQLITE_PATH`); Postgres receives host-injected
credentials in the params. Third-party adapters receive the public
[`crate::DatabaseAdapterConfig`](../bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig) payload instead.

**Variants**

- `Sqlite`: Local SQLite file backend (`backend: "sqlite"`).
  - `plugin_data_dir`: Scoped writable directory for this plugin
    (`…/plugin-state/<PluginKey fs-id>/data`, wire `pluginDataDir`).
  - `sqlite_path`: Absolute path to the DB file (wire `sqlitePath`). The sqlite jail
    grants this file and its journal sidecars at spawn.
  - `binding`: Named plugin database binding this open serves, if any. Binding
    opens use a dedicated connection at `sqlite_path` (the spawn env
    override never applies) so each binding is its own database file.
  - `provision`: When false, open an existing file and do not create a missing one.
- `Postgres`: PostgreSQL connection-string backend (`backend: "postgres"`).
  - `plugin_data_dir`: Scoped writable directory for this plugin (wire `pluginDataDir`).
  - `url`: Full Postgres connection URL (host-injected; may contain secrets).
  - `binding`: Named plugin database binding this open serves, if any.
  - `database`: Isolated PostgreSQL database for a binding open (created if missing).
  - `provision`: When false, connect to an existing database and do not `CREATE DATABASE`.
  - `connections`: Connection budget of this node's guest (wire `connections`). The
    guest sizes every pool it opens from the first budget it receives.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Functions

### binding_values_from_adapter_config

```rust
pub fn binding_values_from_adapter_config(config: &DatabaseAdapterConfig) -> BindingValues
```

Builds [`crate::BindingValues`](README.md#bindingvalues) carrying the public author-facing
[`crate::DatabaseAdapterConfig`](../bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig) (granted settings + data dir) in the typed
`adapter` field; `config` stays empty so host-private connect params never
reach third-party adapters.

### database_adapter_config_from_bindings

```rust
pub fn database_adapter_config_from_bindings(
    ctx: &BindingValues,
) -> Result<DatabaseAdapterConfig>
```

Decodes the public [`crate::DatabaseAdapterConfig`](../bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig) from the bindings of
a `databaseAdapter` open (third-party adapter bootstrap).

#### Errors

Returns when the bindings carry host-private connect params instead of
an adapter bootstrap (empty `adapter.pluginDataDir`).

### binding_values_from_params

```rust
pub fn binding_values_from_params(params: &DbConnectParams) -> Result<BindingValues>
```

Builds [`crate::BindingValues`](README.md#bindingvalues) from host-internal connect params.

#### Errors

Returns when JSON serialization fails.

### connect_params_from_bindings

```rust
pub fn connect_params_from_bindings(ctx: &BindingValues) -> Result<DbConnectParams>
```

Decodes host-internal connect params from `databaseAdapter` bindings.

#### Errors

Returns when the bindings omit connect params or JSON is invalid.

## Constants

### GUEST_RECEIPT_RESULT_LOST

```rust
pub const GUEST_RECEIPT_RESULT_LOST: &str = "guest receipt committed without payload; original response lost";
```

Error text when a guest-receipt batch committed but its replay payload
was lost, so the original response cannot be returned.

Adapters report it as `unavailable`: a retry under the same operation id
finds the receipt and fails the same way until the receipt expires, but
never applies the batch twice. The TypeScript and Python SDKs carry the
same text.

### GUEST_RECEIPT_CLAIM_LOST

```rust
pub const GUEST_RECEIPT_CLAIM_LOST: &str = "guest receipt claimed by a concurrent attempt; retry to replay it";
```

Error text when a concurrent attempt for the same operation id claimed the
guest receipt after this attempt read it (#826).

On an engine with statement-level snapshots (PostgreSQL read committed),
the prior-receipt `SELECT` can find no row while the receipt stub
`INSERT … WHERE NOT EXISTS` inserts nothing, because the other attempt
committed in between. This attempt's gated guest statements then did
nothing, so adapters roll the batch back and report `unavailable`; the
retry reads the winning receipt and replays it. The TypeScript and Python
SDKs carry the same text.

### SQLITE_PREVIEW_PATH_ENV

```rust
pub const SQLITE_PREVIEW_PATH_ENV: &str = "BOOKCLERK_SQLITE_PREVIEW_PATH";
```

Host-only path passed to a first-party SQLite guest spawned for migration preview.
This guest gets no writable SQLite path through its environment or bindings.

### MIN_POOL_CONNECTIONS

```rust
pub const MIN_POOL_CONNECTIONS: u32 = 1;
```

Fewest connections any pool that runs batches may hold.

A batch needs only the connection it runs on, even to describe a
`SELECT` that returns no rows, so one connection is enough.

### DATABASE_CONTEXT_MEDIA_TYPE

```rust
pub const DATABASE_CONTEXT_MEDIA_TYPE: &str = "application/vnd.bookclerk.db-connect+json";
```

Media type for [`crate::BindingValues::config`](README.md#bindingvaluesconfig) connect payloads.
