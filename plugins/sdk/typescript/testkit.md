# testkit

Contract conformance test kit: a plugin database binding that behaves
like the one a deployed host grants.

A plain in-memory fake accepts anything. On a host, `env.DB` reaches an
isolated unit through the adapter the operator deployed: SQL is scoped to
the plugin's own tables, every batch is one transaction held to the
adapter's advertised caps, and a result past a cap is a typed
`limit_exceeded` error. [createTestDatabase](#createtestdatabase) gives a Vitest or
`node:test` suite that same binding, backed by the `bookclerk-db-testkit`
binary from the Bookclerk workspace under one of two capability
profiles:

- `first-party`: the shipped sqlite and Postgres adapters (256 KiB
  results, streamed reads).
- `minimum`: the smallest advertisement a host connects to (128 KiB
  results, 64 KiB cells, 1,000 rows per statement, streamed reads at
  16 MiB and 100,000 rows).

Run plugin database code under both ([TEST\_DATABASE\_PROFILES](#test_database_profiles)):
what works on the shipped adapters has to work when an adapter
advertises only the minimums.

```ts
import { createTestDatabase, TEST_DATABASE_PROFILES } from "@bookclerk/plugin-sdk/testkit";

for (const profile of TEST_DATABASE_PROFILES) {
  const db = await createTestDatabase({ profile, migrations: MIGRATIONS });
  try {
    await db.binding.prepare("INSERT INTO notes (id, body) VALUES (?, ?)").bind(1, "hi").run();
    const { results } = await db.binding.prepare("SELECT body FROM notes").all();
  } finally {
    await db.close();
  }
}
```

The binary is found through the `BOOKCLERK_DB_TESTKIT` environment
variable or `options.binary`, else as `bookclerk-db-testkit` on `PATH`
(`cargo build -p bookclerk-db-testkit` in the workspace builds it).
`bookclerk-plugin test` (`cargo plugin -- test <dir>` in the workspace)
runs a plugin's suite once per profile, setting both that variable and
`BOOKCLERK_DB_TESTKIT_PROFILE`, which is the default `profile`. This
module runs under Node, not inside an isolate.

## Interfaces

### DrainedFetch

What [drainTestFetch](#draintestfetch) read.

#### Properties

##### cutAt?

```ts
cutAt?: string;
```

The key the drain was cut at, if any.

##### files

```ts
files: DrainedFile[];
```

Files read, in order (a cut file holds only the bytes before the cut).

##### resume

```ts
resume: FetchResume[];
```

The resume list a host would send on the next attempt: every file read,
with the bytes held (start offset plus bytes read) and its validator.

***

### DrainedFile

One drained file.

#### Properties

##### bytes

```ts
bytes: Uint8Array;
```

The bytes read (from `startOffset`).

##### key

```ts
key: string;
```

The file's key.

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

Its role.

##### size?

```ts
size?: number;
```

Its declared total length, when given.

##### startOffset

```ts
startOffset: number;
```

Where its body began.

##### validator?

```ts
validator?: string;
```

Its validator, when given.

***

### DrainTestFetchOptions

Options for [drainTestFetch](#draintestfetch).

#### Properties

##### cut?

```ts
cut?: object;
```

Stop reading `key` after `afterBytes` bytes and stop the drain there.

###### afterBytes

```ts
afterBytes: number;
```

###### key

```ts
key: string;
```

***

### TestBucket

A `[[buckets]]` binding held in memory, with test controls.

#### Extends

- [`StorageBinding`](env.md#storagebinding)

#### Methods

##### delete()

```ts
delete(key): Promise<void>;
```

Remove an object; missing keys are not an error.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<`void`\>

Resolves when the delete is durable.

###### Inherited from

[`StorageBinding`](env.md#storagebinding).[`delete`](env.md#delete-1)

##### failNext()

```ts
failNext(op, error): void;
```

Make the next call of `op` reject with `error` instead of running, such
as `unavailable` for a destination that is not deployed.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `op` | [`TestBucketOperation`](#testbucketoperation) | The operation. |
| `error` | [`PluginError`](README.md#pluginerror) | What it rejects with. |

###### Returns

`void`

##### get()

```ts
get(key, options?): Promise<{
  body: ReadableStream<Uint8Array<ArrayBufferLike>>;
  meta: {
     key: string;
     size: number;
  };
}>;
```

Stream an object (optionally a byte range).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `options?` | \{ `range?`: \{ `length?`: `number`; `offset`: `number`; \}; \} | Optional byte range. |
| `options.range?` | \{ `length?`: `number`; `offset`: `number`; \} | - |
| `options.range.length?` | `number` | - |
| `options.range.offset` | `number` | - |

###### Returns

`Promise`\<\{
  `body`: `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>;
  `meta`: \{
     `key`: `string`;
     `size`: `number`;
  \};
\}\>

Metadata and the body stream.

###### Inherited from

[`StorageBinding`](env.md#storagebinding).[`get`](env.md#get-1)

##### head()

```ts
head(key): Promise<
  | {
  contentType?: string;
  etag?: string;
  key: string;
  size: number;
}
| null>;
```

Object metadata without the body.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |

###### Returns

`Promise`\<
  \| \{
  `contentType?`: `string`;
  `etag?`: `string`;
  `key`: `string`;
  `size`: `number`;
\}
  \| `null`\>

Metadata, or `null` when the key does not exist.

###### Inherited from

[`StorageBinding`](env.md#storagebinding).[`head`](env.md#head)

##### list()

```ts
list(options): Promise<{
  nextCursor?: string;
  objects: object[];
}>;
```

One page of keys under `prefix`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | \{ `cursor?`: `string`; `limit?`: `number`; `prefix?`: `string`; \} | Prefix, continuation cursor, and page size. |
| `options.cursor?` | `string` | - |
| `options.limit?` | `number` | - |
| `options.prefix?` | `string` | - |

###### Returns

`Promise`\<\{
  `nextCursor?`: `string`;
  `objects`: `object`[];
\}\>

Objects plus the cursor for the next page, when any.

###### Inherited from

[`StorageBinding`](env.md#storagebinding).[`list`](env.md#list-1)

##### put()

```ts
put(
   key, 
   body, 
   options?
): Promise<{
  bytesWritten: number;
  key: string;
}>;
```

Write an object from a stream.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Object key. |
| `body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | Body bytes. |
| `options?` | \{ `contentLength?`: `number`; `contentType?`: `string`; \} | Content type and length hints. |
| `options.contentLength?` | `number` | - |
| `options.contentType?` | `string` | - |

###### Returns

`Promise`\<\{
  `bytesWritten`: `number`;
  `key`: `string`;
\}\>

Key and bytes written.

###### Inherited from

[`StorageBinding`](env.md#storagebinding).[`put`](env.md#put-1)

##### snapshot()

```ts
snapshot(): Map<string, Uint8Array<ArrayBufferLike>>;
```

Every object's bytes, for assertions.

###### Returns

`Map`\<`string`, `Uint8Array`\<`ArrayBufferLike`\>\>

Key to a copy of its bytes, in key order.

***

### TestBucketOptions

Options for [createTestBucket](#createtestbucket).

#### Properties

##### now?

```ts
now?: () => number;
```

Clock in milliseconds since the Unix epoch (default `Date.now`).

###### Returns

`number`

***

### TestConnect()

The fake `connect()`, plus what it saw.

#### Extends

- [`TcpConnect`](README.md#tcpconnect)

```ts
TestConnect(address, options?): TcpSocket;
```

The fake `connect()`, plus what it saw.

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `address` | `string` \| [`TcpSocketAddress`](README.md#tcpsocketaddress) |
| `options?` | [`TcpSocketOptions`](README.md#tcpsocketoptions) |

#### Returns

[`TcpSocket`](README.md#tcpsocket)

#### Properties

##### dials

```ts
readonly dials: readonly TestDial[];
```

Every connection opened, in order.

***

### TestConnectOptions

Options for [createTestConnect](#createtestconnect).

#### Methods

##### allows()?

```ts
allows?(hostname, port): boolean;
```

Stands in for the plugin's `tcp` grant: return `false` to refuse, as the
egress gate does (`network_not_granted`). Default: allow all.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `hostname` | `string` |
| `port` | `number` |

###### Returns

`boolean`

##### serve()

```ts
serve(conn): void | Promise<void>;
```

Runs the server for each connection the plugin opens.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `conn` | [`TestTcpConnection`](#testtcpconnection) |

###### Returns

`void` \| `Promise`\<`void`\>

##### tlsFailure()?

```ts
tlsFailure?(hostname): string | null | undefined;
```

The handshake outcome for an upgrade: a reason string fails it, as a
certificate that does not verify would. Default: succeed.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `hostname` | `string` |

###### Returns

`string` \| `null` \| `undefined`

***

### TestDatabase

A served test binding and the process behind it.

#### Properties

##### binding

```ts
readonly binding: DatabaseBinding;
```

The D1-shaped binding, as `env.<BINDING>` on a host.

##### profile

```ts
readonly profile: "first-party" | "minimum";
```

The profile being enforced.

#### Methods

##### close()

```ts
close(): Promise<void>;
```

Stops the kit process; the in-memory unit goes with it.

###### Returns

`Promise`\<`void`\>

Once the process has exited.

##### limits()

```ts
limits(): Promise<DbCapabilities>;
```

The profile's advertisement: the caps every batch is held to.

###### Returns

`Promise`\<[`DbCapabilities`](generated.md#dbcapabilities)\>

The capability advertisement, as `binding.limits()` reports it.

***

### TestDatabaseOptions

Options for [createTestDatabase](#createtestdatabase).

#### Properties

##### binary?

```ts
binary?: string;
```

Path of the `bookclerk-db-testkit` binary; see the module docs for the default.

##### migrations?

```ts
migrations?: PluginMigration[];
```

The plugin's `databaseMigrations` registration, applied before the
binding is handed out the way the host applies it at enrollment.

##### profile?

```ts
profile?: "first-party" | "minimum";
```

Capability profile to enforce. Defaults to `BOOKCLERK_DB_TESTKIT_PROFILE`
when `bookclerk-plugin test` sets it, else `minimum`, the strictest.

***

### TestDial

One connection the plugin opened.

#### Properties

##### hostname

```ts
hostname: string;
```

Host without the framing suffix.

##### port

```ts
port: number;
```

Port.

##### tunnel

```ts
tunnel: "off" | "framed";
```

`"off"` for a plain socket, `"framed"` for one that may use TLS.

***

### TestKv

A [KvNamespaceBinding](env.md#kvnamespacebinding) held in memory, with test controls.

#### Extends

- [`KvNamespaceBinding`](env.md#kvnamespacebinding)

#### Methods

##### delete()

```ts
delete(key): Promise<void>;
```

Delete one key; a missing key is not an error.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key to delete. |

###### Returns

`Promise`\<`void`\>

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`delete`](env.md#delete)

##### failNext()

```ts
failNext(op, error): void;
```

Make the next call of `op` reject with `error` instead of running.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `op` | [`TestKvOperation`](#testkvoperation) | The operation. |
| `error` | [`PluginError`](README.md#pluginerror) | What it rejects with. |

###### Returns

`void`

##### get()

###### Call Signature

```ts
get(key, type?): Promise<string | null>;
```

Read one key.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key, at most `maxKvKeyBytes` UTF-8 bytes. |
| `type?` | `"text"` | Decoding (`text` by default). |

###### Returns

`Promise`\<`string` \| `null`\>

The value, or `null` when absent or expired.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`get`](env.md#get)

###### Call Signature

```ts
get<T>(key, type): Promise<T | null>;
```

Read one key and parse it as JSON.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-t"></a> `T` | `unknown` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key, at most `maxKvKeyBytes` UTF-8 bytes. |
| `type` | `"json"` | `json`. |

###### Returns

`Promise`\<`T` \| `null`\>

The parsed value, or `null` when absent or expired.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`get`](env.md#get)

###### Call Signature

```ts
get(key, type): Promise<ArrayBuffer | null>;
```

Read one key as bytes.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key, at most `maxKvKeyBytes` UTF-8 bytes. |
| `type` | `"arrayBuffer"` | `arrayBuffer`. |

###### Returns

`Promise`\<`ArrayBuffer` \| `null`\>

The bytes, or `null` when absent or expired.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`get`](env.md#get)

##### getWithMetadata()

###### Call Signature

```ts
getWithMetadata(key, type?): Promise<KvValueWithMetadata<string>>;
```

Read one key with its metadata.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key to read. |
| `type?` | `"text"` | Decoding (`text` by default). |

###### Returns

`Promise`\<[`KvValueWithMetadata`](env.md#kvvaluewithmetadata)\<`string`\>\>

Value and metadata; both `null` when absent.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`getWithMetadata`](env.md#getwithmetadata)

###### Call Signature

```ts
getWithMetadata<T>(key, type): Promise<KvValueWithMetadata<T>>;
```

Read one key as JSON with its metadata.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-t-1"></a> `T` | `unknown` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key to read. |
| `type` | `"json"` | `json`. |

###### Returns

`Promise`\<[`KvValueWithMetadata`](env.md#kvvaluewithmetadata)\<`T`\>\>

Parsed value and metadata; both `null` when absent.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`getWithMetadata`](env.md#getwithmetadata)

###### Call Signature

```ts
getWithMetadata(key, type): Promise<KvValueWithMetadata<ArrayBuffer>>;
```

Read one key as bytes with its metadata.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key to read. |
| `type` | `"arrayBuffer"` | `arrayBuffer`. |

###### Returns

`Promise`\<[`KvValueWithMetadata`](env.md#kvvaluewithmetadata)\<`ArrayBuffer`\>\>

Bytes and metadata; both `null` when absent.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`getWithMetadata`](env.md#getwithmetadata)

##### list()

```ts
list(options?): Promise<KvListResultBinding>;
```

List keys in lexical order, one page at a time.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`KvListOptionsBinding`](env.md#kvlistoptionsbinding) | Prefix, cursor, and page size. |

###### Returns

`Promise`\<[`KvListResultBinding`](env.md#kvlistresultbinding)\>

One page of keys.

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`list`](env.md#list)

##### put()

```ts
put(
   key, 
   value, 
   options?
): Promise<void>;
```

Write one key, replacing any previous value and metadata.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `key` | `string` | Key to write. |
| `value` | `string` \| `ArrayBuffer` \| `ArrayBufferView`\<`ArrayBufferLike`\> | String (stored as UTF-8) or bytes. |
| `options?` | [`KvPutOptionsBinding`](env.md#kvputoptionsbinding) | Expiration and metadata. |

###### Returns

`Promise`\<`void`\>

###### Inherited from

[`KvNamespaceBinding`](env.md#kvnamespacebinding).[`put`](env.md#put)

##### snapshot()

```ts
snapshot(): Map<string, string>;
```

Live keys and their values as text, for assertions.

###### Returns

`Map`\<`string`, `string`\>

Key to UTF-8 value, in key order.

***

### TestKvOptions

Options for [createTestKv](#createtestkv).

#### Properties

##### maxKeys?

```ts
maxKeys?: number;
```

The namespace's key-count limit; a new key past it is `forbidden`.

##### maxValueBytes?

```ts
maxValueBytes?: number;
```

The namespace's `max_value_bytes` (default and cap `MAX_KV_VALUE_BYTES`).

##### now?

```ts
now?: () => number;
```

Clock in milliseconds since the Unix epoch (default `Date.now`).

###### Returns

`number`

***

### TestTcpConnection

The server's side of one test connection.

#### Properties

##### hostname

```ts
readonly hostname: string;
```

Host the plugin dialed, without the framing suffix.

##### port

```ts
readonly port: number;
```

Port the plugin dialed.

##### tls

```ts
readonly tls: boolean;
```

Whether the connection has upgraded to (simulated) TLS.

#### Methods

##### close()

```ts
close(): Promise<void>;
```

Ends the connection. After an upgrade the server ends TLS cleanly
(`close_notify`), so the plugin's reads end normally.

###### Returns

`Promise`\<`void`\>

##### cut()

```ts
cut(): Promise<void>;
```

Cuts the connection without ending TLS, as a dropped connection would:
after an upgrade the plugin's next read fails as possibly truncated.

###### Returns

`Promise`\<`void`\>

##### read()

```ts
read(): Promise<Uint8Array<ArrayBufferLike> | null>;
```

The next plaintext bytes the plugin wrote.

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\> \| `null`\>

The bytes, or `null` once the plugin closed its side.

##### readLine()

```ts
readLine(): Promise<string | null>;
```

Reads up to and including the next `\n`, decoded as UTF-8.

###### Returns

`Promise`\<`string` \| `null`\>

The line, or `null` when the plugin closed first.

##### waitForTls()

```ts
waitForTls(): Promise<void>;
```

Waits until the plugin asks to upgrade and the upgrade is answered.

###### Returns

`Promise`\<`void`\>

##### write()

```ts
write(data): Promise<void>;
```

Sends bytes (or UTF-8 text) to the plugin.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `string` \| `Uint8Array`\<`ArrayBufferLike`\> | What to send. |

###### Returns

`Promise`\<`void`\>

***

### TestWebhooks

A [WebhooksBinding](env.md#webhooksbinding) held in memory, with test controls.

#### Extends

- [`WebhooksBinding`](env.md#webhooksbinding)

#### Methods

##### ack()

```ts
ack(name, leases): Promise<void>;
```

Finish leased requests: `acks` are deleted, `retries` are offered again
on the next pull.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |
| `leases` | \{ `acks?`: `string`[]; `retries?`: `string`[]; \} | Lease ids to acknowledge and to retry. |
| `leases.acks?` | `string`[] | - |
| `leases.retries?` | `string`[] | - |

###### Returns

`Promise`\<`void`\>

Resolves when the host recorded both lists.

###### Inherited from

[`WebhooksBinding`](env.md#webhooksbinding).[`ack`](env.md#ack)

##### acked()

```ts
acked(name): string[];
```

Lease ids acknowledged for `name`, in order.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |

###### Returns

`string`[]

The ids.

##### deliver()

```ts
deliver(
   name, 
   body, 
   headers?
): void;
```

Queue one inbound request, as if the outside service sent it.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |
| `body` | `string` \| `Uint8Array`\<`ArrayBufferLike`\> | Body text or bytes. |
| `headers?` | `Record`\<`string`, `string`\> | Request headers. |

###### Returns

`void`

##### markMissed()

```ts
markMissed(name): void;
```

Make the next pull of `name` report `missed`, as when requests expired.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |

###### Returns

`void`

##### pull()

```ts
pull(name, options?): Promise<WebhookPullResult>;
```

Lease waiting requests for one webhook, oldest first.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |
| `options?` | [`WebhookPullOptions`](env.md#webhookpulloptions) | Batch size and lease length. |

###### Returns

`Promise`\<[`WebhookPullResult`](env.md#webhookpullresult)\>

The leased requests and whether any were missed.

###### Inherited from

[`WebhooksBinding`](env.md#webhooksbinding).[`pull`](env.md#pull)

##### retried()

```ts
retried(name): string[];
```

Lease ids released for retry for `name`, in order.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |

###### Returns

`string`[]

The ids.

##### url()

```ts
url(name): Promise<string | null>;
```

The URL to register with the outside service for one webhook.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |

###### Returns

`Promise`\<`string` \| `null`\>

The URL, or `null` when the library cannot be reached from the
  Internet or webhooks are turned off; use the fallback then.

###### Inherited from

[`WebhooksBinding`](env.md#webhooksbinding).[`url`](env.md#url-1)

##### waiting()

```ts
waiting(name): number;
```

Requests waiting (not leased) for `name`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | `[[webhooks]]` name. |

###### Returns

`number`

The count.

***

### TestWebhooksOptions

Options for [createTestWebhooks](#createtestwebhooks).

#### Properties

##### baseUrl?

```ts
baseUrl?: string | null;
```

What `url(name)` returns: a base the name is appended to (default
`https://library.example/hooks/`), or `null` for a library the Internet
cannot reach.

## Type Aliases

### TestBucketOperation

```ts
type TestBucketOperation = "head" | "list" | "get" | "put" | "delete";
```

Operations a test can make fail once with [TestBucket.failNext](#failnext).

***

### TestDatabaseProfile

```ts
type TestDatabaseProfile = typeof TEST_DATABASE_PROFILES[number];
```

One of [TEST\_DATABASE\_PROFILES](#test_database_profiles).

***

### TestKvOperation

```ts
type TestKvOperation = "get" | "put" | "delete" | "list";
```

Operations a test can make fail once with [TestKv.failNext](#failnext-1).

## Variables

### TEST\_DATABASE\_PROFILES

```ts
const TEST_DATABASE_PROFILES: readonly ["first-party", "minimum"];
```

The capability profiles the kit enforces, in the order conformance runs report them.

## Functions

### createTestBucket()

```ts
function createTestBucket(options?): TestBucket;
```

Creates an in-memory bucket that answers as the host's does.

A list cursor is opaque and stands for the last key of its page: once
that key is deleted the cursor answers `invalid_cursor`, as on a
local-disk destination, so a plugin that deletes while it lists has to
start over.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`TestBucketOptions`](#testbucketoptions) | The clock. |

#### Returns

[`TestBucket`](#testbucket)

The binding.

***

### createTestBuckets()

```ts
function createTestBuckets(pluginToml, options?): Record<string, TestBucket>;
```

Creates an empty [TestBucket](#testbucket) for each `[[buckets]]` row of a
manifest, ready to spread into a test's `env`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pluginToml` | `string` | The text of the plugin's `plugin.toml`. |
| `options?` | [`TestBucketOptions`](#testbucketoptions) | Options every bucket gets. |

#### Returns

`Record`\<`string`, [`TestBucket`](#testbucket)\>

The buckets by binding name; empty when the manifest declares none.

#### Throws

When the host would refuse the manifest.

***

### createTestConnect()

```ts
function createTestConnect(options): TestConnect;
```

Creates the fake `connect()`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options` | [`TestConnectOptions`](#testconnectoptions) | The server script and optional grant and TLS outcomes. |

#### Returns

[`TestConnect`](#testconnect)

A `connect()` to use where the plugin uses the SDK's.

***

### createTestDatabase()

```ts
function createTestDatabase(options?): Promise<TestDatabase>;
```

Spawns the kit under `options.profile` with `options.migrations` applied
and returns the served binding.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`TestDatabaseOptions`](#testdatabaseoptions) | Profile, registration and binary location. |

#### Returns

`Promise`\<[`TestDatabase`](#testdatabase)\>

The binding and its process; call `close()` when the test ends.

#### Throws

Error when the binary cannot be started, refuses the profile or
  the registration (the kit's message is included), or exits early.

***

### createTestKv()

```ts
function createTestKv(options?): TestKv;
```

Creates an in-memory KV namespace that applies the host's limits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`TestKvOptions`](#testkvoptions) | Namespace limits and clock. |

#### Returns

[`TestKv`](#testkv)

The binding.

***

### createTestWebhooks()

```ts
function createTestWebhooks(options?): TestWebhooks;
```

Creates an in-memory `WEBHOOKS` binding that applies the host's limits.

Leased requests stay leased until acknowledged or retried; lease expiry
is not modelled, so release a lease with `ack(name, { retries })`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`TestWebhooksOptions`](#testwebhooksoptions) | The URL base. |

#### Returns

[`TestWebhooks`](#testwebhooks)

The binding.

***

### defaultProfile()

```ts
function defaultProfile(option): "first-party" | "minimum";
```

The profile a test runs under: the option, else the one
`bookclerk-plugin test` names in `BOOKCLERK_DB_TESTKIT_PROFILE`, else
`minimum`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `option` | `"first-party"` \| `"minimum"` \| `undefined` | The caller's `profile` option. |

#### Returns

`"first-party"` \| `"minimum"`

The profile name, unchecked.

***

### drainTestFetch()

```ts
function drainTestFetch(fetched, options?): Promise<DrainedFetch>;
```

Drains a `fetchTitle` reply like the host.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fetched` | [`StreamedFetch`](README.md#streamedfetch) | What the storefront's `fetchTitle` returned. |
| `options?` | [`DrainTestFetchOptions`](#draintestfetchoptions) | Optional cut. |

#### Returns

`Promise`\<[`DrainedFetch`](#drainedfetch)\>

Every file read, and the resume list for a retry.

#### Throws

whatever the runtime would refuse (bad keys, a
  failing store answer, a body at the wrong offset).

***

### kitMigrations()

```ts
function kitMigrations(migrations): object[];
```

Spells a `databaseMigrations` registration the way the kit reads it.

A plugin may return each operation typed (`{ kind: "schema", value }`,
the [PluginMigration](generated.md#pluginmigration) shape) or in the short form the
`schemaMigrationOp` / `dataMigrationOp` helpers build (`{ schema }`); the
host accepts both, so the kit is handed the one form it parses. The
registration is first held to the same resource bounds the isolate SDK
applies before the host sees it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `migrations` | readonly [`PluginMigration`](generated.md#pluginmigration)[] | The registration, in either form. |

#### Returns

`object`[]

The same migrations with every operation as `{ schema }` or `{ data }`.

#### Throws

Error naming the migration when an operation is neither form, or
  with code `payload_too_large` when the registration passes an ABI bound.

***

### testkitBinary()

```ts
function testkitBinary(binary?): string;
```

Picks the kit binary: the option, then `BOOKCLERK_DB_TESTKIT`, then the
bare name on `PATH`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `binary?` | `string` | Explicit path, when given. |

#### Returns

`string`

The command to spawn.
