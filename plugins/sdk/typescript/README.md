# TypeScript plugin SDK

This page shows how to write a Bookclerk plugin in TypeScript with
`@bookclerk/plugin-sdk` (`api_version = 3`). A TypeScript plugin runs in
a workerd isolate; `bookclerk-workerd` injects the SDK into the isolate
under its package name, so your module imports it like any dependency.

| Import | What it holds |
| --- | --- |
| `@bookclerk/plugin-sdk/workerd` | `BookclerkEntrypoint` and the named `*Entrypoint` bases (they extend `WorkerEntrypoint`) |
| `@bookclerk/plugin-sdk` | The ABI types, codecs and the same author classes |
| `@bookclerk/plugin-sdk/sparse-workerd` | Run a workerd plugin without a built host (`smoke`) |

## Install

Depend on the package from npm, a `file:` path or a workspace. Never
import a relative path to the embed; the module name is what the host
injects.

```json
{
  "dependencies": {
    "@bookclerk/plugin-sdk": "file:../../packages/plugin-sdk"
  }
}
```

## Author model

A plugin is a Workers-shaped module. The **default export** extends
`BookclerkEntrypoint` and implements the triggers `plugin.toml` declares;
every **named entrypoint** in `entrypoints = [...]` is an exported class
with the matching name (`storefront` → `Storefront`, `cli` → `Cli`, …)
extending its base:

| `plugin.toml` | Export | Base class |
| --- | --- | --- |
| `[[events.consumers]]` | `default` | `BookclerkEntrypoint.event(batch)` |
| `[triggers] jobs = [...]` | `default` | `BookclerkEntrypoint.job(job)` |
| `[triggers] crons = [...]` | `default` | `BookclerkEntrypoint.scheduled(controller)` |
| `[[databases]]` | `default` | `BookclerkEntrypoint.databaseMigrations(binding)` |
| `entrypoints = ["storefront"]` | `Storefront` | `StorefrontEntrypoint` |
| `entrypoints = ["storage"]` | `Storage` | `StorageEntrypoint` |
| `entrypoints = ["remoteLibrary"]` | `RemoteLibrary` | `RemoteLibraryEntrypoint` |
| `entrypoints = ["databaseAdapter"]` | `DatabaseAdapter` | `DatabaseAdapterEntrypoint` |
| `entrypoints = ["cli"]` | `Cli` | `CliEntrypoint` |
| `entrypoints = ["oidc"]` | `Oidc` | `OidcEntrypoint` |
| `entrypoints = ["metadata"]` | `Metadata` | `MetadataEntrypoint` |
| `entrypoints = ["mediaDownload"]` | `MediaDownload` | `MediaDownloadEntrypoint` |
| `entrypoints = ["metadataFiles"]` | `MetadataFiles` | `MetadataFilesEntrypoint` |
| `entrypoints = ["notifier"]` | `Notifier` | `NotifierEntrypoint` |
| `entrypoints = ["ingress"]` | `Ingress` | `IngressEntrypoint` |
| `entrypoints = ["provisioning"]` | `Provisioning` | `ProvisioningEntrypoint` |
| `entrypoints = ["observabilityDestination"]` | `ObservabilityDestination` | `ObservabilityDestinationEntrypoint` |
| `entrypoints = ["ai"]` | `Ai` | `AiEntrypoint` |

```ts
import {
  BookclerkEntrypoint,
  CliEntrypoint,
  cliArgs,
  jsonPayload,
  type CliInvokeParams,
  type EventBatch,
} from "@bookclerk/plugin-sdk/workerd";
import type { Env } from "./bookclerk-configuration.js";

export class Cli extends CliEntrypoint<Env> {
  async describe() {
    return { commands: [{ name: "ping", about: "Probe", args: [] }] };
  }
  async invoke(params: CliInvokeParams) {
    const { message = "hi" } = cliArgs(params);
    return { exitCode: 0, stdout: `pong: ${message}\n`, stderr: "", payload: jsonPayload({ pong: message }) };
  }
}

export default class MyPlugin extends BookclerkEntrypoint<Env> {
  async event(batch: EventBatch) {
    for (const msg of batch.messages) {
      if (msg.type !== "book_acquired") {
        msg.reject(`unexpected ${msg.type}`);
        continue;
      }
      await this.env.EVENTS.publish({ eventType: "echo_seen", payload: msg.body });
      msg.ack();
    }
  }
}
```

Identity (`apiVersion`, `id`, capabilities) comes from `plugin.toml`; an
optional `describe()` on the default export only refines `displayName`
and similar fields.

