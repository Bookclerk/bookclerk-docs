# bookclerk_library_schema::migrations

Host library schema: frozen plan steps plus the unreleased development pack.

Bookclerk has **not** frozen a production v1 schema. [`host_migration_plan`](#host_migration_plan)
is empty until a release cut. Live schema lives in [`unreleased_ops`](#unreleased_ops) (already
separated [`MigrationOp`](#migrationop)s). Fresh databases apply those ops (frozen ups +
unreleased) and persist `crate::SchemaState::Unreleased` with `base_version`
equal to [`SCHEMA_VERSION`](#schema_version) (`0` today: no frozen revisions). Fresh init
records each frozen plan step's checksum before the unreleased marker; when
the unreleased bucket is empty the database ends
`crate::SchemaState::Frozen`. Joined SQL ([`unreleased_sql`](#unreleased_sql),
[`current_canonical_schema`](#current_canonical_schema)) is derived for diagnostics/export/tests.
Adapters lower canonical DDL at the execution edge
([`bookclerk_db_exec::expand_host_schema_batch`](../bookclerk_db_exec/README.md#expand_host_schema_batch)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`HostMigrationStep`](#hostmigrationstep) | struct | One host-owned schema version in the canonical Bookclerk migration plan. |
| [`MigrationOp`](#migrationop) | enum | One admitted BookclerkSQL statement in a host migration apply unit. |
| [`latest_schema_sqlite`](#latest_schema_sqlite) | function | Final SQLite DDL for a fresh Bookclerk library database. |
| [`unreleased_sql`](#unreleased_sql) | function | Live development DDL derived from `unreleased_ops` (joined with `;\n`). |
| [`min_supported_schema_version`](#min_supported_schema_version) | function | Oldest frozen schema version this binary can run. |
| [`min_supported_schema_version_in`](#min_supported_schema_version_in) | function | Oldest frozen version in `plan` (`None` when `plan` is empty). |
| [`migration_ops_checksum`](#migration_ops_checksum) | function | SHA-256 of length-prefixed migration ops (not a joined script). |
| [`migration_sql_checksum`](#migration_sql_checksum) | function | SHA-256 of canonical up statements, plus down statements when reversible. |
| [`pack_migration_sql`](#pack_migration_sql) | function | Packs `sql` with the SQL-v1 lexer. Empty input yields no statements. |
| [`join_op_sql`](#join_op_sql) | function | Joins already-separated ops with `;\n` for diagnostics/export. |
| [`binding_bootstrap_ops`](#binding_bootstrap_ops) | function | Host-owned bootstrap ops applied inside every isolated plugin binding. |
| [`binding_bootstrap_sql`](#binding_bootstrap_sql) | function | Derived diagnostic SQL for `binding_bootstrap_ops`. |
| [`binding_bootstrap_statements`](#binding_bootstrap_statements) | function | Ordered canonical statements for `binding_bootstrap_ops`. |
| [`binding_bootstrap_type_env`](#binding_bootstrap_type_env) | function | Type environment implied by `binding_bootstrap_ops` (journal, slots, catalog). |
| [`binding_unreleased_checksum`](#binding_unreleased_checksum) | function | SHA-256 of `binding_bootstrap_ops` (length-prefixed statement list). |
| [`current_canonical_schema`](#current_canonical_schema) | function | Frozen ups concatenated with `unreleased_ops` (derived diagnostic SQL). |
| [`current_canonical_statements`](#current_canonical_statements) | function | Ordered canonical statements for `current_canonical_schema`. |
| [`unreleased_ops`](#unreleased_ops) | function | Live unreleased host schema ops (source of truth). |
| [`unreleased_statements`](#unreleased_statements) | function | Ordered statements in `unreleased_ops`. |
| [`unreleased_checksum`](#unreleased_checksum) | function | SHA-256 of `unreleased_ops` (empty string when empty). |
| [`unreleased_state_marker_sql`](#unreleased_state_marker_sql) | function | `INSERT` for an unreleased `bookclerk_schema_migrations` row in the Bookclerk namespace. |
| [`prove_migration_ops`](#prove_migration_ops) | function | Proves each op is exactly one BookclerkSQL statement of the declared kind. |
| [`require_single_migration_statement`](#require_single_migration_statement) | function | Packs `sql` and requires exactly one statement. |
| [`current_canonical_table_names`](#current_canonical_table_names) | function | Host table names declared by `current_canonical_schema`, plus `bookclerk_schema_migrations`. |
| [`host_sql_type_env`](#host_sql_type_env) | function | Column types implied by `current_canonical_schema`, plus the `bookclerk_schema_migrations` ledger created before any plan step. |
| [`host_sql_type_env_ref`](#host_sql_type_env_ref) | function | `host_sql_type_env` without the copy: the environment parsed once per process. |
| [`host_stamp_catalog`](#host_stamp_catalog) | function | `host_sql_type_env` merged with the host bookkeeping tables, prepared once per process so stamping a host request does not copy the schema. |
| [`host_migration_plan`](#host_migration_plan) | function | Frozen host migration steps. Empty until a release cut copies `unreleased_ops` into version 1. |
| [`SCHEMA_VERSION`](#schema_version) | constant | Highest **frozen** schema version this binary knows (`0` while the plan is empty). |
| [`SCHEMA_MIGRATIONS_DDL`](#schema_migrations_ddl) | constant | Host bookkeeping table created before applying plan versions. |
| [`LIBRARY_LEASES_DDL`](#library_leases_ddl) | constant | `library_leases`: named singleton leases (scheduler, maintenance duties, schema migration). |
| [`BINDING_SCHEMA_VERSION`](#binding_schema_version) | constant | Highest frozen binding-bootstrap version (`0` until a binding freeze). |

## Re-exports

- `engine::apply_migration_plan`
- `engine::downgrade_migration_plan`
- `engine::remaining_upgrade_batches`
- `engine::schema_session_matches`
- `engine::ApplyDirection`
- `plan::frozen_marker_delete_sql`
- `plan::frozen_marker_sql`
- `plan::schema_slot_key`
- `plan::sql_string_literal`
- `plan::unreleased_marker_sql_in`
- `plan::validate_schema_namespace`
- `plan::MigrationPlan`
- `plan::MigrationStep`
- `plan::PlanOp`
- `plan::BOOKCLERK_SCHEMA_NAMESPACE`
- `plugin::apply_plugin_migrations`
- `plugin::history_from_execute_reply`
- `plugin::load_plugin_migration_history`
- `plugin::load_plugin_migration_history_on`
- `plugin::next_pending_plugin_migration`
- `plugin::pending_plugin_suffix`
- `plugin::plugin_apply_statements`
- `plugin::plugin_binding_type_env`
- `plugin::plugin_history_digest`
- `plugin::plugin_history_session_matches`
- `plugin::plugin_journal_has_entry`
- `plugin::plugin_journal_select_request`
- `plugin::plugin_migration_checksum`
- `plugin::prove_plugin_migration_sequence`
- `plugin::remaining_plugin_suffix_batches`
- `plugin::require_history_prefix`
- `plugin::PluginJournalEntry`
- `plugin::PluginMigrationHistory`
- `plugin::PluginMigrationSequence`
- `plugin::ProvenPluginMigration`
- `plugin::MAX_PLUGIN_MIGRATION_APPLY_ATTEMPTS`
- `plugin::PLUGIN_MIGRATION_SLOT_KEY`

## Structs

### HostMigrationStep

```rust
pub struct HostMigrationStep {
    pub version: i64,
    pub steps: &'static [MigrationOp],
    pub down: Option<&'static [MigrationOp]>,
    pub introduced_in: &'static str,
}
```

One host-owned schema version in the canonical Bookclerk migration plan.

Each version is recorded as a `bookclerk_schema_migrations` row (adapters
must advertise `schemaMigrations`). The live connection backend lowers
each [`MigrationOp`](#migrationop) at the adapter boundary (Postgres) or applies it
verbatim (SQLite).

**Fields**

- `version`: `bookclerk_schema_migrations.version` for this step.
- `steps`: Ordered schema and data ops for this version (the `up`).
- `down`: Reverse ops when this step is reversible; `None` means restore a backup.
- `introduced_in`: First Bookclerk semver that shipped this step.

#### HostMigrationStep::checksum

```rust
pub fn checksum(&self) -> String
```

SHA-256 hex digest of length-prefixed `up` (and `down` when present).

#### HostMigrationStep::reversible

```rust
pub fn reversible(&self) -> bool
```

True when [`Self::down`](#hostmigrationstep) is present so CLI rollback can apply this step.

#### HostMigrationStep::up_sql

```rust
pub fn up_sql(&self) -> String
```

Concatenated up SQL (tests / derived views). Boundaries are the op list.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### MigrationOp

```rust
pub enum MigrationOp {
    Schema(&'static str),
    Data(&'static str),
}
```

One admitted BookclerkSQL statement in a host migration apply unit.

**Variants**

- `Schema`: Schema mutation (`CREATE` / `DROP` / `ALTER` / index).
- `Data`: Data backfill (`INSERT` / `UPDATE` / `DELETE`).

#### MigrationOp::sql

```rust
pub const fn sql(self) -> &'static str
```

Canonical BookclerkSQL for this op.

#### MigrationOp::is_schema

```rust
pub const fn is_schema(self) -> bool
```

True when this op is admitted schema DDL.

#### MigrationOp::is_data

```rust
pub const fn is_data(self) -> bool
```

True when this op is admitted DML / backfill.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### latest_schema_sqlite

```rust
pub fn latest_schema_sqlite() -> &'static str
```

Final SQLite DDL for a fresh Bookclerk library database.

SeaORM entities in [`crate::entities`](entities/README.md) mirror these columns exactly. All
integer columns map to `i64`, reals to `f64`, blobs to `Vec<u8>`, and text
(including RFC 3339 timestamps) to `String`.

### unreleased_sql

```rust
pub fn unreleased_sql() -> &'static str
```

Live development DDL derived from [`unreleased_ops`](#unreleased_ops) (joined with `;\n`).

Apply, checksum, and backup use the op list. This script is diagnostics,
export, and `execute_batch` tests only.

### min_supported_schema_version

```rust
pub fn min_supported_schema_version() -> Option<i64>
```

Oldest frozen schema version this binary can run.

Derived from [`host_migration_plan`]: `None` while the plan is empty
(no frozen schema versions exist). Once frozen steps exist this is the
first retained step, not a separately synchronized constant.

### min_supported_schema_version_in

```rust
pub fn min_supported_schema_version_in(plan: &[HostMigrationStep]) -> Option<i64>
```

Oldest frozen version in `plan` (`None` when `plan` is empty).

### migration_ops_checksum

```rust
pub fn migration_ops_checksum(ups: &[MigrationOp], down: Option<&[MigrationOp]>) -> String
```

SHA-256 of length-prefixed migration ops (not a joined script).

### migration_sql_checksum

```rust
pub fn migration_sql_checksum(canonical: &str, down: Option<&str>) -> Result<String>
```

SHA-256 of canonical up statements, plus down statements when reversible.

#### Errors

Returns when `canonical` or `down` is not a BookclerkSQL statement list.
Parser failure is never treated as a single opaque statement.

### pack_migration_sql

```rust
pub fn pack_migration_sql(sql: &str) -> Result<Vec<String>>
```

Packs `sql` with the SQL-v1 lexer. Empty input yields no statements.

#### Errors

Returns when `sql` is not a BookclerkSQL statement list.

### join_op_sql

```rust
pub fn join_op_sql(ops: &[MigrationOp]) -> String
```

Joins already-separated ops with `;\n` for diagnostics/export.

### binding_bootstrap_ops

```rust
pub fn binding_bootstrap_ops() -> &'static [MigrationOp]
```

Host-owned bootstrap ops applied inside every isolated plugin binding.

#### Panics

Panics when a bootstrap op is not one admitted BookclerkSQL statement of
the declared [`MigrationOp`](#migrationop) kind.

### binding_bootstrap_sql

```rust
pub fn binding_bootstrap_sql() -> &'static str
```

Derived diagnostic SQL for [`binding_bootstrap_ops`](#binding_bootstrap_ops).

### binding_bootstrap_statements

```rust
pub fn binding_bootstrap_statements() -> &'static [String]
```

Ordered canonical statements for [`binding_bootstrap_ops`](#binding_bootstrap_ops).

### binding_bootstrap_type_env

```rust
pub fn binding_bootstrap_type_env() -> SqlTypeEnv
```

Type environment implied by [`binding_bootstrap_ops`](#binding_bootstrap_ops) (journal, slots, catalog).

Host-private binding bookkeeping lives here so plugin apply can typecheck
journal DML without using the host library catalog.

### binding_unreleased_checksum

```rust
pub fn binding_unreleased_checksum() -> String
```

SHA-256 of [`binding_bootstrap_ops`](#binding_bootstrap_ops) (length-prefixed statement list).

### current_canonical_schema

```rust
pub fn current_canonical_schema() -> &'static str
```

Frozen ups concatenated with [`unreleased_ops`](#unreleased_ops) (derived diagnostic SQL).

While the production plan is empty this is exactly [`unreleased_sql`](#unreleased_sql). After
a release cut it is frozen step SQL plus whatever is again unreleased — do
not assume it equals [`unreleased_sql`](#unreleased_sql) forever. Test plan overrides must
not feed this `OnceLock` (`production_host_migration_plan` only).

### current_canonical_statements

```rust
pub fn current_canonical_statements() -> &'static [String]
```

Ordered canonical statements for [`current_canonical_schema`](#current_canonical_schema).

### unreleased_ops

```rust
pub fn unreleased_ops() -> &'static [MigrationOp]
```

Live unreleased host schema ops (source of truth).

#### Panics

Panics when an unreleased op is not one admitted BookclerkSQL statement of
the declared [`MigrationOp`](#migrationop) kind.

### unreleased_statements

```rust
pub fn unreleased_statements() -> &'static [String]
```

Ordered statements in [`unreleased_ops`](#unreleased_ops).

### unreleased_checksum

```rust
pub fn unreleased_checksum() -> String
```

SHA-256 of [`unreleased_ops`](#unreleased_ops) (empty string when empty).

### unreleased_state_marker_sql

```rust
pub fn unreleased_state_marker_sql(checksum: &str, base_version: i64) -> String
```

`INSERT` for an unreleased `bookclerk_schema_migrations` row in the Bookclerk namespace.

### prove_migration_ops

```rust
pub fn prove_migration_ops(ops: &[MigrationOp]) -> Result<()>
```

Proves each op is exactly one BookclerkSQL statement of the declared kind.

Schema ops must be admitted DDL (`CREATE` / `ALTER` / `DROP`). Data ops must
be admitted DML. Both go through the SQL-v1 typechecker; Schema ops also
update `env` so later Data/index ops see prior `CREATE TABLE`.

#### Errors

Returns when packing, kind, or typechecking fails.

### require_single_migration_statement

```rust
pub fn require_single_migration_statement(sql: &str) -> Result<String>
```

Packs `sql` and requires exactly one statement.

#### Errors

Returns when packing fails or `sql` is not a single statement.

### current_canonical_table_names

```rust
pub fn current_canonical_table_names() -> Vec<String>
```

Host table names declared by [`current_canonical_schema`](#current_canonical_schema), plus
`bookclerk_schema_migrations`.

### host_sql_type_env

```rust
pub fn host_sql_type_env() -> SqlTypeEnv
```

Column types implied by [`current_canonical_schema`](#current_canonical_schema), plus the
`bookclerk_schema_migrations` ledger created before any plan step.

### host_sql_type_env_ref

```rust
pub fn host_sql_type_env_ref() -> &'static SqlTypeEnv
```

[`host_sql_type_env`](#host_sql_type_env) without the copy: the environment parsed once per
process.

### host_stamp_catalog

```rust
pub fn host_stamp_catalog() -> &'static StampCatalog
```

[`host_sql_type_env`](#host_sql_type_env) merged with the host bookkeeping tables, prepared
once per process so stamping a host request does not copy the schema.

### host_migration_plan

```rust
pub fn host_migration_plan() -> Vec<HostMigrationStep>
```

Frozen host migration steps. Empty until a release cut copies
[`unreleased_ops`](#unreleased_ops) into version 1.

## Constants

### SCHEMA_VERSION

```rust
pub const SCHEMA_VERSION: i64 = 0;
```

Highest **frozen** schema version this binary knows (`0` while the plan is empty).

This is not a discriminator for uninitialized vs unreleased. Use
`crate::SchemaState`.

### SCHEMA_MIGRATIONS_DDL

```rust
pub const SCHEMA_MIGRATIONS_DDL: &str = "CREATE TABLE IF NOT EXISTS bookclerk_schema_migrations (
        namespace TEXT NOT NULL,
        version INTEGER NOT NULL,
        state TEXT NOT NULL,
        checksum TEXT NOT NULL,
        app_version TEXT NOT NULL,
        applied_at TEXT NOT NULL,
        PRIMARY KEY (namespace, state, version)
    )";
```

Host bookkeeping table created before applying plan versions.

`namespace` separates Bookclerk-owned ledger rows (`bookclerk`) from any
leftover rows. Plugin-owned history uses the separate `bookclerk_plugin_migrations`
journal, not this table.

### LIBRARY_LEASES_DDL

```rust
pub const LIBRARY_LEASES_DDL: &str = r"CREATE TABLE IF NOT EXISTS library_leases (
        name TEXT PRIMARY KEY NOT NULL,
        holder TEXT NOT NULL,
        token INTEGER NOT NULL,
        expires_at_ms INTEGER NOT NULL,
        renewed_at TEXT NOT NULL
    )";
```

`library_leases`: named singleton leases (scheduler, maintenance duties,
schema migration).

Part of the unreleased pack, and also created on its own before a
schema migration, because the migration lease must exist before the pack
that defines it is applied. Both paths run the same `IF NOT EXISTS`
statement, so whichever runs second is a no-op.

### BINDING_SCHEMA_VERSION

```rust
pub const BINDING_SCHEMA_VERSION: i64 = 0;
```

Highest frozen binding-bootstrap version (`0` until a binding freeze).
