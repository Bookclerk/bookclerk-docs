# bookclerk_plugin_abi::methods::read_personal_state

Read an account holder's own state on a storefront (position, finished
flag, ratings, review) for some titles or the changes since a token.

Params: [`crate::ReadPersonalStateParams`](../../bookclerk_plugin_abi_wire/generated.md#readpersonalstateparams). Result:
[`crate::ReadPersonalStateResult`](../../bookclerk_plugin_abi_wire/generated.md#readpersonalstateresult).

## Constants

### NAME

```rust
pub const NAME: &str = "readPersonalState";
```

Wire method name `"readPersonalState"`.
