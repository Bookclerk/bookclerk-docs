# bookclerk_plugin_abi::bucket

Keys of a bucket binding (`[[buckets]]`), checked before the host
touches storage.

A bucket binding is the part of one storage destination under a prefix
the operator chose. The guest names objects relative to that prefix; the
host joins the two and calls the destination's storage backend. These
functions are the whole boundary, sans IO, so the `bucket_request` fuzz
target and the host run the same code:

- [`BucketPrefix::parse`](#bucketprefixparse) reads the operator's prefix (one or more
  segments, stored with a trailing `/`);
- [`BucketKey::parse`](#bucketkeyparse) reads a key the guest sends to `head`, `get`,
  `put` or `delete`;
- [`list_prefix`](#list_prefix) reads the prefix the guest sends to `list`, which may
  end part way through a segment;
- [`BucketPrefix::scope`](#bucketprefixscope) joins a checked key to the prefix, and
  [`BucketPrefix::strip`](#bucketprefixstrip) turns a key the backend listed back into a
  guest key, refusing one outside the prefix.

The syntax is the host key syntax of `bookclerk-storage`: segments
joined by `/`, none empty, `.` or `..`, none holding `\` or a control
character. So no key the guest sends can name an object outside its
prefix, whatever the destination does with the joined key.

A key also may not have a segment ending in [`RESERVED_KEY_SUFFIX`]: a
local destination keeps its own record of an object under such a name,
so the guest can neither write one nor see it listed.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BucketPrefix`](#bucketprefix) | struct | The prefix of a storage destination a bucket binding is confined to. |
| [`BucketKey`](#bucketkey) | struct | A key a guest names inside its bucket, checked. |
| [`ListPrefix`](#listprefix) | struct | A prefix a guest lists by, checked: empty, or whole segments each followed by `/` and then an optional partial last segment. |
| [`list_prefix`](#list_prefix) | function | Parses the prefix a guest sent to `list`. |
| [`MAX_BUCKET_KEY_BYTES`](#max_bucket_key_bytes) | constant | Longest key a guest may send, in UTF-8 bytes (R2's object-key limit). |
| [`MAX_BUCKET_PREFIX_BYTES`](#max_bucket_prefix_bytes) | constant | Longest prefix an operator may set, in UTF-8 bytes, trailing `/` included. |
| [`RESERVED_KEY_SUFFIX`](#reserved_key_suffix) | constant | End of the names a destination keeps for itself: a local one writes the digest and dates of `<key>` to `<key>.bookclerk-meta.json` beside it. |

## Structs

### BucketPrefix

```rust
pub struct BucketPrefix(/* private */);
```

The prefix of a storage destination a bucket binding is confined to.

Always one or more valid segments followed by `/`, at most
[`MAX_BUCKET_PREFIX_BYTES`](#max_bucket_prefix_bytes) bytes. An empty prefix is refused: a bucket
never sees a whole destination, which also holds the library's books.

#### BucketPrefix::parse

```rust
pub fn parse(text: &str) -> Result<Self, PluginError>
```

Parses the operator's prefix; a trailing `/` is optional.

##### Arguments

* `text` - The prefix as the consent form or CLI sent it.

##### Returns

The prefix, stored with exactly one trailing `/`.

##### Errors

Returns `invalid_params` when the prefix is empty, longer than
[`MAX_BUCKET_PREFIX_BYTES`](#max_bucket_prefix_bytes) with its `/`, starts with `/`, or has an
empty or dot segment or one holding a backslash or a control
character. [`RESERVED_KEY_SUFFIX`](#reserved_key_suffix) is reserved in keys only.

#### BucketPrefix::as_str

```rust
pub fn as_str(&self) -> &str
```

The prefix as stored, with its trailing `/`.

#### BucketPrefix::scope

```rust
pub fn scope(&self, key: &BucketKey) -> String
```

The destination key for a checked guest key: the prefix, then the
key.

#### BucketPrefix::scope_list

```rust
pub fn scope_list(&self, prefix: &ListPrefix) -> String
```

The destination prefix to list for a checked guest list prefix.

#### BucketPrefix::strip

```rust
pub fn strip(&self, stored: &str) -> Option<String>
```

The guest key for a key the backend listed or returned.

##### Arguments

* `stored` - A key the destination's backend reported.

##### Returns

The key relative to this prefix, or `None` when `stored` is not under
the prefix or what follows it is not a valid guest key, such as a
record the destination keeps ([`RESERVED_KEY_SUFFIX`](#reserved_key_suffix)). The host
leaves such an object out rather than show the guest a name it could
not use.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### BucketKey

```rust
pub struct BucketKey(/* private */);
```

A key a guest names inside its bucket, checked.

One or more valid segments joined by `/`, none reserved
([`RESERVED_KEY_SUFFIX`](#reserved_key_suffix)), at most [`MAX_BUCKET_KEY_BYTES`](#max_bucket_key_bytes) bytes.

#### BucketKey::parse

```rust
pub fn parse(text: &str) -> Result<Self, PluginError>
```

Parses a key the guest sent.

##### Errors

Returns `invalid_params` when the key is empty, longer than
[`MAX_BUCKET_KEY_BYTES`](#max_bucket_key_bytes), or has an empty or dot segment or one
holding a backslash or a control character (so a leading or trailing
`/` and `//` are refused too), or one ending in
[`RESERVED_KEY_SUFFIX`](#reserved_key_suffix).

#### BucketKey::as_str

```rust
pub fn as_str(&self) -> &str
```

The key as text.

Implements: `Clone`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### ListPrefix

```rust
pub struct ListPrefix(/* private */);
```

A prefix a guest lists by, checked: empty, or whole segments each
followed by `/` and then an optional partial last segment.

#### ListPrefix::as_str

```rust
pub fn as_str(&self) -> &str
```

The prefix as text.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Functions

### list_prefix

```rust
pub fn list_prefix(text: &str) -> Result<ListPrefix, PluginError>
```

Parses the prefix a guest sent to `list`.

#### Arguments

* `text` - The guest's `ListOptions.prefix`.

#### Returns

The checked prefix. An empty prefix lists the whole bucket.

#### Errors

Returns `invalid_params` when the prefix is longer than
[`MAX_BUCKET_KEY_BYTES`](#max_bucket_key_bytes), starts with `/`, has an empty, `.` or `..`
segment before the last `/`, or holds a backslash or a control
character anywhere. The partial last segment may not be `.` or `..`
either, since it could only match a dot segment.

## Constants

### MAX_BUCKET_KEY_BYTES

```rust
pub const MAX_BUCKET_KEY_BYTES: usize = 1024;
```

Longest key a guest may send, in UTF-8 bytes (R2's object-key limit).

### MAX_BUCKET_PREFIX_BYTES

```rust
pub const MAX_BUCKET_PREFIX_BYTES: usize = 512;
```

Longest prefix an operator may set, in UTF-8 bytes, trailing `/`
included.

### RESERVED_KEY_SUFFIX

```rust
pub const RESERVED_KEY_SUFFIX: &str = ".bookclerk-meta.json";
```

End of the names a destination keeps for itself: a local one writes the
digest and dates of `<key>` to `<key>.bookclerk-meta.json` beside it.

Compared without regard to ASCII case or to dots and spaces after it:
the file systems of macOS and Windows take both cases for one file, and
Windows drops dots and spaces at the end of a name.
