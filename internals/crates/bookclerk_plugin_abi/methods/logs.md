# bookclerk_plugin_abi::methods::logs

Send one batch of log records (Cap'n Proto
`ObservabilityDestination.logs`).

Params: [`crate::ObservabilityBatch`](../../bookclerk_plugin_abi_wire/generated.md#observabilitybatch). Result: [`crate::ObservabilityOutcome`](../../bookclerk_plugin_abi_wire/generated.md#observabilityoutcome).

## Constants

### NAME

```rust
pub const NAME: &str = "logs";
```

Wire method name `"logs"`.
