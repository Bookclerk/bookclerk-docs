# bookclerk_plugin_database_sqlite

Platform SQLite library database plugin.

Default `[database]` backend for Bookclerk: opens `library.db` under
`$BOOKCLERK_FILES_DIR` and exposes a SeaORM proxy. The host applies schema
after connect. Tests open a library store through
`bookclerk-db-testkit-store`; guests speak the DB ABI through
`bookclerk-plugin-sdk`.

## Re-exports

- [`library::open_library`](library.md#open_library)
- [`library::open_library_unchecked`](library.md#open_library_unchecked)
- [`library::open_memory`](library.md#open_memory)
- [`library::open_memory_unchecked`](library.md#open_memory_unchecked)
- [`sqlite::checkpoint_open_databases`](sqlite.md#checkpoint_open_databases)
- [`sqlite::drop_unit_files`](sqlite.md#drop_unit_files)
- [`sqlite::open`](sqlite.md#open)
- [`sqlite::open_memory_unmigrated`](sqlite.md#open_memory_unmigrated)

## Modules

- [`library`](library.md): Libraries for tests, opened from a copy of a finished schema.
- [`plugin`](plugin.md): Database factory for the platform SQLite guest.
- [`sqlite`](sqlite.md): Local SQLite engine for the database plugin (rusqlite SeaORM proxy).

## Constants

### ID

```rust
pub const ID: &str = "sqlite";
```

Plugin id advertised in describe and `plugin.toml`.
