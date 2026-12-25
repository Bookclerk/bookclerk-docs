# bookclerk_plugin_manifest::bindings

`[bindings]`: what a plugin looks up and changes for patrons through its
`ACTIVITY` and `PATRONS` bindings, and why
(`docs/adr/plugin-activity-bindings.md`).

Each row names one part of a binding, and asks for the consent scope of
the same name: `[bindings.activity.wishlist]` with `access = ["write"]`
asks for `activity.wishlist:write`. `bookclerk-plugin check` compares the
rows with the calls it finds in the plugin's sources.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BindingsManifest`](#bindingsmanifest) | struct | `[bindings]` of `plugin.toml`. |
| [`ActivityBindings`](#activitybindings) | struct | `[bindings.activity.*]`: one row for each part of `env.ACTIVITY` the plugin calls. |
| [`ActivityBinding`](#activitybinding) | struct | One `[bindings.activity.<part>]` row. |
| [`PatronsBinding`](#patronsbinding) | struct | The `[bindings.patrons]` row. |

## Structs

### BindingsManifest

```rust
pub struct BindingsManifest {
    pub activity: ActivityBindings,
    pub patrons: Option<PatronsBinding>,
}
```

`[bindings]` of `plugin.toml`.

**Fields**

- `activity`: What patrons do with books, through `env.ACTIVITY`.
- `patrons`: Who the patrons are, through `env.PATRONS`.

#### BindingsManifest::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether nothing is asked for, so the table is left out when written.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityBindings

```rust
pub struct ActivityBindings {
    pub wishlist: Option<ActivityBinding>,
    pub follows: Option<ActivityBinding>,
    pub progress: Option<ActivityBinding>,
    pub ratings: Option<ActivityBinding>,
    pub reviews: Option<ActivityBinding>,
}
```

`[bindings.activity.*]`: one row for each part of `env.ACTIVITY` the
plugin calls.

**Fields**

- `wishlist`: Wishes, through `env.ACTIVITY.wishlist`.
- `follows`: Followed series, authors and narrators, through `env.ACTIVITY.follows`.
- `progress`: Progress and reading status, through `env.ACTIVITY.progress`.
- `ratings`: Ratings, through `env.ACTIVITY.ratings`.
- `reviews`: Reviews, through `env.ACTIVITY.reviews`.

#### ActivityBindings::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether no row is there, so the table is left out when written.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityBinding

```rust
pub struct ActivityBinding {
    pub access: Vec<ScopeAccess>,
    pub required: bool,
    pub reason: Option<String>,
    pub identity: Option<IdentityRequest>,
}
```

One `[bindings.activity.<part>]` row.

**Fields**

- `access`: What the plugin does there: `read` looks it up, `write` changes it.
- `required`: Whether the plugin cannot be enabled when an Administrator refuses
  any of [`Self::access`](#activitybinding). Needs a [`Self::reason`](#activitybinding).
- `reason`: Why the plugin asks, shown on the consent screen: one line of at most
  [`crate::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars) characters.
- `identity`: Whether a lookup asks to learn which patron each entry belongs to;
  only with `read`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronsBinding

```rust
pub struct PatronsBinding {
    pub access: Vec<ScopeAccess>,
    pub required: bool,
    pub reason: Option<String>,
}
```

The `[bindings.patrons]` row.

**Fields**

- `access`: What the plugin does: `read` lists the patrons by name, `write` links
  its outside accounts to patrons who confirm it.
- `required`: Whether the plugin cannot be enabled when an Administrator refuses
  any of [`Self::access`](#patronsbinding). Needs a [`Self::reason`](#patronsbinding).
- `reason`: Why the plugin asks, shown on the consent screen: one line of at most
  [`crate::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars) characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`
