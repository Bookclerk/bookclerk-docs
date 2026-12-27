# bookclerk_demo_seed

Sample data for the hosted demo's library.

A demo visitor lands in a library of their own, as its Owner. An empty
library shows little of what Bookclerk does with more than one person, so
before bookclerkd starts, the demo image runs this crate's binary once to
add a second library user, Sam, who:

- has an account at each storefront the image ships (Audible, Libro.fm,
  Chirp and GraphicAudio), with well-known audiobooks from each already in
  the library;
- keeps a wishlist;
- owns a branch, "sams-nas", that shared part of its catalog and then
  went offline (its last heartbeat is days old).

Both have been listening ([`listening::seed_listening`](listening.md#seed_listening)), so Stats has
something to count and Discover something to go by.

It also adds the visitor's own Owner account ([`seed_visitor`](#seed_visitor)); the
bake then queues the visitor's Discover fetch ([`queue_visitor_fetch`](#queue_visitor_fetch)),
so a baked image already holds the visitor's shelves and a container
only has to sign the visitor in.

The titles are real audiobooks. Before seeding, the binary looks each one
up in its storefront's public catalog through the storefront plugin, the
search Discover uses, then fetches the matched title's full record (the
details call title dialogs use), and the seed writes the record the store
returned:
its product id, cover art, description and the rest, as a scan and
enrichment would. A title whose lookup fails (store unreachable, no
confident match) keeps the fields listed here under a made-up product id
prefixed `demo-`, so the demo still starts without the stores.

Everything is written through the library store and the branch catalog
code the daemon uses, never raw SQL, so the seed follows the schema of
the commit it is built from. Nothing here signs in: Sam has no password
and no claim ticket, the visitor's only password is the public one the
bake passes in [`VISITOR_PASSWORD_ENV`](#visitor_password_env) and it gets no ticket or
session, the store accounts
hold no tokens, and the branch's credential keys are placeholders that
never verify a signature.

| Item | Kind | Summary |
| --- | --- | --- |
| [`Storefront`](#storefront) | struct | A storefront the demo image ships, by its plugin id (`plugin.toml` `id`). |
| [`Lookup`](#lookup) | struct | One title to look up in a storefront's public catalog. |
| [`SeedReport`](#seedreport) | struct | What `seed` wrote, for the log and for tests. |
| [`JobLimits`](#joblimits) | struct | How many jobs the library's queue admits, from the `[jobs]` settings bookclerkd will run with. |
| [`SeedStart`](#seedstart) | enum | Whether `seed` starts from nothing or finishes an interrupted run. |
| [`Seeded`](#seeded) | enum | Outcome of `seed`. |
| [`Mode`](#mode) | enum | What one run of the seed binary does, from its command line. |
| [`VisitorSeeded`](#visitorseeded) | enum | What `seed_visitor` did. |
| [`committed_records`](#committed_records) | function | The committed storefront records (`records.json`) for the current sample titles; entries for titles no longer sampled are dropped. |
| [`parse_records`](#parse_records) | function | Parses a records file: a JSON object from `Lookup::key` to a catalog record, keeping only keys of current sample titles. |
| [`merge_records`](#merge_records) | function | Live lookups over the committed records: a title the live lookup found keeps that record, and one it missed falls back to `committed` unless a live record already holds that product id, so a stale committed record never pushes out a fresh one. No two titles share a product id. |
| [`records_json`](#records_json) | function | `records` as the pretty-printed JSON `records.json` holds, one key per title in sorted order, so a refresh diffs cleanly. |
| [`pending_records`](#pending_records) | function | The records an interrupted seed was writing, or `None` when no seed was interrupted. |
| [`begin_seed`](#begin_seed) | function | Records that a seed with `records` is starting (`pending_records`). |
| [`finish_seed`](#finish_seed) | function | Records that the seed `begin_seed` started has written everything. |
| [`lookups`](#lookups) | function | Every title the seed writes, as catalog lookups: the library, the branch and the wishlist. |
| [`search_query`](#search_query) | function | The catalog search text for `lookup`: the title up to any `(…)` part, then the author's surname. |
| [`best_match`](#best_match) | function | The search hit that is the wanted title by the wanted author, or `None`. |
| [`distinct_records`](#distinct_records) | function | `records` without entries whose product id another title already took, so two sample titles never become one book (the first, in `lookups` order, keeps it). |
| [`seed`](#seed) | function | Adds the sample library user, their books, wishlist and offline branch. |
| [`with_details`](#with_details) | function | Replaces a search hit with its storefront's full catalog record (the details call Discover makes for title dialogs), so a store whose search rows are lean, such as Libro.fm, still seeds a description, publisher, genres and price. |
| [`seed_visitor`](#seed_visitor) | function | Adds the demo visitor's Owner account, so a bake can prepare the visitor's shelves before the image ships (`queue_visitor_fetch`). |
| [`queue_visitor_fetch`](#queue_visitor_fetch) | function | Queues the visitor's Discover candidate fetch (`--queue-visitor-fetch`). |
| [`parse_mode`](#parse_mode) | function | Parses the seed binary's arguments into a `Mode`. |
| [`clear_install_files`](#clear_install_files) | function | Deletes the files a seeded files dir holds that every demo container must make for itself, so the dir can be baked into the image. |
| [`finish_install_files`](#finish_install_files) | function | Stops every plugin guest this process started, then clears the per-install files (`clear_install_files`). |
| [`deploy_on_node`](#deploy_on_node) | function | Deploys a plugin's default instance on `node_id` as the operator, as `plugins deploy` does; an instance already present is left alone. |
| [`configure_store`](#configure_store) | function | Gives the observability store's default instance `STORE_SETTINGS` and turns observability on with traces, as `bookclerk plugins config set` and `bookclerk observability set` would. Logs and metrics keep their defaults (on), and every signal goes to the store. |
| [`StoreRecords`](#storerecords) | type alias | Storefront records found for the sample titles, by `Lookup::key`. |
| [`SAMPLE_LOGIN`](#sample_login) | constant | Login name of the sample library user. A library that has it, and no `PENDING_RECORDS` file beside it, is fully seeded. |
| [`VISITOR_LOGIN`](#visitor_login) | constant | Login name of the demo visitor, the library's Owner. The Worker signs each visitor in as this user (`tools/demo/src/lifecycle.ts`). |
| [`VISITOR_NAME`](#visitor_name) | constant | Display name of the demo visitor. |
| [`VISITOR_PASSWORD_ENV`](#visitor_password_env) | constant | The environment variable that carries the demo visitor's password to the seed. The bake (`packaging/demo/bake-seed.sh`) sets it for the seed run only; without it the seed adds no visitor and the Worker bootstraps the Owner at boot instead. |
| [`STOREFRONTS`](#storefronts) | constant | Every storefront Sam has an account at, in the order the accounts are added. |
| [`OBSERVABILITY_STORE`](#observability_store) | constant | The observability store's manifest id. Only the bake enables it (the Worker does not: without `STORE_SETTINGS` it would wait for a bucket the demo has no destination for), so a demo built without it runs as before. |
| [`STORE_SETTINGS`](#store_settings) | constant | Settings the demo's store runs with, sized for a 1 GiB container that lives 30 minutes: records stay in memory (the demo has no storage destination, so acquire stays impossible), 8 MiB per signal, no file cache, and a query holds at most 32 MiB of records. |
| [`SAMPLE_BRANCH`](#sample_branch) | constant | Node id of Sam's offline branch. |
| [`PENDING_RECORDS`](#pending_records-1) | constant | Name of the file, beside the library, that holds the storefront records of a seed that has not finished. It is written before the first sample row and removed after the last, so a seed that finds one was interrupted. |

## Modules

- [`covers`](covers.md): Baking the covers a new demo session shows into the image's cover cache.
- [`listening`](listening.md): What Sam and the visitor listened to in the weeks before the demo.
- [`pages`](pages.md): Baking the text and pictures of the pages a visitor opens from a book: its authors and its series.

## Structs

### Storefront

```rust
pub struct Storefront {
    pub id: &'static str,
    pub label: &'static str,
}
```

A storefront the demo image ships, by its plugin id (`plugin.toml` `id`).

**Fields**

- `id`: Plugin id the host enrolls the storefront under (its alias).
- `label`: Name shown on Sam's account for it.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Ord`, `PartialEq`, `PartialOrd`

### Lookup

```rust
pub struct Lookup {
    pub key: &'static str,
    pub store: &'static str,
    pub title: &'static str,
    pub author: &'static str,
}
```

One title to look up in a storefront's public catalog.

**Fields**

- `key`: Key the record is stored under in [`StoreRecords`](#storerecords).
- `store`: Plugin id ([`Storefront::id`](#storefront)) of the storefront to search.
- `title`: Title to search for and match.
- `author`: Author the matching record must list.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### SeedReport

```rust
pub struct SeedReport {
    pub user_id: i64,
    pub books: usize,
    pub branch_titles: u64,
    pub wishlist: usize,
}
```

What [`seed`](#seed) wrote, for the log and for tests.

**Fields**

- `user_id`: Library user id of Sam.
- `books`: Books added from Sam's store accounts.
- `branch_titles`: Titles Sam's branch shared.
- `wishlist`: Wishlist items added for Sam.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### JobLimits

```rust
pub struct JobLimits {
    pub max_pending: i64,
    pub max_attempts: i64,
}
```

How many jobs the library's queue admits, from the `[jobs]` settings
bookclerkd will run with.

**Fields**

- `max_pending`: Cap on pending plus running jobs.
- `max_attempts`: Claims a job gets before a failure is final.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Enums

### SeedStart

```rust
pub enum SeedStart {
    Fresh,
    Resume,
}
```

Whether [`seed`](#seed) starts from nothing or finishes an interrupted run.

**Variants**

- `Fresh`: No run was interrupted: a library that has Sam is complete, and is
  left alone.
- `Resume`: An earlier run stopped part way ([`pending_records`](#pending_records) found its
  records): whatever it did not write is added, and what it did write
  is kept.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Seeded

```rust
pub enum Seeded {
    Wrote(SeedReport),
    AlreadySeeded,
}
```

Outcome of [`seed`](#seed).

**Variants**

- `Wrote`: The sample data was written.
- `AlreadySeeded`: The library already has the sample user; nothing was written.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Mode

```rust
pub enum Mode {
    Seed,
    WriteRecords(PathBuf),
    BakeFinish,
    ListCovers(PathBuf),
    QueueVisitorFetch,
    FillPages,
    BakeCovers { list: PathBuf, base: String },
}
```

What one run of the seed binary does, from its command line.

**Variants**

- `Seed`: No arguments: seed the library.
- `WriteRecords`: `--write-records <path>`: look the sample titles up and write the
  records found to the path, seeding nothing.
- `BakeFinish`: `--bake-finish`: turn the seeded files dir into the template a demo
  image ships (`packaging/demo/bake-seed.sh`), removing every secret
  and runtime file a container must make for itself.
- `ListCovers`: `--list-covers <path>`: write the cover URLs a new session's first
  pages can show to the path, one per line ([`covers::cover_urls`](covers.md#cover_urls)).
  Run with bookclerkd stopped.
- `QueueVisitorFetch`: `--queue-visitor-fetch`: queue the visitor's Discover candidate fetch
  ([`queue_visitor_fetch`](#queue_visitor_fetch)) and print its subject key. Run with
  bookclerkd stopped, after Sam's fetch has finished.
- `FillPages`: `--fill-pages`: read the store text and pictures of the seeded
  books' authors and series ([`pages::fill_pages`](pages.md#fill_pages)). Run with
  bookclerkd stopped, after the seed.
- `BakeCovers`: `--bake-covers <path> <base-url>`: request each cover listed in the
  path from the bookclerkd at the base URL, so the bake's cover cache
  holds them ([`covers::warm`](covers.md#warm)).
  - `list`: The list `--list-covers` wrote.
  - `base`: bookclerkd's address, such as `http://127.0.0.1:8787`.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### VisitorSeeded

```rust
pub enum VisitorSeeded {
    Wrote { user_id: i64 },
    HasOwner,
}
```

What [`seed_visitor`](#seed_visitor) did.

**Variants**

- `Wrote`: The visitor's Owner account was added.
  - `user_id`: Library user id of the visitor.
- `HasOwner`: The library already has an Owner; nothing was written.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### committed_records

```rust
pub fn committed_records() -> Result<StoreRecords>
```

The committed storefront records (`records.json`) for the current
sample titles; entries for titles no longer sampled are dropped.

#### Errors

Returns an error when `records.json` is not a JSON object of catalog
records.

### parse_records

```rust
pub fn parse_records(json: &str) -> Result<StoreRecords>
```

Parses a records file: a JSON object from [`Lookup::key`](#lookup) to a catalog
record, keeping only keys of current sample titles.

#### Errors

Returns an error when `json` is not such an object.

### merge_records

```rust
pub fn merge_records(live: StoreRecords, committed: StoreRecords) -> StoreRecords
```

Live lookups over the committed records: a title the live lookup found
keeps that record, and one it missed falls back to `committed` unless a
live record already holds that product id, so a stale committed record
never pushes out a fresh one. No two titles share a product id.

### records_json

```rust
pub fn records_json(records: &StoreRecords) -> Result<String>
```

`records` as the pretty-printed JSON `records.json` holds, one key per
title in sorted order, so a refresh diffs cleanly.

#### Errors

Returns an error when a record cannot be serialized.

### pending_records

```rust
pub fn pending_records(files_dir: &Path) -> Result<Option<StoreRecords>>
```

The records an interrupted seed was writing, or `None` when no seed was
interrupted.

The next run must use these rather than look the titles up again: the
storefronts may answer differently, and a title seeded under one product
id would be added a second time under another.

#### Errors

Returns an error when the file exists but cannot be read or parsed.

### begin_seed

```rust
pub fn begin_seed(files_dir: &Path, records: &StoreRecords) -> Result<()>
```

Records that a seed with `records` is starting ([`pending_records`](#pending_records)).

The file appears whole or not at all: it is written under another name
and renamed, so an interruption never leaves half of one.

#### Errors

Returns an error when the file cannot be written.

### finish_seed

```rust
pub fn finish_seed(files_dir: &Path) -> Result<()>
```

Records that the seed [`begin_seed`](#begin_seed) started has written everything.

#### Errors

Returns an error when the file cannot be removed.

### lookups

```rust
pub fn lookups() -> Vec<Lookup>
```

Every title the seed writes, as catalog lookups: the library, the
branch and the wishlist.

### search_query

```rust
pub fn search_query(lookup: &Lookup) -> String
```

The catalog search text for `lookup`: the title up to any `(…)` part,
then the author's surname.

GraphicAudio's catalog search finds a title only from its plain words:
punctuation or an author name makes it fall back to an alphabetical
listing of the whole catalog. Its query is the title's words alone.

### best_match

```rust
pub fn best_match<'a>(
    lookup: &Lookup,
    hits: &'a [CatalogHit],
    now: DateTime<Utc>,
) -> Option<&'a CatalogHit>
```

The search hit that is the wanted title by the wanted author, or `None`.

A hit that lists authors must list the wanted one (same surname and
first initial). A GraphicAudio hit without authors is judged on its
title alone, because that store never returns them; any other store's
authorless hit is refused. Among
matching hits the closest title wins, then one already released (a
pre-order of a new recording is not the edition a listener owns, by
`now`), then the store's own ranking.

### distinct_records

```rust
pub fn distinct_records(records: StoreRecords) -> StoreRecords
```

`records` without entries whose product id another title already took,
so two sample titles never become one book (the first, in
[`lookups`](#lookups) order, keeps it).

### seed

```rust
pub async fn seed(
    store: &LibraryStore,
    start: SeedStart,
    library_id: &str,
    plugin_keys: &BTreeMap<&str, String>,
    records: &StoreRecords,
    when: DateTime<Utc>,
) -> Result<Seeded>
```

Adds the sample library user, their books, wishlist and offline branch.

Runs once on a fresh demo library, before bookclerkd starts. A library
that already has [`SAMPLE_LOGIN`](#sample_login) is left alone, so running it twice
changes nothing, unless `start` says the earlier run was interrupted.
Every step then finds what that run wrote and adds only what is missing,
as long as `records` are the ones it used: a title given another record
would be another listing, so another book.

#### Arguments

* `store` - The open library.
* `start` - Whether an earlier run was interrupted.
* `library_id` - The library id, recorded on the branch's node row.
* `plugin_keys` - PluginKey of each enrolled storefront, by plugin id
  ([`Storefront::id`](#storefront)). A storefront missing from it gets no account and
  its titles are left out, so an image without one still gets the rest.
* `records` - Storefront records for the titles, by [`Lookup::key`](#lookup)
  (pass them through [`distinct_records`](#distinct_records)). A title without one keeps
  the fields listed in this crate.
* `when` - The time the library was seeded; purchase dates and the
  branch's last heartbeat count back from it.

#### Returns

What was written, or [`Seeded::AlreadySeeded`](#seeded).

#### Errors

Returns an error when a write fails or the branch catalog refuses the
branch, which means the library code changed what makes a branch trusted.

### with_details

```rust
pub async fn with_details<F, Fut>(
    details: F,
    hit: CatalogHit,
    deadline: Instant,
) -> CatalogHit
where
    F: FnOnce(String) -> Fut,
    Fut: Future<Output = Result<Option<CatalogHit>>>,
```

Replaces a search hit with its storefront's full catalog record (the
details call Discover makes for title dialogs), so a store whose search
rows are lean, such as Libro.fm, still seeds a description, publisher,
genres and price.

#### Arguments

* `details` - The storefront's catalog-detail lookup for a product id
  (the source's `catalog_detail`); only this call is made.
* `hit` - The search row [`best_match`](#best_match) chose.
* `deadline` - When the lookup budget runs out.

#### Returns

The full record under `hit`'s product id, or `hit` unchanged when the
details call fails, times out, finds nothing, or returns a different
product than the search matched (neither the same product id nor the
same ISBN).

### seed_visitor

```rust
pub async fn seed_visitor(store: &LibraryStore, password: &str) -> Result<VisitorSeeded>
```

Adds the demo visitor's Owner account, so a bake can prepare the
visitor's shelves before the image ships ([`queue_visitor_fetch`](#queue_visitor_fetch)).

Every demo session signs its visitor in as this Owner. Without it in
the template, each container made the account at boot, which changed
the library's membership (so Sam's baked feed was ranked again), and
then fetched, embedded and ranked the visitor's whole Discover pool
while the visitor waited. The account carries no secret: its password
is the public one the banner shows ([`VISITOR_PASSWORD_ENV`](#visitor_password_env)), and no
ticket or session is minted here (a template must hold none).

#### Arguments

* `store` - The open library.
* `password` - The visitor's public password.

#### Returns

[`VisitorSeeded::Wrote`](#visitorseeded), or [`VisitorSeeded::HasOwner`](#visitorseeded) when an Owner
already exists.

#### Errors

Returns an error when a write fails.

### queue_visitor_fetch

```rust
pub async fn queue_visitor_fetch(
    store: &LibraryStore,
    limits: JobLimits,
) -> Result<String>
```

Queues the visitor's Discover candidate fetch (`--queue-visitor-fetch`).

The bake runs it after Sam's fetch has finished, so the visitor's fetch
reads Sam's store answers from the day's call cache, where a cached
answer costs none of the fetch's call budget, and spends its budget on
calls Sam did not make. That is the pool a container used to fetch at
boot; fetched together with Sam's, both share one cold cache and the
visitor's pool came out about half the size.

#### Arguments

* `store` - The open library.
* `limits` - The job queue's limits.

#### Returns

The visitor's Discover subject key (`user:<id>`), which the bake looks
for in the job list.

#### Errors

Returns an error when the library has no visitor, a read or write
fails, or the queue refuses the fetch.

### parse_mode

```rust
pub fn parse_mode(args: impl Iterator<Item = String>) -> Result<Mode>
```

Parses the seed binary's arguments into a [`Mode`](#mode).

#### Arguments

* `args` - The command-line arguments after the program name.

#### Returns

The mode the arguments ask for.

#### Errors

Returns an error for any other argument, a missing path, or an extra
argument.

### clear_install_files

```rust
pub fn clear_install_files(files_dir: &Path, cache_dir: &Path) -> Result<()>
```

Deletes the files a seeded files dir holds that every demo container
must make for itself, so the dir can be baked into the image.

Removes `master.key` (the first daemon of each container mints and wraps
its own), the URL-signing keys of the covers and samples caches
(`covers/token.key` and `samples/token.key` under the cache dir), `logs/`, each plugin's `session-*` dirs under
`plugin-state/`, any joined library's plugin state
(`plugin-state/link-*`), empty SQLite side files, and the WAL index
(`library.db-shm`, which is meaningless without a WAL). Anything already absent
counts as removed.

#### Arguments

* `files_dir` - The seeded `$BOOKCLERK_FILES_DIR`.
* `cache_dir` - Its cache dir (`paths.cache_dir`).

#### Errors

Returns an error when a file cannot be removed, or when the rollback
journal or the WAL still holds data: it would carry writes the copied
`library.db` cannot see, so bookclerkd must stop first.

### finish_install_files

```rust
pub async fn finish_install_files(
    files_dir: &Path,
    cache_dir: &Path,
    grace: Duration,
) -> Result<()>
```

Stops every plugin guest this process started, then clears the
per-install files ([`clear_install_files`](#clear_install_files)).

The database guest checkpoints its WAL and closes the library only when
it is stopped, so the SQLite side files are checked after that.

#### Arguments

* `files_dir` - The seeded `$BOOKCLERK_FILES_DIR`.
* `cache_dir` - Its cache dir (`paths.cache_dir`).
* `grace` - Longest to wait for the guests to stop.

#### Errors

Returns an error when a guest is still running once `grace` has passed,
or when [`clear_install_files`](#clear_install_files) fails.

### deploy_on_node

```rust
pub async fn deploy_on_node(store: &LibraryStore, node_id: &str, key: &str) -> Result<()>
```

Deploys a plugin's default instance on `node_id` as the operator, as
`plugins deploy` does; an instance already present is left alone.

See [`configure_store`](#configure_store) for the observability store's settings.

#### Arguments

* `store` - The library.
* `node_id` - The node the instance should run on (this host's).
* `key` - The plugin's canonical key.

#### Errors

Returns an error when the plugin has no default instance, the scheduler
manages it, or a deployment write fails or races another writer.

### configure_store

```rust
pub async fn configure_store(store: &LibraryStore, key: &str) -> Result<()>
```

Gives the observability store's default instance [`STORE_SETTINGS`](#store_settings) and
turns observability on with traces, as `bookclerk plugins config set`
and `bookclerk observability set` would. Logs and metrics keep their
defaults (on), and every signal goes to the store.

#### Arguments

* `store` - The library.
* `key` - The store plugin's canonical key.

#### Errors

Returns an error when the plugin has no pinned schema or default
instance, a setting does not fit the schema, or a write fails or races
another writer.

## Type aliases

### StoreRecords

```rust
pub type StoreRecords = BTreeMap<&'static str, CatalogHit>;
```

Storefront records found for the sample titles, by [`Lookup::key`](#lookup).

## Constants

### SAMPLE_LOGIN

```rust
pub const SAMPLE_LOGIN: &str = "sam";
```

Login name of the sample library user. A library that has it, and no
[`PENDING_RECORDS`](#pending_records-1) file beside it, is fully seeded.

### VISITOR_LOGIN

```rust
pub const VISITOR_LOGIN: &str = "demo";
```

Login name of the demo visitor, the library's Owner. The Worker signs
each visitor in as this user (`tools/demo/src/lifecycle.ts`).

### VISITOR_NAME

```rust
pub const VISITOR_NAME: &str = "Demo visitor";
```

Display name of the demo visitor.

### VISITOR_PASSWORD_ENV

```rust
pub const VISITOR_PASSWORD_ENV: &str = "BOOKCLERK_DEMO_VISITOR_PASSWORD";
```

The environment variable that carries the demo visitor's password to the
seed. The bake (`packaging/demo/bake-seed.sh`) sets it for the seed run
only; without it the seed adds no visitor and the Worker bootstraps the
Owner at boot instead.

The password is public: the demo banner shows it so the visitor can
elevate in Settings, and the Worker refuses every password sign-in
route. The bake's value must match `VISITOR_PASSWORD` in
`tools/demo/src/lifecycle.ts` (a test reads both files).

### STOREFRONTS

```rust
pub const STOREFRONTS: [Storefront; 4] = _;
```

Every storefront Sam has an account at, in the order the accounts are added.

### OBSERVABILITY_STORE

```rust
pub const OBSERVABILITY_STORE: &str = "store";
```

The observability store's manifest id. Only the bake enables it (the
Worker does not: without [`STORE_SETTINGS`](#store_settings) it would wait for a bucket
the demo has no destination for), so a demo built without it runs as
before.

### STORE_SETTINGS

```rust
pub const STORE_SETTINGS: [(&str, &str); 4] = _;
```

Settings the demo's store runs with, sized for a 1 GiB container that
lives 30 minutes: records stay in memory (the demo has no storage
destination, so acquire stays impossible), 8 MiB per signal, no file
cache, and a query holds at most 32 MiB of records.

### SAMPLE_BRANCH

```rust
pub const SAMPLE_BRANCH: &str = "sams-nas";
```

Node id of Sam's offline branch.

### PENDING_RECORDS

```rust
pub const PENDING_RECORDS: &str = ".demo-seed-records.json";
```

Name of the file, beside the library, that holds the storefront records
of a seed that has not finished. It is written before the first sample
row and removed after the last, so a seed that finds one was interrupted.
