# bookclerk_plugin_abi::methods::traces

Send one batch of spans (Cap'n Proto `ObservabilityDestination.traces`).

Params: [`crate::ObservabilityBatch`](../../bookclerk_plugin_abi_wire/generated.md#observabilitybatch). Result: [`crate::ObservabilityOutcome`](../../bookclerk_plugin_abi_wire/generated.md#observabilityoutcome).

## Constants

### NAME

```rust
pub const NAME: &str = "traces";
```

Wire method name `"traces"`.
