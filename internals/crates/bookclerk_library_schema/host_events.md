# bookclerk_library_schema::host_events

Names of the domain events only the host publishes about books, people
and their reading.

An event states one fact, and its name says which: there is no event
with a status field a consumer has to filter on. The payloads are
described in `docs/plugins/abi.md` (*Host events*). Plugins consume
these events and never publish them, so every name here is also in
`bookclerk_plugin_manifest::HOST_EVENT_TYPES` and in the lists the
TypeScript and Python SDKs check manifests against.

| Item | Kind | Summary |
| --- | --- | --- |
| [`acquire_event_type`](#acquire_event_type) | function | The event a book's change to acquire state `status` publishes. |
| [`identity_fields`](#identity_fields) | function | The top-level payload keys of an event that say who it is about: the patron, the store account or the holder. |
| [`payload_without_identity`](#payload_without_identity) | function | An event's payload without who it is about. |
| [`BOOK_QUEUED`](#book_queued) | constant | A book is waiting to be downloaded. |
| [`BOOK_DOWNLOAD_STARTED`](#book_download_started) | constant | The download of a book began. |
| [`BOOK_ACQUIRED`](#book_acquired) | constant | A book's files are in the library, from a store, an upload or a storage intake. Published once per arrival: a write that repeats one already announced publishes nothing. |
| [`BOOK_ACQUIRE_FAILED`](#book_acquire_failed) | constant | The last attempt to download a book failed (payload `reason`). |
| [`BOOK_ACQUIRE_RESET`](#book_acquire_reset) | constant | A book is back to not downloaded, for example because its files are gone. |
| [`EDITION_LINKED`](#edition_linked) | constant | An edition is new here: a listing that names it was read for the first time. |
| [`EDITION_UPDATED`](#edition_updated) | constant | What the library knows about an edition changed, such as its credits or its work. |
| [`HOLDING_ADDED`](#holding_added) | constant | An account, branch or patron holds a listing it did not hold before. |
| [`HOLDING_REMOVED`](#holding_removed) | constant | A holder no longer holds a listing. |
| [`HOLDING_ACCESS_ENDED`](#holding_access_ended) | constant | The store ended a holder's access to a listing it still holds, such as a membership title leaving the catalog. |
| [`HOLDING_ACCESS_RESTORED`](#holding_access_restored) | constant | The store gave a holder back the access it had ended. |
| [`WISHLIST_ADDED`](#wishlist_added) | constant | Someone wished for a book, or opened a wish again that had been removed. |
| [`WISHLIST_UPDATED`](#wishlist_updated) | constant | An open wish changed: it now names another recording or work, or the stores that sell it and their prices were looked up. |
| [`WISHLIST_REMOVED`](#wishlist_removed) | constant | A wish was withdrawn, or deleted with its user. |
| [`FOLLOW_ADDED`](#follow_added) | constant | Someone follows a series, author or narrator they did not follow before. |
| [`FOLLOW_UPDATED`](#follow_updated) | constant | Someone changed how they follow a series, author or narrator. |
| [`FOLLOW_REMOVED`](#follow_removed) | constant | Someone stopped following a series, author or narrator. |
| [`PROGRESS_STARTED`](#progress_started) | constant | A patron starts a book. |
| [`PROGRESS_UPDATED`](#progress_updated) | constant | A listening or reading session ended, or progress was set outright. The position reports of a session that goes on publish nothing. |
| [`PROGRESS_FINISHED`](#progress_finished) | constant | A patron reached the end of a book, or marked it finished. |
| [`PROGRESS_SYNCED`](#progress_synced) | constant | A sync with another server changed how far someone got in a stored row, or which book or person the row names. |
| [`READING_STATUS_CHANGED`](#reading_status_changed) | constant | A patron moved a book to another reading shelf, or took it off its shelf. |
| [`RATING_SAVED`](#rating_saved) | constant | A patron rated a book or changed their rating. |
| [`RATING_REMOVED`](#rating_removed) | constant | A patron cleared their rating of a book. |
| [`REVIEW_SAVED`](#review_saved) | constant | A patron wrote or edited a review. The payload never carries its text. |
| [`REVIEW_REMOVED`](#review_removed) | constant | A patron deleted their review of a book. |
| [`INGEST_BATCH_FINISHED`](#ingest_batch_finished) | constant | An upload or storage intake batch reached a final state (payload `batchId`, `state`, `source`, `intakeInstance`, `detail`). |
| [`ALL`](#all) | constant | Every event type above, in the order the documentation lists them. |
| [`PLUGIN_EVENT_IDENTITY_KEY`](#plugin_event_identity_key) | constant | Top-level payload key a plugin puts everything under that says who its own event is about. |

## Functions

### acquire_event_type

```rust
pub const fn acquire_event_type(status: AcquireStatus) -> &'static str
```

The event a book's change to acquire state `status` publishes.

### identity_fields

```rust
pub fn identity_fields(event_type: &str) -> &'static [&'static str]
```

The top-level payload keys of an event that say who it is about: the
patron, the store account or the holder.

A subscriber without the event's `.identity` consent scope gets the event
without them ([`payload_without_identity`](#payload_without_identity)). A type that is not in
[`ALL`](#all) is a plugin's own event, which names people only under
[`PLUGIN_EVENT_IDENTITY_KEY`](#plugin_event_identity_key).

### payload_without_identity

```rust
pub fn payload_without_identity(
    event_type: &str,
    account_id: &str,
    payload: &str,
) -> String
```

An event's payload without who it is about.

Removes the [`identity_fields`](#identity_fields) and hides `account_id` in free text. The
keys are gone rather than `null`, so a plugin can tell "not allowed" from
"nobody".

#### Arguments

* `event_type` - The event's type.
* `account_id` - The account on the event's envelope; may be empty.
* `payload` - The payload as stored.

#### Returns

The payload to hand on. A plugin's own event whose payload is an array, a
string or a number has no key that names anyone and is handed on as it
is. A host event that is no JSON object, or text that is no JSON, cannot
be read for names and becomes an empty object.

## Constants

### BOOK_QUEUED

```rust
pub const BOOK_QUEUED: &str = "book_queued";
```

A book is waiting to be downloaded.

### BOOK_DOWNLOAD_STARTED

```rust
pub const BOOK_DOWNLOAD_STARTED: &str = "book_download_started";
```

The download of a book began.

### BOOK_ACQUIRED

```rust
pub const BOOK_ACQUIRED: &str = "book_acquired";
```

A book's files are in the library, from a store, an upload or a storage
intake. Published once per arrival: a write that repeats one already
announced publishes nothing.

### BOOK_ACQUIRE_FAILED

```rust
pub const BOOK_ACQUIRE_FAILED: &str = "book_acquire_failed";
```

The last attempt to download a book failed (payload `reason`).

### BOOK_ACQUIRE_RESET

```rust
pub const BOOK_ACQUIRE_RESET: &str = "book_acquire_reset";
```

A book is back to not downloaded, for example because its files are gone.

### EDITION_LINKED

```rust
pub const EDITION_LINKED: &str = "edition_linked";
```

An edition is new here: a listing that names it was read for the first
time.

### EDITION_UPDATED

```rust
pub const EDITION_UPDATED: &str = "edition_updated";
```

What the library knows about an edition changed, such as its credits or
its work.

### HOLDING_ADDED

```rust
pub const HOLDING_ADDED: &str = "holding_added";
```

An account, branch or patron holds a listing it did not hold before.

### HOLDING_REMOVED

```rust
pub const HOLDING_REMOVED: &str = "holding_removed";
```

A holder no longer holds a listing.

### HOLDING_ACCESS_ENDED

```rust
pub const HOLDING_ACCESS_ENDED: &str = "holding_access_ended";
```

The store ended a holder's access to a listing it still holds, such as a
membership title leaving the catalog.

### HOLDING_ACCESS_RESTORED

```rust
pub const HOLDING_ACCESS_RESTORED: &str = "holding_access_restored";
```

The store gave a holder back the access it had ended.

### WISHLIST_ADDED

```rust
pub const WISHLIST_ADDED: &str = "wishlist_added";
```

Someone wished for a book, or opened a wish again that had been removed.

### WISHLIST_UPDATED

```rust
pub const WISHLIST_UPDATED: &str = "wishlist_updated";
```

An open wish changed: it now names another recording or work, or the
stores that sell it and their prices were looked up.

### WISHLIST_REMOVED

```rust
pub const WISHLIST_REMOVED: &str = "wishlist_removed";
```

A wish was withdrawn, or deleted with its user.

### FOLLOW_ADDED

```rust
pub const FOLLOW_ADDED: &str = "follow_added";
```

Someone follows a series, author or narrator they did not follow before.

### FOLLOW_UPDATED

```rust
pub const FOLLOW_UPDATED: &str = "follow_updated";
```

Someone changed how they follow a series, author or narrator.

### FOLLOW_REMOVED

```rust
pub const FOLLOW_REMOVED: &str = "follow_removed";
```

Someone stopped following a series, author or narrator.

### PROGRESS_STARTED

```rust
pub const PROGRESS_STARTED: &str = "progress_started";
```

A patron starts a book.

### PROGRESS_UPDATED

```rust
pub const PROGRESS_UPDATED: &str = "progress_updated";
```

A listening or reading session ended, or progress was set outright. The
position reports of a session that goes on publish nothing.

### PROGRESS_FINISHED

```rust
pub const PROGRESS_FINISHED: &str = "progress_finished";
```

A patron reached the end of a book, or marked it finished.

### PROGRESS_SYNCED

```rust
pub const PROGRESS_SYNCED: &str = "progress_synced";
```

A sync with another server changed how far someone got in a stored row,
or which book or person the row names.

Payload: `provider` (the integration that synced) and `identityIds` (the
portal identities whose rows changed, before or after; rows not tied to
an identity are not listed).

### READING_STATUS_CHANGED

```rust
pub const READING_STATUS_CHANGED: &str = "reading_status_changed";
```

A patron moved a book to another reading shelf, or took it off its shelf.

### RATING_SAVED

```rust
pub const RATING_SAVED: &str = "rating_saved";
```

A patron rated a book or changed their rating.

### RATING_REMOVED

```rust
pub const RATING_REMOVED: &str = "rating_removed";
```

A patron cleared their rating of a book.

### REVIEW_SAVED

```rust
pub const REVIEW_SAVED: &str = "review_saved";
```

A patron wrote or edited a review. The payload never carries its text.

### REVIEW_REMOVED

```rust
pub const REVIEW_REMOVED: &str = "review_removed";
```

A patron deleted their review of a book.

### INGEST_BATCH_FINISHED

```rust
pub const INGEST_BATCH_FINISHED: &str = "ingest_batch_finished";
```

An upload or storage intake batch reached a final state (payload
`batchId`, `state`, `source`, `intakeInstance`, `detail`).

### ALL

```rust
pub const ALL: [&str; 27] = _;
```

Every event type above, in the order the documentation lists them.

### PLUGIN_EVENT_IDENTITY_KEY

```rust
pub const PLUGIN_EVENT_IDENTITY_KEY: &str = "identity";
```

Top-level payload key a plugin puts everything under that says who its
own event is about.
