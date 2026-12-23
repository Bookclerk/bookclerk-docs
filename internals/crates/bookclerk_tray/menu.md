# bookclerk_tray::menu

A tray's menu, and how it answers a panel's requests.

Any program on the session bus can send these requests, so the answers
are worked out here without D-Bus: the `tray_menu` fuzz target and the
replay test drive the same code as [`crate::sni`](sni.md), which only carries
the arguments and the answers. No answer holds an entry twice, so a long
list of ids cannot make a long answer out of the menu.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Menu`](#menu) | struct | The menu's entries, top to bottom. An entry's id is its index plus one, and stays the same: only check marks change. |
| [`NoEntry`](#noentry) | struct | The id of a request names nothing in the menu. |
| [`Node`](#node) | struct | An entry in a layout. |
| [`TrayAction`](#trayaction) | enum | What a click in the tray of `bookclerkd` asks for. |
| [`Entry`](#entry) | enum | One line of a menu. |
| [`Value`](#value) | enum | The value of an entry's property. |
| [`daemon_menu`](#daemon_menu) | function | The menu of `bookclerkd`'s tray. |
| [`Properties`](#properties) | type alias | An entry's properties by name. One left out has its default value. |
| [`ROOT_ID`](#root_id) | constant | The menu's root, the parent of every entry. |

## Structs

### Menu

```rust
pub struct Menu<A> {
    /* private fields */
}
```

The menu's entries, top to bottom. An entry's id is its index plus one,
and stays the same: only check marks change.

#### Menu::new

```rust
pub fn new(entries: Vec<Entry<A>>) -> Self
```

A menu of `entries`, top to bottom.

#### Menu::set_checked

```rust
pub fn set_checked(&mut self, action: A, on: bool) -> Option<(i32, Properties)>
```

Sets the check mark of the entry whose click asks for `action`.

##### Returns

The entry's id and its properties now, or `None` when no entry with
a check mark asks for that.

#### Menu::layout

```rust
pub fn layout(&self, parent: i32, depth: i32, wanted: &[String]) -> Result<Node, NoEntry>
```

The layout from one entry down.

##### Arguments

* `parent` - The entry to start at; [`ROOT_ID`](#root_id) for the whole menu.
* `depth` - Levels below it to include: none for zero, all when
  negative.
* `wanted` - Names of the properties to give; all when empty.

##### Errors

When `parent` names nothing in the menu.

#### Menu::group_properties

```rust
pub fn group_properties(&self, ids: &[i32], wanted: &[String]) -> Vec<(i32, Properties)>
```

The properties of several entries.

##### Arguments

* `ids` - The entries; the root and every entry when empty.
* `wanted` - Names of the properties to give; all when empty.

##### Returns

Each known entry once, in the order first asked for.

#### Menu::property

```rust
pub fn property(&self, id: i32, name: &str) -> Option<Value>
```

One property of one entry, or `None` when there is no such entry or
it leaves the property at its default.

#### Menu::event

```rust
pub fn event(&self, id: i32, event: &str) -> Result<Option<A>, NoEntry>
```

What an event on an entry asks for; only a click on a line that does
something asks for anything.

##### Errors

When `id` names nothing in the menu.

#### Menu::unknown

```rust
pub fn unknown(&self, ids: impl IntoIterator<Item = i32>) -> Vec<i32>
```

The ids in `ids` that name nothing in the menu, in order.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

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

What a click in the tray of `bookclerkd` asks for.

**Variants**

- `Open`: Open the web UI in the browser.
- `Scan`: Start a library scan.
- `CopySignInLink`: Copy a one-time sign-in link.
- `Hide`: Take the tray icon away; the daemon keeps running.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Entry

```rust
pub enum Entry<A> {
    Button { label: &'static str, icon_name: &'static str, action: A },
    Check { label: &'static str, checked: bool, action: A },
    Separator,
}
```

One line of a menu.

**Variants**

- `Button`: A line that does something when clicked.
  - `label`: The text shown.
  - `icon_name`: Icon theme name shown beside the text, or empty for none.
  - `action`: What a click asks for.
- `Check`: A line with a check mark, for something that is on or off.
  - `label`: The text shown.
  - `checked`: Whether the check mark is there. A click leaves it alone; the
    app changes it with [`Menu::set_checked`](#menuset_checked).
  - `action`: What a click asks for.
- `Separator`: A line between groups.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Value

```rust
pub enum Value {
    Text(&'static str),
    Number(i32),
}
```

The value of an entry's property.

**Variants**

- `Text`: A text, such as a label.
- `Number`: A number, such as the state of a check mark.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### daemon_menu

```rust
pub fn daemon_menu() -> Menu<TrayAction>
```

The menu of `bookclerkd`'s tray.

## Type aliases

### Properties

```rust
pub type Properties = BTreeMap<&'static str, Value>;
```

An entry's properties by name. One left out has its default value.

## Constants

### ROOT_ID

```rust
pub const ROOT_ID: i32 = 0;
```

The menu's root, the parent of every entry.