A database adapter runs each host batch through `executeAdapterBatch` or
`executeAdapterBatchStreamed`, which stores the guest's replay receipt
before `COMMIT`. For a streamed reply it answers a read-only batch within
one scalar inline, streams a larger one while the host reads it, and
commits any other batch first, rolling back when
the frames do not fit the adapter's advertised streamed budget
(`executeStreamLimits(caps)`). Frames past one scalar travel as a stream
(see
[Isolate adapter batches](../../sql-contract/v1.md#isolate-adapter-batches-and-replay-receipts)).

## Triggers

- `event(batch)` mirrors Workers `queue(batch)`. Each `EventMessage`
  records exactly one outcome, `ack()`, `retry({ retryAt | delaySeconds,
  reason })`, `reject(reason)`, `deadLetter(reason)` or `suspend({
  checkpoint, wakeAt, wakeOnEventType, wakeOnFilter })`, and the first
  call wins. Untouched messages ack when the handler returns and retry
  when it throws.
- `job(job)` mirrors Workers `scheduled(controller)`. Return (optionally
  `{ message, bytesCopied }`) to complete, throw to reject
  (`unavailable` and `deadline_exceeded` errors are retryable,
  `cancelled` is cancelled), or call `job.suspend({ checkpoint, wakeAt
  })` or `job.retryLater({ retryAt, reason })`. `job.input`,
  `job.output`, `job.progress()` and `job.signal` expose the granted
  streams and host cancellation.

## The `env` bindings

The host grants bindings per invocation on `this.env`: `CONFIG` (`[vars]`
plus operator settings), `SECRETS` (`[secrets]`), `EVENTS`
(`[[events.producers]]` and `[[events.consumers]]`; its `granted(scope)`
says [what the operator approved](../../abi.md#asking-what-was-approved-enveventsgranted)),
and one `DatabaseBinding` per `[[databases]]` entry under its `binding` name.
A binding's `limits()` returns the `DbCapabilities` its session negotiated
(`maxRequestBytes`, `maxStatements`, `maxResultBytes`, `maxResultRows`,
…); a request or result over one of them rejects with a `PluginError`
whose `code` is `limit_exceeded` and whose `limit` names the cap. On a
host that predates `limits()` the call rejects with `unsupported`.
`all()` reads through the session's streamed budget when it advertises
one, `prepare(sql).iterate()` yields rows one at a time from the same
read, `db.chunk(statements)` splits a long list into batches that each
fit one request, and `db.writeChunks(...)` commits those batches
resumably; see
[Working within database limits](../../database-limits.md).
A storefront's `scan` can hand its paging to `scanPage(params, fetch)`,
which slices the store's own pages into replies the host accepts; see
[Paged scans](../../abi.md#paged-scans). A store with no "changed since"
query can still send only what changed: declare a `SCAN_STATE` database,
return `scanDeltaMigrations()` from `databaseMigrations`, open
`ScanDelta.open(env.SCAN_STATE, params)` and pass each store page through
`delta.page(...)` inside `scanPage`. Its tokens match the Rust
`bookclerk-scan-delta` crate and the Python SDK, so a plugin keeps them when
it changes language. The record helpers (`creditsFromDisplay`,
`splitDisplayNames`, `decodeHtmlEntities`, `identifier`,
`normalizeIdentifier`, `seriesEntries`, `sampleUrl`, `normalizeLanguage`,
`languageRank`, `abridgementFromFlag`) build listings the way the
first-party storefronts do; `seriesEntries(name, position, storeSeriesId)`
also carries the store's series id, and `entityPageWindow(total, page,
limit)` slices a whole series or author list into the page a
`listSeries` / `listContributor` call asked for.
A storefront that scrapes HTML reads the page with `parseHtml(text)`, which
gives a tree of `HtmlElement`s (`attr`, `classes`, `text`, `elements`,
`ancestors`) and never throws, and finds things in it with
`select(selector)` / `selectFirst(selector)`. Selectors cover tags, `*`,
`.class`, `#id`, `[attr]`, `[attr=v]`, `[attr*=v]`, `[attr^=v]`,
`[attr$=v]` and `[attr~=v]`, the descendant and `>` combinators and comma
lists; `parseSelector` parses one once for reuse and throws a `SyntaxError`
outside that subset. The Python SDK's `html_tree` and the Rust SDK's `html`
module are the same reader, checked against the same vectors.
A storage plugin can build its entrypoint from `ObjectStoreDestination`
over a small backend, follow bucket notifications with `QueueFeed` and
`webhookQueue(env.WEBHOOKS, name)`, and answer the `stream_copy` job with
`streamCopy(job)`; see
[Translating keys](../../abi.md#translating-keys).
A relay [`[ingress]`](../../manifest.md#ingress-public-address) plugin also
gets `ORIGIN` while it is the active ingress; `ORIGIN.fetch(request, {
clientAddress })` hands one request to the library, and
`ORIGIN.connect(request, { clientAddress, attachment })` opens a
WebSocket to it for an upgrade (see
[Public addresses](../../abi.md#public-addresses-ingress)).
Generate the `Env` type from `plugin.toml`:

```bash
npx bookclerk-plugin types .            # writes bookclerk-configuration.d.ts
npx bookclerk-plugin types . --out src/env.d.ts
```

## Pushed sockets

A plugin that declares `[sockets]` (see
[Pushed sockets](../../abi.md#pushed-sockets-sockets)) gets
`this.env.SOCKETS`, shaped like Durable Objects' hibernatable WebSockets.
The host holds the connection, so the plugin may sleep between messages,
and each message reaches the default entrypoint's `webSocketMessage`:

```ts
export default class Plugin extends BookclerkEntrypoint<Env> {
  async scheduled() {
    if ((await this.env.SOCKETS.getWebSockets()).length > 0) return;
    await this.env.SOCKETS.connect("wss://abs.example.com/socket.io/?EIO=4&transport=websocket", {
      headers: { Authorization: `Bearer ${this.env.SECRETS.token}` },
      autoResponses: [{ request: "2", response: "3" }], // answered without waking the plugin
      attachment: { library: "main" },
    });
  }

  async webSocketMessage(ws: HostWebSocket, message: string | ArrayBuffer) {
    const { library } = ws.deserializeAttachment() as { library: string };
    // …
  }

  async webSocketClose(ws: HostWebSocket, code: number, reason: string, wasClean: boolean) {}
}
```

Text arrives as a `string` and binary as an `ArrayBuffer`. `ws.send`,
`ws.close` and `ws.serializeAttachment` act on the host's socket; the
attachment is JSON of at most 2 KiB, kept for the socket's life, so the
handler doesn't depend on memory a restart would lose. Without a
`webSocketMessage` handler the host is told the plugin has none; without
`webSocketClose`, closes are ignored.

`SOCKETS.getWebSocket(id)` makes a handle for a socket whose id the plugin
kept (in another socket's attachment, say) without asking the host. It
can `send` and `close`; it carries no URL, subprotocol or attachment, and
sending on a socket that has closed fails with `not_found`.

For a protocol with no WebSocket transport, `connect("tls://host:port",
{ protocols: ["alpn-id"] })` opens a raw TLS byte stream on a `tcp`
network grant. Send `Uint8Array`s; reads arrive in order as `ArrayBuffer`
chunks of up to 64 KiB with no boundaries of their own, so the plugin
frames the bytes itself. The server ending the stream closes it with code
1000. For a service that signs its endpoint with its own CA, pass its root
certificate as `trustAnchors` (DER bytes or a PEM block). For an endpoint
dialed at one name that answers for another, pass `serverName`: it is sent
as SNI and checked against the certificate, and it needs a `tcp` grant for
the same port too. See [Pushed sockets](../../abi.md#pushed-sockets-sockets).

For a server that expects its client to send heartbeats, describe one and
the host sends it while the plugin sleeps:

```ts
async webSocketMessage(ws: HostWebSocket, message: SocketMessageData) {
  const event = JSON.parse(String(message));
  await ws.setHeartbeat({
    message: JSON.stringify({ type: "ping", seen: event.seq }),
    intervalMs: 30_000,
    acks: [{ json: { type: "pong" } }], // none in time: closed with 1006
  });
}
```

Calling it again with the same interval replaces the message and keeps the
timer, and `setHeartbeat(null)` stops it. See
[Pushed sockets](../../abi.md#pushed-sockets-sockets) for the matching rules
and limits.

A remote library whose message announced a new user returns
`{ pollEvents: true }` from `webSocketMessage`, and the host calls
`pollEvents` right away instead of at its next scheduled poll.

`pollEvents(params)` gets `{ ackFollows: true }` from a host that calls
`ackEvents({ externalUserIds })` once it has handled the users a poll
returned. Keep returning a user until it is acknowledged, so a reply lost
on the way to the host does not lose the user. A host older than
`ackEvents` passes no params; treat each returned user as delivered then.

## What patrons do

A plugin with [`[bindings]`](../../manifest.md#bindings-calls-into-the-library) rows
gets `this.env.ACTIVITY` and `this.env.PATRONS`. Both are optional in the
generated `Env`, since an Administrator can refuse them:

```ts
async wish(chatUserId: string, asin: string): Promise<string> {
  const patronId = await this.env.PATRONS?.linked(chatUserId);
  if (!patronId) return "Link your library account first.";
  const wishlist = this.env.ACTIVITY?.wishlist;
  if (!wishlist) return "This library doesn't let me add wishes.";
  const outcome = await wishlist.add({ patronId, book: { asin } });
  return outcome === "saved" ? "Added to your wishlist." : "It is on your wishlist already.";
}
```

See [What patrons do](../../abi.md#what-patrons-do-envactivity) for the
methods, how books are named and what each outcome means, and
[Patrons and their outside accounts](../../abi.md#patrons-and-their-outside-accounts-envpatrons)
for linking.

## What the library and the stores have

The same table of [`[bindings]`](../../manifest.md#bindings-calls-into-the-library)
rows gives `this.env.LIBRARY` and `this.env.DISCOVER`:

```ts
async find(patronId: string, words: string): Promise<string[]> {
  const search = { query: words, forPatron: patronId };
  const mine = await this.env.LIBRARY?.books?.search(search);
  if (mine?.books.length) return mine.books.map((book) => book.title);
  const stores = await this.env.DISCOVER?.search?.(search);
  return stores?.books.map((book) => book.title) ?? [];
}
```

`this.env.DISCOVER.matches` says how well a book from anywhere goes with a
patron, for an answer only they see:

```ts
async suits(patronId: string, book: MatchBook): Promise<string> {
  const [match] = await this.env.DISCOVER!.matches!({ patronId, books: [book] });
  return match?.known ? `${match.percent}% match` : "I don't know your taste yet";
}
```

`this.env.LIBRARY.fingerprints` lists what the stored audio sounds like and
reads it in pieces:

```ts
async print(digest: string): Promise<Uint8Array> {
  const parts: Uint8Array[] = [];
  let offset = 0;
  for (;;) {
    const { bytes, size } = await this.env.LIBRARY!.fingerprints!.get({ digest, offset });
    parts.push(bytes);
    offset += bytes.length;
    if (offset >= size || bytes.length === 0) break;
  }
  return new Uint8Array(await new Blob(parts as BlobPart[]).arrayBuffer());
}
```

`this.env.LIBRARY.listings.list()` walks what each store says about each
edition its accounts hold.

See [What the library has](../../abi.md#what-the-library-has-envlibrary) and
[Stores and recommendations](../../abi.md#stores-and-recommendations-envdiscover).

## Inbound webhooks

A plugin that declares `[[webhooks]]` (see
[Inbound webhooks](../../abi.md#inbound-webhooks-webhooks)) gets
`this.env.WEBHOOKS`, read like a pulled Workers Queue. Hand `url(name)` to
the outside service, then pull what it sent:

```ts
export default class Plugin extends BookclerkEntrypoint<Env> {
  async scheduled() {
    const { messages, missed } = await this.env.WEBHOOKS.pull("events", { batchSize: 50 });
    if (missed) await this.relist(); // requests expired unread: resynchronize
    for (const message of messages) {
      await this.handle(JSON.parse(new TextDecoder().decode(message.body)));
    }
    await this.env.WEBHOOKS.ack("events", { acks: messages.map((m) => m.leaseId) });
  }

  // Optional: called on a running plugin as soon as a request is stored.
  async webhookDelivered({ name, waiting }: WebhookDeliveredEvent) {}
}
```

`url` resolves to `null` when the library has no public `https` address or
webhooks are off. Each message has `leaseId`, `timestamp` (a `Date`),
`attempts`, `headers` (lowercase names) and `body` (`Uint8Array`); leases
not acknowledged in time come back on a later pull.

A row with `respond = true` asks the plugin for the answer instead (see
[Answering a webhook](../../abi.md#answering-a-webhook)). The host starts a
sleeping plugin for it, and only after checking the signature:

```ts
async webhookRequest(request: IncomingWebhookRequest): Promise<Response> {
  const command = JSON.parse(new TextDecoder().decode(request.body));
  return Response.json({ type: "accepted", id: command.id });
}
```

`request` has `name`, `timestamp`, `deadline` (both a `Date`), `headers`
and `body`. The response's status, body and `content-type` reach the
sender; its other headers don't.

## Network grant

`this.env.NETWORK` is the grant in effect (see
[Network grant](../../abi.md#network-grant-envnetwork)). A setting whose
destination still awaits approval shows `state: "pending"`, and a refused
`fetch()` answers `403` with an `x-bookclerk-error: network_not_granted`
header:

```ts
const row = this.env.NETWORK?.settings.find((s) => s.key === "server_url");
if (row?.state === "pending") {
  throw new Error(`Approve ${row.destination} on the plugin's consent form`);
}
const res = await fetch(`${this.env.CONFIG.server_url}/api/libraries`);
if (res.headers.get("x-bookclerk-error") === "network_not_granted") {
  // The grant does not cover it: report it, don't retry.
}
```

## TCP sockets

`connect()` from `@bookclerk/plugin-sdk/workerd` opens a socket to a host
the `tcp` grant names (or an approved setting destination, such as the
email notifier's `server`), with Workers' `connect()` signature. It is a
raw stream for a protocol the plugin speaks itself during one call, such
as SMTP; for a long-lived WebSocket or TLS feed that stays open while the
plugin sleeps, use the `SOCKETS` binding above instead (see
[Workerd egress matching](../../capabilities.md#workerd-egress-matching)). Use it instead
of `cloudflare:sockets`: its `startTls()` works under Bookclerk, where the
pinned workerd's doesn't (the launcher starts TLS and checks the
certificate; see
[STARTTLS through the relay](../../../internals/workerd-bridge.md#starttls-through-the-relay)).

```ts
import { connect } from "@bookclerk/plugin-sdk/workerd";

const plain = connect({ hostname: "smtp.example.com", port: 587 }, { secureTransport: "starttls" });
// ... read the greeting, send EHLO and STARTTLS, read "220" ...
const secure = plain.startTls(); // the plain socket is spent
await secure.opened; // rejects when the certificate doesn't verify
```

`secureTransport: "on"` starts in TLS. A refused grant rejects `opened`
with `network_not_granted`. After an upgrade, the readable ends cleanly only
when the server ends TLS with `close_notify`; a connection that is cut
instead errors the read, because the reply may be truncated.

In tests, `createTestConnect` from `@bookclerk/plugin-sdk/testkit` stands in
for `connect()`: a scripted server behind a fake relay that speaks the same
frames, with `allows` to refuse a grant and `tlsFailure` to fail a
handshake. The server's `close()` ends TLS cleanly and `cut()` drops the
connection instead. `connect.dials` lists what the plugin opened.

## Testing database code

`createTestDatabase()` from `@bookclerk/plugin-sdk/testkit` gives a
Node test suite the same binding a host grants, served by the
`bookclerk-db-testkit` executable under one capability profile with the
plugin's `databaseMigrations` applied. `bookclerk-plugin test .` runs the
suite once per profile (`first-party` and `minimum`), so code that
passes on the shipped adapters is also proven against the smallest
advertisement a host accepts:

```ts
import { createTestDatabase } from "@bookclerk/plugin-sdk/testkit";

const db = await createTestDatabase({ migrations: MIGRATIONS }); // profile from `bookclerk-plugin test`
try {
  await addNotes(db.binding, ["hello"]);
} finally {
  await db.close();
}
```

The `echo_workerd_ts` example (`examples/plugins-echo-workerd-ts/`) is a
worked plugin: a `notes` table it writes with `chunk()`, lists with
`iterate()` or key-paged reads, sizes with `limits()`, and tests under
every profile. See
[Testing against the limits](../../database-limits.md#testing-against-the-limits).

The testkit also has in-memory `KV` and `WEBHOOKS` bindings that apply the
host's limits and error codes: `createTestKv({ maxValueBytes, maxKeys })`
and `createTestWebhooks()`, whose `deliver(name, body)` stands in for an
outside service and whose `acked`, `retried` and `markMissed` let a test
check how a plugin settles its leases. `failNext(op, error)` makes one KV
call fail.

`createTestBuckets()` reads the `[[buckets]]` rows of a `plugin.toml` and
returns an in-memory bucket for each, by binding name:

```ts
import { readFileSync } from "node:fs";
import { createTestBuckets } from "@bookclerk/plugin-sdk/testkit";

const buckets = createTestBuckets(readFileSync("plugin.toml", "utf8"));
const env = { ...buckets }; // env.FILES for `binding = "FILES"`
// Run the plugin with `env`, then check what it stored.
assert.ok(buckets.FILES.snapshot().has("logs/a.parquet"));
```

Each one takes the same calls as a granted bucket and gives the answers in
[Testing with buckets](../../abi.md#testing-with-buckets).
`failNext(op, error)` makes one call fail.

## Author tools

```bash
npx bookclerk-plugin check .
npx bookclerk-plugin types [dir] [--out <file>]
npx bookclerk-plugin fmt plugin.toml
npx bookclerk-plugin fmt --check plugin.toml
npx bookclerk-plugin package --out dist/plugins .
npx bookclerk-plugin smoke .   # download the pinned workerd, then describe + health
```

`check` enforces the v3 author model: the main module imports the SDK,
does not reference the removed `BookclerkPlugin` base, and exports one
class per named entrypoint. It also checks `plugin.toml` with the host's
rules, in the host's order and with its messages, so a manifest that fails
gets the error the host would give first. A native `command` is checked only
when a `.require-binary` file sits in the plugin folder, so passing `check`
does not prove a native binary is there (`package` refuses a missing one).

`fmt` writes `plugin.toml` exactly as the Rust `bookclerk-plugin fmt` does:
every table the manifest declares, in the host's field order, with the
defaults the host fills in. Every string is a double-quoted
basic string, escaped the same way in every SDK. Integers keep all 64
bits, `1.0` stays a float, and a date-time keeps all nine digits of its
fraction, as the host writes them. Comments are not kept. Like the host,
`check` and `fmt` refuse a float in a field that takes an integer
(`schema_versions = [1.0]`); only `[vars]`, an event filter and a
setting's `default` hold floats.

`smoke` does not need a built `bookclerk-workerd`. It downloads the
pinned Cloudflare `workerd` into `~/.cache/bookclerk/workerd` (override
with `BOOKCLERK_WORKERD_CACHE` or `BOOKCLERK_WORKERD_BIN`).

## Next steps

- [plugin.toml](../../manifest.md): declare the entrypoints and
  triggers the classes above implement.
- [Entrypoints, events and the ABI](../../abi.md): every method and
  event in detail.
- [Try the Echo example](../../README.md#try-the-echo-example): a
  complete TypeScript plugin under `examples/`.

## Reference

The sections below are generated from the SDK's source: one page per
module, and what the package root exports.

## Modules

`@bookclerk/plugin-sdk` — ABI types + workerd author runtime + tools.

Package root re-exports the workerd [BookclerkEntrypoint](plugin.md#bookclerkentrypoint) base, the
named `*Entrypoint` bases, and the camelCase ABI types from `generated.ts`.
Prefer the dedicated subpath imports when writing guests:

- Workerd: `import { BookclerkEntrypoint } from "@bookclerk/plugin-sdk/workerd"`
- Native:  Rust `serve` / `PluginWorker`
- Tools: `npx bookclerk-plugin check|fmt|types|package`
- Sparse workerd: `import { runSmoke } from "@bookclerk/plugin-sdk/sparse-workerd"`

See `docs/plugins/README.md` and `docs/contributing/code-documentation.md`.

- [abi](abi.md)
- [cli](cli.md)
- [db-execute](db-execute.md)
- [db-value](db-value.md)
- [env](env.md)
- [generated](generated.md)
- [plugin](plugin.md)
- [sparse-workerd](sparse-workerd.md)
- [testkit](testkit.md)
- [workerd](workerd.md)

## Classes

### ExecuteStreamDecoder

Sans-IO decoder of a streamed execute reply: feed it bytes in any split,
then take the reassembled [ExecuteReply](db-execute.md#executereply).

It fails closed on more raw bytes than the budget allows, on a statement
with more rows than the row cap, and on any frame out of sequence.

#### Constructors

##### Constructor

```ts
new ExecuteStreamDecoder(limits, options?): ExecuteStreamDecoder;
```

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limits` | [`ExecuteStreamLimits`](#executestreamlimits) | Budget the stream is held to. |
| `options?` | \{ `retainRows?`: `boolean`; \} | `retainRows: false` counts rows against the budget but drops them from the collected reply (for `iterate()`). |
| `options.retainRows?` | `boolean` | - |

###### Returns

[`ExecuteStreamDecoder`](#executestreamdecoder)

#### Accessors

##### columns

###### Get Signature

```ts
get columns(): DbColumn[];
```

Columns of the statement whose rows are arriving.

###### Returns

[`DbColumn`](generated.md#dbcolumn)[]

The open statement's columns, or an empty list between statements.

##### finished

###### Get Signature

```ts
get finished(): boolean;
```

Whether the final frame (`end` or `err`) has been decoded.

###### Returns

`boolean`

True once the stream is complete.

#### Methods

##### finish()

```ts
finish(): ExecuteReply;
```

Takes the reassembled reply once the stream has ended.

###### Returns

[`ExecuteReply`](db-execute.md#executereply)

The reply the frames described.

###### Throws

The adapter's `PluginError` when the stream ended with `err`, and
  `unavailable` when it ended before its final frame.

##### push()

```ts
push(bytes): ExecuteStreamFrame[];
```

Feeds the next bytes of the stream.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Any slice of the frame sequence. |

###### Returns

[`ExecuteStreamFrame`](generated.md#executestreamframe)[]

The frames completed by these bytes, in order.

###### Throws

`PluginError` `limit_exceeded` when the stream exceeds the byte
  or row budget, `invalid_params` when a frame is malformed or out of
  sequence or bytes follow the final frame.

***

### HtmlElement

An element: its name, attributes and children.

#### Constructors

##### Constructor

```ts
new HtmlElement(
   name, 
   attributes, 
   parent
): HtmlElement;
```

Makes an element.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The lower-cased tag name. |
| `attributes` | `ReadonlyMap`\<`string`, `string`\> | Its attributes. |
| `parent` | [`HtmlElement`](#htmlelement) \| `null` | The parent element, or `null` for a root. |

###### Returns

[`HtmlElement`](#htmlelement)

#### Properties

##### attributes

```ts
readonly attributes: ReadonlyMap<string, string>;
```

Attributes by lower-cased name, values decoded.

##### children

```ts
readonly children: HtmlNode[] = [];
```

Child elements and text, in order.

##### name

```ts
readonly name: string;
```

The lower-cased tag name; the root of a parsed page is `#document`.

##### parent

```ts
readonly parent: HtmlElement | null;
```

The parent element; `null` only for the root.

##### type

```ts
readonly type: "element" = "element";
```

Always `"element"`.

#### Methods

##### ancestors()

```ts
ancestors(): HtmlElement[];
```

The ancestors, nearest first, ending with the root.

###### Returns

[`HtmlElement`](#htmlelement)[]

The ancestors.

##### attr()

```ts
attr(name): string | undefined;
```

One attribute's value.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The attribute name, any case. |

###### Returns

`string` \| `undefined`

The decoded value, or `undefined` when absent.

##### classes()

```ts
classes(): string[];
```

The element's class names.

###### Returns

`string`[]

The `class` attribute split on white space.

##### elements()

```ts
elements(): HtmlElement[];
```

The child elements, without text.

###### Returns

[`HtmlElement`](#htmlelement)[]

The elements, in order.

##### select()

```ts
select(selector): HtmlElement[];
```

Every descendant element matching `selector`, in document order, each
once. Ancestors above this element count for descendant combinators,
as in a browser's `querySelectorAll`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `selector` | `string` \| [`Selector`](#selector) | A selector in the supported subset (see [parseSelector](#parseselector)). |

###### Returns

[`HtmlElement`](#htmlelement)[]

The matching elements.

###### Throws

`SyntaxError` when the selector is outside the subset.

##### selectFirst()

```ts
selectFirst(selector): HtmlElement | undefined;
```

The first descendant element matching `selector`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `selector` | `string` \| [`Selector`](#selector) | A selector in the supported subset. |

###### Returns

[`HtmlElement`](#htmlelement) \| `undefined`

The element, or `undefined`.

###### Throws

`SyntaxError` when the selector is outside the subset.

##### text()

```ts
text(): string;
```

All the text under the element, in order, as written (raw text such as
a script's included).

###### Returns

`string`

The text.

***

### ObjectStoreDestination

Serves the `storage` entrypoint over an [ObjectStore](#objectstore). Use it from
a `StorageEntrypoint` subclass:

```ts
export class Storage extends StorageEntrypoint<Env> {
  #dest = new ObjectStoreDestination(myStore(this.env));
  head(key: string) { return this.#dest.head(key); }
  // ...one line per storage method
}
```

#### Constructors

##### Constructor

```ts
new ObjectStoreDestination(store, feed?): ObjectStoreDestination;
```

Wraps a backend.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `store` | [`ObjectStore`](#objectstore) | `undefined` | The backend. |
| `feed?` | [`ChangeFeed`](#changefeed) \| `null` | `null` | The change feed, or `null` for none (the host lists). |

###### Returns

[`ObjectStoreDestination`](#objectstoredestination)

#### Properties

##### feed

```ts
readonly feed: ChangeFeed | null;
```

The change feed, when the plugin has one.

##### store

```ts
readonly store: ObjectStore;
```

The backend.

#### Methods

##### abortStage()

```ts
abortStage(key, commitToken): Promise<void>;
```

Discard a staged write; a missing stage is not an error.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `commitToken` | `string` | The stage's token. |

###### Returns

`Promise`\<`void`\>

Resolves once it is gone.

##### changes()

```ts
changes(request): Promise<ChangesPage>;
```

One page of the change feed, or the "no feed" page (`feedOff`, so the
host lists on its schedule) when there is none or it is off.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`ChangesRequest`](plugin.md#changesrequest) | Cursor and limit. |

###### Returns

`Promise`\<[`ChangesPage`](plugin.md#changespage)\>

The page.

##### commit()

```ts
commit(key, commitToken): Promise<PutResult>;
```

Publish a staged write. Committing again after the stage is gone
succeeds when the object carries the same commit token.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `commitToken` | `string` | The stage's token. |

###### Returns

`Promise`\<[`PutResult`](plugin.md#putresult)\>

The published object.

##### copy()

```ts
copy(from, to): Promise<CopyResult>;
```

Copy within the destination.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `from` | `string` | Source key. |
| `to` | `string` | Target key. |

###### Returns

`Promise`\<[`CopyResult`](plugin.md#copyresult)\>

Bytes copied.

##### delete()

```ts
delete(key): Promise<void>;
```

Remove an object.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<`void`\>

Resolves once it is gone.

##### deleteIfMatch()

```ts
deleteIfMatch(key, etag): Promise<void>;
```

Deletes precisely the requested source identity.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `etag` | `string` | Identity returned by the backend. |

###### Returns

`Promise`\<`void`\>

Resolves when the provider has removed the listed identity.

##### deleteMany()

```ts
deleteMany(keys): Promise<KeyOutcome[]>;
```

Removes up to [MAX\_BATCH\_KEYS](abi.md#max_batch_keys) objects.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<[`KeyOutcome`](plugin.md#keyoutcome)[]\>

One outcome per key.

##### get()

```ts
get(key, options?): Promise<ReadResult>;
```

Streamed read.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `options?` | \{ `range?`: [`ByteRange`](plugin.md#byterange); \} | Optional byte range. |
| `options.range?` | [`ByteRange`](plugin.md#byterange) | - |

###### Returns

`Promise`\<[`ReadResult`](plugin.md#readresult)\>

Metadata and body.

##### head()

```ts
head(key): Promise<ObjectMetadata | null>;
```

Metadata without a body.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<[`ObjectMetadata`](plugin.md#objectmetadata) \| `null`\>

The metadata, or `null` when missing.

##### headMany()

```ts
headMany(keys): Promise<(ObjectMetadata | null)[]>;
```

Probes up to [MAX\_BATCH\_KEYS](abi.md#max_batch_keys) objects.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<([`ObjectMetadata`](plugin.md#objectmetadata) \| `null`)[]\>

One entry per key; `null` when missing.

##### list()

```ts
list(options): Promise<ListPage>;
```

One page of keys.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | [`ListOptions`](plugin.md#listoptions) | Prefix, cursor and limit. |

###### Returns

`Promise`\<[`ListPage`](plugin.md#listpage)\>

The page (the listing hints are not applied).

##### move()

```ts
move(
   from, 
   to, 
   options?
): Promise<MoveResult>;
```

Moves one object: a copy, a check that it landed whole, then removing
the source only while it is unchanged.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `from` | `string` | Source key. |
| `to` | `string` | Target key. |
| `options?` | [`MoveOptions`](plugin.md#moveoptions) | Overwrite rule and source precondition. |

###### Returns

`Promise`\<[`MoveResult`](plugin.md#moveresult)\>

How the move was done.

##### moveMany()

```ts
moveMany(request): Promise<MoveManyPage>;
```

Moves pairs, or one page of objects under a prefix.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`MoveManyRequest`](plugin.md#movemanyrequest) | Pairs or prefix, cursor, limit and options. |

###### Returns

`Promise`\<[`MoveManyPage`](plugin.md#movemanypage)\>

Per-key outcomes and the continuation.

##### put()

```ts
put(
   key, 
   body, 
   options?
): Promise<PutResult>;
```

Streamed write: plain, conditional, or staged under a commit token.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | The bytes. |
| `options?` | [`WriteOptions`](plugin.md#writeoptions) | Type, length, checksum, token, stage and condition. |

###### Returns

`Promise`\<[`PutResult`](plugin.md#putresult)\>

What was written; the etag is the commit token when one is set.

##### translateKeys()

```ts
translateKeys(keys): Promise<string[]>;
```

Translates host keys into object-store keys.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `keys` | `string`[] | Host keys. |

###### Returns

`Promise`\<`string`[]\>

One translated key per host key.

##### features()

```ts
static features(store, options?): (
  | "storage.copy"
  | "storage.deleteIfMatch"
  | "storage.conditionalWrite"
  | "storage.checkedWrite"
  | "storage.changes"
  | "storage.translateKeys")[];
```

The `rpcFeatures` this destination supports natively, for `describe()`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `store` | `Pick`\<[`ObjectStore`](#objectstore), `"conditionalWrites"` \| `"deleteIfMatch"`\> | The backend with its supported write and deletion conditions. |
| `options?` | \{ `changes?`: `boolean`; \} | `changes: true` when the plugin serves a feed (even one that may be off; a page from a feed that is off says so). |
| `options.changes?` | `boolean` | - |

###### Returns

(
  \| `"storage.copy"`
  \| `"storage.deleteIfMatch"`
  \| `"storage.conditionalWrite"`
  \| `"storage.checkedWrite"`
  \| `"storage.changes"`
  \| `"storage.translateKeys"`)[]

Feature names.

***

### PluginError

Thrown by the SDK when a wire union carries `err`. Unknown codes are kept.

#### Extends

- `Error`

#### Extended by

- [`WriteChunksError`](db-execute.md#writechunkserror)
- [`InvokeError`](workerd.md#invokeerror)

#### Constructors

##### Constructor

```ts
new PluginError(
   code, 
   message, 
   details?
): PluginError;
```

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `code` | `string` | Wire error code. |
| `message` | `string` | Operator-facing error text. |
| `details?` | `string` \| `Readonly`\<`Record`\<`string`, `unknown`\>\> | Detail object, or its JSON text as carried on the wire. |

###### Returns

[`PluginError`](#pluginerror)

###### Overrides

`Error.constructor`

#### Properties

##### code

```ts
readonly code: string;
```

Known `PluginErrorCode` wire string, or `unknown`.

##### details

```ts
readonly details: Readonly<Record<string, unknown>> | undefined;
```

Structured detail object from the wire (`details` JSON), when the error carries one.

##### wireCode

```ts
readonly wireCode: string;
```

Raw wire code, including codes this SDK does not know.

#### Accessors

##### detailsText

###### Get Signature

```ts
get detailsText(): string;
```

`details` as the JSON text the wire carries.

###### Returns

`string`

JSON object text, or an empty string when the error has none.

##### limit

###### Get Signature

```ts
get limit(): LimitExceeded | undefined;
```

The exceeded cap when this is a `limit_exceeded` error.

###### Returns

[`LimitExceeded`](#limitexceeded-1) \| `undefined`

The cap from `details` first, then from the canonical message;
`undefined` for every other code.

#### Methods

##### accountPermissionNeeded()

```ts
static accountPermissionNeeded(
   message, 
   permission, 
   service
): PluginError;
```

Builds the `forbidden` error a storefront answers when a download needs
an outside service that is not among `FetchTitleParams.accountPermissions`.
Send the service nothing before; the host asks the account's owner.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | Operator-facing error text; never a key of the service. |
| `permission` | `string` | Key of the `[[account_permissions]]` entry. |
| `service` | `string` | The service as the owner is shown it: a host name or a product name, never a URL. |

###### Returns

[`PluginError`](#pluginerror)

Typed plugin error.

##### fromWire()

```ts
static fromWire(
   code, 
   message, 
   details?
): PluginError;
```

Construct a [PluginError](#pluginerror) from a Cap'n Proto / JSON wire code.

Unknown codes become `unknown` on [PluginError.code](#code) while
[PluginError.wireCode](#wirecode) keeps the raw value.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `code` | `string` | `undefined` | Wire error code (known or unknown). |
| `message` | `string` | `undefined` | Operator-facing error text. |
| `details?` | `string` | `""` | `details` JSON text from the wire (empty when none). |

###### Returns

[`PluginError`](#pluginerror)

Typed plugin error.

##### limitExceeded()

```ts
static limitExceeded(limit): PluginError;
```

Builds a `limit_exceeded` error whose message and `details` both carry
the exceeded cap.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limit` | [`LimitExceeded`](#limitexceeded-1) | Exceeded cap. |

###### Returns

[`PluginError`](#pluginerror)

Typed plugin error.

***

### QueueFeed

A change feed over a [NotificationQueue](#notificationqueue); see the module docs.

#### Implements

- [`ChangeFeed`](#changefeed)

#### Constructors

##### Constructor

```ts
new QueueFeed(options): QueueFeed;
```

Creates the feed; nothing is read until the first page.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | [`QueueFeedOptions`](#queuefeedoptions) | Queue, parser and state storage. |

###### Returns

[`QueueFeed`](#queuefeed)

#### Methods

##### changes()

```ts
changes(cursor, limit): Promise<ChangesPage>;
```

One page of changes after `cursor`.

Without a cursor of this feed the caller starts over: everything handed
out before is released and the page is only the current position (the
host lists). Otherwise pages up to the cursor are acknowledged and the
page holds the next messages' changes.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `cursor` | `string` \| `undefined` | The previous page's cursor, or `undefined`. |
| `limit` | `number` | Requested changes (0 for the most, 256). |

###### Returns

`Promise`\<[`ChangesPage`](plugin.md#changespage)\>

The page.

###### Throws

`invalid_cursor` for a cursor that is not this
  feed's or is ahead of it; the queue's or KV's own errors.

###### Implementation of

[`ChangeFeed`](#changefeed).[`changes`](#changes-2)

***

### RelayFrameDecoder

Splits the relay's byte stream into [RelayFrame](#relayframe)s. Sans-IO, so the
tests and fuzzing drive the same code the socket runs.

#### Constructors

##### Constructor

```ts
new RelayFrameDecoder(): RelayFrameDecoder;
```

###### Returns

[`RelayFrameDecoder`](#relayframedecoder)

#### Accessors

##### buffered

###### Get Signature

```ts
get buffered(): number;
```

Bytes buffered that do not yet make a whole frame.

###### Returns

`number`

The byte count.

#### Methods

##### next()

```ts
next(): RelayFrame | null;
```

Takes the next complete frame, if one is buffered.

###### Returns

[`RelayFrame`](#relayframe) \| `null`

The frame, or `null` when more bytes are needed.

###### Throws

TypeError when the header shows a malformed frame.

##### push()

```ts
push(bytes): void;
```

Appends bytes read from the relay. Consumed bytes are dropped only when
room is needed, and the store at least doubles when it grows, so each
byte is copied a bounded number of times however the stream is split.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | The next bytes, in order. |

###### Returns

`void`

***

### ScanDelta

One pass of one account's scan, with or without the scan-state database.

#### Methods

##### page()

```ts
page(
   storeCursor, 
   books, 
   last
): Promise<DeltaPage>;
```

Records one store page's titles and filters them to what changed.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `storeCursor` | `string` | The store's own cursor for this page (`""` for the first). |
| `books` | [`ScanBook`](generated.md#scanbook)[] | Every title the store listed on this page. |
| `last` | `boolean` | True on the account's last store page. |

###### Returns

`Promise`\<[`DeltaPage`](#deltapage)\>

The titles to send, and on the last page the removals and token.

###### Throws

`PluginError` `invalid_cursor` when another pass of the account
started meanwhile and cleared this one.

##### open()

```ts
static open(db, params): Promise<ScanDelta>;
```

Opens the pass `params` names: records it on its first page and checks
that its base pass finished.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseBinding`](db-execute.md#databasebinding) \| `undefined` | The `SCAN_STATE` binding, or `undefined` when not granted. |
| `params` | [`ScanParams`](generated.md#scanparams) | The host's scan request. |

###### Returns

`Promise`\<[`ScanDelta`](#scandelta)\>

The pass.

###### Throws

`PluginError` `invalid_cursor` when the sync token is not one this
plugin can use (malformed, unfinished, expired, or issued while the
binding was granted and it no longer is).

***

### Selector

A parsed selector list, reusable across calls.

Supported: type selectors and `*`; `.class`, `#id` and `[attr]`,
`[attr=v]`, `[attr*=v]`, `[attr^=v]`, `[attr$=v]` and `[attr~=v]` (values
quoted or bare); the descendant (space) and child (`>`) combinators; and
comma-separated lists. A backslash escapes the next character in a name.

#### Constructors

##### Constructor

```ts
new Selector(alternatives): Selector;
```

Wraps parsed alternatives.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `alternatives` | readonly (readonly `Step`[])[] | The steps of each alternative. |

###### Returns

[`Selector`](#selector)

#### Methods

##### matches()

```ts
matches(el): boolean;
```

Whether `el` matches any alternative.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `el` | [`HtmlElement`](#htmlelement) | The element. |

###### Returns

`boolean`

Whether it matches.

## Interfaces

### ActivityBinding

`ACTIVITY` binding, present when an Administrator approved any of the
plugin's `[bindings.activity.*]` rows, or an event row that reads the same
area. A part is present when reading or changing it is approved.

Every method throws a `PluginError`: `forbidden` for what was not
approved, `invalid_params` for a malformed call, `not_found` for a book or
patron the library does not know, `rate_limited` past
`ACTIVITY_CALLS_PER_MINUTE`, `unavailable` when it is worth trying again.

#### Example

```ts
const outcome = await env.ACTIVITY?.wishlist?.add({ patronId, book: { asin } });
```

#### Properties

##### follows?

```ts
follows?: FollowsActivity;
```

What patrons follow.

##### progress?

```ts
progress?: ProgressActivity;
```

How far patrons are, and their shelves.

##### ratings?

```ts
ratings?: RatingsActivity;
```

The stars patrons gave.

##### reviews?

```ts
reviews?: ReviewsActivity;
```

Which books patrons reviewed.

##### wishlist?

```ts
wishlist?: WishlistActivity;
```

The books patrons wish for.

***

### ActivityEntries

One page of a lookup.

#### Type Parameters

| Type Parameter |
| ------ |
| <a id="type-parameter-t"></a> `T` |

#### Properties

##### cursor?

```ts
cursor?: string;
```

Pass it to read the next page; absent on the last one.

##### entries

```ts
entries: T[];
```

The entries, in an order that says nothing about who they belong to.

***

### AdapterBatchOptions

Options shared by the batch runners.

#### Extended by

- [`AdapterBatchStreamedOptions`](#adapterbatchstreamedoptions)

#### Properties

##### timingSource

```ts
timingSource: string;
```

Observability source on the reply timing (for example `sqlite_txn`).

***

### AdapterBatchRequest

The parts of an `AdapterExecuteRequest` the batch runner reads.

#### Properties

##### locks?

```ts
locks?: readonly string[];
```

Named transaction locks to take before the first statement
(`AdapterExecuteRequest.locks`); absent or empty when none.

##### operationId

```ts
operationId: string;
```

Host-chosen idempotency key, echoed on the reply and keyed on the receipt.

##### receipt

```ts
receipt: AdapterReceipt;
```

Receipt hint; `guestLen` `0` means the batch carries no guest receipt.

##### skipLockedStatements?

```ts
skipLockedStatements?: readonly number[];
```

Indexes of [AdapterBatchRequest.statements](#statements) that are skip-locked
claims (`AdapterExecuteRequest.skipLockedStatements`).

##### statements

```ts
statements: AdapterBatchStatement[];
```

Wrapped statements in execution order (proofs are not read).

***

### AdapterBatchStreamedOptions

Options of [executeAdapterBatchStreamed](#executeadapterbatchstreamed).

#### Extends

- [`AdapterBatchOptions`](#adapterbatchoptions)

#### Properties

##### limits

```ts
limits: ExecuteStreamLimits;
```

The streamed budget this adapter advertises
(`executeStreamLimits(caps)`); the host decodes the reply under it.

##### timingSource

```ts
timingSource: string;
```

Observability source on the reply timing (for example `sqlite_txn`).

###### Inherited from

[`AdapterBatchOptions`](#adapterbatchoptions).[`timingSource`](#timingsource)

***

### AdapterTransaction

One open transaction on the adapter's engine.

The runner calls `run` once per statement in order, including the finalize
statements it adds (canonical SQL with `?` placeholders, lowered by the
adapter like any other statement), then `commit`, or `rollback` when any
step failed.

#### Methods

##### commit()

```ts
commit(): Promise<void>;
```

Commits the transaction.

###### Returns

`Promise`\<`void`\>

Resolves once the batch is durable.

##### lock()?

```ts
lock?(names): Promise<void>;
```

Takes named transaction locks, held until the transaction ends; called
once, before the first statement, when the request names any. An
adapter whose engine lets two transactions write at once implements it
(one engine lock per name, taken in a fixed order); an adapter whose
transactions already exclude every other writer (one writer, as on
SQLite) implements it as a no-op, since its writer lock meets every
name. Without it a request that names locks is refused with
`unsupported` rather than run unlocked.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `names` | readonly `string`[] | The lock names, as the host sent them. |

###### Returns

`Promise`\<`void`\>

Resolves once every lock is held.

##### rollback()

```ts
rollback(): Promise<void>;
```

Rolls the transaction back.

###### Returns

`Promise`\<`void`\>

Resolves once nothing of the batch remains.

##### run()

```ts
run(statement): Promise<StatementResult>;
```

Runs one statement inside the transaction.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `statement` | [`AdapterBatchStatement`](#adapterbatchstatement) | Canonical statement to lower and execute. |

###### Returns

`Promise`\<[`StatementResult`](db-execute.md#statementresult)\>

The statement's result (rows only when `resultSelection` is `rows`).

##### runMany()?

```ts
runMany?(statement): Promise<StatementResult>;
```

Runs one execute-many statement (non-empty `parameterSets`, empty
`parameters`) inside the transaction; optional. It must mean exactly
what running the statement once per set, in order, means: the result
sums `rowsAffected` and concatenates returned rows in set order. Offer
it to lower a qualifying `INSERT` to fewer engine statements (and
advertise `bulkInsert`). Without it the runner calls
[AdapterTransaction.run](#run) once per set.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `statement` | [`AdapterBatchStatement`](#adapterbatchstatement) | Canonical execute-many statement. |

###### Returns

`Promise`\<[`StatementResult`](db-execute.md#statementresult)\>

The folded result.

##### runSkipLocked()?

```ts
runSkipLocked?(statement): Promise<StatementResult>;
```

Runs one skip-locked claim (`AdapterExecuteRequest.skipLockedStatements`);
optional. An engine with row locks lets the claim's candidate subquery
pass over rows another transaction holds (PostgreSQL `FOR UPDATE SKIP
LOCKED` before the subquery's closing parenthesis). Without it the runner
calls [AdapterTransaction.run](#run), which is also correct: the claim is
one statement either way.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `statement` | [`AdapterBatchStatement`](#adapterbatchstatement) | Canonical claim statement to lower and execute. |

###### Returns

`Promise`\<[`StatementResult`](db-execute.md#statementresult)\>

The statement's result.

##### stream()?

```ts
stream?(statement): Promise<StreamedStatement>;
```

Runs one `SELECT` as a cursor, for a read-only `executeStreamed` batch;
optional. Without it, [AdapterTransaction.run](#run) answers each
statement whole and its rows go out once it returns.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `statement` | [`AdapterBatchStatement`](#adapterbatchstatement) | Canonical `SELECT` to lower and execute. |

###### Returns

`Promise`\<[`StreamedStatement`](#streamedstatement)\>

The columns, then the rows a page at a time.

***

### ChangeFeed

A change feed a destination serves `changes` from.

#### Methods

##### changes()

```ts
changes(cursor, limit): Promise<ChangesPage | null>;
```

One page of changes after `cursor`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `cursor` | `string` \| `undefined` | The previous page's cursor, or `undefined` to ask for the current position. |
| `limit` | `number` | Requested changes (0 for the feed's default). |

###### Returns

`Promise`\<[`ChangesPage`](plugin.md#changespage) \| `null`\>

The page, or `null` when the feed is off (the host lists).

***

### DataPointBudget

What one invocation's dataset bindings share: the point count.

#### Properties

##### written

```ts
written: number;
```

Points written so far in the invocation.

***

### DataPointInput

One data point, as Workers Analytics Engine's `writeDataPoint` takes it.

#### Properties

##### blobs?

```ts
blobs?: DataPointInputValue[];
```

Dimensions, `blob1` onwards: at most 20, together at most 16 KiB.

##### doubles?

```ts
doubles?: number[];
```

Numeric values, `double1` onwards: at most 20, each finite.

##### indexes?

```ts
indexes?: DataPointInputValue[];
```

The sampling key: at most one, at most 96 bytes.

***

### DeltaPage

One store page after the delta filter.

#### Properties

##### books

```ts
books: ScanBook[];
```

Titles to send: all of them on a full pass, the changed ones on a delta pass.

##### complete

```ts
complete: boolean;
```

True when this reply replaces the account's whole listing (a full pass's last page).

##### removed

```ts
removed: string[];
```

On a delta pass's last page: product ids gone since the base pass.

##### syncToken

```ts
syncToken: string;
```

On the last page with the binding granted: the account's next sync token.

***

### DiscoverBinding

`DISCOVER` binding, present when an Administrator approved
`[bindings.discover.search]`, `[bindings.discover.shelves]` or
`[bindings.discover.matches]`. Only `matches` answers prices, to a patron
who may see them.

Every method throws a `PluginError` as [LibraryBinding](#librarybinding)'s do, with
`DISCOVER_CALLS_PER_MINUTE` as its budget.

#### Example

```ts
const found = await env.DISCOVER?.search?.({ query: "wolf hall" });
```

#### Properties

##### shelves?

```ts
shelves?: DiscoverShelves;
```

What the library recommends to a patron.

#### Methods

##### matches()?

```ts
matches?(ask): Promise<BookMatch[]>;
```

Says how well books from anywhere go with a patron's taste, and whether
the library has them where that patron can see it. Keep the answer
between you and that patron: it tells what they like.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ask` | [`MatchAsk`](#matchask) | Whose taste, and up to `MAX_MATCH_BOOKS` books. With `withOffers`, up to `MAX_OFFER_BOOKS`, and the stores are asked too. For a single book, `radarLimit` requests 1 to 6 private taste axes when the score is known and the plugin has `library.books:read`. |

###### Returns

`Promise`\<[`BookMatch`](generated.md#bookmatch)[]\>

One match for each book, in the order asked.

##### search()?

```ts
search?(search): Promise<StoreBookPage>;
```

Searches the stores the library is connected to.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `search` | [`StoreSearch`](generated.md#storesearch) | What to look for, whose view, and where to continue. |

###### Returns

`Promise`\<[`StoreBookPage`](generated.md#storebookpage)\>

One page, the best first. With `forPatron` it can hold fewer
books than asked for, or none, while more follow.

***

### DiscoverShelves

`env.DISCOVER.shelves`: what the library recommends to a patron.

#### Methods

##### get()

```ts
get(query): Promise<StoreBookPage>;
```

Lists the books on one shelf, the best first.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query` | [`ShelfQuery`](generated.md#shelfquery) | Whose shelf, which one, and where to continue. |

###### Returns

`Promise`\<[`StoreBookPage`](generated.md#storebookpage)\>

One page.

##### list()

```ts
list(patronId): Promise<ShelfInfo[]>;
```

Lists a patron's shelves in the order they see them.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `patronId` | `string` | Whose. |

###### Returns

`Promise`\<[`ShelfInfo`](generated.md#shelfinfo)[]\>

The shelves; none while the library has not worked them out yet.

***

### EntityPageWindow

The slice of a store's full entity list that one page names.

#### Properties

##### end

```ts
end: number;
```

One past the last index on the page.

##### nextPage?

```ts
nextPage?: number;
```

The page to ask for next, when items follow this page.

##### start

```ts
start: number;
```

First index on the page.

***

### ExecuteStreamLimits

What a receiver lets a streamed reply grow to.

#### Properties

##### bytesLimit

```ts
bytesLimit: "maxStreamedResultBytes" | "maxAtomicResultBytes";
```

Capability field `maxBytes` came from, for the error it raises.

##### maxBytes

```ts
maxBytes: number;
```

Encoded reply budget in bytes (`0` = only the framing slack).

##### maxRows

```ts
maxRows: number;
```

Rows one statement may return (`0` = unlimited).

##### rowsLimit

```ts
rowsLimit: "maxStreamedResultRows" | "maxResultRows";
```

Capability field `maxRows` came from, for the error it raises.

***

### FetchedFile

One file of a streamed fetch, as a storefront returns it.

#### Extends

- `Omit`\<[`FetchedStream`](generated.md#fetchedstream), `"body"` \| `"startOffset"`\>

#### Properties

##### body

```ts
body: FetchBodySource;
```

The file's bytes from `startOffset` to the end.

##### contentType?

```ts
contentType?: string;
```

MIME type when the guest knows it (`audio/mp4`, `application/epub+zip`,
`image/jpeg`); the host sniffs the file either way.
Omitted when absent (wire zero value).

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`contentType`](generated.md#contenttype-1)

##### durationMs?

```ts
durationMs?: number;
```

Playing time of the file in milliseconds, for audio, when known.
Omitted when absent (wire zero value).

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`durationMs`](generated.md#durationms-1)

##### key

```ts
key: string;
```

Stable name of the file across attempts at the same title (`part-003`,
`cover`): 1 to `maxFetchKeyBytes` of `[a-z0-9-]`, unique in the list,
never a path, and not a name Windows keeps for a device (`con`, `prn`,
`aux`, `nul`, `com0`-`com9`, `lpt0`-`lpt9`). The host names its own
files and refuses the whole reply on a bad or repeated key.

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`key`](generated.md#key-1)

##### role

```ts
role: 
  | "unspecified"
  | "part"
  | "whole"
  | "cover"
  | "catalogRecord"
  | "annotations"
  | "archive"
  | "companionPdf";
```

What the file is to the edition.

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`role`](generated.md#role-2)

##### size?

```ts
size?: number;
```

Total length of the file in bytes, when known. The host refuses a file
larger than its remaining scratch budget before reading it, and treats
a body that ends short of it as a retryable failure.
Omitted when absent (wire zero value).

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`size`](generated.md#size)

##### startOffset?

```ts
startOffset?: number;
```

Byte offset of the file where `body` begins: `0` (the default) or the
offset the host asked for in `FetchTitleParams.resume`.

##### title?

```ts
title?: string;
```

Part title (disc or chapter label), for a `part`.
Omitted when absent (wire zero value).

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`title`](generated.md#title-7)

##### validator?

```ts
validator?: string;
```

Version of the file at the store (an ETag, a Last-Modified value, or a
guest-chosen token), at most `maxFetchValidatorBytes`; empty when
unknown. Echoed in the next attempt's `FetchResume.validator`. Without
one, the host resumes only when `size` matches the earlier attempt's.
Omitted when absent (wire zero value).

###### Inherited from

[`FetchedStream`](generated.md#fetchedstream).[`validator`](generated.md#validator)

***

### FollowsActivity

`env.ACTIVITY.follows`: the series and people patrons follow.

#### Methods

##### add()

```ts
add(follow): Promise<"saved" | "unchanged" | "outdated">;
```

Follows a series or a person (`activity.follows:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `follow` | [`ForPatron`](#forpatron)\<[`ActivityFollowRef`](generated.md#activityfollowref)\> | The patron and what to follow. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when the patron already follows it.

##### list()

```ts
list(options?): Promise<ActivityEntries<FollowEntry>>;
```

Looks up follows (`activity.follows:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Whose follows, and where to continue; `workId` is refused. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`FollowEntry`](generated.md#followentry)\>\>

One page.

##### remove()

```ts
remove(follow): Promise<"saved" | "unchanged" | "outdated">;
```

Stops following one (`activity.follows:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `follow` | [`ForPatron`](#forpatron)\<[`ActivityFollowRef`](generated.md#activityfollowref)\> | The patron and what to stop following. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when the patron did not follow it.

***

### GelfOptions

Options for [gelfMessage](#gelfmessage-1).

#### Properties

##### host?

```ts
host?: string;
```

`host`; default the resource's `host.name`, then `service.instance.id`, then `service.name`, then `bookclerk`.

***

### HecEvent

One Splunk HEC event (`POST /services/collector/event`).

#### Properties

##### event

```ts
event: string;
```

The record's body text.

##### fields

```ts
fields: Record<string, string>;
```

Indexed fields: severity, ids, scope and the record's attributes, as text.

##### host?

```ts
host?: string;
```

The host the event came from, when known.

##### index?

```ts
index?: string;
```

The index, when chosen.

##### source?

```ts
source?: string;
```

The event's source, when known.

##### sourcetype

```ts
sourcetype: string;
```

The event's source type.

##### time

```ts
time: number;
```

Seconds since the Unix epoch, millisecond precision.

***

### HecOptions

Options for [hecEvents](#hecevents).

#### Properties

##### host?

```ts
host?: string;
```

`host`; default the resource's `host.name`, else `service.instance.id`.

##### index?

```ts
index?: string;
```

The index to write to; the token's default when absent.

##### source?

```ts
source?: string;
```

`source`; default the resource's `service.name`.

##### sourcetype?

```ts
sourcetype?: string;
```

`sourcetype`; default `bookclerk:log`.

***

### HtmlText

A run of text in the tree.

#### Properties

##### parent

```ts
readonly parent: HtmlElement;
```

The element holding it.

##### text

```ts
readonly text: string;
```

The text, references decoded.

##### type

```ts
readonly type: "text";
```

Always `"text"`.

***

### LeasedMessage

One leased message.

#### Properties

##### body

```ts
body: Uint8Array;
```

The message body.

##### receipt

```ts
receipt: string;
```

The lease to acknowledge or release it by.

***

### LibraryBinding

`LIBRARY` binding, present when an Administrator approved any of the
plugin's `[bindings.library.*]` rows, or an event row that reads the same
area. A part is present when reading or changing it is approved.

A lookup with `forPatron` answers only what that patron may see. Every
method throws a `PluginError`: `forbidden` for what was not approved,
`invalid_params` for a malformed call, `not_found` for a book or patron
the library does not know, `rate_limited` past
`LIBRARY_CALLS_PER_MINUTE`, `unavailable` when it is worth trying again.

#### Example

```ts
const page = await env.LIBRARY?.books?.search({ query: "wolf hall", forPatron: patronId });
```

#### Properties

##### books?

```ts
books?: LibraryBooks;
```

The books the library has.

##### downloads?

```ts
downloads?: LibraryDownloads;
```

How far downloads are, and asking for one.

##### fingerprints?

```ts
fingerprints?: LibraryFingerprints;
```

What the stored audio sounds like.

##### holdings?

```ts
holdings?: LibraryHoldings;
```

Who bought or shared which editions.

##### listings?

```ts
listings?: LibraryListings;
```

What the stores say about the editions held.

***

### LibraryBooks

`env.LIBRARY.books`: the books the library has.

#### Methods

##### get()

```ts
get(lookup): Promise<LibraryBook>;
```

Reads one book with its editions, series and people.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `lookup` | [`BookLookup`](generated.md#booklookup) | The book, and whose view. |

###### Returns

`Promise`\<[`LibraryBook`](generated.md#librarybook)\>

The book; an episode answers its podcast.

##### names()

```ts
names(query): Promise<NamePage>;
```

Lists the series, authors or narrators of the library's books by name.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query` | [`NameQuery`](generated.md#namequery) | Which, whose view, and where to continue. |

###### Returns

`Promise`\<[`NamePage`](generated.md#namepage)\>

One page.

##### search()

```ts
search(search?): Promise<BookPage>;
```

Finds books by words, the best first, or walks all of them by title.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `search?` | [`BookSearch`](generated.md#booksearch) | The words, whose view, and where to continue. |

###### Returns

`Promise`\<[`BookPage`](generated.md#bookpage)\>

One page.

***

### LibraryDownloads

`env.LIBRARY.downloads`: how far downloads are, and asking for one.

#### Methods

##### list()

```ts
list(query?): Promise<DownloadPage>;
```

Lists downloads (`library.downloads:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query?` | `Partial`\<[`DownloadQuery`](generated.md#downloadquery)\> | Which, and where to continue; without `state`, all of them. |

###### Returns

`Promise`\<[`DownloadPage`](generated.md#downloadpage)\>

One page, in an order that does not say when they were asked for.

##### request()

```ts
request(ask): Promise<"unchanged" | "queued">;
```

Asks for a download of a book that a store account here holds
(`library.downloads:write`). It waits its turn like any other.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ask` | [`DownloadAsk`](generated.md#downloadask) | The book, and the patron it is for. |

###### Returns

`Promise`\<`"unchanged"` \| `"queued"`\>

`unchanged` when the library has the book, or was asked before.

***

### LibraryFingerprints

`env.LIBRARY.fingerprints`: what the stored audio sounds like. A
fingerprint identifies a recording and cannot be played.

#### Methods

##### get()

```ts
get(read): Promise<FingerprintBytes>;
```

Reads one fingerprint's bytes, at most `MAX_FINGERPRINT_READ_BYTES` at
a time. All of them together hash to its digest.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `read` | `Pick`\<[`FingerprintRead`](generated.md#fingerprintread), `"digest"`\> & `Partial`\<[`FingerprintRead`](generated.md#fingerprintread)\> | Its digest, and the first byte wanted. |

###### Returns

`Promise`\<[`FingerprintBytes`](generated.md#fingerprintbytes)\>

The bytes, and the size of the whole fingerprint.

##### list()

```ts
list(query?): Promise<FingerprintPage>;
```

Lists the stored copies whose every audio file has a fingerprint.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query?` | [`FingerprintQuery`](generated.md#fingerprintquery) | Where to continue. |

###### Returns

`Promise`\<[`FingerprintPage`](generated.md#fingerprintpage)\>

One page, by edition; it can hold fewer copies than asked for
while more follow.

***

### LibraryHoldings

`env.LIBRARY.holdings`: who bought or shared which editions.

#### Methods

##### list()

```ts
list(query?): Promise<HoldingPage>;
```

Lists holdings. They name patrons only when
`library.holdings.identity:read` is approved too.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query?` | [`HoldingQuery`](generated.md#holdingquery) | Which, and where to continue. |

###### Returns

`Promise`\<[`HoldingPage`](generated.md#holdingpage)\>

One page, in an order that says nothing about who they belong to.

***

### LibraryListings

`env.LIBRARY.listings`: what the stores say about the editions the
library's store accounts hold. It names no account and no patron.

#### Methods

##### list()

```ts
list(query?): Promise<ListingPage>;
```

Lists what each store says about each edition.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query?` | [`ListingQuery`](generated.md#listingquery) | Where to continue. |

###### Returns

`Promise`\<[`ListingPage`](generated.md#listingpage)\>

One page, in an order that says nothing about the editions.

***

### LimitExceeded

A negotiated SQL-v1 cap that a request or its result exceeded
(`limit_exceeded` errors).

#### Properties

##### cap

```ts
cap: number;
```

The negotiated cap.

##### limit

```ts
limit: string;
```

Capability field name as advertised (`maxResultBytes`, `maxRequestBytes`, ...).

##### used

```ts
used: number;
```

The observed value that exceeded `cap`.

***

### LogRecordEntry

One log record of a `records` batch.

#### Properties

##### attributes

```ts
attributes: Record<string, RecordValue>;
```

The record's attributes.

##### body

```ts
body: RecordValue;
```

The message: usually a string.

##### eventName?

```ts
eventName?: string;
```

The event the record names, when it names one.

##### observedTimeUnixNano

```ts
observedTimeUnixNano: string;
```

When the host saw it, in nanoseconds since the Unix epoch, as decimal text.

##### scope

```ts
scope: string;
```

Instrumentation scope (the source's module).

##### severityNumber

```ts
severityNumber: number;
```

OTel severity number: 1-4 TRACE, 5-8 DEBUG, 9-12 INFO, 13-16 WARN, 17-20 ERROR, 21-24 FATAL; 0 unset.

##### severityText

```ts
severityText: string;
```

Severity as the source spelled it (`INFO`); may be empty.

##### spanId?

```ts
spanId?: string;
```

Span id as lower-case hex, when the record has one.

##### timeUnixNano

```ts
timeUnixNano: string;
```

When the event happened, in nanoseconds since the Unix epoch, as decimal text.

##### traceId?

```ts
traceId?: string;
```

Trace id as lower-case hex, when the record has one.

***

### LokiOptions

Options for [lokiPush](#lokipush-1).

#### Properties

##### labels?

```ts
labels?: readonly string[];
```

Attribute names to send as stream labels besides `service_name` and
`level`: each is looked up on the record, then on the resource. Keep
them few: each distinct value starts a stream.

##### structuredMetadata?

```ts
structuredMetadata?: boolean;
```

Whether to send the other attributes, the trace and span ids and the
scope as structured metadata (Loki 3 and later). Default `true`; with
`false` they are left out.

***

### LokiPush

A Loki push request body (`POST /loki/api/v1/push`, JSON).

#### Properties

##### streams

```ts
streams: object[];
```

The streams, in order of their first record.

###### stream

```ts
stream: Record<string, string>;
```

###### values

```ts
values: LokiValue[];
```

***

### MetricsDatasetBinding

`env.<BINDING>` for one `[[metrics.datasets]]` row.

#### Methods

##### writeDataPoint()

```ts
writeDataPoint(point?): void;
```

Write one data point. Returns at once; the host receives the point
before the invocation ends.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `point?` | [`DataPointInput`](#datapointinput) | Blobs (attributes), doubles (values) and an optional index (sampling key). |

###### Returns

`void`

###### Throws

PluginError `invalid_params` for a point past a limit,
  `limit_exceeded` past `maxDataPointsPerInvocation` points in one
  invocation.

***

### NotificationQueue

A queue of notification messages with leases.

#### Methods

##### delete()

```ts
delete(receipts): Promise<void>;
```

Acknowledges handled messages.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `receipts` | `string`[] | Their leases. |

###### Returns

`Promise`\<`void`\>

Resolves once recorded.

##### receive()

```ts
receive(max): Promise<Received>;
```

Leases up to `max` waiting messages.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `max` | `number` | Most messages, 1 to 10. |

###### Returns

`Promise`\<[`Received`](#received)\>

The messages.

##### release()

```ts
release(receipts): Promise<void>;
```

Offers messages again on the next receive.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `receipts` | `string`[] | Their leases. |

###### Returns

`Promise`\<`void`\>

Resolves once recorded.

***

### ObjectPage

One page of a backend listing.

#### Properties

##### nextCursor?

```ts
nextCursor?: string;
```

Cursor for the next page; absent on the last page.

##### objects

```ts
objects: ObjectInfo[];
```

Objects on the page, in the backend's order.

***

### ObjectStore

The calls a bucket-style backend makes. Keys are the host's object keys;
the backend adds its own prefix. Every failure is a [PluginError](#pluginerror):
`not_found`, `invalid_params` (a key the backend cannot hold),
`payload_too_large`, `invalid_cursor`, `conflict`, or `internal`.

#### Properties

##### conditionalWrites?

```ts
readonly conditionalWrites?: "atomic" | "checked";
```

How [ObjectStore.putConditional](#putconditional) keeps its condition: `atomic`
(the service enforces it), `checked` (it writes, then checks and removes
a write that lost), or absent when there is no `putConditional`.

##### prefixBytes

```ts
readonly prefixBytes: number;
```

UTF-8 bytes of the backend's own key prefix, for key translation.

##### serverCopy

```ts
readonly serverCopy: boolean;
```

Whether [ObjectStore.copy](#copy-1) runs on the server (no bytes through the plugin).

#### Methods

##### copy()

```ts
copy(from, to): Promise<number>;
```

Copies `from` to `to` (on the server when [ObjectStore.serverCopy](#servercopy)).

The copy keeps the source's content type, checksum and commit token:
a commit publishes a stage with this call, and a repeated commit after
the stage is gone recognizes the published object by its token.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `from` | `string` | Source key. |
| `to` | `string` | Target key. |

###### Returns

`Promise`\<`number`\>

Bytes copied.

##### delete()

```ts
delete(key): Promise<void>;
```

Removes the object at `key`; a missing object is not an error.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<`void`\>

Resolves once it is gone.

##### deleteIfMatch()?

```ts
deleteIfMatch?(key, etag): Promise<void>;
```

Removes only the named identity using a provider-enforced condition or version id.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Source key. |
| `etag` | `string` | Nonempty ETag from the listing or probe. |

###### Returns

`Promise`\<`void`\>

Resolves when the provider has removed the listed identity.

##### get()

```ts
get(key, range): Promise<{
  body: ReadableStream<Uint8Array<ArrayBufferLike>>;
  object: StoredObject;
}>;
```

Streams the object at `key`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `range` | [`ByteRange`](plugin.md#byterange) \| `undefined` | A byte range already checked by [checkByteRange](#checkbyterange), or `undefined` for the whole object. |

###### Returns

`Promise`\<\{
  `body`: `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>;
  `object`: [`StoredObject`](#storedobject);
\}\>

The object and its body; `not_found` when it is missing.

##### head()

```ts
head(key): Promise<StoredObject | null>;
```

The object at `key`, or `null` when there is none.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<[`StoredObject`](#storedobject) \| `null`\>

The object, or `null`.

##### list()

```ts
list(
   prefix, 
   cursor, 
   limit
): Promise<ObjectPage>;
```

One page of objects under `prefix`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `prefix` | `string` | Key prefix. |
| `cursor` | `string` \| `undefined` | The previous page's cursor, or `undefined` to start. |
| `limit` | `number` | Most objects to return, already within `1..=MAX_LIST_PAGE`. |

###### Returns

`Promise`\<[`ObjectPage`](#objectpage)\>

The page.

##### put()

```ts
put(
   key, 
   body, 
   write
): Promise<WrittenObject>;
```

Stores `body` at `key`, replacing what is there.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | The bytes. |
| `write` | [`ObjectWrite`](#objectwrite) | Type, length, checksum and commit token. |

###### Returns

`Promise`\<[`WrittenObject`](#writtenobject)\>

What was stored.

##### putConditional()?

```ts
putConditional?(
   key, 
   body, 
   write, 
   condition
): Promise<WrittenObject>;
```

A conditional write, when the backend has one. Leave it out and
[ObjectStoreDestination](#objectstoredestination) probes first (not atomic).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | The bytes. |
| `write` | [`ObjectWrite`](#objectwrite) | Type, length, checksum and commit token. |
| `condition` | [`WriteCondition`](#writecondition) | The precondition. |

###### Returns

`Promise`\<[`WrittenObject`](#writtenobject)\>

What was stored; `conflict` when the condition failed.

##### repairPublishedDigest()?

```ts
repairPublishedDigest?(current, expected): Promise<void>;
```

Finish publishing a checksum stored separately from the object. Verify
the bytes and identity of `current` before recording `expected` for
that version. A mismatch must fail and leave the stage available.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `current` | [`StoredObject`](#storedobject) | The published object with a matching token and size. |
| `expected` | `Uint8Array` | The SHA-256 recorded on its retained stage. |

###### Returns

`Promise`\<`void`\>

***

### ObjectWrite

What a write stores alongside the bytes.

#### Properties

##### commitToken?

```ts
commitToken?: string;
```

Commit token to record on the object.

##### contentLength?

```ts
contentLength?: number;
```

Declared length; the backend refuses a body of another length.

##### contentType?

```ts
contentType?: string;
```

MIME type.

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

Expected SHA-256 of the body; the backend refuses a body that differs.

***

### OriginBinding

`env.ORIGIN`: the library as a relay `ingress` plugin reaches it. The host
serves each request on public `https` (never as loopback) with the client
address the plugin reports.

#### Methods

##### connect()

```ts
connect(request, options?): Promise<OriginConnectResult>;
```

Opens a WebSocket to the library for one upgrade the provider delivered.

Send `request` as the client sent it: the handshake fields
(`upgrade`, `connection`, `sec-websocket-key`, ...) are dropped and
the host makes its own; the requested subprotocols and cookies pass.
An accepted socket belongs to the instance, outlives this invocation
and needs `[sockets]`: its messages arrive on `webSocketMessage` and
its close on `webSocketClose`, like any socket from `SOCKETS.connect`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | `Request` | The upgrade request the provider delivered (a `GET`). |
| `options?` | [`OriginConnectOptions`](#originconnectoptions) | The client address and the socket's attachment. |

###### Returns

`Promise`\<[`OriginConnectResult`](#originconnectresult)\>

The socket, or the library's response when it did not
  upgrade.

###### Throws

`invalid_params` for a request the host refuses;
  `forbidden` without `[sockets]`; `limit_exceeded` when the instance
  holds its most sockets; `unavailable` when the library cannot serve.

##### fetch()

```ts
fetch(request, options?): Promise<Response>;
```

Serves one request through the library.

Only the path and query of `request.url` are sent; the library answers
on its own public origin. Connection headers (`connection`, `upgrade`,
...) and forwarding headers (`host`, `x-forwarded-*`, `forwarded`,
`x-real-ip`) are dropped.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | `Request` | The request the provider delivered. |
| `options?` | [`OriginFetchOptions`](#originfetchoptions) | The client address, when the provider reports one. |

###### Returns

`Promise`\<`Response`\>

The library's response; its body streams.

###### Throws

`invalid_params` for a request the host refuses
  (bad method, target or headers past `maxOriginHeaders` /
  `maxOriginHeaderBytes`); `unavailable` when the library cannot serve.

***

### OriginConnectOptions

Options for one [OriginBinding.connect](#connect).

#### Extends

- [`OriginFetchOptions`](#originfetchoptions)

#### Properties

##### attachment?

```ts
attachment?: unknown;
```

The socket's initial attachment (any JSON value), as on
`SOCKETS.connect`: a relay keeps here what pairs the socket with its
provider's side.

##### clientAddress?

```ts
clientAddress?: string;
```

IP address of the client from the provider's own connection metadata
(for example `cf-connecting-ip` on a Cloudflare relay). Omit it when the
provider gives none; never take it from a header the client controls.

###### Inherited from

[`OriginFetchOptions`](#originfetchoptions).[`clientAddress`](#clientaddress-1)

***

### OriginFetchOptions

Options for one [OriginBinding.fetch](#fetch).

#### Extended by

- [`OriginConnectOptions`](#originconnectoptions)

#### Properties

##### clientAddress?

```ts
clientAddress?: string;
```

IP address of the client from the provider's own connection metadata
(for example `cf-connecting-ip` on a Cloudflare relay). Omit it when the
provider gives none; never take it from a header the client controls.

***

### OriginTransport

The adapter's origin grant, as the author isolate reaches it. Never
throws: every failure comes back as `err`.

#### Methods

##### connect()

```ts
connect(head, attachment): Promise<OriginConnectTransportReply>;
```

Hand one WebSocket upgrade to the library.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `head` | [`OriginRequest`](generated.md#originrequest) | A `GET` with the client's subprotocols, cookies and client address; no connection fields. |
| `attachment` | `string` | The socket's initial attachment, base64. |

###### Returns

`Promise`\<[`OriginConnectTransportReply`](#originconnecttransportreply)\>

The route's answer or a typed failure.

##### fetch()

```ts
fetch(head, body): Promise<OriginTransportReply>;
```

Hand one request to the library.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `head` | [`OriginRequest`](generated.md#originrequest) | Method, origin-form target, header fields and client address. |
| `body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> \| `null` | Request body; `null` when the request has none. |

###### Returns

`Promise`\<[`OriginTransportReply`](#origintransportreply)\>

The library's response or a typed failure.

***

### OriginTransportResponse

One library response as the transport hands it to the author isolate.

#### Extends

- `OriginResponseHead`

#### Properties

##### body

```ts
body: ReadableStream<Uint8Array<ArrayBufferLike>> | null;
```

Response body; `null` when the response has none.

##### headers

```ts
headers: OriginHeader[];
```

Response header fields in order; repeated names stay separate.

###### Inherited from

`OriginResponseHead.headers`

##### status

```ts
status: number;
```

HTTP status code, 100 to 599.

###### Inherited from

`OriginResponseHead.status`

***

### OtlpPartialSuccess

What an OTLP export response's `partial_success` says.

#### Properties

##### message

```ts
message: string;
```

The receiver's reason or warning; empty when it gave none.

##### rejected

```ts
rejected: number;
```

Records (log records, spans or data points) the receiver refused.

***

### ParsedChange

One change read from a message, with what orders it.

#### Properties

##### change

```ts
change: ObjectChange;
```

The change.

##### sequencer

```ts
sequencer: string | null;
```

Per-key event sequencer (hex, sorts after zero-padding), or `null`.

##### time

```ts
time: string | null;
```

Comparable event time (text that sorts in time order), or `null`.

***

### PatronsBinding

`PATRONS` binding, present when an Administrator approved `[bindings.patrons]`.

Each call counts against `PATRON_CALLS_PER_MINUTE`; what is not approved
throws a `PluginError` `forbidden`.

#### Example

```ts
const patronId = await env.PATRONS?.linked(discordUserId);
if (!patronId) {
  const link = await env.PATRONS?.linkUrl({ externalId: discordUserId, label: "@riley" });
  // Send link.url to that person, and to nobody else.
}
```

#### Methods

##### linked()

```ts
linked(externalId): Promise<string | undefined>;
```

Finds the patron an outside account is linked to (`patrons:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `externalId` | `string` | The outside account's id. |

###### Returns

`Promise`\<`string` \| `undefined`\>

The patron, or `undefined` when it is linked to nobody.

##### linkUrl()

```ts
linkUrl(params): Promise<PatronLinkUrl>;
```

Makes a one-time address that links an outside account to the patron who
opens and confirms it (`patrons:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`PatronLinkParams`](generated.md#patronlinkparams) | The outside account's id, and the name the patron knows it by. |

###### Returns

`Promise`\<[`PatronLinkUrl`](generated.md#patronlinkurl)\>

The address, to be handed to that person alone.

##### list()

```ts
list(params?): Promise<PatronPage>;
```

Lists the active patrons by name (`patrons:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params?` | [`PatronListParams`](generated.md#patronlistparams) | Where to continue, and how many. |

###### Returns

`Promise`\<[`PatronPage`](generated.md#patronpage)\>

One page.

##### redeemCode()

```ts
redeemCode(params): Promise<string | undefined>;
```

Uses up a link code someone made in the web app (`patrons:write`). A
patron's code links the account it was typed from to them. A code that
does not work, or is mistyped, throws a `PluginError` `not_found`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`RedeemCodeParams`](generated.md#redeemcodeparams) | The code or its hash and, for a patron's, the account. |

###### Returns

`Promise`\<`string` \| `undefined`\>

Whom the account is now linked to; `undefined` for a library's code.

##### unlink()

```ts
unlink(externalId): Promise<void>;
```

Removes the link of an outside account, if there is one (`patrons:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `externalId` | `string` | The outside account's id. |

###### Returns

`Promise`\<`void`\>

***

### ProgressActivity

`env.ACTIVITY.progress`: how far patrons are, and their shelves.

#### Methods

##### list()

```ts
list(options?): Promise<ActivityEntries<ProgressEntry>>;
```

Looks up positions (`activity.progress:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Which positions, and where to continue. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`ProgressEntry`](generated.md#progressentry)\>\>

One page.

##### listStatuses()

```ts
listStatuses(options?): Promise<ActivityEntries<ReadingStatusEntry>>;
```

Looks up reading statuses (`activity.progress:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Which statuses, and where to continue. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`ReadingStatusEntry`](generated.md#readingstatusentry)\>\>

One page.

##### setFinished()

```ts
setFinished(finished): Promise<"saved" | "unchanged" | "outdated">;
```

Marks a book finished, or not (`activity.progress:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `finished` | [`ForPatron`](#forpatron)\<[`FinishedSet`](generated.md#finishedset)\> | The patron, the book and whether it is finished. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`outdated` when the library holds a newer change.

##### setPosition()

```ts
setPosition(position): Promise<"saved" | "unchanged" | "outdated">;
```

Sets how far a patron is (`activity.progress:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `position` | [`ForPatron`](#forpatron)\<[`PositionSet`](generated.md#positionset)\> | The patron, the book and the position. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`outdated` when the library holds a newer position.

##### setStatus()

```ts
setStatus(status): Promise<"saved" | "unchanged" | "outdated">;
```

Puts a book on a shelf, or takes it off (`activity.progress:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `status` | [`ForPatron`](#forpatron)\<[`ReadingStatusSet`](generated.md#readingstatusset)\> | The patron, the book and the shelf. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`outdated` when the library holds a newer change.

***

### QueueFeedOptions

Options for [QueueFeed](#queuefeed).

#### Properties

##### kv

```ts
kv: KvNamespaceBinding;
```

KV binding the feed's state lives in.

##### parse

```ts
parse: MessageParser;
```

Reads one message into changes.

##### queue

```ts
queue: NotificationQueue;
```

Where the messages come from.

##### stateKey

```ts
stateKey: string;
```

KV key of the state; name it after the queue, bucket and prefix so a
changed setting starts a new feed.

***

### RatingsActivity

`env.ACTIVITY.ratings`: the stars patrons gave books.

#### Methods

##### list()

```ts
list(options?): Promise<ActivityEntries<RatingEntry>>;
```

Looks up ratings (`activity.ratings:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Which ratings, and where to continue. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`RatingEntry`](generated.md#ratingentry)\>\>

One page.

##### remove()

```ts
remove(rating): Promise<"saved" | "unchanged" | "outdated">;
```

Removes the ratings of a book (`activity.ratings:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rating` | [`ForPatron`](#forpatron)\<[`ActivityRemove`](generated.md#activityremove)\> | The patron and the book. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when there was none.

##### save()

```ts
save(rating): Promise<"saved" | "unchanged" | "outdated">;
```

Rates a book (`activity.ratings:write`). A rating left out is kept.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rating` | [`ForPatron`](#forpatron)\<[`RatingSet`](generated.md#ratingset)\> | The patron, the book and the stars. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`outdated` when the library holds a newer rating.

***

### Received

What one receive returned.

#### Properties

##### messages

```ts
messages: LeasedMessage[];
```

Leased messages, oldest first.

##### missed

```ts
missed: boolean;
```

True when the queue dropped messages since the last receive.

***

### RecordsDocument

A parsed `records` batch body.

#### Properties

##### records

```ts
records: LogRecordEntry[];
```

The batch's records, in order.

##### resource

```ts
resource: Record<string, RecordValue>;
```

The host's resource attributes (`service.name`, `service.version`, ...).

***

### ReviewsActivity

`env.ACTIVITY.reviews`: which books patrons reviewed.

#### Methods

##### list()

```ts
list(options?): Promise<ActivityEntries<ReviewEntry>>;
```

Looks up reviews (`activity.reviews:read`). The text is not handed out.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Which reviews, and where to continue. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`ReviewEntry`](generated.md#reviewentry)\>\>

One page.

##### remove()

```ts
remove(review): Promise<"saved" | "unchanged" | "outdated">;
```

Removes a review (`activity.reviews:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `review` | [`ForPatron`](#forpatron)\<[`ActivityRemove`](generated.md#activityremove)\> | The patron and the book. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when there was none.

##### save()

```ts
save(review): Promise<"saved" | "unchanged" | "outdated">;
```

Writes a review (`activity.reviews:write`). It stays in the library.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `review` | [`ForPatron`](#forpatron)\<[`ReviewSet`](generated.md#reviewset)\> | The patron, the book and the text. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`outdated` when the library holds a newer review.

***

### StoredObject

One stored object as the backend reports it.

#### Extends

- [`ObjectMetadata`](plugin.md#objectmetadata)

#### Properties

##### commitToken?

```ts
commitToken?: string;
```

The commit token the object was written under, when it carries one.

##### contentType?

```ts
contentType?: string;
```

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`contentType`](plugin.md#contenttype-1)

##### etag?

```ts
etag?: string;
```

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`etag`](plugin.md#etag-1)

##### key

```ts
key: string;
```

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`key`](plugin.md#key-3)

##### modifiedAtMs?

```ts
modifiedAtMs?: number;
```

Last modification time, UTC unix milliseconds.

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`modifiedAtMs`](plugin.md#modifiedatms-1)

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`sha256`](plugin.md#sha256)

##### signature?

```ts
signature?: string;
```

Opaque change signature, as [ObjectInfo.signature](plugin.md#signature).

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`signature`](plugin.md#signature-1)

##### size

```ts
size: number;
```

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`size`](plugin.md#size-1)

##### versionId?

```ts
versionId?: string;
```

Backend object version id (versioned buckets).

###### Inherited from

[`ObjectMetadata`](plugin.md#objectmetadata).[`versionId`](plugin.md#versionid-1)

***

### StorePage

One page of a storefront's own library listing, as the plugin fetched it.

#### Properties

##### books

```ts
books: ScanBook[];
```

Titles on this store page, in the store's order; any number of them.

##### complete?

```ts
complete?: boolean;
```

On the last store page: whether the pass listed every title the account
holds (a full pass). Ignored on earlier pages.

##### next?

```ts
next?: string;
```

The storefront's own cursor for the store page after this one; empty or
absent when this is the last store page.

##### removed?

```ts
removed?: string[];
```

Product ids gone from the account since `ScanParams.syncToken`, on a
delta pass only; any number of them.

##### storePages?

```ts
storePages?: number;
```

Storefront requests this fetch took; 1 when absent.

##### syncToken?

```ts
syncToken?: string;
```

On the last store page: the token the host sends as
`ScanParams.syncToken` on the account's next pass. Ignored on earlier
pages.

***

### StreamCopySpec

JSON payload of a `stream_copy` job.

#### Properties

##### from

```ts
from: string;
```

Source object key, read from `controller.input`.

##### to

```ts
to: string;
```

Destination object key, written to `controller.output`.

***

### StreamedFetch

What `fetchTitle` returns: the reply with streamed files.

#### Extends

- `Omit`\<[`PlainFetch`](generated.md#plainfetch), `"files"`\>

#### Properties

##### chapterKind

```ts
chapterKind: "unknown" | "chapters" | "tracks";
```

What `chapters` marks. The host ranks literary chapters above track
boundaries when it decides an edition's chapters.

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`chapterKind`](generated.md#chapterkind)

##### chapters

```ts
chapters: ChapterMarker[];
```

Chapter markers; empty when unknown.

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`chapters`](generated.md#chapters-3)

##### files

```ts
files: FetchedFile[];
```

The files, in the order the host drains them.

##### leadInCutMs?

```ts
leadInCutMs?: number;
```

Milliseconds of the store's own timeline cut from the start of these
files (a brand intro the guest trimmed); 0 when nothing was cut. The
host adds it to a position on the files before it sends the position
to the store, and takes it off a position the store reports.
Omitted when absent (wire zero value).

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`leadInCutMs`](generated.md#leadincutms)

##### mediaKind

```ts
mediaKind: "unspecified" | "audio" | "ebook" | "print";
```

Carrier of what was fetched. Must be one of the storefront's declared
`MediaSupport.fetches`; `unspecified` is refused.

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`mediaKind`](generated.md#mediakind-4)

##### pdfUrl?

```ts
pdfUrl?: string;
```

Retired: hosts ignore it and never fetch an address a guest names. Hand
the PDF back as a `companionPdf` file.
Omitted when absent (wire zero value).

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`pdfUrl`](generated.md#pdfurl)

##### refreshedCredentials?

```ts
refreshedCredentials?: Uint8Array<ArrayBufferLike>;
```

The account's credentials as the guest holds them after refreshing them
during the fetch, as in `ScanPage.refreshedCredentials`. Empty when
nothing changed.
Omitted when absent (wire zero value).

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`refreshedCredentials`](generated.md#refreshedcredentials)

##### tailCutMs?

```ts
tailCutMs?: number;
```

Milliseconds of the store's own timeline cut from the end of these
files (a brand outro the guest trimmed); 0 when nothing was cut.
Omitted when absent (wire zero value).

###### Inherited from

[`PlainFetch`](generated.md#plainfetch).[`tailCutMs`](generated.md#tailcutms)

***

### StreamedStatement

One statement's result as a cursor: its columns, then pages of rows.

#### Properties

##### columns

```ts
columns: DbColumn[];
```

Column metadata aligned with each row.

##### rows

```ts
rows: AsyncIterable<DbRow[]>;
```

The rows, a page at a time, in order.

***

### SyslogOptions

Options for [syslogLine](#syslogline).

#### Properties

##### appName?

```ts
appName?: string;
```

APP-NAME; default the resource's `service.name`.

##### bom?

```ts
bom?: boolean;
```

Whether MSG starts with a byte order mark, marking it UTF-8; default `false`.

##### facility?

```ts
facility?: number;
```

Facility, 0 to 23; default 1 (user-level).

##### hostname?

```ts
hostname?: string;
```

HOSTNAME; default the resource's `host.name`, else `service.instance.id`.

##### maxBytes?

```ts
maxBytes?: number;
```

Longest message in bytes; default 8192, at least 480.

##### msgid?

```ts
msgid?: string;
```

MSGID; default `-`.

##### structuredDataId?

```ts
structuredDataId?: string;
```

SD-ID of the structured data element; default `bookclerk@32473`.

***

### TailEvent

What started a unit of work; only the fields its kind has are set.

#### Properties

##### eventType?

```ts
eventType?: string;
```

The type of a delivered event.

##### jobKind?

```ts
jobKind?: string;
```

The kind of a job.

##### kind

```ts
kind: TailEventKind;
```

The kind of work.

##### method?

```ts
method?: string;
```

The HTTP method of a request.

##### plugin?

```ts
plugin?: string;
```

The plugin a delivery or call went to.

##### route?

```ts
route?: string;
```

The matched route template of a request (never the raw path).

##### rpcMethod?

```ts
rpcMethod?: string;
```

The plugin method a call ran (Cloudflare's `rpcMethod`).

##### service?

```ts
service?: string;
```

The service a pass belongs to.

##### status?

```ts
status?: number;
```

The HTTP status a request answered.

***

### TailException

One error of a tail item.

#### Properties

##### message

```ts
message: string;
```

The error's message, after redaction.

##### name

```ts
name: string;
```

The error's kind (`error.type`), or `Error` when it has none.

##### timestamp

```ts
timestamp: number;
```

When it happened, in milliseconds since the Unix epoch.

***

### TailItem

One finished unit of work and what it logged.

#### Properties

##### event

```ts
event: TailEvent;
```

What started it.

##### eventTimestamp

```ts
eventTimestamp: number;
```

When it started, in milliseconds since the Unix epoch.

##### exceptions

```ts
exceptions: TailException[];
```

The errors it ended with or logged at `ERROR`, oldest first.

##### logs

```ts
logs: TailLog[];
```

The log lines recorded while it ran, oldest first.

##### outcome

```ts
outcome: TailOutcome;
```

How it ended.

##### scriptName

```ts
scriptName: string;
```

Who ran it: `bookclerkd` for the host, or the plugin's key.

##### spanId

```ts
spanId: string;
```

The span id of the unit of work, 16 lower-case hex digits.

##### traceId

```ts
traceId: string;
```

The W3C trace id, 32 lower-case hex digits.

##### truncated

```ts
truncated: boolean;
```

`true` when logs were dropped to keep the item within its caps.

##### wallTimeMs

```ts
wallTimeMs: number;
```

How long it ran, in milliseconds.

***

### TailLog

One log line of a tail item.

#### Properties

##### fields

```ts
fields: Record<string, TailValue>;
```

The line's structured fields, after redaction.

##### level

```ts
level: string;
```

`TRACE`, `DEBUG`, `INFO`, `WARN` or `ERROR`.

##### message

```ts
message: string;
```

The message, after redaction.

##### timestamp

```ts
timestamp: number;
```

When it was logged, in milliseconds since the Unix epoch.

***

### TcpSocket

A TCP socket, as Workers `Socket`.

#### Properties

##### closed

```ts
readonly closed: Promise<void>;
```

Resolves when the socket has closed.

##### opened

```ts
readonly opened: Promise<TcpSocketInfo>;
```

Resolves once connected (after the handshake for TLS).

##### readable

```ts
readonly readable: ReadableStream<Uint8Array<ArrayBufferLike>>;
```

Bytes from the server; plaintext after an upgrade.

##### writable

```ts
readonly writable: WritableStream<Uint8Array<ArrayBufferLike>>;
```

Bytes to the server; plaintext after an upgrade.

#### Methods

##### close()

```ts
close(): Promise<void>;
```

Closes both directions.

###### Returns

`Promise`\<`void`\>

##### startTls()

```ts
startTls(): TcpSocket;
```

Upgrades to TLS and returns the secure socket; this socket stops being
usable. Only on a socket opened with `secureTransport: "starttls"`, and
only once. Call it after reading the server's go-ahead.

###### Returns

[`TcpSocket`](#tcpsocket)

###### Throws

TypeError when the socket was not opened for STARTTLS or has
already upgraded.

***

### TcpSocketAddress

Where to connect, as Workers `connect()` takes it.

#### Properties

##### hostname

```ts
hostname: string;
```

Host name or IP address; IPv6 without brackets.

##### port

```ts
port: number;
```

TCP port, 1 to 65535.

***

### TcpSocketInfo

What [TcpSocket.opened](#opened) resolves to, as Workers `SocketInfo`.

#### Properties

##### localAddress?

```ts
localAddress?: string;
```

The local address workerd reports, when it reports one.

##### remoteAddress?

```ts
remoteAddress?: string;
```

The peer address workerd reports, when it reports one.

***

### TcpSocketOptions

Options for `connect()`, as Workers `SocketOptions`.

#### Properties

##### allowHalfOpen?

```ts
allowHalfOpen?: boolean;
```

Keep reading after the writable side closes (default `false`).

##### secureTransport?

```ts
secureTransport?: SecureTransport;
```

`"off"` (default): plain TCP. `"starttls"`: plain until
[TcpSocket.startTls](#starttls). `"on"`: TLS from the start.

***

### WireDataPoint

One data point as the host's `/metrics/write` route reads it.

#### Properties

##### blobs

```ts
blobs: WireDataPointValue[];
```

Blobs in position order.

##### doubles

```ts
doubles: number[];
```

Doubles in position order.

##### indexes

```ts
indexes: WireDataPointValue[];
```

The index, at most one.

***

### WishlistActivity

`env.ACTIVITY.wishlist`: the books patrons wish for.

#### Methods

##### add()

```ts
add(wish): Promise<"saved" | "unchanged" | "outdated">;
```

Wishes for a book (`activity.wishlist:write`). A book the library does
not know is looked up in the stores by its `asin`, `isbn` or
`productId`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `wish` | [`ForPatron`](#forpatron)\<[`WishAdd`](generated.md#wishadd)\> | The patron, the book, and what to show until a store answers. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when the patron already wished for it.

##### list()

```ts
list(options?): Promise<ActivityEntries<WishEntry>>;
```

Looks up open wishes (`activity.wishlist:read`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`ActivityListOptions`](#activitylistoptions) | Which wishes, and where to continue. |

###### Returns

`Promise`\<[`ActivityEntries`](#activityentries)\<[`WishEntry`](generated.md#wishentry)\>\>

One page.

##### remove()

```ts
remove(wish): Promise<"saved" | "unchanged" | "outdated">;
```

Stops wishing for a book (`activity.wishlist:write`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `wish` | [`ForPatron`](#forpatron)\<\{ `book`: [`BookRef`](generated.md#bookref); \}\> | The patron and the book. |

###### Returns

`Promise`\<`"saved"` \| `"unchanged"` \| `"outdated"`\>

`unchanged` when there was no such wish.

***

### WrittenObject

What a write stored.

#### Properties

##### bytesWritten

```ts
bytesWritten: number;
```

Bytes stored.

##### conditionCheckedFirst?

```ts
conditionCheckedFirst?: boolean;
```

True when a conditional write kept its condition with a probe before an
unconditional write (the service ignores write conditions), so it was
not atomic.

##### etag?

```ts
etag?: string;
```

The stored object's entity tag.

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

SHA-256 of the stored body.

## Type Aliases

### ActivityListOptions

```ts
type ActivityListOptions = Omit<ActivityQuery, "kind">;
```

What to look up on a part of [ActivityBinding](#activitybinding).

***

### AdapterBatchStatement

```ts
type AdapterBatchStatement = Pick<AdapterStatement, "sql" | "parameters" | "kind" | "maxRows" | "resultSelection"> & object;
```

The parts of an [AdapterStatement](generated.md#adapterstatement) an adapter executes.

`parameterSets` marks an execute-many statement. The batch runner hands
[AdapterTransaction.run](#run) one ordinary statement per set unless the
transaction offers [AdapterTransaction.runMany](#runmany), so `run` never sees
a statement with sets.

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `parameterSets?` | [`AdapterStatement`](generated.md#adapterstatement)\[`"parameterSets"`\] |

***

### DataPointInputValue

```ts
type DataPointInputValue = string | ArrayBuffer | ArrayBufferView | null;
```

A blob or index value: a string, bytes, or `null`.

***

### FetchBodySource

```ts
type FetchBodySource = 
  | Uint8Array
  | (() => 
  | FetchBodyValue
  | Promise<FetchBodyValue>);
```

A file body: bytes, or a function that makes the body on the host's first
read (a `Response` there must be a `200`, or a `206` starting at the
file's `startOffset`).

***

### FetchBodyValue

```ts
type FetchBodyValue = Response | ReadableStream<Uint8Array> | Uint8Array;
```

A file body a storefront hands back, opened when the host first reads it.

***

### FetchStorePage

```ts
type FetchStorePage = (storeCursor, params) => Promise<StorePage>;
```

Fetches one store page.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `storeCursor` | `string` | The storefront's own cursor: empty for the first store page of a pass, otherwise a [StorePage.next](#next-1) it returned. |
| `params` | [`ScanParams`](generated.md#scanparams) | The scan call's params (account, credential, sync token). |

#### Returns

`Promise`\<[`StorePage`](#storepage)\>

That store page.

***

### ForPatron

```ts
type ForPatron<T> = T & object;
```

A change with the patron it is made for, as events and `env.PATRONS` name them.

#### Type Parameters

| Type Parameter |
| ------ |
| <a id="type-parameter-t-1"></a> `T` |

#### Type Declaration

| Name | Type | Description |
| ------ | ------ | ------ |
| `patronId` | `string` | The patron to act for. |

***

### GelfMessage

```ts
type GelfMessage = object & object;
```

A GELF 1.1 message; additional fields start with `_`.

#### Type Declaration

| Name | Type | Description |
| ------ | ------ | ------ |
| `full_message?` | `string` | The whole body, when it has more than one line. |
| `host` | `string` | The host the message came from. |
| `level` | `number` | Syslog severity, 0 to 7. |
| `short_message` | `string` | The body's first line (without a trailing carriage return), or `-` when empty. |
| `timestamp` | `number` | Seconds since the Unix epoch, millisecond precision. |
| `version` | `"1.1"` | Always `1.1`. |

***

### HtmlNode

```ts
type HtmlNode = HtmlElement | HtmlText;
```

An element, or text.

***

### LokiValue

```ts
type LokiValue = 
  | [string, string]
  | [string, string, Record<string, string>];
```

One Loki stream entry: time in nanoseconds, line and structured metadata.

***

### MatchAsk

```ts
type MatchAsk = Omit<MatchQuery, "withOffers"> & Partial<Pick<MatchQuery, "withOffers">>;
```

An ask of `env.DISCOVER.matches`: where the books are sold is optional.

***

### MessageParser

```ts
type MessageParser = (body) => ParsedChange[];
```

Reads one message body into changes. Throw to drop an unreadable message
(the page then says it may have missed changes).

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `body` | `Uint8Array` |

#### Returns

[`ParsedChange`](#parsedchange)[]

***

### OriginConnectResult

```ts
type OriginConnectResult = 
  | {
  socket: HostWebSocket;
}
  | {
  response: Response;
};
```

What [OriginBinding.connect](#connect) answers.

#### Union Members

##### Type Literal

```ts
{
  socket: HostWebSocket;
}
```

| Name | Type | Description |
| ------ | ------ | ------ |
| `socket` | [`HostWebSocket`](env.md#hostwebsocket) | The library accepted: the socket, one of the instance's `SOCKETS`. |

***

##### Type Literal

```ts
{
  response: Response;
}
```

| Name | Type | Description |
| ------ | ------ | ------ |
| `response` | `Response` | The library answered without upgrading (`401`, `403`, `404`, ...). |

***

### OriginConnectTransportReply

```ts
type OriginConnectTransportReply = 
  | {
  ok: Record<string, unknown>;
}
  | {
  err: {
     code: string;
     message: string;
  };
};
```

One upgrade answer as the transport hands it over: the route's JSON
(`{"socket": {...}}` or `{"refused": {...}}`, bytes in base64), or a
typed failure.

***

### OriginTransportReply

```ts
type OriginTransportReply = 
  | {
  ok: OriginTransportResponse;
}
  | {
  err: {
     code: string;
     message: string;
  };
};
```

One transport answer: the library's response, or a typed failure.

***

### RecordValue

```ts
type RecordValue = 
  | string
  | number
  | boolean
  | null
  | RecordValue[]
  | {
[key: string]: RecordValue;
};
```

A plain JSON value, as attributes and bodies carry them.

***

### RelayFrame

```ts
type RelayFrame = 
  | {
  bytes: Uint8Array;
  kind: "data";
}
  | {
  kind: "tlsReady";
}
  | {
  kind: "tlsFailed";
  reason: string;
}
  | {
  kind: "tlsClosed";
};
```

One frame the relay sent.

***

### SecureTransport

```ts
type SecureTransport = "off" | "on" | "starttls";
```

How the socket uses TLS, as Workers `SocketOptions.secureTransport`.

***

### StreamedFrames

```ts
type StreamedFrames = () => 
  | StreamedFramesSource
| Promise<StreamedFramesSource>;
```

Frames an isolate adapter hands back lazily: a function the SDK calls in
the request where the host first reads the reply, so the query runs and
its rows leave the isolate while the host drains them. It returns the
frame bytes as a byte-oriented `ReadableStream`, an async iterable of
chunks, or one `Uint8Array`.

workerd does not let one request use I/O another request opened, so the
function must open its own connection or transaction; anything it captures
from the `executeStreamed` call is only read, never awaited on.

#### Returns

  \| [`StreamedFramesSource`](#streamedframessource)
  \| `Promise`\<[`StreamedFramesSource`](#streamedframessource)\>

***

### StreamedFramesSource

```ts
type StreamedFramesSource = 
  | ReadableStream<Uint8Array>
  | AsyncIterable<Uint8Array>
  | Uint8Array;
```

What a [StreamedFrames](#streamedframes) function returns.

***

### TailEventKind

```ts
type TailEventKind = "request" | "job" | "event" | "scheduled" | "pluginCall";
```

The kinds of work a tail item describes.

***

### TailOutcome

```ts
type TailOutcome = "ok" | "exception" | "exceededDeadline" | "canceled";
```

How a unit of work ended, in Cloudflare's words.

***

### TailValue

```ts
type TailValue = 
  | string
  | number
  | boolean
  | null
  | TailValue[]
  | {
[key: string]: TailValue;
};
```

A plain JSON value, as log fields carry them.

***

### TcpConnect

```ts
type TcpConnect = (address, options?) => TcpSocket;
```

`connect()` as this module exports it.

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `address` | `string` \| [`TcpSocketAddress`](#tcpsocketaddress) |
| `options?` | [`TcpSocketOptions`](#tcpsocketoptions) |

#### Returns

[`TcpSocket`](#tcpsocket)

***

### TcpDial

```ts
type TcpDial = (address, options) => TcpSocket;
```

The Workers `connect()` this module builds on: in an isolate,
`connect` from `cloudflare:sockets`; in tests, a fake.

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `address` | [`TcpSocketAddress`](#tcpsocketaddress) |
| `options` | \{ `allowHalfOpen`: `boolean`; `secureTransport`: `"off"`; \} |
| `options.allowHalfOpen` | `boolean` |
| `options.secureTransport` | `"off"` |

#### Returns

[`TcpSocket`](#tcpsocket)

***

### WireDataPointValue

```ts
type WireDataPointValue = 
  | string
  | null
  | {
  b64: string;
};
```

A blob or index as the host's `/metrics/write` route reads it.

***

### WriteCondition

```ts
type WriteCondition = 
  | {
  etag: string;
  kind: "ifMatch";
}
  | {
  kind: "ifNoneMatch";
};
```

A write's precondition.

## Variables

### DEFAULT\_ENTITY\_PAGE

```ts
const DEFAULT_ENTITY_PAGE: 20 = 20;
```

Books per entity page when the host sends no page size.

***

### DEFAULT\_PREFERRED\_LANGUAGE

```ts
const DEFAULT_PREFERRED_LANGUAGE: "en" = "en";
```

The language a person is assumed to want when they set none.

***

### FETCH\_STREAM\_TTL\_MS

```ts
const FETCH_STREAM_TTL_MS: number;
```

How long a registered body waits for the host's first read of its reply
before it is dropped, in milliseconds. Once the host has opened one of a
reply's bodies, the rest wait until the host opens them or lets them go
(`DELETE /fetch/stream`), however long one file takes.

***

### GUEST\_READ\_ONLY\_REPLAY\_PAYLOAD

```ts
const GUEST_READ_ONLY_REPLAY_PAYLOAD: "{\"readOnly\":true}" = '{"readOnly":true}';
```

Payload stored for a read-only guest batch instead of its rows: reads are
not gated, so they run again on replay and need no recorded result.

***

### GUEST\_RECEIPT\_CLAIM\_LOST

```ts
const GUEST_RECEIPT_CLAIM_LOST: "guest receipt claimed by a concurrent attempt; retry to replay it" = "guest receipt claimed by a concurrent attempt; retry to replay it";
```

`unavailable` message when a concurrent attempt committed the receipt
between this attempt's prior-receipt `SELECT` and its stub `INSERT`.

***

### GUEST\_RECEIPT\_PRIOR\_INDEX

```ts
const GUEST_RECEIPT_PRIOR_INDEX: 0 = 0;
```

Index of the prior-receipt `SELECT` inside a receipt wrap.

***

### GUEST\_RECEIPT\_RESULT\_LOST

```ts
const GUEST_RECEIPT_RESULT_LOST: "guest receipt committed without payload; original response lost" = "guest receipt committed without payload; original response lost";
```

Error text when a receipt committed but the reply it should hold was lost.

***

### GUEST\_RECEIPT\_STUB\_SUFFIX

```ts
const GUEST_RECEIPT_STUB_SUFFIX: 1 = 1;
```

Receipt stub `INSERT` after the guest statements.

***

### GUEST\_RECEIPT\_WRAP\_PREFIX

```ts
const GUEST_RECEIPT_WRAP_PREFIX: 1 = 1;
```

Prior-receipt `SELECT` statements ahead of the guest statements.

***

### GUEST\_REPLAY\_PAYLOAD\_MAX\_BYTES

```ts
const GUEST_REPLAY_PAYLOAD_MAX_BYTES: 65536 = 65536;
```

Largest replay payload, in UTF-8 bytes, a receipt stores for a write batch.

***

### HOST\_MIN\_STATEMENTS

```ts
const HOST_MIN_STATEMENTS: 100 = 100;
```

The `maxStatements` every adapter advertises at least (the host minimum).
A migration that fits it applies on every adapter.

***

### MAX\_ENTITY\_PAGE

```ts
const MAX_ENTITY_PAGE: 100 = 100;
```

Most books one page of a `listSeries` / `listContributor` reply may carry.

***

### MAX\_HOST\_KEY\_BYTES

```ts
const MAX_HOST_KEY_BYTES: 1024 = 1024;
```

Longest host key, in UTF-8 bytes.

***

### MAX\_OBJECT\_KEY\_BYTES

```ts
const MAX_OBJECT_KEY_BYTES: 1024 = 1024;
```

Longest object-store key, in UTF-8 bytes (prefix included).

***

### MAX\_PENDING\_FETCH\_STREAMS

```ts
const MAX_PENDING_FETCH_STREAMS: number;
```

Most bodies one isolate holds waiting for the host.

***

### MAX\_TAIL\_ITEM\_LOGS

```ts
const MAX_TAIL_ITEM_LOGS: 1000 = 1000;
```

Most log lines one tail item carries.

***

### MAX\_TCP\_FRAME\_PAYLOAD

```ts
const MAX_TCP_FRAME_PAYLOAD: number;
```

Largest payload one frame carries, in bytes.

***

### MAX\_TLS\_FAILURE\_REASON\_BYTES

```ts
const MAX_TLS_FAILURE_REASON_BYTES: 512 = 512;
```

Largest reason a TLS-failed frame carries, in bytes.

***

### METRICS\_WRITE\_CHUNK\_BYTES

```ts
const METRICS_WRITE_CHUNK_BYTES: number;
```

Body size the adapter aims for when it splits a write, in bytes.

***

### NAME\_SEPARATOR

```ts
const NAME_SEPARATOR: ", " = ", ";
```

Joins a name and its suffix ("Martin King, Jr.").

***

### NO\_FEED\_CURSOR

```ts
const NO_FEED_CURSOR: "none" = "none";
```

Cursor a destination with no feed (or a feed that is off) hands out.

***

### OTLP\_JSON\_CONTENT\_TYPE

```ts
const OTLP_JSON_CONTENT_TYPE: "application/json" = "application/json";
```

Content type of an OTLP/HTTP JSON body.

***

### OTLP\_PROTOBUF\_CONTENT\_TYPE

```ts
const OTLP_PROTOBUF_CONTENT_TYPE: "application/x-protobuf" = "application/x-protobuf";
```

Content type of an OTLP/HTTP protobuf body.

***

### PLUGIN\_MIGRATION\_APPLY\_OVERHEAD

```ts
const PLUGIN_MIGRATION_APPLY_OVERHEAD: 3 = 3;
```

Statements the host adds around a plugin migration's operations when it
applies it: two serialization-slot statements before them and the journal
insert after them.

***

### QUEUE\_LEASE\_MS

```ts
const QUEUE_LEASE_MS: number;
```

How long a received message stays leased: 12 hours, within the binding's cap.

***

### SCAN\_DELTA\_RETENTION\_SECONDS

```ts
const SCAN_DELTA_RETENTION_SECONDS: number;
```

How long, in seconds, an idle account's passes are kept: 21 days.

***

### SCAN\_STATE\_BINDING

```ts
const SCAN_STATE_BINDING: "SCAN_STATE" = "SCAN_STATE";
```

Binding name a storefront declares for its scan fingerprints.

***

### STAGE\_FOLDER

```ts
const STAGE_FOLDER: ".bookclerk-stage" = ".bookclerk-stage";
```

Folder under which staged writes wait for their commit.

***

### STARTTLS\_HOST\_SUFFIX

```ts
const STARTTLS_HOST_SUFFIX: ".starttls.bookclerk.invalid" = ".starttls.bookclerk.invalid";
```

Host-name suffix that asks the egress gate and relay for a framed tunnel.

***

### STREAM\_COPY\_COMMAND

```ts
const STREAM_COPY_COMMAND: "stream_copy" = "stream_copy";
```

The job command type this helper runs.

***

### STREAM\_FRAME\_TARGET\_BYTES

```ts
const STREAM_FRAME_TARGET_BYTES: number;
```

Encoded size an encoder aims for per `rows` frame (one wider row may exceed it).

***

### SYSLOG\_DEFAULT\_MAX\_BYTES

```ts
const SYSLOG_DEFAULT_MAX_BYTES: 8192 = 8192;
```

Default `SyslogOptions.maxBytes`, what RFC 5425 receivers should take.

***

### SYSLOG\_DEFAULT\_SD\_ID

```ts
const SYSLOG_DEFAULT_SD_ID: "bookclerk@32473" = "bookclerk@32473";
```

Default SD-ID (32473 is the private enterprise number for documentation).

***

### SYSLOG\_MIN\_MAX\_BYTES

```ts
const SYSLOG_MIN_MAX_BYTES: 480 = 480;
```

Smallest `SyslogOptions.maxBytes`: room for the header.

***

### TAIL\_HOST\_SCRIPT\_NAME

```ts
const TAIL_HOST_SCRIPT_NAME: "bookclerkd" = "bookclerkd";
```

`scriptName` of work the host itself ran (requests, jobs, passes).

## Functions

### abridgementFromFlag()

```ts
function abridgementFromFlag(isAbridged): "unknown" | "unabridged" | "abridged";
```

Whether an edition is abridged, from a store's flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `isAbridged` | `boolean` \| `null` \| `undefined` | The store's flag, if it sent one. |

#### Returns

`"unknown"` \| `"unabridged"` \| `"abridged"`

`unknown` without a flag, else `abridged` or `unabridged`.

***

### bodyText()

```ts
function bodyText(record): string;
```

The text of a record's body; an absent body is empty.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `record` | [`LogRecordEntry`](#logrecordentry) | The record. |

#### Returns

`string`

The message text.

***

### checkByteRange()

```ts
function checkByteRange(range, size?): ByteRange | undefined;
```

Checks a read range: a length of 0 is ambiguous (leave it out to read to
the end) and an offset plus length must stay a safe integer. With `size`,
the range must also lie within the object.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `range` | [`ByteRange`](plugin.md#byterange) \| `undefined` | The requested range, or `undefined`. |
| `size?` | `number` | The object's size, when known. |

#### Returns

[`ByteRange`](plugin.md#byterange) \| `undefined`

The range.

#### Throws

`invalid_params` for a range that cannot be read.

***

### clampPageLimit()

```ts
function clampPageLimit(limit): number;
```

Checks a list or batch page size: 0 asks for the most, and anything else
is clamped to `1..=MAX_LIST_PAGE`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limit` | `number` \| `undefined` | The requested size. |

#### Returns

`number`

The size to use.

***

### collectExecuteStream()

```ts
function collectExecuteStream(chunks, limits): Promise<ExecuteReply>;
```

Collects an async chunk source into one reply under `limits`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `chunks` | `AsyncIterable`\<`Uint8Array`\<`ArrayBufferLike`\>\> | Frame bytes as the transport delivers them. |
| `limits` | [`ExecuteStreamLimits`](#executestreamlimits) | Budget the stream is held to. |

#### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

The reassembled reply.

***

### createConnect()

```ts
function createConnect(dial): TcpConnect;
```

Builds `connect()` over a Workers-style `dial`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `dial` | [`TcpDial`](#tcpdial) | `connect` from `cloudflare:sockets`, or a test fake. |

#### Returns

[`TcpConnect`](#tcpconnect)

A `connect()` with working `startTls()` and `secureTransport: "on"`.

***

### credit()

```ts
function credit(name, role): Credit | undefined;
```

One credit at the role's default level, or none for a blank name.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The person's name. |
| `role` | \| `"author"` \| `"narrator"` \| `"translator"` \| `"editor"` \| `"illustrator"` \| `"publisher"` \| `"host"` \| `"cast"` \| `"adaptor"` | What they did. |

#### Returns

[`Credit`](generated.md#credit) \| `undefined`

The credit, or `undefined` when the name is blank.

***

### creditsFromDisplay()

```ts
function creditsFromDisplay(display, role): Credit[];
```

Credits for a store's display list ("Jane Doe & John Roe").

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `display` | `string` \| `null` \| `undefined` | The list, if the store sent one. |
| `role` | \| `"author"` \| `"narrator"` \| `"translator"` \| `"editor"` \| `"illustrator"` \| `"publisher"` \| `"host"` \| `"cast"` \| `"adaptor"` | What they did. |

#### Returns

[`Credit`](generated.md#credit)[]

A credit per name [splitDisplayNames](#splitdisplaynames) finds.

***

### creditsFromNames()

```ts
function creditsFromNames(names, role): Credit[];
```

Credits for a list of names, all with one role.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `names` | `Iterable`\<`string`\> | The names. |
| `role` | \| `"author"` \| `"narrator"` \| `"translator"` \| `"editor"` \| `"illustrator"` \| `"publisher"` \| `"host"` \| `"cast"` \| `"adaptor"` | What they did. |

#### Returns

[`Credit`](generated.md#credit)[]

A credit per non-blank name, in order.

***

### decodeExecuteStream()

```ts
function decodeExecuteStream(bytes, limits): ExecuteReply;
```

Decodes a whole frame sequence under `limits`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Every frame, concatenated. |
| `limits` | [`ExecuteStreamLimits`](#executestreamlimits) | Budget the stream is held to. |

#### Returns

[`ExecuteReply`](db-execute.md#executereply)

The reassembled reply.

#### Throws

See [ExecuteStreamDecoder.push](#push) and [ExecuteStreamDecoder.finish](#finish).

***

### decodeHtmlEntities()

```ts
function decodeHtmlEntities(raw): string;
```

Decodes HTML character references that end in `;`: named ones from the
WHATWG table, decimal (`&#39;`) and hex (`&#x27;`). A reference that does
not decode (an unknown name, a surrogate, a control character other than
tab, line feed, form feed or carriage return) is left as written.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` | Text as the store sent it. |

#### Returns

`string`

The decoded text.

***

### encodeDataFrames()

```ts
function encodeDataFrames(bytes): Uint8Array;
```

Encodes plaintext for the server as data frames.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Bytes to send; empty encodes nothing. |

#### Returns

`Uint8Array`

One frame per [MAX\_TCP\_FRAME\_PAYLOAD](#max_tcp_frame_payload) bytes.

***

### encodeExecuteStream()

```ts
function encodeExecuteStream(
   reply, 
   frameTargetBytes?, 
   maxBytes?
): Uint8Array;
```

Frames `reply` as the byte sequence `executeStreamed` answers: `head`,
each statement with its rows split near `frameTargetBytes`, then `end`. A
slice whose frame still exceeds one scalar is halved until each frame fits
or holds one row.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `reply` | [`ExecuteReply`](db-execute.md#executereply) | `undefined` | The committed reply. |
| `frameTargetBytes?` | `number` | `STREAM_FRAME_TARGET_BYTES` | Estimated encoded size to aim for per `rows` frame. |
| `maxBytes?` | `number` | `Number.POSITIVE_INFINITY` | Stop as soon as the frames pass this many bytes. |

#### Returns

`Uint8Array`

Every frame, concatenated.

#### Throws

`PluginError` `limit_exceeded` (`maxScalarBytes`) when the frames
  pass `maxBytes`.

***

### encodeStartTlsFrame()

```ts
function encodeStartTlsFrame(): Uint8Array;
```

The start-TLS frame.

#### Returns

`Uint8Array`

The three-byte frame.

***

### entityPageWindow()

```ts
function entityPageWindow(
   total, 
   page, 
   limit
): EntityPageWindow;
```

The slice of a list of `total` books that a `listSeries` /
`listContributor` request names, for a store that answers the whole list
at once.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `total` | `number` | How many books the store listed. |
| `page` | `number` | The page asked for (1-based; 0 is read as 1). |
| `limit` | `number` | The page size asked for; 0 is [DEFAULT\_ENTITY\_PAGE](#default_entity_page), and it never exceeds [MAX\_ENTITY\_PAGE](#max_entity_page). |

#### Returns

[`EntityPageWindow`](#entitypagewindow)

The slice, and the next page when one follows.

***

### epochSeconds()

```ts
function epochSeconds(nanos): number;
```

Seconds since the Unix epoch with millisecond precision, as Splunk HEC
and GELF take a timestamp.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `nanos` | `bigint` | Nanoseconds since the Unix epoch. |

#### Returns

`number`

Seconds, with three decimals at most.

***

### executeAdapterBatch()

```ts
function executeAdapterBatch(
   request, 
   begin, 
   options
): Promise<ExecuteReply>;
```

Runs one host batch in a transaction and commits it with its replay receipt.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`AdapterBatchRequest`](#adapterbatchrequest) | The adapter request (`execute`). |
| `begin` | () => `Promise`\<[`AdapterTransaction`](#adaptertransaction)\> | Opens a transaction on the adapter's engine. |
| `options` | [`AdapterBatchOptions`](#adapterbatchoptions) | Timing source. |

#### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

The committed reply, wrap statements included (the host unwraps it).

#### Throws

Whatever a statement, the finalize or `commit` raised, after the
  transaction was rolled back; `PluginError` `unavailable` when a prior
  receipt committed without its reply.

***

### executeAdapterBatchStreamed()

```ts
function executeAdapterBatchStreamed(
   request, 
   begin, 
   options
): Promise<Uint8Array<ArrayBufferLike> | StreamedFrames>;
```

Runs one host batch for `executeStreamed`.

A read-only batch ([streamsIncrementally](#streamsincrementally)) runs here first, and
answers its frames whole when they fit one scalar. A larger read is
rolled back and answered with a [StreamedFrames](#streamedframes) function instead,
which runs it again when the host reads the reply and sends each
statement's rows in frames of about [STREAM\_FRAME\_TARGET\_BYTES](#stream_frame_target_bytes) as
they come, through [AdapterTransaction.stream](#stream) when the adapter
offers a cursor. Either way the read ends with an `err` frame once the
frames pass `options.limits` (bytes, or rows in one statement), and the
streamed run rolls back when the host stops reading.

Any other batch commits first: the frames are encoded inside the
transaction, decoded under `options.limits` the way the host decodes them,
and the reassembled reply's encoded size is held to
`options.limits.maxBytes` the way the host validates it (the decoder alone
allows framing slack past the budget). Any failure rolls the batch back,
so nothing commits that the host would refuse, and no tentative row is
ever sent. The SDK sends frames past one scalar as a stream.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`AdapterBatchRequest`](#adapterbatchrequest) | The adapter request (`executeStreamed`). |
| `begin` | () => `Promise`\<[`AdapterTransaction`](#adaptertransaction)\> | Opens a transaction on the adapter's engine. |
| `options` | [`AdapterBatchStreamedOptions`](#adapterbatchstreamedoptions) | Timing source and the advertised streamed budget. |

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| [`StreamedFrames`](#streamedframes)\>

The lazy frames of a read, or every frame of the committed reply.

#### Throws

`PluginError` `limit_exceeded` when a write's frames do not fit
  the budget, or whatever [executeAdapterBatch](#executeadapterbatch) throws.

***

### executeStreamLimits()

```ts
function executeStreamLimits(caps): ExecuteStreamLimits;
```

The streamed budget of `caps`, or its inline caps when the session does
not stream.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `caps` | [`DbCapabilities`](generated.md#dbcapabilities) | Session capabilities (`limits()`). |

#### Returns

[`ExecuteStreamLimits`](#executestreamlimits)

Limits for an [ExecuteStreamDecoder](#executestreamdecoder).

***

### fetchResume()

```ts
function fetchResume(params, key): FetchResume | undefined;
```

The resume entry the host sent for `key`, if any.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`FetchTitleParams`](generated.md#fetchtitleparams) | The `fetchTitle` params. |
| `key` | `string` | File key. |

#### Returns

[`FetchResume`](generated.md#fetchresume) \| `undefined`

The host's held offset and echoed validator, or `undefined`.

***

### gelfFieldName()

```ts
function gelfFieldName(name): `_${string}`;
```

A GELF additional field name for an attribute: characters outside
`[A-Za-z0-9_.-]` become `_`; `id` (GELF reserves `_id`) becomes `id_`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The attribute name. |

#### Returns

`` `_${string}` ``

The field name with its leading `_`.

***

### gelfMessage()

```ts
function gelfMessage(
   record, 
   resource, 
   options?
): GelfMessage;
```

Formats one record as a GELF 1.1 message.

Additional fields: `_trace_id`, `_span_id`, `_scope`, `_severity` (the
level name) and each attribute, numbers as numbers and anything else as
text ([gelfFieldName](#gelffieldname) names them).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `record` | [`LogRecordEntry`](#logrecordentry) | The record. |
| `resource` | `Record`\<`string`, [`RecordValue`](#recordvalue)\> | The batch's resource attributes. |
| `options?` | [`GelfOptions`](#gelfoptions) | The host name. |

#### Returns

[`GelfMessage`](#gelfmessage)

The message; `JSON.stringify` it.

***

### guestBatchIsReadOnly()

```ts
function guestBatchIsReadOnly(statements, guestLen): boolean;
```

True when every guest statement inside the receipt wrap is a `SELECT`.

An empty or out-of-range guest slice is not read-only, so a write batch
never skips its replay payload.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `statements` | readonly `Pick`\<[`AdapterBatchStatement`](#adapterbatchstatement), `"kind"`\>[] | The wrapped statements. |
| `guestLen` | `number` | Guest statement count from the receipt hint. |

#### Returns

`boolean`

Whether the batch only reads.

***

### guestReceiptFinalizeStatements()

```ts
function guestReceiptFinalizeStatements(
   partial, 
   guestLen, 
   guestHash, 
   readOnly
): AdapterBatchStatement[];
```

Statements that persist the guest reply on the claimed receipt.

Empty when the prior receipt already holds a payload, belongs to a
different request (the host reports the conflict), or is an in-flight
claim whose stub this attempt did not insert.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `partial` | [`ExecuteReply`](db-execute.md#executereply) | The wrapped reply so far (prefix, guest and stub results). |
| `guestLen` | `number` | Guest statement count from the receipt hint. |
| `guestHash` | `string` | Guest `requestHash` from the receipt hint. |
| `readOnly` | `boolean` | Whether the guest slice only reads ([guestBatchIsReadOnly](#guestbatchisreadonly)). |

#### Returns

[`AdapterBatchStatement`](#adapterbatchstatement)[]

The finalize statements to run before `COMMIT`.

#### Throws

`PluginError` `unavailable` when a prior receipt committed without
  its reply, `internal` when the wrap shape is malformed or the payload is
  over [GUEST\_REPLAY\_PAYLOAD\_MAX\_BYTES](#guest_replay_payload_max_bytes).

***

### guestReplayPayload()

```ts
function guestReplayPayload(reply): string;
```

The replay payload for a guest reply: the JSON envelope the host decodes,
`{"operation_id", "statements", "timing"}` with each value in the host's
serde form.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reply` | [`ExecuteReply`](db-execute.md#executereply) | The guest slice of the reply. |

#### Returns

`string`

The payload text.

#### Throws

`PluginError` `internal` when a cell does not encode or the
  payload is over [GUEST\_REPLAY\_PAYLOAD\_MAX\_BYTES](#guest_replay_payload_max_bytes).

***

### gzip()

```ts
function gzip(body): Promise<Uint8Array<ArrayBufferLike>>;
```

Compresses a body with gzip, for receivers that want
`Content-Encoding: gzip`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | `Uint8Array` | The bytes to compress. |

#### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

The gzip stream's bytes.

***

### hecBody()

```ts
function hecBody(events): string;
```

Joins HEC events into one request body, one JSON object per line.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `events` | readonly [`HecEvent`](#hecevent)[] | The events. |

#### Returns

`string`

The body.

***

### hecEvents()

```ts
function hecEvents(doc, options?): HecEvent[];
```

Turns a records document into Splunk HEC events, one per record.

`fields` carries `severity` (the level name), `trace_id`, `span_id`,
`scope` and every attribute that is not `null`, each as text.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `doc` | [`RecordsDocument`](#recordsdocument) | The parsed batch. |
| `options?` | [`HecOptions`](#hecoptions) | Index, host, source and source type. |

#### Returns

[`HecEvent`](#hecevent)[]

The events; send them `JSON.stringify`-ed and joined with
  newlines (see [hecBody](#hecbody)).

***

### identifier()

```ts
function identifier(
   scheme, 
   value, 
   marketplace?
): Identifier | undefined;
```

An identifier, or none for a blank value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scheme` | \| `"isbn"` \| `"asin"` \| `"openLibraryEdition"` \| `"openLibraryWork"` \| `"hardcoverBook"` \| `"hardcoverEdition"` \| `"catalogEdition"` \| `"catalogWork"` \| `"sourceEdition"` \| `"sourceWork"` | The identifier's scheme. |
| `value` | `string` | Its value. |
| `marketplace?` | `string` \| `null` | The marketplace it belongs to (ASINs), if any. |

#### Returns

[`Identifier`](generated.md#identifier) \| `undefined`

The identifier with value and marketplace trimmed.

***

### isValidFetchKey()

```ts
function isValidFetchKey(key): boolean;
```

Whether `key` is a valid fetched-file key: 1 to `MAX_FETCH_KEY_BYTES` of `[a-z0-9-]`,
and not a name Windows keeps for a device (`con`, `prn`, `aux`, `nul`,
`com0`-`com9`, `lpt0`-`lpt9`), which the host refuses on every platform.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Candidate key. |

#### Returns

`boolean`

`true` when the host accepts it.

***

### languageRank()

```ts
function languageRank(hitLanguage, preferred): 0 | 1 | 2;
```

How well a listing's language fits a preference, for ordering hits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hitLanguage` | `string` \| `null` \| `undefined` | The listing's language, if known. |
| `preferred` | `string` | The person's preferred language. |

#### Returns

`0` \| `1` \| `2`

`0` for the preferred language, `1` for unknown, `2` for another.

***

### levelName()

```ts
function levelName(record): string;
```

The lower-case level name of a record: its severity text, else the name
of its severity number's range.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `record` | [`LogRecordEntry`](#logrecordentry) | The record. |

#### Returns

`string`

`trace`, `debug`, `info`, `warn`, `error`, `fatal`, the
  record's own text, or `unknown`.

***

### limitExceededMessage()

```ts
function limitExceededMessage(limit): string;
```

Canonical message for a limit error: `limit exceeded: maxResultBytes is 262144; used 300000`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limit` | [`LimitExceeded`](#limitexceeded-1) | Exceeded cap. |

#### Returns

`string`

Message text the host and every SDK parse back with [parseLimitExceeded](#parselimitexceeded).

***

### lokiLabelName()

```ts
function lokiLabelName(name): string;
```

A name made safe for a Loki label or structured metadata key: every
character (code point) outside `[A-Za-z0-9_]` becomes `_`, and a leading digit gets a
`_` before it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The attribute name. |

#### Returns

`string`

The label name; `_` for an empty name.

***

### lokiPush()

```ts
function lokiPush(doc, options?): LokiPush;
```

Turns a records document into a Loki push request.

Each record becomes one line (its body text) in the stream of its
labels: `service_name` from the resource, `level` from the record, and
any of `options.labels` the record or resource carries. The record's
other attributes, `trace_id`, `span_id` and `scope_name` go into
structured metadata, names made safe by [lokiLabelName](#lokilabelname).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `doc` | [`RecordsDocument`](#recordsdocument) | The parsed batch. |
| `options?` | [`LokiOptions`](#lokioptions) | Labels and structured metadata. |

#### Returns

[`LokiPush`](#lokipush)

The push body; `JSON.stringify` it.

***

### metricsDatasetBinding()

```ts
function metricsDatasetBinding(
   send, 
   budget, 
   waitUntil
): MetricsDatasetBinding;
```

A dataset binding over the adapter's transport.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `send` | (`points`) => `Promise`\<`unknown`\> | Sends a batch of wire points (the adapter call). |
| `budget` | [`DataPointBudget`](#datapointbudget) | The invocation's shared point count. |
| `waitUntil` | ((`promise`) => `void`) \| `undefined` | Keeps the invocation alive until a send settles. |

#### Returns

[`MetricsDatasetBinding`](#metricsdatasetbinding)

The binding.

***

### metricsWriteBodies()

```ts
function metricsWriteBodies(points): string[];
```

Splits points into `/metrics/write` bodies of about
[METRICS\_WRITE\_CHUNK\_BYTES](#metrics_write_chunk_bytes) each.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `points` | readonly [`WireDataPoint`](#wiredatapoint)[] | Wire points. |

#### Returns

`string`[]

JSON bodies, in order; empty for no points.

***

### normalizeIdentifier()

```ts
function normalizeIdentifier(scheme, raw): string | undefined;
```

An identifier in the form the library compares: ASINs upper-cased, ISBNs
without separators and as ISBN-13 when they are a valid ISBN-10, catalog
ids upper-cased. A source id is `label:value`, its value kept but for
Unicode composition (NFC).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scheme` | \| `"isbn"` \| `"asin"` \| `"openLibraryEdition"` \| `"openLibraryWork"` \| `"hardcoverBook"` \| `"hardcoverEdition"` \| `"catalogEdition"` \| `"catalogWork"` \| `"sourceEdition"` \| `"sourceWork"` | The identifier's scheme. |
| `raw` | `string` | The value as the store gave it. |

#### Returns

`string` \| `undefined`

The normalized value, or `undefined` when blank or a catalog or
  source id that is not in its form.

***

### normalizeLanguage()

```ts
function normalizeLanguage(raw): string | undefined;
```

A language as a two- or three-letter code: BCP 47 tags keep their primary
subtag, common names and MARC codes map to ISO 639-1 ("English", "eng",
"fre"), and any other two- or three-byte subtag stays as it is.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` | The language as the store gave it. |

#### Returns

`string` \| `undefined`

The code, lowercased, or `undefined` when unknown or blank.

***

### orderChanges()

```ts
function orderChanges(events): void;
```

Orders changes by time (unknown first, stable), then each key's changes
by sequencer among the places that key already holds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `events` | [`ParsedChange`](#parsedchange)[] | Changes, reordered in place. |

#### Returns

`void`

***

### otlpOutcome()

```ts
function otlpOutcome(
   status, 
   retryAfter, 
   contentType, 
   body, 
   nowMs?
): ObservabilityOutcome;
```

Turns one OTLP/HTTP answer into an outcome.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `status` | `number` | The HTTP status code. |
| `retryAfter` | `string` \| `null` | The `Retry-After` header, or `null`. |
| `contentType` | `string` \| `null` | The `Content-Type` header, or `null`. |
| `body` | `Uint8Array` | The response body. |
| `nowMs?` | `number` | The current time in Unix milliseconds, for an HTTP-date `Retry-After`. |

#### Returns

[`ObservabilityOutcome`](generated.md#observabilityoutcome)

`ok`, `partial` (some records refused, never retried), `retry`
  (with the receiver's wait, capped at `MAX_OBSERVABILITY_RETRY_AFTER_MS`)
  or `failed`.

***

### outcomeFromNetworkError()

```ts
function outcomeFromNetworkError(error): ObservabilityOutcome;
```

Turns a failed `fetch` (no answer at all) into an outcome worth retrying.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `error` | `unknown` | What `fetch` threw. |

#### Returns

[`ObservabilityOutcome`](generated.md#observabilityoutcome)

A `retry` outcome that lets the host back off.

***

### outcomeFromOtlpResponse()

```ts
function outcomeFromOtlpResponse(res): Promise<ObservabilityOutcome>;
```

Reads a `fetch` answer from an OTLP/HTTP receiver and turns it into an
outcome; see [otlpOutcome](#otlpoutcome).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `res` | `Response` | The receiver's response. Its body is consumed. |

#### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

***

### parseHostKey()

```ts
function parseHostKey(key): string;
```

Checks a host key: 1 to [MAX\_HOST\_KEY\_BYTES](#max_host_key_bytes) bytes of `/`-separated
segments, none empty, `.` or `..`, and none holding a backslash or a
control character.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | The host key. |

#### Returns

`string`

The key.

#### Throws

`invalid_params` when it is not one.

***

### parseHtml()

```ts
function parseHtml(html): HtmlElement;
```

Reads a page into a tree. Never throws: anything it cannot read becomes
text or is dropped (see the module notes).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `html` | `string` | The page's text. |

#### Returns

[`HtmlElement`](#htmlelement)

The root (`#document`), whose children are the page's top-level nodes.

***

### parseLimitExceeded()

```ts
function parseLimitExceeded(message): LimitExceeded | undefined;
```

Parses a message produced by [limitExceededMessage](#limitexceededmessage), possibly wrapped
in further text.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `message` | `string` | Error text. |

#### Returns

[`LimitExceeded`](#limitexceeded-1) \| `undefined`

The exceeded cap, or `undefined` when the text is not a limit error.

***

### parsePartialSuccess()

```ts
function parsePartialSuccess(contentType, body): OtlpPartialSuccess | null;
```

Reads the `partial_success` of an OTLP export response, in either
encoding. The three signals share its layout: field 1 holds the rejected
count, field 2 the message.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `contentType` | `string` \| `null` | The `Content-Type` header, or `null`. |
| `body` | `Uint8Array` | The response body. |

#### Returns

[`OtlpPartialSuccess`](#otlppartialsuccess) \| `null`

The partial success, or `null` when the body has none or cannot
  be read (an unreadable `200` body still means the batch was taken).

***

### parseQueueCursor()

```ts
function parseQueueCursor(cursor): object;
```

Splits a cursor into its feed id and sequence number.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `cursor` | `string` | A cursor this kind of feed wrote. |

#### Returns

`object`

The feed id and sequence.

| Name | Type |
| ------ | ------ |
| `feed` | `string` |
| `seq` | `number` |

#### Throws

`invalid_cursor` for any other text.

***

### parseRecords()

```ts
function parseRecords(body): RecordsDocument;
```

Parses a `records` batch body.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | `Uint8Array` | The batch's `body`, at most `maxObservabilityBatchBytes`. |

#### Returns

[`RecordsDocument`](#recordsdocument)

The document.

#### Throws

Error when the body is larger than the ABI allows or is not a
  records document.

***

### parseRetryAfter()

```ts
function parseRetryAfter(value, nowMs): number | undefined;
```

Parses a `Retry-After` header: delay seconds or an HTTP date.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `string` \| `null` | The header, or `null`. |
| `nowMs` | `number` | The current time in Unix milliseconds. |

#### Returns

`number` \| `undefined`

The wait in milliseconds, capped at
  `MAX_OBSERVABILITY_RETRY_AFTER_MS`, or `undefined` when the header is
  absent or unreadable (the host then backs off on its own).

***

### parseScanDeltaToken()

```ts
function parseScanDeltaToken(token): string;
```

The generation a sync token names, if it is one this module writes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | `ScanParams.syncToken` (non-empty). |

#### Returns

`string`

32 lowercase hex digits.

#### Throws

`PluginError` `invalid_cursor` for any other text.

***

### parseSelector()

```ts
function parseSelector(text): Selector;
```

Parses a selector list in the supported subset (see [Selector](#selector)).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `text` | `string` | The selector. |

#### Returns

[`Selector`](#selector)

The parsed selector.

#### Throws

`SyntaxError` when it is empty or outside the subset.

***

### parseTailItems()

```ts
function parseTailItems(body): TailItem[];
```

Reads and checks a `tail` batch body.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | `Uint8Array` | The batch body: a UTF-8 JSON array of tail items. |

#### Returns

[`TailItem`](#tailitem)[]

The items, in order, with `logs`, `exceptions`, `fields` and
  `truncated` filled in when the host left them out.

#### Throws

Error (`tail: ...`) when the body is larger than a batch, is
  not a JSON array, or an item lacks a field or has one of the wrong type.

***

### parseTcpAddress()

```ts
function parseTcpAddress(address): TcpSocketAddress;
```

Parses a `"host:port"` address as Workers `connect()` does.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `address` | `string` \| [`TcpSocketAddress`](#tcpsocketaddress) | `host:port`, IPv6 in brackets, or an address object. |

#### Returns

[`TcpSocketAddress`](#tcpsocketaddress)

The validated address.

#### Throws

TypeError for a missing host or a port outside 1 to 65535.

***

### rawStreamCeiling()

```ts
function rawStreamCeiling(limits): number;
```

Raw frame bytes a receiver accepts before failing closed: the reply budget
plus one eighth for frame headers and one window of slack.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limits` | [`ExecuteStreamLimits`](#executestreamlimits) | Budget. |

#### Returns

`number`

Byte ceiling on the whole frame sequence and on any one frame.

***

### readKeyed()

```ts
function readKeyed(
   db, 
   sql, 
   binds, 
   key
): Promise<Record<string, DbValue>[]>;
```

Reads every row of a keyset-paged query, in pages the binding can return.

`sql` ends with `AND <key> > ? ORDER BY <key> LIMIT ?`; this appends those
two binds. On a database that streams results it reads once with no
limit; otherwise it pages by `maxResultRows`, halving the page when a page
runs into `maxResultBytes`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseBinding`](db-execute.md#databasebinding) | The binding to read. |
| `sql` | `string` | The query, ending in the key comparison and limit. |
| `binds` | [`DbValue`](db-value.md#dbvalue)[] | Binds before the two this appends. |
| `key` | `string` | The text column the query orders and pages by. |

#### Returns

`Promise`\<`Record`\<`string`, [`DbValue`](db-value.md#dbvalue)\>[]\>

Every row, in key order.

#### Throws

`PluginError` from the database, or `internal` for a row without a
text `key`.

***

### recordTime()

```ts
function recordTime(record): bigint;
```

A record's time in nanoseconds: its own time, else when the host saw it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `record` | [`LogRecordEntry`](#logrecordentry) | The record. |

#### Returns

`bigint`

Nanoseconds since the Unix epoch; `0n` when neither is set.

***

### requireDisjointPrefixes()

```ts
function requireDisjointPrefixes(from, to): void;
```

Refuses a prefix move whose source is empty or whose prefixes overlap.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `from` | `string` | Source prefix. |
| `to` | `string` | Target prefix. |

#### Returns

`void`

#### Throws

`invalid_params` when they cannot be moved apart.

***

### requirePluginMigrationApplyFits()

```ts
function requirePluginMigrationApplyFits(migrations, maxStatements?): PluginMigration[];
```

Rejects a registration with a migration whose apply batch does not fit an
adapter's `maxStatements`.

The host applies each pending migration as one atomic batch of its
operations plus [PLUGIN\_MIGRATION\_APPLY\_OVERHEAD](#plugin_migration_apply_overhead) statements and
refuses one that does not fit, so a migration may have at most
`maxStatements - 3` operations. Checked against the host minimum by
default, which every adapter accepts.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `migrations` | [`PluginMigration`](generated.md#pluginmigration)[] | `undefined` | Ordered `databaseMigrations` registration. |
| `maxStatements?` | `number` | `HOST_MIN_STATEMENTS` | The adapter's advertised `maxStatements` (`0` sets no cap). |

#### Returns

[`PluginMigration`](generated.md#pluginmigration)[]

The same array when every migration fits.

#### Throws

PluginError with code `limit_exceeded` for `maxStatements`, naming
  the migration to split.

***

### requirePluginMigrationRegistration()

```ts
function requirePluginMigrationRegistration(migrations): PluginMigration[];
```

Rejects a plugin migration registration that exceeds ABI resource limits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `migrations` | [`PluginMigration`](generated.md#pluginmigration)[] | Ordered `databaseMigrations` registration. |

#### Returns

[`PluginMigration`](generated.md#pluginmigration)[]

The same array when within limits.

#### Throws

Error with `code` / `wireCode` `payload_too_large` when a limit is exceeded.

***

### responseValidator()

```ts
function responseValidator(response): string | undefined;
```

The validator a `Response` carries: a strong `ETag`, else `Last-Modified`,
when it fits `MAX_FETCH_VALIDATOR_BYTES`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `response` | `Response` | The store's answer. |

#### Returns

`string` \| `undefined`

The validator, or `undefined`.

***

### resumableBody()

```ts
function resumableBody(
   params, 
   key, 
   url, 
   init?, 
   validator?
): Pick<FetchedFile, "startOffset" | "body" | "validator">;
```

A lazy body that downloads `url` from where the host left off.

When the host holds part of `key` and `validator` (the store's current
one) matches the echoed one, or neither has one, the body asks for
`Range: bytes=<offset>-` (with `If-Range` when there is a validator) and
the file's `startOffset` is that offset; otherwise it starts at 0. The
request is made on the host's first read.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`FetchTitleParams`](generated.md#fetchtitleparams) | The `fetchTitle` params. |
| `key` | `string` | File key. |
| `url` | `string` | Where the file is. |
| `init?` | `RequestInit` | Extra request options (headers are merged). |
| `validator?` | `string` | The store's current validator, when the guest knows it. |

#### Returns

`Pick`\<[`FetchedFile`](#fetchedfile), `"startOffset"` \| `"body"` \| `"validator"`\>

`startOffset`, `body` and `validator` (when given) for a [FetchedFile](#fetchedfile).

***

### runAdapterBatch()

```ts
function runAdapterBatch(
   request, 
   txn, 
   options
): Promise<ExecuteReply>;
```

Runs the wrapped statements and the receipt finalize on an open
transaction, without committing.

The request's transaction locks are taken first, through
[AdapterTransaction.lock](#lock) (a request with locks is refused with
`unsupported` when the adapter does not offer it), and each
skip-locked claim runs through [AdapterTransaction.runSkipLocked](#runskiplocked)
when the adapter offers it.

After the prior-receipt `SELECT`, a completed receipt for this operation
skips the remaining guest work (its results are padded so the wrap shape
stays intact) and the host replays the stored reply.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`AdapterBatchRequest`](#adapterbatchrequest) | The adapter request. |
| `txn` | `Pick`\<[`AdapterTransaction`](#adaptertransaction), `"run"` \| `"runMany"` \| `"lock"` \| `"runSkipLocked"`\> | The open transaction. |
| `options` | [`AdapterBatchOptions`](#adapterbatchoptions) | Timing source. |

#### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

The reply to deliver once the transaction commits.

#### Throws

`PluginError` `unavailable` when a prior receipt committed without
  its reply, `internal` when the wrap shape is malformed or the payload is
  over [GUEST\_REPLAY\_PAYLOAD\_MAX\_BYTES](#guest_replay_payload_max_bytes), `invalid_params` when a
  result cell is not a valid `DbValue`, or whatever `run` threw.

***

### sampleUrl()

```ts
function sampleUrl(raw): string | undefined;
```

A sample link, kept only when it is an absolute `https://` URL with a host
and no whitespace or control characters.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` | The link as the store gave it. |

#### Returns

`string` \| `undefined`

The trimmed link, or `undefined`.

***

### scanBookFingerprint()

```ts
function scanBookFingerprint(book): Promise<bigint>;
```

A title's fingerprint: any change to any field changes it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `book` | [`ScanBook`](generated.md#scanbook) | The title as the scan lists it. |

#### Returns

`Promise`\<`bigint`\>

The first 8 bytes of a domain-separated SHA-256 of its JSON, as a
signed big-endian 64-bit integer.

***

### scanDeltaGeneration()

```ts
function scanDeltaGeneration(accountId, syncToken): Promise<string>;
```

The generation of the pass that starts from `syncToken` for `accountId`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `accountId` | `string` | The store account. |
| `syncToken` | `string` | The token the pass starts from (`""` on a full pass). |

#### Returns

`Promise`\<`string`\>

32 lowercase hex digits: the first 16 bytes of a domain-separated SHA-256.

***

### scanDeltaKey()

```ts
function scanDeltaKey(raw): Promise<string>;
```

The column key stored for raw text (an account id or a store cursor), so
the database never holds the raw value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `Uint8Array` | The bytes to key. |

#### Returns

`Promise`\<`string`\>

16 lowercase hex digits: the first 8 bytes of a domain-separated SHA-256.

***

### scanDeltaMigrations()

```ts
function scanDeltaMigrations(): PluginMigration[];
```

The schema of the `SCAN_STATE` database, as one migration.

#### Returns

[`PluginMigration`](generated.md#pluginmigration)[]

The migration list `databaseMigrations("SCAN_STATE")` returns.

***

### scanDeltaMigrationsFor()

```ts
function scanDeltaMigrationsFor(binding): PluginMigration[];
```

[scanDeltaMigrations](#scandeltamigrations) for `binding`, or none for any other binding.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `binding` | `string` | The binding name the host asked about. |

#### Returns

[`PluginMigration`](generated.md#pluginmigration)[]

The scan-state migrations for `SCAN_STATE`, else an empty list.

***

### scanPage()

```ts
function scanPage(params, fetchStorePage): Promise<ScanPage>;
```

Answers one `scan` call from the storefront's own pages.

Fetches the store page `params.cursor` names and returns at most
`MAX_SCAN_PAGE_BOOKS` of its titles and removed ids. A store page larger
than that is returned over several calls, each fetching it again. The pass
ends on the last slice of the store page whose [StorePage.next](#next-1) is
empty, which carries that page's `syncToken` and `complete`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`ScanParams`](generated.md#scanparams) | The scan call's params. |
| `fetchStorePage` | [`FetchStorePage`](#fetchstorepage) | Fetches one store page. |

#### Returns

`Promise`\<[`ScanPage`](generated.md#scanpage)\>

The reply for this call.

#### Example

```ts
scan(params: ScanParams): Promise<ScanPage> {
  return scanPage(params, async (storeCursor) => {
    const page = Number(storeCursor || "1");
    const listing = await this.library(params.accountId, page);
    return {
      books: listing.items.map(toScanBook),
      next: listing.hasMore ? String(page + 1) : "",
      complete: true,
    };
  });
}
```

#### Throws

[PluginError](#pluginerror) `invalid_cursor` when the cursor was not
  written by this helper or no longer fits the store page (the store
  changed mid-pass), so the host restarts the pass; `internal` when a
  store cursor is too long for a scan cursor.

***

### seriesEntries()

```ts
function seriesEntries(
   name, 
   position?, 
   storeSeriesId?
): SeriesEntry[];
```

The series a title belongs to, as a list of at most one entry.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` \| `null` \| `undefined` | The series name, if any. |
| `position?` | `string` \| `null` | The title's place in it ("3", "1.5"), if any. |
| `storeSeriesId?` | `string` \| `null` | The store's own id for the series, if it has one; the host lists the series by it (`listSeries`). |

#### Returns

[`SeriesEntry`](generated.md#seriesentry)[]

One entry for a non-blank name, else none.

***

### shouldSkipRemainingGuestWork()

```ts
function shouldSkipRemainingGuestWork(
   results, 
   total, 
   guestHash
): boolean;
```

True when the prefix results show a completed prior receipt, so the guest
statements must not run again.

An in-flight claim with the same hash and a read-only receipt with the
same hash do not skip; a receipt with a different hash does (the host
reports the conflict).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `results` | readonly [`StatementResult`](db-execute.md#statementresult)[] | Results so far. |
| `total` | `number` | Wrapped statement count. |
| `guestHash` | `string` | Guest `requestHash` from the receipt hint. |

#### Returns

`boolean`

Whether to pad the remaining results instead of running them.

***

### splitDisplayNames()

```ts
function splitDisplayNames(display): string[];
```

Splits a store's display list of names ("Jane Doe, John Roe & Ann Poe") into
names, after decoding HTML entities.

Names split on `,`, `;`, `&` and the word `and`; a suffix such as `Jr.`
stays with the name before it. Whitespace runs read as one space.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `display` | `string` | The list as the store shows it. |

#### Returns

`string`[]

The names, trimmed, in order; empty pieces are dropped.

***

### stageKey()

```ts
function stageKey(
   token, 
   key, 
   prefixBytes?
): Promise<string>;
```

The key a staged write waits under: `.bookclerk-stage/<token>/<key>`, or
`.bookclerk-stage/<token>/~sha256-<hex>` (the SHA-256 of the key) when
that would not fit [MAX\_OBJECT\_KEY\_BYTES](#max_object_key_bytes) after the backend's own
prefix. The same token and key always give the same stage key, so `put`,
`commit` and `abortStage` agree. A prefix so long that even the digest
form does not fit (more than about 900 bytes) leaves no room to stage,
and the write fails before anything is sent.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `token` | `string` \| `undefined` | `undefined` | The commit token. |
| `key` | `string` | `undefined` | The object key. |
| `prefixBytes?` | `number` | `0` | UTF-8 bytes of the backend's own key prefix. |

#### Returns

`Promise`\<`string`\>

The stage key.

#### Throws

`invalid_params` for an empty token, one holding a
  path separator, `..` or NUL, an empty key, or a prefix that leaves no
  room for the stage key.

***

### streamCopy()

```ts
function streamCopy(controller): Promise<JobCompletion>;
```

Runs one `stream_copy` job: open `from` on the input, stage it on the
output under [streamCopyCommitToken](#streamcopycommittoken), check for cancellation, then
commit. Cancellation, or a failed put, progress report or commit, aborts
the stage (best effort) before the error goes back.

Call it from the default entrypoint's `job(controller)`:

```ts
async job(controller: JobController) {
  return streamCopy(controller);
}
```

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `controller` | [`JobController`](plugin.md#jobcontroller) | The job invocation. |

#### Returns

`Promise`\<[`JobCompletion`](plugin.md#jobcompletion)\>

The completion, carrying the bytes written.

#### Throws

`unsupported` for another command type,
  `invalid_params` for a bad payload, `unavailable` when the host granted
  no input or output, `cancelled` when the host cancelled the job, or the
  input's or output's own error.

***

### streamCopyCommitToken()

```ts
function streamCopyCommitToken(
   idempotencyKey, 
   stepId, 
   destKey
): Promise<string>;
```

The retry-stable commit token for one stream-copy step.

The token is `sc-` and 32 hex digits of SHA-256 over the idempotency key,
a zero byte, the step id (`stream_copy` when empty), a zero byte, and the
destination key. It leaves out the invocation id, attempt and generation:
publishing is at-least-once, so a reclaimed attempt must stage and commit
the same token, and a destination treats an already-published object
with a missing stage as committed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `idempotencyKey` | `string` | The job's durable idempotency key. |
| `stepId` | `string` | The step id; empty for a single-step job. |
| `destKey` | `string` | The destination object key. |

#### Returns

`Promise`\<`string`\>

The token (path-safe: letters, digits and `-` only).

***

### streamsIncrementally()

```ts
function streamsIncrementally(request): boolean;
```

True when a batch can stream while it runs: it carries no guest receipt
and no transaction locks, and every statement is a `SELECT` returning rows, so there is nothing to
commit and no tentative result to hide. Everything else commits first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`AdapterBatchRequest`](#adapterbatchrequest) | The adapter request. |

#### Returns

`boolean`

Whether [executeAdapterBatchStreamed](#executeadapterbatchstreamed) streams it.

***

### streamsResults()

```ts
function streamsResults(caps): boolean;
```

True when `caps` advertises a streamed result budget.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `caps` | [`DbCapabilities`](generated.md#dbcapabilities) | Session capabilities (`limits()`). |

#### Returns

`boolean`

Whether `executeStreamed` is worth calling on this session.

***

### syslogFrame()

```ts
function syslogFrame(line): Uint8Array;
```

Frames a syslog message for a stream (RFC 6587 octet counting, as RFC
5425 requires over TLS): its length in bytes, a space, the message.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `line` | `string` | The message. |

#### Returns

`Uint8Array`

The framed bytes.

***

### syslogLine()

```ts
function syslogLine(
   record, 
   resource, 
   options?
): string;
```

Formats one record as an RFC 5424 syslog message.

`<PRI>1 TIMESTAMP HOSTNAME APP-NAME - MSGID [SD] MSG`: PRI from the
facility and [syslogSeverity](#syslogseverity); one structured data element with
`trace_id`, `span_id`, `scope` and each attribute (names made safe by
[syslogSdName](#syslogsdname)); MSG the body text. A message longer than
`maxBytes` loses the end of MSG, then the structured data if the header
alone is too long for it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `record` | [`LogRecordEntry`](#logrecordentry) | The record. |
| `resource` | `Record`\<`string`, [`RecordValue`](#recordvalue)\> | The batch's resource attributes. |
| `options?` | [`SyslogOptions`](#syslogoptions) | Facility, header fields and limits. |

#### Returns

`string`

The message, without framing (see [syslogFrame](#syslogframe)).

#### Throws

RangeError when `facility` is not 0 to 23 or `maxBytes` is below
  [SYSLOG\_MIN\_MAX\_BYTES](#syslog_min_max_bytes).

***

### syslogSdName()

```ts
function syslogSdName(name): string;
```

An SD-NAME: printable US-ASCII except `=`, space, `]` and `"`, at most
32 characters; others become `_`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The name. |

#### Returns

`string`

The SD-NAME; `_` for an empty name.

***

### syslogSeverity()

```ts
function syslogSeverity(severityNumber): number;
```

The syslog severity (RFC 5424, 0 emergency to 7 debug) of an OTel
severity number.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `severityNumber` | `number` | The OTel severity number. |

#### Returns

`number`

7 for TRACE and DEBUG, 6 for INFO or unset, 4 for WARN, 3 for
  ERROR, 2 for FATAL.

***

### syslogTimestamp()

```ts
function syslogTimestamp(nanos): string;
```

An RFC 3339 UTC time with microseconds, as RFC 5424 takes it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `nanos` | `bigint` | Nanoseconds since the Unix epoch. |

#### Returns

`string`

`YYYY-MM-DDTHH:MM:SS.ffffffZ`.

***

### translateForObjectStore()

```ts
function translateForObjectStore(key, prefixBytes): string;
```

Translates a checked host key into a key an object store holds well:
awkward characters replaced, and the whole key shortened to fit
[MAX\_OBJECT\_KEY\_BYTES](#max_object_key_bytes) after the backend's own prefix.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | A key [parseHostKey](#parsehostkey) accepted. |
| `prefixBytes` | `number` | UTF-8 bytes of the backend's prefix. |

#### Returns

`string`

The object-store key.

***

### valueText()

```ts
function valueText(value): string | null;
```

A value as text: a string as it is, `true`/`false`, a number in its
shortest form, arrays and objects as compact JSON.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | [`RecordValue`](#recordvalue) | The value. |

#### Returns

`string` \| `null`

The text, or `null` for a JSON `null`.

***

### webhookQueue()

```ts
function webhookQueue(webhooks, name): NotificationQueue;
```

The plugin's `WEBHOOKS` binding as a [NotificationQueue](#notificationqueue) for one
`[[webhooks]]` row.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `webhooks` | [`WebhooksBinding`](env.md#webhooksbinding) | The binding. |
| `name` | `string` | The row's name. |

#### Returns

[`NotificationQueue`](#notificationqueue)

The queue.

***

### wireDataPoint()

```ts
function wireDataPoint(point): WireDataPoint;
```

Checks one point against the per-point limits and puts it in wire form.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `point` | [`DataPointInput`](#datapointinput) \| `undefined` | The point the plugin wrote. |

#### Returns

[`WireDataPoint`](#wiredatapoint)

The wire point.

#### Throws

PluginError `invalid_params` naming the first limit broken.

***

### writeCondition()

```ts
function writeCondition(options): WriteCondition | null;
```

The precondition `options` asks for.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | [`WriteOptions`](plugin.md#writeoptions) | The write options. |

#### Returns

[`WriteCondition`](#writecondition) \| `null`

The condition, or `null` for a plain write.

#### Throws

`invalid_params` for both `ifMatch` and
  `ifNoneMatch`, or for a conditional write that is also staged.

## References

### Abridgement

Re-exports [Abridgement](abi.md#abridgement)

***

### AccountCredential

Re-exports [AccountCredential](generated.md#accountcredential)

***

### AccountPermissionGrant

Re-exports [AccountPermissionGrant](generated.md#accountpermissiongrant)

***

### Activity

Re-exports [Activity](generated.md#activity)

***

### ActivityChange

Re-exports [ActivityChange](generated.md#activitychange-1)

***

### ActivityChanged

Re-exports [ActivityChanged](generated.md#activitychanged)

***

### ActivityChangeReply

Re-exports [ActivityChangeReply](generated.md#activitychangereply)

***

### ActivityEdit

Re-exports [ActivityEdit](generated.md#activityedit)

***

### ActivityEntry

Re-exports [ActivityEntry](generated.md#activityentry)

***

### ActivityFollowKind

Re-exports [ActivityFollowKind](abi.md#activityfollowkind)

***

### ActivityFollowRef

Re-exports [ActivityFollowRef](generated.md#activityfollowref)

***

### ActivityKind

Re-exports [ActivityKind](abi.md#activitykind)

***

### ActivityListReply

Re-exports [ActivityListReply](generated.md#activitylistreply)

***

### ActivityOutcome

Re-exports [ActivityOutcome](abi.md#activityoutcome)

***

### ActivityPage

Re-exports [ActivityPage](generated.md#activitypage)

***

### ActivityQuery

Re-exports [ActivityQuery](generated.md#activityquery)

***

### ActivityRemove

Re-exports [ActivityRemove](generated.md#activityremove)

***

### AdapterDatabaseSession

Re-exports [AdapterDatabaseSession](plugin.md#adapterdatabasesession)

***

### AdapterEnv

Re-exports [AdapterEnv](plugin.md#adapterenv)

***

### AdapterExecuteRequest

Re-exports [AdapterExecuteRequest](generated.md#adapterexecuterequest)

***

### AdapterReceipt

Re-exports [AdapterReceipt](generated.md#adapterreceipt)

***

### AdapterSessionReply

Re-exports [AdapterSessionReply](generated.md#adaptersessionreply)

***

### AdapterStatement

Re-exports [AdapterStatement](generated.md#adapterstatement)

***

### AiBinding

Re-exports [AiBinding](env.md#aibinding)

***

### AiEmbedText

Re-exports [AiEmbedText](generated.md#aiembedtext)

***

### AiEntrypoint

Re-exports [AiEntrypoint](plugin.md#aientrypoint)

***

### AiInput

Re-exports [AiInput](generated.md#aiinput)

***

### AiModel

Re-exports [AiModel](generated.md#aimodel)

***

### AiModelList

Re-exports [AiModelList](generated.md#aimodellist)

***

### AiModels

Re-exports [AiModels](generated.md#aimodels)

***

### AiModelsReply

Re-exports [AiModelsReply](generated.md#aimodelsreply)

***

### AiOutput

Re-exports [AiOutput](generated.md#aioutput)

***

### AiRunner

Re-exports [AiRunner](generated.md#airunner)

***

### AiRunOk

Re-exports [AiRunOk](generated.md#airunok)

***

### AiRunOutput

Re-exports [AiRunOutput](plugin.md#airunoutput)

***

### AiRunParams

Re-exports [AiRunParams](generated.md#airunparams)

***

### AiRunReply

Re-exports [AiRunReply](generated.md#airunreply)

***

### AiRunResult

Re-exports [AiRunResult](plugin.md#airunresult)

***

### AiSpeechToTextInput

Re-exports [AiSpeechToTextInput](generated.md#aispeechtotextinput)

***

### AiSpeechToTextOutput

Re-exports [AiSpeechToTextOutput](generated.md#aispeechtotextoutput)

***

### AiSpeechToTextRequest

Re-exports [AiSpeechToTextRequest](env.md#aispeechtotextrequest)

***

### AiSpeechToTextResponse

Re-exports [AiSpeechToTextResponse](env.md#aispeechtotextresponse)

***

### AiSpeechToTextWord

Re-exports [AiSpeechToTextWord](env.md#aispeechtotextword)

***

### AiSpeechWord

Re-exports [AiSpeechWord](generated.md#aispeechword)

***

### AiTask

Re-exports [AiTask](abi.md#aitask)

***

### AiTextEmbeddingsInput

Re-exports [AiTextEmbeddingsInput](generated.md#aitextembeddingsinput)

***

### AiTextEmbeddingsOutput

Re-exports [AiTextEmbeddingsOutput](generated.md#aitextembeddingsoutput)

***

### AiTextEmbeddingsRequest

Re-exports [AiTextEmbeddingsRequest](env.md#aitextembeddingsrequest)

***

### AiTextEmbeddingsResponse

Re-exports [AiTextEmbeddingsResponse](env.md#aitextembeddingsresponse)

***

### AiTextRole

Re-exports [AiTextRole](abi.md#aitextrole)

***

### allowedEntrypointFamilies

Re-exports [allowedEntrypointFamilies](plugin.md#allowedentrypointfamilies)

***

### AtomicTransport

Re-exports [AtomicTransport](db-execute.md#atomictransport)

***

### AudioFingerprint

Re-exports [AudioFingerprint](generated.md#audiofingerprint)

***

### AuthenticateUserParams

Re-exports [AuthenticateUserParams](generated.md#authenticateuserparams)

***

### AuthorStub

Re-exports [AuthorStub](plugin.md#authorstub)

***

### Bindings

Re-exports [Bindings](generated.md#bindings)

***

### BookclerkEntrypoint

Re-exports [BookclerkEntrypoint](plugin.md#bookclerkentrypoint)

***

### BookclerkEnv

Re-exports [BookclerkEnv](env.md#bookclerkenv)

***

### BookLookup

Re-exports [BookLookup](generated.md#booklookup)

***

### BookMatch

Re-exports [BookMatch](generated.md#bookmatch)

***

### BookMatches

Re-exports [BookMatches](generated.md#bookmatches)

***

### BookMatchesReply

Re-exports [BookMatchesReply](generated.md#bookmatchesreply)

***

### BookOffer

Re-exports [BookOffer](generated.md#bookoffer)

***

### BookPage

Re-exports [BookPage](generated.md#bookpage)

***

### BookPageReply

Re-exports [BookPageReply](generated.md#bookpagereply)

***

### BookRadarAxis

Re-exports [BookRadarAxis](generated.md#bookradaraxis)

***

### BookRef

Re-exports [BookRef](generated.md#bookref)

***

### BookSearch

Re-exports [BookSearch](generated.md#booksearch)

***

### BookSummary

Re-exports [BookSummary](generated.md#booksummary)

***

### Brand

Re-exports [Brand](generated.md#brand)

***

### ByteRange

Re-exports [ByteRange](plugin.md#byterange)

***

### ByteSource

Re-exports [ByteSource](generated.md#bytesource)

***

### Cancellation

Re-exports [Cancellation](generated.md#cancellation)

***

### CancelledOutcome

Re-exports [CancelledOutcome](generated.md#cancelledoutcome)

***

### CancelWatchLike

Re-exports [CancelWatchLike](plugin.md#cancelwatchlike)

***

### canonicalExecuteRequestHash

Re-exports [canonicalExecuteRequestHash](db-execute.md#canonicalexecuterequesthash)

***

### CatalogCapabilities

Re-exports [CatalogCapabilities](generated.md#catalogcapabilities)

***

### CatalogDetail

Re-exports [CatalogDetail](generated.md#catalogdetail)

***

### CatalogDetailParams

Re-exports [CatalogDetailParams](generated.md#catalogdetailparams)

***

### CatalogDetailReply

Re-exports [CatalogDetailReply](generated.md#catalogdetailreply)

***

### CatalogField

Re-exports [CatalogField](abi.md#catalogfield)

***

### CatalogHit

Re-exports [CatalogHit](generated.md#cataloghit)

***

### CatalogHits

Re-exports [CatalogHits](generated.md#cataloghits)

***

### CatalogHitsReply

Re-exports [CatalogHitsReply](generated.md#cataloghitsreply)

***

### CatalogSort

Re-exports [CatalogSort](abi.md#catalogsort)

***

### ChangesPage

Re-exports [ChangesPage](plugin.md#changespage)

***

### ChangesReply

Re-exports [ChangesReply](generated.md#changesreply)

***

### ChangesRequest

Re-exports [ChangesRequest](plugin.md#changesrequest)

***

### ChapterKind

Re-exports [ChapterKind](abi.md#chapterkind)

***

### ChapterMarker

Re-exports [ChapterMarker](generated.md#chaptermarker)

***

### Checkpoint

Re-exports [Checkpoint](plugin.md#checkpoint-4)

***

### chunkIndexes

Re-exports [chunkIndexes](db-execute.md#chunkindexes)

***

### CliArg

Re-exports [CliArg](generated.md#cliarg)

***

### CliArgKind

Re-exports [CliArgKind](abi.md#cliargkind)

***

### cliArgs

Re-exports [cliArgs](plugin.md#cliargs)

***

### CliArgSpec

Re-exports [CliArgSpec](generated.md#cliargspec)

***

### CliCommandSpec

Re-exports [CliCommandSpec](generated.md#clicommandspec)

***

### CliEntrypoint

Re-exports [CliEntrypoint](plugin.md#clientrypoint)

***

### CliInvokeParams

Re-exports [CliInvokeParams](generated.md#cliinvokeparams)

***

### CliInvokeReply

Re-exports [CliInvokeReply](generated.md#cliinvokereply)

***

### CliInvokeResult

Re-exports [CliInvokeResult](generated.md#cliinvokeresult)

***

### CliSchema

Re-exports [CliSchema](generated.md#clischema)

***

### CliSchemaReply

Re-exports [CliSchemaReply](generated.md#clischemareply)

***

### CodeRedeemed

Re-exports [CodeRedeemed](generated.md#coderedeemed)

***

### ColumnReference

Re-exports [ColumnReference](generated.md#columnreference)

***

### CompletedOutcome

Re-exports [CompletedOutcome](generated.md#completedoutcome)

***

### ConfigOption

Re-exports [ConfigOption](generated.md#configoption)

***

### ConfigOptionValue

Re-exports [ConfigOptionValue](generated.md#configoptionvalue)

***

### ContentSource

Re-exports [ContentSource](generated.md#contentsource)

***

### CopyReply

Re-exports [CopyReply](generated.md#copyreply)

***

### CopyResult

Re-exports [CopyResult](plugin.md#copyresult)

***

### createDatabaseBinding

Re-exports [createDatabaseBinding](db-execute.md#createdatabasebinding)

***

### CreateTableSchema

Re-exports [CreateTableSchema](generated.md#createtableschema)

***

### Credit

Re-exports [Credit](generated.md#credit)

***

### CreditLevel

Re-exports [CreditLevel](abi.md#creditlevel)

***

### CreditRole

Re-exports [CreditRole](abi.md#creditrole)

***

### CreditSale

Re-exports [CreditSale](abi.md#creditsale)

***

### D1ExecResult

Re-exports [D1ExecResult](db-execute.md#d1execresult)

***

### D1Meta

Re-exports [D1Meta](db-execute.md#d1meta)

***

### D1Result

Re-exports [D1Result](db-execute.md#d1result)

***

### Database

Re-exports [Database](generated.md#database)

***

### DatabaseAdapterConfig

Re-exports [DatabaseAdapterConfig](generated.md#databaseadapterconfig)

***

### DatabaseAdapterEntrypoint

Re-exports [DatabaseAdapterEntrypoint](plugin.md#databaseadapterentrypoint)

***

### DatabaseBinding

Re-exports [DatabaseBinding](db-execute.md#databasebinding)

***

### DatabaseBindingOptions

Re-exports [DatabaseBindingOptions](db-execute.md#databasebindingoptions)

***

### dataMigrationOp

Re-exports [dataMigrationOp](plugin.md#datamigrationop)

***

### DataPoint

Re-exports [DataPoint](generated.md#datapoint)

***

### DataPointsWritten

Re-exports [DataPointsWritten](generated.md#datapointswritten)

***

### DataPointValue

Re-exports [DataPointValue](generated.md#datapointvalue)

***

### DbBootstrap

Re-exports [DbBootstrap](generated.md#dbbootstrap)

***

### DbBootstrapReply

Re-exports [DbBootstrapReply](generated.md#dbbootstrapreply)

***

### DbCapabilities

Re-exports [DbCapabilities](generated.md#dbcapabilities)

***

### DbCapabilitiesReply

Re-exports [DbCapabilitiesReply](generated.md#dbcapabilitiesreply)

***

### DbColumn

Re-exports [DbColumn](db-execute.md#dbcolumn)

***

### DbCommitNotice

Re-exports [DbCommitNotice](generated.md#dbcommitnotice)

***

### DbNotifications

Re-exports [DbNotifications](generated.md#dbnotifications)

***

### DbNotificationsReply

Re-exports [DbNotificationsReply](generated.md#dbnotificationsreply)

***

### DbParameterSet

Re-exports [DbParameterSet](generated.md#dbparameterset)

***

### DbResultSelection

Re-exports [DbResultSelection](abi.md#dbresultselection)

***

### DbRow

Re-exports [DbRow](db-execute.md#dbrow)

***

### DbStatement

Re-exports [DbStatement](generated.md#dbstatement)

***

### DbStatementKind

Re-exports [DbStatementKind](abi.md#dbstatementkind)

***

### DbSubscription

Re-exports [DbSubscription](generated.md#dbsubscription)

***

### DbSubscriptionReply

Re-exports [DbSubscriptionReply](generated.md#dbsubscriptionreply)

***

### DbTiming

Re-exports [DbTiming](db-execute.md#dbtiming)

***

### DbType

Re-exports [DbType](abi.md#dbtype)

***

### DbUnitHandle

Re-exports [DbUnitHandle](generated.md#dbunithandle)

***

### DbUnitHandleReply

Re-exports [DbUnitHandleReply](generated.md#dbunithandlereply)

***

### DbValue

Re-exports [DbValue](db-value.md#dbvalue)

***

### decodeDbCapabilitiesReply

Re-exports [decodeDbCapabilitiesReply](db-execute.md#decodedbcapabilitiesreply)

***

### decodeDbValue

Re-exports [decodeDbValue](db-value.md#decodedbvalue)

***

### decodeExecuteRequest

Re-exports [decodeExecuteRequest](db-execute.md#decodeexecuterequest)

***

### decodeExecuteResultReply

Re-exports [decodeExecuteResultReply](db-execute.md#decodeexecuteresultreply)

***

### decodeExtensibleConfig

Re-exports [decodeExtensibleConfig](plugin.md#decodeextensibleconfig)

***

### DeleteManyReply

Re-exports [DeleteManyReply](generated.md#deletemanyreply)

***

### DeleteManyResult

Re-exports [DeleteManyResult](generated.md#deletemanyresult)

***

### DeliveredCheckpoint

Re-exports [DeliveredCheckpoint](plugin.md#deliveredcheckpoint)

***

### DeprovisionRequest

Re-exports [DeprovisionRequest](generated.md#deprovisionrequest)

***

### DescribeReply

Re-exports [DescribeReply](generated.md#describereply)

***

### Destination

Re-exports [Destination](plugin.md#destination)

***

### DiagnoseReply

Re-exports [DiagnoseReply](generated.md#diagnosereply)

***

### DiagnoseResult

Re-exports [DiagnoseResult](generated.md#diagnoseresult)

***

### Discover

Re-exports [Discover](generated.md#discover-1)

***

### DomainEvent

Re-exports [DomainEvent](generated.md#domainevent)

***

### DownloadAsk

Re-exports [DownloadAsk](generated.md#downloadask)

***

### DownloadAsked

Re-exports [DownloadAsked](generated.md#downloadasked)

***

### DownloadAskOutcome

Re-exports [DownloadAskOutcome](abi.md#downloadaskoutcome)

***

### DownloadAskReply

Re-exports [DownloadAskReply](generated.md#downloadaskreply)

***

### DownloadCondition

Re-exports [DownloadCondition](generated.md#downloadcondition)

***

### DownloadEntry

Re-exports [DownloadEntry](generated.md#downloadentry)

***

### DownloadFilter

Re-exports [DownloadFilter](abi.md#downloadfilter)

***

### DownloadPage

Re-exports [DownloadPage](generated.md#downloadpage)

***

### DownloadPageReply

Re-exports [DownloadPageReply](generated.md#downloadpagereply)

***

### DownloadQuery

Re-exports [DownloadQuery](generated.md#downloadquery)

***

### DownloadResult

Re-exports [DownloadResult](generated.md#downloadresult)

***

### DownloadResults

Re-exports [DownloadResults](generated.md#downloadresults)

***

### DownloadResultsReply

Re-exports [DownloadResultsReply](generated.md#downloadresultsreply)

***

### DownloadState

Re-exports [DownloadState](abi.md#downloadstate)

***

### EditionListing

Re-exports [EditionListing](generated.md#editionlisting)

***

### EmptyReply

Re-exports [EmptyReply](generated.md#emptyreply)

***

### encodeDbCapabilitiesReply

Re-exports [encodeDbCapabilitiesReply](db-execute.md#encodedbcapabilitiesreply)

***

### encodeDbValue

Re-exports [encodeDbValue](db-value.md#encodedbvalue)

***

### encodeExecuteRequest

Re-exports [encodeExecuteRequest](db-execute.md#encodeexecuterequest)

***

### encodeExecuteResultReply

Re-exports [encodeExecuteResultReply](db-execute.md#encodeexecuteresultreply)

***

### EntityListing

Re-exports [EntityListing](generated.md#entitylisting)

***

### EntityListingReply

Re-exports [EntityListingReply](generated.md#entitylistingreply)

***

### EntityProfile

Re-exports [EntityProfile](generated.md#entityprofile)

***

### Entrypoint

Re-exports [Entrypoint](abi.md#entrypoint)

***

### ENTRYPOINT\_BINDINGS

Re-exports [ENTRYPOINT_BINDINGS](plugin.md#entrypoint_bindings)

***

### ENTRYPOINT\_CLASSES

Re-exports [ENTRYPOINT_CLASSES](plugin.md#entrypoint_classes)

***

### EntrypointName

Re-exports [EntrypointName](plugin.md#entrypointname)

***

### Entrypoints

Re-exports [Entrypoints](generated.md#entrypoints)

***

### EntrypointsReply

Re-exports [EntrypointsReply](generated.md#entrypointsreply)

***

### EventAck

Re-exports [EventAck](generated.md#eventack)

***

### EventAckParams

Re-exports [EventAckParams](generated.md#eventackparams)

***

### EventBatch

Re-exports [EventBatch](plugin.md#eventbatch)

***

### EventBatchReply

Re-exports [EventBatchReply](generated.md#eventbatchreply)

***

### eventBatchResults

Re-exports [eventBatchResults](plugin.md#eventbatchresults)

***

### EventConsumer

Re-exports [EventConsumer](generated.md#eventconsumer-1)

***

### EventConsumerSpec

Re-exports [EventConsumerSpec](generated.md#eventconsumerspec)

***

### EventDeadLetter

Re-exports [EventDeadLetter](generated.md#eventdeadletter)

***

### EventMessage

Re-exports [EventMessage](plugin.md#eventmessage)

***

### EventOutcome

Re-exports [EventOutcome](plugin.md#eventoutcome)

***

### EventPollParams

Re-exports [EventPollParams](generated.md#eventpollparams)

***

### EventPollReply

Re-exports [EventPollReply](generated.md#eventpollreply)

***

### EventPollResult

Re-exports [EventPollResult](generated.md#eventpollresult)

***

### EventPublisher

Re-exports [EventPublisher](generated.md#eventpublisher)

***

### EventPublisherBinding

Re-exports [EventPublisherBinding](env.md#eventpublisherbinding)

***

### EventReadOptions

Re-exports [EventReadOptions](env.md#eventreadoptions)

***

### EventReadPage

Re-exports [EventReadPage](generated.md#eventreadpage)

***

### EventReadReply

Re-exports [EventReadReply](generated.md#eventreadreply)

***

### EventReadRequest

Re-exports [EventReadRequest](generated.md#eventreadrequest)

***

### EventReject

Re-exports [EventReject](generated.md#eventreject)

***

### EventResult

Re-exports [EventResult](generated.md#eventresult)

***

### EventRetry

Re-exports [EventRetry](generated.md#eventretry)

***

### EventSuspended

Re-exports [EventSuspended](generated.md#eventsuspended)

***

### EventSuspendOptions

Re-exports [EventSuspendOptions](plugin.md#eventsuspendoptions)

***

### ExecuteReply

Re-exports [ExecuteReply](db-execute.md#executereply)

***

### executeReplyToD1Results

Re-exports [executeReplyToD1Results](db-execute.md#executereplytod1results)

***

### ExecuteRequest

Re-exports [ExecuteRequest](db-execute.md#executerequest)

***

### ExecuteResultReply

Re-exports [ExecuteResultReply](generated.md#executeresultreply)

***

### ExecuteStreamFrame

Re-exports [ExecuteStreamFrame](generated.md#executestreamframe)

***

### ExecuteStreamHead

Re-exports [ExecuteStreamHead](generated.md#executestreamhead)

***

### ExecuteStreamReply

Re-exports [ExecuteStreamReply](generated.md#executestreamreply)

***

### ExecuteStreamStatement

Re-exports [ExecuteStreamStatement](generated.md#executestreamstatement)

***

### ExpandCandidatesParams

Re-exports [ExpandCandidatesParams](generated.md#expandcandidatesparams)

***

### Explicitness

Re-exports [Explicitness](abi.md#explicitness)

***

### ExpressionKind

Re-exports [ExpressionKind](abi.md#expressionkind)

***

### ExtensibleConfig

Re-exports [ExtensibleConfig](generated.md#extensibleconfig)

***

### ExternalUser

Re-exports [ExternalUser](generated.md#externaluser)

***

### ExternalUserReply

Re-exports [ExternalUserReply](generated.md#externaluserreply)

***

### FEATURE\_SCALAR\_LIMITS

Re-exports [FEATURE_SCALAR_LIMITS](abi.md#feature_scalar_limits)

***

### FEATURE\_STORAGE\_CHANGES

Re-exports [FEATURE_STORAGE_CHANGES](abi.md#feature_storage_changes)

***

### FEATURE\_STORAGE\_CHECKED\_WRITE

Re-exports [FEATURE_STORAGE_CHECKED_WRITE](abi.md#feature_storage_checked_write)

***

### FEATURE\_STORAGE\_CONDITIONAL\_WRITE

Re-exports [FEATURE_STORAGE_CONDITIONAL_WRITE](abi.md#feature_storage_conditional_write)

***

### FEATURE\_STORAGE\_CONDITIONED\_MOVE

Re-exports [FEATURE_STORAGE_CONDITIONED_MOVE](abi.md#feature_storage_conditioned_move)

***

### FEATURE\_STORAGE\_COPY

Re-exports [FEATURE_STORAGE_COPY](abi.md#feature_storage_copy)

***

### FEATURE\_STORAGE\_DELETE\_IF\_MATCH

Re-exports [FEATURE_STORAGE_DELETE_IF_MATCH](abi.md#feature_storage_delete_if_match)

***

### FEATURE\_STORAGE\_DELETE\_MANY

Re-exports [FEATURE_STORAGE_DELETE_MANY](abi.md#feature_storage_delete_many)

***

### FEATURE\_STORAGE\_HEAD\_MANY

Re-exports [FEATURE_STORAGE_HEAD_MANY](abi.md#feature_storage_head_many)

***

### FEATURE\_STORAGE\_MOVE

Re-exports [FEATURE_STORAGE_MOVE](abi.md#feature_storage_move)

***

### FEATURE\_STORAGE\_MOVE\_MANY

Re-exports [FEATURE_STORAGE_MOVE_MANY](abi.md#feature_storage_move_many)

***

### FEATURE\_STREAMS

Re-exports [FEATURE_STREAMS](abi.md#feature_streams)

***

### FeedAttribution

Re-exports [FeedAttribution](generated.md#feedattribution)

***

### FeedDescriptor

Re-exports [FeedDescriptor](generated.md#feeddescriptor)

***

### FeedEntry

Re-exports [FeedEntry](generated.md#feedentry)

***

### FeedKind

Re-exports [FeedKind](abi.md#feedkind)

***

### FeedList

Re-exports [FeedList](generated.md#feedlist)

***

### FeedListReply

Re-exports [FeedListReply](generated.md#feedlistreply)

***

### FeedPage

Re-exports [FeedPage](generated.md#feedpage)

***

### FeedPageReply

Re-exports [FeedPageReply](generated.md#feedpagereply)

***

### FetchedFileRole

Re-exports [FetchedFileRole](abi.md#fetchedfilerole)

***

### FetchedStream

Re-exports [FetchedStream](generated.md#fetchedstream)

***

### FetchOptions

Re-exports [FetchOptions](generated.md#fetchoptions)

***

### FetchResume

Re-exports [FetchResume](generated.md#fetchresume)

***

### FetchTitleParams

Re-exports [FetchTitleParams](generated.md#fetchtitleparams)

***

### FetchTitleReply

Re-exports [FetchTitleReply](generated.md#fetchtitlereply)

***

### FingerprintBytes

Re-exports [FingerprintBytes](generated.md#fingerprintbytes)

***

### FingerprintBytesReply

Re-exports [FingerprintBytesReply](generated.md#fingerprintbytesreply)

***

### FingerprintedCopy

Re-exports [FingerprintedCopy](generated.md#fingerprintedcopy)

***

### FingerprintPage

Re-exports [FingerprintPage](generated.md#fingerprintpage)

***

### FingerprintPageReply

Re-exports [FingerprintPageReply](generated.md#fingerprintpagereply)

***

### FingerprintQuery

Re-exports [FingerprintQuery](generated.md#fingerprintquery)

***

### FingerprintRead

Re-exports [FingerprintRead](generated.md#fingerprintread)

***

### FinishedSet

Re-exports [FinishedSet](generated.md#finishedset)

***

### FinishedState

Re-exports [FinishedState](abi.md#finishedstate)

***

### FollowEntry

Re-exports [FollowEntry](generated.md#followentry)

***

### ForeignKeyConstraint

Re-exports [ForeignKeyConstraint](generated.md#foreignkeyconstraint)

***

### GenreLabel

Re-exports [GenreLabel](generated.md#genrelabel)

***

### GenreLabelPiece

Re-exports [GenreLabelPiece](generated.md#genrelabelpiece)

***

### GetOk

Re-exports [GetOk](generated.md#getok)

***

### GetReply

Re-exports [GetReply](generated.md#getreply)

***

### GrantedContext

Re-exports [GrantedContext](plugin.md#grantedcontext)

***

### GrantedDatabaseTransport

Re-exports [GrantedDatabaseTransport](plugin.md#granteddatabasetransport)

***

### GrantedFetcher

Re-exports [GrantedFetcher](plugin.md#grantedfetcher)

***

### GrantedJobCapabilities

Re-exports [GrantedJobCapabilities](plugin.md#grantedjobcapabilities)

***

### GrantedReply

Re-exports [GrantedReply](plugin.md#grantedreply)

***

### GuestDatabase

Re-exports [GuestDatabase](generated.md#guestdatabase)

***

### GuestDatabaseReply

Re-exports [GuestDatabaseReply](generated.md#guestdatabasereply)

***

### HandleReply

Re-exports [HandleReply](generated.md#handlereply)

***

### HeadManyReply

Re-exports [HeadManyReply](generated.md#headmanyreply)

***

### HeadManyResult

Re-exports [HeadManyResult](generated.md#headmanyresult)

***

### HeadOk

Re-exports [HeadOk](generated.md#headok)

***

### HeadReply

Re-exports [HeadReply](generated.md#headreply)

***

### HealthOk

Re-exports [HealthOk](generated.md#healthok)

***

### HealthReply

Re-exports [HealthReply](generated.md#healthreply)

***

### HoldingAccess

Re-exports [HoldingAccess](abi.md#holdingaccess)

***

### HoldingEntry

Re-exports [HoldingEntry](generated.md#holdingentry)

***

### HoldingPage

Re-exports [HoldingPage](generated.md#holdingpage)

***

### HoldingPageReply

Re-exports [HoldingPageReply](generated.md#holdingpagereply)

***

### HoldingQuery

Re-exports [HoldingQuery](generated.md#holdingquery)

***

### HostValue

Re-exports [HostValue](generated.md#hostvalue)

***

### HostWebSocket

Re-exports [HostWebSocket](env.md#hostwebsocket)

***

### Identifier

Re-exports [Identifier](generated.md#identifier)

***

### IdentifierScheme

Re-exports [IdentifierScheme](abi.md#identifierscheme)

***

### IdentityExportReply

Re-exports [IdentityExportReply](generated.md#identityexportreply)

***

### IdentityHighWater

Re-exports [IdentityHighWater](generated.md#identityhighwater)

***

### IncomingWebhookRequest

Re-exports [IncomingWebhookRequest](env.md#incomingwebhookrequest)

***

### Ingress

Re-exports [Ingress](generated.md#ingress-1)

***

### IngressEntrypoint

Re-exports [IngressEntrypoint](plugin.md#ingressentrypoint)

***

### IngressHealth

Re-exports [IngressHealth](generated.md#ingresshealth-1)

***

### IngressHealthReply

Re-exports [IngressHealthReply](generated.md#ingresshealthreply)

***

### IngressStarted

Re-exports [IngressStarted](generated.md#ingressstarted)

***

### IngressStartReply

Re-exports [IngressStartReply](generated.md#ingressstartreply)

***

### Instant

Re-exports [Instant](plugin.md#instant)

***

### IntegerArithKind

Re-exports [IntegerArithKind](abi.md#integerarithkind)

***

### IntegerArithSite

Re-exports [IntegerArithSite](generated.md#integerarithsite)

***

### Invocation

Re-exports [Invocation](generated.md#invocation)

***

### invocationOf

Re-exports [invocationOf](plugin.md#invocationof)

***

### InvocationPurpose

Re-exports [InvocationPurpose](abi.md#invocationpurpose)

***

### IsolationReq

Re-exports [IsolationReq](abi.md#isolationreq)

***

### JobCheckpoint

Re-exports [JobCheckpoint](plugin.md#jobcheckpoint)

***

### JobCompletion

Re-exports [JobCompletion](plugin.md#jobcompletion)

***

### JobController

Re-exports [JobController](plugin.md#jobcontroller)

***

### JobInvocation

Re-exports [JobInvocation](generated.md#jobinvocation)

***

### JobOutcome

Re-exports [JobOutcome](generated.md#joboutcome)

***

### jobOutcomeFor

Re-exports [jobOutcomeFor](plugin.md#joboutcomefor)

***

### JobOutcomeRecord

Re-exports [JobOutcomeRecord](plugin.md#joboutcomerecord)

***

### JobRetryOptions

Re-exports [JobRetryOptions](plugin.md#jobretryoptions)

***

### JobRunner

Re-exports [JobRunner](generated.md#jobrunner-1)

***

### JobRunnerContext

Re-exports [JobRunnerContext](plugin.md#jobrunnercontext)

***

### JobSuspendOptions

Re-exports [JobSuspendOptions](plugin.md#jobsuspendoptions)

***

### JsonObject

Re-exports [JsonObject](env.md#jsonobject)

***

### jsonPayload

Re-exports [jsonPayload](plugin.md#jsonpayload)

***

### KeyOutcome

Re-exports [KeyOutcome](plugin.md#keyoutcome)

***

### KeyPair

Re-exports [KeyPair](generated.md#keypair)

***

### KvDeleteOk

Re-exports [KvDeleteOk](generated.md#kvdeleteok)

***

### KvDeleteReply

Re-exports [KvDeleteReply](generated.md#kvdeletereply)

***

### KvGetOk

Re-exports [KvGetOk](generated.md#kvgetok)

***

### KvGetReply

Re-exports [KvGetReply](generated.md#kvgetreply)

***

### KvListKey

Re-exports [KvListKey](generated.md#kvlistkey)

***

### KvListKeyBinding

Re-exports [KvListKeyBinding](env.md#kvlistkeybinding)

***

### KvListOk

Re-exports [KvListOk](generated.md#kvlistok)

***

### KvListOptions

Re-exports [KvListOptions](generated.md#kvlistoptions)

***

### KvListOptionsBinding

Re-exports [KvListOptionsBinding](env.md#kvlistoptionsbinding)

***

### KvListReply

Re-exports [KvListReply](generated.md#kvlistreply)

***

### KvListResultBinding

Re-exports [KvListResultBinding](env.md#kvlistresultbinding)

***

### KvNamespace

Re-exports [KvNamespace](generated.md#kvnamespace)

***

### KvNamespaceBinding

Re-exports [KvNamespaceBinding](env.md#kvnamespacebinding)

***

### KvPutOk

Re-exports [KvPutOk](generated.md#kvputok)

***

### KvPutOptions

Re-exports [KvPutOptions](generated.md#kvputoptions)

***

### KvPutOptionsBinding

Re-exports [KvPutOptionsBinding](env.md#kvputoptionsbinding)

***

### KvPutReply

Re-exports [KvPutReply](generated.md#kvputreply)

***

### KvValueType

Re-exports [KvValueType](env.md#kvvaluetype)

***

### KvValueWithMetadata

Re-exports [KvValueWithMetadata](env.md#kvvaluewithmetadata)

***

### Library

Re-exports [Library](generated.md#library-1)

***

### LibraryBook

Re-exports [LibraryBook](generated.md#librarybook)

***

### LibraryBookReply

Re-exports [LibraryBookReply](generated.md#librarybookreply)

***

### LibraryEdition

Re-exports [LibraryEdition](generated.md#libraryedition)

***

### LibraryName

Re-exports [LibraryName](generated.md#libraryname)

***

### LibraryNameKind

Re-exports [LibraryNameKind](abi.md#librarynamekind)

***

### LinkCodeKind

Re-exports [LinkCodeKind](abi.md#linkcodekind)

***

### LinkCodeMade

Re-exports [LinkCodeMade](generated.md#linkcodemade)

***

### ListContributorParams

Re-exports [ListContributorParams](generated.md#listcontributorparams)

***

### ListDealsParams

Re-exports [ListDealsParams](generated.md#listdealsparams)

***

### ListeningProgress

Re-exports [ListeningProgress](generated.md#listeningprogress)

***

### ListeningSession

Re-exports [ListeningSession](generated.md#listeningsession)

***

### ListeningSessionsParams

Re-exports [ListeningSessionsParams](generated.md#listeningsessionsparams)

***

### ListeningSessionsReply

Re-exports [ListeningSessionsReply](generated.md#listeningsessionsreply)

***

### ListeningSessionsResult

Re-exports [ListeningSessionsResult](generated.md#listeningsessionsresult)

***

### ListingPage

Re-exports [ListingPage](generated.md#listingpage)

***

### ListingPageReply

Re-exports [ListingPageReply](generated.md#listingpagereply)

***

### ListingQuery

Re-exports [ListingQuery](generated.md#listingquery)

***

### ListOptions

Re-exports [ListOptions](plugin.md#listoptions)

***

### ListPage

Re-exports [ListPage](plugin.md#listpage)

***

### ListReply

Re-exports [ListReply](generated.md#listreply)

***

### ListSeriesParams

Re-exports [ListSeriesParams](generated.md#listseriesparams)

***

### ListWantedTitlesParams

Re-exports [ListWantedTitlesParams](generated.md#listwantedtitlesparams)

***

### LoginCompleteParams

Re-exports [LoginCompleteParams](generated.md#logincompleteparams)

***

### LoginParams

Re-exports [LoginParams](generated.md#loginparams)

***

### LoginReply

Re-exports [LoginReply](generated.md#loginreply)

***

### LoginResult

Re-exports [LoginResult](generated.md#loginresult)

***

### LoginStartReply

Re-exports [LoginStartReply](generated.md#loginstartreply)

***

### LoginStartResult

Re-exports [LoginStartResult](generated.md#loginstartresult)

***

### MatchBook

Re-exports [MatchBook](generated.md#matchbook)

***

### MatchQuery

Re-exports [MatchQuery](generated.md#matchquery)

***

### MAX\_BATCH\_KEYS

Re-exports [MAX_BATCH_KEYS](abi.md#max_batch_keys)

***

### MAX\_CHANGES\_CURSOR\_BYTES

Re-exports [MAX_CHANGES_CURSOR_BYTES](abi.md#max_changes_cursor_bytes)

***

### MAX\_CHANGES\_PAGE

Re-exports [MAX_CHANGES_PAGE](abi.md#max_changes_page)

***

### MAX\_CHECKPOINT\_BYTES

Re-exports [MAX_CHECKPOINT_BYTES](abi.md#max_checkpoint_bytes)

***

### MAX\_LIST\_PAGE

Re-exports [MAX_LIST_PAGE](abi.md#max_list_page)

***

### MAX\_PLUGIN\_MIGRATION\_OPS

Re-exports [MAX_PLUGIN_MIGRATION_OPS](abi.md#max_plugin_migration_ops)

***

### MAX\_PLUGIN\_MIGRATION\_REGISTRATION\_BYTES

Re-exports [MAX_PLUGIN_MIGRATION_REGISTRATION_BYTES](abi.md#max_plugin_migration_registration_bytes)

***

### MAX\_PLUGIN\_MIGRATION\_TOTAL\_OPS

Re-exports [MAX_PLUGIN_MIGRATION_TOTAL_OPS](abi.md#max_plugin_migration_total_ops)

***

### MAX\_SCALAR\_BYTES

Re-exports [MAX_SCALAR_BYTES](abi.md#max_scalar_bytes)

***

### MAX\_STREAM\_WINDOW\_BYTES

Re-exports [MAX_STREAM_WINDOW_BYTES](abi.md#max_stream_window_bytes)

***

### MAX\_WRITE\_KEY\_BYTES

Re-exports [MAX_WRITE_KEY_BYTES](db-execute.md#max_write_key_bytes)

***

### MediaDownloadEntrypoint

Re-exports [MediaDownloadEntrypoint](plugin.md#mediadownloadentrypoint)

***

### MediaDownloader

Re-exports [MediaDownloader](generated.md#mediadownloader)

***

### MediaDownloadParams

Re-exports [MediaDownloadParams](generated.md#mediadownloadparams)

***

### MediaKind

Re-exports [MediaKind](abi.md#mediakind)

***

### MediaSupport

Re-exports [MediaSupport](generated.md#mediasupport)

***

### MessageTheme

Re-exports [MessageTheme](generated.md#messagetheme)

***

### MessageThemeLogo

Re-exports [MessageThemeLogo](generated.md#messagethemelogo-1)

***

### MetadataAudioFile

Re-exports [MetadataAudioFile](generated.md#metadataaudiofile)

***

### MetadataChapter

Re-exports [MetadataChapter](generated.md#metadatachapter)

***

### MetadataChapters

Re-exports [MetadataChapters](generated.md#metadatachapters)

***

### MetadataChaptersParams

Re-exports [MetadataChaptersParams](generated.md#metadatachaptersparams)

***

### MetadataChaptersReply

Re-exports [MetadataChaptersReply](generated.md#metadatachaptersreply)

***

### MetadataEditionGroup

Re-exports [MetadataEditionGroup](generated.md#metadataeditiongroup)

***

### MetadataEditions

Re-exports [MetadataEditions](generated.md#metadataeditions)

***

### MetadataEditionsParams

Re-exports [MetadataEditionsParams](generated.md#metadataeditionsparams)

***

### MetadataEditionsReply

Re-exports [MetadataEditionsReply](generated.md#metadataeditionsreply)

***

### MetadataEntrypoint

Re-exports [MetadataEntrypoint](plugin.md#metadataentrypoint)

***

### MetadataField

Re-exports [MetadataField](abi.md#metadatafield)

***

### MetadataFileParsed

Re-exports [MetadataFileParsed](generated.md#metadatafileparsed)

***

### MetadataFileParseParams

Re-exports [MetadataFileParseParams](generated.md#metadatafileparseparams)

***

### MetadataFileParseReply

Re-exports [MetadataFileParseReply](generated.md#metadatafileparsereply)

***

### MetadataFileRecord

Re-exports [MetadataFileRecord](generated.md#metadatafilerecord)

***

### MetadataFileRendered

Re-exports [MetadataFileRendered](generated.md#metadatafilerendered)

***

### MetadataFileRenderParams

Re-exports [MetadataFileRenderParams](generated.md#metadatafilerenderparams)

***

### MetadataFileRenderReply

Re-exports [MetadataFileRenderReply](generated.md#metadatafilerenderreply)

***

### MetadataFiles

Re-exports [MetadataFiles](generated.md#metadatafiles-1)

***

### MetadataFilesEntrypoint

Re-exports [MetadataFilesEntrypoint](plugin.md#metadatafilesentrypoint)

***

### MetadataLookupParams

Re-exports [MetadataLookupParams](generated.md#metadatalookupparams)

***

### MetadataPassage

Re-exports [MetadataPassage](generated.md#metadatapassage)

***

### MetadataPassages

Re-exports [MetadataPassages](generated.md#metadatapassages)

***

### MetadataPassagesParams

Re-exports [MetadataPassagesParams](generated.md#metadatapassagesparams)

***

### MetadataPassagesReply

Re-exports [MetadataPassagesReply](generated.md#metadatapassagesreply)

***

### MetadataPerson

Re-exports [MetadataPerson](generated.md#metadataperson)

***

### MetadataPersonParams

Re-exports [MetadataPersonParams](generated.md#metadatapersonparams)

***

### MetadataPersonReply

Re-exports [MetadataPersonReply](generated.md#metadatapersonreply)

***

### MetadataProvider

Re-exports [MetadataProvider](generated.md#metadataprovider)

***

### MetadataRecord

Re-exports [MetadataRecord](generated.md#metadatarecord)

***

### MetadataRecords

Re-exports [MetadataRecords](generated.md#metadatarecords)

***

### MetadataRecordsReply

Re-exports [MetadataRecordsReply](generated.md#metadatarecordsreply)

***

### MetadataSearchParams

Re-exports [MetadataSearchParams](generated.md#metadatasearchparams)

***

### MetricsDataset

Re-exports [MetricsDataset](generated.md#metricsdataset)

***

### MetricsTemporality

Re-exports [MetricsTemporality](abi.md#metricstemporality)

***

### MoveManyPage

Re-exports [MoveManyPage](plugin.md#movemanypage)

***

### MoveManyReply

Re-exports [MoveManyReply](generated.md#movemanyreply)

***

### MoveManyRequest

Re-exports [MoveManyRequest](plugin.md#movemanyrequest)

***

### MoveManyTarget

Re-exports [MoveManyTarget](generated.md#movemanytarget)

***

### MoveOptions

Re-exports [MoveOptions](plugin.md#moveoptions)

***

### MoveReply

Re-exports [MoveReply](generated.md#movereply)

***

### MoveResult

Re-exports [MoveResult](plugin.md#moveresult)

***

### NamedBucket

Re-exports [NamedBucket](plugin.md#namedbucket)

***

### NamedDatabase

Re-exports [NamedDatabase](plugin.md#nameddatabase)

***

### NamedEntrypoint

Re-exports [NamedEntrypoint](plugin.md#namedentrypoint)

***

### NamedKv

Re-exports [NamedKv](plugin.md#namedkv)

***

### NamedMetricsDataset

Re-exports [NamedMetricsDataset](generated.md#namedmetricsdataset)

***

### NamedQueue

Re-exports [NamedQueue](plugin.md#namedqueue)

***

### NamedSqlType

Re-exports [NamedSqlType](generated.md#namedsqltype)

***

### NamedStub

Re-exports [NamedStub](plugin.md#namedstub)

***

### NamePage

Re-exports [NamePage](generated.md#namepage)

***

### NamePageReply

Re-exports [NamePageReply](generated.md#namepagereply)

***

### NameQuery

Re-exports [NameQuery](generated.md#namequery)

***

### NetworkGrant

Re-exports [NetworkGrant](generated.md#networkgrant)

***

### NotificationAlertAction

Re-exports [NotificationAlertAction](abi.md#notificationalertaction)

***

### NotificationAudience

Re-exports [NotificationAudience](abi.md#notificationaudience)

***

### NotificationField

Re-exports [NotificationField](generated.md#notificationfield)

***

### NotificationMessage

Re-exports [NotificationMessage](generated.md#notificationmessage)

***

### NotificationRaiser

Re-exports [NotificationRaiser](generated.md#notificationraiser)

***

### NotificationSeverity

Re-exports [NotificationSeverity](abi.md#notificationseverity)

***

### Notifier

Re-exports [Notifier](generated.md#notifier-1)

***

### NotifierEntrypoint

Re-exports [NotifierEntrypoint](plugin.md#notifierentrypoint)

***

### NotifyBinding

Re-exports [NotifyBinding](env.md#notifybinding)

***

### NotifyCheckOutcome

Re-exports [NotifyCheckOutcome](abi.md#notifycheckoutcome)

***

### NotifyDeliverabilityAdvice

Re-exports [NotifyDeliverabilityAdvice](generated.md#notifydeliverabilityadvice)

***

### NotifyDeliverabilityCheck

Re-exports [NotifyDeliverabilityCheck](generated.md#notifydeliverabilitycheck)

***

### NotifyDeliverabilityParams

Re-exports [NotifyDeliverabilityParams](generated.md#notifydeliverabilityparams)

***

### NotifyDeliverabilityReply

Re-exports [NotifyDeliverabilityReply](generated.md#notifydeliverabilityreply)

***

### NotifyDeliverabilityReport

Re-exports [NotifyDeliverabilityReport](generated.md#notifydeliverabilityreport)

***

### NotifyDeliveryReport

Re-exports [NotifyDeliveryReport](generated.md#notifydeliveryreport)

***

### NotifyDestination

Re-exports [NotifyDestination](generated.md#notifydestination)

***

### NotifyDestinationKind

Re-exports [NotifyDestinationKind](abi.md#notifydestinationkind)

***

### NotifyRaise

Re-exports [NotifyRaise](env.md#notifyraise)

***

### NotifyRaised

Re-exports [NotifyRaised](generated.md#notifyraised)

***

### NotifyRaiseParams

Re-exports [NotifyRaiseParams](generated.md#notifyraiseparams)

***

### NotifyRaiseReply

Re-exports [NotifyRaiseReply](generated.md#notifyraisereply)

***

### NotifyRecipientResult

Re-exports [NotifyRecipientResult](generated.md#notifyrecipientresult)

***

### NotifyReport

Re-exports [NotifyReport](env.md#notifyreport)

***

### NotifyReported

Re-exports [NotifyReported](generated.md#notifyreported)

***

### NotifyReportKind

Re-exports [NotifyReportKind](abi.md#notifyreportkind)

***

### NotifyReportParams

Re-exports [NotifyReportParams](generated.md#notifyreportparams)

***

### NotifyReportReply

Re-exports [NotifyReportReply](generated.md#notifyreportreply)

***

### NotifySendParams

Re-exports [NotifySendParams](generated.md#notifysendparams)

***

### NotifySendReply

Re-exports [NotifySendReply](generated.md#notifysendreply)

***

### NotifySendResult

Re-exports [NotifySendResult](env.md#notifysendresult)

***

### NotifySendState

Re-exports [NotifySendState](abi.md#notifysendstate)

***

### NotifySent

Re-exports [NotifySent](generated.md#notifysent)

***

### NotifyValidated

Re-exports [NotifyValidated](generated.md#notifyvalidated)

***

### NotifyValidateParams

Re-exports [NotifyValidateParams](generated.md#notifyvalidateparams)

***

### NotifyValidateReply

Re-exports [NotifyValidateReply](generated.md#notifyvalidatereply)

***

### ObjectChange

Re-exports [ObjectChange](plugin.md#objectchange)

***

### ObjectChangeKind

Re-exports [ObjectChangeKind](abi.md#objectchangekind)

***

### ObjectInfo

Re-exports [ObjectInfo](plugin.md#objectinfo)

***

### ObjectMetadata

Re-exports [ObjectMetadata](plugin.md#objectmetadata)

***

### OBSERVABILITY\_DATA\_POINT\_EVENT

Re-exports [OBSERVABILITY_DATA_POINT_EVENT](abi.md#observability_data_point_event)

***

### ObservabilityBatch

Re-exports [ObservabilityBatch](generated.md#observabilitybatch)

***

### ObservabilityDestination

Re-exports [ObservabilityDestination](generated.md#observabilitydestination-1)

***

### ObservabilityDestinationEntrypoint

Re-exports [ObservabilityDestinationEntrypoint](plugin.md#observabilitydestinationentrypoint)

***

### ObservabilityEncoding

Re-exports [ObservabilityEncoding](abi.md#observabilityencoding)

***

### ObservabilityHotReply

Re-exports [ObservabilityHotReply](generated.md#observabilityhotreply)

***

### ObservabilityHotRequest

Re-exports [ObservabilityHotRequest](generated.md#observabilityhotrequest)

***

### ObservabilityHotRows

Re-exports [ObservabilityHotRows](generated.md#observabilityhotrows)

***

### ObservabilityHotTable

Re-exports [ObservabilityHotTable](generated.md#observabilityhottable)

***

### observabilityOutcome

Re-exports [observabilityOutcome](plugin.md#observabilityoutcome)

***

### ObservabilityOutcome

Re-exports [ObservabilityOutcome](generated.md#observabilityoutcome)

***

### ObservabilityPagedOutFiles

Re-exports [ObservabilityPagedOutFiles](generated.md#observabilitypagedoutfiles)

***

### ObservabilityPartial

Re-exports [ObservabilityPartial](generated.md#observabilitypartial)

***

### ObservabilityQuery

Re-exports [ObservabilityQuery](generated.md#observabilityquery)

***

### ObservabilityQueryReply

Re-exports [ObservabilityQueryReply](generated.md#observabilityqueryreply)

***

### ObservabilityReply

Re-exports [ObservabilityReply](generated.md#observabilityreply)

***

### ObservabilityRetry

Re-exports [ObservabilityRetry](generated.md#observabilityretry)

***

### ObservabilityRows

Re-exports [ObservabilityRows](generated.md#observabilityrows)

***

### ObservabilitySignal

Re-exports [ObservabilitySignal](abi.md#observabilitysignal)

***

### OfferedAacProfile

Re-exports [OfferedAacProfile](abi.md#offeredaacprofile)

***

### OfferedCodec

Re-exports [OfferedCodec](abi.md#offeredcodec)

***

### Oidc

Re-exports [Oidc](generated.md#oidc-1)

***

### OidcClientsOk

Re-exports [OidcClientsOk](generated.md#oidcclientsok)

***

### OidcClientsReply

Re-exports [OidcClientsReply](generated.md#oidcclientsreply)

***

### OidcClientTemplate

Re-exports [OidcClientTemplate](generated.md#oidcclienttemplate)

***

### OidcEntrypoint

Re-exports [OidcEntrypoint](plugin.md#oidcentrypoint)

***

### OpenOk

Re-exports [OpenOk](generated.md#openok)

***

### OpenReply

Re-exports [OpenReply](generated.md#openreply)

***

### OptionalColumnReference

Re-exports [OptionalColumnReference](generated.md#optionalcolumnreference)

***

### Origin

Re-exports [Origin](generated.md#origin-3)

***

### OriginConnected

Re-exports [OriginConnected](generated.md#originconnected)

***

### OriginConnectReply

Re-exports [OriginConnectReply](generated.md#originconnectreply)

***

### OriginFetchReply

Re-exports [OriginFetchReply](generated.md#originfetchreply)

***

### OriginHeader

Re-exports [OriginHeader](generated.md#originheader)

***

### OriginRefusal

Re-exports [OriginRefusal](generated.md#originrefusal)

***

### OriginRequest

Re-exports [OriginRequest](generated.md#originrequest)

***

### OriginResponse

Re-exports [OriginResponse](generated.md#originresponse)

***

### packEmbeddingVectors

Re-exports [packEmbeddingVectors](plugin.md#packembeddingvectors)

***

### packSpeechSamples

Re-exports [packSpeechSamples](plugin.md#packspeechsamples)

***

### parseDbValue

Re-exports [parseDbValue](db-value.md#parsedbvalue)

***

### PassageKind

Re-exports [PassageKind](abi.md#passagekind)

***

### PatronEntry

Re-exports [PatronEntry](generated.md#patronentry)

***

### PatronLinked

Re-exports [PatronLinked](generated.md#patronlinked)

***

### PatronLinkedReply

Re-exports [PatronLinkedReply](generated.md#patronlinkedreply)

***

### PatronLinkParams

Re-exports [PatronLinkParams](generated.md#patronlinkparams)

***

### PatronLinkUrl

Re-exports [PatronLinkUrl](generated.md#patronlinkurl)

***

### PatronLinkUrlReply

Re-exports [PatronLinkUrlReply](generated.md#patronlinkurlreply)

***

### PatronListParams

Re-exports [PatronListParams](generated.md#patronlistparams)

***

### PatronListReply

Re-exports [PatronListReply](generated.md#patronlistreply)

***

### PatronPage

Re-exports [PatronPage](generated.md#patronpage)

***

### Patrons

Re-exports [Patrons](generated.md#patrons-2)

***

### PersonalFields

Re-exports [PersonalFields](generated.md#personalfields)

***

### PersonalMatch

Re-exports [PersonalMatch](abi.md#personalmatch)

***

### PersonalStateChange

Re-exports [PersonalStateChange](generated.md#personalstatechange)

***

### PersonalStateEntry

Re-exports [PersonalStateEntry](generated.md#personalstateentry)

***

### PersonalTitleRef

Re-exports [PersonalTitleRef](generated.md#personaltitleref)

***

### PersonalWriteOutcome

Re-exports [PersonalWriteOutcome](generated.md#personalwriteoutcome)

***

### PersonalWriteStatus

Re-exports [PersonalWriteStatus](abi.md#personalwritestatus)

***

### PersonBiography

Re-exports [PersonBiography](generated.md#personbiography)

***

### PersonId

Re-exports [PersonId](generated.md#personid)

***

### PersonPicture

Re-exports [PersonPicture](generated.md#personpicture)

***

### PhysicalAccess

Re-exports [PhysicalAccess](generated.md#physicalaccess)

***

### PlainFetch

Re-exports [PlainFetch](generated.md#plainfetch)

***

### PluginCapabilities

Re-exports [PluginCapabilities](generated.md#plugincapabilities)

***

### PluginCli

Re-exports [PluginCli](generated.md#plugincli)

***

### PluginDescribe

Re-exports [PluginDescribe](plugin.md#plugindescribe)

***

### PluginErrorCode

Re-exports [PluginErrorCode](abi.md#pluginerrorcode)

***

### PluginEvent

Re-exports [PluginEvent](generated.md#pluginevent)

***

### PluginMigration

Re-exports [PluginMigration](generated.md#pluginmigration)

***

### PluginMigrationOp

Re-exports [PluginMigrationOp](generated.md#pluginmigrationop)

***

### PluginMigrationsOk

Re-exports [PluginMigrationsOk](generated.md#pluginmigrationsok)

***

### PluginMigrationsReply

Re-exports [PluginMigrationsReply](generated.md#pluginmigrationsreply)

***

### PluginWorker

Re-exports [PluginWorker](generated.md#pluginworker)

***

### PortalAuthMode

Re-exports [PortalAuthMode](abi.md#portalauthmode)

***

### PositionSet

Re-exports [PositionSet](generated.md#positionset)

***

### PreparedStatement

Re-exports [PreparedStatement](db-execute.md#preparedstatement)

***

### PricedRecord

Re-exports [PricedRecord](generated.md#pricedrecord)

***

### PriceLookup

Re-exports [PriceLookup](abi.md#pricelookup)

***

### PRODUCT\_API\_VERSION

Re-exports [PRODUCT_API_VERSION](abi.md#product_api_version)

***

### ProgressEntry

Re-exports [ProgressEntry](generated.md#progressentry)

***

### ProgressSink

Re-exports [ProgressSink](plugin.md#progresssink)

***

### provisioned

Re-exports [provisioned](plugin.md#provisioned)

***

### Provisioned

Re-exports [Provisioned](generated.md#provisioned)

***

### ProvisionedSecret

Re-exports [ProvisionedSecret](generated.md#provisionedsecret)

***

### ProvisionGrant

Re-exports [ProvisionGrant](generated.md#provisiongrant)

***

### ProvisionGrantKind

Re-exports [ProvisionGrantKind](abi.md#provisiongrantkind)

***

### Provisioning

Re-exports [Provisioning](generated.md#provisioning-1)

***

### ProvisioningEntrypoint

Re-exports [ProvisioningEntrypoint](plugin.md#provisioningentrypoint)

***

### ProvisionReply

Re-exports [ProvisionReply](generated.md#provisionreply)

***

### ProvisionRequest

Re-exports [ProvisionRequest](generated.md#provisionrequest)

***

### PublishEvent

Re-exports [PublishEvent](env.md#publishevent)

***

### PublishOk

Re-exports [PublishOk](generated.md#publishok)

***

### PublishReply

Re-exports [PublishReply](generated.md#publishreply)

***

### PullOk

Re-exports [PullOk](generated.md#pullok)

***

### PullReply

Re-exports [PullReply](generated.md#pullreply)

***

### PurchaseHint

Re-exports [PurchaseHint](generated.md#purchasehint-1)

***

### PurchaseHintAnswer

Re-exports [PurchaseHintAnswer](plugin.md#purchasehintanswer)

***

### PurchaseHintParams

Re-exports [PurchaseHintParams](generated.md#purchasehintparams)

***

### PurchaseHintReply

Re-exports [PurchaseHintReply](generated.md#purchasehintreply)

***

### PurchaseHintResult

Re-exports [PurchaseHintResult](generated.md#purchasehintresult)

***

### PurchaseHintsParams

Re-exports [PurchaseHintsParams](generated.md#purchasehintsparams)

***

### PurchaseHintsReply

Re-exports [PurchaseHintsReply](generated.md#purchasehintsreply)

***

### PurchaseHintsResult

Re-exports [PurchaseHintsResult](generated.md#purchasehintsresult)

***

### PutReply

Re-exports [PutReply](generated.md#putreply)

***

### PutResult

Re-exports [PutResult](plugin.md#putresult)

***

### QualityOffer

Re-exports [QualityOffer](generated.md#qualityoffer)

***

### QualityOffersParams

Re-exports [QualityOffersParams](generated.md#qualityoffersparams)

***

### QualityOffersReply

Re-exports [QualityOffersReply](generated.md#qualityoffersreply)

***

### QualityOffersResult

Re-exports [QualityOffersResult](generated.md#qualityoffersresult)

***

### QueueBatch

Re-exports [QueueBatch](plugin.md#queuebatch)

***

### QueueBatchOk

Re-exports [QueueBatchOk](generated.md#queuebatchok)

***

### QueueBatchReply

Re-exports [QueueBatchReply](generated.md#queuebatchreply)

***

### queueBatchResults

Re-exports [queueBatchResults](plugin.md#queuebatchresults)

***

### QueueBinding

Re-exports [QueueBinding](env.md#queuebinding)

***

### QueueConsumer

Re-exports [QueueConsumer](generated.md#queueconsumer-1)

***

### QueueMessage

Re-exports [QueueMessage](plugin.md#queuemessage)

***

### QueueOutcome

Re-exports [QueueOutcome](plugin.md#queueoutcome)

***

### QueueProducer

Re-exports [QueueProducer](generated.md#queueproducer)

***

### QueueResult

Re-exports [QueueResult](generated.md#queueresult)

***

### QueueRetry

Re-exports [QueueRetry](generated.md#queueretry)

***

### QueueRetryOptions

Re-exports [QueueRetryOptions](plugin.md#queueretryoptions)

***

### QueueSendBatchEntry

Re-exports [QueueSendBatchEntry](env.md#queuesendbatchentry)

***

### QueueSendMessage

Re-exports [QueueSendMessage](generated.md#queuesendmessage)

***

### QueueSendOk

Re-exports [QueueSendOk](generated.md#queuesendok)

***

### QueueSendOptions

Re-exports [QueueSendOptions](env.md#queuesendoptions)

***

### QueueSendReply

Re-exports [QueueSendReply](generated.md#queuesendreply)

***

### RatingEntry

Re-exports [RatingEntry](generated.md#ratingentry)

***

### RatingScale

Re-exports [RatingScale](generated.md#ratingscale-1)

***

### RatingScaleKind

Re-exports [RatingScaleKind](abi.md#ratingscalekind)

***

### RatingSet

Re-exports [RatingSet](generated.md#ratingset)

***

### ReadFeedParams

Re-exports [ReadFeedParams](generated.md#readfeedparams)

***

### ReadingStatus

Re-exports [ReadingStatus](abi.md#readingstatus)

***

### ReadingStatusEntry

Re-exports [ReadingStatusEntry](generated.md#readingstatusentry)

***

### ReadingStatusSet

Re-exports [ReadingStatusSet](generated.md#readingstatusset)

***

### ReadOptions

Re-exports [ReadOptions](plugin.md#readoptions)

***

### ReadPersonalStateParams

Re-exports [ReadPersonalStateParams](generated.md#readpersonalstateparams)

***

### ReadPersonalStateReply

Re-exports [ReadPersonalStateReply](generated.md#readpersonalstatereply)

***

### ReadPersonalStateResult

Re-exports [ReadPersonalStateResult](generated.md#readpersonalstateresult)

***

### ReadResult

Re-exports [ReadResult](plugin.md#readresult)

***

### RedeemCodeParams

Re-exports [RedeemCodeParams](generated.md#redeemcodeparams)

***

### RedeemCodeReply

Re-exports [RedeemCodeReply](generated.md#redeemcodereply)

***

### RefreshCredentialsParams

Re-exports [RefreshCredentialsParams](generated.md#refreshcredentialsparams)

***

### RefreshCredentialsReply

Re-exports [RefreshCredentialsReply](generated.md#refreshcredentialsreply)

***

### RefreshCredentialsResult

Re-exports [RefreshCredentialsResult](generated.md#refreshcredentialsresult)

***

### RejectedOutcome

Re-exports [RejectedOutcome](generated.md#rejectedoutcome)

***

### RemoteLibrary

Re-exports [RemoteLibrary](generated.md#remotelibrary-1)

***

### RemoteLibraryEntrypoint

Re-exports [RemoteLibraryEntrypoint](plugin.md#remotelibraryentrypoint)

***

### RemoteMedia

Re-exports [RemoteMedia](abi.md#remotemedia)

***

### ResolvedAssignment

Re-exports [ResolvedAssignment](generated.md#resolvedassignment)

***

### ResolvedSqlType

Re-exports [ResolvedSqlType](abi.md#resolvedsqltype)

***

### ResolvedStatement

Re-exports [ResolvedStatement](generated.md#resolvedstatement)

***

### RetryableOutcome

Re-exports [RetryableOutcome](generated.md#retryableoutcome)

***

### RetryOptions

Re-exports [RetryOptions](plugin.md#retryoptions)

***

### RetryToken

Re-exports [RetryToken](db-execute.md#retrytoken)

***

### ReviewEntry

Re-exports [ReviewEntry](generated.md#reviewentry)

***

### ReviewSet

Re-exports [ReviewSet](generated.md#reviewset)

***

### RevokeAccountParams

Re-exports [RevokeAccountParams](generated.md#revokeaccountparams)

***

### ScalarLimits

Re-exports [ScalarLimits](generated.md#scalarlimits-1)

***

### ScanBook

Re-exports [ScanBook](generated.md#scanbook)

***

### ScanEntitlement

Re-exports [ScanEntitlement](abi.md#scanentitlement)

***

### ScanLibraryParams

Re-exports [ScanLibraryParams](generated.md#scanlibraryparams)

***

### ScanPage

Re-exports [ScanPage](generated.md#scanpage)

***

### ScanParams

Re-exports [ScanParams](generated.md#scanparams)

***

### ScanReply

Re-exports [ScanReply](generated.md#scanreply)

***

### ScheduledController

Re-exports [ScheduledController](generated.md#scheduledcontroller)

***

### ScheduledFire

Re-exports [ScheduledFire](plugin.md#scheduledfire)

***

### ScheduledHandler

Re-exports [ScheduledHandler](generated.md#scheduledhandler-1)

***

### SchemaAction

Re-exports [SchemaAction](generated.md#schemaaction-1)

***

### SchemaCreate

Re-exports [SchemaCreate](generated.md#schemacreate)

***

### schemaMigrationOp

Re-exports [schemaMigrationOp](plugin.md#schemamigrationop)

***

### SearchCatalogParams

Re-exports [SearchCatalogParams](generated.md#searchcatalogparams)

***

### SeriesEntry

Re-exports [SeriesEntry](generated.md#seriesentry)

***

### SettingGrantState

Re-exports [SettingGrantState](abi.md#settinggrantstate)

***

### SettingNetworkGrant

Re-exports [SettingNetworkGrant](generated.md#settingnetworkgrant)

***

### SettingNetworkKind

Re-exports [SettingNetworkKind](abi.md#settingnetworkkind)

***

### SettledTransport

Re-exports [SettledTransport](plugin.md#settledtransport)

***

### ShelfInfo

Re-exports [ShelfInfo](generated.md#shelfinfo)

***

### ShelfList

Re-exports [ShelfList](generated.md#shelflist)

***

### ShelfListReply

Re-exports [ShelfListReply](generated.md#shelflistreply)

***

### ShelfQuery

Re-exports [ShelfQuery](generated.md#shelfquery)

***

### SignInField

Re-exports [SignInField](generated.md#signinfield)

***

### SignInFieldKind

Re-exports [SignInFieldKind](abi.md#signinfieldkind)

***

### SignInFieldOption

Re-exports [SignInFieldOption](generated.md#signinfieldoption)

***

### SignInForm

Re-exports [SignInForm](generated.md#signinform)

***

### SignInOffer

Re-exports [SignInOffer](generated.md#signinoffer)

***

### SignInRequest

Re-exports [SignInRequest](generated.md#signinrequest)

***

### SignInResponse

Re-exports [SignInResponse](generated.md#signinresponse)

***

### SignInResponseReply

Re-exports [SignInResponseReply](generated.md#signinresponsereply)

***

### SocketAutoResponse

Re-exports [SocketAutoResponse](generated.md#socketautoresponse)

***

### SocketAutoResponsePair

Re-exports [SocketAutoResponsePair](env.md#socketautoresponsepair)

***

### SocketClosed

Re-exports [SocketClosed](generated.md#socketclosed)

***

### SocketConnectOptions

Re-exports [SocketConnectOptions](env.md#socketconnectoptions)

***

### SocketConnectReply

Re-exports [SocketConnectReply](generated.md#socketconnectreply)

***

### SocketConnectRequest

Re-exports [SocketConnectRequest](generated.md#socketconnectrequest)

***

### SocketFrame

Re-exports [SocketFrame](generated.md#socketframe)

***

### SocketFrameMatch

Re-exports [SocketFrameMatch](generated.md#socketframematch)

***

### SocketHandler

Re-exports [SocketHandler](generated.md#sockethandler-1)

***

### SocketHeader

Re-exports [SocketHeader](generated.md#socketheader)

***

### SocketHeartbeat

Re-exports [SocketHeartbeat](generated.md#socketheartbeat)

***

### SocketHeartbeatOptions

Re-exports [SocketHeartbeatOptions](env.md#socketheartbeatoptions)

***

### SocketInfo

Re-exports [SocketInfo](generated.md#socketinfo)

***

### SocketList

Re-exports [SocketList](generated.md#socketlist)

***

### SocketListReply

Re-exports [SocketListReply](generated.md#socketlistreply)

***

### SocketMessage

Re-exports [SocketMessage](generated.md#socketmessage)

***

### SocketMessageData

Re-exports [SocketMessageData](env.md#socketmessagedata)

***

### SocketMessageMatch

Re-exports [SocketMessageMatch](env.md#socketmessagematch)

***

### SocketMessageOk

Re-exports [SocketMessageOk](generated.md#socketmessageok)

***

### SocketMessageReply

Re-exports [SocketMessageReply](generated.md#socketmessagereply)

***

### Sockets

Re-exports [Sockets](generated.md#sockets-3)

***

### SocketsBinding

Re-exports [SocketsBinding](env.md#socketsbinding)

***

### SocketSendData

Re-exports [SocketSendData](env.md#socketsenddata)

***

### Source

Re-exports [Source](plugin.md#source-2)

***

### SourceAccount

Re-exports [SourceAccount](generated.md#sourceaccount)

***

### SourceAccounts

Re-exports [SourceAccounts](generated.md#sourceaccounts)

***

### SourceAccountsReply

Re-exports [SourceAccountsReply](generated.md#sourceaccountsreply)

***

### SqlSpan

Re-exports [SqlSpan](generated.md#sqlspan)

***

### StagedUnitCommit

Re-exports [StagedUnitCommit](generated.md#stagedunitcommit)

***

### StagedUnitCommitReply

Re-exports [StagedUnitCommitReply](generated.md#stagedunitcommitreply)

***

### StatementResult

Re-exports [StatementResult](db-execute.md#statementresult)

***

### statementResultToD1Result

Re-exports [statementResultToD1Result](db-execute.md#statementresulttod1result)

***

### StorageBinding

Re-exports [StorageBinding](env.md#storagebinding)

***

### StorageEntrypoint

Re-exports [StorageEntrypoint](plugin.md#storageentrypoint)

***

### StoreBook

Re-exports [StoreBook](generated.md#storebook)

***

### StoreBookPage

Re-exports [StoreBookPage](generated.md#storebookpage)

***

### StoreBookPageReply

Re-exports [StoreBookPageReply](generated.md#storebookpagereply)

***

### StorefrontEntrypoint

Re-exports [StorefrontEntrypoint](plugin.md#storefrontentrypoint)

***

### StoreListing

Re-exports [StoreListing](generated.md#storelisting)

***

### StoreSearch

Re-exports [StoreSearch](generated.md#storesearch)

***

### SuspendedOutcome

Re-exports [SuspendedOutcome](generated.md#suspendedoutcome)

***

### SyncListeningReply

Re-exports [SyncListeningReply](generated.md#synclisteningreply)

***

### SyncListeningResult

Re-exports [SyncListeningResult](generated.md#synclisteningresult)

***

### TableConstraint

Re-exports [TableConstraint](generated.md#tableconstraint)

***

### TextCollateSite

Re-exports [TextCollateSite](generated.md#textcollatesite)

***

### TitleQualityOffer

Re-exports [TitleQualityOffer](generated.md#titlequalityoffer)

***

### toBridgeJson

Re-exports [toBridgeJson](plugin.md#tobridgejson)

***

### TranslateKeysReply

Re-exports [TranslateKeysReply](generated.md#translatekeysreply)

***

### TranslateKeysResult

Re-exports [TranslateKeysResult](generated.md#translatekeysresult)

***

### TypedDbStatement

Re-exports [TypedDbStatement](db-execute.md#typeddbstatement)

***

### unpackEmbeddingVectors

Re-exports [unpackEmbeddingVectors](plugin.md#unpackembeddingvectors)

***

### unpackSpeechSamples

Re-exports [unpackSpeechSamples](plugin.md#unpackspeechsamples)

***

### UserRelationsReply

Re-exports [UserRelationsReply](generated.md#userrelationsreply)

***

### WantedTitle

Re-exports [WantedTitle](generated.md#wantedtitle)

***

### WantedTitles

Re-exports [WantedTitles](generated.md#wantedtitles-1)

***

### WantedTitlesReply

Re-exports [WantedTitlesReply](generated.md#wantedtitlesreply)

***

### WebhookAckRequest

Re-exports [WebhookAckRequest](generated.md#webhookackrequest)

***

### WebhookDelivered

Re-exports [WebhookDelivered](generated.md#webhookdelivered)

***

### WebhookDeliveredEvent

Re-exports [WebhookDeliveredEvent](env.md#webhookdeliveredevent)

***

### WebhookDelivery

Re-exports [WebhookDelivery](generated.md#webhookdelivery)

***

### WebhookHandler

Re-exports [WebhookHandler](generated.md#webhookhandler-1)

***

### WebhookHeader

Re-exports [WebhookHeader](generated.md#webhookheader)

***

### WebhookMessage

Re-exports [WebhookMessage](env.md#webhookmessage)

***

### WebhookPullOptions

Re-exports [WebhookPullOptions](env.md#webhookpulloptions)

***

### WebhookPullPage

Re-exports [WebhookPullPage](generated.md#webhookpullpage)

***

### WebhookPullReply

Re-exports [WebhookPullReply](generated.md#webhookpullreply)

***

### WebhookPullRequest

Re-exports [WebhookPullRequest](generated.md#webhookpullrequest)

***

### WebhookPullResult

Re-exports [WebhookPullResult](env.md#webhookpullresult)

***

### WebhookRequest

Re-exports [WebhookRequest](generated.md#webhookrequest)

***

### WebhookRespondReply

Re-exports [WebhookRespondReply](generated.md#webhookrespondreply)

***

### WebhookResponse

Re-exports [WebhookResponse](generated.md#webhookresponse)

***

### Webhooks

Re-exports [Webhooks](generated.md#webhooks-2)

***

### WebhooksBinding

Re-exports [WebhooksBinding](env.md#webhooksbinding)

***

### WebhookUrl

Re-exports [WebhookUrl](generated.md#webhookurl)

***

### WebhookUrlReply

Re-exports [WebhookUrlReply](generated.md#webhookurlreply)

***

### WireEventBatch

Re-exports [WireEventBatch](plugin.md#wireeventbatch)

***

### WireQueueBatch

Re-exports [WireQueueBatch](plugin.md#wirequeuebatch)

***

### WishAdd

Re-exports [WishAdd](generated.md#wishadd)

***

### WishEntry

Re-exports [WishEntry](generated.md#wishentry)

***

### WorkKind

Re-exports [WorkKind](abi.md#workkind)

***

### wrapPluginFromBinding

Re-exports [wrapPluginFromBinding](plugin.md#wrappluginfrombinding)

***

### wrapPluginFromNative

Re-exports [wrapPluginFromNative](plugin.md#wrappluginfromnative)

***

### WriteChunksError

Re-exports [WriteChunksError](db-execute.md#writechunkserror)

***

### writeChunksOperationId

Re-exports [writeChunksOperationId](db-execute.md#writechunksoperationid)

***

### WriteChunksOptions

Re-exports [WriteChunksOptions](db-execute.md#writechunksoptions)

***

### WriteDataPointsReply

Re-exports [WriteDataPointsReply](generated.md#writedatapointsreply)

***

### WriteOptions

Re-exports [WriteOptions](plugin.md#writeoptions)

***

### WritePersonalStateParams

Re-exports [WritePersonalStateParams](generated.md#writepersonalstateparams)

***

### WritePersonalStateReply

Re-exports [WritePersonalStateReply](generated.md#writepersonalstatereply)

***

### WritePersonalStateResult

Re-exports [WritePersonalStateResult](generated.md#writepersonalstateresult)

***

### WriteProgress

Re-exports [WriteProgress](db-execute.md#writeprogress)
