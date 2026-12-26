# bookclerkd_core::plugin_names

What to call a plugin wherever a person reads about it.

Rows, spans and log lines name a plugin by its key, which for a plugin
loaded from a folder is that folder's address (`path:file:///…`), or by
its instance's id. Both are identities, not names. [`PluginNames`](#pluginnames) turns
either into the plugin's own name, and [`store_ids`](#store_ids) turns a storefront's
key into the id stores are shown by. What names no installed plugin (one
that was removed, or runs on another branch) goes by
[`plugin_key_short_name`](../bookclerk_plugin_catalog/README.md#plugin_key_short_name), so a folder's path is never the answer.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PluginNames`](#pluginnames) | struct | The names of the plugins installed here, by every way a row may refer to one: its key, its id and the ids of its instances. |
| [`store_ids`](#store_ids) | function | `StoreIds` of the storefronts deployed on this node. |
| [`store_id_of`](#store_id_of) | function | The id a store is shown by: its plugin's id while it is deployed here, otherwise the short name its key carries. |
| [`StoreIds`](#storeids) | type alias | The deployed storefronts' ids by their plugin key, so the wire names a listing's store by the id store names and icons are looked up by. |

## Structs

### PluginNames

```rust
pub struct PluginNames(/* private */);
```

The names of the plugins installed here, by every way a row may refer to
one: its key, its id and the ids of its instances.

#### PluginNames::new

```rust
pub fn new(
    plugins: Vec<PluginNaming>,
    instances: impl IntoIterator<Item = (String, String, String)>,
) -> Self
```

The names of the installed `plugins`; the last one given wins where
two share a key or an id.

##### Arguments

* `plugins` - The installed plugins.
* `instances` - Each instance's id, its plugin's key and the name the
  operator gave it, empty for none.

#### PluginNames::load

```rust
pub async fn load(state: &AppState, library: &LibraryStore) -> Self
```

Reads the versions installed into the library, the packages in this
host's plugin folders, and the names given to their instances.

A version stays in the library after its plugin is uninstalled, so
what that plugin left behind keeps its name. A package or a table that cannot be read is logged, and what it would
have named goes by its short name.

##### Arguments

* `state` - The daemon, for its plugin folders.
* `library` - The library the instances are in.

#### PluginNames::name_of

```rust
pub fn name_of(&self, reference: &str) -> String
```

What to call the plugin `reference` names.

##### Arguments

* `reference` - A plugin key, a plugin id or an instance id.

#### PluginNames::into_map

```rust
pub fn into_map(self) -> BTreeMap<String, String>
```

Every name by its reference.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### store_ids

```rust
pub fn store_ids(sources: &SourceRegistry) -> StoreIds
```

[`StoreIds`](#storeids) of the storefronts deployed on this node.

#### Arguments

* `sources` - The deployed storefronts.

### store_id_of

```rust
pub fn store_id_of(stores: &StoreIds, plugin_key: &str) -> String
```

The id a store is shown by: its plugin's id while it is deployed here,
otherwise the short name its key carries.

#### Arguments

* `stores` - The deployed storefronts, from [`store_ids`](#store_ids).
* `plugin_key` - The storefront's key.

## Type aliases

### StoreIds

```rust
pub type StoreIds = HashMap<String, String>;
```

The deployed storefronts' ids by their plugin key, so the wire names a
listing's store by the id store names and icons are looked up by.
