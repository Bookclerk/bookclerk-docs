# plugin

## Classes

### AdapterDatabaseSession

Host ↔ database adapter session returned by [DatabaseAdapterEntrypoint.openSession](#opensession).

#### Extends

- `RpcTarget`

#### Constructors

##### Constructor

```ts
new AdapterDatabaseSession(): AdapterDatabaseSession;
```

###### Returns

[`AdapterDatabaseSession`](#adapterdatabasesession)

###### Inherited from

`RpcTarget.constructor`

#### Methods

##### assertHandleConstraints()

```ts
assertHandleConstraints(_handle): Promise<void>;
```

Fail unless every constraint of the staged unit holds.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | Staged `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<`void`\>

Resolves when every constraint holds.

##### assertRestoreConstraints()

```ts
assertRestoreConstraints(): Promise<void>;
```

Re-check constraints after a unit restore; optional.

###### Returns

`Promise`\<`void`\>

Resolves when every constraint holds.

##### awaitNotifications()

```ts
awaitNotifications(_subscription, _waitMs): Promise<DbNotifications>;
```

Wait up to `waitMs` (at most `MAX_NOTIFICATION_WAIT_MS`) for hints on a
subscription. Answers at once with what arrived since the last answer,
each channel once, or with empty `channels` when the wait ends; sets
`resynced` when hints may have been lost (a reconnected listener), so
the host re-reads everything.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_subscription` | `string` | `DbSubscription.id` from this session. |
| `_waitMs` | `number` | Longest wait, in milliseconds. |

###### Returns

`Promise`\<[`DbNotifications`](generated.md#dbnotifications)\>

The channels heard, and whether the host must reconcile.

##### beginTransaction()

```ts
beginTransaction(_lifetimeMillis, _label): Promise<DbUnitHandle>;
```

Begin a serializable read-write transaction pinned to one connection.
Batches through [AdapterDatabaseSession.executeOnHandle](#executeonhandle) run in
order inside it; when the lifetime passes before commit is sent, the
adapter rolls back and refuses further calls. Optional: adapters that
advertise `maxTransactionMillis` override it; the default answers
`unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_lifetimeMillis` | `number` | Requested lifetime (`0` = 2 s), clamped to `maxTransactionMillis`. |
| `_label` | `string` | Host operation name, for the adapter's logs only. |

###### Returns

`Promise`\<[`DbUnitHandle`](generated.md#dbunithandle)\>

The transaction handle, unguessable and scoped to this session.

##### bootstrap()

```ts
bootstrap(): Promise<DbBootstrap>;
```

Bootstrap-only diagnostic metadata (`DbBootstrap`); optional.

###### Returns

`Promise`\<[`DbBootstrap`](generated.md#dbbootstrap)\>

Engine identity for diagnostics.

##### capabilities()

```ts
capabilities(): Promise<unknown>;
```

Typed SQL-contract advertisement.

###### Returns

`Promise`\<`unknown`\>

Guest `DbCapabilities`.

##### close()

```ts
close(): Promise<void>;
```

Close the adapter session.

###### Returns

`Promise`\<`void`\>

Resolves when the session is closed.

##### closeHandle()

```ts
closeHandle(_handle): Promise<void>;
```

Release a read view, a snapshot or a transaction (rolling it back), or
discard an uncommitted staged unit. Unknown or already-closed handles
are success.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<`void`\>

Resolves when the handle is released.

##### commitStagedUnit()

```ts
commitStagedUnit(_handle): Promise<StagedUnitCommit>;
```

Atomically make the staged unit the live unit and close the handle:
afterwards either the whole restored unit is live or the old one still is.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | Staged `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<[`StagedUnitCommit`](generated.md#stagedunitcommit)\>

`unitRef` is empty for an in-place swap, else the new unit's identity.

##### commitTransaction()

```ts
commitTransaction(_handle): Promise<void>;
```

Commit a transaction and close its handle. Resolving means committed;
reject with `outcome_unknown` when commit was sent but its result never
came back, `transaction_aborted` for a retryable confirmed rollback
(serialization failure or deadlock), and any other error for a
confirmed rollback of this commit. A handle the session no longer holds
answers `not_found`, which never resolves an earlier `outcome_unknown`
for it: the host reconciles that from its receipt.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | Transaction `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<`void`\>

Resolves once the commit is confirmed.

##### dropUserRelations()

```ts
dropUserRelations(_names): Promise<void>;
```

Drop the named user relations; optional.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_names` | `string`[] | Relation names from [AdapterDatabaseSession.listUserRelations](#listuserrelations). |

###### Returns

`Promise`\<`void`\>

Resolves when the relations are gone.

##### execute()

```ts
execute(_request): Promise<ExecuteReply>;
```

Typed atomic batch (`ExecuteRequest` → `ExecuteReply`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`ExecuteRequest`](db-execute.md#executerequest) | Cap'n `ExecuteRequest` (structured Workers RPC object). |

###### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

`ExecuteReply`.

##### executeOnHandle()

```ts
executeOnHandle(_handle, _request): Promise<ExecuteReply>;
```

Run one atomic batch on a read view (reads only) or a staged unit.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | `DbUnitHandle.id` from this session. |
| `_request` | [`AdapterExecuteRequest`](generated.md#adapterexecuterequest) | Proven statements plus isolation and receipt. |

###### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

`ExecuteReply`.

##### executeStreamed()

```ts
executeStreamed(_request): Promise<
  | Uint8Array<ArrayBufferLike>
| StreamedFrames>;
```

The same atomic batch as [AdapterDatabaseSession.execute](#execute), answered
as `ExecuteStreamFrame` messages counted against the advertised
`maxStreamedResultBytes` / `maxStreamedResultRows`; optional. Adapters
that advertise `0` for both leave the default, which answers
`unsupported`.

Return the frames whole as a `Uint8Array`, or a [StreamedFrames](README.md#streamedframes)
function the SDK calls when the host reads the reply, so a read runs and
leaves the isolate while the host drains it. Frames past one scalar
(`MAX_SCALAR_BYTES`) travel as a stream either way. A batch that writes
must commit before it answers, so no tentative row is ever sent.
`executeAdapterBatchStreamed` does both: it answers a small read-only
batch inline, streams a larger one, and commits any other batch, with
its replay receipt, first.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`AdapterExecuteRequest`](generated.md#adapterexecuterequest) | Proven statements plus isolation and receipt. |

###### Returns

`Promise`\<
  \| `Uint8Array`\<`ArrayBufferLike`\>
  \| [`StreamedFrames`](README.md#streamedframes)\>

The frames, or a function that makes them on the host's read.

##### exportHandleIdentity()

```ts
exportHandleIdentity(_handle): Promise<IdentityHighWater[]>;
```

Identity high-water marks as the handle sees them.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<[`IdentityHighWater`](generated.md#identityhighwater)[]\>

One row per identity column.

##### exportIdentity()

```ts
exportIdentity(): Promise<IdentityHighWater[]>;
```

Identity high-water marks for a logical export; optional.

###### Returns

`Promise`\<[`IdentityHighWater`](generated.md#identityhighwater)[]\>

One row per identity column.

##### importHandleIdentity()

```ts
importHandleIdentity(_handle, _rows): Promise<void>;
```

Apply identity high-water marks to a staged unit.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | Staged `DbUnitHandle.id` from this session. |
| `_rows` | [`IdentityHighWater`](generated.md#identityhighwater)[] | High-water rows to apply. |

###### Returns

`Promise`\<`void`\>

Resolves when the marks are applied.

##### importIdentity()

```ts
importIdentity(_rows): Promise<void>;
```

Restore identity high-water marks after a logical import; optional.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_rows` | [`IdentityHighWater`](generated.md#identityhighwater)[] | Rows from an earlier [AdapterDatabaseSession.exportIdentity](#exportidentity). |

###### Returns

`Promise`\<`void`\>

Resolves when the marks are applied.

##### listUserRelations()

```ts
listUserRelations(): Promise<string[]>;
```

Names of user relations the host may drop before a restore; optional.

###### Returns

`Promise`\<`string`[]\>

Relation names.

##### openReadView()

```ts
openReadView(): Promise<DbUnitHandle>;
```

Open one consistent, read-only view of this unit for backup capture;
optional. Every read through [AdapterDatabaseSession.executeOnHandle](#executeonhandle)
and [AdapterDatabaseSession.exportHandleIdentity](#exporthandleidentity) must see the same
point in time. Adapters that advertise `consistentBackupRead` implement
it their own way (a read transaction, an exported copy).

###### Returns

`Promise`\<[`DbUnitHandle`](generated.md#dbunithandle)\>

The opened view; `replacesInPlace` is `false`.

##### openSnapshot()

```ts
openSnapshot(_lifetimeMillis): Promise<DbUnitHandle>;
```

Open a read-only snapshot fixed at one point in time before this
returns; batches through [AdapterDatabaseSession.executeOnHandle](#executeonhandle)
may only `SELECT`, and the adapter ends the snapshot when its lifetime
passes. Optional: adapters that advertise `maxSnapshotMillis` override
it; the default answers `unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_lifetimeMillis` | `number` | Requested lifetime (`0` = 30 s), clamped to `maxSnapshotMillis`. |

###### Returns

`Promise`\<[`DbUnitHandle`](generated.md#dbunithandle)\>

The snapshot handle, unguessable and scoped to this session.

##### openStagedUnit()

```ts
openStagedUnit(): Promise<DbUnitHandle>;
```

Open a fresh, empty staging unit beside the live one for restore;
optional. Writes land only in the staging unit until
[AdapterDatabaseSession.commitStagedUnit](#commitstagedunit). Adapters that advertise
`atomicUnitRestore` implement it.

###### Returns

`Promise`\<[`DbUnitHandle`](generated.md#dbunithandle)\>

The staging unit and whether committing replaces the live unit in place.

##### prepareUnitRestore()

```ts
prepareUnitRestore(): Promise<void>;
```

Prepare the engine for a unit restore (disable constraints, …); optional.

###### Returns

`Promise`\<`void`\>

Resolves when the engine is ready for the restore.

##### rollbackTransaction()

```ts
rollbackTransaction(_handle): Promise<void>;
```

Roll a transaction back and close its handle. Unknown, expired or
already-closed transactions are success.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_handle` | `string` | Transaction `DbUnitHandle.id` from this session. |

###### Returns

`Promise`\<`void`\>

Resolves when the transaction is rolled back.

##### subscribe()

```ts
subscribe(_channels): Promise<DbSubscription>;
```

Start listening for commit hints on `channels`; optional. Adapters that
advertise `nativeSubscriptions` implement it: the reply comes only once
the subscription is listening, so a commit after it is never missed.
Channels are 1 to 32 bytes of `a`-`z`, `0`-`9` and `_`, starting with a
letter, at most `MAX_SUBSCRIPTION_CHANNELS` of them.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_channels` | `string`[] | The channels to hear, as the host names them. |

###### Returns

`Promise`\<[`DbSubscription`](generated.md#dbsubscription)\>

The subscription, already listening.

##### unsubscribe()

```ts
unsubscribe(_subscription): Promise<void>;
```

Stop a subscription. Unknown or already-closed ids are success.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_subscription` | `string` | `DbSubscription.id` from this session. |

###### Returns

`Promise`\<`void`\>

Resolves when the subscription is gone.

***

### AiEntrypoint

`ai` entrypoint (`AiModels`): serves models to the host and, through the
`AI` binding, to every plugin with the grant. `[ai].serves` in
`plugin.toml` declares the tasks. The host checks every listing and every
reply, so a wrong vector count or length fails the run. Export it as
`export class Ai extends AiEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new AiEntrypoint<Env>(ctx, env): AiEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`AiEntrypoint`](#aientrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the models can be loaded with the current settings.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### models()

```ts
models(): Promise<AiModelList>;
```

Lists the models served now. Must be cheap: do not load a model here.
Change a model's `revision` whenever its weights, tokenizer or loaded
language packs change, because outputs are comparable only within one
revision.

###### Returns

`Promise`\<[`AiModelList`](generated.md#aimodellist)\>

The served models, each `modelId` once.

##### run()

```ts
run(_params): Promise<AiRunResult>;
```

Runs one model on one input. Throw `not_found` for a model this plugin
does not serve and `invalid_params` for an input of another task. For
text embeddings return one vector per text, in input order
([packEmbeddingVectors](#packembeddingvectors)), with the model's listed `dimensions` and
`revision`. For speech to text read the samples with
[unpackSpeechSamples](#unpackspeechsamples) and return the text as one line with the
model's listed `revision`, and the words with their times only when the
model lists `wordTimes`; audio without speech is an empty text.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`AiRunParams`](generated.md#airunparams) | The plugin's own model id and the input. The input of the model's task is set; the others are empty. |

###### Returns

`Promise`\<[`AiRunResult`](#airunresult)\>

The output of the model's task.

***

### BookclerkEntrypoint

Default-export base. Optional trigger methods: [BookclerkEntrypoint.event](#event)
and [BookclerkEntrypoint.job](#job); optional [BookclerkEntrypoint.describe](#describe)
(identity beyond `plugin.toml`), [BookclerkEntrypoint.databaseMigrations](#databasemigrations),
and [BookclerkEntrypoint.shutdown](#shutdown).

The `bookclerk*` methods are the adapter-facing dispatch surface; authors
neither call nor override them.

#### Example

```ts
import { BookclerkEntrypoint, type EventBatch } from "@bookclerk/plugin-sdk/workerd";
import type { Env } from "./bookclerk-configuration.js";

export default class MyPlugin extends BookclerkEntrypoint<Env> {
  async event(batch: EventBatch) {
    for (const msg of batch.messages) {
      await this.env.DB.prepare("INSERT INTO seen (id) VALUES (?)").bind(msg.id).run();
      msg.ack();
    }
  }
}
```

#### Extends

- `WorkerEntrypoint`\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-1"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new BookclerkEntrypoint<Env>(ctx, env): BookclerkEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`BookclerkEntrypoint`](#bookclerkentrypoint)\<`Env`\>

###### Inherited from

`WorkerEntrypoint<Env>.constructor`

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

`WorkerEntrypoint.ctx`

##### env

```ts
readonly env: Env;
```

###### Inherited from

`WorkerEntrypoint.env`

#### Methods

##### bookclerkDatabaseMigrations()

```ts
bookclerkDatabaseMigrations(binding): Promise<PluginMigration[]>;
```

**`Internal`**

Adapter dispatch for `databaseMigrations(binding)`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `binding` | `string` | Binding name from `[[databases]]`. |

###### Returns

`Promise`\<[`PluginMigration`](generated.md#pluginmigration)[]\>

Bounded registration (`[]` when not implemented).

##### bookclerkDescribe()

```ts
bookclerkDescribe(): Promise<Partial<PluginDescribe> | null>;
```

**`Internal`**

Adapter dispatch for `describe()`.

###### Returns

`Promise`\<`Partial`\<[`PluginDescribe`](generated.md#plugindescribe)\> \| `null`\>

Author refinement or `null` when not implemented.

##### bookclerkEvent()

```ts
bookclerkEvent(context, wireBatch): Promise<EventOutcome[]>;
```

**`Internal`**

Adapter dispatch for the `event(batch)` trigger.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wireBatch` | [`WireEventBatch`](#wireeventbatch) | Wire `EventBatch`. |

###### Returns

`Promise`\<[`EventOutcome`](#eventoutcome)[]\>

One outcome per event, in order.

##### bookclerkJob()

```ts
bookclerkJob(
   context, 
   invocation, 
   granted
): Promise<JobOutcomeRecord>;
```

**`Internal`**

Adapter dispatch for the `job(controller)` trigger.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `invocation` | `Partial`\<[`JobInvocation`](generated.md#jobinvocation)\> | Durable command envelope. |
| `granted` | [`GrantedJobCapabilities`](#grantedjobcapabilities) | Granted input / output / progress / cancel stubs. |

###### Returns

`Promise`\<[`JobOutcomeRecord`](#joboutcomerecord)\>

Wire job outcome.

##### bookclerkQueue()

```ts
bookclerkQueue(context, wireBatch): Promise<QueueOutcome[]>;
```

**`Internal`**

Adapter dispatch for the `queue(batch)` trigger.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wireBatch` | [`WireQueueBatch`](#wirequeuebatch) | Wire `QueueBatch`. |

###### Returns

`Promise`\<[`QueueOutcome`](#queueoutcome)[]\>

One outcome per message, in order.

##### bookclerkScheduled()

```ts
bookclerkScheduled(
   context, 
   wire, 
   cancel?
): Promise<void>;
```

**`Internal`**

Adapter dispatch for the `scheduled(controller)` trigger.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wire` | `Partial`\<[`ScheduledController`](generated.md#scheduledcontroller)\> | Wire `ScheduledController`. |
| `cancel?` | [`CancelWatchLike`](#cancelwatchlike) \| `null` | Host cancellation watch for this fire, when the host sent one. |

###### Returns

`Promise`\<`void`\>

Resolves when the author's handler completes.

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for every dispatch method below: runs `method` and settles
its outcome, so a typed failure keeps its code and `details` across the
Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | A `bookclerk*` dispatch method of this class (`bookclerkEvent`, `bookclerkJob`, ...). |
| `args` | `unknown`[] | That method's arguments. |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

##### bookclerkShutdown()

```ts
bookclerkShutdown(): Promise<void>;
```

**`Internal`**

Adapter dispatch for `shutdown()`.

###### Returns

`Promise`\<`void`\>

Resolves when the author hook has run.

##### bookclerkSocketClosed()

```ts
bookclerkSocketClosed(context, wire): Promise<void>;
```

**`Internal`**

Adapter dispatch for `SocketHandler.closed`. Without a
`webSocketClose` handler the close is acknowledged and ignored.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wire` | `Partial`\<[`SocketClosed`](generated.md#socketclosed)\> | Wire `SocketClosed`. |

###### Returns

`Promise`\<`void`\>

Resolves when the author's handler completes.

##### bookclerkSocketMessage()

```ts
bookclerkSocketMessage(context, wire): Promise<SocketMessageOk>;
```

**`Internal`**

Adapter dispatch for `SocketHandler.message`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wire` | `Partial`\<[`SocketMessage`](generated.md#socketmessage)\> | Wire `SocketMessage`. |

###### Returns

`Promise`\<[`SocketMessageOk`](generated.md#socketmessageok)\>

What the handler asks of the host (`pollEvents`).

##### bookclerkWebhookDelivered()

```ts
bookclerkWebhookDelivered(context, wire): Promise<void>;
```

**`Internal`**

Adapter dispatch for `WebhookHandler.delivered`. Without a
`webhookDelivered` handler the call is acknowledged and ignored.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wire` | `Partial`\<[`WebhookDeliveredEvent`](env.md#webhookdeliveredevent)\> | Wire `WebhookDelivered`. |

###### Returns

`Promise`\<`void`\>

Resolves when the author's handler completes.

##### bookclerkWebhookRequest()

```ts
bookclerkWebhookRequest(context, wire): Promise<WebhookResponse>;
```

**`Internal`**

Adapter dispatch for `WebhookHandler.respond`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `wire` | `Partial`\<[`WebhookRequest`](generated.md#webhookrequest)\> | Wire `WebhookRequest`. |

###### Returns

`Promise`\<[`WebhookResponse`](generated.md#webhookresponse)\>

Wire `WebhookResponse`.

###### Throws

PluginError `unsupported` without a `webhookRequest` handler.

##### databaseMigrations()?

```ts
databaseMigrations?(binding): 
  | PluginMigration[]
| Promise<PluginMigration[]>;
```

Complete ordered plugin-owned migration sequence for one named binding.
The host calls this at binding initialization, before ordinary execute.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `binding` | `string` |

###### Returns

  \| [`PluginMigration`](generated.md#pluginmigration)[]
  \| `Promise`\<[`PluginMigration`](generated.md#pluginmigration)[]\>

##### describe()?

```ts
describe?(): 
  | Partial<PluginDescribe>
| Promise<Partial<PluginDescribe>>;
```

Optional identity refinement merged over the manifest projection.

###### Returns

  \| `Partial`\<[`PluginDescribe`](generated.md#plugindescribe)\>
  \| `Promise`\<`Partial`\<[`PluginDescribe`](generated.md#plugindescribe)\>\>

##### event()?

```ts
event?(batch): void | Promise<void>;
```

`[[events.consumers]]` trigger: handle one delivered batch. Record an
outcome per message; untouched messages ack on return and retry on throw.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `batch` | [`EventBatch`](#eventbatch) |

###### Returns

`void` \| `Promise`\<`void`\>

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

##### job()?

```ts
job?(job): 
  | void
  | JobCompletion
| Promise<void | JobCompletion>;
```

`[triggers] jobs` trigger: run one durable job. Return to complete,
throw to reject, or call `job.suspend()` / `job.retryLater()`.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `job` | [`JobController`](#jobcontroller) |

###### Returns

  \| `void`
  \| [`JobCompletion`](#jobcompletion)
  \| `Promise`\<`void` \| [`JobCompletion`](#jobcompletion)\>

##### queue()?

```ts
queue?(batch): void | Promise<void>;
```

`[[queues.consumers]]` trigger: handle one delivered batch from one
queue. Record an outcome per message; untouched messages ack on return
and retry on throw.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `batch` | [`QueueBatch`](#queuebatch) |

###### Returns

`void` \| `Promise`\<`void`\>

##### scheduled()?

```ts
scheduled?(controller): void | Promise<void>;
```

`[triggers] crons` trigger, the Workers `scheduled(controller)`: run one
cron fire. Return to complete; throw to have the host retry the same
fire (same `scheduledTime` and `fireId`) with backoff. Fires are
delivered at least once, so dedupe on `controller.fireId`. Stop work
when `controller.signal` aborts: the host has stopped awaiting the fire.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `controller` | [`ScheduledFire`](#scheduledfire) |

###### Returns

`void` \| `Promise`\<`void`\>

##### shutdown()?

```ts
shutdown?(): void | Promise<void>;
```

Releases guest resources.

###### Returns

`void` \| `Promise`\<`void`\>

##### webhookDelivered()?

```ts
webhookDelivered?(event): void | Promise<void>;
```

`[[webhooks]]` handler: the host stored requests for one webhook. Pull
them with `env.WEBHOOKS.pull(event.name)`. The host coalesces calls, so
one call may stand for several requests; read until a pull comes back
empty. Without this handler the plugin reads requests on its own
schedule.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `event` | [`WebhookDeliveredEvent`](env.md#webhookdeliveredevent) |

###### Returns

`void` \| `Promise`\<`void`\>

##### webhookRequest()?

```ts
webhookRequest?(request): Response | Promise<Response>;
```

`[[webhooks]]` handler for a row with `respond = true`: answer one
verified request. The host starts the plugin when it sleeps and sends the
response's status, body and `content-type` back to the sender; other
headers are dropped. The status must be 200 to 299 or 400 to 599, and the
type JSON, plain text or XML. Throwing, or not implementing this, answers
the sender with 503. The host does not store the request, and a sender
may repeat one.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `request` | [`IncomingWebhookRequest`](env.md#incomingwebhookrequest) |

###### Returns

`Response` \| `Promise`\<`Response`\>

##### webSocketClose()?

```ts
webSocketClose?(
   ws, 
   code, 
   reason, 
   wasClean
): void | Promise<void>;
```

`[sockets]` handler, the Workers `webSocketClose(ws, code, reason,
wasClean)`: a host-brokered socket closed, by the server, the network,
or the host (1006 when the connection dropped or the host stopped the
socket's broker). The socket's id is never reused.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ws` | [`HostWebSocket`](env.md#hostwebsocket) |
| `code` | `number` |
| `reason` | `string` |
| `wasClean` | `boolean` |

###### Returns

`void` \| `Promise`\<`void`\>

##### webSocketMessage()?

```ts
webSocketMessage?(ws, message): 
  | void
  | Partial<SocketMessageOk>
| Promise<void | Partial<SocketMessageOk>>;
```

`[sockets]` handler, the Workers `webSocketMessage(ws, message)`: one
message arrived on a host-brokered socket while the plugin may have been
asleep. `ws` carries the socket's id and its attachment as it was when
the message arrived. Throwing reports the failure to the host; the
socket stays open. Return `{ pollEvents: true }` when the message
announced something `pollEvents` hands over (a new user), and the host
polls now instead of at its next scheduled poll.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ws` | [`HostWebSocket`](env.md#hostwebsocket) |
| `message` | [`SocketMessageData`](env.md#socketmessagedata) |

###### Returns

  \| `void`
  \| `Partial`\<[`SocketMessageOk`](generated.md#socketmessageok)\>
  \| `Promise`\<`void` \| `Partial`\<[`SocketMessageOk`](generated.md#socketmessageok)\>\>

***

### CliEntrypoint

`cli` entrypoint (`PluginCli`): `describe()` → `CliSchema`,
`invoke(params)` → `CliInvokeResult`. Export it as
`export class Cli extends CliEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-2"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new CliEntrypoint<Env>(ctx, env): CliEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`CliEntrypoint`](#clientrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### describe()

```ts
describe(): Promise<CliSchema>;
```

Guest CLI schema.

###### Returns

`Promise`\<[`CliSchema`](generated.md#clischema)\>

Declared commands (`{ commands: [] }` when the guest has no CLI).

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### invoke()

```ts
invoke(_params): Promise<CliInvokeResult>;
```

Invokes a guest CLI command.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`CliInvokeParams`](generated.md#cliinvokeparams) | Command name plus named argument values. |

###### Returns

`Promise`\<[`CliInvokeResult`](generated.md#cliinvokeresult)\>

Exit code, captured output, optional structured payload.

***

### DatabaseAdapterEntrypoint

`databaseAdapter` entrypoint: opens typed SQL sessions for the host
library. Export it as `export class DatabaseAdapter extends DatabaseAdapterEntrypoint`.

The adapter isolate drives sessions through two dispatch verbs on
[DatabaseAdapterEntrypoint.bookclerkInvoke](#bookclerkinvoke-2): `openSession` returns a
fresh session id, and `session(id, method, ...params)` calls `method` on
the retained [AdapterDatabaseSession](#adapterdatabasesession); `close` releases the entry.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-3"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new DatabaseAdapterEntrypoint<Env>(ctx, env): DatabaseAdapterEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`DatabaseAdapterEntrypoint`](#databaseadapterentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: `openSession` → session id; `dropUnit`; `session` → call
on a retained session (`args` = `[id, method, ...params]`). A streamed
answer past one scalar, or made on the host's read, stays in this isolate
behind a marker, and `openFetchStream`, `releaseFetchStreams` and
`fetchStreamFailure` serve it as they serve a storefront's files.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | `openSession`, `dropUnit`, `session`, or a stream body verb. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Session id for `openSession`, else the session method result.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### dropUnit()

```ts
dropUnit(_unitRef): Promise<void>;
```

Physically drops one provisioned binding unit.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_unitRef` | `string` | Adapter-native unit identity. |

###### Returns

`Promise`\<`void`\>

Resolves when the unit is dropped.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### openSession()

```ts
openSession(): Promise<AdapterDatabaseSession>;
```

Opens a session. Sessions cannot survive suspension.

###### Returns

`Promise`\<[`AdapterDatabaseSession`](#adapterdatabasesession)\>

Adapter session capability.

***

### Destination

Object store capability: `job.output` and the `WORK_FS` binding. The
runtime stub *is* the capability; abort is stream cancel.

#### Extends

- `RpcTarget`

#### Constructors

##### Constructor

```ts
new Destination(): Destination;
```

###### Returns

[`Destination`](#destination)

###### Inherited from

`RpcTarget.constructor`

#### Methods

##### abortStage()

```ts
abortStage(_key, _commitToken): Promise<void>;
```

Abort a destination-side staged object.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_commitToken` | `string` | Staging token to discard. |

###### Returns

`Promise`\<`void`\>

Rejects with typed `unsupported` unless overridden.

##### changes()

```ts
changes(_request): Promise<ChangesPage>;
```

Keys changed since a cursor (declare `storage.changes`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`ChangesRequest`](#changesrequest) | Cursor and page size. |

###### Returns

`Promise`\<[`ChangesPage`](#changespage)\>

One page of changes.

##### commit()

```ts
commit(_key, _commitToken): Promise<PutResult>;
```

Finalize a destination-side staged object.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_commitToken` | `string` | Idempotency / commit token. |

###### Returns

`Promise`\<[`PutResult`](#putresult)\>

Published object metadata.

##### copy()

```ts
copy(_from, _to): Promise<CopyResult>;
```

Server-side copy when the backend supports it.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_from` | `string` | Source key. |
| `_to` | `string` | Destination key. |

###### Returns

`Promise`\<[`CopyResult`](#copyresult)\>

Bytes copied.

##### delete()

```ts
delete(_key): Promise<void>;
```

Delete a key (no-op if missing).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |

###### Returns

`Promise`\<`void`\>

Resolves when the delete is complete.

##### deleteIfMatch()

```ts
deleteIfMatch(_key, _etag): Promise<void>;
```

Delete only the listed version of a key, enforced by the provider.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Source key. |
| `_etag` | `string` | Nonempty identity from the listing or probe. |

###### Returns

`Promise`\<`void`\>

Resolves after the identified object is gone.

##### deleteMany()

```ts
deleteMany(_keys): Promise<KeyOutcome[]>;
```

Remove up to `MAX_BATCH_KEYS` objects (declare `storage.deleteMany`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<[`KeyOutcome`](#keyoutcome)[]\>

One outcome per key, in order; a missing key succeeds.

##### get()

```ts
get(_key, _options?): Promise<ReadResult>;
```

Streamed read. The body is a transferred stream, not a scalar.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_options?` | [`ReadOptions`](#readoptions) | Optional byte range. |

###### Returns

`Promise`\<[`ReadResult`](#readresult)\>

Metadata plus a transferred body stream.

##### head()

```ts
head(_key): Promise<ObjectMetadata | null>;
```

Metadata without a body; `null` when the key is missing.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |

###### Returns

`Promise`\<[`ObjectMetadata`](#objectmetadata) \| `null`\>

Metadata or `null` when the key is missing.

##### headMany()

```ts
headMany(_keys): Promise<(ObjectMetadata | null)[]>;
```

Probe up to `MAX_BATCH_KEYS` objects (declare `storage.headMany`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<([`ObjectMetadata`](#objectmetadata) \| `null`)[]\>

One entry per key, in order; `null` when missing.

##### list()

```ts
list(_options): Promise<ListPage>;
```

One page of keys under `options.prefix`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_options` | [`ListOptions`](#listoptions) | Prefix, cursor, and limit. |

###### Returns

`Promise`\<[`ListPage`](#listpage)\>

One page of object keys.

##### move()

```ts
move(
   _from, 
   _to, 
   _options
): Promise<MoveResult>;
```

Move one object (declare `storage.move`). Repeating a finished move
resolves with `alreadyMoved`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_from` | `string` | Source key. |
| `_to` | `string` | Target key. |
| `_options` | [`MoveOptions`](#moveoptions) | Overwrite and source preconditions. |

###### Returns

`Promise`\<[`MoveResult`](#moveresult)\>

How the move was done.

##### moveMany()

```ts
moveMany(_request): Promise<MoveManyPage>;
```

Move a set of objects or a whole prefix, one page per call (declare
`storage.moveMany`). Safe to repeat.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`MoveManyRequest`](#movemanyrequest) | Pairs or prefix, cursor, and options. |

###### Returns

`Promise`\<[`MoveManyPage`](#movemanypage)\>

Per-key outcomes and the continuation.

##### put()

```ts
put(
   _key, 
   _body, 
   _options?
): Promise<PutResult>;
```

Streamed write. `body` ownership is transferred to the destination.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | Byte stream. |
| `_options?` | [`WriteOptions`](#writeoptions) | Optional content type / length. |

###### Returns

`Promise`\<[`PutResult`](#putresult)\>

Bytes written and optional etag / sha256.

##### translateKeys()

```ts
translateKeys(_keys): Promise<string[]>;
```

Translate up to `MAX_BATCH_KEYS` host keys into the keys this
destination stores them under (declare `storage.translateKeys`). A host
key is `/`-joined segments, none empty, `.`, `..` or holding `` or a
control character; return a relative key with the same properties. The
same host key must always translate to the same key. Without the
feature the host stores each host key as written.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Host keys. |

###### Returns

`Promise`\<`string`[]\>

One translated key per host key, in order.

***

### EventBatch

One `event(batch)` delivery (`EventBatch` struct), Workers `MessageBatch`-shaped.

#### Constructors

##### Constructor

```ts
new EventBatch(events, invocation?): EventBatch;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `events` | \| readonly `Partial`\<[`DomainEvent`](generated.md#domainevent)\>[] \| `undefined` |
| `invocation?` | [`Invocation`](generated.md#invocation) |

###### Returns

[`EventBatch`](#eventbatch)

#### Properties

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of this delivery.

##### messages

```ts
readonly messages: readonly EventMessage[];
```

Messages in delivery order.

#### Accessors

##### type

###### Get Signature

```ts
get type(): string;
```

Event type shared by the batch.

###### Returns

`string`

The shared type, or `""` when mixed or empty.

#### Methods

##### ackAll()

```ts
ackAll(): void;
```

Ack every message.

###### Returns

`void`

##### retryAll()

```ts
retryAll(options?): void;
```

Retry every message.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`RetryOptions`](#retryoptions) | Redelivery timing and reason. |

###### Returns

`void`

***

### EventMessage

One delivered domain event. Exactly one outcome is recorded per message;
the first of `ack` / `retry` / `reject` / `deadLetter` / `suspend` wins and
later calls are ignored (as with Workers queue messages). Messages left
untouched are acked when `event()` resolves and retried when it throws.

#### Constructors

##### Constructor

```ts
new EventMessage(event): EventMessage;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `event` | `Partial`\<[`DomainEvent`](generated.md#domainevent)\> \| `undefined` |

###### Returns

[`EventMessage`](#eventmessage)

#### Properties

##### accountId

```ts
readonly accountId: string;
```

Account scope; empty for host-wide events.

##### attempts

```ts
readonly attempts: number;
```

Delivery counter, starting at 1.

##### body

```ts
readonly body: Uint8Array;
```

Encoded payload bytes.

##### causationId

```ts
readonly causationId: string;
```

Id of the command or event that caused this one.

##### checkpoint

```ts
readonly checkpoint: DeliveredCheckpoint | null;
```

Checkpoint from the prior `suspend()`, or `null`.

##### correlationId

```ts
readonly correlationId: string;
```

Trace correlation id.

##### deduplicationKey

```ts
readonly deduplicationKey: string;
```

Consumer-side idempotency key; stable across redeliveries.

##### id

```ts
readonly id: string;
```

Outbox event id.

##### invocationSequence

```ts
readonly invocationSequence: number;
```

Resume ordinal; distinct from `attempts`.

##### raw

```ts
readonly raw: Partial<DomainEvent>;
```

Raw wire envelope.

##### resumePending

```ts
readonly resumePending: boolean;
```

True when this delivery resumes a prior `suspend()`.

##### schemaVersion

```ts
readonly schemaVersion: number;
```

Schema version of [EventMessage.body](#body).

##### source

```ts
readonly source: string;
```

Producer plugin id; empty when unknown.

##### timestamp

```ts
readonly timestamp: Date;
```

When the producer observed the fact.

##### type

```ts
readonly type: string;
```

Event type (`book_acquired`, …).

#### Accessors

##### result

###### Get Signature

```ts
get result(): EventOutcome | null;
```

Recorded outcome.

###### Returns

[`EventOutcome`](#eventoutcome) \| `null`

The outcome, or `null` while undecided.

#### Methods

##### ack()

```ts
ack(): void;
```

Mark handled; the host marks the event delivered.

###### Returns

`void`

##### deadLetter()

```ts
deadLetter(reason?): void;
```

Park for operator review.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reason?` | `string` | Short operator-facing reason. |

###### Returns

`void`

##### json()

```ts
json<T>(): T;
```

Decode [EventMessage.body](#body) as JSON.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-t"></a> `T` | [`JsonObject`](env.md#jsonobject) |

###### Returns

`T`

Parsed payload (`{}` for an empty body).

##### reject()

```ts
reject(reason?): void;
```

Stop delivering; the host records `reason`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reason?` | `string` | Short operator-facing reason. |

###### Returns

`void`

##### retry()

```ts
retry(options?): void;
```

Redeliver later: at `retryAt`, after `delaySeconds`, or — when both are
omitted — whenever the host's backoff chooses.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`RetryOptions`](#retryoptions) | Redelivery timing and reason. |

###### Returns

`void`

##### suspend()

```ts
suspend(options?): void;
```

Release with a bounded checkpoint; the host redelivers at `wakeAt` or
when a `wakeOnEventType` event arrives.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`EventSuspendOptions`](#eventsuspendoptions) | Checkpoint and wake conditions. |

###### Returns

`void`

***

### IngressEntrypoint

`ingress` entrypoint (`Ingress`): gives the library a public `https`
address. A relay plugin (`[ingress] kind = "relay"`) receives requests from
its provider and hands each one to `env.ORIGIN.fetch`; the host starts at
most one ingress instance at a time. Export it as
`export class Ingress extends IngressEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-4"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new IngressEntrypoint<Env>(ctx, env): IngressEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`IngressEntrypoint`](#ingressentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<IngressHealth>;
```

Reports whether the address is serving.

###### Returns

`Promise`\<[`IngressHealth`](generated.md#ingresshealth-1)\>

`serving`, plus a detail for the operator when it is not.

##### start()

```ts
start(): Promise<IngressStarted>;
```

Brings the public address up and returns it once it serves.

###### Returns

`Promise`\<[`IngressStarted`](generated.md#ingressstarted)\>

The public origin: `https://` and a host name, no port, path
  or trailing slash.

##### stop()

```ts
stop(): Promise<void>;
```

Takes the public address down. The host stops sending requests after
this returns.

###### Returns

`Promise`\<`void`\>

Resolves once the address no longer serves.

***

### JobController

Everything one job invocation may touch: the durable envelope, `input` /
`output` streams, `progress()`, `signal`, and the terminal-outcome recorders
`suspend()` / `retryLater()`. Returning normally without a recorded outcome
completes the job; throwing rejects it (`unavailable` /
`deadline_exceeded` errors are retryable, `cancelled` is cancelled).

#### Constructors

##### Constructor

```ts
new JobController(invocation, granted?): JobController;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `invocation` | `Partial`\<[`JobInvocation`](generated.md#jobinvocation)\> \| `undefined` |
| `granted?` | [`GrantedJobCapabilities`](#grantedjobcapabilities) |

###### Returns

[`JobController`](#jobcontroller)

#### Properties

##### attempt

```ts
readonly attempt: number;
```

Failure retry counter, starting at 1.

##### causationId

```ts
readonly causationId: string;
```

Id of the event or command that caused this job.

##### checkpoint

```ts
readonly checkpoint: DeliveredCheckpoint | null;
```

Checkpoint from the prior `suspend()`, or `null`.

##### correlationId

```ts
readonly correlationId: string;
```

Trace correlation id.

##### deadlineUnixMs

```ts
readonly deadlineUnixMs: number;
```

Deadline hint (Unix ms); the host fence is authoritative.

##### id

```ts
readonly id: string;
```

Unique id of this invocation attempt.

##### idempotencyKey

```ts
readonly idempotencyKey: string;
```

Caller idempotency key.

##### input

```ts
readonly input: Source | null;
```

Granted byte source, when the job has input.

##### invocation

```ts
readonly invocation: Readonly<Partial<JobInvocation>>;
```

Full durable envelope as delivered.

##### invocationSequence

```ts
readonly invocationSequence: number;
```

Resume ordinal.

##### output

```ts
readonly output: Destination | null;
```

Granted object store, when the job has output.

##### payloadJson

```ts
readonly payloadJson: string;
```

Command payload JSON text.

##### payloadSchemaVersion

```ts
readonly payloadSchemaVersion: number;
```

Schema version of [JobController.payloadJson](#payloadjson).

##### signal

```ts
readonly signal: AbortSignal;
```

Aborts when the host cancels the invocation.

##### stepId

```ts
readonly stepId: string;
```

Step id within a multi-step command; empty when single-step.

##### type

```ts
readonly type: string;
```

Command type the handler dispatches on.

#### Accessors

##### result

###### Get Signature

```ts
get result(): JobOutcomeRecord | null;
```

Recorded terminal outcome.

###### Returns

[`JobOutcomeRecord`](#joboutcomerecord) \| `null`

The outcome, or `null` while the job is still running.

#### Methods

##### cancel()

```ts
cancel(): void;
```

Host-side cancellation observed (adapter-internal).

###### Returns

`void`

##### json()

```ts
json<T>(): T;
```

Decode [JobController.payloadJson](#payloadjson).

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-t-1"></a> `T` | [`JsonObject`](env.md#jsonobject) |

###### Returns

`T`

Parsed payload (`{}` when empty).

##### progress()

```ts
progress(percent, message?): Promise<void>;
```

Report `percent` in `0..=100` with an operator-facing `message`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `percent` | `number` | Completion percent. |
| `message?` | `string` | Operator-facing status. |

###### Returns

`Promise`\<`void`\>

Resolves when the host records progress.

##### retryLater()

```ts
retryLater(options?): void;
```

Give up this attempt and let the host retry at `retryAt` (or its default).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`JobRetryOptions`](#jobretryoptions) | Retry time and reason. |

###### Returns

`void`

##### suspend()

```ts
suspend(options?): void;
```

Release with a bounded checkpoint; the host resumes at `wakeAt`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`JobSuspendOptions`](#jobsuspendoptions) | Checkpoint and wake time. |

###### Returns

`void`

***

### MediaDownloadEntrypoint

`mediaDownload` entrypoint (`MediaDownloader`): downloads cover images for the host.
The host passes a `sink` [Destination](#destination); put the body for `urls[i]`
under the key `String(i)` and return one [DownloadResult](generated.md#downloadresult) per URL, in
request order. The host sniffs, decodes and re-encodes every body, so the
bytes stay untrusted. Export it as `export class MediaDownload extends MediaDownloadEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-5"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new MediaDownloadEntrypoint<Env>(ctx, env): MediaDownloadEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`MediaDownloadEntrypoint`](#mediadownloadentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### downloadMedia()

```ts
downloadMedia(_params, _sink): Promise<DownloadResult[]>;
```

Fetches each URL and streams its body into `sink` under its index.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MediaDownloadParams`](generated.md#mediadownloadparams) | URLs (absolute `https://`) and the per-body byte cap. |
| `_sink` | [`Destination`](#destination) | Host destination; accepts `put` for keys `0..urls.length`. |

###### Returns

`Promise`\<[`DownloadResult`](generated.md#downloadresult)[]\>

One entry per URL, in request order.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the fetcher can answer.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

***

### MetadataEntrypoint

`metadata` entrypoint (`MetadataProvider`): bibliographic lookups against a
public catalog. Records describe editions; the host decides identity.
Export it as `export class Metadata extends MetadataEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-6"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new MetadataEntrypoint<Env>(ctx, env): MetadataEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`MetadataEntrypoint`](#metadataentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### chapters()

```ts
chapters(_params): Promise<MetadataChapters>;
```

Chapter layout of one edition.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataChaptersParams`](generated.md#metadatachaptersparams) | Identifiers of the edition. |

###### Returns

`Promise`\<[`MetadataChapters`](generated.md#metadatachapters)\>

The layout, or `{ found: false }` when the provider has none.

##### editions()

```ts
editions(_params): Promise<MetadataEditions>;
```

For each identifier, the work it belongs to and that work's other
editions. The host uses it to place a print or ebook ISBN from a
bestseller list under a work and find the work's audio editions. Answer
a group only for identifiers you could place, echoing the identifier as
sent; list only editions in `params.mediaKinds` (any when empty).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataEditionsParams`](generated.md#metadataeditionsparams) | Up to `MAX_METADATA_EDITION_IDS` identifiers and the wanted carriers. |

###### Returns

`Promise`\<[`MetadataEditions`](generated.md#metadataeditions)\>

One group per placed identifier (`{ groups: [] }` when none).

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the provider can answer.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### lookup()

```ts
lookup(_params): Promise<MetadataRecord[]>;
```

Records for the editions the identifiers name.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataLookupParams`](generated.md#metadatalookupparams) | Identifiers, marketplace and result cap. |

###### Returns

`Promise`\<[`MetadataRecord`](generated.md#metadatarecord)[]\>

Records in relevance order (`[]` when nothing matched).

##### passages()

```ts
passages(_params): Promise<MetadataPassages>;
```

Free-licensed text about the work the identifiers name, such as an
encyclopedia article's plot summary. Find the work by its identifiers,
never by its title. Answer only in `params.languages` (any when empty),
as plain text, with the page's `https://` address, its revision id and
the text's SPDX licence. The host embeds the text into the work's
narrative vector and keeps the text with its address, revision and licence.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataPassagesParams`](generated.md#metadatapassagesparams) | One work's identifiers (up to `MAX_PASSAGE_IDS`) and the wanted languages. |

###### Returns

`Promise`\<[`MetadataPassages`](generated.md#metadatapassages)\>

Up to `MAX_PASSAGES` passages, best first (`{ passages: [] }` when none).

##### person()

```ts
person(_params): Promise<MetadataPerson>;
```

Biographies and pictures of one author or narrator. Find the person by
their own ids (`ids`, from the issuers you know) or by following
`workIdentifiers` to the author or narrator with this name; a name alone
answers only where one person is left it can be. Answer biographies only
in `params.languages` (any when empty), as plain text, and give each
entry the source name and licence its credit line needs.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataPersonParams`](generated.md#metadatapersonparams) | The person's name, roles, ids and works, and the wanted languages. |

###### Returns

`Promise`\<[`MetadataPerson`](generated.md#metadataperson)\>

Up to `MAX_PERSON_ENTRIES` biographies and pictures each, best
  first (`{ biographies: [], pictures: [] }` when the person is not known).

##### search()

```ts
search(_params): Promise<MetadataRecord[]>;
```

Records matching a title and, optionally, an author.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataSearchParams`](generated.md#metadatasearchparams) | Title, author, language, marketplace and result cap. |

###### Returns

`Promise`\<[`MetadataRecord`](generated.md#metadatarecord)[]\>

Records in relevance order (`[]` when nothing matched).

***

### MetadataFilesEntrypoint

`metadataFiles` entrypoint (`MetadataFiles`): reads and writes metadata
files (sidecars such as `metadata.json`, OPF, NFO or CUE) for the host. The
host reads every file, chooses every path and writes every result, so the
entrypoint only converts bytes. Each dialect is a
`[[metadata_files.dialects]]` row in `plugin.toml`; `params.dialect` names
the row. Export it as `export class MetadataFiles extends MetadataFilesEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-7"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new MetadataFilesEntrypoint<Env>(ctx, env): MetadataFilesEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`MetadataFilesEntrypoint`](#metadatafilesentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the dialects can answer.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### parse()

```ts
parse(_params): Promise<MetadataFileRecord>;
```

What one file says about its edition. List every field the file states
in `present`, including ones it states as empty; leave out fields it
does not mention. Throw `invalid_params` for a file the dialect cannot
read.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataFileParseParams`](generated.md#metadatafileparseparams) | Dialect id, file name and the whole file. |

###### Returns

`Promise`\<[`MetadataFileRecord`](generated.md#metadatafilerecord)\>

The parsed record.

##### render()

```ts
render(_params): Promise<string | Uint8Array<ArrayBufferLike>>;
```

The new file: `params.existing` with each field in `params.fields` set to
the record's value (removed when the value is empty), everything else
kept as it was. `existing` is empty when the host creates the file.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`MetadataFileRenderParams`](generated.md#metadatafilerenderparams) | Dialect id, values, fields to set and the current file. |

###### Returns

`Promise`\<`string` \| `Uint8Array`\<`ArrayBufferLike`\>\>

The new file's bytes; a string is written as UTF-8.

***

### NamedEntrypoint

Base for named entrypoints. Subclasses list their RPC surface on the static
`bookclerkMethods`; the adapter reaches them only through `bookclerkInvoke`,
which installs the granted bindings on `env` before dispatching.

#### Extends

- `WorkerEntrypoint`\<`Env`\>

#### Extended by

- [`StorefrontEntrypoint`](#storefrontentrypoint)
- [`StorageEntrypoint`](#storageentrypoint)
- [`RemoteLibraryEntrypoint`](#remotelibraryentrypoint)
- [`DatabaseAdapterEntrypoint`](#databaseadapterentrypoint)
- [`CliEntrypoint`](#clientrypoint)
- [`OidcEntrypoint`](#oidcentrypoint)
- [`MetadataEntrypoint`](#metadataentrypoint)
- [`MediaDownloadEntrypoint`](#mediadownloadentrypoint)
- [`MetadataFilesEntrypoint`](#metadatafilesentrypoint)
- [`AiEntrypoint`](#aientrypoint)
- [`ProvisioningEntrypoint`](#provisioningentrypoint)
- [`NotifierEntrypoint`](#notifierentrypoint)
- [`ObservabilityDestinationEntrypoint`](#observabilitydestinationentrypoint)
- [`IngressEntrypoint`](#ingressentrypoint)

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-8"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new NamedEntrypoint<Env>(ctx, env): NamedEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

###### Inherited from

`WorkerEntrypoint<Env>.constructor`

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

`WorkerEntrypoint.ctx`

##### env

```ts
readonly env: Env;
```

###### Inherited from

`WorkerEntrypoint.env`

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[] = [];
```

Methods the adapter may dispatch on this entrypoint.

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

***

### NotifierEntrypoint

`notifier` entrypoint (`Notifier`): delivers messages the host already
rendered to one outside service (a chat webhook, a mail relay, a paging
service). The host decides what to send and where; the entrypoint only
sends. `[notifier]` in `plugin.toml` declares the destination kinds,
formats and personal address fields. Export it as
`export class Notifier extends NotifierEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-9"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new NotifierEntrypoint<Env>(ctx, env): NotifierEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`NotifierEntrypoint`](#notifierentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### checkDeliverability()

```ts
checkDeliverability(_params): Promise<NotifyDeliverabilityReport>;
```

Runs the operator's deliverability check: sends `params.message` the
way real messages go, asks checker services how it scores and merges
their findings into advice, most urgent first. Only plugins that declare
`[notifier] deliverability_check = true` implement it; the default
throws `unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`NotifyDeliverabilityParams`](generated.md#notifydeliverabilityparams) | The host's rendered `test` notification. |

###### Returns

`Promise`\<[`NotifyDeliverabilityReport`](generated.md#notifydeliverabilityreport)\>

One entry per checker and the merged advice.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the service can be reached with the current settings.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### send()

```ts
send(_params): Promise<NotifySendResult>;
```

Delivers one message to one destination. Throw `rate_limited` (with
`details.retryAfterMs` when the service says when) or `unavailable` for
a failure worth retrying; any other error fails this destination. Never
log `params.message` when `sensitive` is set, nor `addressJson`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`NotifySendParams`](generated.md#notifysendparams) | The rendered message and its destination. |

###### Returns

`Promise`\<[`NotifySendResult`](env.md#notifysendresult)\>

The service's message id, when it gives one, and how far the
  message got: `accepted` (the default) when the service took it,
  `delivered` only when the recipient's own service is known to have it,
  `ambiguous` when it may have gone out but the answer was lost.

##### validateDestination()

```ts
validateDestination(params): Promise<NotifyValidated>;
```

Checks and normalises a personal address a patron entered. Throw
`invalid_params` for an address the service would refuse. The default
accepts the address as given.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`NotifyValidateParams`](generated.md#notifyvalidateparams) | The address document as entered. |

###### Returns

`Promise`\<[`NotifyValidated`](generated.md#notifyvalidated)\>

The address to save and an optional label that is never a secret.

***

### ObservabilityDestinationEntrypoint

`observabilityDestination` entrypoint (`ObservabilityDestination`): sends
the library's logs, traces and metrics to one observability platform. The
host taps its own telemetry after redaction, batches it per signal and
calls one handler per batch; each batch's `body` is one OTLP export
request in the `[observability] encoding` the manifest chose. The host
owns retries: return [observabilityOutcome](#observabilityoutcome)`.retry` (or throw
`unavailable` / `rate_limited`) for a failure worth retrying. Export it
as `export class ObservabilityDestination extends
ObservabilityDestinationEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-10"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new ObservabilityDestinationEntrypoint<Env>(ctx, env): ObservabilityDestinationEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`ObservabilityDestinationEntrypoint`](#observabilitydestinationentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### dataPoints()

```ts
dataPoints(_batch): Promise<ObservabilityOutcome>;
```

Keeps one batch of plugins' custom data points as written, for a local
store: the body is an OTLP `ExportLogsServiceRequest` in which every
log record is one point, an event named `OBSERVABILITY_DATA_POINT_EVENT`
with the dataset, `index1`, `blob1` onwards, `double1` onwards and
`_sample_interval` as attributes. Other destinations keep this default,
which answers `unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_batch` | [`ObservabilityBatch`](generated.md#observabilitybatch) | The points and their attempt. |

###### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the platform can be reached with the current settings.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### hotRows()

```ts
hotRows(_request): Promise<ObservabilityHotReply>;
```

Hands over the rows a local store holds in memory, for a query another
node's store runs (`{ kind: "rows", value }`), or writes them to the
store's files and answers `{ kind: "pagedOutFiles", value: { keys } }`
(or `{ kind: "pagedOut" }`, which names no file) when they do not fit
`request.maxBytes`. Other destinations keep this default, which
answers `unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`ObservabilityHotRequest`](generated.md#observabilityhotrequest) | The tables, the time range and the byte cap. |

###### Returns

`Promise`\<[`ObservabilityHotReply`](generated.md#observabilityhotreply)\>

The rows as one Parquet file per table, or the files they
  were written to.

##### logs()

```ts
logs(_batch): Promise<ObservabilityOutcome>;
```

Sends one batch of log records.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_batch` | [`ObservabilityBatch`](generated.md#observabilitybatch) | One OTLP `ExportLogsServiceRequest` and its attempt. |

###### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

##### metrics()

```ts
metrics(_batch): Promise<ObservabilityOutcome>;
```

Sends one batch of metric data points.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_batch` | [`ObservabilityBatch`](generated.md#observabilitybatch) | One OTLP `ExportMetricsServiceRequest` and its attempt. |

###### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

##### query()

```ts
query(_request): Promise<ObservabilityRows>;
```

Answers a read-only SQL query over what a local store keeps
(`[observability] store = true`). Other destinations keep this default,
which answers `unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`ObservabilityQuery`](generated.md#observabilityquery) | The SQL, the time range it reads (nanoseconds, as `bigint`) and the row cap, with what other nodes' stores handed over. |

###### Returns

`Promise`\<[`ObservabilityRows`](generated.md#observabilityrows)\>

The column names, the rows as a JSON array of arrays, whether
  rows were left out, and which of `pagedOutKeys` were not read.

##### tail()

```ts
tail(_batch): Promise<ObservabilityOutcome>;
```

Receives one batch of tail items, for a tail consumer (a destination
the library's `tail_consumers` names): the body is a JSON array in
which each item is one finished request, job, event delivery, pass or
plugin call with its logs and exceptions; read it with
`parseTailItems`. Other destinations keep this default, which answers
`unsupported`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_batch` | [`ObservabilityBatch`](generated.md#observabilitybatch) | The items and their attempt. |

###### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

##### traces()

```ts
traces(_batch): Promise<ObservabilityOutcome>;
```

Sends one batch of spans.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_batch` | [`ObservabilityBatch`](generated.md#observabilitybatch) | One OTLP `ExportTraceServiceRequest` and its attempt. |

###### Returns

`Promise`\<[`ObservabilityOutcome`](generated.md#observabilityoutcome)\>

What became of the batch.

***

### OidcEntrypoint

`oidc` entrypoint: relying-party client templates and credential
verification. Export it as `export class Oidc extends OidcEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-11"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new OidcEntrypoint<Env>(ctx, env): OidcEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`OidcEntrypoint`](#oidcentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### authenticateUser()

```ts
authenticateUser(_params): Promise<ExternalUser>;
```

Verifies remote credentials on behalf of the host.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`AuthenticateUserParams`](generated.md#authenticateuserparams) | Username / password pair. |

###### Returns

`Promise`\<[`ExternalUser`](generated.md#externaluser)\>

External user identity.

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### clients()

```ts
clients(): Promise<OidcClientTemplate[]>;
```

Plugin-provided OIDC authorization-server client templates. The host
materializes `oidc_clients` rows; plugins never mint tokens.

###### Returns

`Promise`\<[`OidcClientTemplate`](generated.md#oidcclienttemplate)[]\>

Templates (`[]` when unused).

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

***

### ProgressSink

Progress reports for a job invocation (never carries media).

#### Extends

- `RpcTarget`

#### Constructors

##### Constructor

```ts
new ProgressSink(): ProgressSink;
```

###### Returns

[`ProgressSink`](#progresssink)

###### Inherited from

`RpcTarget.constructor`

#### Methods

##### report()

```ts
report(_percent, _message): Promise<void>;
```

Reports `percent` in `0..=100` and an operator-facing `message`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_percent` | `number` | Completion percent. |
| `_message` | `string` | Operator-facing status. |

###### Returns

`Promise`\<`void`\>

Resolves when the host records progress.

***

### ProvisioningEntrypoint

`provisioning` entrypoint (`Provisioning`): guided setup at a cloud
provider. The host collects a short-lived grant from the operator (a pasted
API token), hands it to `provision`, and stores what it returns: settings
listed in `[provisioning] outputs` and credentials it seals. The grant is
dropped after the call, so return any lasting credential you create. On a
re-run `env.CONFIG` and `env.SECRETS` hold the earlier outputs: update or
rotate rather than create again. Export it as
`export class Provisioning extends ProvisioningEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-12"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new ProvisioningEntrypoint<Env>(ctx, env): ProvisioningEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`ProvisioningEntrypoint`](#provisioningentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[];
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### deprovision()

```ts
deprovision(request): Promise<void>;
```

Removes what `provision` created. Removing what is already gone is not
an error.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`DeprovisionRequest`](generated.md#deprovisionrequest) | The operator's grant, or kind `none` to use the stored secrets. |

###### Returns

`Promise`\<`void`\>

Resolves once the resources are gone.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### provision()

```ts
provision(request): Promise<Provisioned>;
```

Creates (or updates) what the instance needs.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`ProvisionRequest`](generated.md#provisionrequest) | The operator's grant and choices (`inputsJson`, a JSON object keyed by `[provisioning] inputs`). |

###### Returns

`Promise`\<[`Provisioned`](generated.md#provisioned)\>

Settings to store (`settingsJson`), credentials to seal and
  summary lines for the setup screen; see [provisioned](#provisioned).

***

### QueueBatch

One `queue(batch)` delivery (`QueueBatch` struct), Workers `MessageBatch`-shaped.

#### Constructors

##### Constructor

```ts
new QueueBatch(
   queue, 
   messages, 
   invocation?
): QueueBatch;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `queue` | `string` \| `undefined` |
| `messages` | \| readonly `Partial`\<[`QueueMessage`](generated.md#queuemessage)\>[] \| `undefined` |
| `invocation?` | [`Invocation`](generated.md#invocation) |

###### Returns

[`QueueBatch`](#queuebatch)

#### Properties

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of this delivery.

##### messages

```ts
readonly messages: readonly QueueMessage[];
```

Messages in delivery order.

##### queue

```ts
readonly queue: string;
```

Queue the messages were sent to.

#### Methods

##### ackAll()

```ts
ackAll(): void;
```

Ack every message.

###### Returns

`void`

##### retryAll()

```ts
retryAll(options?): void;
```

Retry every message.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`QueueRetryOptions`](#queueretryoptions) | Redelivery timing and reason. |

###### Returns

`void`

***

### QueueMessage

One delivered queue message (`QueueMessage` struct), Workers `Message`-shaped.

Exactly one outcome is recorded per message; the first of `ack` / `retry`
wins and later calls are ignored. Messages left untouched are acked when
`queue()` resolves and retried when it throws.

#### Constructors

##### Constructor

```ts
new QueueMessage(message): QueueMessage;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `message` | `Partial`\<[`QueueMessage`](generated.md#queuemessage)\> \| `undefined` |

###### Returns

[`QueueMessage`](#queuemessage)

#### Properties

##### attempts

```ts
readonly attempts: number;
```

Delivery counter, starting at 1.

##### body

```ts
readonly body: Uint8Array;
```

Encoded body bytes.

##### contentType

```ts
readonly contentType: string;
```

Body encoding: `json`, `text`, or `bytes`.

##### id

```ts
readonly id: string;
```

Outbox row id; stable across redeliveries.

##### raw

```ts
readonly raw: Partial<QueueMessage>;
```

Raw wire envelope.

##### source

```ts
readonly source: string;
```

Producer plugin id; empty when the host sent it.

##### timestamp

```ts
readonly timestamp: Date;
```

When the producer sent the message.

#### Accessors

##### result

###### Get Signature

```ts
get result(): QueueOutcome | null;
```

Recorded outcome.

###### Returns

[`QueueOutcome`](#queueoutcome) \| `null`

The outcome, or `null` while undecided.

#### Methods

##### ack()

```ts
ack(): void;
```

Mark handled; the host marks the message delivered.

###### Returns

`void`

##### json()

```ts
json<T>(): T;
```

Decode [QueueMessage.body](#body-1) as JSON.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-t-2"></a> `T` | `unknown` |

###### Returns

`T`

Parsed body (`null` for an empty body).

##### retry()

```ts
retry(options?): void;
```

Redeliver later: after `delaySeconds`, or — when omitted — after the
consumer's `retry_delay`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | [`QueueRetryOptions`](#queueretryoptions) | Redelivery timing and reason. |

###### Returns

`void`

##### text()

```ts
text(): string;
```

Decode [QueueMessage.body](#body-1) as UTF-8 text.

###### Returns

`string`

The body text.

***

### RemoteLibraryEntrypoint

`remoteLibrary` entrypoint: lifecycle, rescan, listening sync, and user
polling for a remote library server. Export it as
`export class RemoteLibrary extends RemoteLibraryEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-13"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new RemoteLibraryEntrypoint<Env>(ctx, env): RemoteLibraryEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`RemoteLibraryEntrypoint`](#remotelibraryentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[] = REMOTE_LIBRARY_METHODS;
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### ackEvents()

```ts
ackEvents(_params): Promise<void>;
```

Acknowledges users a [pollEvents](#pollevents) reply handed over: stop
returning them. The default does nothing, which suits a plugin that
treats every returned user as delivered.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`EventAckParams`](generated.md#eventackparams) | The acknowledged `externalUserId`s. |

###### Returns

`Promise`\<`void`\>

Resolves once recorded.

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### diagnose()

```ts
diagnose(): Promise<string[]>;
```

Operator-facing diagnostic lines.

###### Returns

`Promise`\<`string`[]\>

Probe lines.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the remote library session is usable.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### listeningSessions()

```ts
listeningSessions(_params): Promise<ListeningSessionsResult>;
```

One page of the listening sessions the remote library recorded: what is
new or changed since `params.cursor`, which the host stores and sends
back. A session sent again under its id replaces the stored one. Leave
this out when the remote library keeps no sessions.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ListeningSessionsParams`](generated.md#listeningsessionsparams) | The cursor of the last page the host stored; empty to begin. |

###### Returns

`Promise`\<[`ListeningSessionsResult`](generated.md#listeningsessionsresult)\>

The sessions, the cursor after them, and whether to ask again
  now.

##### pollEvents()

```ts
pollEvents(_params?): Promise<ExternalUser[]>;
```

External users observed and not yet acknowledged. When
`params.ackFollows` is true the host calls [ackEvents](#ackevents) with every
user it passes on: keep returning a user until then, so a lost reply
does not lose it. When it is false (a host that predates `ackEvents`),
a returned user counts as delivered.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params?` | [`EventPollParams`](generated.md#eventpollparams) | Whether the host acknowledges what it receives. |

###### Returns

`Promise`\<[`ExternalUser`](generated.md#externaluser)[]\>

Users the host has not acknowledged.

##### scanLibrary()

```ts
scanLibrary(_params): Promise<void>;
```

Re-syncs the remote library.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ScanLibraryParams`](generated.md#scanlibraryparams) | Scan scope. |

###### Returns

`Promise`\<`void`\>

Resolves when the scan has been accepted.

##### start()

```ts
start(): Promise<void>;
```

Starts long-running work for this invocation.

###### Returns

`Promise`\<`void`\>

Resolves when running.

##### stop()

```ts
stop(): Promise<void>;
```

Stops long-running work for this invocation.

###### Returns

`Promise`\<`void`\>

Resolves when stopped.

##### syncListening()

```ts
syncListening(): Promise<ListeningProgress[]>;
```

Push / pull listening progress; the host upserts the rows.

###### Returns

`Promise`\<[`ListeningProgress`](generated.md#listeningprogress)[]\>

Progress rows.

***

### Source

Byte source capability: `job.input`.

#### Extends

- `RpcTarget`

#### Constructors

##### Constructor

```ts
new Source(): Source;
```

###### Returns

[`Source`](#source-2)

###### Inherited from

`RpcTarget.constructor`

#### Methods

##### open()

```ts
open(_key): Promise<ReadResult>;
```

Opens `key` for streamed reading.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |

###### Returns

`Promise`\<[`ReadResult`](#readresult)\>

Metadata plus a transferred body stream.

***

### StorageEntrypoint

`storage` entrypoint (`Destination` interface): an object store the host
writes acquired media into. Export it as
`export class Storage extends StorageEntrypoint`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-14"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new StorageEntrypoint<Env>(ctx, env): StorageEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`StorageEntrypoint`](#storageentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[] = STORAGE_METHODS;
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### abortStage()

```ts
abortStage(_key, _commitToken): Promise<void>;
```

Abort a destination-side staged object.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_commitToken` | `string` | Staging token to discard. |

###### Returns

`Promise`\<`void`\>

Rejects with typed `unsupported` unless overridden.

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch: install granted bindings, then call `method`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### changes()

```ts
changes(_request): Promise<ChangesPage>;
```

Keys changed since a cursor (declare `storage.changes`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`ChangesRequest`](#changesrequest) | Cursor and page size. |

###### Returns

`Promise`\<[`ChangesPage`](#changespage)\>

One page of changes.

##### commit()

```ts
commit(_key, _commitToken): Promise<PutResult>;
```

Finalize a destination-side staged object.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_commitToken` | `string` | Idempotency / commit token. |

###### Returns

`Promise`\<[`PutResult`](#putresult)\>

Published object metadata.

##### copy()

```ts
copy(_from, _to): Promise<CopyResult>;
```

Server-side copy when the backend supports it.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_from` | `string` | Source key. |
| `_to` | `string` | Destination key. |

###### Returns

`Promise`\<[`CopyResult`](#copyresult)\>

Bytes copied.

##### delete()

```ts
delete(_key): Promise<void>;
```

Delete a key (no-op if missing).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |

###### Returns

`Promise`\<`void`\>

Resolves when the delete is complete.

##### deleteIfMatch()

```ts
deleteIfMatch(_key, _etag): Promise<void>;
```

Delete only the listed version of a key, enforced by the provider.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Source key. |
| `_etag` | `string` | Nonempty identity from the listing or probe. |

###### Returns

`Promise`\<`void`\>

Resolves after the identified object is gone.

##### deleteMany()

```ts
deleteMany(_keys): Promise<KeyOutcome[]>;
```

Remove up to `MAX_BATCH_KEYS` objects (declare `storage.deleteMany`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<[`KeyOutcome`](#keyoutcome)[]\>

One outcome per key, in order; a missing key succeeds.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### get()

```ts
get(_key, _options?): Promise<ReadResult>;
```

Streamed read. The body is a transferred stream, not a scalar.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_options?` | [`ReadOptions`](#readoptions) | Optional byte range. |

###### Returns

`Promise`\<[`ReadResult`](#readresult)\>

Metadata plus a transferred body stream.

##### head()

```ts
head(_key): Promise<ObjectMetadata | null>;
```

Metadata without a body; `null` when the key is missing.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |

###### Returns

`Promise`\<[`ObjectMetadata`](#objectmetadata) \| `null`\>

Metadata or `null` when the key is missing.

##### headMany()

```ts
headMany(_keys): Promise<(ObjectMetadata | null)[]>;
```

Probe up to `MAX_BATCH_KEYS` objects (declare `storage.headMany`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Object keys. |

###### Returns

`Promise`\<([`ObjectMetadata`](#objectmetadata) \| `null`)[]\>

One entry per key, in order; `null` when missing.

##### list()

```ts
list(_options): Promise<ListPage>;
```

One page of keys under `options.prefix`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_options` | [`ListOptions`](#listoptions) | Prefix, cursor, and limit. |

###### Returns

`Promise`\<[`ListPage`](#listpage)\>

One page of object keys.

##### move()

```ts
move(
   _from, 
   _to, 
   _options
): Promise<MoveResult>;
```

Move one object (declare `storage.move`). Repeating a finished move
resolves with `alreadyMoved`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_from` | `string` | Source key. |
| `_to` | `string` | Target key. |
| `_options` | [`MoveOptions`](#moveoptions) | Overwrite and source preconditions. |

###### Returns

`Promise`\<[`MoveResult`](#moveresult)\>

How the move was done.

##### moveMany()

```ts
moveMany(_request): Promise<MoveManyPage>;
```

Move a set of objects or a whole prefix, one page per call (declare
`storage.moveMany`). Safe to repeat.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request` | [`MoveManyRequest`](#movemanyrequest) | Pairs or prefix, cursor, and options. |

###### Returns

`Promise`\<[`MoveManyPage`](#movemanypage)\>

Per-key outcomes and the continuation.

##### put()

```ts
put(
   _key, 
   _body, 
   _options?
): Promise<PutResult>;
```

Streamed write. `body` ownership is transferred to the destination.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_key` | `string` | Object key. |
| `_body` | `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\> | Byte stream. |
| `_options?` | [`WriteOptions`](#writeoptions) | Optional content type / length. |

###### Returns

`Promise`\<[`PutResult`](#putresult)\>

Bytes written and optional etag / sha256.

##### translateKeys()

```ts
translateKeys(_keys): Promise<string[]>;
```

Translate up to `MAX_BATCH_KEYS` host keys into the keys this
destination stores them under (declare `storage.translateKeys`). A host
key is `/`-joined segments, none empty, `.`, `..` or holding `` or a
control character; return a relative key with the same properties. The
same host key must always translate to the same key. Without the
feature the host stores each host key as written.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_keys` | `string`[] | Host keys. |

###### Returns

`Promise`\<`string`[]\>

One translated key per host key, in order.

***

### StorefrontEntrypoint

`storefront` entrypoint (`ContentSource` interface). Export it as
`export class Storefront extends StorefrontEntrypoint`. Every method takes
and returns the typed ABI structs generated from `schema/plugin.capnp`.

#### Extends

- [`NamedEntrypoint`](#namedentrypoint)\<`Env`\>

#### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| <a id="type-parameter-env-15"></a> `Env` *extends* [`BookclerkEnv`](env.md#bookclerkenv) | [`BookclerkEnv`](env.md#bookclerkenv) |

#### Constructors

##### Constructor

```ts
new StorefrontEntrypoint<Env>(ctx, env): StorefrontEntrypoint<Env>;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | `ExecutionContext` |
| `env` | `Env` |

###### Returns

[`StorefrontEntrypoint`](#storefrontentrypoint)\<`Env`\>

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`constructor`](#constructor-13)

#### Properties

##### ctx

```ts
readonly ctx: ExecutionContext;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`ctx`](#ctx-8)

##### env

```ts
readonly env: Env;
```

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`env`](#env-8)

##### invocation

```ts
invocation: Invocation;
```

Invocation identity of the current call (set by `bookclerkInvoke`).

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`invocation`](#invocation-9)

##### bookclerkMethods

```ts
static bookclerkMethods: readonly string[] = STOREFRONT_METHODS;
```

Methods the adapter may dispatch on this entrypoint.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkMethods`](#bookclerkmethods-7)

#### Methods

##### bookclerkInvoke()

```ts
bookclerkInvoke(
   context, 
   method, 
   ...args
): Promise<unknown>;
```

**`Internal`**

Adapter dispatch with the streamed fetch hand-off: a `fetchTitle` reply's
bodies stay in this isolate behind markers, and `openFetchStream` opens
one when the host reads that file; `releaseFetchStreams` drops the ones
the host let go of unopened; `fetchStreamFailure` answers what a body
failed with after sending bytes.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) | Granted bindings for this invocation. |
| `method` | `string` | Method name from the static allowlist, `openFetchStream`, `releaseFetchStreams` or `fetchStreamFailure`. |
| ...`args` | `unknown`[] | Method arguments. |

###### Returns

`Promise`\<`unknown`\>

Method result.

###### Overrides

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkInvoke`](#bookclerkinvoke-7)

##### bookclerkSettle()

```ts
bookclerkSettle(method, args): Promise<GrantedReply>;
```

**`Internal`**

Adapter entry for [NamedEntrypoint.bookclerkInvoke](#bookclerkinvoke-7): runs it and
settles its outcome, so a typed failure keeps its code and `details`
across the Workers RPC hop whatever the plugin's compatibility date.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | `bookclerkInvoke`. |
| `args` | `unknown`[] | Its arguments (granted context, method name, arguments). |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`; never throws.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`bookclerkSettle`](#bookclerksettle-8)

##### catalogDetail()

```ts
catalogDetail(_params): Promise<CatalogHit | null>;
```

Full catalog record for one product; `null` when unknown.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`CatalogDetailParams`](generated.md#catalogdetailparams) | Product identifiers. |

###### Returns

`Promise`\<[`CatalogHit`](generated.md#cataloghit) \| `null`\>

Catalog hit or `null`.

##### diagnose()

```ts
diagnose(): Promise<string[]>;
```

Operator-facing diagnostic lines.

###### Returns

`Promise`\<`string`[]\>

Probe lines.

##### expandCandidates()

```ts
expandCandidates(_params): Promise<CatalogHit[]>;
```

Related-title expansion from a seed title.

A store that declares `catalog.relatedListing` answers a seed naming
only one of its own product ids (no title, people or series) with that
product's related list and nothing else; the host's catalog fill sends
such seeds for the books the library holds or wishes for.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ExpandCandidatesParams`](generated.md#expandcandidatesparams) | Seed title plus limits. |

###### Returns

`Promise`\<[`CatalogHit`](generated.md#cataloghit)[]\>

Candidate hits.

##### fetch()

```ts
fetch(_request?): Promise<Response>;
```

Rejects HTTP fetch — workerd guests are Workers-RPC only.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_request?` | `Request` | Incoming HTTP request when the entrypoint is fetch-facing. |

###### Returns

`Promise`\<`Response`\>

Always a 404 empty response.

###### Inherited from

[`NamedEntrypoint`](#namedentrypoint).[`fetch`](#fetch-8)

##### fetchTitle()

```ts
fetchTitle(_params): Promise<StreamedFetch>;
```

Fetches one title and returns its plain (DRM-free) files with streamed
bodies, the way a Worker returns a `Response`. The host drains each body
into its own cache, one file at a time, in list order; a body given as a
function is called only when the host reads that file. On a retry,
`params.resume` says how much of each file the host already holds (see
`resumableBody`).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`FetchTitleParams`](generated.md#fetchtitleparams) | Title identifiers, credentials, fetch options, resume offsets. |

###### Returns

`Promise`\<[`StreamedFetch`](README.md#streamedfetch)\>

The files plus chapters and other metadata.

##### health()

```ts
health(): Promise<HealthOk>;
```

Reports whether the storefront session is usable.

###### Returns

`Promise`\<[`HealthOk`](generated.md#healthok)\>

Health flag plus detail.

##### listAccounts()

```ts
listAccounts(): Promise<SourceAccount[]>;
```

Accounts the guest knows about.

###### Returns

`Promise`\<[`SourceAccount`](generated.md#sourceaccount)[]\>

Account list.

##### listContributor()

```ts
listContributor(_params): Promise<EntityListing>;
```

One page of the books of a contributor, by the store's own id for them
(the `storeContributorId` its credits carry), with the store's
biography and photo. The host asks only a store that declares
`catalog.contributorListing` in `describe()`; the default rejects as
unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ListContributorParams`](generated.md#listcontributorparams) | Store contributor id, name and role hints, region, page and page size. |

###### Returns

`Promise`\<[`EntityListing`](generated.md#entitylisting)\>

The page's books, the person's profile and the next page.

##### listDeals()

```ts
listDeals(_params): Promise<CatalogHit[]>;
```

Current storefront deals.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ListDealsParams`](generated.md#listdealsparams) | Optional filters. |

###### Returns

`Promise`\<[`CatalogHit`](generated.md#cataloghit)[]\>

Deal hits.

##### listFeeds()

```ts
listFeeds(): Promise<FeedList>;
```

The feeds this install offers, given its settings: ranked lists of books
(bestsellers, deals, editors' picks) the host shows as Discover shelves.
The host asks only a store that declares `catalog.feeds` in `describe()`;
the default rejects as unsupported.

###### Returns

`Promise`\<[`FeedList`](generated.md#feedlist)\>

The feeds, in the order the store suggests showing them.

##### listSeries()

```ts
listSeries(_params): Promise<EntityListing>;
```

One page of the books of a series, by the store's own series id (the
`storeSeriesId` its series entries carry), with the store's text for
the series. The host asks only a store that declares
`catalog.seriesListing` in `describe()`; the default rejects as
unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ListSeriesParams`](generated.md#listseriesparams) | Store series id, name hint, region, page and page size. |

###### Returns

`Promise`\<[`EntityListing`](generated.md#entitylisting)\>

The page's books in series order, the series' profile and the next page.

##### listWantedTitles()

```ts
listWantedTitles(_params): Promise<WantedTitles>;
```

One page of the titles the account holder wants to read, for a store
whose `describe()` declares `catalog.wantedTitles`. The host keeps
the list and that patron's wishlist the same. All pages
together are the whole list: a title missing from every page reads as
no longer wanted, so throw rather than leave out titles that could not
be read. The default rejects as unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ListWantedTitlesParams`](generated.md#listwantedtitlesparams) | Account, credentials and the page's cursor. |

###### Returns

`Promise`\<[`WantedTitles`](generated.md#wantedtitles-1)\>

The page's titles with their identifiers, and the next cursor.

##### login()

```ts
login(_params): Promise<LoginResult>;
```

Password or one-shot OAuth login. The host seals
`LoginResult.credentials` into `encrypted_secrets`.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`LoginParams`](generated.md#loginparams) | Login parameters. |

###### Returns

`Promise`\<[`LoginResult`](generated.md#loginresult)\>

Account identity plus opaque credentials.

##### loginComplete()

```ts
loginComplete(_params): Promise<LoginResult>;
```

Finishes a login started by [StorefrontEntrypoint.loginStart](#loginstart).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`LoginCompleteParams`](generated.md#logincompleteparams) | Continuation plus user input. |

###### Returns

`Promise`\<[`LoginResult`](generated.md#loginresult)\>

Account identity plus opaque credentials.

##### loginRequest()

```ts
loginRequest(_params): Promise<SignInResponse>;
```

Answers one browser request of a sign-in started by
[StorefrontEntrypoint.loginStart](#loginstart), like a Workers `fetch` handler.
The host serves `params.signIn.path` (from `loginStart`'s
[LoginParams](generated.md#loginparams)) on the library's own origin and hands every request
under it here; answer with the page, a redirect under that path or to
the provider's `https://` page, or the "you can close this tab" page
with `finished` set, which the host replaces with its own.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`SignInRequest`](generated.md#signinrequest) | Session id plus the browser request. |

###### Returns

`Promise`\<[`SignInResponse`](generated.md#signinresponse)\>

The answer the host serves (it keeps only `content-type` and
  `location` and adds its own sandbox headers).

##### loginStart()

```ts
loginStart(_params): Promise<LoginStartResult>;
```

Begins an interactive OAuth login.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`LoginParams`](generated.md#loginparams) | Login parameters. |

###### Returns

`Promise`\<[`LoginStartResult`](generated.md#loginstartresult)\>

Continuation for [StorefrontEntrypoint.loginComplete](#logincomplete).

##### purchaseHint()

```ts
purchaseHint(_params): Promise<
  | PurchaseHint
  | PurchaseHintAnswer
| null>;
```

Purchase link / price hint; `null` when the title is unknown.

`params.lookup` says how the host names the title: `"isbn"` or
`"asin"` (sent only when `describe().catalog` declares `priceByIsbn` /
`priceByAsin`) want that exact edition or `null`, never a title match;
`"product"` names the store's own product; `"title"` asks for a search
by title and authors, answered best with a [PurchaseHintAnswer](#purchasehintanswer)
listing every priced result; `"unspecified"` (older hosts) leaves the
choice to the store.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`PurchaseHintParams`](generated.md#purchasehintparams) | Title identifiers and how to look the title up. |

###### Returns

`Promise`\<
  \| [`PurchaseHint`](generated.md#purchasehint-1)
  \| [`PurchaseHintAnswer`](#purchasehintanswer)
  \| `null`\>

Hint, an answer with title-search records, or `null`.

##### purchaseHints()

```ts
purchaseHints(params): Promise<(
  | PurchaseHint
  | PurchaseHintAnswer
| null)[]>;
```

Purchase links / price hints for several titles in one call, one
answer per query in order. The default asks [purchaseHint](#purchasehint) for
each query, [PURCHASE\_HINTS\_CONCURRENCY](#purchase_hints_concurrency) at a time, those with a
product id first, and stops starting lookups after
[PURCHASE\_HINTS\_BUDGET\_MS](#purchase_hints_budget_ms), answering the rest as `incomplete`; a
store whose catalog prices many products per request overrides this to
make one request, and marks what it did not finish the same way (`null`
says the store does not sell the title). Reject with a
`rate_limited` [PluginError](README.md#pluginerror) (its `details.retryAfterMs` says how
long) when the store asks to slow down, so the host leaves it alone.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | [`PurchaseHintsParams`](generated.md#purchasehintsparams) | The titles to price, in order. |

###### Returns

`Promise`\<(
  \| [`PurchaseHint`](generated.md#purchasehint-1)
  \| [`PurchaseHintAnswer`](#purchasehintanswer)
  \| `null`)[]\>

One hint, answer with records, or `null` per query.

##### qualityOffers()

```ts
qualityOffers(_params): Promise<QualityOffersResult>;
```

The audio quality one account would download for each title today, one
answer per title id in order (`found: false` when the store cannot
say). It must not license or download anything. The host asks only a
store that declares `catalog.qualityOffers` in `describe()`; the
default rejects as unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`QualityOffersParams`](generated.md#qualityoffersparams) | Account, its credentials, settings and title ids. |

###### Returns

`Promise`\<[`QualityOffersResult`](generated.md#qualityoffersresult)\>

One answer per title, plus any refreshed credentials.

##### readFeed()

```ts
readFeed(_params): Promise<FeedPage>;
```

One page of one feed `listFeeds` named, in list order. The host
resolves an audio entry by its identifiers first and, when none
matches, by a unique title and credited-author match; a print or
ebook entry would be matched to other formats by identifiers only (not
done yet, so such entries make no shelf today). The host asks only a
store that declares `catalog.feeds` in `describe()`; the default
rejects as unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ReadFeedParams`](generated.md#readfeedparams) | Feed id, region, cursor and page size. |

###### Returns

`Promise`\<[`FeedPage`](generated.md#feedpage)\>

The list date, the page's entries and the next cursor.

##### readPersonalState()

```ts
readPersonalState(_params): Promise<ReadPersonalStateResult>;
```

The account holder's own state on the store for the asked titles:
listening position with the runtime it applies to, finished flag,
ratings on the store's `catalog.ratingScale` (the three whole-star
ratings, or `ratingSteps`; 0 unrated), review, reading status and
start and finish days, each with the time it last changed. Answer only
the fields in `params.fields` that `describe()` declares in
`catalog.personalReads`, and only product ids from `params.productIds`
(all titles changed since `syncToken` when it is empty). A store whose
`catalog.personalMatch` is `"identifiers"` finds each of `params.titles`
by its identifiers or `storeRef` and answers with the title's
`productId` and its own `storeRef`. An entry without a position says
the store has none and may get Bookclerk's, so leave a title that could
not be looked up out. The host merges the answer with
Bookclerk's state; the default rejects as unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ReadPersonalStateParams`](generated.md#readpersonalstateparams) | Account, credentials, product ids, sync token, cursor and fields. |

###### Returns

`Promise`\<[`ReadPersonalStateResult`](generated.md#readpersonalstateresult)\>

The entries, the next cursor and a new sync token.

##### refreshCredentials()

```ts
refreshCredentials(_params): Promise<RefreshCredentialsResult>;
```

Refresh one account's sign-in now when its access token expires within
`refreshWithinMs`, and say until when it is good. The install that keeps
a single-keeper account calls this ahead of expiry so the libraries it
shares the account with get the new sign-in before the old one lapses.
It must not license or download anything. The default rejects as
unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`RefreshCredentialsParams`](generated.md#refreshcredentialsparams) | Account, its credentials, settings and the refresh window. |

###### Returns

`Promise`\<[`RefreshCredentialsResult`](generated.md#refreshcredentialsresult)\>

The refreshed credentials (empty when nothing changed) and their expiry.

##### revokeAccount()

```ts
revokeAccount(_params): Promise<void>;
```

Undo store-side state for one account before the host deletes its
credentials, such as deregistering the device registered at login.
Best effort: the host revokes the account whatever this returns. The
default does nothing.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`RevokeAccountParams`](generated.md#revokeaccountparams) | Account id and its stored credentials. |

###### Returns

`Promise`\<`void`\>

Resolves when the store sign-out finished.

##### scan()

```ts
scan(_params): Promise<ScanPage>;
```

One page of one account's library scan.

The host calls this repeatedly, passing back `nextCursor` as
`params.cursor` until a page returns an empty `nextCursor`, which ends
the pass. An empty `params.syncToken` asks for a full pass; a non-empty
one asks only for changes since that token (list gone titles in
`removed`). Set `complete` only on the last page of a full pass that
listed the whole library. Only the last page's `syncToken` is stored. Reject a stale cursor or token with `invalid_cursor` and the
host restarts as a full pass.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`ScanParams`](generated.md#scanparams) | The account, its credential, the cursor and the sync token. |

###### Returns

`Promise`\<[`ScanPage`](generated.md#scanpage)\>

At most `MAX_SCAN_PAGE_BOOKS` books plus the paging fields.

##### searchCatalog()

```ts
searchCatalog(_params): Promise<CatalogHit[]>;
```

Free-text storefront catalog search.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`SearchCatalogParams`](generated.md#searchcatalogparams) | Query parameters. |

###### Returns

`Promise`\<[`CatalogHit`](generated.md#cataloghit)[]\>

Catalog hits.

##### writePersonalState()

```ts
writePersonalState(_params): Promise<WritePersonalStateResult>;
```

Saves the account holder's own state on the store: for each change,
only the fields its `fields` names (a subset of what `describe()`
declares in `catalog.personalWrites`). Answer one outcome per product
id: `applied`, `refused` (the store does not allow it, such as clearing
a rating; the host keeps the patron's value and does not send it again
until it changes) or `failed` (retried later). When the store asks to
slow down or refuses the sign-in part-way, answer the outcomes so far
with `stopCode` (`rate_limited` or `unauthorized`) and the store's wait
in `stopRetryAfterMs`: the host waits and sends the rest again. With no
outcome yet, reject with that error instead. The host posts a review
only when the patron asked for it. The default rejects as unsupported.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_params` | [`WritePersonalStateParams`](generated.md#writepersonalstateparams) | Account, credentials and the changes. |

###### Returns

`Promise`\<[`WritePersonalStateResult`](generated.md#writepersonalstateresult)\>

One outcome per change tried, and why the store stopped when it
  did part-way.

## Interfaces

### AdapterEnv

Trusted adapter env. Authors never see this type on their class.

#### Properties

##### BRIDGE\_TOKEN?

```ts
BRIDGE_TOKEN?: string;
```

Isolate-to-host bridge bearer.

##### GRANTED?

```ts
GRANTED?: GrantedFetcher;
```

Per-invocation grant reverse channel.

##### PLUGIN?

```ts
PLUGIN?: AuthorStub;
```

Author default entrypoint.

##### PLUGIN\_CLI?

```ts
PLUGIN_CLI?: NamedStub;
```

##### PLUGIN\_DATABASE\_ADAPTER?

```ts
PLUGIN_DATABASE_ADAPTER?: NamedStub;
```

##### PLUGIN\_DESCRIBE?

```ts
PLUGIN_DESCRIBE?: string | PluginDescribe;
```

Manifest `PluginDescribe` projection (JSON binding).

##### PLUGIN\_OIDC?

```ts
PLUGIN_OIDC?: NamedStub;
```

##### PLUGIN\_REMOTE\_LIBRARY?

```ts
PLUGIN_REMOTE_LIBRARY?: NamedStub;
```

##### PLUGIN\_STORAGE?

```ts
PLUGIN_STORAGE?: NamedStub;
```

##### PLUGIN\_STOREFRONT?

```ts
PLUGIN_STOREFRONT?: NamedStub;
```

Named author entrypoints (`PLUGIN_STOREFRONT`, `PLUGIN_STORAGE`, …).

***

### AiRunResult

Return value of [AiEntrypoint.run](#run). The host fills in the model's name.

#### Properties

##### output

```ts
output: AiRunOutput;
```

The output of the one task the model performs.

***

### BridgeContext

Context as the launcher sends it on the bridge: [GrantedContext](#grantedcontext)
plus the grant tokens the adapter exchanges for the author's `EVENTS` and
`env.<BINDING>` stubs. Authors never receive this shape.

#### Extends

- `Omit`\<[`GrantedContext`](#grantedcontext), 
  \| `"databases"`
  \| `"queues"`
  \| `"kv"`
  \| `"buckets"`
  \| `"metricsDatasets"`
  \| `"sockets"`
  \| `"origin"`\>

#### Properties

##### ai?

```ts
ai?: SettledTransport;
```

`AI` binding, when `[ai].calls` is declared and granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`ai`](#ai-1)

##### aiToken?

```ts
aiToken?: string;
```

Granted-channel bearer for `env.AI.run`; stripped before dispatch.

##### bindings?

```ts
bindings?: SettledTransport;
```

`ACTIVITY`, `PATRONS`, `LIBRARY` and `DISCOVER`, when a scope of any is approved.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`bindings`](#bindings-1)

##### bindingsToken?

```ts
bindingsToken?: string;
```

Granted-channel bearer for `env.ACTIVITY`, `env.PATRONS`, `env.LIBRARY`
and `env.DISCOVER`; stripped before dispatch.

##### buckets?

```ts
buckets?: Record<string, string>;
```

`[[buckets]]` binding → bucket-only bearer for `/bucket/*`.

##### config?

```ts
config?: ExtensibleConfig;
```

Operator settings for this plugin as `application/json`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`config`](#config-1)

##### databases?

```ts
databases?: Record<string, string>;
```

Named `[[databases]]` binding → database-only bearer for `/db/execute`.

##### events?

```ts
events?: SettledTransport;
```

`EVENTS` publisher, when `[[events.producers]]` is granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`events`](#events-1)

##### eventsToken?

```ts
eventsToken?: string;
```

Granted-channel bearer for `env.EVENTS.publish`; stripped before dispatch.

##### hostEnv?

```ts
hostEnv?: Record<string, string>;
```

Approved host variables by short name, handed over as `env.HOST_ENV`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`hostEnv`](#hostenv-1)

##### hostFiles?

```ts
hostFiles?: Record<string, string>;
```

Approved host file contents by manifest path, handed over as `env.HOST_FILES`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`hostFiles`](#hostfiles-1)

##### invocation?

```ts
invocation?: Partial<Invocation>;
```

Invocation identity (`Invocation` struct).

###### Inherited from

[`GrantedContext`](#grantedcontext).[`invocation`](#invocation-19)

##### kv?

```ts
kv?: Record<string, string>;
```

`[[kv_namespaces]]` binding → kv-only bearer for `/kv/*`.

##### metricsDatasets?

```ts
metricsDatasets?: Record<string, string>;
```

`[[metrics.datasets]]` binding → dataset-only bearer for `/metrics/write`.

##### network?

```ts
network?: NetworkGrant;
```

The network grant in effect, handed to the author as `env.NETWORK`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`network`](#network-1)

##### notify?

```ts
notify?: SettledTransport;
```

`NOTIFY` binding, when `[[notifications.types]]` is declared.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`notify`](#notify-1)

##### notifyToken?

```ts
notifyToken?: string;
```

Granted-channel bearer for `env.NOTIFY`; stripped before dispatch.

##### originToken?

```ts
originToken?: string;
```

Origin-only bearer for `/origin/fetch`; stripped before dispatch.

##### queues?

```ts
queues?: Record<string, string>;
```

`[[queues.producers]]` binding → queue-only bearer for `/queues/send`.

##### scopes?

```ts
scopes?: string[];
```

Approved consent scopes, behind `env.EVENTS.granted(scope)`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`scopes`](#scopes-1)

##### secrets?

```ts
secrets?: ExtensibleConfig;
```

Granted secret values as `application/json`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`secrets`](#secrets-1)

##### sockets?

```ts
sockets?: Record<string, string>;
```

`[sockets]` binding → sockets-only bearer for `/sockets/*`.

##### storage?

```ts
storage?: Destination;
```

`WORK_FS` object store, when granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`storage`](#storage-1)

##### webhooks?

```ts
webhooks?: WebhooksTransport;
```

The `WEBHOOKS` grant, when `[[webhooks]]` is declared.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`webhooks`](#webhooks-1)

##### webhooksToken?

```ts
webhooksToken?: string;
```

Webhooks-only bearer for `/webhooks/*`; stripped before dispatch.

***

### ByteRange

Optional byte range for a streamed read.

#### Properties

##### length?

```ts
length?: number;
```

##### offset

```ts
offset: number;
```

***

### CancelWatchLike

Host cancellation watch delivered to a job controller (adapter-internal).

#### Methods

##### wait()

```ts
wait(): Promise<void>;
```

Resolves once the host cancels the invocation.

###### Returns

`Promise`\<`void`\>

***

### ChangesPage

One page of [StorageEntrypoint.changes](#changes-1).

#### Properties

##### changes

```ts
changes: ObjectChange[];
```

##### complete

```ts
complete: boolean;
```

False when the feed may have missed changes (overflow, expired
retention); the host then backs it with a full listing.

##### cursor

```ts
cursor: string;
```

Cursor for the next call; never empty.

##### feedOff?

```ts
feedOff?: boolean;
```

True when the destination has no feed or its feed is off: the page
carries no changes and the host lists on its regular schedule instead
of at once.

##### more?

```ts
more?: boolean;
```

True when more changes are ready now.

***

### ChangesRequest

Argument of [StorageEntrypoint.changes](#changes-1).

#### Properties

##### cursor?

```ts
cursor?: string;
```

The previous page's `cursor`; absent asks for the current position.

##### limit?

```ts
limit?: number;
```

Requested changes per page (at most `MAX_CHANGES_PAGE`).

***

### CopyResult

Result of a server-side copy.

#### Properties

##### bytesCopied

```ts
bytesCopied: number;
```

***

### DeliveredCheckpoint

A prior checkpoint delivered on resume.

#### Properties

##### json

```ts
json: string;
```

Checkpoint JSON text as recorded by the earlier `suspend()`.

##### schemaVersion

```ts
schemaVersion: number;
```

Schema version the author attached to the checkpoint.

***

### EventSuspendOptions

Options for [EventMessage.suspend](#suspend).

#### Properties

##### checkpoint?

```ts
checkpoint?: Checkpoint;
```

Bounded checkpoint replayed on resume (at most `maxCheckpointBytes`).

##### checkpointSchemaVersion?

```ts
checkpointSchemaVersion?: number;
```

Schema version of `checkpoint` (default `1`).

##### wakeAt?

```ts
wakeAt?: Instant;
```

Earliest resume instant.

##### wakeOnEventType?

```ts
wakeOnEventType?: string;
```

Also wake when an event of this type arrives.

##### wakeOnFilter?

```ts
wakeOnFilter?: string | JsonObject;
```

Host-owned payload filter for wake events (object or JSON text).

***

### GrantedContext

Granted `Bindings` for one invocation as the bridge routes carry them:
the `context` body field / `x-bookclerk-context` header decoded from
`PluginWorker.open(invocation, bindings)`. The adapter merges it onto the
author's `env` before dispatching; authors never receive it directly.

#### Extended by

- [`JobRunnerContext`](#jobrunnercontext)

#### Properties

##### ai?

```ts
ai?: SettledTransport;
```

`AI` binding, when `[ai].calls` is declared and granted.

##### bindings?

```ts
bindings?: SettledTransport;
```

`ACTIVITY`, `PATRONS`, `LIBRARY` and `DISCOVER`, when a scope of any is approved.

##### buckets?

```ts
buckets?: NamedBucket[];
```

`[[buckets]]` bindings, when the operator mapped them to a folder.

##### config?

```ts
config?: ExtensibleConfig;
```

Operator settings for this plugin as `application/json`.

##### databases?

```ts
databases?: NamedDatabase[];
```

Named `[[databases]]` bindings.

##### events?

```ts
events?: SettledTransport;
```

`EVENTS` publisher, when `[[events.producers]]` is granted.

##### hostEnv?

```ts
hostEnv?: Record<string, string>;
```

Approved host variables by short name, handed over as `env.HOST_ENV`.

##### hostFiles?

```ts
hostFiles?: Record<string, string>;
```

Approved host file contents by manifest path, handed over as `env.HOST_FILES`.

##### invocation?

```ts
invocation?: Partial<Invocation>;
```

Invocation identity (`Invocation` struct).

##### kv?

```ts
kv?: NamedKv[];
```

`[[kv_namespaces]]` bindings, when granted.

##### metricsDatasets?

```ts
metricsDatasets?: NamedMetricsDataset[];
```

`[[metrics.datasets]]` bindings, when the operator approved them.

##### network?

```ts
network?: NetworkGrant;
```

The network grant in effect, handed to the author as `env.NETWORK`.

##### notify?

```ts
notify?: SettledTransport;
```

`NOTIFY` binding, when `[[notifications.types]]` is declared.

##### origin?

```ts
origin?: OriginTransport;
```

`ORIGIN`, the library a relay `ingress` plugin serves, when this
instance is the active ingress.

##### queues?

```ts
queues?: NamedQueue[];
```

`[[queues.producers]]` bindings, when granted.

##### scopes?

```ts
scopes?: string[];
```

Approved consent scopes, behind `env.EVENTS.granted(scope)`.

##### secrets?

```ts
secrets?: ExtensibleConfig;
```

Granted secret values as `application/json`.

##### sockets?

```ts
sockets?: NamedSockets[];
```

The `[sockets]` binding, when granted (at most one entry).

##### storage?

```ts
storage?: Destination;
```

`WORK_FS` object store, when granted.

##### webhooks?

```ts
webhooks?: WebhooksTransport;
```

The `WEBHOOKS` grant, when `[[webhooks]]` is declared.

***

### GrantedDatabaseTransport

Granted-channel SQL transport the adapter hands to the author isolate for
one named `[[databases]]` binding. The author-side SDK wraps it as the
D1-shaped [DatabaseBinding](db-execute.md#databasebinding) on `env.<BINDING>`; Python authors call
[GrantedDatabaseTransport.executeBytes](#executebytes) with Cap'n bytes instead.

The `*Bytes` methods report every failure inside the reply (the
`ExecuteResultReply` or `DbCapabilitiesReply` `err` arm, or one `err`
stream frame) rather than by throwing, so the error keeps its code and
`details` across the Workers RPC boundary between the two isolates; both
author SDKs read through them.

#### Extends

- [`AtomicTransport`](db-execute.md#atomictransport)

#### Methods

##### execute()

```ts
execute(request): Promise<ExecuteReply>;
```

Runs one typed atomic batch.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`ExecuteRequest`](db-execute.md#executerequest) | Structured Cap'n `ExecuteRequest`. |

###### Returns

`Promise`\<[`ExecuteReply`](db-execute.md#executereply)\>

Structured `ExecuteReply`.

###### Inherited from

[`AtomicTransport`](db-execute.md#atomictransport).[`execute`](db-execute.md#execute)

##### executeBytes()

```ts
executeBytes(bytes): Promise<Uint8Array<ArrayBufferLike>>;
```

Same batch as [AtomicTransport.execute](db-execute.md#execute), as Cap'n Proto bytes
(`ExecuteRequest` in, `ExecuteResultReply` out).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Unpacked `ExecuteRequest` message. |

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Unpacked `ExecuteResultReply` message.

##### executeStreamed()?

```ts
executeStreamed?(request): Promise<
  | Uint8Array<ArrayBufferLike>
| ReadableStream<Uint8Array<ArrayBufferLike>>>;
```

Same batch as [AtomicTransport.executeStreamed](db-execute.md#executestreamed): the reply as
`ExecuteStreamFrame` bytes (`POST /db/execute-streamed`), read under the
session's streamed budget. A transport that predates the streamed read
leaves it out; the binding then reads inline.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`ExecuteRequest`](db-execute.md#executerequest) | Structured `ExecuteRequest`. |

###### Returns

`Promise`\<
  \| `Uint8Array`\<`ArrayBufferLike`\>
  \| `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>\>

The frame sequence as the channel delivers it.

###### Overrides

[`AtomicTransport`](db-execute.md#atomictransport).[`executeStreamed`](db-execute.md#executestreamed)

##### executeStreamedBytes()?

```ts
executeStreamedBytes?(bytes): Promise<Uint8Array<ArrayBufferLike>>;
```

Same frames as [GrantedDatabaseTransport.executeStreamed](#executestreamed-1), whole,
from Cap'n request bytes (Python authors decode locally). Optional like
[GrantedDatabaseTransport.executeStreamed](#executestreamed-1).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Unpacked `ExecuteRequest` message. |

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Every `ExecuteStreamFrame`, concatenated.

##### limits()

```ts
limits(): Promise<DbCapabilities>;
```

Negotiated limits of the granted session (`GuestDatabase.limits`).

###### Returns

`Promise`\<[`DbCapabilities`](generated.md#dbcapabilities)\>

The adapter's `DbCapabilities` for this binding.

###### Overrides

[`AtomicTransport`](db-execute.md#atomictransport).[`limits`](db-execute.md#limits)

##### limitsBytes()

```ts
limitsBytes(): Promise<Uint8Array<ArrayBufferLike>>;
```

Same answer as [GrantedDatabaseTransport.limits](#limits), as Cap'n Proto
bytes (`DbCapabilitiesReply`) for Python authors.

###### Returns

`Promise`\<`Uint8Array`\<`ArrayBufferLike`\>\>

Unpacked `DbCapabilitiesReply` message.

##### openStreamedBytes()?

```ts
openStreamedBytes?(bytes): Promise<
  | Uint8Array<ArrayBufferLike>
| ReadableStream<Uint8Array<ArrayBufferLike>>>;
```

Same frames as [GrantedDatabaseTransport.executeStreamedBytes](#executestreamedbytes),
as the channel delivers them: a `ReadableStream` when it streams, so an
author's `iterate()` can decode frames as they arrive instead of holding
the reply whole. Optional like
[GrantedDatabaseTransport.executeStreamed](#executestreamed-1).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Unpacked `ExecuteRequest` message. |

###### Returns

`Promise`\<
  \| `Uint8Array`\<`ArrayBufferLike`\>
  \| `ReadableStream`\<`Uint8Array`\<`ArrayBufferLike`\>\>\>

The frame sequence, streamed when the channel streams it.

***

### GrantedFetcher

Reverse-channel fetcher bound as `GRANTED` on the adapter isolate.

#### Methods

##### fetch()

```ts
fetch(input, init?): Promise<Response>;
```

Call the host grant broker.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `input` | `string` | Request URL. |
| `init?` | `RequestInit` | Optional fetch init. |

###### Returns

`Promise`\<`Response`\>

Host response.

***

### GrantedJobCapabilities

Granted capabilities for one `job()` invocation (adapter-internal).

#### Properties

##### cancel?

```ts
cancel?: CancelWatchLike | null;
```

##### input?

```ts
input?: Source | null;
```

##### output?

```ts
output?: Destination | null;
```

##### progress?

```ts
progress?: ProgressSink | null;
```

***

### JobCheckpoint

Bounded, versioned checkpoint.

#### Properties

##### json

```ts
json: string;
```

##### schemaVersion

```ts
schemaVersion: number;
```

***

### JobCompletion

Value a `job()` handler may return to annotate a `completed` outcome.

#### Properties

##### bytesCopied?

```ts
bytesCopied?: number;
```

Bytes copied by the job, when meaningful.

##### message?

```ts
message?: string;
```

Operator-facing summary.

***

### JobRetryOptions

Options for [JobController.retryLater](#retrylater).

#### Properties

##### reason?

```ts
reason?: string;
```

Short operator-facing reason.

##### retryAt?

```ts
retryAt?: Instant;
```

Earliest retry instant; omitted lets the host choose.

***

### JobRunnerContext

Job-runner bridge context: the durable job id plus [GrantedContext](#grantedcontext).

#### Extends

- [`GrantedContext`](#grantedcontext)

#### Properties

##### ai?

```ts
ai?: SettledTransport;
```

`AI` binding, when `[ai].calls` is declared and granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`ai`](#ai-1)

##### bindings?

```ts
bindings?: SettledTransport;
```

`ACTIVITY`, `PATRONS`, `LIBRARY` and `DISCOVER`, when a scope of any is approved.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`bindings`](#bindings-1)

##### buckets?

```ts
buckets?: NamedBucket[];
```

`[[buckets]]` bindings, when the operator mapped them to a folder.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`buckets`](#buckets-1)

##### config?

```ts
config?: ExtensibleConfig;
```

Operator settings for this plugin as `application/json`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`config`](#config-1)

##### databases?

```ts
databases?: NamedDatabase[];
```

Named `[[databases]]` bindings.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`databases`](#databases-1)

##### events?

```ts
events?: SettledTransport;
```

`EVENTS` publisher, when `[[events.producers]]` is granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`events`](#events-1)

##### hostEnv?

```ts
hostEnv?: Record<string, string>;
```

Approved host variables by short name, handed over as `env.HOST_ENV`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`hostEnv`](#hostenv-1)

##### hostFiles?

```ts
hostFiles?: Record<string, string>;
```

Approved host file contents by manifest path, handed over as `env.HOST_FILES`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`hostFiles`](#hostfiles-1)

##### invocation?

```ts
invocation?: Partial<Invocation>;
```

Invocation identity (`Invocation` struct).

###### Inherited from

[`GrantedContext`](#grantedcontext).[`invocation`](#invocation-19)

##### jobId?

```ts
jobId?: string;
```

Durable job id (`Invocation.id` of the job open).

##### kv?

```ts
kv?: NamedKv[];
```

`[[kv_namespaces]]` bindings, when granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`kv`](#kv-1)

##### metricsDatasets?

```ts
metricsDatasets?: NamedMetricsDataset[];
```

`[[metrics.datasets]]` bindings, when the operator approved them.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`metricsDatasets`](#metricsdatasets-1)

##### network?

```ts
network?: NetworkGrant;
```

The network grant in effect, handed to the author as `env.NETWORK`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`network`](#network-1)

##### notify?

```ts
notify?: SettledTransport;
```

`NOTIFY` binding, when `[[notifications.types]]` is declared.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`notify`](#notify-1)

##### origin?

```ts
origin?: OriginTransport;
```

`ORIGIN`, the library a relay `ingress` plugin serves, when this
instance is the active ingress.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`origin`](#origin)

##### queues?

```ts
queues?: NamedQueue[];
```

`[[queues.producers]]` bindings, when granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`queues`](#queues-1)

##### scopes?

```ts
scopes?: string[];
```

Approved consent scopes, behind `env.EVENTS.granted(scope)`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`scopes`](#scopes-1)

##### secrets?

```ts
secrets?: ExtensibleConfig;
```

Granted secret values as `application/json`.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`secrets`](#secrets-1)

##### sockets?

```ts
sockets?: NamedSockets[];
```

The `[sockets]` binding, when granted (at most one entry).

###### Inherited from

[`GrantedContext`](#grantedcontext).[`sockets`](#sockets-1)

##### storage?

```ts
storage?: Destination;
```

`WORK_FS` object store, when granted.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`storage`](#storage-1)

##### webhooks?

```ts
webhooks?: WebhooksTransport;
```

The `WEBHOOKS` grant, when `[[webhooks]]` is declared.

###### Inherited from

[`GrantedContext`](#grantedcontext).[`webhooks`](#webhooks-1)

***

### JobSuspendOptions

Options for [JobController.suspend](#suspend-1).

#### Properties

##### checkpoint?

```ts
checkpoint?: Checkpoint;
```

Bounded checkpoint replayed on resume (at most `maxCheckpointBytes`).

##### checkpointSchemaVersion?

```ts
checkpointSchemaVersion?: number;
```

Schema version of `checkpoint` (default `1`).

##### wakeAt?

```ts
wakeAt?: Instant;
```

Earliest resume instant.

***

### KeyOutcome

Outcome for one key of a batch call; `error` is absent on success.

#### Properties

##### error?

```ts
error?: object;
```

###### code

```ts
code: string;
```

###### message

```ts
message: string;
```

##### key

```ts
key: string;
```

***

### ListOptions

Paginated list request.

#### Properties

##### cursor?

```ts
cursor?: string;
```

##### limit?

```ts
limit?: number;
```

##### modifiedSinceMs?

```ts
modifiedSinceMs?: number;
```

Hint: only objects modified at or after this UTC unix millisecond. Say
whether you filtered in [ListPage.modifiedSinceApplied](#modifiedsinceapplied).

##### prefix?

```ts
prefix?: string;
```

##### withSignatures?

```ts
withSignatures?: boolean;
```

Hint: fill the signature fields of each entry. Say whether you did in
[ListPage.signaturesIncluded](#signaturesincluded).

***

### ListPage

One page of keys.

#### Properties

##### modifiedSinceApplied?

```ts
modifiedSinceApplied?: boolean;
```

True when objects modified before `modifiedSinceMs` were left out.

##### nextCursor?

```ts
nextCursor?: string;
```

##### objects

```ts
objects: ObjectInfo[];
```

##### signaturesIncluded?

```ts
signaturesIncluded?: boolean;
```

True when every entry carries the signature fields the backend has.

***

### MoveManyPage

One page of [StorageEntrypoint.moveMany](#movemany-1) progress.

#### Properties

##### atomic?

```ts
atomic?: boolean;
```

True when every move in this page was atomic.

##### nextCursor?

```ts
nextCursor?: string;
```

Prefix form: cursor for the next call; absent when done.

##### objectsMoved?

```ts
objectsMoved?: number;
```

Objects moved in this page.

##### results

```ts
results: KeyOutcome[];
```

Outcomes in request order (one per pair for the pairs form).

***

### MoveManyRequest

Argument of [StorageEntrypoint.moveMany](#movemany-1).

#### Properties

##### cursor?

```ts
cursor?: string;
```

Prefix form: the previous page's `nextCursor`; absent starts.

##### limit?

```ts
limit?: number;
```

Prefix form: objects to move in this call (at most `MAX_BATCH_KEYS`).

##### options?

```ts
options?: MoveOptions;
```

Overwrite rule applied to every move.

##### target

```ts
target: MoveManyTarget;
```

Explicit pairs, or every object under a prefix.

***

### MoveOptions

Options for [StorageEntrypoint.move](#move-1) and [StorageEntrypoint.moveMany](#movemany-1).

#### Properties

##### ifSourceMatch?

```ts
ifSourceMatch?: string;
```

`move` only: move only while the source's etag equals this value.

##### noOverwrite?

```ts
noOverwrite?: boolean;
```

Reject with `conflict` instead of replacing an object at the target.

***

### MoveResult

How a single move was done.

#### Properties

##### alreadyMoved?

```ts
alreadyMoved?: boolean;
```

True when the source was already gone and the target present.

##### atomic

```ts
atomic: boolean;
```

True when the move was atomic (a rename).

***

### NamedBucket

One granted `[[buckets]]` binding on the granted context.

#### Properties

##### bucket

```ts
bucket: SettledTransport;
```

The adapter's bucket grant (crosses the adapter → author RPC boundary).

##### name

```ts
name: string;
```

Binding name (`env.<name>`).

***

### NamedDatabase

One named `[[databases]]` binding on the granted context: either an
in-isolate [DatabaseBinding](db-execute.md#databasebinding) or the adapter's granted-channel
[GrantedDatabaseTransport](#granteddatabasetransport) the author-side SDK wraps.

#### Properties

##### database?

```ts
database?: DatabaseBinding;
```

Ready binding (same isolate).

##### name

```ts
name: string;
```

Binding name (`env.<name>`).

##### transport?

```ts
transport?: GrantedDatabaseTransport;
```

Granted transport (crosses the adapter → author RPC boundary).

***

### NamedKv

One granted `[[kv_namespaces]]` binding on the granted context.

#### Properties

##### kv

```ts
kv: SettledTransport;
```

The adapter's namespace grant (crosses the adapter → author RPC boundary).

##### name

```ts
name: string;
```

Binding name (`env.<name>`).

***

### NamedMetricsDataset

One granted `[[metrics.datasets]]` binding on the granted context.

#### Properties

##### dataset

```ts
dataset: SettledTransport;
```

The adapter's dataset grant (crosses the adapter → author RPC boundary).

##### name

```ts
name: string;
```

Binding name (`env.<name>`).

***

### NamedQueue

One granted `[[queues.producers]]` binding on the granted context.

#### Properties

##### name

```ts
name: string;
```

Binding name (`env.<name>`).

##### queue

```ts
queue: SettledTransport;
```

The adapter's producer grant (crosses the adapter → author RPC boundary).

***

### NamedSockets

The granted `[sockets]` binding on the granted context.

#### Properties

##### name

```ts
name: string;
```

Binding name (`env.<name>`, `SOCKETS` unless renamed).

##### sockets

```ts
sockets: SocketsTransport;
```

The adapter's grant (crosses the adapter → author RPC boundary).

***

### ObjectChange

One entry of a change feed.

#### Properties

##### info?

```ts
info?: ObjectInfo;
```

Listing fields after the change, when the feed carries them.

##### key

```ts
key: string;
```

##### kind

```ts
kind: "changed" | "upserted" | "removed";
```

***

### ObjectInfo

Object listing entry. The signature fields are set only when the listing
was asked for them ([ListOptions.withSignatures](#withsignatures)).

#### Properties

##### etag?

```ts
etag?: string;
```

Opaque backend entity tag.

##### key

```ts
key: string;
```

##### modifiedAtMs?

```ts
modifiedAtMs?: number;
```

Last modification time, UTC unix milliseconds.

##### signature?

```ts
signature?: string;
```

Opaque change signature: unchanged means the object did not change.

##### size

```ts
size: number;
```

##### versionId?

```ts
versionId?: string;
```

Backend object version id (versioned buckets).

***

### ObjectMetadata

Metadata without a body.

#### Extended by

- [`StoredObject`](README.md#storedobject)

#### Properties

##### contentType?

```ts
contentType?: string;
```

##### etag?

```ts
etag?: string;
```

##### key

```ts
key: string;
```

##### modifiedAtMs?

```ts
modifiedAtMs?: number;
```

Last modification time, UTC unix milliseconds.

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

##### signature?

```ts
signature?: string;
```

Opaque change signature, as [ObjectInfo.signature](#signature).

##### size

```ts
size: number;
```

##### versionId?

```ts
versionId?: string;
```

Backend object version id (versioned buckets).

***

### PurchaseHintAnswer

A purchase-hint answer that carries the priced listings a title search
matched, for a host that asked with `lookup = "title"`, or says that the
lookup was not finished.

Return it from [StorefrontEntrypoint.purchaseHint](#purchasehint) (or as an entry
of [StorefrontEntrypoint.purchaseHints](#purchasehints)) instead of a bare
[PurchaseHint](generated.md#purchasehint-1) when the store's search returned more than one
listing: the host places each record in its library model by
identifiers, credits and kinds, and keeps only the recording it asked
for. `hint` stays the store's own pick for hosts that ignore records.

#### Properties

##### hint

```ts
hint: PurchaseHint | null;
```

The store's own pick, or `null` when it found nothing.

##### incomplete?

```ts
incomplete?: boolean;
```

Set when the store did not finish looking the title up: it ran out of
time, or its site did not answer. The host shows what is here and asks
again, where a plain `null` tells it the store does not sell the title.

##### records

```ts
records: PricedRecord[];
```

Every priced listing the search matched, with its full catalog record.

***

### PutResult

Result of a streamed put.

#### Properties

##### bytesWritten

```ts
bytesWritten: number;
```

##### conditionCheckedFirst?

```ts
conditionCheckedFirst?: boolean;
```

True when a conditional write's condition was checked by a probe before
an unconditional write instead of being enforced by the service; the
host then reports the write as not atomic.

##### etag?

```ts
etag?: string;
```

##### key

```ts
key: string;
```

##### modifiedAtMs?

```ts
modifiedAtMs?: number;
```

Modification time of the stored object, UTC unix milliseconds.

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

##### signature?

```ts
signature?: string;
```

Change signature of the stored object.

##### versionId?

```ts
versionId?: string;
```

Version id of the stored object.

***

### QueueRetryOptions

Options for [QueueMessage.retry](#retry-1).

#### Properties

##### delaySeconds?

```ts
delaySeconds?: number;
```

Seconds before redelivery; `0` applies the consumer's `retry_delay`.

##### reason?

```ts
reason?: string;
```

Short operator-facing reason.

***

### ReadOptions

Read options for [StorageEntrypoint.get](#get-1).

#### Properties

##### range?

```ts
range?: ByteRange;
```

***

### ReadResult

Streamed read result. `body` is a transferred ReadableStream.

#### Properties

##### body

```ts
body: ReadableStream<Uint8Array<ArrayBufferLike>>;
```

##### meta

```ts
meta: ObjectMetadata;
```

***

### RetryOptions

Options for [EventMessage.retry](#retry).

#### Properties

##### delaySeconds?

```ts
delaySeconds?: number;
```

Delay from now, in seconds; ignored when `retryAt` is set.

##### reason?

```ts
reason?: string;
```

Short operator-facing reason.

##### retryAt?

```ts
retryAt?: Instant;
```

Explicit earliest redelivery instant.

***

### SettledTransport

A granted binding (`EVENTS`, `NOTIFY`, `AI`, a queue producer or a KV
namespace) as the author isolate reaches it. Never throws: every failure
comes back as `err`.

#### Methods

##### settle()

```ts
settle(method, args): Promise<GrantedReply>;
```

Run one binding method in the adapter.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `method` | `string` | Method name on the binding (`publish`, `get`, ...). |
| `args` | `unknown`[] | That method's arguments, structured-clonable. |

###### Returns

`Promise`\<[`GrantedReply`](#grantedreply)\>

`{ ok }` with the method's value, or `{ err }`.

***

### WireEventBatch

Wire `EventBatch` as the adapter delivers it to `bookclerkEvent`.

#### Properties

##### events

```ts
events: Partial<DomainEvent>[];
```

***

### WireQueueBatch

Wire `QueueBatch` as the adapter delivers it to `bookclerkQueue`.

#### Properties

##### messages

```ts
messages: Partial<QueueMessage>[];
```

##### queue

```ts
queue: string;
```

***

### WriteOptions

Write options for [StorageEntrypoint.put](#put-1).

#### Properties

##### commitToken?

```ts
commitToken?: string;
```

##### contentLength?

```ts
contentLength?: number;
```

##### contentType?

```ts
contentType?: string;
```

##### ifMatch?

```ts
ifMatch?: string;
```

Conditional write (`storage.conditionalWrite`): publish only while the
stored object's etag equals this value, else reject with `conflict`.

##### ifNoneMatch?

```ts
ifNoneMatch?: boolean;
```

Conditional write (`storage.conditionalWrite`): publish only when no
object exists at the key, else reject with `conflict`.

##### sha256?

```ts
sha256?: Uint8Array<ArrayBufferLike>;
```

##### stageOnly?

```ts
stageOnly?: boolean;
```

## Type Aliases

### AiRunOutput

```ts
type AiRunOutput = 
  | Pick<AiOutput, "textEmbeddings">
| Pick<AiOutput, "speechToText">;
```

What a model returns from [AiEntrypoint.run](#run): the output of its task.

***

### AuthorStub

```ts
type AuthorStub = Pick<BookclerkEntrypoint, 
  | "bookclerkDescribe"
  | "bookclerkEvent"
  | "bookclerkQueue"
  | "bookclerkScheduled"
  | "bookclerkSocketMessage"
  | "bookclerkSocketClosed"
  | "bookclerkWebhookDelivered"
  | "bookclerkWebhookRequest"
  | "bookclerkJob"
  | "bookclerkDatabaseMigrations"
| "bookclerkShutdown">;
```

Author default entrypoint as seen through the `PLUGIN` service binding.

***

### Checkpoint

```ts
type Checkpoint = 
  | string
  | JsonObject
  | unknown[]
  | number
  | boolean
  | null;
```

JSON-serializable checkpoint accepted by `suspend()`.

***

### EntrypointName

```ts
type EntrypointName = 
  | "storefront"
  | "storage"
  | "databaseAdapter"
  | "remoteLibrary"
  | "cli"
  | "oidc"
  | "metadata"
  | "mediaDownload"
  | "metadataFiles"
  | "notifier"
  | "ingress"
  | "ai"
  | "provisioning"
  | "observabilityDestination";
```

Wire name of each named entrypoint (`plugin.toml` `entrypoints`).

***

### EventOutcome

```ts
type EventOutcome = 
  | {
  kind: "ack";
}
  | {
  kind: "retry";
  reason: string;
  retryAtUnixMs: number;
}
  | {
  kind: "reject";
  reason: string;
}
  | {
  kind: "deadLetter";
  reason: string;
}
  | {
  checkpointJson: string;
  checkpointSchemaVersion: number;
  kind: "suspended";
  wakeAtUnixMs: number;
  wakeOnEventType: string;
  wakeOnFilterJson: string;
};
```

Recorded per-event outcome (`EventResult` union, bridge JSON projection).

***

### GrantedReply

```ts
type GrantedReply = 
  | {
  ok: unknown;
}
  | {
  err: {
     code: string;
     details?: string;
     message: string;
  };
};
```

Outcome of one granted binding call as it crosses the adapter → author
Workers RPC hop: the method's value, or the failure's wire code, message
and `details` JSON text.

Workers RPC keeps an error's own properties (such as `code`) only under the
enhanced error serialization of newer compatibility dates, so a binding
that threw across the hop would reach an author on an older date as a
plain `Error`. Failures therefore travel as values and the author side
rebuilds the [PluginError](README.md#pluginerror).

***

### Instant

```ts
type Instant = Date | number;
```

Wall-clock instant accepted by `retry` / `suspend`: a `Date` or Unix ms.

***

### JobOutcomeRecord

```ts
type JobOutcomeRecord = 
  | {
  bytesCopied: number;
  kind: "completed";
  message: string;
}
  | {
  kind: "retryable";
  message: string;
  retryAfterUnixMs: number;
}
  | {
  kind: "rejected";
  message: string;
}
  | {
  kind: "cancelled";
  message: string;
}
  | {
  checkpoint: JobCheckpoint;
  kind: "suspended";
  wakeAtUnixMs: number;
};
```

Recorded terminal / suspended job outcome (`JobOutcome` union, bridge JSON projection).

***

### NamedStub

```ts
type NamedStub = Pick<NamedEntrypoint, "bookclerkInvoke">;
```

Named author entrypoint as seen through a `PLUGIN_<ENTRYPOINT>` binding.

***

### PluginDescribe

```ts
type PluginDescribe = Partial<PluginDescribe>;
```

Optional identity refinement returned by `BookclerkEntrypoint.describe()`.

The launcher derives the full wire `PluginDescribe` from `plugin.toml`
(`apiVersion`, `id`, `capabilities`, `configOptions`, `cli`, …); an author
`describe()` may add or override presentation fields such as
`displayName`, `brand`, or `rpcFeatures`. Identity, capabilities, the
`[media]` declaration, and the `[[settings]]`-derived `configOptions`
always come from the manifest: a guest list that differs from the
manifest fails the spawn on the host.

***

### QueueOutcome

```ts
type QueueOutcome = 
  | {
  kind: "ack";
}
  | {
  delaySeconds: number;
  kind: "retry";
  reason: string;
};
```

Recorded per-message outcome of a `queue()` handler (bridge projection of `QueueResult`).

***

### ScheduledFire

```ts
type ScheduledFire = Readonly<ScheduledController> & object;
```

One cron fire as the author's `scheduled()` receives it: the wire
`ScheduledController` fields plus `signal`, which aborts with a
`cancelled` [PluginError](README.md#pluginerror) once the host stops awaiting the fire
(fence loss or operator cancel).

#### Type Declaration

| Name | Type | Description |
| ------ | ------ | ------ |
| `signal` | `AbortSignal` | Aborts when the host cancels this fire. |

## Variables

### ENTRYPOINT\_BINDINGS

```ts
const ENTRYPOINT_BINDINGS: Readonly<Record<EntrypointName, string>>;
```

Adapter binding name for each named entrypoint.

***

### ENTRYPOINT\_CLASSES

```ts
const ENTRYPOINT_CLASSES: Readonly<Record<EntrypointName, string>>;
```

Exported class name the launcher binds for each named entrypoint.

***

### observabilityOutcome

```ts
const observabilityOutcome: Readonly<{
  failed(message): ObservabilityOutcome;
  ok(): ObservabilityOutcome;
  partial(rejectedRecords, message?): ObservabilityOutcome;
  retry(retryAfterMs?, message?): ObservabilityOutcome;
}>;
```

Builders for the [ObservabilityOutcome](generated.md#observabilityoutcome) a destination handler
returns.

***

### PURCHASE\_HINTS\_BUDGET\_MS

```ts
const PURCHASE_HINTS_BUDGET_MS: 4000 = 4_000;
```

How long the default `purchaseHints` keeps starting one-title lookups
before answering with what it has, in milliseconds. The titles it did not
reach are answered as `incomplete`, so the host asks for them again. Well under the
host's 10 s batch deadline, so even a slow last lookup lands before it
and a store without a bulk endpoint still returns the titles it priced.

***

### PURCHASE\_HINTS\_CONCURRENCY

```ts
const PURCHASE_HINTS_CONCURRENCY: 4 = 4;
```

How many one-title lookups the default `purchaseHints` keeps in flight
at once. A store without a bulk endpoint answers a page of cards in
about a quarter of the time one lookup after another takes, while
staying a polite handful of requests rather than a burst.

***

### TRIGGER\_FAMILIES

```ts
const TRIGGER_FAMILIES: Readonly<Record<
  | "eventConsumer"
  | "queueConsumer"
  | "scheduledHandler"
  | "jobRunner"
  | "socketHandler"
| "webhookHandler", string>>;
```

Wire names of the trigger families the launcher may ask `openInvocation` about.

## Functions

### allowedEntrypointFamilies()

```ts
function allowedEntrypointFamilies(capabilities, requested): string[];
```

Filters requested entrypoint / trigger family names against the manifest
capabilities: named entrypoints must be declared in `entrypoints`,
`eventConsumer` needs a non-empty `consumes`, `queueConsumer` needs a
non-empty `queueConsumers`, `scheduledHandler` needs a non-empty `crons`,
`socketHandler` needs `sockets` (`[sockets]` in the manifest),
`webhookHandler` needs `webhooks` (`[[webhooks]]` in the manifest),
and `jobRunner` needs `jobs` or the `storage`
entrypoint (storage guests run the host `stream_copy` job). Unknown names
and a missing manifest fail closed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `capabilities` | \| `Partial`\<[`PluginCapabilities`](generated.md#plugincapabilities)\> \| `null` \| `undefined` | Manifest capabilities from `PLUGIN_DESCRIBE`. |
| `requested` | readonly `string`[] | Family names the launcher wants to export. |

#### Returns

`string`[]

The authorized subset in request order.

***

### cliArgs()

```ts
function cliArgs(params): Record<string, string>;
```

Turns `CliInvokeParams.args` (`[{ name, value }]`) into a plain
`{ name: value }` object for CLI handlers.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `params` | \| `Pick`\<[`CliInvokeParams`](generated.md#cliinvokeparams), `"args"`\> \| `undefined` | CLI invocation params from the host. |

#### Returns

`Record`\<`string`, `string`\>

Argument values keyed by name.

***

### dataMigrationOp()

```ts
function dataMigrationOp(sql): object;
```

Data DML convenience for [PluginMigration](generated.md#pluginmigration) operations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sql` | `string` | Already-separated BookclerkSQL data statement. |

#### Returns

`object`

Data operation tagged for host registration.

| Name | Type |
| ------ | ------ |
| `data` | `string` |

***

### decodeExtensibleConfig()

```ts
function decodeExtensibleConfig(cfg): JsonObject;
```

Decode an `ExtensibleConfig` (`{ schemaVersion, mediaType, payload }`) into
the plain object authors read from `env.CONFIG` / `env.SECRETS`. Non-JSON
media types are surfaced verbatim so nothing is lost.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `cfg` | `unknown` | Wire config struct, a pre-decoded object, or `undefined`. |

#### Returns

[`JsonObject`](env.md#jsonobject)

Plain JSON object (`{}` when empty or malformed).

***

### eventBatchResults()

```ts
function eventBatchResults(batch, failed): EventOutcome[];
```

Translate recorded [EventMessage](#eventmessage) outcomes into the wire list.
`failed` is the error thrown by the author's `event()`; undecided messages
then retry instead of ack.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `batch` | [`EventBatch`](#eventbatch) | Delivered batch after the handler ran. |
| `failed` | `unknown` | Error thrown by the handler, if any. |

#### Returns

[`EventOutcome`](#eventoutcome)[]

One outcome per message, in order.

***

### fromBridgeJson()

```ts
function fromBridgeJson(value): unknown;
```

Bridge JSON → typed ABI value: base64 `Data` fields (`payload`, `sha256`,
`credentials`) become `Uint8Array`; everything else is structurally
identical, so no per-struct codec is needed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `unknown` | Bridge JSON value. |

#### Returns

`unknown`

Typed struct value.

***

### invocationOf()

```ts
function invocationOf(context): Invocation;
```

Invocation envelope (`Invocation` struct) with zero values normalized.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `context` | [`GrantedContext`](#grantedcontext) \| `undefined` | Granted context carrying `invocation`. |

#### Returns

[`Invocation`](generated.md#invocation)

Frozen invocation identity.

***

### jobOutcomeFor()

```ts
function jobOutcomeFor(
   job, 
   returned, 
   failed
): JobOutcomeRecord;
```

Translate a `job()` handler's return / throw into the wire outcome.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `job` | [`JobController`](#jobcontroller) | Controller after the handler ran. |
| `returned` | `void` \| [`JobCompletion`](#jobcompletion) \| `undefined` | Handler return value. |
| `failed` | `unknown` | Error thrown by the handler, if any. |

#### Returns

[`JobOutcomeRecord`](#joboutcomerecord)

Wire job outcome.

***

### jsonPayload()

```ts
function jsonPayload(value): ExtensibleConfig;
```

Wraps a JSON-serializable value as an `application/json` `ExtensibleConfig`
(schema version 1) — the shape of `CliInvokeResult.payload` and every other
extensible payload on the wire.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `unknown` | JSON-serializable value. |

#### Returns

[`ExtensibleConfig`](generated.md#extensibleconfig)

Wire-shaped extensible payload.

***

### packEmbeddingVectors()

```ts
function packEmbeddingVectors(vectors): Uint8Array;
```

Packs embedding vectors into the wire form of
`AiTextEmbeddingsOutput.vectors`: little-endian 32-bit floats, concatenated.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `vectors` | readonly `ArrayLike`\<`number`\>[] | One vector per input text, all of one length. |

#### Returns

`Uint8Array`

The bytes.

***

### packSpeechSamples()

```ts
function packSpeechSamples(samples): Uint8Array;
```

Packs audio samples into the wire form of `AiSpeechToTextInput.audio`:
signed 16-bit little-endian samples, concatenated.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `samples` | `ArrayLike`\<`number`\> | One channel at `AI_SPEECH_SAMPLE_RATE_HZ`. |

#### Returns

`Uint8Array`

The bytes.

***

### provisioned()

```ts
function provisioned(answer): Provisioned;
```

Builds a [Provisioned](generated.md#provisioned) answer from plain objects.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `answer` | \{ `secrets?`: `Record`\<`string`, `string`\>; `settings?`: `Record`\<`string`, `string` \| `number` \| `boolean`\>; `summary?`: `string`[]; \} | Settings to store, credentials to seal (by `secret` setting key) and summary lines. |
| `answer.secrets?` | `Record`\<`string`, `string`\> | - |
| `answer.settings?` | `Record`\<`string`, `string` \| `number` \| `boolean`\> | - |
| `answer.summary?` | `string`[] | - |

#### Returns

[`Provisioned`](generated.md#provisioned)

The wire shape `provision` returns.

***

### queueBatchResults()

```ts
function queueBatchResults(batch, failed): QueueOutcome[];
```

Translate recorded [QueueMessage](#queuemessage) outcomes into the wire list.
`failed` is the error thrown by the author's `queue()`; undecided messages
then retry instead of ack.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `batch` | [`QueueBatch`](#queuebatch) | Delivered batch after the handler ran. |
| `failed` | `unknown` | Error thrown by the handler, if any. |

#### Returns

[`QueueOutcome`](#queueoutcome)[]

One outcome per message, in order.

***

### scheduledControllerOf()

```ts
function scheduledControllerOf(wire, cancel?): ScheduledFire;
```

Frozen author view of one wire `ScheduledController`, with every field
present and typed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `wire` | \| `Partial`\<[`ScheduledController`](generated.md#scheduledcontroller)\> \| `null` \| `undefined` | Decoded wire struct (fields may be missing). |
| `cancel?` | [`CancelWatchLike`](#cancelwatchlike) \| `null` | Host cancellation watch; without one `signal` never aborts. |

#### Returns

[`ScheduledFire`](#scheduledfire)

The controller the author's `scheduled()` receives.

***

### schemaMigrationOp()

```ts
function schemaMigrationOp(sql): object;
```

Schema DDL convenience for [PluginMigration](generated.md#pluginmigration) operations.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sql` | `string` | Already-separated BookclerkSQL schema statement. |

#### Returns

`object`

Schema operation tagged for host registration.

| Name | Type |
| ------ | ------ |
| `schema` | `string` |

***

### toBridgeJson()

```ts
function toBridgeJson(value): unknown;
```

Typed ABI value → bridge JSON: Cap'n `Data` fields (`Uint8Array`) travel as
base64 text; `bookclerk-workerd` decodes with the same convention.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `value` | `unknown` | Plain typed struct value. |

#### Returns

`unknown`

JSON-safe projection.

***

### unpackEmbeddingVectors()

```ts
function unpackEmbeddingVectors(bytes, dimensions): number[][];
```

Splits the wire form of `AiTextEmbeddingsOutput.vectors` into vectors.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Little-endian 32-bit floats, concatenated. |
| `dimensions` | `number` | Numbers per vector. |

#### Returns

`number`[][]

One vector per `dimensions` numbers.

#### Throws

`internal` when the bytes are not whole vectors.

***

### unpackSpeechSamples()

```ts
function unpackSpeechSamples(bytes): Int16Array;
```

Splits the wire form of `AiSpeechToTextInput.audio` into samples.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bytes` | `Uint8Array` | Signed 16-bit little-endian samples, concatenated. |

#### Returns

`Int16Array`

The samples.

#### Throws

`invalid_params` when the bytes are not whole
  samples.

***

### wrapPluginFromBinding()

```ts
function wrapPluginFromBinding(): typeof InvocationAdapter;
```

Generated adapter isolate: `env.PLUGIN` is the author's default entrypoint
and `env.PLUGIN_<ENTRYPOINT>` the named ones. Every `POST /invoke` call
(Cap'n Proto bytes) and every stream route becomes one `bookclerk*`
dispatch on the author class; authors cannot replace adapter behavior with
adapter-internal names.

#### Returns

*typeof* `InvocationAdapter`

Adapter entrypoint class bound to [AdapterEnv](#adapterenv).

***

### wrapPluginFromNative()

```ts
function wrapPluginFromNative(): typeof InvocationAdapter;
```

Native-behind-workerd generated adapter: control plane only. The launcher
forwards every entrypoint call to the native guest as typed Cap'n Proto;
this isolate decides `describe` (merged against `PLUGIN_DESCRIBE`) and
`open` policy (`openInvocation`) and receives `shutdown`. There is no
author `PLUGIN` binding.

#### Returns

*typeof* `InvocationAdapter`

Adapter entrypoint class bound to [AdapterEnv](#adapterenv).

## References

### AiEmbedText

Re-exports [AiEmbedText](generated.md#aiembedtext)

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

### AiOutput

Re-exports [AiOutput](generated.md#aioutput)

***

### AiRunOk

Re-exports [AiRunOk](generated.md#airunok)

***

### AiRunParams

Re-exports [AiRunParams](generated.md#airunparams)

***

### AiSpeechToTextInput

Re-exports [AiSpeechToTextInput](generated.md#aispeechtotextinput)

***

### AiSpeechToTextOutput

Re-exports [AiSpeechToTextOutput](generated.md#aispeechtotextoutput)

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

### AiTextRole

Re-exports [AiTextRole](abi.md#aitextrole)

***

### CliInvokeParams

Re-exports [CliInvokeParams](generated.md#cliinvokeparams)

***

### CliInvokeResult

Re-exports [CliInvokeResult](generated.md#cliinvokeresult)

***

### CliSchema

Re-exports [CliSchema](generated.md#clischema)

***

### DomainEvent

Re-exports [DomainEvent](generated.md#domainevent)

***

### DownloadResult

Re-exports [DownloadResult](generated.md#downloadresult)

***

### DownloadResults

Re-exports [DownloadResults](generated.md#downloadresults)

***

### ExtensibleConfig

Re-exports [ExtensibleConfig](generated.md#extensibleconfig)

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

### HealthOk

Re-exports [HealthOk](generated.md#healthok)

***

### HOST\_MIN\_STATEMENTS

Re-exports [HOST_MIN_STATEMENTS](README.md#host_min_statements)

***

### Invocation

Re-exports [Invocation](generated.md#invocation)

***

### JobInvocation

Re-exports [JobInvocation](generated.md#jobinvocation)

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

### MAX\_EVENT\_PAYLOAD\_BYTES

Re-exports [MAX_EVENT_PAYLOAD_BYTES](abi.md#max_event_payload_bytes)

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

### MediaDownloadParams

Re-exports [MediaDownloadParams](generated.md#mediadownloadparams)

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

### MetadataEditionGroup

Re-exports [MetadataEditionGroup](generated.md#metadataeditiongroup)

***

### MetadataEditions

Re-exports [MetadataEditions](generated.md#metadataeditions)

***

### MetadataEditionsParams

Re-exports [MetadataEditionsParams](generated.md#metadataeditionsparams)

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

### MetadataFileRecord

Re-exports [MetadataFileRecord](generated.md#metadatafilerecord)

***

### MetadataFileRendered

Re-exports [MetadataFileRendered](generated.md#metadatafilerendered)

***

### MetadataFileRenderParams

Re-exports [MetadataFileRenderParams](generated.md#metadatafilerenderparams)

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

### MetadataPerson

Re-exports [MetadataPerson](generated.md#metadataperson)

***

### MetadataPersonParams

Re-exports [MetadataPersonParams](generated.md#metadatapersonparams)

***

### MetadataRecord

Re-exports [MetadataRecord](generated.md#metadatarecord)

***

### MetadataSearchParams

Re-exports [MetadataSearchParams](generated.md#metadatasearchparams)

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

### NotificationSeverity

Re-exports [NotificationSeverity](abi.md#notificationseverity)

***

### NotifyDeliverabilityParams

Re-exports [NotifyDeliverabilityParams](generated.md#notifydeliverabilityparams)

***

### NotifyDeliverabilityReport

Re-exports [NotifyDeliverabilityReport](generated.md#notifydeliverabilityreport)

***

### NotifyDestination

Re-exports [NotifyDestination](generated.md#notifydestination)

***

### NotifyDestinationKind

Re-exports [NotifyDestinationKind](abi.md#notifydestinationkind)

***

### NotifyRaised

Re-exports [NotifyRaised](generated.md#notifyraised)

***

### NotifyRaiseParams

Re-exports [NotifyRaiseParams](generated.md#notifyraiseparams)

***

### NotifyReported

Re-exports [NotifyReported](generated.md#notifyreported)

***

### NotifySendParams

Re-exports [NotifySendParams](generated.md#notifysendparams)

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

### ObservabilityBatch

Re-exports [ObservabilityBatch](generated.md#observabilitybatch)

***

### ObservabilityHotReply

Re-exports [ObservabilityHotReply](generated.md#observabilityhotreply)

***

### ObservabilityHotRequest

Re-exports [ObservabilityHotRequest](generated.md#observabilityhotrequest)

***

### ObservabilityOutcome

Re-exports [ObservabilityOutcome](generated.md#observabilityoutcome)

***

### ObservabilityQuery

Re-exports [ObservabilityQuery](generated.md#observabilityquery)

***

### ObservabilityRows

Re-exports [ObservabilityRows](generated.md#observabilityrows)

***

### OidcClientTemplate

Re-exports [OidcClientTemplate](generated.md#oidcclienttemplate)

***

### PassageKind

Re-exports [PassageKind](abi.md#passagekind)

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

### PLUGIN\_MIGRATION\_APPLY\_OVERHEAD

Re-exports [PLUGIN_MIGRATION_APPLY_OVERHEAD](README.md#plugin_migration_apply_overhead)

***

### PluginCapabilities

Re-exports [PluginCapabilities](generated.md#plugincapabilities)

***

### PluginError

Re-exports [PluginError](README.md#pluginerror)

***

### PluginMigration

Re-exports [PluginMigration](generated.md#pluginmigration)

***

### PluginMigrationOp

Re-exports [PluginMigrationOp](generated.md#pluginmigrationop)

***

### PRODUCT\_API\_VERSION

Re-exports [PRODUCT_API_VERSION](abi.md#product_api_version)

***

### requirePluginMigrationApplyFits

Re-exports [requirePluginMigrationApplyFits](README.md#requirepluginmigrationapplyfits)

***

### requirePluginMigrationRegistration

Re-exports [requirePluginMigrationRegistration](README.md#requirepluginmigrationregistration)

***

### ScalarLimits

Re-exports [ScalarLimits](generated.md#scalarlimits-1)
