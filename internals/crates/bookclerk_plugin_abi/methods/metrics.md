# bookclerk_plugin_abi::methods::metrics

Send one batch of metric data points (Cap'n Proto
`ObservabilityDestination.metrics`).

Params: [`crate::ObservabilityBatch`](../generated.md#observabilitybatch). Result: [`crate::ObservabilityOutcome`](../generated.md#observabilityoutcome).

## Constants

### NAME

```rust
pub const NAME: &str = "metrics";
```

Wire method name `"metrics"`.
