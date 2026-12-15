# bookclerk_plugin_abi::methods::queue

Deliver one ordered batch of queue messages (Cap'n Proto `QueueConsumer.queue`).

Params: [`crate::QueueBatch`](../../bookclerk_plugin_abi_wire/generated.md#queuebatch). Result: one [`crate::QueueResult`](../../bookclerk_plugin_abi_wire/generated.md#queueresult) per message.

## Constants

### NAME

```rust
pub const NAME: &str = "queue";
```

Wire method name `"queue"`.
