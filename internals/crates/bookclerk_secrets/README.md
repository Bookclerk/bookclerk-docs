# bookclerk_secrets

Bookclerk's keys and sealing, without the database.

This crate holds the code that reads, writes and uses the library's
data-encryption key (DEK) and seals secrets with it, for every caller
that has no store open: the CLI, the node client, integrations and the
library itself.

- [`master_key`]: `master.key` (`BCK1` to `BCK4`), the process DEK,
  password wrapping, recovery copies and the key-store moves. The OS
  keychain and `systemd-creds` backends it calls are in
  `bookclerk-keystore`.
- [`key_purpose`]: the key each use derives from the DEK, so sealing,
  claim sessions and unsubscribe links never share one.
- [`local_access`]: who counts as being on this computer, and who may
  take a recovery copy of the DEK.
- [`master_key_recovery`]: the recorded answer about a recovery copy.
- [`sealed_for`]: the one place a sealed value belongs, authenticated
  with it so a copy elsewhere does not open.
- [`secrets`]: the `sealed-v2` format, sealing and unsealing, and the
  process-wide unseal cache. The
  `encrypted_secrets` table itself is read and written by
  `bookclerk_library::secrets`, which re-exports this module.
- [`database_credential`]: the database plugin's own credential, sealed
  and kept where the master key is.
- [`password`](password.md), [`recovery_code`](recovery_code.md), [`token_hash`]: Argon2id password
  hashes, recovery codes and DEK-keyed token hashes.

What belongs here: key and sealing code that needs no database. What may
be used: `bookclerk-config` and `bookclerk-keystore`, never the store,
SeaORM or the plugin ABI. `bookclerk-library` re-exports every module
under its old path, so `bookclerk_library::master_key::*` and the rest
still resolve.

This is security surface (see `AGENTS.md`): redaction registration,
zeroizing and the on-disk formats are covered by the tests beside each
module and must not change shape when code moves.

## Re-exports

- [`error::KeyError`](error.md#keyerror)
- [`error::Result`](error.md#result)
- [`key_purpose::KeyPurpose`](key_purpose.md#keypurpose)
- [`master_key::export_master_key`](master_key.md#export_master_key)
- [`master_key::require_master_key`](master_key.md#require_master_key)
- [`master_key::MasterKey`](master_key.md#masterkey)

## Modules

- [`database_credential`](database_credential.md): The database plugin's own credential, sealed with the DEK and kept where the master key is.
- [`error`](error.md): The error type of the key and sealing code.
- [`key_purpose`](key_purpose.md): One key per use of the library key.
- [`local_access`](local_access.md): Who counts as being on this computer, and who may take a recovery copy.
- [`local_identity`](local_identity.md): How a local program knows it is talking to this library's daemon.
- [`master_key`](master_key.md): Data-encryption key (DEK) for `encrypted_secrets`.
- [`master_key_recovery`](master_key_recovery.md): What an install's operator did about a recovery copy of its key.
- [`password`](password.md): Argon2id password hashing for first-party local login.
- [`recovery_code`](recovery_code.md): Single-use second-factor recovery codes (`docs/adr/notifications.md` decision 8).
- [`sealed_for`](sealed_for.md): What a sealed value belongs to, authenticated with its ciphertext.
- [`secrets`](secrets/README.md): Encrypted secrets store — DB-backed credential storage.
- [`token_hash`](token_hash.md): Hashing for claim tickets and session cookies (store hashes only).
