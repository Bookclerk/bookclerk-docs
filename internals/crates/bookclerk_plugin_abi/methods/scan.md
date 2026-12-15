# bookclerk_plugin_abi::methods::scan

Scan a source storefront library; host upserts returned [`crate::ScanBook`](../../bookclerk_plugin_abi_wire/generated.md#scanbook) rows.

Params: [`crate::ScanParams`](../../bookclerk_plugin_abi_wire/generated.md#scanparams). Result: [`crate::ScanPage`](../../bookclerk_plugin_abi_wire/generated.md#scanpage).

## Constants

### NAME

```rust
pub const NAME: &str = "scan";
```

Wire method name `"scan"`.
