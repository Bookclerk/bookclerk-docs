# bookclerk_plugin_ai_transcriber::plugin

The plugin's `ai` entrypoint over the model directories on disk.

## Structs

### TranscriberRoot

```rust
pub struct TranscriberRoot {
    /* private fields */
}
```

Root capability of the `transcriber` guest.

#### TranscriberRoot::new

```rust
pub fn new(models_dir: Option<PathBuf>) -> Self
```

A plugin over the models in a directory.

##### Arguments

* `models_dir` - Directory with one directory per model; `None` for a
  plugin without any.

#### TranscriberRoot::from_environment

```rust
pub fn from_environment() -> Self
```

The plugin as the host starts it: models under `models/` in its
data directory (its `HOME`).

Implements: `Clone`, `Debug`, `PluginWorker`
