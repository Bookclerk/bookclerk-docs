# bookclerkd_auth::profile

Self-service profile (display name, email, avatar) for first-party users.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PatchProfileRequest`](#patchprofilerequest) | struct | JSON body for `PATCH /api/auth/profile`. |
| [`ProfileChanged`](#profilechanged) | struct | JSON body after `PATCH /api/auth/profile`. |
| [`AvatarChanged`](#avatarchanged) | struct | JSON body after the caller's avatar was stored or removed. |
| [`CatalogListing`](#cataloglisting) | struct | Whether the caller's books are listed to the libraries this install is a branch of (`GET` / `PUT /api/auth/profile/catalog-listing`). |
| [`CatalogListingView`](#cataloglistingview) | struct | The caller's listing choice and how many libraries it applies to. |
| [`patch_profile`](#patch_profile) | function | Updates the caller's display name and/or email. |
| [`get_catalog_listing`](#get_catalog_listing) | function | Reads whether the caller's books are listed to the libraries this install is a branch of. |
| [`put_catalog_listing`](#put_catalog_listing) | function | Sets whether the caller's books are listed to the libraries this install is a branch of. |
| [`put_avatar`](#put_avatar) | function | Accepts a JPEG/PNG/WebP upload and stores it under `files_dir/avatars`. |
| [`delete_avatar`](#delete_avatar) | function | Removes the caller's stored avatar, if any. |
| [`get_avatar`](#get_avatar) | function | Serves a stored avatar JPEG for any authenticated household member. |

## Structs

### PatchProfileRequest

```rust
pub struct PatchProfileRequest {
    pub display_name: Option<String>,
    pub email: Option<String>,
    pub avatar_source: Option<String>,
}
```

JSON body for `PATCH /api/auth/profile`.

**Fields**

- `display_name`: Replacement display name; empty or whitespace clears the field.
- `email`: Replacement email; empty or whitespace clears the field.
- `avatar_source`: Picture choice (`auto`, `monogram`, `gravatar`, `upload`, or `sso:{id}`).

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ProfileChanged

```rust
pub struct ProfileChanged {
    pub ok: bool,
    pub user: AuthMeUser,
}
```

JSON body after `PATCH /api/auth/profile`.

**Fields**

- `ok`: Always `true` on this success path.
- `user`: The profile after the change, as `GET /api/auth/me` reports it.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### AvatarChanged

```rust
pub struct AvatarChanged {
    pub ok: bool,
    pub has_avatar: bool,
    pub avatar_source: Option<&'static str>,
}
```

JSON body after the caller's avatar was stored or removed.

**Fields**

- `ok`: Always `true` on this success path.
- `has_avatar`: Whether an uploaded picture is stored now.
- `avatar_source`: Present only after an upload, always `upload`; absent after a removal
  (the stored source is then unchanged unless it was `upload`).

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### CatalogListing

```rust
pub struct CatalogListing {
    pub listed: bool,
}
```

Whether the caller's books are listed to the libraries this install is
a branch of (`GET` / `PUT /api/auth/profile/catalog-listing`).

**Fields**

- `listed`: `true` (the default): the libraries this install joined can see,
  when they ask, that it can supply the caller's books. `false` keeps
  them out of those answers; the owner's books are always listed.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

### CatalogListingView

```rust
pub struct CatalogListingView {
    pub listed: bool,
    pub libraries: u32,
    pub always_listed: bool,
}
```

The caller's listing choice and how many libraries it applies to.

**Fields**

- `listed`: The caller's choice; see [`CatalogListing::listed`](#cataloglisting).
- `libraries`: Libraries this install is currently a branch of (active links).
  With none, the choice has no effect yet, and the app hides it.
- `always_listed`: `true` for an active Owner: an Owner's books are always listed, so
  `listed` has no effect and the app shows that instead of the toggle.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`

## Functions

### patch_profile

```rust
pub async fn patch_profile(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<PatchProfileRequest>,
) -> Result<Response, CallerRefusal>
```

Updates the caller's display name and/or email.

### get_catalog_listing

```rust
pub async fn get_catalog_listing(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Json<CatalogListingView>, CallerRefusal>
```

Reads whether the caller's books are listed to the libraries this
install is a branch of.

### put_catalog_listing

```rust
pub async fn put_catalog_listing(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    __arg2: Json<CatalogListing>,
) -> Result<Json<CatalogListingView>, CallerRefusal>
```

Sets whether the caller's books are listed to the libraries this install
is a branch of.

### put_avatar

```rust
pub async fn put_avatar(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
    body: Bytes,
) -> Result<Response, CallerRefusal>
```

Accepts a JPEG/PNG/WebP upload and stores it under `files_dir/avatars`.

### delete_avatar

```rust
pub async fn delete_avatar(
    __arg0: State<Arc<AppState>>,
    headers: HeaderMap,
) -> Result<Response, CallerRefusal>
```

Removes the caller's stored avatar, if any.

### get_avatar

```rust
pub async fn get_avatar(
    __arg0: State<Arc<AppState>>,
    __arg1: Path<i64>,
) -> Result<Response, StatusCode>
```

Serves a stored avatar JPEG for any authenticated household member.
