# bookclerk_plugin_manifest::scope

Consent scopes: the names an Administrator approves for what a plugin
may read and change.

A scope is `<area>[.identity]:<access>`, such as `activity.wishlist:read`.
The areas form a tree (`library`, `activity`, `plugins`), and authors never
write scopes: they declare events in `plugin.toml`, and the host maps each
row to its scope ([`PluginManifest::scope_requests`](types.md#pluginmanifestscope_requests)).

`.identity` is the separate permission to learn *who* an event is about:
the patron, the store account or the holder. Without it the host leaves
those fields out of everything the plugin receives.

A plugin's own event is `plugins.<event>`; a row that narrows it to
certain publishers with `from` asks for one scope per publisher,
`plugins.<event>@<plugin key>`. A publisher is named by its plugin key,
which says where the package comes from, because any plugin can carry
another one's short id. An approval of `plugins.<event>` covers
them ([`Scope::covers`](#scopecovers)), and never the other way around, so dropping
`from` in an update waits for a new approval.

The reasons are in `docs/adr/plugin-consent-scopes.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Scope`](#scope) | struct | One consent scope, as an Administrator approves it. |
| [`IdentityRequest`](#identityrequest) | struct | How an `[[events.consumers]]` row asks to learn who its events are about (`identity = { required = false, reason = "…" }`). |
| [`ScopeRequest`](#scoperequest) | struct | One scope a manifest asks for, with why. |
| [`ScopeArea`](#scopearea-1) | enum | What a scope is about: one leaf of the scope tree. |
| [`ScopeAccess`](#scopeaccess-1) | enum | What a scope allows in its area. |
| [`EventAccess`](#eventaccess) | enum | How much of an event a plugin may see (`event_access`). |
| [`validate_publisher_key`](#validate_publisher_key) | function | Checks that `key` has the shape of a plugin key: a known scheme, and for a registry package the index and the package name. |
| [`event_identity_fields`](#event_identity_fields) | function | The top-level payload keys of an event that say who it is about, which a plugin without the event's `.identity` scope receives it without. |
| [`scope_granted`](#scope_granted) | function | Whether one of `approved` approves `scope` (`Scope::covers`). |
| [`event_access`](#event_access) | function | Whether a plugin may receive an event of `event_type` that `source` published, and whether it learns who the event is about. |
| [`MAX_PUBLISHER_KEY_BYTES`](#max_publisher_key_bytes) | constant | Longest plugin key a scope or a `from` list may name, in bytes. |

## Structs

### Scope

```rust
pub struct Scope {
    /* private fields */
}
```

One consent scope, as an Administrator approves it.

Stored, sent and shown as its name (`activity.wishlist.identity:read`).
The fields are private so that every value is a scope that exists.

#### Scope::read

```rust
pub fn read(area: ScopeArea) -> Self
```

The scope to learn about `area`, without who it is about.

#### Scope::read_identity

```rust
pub fn read_identity(area: ScopeArea) -> Option<Self>
```

The scope to learn who `area` is about, or `None` when nothing in the
area names anyone.

#### Scope::publish

```rust
pub fn publish(event: &str) -> Self
```

The scope to publish the plugin event `event`.

#### Scope::area

```rust
pub fn area(&self) -> &ScopeArea
```

What the scope is about.

#### Scope::is_identity

```rust
pub fn is_identity(&self) -> bool
```

Whether the scope adds who that is about.

#### Scope::access

```rust
pub fn access(&self) -> ScopeAccess
```

Read or write.

#### Scope::without_identity

```rust
pub fn without_identity(&self) -> Option<Self>
```

The scope this one adds identity to, for an `.identity` scope.

#### Scope::covers

```rust
pub fn covers(&self, other: &Self) -> bool
```

Whether approving this scope also approves `other`: the same scope, or
the same plugin event from any publisher where `other` names one.

#### Scope::sentence

```rust
pub fn sentence(&self) -> String
```

The consent sentence for this scope, starting with a verb so that it
reads after the plugin's name or in a list.

#### Scope::is_sensitive

```rust
pub fn is_sensitive(&self) -> bool
```

Whether the consent screen marks the scope as sensitive: what patrons
do or have done for them, what is recommended to them, and anything
that names someone.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Display`, `Eq`, `From<Scope>`, `FromStr`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`, `TryFrom<String>`

### IdentityRequest

```rust
pub struct IdentityRequest {
    pub required: bool,
    pub reason: Option<String>,
}
```

How an `[[events.consumers]]` row asks to learn who its events are about
(`identity = { required = false, reason = "…" }`).

**Fields**

- `required`: Whether the plugin cannot be enabled without it. Needs a
  [`Self::reason`](#identityrequest).
- `reason`: Why the plugin wants to know who an event is about, shown on the
  consent screen: one line of at most
  [`crate::MAX_OWN_USER_AGENT_REASON_CHARS`](types.md#max_own_user_agent_reason_chars) characters.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScopeRequest

```rust
pub struct ScopeRequest {
    pub scope: Scope,
    pub required: bool,
    pub reasons: Vec<String>,
    pub events: BTreeSet<String>,
}
```

One scope a manifest asks for, with why.

**Fields**

- `scope`: The scope.
- `required`: Whether the plugin cannot be enabled without it. A scope several rows
  share is required when any of them requires it.
- `reasons`: The author's reasons, one per row that gave one, without repeats and
  in manifest order.
- `events`: The event types the scope lets through, in name order; none for one
  only a binding asks for.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### ScopeArea

```rust
pub enum ScopeArea {
    LibraryBooks,
    LibraryDownloads,
    LibraryHoldings,
    LibraryFingerprints,
    LibraryListings,
    ActivityWishlist,
    ActivityFollows,
    ActivityProgress,
    ActivityRatings,
    ActivityReviews,
    DiscoverSearch,
    DiscoverShelves,
    DiscoverMatches,
    Patrons,
    Plugins { event: String, from: Option<String> },
}
```

What a scope is about: one leaf of the scope tree.

**Variants**

- `LibraryBooks`: `library.books`: which books the library knows, and their details.
- `LibraryDownloads`: `library.downloads`: downloads, uploads and intake batches.
- `LibraryHoldings`: `library.holdings`: who has a book.
- `LibraryFingerprints`: `library.fingerprints`: what the stored audio sounds like.
- `LibraryListings`: `library.listings`: what the stores say about the editions held.
- `ActivityWishlist`: `activity.wishlist`: wishes.
- `ActivityFollows`: `activity.follows`: followed series and people.
- `ActivityProgress`: `activity.progress`: progress and reading status.
- `ActivityRatings`: `activity.ratings`: ratings.
- `ActivityReviews`: `activity.reviews`: that a review exists, never its words.
- `DiscoverSearch`: `discover.search`: books in the stores.
- `DiscoverShelves`: `discover.shelves`: what the library recommends to each patron.
- `DiscoverMatches`: `discover.matches`: how books go with each patron's taste.
- `Patrons`: `patrons`: the patrons by name, and their links to outside accounts.
- `Plugins`: `plugins.<event>`: an event plugins publish.
  - `event`: Event type (snake_case, not one of the host's).
  - `from`: The one publisher (plugin key) this is limited to; `None` is any
    plugin, including ones installed later.

#### ScopeArea::of_event

```rust
pub fn of_event(event_type: &str, source: &str) -> Self
```

The area of an event that `source` published: the host's area for its
own events, and that publisher's part of `plugins.<event>` for others.

##### Arguments

* `event_type` - The event's type.
* `source` - The plugin key on the envelope.

#### ScopeArea::of_host_event

```rust
pub fn of_host_event(event_type: &str) -> Option<Self>
```

The area a host event belongs to, or `None` for a type the host does
not publish.

#### ScopeArea::same_topic

```rust
pub fn same_topic(&self, other: &Self) -> bool
```

Whether `other` is about the same thing, whoever publishes it.

#### ScopeArea::has_identity

```rust
pub fn has_identity(&self) -> bool
```

Whether anything in this area names someone, so an `.identity` scope
exists for it.

#### ScopeArea::is_activity

```rust
pub fn is_activity(&self) -> bool
```

Whether this is what a patron does, which can point to one person in a
small household even without a name.

#### ScopeArea::is_writable

```rust
pub fn is_writable(&self) -> bool
```

Whether a plugin can change it. Books and holdings come from the
stores, and Discover from what patrons do.

#### ScopeArea::name

```rust
pub fn name(&self) -> String
```

The area's name without a publisher: `activity.wishlist` or
`plugins.<event>`.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ScopeAccess

```rust
pub enum ScopeAccess {
    Read,
    Write,
}
```

What a scope allows in its area.

**Variants**

- `Read`: `:read`: learn about it.
- `Write`: `:write`: change it, or publish it for `plugins.<event>`.

Implements: `Clone`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`, `Serialize`

### EventAccess

```rust
pub enum EventAccess {
    WithIdentity,
    WithoutIdentity,
}
```

How much of an event a plugin may see ([`event_access`](#event_access)).

**Variants**

- `WithIdentity`: All of it, including who it is about.
- `WithoutIdentity`: The event without the patron, account or holder it is about.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### validate_publisher_key

```rust
pub fn validate_publisher_key(key: &str) -> Result<()>
```

Checks that `key` has the shape of a plugin key: a known scheme, and for
a registry package the index and the package name.

The key is only ever compared with the keys of installed plugins, so one
that names no plugin lets nothing through.

#### Errors

Returns an error for a key that is too long, holds spaces, control or
non-ASCII characters, or has no known scheme.

### event_identity_fields

```rust
pub fn event_identity_fields(event_type: &str) -> &'static [&'static str]
```

The top-level payload keys of an event that say who it is about, which a
plugin without the event's `.identity` scope receives it without.

A copy of the publisher's own list (`identity_fields` in
`bookclerk-library-schema`), so a manifest can be checked without the
library; a test in `bookclerk-control-plane` holds the two together.

### scope_granted

```rust
pub fn scope_granted(approved: &BTreeSet<Scope>, scope: &Scope) -> bool
```

Whether one of `approved` approves `scope` ([`Scope::covers`](#scopecovers)).

### event_access

```rust
pub fn event_access(
    approved: &BTreeSet<Scope>,
    requests: &[ScopeRequest],
    event_type: &str,
    source: &str,
) -> Option<EventAccess>
```

Whether a plugin may receive an event of `event_type` that `source`
published, and whether it learns who the event is about.

An `.identity` scope covers the events whose rows asked for it, which are
the ones the consent screen listed. Another event of the same area stays
without names.

#### Arguments

* `approved` - The scopes an Administrator approved.
* `requests` - What the approved manifest asked for.
* `event_type` - The event's type.
* `source` - Plugin key on the event's envelope.

#### Returns

`None` when no approved scope covers the event.

## Constants

### MAX_PUBLISHER_KEY_BYTES

```rust
pub const MAX_PUBLISHER_KEY_BYTES: usize = 512;
```

Longest plugin key a scope or a `from` list may name, in bytes.
