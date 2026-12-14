# bookclerk_plugin_observability_store::worker

The plugin's root: describes it and opens the store's entrypoint.

| Item | Kind | Summary |
| --- | --- | --- |
| [`StoreWorker`](#storeworker) | struct | The plugin's root; holds the store across opens. |
| [`StoreHandle`](#storehandle) | struct | A way to reach the worker's store from outside the RPC session, so the process can write what the store holds when it is told to stop. |
| [`PLUGIN_ID`](#plugin_id) | constant | The plugin id in `plugin.toml`. |
| [`FILES_BINDING`](#files_binding) | constant | The `[[buckets]]` binding the store writes its files to. |

## Structs

### StoreWorker

```rust
pub struct StoreWorker {
    /* private fields */
}
```

The plugin's root; holds the store across opens.

#### StoreWorker::with_cache_dir

```rust
pub fn with_cache_dir(cache_dir: Option<PathBuf>) -> Self
```

A worker whose store caches recent files in `cache_dir`.

#### StoreWorker::handle

```rust
pub fn handle(&self) -> StoreHandle
```

A handle on the store this worker opens.

Implements: `Default`, `PluginWorker`

### StoreHandle

```rust
pub struct StoreHandle(/* private */);
```

A way to reach the worker's store from outside the RPC session, so the
process can write what the store holds when it is told to stop.

#### StoreHandle::flush

```rust
pub async fn flush(&self)
```

Pages out every table of the store, if one was opened.

Implements: `Clone`

## Constants

### PLUGIN_ID

```rust
pub const PLUGIN_ID: &str = "store";
```

The plugin id in `plugin.toml`.

### FILES_BINDING

```rust
pub const FILES_BINDING: &str = "FILES";
```

The `[[buckets]]` binding the store writes its files to.
