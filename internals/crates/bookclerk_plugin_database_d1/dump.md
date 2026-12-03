# bookclerk_plugin_database_d1::dump

Loading a D1 export dump into a local SQLite file.

A D1 export is a SQL script (`PRAGMA defer_foreign_keys`, `CREATE TABLE`,
`INSERT INTO`, `CREATE INDEX`, and the `sqlite_sequence` rows). The guest
did not write it, so it runs only under an authorizer that admits those
actions on the `main` schema and refuses everything else: no `ATTACH`,
triggers, views, virtual tables, drops, schema changes, other pragmas or
functions beyond the ones a dump uses to spell text. SQLite itself parses
the script, so what the authorizer sees is exactly what would run.

This module is sans-IO over an open [`rusqlite::Connection`]: the guest,
the unit tests and the `d1_export_dump` fuzz target all call
[`load_dump`](#load_dump).

| Item | Kind | Summary |
| --- | --- | --- |
| [`DumpError`](#dumperror) | enum | Why a dump was refused. |
| [`load_dump`](#load_dump) | function | Runs a D1 export script against `conn` under the dump authorizer. |

## Enums

### DumpError

```rust
pub enum DumpError {
    Refused(String),
    Sql(String),
}
```

Why a dump was refused.

**Variants**

- `Refused`: The script asked for an action the loader does not admit; the string
  names it.
- `Sql`: SQLite could not run the script (syntax, constraint or I/O error).

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### load_dump

```rust
pub fn load_dump(conn: &mut Connection, script: &str) -> Result<(), DumpError>
```

Runs a D1 export script against `conn` under the dump authorizer.

`conn` should be a new, empty database file that the caller deletes when
loading fails: statements before a refused or failing one stay applied.

#### Arguments

* `conn` - the local SQLite file the dump is loaded into.
* `script` - the export's SQL text.

#### Errors

[`DumpError::Refused`](#dumperror) when the script asks for an action a D1 export
does not take, [`DumpError::Sql`](#dumperror) when SQLite cannot run it or it ends
with a transaction still open (closing the file would roll that back,
leaving a view without the rows the script wrote).
