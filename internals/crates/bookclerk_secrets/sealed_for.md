# bookclerk_secrets::sealed_for

What a sealed value belongs to, authenticated with its ciphertext.

The library database is trusted less than `master.key`: with PostgreSQL
it is on another machine, and a jailed plugin drives it. Encryption alone
stops whoever can write it from reading a secret, but not from copying a
sealed value onto another row and letting the host open it there, for
example a store sign-in onto a plugin's own secret. [`SealedFor`](#sealedfor) names
the one place a value belongs, and
[`seal_with_dek`](master_key.md#seal_with_dek) passes it to the
cipher as associated data, so the copy does not open.

It does not date a value: an older ciphertext put back on its own row
still opens there.

## Enums

### SealedFor

```rust
pub enum SealedFor<'a> {
    SecretRow { kind: &'a str, provider: Option<&'a str>, account_type: &'a str, account_id: Option<&'a str>, name: &'a str },
    WebhookToken { instance_id: &'a str, name: &'a str },
    NotifyAddress { destination_id: &'a str, plugin_instance_id: &'a str, user_id: i64 },
    DatabaseCredential,
}
```

The one place a sealed value belongs. A value opens only when it is
unsealed for exactly what it was sealed for.

**Variants**

- `SecretRow`: A row of the `encrypted_secrets` table, by its unique key.
  - `kind`: Secret kind (`source_auth`, `operator_token`, …).
  - `provider`: Provider or plugin key; `None` for a NULL column.
  - `account_type`: Ownership namespace (`integration`, `operator`, …).
  - `account_id`: Account, user or instance id; `None` for a NULL column.
  - `name`: Name within that identity.
- `WebhookToken`: The URL token of one plugin webhook (`plugin_webhooks`).
  - `instance_id`: The plugin instance the webhook belongs to.
  - `name`: The webhook's name in the manifest.
- `NotifyAddress`: A patron's own notification address (`notify_destinations`).
  - `destination_id`: The destination row the address belongs to.
  - `plugin_instance_id`: The notifier instance the address was given for, so a changed
    row cannot hand it to another plugin.
  - `user_id`: The patron who owns the address (`users.id`).
- `DatabaseCredential`: The database plugin's own credential (`database.credential`). The
  sealed payload names the plugin.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`
