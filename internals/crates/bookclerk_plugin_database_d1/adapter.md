# bookclerk_plugin_database_d1::adapter

The `AdapterDatabaseSession` the D1 guest serves.

It lives in the library, not the guest binary, so tests can run the
shared adapter conformance suite (`bookclerk-db-testkit`) against the
session the guest ships, on a mocked D1 HTTP API.

## Structs

### D1Session

```rust
pub struct D1Session {
    /* private fields */
}
```

D1 adapter session: typed atomic batches over the D1 HTTP API. D1 has no
interactive transactions, so `begin` answers `unsupported`; a backup reads
a local copy of a D1 export (see [`crate::export`](export.md)) and a restore writes a
new D1 database the host then rebinds to (see [`crate::units`](units.md)).

#### D1Session::new

```rust
pub fn new(dedicated: Option<D1Proxy>) -> Self
```

A session on `dedicated`, or on the shared library proxy when `None`.

#### D1Session::for_binding

```rust
pub fn for_binding(dedicated: D1Proxy, binding_name: impl Into<String>) -> Self
```

A session on a binding's dedicated proxy and database name.

Implements: `AdapterDatabaseSession`
