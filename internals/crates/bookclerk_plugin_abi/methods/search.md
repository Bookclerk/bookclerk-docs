# bookclerk_plugin_abi::methods::search

Edition records matching a title and author (Cap'n Proto
`MetadataProvider.search`).

Params: [`crate::MetadataSearchParams`](../../bookclerk_plugin_abi_wire/generated.md#metadatasearchparams). Result: [`crate::MetadataRecords`](../../bookclerk_plugin_abi_wire/generated.md#metadatarecords).

## Constants

### NAME

```rust
pub const NAME: &str = "search";
```

Wire method name `"search"`.
