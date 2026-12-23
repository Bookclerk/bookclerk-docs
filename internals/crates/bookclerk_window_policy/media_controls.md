# bookclerk_window_policy::media_controls

Which requests to the desktop's media controls reach the player.

On Linux any program on the session bus can ask the window's MPRIS
object to seek or to go to a position. These functions decide what such
a request asks for, from the plain numbers and text it carries, so the
`media_controls` fuzz target drives the same code the window does.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Loaded`](#loaded) | struct | What is loaded in the player. |
| [`Seek`](#seek) | enum | A seek from where the player is. |
| [`seek`](#seek-1) | function | What a request to seek by `offset` microseconds asks for. A negative offset seeks towards the start. |
| [`set_position`](#set_position) | function | What a request to go to `position` microseconds into `track` asks for. |
| [`TRACK`](#track) | constant | The id of whatever is loaded. The page plays one edition at a time, on one timeline, so there is only ever one track. |

## Structs

### Loaded

```rust
pub struct Loaded {
    pub length: Option<Duration>,
}
```

What is loaded in the player.

**Fields**

- `length`: The edition's length, once known.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### Seek

```rust
pub enum Seek {
    Forward(Duration),
    Backward(Duration),
}
```

A seek from where the player is.

**Variants**

- `Forward`: Towards the end, by this much.
- `Backward`: Towards the start, by this much.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### seek

```rust
pub fn seek(offset: i64) -> Seek
```

What a request to seek by `offset` microseconds asks for. A negative
offset seeks towards the start.

### set_position

```rust
pub fn set_position(
    loaded: Option<Loaded>,
    track: &str,
    position: i64,
) -> Option<Duration>
```

What a request to go to `position` microseconds into `track` asks for.

#### Returns

The position to go to. `None` ignores the request, as the MPRIS
specification asks for one that names another track or lies outside this
one, and when nothing is loaded.

## Constants

### TRACK

```rust
pub const TRACK: &str = "/app/bookclerk/track";
```

The id of whatever is loaded. The page plays one edition at a time, on
one timeline, so there is only ever one track.
