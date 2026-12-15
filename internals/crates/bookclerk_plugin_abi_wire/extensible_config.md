# bookclerk_plugin_abi_wire::extensible_config

[`ExtensibleConfig`]: versioned plugin-specific config.

Moved here from `bookclerk-plugin-abi`'s `rpc_types` because the
generated codecs read and write it; that module re-exports it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ExtensibleConfig`](#extensibleconfig) | struct | Versioned plugin-specific config (not a substitute for typed ABI fields). |
| [`JSON_MEDIA_TYPE`](#json_media_type) | constant | Media type of a JSON `ExtensibleConfig` payload. |

## Structs

### ExtensibleConfig

```rust
pub struct ExtensibleConfig {
    pub schema_version: u32,
    pub media_type: String,
    pub payload: Vec<u8>,
}
```

Versioned plugin-specific config (not a substitute for typed ABI fields).

**Fields**

- `schema_version`: Payload schema version.
- `media_type`: IANA media type or `application/json`.
- `payload`: Bounded payload bytes.

#### ExtensibleConfig::json

```rust
pub fn json(value: &Value) -> Self
```

Wraps a JSON document as an `application/json` payload (schema version 1).

#### ExtensibleConfig::json_from

```rust
pub fn json_from<T: Serialize>(value: &T) -> Result<Self>
```

Serializes `value` as an `application/json` payload (schema version 1).

##### Errors

Returns [`crate::PluginErrorCode::Internal`](error.md#pluginerrorcode) when `value` cannot be
serialized.

#### ExtensibleConfig::is_empty

```rust
pub fn is_empty(&self) -> bool
```

True when no payload was supplied.

#### ExtensibleConfig::json_value

```rust
pub fn json_value(&self) -> Result<Value>
```

Decodes the payload as a JSON document; an empty payload is `{}`.

##### Errors

Returns [`crate::PluginErrorCode::InvalidParams`](error.md#pluginerrorcode) when the media type is
not JSON or the bytes are not valid JSON.

#### ExtensibleConfig::json_into

```rust
pub fn json_into<T: DeserializeOwned>(&self) -> Result<T>
```

Decodes the JSON payload into `T`; an empty payload decodes `{}`.

##### Errors

Same as [`Self::json_value`](#extensibleconfigjson_value), plus a deserialization failure into `T`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Constants

### JSON_MEDIA_TYPE

```rust
pub const JSON_MEDIA_TYPE: &str = "application/json";
```

Media type of a JSON [`ExtensibleConfig`](#extensibleconfig) payload.
