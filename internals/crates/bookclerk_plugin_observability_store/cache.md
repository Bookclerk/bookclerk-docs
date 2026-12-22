# bookclerk_plugin_observability_store::cache

Copies of recent files on local disk, so most queries never wait on the
bucket.

Files never change once written (a merge writes a new key), so a copy is
good for as long as its key exists. The cache keeps at most its cap in
bytes and evicts the least recently used copy first. It lives in the
guest's own folder (`$HOME/.cache`, which the host empties when the
plugin is over its disk grant); it is only a cache, so every failure to
read or write it falls back to the bucket.

## Structs

### FileCache

```rust
pub struct FileCache {
    /* private fields */
}
```

A least-recently-used cache of files on local disk.

#### FileCache::open

```rust
pub fn open(dir: Option<PathBuf>, cap: u64) -> Self
```

A cache in `dir` holding at most `cap` bytes, picking up the copies
already there (oldest modified as least recently used). `None`, a
zero cap, a folder that cannot be made or one that cannot be read
in full turns it off (copies it could not count would let it pass
its cap).

#### FileCache::set_cap

```rust
pub fn set_cap(&self, cap: u64)
```

Changes the cap, evicting copies past it.

#### FileCache::bytes

```rust
pub fn bytes(&self) -> u64
```

Bytes the copies hold.

#### FileCache::get

```rust
pub fn get(&self, key: &str) -> Option<Bytes>
```

The copy of `key`, if the cache has it.

#### FileCache::put

```rust
pub fn put(&self, key: &str, bytes: &[u8])
```

Keeps a copy of `key`'s `bytes`, unless it alone is past the cap.

#### FileCache::remove

```rust
pub fn remove(&self, key: &str)
```

Drops the copy of `key`, as its file is deleted from the bucket.

Implements: `Debug`, `Default`
