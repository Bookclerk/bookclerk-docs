# bookclerk_plugin_sdk.plugin_migration

Resource bounds for plugin-owned `databaseMigrations` registration.

Semantic BookclerkSQL proof stays on the host. This module only rejects
pathological list / SQL sizes before JSON encoding.

| Name | Kind | Summary |
| --- | --- | --- |
| [`require_plugin_migration_apply_fits`](#require_plugin_migration_apply_fits) | function | Reject a migration whose apply batch does not fit `max_statements`. |
| [`require_plugin_migration_registration`](#require_plugin_migration_registration) | function | Reject a registration that exceeds ABI resource limits. |
| [`HOST_MIN_STATEMENTS`](#host_min_statements) | constant | The `maxStatements` every adapter advertises at least (the host minimum). |
| [`PLUGIN_MIGRATION_APPLY_OVERHEAD`](#plugin_migration_apply_overhead) | constant | Statements the host adds around a migration's operations when it applies it. |

## Functions

### require_plugin_migration_apply_fits

```python
def require_plugin_migration_apply_fits(
    migrations: Any,
    max_statements: int=HOST_MIN_STATEMENTS,
) -> list[Any]
```

Reject a migration whose apply batch does not fit `max_statements`.

The host applies each pending migration as one atomic batch of its
operations plus [`PLUGIN_MIGRATION_APPLY_OVERHEAD`](#plugin_migration_apply_overhead) statements and
refuses one that does not fit, so a migration may have at most
`max_statements - 3` operations. Checked against the host minimum by
default, which every adapter accepts.

**Args**

- `migrations`: Ordered `databaseMigrations` list.
- `max_statements`: The adapter's advertised `maxStatements` (`0` sets no cap).

**Returns**

The same list when every migration fits, or `[]` when `migrations`
is not a list.

**Raises**

- `PluginError`: With `code="limit_exceeded"` for `maxStatements`, naming the migration to split.

### require_plugin_migration_registration

```python
def require_plugin_migration_registration(migrations: Any) -> list[Any]
```

Reject a registration that exceeds ABI resource limits.

**Args**

- `migrations`: Ordered `databaseMigrations` list.

**Returns**

The same list when within limits, or `[]` when `migrations` is not a list.

**Raises**

- `PluginError`: With `code="payload_too_large"` when a limit is exceeded.

## Constants

### HOST_MIN_STATEMENTS

```python
HOST_MIN_STATEMENTS = 100
```

The `maxStatements` every adapter advertises at least (the host minimum).

### PLUGIN_MIGRATION_APPLY_OVERHEAD

```python
PLUGIN_MIGRATION_APPLY_OVERHEAD = 3
```

Statements the host adds around a migration's operations when it applies it.

Two serialization-slot statements before them and the journal insert after.
