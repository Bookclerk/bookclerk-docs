# bookclerk_plugin_manifest::media_address

Which cover, picture and sample addresses a plugin may name.

A plugin's reply can name images and samples (`coverUrl`, `imageUrl`,
`sampleUrl`) that another plugin, `media_download`, fetches later with a
grant for every public host. Left alone, a plugin approved for its store
only could put data of its choosing in such an address and have it sent
to any host. [`MediaAddresses`](#mediaaddresses) holds each address to the plugin that
named it: a host its own network grant reaches, or one it lists in
`[capabilities.media_hosts]` and the operator approved.

## Structs

### MediaAddresses

```rust
pub struct MediaAddresses {
    /* private fields */
}
```

The media hosts one plugin may name addresses on.

#### MediaAddresses::new

```rust
pub fn new(egress: EgressPolicy, hosts: impl IntoIterator<Item = String>) -> Self
```

Collects what one plugin's approval lets it name.

##### Arguments

* `egress` - The plugin's approved network grant.
* `hosts` - Approved `[capabilities.media_hosts]` patterns. An entry
  [`normalize_media_host`](egress.md#normalize_media_host) refuses (`*` included) grants nothing.

#### MediaAddresses::accept

```rust
pub fn accept(&self, raw: &str) -> Option<String>
```

Checks one address the plugin named.

##### Arguments

* `raw` - The address as the plugin sent it.

##### Returns

The address as the URL parser writes it, so what was checked is what
is fetched. `None` unless it is an absolute `https` URL on the default
port, with a host name (no IP literal), no credentials and no
whitespace or control characters, whose host the plugin's network
grant or an approved media host covers.

##### Examples

```rust
use bookclerk_plugin_manifest::{EgressPolicy, MediaAddresses};

let store = MediaAddresses::new(EgressPolicy::deny(), ["*.cdn.example".to_string()]);
assert!(store.accept("https://img.cdn.example/a.jpg").is_some());
assert!(store.accept("https://elsewhere.example/a.jpg").is_none());
```

Implements: `Clone`, `Debug`, `Default`
