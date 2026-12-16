# bookclerkd_media::destinations

The output destinations deployed on this node, which playback,
samples, uploads and the node routes read and write the library's
files through.

Tests that cannot spawn the destination guests stand local folders in
for them, by owner files dir (the `test-support` feature).

| Item | Kind | Summary |
| --- | --- | --- |
| [`OwnerDestination`](#ownerdestination) | struct | One output destination deployed on this shared node. |
| [`TestDestination`](#testdestination) | struct | One stand-in destination: its id, root and naming overrides. |
| [`test_intake`](#test_intake) | function | The root of the drop folder stand-in `instance` at `files_dir`. |
| [`set_test_destination`](#set_test_destination) | function | Makes `root` the one local destination of the owner at `files_dir`. |
| [`set_test_intake`](#set_test_intake) | function | Makes `root` the drop folder `instance` of the owner at `files_dir`. |
| [`set_test_destinations`](#set_test_destinations) | function | Makes `destinations` (the primary first) the owner's at `files_dir`. |
| [`owner_destinations`](#owner_destinations) | function | Every output destination deployed on this node, the primary first. |
| [`destination_ids`](#destination_ids) | function | The ids of `destinations`, in order (the primary first). |

## Structs

### OwnerDestination

```rust
pub struct OwnerDestination {
    pub id: String,
    pub backend: Box<dyn StorageBackend>,
    pub options: DownloadOptions,
}
```

One output destination deployed on this shared node.

**Fields**

- `id`: Its id in plans and manifests: its storage plugin's alias.
- `backend`: Its storage backend (a guest's session, or a test stand-in).
- `options`: Its naming and packaging options.

### TestDestination

```rust
pub struct TestDestination {
    pub id: DestinationId,
    pub root: PathBuf,
    pub naming: DestinationNaming,
}
```

One stand-in destination: its id, root and naming overrides.

**Fields**

- `id`: The destination id it stands in for.
- `root`: Where its files go.
- `naming`: Its naming overrides.

Implements: `Clone`

## Functions

### test_intake

```rust
pub fn test_intake(files_dir: &Path, instance: &str) -> Option<PathBuf>
```

The root of the drop folder stand-in `instance` at `files_dir`.

### set_test_destination

```rust
pub fn set_test_destination(files_dir: &Path, root: &Path)
```

Makes `root` the one local destination of the owner at `files_dir`.

### set_test_intake

```rust
pub fn set_test_intake(files_dir: &Path, instance: &str, root: &Path)
```

Makes `root` the drop folder `instance` of the owner at `files_dir`.

### set_test_destinations

```rust
pub fn set_test_destinations(files_dir: &Path, destinations: Vec<TestDestination>)
```

Makes `destinations` (the primary first) the owner's at `files_dir`.

### owner_destinations

```rust
pub async fn owner_destinations(state: &AppState) -> Result<Vec<OwnerDestination>>
```

Every output destination deployed on this node, the primary first.

#### Errors

Returns an error when none is deployed or two instances serve one id.

### destination_ids

```rust
pub fn destination_ids(destinations: &[OwnerDestination]) -> Vec<String>
```

The ids of `destinations`, in order (the primary first).
