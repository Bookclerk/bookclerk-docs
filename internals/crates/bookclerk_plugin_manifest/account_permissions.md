# bookclerk_plugin_manifest::account_permissions

`[[account_permissions]]`: the outside services a storefront may ask a
store account's owner to allow (`docs/plugins/manifest.md`).

The plugin supplies the wording and the host puts the question: on the
Accounts page, the first time a download needs the service. The host
knows nothing else about what the permission is for.

| Item | Kind | Summary |
| --- | --- | --- |
| [`AccountPermissionManifest`](#accountpermissionmanifest) | struct | One `[[account_permissions]]` row. |
| [`MAX_ACCOUNT_PERMISSIONS`](#max_account_permissions) | constant | Most `[[account_permissions]]` rows one plugin may declare. |
| [`MAX_ACCOUNT_PERMISSION_TITLE_CHARS`](#max_account_permission_title_chars) | constant | Longest `title`, in characters. |
| [`MAX_ACCOUNT_PERMISSION_DESCRIPTION_CHARS`](#max_account_permission_description_chars) | constant | Longest `description`, in characters. |

## Structs

### AccountPermissionManifest

```rust
pub struct AccountPermissionManifest {
    pub key: String,
    pub title: String,
    pub description: String,
}
```

One `[[account_permissions]]` row.

**Fields**

- `key`: Key the guest names in its errors and reads in
  `FetchTitleParams.accountPermissions` ([`PermissionKey`](../bookclerk_plugin_abi_wire/account_permission.md#permissionkey)).
- `title`: What the service is for, shown as the heading of the question and as
  the label of the setting afterwards.
- `description`: What the service would be sent and what it could do with it, in plain
  words for the account's owner.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Constants

### MAX_ACCOUNT_PERMISSIONS

```rust
pub const MAX_ACCOUNT_PERMISSIONS: usize = 8;
```

Most `[[account_permissions]]` rows one plugin may declare.

### MAX_ACCOUNT_PERMISSION_TITLE_CHARS

```rust
pub const MAX_ACCOUNT_PERMISSION_TITLE_CHARS: usize = 120;
```

Longest `title`, in characters.

### MAX_ACCOUNT_PERMISSION_DESCRIPTION_CHARS

```rust
pub const MAX_ACCOUNT_PERMISSION_DESCRIPTION_CHARS: usize = 600;
```

Longest `description`, in characters.
