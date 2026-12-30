# bookclerk_plugin_database_sqlite::library

Libraries for tests, opened from a copy of a finished schema.

Applying the host schema to an empty database takes most of a short
database test, and nearly every test needs one. The first test of a test
binary to ask applies the schema once and keeps the result in a file (the
template); every later one, in this process or another, starts from a
copy. Opening still runs `apply_host_schema`, which finds the schema
current.

Once the schema is in place, [`open_memory`](#open_memory) and [`open_library`](#open_library)
type-check every plain statement against it the way the plugin host's
proxy does ([`check_host_statement`](../bookclerk_library_schema/test_support/README.md#check_host_statement)): SQL that SQLite runs and the SQL
contract leaves out is refused here too. A test's own engine-specific SQL
goes through
[`with_uncapped_reads`](../bookclerk_db_exec/begin_gate.md#with_uncapped_reads);
a test of the adapter itself opens [`open_memory_unchecked`](#open_memory_unchecked) or
[`open_library_unchecked`](#open_library_unchecked).

The template belongs to one build of one executable: its name covers the
executable's path, size and modification time. A change to the schema or to
the code that applies it rebuilds the executable, so a stale template is
never read. Tests of the schema and its migrations do not come through
here; they apply it to an empty database.

| Item | Kind | Summary |
| --- | --- | --- |
| [`open_memory`](#open_memory) | function | Opens an in-memory library with the host schema applied, which holds plain statements to the SQL contract. |
| [`open_memory_unchecked`](#open_memory_unchecked) | function | `open_memory` without the statement check, for tests of the adapter side, which runs SQL already lowered for SQLite. |
| [`open_library`](#open_library) | function | Opens the library at `path` with the host schema applied, creating it when no file is there. Plain statements are held to the SQL contract. |
| [`open_library_unchecked`](#open_library_unchecked) | function | `open_library` without the statement check, for tests of the adapter side, which runs SQL already lowered for SQLite. |
| [`create_library`](#create_library) | function | Creates the library file at `path` with the host schema applied, for a test that opens the file itself. An existing file is left as it is. |
| [`memory_connection`](#memory_connection) | function | An in-memory connection holding the finished host schema, for a test that wraps the connection itself. |

## Functions

### open_memory

```rust
pub async fn open_memory() -> Result<DatabaseConnection>
```

Opens an in-memory library with the host schema applied, which holds
plain statements to the SQL contract.

#### Errors

Returns `LibraryError` when the database cannot be opened or the schema
fails.

### open_memory_unchecked

```rust
pub async fn open_memory_unchecked() -> Result<DatabaseConnection>
```

[`open_memory`](#open_memory) without the statement check, for tests of the adapter
side, which runs SQL already lowered for SQLite.

#### Errors

Returns `LibraryError` when the database cannot be opened or the schema
fails.

### open_library

```rust
pub async fn open_library(path: &Path) -> Result<DatabaseConnection>
```

Opens the library at `path` with the host schema applied, creating it
when no file is there. Plain statements are held to the SQL contract.

An existing database is opened as it is and brought up to the schema.

#### Errors

Returns `LibraryError` when the database cannot be created or opened, or
the schema fails.

### open_library_unchecked

```rust
pub async fn open_library_unchecked(path: &Path) -> Result<DatabaseConnection>
```

[`open_library`](#open_library) without the statement check, for tests of the adapter
side, which runs SQL already lowered for SQLite.

#### Errors

Returns `LibraryError` when the database cannot be created or opened, or
the schema fails.

### create_library

```rust
pub async fn create_library(path: &Path) -> Result<()>
```

Creates the library file at `path` with the host schema applied, for a
test that opens the file itself. An existing file is left as it is.

#### Errors

Returns `LibraryError` when the file cannot be written.

### memory_connection

```rust
pub async fn memory_connection() -> Result<Connection>
```

An in-memory connection holding the finished host schema, for a test that
wraps the connection itself.

#### Errors

Returns `LibraryError` when the template cannot be built or read.
