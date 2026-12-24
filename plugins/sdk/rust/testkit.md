# bookclerk_plugin_sdk::testkit

In-memory stand-ins for host bindings, for a plugin's own tests.

[`TestBucket`](#testbucket) is a `[[buckets]]` binding held in memory. It checks keys
with [`bookclerk_plugin_abi::bucket`](../../../internals/crates/bookclerk_plugin_abi/bucket.md), the rules the host runs, and
refuses what the host refuses (staged, checked and conditional writes,
`copy`, a byte range past the object, a body that is not its declared
length), so code that passes against it does not first meet those errors
on a deployed host. The TypeScript testkit's `createTestBucket` and the
Python testkit's `TestBucket` behave the same way; all three are held to
one set of cases with the host's own binding.

```rust
use bookclerk_plugin_sdk::testkit::test_buckets;
use bookclerk_plugin_sdk::{BindingValues, Bindings};

// In a plugin: `test_buckets(include_str!("../plugin.toml"))`.
let buckets = test_buckets(plugin_toml)?;
let mut bindings = Bindings::from_values(BindingValues::default());
bindings.buckets = buckets.iter().map(|(name, b)| b.binding(name)).collect();
// Hand `bindings` to the plugin's `open`, then look at what it stored.
assert!(buckets["FILES"].snapshot().is_empty());
```

A database binding is served by the separate `bookclerk-db-testkit`
crate, since it runs the real adapter's SQL checks.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TestBucket`](#testbucket) | struct | A bucket binding held in memory, with test controls. |
| [`TestBucketOperation`](#testbucketoperation) | enum | Bucket operations a test can make fail once with `TestBucket::fail_next`. |
| [`test_buckets`](#test_buckets) | function | An empty `TestBucket` for each `[[buckets]]` row of a manifest. |

## Structs

### TestBucket

```rust
pub struct TestBucket {
    /* private fields */
}
```

A bucket binding held in memory, with test controls.

A clone is another handle on the same objects, so a test keeps one and
hands the plugin another ([`Self::binding`](#testbucketbinding)). An error the host answers
for a failing destination (`unavailable`, `payload_too_large`) never
happens on its own here; bring it about with [`Self::fail_next`](#testbucketfail_next).

#### TestBucket::new

```rust
pub fn new() -> Self
```

An empty bucket on the system clock.

#### TestBucket::with_clock

```rust
pub fn with_clock(clock: impl Fn() -> u64 + Send + Sync + 'static) -> Self
```

An empty bucket that stamps objects with `clock`.

##### Arguments

* `clock` - Returns the time in UTC unix milliseconds.

#### TestBucket::binding

```rust
pub fn binding(&self, name: &str) -> NamedBucketBinding
```

This bucket as the host hands it over, for
[`Bindings::buckets`](../../../internals/crates/bookclerk_plugin_abi/README.md#bindings).

##### Arguments

* `name` - The `[[buckets]]` row's `binding`.

#### TestBucket::fail_next

```rust
pub fn fail_next(&self, op: TestBucketOperation, error: PluginError)
```

Makes the next call of `op` fail with `error` instead of running.

#### TestBucket::snapshot

```rust
pub fn snapshot(&self) -> BTreeMap<String, Vec<u8>>
```

Every object's bytes by key, in key order, for assertions.

Implements: `Clone`, `Debug`, `Default`, `Destination`

## Enums

### TestBucketOperation

```rust
pub enum TestBucketOperation {
    Head,
    List,
    Get,
    Put,
    Delete,
}
```

Bucket operations a test can make fail once with
[`TestBucket::fail_next`](#testbucketfail_next).

**Variants**

- `Head`: [`Destination::head`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationhead).
- `List`: [`Destination::list`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationlist).
- `Get`: [`Destination::get`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationget).
- `Put`: [`Destination::put`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationput).
- `Delete`: [`Destination::delete`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationdelete).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `PartialEq`

## Functions

### test_buckets

```rust
pub fn test_buckets(
    plugin_toml: &str,
) -> Result<BTreeMap<String, TestBucket>, PluginError>
```

An empty [`TestBucket`](#testbucket) for each `[[buckets]]` row of a manifest.

#### Arguments

* `plugin_toml` - The text of the plugin's `plugin.toml`.

#### Returns

The buckets by binding name; none when the manifest declares none.

#### Errors

Returns `invalid_params` when the host would refuse the manifest.
