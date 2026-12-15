# bookclerk_plugin_abi::methods::send

Send one message into a granted queue (Cap'n Proto `QueueProducer.send`),
or deliver one notification to one destination (Cap'n Proto
`Notifier.send`).

Params: [`crate::QueueSendMessage`](../../bookclerk_plugin_abi_wire/generated.md#queuesendmessage) / [`crate::NotifySendParams`](../../bookclerk_plugin_abi_wire/generated.md#notifysendparams).
Result: [`crate::QueueSendOk`](../../bookclerk_plugin_abi_wire/generated.md#queuesendok) / [`crate::NotifySent`](../../bookclerk_plugin_abi_wire/generated.md#notifysent).

## Constants

### NAME

```rust
pub const NAME: &str = "send";
```

Wire method name `"send"`.
