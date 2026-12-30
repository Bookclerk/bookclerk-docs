# Rust plugin SDK

This page shows how to write a Bookclerk plugin in Rust with
`bookclerk-plugin-sdk` (`api_version = 3`). A Rust plugin is a native
guest, a binary the host runs in its own jail, or a workerd guest when
compiled to Wasm with the SDK's `workerd` glue. Depend on this crate
alone, never on `bookclerk-plugin-host`, which pulls in the host's
internals.

## Install

```toml
[dependencies]
bookclerk-plugin-sdk = { git = "https://github.com/Bookclerk/bookclerk", package = "bookclerk-plugin-sdk" }
# Database guests also need:
# bookclerk-plugin-sdk = { …, features = ["db"] }
```

| Feature | Purpose |
| --- | --- |
| *(default)* | The Cap'n Proto guest runner, fetch and upload path helpers, the browser sign-in checks (`sign_in`), and the ABI re-exports |
| `db` | SeaORM to Workers RPC DTO helpers for database guests |
| `http` | Native HTTPS through the workerd socket proxy |

## Author model

A native guest implements `PluginWorker` (`describe`, and
`open(invocation, bindings) -> Entrypoints`) and calls `serve`, the
stdin and stdout Cap'n Proto runner. The entrypoints it returns are the
same named entrypoints the other SDKs export as classes: storefront,
storage, remote library, database adapter, CLI, OIDC, metadata, covers,
metadata files, notifier, guided setup (`provisioning`), observability
destination and model plugin (`ai`). In a guided setup run, `invocation.purpose` is `Provision` and
`open` returns only `provisioning`; see
[Guided setup](../../abi.md#guided-setup-provisioning). The
crate root re-exports the DTOs and helpers a guest needs; prefer
`use bookclerk_plugin_sdk::…` over reaching into submodules.

Identity (`apiVersion`, `id`, capabilities) comes from `plugin.toml`;
`describe` only refines `displayName` and similar fields.

A `[[databases]]` binding is taken from the `open` bindings with
`DatabaseBinding::take_named_from_bindings` and used as on D1
(`prepare`, `bind`, `all`, `first`, `batch`). Its `limits()` returns the
session's `DbCapabilities`; `all()` reads through the session's streamed
budget when it advertises one, `iterate()` walks the same read one row at
a time without holding the whole result, `chunk()` splits a long statement list
into batches that each fit one request, and `write_chunks()` commits those
batches resumably. Any cap that is hit is a
`PluginError` with `PluginErrorCode::LimitExceeded` and a typed `limit()`;
see [Working within database limits](../../database-limits.md). A guest's
tests open the same binding with `bookclerk_db_testkit::BindingDatabase`
under `bookclerk_db_testkit::selected_profile()`, so `bookclerk-plugin test .`
runs them under every profile (see
[Testing against the limits](../../database-limits.md#testing-against-the-limits)).

A `[[buckets]]` binding is taken with `Bindings::take_named_bucket` and
used through the `Destination` trait. In tests,
`bookclerk_plugin_sdk::testkit::test_buckets` makes an in-memory
`TestBucket` for each `[[buckets]]` row, with the host's key rules and
refusals:

```rust
let buckets = test_buckets(include_str!("../plugin.toml"))?;
let mut bindings = Bindings::from_values(BindingValues::default());
bindings.buckets = buckets.iter().map(|(name, b)| b.binding(name)).collect();
// Open the plugin with `bindings`, then check what it stored.
assert!(buckets["FILES"].snapshot().contains_key("logs/a.parquet"));
```

`fail_next(op, error)` makes one call fail; see
[Testing with buckets](../../abi.md#testing-with-buckets).

A storefront's `scan` can hand its paging to `scan_page(&params, fetch)`,
which slices the store's own pages into replies the host accepts; see
[Paged scans](../../abi.md#paged-scans).
[`examples/plugins-echo-native-rust`](../../../../examples/plugins-echo-native-rust)
does all of this end to end in its `notes` table.

## The socket proxy

A native guest has no ambient network. It receives an inherited link
(`fd:<n>` on Unix, `handle:<n>` on Windows) in `BOOKCLERK_SOCKET_PROXY`
and multiplexes CONNECT streams over it with the `mux` module; `net`
opens mediated TCP sockets, the equivalent of Workers `connect()`, and
the `http` feature puts an HTTPS client on top. Only hosts the plugin's
`[capabilities.network]` grants name are reachable.

Like a Workers `fetch`, the client handles compression for the plugin. A
request that sets no `Accept-Encoding` of its own offers `gzip, deflate,
br`, and an answer in one of those codings comes back decoded, without its
`Content-Encoding` and `Content-Length`. An answer in any other coding is
left as the server sent it. `ClientBuilder::no_gzip` turns both off, for a
server that refuses requests offering compression.

A protocol that starts in the clear and upgrades (SMTP's `STARTTLS`) or
speaks TLS without HTTP takes the socket with `Socket::into_stream` and
calls `http::start_tls(hostname, stream)`, which checks the server's
certificate against the Mozilla roots. Workerd plugins get the same
behavior from the TypeScript and Python SDKs' `connect()`. A destination the operator types
into a `network = "tcp"` setting arrives in `Bindings::network`
(`NetworkGrant`, with a `SettingGrantState` of approved, pending, unset or
invalid for each setting); the first-party email notifier reads its mail
server that way.

### Returning fetched files

`fetchTitle` returns files, not paths. Each `FetchedStream` has a stable
`key` (`[a-z0-9-]`, 1 to 64 bytes, unique, never a Windows device name such
as `con` or `com1`: `part-0001`, `whole`, `cover`),
a `role`, and a lazy `FetchBody` the host drains into its own cache, one
file at a time, in list order. `FetchBody::lazy` takes a function that
opens an `AsyncRead` on the host's first read, so a body can stream
straight from the store.

A storefront that must finish a file before handing it back (unzip,
decrypt, remux) works in `FetchScratch`, a per-title folder under the
guest's `TMPDIR`:

```rust
use bookclerk_plugin_sdk::{FetchScratch, FetchedFileRole};

let scratch = FetchScratch::open(&params)?;
let path = scratch.dir().join("book.m4b");
// ... download and decrypt into `path` ...
let file = scratch.file("whole", FetchedFileRole::Whole, &path)?;
```

`file` sets `size` and a validator holding the SHA-256 of the file's
contents, opens the file only when the host reads it, starts at the host's
resume offset (`params.resume`) when the earlier attempt's file had the
same contents, and removes the file after its last byte. The path must
resolve inside the scratch folder; a link out of it is refused. A body dropped early leaves
the file for the next attempt, and folders untouched for a day are swept.
`bookclerk_storefront::abi::into_wire_fetch` turns a storefront's
`PlainFetch` of finished files into the reply with the standard keys, and
`bookclerk_plugin_sdk::fetch::drain_fetch` drains a reply like the host in
tests, optionally cutting one file to exercise a resume.

### Large downloads

A storefront that writes a title into its fetch scratch folder should
download it with `bookclerk_plugin_sdk::download::Download` (feature
`http`) rather than reading the body into memory. It streams the body to
`<dest>.part` and, when the connection drops, stalls (no data for the idle
timeout, 60 seconds by default) or the CDN answers `408`, `429` or `5xx`,
asks again for only the missing bytes with `Range`, and `If-Range` when
the CDN sent an `ETag` or `Last-Modified`. A CDN that ignores the range
gets the whole file again; an answer for another range or a changed
length starts over, so bytes are never spliced from two versions.

```rust
use bookclerk_plugin_sdk::download::Download;

let done = Download::new()
    .expected_size(store_size) // when the store states it
    .to_file(&scratch.dir().join("book.m4b"), || http.get(&url))
    .await?;
```

The closure builds a fresh request for each attempt (URL, auth, cookies);
the download adds the range headers. `DownloadError::is_transient` tells a
failure worth another `fetchTitle` from a refusal. The decisions
themselves are the sans-IO functions in `bookclerk_plugin_sdk::resume`,
which a guest with its own HTTP stack can reuse.

> [!NOTE]
> The scratch folder for a title survives between attempts, so a
> `<dest>.part` left by a failed call resumes on the next one. The host
> resumes its own copy of each streamed file separately, through
> `params.resume`.

Older SDKs that only opened a pathname or named-pipe proxy cannot reach
the host and fail closed; rebuild guests against this SDK. Pathname,
`abstract:` and `\\.\pipe\` forms remain for tests.

## Reading store pages

A storefront that scrapes HTML reads the page with
`bookclerk_plugin_sdk::html::parse_html(text)`, the same reader as the
TypeScript SDK's `parseHtml` and the Python SDK's `html_tree`, checked
against the same vectors. It never fails: it gives an `HtmlDocument` whose
`root()` is an `HtmlElement` (`name`, `attr`, `attrs`, `classes`, `text`,
`children`, `elements`, `parent`, `ancestors`). `select(selector)` and
`select_first(selector)` find elements with tags, `*`, `.class`, `#id`,
`[attr]`, `[attr=v]`, `[attr*=v]`, `[attr^=v]`, `[attr$=v]` and
`[attr~=v]`, the descendant and `>` combinators and comma lists, and return
a `SelectorError` outside that subset; `parse_selector` parses one once for
`select_with`.

```rust
use bookclerk_plugin_sdk::html::parse_html;

let page = parse_html(r#"<ul><li class="book"><a href="/b/1">Dune</a></ul>"#);
for link in page.root().select("li.book > a")? {
    println!("{} {:?}", link.text(), link.attr("href"));
}
```

## Pushed sockets

A plugin that declares `[sockets]` (see
[Pushed sockets](../../abi.md#pushed-sockets-sockets)) receives `Sockets`
on `Bindings::sockets` in `open` and may return a `SocketHandler` on
`Entrypoints::socket_handler`. The host holds each connection, answers the
declared requests, sends a declared heartbeat and calls the handler once per message, so the plugin
process may sleep in between. The `sockets` module wraps one socket id
in `HostWebSocket` (`send_text`, `close`, `set_heartbeat`, `serialize_attachment`,
`deserialize_attachment`), the same surface the TypeScript and Python
SDKs give their handlers, and `text_heartbeat("2", "3")` builds an
automatic reply. `set_heartbeat` takes a `SocketHeartbeat` the host sends
on a timer, with `json_match` for the acknowledgements it expects.
Attachments are JSON of at most 2 KiB, so a socket reads
the same from every SDK. `SocketHandler::message` returns a `SocketMessageOk`; a remote
library sets `poll_events` when a message announced a new user, and the
host calls `poll_events` right away instead of at its next scheduled
poll. The Audiobookshelf plugin, written in TypeScript, is a worked
example of the same conversation
(`crates/bookclerk-plugins/optional/integration-audiobookshelf/src/push.ts`).

## Inbound webhooks

A plugin that declares `[[webhooks]]` (see
[Inbound webhooks](../../abi.md#inbound-webhooks-webhooks)) receives
`Webhooks` on `Bindings::webhooks` in `open` (`url`, `pull` and `ack`,
with `WebhookPullRequest` and `WebhookAckRequest`), and may return a
`WebhookHandler` on `Entrypoints::webhook_handler`, whose `delivered` the
host calls on a running guest once a request is stored. For a row with
`respond = true` the host starts a sleeping guest and calls the handler's
`respond` with a `WebhookRequest`; the `WebhookResponse` it returns goes to
the sender (see [Answering a webhook](../../abi.md#answering-a-webhook)). The SDK re-exports
these types and the `MAX_WEBHOOK_PULL_BATCH` and
`MAX_WEBHOOK_VISIBILITY_MS` limits. `bookclerk_plugin_abi::webhooks` has the checks the host applies, so a
plugin can validate a pull before sending it.

## Author tools

The `bookclerk-plugin` author CLI (`check`, `fmt`, `sync-embed`,
`package`, `smoke` and `test`) lives in the separate `bookclerk-plugin-tools`
crate, so a guest that depends on this SDK never links
`bookclerk-workerd`. Install it once, then run it from the plugin's
directory:

```bash
cargo install --git https://github.com/Bookclerk/bookclerk bookclerk-plugin-tools
cargo install --git https://github.com/Bookclerk/bookclerk bookclerk-db-testkit  # the kit `test` serves
bookclerk-plugin check .
bookclerk-plugin smoke .
bookclerk-plugin test .    # the plugin's suite under every database profile
```

Inside a Bookclerk checkout, `cargo plugin -- check <dir>` is an alias
for the same binary (`.cargo/config.toml`).

## Next steps

- [plugin.toml](../../manifest.md): declare the entrypoints the guest
  serves.
- [Entrypoints, events and the ABI](../../abi.md): every method and
  event in detail.
- [`bookclerk_plugin_abi`](../../../internals/crates/bookclerk_plugin_abi/README.md)
  and [`bookclerk_plugin_manifest`](../../../internals/crates/bookclerk_plugin_manifest/README.md):
  the ABI and manifest crates the SDK re-exports.
- [Try the Echo example](../../README.md#try-the-echo-example): complete
  native and workerd Rust plugins under `examples/`.

## Reference

The sections below are generated from the crate's source: the crate
root, with its items and re-exports, and one page per public module.

Guest-only Bookclerk plugin SDK.

For third-party Rust plugin authors of native and workerd plugins
(`api_version = 3`). Depend on this crate from a standalone plugin
workspace, not on the host `bookclerk-plugin-host` crate. The Rust SDK
guide (`docs/plugins/sdk/rust/README.md`, published with this reference)
covers the author model, the socket proxy and the author CLI; the entry
points are:

| Need | Entry point |
| --- | --- |
| Native guest (`runtime = "native"`) | [`PluginWorker`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginworker) / [`serve`](#serve) (`api_version = 3`) |
| Streamed `fetchTitle` files from a scratch folder | [`fetch::FetchScratch`](fetch.md#fetchscratch) |
| Legacy upload path | [`upload_file_path`](#upload_file_path) |
| Mediated TCP sockets | [`connect_socket`](net.md#connect) / [`net`](net.md) (Workers `connect()` equivalent) |
| Host-held WebSockets that let the plugin sleep (`[sockets]`) | [`sockets`](sockets.md) / [`HostWebSocket`](sockets.md#hostwebsocket) |
| Native HTTPS through the socket proxy | feature `http` → `http::Client` |
| Reading a store's HTML pages | [`html::parse_html`](html.md#parse_html) and its selectors |
| Resumable large downloads (store audio, archives) | feature `http` → `download::Download`; decisions in [`resume`](resume.md) |
| Browser sign-in the host serves on the library's origin | `ContentSource::login_request` (see [`protocol::SignInOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinoffer)) |
| Workerd / Wasm guests | [`workerd`](workerd.md) + npm `@bookclerk/plugin-sdk` |
| ABI DTOs / method names | [`protocol`](protocol.md) (re-exports `bookclerk-plugin-abi`) |
| Database guest session / atomic execution | feature `db` → [`database_adapter`](database_adapter/README.md) |
| In-memory `[[buckets]]` bindings for a plugin's tests | [`testkit::TestBucket`](testkit.md#testbucket) |
| Author CLI (`check` / `fmt` / `sync-embed` / `package` / `smoke`) | separate crate `bookclerk-plugin-tools` (`cargo plugin`) |

Crate-root `pub use` items are the stable import surface for guests
(describe-metadata DTOs, [`PluginError`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerror), fetch scratch helpers, tunnel
types). Prefer `use bookclerk_plugin_sdk::…` over reaching into
submodules unless you need module-level docs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ChunkCaps`](#chunkcaps) | struct | Caps `DatabaseBinding::chunk` splits a batch by when the session's limits are not to be used. |
| [`D1ExecResult`](#d1execresult) | struct | Cloudflare `D1ExecResult`. |
| [`D1Meta`](#d1meta) | struct | Cloudflare `D1Result::meta` shape. |
| [`D1Result`](#d1result) | struct | Cloudflare `D1Result` projection. |
| [`DatabaseBinding`](#databasebinding) | struct | Host-mediated typed SQL surface for plugin guests. |
| [`DatabaseBindingOptions`](#databasebindingoptions) | struct | Options for `DatabaseBinding`. |
| [`PreparedStatement`](#preparedstatement) | struct | Cloudflare-style prepared statement. |
| [`RetryToken`](#retrytoken) | struct | Explicit retry identity: reuse both `operationId` and `requestHash`. |
| [`RowStream`](#rowstream) | struct | Rows of one read, handed out one at a time (`PreparedStatement::iterate`). |
| [`WriteChunksError`](#writechunkserror) | struct | A `DatabaseBinding::write_chunks` run that failed part way. |
| [`WriteProgress`](#writeprogress) | struct | Where a `DatabaseBinding::write_chunks` run stands. |
| [`UploadFile`](#uploadfile) | struct | An open upload file received from the host for one `putFile` call. |
| [`StorePage`](#storepage) | struct | One page of a storefront's own library listing, as the plugin fetched it. |
| [`SdkError`](#sdkerror) | enum | Errors from the guest stdio loop and SDK helpers (not plugin business logic). |
| [`db_value_from_sea`](#db_value_from_sea) | function | Fallible SeaORM → `bookclerk_plugin_abi::DbValue` bridge. |
| [`proxy_rows_from_typed`](#proxy_rows_from_typed) | function | Builds SeaORM proxy rows from a typed statement result. |
| [`chunk_indexes`](#chunk_indexes) | function | Greedy split of `typed` into index runs that each fit one request. |
| [`execute_reply_to_d1_results`](#execute_reply_to_d1_results) | function | Maps a typed execute reply to Cloudflare `D1Result` per statement. |
| [`statement_result_to_d1_result`](#statement_result_to_d1_result) | function | Maps one typed statement result to Cloudflare `D1Result`. |
| [`write_chunks_operation_id`](#write_chunks_operation_id) | function | The operation id `DatabaseBinding::write_chunks` sends for the batch that starts at `offset` of the write named `key`. |
| [`upload_file_path`](#upload_file_path) | function | Resolves the local file path for a `putFile` call. |
| [`decode_json`](#decode_json) | function | Deserialize a role-method JSON argument. |
| [`encode_json`](#encode_json) | function | Serialize a role-method JSON result. |
| [`encode_atomic_result`](#encode_atomic_result) | function | Encodes an atomic result; an oversized scalar after commit is `unavailable`. |
| [`page_rows`](#page_rows) | function | Page a JSON array of rows. `limit == 0` means `MAX_LIST_PAGE`. |
| [`manifest_capabilities`](#manifest_capabilities) | function | Parses `plugin.toml` source and returns the `PluginCapabilities` a guest must advertise from `describe()`. |
| [`manifest_media`](#manifest_media) | function | Parses `plugin.toml` source and returns the `MediaSupport` a guest must advertise from `describe()`. |
| [`fd_proc_path`](#fd_proc_path) | function | Builds the OS path that refers to an open descriptor by number. |
| [`recv_passed_fd`](#recv_passed_fd) | function | Receives one file descriptor from the host side channel (SCM_RIGHTS). |
| [`scan_page`](#scan_page) | function | Answers one `scan` call from the storefront's own pages. |
| [`serve`](#serve) | function | Serves a `PluginWorker` on stdin/stdout (Cap'n Proto RPC). |
| [`Result`](#result) | type alias | Result alias for guest helpers that fail with `SdkError`. |
| [`MAX_WRITE_KEY_BYTES`](#max_write_key_bytes) | constant | Longest `key` `DatabaseBinding::write_chunks` accepts, in bytes. |
| [`PLUGIN_FD_CHANNEL`](#plugin_fd_channel) | constant | Fixed descriptor number the host leaves open for the plugin side channel. |
| [`PLUGIN_FD_CHANNEL_ENV`](#plugin_fd_channel_env) | constant | Environment variable the host *would* set to the decimal form of `PLUGIN_FD_CHANNEL`. |

## Re-exports

- [`bookclerk_paths::canonicalize`](../../../internals/crates/bookclerk_paths/README.md#canonicalize)
- [`bookclerk_plugin_abi::genre_labels`](../../../internals/crates/bookclerk_plugin_abi_wire/genre_labels.md)
- [`bookclerk_plugin_abi::GenreLabel`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#genrelabel)
- [`bookclerk_plugin_abi::GenreLabelPiece`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#genrelabelpiece)
- [`fetch::FetchScratch`](fetch.md#fetchscratch)
- [`net::connect` as `connect_socket`](net.md#connect)
- [`net::nested_native_jail_requested`](net.md#nested_native_jail_requested)
- [`net::ConnectOptions`](net.md#connectoptions)
- [`net::PluginSocket`](net.md#pluginsocket)
- [`net::SecureTransport`](net.md#securetransport)
- [`net::SocketAddress`](net.md#socketaddress)
- [`net::GUEST_IPC_DIR_ENV`](net.md#guest_ipc_dir_env)
- [`net::NESTED_NATIVE_JAIL_ENV`](net.md#nested_native_jail_env)
- [`net::OWN_USER_AGENT_HOSTS_ENV`](net.md#own_user_agent_hosts_env)
- [`net::SESSION_CHALLENGE_ENV`](net.md#session_challenge_env)
- [`net::SESSION_CHALLENGE_LEN`](net.md#session_challenge_len)
- [`net::SOCKET_PROXY_ABSTRACT_PREFIX`](net.md#socket_proxy_abstract_prefix)
- [`net::SOCKET_PROXY_ENV`](net.md#socket_proxy_env)
- [`net::SOCKET_PROXY_WRITE_ENV`](net.md#socket_proxy_write_env)
- [`net::TEST_EXTRA_CANDIDATE_ENV`](net.md#test_extra_candidate_env)
- [`net::TEST_EXTRA_CANDIDATE_WRITE_ENV`](net.md#test_extra_candidate_write_env)
- [`net::TEST_EXTRA_ENDPOINT_ENV`](net.md#test_extra_endpoint_env)
- [`net::TEST_EXTRA_ENDPOINT_WRITE_ENV`](net.md#test_extra_endpoint_write_env)
- [`net::USER_AGENT_ENV`](net.md#user_agent_env)
- [`protocol::Abridgement`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#abridgement)
- [`protocol::AccountCredential`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#accountcredential)
- [`protocol::AccountPermissionGrant`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#accountpermissiongrant)
- [`protocol::AuthenticateUserParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#authenticateuserparams)
- [`protocol::Brand`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#brand)
- [`protocol::CatalogCapabilities`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogcapabilities)
- [`protocol::CatalogDetail`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogdetail)
- [`protocol::CatalogDetailParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogdetailparams)
- [`protocol::CatalogField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogfield)
- [`protocol::CatalogHit`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cataloghit)
- [`protocol::CatalogHits`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cataloghits)
- [`protocol::CatalogSort`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogsort)
- [`protocol::ChapterKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#chapterkind)
- [`protocol::ChapterMarker`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#chaptermarker)
- [`protocol::CliArg`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliarg)
- [`protocol::CliArgKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliargkind)
- [`protocol::CliArgSpec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliargspec)
- [`protocol::CliCommandSpec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#clicommandspec)
- [`protocol::CliInvokeParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliinvokeparams)
- [`protocol::CliInvokeResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliinvokeresult)
- [`protocol::CliSchema`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#clischema)
- [`protocol::ConfigOption`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#configoption)
- [`protocol::ConfigOptionValue`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#configoptionvalue)
- [`protocol::Credit`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#credit)
- [`protocol::CreditLevel`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditlevel)
- [`protocol::CreditRole`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditrole)
- [`protocol::CreditSale`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditsale)
- [`protocol::EntityListing`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#entitylisting)
- [`protocol::EntityProfile`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#entityprofile)
- [`protocol::EventPollResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#eventpollresult)
- [`protocol::ExpandCandidatesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#expandcandidatesparams)
- [`protocol::Explicitness`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#explicitness)
- [`protocol::ExpressionKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#expressionkind)
- [`protocol::ExternalUser`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#externaluser)
- [`protocol::FeedAttribution`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedattribution)
- [`protocol::FeedDescriptor`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feeddescriptor)
- [`protocol::FeedEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedentry)
- [`protocol::FeedKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedkind)
- [`protocol::FeedList`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedlist)
- [`protocol::FeedPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedpage)
- [`protocol::FetchBody`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchbody)
- [`protocol::FetchOptions`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchoptions)
- [`protocol::FetchReader`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchreader)
- [`protocol::FetchResume`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchresume)
- [`protocol::FetchTitleParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchtitleparams)
- [`protocol::FetchedFileRole`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchedfilerole)
- [`protocol::FetchedStream`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchedstream)
- [`protocol::FinishedState`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#finishedstate)
- [`protocol::HoldingAccess`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#holdingaccess)
- [`protocol::Identifier`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#identifier)
- [`protocol::IdentifierScheme`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#identifierscheme)
- [`protocol::ListContributorParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listcontributorparams)
- [`protocol::ListDealsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listdealsparams)
- [`protocol::ListSeriesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listseriesparams)
- [`protocol::ListWantedTitlesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listwantedtitlesparams)
- [`protocol::ListeningProgress`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningprogress)
- [`protocol::ListeningSession`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsession)
- [`protocol::ListeningSessionsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsessionsparams)
- [`protocol::ListeningSessionsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsessionsresult)
- [`protocol::LoginCompleteParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#logincompleteparams)
- [`protocol::LoginParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginparams)
- [`protocol::LoginResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginresult)
- [`protocol::LoginStartResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginstartresult)
- [`protocol::MediaKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediakind)
- [`protocol::MediaSupport`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediasupport)
- [`protocol::OfferedAacProfile`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#offeredaacprofile)
- [`protocol::OfferedCodec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#offeredcodec)
- [`protocol::OriginHeader`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#originheader)
- [`protocol::OutputLocalContextDto`](../../../internals/crates/bookclerk_plugin_abi/kind.md#outputlocalcontextdto)
- [`protocol::PersonalFields`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalfields)
- [`protocol::PersonalMatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalmatch)
- [`protocol::PersonalStateChange`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalstatechange)
- [`protocol::PersonalStateEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalstateentry)
- [`protocol::PersonalTitleRef`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personaltitleref)
- [`protocol::PersonalWriteOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalwriteoutcome)
- [`protocol::PersonalWriteStatus`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalwritestatus)
- [`protocol::PlainFetch`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#plainfetch)
- [`protocol::PortalAuthMode`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#portalauthmode)
- [`protocol::PurchaseHint`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehint)
- [`protocol::PurchaseHintParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintparams)
- [`protocol::PurchaseHintResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintresult)
- [`protocol::PurchaseHintsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintsparams)
- [`protocol::PurchaseHintsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintsresult)
- [`protocol::QualityOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffer)
- [`protocol::QualityOffersParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffersparams)
- [`protocol::QualityOffersResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffersresult)
- [`protocol::RatingScale`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingscale)
- [`protocol::RatingScaleKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingscalekind)
- [`protocol::ReadFeedParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readfeedparams)
- [`protocol::ReadPersonalStateParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readpersonalstateparams)
- [`protocol::ReadPersonalStateResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readpersonalstateresult)
- [`protocol::ReadingStatus`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readingstatus)
- [`protocol::RefreshCredentialsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#refreshcredentialsparams)
- [`protocol::RefreshCredentialsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#refreshcredentialsresult)
- [`protocol::RevokeAccountParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#revokeaccountparams)
- [`protocol::ScanBook`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanbook)
- [`protocol::ScanEntitlement`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanentitlement)
- [`protocol::ScanLibraryParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanlibraryparams)
- [`protocol::ScanPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanpage)
- [`protocol::ScanParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanparams)
- [`protocol::SearchCatalogParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#searchcatalogparams)
- [`protocol::SeriesEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#seriesentry)
- [`protocol::SignInField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfield)
- [`protocol::SignInFieldKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfieldkind)
- [`protocol::SignInFieldOption`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfieldoption)
- [`protocol::SignInForm`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinform)
- [`protocol::SignInOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinoffer)
- [`protocol::SignInRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinrequest)
- [`protocol::SignInResponse`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinresponse)
- [`protocol::SourceAccount`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#sourceaccount)
- [`protocol::SourceAccounts`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#sourceaccounts)
- [`protocol::SyncListeningResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#synclisteningresult)
- [`protocol::TitleQualityOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#titlequalityoffer)
- [`protocol::WantedTitle`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wantedtitle)
- [`protocol::WantedTitles`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wantedtitles)
- [`protocol::WorkKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#workkind)
- [`protocol::WritePersonalStateParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#writepersonalstateparams)
- [`protocol::WritePersonalStateResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#writepersonalstateresult)
- [`protocol::MAX_RPC_LINE_BYTES`](protocol.md#max_rpc_line_bytes)
- [`protocol::PROTOCOL_NAME`](protocol.md#protocol_name)
- [`sockets::HostWebSocket`](sockets.md#hostwebsocket)
- [`sockets::SocketAutoResponse`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketautoresponse)
- [`sockets::SocketClosed`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketclosed)
- [`sockets::SocketConnectRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketconnectrequest)
- [`sockets::SocketFrame`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketframe)
- [`sockets::SocketFrameMatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketframematch)
- [`sockets::SocketHandler`](../../../internals/crates/bookclerk_plugin_abi/README.md#sockethandler)
- [`sockets::SocketHeader`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketheader)
- [`sockets::SocketHeartbeat`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketheartbeat)
- [`sockets::SocketInfo`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketinfo)
- [`sockets::SocketMessage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#socketmessage)
- [`sockets::Sockets`](../../../internals/crates/bookclerk_plugin_abi/README.md#sockets)
- [`bookclerk_plugin_abi::ai`](../../../internals/crates/bookclerk_plugin_abi/ai.md)
- [`bookclerk_plugin_abi::metrics_datasets`](../../../internals/crates/bookclerk_plugin_abi/metrics_datasets.md)
- [`bookclerk_plugin_abi::observability::DATA_POINT_EVENT`](../../../internals/crates/bookclerk_plugin_abi/observability.md#data_point_event)
- [`bookclerk_plugin_abi::observability::EXTRA_ROWS_REFUSED`](../../../internals/crates/bookclerk_plugin_abi/observability.md#extra_rows_refused)
- [`bookclerk_plugin_abi::observability::HOT_ROWS_AFTER_PREFIX`](../../../internals/crates/bookclerk_plugin_abi/observability.md#hot_rows_after_prefix)
- [`bookclerk_plugin_abi::observability::MAX_OBSERVABILITY_QUERY_COLUMN_BYTES`](../../../internals/crates/bookclerk_plugin_abi/observability.md#max_observability_query_column_bytes)
- [`bookclerk_plugin_abi::provision`](../../../internals/crates/bookclerk_plugin_abi/provision.md)
- [`bookclerk_plugin_abi::sign_in`](../../../internals/crates/bookclerk_plugin_abi/sign_in.md)
- [`bookclerk_plugin_abi::activity::parse_patron_id`](../../../internals/crates/bookclerk_plugin_abi/activity.md#parse_patron_id)
- [`bookclerk_plugin_abi::activity::ActivityArea`](../../../internals/crates/bookclerk_plugin_abi/activity.md#activityarea)
- [`bookclerk_plugin_abi::Activity`](../../../internals/crates/bookclerk_plugin_abi/README.md#activity)
- [`bookclerk_plugin_abi::ActivityChange`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activitychange)
- [`bookclerk_plugin_abi::ActivityChanged`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activitychanged)
- [`bookclerk_plugin_abi::ActivityEdit`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityedit)
- [`bookclerk_plugin_abi::ActivityEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityentry)
- [`bookclerk_plugin_abi::ActivityFollowKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityfollowkind)
- [`bookclerk_plugin_abi::ActivityFollowRef`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityfollowref)
- [`bookclerk_plugin_abi::ActivityKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activitykind)
- [`bookclerk_plugin_abi::ActivityOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityoutcome)
- [`bookclerk_plugin_abi::ActivityPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activitypage)
- [`bookclerk_plugin_abi::ActivityQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityquery)
- [`bookclerk_plugin_abi::ActivityRemove`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#activityremove)
- [`bookclerk_plugin_abi::BookRef`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#bookref)
- [`bookclerk_plugin_abi::CodeRedeemed`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#coderedeemed)
- [`bookclerk_plugin_abi::FinishedSet`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#finishedset)
- [`bookclerk_plugin_abi::FollowEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#followentry)
- [`bookclerk_plugin_abi::LinkCodeKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#linkcodekind)
- [`bookclerk_plugin_abi::LinkCodeMade`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#linkcodemade)
- [`bookclerk_plugin_abi::PatronEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#patronentry)
- [`bookclerk_plugin_abi::PatronLinkParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#patronlinkparams)
- [`bookclerk_plugin_abi::PatronLinkUrl`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#patronlinkurl)
- [`bookclerk_plugin_abi::PatronListParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#patronlistparams)
- [`bookclerk_plugin_abi::PatronPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#patronpage)
- [`bookclerk_plugin_abi::Patrons`](../../../internals/crates/bookclerk_plugin_abi/README.md#patrons)
- [`bookclerk_plugin_abi::PositionSet`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#positionset)
- [`bookclerk_plugin_abi::ProgressEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#progressentry)
- [`bookclerk_plugin_abi::RatingEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingentry)
- [`bookclerk_plugin_abi::RatingSet`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingset)
- [`bookclerk_plugin_abi::ReadingStatusEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readingstatusentry)
- [`bookclerk_plugin_abi::ReadingStatusSet`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readingstatusset)
- [`bookclerk_plugin_abi::RedeemCodeParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#redeemcodeparams)
- [`bookclerk_plugin_abi::ReviewEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#reviewentry)
- [`bookclerk_plugin_abi::ReviewSet`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#reviewset)
- [`bookclerk_plugin_abi::WishAdd`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wishadd)
- [`bookclerk_plugin_abi::WishEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wishentry)
- [`bookclerk_plugin_abi::LINK_CODE_CHARS`](../../../internals/crates/bookclerk_plugin_abi/README.md#link_code_chars)
- [`bookclerk_plugin_abi::LINK_CODE_LIFETIME_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#link_code_lifetime_ms)
- [`bookclerk_plugin_abi::MAX_ACTIVITY_PAGE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_activity_page)
- [`bookclerk_plugin_abi::MAX_PATRON_EXTERNAL_ID_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_patron_external_id_bytes)
- [`bookclerk_plugin_abi::MAX_PATRON_LINK_LABEL_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_patron_link_label_bytes)
- [`bookclerk_plugin_abi::byte_source_from_async_read`](../../../internals/crates/bookclerk_plugin_abi/README.md#byte_source_from_async_read)
- [`bookclerk_plugin_abi::canonical_execute_request_hash`](../../../internals/crates/bookclerk_plugin_abi/README.md#canonical_execute_request_hash)
- [`bookclerk_plugin_abi::connect_plugin`](../../../internals/crates/bookclerk_plugin_abi/README.md#connect_plugin)
- [`bookclerk_plugin_abi::database_adapter_config_from_bindings`](../../../internals/crates/bookclerk_plugin_abi/db.md#database_adapter_config_from_bindings)
- [`bookclerk_plugin_abi::decode_db_value_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#decode_db_value_bytes)
- [`bookclerk_plugin_abi::decode_execute_request_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#decode_execute_request_bytes)
- [`bookclerk_plugin_abi::decode_execute_result_reply_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#decode_execute_result_reply_bytes)
- [`bookclerk_plugin_abi::encoded_db_value_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#encoded_db_value_bytes)
- [`bookclerk_plugin_abi::encoded_execute_reply_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#encoded_execute_reply_bytes)
- [`bookclerk_plugin_abi::encoded_execute_request_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#encoded_execute_request_bytes)
- [`bookclerk_plugin_abi::encoded_execute_result_reply_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#encoded_execute_result_reply_bytes)
- [`bookclerk_plugin_abi::encoded_statement_result_bytes`](../../../internals/crates/bookclerk_plugin_abi/README.md#encoded_statement_result_bytes)
- [`bookclerk_plugin_abi::hint_result`](../../../internals/crates/bookclerk_plugin_abi/README.md#hint_result)
- [`bookclerk_plugin_abi::negotiate_rpc_features`](../../../internals/crates/bookclerk_plugin_abi/README.md#negotiate_rpc_features)
- [`bookclerk_plugin_abi::pull_byte_source_to_writer`](../../../internals/crates/bookclerk_plugin_abi/README.md#pull_byte_source_to_writer)
- [`bookclerk_plugin_abi::require_plugin_migration_apply_fits`](../../../internals/crates/bookclerk_plugin_abi/README.md#require_plugin_migration_apply_fits)
- [`bookclerk_plugin_abi::require_plugin_migration_registration`](../../../internals/crates/bookclerk_plugin_abi/README.md#require_plugin_migration_registration)
- [`bookclerk_plugin_abi::serve_plugin`](../../../internals/crates/bookclerk_plugin_abi/README.md#serve_plugin)
- [`bookclerk_plugin_abi::serve_plugin_stdio`](../../../internals/crates/bookclerk_plugin_abi/README.md#serve_plugin_stdio)
- [`bookclerk_plugin_abi::sql_payload_bytes`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#sql_payload_bytes)
- [`bookclerk_plugin_abi::sql_payload_exceeds`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#sql_payload_exceeds)
- [`bookclerk_plugin_abi::stream_copy_keys`](../../../internals/crates/bookclerk_plugin_abi/README.md#stream_copy_keys)
- [`bookclerk_plugin_abi::untried_result`](../../../internals/crates/bookclerk_plugin_abi/README.md#untried_result)
- [`bookclerk_plugin_abi::AdapterBackupOps`](../../../internals/crates/bookclerk_plugin_abi/backup_ops.md#adapterbackupops)
- [`bookclerk_plugin_abi::AdapterDatabaseSession`](../../../internals/crates/bookclerk_plugin_abi/README.md#adapterdatabasesession)
- [`bookclerk_plugin_abi::AdapterExecuteRequest`](../../../internals/crates/bookclerk_plugin_abi/README.md#adapterexecuterequest)
- [`bookclerk_plugin_abi::BindingValues`](../../../internals/crates/bookclerk_plugin_abi/README.md#bindingvalues)
- [`bookclerk_plugin_abi::Bindings`](../../../internals/crates/bookclerk_plugin_abi/README.md#bindings)
- [`bookclerk_plugin_abi::ByteRange`](../../../internals/crates/bookclerk_plugin_abi/README.md#byterange)
- [`bookclerk_plugin_abi::Cancellation`](../../../internals/crates/bookclerk_plugin_abi/README.md#cancellation)
- [`bookclerk_plugin_abi::ChangesPage`](../../../internals/crates/bookclerk_plugin_abi/README.md#changespage)
- [`bookclerk_plugin_abi::ChangesRequest`](../../../internals/crates/bookclerk_plugin_abi/README.md#changesrequest)
- [`bookclerk_plugin_abi::ContentSource`](../../../internals/crates/bookclerk_plugin_abi/README.md#contentsource)
- [`bookclerk_plugin_abi::ContentSourceClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#contentsourceclient)
- [`bookclerk_plugin_abi::CopyResult`](../../../internals/crates/bookclerk_plugin_abi/README.md#copyresult)
- [`bookclerk_plugin_abi::Database`](../../../internals/crates/bookclerk_plugin_abi/README.md#database)
- [`bookclerk_plugin_abi::DatabaseAdapterConfig`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#databaseadapterconfig)
- [`bookclerk_plugin_abi::DatabaseClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#databaseclient)
- [`bookclerk_plugin_abi::DbBootstrap`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbbootstrap)
- [`bookclerk_plugin_abi::DbCapabilities`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbcapabilities)
- [`bookclerk_plugin_abi::DbColumn`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbcolumn)
- [`bookclerk_plugin_abi::DbIdentityHighWater`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbidentityhighwater)
- [`bookclerk_plugin_abi::DbNotifications`](../../../internals/crates/bookclerk_plugin_abi_sql/db_notify.md#dbnotifications)
- [`bookclerk_plugin_abi::DbPlanStatementKind`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbplanstatementkind)
- [`bookclerk_plugin_abi::DbResultSelection`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbresultselection)
- [`bookclerk_plugin_abi::DbRow`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbrow)
- [`bookclerk_plugin_abi::DbSubscriptionId`](../../../internals/crates/bookclerk_plugin_abi_sql/db_notify.md#dbsubscriptionid)
- [`bookclerk_plugin_abi::DbTiming`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbtiming)
- [`bookclerk_plugin_abi::DbType`](../../../internals/crates/bookclerk_plugin_abi_sql/db_value.md#dbtype)
- [`bookclerk_plugin_abi::DbUnitHandle`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#dbunithandle)
- [`bookclerk_plugin_abi::DbValue`](../../../internals/crates/bookclerk_plugin_abi_sql/db_value.md#dbvalue)
- [`bookclerk_plugin_abi::Destination`](../../../internals/crates/bookclerk_plugin_abi/README.md#destination)
- [`bookclerk_plugin_abi::DestinationClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationclient)
- [`bookclerk_plugin_abi::DestinationServer`](../../../internals/crates/bookclerk_plugin_abi/README.md#destinationserver)
- [`bookclerk_plugin_abi::DiagnoseResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#diagnoseresult)
- [`bookclerk_plugin_abi::DomainEvent`](../../../internals/crates/bookclerk_plugin_abi/README.md#domainevent)
- [`bookclerk_plugin_abi::DownloadResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadresult)
- [`bookclerk_plugin_abi::DownloadResults`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadresults)
- [`bookclerk_plugin_abi::Entrypoints`](../../../internals/crates/bookclerk_plugin_abi/README.md#entrypoints)
- [`bookclerk_plugin_abi::EventConsumer`](../../../internals/crates/bookclerk_plugin_abi/README.md#eventconsumer)
- [`bookclerk_plugin_abi::EventConsumerClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#eventconsumerclient)
- [`bookclerk_plugin_abi::EventPublisher`](../../../internals/crates/bookclerk_plugin_abi/README.md#eventpublisher)
- [`bookclerk_plugin_abi::EventPublisherClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#eventpublisherclient)
- [`bookclerk_plugin_abi::EventReadPage`](../../../internals/crates/bookclerk_plugin_abi/event_read.md#eventreadpage)
- [`bookclerk_plugin_abi::EventReadRequest`](../../../internals/crates/bookclerk_plugin_abi/event_read.md#eventreadrequest)
- [`bookclerk_plugin_abi::EventResult`](../../../internals/crates/bookclerk_plugin_abi/README.md#eventresult)
- [`bookclerk_plugin_abi::ExecuteReply`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#executereply)
- [`bookclerk_plugin_abi::ExecuteRequest`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#executerequest)
- [`bookclerk_plugin_abi::ExecuteStream`](../../../internals/crates/bookclerk_plugin_abi/db_stream.md#executestream)
- [`bookclerk_plugin_abi::ExecuteStreamLimits`](../../../internals/crates/bookclerk_plugin_abi/db_stream.md#executestreamlimits)
- [`bookclerk_plugin_abi::ExtensibleConfig`](../../../internals/crates/bookclerk_plugin_abi_wire/extensible_config.md#extensibleconfig)
- [`bookclerk_plugin_abi::GuestDatabase`](../../../internals/crates/bookclerk_plugin_abi/README.md#guestdatabase)
- [`bookclerk_plugin_abi::HealthOk`](../../../internals/crates/bookclerk_plugin_abi/README.md#healthok)
- [`bookclerk_plugin_abi::HostBindings`](../../../internals/crates/bookclerk_plugin_abi/README.md#hostbindings)
- [`bookclerk_plugin_abi::Invocation`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#invocation)
- [`bookclerk_plugin_abi::IsolationReq`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#isolationreq)
- [`bookclerk_plugin_abi::JobCheckpoint`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobcheckpoint)
- [`bookclerk_plugin_abi::JobController`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobcontroller)
- [`bookclerk_plugin_abi::JobInvocation`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobinvocation)
- [`bookclerk_plugin_abi::JobInvocationLease`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobinvocationlease)
- [`bookclerk_plugin_abi::JobOutcome`](../../../internals/crates/bookclerk_plugin_abi/README.md#joboutcome)
- [`bookclerk_plugin_abi::JobRunner`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobrunner)
- [`bookclerk_plugin_abi::JobRunnerClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#jobrunnerclient)
- [`bookclerk_plugin_abi::KeyOutcome`](../../../internals/crates/bookclerk_plugin_abi/README.md#keyoutcome)
- [`bookclerk_plugin_abi::KeyPair`](../../../internals/crates/bookclerk_plugin_abi/README.md#keypair)
- [`bookclerk_plugin_abi::KvDeleteOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvdeleteok)
- [`bookclerk_plugin_abi::KvGetOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvgetok)
- [`bookclerk_plugin_abi::KvListKey`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvlistkey)
- [`bookclerk_plugin_abi::KvListOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvlistok)
- [`bookclerk_plugin_abi::KvListOptions`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvlistoptions)
- [`bookclerk_plugin_abi::KvNamespace`](../../../internals/crates/bookclerk_plugin_abi/README.md#kvnamespace)
- [`bookclerk_plugin_abi::KvNamespaceClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#kvnamespaceclient)
- [`bookclerk_plugin_abi::KvPutOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvputok)
- [`bookclerk_plugin_abi::KvPutOptions`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#kvputoptions)
- [`bookclerk_plugin_abi::LimitExceeded`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#limitexceeded)
- [`bookclerk_plugin_abi::ListOptions`](../../../internals/crates/bookclerk_plugin_abi/README.md#listoptions)
- [`bookclerk_plugin_abi::ListPage`](../../../internals/crates/bookclerk_plugin_abi/README.md#listpage)
- [`bookclerk_plugin_abi::MediaDownloadParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediadownloadparams)
- [`bookclerk_plugin_abi::MediaDownloader`](../../../internals/crates/bookclerk_plugin_abi/README.md#mediadownloader)
- [`bookclerk_plugin_abi::MediaDownloaderClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#mediadownloaderclient)
- [`bookclerk_plugin_abi::MessageTheme`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#messagetheme)
- [`bookclerk_plugin_abi::MessageThemeLogo`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#messagethemelogo)
- [`bookclerk_plugin_abi::MetadataChapter`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatachapter)
- [`bookclerk_plugin_abi::MetadataChapters`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatachapters)
- [`bookclerk_plugin_abi::MetadataChaptersParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatachaptersparams)
- [`bookclerk_plugin_abi::MetadataEditionGroup`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadataeditiongroup)
- [`bookclerk_plugin_abi::MetadataEditions`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadataeditions)
- [`bookclerk_plugin_abi::MetadataEditionsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadataeditionsparams)
- [`bookclerk_plugin_abi::MetadataField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafield)
- [`bookclerk_plugin_abi::MetadataFileParseParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafileparseparams)
- [`bookclerk_plugin_abi::MetadataFileParsed`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafileparsed)
- [`bookclerk_plugin_abi::MetadataFileRecord`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafilerecord)
- [`bookclerk_plugin_abi::MetadataFileRenderParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafilerenderparams)
- [`bookclerk_plugin_abi::MetadataFileRendered`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatafilerendered)
- [`bookclerk_plugin_abi::MetadataFiles`](../../../internals/crates/bookclerk_plugin_abi/README.md#metadatafiles)
- [`bookclerk_plugin_abi::MetadataFilesClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#metadatafilesclient)
- [`bookclerk_plugin_abi::MetadataLookupParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatalookupparams)
- [`bookclerk_plugin_abi::MetadataPassage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatapassage)
- [`bookclerk_plugin_abi::MetadataPassages`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatapassages)
- [`bookclerk_plugin_abi::MetadataPassagesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatapassagesparams)
- [`bookclerk_plugin_abi::MetadataPerson`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadataperson)
- [`bookclerk_plugin_abi::MetadataPersonParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatapersonparams)
- [`bookclerk_plugin_abi::MetadataProvider`](../../../internals/crates/bookclerk_plugin_abi/README.md#metadataprovider)
- [`bookclerk_plugin_abi::MetadataProviderClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#metadataproviderclient)
- [`bookclerk_plugin_abi::MetadataRecord`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatarecord)
- [`bookclerk_plugin_abi::MetadataSearchParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metadatasearchparams)
- [`bookclerk_plugin_abi::MoveManyPage`](../../../internals/crates/bookclerk_plugin_abi/README.md#movemanypage)
- [`bookclerk_plugin_abi::MoveManyRequest`](../../../internals/crates/bookclerk_plugin_abi/README.md#movemanyrequest)
- [`bookclerk_plugin_abi::MoveManyTarget`](../../../internals/crates/bookclerk_plugin_abi/README.md#movemanytarget)
- [`bookclerk_plugin_abi::MoveOptions`](../../../internals/crates/bookclerk_plugin_abi/README.md#moveoptions)
- [`bookclerk_plugin_abi::MoveResult`](../../../internals/crates/bookclerk_plugin_abi/README.md#moveresult)
- [`bookclerk_plugin_abi::NamedBucketBinding`](../../../internals/crates/bookclerk_plugin_abi/README.md#namedbucketbinding)
- [`bookclerk_plugin_abi::NamedKvBinding`](../../../internals/crates/bookclerk_plugin_abi/README.md#namedkvbinding)
- [`bookclerk_plugin_abi::NamedQueueBinding`](../../../internals/crates/bookclerk_plugin_abi/README.md#namedqueuebinding)
- [`bookclerk_plugin_abi::NeverCancel`](../../../internals/crates/bookclerk_plugin_abi/README.md#nevercancel)
- [`bookclerk_plugin_abi::NotificationAlertAction`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notificationalertaction)
- [`bookclerk_plugin_abi::NotificationAudience`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notificationaudience)
- [`bookclerk_plugin_abi::NotificationField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notificationfield)
- [`bookclerk_plugin_abi::NotificationMessage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notificationmessage)
- [`bookclerk_plugin_abi::NotificationRaiser`](../../../internals/crates/bookclerk_plugin_abi/README.md#notificationraiser)
- [`bookclerk_plugin_abi::NotificationRaiserClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#notificationraiserclient)
- [`bookclerk_plugin_abi::NotificationSeverity`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notificationseverity)
- [`bookclerk_plugin_abi::Notifier`](../../../internals/crates/bookclerk_plugin_abi/README.md#notifier)
- [`bookclerk_plugin_abi::NotifierClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#notifierclient)
- [`bookclerk_plugin_abi::NotifyCheckOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifycheckoutcome)
- [`bookclerk_plugin_abi::NotifyDeliverabilityAdvice`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydeliverabilityadvice)
- [`bookclerk_plugin_abi::NotifyDeliverabilityCheck`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydeliverabilitycheck)
- [`bookclerk_plugin_abi::NotifyDeliverabilityParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydeliverabilityparams)
- [`bookclerk_plugin_abi::NotifyDeliverabilityReport`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydeliverabilityreport)
- [`bookclerk_plugin_abi::NotifyDeliveryReport`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydeliveryreport)
- [`bookclerk_plugin_abi::NotifyDestination`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydestination)
- [`bookclerk_plugin_abi::NotifyDestinationKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifydestinationkind)
- [`bookclerk_plugin_abi::NotifyRaiseParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyraiseparams)
- [`bookclerk_plugin_abi::NotifyRaised`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyraised)
- [`bookclerk_plugin_abi::NotifyRecipientResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyrecipientresult)
- [`bookclerk_plugin_abi::NotifyReportKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyreportkind)
- [`bookclerk_plugin_abi::NotifyReportParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyreportparams)
- [`bookclerk_plugin_abi::NotifyReported`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyreported)
- [`bookclerk_plugin_abi::NotifySendParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifysendparams)
- [`bookclerk_plugin_abi::NotifySendState`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifysendstate)
- [`bookclerk_plugin_abi::NotifySent`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifysent)
- [`bookclerk_plugin_abi::NotifyValidateParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyvalidateparams)
- [`bookclerk_plugin_abi::NotifyValidated`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#notifyvalidated)
- [`bookclerk_plugin_abi::ObjectChange`](../../../internals/crates/bookclerk_plugin_abi/README.md#objectchange)
- [`bookclerk_plugin_abi::ObjectChangeKind`](../../../internals/crates/bookclerk_plugin_abi/README.md#objectchangekind)
- [`bookclerk_plugin_abi::ObjectInfo`](../../../internals/crates/bookclerk_plugin_abi/README.md#objectinfo)
- [`bookclerk_plugin_abi::ObjectMetadata`](../../../internals/crates/bookclerk_plugin_abi/README.md#objectmetadata)
- [`bookclerk_plugin_abi::Oidc`](../../../internals/crates/bookclerk_plugin_abi/README.md#oidc)
- [`bookclerk_plugin_abi::OidcClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#oidcclient)
- [`bookclerk_plugin_abi::OidcClientTemplate`](../../../internals/crates/bookclerk_plugin_abi/README.md#oidcclienttemplate)
- [`bookclerk_plugin_abi::OpenedEntrypoints`](../../../internals/crates/bookclerk_plugin_abi/README.md#openedentrypoints)
- [`bookclerk_plugin_abi::PassageKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#passagekind)
- [`bookclerk_plugin_abi::PersonBiography`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personbiography)
- [`bookclerk_plugin_abi::PersonId`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personid)
- [`bookclerk_plugin_abi::PersonPicture`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personpicture)
- [`bookclerk_plugin_abi::PluginCli`](../../../internals/crates/bookclerk_plugin_abi/README.md#plugincli)
- [`bookclerk_plugin_abi::PluginCliClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#plugincliclient)
- [`bookclerk_plugin_abi::PluginClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginclient)
- [`bookclerk_plugin_abi::PluginDescribe`](../../../internals/crates/bookclerk_plugin_abi/README.md#plugindescribe)
- [`bookclerk_plugin_abi::PluginError`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerror)
- [`bookclerk_plugin_abi::PluginErrorCode`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerrorcode)
- [`bookclerk_plugin_abi::PluginEvent`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#pluginevent)
- [`bookclerk_plugin_abi::PluginMigration`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginmigration)
- [`bookclerk_plugin_abi::PluginMigrationOp`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginmigrationop)
- [`bookclerk_plugin_abi::PluginServer`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginserver)
- [`bookclerk_plugin_abi::PluginWorker`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginworker)
- [`bookclerk_plugin_abi::ProgressSink`](../../../internals/crates/bookclerk_plugin_abi/README.md#progresssink)
- [`bookclerk_plugin_abi::PublishOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#publishok)
- [`bookclerk_plugin_abi::PutResult`](../../../internals/crates/bookclerk_plugin_abi/README.md#putresult)
- [`bookclerk_plugin_abi::QueryPage`](../../../internals/crates/bookclerk_plugin_abi/README.md#querypage)
- [`bookclerk_plugin_abi::QueueBatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queuebatch)
- [`bookclerk_plugin_abi::QueueConsumer`](../../../internals/crates/bookclerk_plugin_abi/README.md#queueconsumer)
- [`bookclerk_plugin_abi::QueueConsumerClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#queueconsumerclient)
- [`bookclerk_plugin_abi::QueueMessage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queuemessage)
- [`bookclerk_plugin_abi::QueueProducer`](../../../internals/crates/bookclerk_plugin_abi/README.md#queueproducer)
- [`bookclerk_plugin_abi::QueueResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queueresult)
- [`bookclerk_plugin_abi::QueueRetry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queueretry)
- [`bookclerk_plugin_abi::QueueSendMessage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queuesendmessage)
- [`bookclerk_plugin_abi::QueueSendOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#queuesendok)
- [`bookclerk_plugin_abi::ReadResult`](../../../internals/crates/bookclerk_plugin_abi/README.md#readresult)
- [`bookclerk_plugin_abi::RemoteLibrary`](../../../internals/crates/bookclerk_plugin_abi/README.md#remotelibrary)
- [`bookclerk_plugin_abi::RemoteLibraryClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#remotelibraryclient)
- [`bookclerk_plugin_abi::ScalarLimits`](../../../internals/crates/bookclerk_plugin_abi/README.md#scalarlimits)
- [`bookclerk_plugin_abi::Source`](../../../internals/crates/bookclerk_plugin_abi/README.md#source)
- [`bookclerk_plugin_abi::SourceClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#sourceclient)
- [`bookclerk_plugin_abi::SourceServer`](../../../internals/crates/bookclerk_plugin_abi/README.md#sourceserver)
- [`bookclerk_plugin_abi::StagedUnitCommit`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#stagedunitcommit)
- [`bookclerk_plugin_abi::StatementResult`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#statementresult)
- [`bookclerk_plugin_abi::StreamCopyHandler`](../../../internals/crates/bookclerk_plugin_abi/README.md#streamcopyhandler)
- [`bookclerk_plugin_abi::StreamCopySpec`](../../../internals/crates/bookclerk_plugin_abi/README.md#streamcopyspec)
- [`bookclerk_plugin_abi::SubscriptionChannel`](../../../internals/crates/bookclerk_plugin_abi_sql/db_notify.md#subscriptionchannel)
- [`bookclerk_plugin_abi::TypedDbStatement`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#typeddbstatement)
- [`bookclerk_plugin_abi::WriteOptions`](../../../internals/crates/bookclerk_plugin_abi/README.md#writeoptions)
- [`bookclerk_plugin_abi::FEATURE_SCALAR_LIMITS`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_scalar_limits)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_CHANGES`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_changes)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_CHECKED_WRITE`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_checked_write)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_CONDITIONAL_WRITE`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_conditional_write)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_CONDITIONED_MOVE`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_conditioned_move)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_COPY`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_copy)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_DELETE_IF_MATCH`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_delete_if_match)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_DELETE_MANY`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_delete_many)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_HEAD_MANY`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_head_many)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_MOVE`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_move)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_MOVE_MANY`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_move_many)
- [`bookclerk_plugin_abi::FEATURE_STORAGE_TRANSLATE_KEYS`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_storage_translate_keys)
- [`bookclerk_plugin_abi::FEATURE_STREAMS`](../../../internals/crates/bookclerk_plugin_abi/README.md#feature_streams)
- [`bookclerk_plugin_abi::MAX_BATCH_KEYS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_batch_keys)
- [`bookclerk_plugin_abi::MAX_CHANGES_CURSOR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_changes_cursor_bytes)
- [`bookclerk_plugin_abi::MAX_CHANGES_PAGE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_changes_page)
- [`bookclerk_plugin_abi::MAX_DELIVERABILITY_ADVICE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_deliverability_advice)
- [`bookclerk_plugin_abi::MAX_DELIVERABILITY_CHECKS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_deliverability_checks)
- [`bookclerk_plugin_abi::MAX_ENTITY_DESCRIPTION_BYTES`](../../../internals/crates/bookclerk_plugin_abi/entity_listing.md#max_entity_description_bytes)
- [`bookclerk_plugin_abi::MAX_ENTITY_NAME_BYTES`](../../../internals/crates/bookclerk_plugin_abi/entity_listing.md#max_entity_name_bytes)
- [`bookclerk_plugin_abi::MAX_ENTITY_PAGE`](../../../internals/crates/bookclerk_plugin_abi/entity_listing.md#max_entity_page)
- [`bookclerk_plugin_abi::MAX_ENTITY_URL_BYTES`](../../../internals/crates/bookclerk_plugin_abi/entity_listing.md#max_entity_url_bytes)
- [`bookclerk_plugin_abi::MAX_EVENT_CURSOR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_event_cursor_bytes)
- [`bookclerk_plugin_abi::MAX_KV_KEY_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_kv_key_bytes)
- [`bookclerk_plugin_abi::MAX_KV_METADATA_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_kv_metadata_bytes)
- [`bookclerk_plugin_abi::MAX_KV_VALUE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_kv_value_bytes)
- [`bookclerk_plugin_abi::MAX_LIST_PAGE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_list_page)
- [`bookclerk_plugin_abi::MAX_MESSAGE_THEME_LOGO_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_message_theme_logo_bytes)
- [`bookclerk_plugin_abi::MAX_METADATA_FILE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_metadata_file_bytes)
- [`bookclerk_plugin_abi::MAX_METADATA_FILE_CHAPTERS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_metadata_file_chapters)
- [`bookclerk_plugin_abi::MAX_METADATA_FILE_DESCRIPTION_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_metadata_file_description_bytes)
- [`bookclerk_plugin_abi::MAX_METADATA_FILE_LIST_ENTRIES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_metadata_file_list_entries)
- [`bookclerk_plugin_abi::MAX_METADATA_FILE_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_metadata_file_text_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFICATION_FIELDS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notification_fields)
- [`bookclerk_plugin_abi::MAX_NOTIFICATION_FIELD_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notification_field_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFICATION_HTML_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notification_html_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFICATION_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notification_text_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFICATION_TITLE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notification_title_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFIER_ADDRESS_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notifier_address_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFY_CODE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notify_code_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFY_RECIPIENTS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notify_recipients)
- [`bookclerk_plugin_abi::MAX_NOTIFY_RECIPIENT_KEY_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notify_recipient_key_bytes)
- [`bookclerk_plugin_abi::MAX_NOTIFY_REPORTS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_notify_reports)
- [`bookclerk_plugin_abi::MAX_PLUGIN_MIGRATION_OPS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_plugin_migration_ops)
- [`bookclerk_plugin_abi::MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_plugin_migration_registration_bytes)
- [`bookclerk_plugin_abi::MAX_PLUGIN_MIGRATION_TOTAL_OPS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_plugin_migration_total_ops)
- [`bookclerk_plugin_abi::MAX_REFRESHED_CREDENTIAL_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_refreshed_credential_bytes)
- [`bookclerk_plugin_abi::MAX_SCALAR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scalar_bytes)
- [`bookclerk_plugin_abi::MAX_SCAN_CURSOR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scan_cursor_bytes)
- [`bookclerk_plugin_abi::MAX_SCAN_PAGE_BOOKS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scan_page_books)
- [`bookclerk_plugin_abi::MAX_SIGN_IN_FORM_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_sign_in_form_text_bytes)
- [`bookclerk_plugin_abi::MAX_STREAM_WINDOW_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_stream_window_bytes)
- [`bookclerk_plugin_abi::PRODUCT_API_VERSION`](../../../internals/crates/bookclerk_plugin_abi/README.md#product_api_version)
- [`bookclerk_plugin_abi::SQL_CONTRACT_VERSION`](../../../internals/crates/bookclerk_plugin_abi_sql/db_execute.md#sql_contract_version)
- [`bookclerk_plugin_abi::STORAGE_OPERATION_FEATURES`](../../../internals/crates/bookclerk_plugin_abi/README.md#storage_operation_features)
- [`bookclerk_plugin_abi::library::LibraryArea`](../../../internals/crates/bookclerk_plugin_abi/library.md#libraryarea)
- [`bookclerk_plugin_abi::library::DOWNLOAD_WRITE_SCOPE`](../../../internals/crates/bookclerk_plugin_abi/library.md#download_write_scope)
- [`bookclerk_plugin_abi::library::HOLDING_IDENTITY_SCOPE`](../../../internals/crates/bookclerk_plugin_abi/library.md#holding_identity_scope)
- [`bookclerk_plugin_abi::AudioFingerprint`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#audiofingerprint)
- [`bookclerk_plugin_abi::BookLookup`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#booklookup)
- [`bookclerk_plugin_abi::BookMatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#bookmatch)
- [`bookclerk_plugin_abi::BookMatches`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#bookmatches)
- [`bookclerk_plugin_abi::BookOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#bookoffer)
- [`bookclerk_plugin_abi::BookPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#bookpage)
- [`bookclerk_plugin_abi::BookSearch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#booksearch)
- [`bookclerk_plugin_abi::BookSummary`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#booksummary)
- [`bookclerk_plugin_abi::Discover`](../../../internals/crates/bookclerk_plugin_abi/README.md#discover)
- [`bookclerk_plugin_abi::DownloadAsk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadask)
- [`bookclerk_plugin_abi::DownloadAskOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadaskoutcome)
- [`bookclerk_plugin_abi::DownloadAsked`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadasked)
- [`bookclerk_plugin_abi::DownloadEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadentry)
- [`bookclerk_plugin_abi::DownloadFilter`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadfilter)
- [`bookclerk_plugin_abi::DownloadPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadpage)
- [`bookclerk_plugin_abi::DownloadQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadquery)
- [`bookclerk_plugin_abi::DownloadState`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#downloadstate)
- [`bookclerk_plugin_abi::EditionListing`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#editionlisting)
- [`bookclerk_plugin_abi::FingerprintBytes`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fingerprintbytes)
- [`bookclerk_plugin_abi::FingerprintPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fingerprintpage)
- [`bookclerk_plugin_abi::FingerprintQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fingerprintquery)
- [`bookclerk_plugin_abi::FingerprintRead`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fingerprintread)
- [`bookclerk_plugin_abi::FingerprintedCopy`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fingerprintedcopy)
- [`bookclerk_plugin_abi::HoldingEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#holdingentry)
- [`bookclerk_plugin_abi::HoldingPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#holdingpage)
- [`bookclerk_plugin_abi::HoldingQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#holdingquery)
- [`bookclerk_plugin_abi::Library`](../../../internals/crates/bookclerk_plugin_abi/README.md#library)
- [`bookclerk_plugin_abi::LibraryBook`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#librarybook)
- [`bookclerk_plugin_abi::LibraryEdition`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#libraryedition)
- [`bookclerk_plugin_abi::LibraryName`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#libraryname)
- [`bookclerk_plugin_abi::ListingPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listingpage)
- [`bookclerk_plugin_abi::ListingQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listingquery)
- [`bookclerk_plugin_abi::MatchBook`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#matchbook)
- [`bookclerk_plugin_abi::MatchQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#matchquery)
- [`bookclerk_plugin_abi::NamePage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#namepage)
- [`bookclerk_plugin_abi::NameQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#namequery)
- [`bookclerk_plugin_abi::ShelfInfo`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#shelfinfo)
- [`bookclerk_plugin_abi::ShelfList`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#shelflist)
- [`bookclerk_plugin_abi::ShelfQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#shelfquery)
- [`bookclerk_plugin_abi::StoreBook`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#storebook)
- [`bookclerk_plugin_abi::StoreBookPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#storebookpage)
- [`bookclerk_plugin_abi::StoreListing`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#storelisting)
- [`bookclerk_plugin_abi::StoreSearch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#storesearch)
- [`bookclerk_plugin_abi::MAX_FINGERPRINT_FILES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_fingerprint_files)
- [`bookclerk_plugin_abi::MAX_FINGERPRINT_READ_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_fingerprint_read_bytes)
- [`bookclerk_plugin_abi::MAX_MATCH_BOOKS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_match_books)
- [`bookclerk_plugin_abi::MAX_MATCH_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_match_text_bytes)
- [`bookclerk_plugin_abi::MAX_OFFER_BOOKS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_offer_books)
- [`bookclerk_plugin_abi::MAX_STORE_BOOK_PAGE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_store_book_page)
- [`bookclerk_plugin_abi::AccountPermission`](../../../internals/crates/bookclerk_plugin_abi_wire/account_permission.md#accountpermission)
- [`bookclerk_plugin_abi::PermissionKey`](../../../internals/crates/bookclerk_plugin_abi_wire/account_permission.md#permissionkey)
- [`bookclerk_plugin_abi::ServiceName`](../../../internals/crates/bookclerk_plugin_abi_wire/account_permission.md#servicename)
- [`bookclerk_plugin_abi::AiEmbedText`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aiembedtext)
- [`bookclerk_plugin_abi::AiInput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aiinput)
- [`bookclerk_plugin_abi::AiModel`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aimodel)
- [`bookclerk_plugin_abi::AiModelList`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aimodellist)
- [`bookclerk_plugin_abi::AiModels`](../../../internals/crates/bookclerk_plugin_abi/README.md#aimodels)
- [`bookclerk_plugin_abi::AiModelsClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#aimodelsclient)
- [`bookclerk_plugin_abi::AiOutput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aioutput)
- [`bookclerk_plugin_abi::AiRunOk`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#airunok)
- [`bookclerk_plugin_abi::AiRunParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#airunparams)
- [`bookclerk_plugin_abi::AiRunner`](../../../internals/crates/bookclerk_plugin_abi/README.md#airunner)
- [`bookclerk_plugin_abi::AiRunnerClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#airunnerclient)
- [`bookclerk_plugin_abi::AiSpeechToTextInput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aispeechtotextinput)
- [`bookclerk_plugin_abi::AiSpeechToTextOutput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aispeechtotextoutput)
- [`bookclerk_plugin_abi::AiSpeechWord`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aispeechword)
- [`bookclerk_plugin_abi::AiTask`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aitask)
- [`bookclerk_plugin_abi::AiTextEmbeddingsInput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aitextembeddingsinput)
- [`bookclerk_plugin_abi::AiTextEmbeddingsOutput`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aitextembeddingsoutput)
- [`bookclerk_plugin_abi::AiTextRole`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#aitextrole)
- [`bookclerk_plugin_abi::AI_SPEECH_SAMPLE_RATE_HZ`](../../../internals/crates/bookclerk_plugin_abi/README.md#ai_speech_sample_rate_hz)
- [`bookclerk_plugin_abi::MAX_AI_EMBED_DIMENSIONS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_embed_dimensions)
- [`bookclerk_plugin_abi::MAX_AI_EMBED_TEXTS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_embed_texts)
- [`bookclerk_plugin_abi::MAX_AI_EMBED_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_embed_text_bytes)
- [`bookclerk_plugin_abi::MAX_AI_LANGUAGES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_languages)
- [`bookclerk_plugin_abi::MAX_AI_MODELS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_models)
- [`bookclerk_plugin_abi::MAX_AI_MODEL_NAME_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_model_name_bytes)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_AUDIO_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_audio_bytes)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_HINTS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_hints)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_HINT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_hint_bytes)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_TEXT_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_text_bytes)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_WORDS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_words)
- [`bookclerk_plugin_abi::MAX_AI_SPEECH_WORD_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_ai_speech_word_bytes)
- [`bookclerk_plugin_abi::DataPoint`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#datapoint)
- [`bookclerk_plugin_abi::DataPointValue`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#datapointvalue)
- [`bookclerk_plugin_abi::DataPointsWritten`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#datapointswritten)
- [`bookclerk_plugin_abi::MetricsDataset`](../../../internals/crates/bookclerk_plugin_abi/README.md#metricsdataset)
- [`bookclerk_plugin_abi::MetricsDatasetClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#metricsdatasetclient)
- [`bookclerk_plugin_abi::NamedMetricsDatasetBinding`](../../../internals/crates/bookclerk_plugin_abi/README.md#namedmetricsdatasetbinding)
- [`bookclerk_plugin_abi::DeprovisionRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#deprovisionrequest)
- [`bookclerk_plugin_abi::InvocationPurpose`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#invocationpurpose)
- [`bookclerk_plugin_abi::ProvisionGrant`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#provisiongrant)
- [`bookclerk_plugin_abi::ProvisionGrantKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#provisiongrantkind)
- [`bookclerk_plugin_abi::ProvisionRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#provisionrequest)
- [`bookclerk_plugin_abi::Provisioned`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#provisioned)
- [`bookclerk_plugin_abi::ProvisionedSecret`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#provisionedsecret)
- [`bookclerk_plugin_abi::Provisioning`](../../../internals/crates/bookclerk_plugin_abi/README.md#provisioning)
- [`bookclerk_plugin_abi::ProvisioningClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#provisioningclient)
- [`bookclerk_plugin_abi::MAX_PROVISION_SECRETS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_secrets)
- [`bookclerk_plugin_abi::MAX_PROVISION_SECRET_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_secret_bytes)
- [`bookclerk_plugin_abi::MAX_PROVISION_SETTINGS_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_settings_bytes)
- [`bookclerk_plugin_abi::MAX_PROVISION_SUMMARY_LINES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_summary_lines)
- [`bookclerk_plugin_abi::MAX_PROVISION_SUMMARY_LINE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_summary_line_bytes)
- [`bookclerk_plugin_abi::MAX_PROVISION_TOKEN_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_provision_token_bytes)
- [`bookclerk_plugin_abi::HostValues`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#hostvalues)
- [`bookclerk_plugin_abi::MAX_HOST_ENV_ENTRIES`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#max_host_env_entries)
- [`bookclerk_plugin_abi::MAX_HOST_ENV_VALUE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#max_host_env_value_bytes)
- [`bookclerk_plugin_abi::MAX_HOST_FILES_TOTAL_BYTES`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#max_host_files_total_bytes)
- [`bookclerk_plugin_abi::MAX_HOST_FILE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#max_host_file_bytes)
- [`bookclerk_plugin_abi::MAX_HOST_FILE_ENTRIES`](../../../internals/crates/bookclerk_plugin_abi/host_values.md#max_host_file_entries)
- [`bookclerk_plugin_abi::MetricsTemporality`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#metricstemporality)
- [`bookclerk_plugin_abi::ObservabilityBatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilitybatch)
- [`bookclerk_plugin_abi::ObservabilityDestination`](../../../internals/crates/bookclerk_plugin_abi/README.md#observabilitydestination)
- [`bookclerk_plugin_abi::ObservabilityDestinationClient`](../../../internals/crates/bookclerk_plugin_abi/README.md#observabilitydestinationclient)
- [`bookclerk_plugin_abi::ObservabilityEncoding`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityencoding)
- [`bookclerk_plugin_abi::ObservabilityHotReply`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityhotreply)
- [`bookclerk_plugin_abi::ObservabilityHotRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityhotrequest)
- [`bookclerk_plugin_abi::ObservabilityHotRows`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityhotrows)
- [`bookclerk_plugin_abi::ObservabilityHotTable`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityhottable)
- [`bookclerk_plugin_abi::ObservabilityOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityoutcome)
- [`bookclerk_plugin_abi::ObservabilityPagedOutFiles`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilitypagedoutfiles)
- [`bookclerk_plugin_abi::ObservabilityPartial`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilitypartial)
- [`bookclerk_plugin_abi::ObservabilityQuery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityquery)
- [`bookclerk_plugin_abi::ObservabilityRetry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityretry)
- [`bookclerk_plugin_abi::ObservabilityRows`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilityrows)
- [`bookclerk_plugin_abi::ObservabilitySignal`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#observabilitysignal)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_BATCH_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_batch_bytes)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_HOT_ROWS_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_hot_rows_bytes)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_HOT_SKIP_KEYS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_hot_skip_keys)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_MESSAGE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_message_bytes)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_COLUMNS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_columns)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_EXTRA_TABLES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_extra_tables)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_PAGED_OUT_KEYS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_paged_out_keys)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_REPLY_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_reply_bytes)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_ROWS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_rows)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_SKIP_KEYS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_skip_keys)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_QUERY_SQL_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_query_sql_bytes)
- [`bookclerk_plugin_abi::MAX_OBSERVABILITY_RETRY_AFTER_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_observability_retry_after_ms)
- [`bookclerk_plugin_abi::OBSERVABILITY_CALL_DEADLINE_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#observability_call_deadline_ms)
- [`bookclerk_plugin_abi::NetworkGrant`](../../../internals/crates/bookclerk_plugin_abi/network_grant.md#networkgrant)
- [`bookclerk_plugin_abi::SettingGrantState`](../../../internals/crates/bookclerk_plugin_abi/network_grant.md#settinggrantstate)
- [`bookclerk_plugin_abi::SettingNetwork`](../../../internals/crates/bookclerk_plugin_abi/settings_schema.md#settingnetwork)
- [`bookclerk_plugin_abi::SettingNetworkGrant`](../../../internals/crates/bookclerk_plugin_abi/network_grant.md#settingnetworkgrant)
- [`bookclerk_plugin_abi::MAX_NETWORK_GRANT_ENTRIES`](../../../internals/crates/bookclerk_plugin_abi/network_grant.md#max_network_grant_entries)
- [`bookclerk_plugin_abi::WebhookAckRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookackrequest)
- [`bookclerk_plugin_abi::WebhookDelivered`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookdelivered)
- [`bookclerk_plugin_abi::WebhookDelivery`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookdelivery)
- [`bookclerk_plugin_abi::WebhookHandler`](../../../internals/crates/bookclerk_plugin_abi/README.md#webhookhandler)
- [`bookclerk_plugin_abi::WebhookHeader`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookheader)
- [`bookclerk_plugin_abi::WebhookPullPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookpullpage)
- [`bookclerk_plugin_abi::WebhookPullRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookpullrequest)
- [`bookclerk_plugin_abi::WebhookRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookrequest)
- [`bookclerk_plugin_abi::WebhookResponse`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#webhookresponse)
- [`bookclerk_plugin_abi::Webhooks`](../../../internals/crates/bookclerk_plugin_abi/README.md#webhooks)
- [`bookclerk_plugin_abi::MAX_WEBHOOK_PULL_BATCH`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_webhook_pull_batch)
- [`bookclerk_plugin_abi::MAX_WEBHOOK_RESPONSE_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_webhook_response_bytes)
- [`bookclerk_plugin_abi::MAX_WEBHOOK_VISIBILITY_MS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_webhook_visibility_ms)
- [`otlp::otlp_outcome`](otlp.md#otlp_outcome)
- [`otlp::outcome_from_network_error`](otlp.md#outcome_from_network_error)
- [`otlp::parse_partial_success`](otlp.md#parse_partial_success)
- [`otlp::parse_retry_after`](otlp.md#parse_retry_after)
- [`otlp::OtlpPartialSuccess`](otlp.md#otlppartialsuccess)

## Modules

- [`database_adapter`](database_adapter/README.md): Database adapter helpers for third-party database plugin authors.
- [`download`](download.md): Resumable downloads to a file for native guests.
- [`fetch`](fetch.md): Return `fetchTitle` files as streamed bodies from a guest scratch folder.
- [`html`](html.md): A small, tolerant HTML reader for store pages: a tree of elements and text and a CSS selector subset to find things in it.
- [`http`](http/README.md): Native guest HTTP through the workerd socket proxy.
- [`mux`](mux.md): Bidirectional multiplexed byte streams with per-stream credit windows.
- [`net`](net.md): Mediated TCP sockets for native guests (Workers `connect()` equivalent).
- [`otlp`](otlp.md): Turns an OTLP/HTTP receiver's answer into an `ObservabilityOutcome`.
- [`protocol`](protocol.md): Shared role method names and typed method payloads.
- [`records`](records.md): Helpers for observability destinations that take logs in the `records` encoding (`[observability] encoding = "records"`) and speak a protocol other than OTLP: Loki's push API, Splunk's HTTP Event Collector, syslog (RFC 5424) and GELF.
- [`resume`](resume.md): Sans-IO decisions for resuming an interrupted HTTP download.
- [`sockets`](sockets.md): Host-brokered WebSockets (`[sockets]`) for native guests.
- [`tail`](tail.md): Helpers for tail consumers: destinations the library's `tail_consumers` name, which receive every finished request, job, event delivery, service pass and plugin call with the logs and exceptions recorded while it ran, after redaction.
- [`testkit`](testkit.md): In-memory stand-ins for host bindings, for a plugin's own tests.
- [`workerd`](workerd.md): Workerd guest bridge — same `crate::PluginWorker` contract as native.
- [`methods`](methods.md): Role capability method name constants (camelCase wire strings).

## Structs

### ChunkCaps

```rust
pub struct ChunkCaps {
    pub max_statements: u32,
    pub max_request_bytes: u32,
}
```

Caps [`DatabaseBinding::chunk`](#databasebindingchunk) splits a batch by when the session's
limits are not to be used.

**Fields**

- `max_statements`: Statements per request (`0` = no cap).
- `max_request_bytes`: Encoded request bytes per request (`0` = no cap).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### D1ExecResult

```rust
pub struct D1ExecResult {
    pub count: u32,
    pub duration: f64,
}
```

Cloudflare [`D1ExecResult`](https://developers.cloudflare.com/d1/worker-api/return-object/).

**Fields**

- `count`: Number of statements executed (one per non-empty `exec` line).
- `duration`: Total duration in milliseconds.

Implements: `Clone`, `Debug`, `PartialEq`

### D1Meta

```rust
pub struct D1Meta {
    pub duration: f64,
    pub changes: u64,
    pub last_row_id: i64,
    pub changed_db: bool,
    pub rows_read: u32,
    pub rows_written: u64,
}
```

Cloudflare [`D1Result::meta`](https://developers.cloudflare.com/d1/worker-api/return-object/) shape.

**Fields**

- `duration`: Engine-reported SQL duration in milliseconds.
- `changes`: Rows changed by the statement (`rowsAffected`).
- `last_row_id`: Last inserted row id when the adapter exposes it (else `0`).
- `changed_db`: `true` when `changes > 0`.
- `rows_read`: Rows returned to the guest for this statement.
- `rows_written`: Rows written (`changes` for DML).

Implements: `Clone`, `Debug`, `PartialEq`

### D1Result

```rust
pub struct D1Result {
    pub success: bool,
    pub results: Option<Vec<HashMap<String, DbValue>>>,
    pub meta: D1Meta,
}
```

Cloudflare [`D1Result`](https://developers.cloudflare.com/d1/worker-api/return-object/) projection.

**Fields**

- `success`: Always `true` on success; errors are returned as `Result::Err`.
- `results`: Row maps for selects; `None` when not applicable (DML).
- `meta`: Cloudflare-shaped timing and change metadata.

Implements: `Clone`, `Debug`, `PartialEq`

### DatabaseBinding

```rust
pub struct DatabaseBinding {
    /* private fields */
}
```

Host-mediated typed SQL surface for plugin guests.

Row-returning reads go through `GuestDatabase.executeStreamed` whenever
the session advertises a streamed budget (`limits()`, fetched once per
binding), so a result past the inline caps still arrives whole; sessions
that do not stream, or answer `unsupported`, are read inline.

#### DatabaseBinding::from_session

```rust
pub fn from_session(session: Arc<dyn GuestDatabase>) -> Self
```

Wraps a host-granted [`GuestDatabase`](../../../internals/crates/bookclerk_plugin_abi/README.md#guestdatabase).

#### DatabaseBinding::from_session_with

```rust
pub fn from_session_with(
    session: Arc<dyn GuestDatabase>,
    options: DatabaseBindingOptions,
) -> Self
```

Wraps a host-granted session with request-budget knobs.

#### DatabaseBinding::take_named_from_bindings

```rust
pub fn take_named_from_bindings(bindings: &mut Bindings, name: &str) -> Option<Self>
```

Takes the named plugin database binding `name` from the `open`
[`Bindings`](../../../internals/crates/bookclerk_plugin_abi/README.md#bindings).

Named bindings come from `plugin.toml` `[[databases]]` after operator
approval: each is an isolated plugin-owned database (full DML plus
idempotent `CREATE`/`DROP` `TABLE`/`INDEX` with `IF [NOT] EXISTS`),
physically separate from the Bookclerk library and from every other
plugin. Production invocations never inject the host library.

#### DatabaseBinding::limits

```rust
pub async fn limits(&self) -> Result<DbCapabilities>
```

The negotiated limits of the granted session (`DbCapabilities`).

Use it to size a batch or a read before sending: `max_request_bytes`,
`max_statements`, `max_result_bytes`, `max_result_rows` and the rest.

##### Errors

Returns `unsupported` when the host session predates
`GuestDatabase.limits`.

#### DatabaseBinding::chunk

```rust
pub async fn chunk(
    &self,
    statements: Vec<PreparedStatement>,
    caps: Option<ChunkCaps>,
) -> Result<Vec<Vec<PreparedStatement>>>
```

Splits `statements` into batches that each fit one request.

`for batch in db.chunk(stmts, None).await? { db.batch(batch, None).await?; }`.
Each batch is atomic; the loop is not. The caps come from the
session's limits (`max_statements`, and the tighter of the session's
and the binding's `max_request_bytes`) unless `caps` is given; zero
caps given explicitly mean one batch. A single statement larger than
the request cap is yielded alone, so [`Self::batch`](#databasebindingbatch) reports the
typed error. Batches are sized with the UUID-shaped retry id the
binding mints; a caller-chosen retry id that is longer leaves that
much less room.

##### Errors

Returns `unsupported` when neither the session's limits nor `caps`
are available, and `PluginError::invalid_params` when a statement
is missing terminal intent.

#### DatabaseBinding::write_chunks

```rust
pub async fn write_chunks(
    &self,
    statements: Vec<PreparedStatement>,
    from: usize,
    key: &str,
    caps: Option<ChunkCaps>,
    stop: impl FnMut(usize) -> bool,
) -> Result<WriteProgress, WriteChunksError>
```

Writes `statements` in batches that fit one request, resumably.

The batches are the ones [`Self::chunk`](#databasebindingchunk) would yield for
`statements[from..]`, each committed with [`Self::batch`](#databasebindingbatch) under an
operation id derived from `key` and the batch's offset (see
[`write_chunks_operation_id`](#write_chunks_operation_id)). Store the returned `next` (for
example in a job checkpoint) and call again with the same list, the
same `key` and `from = next` to carry on: a batch whose reply was
lost is resent under the same id and the host replays its receipt.
Receipts are kept for 24 hours; a batch resent later runs again, so
a write that may pause that long uses statements safe to repeat.

`stop` is asked before each batch with the number of statements
committed so far; returning `true` pauses the run there (a time
budget, a cancellation flag). The list and the caps must not change
between calls with one `key`, or a resent batch no longer matches its
receipt and the host answers `conflict`.

##### Arguments

* `statements` - The whole list, the same on every call.
* `from` - Statements already committed; `0` on the first call.
* `key` - Names this write, stable across resumes (a job id plus a
  step name); at most [`MAX_WRITE_KEY_BYTES`](#max_write_key_bytes) bytes.
* `caps` - As for [`Self::chunk`](#databasebindingchunk); `None` uses the session's limits.
* `stop` - Asked before each batch whether to pause.

##### Errors

Returns a [`WriteChunksError`](#writechunkserror) whose `next` is the statements
committed so far: `invalid_params` when `key` is empty or too long or
`from` is past the list, the error [`Self::chunk`](#databasebindingchunk) returns, or the
error of the batch that failed.

#### DatabaseBinding::prepare

```rust
pub fn prepare(&self, sql: impl Into<String>) -> PreparedStatement
```

Prepare one canonical-SQL statement (`?` placeholders).

#### DatabaseBinding::batch

```rust
pub async fn batch(
    &self,
    statements: Vec<PreparedStatement>,
    retry: Option<RetryToken>,
) -> Result<Vec<D1Result>>
```

Run prepared statements as one typed atomic batch.

##### Errors

Returns when a statement is missing terminal intent, the encoded
request exceeds `maxRequestBytes`, or `execute` fails.

#### DatabaseBinding::exec

```rust
pub async fn exec(
    &self,
    query: impl Into<String>,
    retry: Option<RetryToken>,
) -> Result<D1ExecResult>
```

Execute raw SQL without bind parameters (Cloudflare `D1Database::exec`).

Bookclerk accepts one or more newline-separated statements like D1.
Each non-empty line is executed as one prepared statement in a single
typed atomic batch.

##### Errors

Returns when the query is empty or `batch` fails.

#### DatabaseBinding::execute

```rust
pub async fn execute(
    &self,
    batch: Vec<TypedDbStatement>,
    retry: Option<RetryToken>,
) -> Result<ExecuteReply>
```

Internal typed-batch transport. Prefer [`Self::prepare`](#databasebindingprepare).

##### Errors

Returns when the batch is empty, the encoded request exceeds the
negotiated cap, or `execute` fails.

Implements: `Clone`

### DatabaseBindingOptions

```rust
pub struct DatabaseBindingOptions {
    pub max_request_bytes: u32,
    pub max_result_rows: u32,
    pub retry: Option<RetryToken>,
    pub deadline_unix_ms: u64,
}
```

Options for [`DatabaseBinding`](#databasebinding).

**Fields**

- `max_request_bytes`: Negotiated `maxRequestBytes` (`0` = unlimited).
- `max_result_rows`: Default `maxRows` for [`PreparedStatement::all`](#preparedstatementall) (`0` = host adapter cap).
- `retry`: Default retry token.
- `deadline_unix_ms`: Guest-visible deadline (unix ms).

Implements: `Clone`, `Debug`, `Default`

### PreparedStatement

```rust
pub struct PreparedStatement {
    /* private fields */
}
```

Cloudflare-style prepared statement.

#### PreparedStatement::bind

```rust
pub fn bind(self, values: Vec<DbValue>) -> Self
```

Replace bound parameters.

#### PreparedStatement::bind_each

```rust
pub fn bind_each(self, rows: Vec<Vec<DbValue>>) -> Self
```

Bind many rows at once (execute-many): the statement runs once per
row, in order, as one statement of its batch, so thousands of
`INSERT` rows take one request instead of one statement each.

`run()` reports the summed `changes`; with `RETURNING`, `all()`
returns every row's rows in order. Every row binds the same type at
each position (or NULL). [`DatabaseBinding::limits`](#databasebindinglimits)'s
`max_parameter_sets` caps the rows (`0` means the database takes
none). An empty `rows` is refused when the statement runs.

#### PreparedStatement::as_run

```rust
pub fn as_run(self) -> Self
```

Mark DML intent for [`DatabaseBinding::batch`](#databasebindingbatch).

#### PreparedStatement::as_first

```rust
pub fn as_first(self) -> Self
```

Mark `maxRows = 1` row intent for [`DatabaseBinding::batch`](#databasebindingbatch).

Preserves the caller SQL; the host enforces the one-row bound at execution.

#### PreparedStatement::as_all

```rust
pub fn as_all(self) -> Self
```

Mark row-returning intent for [`DatabaseBinding::batch`](#databasebindingbatch).

#### PreparedStatement::run

```rust
pub async fn run(self, retry: Option<RetryToken>) -> Result<D1Result>
```

Execute as Cloudflare `run()` (functionally equivalent to [`Self::all`](#preparedstatementall)).

##### Errors

Returns when `execute` fails.

#### PreparedStatement::first

```rust
pub async fn first(
    self,
    retry: Option<RetryToken>,
) -> Result<Option<Vec<(String, DbValue)>>>
```

First row as a name→value map, or `None` (Cloudflare `first()` without `colName`).

##### Errors

Returns when `execute` fails.

#### PreparedStatement::first_column

```rust
pub async fn first_column(
    self,
    col_name: &str,
    retry: Option<RetryToken>,
) -> Result<Option<DbValue>>
```

One column from the first row, or `None` when no row exists.

##### Errors

Returns when `execute` fails or the named column is absent from the row
(Cloudflare `first(colName)` throws `D1_ERROR` in that case).

#### PreparedStatement::raw

```rust
pub async fn raw(self, retry: Option<RetryToken>) -> Result<Vec<Vec<DbValue>>>
```

Positional cell values per row (Cloudflare `raw()`).

##### Errors

Returns when `execute` fails.

#### PreparedStatement::all

```rust
pub async fn all(self, retry: Option<RetryToken>) -> Result<D1Result>
```

Execute as a row-returning query. Returns a Cloudflare-shaped [`D1Result`](#d1result).

##### Errors

Returns when `execute` fails.

#### PreparedStatement::iterate

```rust
pub fn iterate(self, retry: Option<RetryToken>) -> RowStream
```

Rows one at a time from the same single-snapshot streamed read as
[`Self::all`](#preparedstatementall), without holding the whole result.

```rust
let mut rows = db.prepare("SELECT id, path FROM edition_files").iterate(None);
while let Some(row) = rows.next().await {
    let row = row?;
    // ...
}
```

Nothing is sent until the first [`RowStream::next`](#rowstreamnext). On a session
that streams, rows are decoded as their frames arrive and each is
handed out once, so memory stays near one frame however large
the result is. The read still fails closed (`limit_exceeded`) past
the session's streamed budget, after the rows that fit were handed
out. On a session that does not stream, or answers `unsupported`
before any row arrived, the rows come from one inline read like
[`Self::all`](#preparedstatementall). Dropping the stream stops reading it.

Implements: `Clone`

### RetryToken

```rust
pub struct RetryToken {
    pub operation_id: String,
    pub request_hash: String,
}
```

Explicit retry identity: reuse both `operationId` and `requestHash`.

**Fields**

- `operation_id`: Caller-chosen idempotency key.
- `request_hash`: Canonical Cap'n request hash stamped by the host.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### RowStream

```rust
pub struct RowStream {
    /* private fields */
}
```

Rows of one read, handed out one at a time
([`PreparedStatement::iterate`](#preparedstatementiterate)).

Each row is a column name → value map, the shape [`D1Result::results`](#d1result)
holds. The stream ends (`None`) after the last row, or after the first
error it yields.

#### RowStream::next

```rust
pub async fn next(&mut self) -> Option<Result<HashMap<String, DbValue>>>
```

The next row, `None` once the read is over.

##### Errors

Yields (once, then `None`) the error the read fails with: a typed
`limit_exceeded` past the session's budget, the adapter's error, an
`unavailable` when the stream breaks off, or `invalid_params` when
the reply does not answer the request or carries more rows than the
statement's `max_rows`.

Implements: `Debug`

### WriteChunksError

```rust
pub struct WriteChunksError {
    pub next: usize,
    pub error: PluginError,
}
```

A [`DatabaseBinding::write_chunks`](#databasebindingwrite_chunks) run that failed part way.

**Fields**

- `next`: Statements committed before the failure; resume with `from = next`.
  The failed batch may have committed with its reply lost: resuming
  resends it under the same operation id, so the host replays its
  receipt instead of writing it twice.
- `error`: Why the batch at `next` failed.

Implements: `Debug`, `Display`, `Error`

### WriteProgress

```rust
pub struct WriteProgress {
    pub next: usize,
    pub done: bool,
}
```

Where a [`DatabaseBinding::write_chunks`](#databasebindingwrite_chunks) run stands.

**Fields**

- `next`: Statements committed from the start of the list; pass it back as
  `from` to resume. Always a batch boundary.
- `done`: True when every statement is committed; false when `stop` paused the
  run between batches.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### UploadFile

```rust
pub struct UploadFile {
    /* private fields */
}
```

An open upload file received from the host for one `putFile` call.

Keep the value alive while
reading the path so the `/proc/self/fd/N` symlink remains valid.

#### UploadFile::open

```rust
pub fn open(local_path: Option<&str>) -> Result<Self>
```

Resolves the local file path for a `putFile` upload.

Uses `local_path` from the RPC params. When [`PLUGIN_FD_CHANNEL_ENV`](#plugin_fd_channel_env) is
set, receives one SCM_RIGHTS file FD instead — hosts do not set this
env (destinations stream bytes). Do not arm it without a matching send.

##### Arguments

* `local_path` - Optional absolute path from host params; ignored when
  the FD channel is active. Must be `Some` and non-empty when the
  channel is inactive.

##### Returns

An [`UploadFile`](#uploadfile) whose [`Self::path`](#uploadfilepath) points at the bytes to upload.

##### Errors

Returns [`SdkError`](#sdkerror) when neither an FD nor a usable `local_path` is
available, or when receiving/mapping the FD fails.

#### UploadFile::path

```rust
pub fn path(&self) -> &Path
```

Absolute filesystem path of the file the host wants uploaded.

Keep `self` alive for the duration of the read so a passed FD path stays
valid.

Implements: `Deref`

### StorePage

```rust
pub struct StorePage {
    pub books: Vec<ScanBook>,
    pub removed: Vec<String>,
    pub next: String,
    pub sync_token: String,
    pub complete: bool,
    pub store_pages: Option<u32>,
}
```

One page of a storefront's own library listing, as the plugin fetched it.

**Fields**

- `books`: Titles on this store page, in the store's order; any number of them.
- `removed`: Product ids gone from the account since `ScanParams::sync_token`, on a
  delta pass only; any number of them.
- `next`: The storefront's own cursor for the store page after this one; empty
  when this is the last store page.
- `sync_token`: On the last store page: the token the host sends as
  `ScanParams::sync_token` on the account's next pass. Ignored on
  earlier pages.
- `complete`: On the last store page: whether the pass listed every title the
  account holds (a full pass). Ignored on earlier pages.
- `store_pages`: Storefront requests this fetch took; `None` counts one.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

## Enums

### SdkError

```rust
pub enum SdkError {
    Message(String),
    Io(Error),
    Json(Error),
}
```

Errors from the guest stdio loop and SDK helpers (not plugin business logic).

Prefer mapping operator-visible failures into
[`bookclerk_plugin_abi::PluginError`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerror) inside [`crate::PluginWorker`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginworker)
methods. Use [`SdkError`](#sdkerror) for framing, JSON, and filesystem problems in the
SDK itself.

**Variants**

- `Message`: Operator-facing or diagnostic text with no structured ABI error code.
  
  Built via [`SdkError::message`](#sdkerrormessage). Typical sources: oversize RPC frames,
  missing side-channel descriptors, or authoring-tool validation failures.
- `Io`: Underlying OS I/O failure (stdio, files, sockets) while running SDK helpers.
- `Json`: JSON serialize/deserialize failure for Workers RPC request or response lines.

#### SdkError::message

```rust
pub fn message(msg: impl Into<String>) -> Self
```

Builds a [`SdkError::Message`](#sdkerror) from any displayable string.

##### Arguments

* `msg` - Human-readable explanation (no secret values).

##### Returns

An [`SdkError`](#sdkerror) suitable for helper APIs returning [`Result`](#result).

Implements: `Debug`, `Display`, `Error`, `From<Error>`, `From<SdkError>`

## Functions

### db_value_from_sea

```rust
pub fn db_value_from_sea(v: &Value) -> Result<DbValue, String>
```

Fallible SeaORM → [`bookclerk_plugin_abi::DbValue`](../../../internals/crates/bookclerk_plugin_abi_sql/db_value.md#dbvalue) bridge.

#### Errors

Returns a static reason when the SeaORM value is outside the universal
domain, or TEXT contains U+0000.

### proxy_rows_from_typed

```rust
pub fn proxy_rows_from_typed(stmt: &StatementResult) -> Result<Vec<ProxyRow>, String>
```

Builds SeaORM proxy rows from a typed statement result.

#### Errors

Returns when the result is not positional.

### chunk_indexes

```rust
pub fn chunk_indexes(
    typed: &[TypedDbStatement],
    max_statements: u32,
    max_request_bytes: u32,
) -> Result<Vec<Vec<usize>>>
```

Greedy split of `typed` into index runs that each fit one request.

Sizes are estimated per statement against one probe statement and each
run is verified by one exact encode; a run the estimate let through is
halved until it fits, and a lone statement over the cap is yielded on
its own. `0` lifts a cap.

#### Errors

Returns when a statement cannot be encoded (U+0000 in SQL or TEXT).

### execute_reply_to_d1_results

```rust
pub fn execute_reply_to_d1_results(reply: &ExecuteReply) -> Vec<D1Result>
```

Maps a typed execute reply to Cloudflare [`D1Result`](#d1result) per statement.

### statement_result_to_d1_result

```rust
pub fn statement_result_to_d1_result(
    stmt: &StatementResult,
    timing: &DbTiming,
) -> D1Result
```

Maps one typed statement result to Cloudflare [`D1Result`](#d1result).

### write_chunks_operation_id

```rust
pub fn write_chunks_operation_id(key: &str, offset: usize) -> String
```

The operation id [`DatabaseBinding::write_chunks`](#databasebindingwrite_chunks) sends for the batch
that starts at `offset` of the write named `key`.

It is UUID-shaped, so [`DatabaseBinding::chunk`](#databasebindingchunk) sizes the batches for
it: the first 16 bytes of SHA-256 over
`"bookclerk-write-chunks\0" + key + "\0" + offset` (decimal), as
lowercase hex grouped 8-4-4-4-12. The TypeScript and Python SDKs derive
the same id, so a write resumed from another SDK replays the same
receipts.

### upload_file_path

```rust
pub fn upload_file_path(local_path: Option<&str>) -> Result<UploadFile>
```

Resolves the local file path for a `putFile` call.

Thin wrapper around [`UploadFile::open`](#uploadfileopen).

#### Arguments

* `local_path` - Optional path from host params (see [`UploadFile::open`](#uploadfileopen)).

#### Returns

Open upload file handle for this RPC.

#### Errors

Propagates [`UploadFile::open`](#uploadfileopen) failures.

### decode_json

```rust
pub fn decode_json<T: DeserializeOwned>(json: &str) -> Result<T, PluginError>
```

Deserialize a role-method JSON argument.

Empty input is treated as `{}`.

#### Errors

Returns `PluginError::invalid_params` when the payload is not valid JSON for `T`.

### encode_json

```rust
pub fn encode_json<T: Serialize>(value: T) -> Result<String, PluginError>
```

Serialize a role-method JSON result.

#### Errors

Returns `PluginError::invalid_params` when serialization fails, or
`PluginError::payload_too_large` when the encoded size exceeds
[`MAX_SCALAR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scalar_bytes).

### encode_atomic_result

```rust
pub fn encode_atomic_result<T: Serialize>(value: T) -> Result<String, PluginError>
```

Encodes an atomic result; an oversized scalar after commit is `unavailable`.

#### Errors

Returns `PluginError::payload_too_large` mapped to
`PluginError::unavailable` so the host retries the same `operationId`.

### page_rows

```rust
pub fn page_rows<T: Serialize>(
    rows: &[T],
    cursor: &str,
    limit: u32,
) -> Result<QueryPage, PluginError>
```

Page a JSON array of rows. `limit == 0` means [`MAX_LIST_PAGE`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_list_page).

#### Errors

Returns `PluginError::invalid_cursor` for a non-numeric cursor, or
`PluginError::payload_too_large` when the page exceeds [`MAX_SCALAR_BYTES`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scalar_bytes).

### manifest_capabilities

```rust
pub fn manifest_capabilities(
    manifest_toml: &str,
) -> Result<PluginCapabilities, PluginError>
```

Parses `plugin.toml` source and returns the [`PluginCapabilities`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#plugincapabilities) a guest
must advertise from `describe()`.

Keeping the manifest as the single source of truth means the host's
widening check (manifest vs describe vs operator grant) cannot drift: the
guest embeds the same file the host installed.

#### Arguments

* `manifest_toml` - Contents of the plugin's `plugin.toml`, typically
  `include_str!("../plugin.toml")`.

#### Returns

The typed capability declaration in manifest order.

#### Errors

Returns [`PluginErrorCode::Internal`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerrorcode) when the manifest does not parse or
fails validation — a build defect, not a runtime condition.

#### Examples

```rust
use bookclerk_plugin_sdk::manifest_capabilities;

let caps = manifest_capabilities(r#"
api_version = 3
id = "echo"
runtime = "native"
command = "./echo"
entrypoints = ["cli"]

[capabilities.network]
mode = "deny"
"#).unwrap();
assert_eq!(caps.entrypoints.len(), 1);
```

### manifest_media

```rust
pub fn manifest_media(manifest_toml: &str) -> Result<MediaSupport, PluginError>
```

Parses `plugin.toml` source and returns the [`MediaSupport`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediasupport) a guest must
advertise from `describe()`.

The host refuses a storefront or metadata provider whose described media
differs from its manifest's `[media]` table, so deriving it from the
embedded manifest keeps the two equal.

#### Arguments

* `manifest_toml` - Contents of the plugin's `plugin.toml`, typically
  `include_str!("../plugin.toml")`.

#### Returns

The `[media]` declaration in its wire shape; empty lists for a plugin
without the table.

#### Errors

Returns [`PluginErrorCode::Internal`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerrorcode) when the manifest does not parse or
fails validation (including a storefront without `[media]`).

### fd_proc_path

```rust
pub fn fd_proc_path(fd: i32) -> PathBuf
```

Builds the OS path that refers to an open descriptor by number.

Linux uses `/proc/self/fd/{fd}`; macOS and other Unix use `/dev/fd/{fd}`.
The path is only valid while the descriptor remains open in this process.

#### Arguments

* `fd` - Open raw file descriptor previously received from the host.

#### Returns

PathBuf that can be passed to std / tokio filesystem APIs for as long as
`fd` stays open.

### recv_passed_fd

```rust
pub fn recv_passed_fd() -> Result<i32>
```

Receives one file descriptor from the host side channel (SCM_RIGHTS).

Blocks until the host sends a control message on [`PLUGIN_FD_CHANNEL`](#plugin_fd_channel).
Hosts do not send; prefer path strings unless you are implementing a
native shortcut that actually `sendmsg`s.

#### Returns

Raw OS file descriptor owned by the caller. Prefer wrapping it immediately
(see [`crate::UploadFile`](#uploadfile)) so Drop closes it.

#### Errors

Returns [`SdkError`](#sdkerror) when [`PLUGIN_FD_CHANNEL_ENV`](#plugin_fd_channel_env) is unset or not equal to
[`PLUGIN_FD_CHANNEL`](#plugin_fd_channel), when `recvmsg` fails, or when the platform does not
support the side channel (non-Unix).

### scan_page

```rust
pub async fn scan_page<F, Fut>(
    params: &ScanParams,
    fetch: F,
) -> Result<ScanPage, PluginError>
where
    F: FnOnce(String, &ScanParams) -> Fut,
    Fut: Future<Output = Result<StorePage, PluginError>>,
```

Answers one `scan` call from the storefront's own pages.

Fetches the store page `params.cursor` names and returns at most
[`MAX_SCAN_PAGE_BOOKS`](../../../internals/crates/bookclerk_plugin_abi/README.md#max_scan_page_books) of its titles and removed ids. A larger store page
is returned over several calls, each fetching it again. The pass ends on
the last slice of the store page whose [`StorePage::next`](#storepage) is empty, which
carries that page's `sync_token` and `complete`.

#### Arguments

* `params` - The scan call's params.
* `fetch` - Fetches the store page a storefront cursor names (empty for
  the first), given the call's params.

#### Returns

The reply for this call.

#### Errors

Returns the fetch's error unchanged; an `invalid_cursor` [`PluginError`](../../../internals/crates/bookclerk_plugin_abi_wire/error.md#pluginerror)
when the cursor was not written by this helper or no longer fits the store
page (the store changed mid-pass), so the host restarts the pass; and an
`internal` one when a store cursor is too long for a scan cursor.

### serve

```rust
pub async fn serve(plugin: impl PluginWorker) -> Result<()>
```

Serves a [`PluginWorker`](../../../internals/crates/bookclerk_plugin_abi/README.md#pluginworker) on stdin/stdout (Cap'n Proto RPC).

Must run on a current-thread tokio runtime inside a `LocalSet` (this helper
creates the `LocalSet`). Abort is capability drop / stream cancel.

#### Errors

Returns [`SdkError`](#sdkerror) when the vat fails.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, SdkError>;
```

Result alias for guest helpers that fail with [`SdkError`](#sdkerror).

## Constants

### MAX_WRITE_KEY_BYTES

```rust
pub const MAX_WRITE_KEY_BYTES: usize = 256;
```

Longest `key` [`DatabaseBinding::write_chunks`](#databasebindingwrite_chunks) accepts, in bytes.

### PLUGIN_FD_CHANNEL

```rust
pub const PLUGIN_FD_CHANNEL: i32 = 3;
```

Fixed descriptor number the host leaves open for the plugin side channel.

Always `3` (after stdin/stdout/stderr). Guests must not close or reuse this
FD for other purposes while the channel is active.

### PLUGIN_FD_CHANNEL_ENV

```rust
pub const PLUGIN_FD_CHANNEL_ENV: &str = "BOOKCLERK_PLUGIN_FD_CHANNEL";
```

Environment variable the host *would* set to the decimal form of [`PLUGIN_FD_CHANNEL`](#plugin_fd_channel).

Hosts do **not** set this. Presence still arms [`crate::UploadFile::open`](#uploadfileopen) to call [`recv_passed_fd`](#recv_passed_fd) instead of path
strings — only set it when the host is actually sending an FD.
