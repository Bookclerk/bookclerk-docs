# bookclerk_plugin_manifest::link_codes

`[link_codes]`: the link codes a plugin takes
(`docs/adr/plugin-link-codes.md`).

A person makes a code in the web app and types it where the plugin serves
them. The host announces each code's hash on the plugin's own queue, and
the plugin uses the code up with `env.PATRONS.redeemCode`. The table says
which kinds of code the plugin takes and what the web app says about them.

| Item | Kind | Summary |
| --- | --- | --- |
| [`LinkCodesManifest`](#linkcodesmanifest) | struct | `[link_codes]` of `plugin.toml`. At least one kind of code is there. |
| [`LinkCodeKindManifest`](#linkcodekindmanifest) | struct | What the web app says about one kind of link code. |
| [`MAX_LINK_CODE_NAME_CHARS`](#max_link_code_name_chars) | constant | Longest `name` of a kind of link code, in Unicode scalar values. |
| [`MAX_LINK_CODE_HINT_CHARS`](#max_link_code_hint_chars) | constant | Longest `hint` of a kind of link code, in Unicode scalar values. |

## Structs

### LinkCodesManifest

```rust
pub struct LinkCodesManifest {
    pub queue: String,
    pub patron: Option<LinkCodeKindManifest>,
    pub library: Option<LinkCodeKindManifest>,
}
```

`[link_codes]` of `plugin.toml`. At least one kind of code is there.

**Fields**

- `queue`: The plugin's queue the host announces each code on, as a JSON
  `LinkCodeMade`: one of its `[[queues.consumers]]`.
- `patron`: Codes that link a patron's account elsewhere to them.
- `library`: Codes an Administrator makes, that connect something the plugin
  serves for everyone, such as a chat server.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkCodeKindManifest

```rust
pub struct LinkCodeKindManifest {
    pub name: String,
    pub hint: String,
}
```

What the web app says about one kind of link code.

**Fields**

- `name`: What is linked, such as `Discord`: one line of at most
  [`MAX_LINK_CODE_NAME_CHARS`](#max_link_code_name_chars) characters.
- `hint`: Where to type the code, such as `In Discord, type /link and the
  code.`: one line of at most [`MAX_LINK_CODE_HINT_CHARS`] characters.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Constants

### MAX_LINK_CODE_NAME_CHARS

```rust
pub const MAX_LINK_CODE_NAME_CHARS: usize = 40;
```

Longest `name` of a kind of link code, in Unicode scalar values.

### MAX_LINK_CODE_HINT_CHARS

```rust
pub const MAX_LINK_CODE_HINT_CHARS: usize = 200;
```

Longest `hint` of a kind of link code, in Unicode scalar values.
