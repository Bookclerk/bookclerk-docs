# bookclerkd_media::playback_languages

The languages one stored copy of an edition plays, and which stream of
each file plays each (`docs/adr/audio-streams.md`, decision 5).

A copy whose files hold a stream per language (an MP4 kept with every
audio track) plays one language at a time: a session records the
language it plays, each of its tracks is served as the single-stream
view of that language's stream ([`crate::stream_views`](stream_views.md)), and the
listener's position is measured on that language's timeline. A copy
with one stream per file plays as it always did, in no language in
particular, and so does a copy with a file of several streams in a
container that has no single-stream view yet (Matroska, WebM): it plays
that file's default stream.

A copy the library wrote once per language (an MP3 or Opus copy, whose
format holds one stream) has files of its own for each language
instead: the listener chooses between those recordings, and a session
streams the files of the one it plays.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CopyLanguages`](#copylanguages) | struct | What one copy's files hold, in play order. |
| [`chapters_in`](#chapters_in) | function | The chapters a copy plays in `language` (`CopyLanguages::chapter_language`): with a copy, `LibraryStore::chapters_for_copy_in` on that timeline, which prefers the copy's own list when its running time in `playing` is off the resolved list's; without one, the list the edition resolved in that language, or none. |
| [`map_by_chapter`](#map_by_chapter) | function | Where a position measured on one language's chapters falls on another's: the same chapter (by its place in the list), the same fraction of the way through it. Both lists are spans in pre-order (`bookclerk_library::ChapterSpan`). |

## Structs

### CopyLanguages

```rust
pub struct CopyLanguages {
    /* private fields */
}
```

What one copy's files hold, in play order.

#### CopyLanguages::read

```rust
pub async fn read(
    library: &LibraryStore,
    edition_id: &str,
    destination: &str,
    keys: &[String],
) -> Result<Self, LibraryError>
```

What the files at `keys` on `destination` hold, from their last
probes.

##### Errors

Returns the read error.

#### CopyLanguages::read_plan

```rust
pub async fn read_plan(
    library: &LibraryStore,
    plan: &PlaybackPlan,
    destination: &str,
) -> Result<Self, LibraryError>
```

What `plan` plays on `destination`: [`Self::read`](#copylanguagesread) over its default
tracks, with the recordings to choose between where the copy there
was written once per language.

##### Errors

Returns the read error.

#### CopyLanguages::of_plan

```rust
pub fn of_plan(files: &[ProbedAudioFile], plan: &PlaybackPlan, destination: &str) -> Self
```

[`Self::read_plan`](#copylanguagesread_plan) over files already read.

#### CopyLanguages::of

```rust
pub fn of(files: &[ProbedAudioFile], destination: &str, keys: &[String]) -> Self
```

[`Self::read`](#copylanguagesread) over files already read.

#### CopyLanguages::own_keys

```rust
pub fn own_keys(&self, language: Option<&str>) -> Option<&[String]>
```

The keys of the files `language` was written in on its own; `None`
when every language plays from the copy's one set of files.

#### CopyLanguages::written_per_language

```rust
pub fn written_per_language(&self) -> bool
```

True for a copy written once per language: which files play depends
on the language chosen.

#### CopyLanguages::languages

```rust
pub fn languages(&self) -> &[String]
```

The languages a listener can pick between; empty when there is no
choice to make.

#### CopyLanguages::choose

```rust
pub fn choose(
    &self,
    picked: Option<&str>,
    progress: Option<&str>,
    preferred: &[String],
    edition: Option<&str>,
) -> Option<String>
```

The language a session plays, the first of these the copy holds:
the listener's pick, the language their position was measured in,
the player's preferred languages in order, the edition's own, then
the first file's default stream's. `None` when the copy offers no
choice.

##### Arguments

* `picked` - The listener's pick (a normalized code).
* `progress` - The language of their stored position.
* `preferred` - The player's languages, as it sent them; each is
  normalized, and one this library does not recognize is skipped.
* `edition` - The edition's own language.

#### CopyLanguages::default_language

```rust
pub fn default_language(&self) -> Option<&str>
```

The language of the first file's default stream: the one a player
that picks none hears, and so the one a position recorded with no
language was measured in. Of a copy written once per language, the
language its default files were written in.

#### CopyLanguages::stream_for

```rust
pub fn stream_for(&self, index: usize, language: Option<&str>) -> Option<&AudioStream>
```

The stream track `index` plays in `language`, when its file holds
more than one: a file with one stream is served whole.

#### CopyLanguages::view_for

```rust
pub fn view_for(&self, index: usize, language: Option<&str>) -> Option<&AudioStream>
```

[`Self::stream_for`](#copylanguagesstream_for) when the file has a single-stream view to read
it through: only an MP4 does.

#### CopyLanguages::track_ms

```rust
pub fn track_ms(&self, index: usize, language: &str) -> Option<u64>
```

How long track `index` plays in `language`, where the copy offers a
choice of languages and the stream that plays states it.

#### CopyLanguages::duration_ms

```rust
pub fn duration_ms(&self, language: Option<&str>) -> Option<u64>
```

The copy's running time in `language`: each file's stream in that
language (its only stream, or its default when it has none in it),
summed; `None` when a file states none.

#### CopyLanguages::chapter_language

```rust
pub fn chapter_language(
    &self,
    language: Option<&str>,
    edition: &PlaybackEdition,
) -> ChapterLanguage
```

The chapter timeline `language` plays on: the edition's own when it
is the edition's language, or, when the edition's is unknown, the
language of the first file's default stream (which the edition's
chapters were measured on). With no language, a copy that holds a
file of several streams but offers no choice (a Matroska or WebM
file, served whole) plays its default stream, so it plays that
stream's language's chapters.

Implements: `Clone`, `Debug`, `Default`

## Functions

### chapters_in

```rust
pub async fn chapters_in(
    library: &LibraryStore,
    edition_id: &str,
    copy: Option<(&str, &[String])>,
    language: &ChapterLanguage,
    playing: Option<&str>,
) -> Result<Option<EditionChapters>, LibraryError>
```

The chapters a copy plays in `language` ([`CopyLanguages::chapter_language`](#copylanguageschapter_language)):
with a copy, `LibraryStore::chapters_for_copy_in` on that timeline,
which prefers the copy's own list when its running time in `playing`
is off the resolved list's; without one, the list the edition
resolved in that language, or none.

#### Arguments

* `library` - The library.
* `edition_id` - The edition.
* `copy` - The copy's destination and audio keys, when one plays.
* `language` - The chapter timeline.
* `playing` - The language the copy plays in; `None` for its default
  stream.

#### Errors

Returns the read error.

### map_by_chapter

```rust
pub fn map_by_chapter(
    position: PlaybackMs,
    from: &[ChapterSpan],
    to: &[ChapterSpan],
) -> Option<PlaybackMs>
```

Where a position measured on one language's chapters falls on
another's: the same chapter (by its place in the list), the same
fraction of the way through it. Both lists are spans in pre-order
(`bookclerk_library::ChapterSpan`).

#### Returns

`None` when either list is empty or the lists differ in length, so the
chapters cannot be matched one to one.
