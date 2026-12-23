# bookclerk_tray::sni

A StatusNotifierItem and its menu, served on the session D-Bus.

Desktops show a tray icon through three interfaces:

- `org.kde.StatusNotifierItem` (`Item`) is the icon, its tooltip and
  what a left click does.
- `com.canonical.dbusmenu` (`Menu`) is the menu, which the panel draws
  itself from the layout served here. [`crate::menu`](menu.md) works out the
  answers.
- `org.kde.StatusNotifierWatcher` belongs to the panel. The tray
  registers with it (`register`), and again whenever a new panel takes
  the name (`follow_watcher`).

`bookclerkd`'s tray and the desktop app's are both served from here; a
[`Look`](#look) and a `Menu`(menu::Menu) say how they differ. While a tray runs
only its check marks change ([`PanelItem::set_checked`](#panelitemset_checked)). A click only
hands over what it asks for ([`OnClick`](#onclick)): the panel gets its reply at
once, and the app does the work elsewhere.

| Item | Kind | Summary |
| --- | --- | --- |
| [`MenuSignals`](#menusignals) | trait | Trait providing all signal emission methods for `Menu`. |
| [`Icon`](#icon) | struct | An icon as the interface carries it. |
| [`Look`](#look) | struct | How a tray icon looks, and what a left click on it does. |
| [`PanelItem`](#panelitem) | struct | A tray icon on the session bus. Dropping it takes the icon away once the runtime has ended its task; `Self::remove` waits for that. |
| [`OnClick`](#onclick) | type alias | Told what each click asks for. It runs on the connection's own tasks, so it must return at once. |

## Traits

### MenuSignals

```rust
pub trait MenuSignals {
    fn items_properties_updated<'life0, 'async_trait>(
        &'life0 self,
        updated: Vec<(i32, HashMap<&'static str, OwnedVariant>)>,
        removed: Vec<(i32, Vec<String>)>,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Trait providing all signal emission methods for `Menu`.

#### MenuSignals::items_properties_updated

```rust
fn items_properties_updated<'life0, 'async_trait>(
    &'life0 self,
    updated: Vec<(i32, HashMap<&'static str, OwnedVariant>)>,
    removed: Vec<(i32, Vec<String>)>,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Entries look different now: those whose properties have new values,
and those with properties back at their default (never any).

##### Errors

When the signal cannot be sent.

Implemented by: `InterfaceRef<Menu<A>>`, `SignalEmitter<'_>`

## Structs

### Icon

```rust
pub struct Icon {
    pub width: i32,
    pub height: i32,
    pub argb: Vec<u8>,
}
```

An icon as the interface carries it.

**Fields**

- `width`: Width in pixels.
- `height`: Height in pixels.
- `argb`: Four bytes for each pixel, row by row: alpha, red, green, blue.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`, `Serialize`, `Type`

### Look

```rust
pub struct Look<A> {
    pub id: &'static str,
    pub icon: Icon,
    pub description: &'static str,
    pub activate: A,
}
```

How a tray icon looks, and what a left click on it does.

**Fields**

- `id`: The item's stable id, by which a desktop remembers how the person
  arranged their icons.
- `icon`: The icon.
- `description`: The text below the name when the pointer rests on the icon; empty
  for none.
- `activate`: What a left click asks for.

Implements: `Clone`, `Debug`

### PanelItem

```rust
pub struct PanelItem<A> {
    /* private fields */
}
```

A tray icon on the session bus. Dropping it takes the icon away once the
runtime has ended its task; [`Self::remove`](#panelitemremove) waits for that.

#### PanelItem::new

```rust
pub async fn new(look: Look<A>, menu: Menu<A>, on_click: OnClick<A>) -> Result<Self>
```

Serves an icon with its menu and hands it to the desktop's panel. A
desktop without a panel, or whose panel starts later, shows it once
it has one; [`Self::is_shown`](#panelitemis_shown) says whether one does.

Call it on the runtime that is to serve the icon.

##### Arguments

* `look` - How the icon looks.
* `menu` - The menu.
* `on_click` - Where clicks go.

##### Errors

When there is no session bus.

#### PanelItem::is_shown

```rust
pub fn is_shown(&self) -> bool
```

Whether the desktop shows the icon now.

#### PanelItem::set_checked

```rust
pub async fn set_checked(&self, action: A, on: bool) -> Result<()>
```

Sets the check mark of the entry whose click asks for `action`, and
tells the panel. It is told even when nothing changed, since some
panels flip the mark by themselves on a click.

##### Errors

When the panel cannot be told.

#### PanelItem::remove

```rust
pub async fn remove(&self) -> Result<()>
```

Takes the icon away.

##### Errors

When the connection does not close cleanly.

Implements: `Drop`

## Type aliases

### OnClick

```rust
pub type OnClick<A> = Arc<dyn Fn(A) + Send + Sync>;
```

Told what each click asks for. It runs on the connection's own tasks, so
it must return at once.
