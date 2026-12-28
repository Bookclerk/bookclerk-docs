# bookclerk_library::secrets

Encrypted secrets store: the `encrypted_secrets` table half.

The sealing half (formats, sealing and unsealing, the process-wide unseal
cache) lives in `bookclerk_secrets::secrets` and is re-exported here, so
`bookclerk_library::secrets::*` names both halves as before. This module
keeps the reads and writes of the `encrypted_secrets` table, which need
the database; every write invalidates the matching unseal cache entry.

| Item | Kind | Summary |
| --- | --- | --- |
| [`SecretStore`](#secretstore) | struct | Thin wrapper around a `DatabaseConnection` for `encrypted_secrets` CRUD. |
| [`upsert_secret`](#upsert_secret) | function | Insert or replace a secret in the DB using a single ON CONFLICT statement. |
| [`upsert_secret_on`](#upsert_secret_on) | function | Insert or replace a secret using an open connection or transaction. |
| [`insert_secret_if_absent`](#insert_secret_if_absent) | function | Stores a secret unless its row already exists, which is left as it is. |
| [`get_secret`](#get_secret) | function | Fetch a single secret by its composite key. Returns `None` if not found. |
| [`list_secrets`](#list_secrets) | function | List all secrets of a given `kind`. |
| [`delete_secrets_for_account`](#delete_secrets_for_account) | function | Delete integration-account secrets for `account_id` under `provider` (the owning plugin key). |
| [`delete_secrets_for_instance`](#delete_secrets_for_instance) | function | Deletes every secret sealed for one plugin instance: those an operator typed and those the library made. |
| [`delete_secret`](#delete_secret) | function | Delete a secret by its composite key. No-op if it does not exist. |
| [`delete_secret_on`](#delete_secret_on) | function | Delete a secret by composite key on an open connection or transaction. |
| [`model_to_record`](#model_to_record) | function | Maps a SeaORM row onto `EncryptedSecretRecord` (ciphertext stays sealed). |

## Re-exports

- [`bookclerk_secrets::secrets::*`](../bookclerk_secrets/secrets/README.md)

## Structs

### SecretStore

```rust
pub struct SecretStore<'a> {
    /* private fields */
}
```

Thin wrapper around a [`DatabaseConnection`](https://docs.rs/sea_orm/latest/sea_orm/database/db_connection/struct.DatabaseConnection.html) for `encrypted_secrets` CRUD.

Construct with [`SecretStore::new`](#secretstorenew) or call the standalone `async fn`
helpers directly. All methods are `async`.

#### SecretStore::new

```rust
pub fn new(db: &'a DatabaseConnection) -> Self
```

Constructs a store handle over an existing database connection.

##### Arguments

* `db` - SeaORM connection owned by the caller for the lifetime of this handle.

##### Returns

A [`SecretStore`](#secretstore) that delegates to the standalone CRUD helpers.

#### SecretStore::upsert

```rust
pub async fn upsert(&self, record: &EncryptedSecretRecord) -> Result<()>
```

Inserts or replaces a sealed secret row.

##### Arguments

* `record` - Fully populated sealed secret identity and ciphertext.

##### Errors

Returns `LibraryError` when the database write fails.

#### SecretStore::get

```rust
pub async fn get(
    &self,
    kind: &str,
    provider: Option<&str>,
    account_type: &str,
    account_id: Option<&str>,
    name: &str,
) -> Result<Option<EncryptedSecretRecord>>
```

Loads one sealed secret by identity columns, if present.

##### Arguments

* `kind` - Secret kind (`source_auth`, `s3`, …).
* `provider` - Optional provider / plugin id filter.
* `account_type` - `integration` or `operator`.
* `account_id` - Optional account id filter.
* `name` - Logical secret name within that identity.

##### Returns

`Ok(Some(record))` when found, `Ok(None)` otherwise.

##### Errors

Returns `LibraryError` when the database read fails.

#### SecretStore::list

```rust
pub async fn list(&self, kind: &str) -> Result<Vec<EncryptedSecretRecord>>
```

Lists sealed secrets with the given `kind`.

##### Arguments

* `kind` - Secret kind to filter on.

##### Returns

All matching sealed rows (ciphertext included).

##### Errors

Returns `LibraryError` when the database read fails.

#### SecretStore::delete

```rust
pub async fn delete(
    &self,
    kind: &str,
    provider: Option<&str>,
    account_type: &str,
    account_id: Option<&str>,
    name: &str,
) -> Result<()>
```

Deletes one sealed secret by identity columns.

##### Arguments

* `kind` - Secret kind (`source_auth`, `s3`, …).
* `provider` - Optional provider / plugin id filter.
* `account_type` - `integration` or `operator`.
* `account_id` - Optional account id filter.
* `name` - Logical secret name within that identity.

##### Errors

Returns `LibraryError` when the database delete fails.

## Functions

### upsert_secret

```rust
pub async fn upsert_secret(
    db: &DatabaseConnection,
    record: &EncryptedSecretRecord,
) -> Result<()>
```

Insert or replace a secret in the DB using a single ON CONFLICT statement.

provider and account_id should always be `Some` for new writes.

#### Errors

Returns an error when the operation fails.

### upsert_secret_on

```rust
pub async fn upsert_secret_on<C: ConnectionTrait>(
    db: &C,
    record: &EncryptedSecretRecord,
) -> Result<()>
```

Insert or replace a secret using an open connection or transaction.

#### Errors

Returns an error when the operation fails.

### insert_secret_if_absent

```rust
pub async fn insert_secret_if_absent(
    db: &DatabaseConnection,
    record: &EncryptedSecretRecord,
) -> Result<()>
```

Stores a secret unless its row already exists, which is left as it is.

For a secret made on first use: read the row back afterwards, since
another node may have stored its own first.

#### Errors

Returns an error when the database write fails.

### get_secret

```rust
pub async fn get_secret(
    db: &DatabaseConnection,
    kind: &str,
    provider: Option<&str>,
    account_type: &str,
    account_id: Option<&str>,
    name: &str,
) -> Result<Option<EncryptedSecretRecord>>
```

Fetch a single secret by its composite key. Returns `None` if not found.

#### Errors

Returns an error when the operation fails.

### list_secrets

```rust
pub async fn list_secrets(
    db: &DatabaseConnection,
    kind: &str,
) -> Result<Vec<EncryptedSecretRecord>>
```

List all secrets of a given `kind`.

#### Errors

Returns an error when the operation fails.

### delete_secrets_for_account

```rust
pub async fn delete_secrets_for_account(
    db: &DatabaseConnection,
    provider: &str,
    account_id: &str,
) -> Result<()>
```

Delete integration-account secrets for `account_id` under `provider`
(the owning plugin key).

Operator-typed secrets (e.g. S3 destination credentials) are never
matched — they have `account_type = "operator"` and survive account
revocation.

#### Errors

Returns an error when the operation fails.

### delete_secrets_for_instance

```rust
pub async fn delete_secrets_for_instance(
    db: &DatabaseConnection,
    instance_id: &str,
) -> Result<()>
```

Deletes every secret sealed for one plugin instance: those an operator
typed and those the library made.

#### Arguments

* `db` - The library database.
* `instance_id` - The plugin instance's id.

#### Errors

Returns an error when the delete fails.

### delete_secret

```rust
pub async fn delete_secret(
    db: &DatabaseConnection,
    kind: &str,
    provider: Option<&str>,
    account_type: &str,
    account_id: Option<&str>,
    name: &str,
) -> Result<()>
```

Delete a secret by its composite key. No-op if it does not exist.

#### Errors

Returns an error when the operation fails.

### delete_secret_on

```rust
pub async fn delete_secret_on<C: ConnectionTrait>(
    db: &C,
    kind: &str,
    provider: Option<&str>,
    account_type: &str,
    account_id: Option<&str>,
    name: &str,
) -> Result<()>
```

Delete a secret by composite key on an open connection or transaction.

Log redaction keeps the value: the transaction may still roll back and
leave the row in place.

#### Errors

Returns an error when the operation fails.

### model_to_record

```rust
pub fn model_to_record(model: Model) -> EncryptedSecretRecord
```

Maps a SeaORM row onto [`EncryptedSecretRecord`](../bookclerk_secrets/secrets/README.md#encryptedsecretrecord) (ciphertext stays sealed).
