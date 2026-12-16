# bookclerk_plugin_sdk::tail

Helpers for tail consumers: destinations the library's `tail_consumers`
name, which receive every finished request, job, event delivery,
service pass and plugin call with the logs and exceptions recorded while
it ran, after redaction.

A `tail` batch body is a JSON array of [`TailItem`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tailitem); [`parse_tail_items`](#parse_tail_items)
reads and checks it. The shapes follow Cloudflare's `TailItem` and match
the TypeScript (`parseTailItems`) and Python
(`bookclerk_plugin_sdk.workerd.parse_tail_items`) SDKs, which the shared
fixture `tail-items.json` checks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TailError`](#tailerror) | struct | Why a tail body was refused; the message starts with `tail:` as in the other SDKs. |
| [`parse_tail_items`](#parse_tail_items) | function | Reads and checks a `tail` batch body. |

## Re-exports

- [`bookclerk_plugin_abi::tail::TailEvent`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tailevent)
- [`bookclerk_plugin_abi::tail::TailEventKind`](../../../internals/crates/bookclerk_plugin_abi/tail.md#taileventkind)
- [`bookclerk_plugin_abi::tail::TailException`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tailexception)
- [`bookclerk_plugin_abi::tail::TailItem`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tailitem)
- [`bookclerk_plugin_abi::tail::TailLog`](../../../internals/crates/bookclerk_plugin_abi/tail.md#taillog)
- [`bookclerk_plugin_abi::tail::TailOutcome`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tailoutcome)
- [`bookclerk_plugin_abi::tail::MAX_TAIL_ITEM_LOGS`](../../../internals/crates/bookclerk_plugin_abi/tail.md#max_tail_item_logs)
- [`bookclerk_plugin_abi::tail::TAIL_HOST_SCRIPT_NAME`](../../../internals/crates/bookclerk_plugin_abi/tail.md#tail_host_script_name)

## Structs

### TailError

```rust
pub struct TailError(pub String);
```

Why a tail body was refused; the message starts with `tail:` as in the
other SDKs.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### parse_tail_items

```rust
pub fn parse_tail_items(body: &[u8]) -> Result<Vec<TailItem>, TailError>
```

Reads and checks a `tail` batch body.

#### Arguments

* `body` - The batch body: a UTF-8 JSON array of tail items.

#### Returns

The items, in order, with `logs`, `exceptions`, `fields` and
`truncated` filled in when the host left them out.

#### Errors

[`TailError`](#tailerror) when the body is larger than a batch, is not a JSON array,
or an item lacks a field or has one of the wrong type.
