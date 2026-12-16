# bookclerk_library::test_support::capped

A library over an adapter that refuses replies past byte, cell and bind
caps a test sets, the way a database plugin refuses a reply past its
advertised limits. For store and control-plane tests of paged reads.

| Item | Kind | Summary |
| --- | --- | --- |
| [`TextCapped`](#textcapped) | struct | Stands in for an adapter that refuses a read whose rows carry more than `cap` bytes of text, the way a plugin refuses a reply past its `maxResultBytes`, at a cap the test picks. |
| [`Caps`](#caps) | struct | The caps of a `capped_store`, set once its fixture is stored. |
| [`capped_store_over`](#capped_store_over) | function | A library over `TextCapped` around `inner` (the test crate's SQLite engine on `dir/library.db`) with no caps yet, and the caps to set once the fixture is stored. |
| [`PartPageSweep`](#partpagesweep) | type alias | Work `TextCapped` runs after the first part page is read. |

## Structs

### TextCapped

```rust
pub struct TextCapped {
    pub inner: Box<dyn ProxyDatabaseTrait>,
    pub cap: Arc<AtomicUsize>,
    pub max_binds: Arc<AtomicUsize>,
    pub reply_refusals: Arc<AtomicUsize>,
    pub sweep_on_part_page: Mutex<Option<Box<dyn FnOnce() -> PartPageSweep + Send>>>,
    pub max_cell: Arc<AtomicUsize>,
}
```

Stands in for an adapter that refuses a read whose rows carry more than
`cap` bytes of text, the way a plugin refuses a reply past its
`maxResultBytes`, at a cap the test picks.

**Fields**

- `inner`: The engine every statement goes to.
- `cap`: Most bytes of text one reply may carry, once set (0 until then, so
  the fixture can store a book the host's own writes read back whole).
- `max_binds`: Most binds one read may carry (0: no limit), the way a plugin
  refuses a statement past its `maxBinds`.
- `reply_refusals`: How many reads were refused for exceeding the reply byte cap.
- `sweep_on_part_page`: Runs once after the first part page is read: a second connection's
  sweep of orphan parts, for a test of a sweep racing a read.
- `max_cell`: Most bytes one text cell of a reply may carry, once set (0 until
  then), the way a plugin refuses a cell past its `maxCellBytes`.

Implements: `Debug`, `ProxyDatabaseTrait`

### Caps

```rust
pub struct Caps {
    pub reply: Arc<AtomicUsize>,
    pub cell: Arc<AtomicUsize>,
    pub binds: Arc<AtomicUsize>,
    pub reply_refusals: Arc<AtomicUsize>,
}
```

The caps of a `capped_store`, set once its fixture is stored.

**Fields**

- `reply`: Most bytes of text one reply may carry (0: no cap).
- `cell`: Most bytes one text cell may carry (0: no cap).
- `binds`: Most binds one read may carry (0: no cap).
- `reply_refusals`: Reads that exceeded the reply byte cap.

Implements: `Default`

## Functions

### capped_store_over

```rust
pub async fn capped_store_over(
    dir: &Path,
    inner: Box<dyn ProxyDatabaseTrait>,
) -> (LibraryStore, Caps)
```

A library over [`TextCapped`](#textcapped) around `inner` (the test crate's SQLite
engine on `dir/library.db`) with no caps yet, and the caps to set once
the fixture is stored.

## Type aliases

### PartPageSweep

```rust
pub type PartPageSweep = Pin<Box<dyn Future<Output = ()> + Send>>;
```

Work [`TextCapped`](#textcapped) runs after the first part page is read.
