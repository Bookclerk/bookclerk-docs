# bookclerk_library::test_support::postgres

Two-pool PostgreSQL stores for tests that race two connections, on the
disposable server `BOOKCLERK_TEST_POSTGRES_URL` names.

| Item | Kind | Summary |
| --- | --- | --- |
| [`postgres_tests_enabled`](#postgres_tests_enabled) | function | True when Postgres tests should run (`BOOKCLERK_TEST_POSTGRES_URL` set). |
| [`postgres_stores`](#postgres_stores) | function | Two independent pools on a fresh database of the test server, schema applied, leftover SQL lowered in process. |

## Functions

### postgres_tests_enabled

```rust
pub fn postgres_tests_enabled() -> bool
```

True when Postgres tests should run (`BOOKCLERK_TEST_POSTGRES_URL` set).

#### Panics

When `BOOKCLERK_REQUIRE_POSTGRES_TESTS=1` and no URL is set, so CI cannot
skip them.

### postgres_stores

```rust
pub async fn postgres_stores() -> (LibraryStore, LibraryStore)
```

Two independent pools on a fresh database of the test server, schema
applied, leftover SQL lowered in process.

#### Panics

When the server cannot be reached or the database cannot be created.
