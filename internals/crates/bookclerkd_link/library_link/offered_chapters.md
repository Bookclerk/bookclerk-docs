# bookclerkd_link::library_link::offered_chapters

The chapters a copy offer carries beside its files.

A branch may keep a store's audio exactly as delivered, and some stores
list a title's chapters without embedding them. Such audio, offered on
its own, would reach the library with no chapters at all, so an offer
also says what the store listed ([`OfferedFile::chapters`](../../bookclerk_node_proto/README.md#offeredfile)). The library
uses the list only for audio that embeds none.

## Structs

### ListedChapters

```rust
pub struct ListedChapters {
    /* private fields */
}
```

The chapters a store listed for an edition, with the length of the
audio they were timed on.

#### ListedChapters::read

```rust
pub async fn read(library: &LibraryStore, edition_id: &str) -> Result<Self>
```

The newest chapter list a store gave `library` for `edition_id`.
None when no store listed any, or when the list breaks an offer's
limits: the copy is then offered without it.

##### Errors

Returns an error when the library cannot be read.

#### ListedChapters::put_on

```rust
pub fn put_on(self, files: &mut [OfferedFile])
```

Puts the chapters on the primary audio of `files`, unless its audio
is known to run longer or shorter than the audio they were timed on
by more than [`COPY_RUNTIME_TOLERANCE_MS`]: a copy whose intro or
outro was cut has another timeline.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`
