# bookclerk_plugin_abi_wire::account_permission

An account owner's permission for one outside service
(`docs/plugins/abi.md#account-permissions`).

A storefront declares what it may ask for in `[[account_permissions]]`.
When a download needs a service the owner has not allowed, the guest
fails with [`crate::PluginError::account_permission_needed`](error.md#pluginerroraccount_permission_needed); the host
asks the owner and, once they allow it, names the pair in
`FetchTitleParams.accountPermissions`.

Both halves reach people and the library's database from guests and from
other installs, so [`PermissionKey::parse`](#permissionkeyparse) and [`ServiceName::parse`](#servicenameparse)
are the only ways to make them.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PermissionKey`](#permissionkey) | struct | Key of one `[[account_permissions]]` entry of a plugin's manifest: a lower-case letter, then lower-case letters, digits and `_`. |
| [`ServiceName`](#servicename) | struct | Name of an outside service as its account's owner is shown it: a host name with an optional port, or a product name. |
| [`AccountPermission`](#accountpermission) | struct | One declared permission together with the service it is about: what a guest needs, what an owner is asked, and what they allow. |
| [`MAX_PERMISSION_KEY_BYTES`](#max_permission_key_bytes) | constant | Longest `PermissionKey`, in bytes. |
| [`MAX_SERVICE_NAME_BYTES`](#max_service_name_bytes) | constant | Longest `ServiceName`, in bytes: a DNS name and a port fit. |

## Structs

### PermissionKey

```rust
pub struct PermissionKey(/* private */);
```

Key of one `[[account_permissions]]` entry of a plugin's manifest: a
lower-case letter, then lower-case letters, digits and `_`.

#### PermissionKey::parse

```rust
pub fn parse(raw: &str) -> Option<Self>
```

Reads a key.

##### Arguments

* `raw` - The key as a manifest, a guest or a caller wrote it.

##### Returns

`None` when it is empty, longer than [`MAX_PERMISSION_KEY_BYTES`](#max_permission_key_bytes) or
has another character.

#### PermissionKey::as_str

```rust
pub fn as_str(&self) -> &str
```

The key as text.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ServiceName

```rust
pub struct ServiceName(/* private */);
```

Name of an outside service as its account's owner is shown it: a host
name with an optional port, or a product name.

Only ASCII letters, digits, spaces and `.-_:[]` are allowed, and it starts
and ends with a letter, a digit or a bracket. A URL never fits, so one
that holds a key is not stored or shown.

#### ServiceName::parse

```rust
pub fn parse(raw: &str) -> Option<Self>
```

Reads a service name.

##### Arguments

* `raw` - The name as a guest or another install sent it.

##### Returns

`None` when it is empty, longer than [`MAX_SERVICE_NAME_BYTES`](#max_service_name_bytes), or
not spelled as above.

#### ServiceName::as_str

```rust
pub fn as_str(&self) -> &str
```

The name as text.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### AccountPermission

```rust
pub struct AccountPermission {
    pub permission: PermissionKey,
    pub service: ServiceName,
}
```

One declared permission together with the service it is about: what a
guest needs, what an owner is asked, and what they allow.

**Fields**

- `permission`: The `[[account_permissions]]` entry.
- `service`: The outside service.

#### AccountPermission::parse

```rust
pub fn parse(permission: &str, service: &str) -> Option<Self>
```

Reads both halves.

##### Arguments

* `permission` - Text for [`PermissionKey::parse`](#permissionkeyparse).
* `service` - Text for [`ServiceName::parse`](#servicenameparse).

##### Returns

`None` when either half is not valid.

#### AccountPermission::is_granted

```rust
pub fn is_granted(&self, grants: &[AccountPermissionGrant]) -> bool
```

Whether `grants`, as the host sent them, hold exactly this pair.

##### Arguments

* `grants` - `FetchTitleParams.accountPermissions`.

Implements: `Clone`, `Debug`, `Eq`, `From<AccountPermission>`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

## Constants

### MAX_PERMISSION_KEY_BYTES

```rust
pub const MAX_PERMISSION_KEY_BYTES: usize = 64;
```

Longest [`PermissionKey`](#permissionkey), in bytes.

### MAX_SERVICE_NAME_BYTES

```rust
pub const MAX_SERVICE_NAME_BYTES: usize = 260;
```

Longest [`ServiceName`](#servicename), in bytes: a DNS name and a port fit.
