# bookclerk_tray::menu

The tray menu, and how it answers a panel's requests.

Any program on the session bus can send these requests, so the answers
are worked out here without D-Bus: the `tray_menu` fuzz target and the
replay test drive the same code as `sni`, which only carries the
arguments and the answers. No answer holds an entry twice, so a long
list of ids cannot make a long answer out of the menu.

| Item | Kind | Summary |
| --- | --- | --- |
| [`NoEntry`](#noentry) | struct | The id of a request names nothing in the menu. |
| [`Node`](#node) | struct | An entry in a layout. |
| [`TrayAction`](#trayaction) | enum | What a click in the tray asks for. |
| [`layout`](#layout) | function | The layout from one entry down. |
| [`group_properties`](#group_properties) | function | The properties of several entries. |
| [`property`](#property) | function | One property of one entry, or `None` when there is no such entry or it leaves the property at its default. |
| [`event`](#event) | function | What an event on an entry asks for; only a click on a button asks for anything. |
| [`unknown`](#unknown) | function | The ids in `ids` that name nothing in the menu, in order. |
| [`Properties`](#properties) | type alias | An entry's properties by name. One left out has its default value. |
| [`ROOT_ID`](#root_id) | constant | The menu's root, the parent of every entry. |

## Structs

### NoEntry

```rust
pub struct NoEntry;
```

The id of a request names nothing in the menu.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Node

```rust
pub struct Node {
    pub id: i32,
    pub properties: Properties,
    pub children: Vec<Node>,
}
```

An entry in a layout.

**Fields**

- `id`: The entry's id.
- `properties`: The properties asked for that are not at their default.
- `children`: The entries below it, when asked for.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### TrayAction

```rust
pub enum TrayAction {
    Open,
    Scan,
    CopySignInLink,
    Hide,
}
```

What a click in the tray asks for.

**Variants**

- `Open`: Open the web UI in the browser.
- `Scan`: Start a library scan.
- `CopySignInLink`: Copy a one-time sign-in link.
- `Hide`: Take the tray icon away; the daemon keeps running.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### layout

```rust
pub fn layout(parent: i32, depth: i32, wanted: &[String]) -> Result<Node, NoEntry>
```

The layout from one entry down.

#### Arguments

* `parent` - The entry to start at; [`ROOT_ID`](#root_id) for the whole menu.
* `depth` - Levels below it to include: none for zero, all when negative.
* `wanted` - Names of the properties to give; all when empty.

#### Errors

When `parent` names nothing in the menu.

### group_properties

```rust
pub fn group_properties(ids: &[i32], wanted: &[String]) -> Vec<(i32, Properties)>
```

The properties of several entries.

#### Arguments

* `ids` - The entries; the root and every entry when empty.
* `wanted` - Names of the properties to give; all when empty.

#### Returns

Each known entry once, in the order first asked for.

### property

```rust
pub fn property(id: i32, name: &str) -> Option<&'static str>
```

One property of one entry, or `None` when there is no such entry or it
leaves the property at its default.

### event

```rust
pub fn event(id: i32, event: &str) -> Result<Option<TrayAction>, NoEntry>
```

What an event on an entry asks for; only a click on a button asks for
anything.

#### Errors

When `id` names nothing in the menu.

### unknown

```rust
pub fn unknown(ids: impl IntoIterator<Item = i32>) -> Vec<i32>
```

The ids in `ids` that name nothing in the menu, in order.

## Type aliases

### Properties

```rust
pub type Properties = BTreeMap<&'static str, &'static str>;
```

An entry's properties by name. One left out has its default value.

## Constants

### ROOT_ID

```rust
pub const ROOT_ID: i32 = 0;
```

The menu's root, the parent of every entry.
