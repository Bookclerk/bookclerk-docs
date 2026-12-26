# bookclerk_plugin_abi::host_values

Read-only host values a guest sees at `open`: `HOST_ENV`
(`Bindings.hostEnv`) and `HOST_FILES` (`Bindings.hostFiles`).

The host fills both from what the operator approved on the consent form:
variables it reads from its own `BOOKCLERK_PLUGIN_<ID>__<NAME>` prefix and
files it reads (never inside a protected folder). The guest never touches the host's
environment or file system; these maps are all it gets. [`bound_host_env`](#bound_host_env)
and [`bound_host_files`](#bound_host_files) apply the schema limits, so both ends drop the
same entries.

| Item | Kind | Summary |
| --- | --- | --- |
| [`bound_host_env`](#bound_host_env) | function | `values` with every entry past the `HOST_ENV` limits left out: values over `MAX_HOST_ENV_VALUE_BYTES` and entries past `MAX_HOST_ENV_ENTRIES` (in key order). |
| [`bound_host_files`](#bound_host_files) | function | `files` with every entry past the `HOST_FILES` limits left out: files over `MAX_HOST_FILE_BYTES`, then, in key order, files that would take the total past `MAX_HOST_FILES_TOTAL_BYTES` or the count past `MAX_HOST_FILE_ENTRIES`. |
| [`HostValues`](#hostvalues) | type alias | Read-only host values keyed by variable name or manifest path, in key order. |
| [`MAX_HOST_ENV_VALUE_BYTES`](#max_host_env_value_bytes) | constant | Longest `HOST_ENV` value in bytes (schema `maxHostEnvValueBytes`). |
| [`MAX_HOST_FILE_BYTES`](#max_host_file_bytes) | constant | Longest `HOST_FILES` file in bytes (schema `maxHostFileBytes`). |
| [`MAX_HOST_FILES_TOTAL_BYTES`](#max_host_files_total_bytes) | constant | Most bytes of all `HOST_FILES` contents together (schema `maxHostFilesTotalBytes`). |
| [`MAX_HOST_FILE_ENTRIES`](#max_host_file_entries) | constant | Most `HOST_FILES` entries (schema `maxHostFileEntries`). |
| [`MAX_HOST_ENV_ENTRIES`](#max_host_env_entries) | constant | Most `HOST_ENV` entries, the manifest's own cap on `[capabilities.host_env].names`. |

## Functions

### bound_host_env

```rust
pub fn bound_host_env(values: HostValues) -> HostValues
```

`values` with every entry past the `HOST_ENV` limits left out: values
over [`MAX_HOST_ENV_VALUE_BYTES`](#max_host_env_value_bytes) and entries past
[`MAX_HOST_ENV_ENTRIES`](#max_host_env_entries) (in key order).

#### Arguments

* `values` - Variables keyed by short name.

#### Returns

The bounded map.

### bound_host_files

```rust
pub fn bound_host_files(files: HostValues) -> HostValues
```

`files` with every entry past the `HOST_FILES` limits left out: files
over [`MAX_HOST_FILE_BYTES`](#max_host_file_bytes), then, in key order, files that would take
the total past [`MAX_HOST_FILES_TOTAL_BYTES`](#max_host_files_total_bytes) or the count past
[`MAX_HOST_FILE_ENTRIES`](#max_host_file_entries).

#### Arguments

* `files` - File contents keyed by manifest path.

#### Returns

The bounded map.

## Type aliases

### HostValues

```rust
pub type HostValues = BTreeMap<String, String>;
```

Read-only host values keyed by variable name or manifest path, in key order.

## Constants

### MAX_HOST_ENV_VALUE_BYTES

```rust
pub const MAX_HOST_ENV_VALUE_BYTES: usize = 8192;
```

Longest `HOST_ENV` value in bytes (schema `maxHostEnvValueBytes`).

### MAX_HOST_FILE_BYTES

```rust
pub const MAX_HOST_FILE_BYTES: usize = 16_384;
```

Longest `HOST_FILES` file in bytes (schema `maxHostFileBytes`).

### MAX_HOST_FILES_TOTAL_BYTES

```rust
pub const MAX_HOST_FILES_TOTAL_BYTES: usize = 32_768;
```

Most bytes of all `HOST_FILES` contents together (schema
`maxHostFilesTotalBytes`).

### MAX_HOST_FILE_ENTRIES

```rust
pub const MAX_HOST_FILE_ENTRIES: usize = 64;
```

Most `HOST_FILES` entries (schema `maxHostFileEntries`).

### MAX_HOST_ENV_ENTRIES

```rust
pub const MAX_HOST_ENV_ENTRIES: usize = 32;
```

Most `HOST_ENV` entries, the manifest's own cap on
`[capabilities.host_env].names`.
