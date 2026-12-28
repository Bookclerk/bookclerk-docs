# bookclerk_secrets::secrets

Encrypted secrets store — DB-backed credential storage.

This module holds the sealing half: the formats, sealing and unsealing,
and the process-wide unseal cache. The `encrypted_secrets` table reads and
writes live in `bookclerk_library::secrets`, which re-exports this module.

## Overview

Secrets are kept in the `encrypted_secrets` table (M10 migration). Each row
stores opaque `ciphertext` with column-level metadata describing which KDF
and cipher were used, so every secret carries its own self-contained
decryption recipe.

### Algorithms

There is one format, `sealed-v2`: XChaCha20-Poly1305 with a key derived
from the process DEK (`master.key`), no per-row Argon2 and no plaintext
writes ever. The row's identity columns are authenticated with the
ciphertext ([`SealedFor::SecretRow`](../sealed_for.md#sealedfor)), so a value copied onto another row
does not open. Every other format is refused, including the `sealed-v1` and
`json-encrypted` of earlier builds, which bound nothing: reading them
would leave the copy open to anyone who can write the format column.

### Unseal cache

[`unseal_secret`](#unseal_secret) keeps a process-wide plaintext cache (identity +
ciphertext fingerprint). Content-source plugins should just call
load/unseal normally — repeated acquire/scan loads stay cheap without
per-plugin caches. Upsert/delete invalidate the matching entries.

### Bootstrap secrets (NOT stored here)

`BOOKCLERK_AUTH_PASSWORD` and `BOOKCLERK_DATABASE_POSTGRES_URL` are
**env-only bootstrap** credentials. They are needed to open the DB or bootstrap the master key and
cannot be stored here. `config.toml` also stays on disk.

`BOOKCLERK_OPERATOR_TOKEN` is an optional **env override** for the durable
operator token row (`kind = operator_token`); see `bookclerk_library::operator_token`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`EncryptedSecretRecord`](#encryptedsecretrecord) | struct | A row from the `encrypted_secrets` table. |
| [`clear_unseal_cache`](#clear_unseal_cache) | function | Drop every cached plaintext unseal. |
| [`build_sealed_record`](#build_sealed_record) | function | Builds a row sealed with the process DEK for the identity given here. |
| [`unseal_secret`](#unseal_secret) | function | Unseals a `sealed-v2` record with the process DEK. |
| [`unseal_secret_with`](#unseal_secret_with) | function | Unseals a record with an explicit DEK, bypassing the cache. |
| [`bytes_to_b64_string`](#bytes_to_b64_string) | function | Encode arbitrary bytes as a `b64:`-prefixed string. |
| [`b64_string_to_bytes`](#b64_string_to_bytes) | function | Decode a `b64:`-prefixed string to bytes. Returns `None` if not prefixed. |
| [`FORMAT_SEALED_V2`](#format_sealed_v2) | constant | The one format tag: DEK-sealed XChaCha20-Poly1305, bound to its row. |
| [`KDF_M_COST`](#kdf_m_cost) | constant | Argon2id memory cost in KiB (64 MiB — OWASP minimum). |
| [`KDF_T_COST`](#kdf_t_cost) | constant | Argon2id time cost (iterations). |
| [`KDF_P_COST`](#kdf_p_cost) | constant | Argon2id parallelism factor. |
| [`KDF_ALGORITHM`](#kdf_algorithm) | constant | KDF algorithm identifier. |
| [`CIPHER_ALGORITHM`](#cipher_algorithm) | constant | Cipher algorithm identifier stored alongside ciphertext rows. |

## Modules

- [`secret_kind`](secret_kind.md): Well-known `kind` values for the `encrypted_secrets` table.
- [`secret_account_type`](secret_account_type.md): Ownership namespace for `encrypted_secrets.account_type`.

## Structs

### EncryptedSecretRecord

```rust
pub struct EncryptedSecretRecord {
    pub id: Option<i64>,
    pub kind: String,
    pub provider: Option<String>,
    pub account_type: String,
    pub account_id: Option<String>,
    pub name: String,
    pub format: String,
    pub ciphertext: Vec<u8>,
    pub kdf_algorithm: Option<String>,
    pub kdf_salt: Option<Vec<u8>>,
    pub kdf_m_cost: Option<u32>,
    pub kdf_t_cost: Option<u32>,
    pub kdf_p_cost: Option<u32>,
    pub cipher_algorithm: Option<String>,
    pub cipher_nonce: Option<Vec<u8>>,
    pub created_at: String,
    pub updated_at: String,
}
```

A row from the `encrypted_secrets` table.

**Fields**

- `id`: Surrogate primary key assigned by the database.
- `kind`: Secret kind discriminator (`source_auth`, `s3`, …).
- `provider`: Source / service name (`"audible"`, `"libro"`, `"s3"`, …) or `None`.
- `account_type`: Ownership namespace — see [`secret_account_type`](secret_account_type.md) constants.
- `account_id`: Per-provider account identifier (file stem, email, …) or `None`.
- `name`: Human-readable label / file-stem equivalent (e.g. `"alice.audible"`).
- `format`: Payload format; only [`FORMAT_SEALED_V2`](#format_sealed_v2) can be unsealed.
- `ciphertext`: Encrypted payload bytes for this secret.
- `kdf_algorithm`: KDF algorithm id; unused, since no format derives a key per row.
- `kdf_salt`: KDF salt; unused, as [`Self::kdf_algorithm`](#encryptedsecretrecord).
- `kdf_m_cost`: KDF memory cost in KiB; unused, as [`Self::kdf_algorithm`](#encryptedsecretrecord).
- `kdf_t_cost`: KDF iterations; unused, as [`Self::kdf_algorithm`](#encryptedsecretrecord).
- `kdf_p_cost`: KDF parallel lanes; unused, as [`Self::kdf_algorithm`](#encryptedsecretrecord).
- `cipher_algorithm`: Cipher algorithm identifier (e.g. `"xchacha20poly1305"`) or `None`.
- `cipher_nonce`: AEAD nonce bytes used with `ciphertext`.
- `created_at`: RFC 3339 timestamp when the row was inserted.
- `updated_at`: RFC 3339 timestamp when the row was last modified.

#### EncryptedSecretRecord::sealed_for

```rust
pub fn sealed_for(&self) -> SealedFor<'_>
```

The place this row's value belongs, from its identity columns.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

## Functions

### clear_unseal_cache

```rust
pub fn clear_unseal_cache()
```

Drop every cached plaintext unseal.

Call when the process DEK identity changes. Password wrap of the same DEK
(`BCK1` → `BCK2`) does not require this — ciphertext and plaintext stay valid.

### build_sealed_record

```rust
pub fn build_sealed_record(
    plaintext: &[u8],
    kind: &str,
    provider: &str,
    account_type: &str,
    account_id: &str,
    name: &str,
) -> Result<EncryptedSecretRecord>
```

Builds a row sealed with the process DEK for the identity given here.

Store the row under exactly this identity: the value does not open under
another one. The plaintext is registered for log redaction under it too.

#### Errors

Returns an error when no master key is configured or sealing fails.

### unseal_secret

```rust
pub fn unseal_secret(record: &EncryptedSecretRecord) -> Result<Vec<u8>>
```

Unseals a `sealed-v2` record with the process DEK.

The record's identity columns are authenticated: a value copied from
another row does not open. Any other format is refused.

Successful unseals are cached process-wide (keyed by secret identity +
ciphertext fingerprint) so repeated loads during acquire/scan do not
re-decrypt. Callers — including content-source plugins — need not cache.
The plaintext is registered for log redaction before it is returned.

#### Errors

Returns an error when no master key is configured, or as
[`unseal_secret_with`](#unseal_secret_with).

### unseal_secret_with

```rust
pub fn unseal_secret_with(
    record: &EncryptedSecretRecord,
    dek: &MasterKey,
) -> Result<Vec<u8>>
```

Unseals a record with an explicit DEK, bypassing the cache.

#### Arguments

* `record` - The row as the database returned it.
* `dek` - The key to try, such as one not yet configured for the process.

#### Errors

Returns an error when the record is not `sealed-v2`, has no nonce, or
does not open with `dek` under its own identity.

### bytes_to_b64_string

```rust
pub fn bytes_to_b64_string(bytes: &[u8]) -> String
```

Encode arbitrary bytes as a `b64:`-prefixed string.

### b64_string_to_bytes

```rust
pub fn b64_string_to_bytes(s: &str) -> Option<Vec<u8>>
```

Decode a `b64:`-prefixed string to bytes. Returns `None` if not prefixed.

## Constants

### FORMAT_SEALED_V2

```rust
pub const FORMAT_SEALED_V2: &str = "sealed-v2";
```

The one format tag: DEK-sealed XChaCha20-Poly1305, bound to its row.

### KDF_M_COST

```rust
pub const KDF_M_COST: u32 = 65_536;
```

Argon2id memory cost in KiB (64 MiB — OWASP minimum).

### KDF_T_COST

```rust
pub const KDF_T_COST: u32 = 3;
```

Argon2id time cost (iterations).

### KDF_P_COST

```rust
pub const KDF_P_COST: u32 = 1;
```

Argon2id parallelism factor.

### KDF_ALGORITHM

```rust
pub const KDF_ALGORITHM: &str = "argon2id";
```

KDF algorithm identifier.

### CIPHER_ALGORITHM

```rust
pub const CIPHER_ALGORITHM: &str = "xchacha20poly1305";
```

Cipher algorithm identifier stored alongside ciphertext rows.
