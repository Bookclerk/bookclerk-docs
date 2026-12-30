# workerd

## Classes

### InvokeError

**`Internal`**

Transport-level `/invoke` failure (never an author failure): unknown
interface/method, malformed message, bad capability table, or a missing
binding.

#### Extends

- [`PluginError`](README.md#pluginerror)

#### Constructors

##### Constructor

```ts
new InvokeError(
   status, 
   code, 
   message
): InvokeError;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `status` | `number` |
| `code` | `string` |
| `message` | `string` |

###### Returns

[`InvokeError`](#invokeerror)

###### Overrides

[`PluginError`](README.md#pluginerror).[`constructor`](README.md#constructor-3)

#### Properties

##### code

```ts
readonly code: string;
```

Known `PluginErrorCode` wire string, or `unknown`.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`code`](README.md#code)

##### details

```ts
readonly details: Readonly<Record<string, unknown>> | undefined;
```

Structured detail object from the wire (`details` JSON), when the error carries one.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`details`](README.md#details)

##### status

```ts
readonly status: number;
```

HTTP status the bridge answers with.

##### wireCode

```ts
readonly wireCode: string;
```

Raw wire code, including codes this SDK does not know.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`wireCode`](README.md#wirecode)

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

###### Inherited from

[`PluginError`](README.md#pluginerror).[`detailsText`](README.md#detailstext)

##### limit

###### Get Signature

```ts
get limit(): LimitExceeded | undefined;
```

The exceeded cap when this is a `limit_exceeded` error.

###### Returns

[`LimitExceeded`](README.md#limitexceeded-1) \| `undefined`

The cap from `details` first, then from the canonical message;
`undefined` for every other code.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`limit`](README.md#limit)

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

[`PluginError`](README.md#pluginerror)

Typed plugin error.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`accountPermissionNeeded`](README.md#accountpermissionneeded)

##### fromWire()

```ts
static fromWire(
   code, 
   message, 
   details?
): PluginError;
```

Construct a [PluginError](README.md#pluginerror) from a Cap'n Proto / JSON wire code.

Unknown codes become `unknown` on [PluginError.code](README.md#code) while
[PluginError.wireCode](README.md#wirecode) keeps the raw value.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `code` | `string` | `undefined` | Wire error code (known or unknown). |
| `message` | `string` | `undefined` | Operator-facing error text. |
| `details?` | `string` | `""` | `details` JSON text from the wire (empty when none). |

###### Returns

[`PluginError`](README.md#pluginerror)

Typed plugin error.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`fromWire`](README.md#fromwire)

##### limitExceeded()

```ts
static limitExceeded(limit): PluginError;
```

Builds a `limit_exceeded` error whose message and `details` both carry
the exceeded cap.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `limit` | [`LimitExceeded`](README.md#limitexceeded-1) | Exceeded cap. |

###### Returns

[`PluginError`](README.md#pluginerror)

Typed plugin error.

###### Inherited from

[`PluginError`](README.md#pluginerror).[`limitExceeded`](README.md#limitexceeded)

## Interfaces

### CapDescriptor

**`Internal`**

One `X-Bookclerk-Caps` entry: capability index `i` of the message is
described by entry `i`.

#### Properties

##### binding?

```ts
binding?: string;
```

Binding name for `guestDatabase`.

##### id?

```ts
id?: string;
```

Isolate object id for `adapterSession` and `fetchStream`.

##### kind

```ts
kind: string;
```

`source` / `destination` / `progress` / `cancellation` / … / `adapterSession` / `fetchStream`.

##### token?

```ts
token?: string;
```

Grant token for host-served kinds.

***

### InvokeFailure

**`Internal`**

Transport-level `/invoke` failure as a plain value (Workers RPC drops own
properties of thrown errors, so the adapter returns this instead of
throwing across the service binding).

#### Properties

##### error

```ts
error: object;
```

JSON error body.

###### code

```ts
code: string;
```

###### message

```ts
message: string;
```

##### status

```ts
status: number;
```

HTTP status the bridge answers with (`400` / `404` / `500`).

***

### InvokeHost

**`Internal`**

Adapter hooks the dispatcher calls back into.

#### Methods

##### author()

```ts
author(): AuthorStub | undefined;
```

Default author entrypoint (`PLUGIN`), or `undefined` when unbound.

###### Returns

[`AuthorStub`](plugin.md#authorstub) \| `undefined`

##### bindContext()

```ts
bindContext(ctx): GrantedContext;
```

Bridge context → author-facing granted context.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `ctx` | [`BridgeContext`](plugin.md#bridgecontext) \| `undefined` |

###### Returns

[`GrantedContext`](plugin.md#grantedcontext)

##### importCap()

```ts
importCap(descriptor, stop): unknown;
```

Resolve one request capability descriptor; `undefined` for an unknown
kind. `stop` aborts when the call returns.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `descriptor` | [`CapDescriptor`](#capdescriptor) |
| `stop` | `AbortSignal` |

###### Returns

`unknown`

##### named()

```ts
named(name): NamedStub | undefined;
```

Named author entrypoint, or `undefined` when the isolate does not export it.

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `name` | [`EntrypointName`](plugin.md#entrypointname) |

###### Returns

[`NamedStub`](plugin.md#namedstub) \| `undefined`

***

### InvokeReply

**`Internal`**

Successful `/invoke` reply: `$Results` bytes plus the descriptors of
capabilities the reply exported.

#### Properties

##### body

```ts
body: Uint8Array;
```

Unpacked single-segment Cap'n message (`<Interface>.<method>$Results`).

##### caps

```ts
caps: CapDescriptor[];
```

Reply capability table (`X-Bookclerk-Caps` on the response).

## Type Aliases

### InvokeOutcome

```ts
type InvokeOutcome = InvokeReply | InvokeFailure;
```

**`Internal`**

What the adapter's `invoke` resolves to.

## Variables

### connect

```ts
const connect: TcpConnect;
```

Opens a TCP socket, as Workers `connect()` from `cloudflare:sockets`, with
`startTls()` and `secureTransport: "on"` that work under Bookclerk: the
launcher's egress relay does the TLS (see the `tcp` module). The host
must be in the plugin's `[capabilities.network] tcp` grant.

#### Param

**address**

`"host:port"` or `{ hostname, port }`.

#### Param

**options**

`secureTransport` and `allowHalfOpen`, as on Workers.

#### Returns

The socket.

## Functions

### dispatchInvoke()

```ts
function dispatchInvoke(
   iface, 
   method, 
   context, 
   caps, 
   target, 
   body, 
   host
): Promise<InvokeReply>;
```

**`Internal`**

Dispatch one `/invoke` call.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `iface` | `string` | Cap'n interface name (`X-Bookclerk-Interface`). |
| `method` | `string` | Method name (`X-Bookclerk-Method`). |
| `context` | [`BridgeContext`](plugin.md#bridgecontext) \| `undefined` | Decoded bridge context, or `undefined` for `PluginWorker.*`. |
| `caps` | [`CapDescriptor`](#capdescriptor)[] | Request capability descriptors (`X-Bookclerk-Caps`). |
| `target` | `string` \| `null` | Isolate object id (`X-Bookclerk-Target`), or `null`. |
| `body` | `Uint8Array` | `$Params` message bytes. |
| `host` | [`InvokeHost`](#invokehost) | Adapter hooks. |

#### Returns

`Promise`\<[`InvokeReply`](#invokereply)\>

`$Results` bytes plus reply capability descriptors.

#### Throws

On transport-level failures (`400` / `404` / `500`).

## References

### Abridgement

Re-exports [Abridgement](abi.md#abridgement)

***

### abridgementFromFlag

Re-exports [abridgementFromFlag](README.md#abridgementfromflag)

***

### AccountCredential

Re-exports [AccountCredential](generated.md#accountcredential)

***

### ActivityBinding

Re-exports [ActivityBinding](README.md#activitybinding)

***

### ActivityEntries

Re-exports [ActivityEntries](README.md#activityentries)

***

### ActivityListOptions

Re-exports [ActivityListOptions](README.md#activitylistoptions)

***

### AdapterBatchOptions

Re-exports [AdapterBatchOptions](README.md#adapterbatchoptions)

***

### AdapterBatchRequest

Re-exports [AdapterBatchRequest](README.md#adapterbatchrequest)

***

### AdapterBatchStatement

Re-exports [AdapterBatchStatement](README.md#adapterbatchstatement)

***

### AdapterBatchStreamedOptions

Re-exports [AdapterBatchStreamedOptions](README.md#adapterbatchstreamedoptions)

***

### AdapterDatabaseSession

Re-exports [AdapterDatabaseSession](plugin.md#adapterdatabasesession)

***

### AdapterEnv

Re-exports [AdapterEnv](plugin.md#adapterenv)

***

### AdapterTransaction

Re-exports [AdapterTransaction](README.md#adaptertransaction)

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

### AiOutput

Re-exports [AiOutput](generated.md#aioutput)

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

### AuthenticateUserParams

Re-exports [AuthenticateUserParams](generated.md#authenticateuserparams)

***

### bodyText

Re-exports [bodyText](README.md#bodytext)

***

### BookclerkEntrypoint

Re-exports [BookclerkEntrypoint](plugin.md#bookclerkentrypoint)

***

### BookclerkEnv

Re-exports [BookclerkEnv](env.md#bookclerkenv)

***

### Brand

Re-exports [Brand](generated.md#brand)

***

### ByteRange

Re-exports [ByteRange](plugin.md#byterange)

***

### canonicalExecuteRequestHash

Re-exports [canonicalExecuteRequestHash](db-execute.md#canonicalexecuterequesthash)

***

### CatalogCapabilities

Re-exports [CatalogCapabilities](generated.md#catalogcapabilities)

***

### CatalogDetailParams

Re-exports [CatalogDetailParams](generated.md#catalogdetailparams)

***

### CatalogHit

Re-exports [CatalogHit](generated.md#cataloghit)

***

### ChangeFeed

Re-exports [ChangeFeed](README.md#changefeed)

***

### ChangesPage

Re-exports [ChangesPage](plugin.md#changespage)

***

### ChangesRequest

Re-exports [ChangesRequest](plugin.md#changesrequest)

***

### checkByteRange

Re-exports [checkByteRange](README.md#checkbyterange)

***

### Checkpoint

Re-exports [Checkpoint](plugin.md#checkpoint-4)

***

### chunkIndexes

Re-exports [chunkIndexes](db-execute.md#chunkindexes)

***

### clampPageLimit

Re-exports [clampPageLimit](README.md#clamppagelimit)

***

### cliArgs

Re-exports [cliArgs](plugin.md#cliargs)

***

### CliEntrypoint

Re-exports [CliEntrypoint](plugin.md#clientrypoint)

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

### collectExecuteStream

Re-exports [collectExecuteStream](README.md#collectexecutestream)

***

### CopyResult

Re-exports [CopyResult](plugin.md#copyresult)

***

### createConnect

Re-exports [createConnect](README.md#createconnect)

***

### createDatabaseBinding

Re-exports [createDatabaseBinding](db-execute.md#createdatabasebinding)

***

### credit

Re-exports [credit](README.md#credit)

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

### creditsFromDisplay

Re-exports [creditsFromDisplay](README.md#creditsfromdisplay)

***

### creditsFromNames

Re-exports [creditsFromNames](README.md#creditsfromnames)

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

### DataPointBudget

Re-exports [DataPointBudget](README.md#datapointbudget)

***

### DataPointInput

Re-exports [DataPointInput](README.md#datapointinput)

***

### DataPointInputValue

Re-exports [DataPointInputValue](README.md#datapointinputvalue)

***

### DbColumn

Re-exports [DbColumn](db-execute.md#dbcolumn)

***

### DbResultSelection

Re-exports [DbResultSelection](abi.md#dbresultselection)

***

### DbRow

Re-exports [DbRow](db-execute.md#dbrow)

***

### DbStatementKind

Re-exports [DbStatementKind](abi.md#dbstatementkind)

***

### DbTiming

Re-exports [DbTiming](db-execute.md#dbtiming)

***

### DbType

Re-exports [DbType](abi.md#dbtype)

***

### DbValue

Re-exports [DbValue](db-value.md#dbvalue)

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

### decodeExecuteStream

Re-exports [decodeExecuteStream](README.md#decodeexecutestream)

***

### decodeExtensibleConfig

Re-exports [decodeExtensibleConfig](plugin.md#decodeextensibleconfig)

***

### decodeHtmlEntities

Re-exports [decodeHtmlEntities](README.md#decodehtmlentities)

***

### DEFAULT\_ENTITY\_PAGE

Re-exports [DEFAULT_ENTITY_PAGE](README.md#default_entity_page)

***

### DEFAULT\_PREFERRED\_LANGUAGE

Re-exports [DEFAULT_PREFERRED_LANGUAGE](README.md#default_preferred_language)

***

### DeliveredCheckpoint

Re-exports [DeliveredCheckpoint](plugin.md#deliveredcheckpoint)

***

### DeltaPage

Re-exports [DeltaPage](README.md#deltapage)

***

### DeprovisionRequest

Re-exports [DeprovisionRequest](generated.md#deprovisionrequest)

***

### Destination

Re-exports [Destination](plugin.md#destination)

***

### DiscoverBinding

Re-exports [DiscoverBinding](README.md#discoverbinding)

***

### DiscoverShelves

Re-exports [DiscoverShelves](README.md#discovershelves)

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

### encodeDataFrames

Re-exports [encodeDataFrames](README.md#encodedataframes)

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

### encodeExecuteStream

Re-exports [encodeExecuteStream](README.md#encodeexecutestream)

***

### encodeStartTlsFrame

Re-exports [encodeStartTlsFrame](README.md#encodestarttlsframe)

***

### EntityListing

Re-exports [EntityListing](generated.md#entitylisting)

***

### entityPageWindow

Re-exports [entityPageWindow](README.md#entitypagewindow-1)

***

### EntityPageWindow

Re-exports [EntityPageWindow](README.md#entitypagewindow)

***

### EntityProfile

Re-exports [EntityProfile](generated.md#entityprofile)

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

### epochSeconds

Re-exports [epochSeconds](README.md#epochseconds)

***

### EventAckParams

Re-exports [EventAckParams](generated.md#eventackparams)

***

### EventBatch

Re-exports [EventBatch](plugin.md#eventbatch)

***

### eventBatchResults

Re-exports [eventBatchResults](plugin.md#eventbatchresults)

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

### EventPublisherBinding

Re-exports [EventPublisherBinding](env.md#eventpublisherbinding)

***

### EventReadOptions

Re-exports [EventReadOptions](env.md#eventreadoptions)

***

### EventSuspendOptions

Re-exports [EventSuspendOptions](plugin.md#eventsuspendoptions)

***

### executeAdapterBatch

Re-exports [executeAdapterBatch](README.md#executeadapterbatch)

***

### executeAdapterBatchStreamed

Re-exports [executeAdapterBatchStreamed](README.md#executeadapterbatchstreamed)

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

### ExecuteStreamDecoder

Re-exports [ExecuteStreamDecoder](README.md#executestreamdecoder)

***

### executeStreamLimits

Re-exports [executeStreamLimits](README.md#executestreamlimits-1)

***

### ExecuteStreamLimits

Re-exports [ExecuteStreamLimits](README.md#executestreamlimits)

***

### ExpandCandidatesParams

Re-exports [ExpandCandidatesParams](generated.md#expandcandidatesparams)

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

### FeedPage

Re-exports [FeedPage](generated.md#feedpage)

***

### FETCH\_STREAM\_TTL\_MS

Re-exports [FETCH_STREAM_TTL_MS](README.md#fetch_stream_ttl_ms)

***

### FetchBodySource

Re-exports [FetchBodySource](README.md#fetchbodysource)

***

### FetchBodyValue

Re-exports [FetchBodyValue](README.md#fetchbodyvalue)

***

### FetchedFile

Re-exports [FetchedFile](README.md#fetchedfile)

***

### fetchResume

Re-exports [fetchResume](README.md#fetchresume)

***

### FetchStorePage

Re-exports [FetchStorePage](README.md#fetchstorepage)

***

### FetchTitleParams

Re-exports [FetchTitleParams](generated.md#fetchtitleparams)

***

### FinishedState

Re-exports [FinishedState](abi.md#finishedstate)

***

### FollowsActivity

Re-exports [FollowsActivity](README.md#followsactivity)

***

### ForPatron

Re-exports [ForPatron](README.md#forpatron)

***

### fromBridgeJson

Re-exports [fromBridgeJson](plugin.md#frombridgejson)

***

### gelfFieldName

Re-exports [gelfFieldName](README.md#gelffieldname)

***

### gelfMessage

Re-exports [gelfMessage](README.md#gelfmessage-1)

***

### GelfMessage

Re-exports [GelfMessage](README.md#gelfmessage)

***

### GelfOptions

Re-exports [GelfOptions](README.md#gelfoptions)

***

### GenreLabel

Re-exports [GenreLabel](generated.md#genrelabel)

***

### GenreLabelPiece

Re-exports [GenreLabelPiece](generated.md#genrelabelpiece)

***

### GrantedContext

Re-exports [GrantedContext](plugin.md#grantedcontext)

***

### GrantedDatabaseTransport

Re-exports [GrantedDatabaseTransport](plugin.md#granteddatabasetransport)

***

### GUEST\_READ\_ONLY\_REPLAY\_PAYLOAD

Re-exports [GUEST_READ_ONLY_REPLAY_PAYLOAD](README.md#guest_read_only_replay_payload)

***

### GUEST\_RECEIPT\_CLAIM\_LOST

Re-exports [GUEST_RECEIPT_CLAIM_LOST](README.md#guest_receipt_claim_lost)

***

### GUEST\_RECEIPT\_PRIOR\_INDEX

Re-exports [GUEST_RECEIPT_PRIOR_INDEX](README.md#guest_receipt_prior_index)

***

### GUEST\_RECEIPT\_RESULT\_LOST

Re-exports [GUEST_RECEIPT_RESULT_LOST](README.md#guest_receipt_result_lost)

***

### GUEST\_RECEIPT\_STUB\_SUFFIX

Re-exports [GUEST_RECEIPT_STUB_SUFFIX](README.md#guest_receipt_stub_suffix)

***

### GUEST\_RECEIPT\_WRAP\_PREFIX

Re-exports [GUEST_RECEIPT_WRAP_PREFIX](README.md#guest_receipt_wrap_prefix)

***

### GUEST\_REPLAY\_PAYLOAD\_MAX\_BYTES

Re-exports [GUEST_REPLAY_PAYLOAD_MAX_BYTES](README.md#guest_replay_payload_max_bytes)

***

### guestBatchIsReadOnly

Re-exports [guestBatchIsReadOnly](README.md#guestbatchisreadonly)

***

### guestReceiptFinalizeStatements

Re-exports [guestReceiptFinalizeStatements](README.md#guestreceiptfinalizestatements)

***

### guestReplayPayload

Re-exports [guestReplayPayload](README.md#guestreplaypayload)

***

### gzip

Re-exports [gzip](README.md#gzip)

***

### HealthOk

Re-exports [HealthOk](generated.md#healthok)

***

### hecBody

Re-exports [hecBody](README.md#hecbody)

***

### HecEvent

Re-exports [HecEvent](README.md#hecevent)

***

### hecEvents

Re-exports [hecEvents](README.md#hecevents)

***

### HecOptions

Re-exports [HecOptions](README.md#hecoptions)

***

### HOST\_MIN\_STATEMENTS

Re-exports [HOST_MIN_STATEMENTS](README.md#host_min_statements)

***

### HostWebSocket

Re-exports [HostWebSocket](env.md#hostwebsocket)

***

### HtmlElement

Re-exports [HtmlElement](README.md#htmlelement)

***

### HtmlNode

Re-exports [HtmlNode](README.md#htmlnode)

***

### HtmlText

Re-exports [HtmlText](README.md#htmltext)

***

### identifier

Re-exports [identifier](README.md#identifier)

***

### Identifier

Re-exports [Identifier](generated.md#identifier)

***

### IdentifierScheme

Re-exports [IdentifierScheme](abi.md#identifierscheme)

***

### IncomingWebhookRequest

Re-exports [IncomingWebhookRequest](env.md#incomingwebhookrequest)

***

### IngressEntrypoint

Re-exports [IngressEntrypoint](plugin.md#ingressentrypoint)

***

### IngressHealth

Re-exports [IngressHealth](generated.md#ingresshealth-1)

***

### IngressStarted

Re-exports [IngressStarted](generated.md#ingressstarted)

***

### Instant

Re-exports [Instant](plugin.md#instant)

***

### Invocation

Re-exports [Invocation](generated.md#invocation)

***

### invocationOf

Re-exports [invocationOf](plugin.md#invocationof)

***

### isValidFetchKey

Re-exports [isValidFetchKey](README.md#isvalidfetchkey)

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

### jobOutcomeFor

Re-exports [jobOutcomeFor](plugin.md#joboutcomefor)

***

### JobOutcomeRecord

Re-exports [JobOutcomeRecord](plugin.md#joboutcomerecord)

***

### JobRetryOptions

Re-exports [JobRetryOptions](plugin.md#jobretryoptions)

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

### KvListKeyBinding

Re-exports [KvListKeyBinding](env.md#kvlistkeybinding)

***

### KvListOptionsBinding

Re-exports [KvListOptionsBinding](env.md#kvlistoptionsbinding)

***

### KvListResultBinding

Re-exports [KvListResultBinding](env.md#kvlistresultbinding)

***

### KvNamespaceBinding

Re-exports [KvNamespaceBinding](env.md#kvnamespacebinding)

***

### KvPutOptionsBinding

Re-exports [KvPutOptionsBinding](env.md#kvputoptionsbinding)

***

### KvValueType

Re-exports [KvValueType](env.md#kvvaluetype)

***

### KvValueWithMetadata

Re-exports [KvValueWithMetadata](env.md#kvvaluewithmetadata)

***

### languageRank

Re-exports [languageRank](README.md#languagerank)

***

### LeasedMessage

Re-exports [LeasedMessage](README.md#leasedmessage)

***

### levelName

Re-exports [levelName](README.md#levelname)

***

### LibraryBinding

Re-exports [LibraryBinding](README.md#librarybinding)

***

### LibraryBooks

Re-exports [LibraryBooks](README.md#librarybooks)

***

### LibraryDownloads

Re-exports [LibraryDownloads](README.md#librarydownloads)

***

### LibraryFingerprints

Re-exports [LibraryFingerprints](README.md#libraryfingerprints)

***

### LibraryHoldings

Re-exports [LibraryHoldings](README.md#libraryholdings)

***

### LibraryListings

Re-exports [LibraryListings](README.md#librarylistings)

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

### ListeningSessionsResult

Re-exports [ListeningSessionsResult](generated.md#listeningsessionsresult)

***

### ListOptions

Re-exports [ListOptions](plugin.md#listoptions)

***

### ListPage

Re-exports [ListPage](plugin.md#listpage)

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

### LoginResult

Re-exports [LoginResult](generated.md#loginresult)

***

### LoginStartResult

Re-exports [LoginStartResult](generated.md#loginstartresult)

***

### LogRecordEntry

Re-exports [LogRecordEntry](README.md#logrecordentry)

***

### lokiLabelName

Re-exports [lokiLabelName](README.md#lokilabelname)

***

### LokiOptions

Re-exports [LokiOptions](README.md#lokioptions)

***

### lokiPush

Re-exports [lokiPush](README.md#lokipush-1)

***

### LokiPush

Re-exports [LokiPush](README.md#lokipush)

***

### LokiValue

Re-exports [LokiValue](README.md#lokivalue)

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

### MAX\_ENTITY\_PAGE

Re-exports [MAX_ENTITY_PAGE](README.md#max_entity_page)

***

### MAX\_EVENT\_PAYLOAD\_BYTES

Re-exports [MAX_EVENT_PAYLOAD_BYTES](abi.md#max_event_payload_bytes)

***

### MAX\_HOST\_KEY\_BYTES

Re-exports [MAX_HOST_KEY_BYTES](README.md#max_host_key_bytes)

***

### MAX\_LIST\_PAGE

Re-exports [MAX_LIST_PAGE](abi.md#max_list_page)

***

### MAX\_OBJECT\_KEY\_BYTES

Re-exports [MAX_OBJECT_KEY_BYTES](README.md#max_object_key_bytes)

***

### MAX\_OBSERVABILITY\_BATCH\_BYTES

Re-exports [MAX_OBSERVABILITY_BATCH_BYTES](abi.md#max_observability_batch_bytes)

***

### MAX\_OBSERVABILITY\_MESSAGE\_BYTES

Re-exports [MAX_OBSERVABILITY_MESSAGE_BYTES](abi.md#max_observability_message_bytes)

***

### MAX\_OBSERVABILITY\_RETRY\_AFTER\_MS

Re-exports [MAX_OBSERVABILITY_RETRY_AFTER_MS](abi.md#max_observability_retry_after_ms)

***

### MAX\_PENDING\_FETCH\_STREAMS

Re-exports [MAX_PENDING_FETCH_STREAMS](README.md#max_pending_fetch_streams)

***

### MAX\_PERSONAL\_STATE\_BATCH

Re-exports [MAX_PERSONAL_STATE_BATCH](abi.md#max_personal_state_batch)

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

### MAX\_REVIEW\_TEXT\_BYTES

Re-exports [MAX_REVIEW_TEXT_BYTES](abi.md#max_review_text_bytes)

***

### MAX\_REVIEW\_TITLE\_BYTES

Re-exports [MAX_REVIEW_TITLE_BYTES](abi.md#max_review_title_bytes)

***

### MAX\_SCALAR\_BYTES

Re-exports [MAX_SCALAR_BYTES](abi.md#max_scalar_bytes)

***

### MAX\_STREAM\_WINDOW\_BYTES

Re-exports [MAX_STREAM_WINDOW_BYTES](abi.md#max_stream_window_bytes)

***

### MAX\_TAIL\_ITEM\_LOGS

Re-exports [MAX_TAIL_ITEM_LOGS](README.md#max_tail_item_logs)

***

### MAX\_TCP\_FRAME\_PAYLOAD

Re-exports [MAX_TCP_FRAME_PAYLOAD](README.md#max_tcp_frame_payload)

***

### MAX\_TLS\_FAILURE\_REASON\_BYTES

Re-exports [MAX_TLS_FAILURE_REASON_BYTES](README.md#max_tls_failure_reason_bytes)

***

### MAX\_WRITE\_KEY\_BYTES

Re-exports [MAX_WRITE_KEY_BYTES](db-execute.md#max_write_key_bytes)

***

### MediaDownloadEntrypoint

Re-exports [MediaDownloadEntrypoint](plugin.md#mediadownloadentrypoint)

***

### MediaDownloadParams

Re-exports [MediaDownloadParams](generated.md#mediadownloadparams)

***

### MediaKind

Re-exports [MediaKind](abi.md#mediakind)

***

### MessageParser

Re-exports [MessageParser](README.md#messageparser)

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

### MetadataEntrypoint

Re-exports [MetadataEntrypoint](plugin.md#metadataentrypoint)

***

### MetadataField

Re-exports [MetadataField](abi.md#metadatafield)

***

### MetadataFileParseParams

Re-exports [MetadataFileParseParams](generated.md#metadatafileparseparams)

***

### MetadataFileRecord

Re-exports [MetadataFileRecord](generated.md#metadatafilerecord)

***

### MetadataFileRenderParams

Re-exports [MetadataFileRenderParams](generated.md#metadatafilerenderparams)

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

### METRICS\_WRITE\_CHUNK\_BYTES

Re-exports [METRICS_WRITE_CHUNK_BYTES](README.md#metrics_write_chunk_bytes)

***

### metricsDatasetBinding

Re-exports [metricsDatasetBinding](README.md#metricsdatasetbinding-1)

***

### MetricsDatasetBinding

Re-exports [MetricsDatasetBinding](README.md#metricsdatasetbinding)

***

### metricsWriteBodies

Re-exports [metricsWriteBodies](README.md#metricswritebodies)

***

### MoveManyPage

Re-exports [MoveManyPage](plugin.md#movemanypage)

***

### MoveManyRequest

Re-exports [MoveManyRequest](plugin.md#movemanyrequest)

***

### MoveOptions

Re-exports [MoveOptions](plugin.md#moveoptions)

***

### MoveResult

Re-exports [MoveResult](plugin.md#moveresult)

***

### NAME\_SEPARATOR

Re-exports [NAME_SEPARATOR](README.md#name_separator)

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

### NamedQueue

Re-exports [NamedQueue](plugin.md#namedqueue)

***

### NamedSockets

Re-exports [NamedSockets](plugin.md#namedsockets)

***

### NetworkGrant

Re-exports [NetworkGrant](generated.md#networkgrant)

***

### NO\_FEED\_CURSOR

Re-exports [NO_FEED_CURSOR](README.md#no_feed_cursor)

***

### normalizeIdentifier

Re-exports [normalizeIdentifier](README.md#normalizeidentifier)

***

### normalizeLanguage

Re-exports [normalizeLanguage](README.md#normalizelanguage)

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

### NotificationQueue

Re-exports [NotificationQueue](README.md#notificationqueue)

***

### NotificationSeverity

Re-exports [NotificationSeverity](abi.md#notificationseverity)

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

### NotifyRecipientResult

Re-exports [NotifyRecipientResult](generated.md#notifyrecipientresult)

***

### NotifyReport

Re-exports [NotifyReport](env.md#notifyreport)

***

### NotifyReported

Re-exports [NotifyReported](generated.md#notifyreported)

***

### NotifySendParams

Re-exports [NotifySendParams](generated.md#notifysendparams)

***

### NotifySendResult

Re-exports [NotifySendResult](env.md#notifysendresult)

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

### ObjectChange

Re-exports [ObjectChange](plugin.md#objectchange)

***

### ObjectInfo

Re-exports [ObjectInfo](plugin.md#objectinfo)

***

### ObjectMetadata

Re-exports [ObjectMetadata](plugin.md#objectmetadata)

***

### ObjectPage

Re-exports [ObjectPage](README.md#objectpage)

***

### ObjectStore

Re-exports [ObjectStore](README.md#objectstore)

***

### ObjectStoreDestination

Re-exports [ObjectStoreDestination](README.md#objectstoredestination)

***

### ObjectWrite

Re-exports [ObjectWrite](README.md#objectwrite)

***

### OBSERVABILITY\_DATA\_POINT\_EVENT

Re-exports [OBSERVABILITY_DATA_POINT_EVENT](abi.md#observability_data_point_event)

***

### ObservabilityBatch

Re-exports [ObservabilityBatch](generated.md#observabilitybatch)

***

### ObservabilityDestinationEntrypoint

Re-exports [ObservabilityDestinationEntrypoint](plugin.md#observabilitydestinationentrypoint)

***

### observabilityOutcome

Re-exports [observabilityOutcome](plugin.md#observabilityoutcome)

***

### ObservabilityOutcome

Re-exports [ObservabilityOutcome](generated.md#observabilityoutcome)

***

### ObservabilityPartial

Re-exports [ObservabilityPartial](generated.md#observabilitypartial)

***

### ObservabilityQuery

Re-exports [ObservabilityQuery](generated.md#observabilityquery)

***

### ObservabilityRetry

Re-exports [ObservabilityRetry](generated.md#observabilityretry)

***

### ObservabilityRows

Re-exports [ObservabilityRows](generated.md#observabilityrows)

***

### OidcClientTemplate

Re-exports [OidcClientTemplate](generated.md#oidcclienttemplate)

***

### OidcEntrypoint

Re-exports [OidcEntrypoint](plugin.md#oidcentrypoint)

***

### orderChanges

Re-exports [orderChanges](README.md#orderchanges)

***

### OriginBinding

Re-exports [OriginBinding](README.md#originbinding)

***

### OriginConnectOptions

Re-exports [OriginConnectOptions](README.md#originconnectoptions)

***

### OriginConnectResult

Re-exports [OriginConnectResult](README.md#originconnectresult)

***

### OriginConnectTransportReply

Re-exports [OriginConnectTransportReply](README.md#originconnecttransportreply)

***

### OriginFetchOptions

Re-exports [OriginFetchOptions](README.md#originfetchoptions)

***

### OriginTransport

Re-exports [OriginTransport](README.md#origintransport)

***

### OriginTransportReply

Re-exports [OriginTransportReply](README.md#origintransportreply)

***

### OriginTransportResponse

Re-exports [OriginTransportResponse](README.md#origintransportresponse)

***

### OTLP\_JSON\_CONTENT\_TYPE

Re-exports [OTLP_JSON_CONTENT_TYPE](README.md#otlp_json_content_type)

***

### OTLP\_PROTOBUF\_CONTENT\_TYPE

Re-exports [OTLP_PROTOBUF_CONTENT_TYPE](README.md#otlp_protobuf_content_type)

***

### otlpOutcome

Re-exports [otlpOutcome](README.md#otlpoutcome)

***

### OtlpPartialSuccess

Re-exports [OtlpPartialSuccess](README.md#otlppartialsuccess)

***

### outcomeFromNetworkError

Re-exports [outcomeFromNetworkError](README.md#outcomefromnetworkerror)

***

### outcomeFromOtlpResponse

Re-exports [outcomeFromOtlpResponse](README.md#outcomefromotlpresponse)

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

### ParsedChange

Re-exports [ParsedChange](README.md#parsedchange)

***

### parseHostKey

Re-exports [parseHostKey](README.md#parsehostkey)

***

### parseHtml

Re-exports [parseHtml](README.md#parsehtml)

***

### parsePartialSuccess

Re-exports [parsePartialSuccess](README.md#parsepartialsuccess)

***

### parseQueueCursor

Re-exports [parseQueueCursor](README.md#parsequeuecursor)

***

### parseRecords

Re-exports [parseRecords](README.md#parserecords)

***

### parseRetryAfter

Re-exports [parseRetryAfter](README.md#parseretryafter)

***

### parseSelector

Re-exports [parseSelector](README.md#parseselector)

***

### parseTailItems

Re-exports [parseTailItems](README.md#parsetailitems)

***

### parseTcpAddress

Re-exports [parseTcpAddress](README.md#parsetcpaddress)

***

### PassageKind

Re-exports [PassageKind](abi.md#passagekind)

***

### PatronsBinding

Re-exports [PatronsBinding](README.md#patronsbinding)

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

### PLUGIN\_MIGRATION\_APPLY\_OVERHEAD

Re-exports [PLUGIN_MIGRATION_APPLY_OVERHEAD](README.md#plugin_migration_apply_overhead)

***

### PluginCapabilities

Re-exports [PluginCapabilities](generated.md#plugincapabilities)

***

### PluginDescribe

Re-exports [PluginDescribe](plugin.md#plugindescribe)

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

### PreparedStatement

Re-exports [PreparedStatement](db-execute.md#preparedstatement)

***

### PricedRecord

Re-exports [PricedRecord](generated.md#pricedrecord)

***

### PRODUCT\_API\_VERSION

Re-exports [PRODUCT_API_VERSION](abi.md#product_api_version)

***

### ProgressActivity

Re-exports [ProgressActivity](README.md#progressactivity)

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

### ProvisioningEntrypoint

Re-exports [ProvisioningEntrypoint](plugin.md#provisioningentrypoint)

***

### ProvisionRequest

Re-exports [ProvisionRequest](generated.md#provisionrequest)

***

### PublishEvent

Re-exports [PublishEvent](env.md#publishevent)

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

### PurchaseHintsParams

Re-exports [PurchaseHintsParams](generated.md#purchasehintsparams)

***

### PutResult

Re-exports [PutResult](plugin.md#putresult)

***

### QualityOffersParams

Re-exports [QualityOffersParams](generated.md#qualityoffersparams)

***

### QualityOffersResult

Re-exports [QualityOffersResult](generated.md#qualityoffersresult)

***

### QUEUE\_LEASE\_MS

Re-exports [QUEUE_LEASE_MS](README.md#queue_lease_ms)

***

### QueueBatch

Re-exports [QueueBatch](plugin.md#queuebatch)

***

### queueBatchResults

Re-exports [queueBatchResults](plugin.md#queuebatchresults)

***

### QueueBinding

Re-exports [QueueBinding](env.md#queuebinding)

***

### QueueFeed

Re-exports [QueueFeed](README.md#queuefeed)

***

### QueueFeedOptions

Re-exports [QueueFeedOptions](README.md#queuefeedoptions)

***

### QueueMessage

Re-exports [QueueMessage](plugin.md#queuemessage)

***

### QueueOutcome

Re-exports [QueueOutcome](plugin.md#queueoutcome)

***

### QueueRetryOptions

Re-exports [QueueRetryOptions](plugin.md#queueretryoptions)

***

### QueueSendBatchEntry

Re-exports [QueueSendBatchEntry](env.md#queuesendbatchentry)

***

### QueueSendOptions

Re-exports [QueueSendOptions](env.md#queuesendoptions)

***

### RatingsActivity

Re-exports [RatingsActivity](README.md#ratingsactivity)

***

### RatingScale

Re-exports [RatingScale](generated.md#ratingscale-1)

***

### RatingScaleKind

Re-exports [RatingScaleKind](abi.md#ratingscalekind)

***

### rawStreamCeiling

Re-exports [rawStreamCeiling](README.md#rawstreamceiling)

***

### ReadFeedParams

Re-exports [ReadFeedParams](generated.md#readfeedparams)

***

### ReadingStatus

Re-exports [ReadingStatus](abi.md#readingstatus)

***

### readKeyed

Re-exports [readKeyed](README.md#readkeyed)

***

### ReadOptions

Re-exports [ReadOptions](plugin.md#readoptions)

***

### ReadPersonalStateParams

Re-exports [ReadPersonalStateParams](generated.md#readpersonalstateparams)

***

### ReadPersonalStateResult

Re-exports [ReadPersonalStateResult](generated.md#readpersonalstateresult)

***

### ReadResult

Re-exports [ReadResult](plugin.md#readresult)

***

### Received

Re-exports [Received](README.md#received)

***

### RecordsDocument

Re-exports [RecordsDocument](README.md#recordsdocument)

***

### recordTime

Re-exports [recordTime](README.md#recordtime)

***

### RecordValue

Re-exports [RecordValue](README.md#recordvalue)

***

### RefreshCredentialsParams

Re-exports [RefreshCredentialsParams](generated.md#refreshcredentialsparams)

***

### RefreshCredentialsResult

Re-exports [RefreshCredentialsResult](generated.md#refreshcredentialsresult)

***

### RelayFrame

Re-exports [RelayFrame](README.md#relayframe)

***

### RelayFrameDecoder

Re-exports [RelayFrameDecoder](README.md#relayframedecoder)

***

### RemoteLibraryEntrypoint

Re-exports [RemoteLibraryEntrypoint](plugin.md#remotelibraryentrypoint)

***

### requireDisjointPrefixes

Re-exports [requireDisjointPrefixes](README.md#requiredisjointprefixes)

***

### requirePluginMigrationApplyFits

Re-exports [requirePluginMigrationApplyFits](README.md#requirepluginmigrationapplyfits)

***

### requirePluginMigrationRegistration

Re-exports [requirePluginMigrationRegistration](README.md#requirepluginmigrationregistration)

***

### responseValidator

Re-exports [responseValidator](README.md#responsevalidator)

***

### resumableBody

Re-exports [resumableBody](README.md#resumablebody)

***

### RetryOptions

Re-exports [RetryOptions](plugin.md#retryoptions)

***

### RetryToken

Re-exports [RetryToken](db-execute.md#retrytoken)

***

### ReviewsActivity

Re-exports [ReviewsActivity](README.md#reviewsactivity)

***

### RevokeAccountParams

Re-exports [RevokeAccountParams](generated.md#revokeaccountparams)

***

### runAdapterBatch

Re-exports [runAdapterBatch](README.md#runadapterbatch)

***

### sampleUrl

Re-exports [sampleUrl](README.md#sampleurl)

***

### SCAN\_DELTA\_RETENTION\_SECONDS

Re-exports [SCAN_DELTA_RETENTION_SECONDS](README.md#scan_delta_retention_seconds)

***

### SCAN\_STATE\_BINDING

Re-exports [SCAN_STATE_BINDING](README.md#scan_state_binding)

***

### ScanBook

Re-exports [ScanBook](generated.md#scanbook)

***

### ScanDelta

Re-exports [ScanDelta](README.md#scandelta)

***

### scanDeltaMigrations

Re-exports [scanDeltaMigrations](README.md#scandeltamigrations)

***

### scanDeltaMigrationsFor

Re-exports [scanDeltaMigrationsFor](README.md#scandeltamigrationsfor)

***

### ScanLibraryParams

Re-exports [ScanLibraryParams](generated.md#scanlibraryparams)

***

### scanPage

Re-exports [scanPage](README.md#scanpage)

***

### ScanPage

Re-exports [ScanPage](generated.md#scanpage)

***

### ScanParams

Re-exports [ScanParams](generated.md#scanparams)

***

### ScheduledFire

Re-exports [ScheduledFire](plugin.md#scheduledfire)

***

### schemaMigrationOp

Re-exports [schemaMigrationOp](plugin.md#schemamigrationop)

***

### SearchCatalogParams

Re-exports [SearchCatalogParams](generated.md#searchcatalogparams)

***

### SecureTransport

Re-exports [SecureTransport](README.md#securetransport-1)

***

### Selector

Re-exports [Selector](README.md#selector)

***

### seriesEntries

Re-exports [seriesEntries](README.md#seriesentries)

***

### SeriesEntry

Re-exports [SeriesEntry](generated.md#seriesentry)

***

### SettingNetworkGrant

Re-exports [SettingNetworkGrant](generated.md#settingnetworkgrant)

***

### shouldSkipRemainingGuestWork

Re-exports [shouldSkipRemainingGuestWork](README.md#shouldskipremainingguestwork)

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

### SocketAutoResponsePair

Re-exports [SocketAutoResponsePair](env.md#socketautoresponsepair)

***

### SocketConnectOptions

Re-exports [SocketConnectOptions](env.md#socketconnectoptions)

***

### SocketHeartbeatOptions

Re-exports [SocketHeartbeatOptions](env.md#socketheartbeatoptions)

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

### splitDisplayNames

Re-exports [splitDisplayNames](README.md#splitdisplaynames)

***

### STAGE\_FOLDER

Re-exports [STAGE_FOLDER](README.md#stage_folder)

***

### stageKey

Re-exports [stageKey](README.md#stagekey)

***

### STARTTLS\_HOST\_SUFFIX

Re-exports [STARTTLS_HOST_SUFFIX](README.md#starttls_host_suffix)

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

### StoredObject

Re-exports [StoredObject](README.md#storedobject)

***

### StorefrontEntrypoint

Re-exports [StorefrontEntrypoint](plugin.md#storefrontentrypoint)

***

### StorePage

Re-exports [StorePage](README.md#storepage)

***

### STREAM\_COPY\_COMMAND

Re-exports [STREAM_COPY_COMMAND](README.md#stream_copy_command)

***

### STREAM\_FRAME\_TARGET\_BYTES

Re-exports [STREAM_FRAME_TARGET_BYTES](README.md#stream_frame_target_bytes)

***

### streamCopy

Re-exports [streamCopy](README.md#streamcopy)

***

### streamCopyCommitToken

Re-exports [streamCopyCommitToken](README.md#streamcopycommittoken)

***

### StreamCopySpec

Re-exports [StreamCopySpec](README.md#streamcopyspec)

***

### StreamedFetch

Re-exports [StreamedFetch](README.md#streamedfetch)

***

### StreamedFrames

Re-exports [StreamedFrames](README.md#streamedframes)

***

### StreamedFramesSource

Re-exports [StreamedFramesSource](README.md#streamedframessource)

***

### StreamedStatement

Re-exports [StreamedStatement](README.md#streamedstatement)

***

### streamsIncrementally

Re-exports [streamsIncrementally](README.md#streamsincrementally)

***

### streamsResults

Re-exports [streamsResults](README.md#streamsresults)

***

### SYSLOG\_DEFAULT\_MAX\_BYTES

Re-exports [SYSLOG_DEFAULT_MAX_BYTES](README.md#syslog_default_max_bytes)

***

### SYSLOG\_DEFAULT\_SD\_ID

Re-exports [SYSLOG_DEFAULT_SD_ID](README.md#syslog_default_sd_id)

***

### SYSLOG\_MIN\_MAX\_BYTES

Re-exports [SYSLOG_MIN_MAX_BYTES](README.md#syslog_min_max_bytes)

***

### syslogFrame

Re-exports [syslogFrame](README.md#syslogframe)

***

### syslogLine

Re-exports [syslogLine](README.md#syslogline)

***

### SyslogOptions

Re-exports [SyslogOptions](README.md#syslogoptions)

***

### syslogSdName

Re-exports [syslogSdName](README.md#syslogsdname)

***

### syslogSeverity

Re-exports [syslogSeverity](README.md#syslogseverity)

***

### syslogTimestamp

Re-exports [syslogTimestamp](README.md#syslogtimestamp)

***

### TAIL\_HOST\_SCRIPT\_NAME

Re-exports [TAIL_HOST_SCRIPT_NAME](README.md#tail_host_script_name)

***

### TailEvent

Re-exports [TailEvent](README.md#tailevent)

***

### TailEventKind

Re-exports [TailEventKind](README.md#taileventkind-1)

***

### TailException

Re-exports [TailException](README.md#tailexception)

***

### TailItem

Re-exports [TailItem](README.md#tailitem)

***

### TailLog

Re-exports [TailLog](README.md#taillog)

***

### TailOutcome

Re-exports [TailOutcome](README.md#tailoutcome)

***

### TailValue

Re-exports [TailValue](README.md#tailvalue)

***

### TcpConnect

Re-exports [TcpConnect](README.md#tcpconnect)

***

### TcpDial

Re-exports [TcpDial](README.md#tcpdial)

***

### TcpSocket

Re-exports [TcpSocket](README.md#tcpsocket)

***

### TcpSocketAddress

Re-exports [TcpSocketAddress](README.md#tcpsocketaddress)

***

### TcpSocketInfo

Re-exports [TcpSocketInfo](README.md#tcpsocketinfo)

***

### TcpSocketOptions

Re-exports [TcpSocketOptions](README.md#tcpsocketoptions)

***

### toBridgeJson

Re-exports [toBridgeJson](plugin.md#tobridgejson)

***

### translateForObjectStore

Re-exports [translateForObjectStore](README.md#translateforobjectstore)

***

### TRIGGER\_FAMILIES

Re-exports [TRIGGER_FAMILIES](plugin.md#trigger_families)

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

### valueText

Re-exports [valueText](README.md#valuetext)

***

### WantedTitle

Re-exports [WantedTitle](generated.md#wantedtitle)

***

### WantedTitles

Re-exports [WantedTitles](generated.md#wantedtitles-1)

***

### WebhookDeliveredEvent

Re-exports [WebhookDeliveredEvent](env.md#webhookdeliveredevent)

***

### WebhookMessage

Re-exports [WebhookMessage](env.md#webhookmessage)

***

### WebhookPullOptions

Re-exports [WebhookPullOptions](env.md#webhookpulloptions)

***

### WebhookPullResult

Re-exports [WebhookPullResult](env.md#webhookpullresult)

***

### webhookQueue

Re-exports [webhookQueue](README.md#webhookqueue)

***

### WebhooksBinding

Re-exports [WebhooksBinding](env.md#webhooksbinding)

***

### wireDataPoint

Re-exports [wireDataPoint](README.md#wiredatapoint-1)

***

### WireDataPoint

Re-exports [WireDataPoint](README.md#wiredatapoint)

***

### WireDataPointValue

Re-exports [WireDataPointValue](README.md#wiredatapointvalue)

***

### WireQueueBatch

Re-exports [WireQueueBatch](plugin.md#wirequeuebatch)

***

### WishlistActivity

Re-exports [WishlistActivity](README.md#wishlistactivity)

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

### writeCondition

Re-exports [writeCondition](README.md#writecondition-1)

***

### WriteCondition

Re-exports [WriteCondition](README.md#writecondition)

***

### WriteOptions

Re-exports [WriteOptions](plugin.md#writeoptions)

***

### WritePersonalStateParams

Re-exports [WritePersonalStateParams](generated.md#writepersonalstateparams)

***

### WritePersonalStateResult

Re-exports [WritePersonalStateResult](generated.md#writepersonalstateresult)

***

### WriteProgress

Re-exports [WriteProgress](db-execute.md#writeprogress)

***

### WrittenObject

Re-exports [WrittenObject](README.md#writtenobject)
