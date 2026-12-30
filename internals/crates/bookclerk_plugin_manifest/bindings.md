# bookclerk_plugin_manifest::bindings

`[bindings]`: what a plugin looks up and changes through its `LIBRARY`,
`ACTIVITY`, `DISCOVER` and `PATRONS` bindings, and why
(`docs/adr/plugin-activity-bindings.md`,
`docs/adr/plugin-library-bindings.md`).

Each row names one part of a binding, and asks for the consent scope of
the same name: `[bindings.activity.wishlist]` with `access = ["write"]`
asks for `activity.wishlist:write`. `bookclerk-plugin check` compares the
rows with the calls it finds in the plugin's sources.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BindingsManifest`](#bindingsmanifest) | struct | `[bindings]` of `plugin.toml`. |
| [`LibraryBindings`](#librarybindings) | struct | `[bindings.library.*]`: one row for each part of `env.LIBRARY` the plugin calls. |
| [`ActivityBindings`](#activitybindings) | struct | `[bindings.activity.*]`: one row for each part of `env.ACTIVITY` the plugin calls. |
| [`DiscoverBindings`](#discoverbindings) | struct | `[bindings.discover.*]`: one row for each part of `env.DISCOVER` the plugin calls. All are `read` only. |
| [`BindingRow`](#bindingrow) | struct | One `[bindings]` row for a part whose answers name nobody, or always do. |
| [`IdentityBindingRow`](#identitybindingrow) | struct | One `[bindings]` row for a part that can also say who an entry is about. |
| [`BindingAsk`](#bindingask) | struct | One `[bindings]` row, whichever table it is in. |

## Structs

### BindingsManifest

```rust
pub struct BindingsManifest {
    pub library: LibraryBindings,
    pub activity: ActivityBindings,
    pub discover: DiscoverBindings,
    pub patrons: Option<BindingRow>,
}
```

`[bindings]` of `plugin.toml`.

**Fields**

- `library`: The library's books, through `env.LIBRARY`.
- `activity`: What patrons do with books, through `env.ACTIVITY`.
- `discover`: What the stores have and the library recommends, through
  `env.DISCOVER`.
- `patrons`: Who the patrons are, through `env.PATRONS`: `read` lists them by name,
  `write` links the plugin's outside accounts to patrons who confirm it.

#### BindingsManifest::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether nothing is asked for, so the table is left out when written.

#### BindingsManifest::rows

```rust
pub fn rows(&self) -> Vec<BindingAsk<'_>>
```

Every row there is, in the order the consent screen shows them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LibraryBindings

```rust
pub struct LibraryBindings {
    pub books: Option<BindingRow>,
    pub downloads: Option<BindingRow>,
    pub holdings: Option<IdentityBindingRow>,
    pub fingerprints: Option<BindingRow>,
    pub listings: Option<BindingRow>,
}
```

`[bindings.library.*]`: one row for each part of `env.LIBRARY` the plugin
calls.

**Fields**

- `books`: The books and their details, through `env.LIBRARY.books`; `read` only.
- `downloads`: Downloads: `read` lists them, `write` asks for one, through
  `env.LIBRARY.downloads`.
- `holdings`: Which accounts, branches and patrons have a book, through
  `env.LIBRARY.holdings`; `read` only.
- `fingerprints`: What the stored audio sounds like, through
  `env.LIBRARY.fingerprints`; `read` only.
- `listings`: What the stores say about the editions held, through
  `env.LIBRARY.listings`; `read` only.

#### LibraryBindings::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether no row is there, so the table is left out when written.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityBindings

```rust
pub struct ActivityBindings {
    pub wishlist: Option<IdentityBindingRow>,
    pub follows: Option<IdentityBindingRow>,
    pub progress: Option<IdentityBindingRow>,
    pub ratings: Option<IdentityBindingRow>,
    pub reviews: Option<IdentityBindingRow>,
}
```

`[bindings.activity.*]`: one row for each part of `env.ACTIVITY` the
plugin calls.

**Fields**

- `wishlist`: Wishes, through `env.ACTIVITY.wishlist`.
- `follows`: Followed series and people, through `env.ACTIVITY.follows`.
- `progress`: Progress and reading status, through `env.ACTIVITY.progress`.
- `ratings`: Ratings, through `env.ACTIVITY.ratings`.
- `reviews`: Reviews, through `env.ACTIVITY.reviews`.

#### ActivityBindings::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether no row is there, so the table is left out when written.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DiscoverBindings

```rust
pub struct DiscoverBindings {
    pub search: Option<BindingRow>,
    pub shelves: Option<BindingRow>,
    pub matches: Option<BindingRow>,
}
```

`[bindings.discover.*]`: one row for each part of `env.DISCOVER` the
plugin calls. All are `read` only.

**Fields**

- `search`: Books in the connected stores, through `env.DISCOVER.search`.
- `shelves`: What the library recommends to each patron, through
  `env.DISCOVER.shelves`.
- `matches`: How well books go with a patron's taste, through
  `env.DISCOVER.matches`.

#### DiscoverBindings::is_default

```rust
pub fn is_default(&self) -> bool
```

Whether no row is there, so the table is left out when written.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BindingRow

```rust
pub struct BindingRow {
    pub access: Vec<ScopeAccess>,
    pub required: bool,
    pub reason: Option<String>,
}
```

One `[bindings]` row for a part whose answers name nobody, or always do.

**Fields**

- `access`: What the plugin does there: `read` looks it up, `write` changes it.
- `required`: Whether the plugin cannot be enabled when an Administrator refuses
  any of [`Self::access`](#bindingrow). Needs a [`Self::reason`](#bindingrow).
- `reason`: Why the plugin asks, shown on the consent screen: one line of at most
  [`crate::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars) characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### IdentityBindingRow

```rust
pub struct IdentityBindingRow {
    pub access: Vec<ScopeAccess>,
    pub required: bool,
    pub reason: Option<String>,
    pub identity: Option<IdentityRequest>,
}
```

One `[bindings]` row for a part that can also say who an entry is about.

**Fields**

- `access`: What the plugin does there: `read` looks it up, `write` changes it.
- `required`: Whether the plugin cannot be enabled when an Administrator refuses
  any of [`Self::access`](#identitybindingrow). Needs a [`Self::reason`](#identitybindingrow).
- `reason`: Why the plugin asks, shown on the consent screen: one line of at most
  [`crate::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars) characters.
- `identity`: Whether a lookup asks to learn who each entry is about; only with
  `read`.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BindingAsk

```rust
pub struct BindingAsk<'a> {
    pub area: ScopeArea,
    pub access: &'a [ScopeAccess],
    pub required: bool,
    pub reason: Option<&'a String>,
    pub identity: Option<&'a IdentityRequest>,
}
```

One `[bindings]` row, whichever table it is in.

**Fields**

- `area`: What it is about, which also names the row: `bindings.<area>`.
- `access`: What the plugin does there.
- `required`: Whether the plugin cannot be enabled without it.
- `reason`: Why it asks.
- `identity`: Whether it also asks who an entry is about.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`
