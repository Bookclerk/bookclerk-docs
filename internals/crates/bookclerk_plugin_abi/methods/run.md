# bookclerk_plugin_abi::methods::run

Run one model on one input (Cap'n Proto `AiModels.run` on a model
plugin, `AiRunner.run` on the `AI` binding).

Params: [`crate::AiRunParams`](../../bookclerk_plugin_abi_wire/generated.md#airunparams). Result: [`crate::AiRunOk`](../../bookclerk_plugin_abi_wire/generated.md#airunok).

## Constants

### NAME

```rust
pub const NAME: &str = "run";
```

Wire method name `"run"`.
