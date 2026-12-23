# bookclerk_plugin_manifest::description

Plugin description validation: one short line of plain text.

The optional `description` key in `plugin.toml` says what the plugin is
for. Settings shows it as plain text under the plugin's name, so it is
kept to a single line of bounded length. The TypeScript and Python author
tools apply the same rule with the same messages
(`fixtures/tools/manifest-cases.json`).

| Item | Kind | Summary |
| --- | --- | --- |
| [`validate_description`](#validate_description) | function | Validates a `description` string from `plugin.toml`. |
| [`MAX_DESCRIPTION_CHARS`](#max_description_chars) | constant | Longest `description` a manifest may carry, in Unicode scalar values. |

## Functions

### validate_description

```rust
pub fn validate_description(raw: &str) -> Result<()>
```

Validates a `description` string from `plugin.toml`.

#### Arguments

* `raw` - Field value exactly as written.

#### Errors

Returns [`Error::Message`](error.md#error) when the text has a line break or another
control character, is blank, or is longer than [`MAX_DESCRIPTION_CHARS`](#max_description_chars).

#### Examples

```rust
use bookclerk_plugin_manifest::validate_description;

assert!(validate_description("Downloads cover art.").is_ok());
assert!(validate_description("two\nlines").is_err());
```

## Constants

### MAX_DESCRIPTION_CHARS

```rust
pub const MAX_DESCRIPTION_CHARS: usize = 300;
```

Longest `description` a manifest may carry, in Unicode scalar values.
