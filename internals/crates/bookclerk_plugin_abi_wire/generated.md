# bookclerk_plugin_abi_wire::generated

GENERATED FILE - do not edit. Run `python3 scripts/gen-plugin-abi.py --write` after changing crates/bookclerk-plugin-abi/schema/plugin.capnp.

Rust projection of the `rust-generated` section of `plugin.capnp`: owned
DTOs for every typed method payload plus `write_*` / `read_*` codecs over
the capnpc builders and readers. `$optional` scalars are `Option<T>`
(wire zero value = `None`); `{ ok, err }` reply unions are
`Result<T, PluginError>`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`EventConsumerSpec`](#eventconsumerspec) | struct | One declared event consumer: a `\[\[events.consumers\]\]` row the default entrypoint's `event(batch)` handler accepts. |
| [`PluginCapabilities`](#plugincapabilities) | struct | Typed capability declaration returned by `describe()`. The host compares it with `plugin.toml` and the operator grant; widening is rejected at spawn. |
| [`CatalogCapabilities`](#catalogcapabilities) | struct | Catalog behaviours a storefront declares in `describe()`. Catalog search reads them instead of special-casing plugin ids; every flag defaults to false, so a guest that says nothing keeps the plain behaviour. |
| [`RatingScale`](#ratingscale) | struct | The scale a store rates titles on. |
| [`PersonalTitleRef`](#personaltitleref) | struct | One title the host asks a store about by its identifiers (`PersonalMatch.identifiers`, or a wish on a store with `CatalogCapabilities.wantedTitles`). |
| [`Brand`](#brand) | struct | Portal brand crossing the RPC boundary. Distinct from `plugin.toml` `logo`: `iconUrl` is the live URL or data URI the SPA renders. |
| [`ConfigOption`](#configoption) | struct | One discoverable config option group advertised for sources. |
| [`ConfigOptionValue`](#configoptionvalue) | struct | One selectable value under a `ConfigOption`. |
| [`CliSchema`](#clischema) | struct | Declared plugin CLI surface (`PluginCli.describe` / `describe().cli`). |
| [`CliCommandSpec`](#clicommandspec) | struct | One plugin CLI command under `CliSchema`. |
| [`CliArgSpec`](#cliargspec) | struct | One CLI argument or flag under a `CliCommandSpec`. |
| [`CliArg`](#cliarg) | struct | One named argument value passed to `PluginCli.invoke`. |
| [`CliInvokeParams`](#cliinvokeparams) | struct | Params of `PluginCli.invoke`. |
| [`CliInvokeResult`](#cliinvokeresult) | struct | Result of `PluginCli.invoke`. |
| [`DatabaseAdapterConfig`](#databaseadapterconfig) | struct | Author-facing database adapter configuration carried in `DatabaseContext.adapter`. This is the generic bootstrap mechanism for third-party adapters: the operator's granted `\[database.<id>\]` table plus the scoped writable data dir. First-party host-managed adapters receive host-private connect params in `DatabaseContext.config` instead. |
| [`DiagnoseResult`](#diagnoseresult) | struct | Operator-facing diagnostic lines printed by `bookclerk plugins diagnose`. |
| [`SourceAccount`](#sourceaccount) | struct | Source account metadata returned from login and stored by the host. |
| [`LoginParams`](#loginparams) | struct | Params of `ContentSource.login` and `ContentSource.loginStart`. Password sources fill email/password; OAuth sources use callback / external fields. There is no files-dir root or library DB path -- only `pluginDataDir`. |
| [`SignInOffer`](#signinoffer) | struct | The host's offer for one browser sign-in (`LoginParams.signIn`). |
| [`SignInRequest`](#signinrequest) | struct | One browser request under `SignInOffer.path`, for `ContentSource.loginRequest`. |
| [`SignInResponse`](#signinresponse) | struct | The guest's answer to one `SignInRequest`. |
| [`SignInForm`](#signinform) | struct | A sign-in form the host writes for the guest (`SignInResponse.form`). Every text is plain text of at most `maxSignInFormTextBytes`, never HTML. |
| [`SignInField`](#signinfield) | struct | One field of a `SignInForm`. |
| [`SignInFieldOption`](#signinfieldoption) | struct | One choice of a `SignInField`. |
| [`LoginResult`](#loginresult) | struct | Result of `ContentSource.login` / `loginComplete`: account metadata plus opaque credentials for the host to seal into `encrypted_secrets` (`provider = plugin id`). Guests never write secrets into the library DB. |
| [`LoginStartResult`](#loginstartresult) | struct | Result of `ContentSource.loginStart` (interactive OAuth). The person opens `url`; the host forwards each request under `LoginParams.signIn.path` to `loginRequest` with `sessionId`, and `loginComplete` later uses it too. |
| [`LoginCompleteParams`](#logincompleteparams) | struct | Params of `ContentSource.loginComplete`. |
| [`AccountCredential`](#accountcredential) | struct | Host-sealed credentials for one account, delivered on `scan`. |
| [`ScanParams`](#scanparams) | struct | Params of `ContentSource.scan`: one page of one account's scan pass. The host injects that account's sealed credentials so the plugin does not need a private credential store under `pluginDataDir`, and drives the pass page by page: the first call of a pass sends an empty `cursor`, every later call echoes the previous page's `nextCursor`. |
| [`MediaSupport`](#mediasupport) | struct | Media a plugin works with, declared in `describe()` and in the manifest's `\[media\]` table. Required for plugins that export the storefront or metadata entrypoint: the host refuses to spawn one whose `workKinds` or `lists` is empty, holds `unspecified`, or is wider than its manifest, and refuses any record whose kinds fall outside the declaration. |
| [`Identifier`](#identifier) | struct | One external identifier a storefront or metadata provider reports. |
| [`Credit`](#credit) | struct | One credited contributor. Credits are listed in billing order. |
| [`GenreLabelPiece`](#genrelabelpiece) | struct | One piece of a genre label path, as the source names it. |
| [`GenreLabel`](#genrelabel) | struct | One genre label as the source gives it. A store with a category tree sends the whole ladder, broadest first ("Science Fiction & Fantasy" > "Fantasy" > "Epic"); a flat tag is a one-piece path. Plugins split combined strings into labels but never map them: the host matches every label to the library's genre vocabulary (docs/adr/genre-vocabulary.md). |
| [`SeriesEntry`](#seriesentry) | struct | A work's place in one series. |
| [`ScanBook`](#scanbook) | struct | One library title returned by `ContentSource.scan`. The host forces `source` to the plugin id and, until the library stores works, expressions and editions, maps the record onto one flat library row. |
| [`ScanPage`](#scanpage) | struct | One page of an account's scan pass, the result of `ContentSource.scan`. A pass is the run of pages from an empty `cursor` to the page whose `nextCursor` is empty; `syncToken` and `complete` are read from that last page only. A guest that does not page answers the first call with every title, an empty `nextCursor` and `complete = true`. |
| [`FetchOptions`](#fetchoptions) | struct | Fetch-relevant acquire knobs the host forwards so external load matches in-process. Packaging / naming knobs stay host-side. |
| [`FetchTitleParams`](#fetchtitleparams) | struct | Params of `ContentSource.fetchTitle`. The plugin answers with plain (DRM-free) streams, which the host drains into its own work folder. The host injects credentials; guests must not open `library.db` or `master.key`. |
| [`AccountPermissionGrant`](#accountpermissiongrant) | struct | One outside service an account's owner allows (`FetchTitleParams.accountPermissions`). |
| [`FetchResume`](#fetchresume) | struct | How far an earlier attempt got with one file (`FetchTitleParams.resume`). |
| [`ChapterMarker`](#chaptermarker) | struct | One chapter marker of a fetched title. |
| [`SourceAccounts`](#sourceaccounts) | struct | Success payload of `ContentSource.listAccounts`. |
| [`SearchCatalogParams`](#searchcatalogparams) | struct | Params of `ContentSource.searchCatalog`. |
| [`ExpandCandidatesParams`](#expandcandidatesparams) | struct | Params of `ContentSource.expandCandidates`. Seed fields identify a known title; the guest returns related catalog hits. |
| [`PurchaseHintParams`](#purchasehintparams) | struct | Params of `ContentSource.purchaseHint`. At least one identity field (`productId` / `asin` / `isbn` / title+authors) should be set; guests may return `invalid_params` when none are usable. |
| [`ListDealsParams`](#listdealsparams) | struct | Params of `ContentSource.listDeals`. |
| [`CatalogDetailParams`](#catalogdetailparams) | struct | Params of `ContentSource.catalogDetail`. |
| [`RevokeAccountParams`](#revokeaccountparams) | struct | Params of `ContentSource.revokeAccount`. The host sends the credentials it is about to delete so the guest can sign the device out at the store. |
| [`CatalogHit`](#cataloghit) | struct | One catalog / candidate hit returned by `searchCatalog`, `expandCandidates`, `listDeals`, and `catalogDetail`. |
| [`CatalogHits`](#cataloghits) | struct | Success payload of the catalog list methods. |
| [`CatalogDetail`](#catalogdetail) | struct | Success payload of `ContentSource.catalogDetail`. |
| [`ListSeriesParams`](#listseriesparams) | struct | Params of `ContentSource.listSeries`. |
| [`ListContributorParams`](#listcontributorparams) | struct | Params of `ContentSource.listContributor`. |
| [`EntityProfile`](#entityprofile) | struct | What a store says about a series or contributor itself. |
| [`EntityListing`](#entitylisting) | struct | Success payload of `listSeries` and `listContributor`. |
| [`FeedAttribution`](#feedattribution) | struct | Who publishes a feed's list, as its shelf credits it. |
| [`FeedDescriptor`](#feeddescriptor) | struct | One feed a storefront offers. |
| [`FeedList`](#feedlist) | struct | Success payload of `listFeeds`. |
| [`ReadFeedParams`](#readfeedparams) | struct | Params of `ContentSource.readFeed`. |
| [`FeedEntry`](#feedentry) | struct | One book on a feed. |
| [`FeedPage`](#feedpage) | struct | Success payload of `readFeed`. |
| [`PurchaseHint`](#purchasehint) | struct | Purchase hint for SPA / CLI purchase deep-links. |
| [`PurchaseHintResult`](#purchasehintresult) | struct | Success payload of `ContentSource.purchaseHint`. |
| [`PricedRecord`](#pricedrecord) | struct | One priced listing returned by a title search. |
| [`PurchaseHintsParams`](#purchasehintsparams) | struct | Params of `ContentSource.purchaseHints`: the titles to price together. |
| [`PurchaseHintsResult`](#purchasehintsresult) | struct | Success payload of `ContentSource.purchaseHints`. |
| [`QualityOffer`](#qualityoffer) | struct | The stream one account would download for a title today. |
| [`QualityOffersParams`](#qualityoffersparams) | struct | Params of `ContentSource.qualityOffers`: the titles one account holds. |
| [`TitleQualityOffer`](#titlequalityoffer) | struct | One title's answer in `QualityOffersResult`. |
| [`QualityOffersResult`](#qualityoffersresult) | struct | Success payload of `ContentSource.qualityOffers`. |
| [`ScanLibraryParams`](#scanlibraryparams) | struct | Params of `RemoteLibrary.scanLibrary` (remote library sync). |
| [`AuthenticateUserParams`](#authenticateuserparams) | struct | Params of `Oidc.authenticateUser`. |
| [`ExternalUser`](#externaluser) | struct | One external user observed by an integration. The host may mint claim tickets without exposing portal details to the guest. |
| [`EventPollResult`](#eventpollresult) | struct | Success payload of `RemoteLibrary.pollEvents`: signals for the host to kick off workflows. |
| [`ListeningProgress`](#listeningprogress) | struct | One listening-progress row. The host upserts into `listening_progress` tagged with the plugin id; plugins never open the library DB. |
| [`SyncListeningResult`](#synclisteningresult) | struct | Success payload of `RemoteLibrary.syncListening`. |
| [`PluginEvent`](#pluginevent) | struct | Guest-published domain event (`EventPublisher.publish`). The host stamps `eventId`, `source` (the plugin id), and `accountId` from the invocation; guests cannot forge either. |
| [`PublishOk`](#publishok) | struct | Success payload of `EventPublisher.publish`. |
| [`Invocation`](#invocation) | struct | Identity of one `PluginWorker.open` invocation. The host issues ids; guests echo `correlationId` / `causationId` onto published events. |
| [`QueueMessage`](#queuemessage) | struct | One message on a Workers-style queue, delivered by `QueueConsumer.queue`. |
| [`QueueBatch`](#queuebatch) | struct | One `QueueConsumer.queue` delivery: messages from one queue in send order. |
| [`QueueRetry`](#queueretry) | struct | Redeliver a queue message later. |
| [`QueueBatchOk`](#queuebatchok) | struct | Success payload of `QueueConsumer.queue`: exactly one entry per `QueueBatch.messages` entry, in order. A short list is a host-side error and the missing tail is retried. |
| [`QueueSendMessage`](#queuesendmessage) | struct | One message to send through a `\[\[queues.producers\]\]` binding. |
| [`QueueSendOk`](#queuesendok) | struct | Success payload of `QueueProducer.send` / `sendBatch`. |
| [`KvPutOptions`](#kvputoptions) | struct | Expiration and metadata for `KvNamespace.put`. |
| [`KvGetOk`](#kvgetok) | struct | Success payload of `KvNamespace.get`. |
| [`KvPutOk`](#kvputok) | struct | Success payload of `KvNamespace.put`. |
| [`KvDeleteOk`](#kvdeleteok) | struct | Success payload of `KvNamespace.delete`. |
| [`KvListOptions`](#kvlistoptions) | struct | Page request for `KvNamespace.list`. |
| [`KvListKey`](#kvlistkey) | struct | One key on a `KvNamespace.list` page. |
| [`KvListOk`](#kvlistok) | struct | Success payload of `KvNamespace.list`. |
| [`ScheduledController`](#scheduledcontroller) | struct | One fire of a `\[triggers\] crons` schedule (`scheduled(controller)`). |
| [`MetadataLookupParams`](#metadatalookupparams) | struct | Params of `MetadataProvider.lookup`. |
| [`MetadataSearchParams`](#metadatasearchparams) | struct | Params of `MetadataProvider.search`. |
| [`MetadataChaptersParams`](#metadatachaptersparams) | struct | Params of `MetadataProvider.chapters`. |
| [`MetadataRecord`](#metadatarecord) | struct | One edition as a metadata provider describes it: the same structured fields as `CatalogHit`, without store pricing. |
| [`MetadataRecords`](#metadatarecords) | struct | Success payload of `MetadataProvider.lookup` / `search`. |
| [`MetadataChapter`](#metadatachapter) | struct | One chapter in a provider's chapter layout. Chapters are listed in pre-order: a chapter with `depth` n + 1 is nested under the nearest earlier chapter with `depth` n. |
| [`MetadataChapters`](#metadatachapters) | struct | Success payload of `MetadataProvider.chapters`. |
| [`MetadataEditionsParams`](#metadataeditionsparams) | struct | Params of `MetadataProvider.editions`. |
| [`MetadataEditionGroup`](#metadataeditiongroup) | struct | What a provider knows about the work one asked identifier belongs to. |
| [`MetadataEditions`](#metadataeditions) | struct | Success payload of `MetadataProvider.editions`. |
| [`MetadataPassagesParams`](#metadatapassagesparams) | struct | Params of `MetadataProvider.passages`. |
| [`MetadataPassage`](#metadatapassage) | struct | One passage of free-licensed text about a work, with what its licence needs to credit it. |
| [`MetadataPassages`](#metadatapassages) | struct | Success payload of `MetadataProvider.passages`. |
| [`PersonId`](#personid) | struct | One id a store or catalog gives a person. |
| [`MetadataPersonParams`](#metadatapersonparams) | struct | Params of `MetadataProvider.person`. |
| [`PersonBiography`](#personbiography) | struct | One biography of a person, with what its credit line needs. |
| [`PersonPicture`](#personpicture) | struct | One picture of a person, with what its credit line needs. |
| [`MetadataPerson`](#metadataperson) | struct | Success payload of `MetadataProvider.person`. |
| [`MediaDownloadParams`](#mediadownloadparams) | struct | Params of `MediaDownloader.downloadMedia`. |
| [`DownloadCondition`](#downloadcondition) | struct | Validators the host already holds for one URL, sent as conditional request headers so an unchanged image costs a `304` instead of its body. |
| [`DownloadResult`](#downloadresult) | struct | What happened to one requested URL. |
| [`DownloadResults`](#downloadresults) | struct | Success payload of `MediaDownloader.downloadMedia`. |
| [`MetadataFileRecord`](#metadatafilerecord) | struct | What one metadata file says about the edition it sits beside. A field the file does not state is left out of `present` and means "unknown", never "cleared"; a field in `present` with an empty value means the file states that it is empty. The host checks every value against the `maxMetadataFile*` caps and refuses a record that states a field its dialect does not carry. |
| [`MetadataFileParseParams`](#metadatafileparseparams) | struct | Params of `MetadataFiles.parse`. |
| [`MetadataFileParsed`](#metadatafileparsed) | struct | Success payload of `MetadataFiles.parse`. |
| [`MetadataAudioFile`](#metadataaudiofile) | struct | One audio file of the edition a sidecar describes, for formats that name their audio (a CUE sheet's `FILE` lines). |
| [`MetadataFileRenderParams`](#metadatafilerenderparams) | struct | Params of `MetadataFiles.render`. |
| [`MetadataFileRendered`](#metadatafilerendered) | struct | Success payload of `MetadataFiles.render`. |
| [`NotificationField`](#notificationfield) | struct | One labelled value shown with a notification. |
| [`NotificationMessage`](#notificationmessage) | struct | A message the host rendered for one notification. Every link is built from the library's public origin, never from a request. |
| [`NotifyDestination`](#notifydestination) | struct | Where a `Notifier.send` goes. |
| [`MessageThemeLogo`](#messagethemelogo) | struct | Logo of a `MessageTheme`: a lockup drawn in place of the Bookclerk mark and name at the top of a message. |
| [`MessageTheme`](#messagetheme) | struct | How the library's administrator wants messages to look: values the host read from the library's theme and checked, for a notifier that lays its messages out. It is the same for every recipient and says nothing about them. |
| [`NotifySendParams`](#notifysendparams) | struct | Params of `Notifier.send`. |
| [`NotifyRecipientResult`](#notifyrecipientresult) | struct | What happened to one recipient of a message with several. |
| [`NotifySent`](#notifysent) | struct | Success payload of `Notifier.send`. |
| [`NotifyDeliveryReport`](#notifydeliveryreport) | struct | One report about one message. |
| [`NotifyReportParams`](#notifyreportparams) | struct | Params of `NotificationRaiser.report`. |
| [`NotifyReported`](#notifyreported) | struct | Success payload of `NotificationRaiser.report`. |
| [`NotifyValidateParams`](#notifyvalidateparams) | struct | Params of `Notifier.validateDestination`. |
| [`NotifyValidated`](#notifyvalidated) | struct | Success payload of `Notifier.validateDestination`. |
| [`NotifyDeliverabilityParams`](#notifydeliverabilityparams) | struct | Params of `Notifier.checkDeliverability`. |
| [`NotifyDeliverabilityCheck`](#notifydeliverabilitycheck) | struct | One checker's result. |
| [`NotifyDeliverabilityAdvice`](#notifydeliverabilityadvice) | struct | One thing the operator can do, merged from every check. |
| [`NotifyDeliverabilityReport`](#notifydeliverabilityreport) | struct | Success payload of `Notifier.checkDeliverability`. |
| [`NotifyRaiseParams`](#notifyraiseparams) | struct | Params of `NotificationRaiser.raise`. |
| [`NotifyRaised`](#notifyraised) | struct | Success payload of `NotificationRaiser.raise`. |
| [`DataPoint`](#datapoint) | struct | One data point, shaped like Workers Analytics Engine's `writeDataPoint({ blobs, doubles, indexes })`. |
| [`DataPointsWritten`](#datapointswritten) | struct | Success payload of `MetricsDataset.writeDataPoints`. |
| [`AiModel`](#aimodel) | struct | One model an `ai` plugin serves. |
| [`AiModelList`](#aimodellist) | struct | Success payload of `AiModels.models`. |
| [`AiEmbedText`](#aiembedtext) | struct | One text to embed. |
| [`AiTextEmbeddingsInput`](#aitextembeddingsinput) | struct | Input of the `textEmbeddings` task. |
| [`AiTextEmbeddingsOutput`](#aitextembeddingsoutput) | struct | Output of the `textEmbeddings` task. |
| [`AiSpeechToTextInput`](#aispeechtotextinput) | struct | Input of the `speechToText` task: one stretch of audio. |
| [`AiSpeechWord`](#aispeechword) | struct | One word of an `AiSpeechToTextOutput`, with when it was spoken. |
| [`AiSpeechToTextOutput`](#aispeechtotextoutput) | struct | Output of the `speechToText` task. |
| [`AiInput`](#aiinput) | struct | Input to one model run: one field per `AiTask`, and exactly one is set (the others are null). A new task appends a field. |
| [`AiOutput`](#aioutput) | struct | Output of one model run: one field per `AiTask`, and exactly one is set (the others are null). A new task appends a field. |
| [`AiRunParams`](#airunparams) | struct | Params of `AiModels.run` and `AiRunner.run`. |
| [`AiRunOk`](#airunok) | struct | Success payload of a model run. |
| [`BookRef`](#bookref) | struct | Names one book. Exactly one of `workId`, `editionId`, `productId`, `asin` and `isbn` is set; a title never names a book, as two books can share one. |
| [`WishAdd`](#wishadd) | struct | Wishes for a book. The one change that may name a book the library does not know: by `asin`, `isbn` or `productId`, which the host then looks up in the stores. |
| [`ActivityFollowRef`](#activityfollowref) | struct | One followed series or person. |
| [`PositionSet`](#positionset) | struct | Sets how far a patron is in an edition. |
| [`FinishedSet`](#finishedset) | struct | Marks a book finished, or not finished again. |
| [`ReadingStatusSet`](#readingstatusset) | struct | Puts a book on a shelf, or takes it off. |
| [`RatingSet`](#ratingset) | struct | Rates a book in stars: 0.5 to 5 in half steps. A rating left out is kept; at least one is set. |
| [`ReviewSet`](#reviewset) | struct | Writes a patron's review. It stays in the library: a plugin can never turn on "Also post on" for a store. |
| [`ActivityRemove`](#activityremove) | struct | Removes a patron's ratings or review of a book. |
| [`ActivityEdit`](#activityedit) | struct | Params of `Activity.change`. |
| [`ActivityChanged`](#activitychanged) | struct | Success payload of `Activity.change`. |
| [`ActivityQuery`](#activityquery) | struct | Params of `Activity.list`. |
| [`WishEntry`](#wishentry) | struct | An open wish. |
| [`FollowEntry`](#followentry) | struct | A follow. |
| [`ProgressEntry`](#progressentry) | struct | How far a patron is in one edition. |
| [`ReadingStatusEntry`](#readingstatusentry) | struct | The shelf a book is on for a patron. |
| [`RatingEntry`](#ratingentry) | struct | A patron's ratings of a book, in stars. |
| [`ReviewEntry`](#reviewentry) | struct | That a patron reviewed a book. The words stay in the library. |
| [`ActivityPage`](#activitypage) | struct | Success payload of `Activity.list`. |
| [`PatronListParams`](#patronlistparams) | struct | Params of `Patrons.list`. |
| [`PatronEntry`](#patronentry) | struct | One patron of the library. |
| [`PatronPage`](#patronpage) | struct | Success payload of `Patrons.list`. |
| [`PatronLinkParams`](#patronlinkparams) | struct | Params of `Patrons.linkUrl`. |
| [`PatronLinkUrl`](#patronlinkurl) | struct | Success payload of `Patrons.linkUrl`. |
| [`PatronLinked`](#patronlinked) | struct | Success payload of `Patrons.linked`. |
| [`LinkCodeMade`](#linkcodemade) | struct | JSON body of the message the host puts on the queue `\[link_codes\]` names when someone makes a code. It never carries the code itself: a plugin whose service must recognize the code compares hashes. |
| [`RedeemCodeParams`](#redeemcodeparams) | struct | Params of `Patrons.redeemCode`. Exactly one of `code` and `codeHash` is set. |
| [`CodeRedeemed`](#coderedeemed) | struct | Success payload of `Patrons.redeemCode`. |
| [`SocketHeader`](#socketheader) | struct | One request header on `Sockets.connect`. |
| [`SocketAutoResponse`](#socketautoresponse) | struct | A heartbeat the broker answers itself: when `request` arrives byte for byte, it sends `response` and does not wake the guest. |
| [`SocketHeartbeat`](#socketheartbeat) | struct | A heartbeat the broker sends on a timer (`Sockets.setHeartbeat`). |
| [`SocketConnectRequest`](#socketconnectrequest) | struct | Arguments of `Sockets.connect`. |
| [`SocketInfo`](#socketinfo) | struct | One open host-brokered socket. |
| [`SocketList`](#socketlist) | struct | Success payload of `Sockets.list`. |
| [`SocketMessageOk`](#socketmessageok) | struct | What a guest asks of the host after handling one pushed message. |
| [`SocketMessage`](#socketmessage) | struct | Argument of `SocketHandler.message`. |
| [`SocketClosed`](#socketclosed) | struct | Argument of `SocketHandler.closed`. |
| [`OriginHeader`](#originheader) | struct | One header field on an `Origin.fetch` request or response. |
| [`OriginRequest`](#originrequest) | struct | The head of one public request a relay `ingress` plugin carries (`Origin.fetch`). Its scheme is `https` and its authority is the library's public origin; neither is the plugin's to choose. |
| [`OriginRefusal`](#originrefusal) | struct | The library's answer to an `Origin.connect` it did not upgrade: an ordinary response (`401`, `403`, `404`, ...) for the plugin to hand back to the client. |
| [`IngressStarted`](#ingressstarted) | struct | Success payload of `Ingress.start`. |
| [`WebhookUrl`](#webhookurl) | struct | Success payload of `Webhooks.url`. |
| [`WebhookPullRequest`](#webhookpullrequest) | struct | Arguments of `Webhooks.pull`. |
| [`WebhookHeader`](#webhookheader) | struct | One request header kept with a delivery. |
| [`WebhookDelivery`](#webhookdelivery) | struct | One stored request, leased to the guest. |
| [`WebhookPullPage`](#webhookpullpage) | struct | Success payload of `Webhooks.pull`. |
| [`IngressHealth`](#ingresshealth) | struct | Success payload of `Ingress.health`. |
| [`WebhookAckRequest`](#webhookackrequest) | struct | Arguments of `Webhooks.ack`. |
| [`WebhookDelivered`](#webhookdelivered) | struct | Argument of `WebhookHandler.delivered`. |
| [`WebhookRequest`](#webhookrequest) | struct | Argument of `WebhookHandler.respond`. |
| [`WebhookResponse`](#webhookresponse) | struct | What the host sends back to a webhook's caller. The host adds headers that keep a browser from running or sniffing it, since the route shares the library's origin. |
| [`ProvisionGrant`](#provisiongrant) | struct | A short-lived credential for one guided setup run. The host never stores or logs it; the plugin uses it only during the call. |
| [`ProvisionRequest`](#provisionrequest) | struct | Arguments of `Provisioning.provision`. |
| [`ProvisionedSecret`](#provisionedsecret) | struct | One credential a guided setup returns for the host to seal. |
| [`Provisioned`](#provisioned) | struct | Success payload of `Provisioning.provision`. |
| [`RefreshCredentialsParams`](#refreshcredentialsparams) | struct | Params of `ContentSource.refreshCredentials`. |
| [`RefreshCredentialsResult`](#refreshcredentialsresult) | struct | Success payload of `ContentSource.refreshCredentials`. |
| [`DeprovisionRequest`](#deprovisionrequest) | struct | Arguments of `Provisioning.deprovision`. |
| [`EventPollParams`](#eventpollparams) | struct | Params of `RemoteLibrary.pollEvents`. |
| [`EventAckParams`](#eventackparams) | struct | Params of `RemoteLibrary.ackEvents`. |
| [`ListeningSessionsParams`](#listeningsessionsparams) | struct | Params of `RemoteLibrary.listeningSessions`. |
| [`ListeningSession`](#listeningsession) | struct | One stretch of listening the remote library recorded. |
| [`ListeningSessionsResult`](#listeningsessionsresult) | struct | Success payload of `RemoteLibrary.listeningSessions`. |
| [`ObservabilityBatch`](#observabilitybatch) | struct | One batch of one signal, handed to an `ObservabilityDestination` handler. |
| [`ObservabilityPartial`](#observabilitypartial) | struct | Some records of a batch were refused for good (OTLP partial success). |
| [`ObservabilityRetry`](#observabilityretry) | struct | The platform asked for the batch again later. |
| [`ObservabilityQuery`](#observabilityquery) | struct | One read-only query of a local store's logs, spans and metrics. |
| [`ObservabilityHotRequest`](#observabilityhotrequest) | struct | What `ObservabilityDestination.hotRows` asks a local store for. |
| [`ObservabilityHotTable`](#observabilityhottable) | struct | One table's rows, as one zstd-compressed Parquet file in the table's columns. |
| [`ObservabilityHotRows`](#observabilityhotrows) | struct | The rows a store held in memory. |
| [`ObservabilityPagedOutFiles`](#observabilitypagedoutfiles) | struct | The files a store wrote its rows to for one query. |
| [`ObservabilityRows`](#observabilityrows) | struct | The rows a query answered. |
| [`PersonalFields`](#personalfields) | struct | Which parts of an account holder's own state a call or capability covers. |
| [`ReadPersonalStateParams`](#readpersonalstateparams) | struct | Params of `ContentSource.readPersonalState`. |
| [`PersonalStateEntry`](#personalstateentry) | struct | One title's own state for the account holder on the store. Every change time is unix milliseconds (UTC) when the store said when the value last changed, and 0 when it did not (the host then treats a changed value as changed when it read it). |
| [`ReadPersonalStateResult`](#readpersonalstateresult) | struct | Success payload of `ContentSource.readPersonalState`. |
| [`ListWantedTitlesParams`](#listwantedtitlesparams) | struct | Params of `ContentSource.listWantedTitles`. |
| [`WantedTitle`](#wantedtitle) | struct | One title the account holder wants to read, with what the host needs to find it in the library or to wish for it. |
| [`WantedTitles`](#wantedtitles) | struct | Success payload of `ContentSource.listWantedTitles`. |
| [`PersonalStateChange`](#personalstatechange) | struct | One title's change in `ContentSource.writePersonalState`. |
| [`WritePersonalStateParams`](#writepersonalstateparams) | struct | Params of `ContentSource.writePersonalState`. |
| [`PersonalWriteOutcome`](#personalwriteoutcome) | struct | The outcome of one change of `ContentSource.writePersonalState`. |
| [`WritePersonalStateResult`](#writepersonalstateresult) | struct | Success payload of `ContentSource.writePersonalState`. |
| [`BookSearch`](#booksearch) | struct | Params of `Library.search`. |
| [`BookSummary`](#booksummary) | struct | A book in a list. |
| [`BookPage`](#bookpage) | struct | Success payload of `Library.search`. |
| [`BookLookup`](#booklookup) | struct | Params of `Library.get`. |
| [`LibraryEdition`](#libraryedition) | struct | One edition of a book. |
| [`LibraryName`](#libraryname) | struct | A series, author or narrator. |
| [`LibraryBook`](#librarybook) | struct | Success payload of `Library.get`. |
| [`NameQuery`](#namequery) | struct | Params of `Library.names`. |
| [`NamePage`](#namepage) | struct | Success payload of `Library.names`. |
| [`DownloadQuery`](#downloadquery) | struct | Params of `Library.downloads`. |
| [`DownloadEntry`](#downloadentry) | struct | The download of one edition. |
| [`DownloadPage`](#downloadpage) | struct | Success payload of `Library.downloads`. |
| [`DownloadAsk`](#downloadask) | struct | Params of `Library.requestDownload`. |
| [`DownloadAsked`](#downloadasked) | struct | Success payload of `Library.requestDownload`. |
| [`HoldingQuery`](#holdingquery) | struct | Params of `Library.holdings`. |
| [`HoldingEntry`](#holdingentry) | struct | That someone has an edition. |
| [`HoldingPage`](#holdingpage) | struct | Success payload of `Library.holdings`. |
| [`FingerprintQuery`](#fingerprintquery) | struct | Params of `Library.fingerprints`. |
| [`AudioFingerprint`](#audiofingerprint) | struct | The fingerprint of one audio file: what it sounds like, not its bytes. Two files of the same recording have nearly the same one. |
| [`FingerprintedCopy`](#fingerprintedcopy) | struct | One stored copy of an edition's audio, every file of which has a fingerprint. |
| [`FingerprintPage`](#fingerprintpage) | struct | Success payload of `Library.fingerprints`. |
| [`FingerprintRead`](#fingerprintread) | struct | Params of `Library.fingerprint`. |
| [`FingerprintBytes`](#fingerprintbytes) | struct | Success payload of `Library.fingerprint`. |
| [`ListingQuery`](#listingquery) | struct | Params of `Library.listings`. |
| [`EditionListing`](#editionlisting) | struct | What one store says about an edition of a book. It says neither who holds the edition nor when they got it. |
| [`ListingPage`](#listingpage) | struct | Success payload of `Library.listings`. |
| [`StoreSearch`](#storesearch) | struct | Params of `Discover.search`. |
| [`StoreListing`](#storelisting) | struct | A store's listing of a book, named as `BookRef` names one. |
| [`StoreBook`](#storebook) | struct | A book in the stores. |
| [`StoreBookPage`](#storebookpage) | struct | Success payload of `Discover.search` and `Discover.shelf`. |
| [`ShelfInfo`](#shelfinfo) | struct | One shelf recommended to a patron. |
| [`ShelfList`](#shelflist) | struct | Success payload of `Discover.shelves`. |
| [`ShelfQuery`](#shelfquery) | struct | Params of `Discover.shelf`. |
| [`MatchBook`](#matchbook) | struct | A book to match with a patron's taste, by what the plugin knows of it. The more it says, the better the match: a title alone says little. |
| [`MatchQuery`](#matchquery) | struct | Params of `Discover.matches`. |
| [`BookOffer`](#bookoffer) | struct | Where a book is sold. |
| [`BookMatch`](#bookmatch) | struct | How one book goes with a patron. |
| [`BookMatches`](#bookmatches) | struct | Success payload of `Discover.matches`. |
| [`BookRadarAxis`](#bookradaraxis) | struct | One dimension of a patron's taste compared with the matched book. |
| [`Entrypoint`](#entrypoint) | enum | Named entrypoint a plugin exports (Cloudflare Workers named-entrypoint analogue). Each value is a capability the host calls over RPC; triggers on the default entrypoint (`event`, `job`) are declared separately. |
| [`PersonalMatch`](#personalmatch) | enum | How `readPersonalState` and `writePersonalState` name titles. |
| [`RatingScaleKind`](#ratingscalekind) | enum | What kind of scale a store rates titles on. |
| [`ReadingStatus`](#readingstatus) | enum | Where the account holder is with a title on a store that tracks reading. |
| [`PortalAuthMode`](#portalauthmode) | enum | Portal Accounts connect mode for storefronts. |
| [`CliArgKind`](#cliargkind) | enum | Value kind for a `CliArgSpec`. |
| [`SignInFieldKind`](#signinfieldkind) | enum | What a `SignInField` holds. |
| [`WorkKind`](#workkind) | enum | What family of creative work a record describes (FRBR work). Every record names one: `unspecified` is refused by the host, so a guest that forgets the field fails instead of silently describing a book. Whether a podcast work is a show or an episode is structural, not a kind: an episode names its show through `parentProductId`, a show names no parent. |
| [`ExpressionKind`](#expressionkind) | enum | How a work is realised (FRBR expression): the kind of content you get, independent of the carrier. A translation is not a kind: the expression's language and its translator credits say it. `unspecified` is refused. |
| [`MediaKind`](#mediakind) | enum | Carrier of an edition (FRBR manifestation): what form you receive. Whether the host acquires an edition depends on the storefront's `MediaSupport.fetches` and what the host supports, not on this value alone. `unspecified` is refused. |
| [`IdentifierScheme`](#identifierscheme) | enum | Scheme of an external identifier. The scheme fixes whether the id names a work or an edition, and whether it is strong (unique) or weak (shared). |
| [`CreditRole`](#creditrole) | enum | A contributor's responsibility for a work, expression or edition. |
| [`CreditLevel`](#creditlevel) | enum | Which level a credit attaches to. Ordinal 0 is the role's usual level, so a guest sets this only when a credit departs from it. |
| [`ScanEntitlement`](#scanentitlement) | enum | On what terms an account holds a scanned title (`ScanBook.entitlement`). |
| [`HoldingAccess`](#holdingaccess) | enum | Whether an account can download or play a scanned title now (`ScanBook.access`). |
| [`FetchedFileRole`](#fetchedfilerole) | enum | What one fetched file is to the edition it belongs to. |
| [`ChapterKind`](#chapterkind) | enum | What a storefront's chapter markers mark (`PlainFetch.chapterKind`). |
| [`CatalogSort`](#catalogsort) | enum | Catalog search ordering. |
| [`CatalogField`](#catalogfield) | enum | Catalog search facet restricting which field the query matches. |
| [`PriceLookup`](#pricelookup) | enum | How a purchase-hint query names the title to price. |
| [`Abridgement`](#abridgement) | enum | Whether an edition is abridged. |
| [`CreditSale`](#creditsale) | enum | Whether a store sells an edition for its membership credits. |
| [`Explicitness`](#explicitness) | enum | Whether an edition is marked as explicit (adult) content. A patron scope can hide explicit editions; `unknown` and `clean` editions stay visible. |
| [`FeedKind`](#feedkind) | enum | What kind of list a feed is, so the host can word and place its shelf. |
| [`OfferedCodec`](#offeredcodec) | enum | Audio codec of a stream a store offers (`QualityOffer.codec`). Spelled as the host's probed codecs are, so an offer compares with a held file. |
| [`OfferedAacProfile`](#offeredaacprofile) | enum | AAC profile of an offered AAC stream (`QualityOffer.aacProfile`). |
| [`InvocationPurpose`](#invocationpurpose) | enum | Why the host opens a plugin's entrypoints (`Invocation.purpose`). |
| [`PassageKind`](#passagekind) | enum | What a passage tells about its work. |
| [`RemoteMedia`](#remotemedia) | enum | The kind of public media `MediaDownloader.downloadMedia` downloads. |
| [`MetadataField`](#metadatafield) | enum | A field of a `MetadataFileRecord`. Dialects declare in the manifest which fields their format carries; a parsed record lists the ones its file states, and a render request lists the ones to write. |
| [`NotificationSeverity`](#notificationseverity) | enum | How urgent a notification is. Routing rules carry a minimum severity. |
| [`NotificationAudience`](#notificationaudience) | enum | Who a notification type is for. The account audience is reserved to the host; a plugin may declare only operational and patron types. |
| [`NotificationAlertAction`](#notificationalertaction) | enum | Lifecycle step of an alert, for services such as PagerDuty that open and close incidents. |
| [`NotifyDestinationKind`](#notifydestinationkind) | enum | Kind of destination a `Notifier` sends to. |
| [`NotifySendState`](#notifysendstate) | enum | How far a message, or one recipient's copy, got when `send` returned. |
| [`NotifyReportKind`](#notifyreportkind) | enum | What a service reported about a message after it was accepted. |
| [`NotifyCheckOutcome`](#notifycheckoutcome) | enum | How one deliverability check or piece of advice came out. |
| [`AiTask`](#aitask) | enum | What a model does. A model has exactly one task, and the task fixes the shape of `AiRunParams.input` and of the reply. |
| [`AiTextRole`](#aitextrole) | enum | What a text is to an embedding model. Some models embed a search query differently from the documents it is matched against. |
| [`ActivityKind`](#activitykind) | enum | What an `ACTIVITY` entry or change is about. Each kind belongs to one consent scope. |
| [`ActivityFollowKind`](#activityfollowkind) | enum | What a follow follows. |
| [`ActivityOutcome`](#activityoutcome) | enum | What came of a change. |
| [`LinkCodeKind`](#linkcodekind) | enum | Whom a link code is for. |
| [`ProvisionGrantKind`](#provisiongrantkind) | enum | What kind of grant the operator gave a guided setup (`ProvisionGrant`). |
| [`ObservabilitySignal`](#observabilitysignal) | enum | One of the three observability signals, as Cloudflare Workers Observability separates them. |
| [`ObservabilityEncoding`](#observabilityencoding) | enum | How `ObservabilityBatch.body` is encoded. |
| [`MetricsTemporality`](#metricstemporality) | enum | Aggregation temporality of the sums and histograms in a metrics batch. |
| [`FinishedState`](#finishedstate) | enum | Whether the account holder marked a title finished on the store. |
| [`PersonalWriteStatus`](#personalwritestatus) | enum | What happened to one change of `ContentSource.writePersonalState`. |
| [`LibraryNameKind`](#librarynamekind) | enum | What a name of the library's books is the name of. |
| [`DownloadState`](#downloadstate) | enum | How far the download of an edition is. A download just asked for shows once its account's pace lets it start; until then the edition keeps the state of the attempt before, or has none. |
| [`DownloadFilter`](#downloadfilter) | enum | Which downloads `Library.downloads` answers. |
| [`DownloadAskOutcome`](#downloadaskoutcome) | enum | What came of asking for a download. |
| [`QueueResult`](#queueresult) | enum | Per-message outcome inside a `QueueConsumer.queue` batch reply. |
| [`DataPointValue`](#datapointvalue) | enum | One blob or index of a `DataPoint`. |
| [`ActivityChange`](#activitychange) | enum | One change to what a patron does. |
| [`ActivityEntry`](#activityentry) | enum | One entry of an `ActivityPage`; its member matches the kind asked for. |
| [`SocketFrame`](#socketframe) | enum | One WebSocket message, or one chunk of a `tls://` stream (always `binary`). |
| [`SocketFrameMatch`](#socketframematch) | enum | How the broker recognizes one incoming frame of at most `maxSocketAutoResponseBytes`; a longer frame never matches. |
| [`OriginConnected`](#originconnected) | enum | Success payload of `Origin.connect`. |
| [`ObservabilityOutcome`](#observabilityoutcome) | enum | What became of one batch. |
| [`ObservabilityHotReply`](#observabilityhotreply) | enum | What `ObservabilityDestination.hotRows` answered. |
| [`RoundTripFailure`](#roundtripfailure) | enum | Why `roundtrip_any_message` could not show `read(write(v)) == v`. |
| [`write_event_consumer_spec`](#write_event_consumer_spec) | function | Encode a `EventConsumerSpec` onto a Cap'n Proto builder. |
| [`read_event_consumer_spec`](#read_event_consumer_spec) | function | Decode a `EventConsumerSpec` from a Cap'n Proto reader. |
| [`write_plugin_capabilities`](#write_plugin_capabilities) | function | Encode a `PluginCapabilities` onto a Cap'n Proto builder. |
| [`read_plugin_capabilities`](#read_plugin_capabilities) | function | Decode a `PluginCapabilities` from a Cap'n Proto reader. |
| [`write_catalog_capabilities`](#write_catalog_capabilities) | function | Encode a `CatalogCapabilities` onto a Cap'n Proto builder. |
| [`read_catalog_capabilities`](#read_catalog_capabilities) | function | Decode a `CatalogCapabilities` from a Cap'n Proto reader. |
| [`write_rating_scale`](#write_rating_scale) | function | Encode a `RatingScale` onto a Cap'n Proto builder. |
| [`read_rating_scale`](#read_rating_scale) | function | Decode a `RatingScale` from a Cap'n Proto reader. |
| [`write_personal_title_ref`](#write_personal_title_ref) | function | Encode a `PersonalTitleRef` onto a Cap'n Proto builder. |
| [`read_personal_title_ref`](#read_personal_title_ref) | function | Decode a `PersonalTitleRef` from a Cap'n Proto reader. |
| [`write_brand`](#write_brand) | function | Encode a `Brand` onto a Cap'n Proto builder. |
| [`read_brand`](#read_brand) | function | Decode a `Brand` from a Cap'n Proto reader. |
| [`write_config_option`](#write_config_option) | function | Encode a `ConfigOption` onto a Cap'n Proto builder. |
| [`read_config_option`](#read_config_option) | function | Decode a `ConfigOption` from a Cap'n Proto reader. |
| [`write_config_option_value`](#write_config_option_value) | function | Encode a `ConfigOptionValue` onto a Cap'n Proto builder. |
| [`read_config_option_value`](#read_config_option_value) | function | Decode a `ConfigOptionValue` from a Cap'n Proto reader. |
| [`write_cli_schema`](#write_cli_schema) | function | Encode a `CliSchema` onto a Cap'n Proto builder. |
| [`read_cli_schema`](#read_cli_schema) | function | Decode a `CliSchema` from a Cap'n Proto reader. |
| [`write_cli_command_spec`](#write_cli_command_spec) | function | Encode a `CliCommandSpec` onto a Cap'n Proto builder. |
| [`read_cli_command_spec`](#read_cli_command_spec) | function | Decode a `CliCommandSpec` from a Cap'n Proto reader. |
| [`write_cli_arg_spec`](#write_cli_arg_spec) | function | Encode a `CliArgSpec` onto a Cap'n Proto builder. |
| [`read_cli_arg_spec`](#read_cli_arg_spec) | function | Decode a `CliArgSpec` from a Cap'n Proto reader. |
| [`write_cli_arg`](#write_cli_arg) | function | Encode a `CliArg` onto a Cap'n Proto builder. |
| [`read_cli_arg`](#read_cli_arg) | function | Decode a `CliArg` from a Cap'n Proto reader. |
| [`write_cli_invoke_params`](#write_cli_invoke_params) | function | Encode a `CliInvokeParams` onto a Cap'n Proto builder. |
| [`read_cli_invoke_params`](#read_cli_invoke_params) | function | Decode a `CliInvokeParams` from a Cap'n Proto reader. |
| [`write_cli_invoke_result`](#write_cli_invoke_result) | function | Encode a `CliInvokeResult` onto a Cap'n Proto builder. |
| [`read_cli_invoke_result`](#read_cli_invoke_result) | function | Decode a `CliInvokeResult` from a Cap'n Proto reader. |
| [`write_cli_schema_reply`](#write_cli_schema_reply) | function | Encode a `CliSchemaReply` union from a typed result. |
| [`read_cli_schema_reply`](#read_cli_schema_reply) | function | Decode a `CliSchemaReply` union into a typed result. |
| [`write_cli_invoke_reply`](#write_cli_invoke_reply) | function | Encode a `CliInvokeReply` union from a typed result. |
| [`read_cli_invoke_reply`](#read_cli_invoke_reply) | function | Decode a `CliInvokeReply` union into a typed result. |
| [`write_database_adapter_config`](#write_database_adapter_config) | function | Encode a `DatabaseAdapterConfig` onto a Cap'n Proto builder. |
| [`read_database_adapter_config`](#read_database_adapter_config) | function | Decode a `DatabaseAdapterConfig` from a Cap'n Proto reader. |
| [`write_diagnose_result`](#write_diagnose_result) | function | Encode a `DiagnoseResult` onto a Cap'n Proto builder. |
| [`read_diagnose_result`](#read_diagnose_result) | function | Decode a `DiagnoseResult` from a Cap'n Proto reader. |
| [`write_diagnose_reply`](#write_diagnose_reply) | function | Encode a `DiagnoseReply` union from a typed result. |
| [`read_diagnose_reply`](#read_diagnose_reply) | function | Decode a `DiagnoseReply` union into a typed result. |
| [`write_source_account`](#write_source_account) | function | Encode a `SourceAccount` onto a Cap'n Proto builder. |
| [`read_source_account`](#read_source_account) | function | Decode a `SourceAccount` from a Cap'n Proto reader. |
| [`write_login_params`](#write_login_params) | function | Encode a `LoginParams` onto a Cap'n Proto builder. |
| [`read_login_params`](#read_login_params) | function | Decode a `LoginParams` from a Cap'n Proto reader. |
| [`write_sign_in_offer`](#write_sign_in_offer) | function | Encode a `SignInOffer` onto a Cap'n Proto builder. |
| [`read_sign_in_offer`](#read_sign_in_offer) | function | Decode a `SignInOffer` from a Cap'n Proto reader. |
| [`write_sign_in_request`](#write_sign_in_request) | function | Encode a `SignInRequest` onto a Cap'n Proto builder. |
| [`read_sign_in_request`](#read_sign_in_request) | function | Decode a `SignInRequest` from a Cap'n Proto reader. |
| [`write_sign_in_response`](#write_sign_in_response) | function | Encode a `SignInResponse` onto a Cap'n Proto builder. |
| [`read_sign_in_response`](#read_sign_in_response) | function | Decode a `SignInResponse` from a Cap'n Proto reader. |
| [`write_sign_in_form`](#write_sign_in_form) | function | Encode a `SignInForm` onto a Cap'n Proto builder. |
| [`read_sign_in_form`](#read_sign_in_form) | function | Decode a `SignInForm` from a Cap'n Proto reader. |
| [`write_sign_in_field`](#write_sign_in_field) | function | Encode a `SignInField` onto a Cap'n Proto builder. |
| [`read_sign_in_field`](#read_sign_in_field) | function | Decode a `SignInField` from a Cap'n Proto reader. |
| [`write_sign_in_field_option`](#write_sign_in_field_option) | function | Encode a `SignInFieldOption` onto a Cap'n Proto builder. |
| [`read_sign_in_field_option`](#read_sign_in_field_option) | function | Decode a `SignInFieldOption` from a Cap'n Proto reader. |
| [`write_sign_in_response_reply`](#write_sign_in_response_reply) | function | Encode a `SignInResponseReply` union from a typed result. |
| [`read_sign_in_response_reply`](#read_sign_in_response_reply) | function | Decode a `SignInResponseReply` union into a typed result. |
| [`write_login_result`](#write_login_result) | function | Encode a `LoginResult` onto a Cap'n Proto builder. |
| [`read_login_result`](#read_login_result) | function | Decode a `LoginResult` from a Cap'n Proto reader. |
| [`write_login_start_result`](#write_login_start_result) | function | Encode a `LoginStartResult` onto a Cap'n Proto builder. |
| [`read_login_start_result`](#read_login_start_result) | function | Decode a `LoginStartResult` from a Cap'n Proto reader. |
| [`write_login_complete_params`](#write_login_complete_params) | function | Encode a `LoginCompleteParams` onto a Cap'n Proto builder. |
| [`read_login_complete_params`](#read_login_complete_params) | function | Decode a `LoginCompleteParams` from a Cap'n Proto reader. |
| [`write_login_reply`](#write_login_reply) | function | Encode a `LoginReply` union from a typed result. |
| [`read_login_reply`](#read_login_reply) | function | Decode a `LoginReply` union into a typed result. |
| [`write_login_start_reply`](#write_login_start_reply) | function | Encode a `LoginStartReply` union from a typed result. |
| [`read_login_start_reply`](#read_login_start_reply) | function | Decode a `LoginStartReply` union into a typed result. |
| [`write_account_credential`](#write_account_credential) | function | Encode a `AccountCredential` onto a Cap'n Proto builder. |
| [`read_account_credential`](#read_account_credential) | function | Decode a `AccountCredential` from a Cap'n Proto reader. |
| [`write_scan_params`](#write_scan_params) | function | Encode a `ScanParams` onto a Cap'n Proto builder. |
| [`read_scan_params`](#read_scan_params) | function | Decode a `ScanParams` from a Cap'n Proto reader. |
| [`write_media_support`](#write_media_support) | function | Encode a `MediaSupport` onto a Cap'n Proto builder. |
| [`read_media_support`](#read_media_support) | function | Decode a `MediaSupport` from a Cap'n Proto reader. |
| [`write_identifier`](#write_identifier) | function | Encode a `Identifier` onto a Cap'n Proto builder. |
| [`read_identifier`](#read_identifier) | function | Decode a `Identifier` from a Cap'n Proto reader. |
| [`write_credit`](#write_credit) | function | Encode a `Credit` onto a Cap'n Proto builder. |
| [`read_credit`](#read_credit) | function | Decode a `Credit` from a Cap'n Proto reader. |
| [`write_genre_label_piece`](#write_genre_label_piece) | function | Encode a `GenreLabelPiece` onto a Cap'n Proto builder. |
| [`read_genre_label_piece`](#read_genre_label_piece) | function | Decode a `GenreLabelPiece` from a Cap'n Proto reader. |
| [`write_genre_label`](#write_genre_label) | function | Encode a `GenreLabel` onto a Cap'n Proto builder. |
| [`read_genre_label`](#read_genre_label) | function | Decode a `GenreLabel` from a Cap'n Proto reader. |
| [`write_series_entry`](#write_series_entry) | function | Encode a `SeriesEntry` onto a Cap'n Proto builder. |
| [`read_series_entry`](#read_series_entry) | function | Decode a `SeriesEntry` from a Cap'n Proto reader. |
| [`write_scan_book`](#write_scan_book) | function | Encode a `ScanBook` onto a Cap'n Proto builder. |
| [`read_scan_book`](#read_scan_book) | function | Decode a `ScanBook` from a Cap'n Proto reader. |
| [`write_scan_page`](#write_scan_page) | function | Encode a `ScanPage` onto a Cap'n Proto builder. |
| [`read_scan_page`](#read_scan_page) | function | Decode a `ScanPage` from a Cap'n Proto reader. |
| [`write_scan_reply`](#write_scan_reply) | function | Encode a `ScanReply` union from a typed result. |
| [`read_scan_reply`](#read_scan_reply) | function | Decode a `ScanReply` union into a typed result. |
| [`write_fetch_options`](#write_fetch_options) | function | Encode a `FetchOptions` onto a Cap'n Proto builder. |
| [`read_fetch_options`](#read_fetch_options) | function | Decode a `FetchOptions` from a Cap'n Proto reader. |
| [`write_fetch_title_params`](#write_fetch_title_params) | function | Encode a `FetchTitleParams` onto a Cap'n Proto builder. |
| [`read_fetch_title_params`](#read_fetch_title_params) | function | Decode a `FetchTitleParams` from a Cap'n Proto reader. |
| [`write_account_permission_grant`](#write_account_permission_grant) | function | Encode a `AccountPermissionGrant` onto a Cap'n Proto builder. |
| [`read_account_permission_grant`](#read_account_permission_grant) | function | Decode a `AccountPermissionGrant` from a Cap'n Proto reader. |
| [`write_fetch_resume`](#write_fetch_resume) | function | Encode a `FetchResume` onto a Cap'n Proto builder. |
| [`read_fetch_resume`](#read_fetch_resume) | function | Decode a `FetchResume` from a Cap'n Proto reader. |
| [`write_chapter_marker`](#write_chapter_marker) | function | Encode a `ChapterMarker` onto a Cap'n Proto builder. |
| [`read_chapter_marker`](#read_chapter_marker) | function | Decode a `ChapterMarker` from a Cap'n Proto reader. |
| [`write_source_accounts`](#write_source_accounts) | function | Encode a `SourceAccounts` onto a Cap'n Proto builder. |
| [`read_source_accounts`](#read_source_accounts) | function | Decode a `SourceAccounts` from a Cap'n Proto reader. |
| [`write_source_accounts_reply`](#write_source_accounts_reply) | function | Encode a `SourceAccountsReply` union from a typed result. |
| [`read_source_accounts_reply`](#read_source_accounts_reply) | function | Decode a `SourceAccountsReply` union into a typed result. |
| [`write_search_catalog_params`](#write_search_catalog_params) | function | Encode a `SearchCatalogParams` onto a Cap'n Proto builder. |
| [`read_search_catalog_params`](#read_search_catalog_params) | function | Decode a `SearchCatalogParams` from a Cap'n Proto reader. |
| [`write_expand_candidates_params`](#write_expand_candidates_params) | function | Encode a `ExpandCandidatesParams` onto a Cap'n Proto builder. |
| [`read_expand_candidates_params`](#read_expand_candidates_params) | function | Decode a `ExpandCandidatesParams` from a Cap'n Proto reader. |
| [`write_purchase_hint_params`](#write_purchase_hint_params) | function | Encode a `PurchaseHintParams` onto a Cap'n Proto builder. |
| [`read_purchase_hint_params`](#read_purchase_hint_params) | function | Decode a `PurchaseHintParams` from a Cap'n Proto reader. |
| [`write_list_deals_params`](#write_list_deals_params) | function | Encode a `ListDealsParams` onto a Cap'n Proto builder. |
| [`read_list_deals_params`](#read_list_deals_params) | function | Decode a `ListDealsParams` from a Cap'n Proto reader. |
| [`write_catalog_detail_params`](#write_catalog_detail_params) | function | Encode a `CatalogDetailParams` onto a Cap'n Proto builder. |
| [`read_catalog_detail_params`](#read_catalog_detail_params) | function | Decode a `CatalogDetailParams` from a Cap'n Proto reader. |
| [`write_revoke_account_params`](#write_revoke_account_params) | function | Encode a `RevokeAccountParams` onto a Cap'n Proto builder. |
| [`read_revoke_account_params`](#read_revoke_account_params) | function | Decode a `RevokeAccountParams` from a Cap'n Proto reader. |
| [`write_catalog_hit`](#write_catalog_hit) | function | Encode a `CatalogHit` onto a Cap'n Proto builder. |
| [`read_catalog_hit`](#read_catalog_hit) | function | Decode a `CatalogHit` from a Cap'n Proto reader. |
| [`write_catalog_hits`](#write_catalog_hits) | function | Encode a `CatalogHits` onto a Cap'n Proto builder. |
| [`read_catalog_hits`](#read_catalog_hits) | function | Decode a `CatalogHits` from a Cap'n Proto reader. |
| [`write_catalog_hits_reply`](#write_catalog_hits_reply) | function | Encode a `CatalogHitsReply` union from a typed result. |
| [`read_catalog_hits_reply`](#read_catalog_hits_reply) | function | Decode a `CatalogHitsReply` union into a typed result. |
| [`write_catalog_detail`](#write_catalog_detail) | function | Encode a `CatalogDetail` onto a Cap'n Proto builder. |
| [`read_catalog_detail`](#read_catalog_detail) | function | Decode a `CatalogDetail` from a Cap'n Proto reader. |
| [`write_catalog_detail_reply`](#write_catalog_detail_reply) | function | Encode a `CatalogDetailReply` union from a typed result. |
| [`read_catalog_detail_reply`](#read_catalog_detail_reply) | function | Decode a `CatalogDetailReply` union into a typed result. |
| [`write_list_series_params`](#write_list_series_params) | function | Encode a `ListSeriesParams` onto a Cap'n Proto builder. |
| [`read_list_series_params`](#read_list_series_params) | function | Decode a `ListSeriesParams` from a Cap'n Proto reader. |
| [`write_list_contributor_params`](#write_list_contributor_params) | function | Encode a `ListContributorParams` onto a Cap'n Proto builder. |
| [`read_list_contributor_params`](#read_list_contributor_params) | function | Decode a `ListContributorParams` from a Cap'n Proto reader. |
| [`write_entity_profile`](#write_entity_profile) | function | Encode a `EntityProfile` onto a Cap'n Proto builder. |
| [`read_entity_profile`](#read_entity_profile) | function | Decode a `EntityProfile` from a Cap'n Proto reader. |
| [`write_entity_listing`](#write_entity_listing) | function | Encode a `EntityListing` onto a Cap'n Proto builder. |
| [`read_entity_listing`](#read_entity_listing) | function | Decode a `EntityListing` from a Cap'n Proto reader. |
| [`write_entity_listing_reply`](#write_entity_listing_reply) | function | Encode a `EntityListingReply` union from a typed result. |
| [`read_entity_listing_reply`](#read_entity_listing_reply) | function | Decode a `EntityListingReply` union into a typed result. |
| [`write_feed_attribution`](#write_feed_attribution) | function | Encode a `FeedAttribution` onto a Cap'n Proto builder. |
| [`read_feed_attribution`](#read_feed_attribution) | function | Decode a `FeedAttribution` from a Cap'n Proto reader. |
| [`write_feed_descriptor`](#write_feed_descriptor) | function | Encode a `FeedDescriptor` onto a Cap'n Proto builder. |
| [`read_feed_descriptor`](#read_feed_descriptor) | function | Decode a `FeedDescriptor` from a Cap'n Proto reader. |
| [`write_feed_list`](#write_feed_list) | function | Encode a `FeedList` onto a Cap'n Proto builder. |
| [`read_feed_list`](#read_feed_list) | function | Decode a `FeedList` from a Cap'n Proto reader. |
| [`write_feed_list_reply`](#write_feed_list_reply) | function | Encode a `FeedListReply` union from a typed result. |
| [`read_feed_list_reply`](#read_feed_list_reply) | function | Decode a `FeedListReply` union into a typed result. |
| [`write_read_feed_params`](#write_read_feed_params) | function | Encode a `ReadFeedParams` onto a Cap'n Proto builder. |
| [`read_read_feed_params`](#read_read_feed_params) | function | Decode a `ReadFeedParams` from a Cap'n Proto reader. |
| [`write_feed_entry`](#write_feed_entry) | function | Encode a `FeedEntry` onto a Cap'n Proto builder. |
| [`read_feed_entry`](#read_feed_entry) | function | Decode a `FeedEntry` from a Cap'n Proto reader. |
| [`write_feed_page`](#write_feed_page) | function | Encode a `FeedPage` onto a Cap'n Proto builder. |
| [`read_feed_page`](#read_feed_page) | function | Decode a `FeedPage` from a Cap'n Proto reader. |
| [`write_feed_page_reply`](#write_feed_page_reply) | function | Encode a `FeedPageReply` union from a typed result. |
| [`read_feed_page_reply`](#read_feed_page_reply) | function | Decode a `FeedPageReply` union into a typed result. |
| [`write_purchase_hint`](#write_purchase_hint) | function | Encode a `PurchaseHint` onto a Cap'n Proto builder. |
| [`read_purchase_hint`](#read_purchase_hint) | function | Decode a `PurchaseHint` from a Cap'n Proto reader. |
| [`write_purchase_hint_result`](#write_purchase_hint_result) | function | Encode a `PurchaseHintResult` onto a Cap'n Proto builder. |
| [`read_purchase_hint_result`](#read_purchase_hint_result) | function | Decode a `PurchaseHintResult` from a Cap'n Proto reader. |
| [`write_priced_record`](#write_priced_record) | function | Encode a `PricedRecord` onto a Cap'n Proto builder. |
| [`read_priced_record`](#read_priced_record) | function | Decode a `PricedRecord` from a Cap'n Proto reader. |
| [`write_purchase_hint_reply`](#write_purchase_hint_reply) | function | Encode a `PurchaseHintReply` union from a typed result. |
| [`read_purchase_hint_reply`](#read_purchase_hint_reply) | function | Decode a `PurchaseHintReply` union into a typed result. |
| [`write_purchase_hints_params`](#write_purchase_hints_params) | function | Encode a `PurchaseHintsParams` onto a Cap'n Proto builder. |
| [`read_purchase_hints_params`](#read_purchase_hints_params) | function | Decode a `PurchaseHintsParams` from a Cap'n Proto reader. |
| [`write_purchase_hints_result`](#write_purchase_hints_result) | function | Encode a `PurchaseHintsResult` onto a Cap'n Proto builder. |
| [`read_purchase_hints_result`](#read_purchase_hints_result) | function | Decode a `PurchaseHintsResult` from a Cap'n Proto reader. |
| [`write_purchase_hints_reply`](#write_purchase_hints_reply) | function | Encode a `PurchaseHintsReply` union from a typed result. |
| [`read_purchase_hints_reply`](#read_purchase_hints_reply) | function | Decode a `PurchaseHintsReply` union into a typed result. |
| [`write_quality_offer`](#write_quality_offer) | function | Encode a `QualityOffer` onto a Cap'n Proto builder. |
| [`read_quality_offer`](#read_quality_offer) | function | Decode a `QualityOffer` from a Cap'n Proto reader. |
| [`write_quality_offers_params`](#write_quality_offers_params) | function | Encode a `QualityOffersParams` onto a Cap'n Proto builder. |
| [`read_quality_offers_params`](#read_quality_offers_params) | function | Decode a `QualityOffersParams` from a Cap'n Proto reader. |
| [`write_title_quality_offer`](#write_title_quality_offer) | function | Encode a `TitleQualityOffer` onto a Cap'n Proto builder. |
| [`read_title_quality_offer`](#read_title_quality_offer) | function | Decode a `TitleQualityOffer` from a Cap'n Proto reader. |
| [`write_quality_offers_result`](#write_quality_offers_result) | function | Encode a `QualityOffersResult` onto a Cap'n Proto builder. |
| [`read_quality_offers_result`](#read_quality_offers_result) | function | Decode a `QualityOffersResult` from a Cap'n Proto reader. |
| [`write_quality_offers_reply`](#write_quality_offers_reply) | function | Encode a `QualityOffersReply` union from a typed result. |
| [`read_quality_offers_reply`](#read_quality_offers_reply) | function | Decode a `QualityOffersReply` union into a typed result. |
| [`write_scan_library_params`](#write_scan_library_params) | function | Encode a `ScanLibraryParams` onto a Cap'n Proto builder. |
| [`read_scan_library_params`](#read_scan_library_params) | function | Decode a `ScanLibraryParams` from a Cap'n Proto reader. |
| [`write_authenticate_user_params`](#write_authenticate_user_params) | function | Encode a `AuthenticateUserParams` onto a Cap'n Proto builder. |
| [`read_authenticate_user_params`](#read_authenticate_user_params) | function | Decode a `AuthenticateUserParams` from a Cap'n Proto reader. |
| [`write_external_user`](#write_external_user) | function | Encode a `ExternalUser` onto a Cap'n Proto builder. |
| [`read_external_user`](#read_external_user) | function | Decode a `ExternalUser` from a Cap'n Proto reader. |
| [`write_external_user_reply`](#write_external_user_reply) | function | Encode a `ExternalUserReply` union from a typed result. |
| [`read_external_user_reply`](#read_external_user_reply) | function | Decode a `ExternalUserReply` union into a typed result. |
| [`write_event_poll_result`](#write_event_poll_result) | function | Encode a `EventPollResult` onto a Cap'n Proto builder. |
| [`read_event_poll_result`](#read_event_poll_result) | function | Decode a `EventPollResult` from a Cap'n Proto reader. |
| [`write_event_poll_reply`](#write_event_poll_reply) | function | Encode a `EventPollReply` union from a typed result. |
| [`read_event_poll_reply`](#read_event_poll_reply) | function | Decode a `EventPollReply` union into a typed result. |
| [`write_listening_progress`](#write_listening_progress) | function | Encode a `ListeningProgress` onto a Cap'n Proto builder. |
| [`read_listening_progress`](#read_listening_progress) | function | Decode a `ListeningProgress` from a Cap'n Proto reader. |
| [`write_sync_listening_result`](#write_sync_listening_result) | function | Encode a `SyncListeningResult` onto a Cap'n Proto builder. |
| [`read_sync_listening_result`](#read_sync_listening_result) | function | Decode a `SyncListeningResult` from a Cap'n Proto reader. |
| [`write_sync_listening_reply`](#write_sync_listening_reply) | function | Encode a `SyncListeningReply` union from a typed result. |
| [`read_sync_listening_reply`](#read_sync_listening_reply) | function | Decode a `SyncListeningReply` union into a typed result. |
| [`write_plugin_event`](#write_plugin_event) | function | Encode a `PluginEvent` onto a Cap'n Proto builder. |
| [`read_plugin_event`](#read_plugin_event) | function | Decode a `PluginEvent` from a Cap'n Proto reader. |
| [`write_publish_ok`](#write_publish_ok) | function | Encode a `PublishOk` onto a Cap'n Proto builder. |
| [`read_publish_ok`](#read_publish_ok) | function | Decode a `PublishOk` from a Cap'n Proto reader. |
| [`write_publish_reply`](#write_publish_reply) | function | Encode a `PublishReply` union from a typed result. |
| [`read_publish_reply`](#read_publish_reply) | function | Decode a `PublishReply` union into a typed result. |
| [`write_invocation`](#write_invocation) | function | Encode a `Invocation` onto a Cap'n Proto builder. |
| [`read_invocation`](#read_invocation) | function | Decode a `Invocation` from a Cap'n Proto reader. |
| [`write_queue_message`](#write_queue_message) | function | Encode a `QueueMessage` onto a Cap'n Proto builder. |
| [`read_queue_message`](#read_queue_message) | function | Decode a `QueueMessage` from a Cap'n Proto reader. |
| [`write_queue_batch`](#write_queue_batch) | function | Encode a `QueueBatch` onto a Cap'n Proto builder. |
| [`read_queue_batch`](#read_queue_batch) | function | Decode a `QueueBatch` from a Cap'n Proto reader. |
| [`write_queue_retry`](#write_queue_retry) | function | Encode a `QueueRetry` onto a Cap'n Proto builder. |
| [`read_queue_retry`](#read_queue_retry) | function | Decode a `QueueRetry` from a Cap'n Proto reader. |
| [`write_queue_result`](#write_queue_result) | function | Encode a `QueueResult` union. |
| [`read_queue_result`](#read_queue_result) | function | Decode a `QueueResult` union. |
| [`write_queue_batch_ok`](#write_queue_batch_ok) | function | Encode a `QueueBatchOk` onto a Cap'n Proto builder. |
| [`read_queue_batch_ok`](#read_queue_batch_ok) | function | Decode a `QueueBatchOk` from a Cap'n Proto reader. |
| [`write_queue_batch_reply`](#write_queue_batch_reply) | function | Encode a `QueueBatchReply` union from a typed result. |
| [`read_queue_batch_reply`](#read_queue_batch_reply) | function | Decode a `QueueBatchReply` union into a typed result. |
| [`write_queue_send_message`](#write_queue_send_message) | function | Encode a `QueueSendMessage` onto a Cap'n Proto builder. |
| [`read_queue_send_message`](#read_queue_send_message) | function | Decode a `QueueSendMessage` from a Cap'n Proto reader. |
| [`write_queue_send_ok`](#write_queue_send_ok) | function | Encode a `QueueSendOk` onto a Cap'n Proto builder. |
| [`read_queue_send_ok`](#read_queue_send_ok) | function | Decode a `QueueSendOk` from a Cap'n Proto reader. |
| [`write_queue_send_reply`](#write_queue_send_reply) | function | Encode a `QueueSendReply` union from a typed result. |
| [`read_queue_send_reply`](#read_queue_send_reply) | function | Decode a `QueueSendReply` union into a typed result. |
| [`write_kv_put_options`](#write_kv_put_options) | function | Encode a `KvPutOptions` onto a Cap'n Proto builder. |
| [`read_kv_put_options`](#read_kv_put_options) | function | Decode a `KvPutOptions` from a Cap'n Proto reader. |
| [`write_kv_get_ok`](#write_kv_get_ok) | function | Encode a `KvGetOk` onto a Cap'n Proto builder. |
| [`read_kv_get_ok`](#read_kv_get_ok) | function | Decode a `KvGetOk` from a Cap'n Proto reader. |
| [`write_kv_get_reply`](#write_kv_get_reply) | function | Encode a `KvGetReply` union from a typed result. |
| [`read_kv_get_reply`](#read_kv_get_reply) | function | Decode a `KvGetReply` union into a typed result. |
| [`write_kv_put_ok`](#write_kv_put_ok) | function | Encode a `KvPutOk` onto a Cap'n Proto builder. |
| [`read_kv_put_ok`](#read_kv_put_ok) | function | Decode a `KvPutOk` from a Cap'n Proto reader. |
| [`write_kv_delete_ok`](#write_kv_delete_ok) | function | Encode a `KvDeleteOk` onto a Cap'n Proto builder. |
| [`read_kv_delete_ok`](#read_kv_delete_ok) | function | Decode a `KvDeleteOk` from a Cap'n Proto reader. |
| [`write_kv_put_reply`](#write_kv_put_reply) | function | Encode a `KvPutReply` union from a typed result. |
| [`read_kv_put_reply`](#read_kv_put_reply) | function | Decode a `KvPutReply` union into a typed result. |
| [`write_kv_delete_reply`](#write_kv_delete_reply) | function | Encode a `KvDeleteReply` union from a typed result. |
| [`read_kv_delete_reply`](#read_kv_delete_reply) | function | Decode a `KvDeleteReply` union into a typed result. |
| [`write_kv_list_options`](#write_kv_list_options) | function | Encode a `KvListOptions` onto a Cap'n Proto builder. |
| [`read_kv_list_options`](#read_kv_list_options) | function | Decode a `KvListOptions` from a Cap'n Proto reader. |
| [`write_kv_list_key`](#write_kv_list_key) | function | Encode a `KvListKey` onto a Cap'n Proto builder. |
| [`read_kv_list_key`](#read_kv_list_key) | function | Decode a `KvListKey` from a Cap'n Proto reader. |
| [`write_kv_list_ok`](#write_kv_list_ok) | function | Encode a `KvListOk` onto a Cap'n Proto builder. |
| [`read_kv_list_ok`](#read_kv_list_ok) | function | Decode a `KvListOk` from a Cap'n Proto reader. |
| [`write_kv_list_reply`](#write_kv_list_reply) | function | Encode a `KvListReply` union from a typed result. |
| [`read_kv_list_reply`](#read_kv_list_reply) | function | Decode a `KvListReply` union into a typed result. |
| [`write_scheduled_controller`](#write_scheduled_controller) | function | Encode a `ScheduledController` onto a Cap'n Proto builder. |
| [`read_scheduled_controller`](#read_scheduled_controller) | function | Decode a `ScheduledController` from a Cap'n Proto reader. |
| [`write_metadata_lookup_params`](#write_metadata_lookup_params) | function | Encode a `MetadataLookupParams` onto a Cap'n Proto builder. |
| [`read_metadata_lookup_params`](#read_metadata_lookup_params) | function | Decode a `MetadataLookupParams` from a Cap'n Proto reader. |
| [`write_metadata_search_params`](#write_metadata_search_params) | function | Encode a `MetadataSearchParams` onto a Cap'n Proto builder. |
| [`read_metadata_search_params`](#read_metadata_search_params) | function | Decode a `MetadataSearchParams` from a Cap'n Proto reader. |
| [`write_metadata_chapters_params`](#write_metadata_chapters_params) | function | Encode a `MetadataChaptersParams` onto a Cap'n Proto builder. |
| [`read_metadata_chapters_params`](#read_metadata_chapters_params) | function | Decode a `MetadataChaptersParams` from a Cap'n Proto reader. |
| [`write_metadata_record`](#write_metadata_record) | function | Encode a `MetadataRecord` onto a Cap'n Proto builder. |
| [`read_metadata_record`](#read_metadata_record) | function | Decode a `MetadataRecord` from a Cap'n Proto reader. |
| [`write_metadata_records`](#write_metadata_records) | function | Encode a `MetadataRecords` onto a Cap'n Proto builder. |
| [`read_metadata_records`](#read_metadata_records) | function | Decode a `MetadataRecords` from a Cap'n Proto reader. |
| [`write_metadata_records_reply`](#write_metadata_records_reply) | function | Encode a `MetadataRecordsReply` union from a typed result. |
| [`read_metadata_records_reply`](#read_metadata_records_reply) | function | Decode a `MetadataRecordsReply` union into a typed result. |
| [`write_metadata_chapter`](#write_metadata_chapter) | function | Encode a `MetadataChapter` onto a Cap'n Proto builder. |
| [`read_metadata_chapter`](#read_metadata_chapter) | function | Decode a `MetadataChapter` from a Cap'n Proto reader. |
| [`write_metadata_chapters`](#write_metadata_chapters) | function | Encode a `MetadataChapters` onto a Cap'n Proto builder. |
| [`read_metadata_chapters`](#read_metadata_chapters) | function | Decode a `MetadataChapters` from a Cap'n Proto reader. |
| [`write_metadata_chapters_reply`](#write_metadata_chapters_reply) | function | Encode a `MetadataChaptersReply` union from a typed result. |
| [`read_metadata_chapters_reply`](#read_metadata_chapters_reply) | function | Decode a `MetadataChaptersReply` union into a typed result. |
| [`write_metadata_editions_params`](#write_metadata_editions_params) | function | Encode a `MetadataEditionsParams` onto a Cap'n Proto builder. |
| [`read_metadata_editions_params`](#read_metadata_editions_params) | function | Decode a `MetadataEditionsParams` from a Cap'n Proto reader. |
| [`write_metadata_edition_group`](#write_metadata_edition_group) | function | Encode a `MetadataEditionGroup` onto a Cap'n Proto builder. |
| [`read_metadata_edition_group`](#read_metadata_edition_group) | function | Decode a `MetadataEditionGroup` from a Cap'n Proto reader. |
| [`write_metadata_editions`](#write_metadata_editions) | function | Encode a `MetadataEditions` onto a Cap'n Proto builder. |
| [`read_metadata_editions`](#read_metadata_editions) | function | Decode a `MetadataEditions` from a Cap'n Proto reader. |
| [`write_metadata_editions_reply`](#write_metadata_editions_reply) | function | Encode a `MetadataEditionsReply` union from a typed result. |
| [`read_metadata_editions_reply`](#read_metadata_editions_reply) | function | Decode a `MetadataEditionsReply` union into a typed result. |
| [`write_metadata_passages_params`](#write_metadata_passages_params) | function | Encode a `MetadataPassagesParams` onto a Cap'n Proto builder. |
| [`read_metadata_passages_params`](#read_metadata_passages_params) | function | Decode a `MetadataPassagesParams` from a Cap'n Proto reader. |
| [`write_metadata_passage`](#write_metadata_passage) | function | Encode a `MetadataPassage` onto a Cap'n Proto builder. |
| [`read_metadata_passage`](#read_metadata_passage) | function | Decode a `MetadataPassage` from a Cap'n Proto reader. |
| [`write_metadata_passages`](#write_metadata_passages) | function | Encode a `MetadataPassages` onto a Cap'n Proto builder. |
| [`read_metadata_passages`](#read_metadata_passages) | function | Decode a `MetadataPassages` from a Cap'n Proto reader. |
| [`write_metadata_passages_reply`](#write_metadata_passages_reply) | function | Encode a `MetadataPassagesReply` union from a typed result. |
| [`read_metadata_passages_reply`](#read_metadata_passages_reply) | function | Decode a `MetadataPassagesReply` union into a typed result. |
| [`write_person_id`](#write_person_id) | function | Encode a `PersonId` onto a Cap'n Proto builder. |
| [`read_person_id`](#read_person_id) | function | Decode a `PersonId` from a Cap'n Proto reader. |
| [`write_metadata_person_params`](#write_metadata_person_params) | function | Encode a `MetadataPersonParams` onto a Cap'n Proto builder. |
| [`read_metadata_person_params`](#read_metadata_person_params) | function | Decode a `MetadataPersonParams` from a Cap'n Proto reader. |
| [`write_person_biography`](#write_person_biography) | function | Encode a `PersonBiography` onto a Cap'n Proto builder. |
| [`read_person_biography`](#read_person_biography) | function | Decode a `PersonBiography` from a Cap'n Proto reader. |
| [`write_person_picture`](#write_person_picture) | function | Encode a `PersonPicture` onto a Cap'n Proto builder. |
| [`read_person_picture`](#read_person_picture) | function | Decode a `PersonPicture` from a Cap'n Proto reader. |
| [`write_metadata_person`](#write_metadata_person) | function | Encode a `MetadataPerson` onto a Cap'n Proto builder. |
| [`read_metadata_person`](#read_metadata_person) | function | Decode a `MetadataPerson` from a Cap'n Proto reader. |
| [`write_metadata_person_reply`](#write_metadata_person_reply) | function | Encode a `MetadataPersonReply` union from a typed result. |
| [`read_metadata_person_reply`](#read_metadata_person_reply) | function | Decode a `MetadataPersonReply` union into a typed result. |
| [`write_media_download_params`](#write_media_download_params) | function | Encode a `MediaDownloadParams` onto a Cap'n Proto builder. |
| [`read_media_download_params`](#read_media_download_params) | function | Decode a `MediaDownloadParams` from a Cap'n Proto reader. |
| [`write_download_condition`](#write_download_condition) | function | Encode a `DownloadCondition` onto a Cap'n Proto builder. |
| [`read_download_condition`](#read_download_condition) | function | Decode a `DownloadCondition` from a Cap'n Proto reader. |
| [`write_download_result`](#write_download_result) | function | Encode a `DownloadResult` onto a Cap'n Proto builder. |
| [`read_download_result`](#read_download_result) | function | Decode a `DownloadResult` from a Cap'n Proto reader. |
| [`write_download_results`](#write_download_results) | function | Encode a `DownloadResults` onto a Cap'n Proto builder. |
| [`read_download_results`](#read_download_results) | function | Decode a `DownloadResults` from a Cap'n Proto reader. |
| [`write_download_results_reply`](#write_download_results_reply) | function | Encode a `DownloadResultsReply` union from a typed result. |
| [`read_download_results_reply`](#read_download_results_reply) | function | Decode a `DownloadResultsReply` union into a typed result. |
| [`write_metadata_file_record`](#write_metadata_file_record) | function | Encode a `MetadataFileRecord` onto a Cap'n Proto builder. |
| [`read_metadata_file_record`](#read_metadata_file_record) | function | Decode a `MetadataFileRecord` from a Cap'n Proto reader. |
| [`write_metadata_file_parse_params`](#write_metadata_file_parse_params) | function | Encode a `MetadataFileParseParams` onto a Cap'n Proto builder. |
| [`read_metadata_file_parse_params`](#read_metadata_file_parse_params) | function | Decode a `MetadataFileParseParams` from a Cap'n Proto reader. |
| [`write_metadata_file_parsed`](#write_metadata_file_parsed) | function | Encode a `MetadataFileParsed` onto a Cap'n Proto builder. |
| [`read_metadata_file_parsed`](#read_metadata_file_parsed) | function | Decode a `MetadataFileParsed` from a Cap'n Proto reader. |
| [`write_metadata_file_parse_reply`](#write_metadata_file_parse_reply) | function | Encode a `MetadataFileParseReply` union from a typed result. |
| [`read_metadata_file_parse_reply`](#read_metadata_file_parse_reply) | function | Decode a `MetadataFileParseReply` union into a typed result. |
| [`write_metadata_audio_file`](#write_metadata_audio_file) | function | Encode a `MetadataAudioFile` onto a Cap'n Proto builder. |
| [`read_metadata_audio_file`](#read_metadata_audio_file) | function | Decode a `MetadataAudioFile` from a Cap'n Proto reader. |
| [`write_metadata_file_render_params`](#write_metadata_file_render_params) | function | Encode a `MetadataFileRenderParams` onto a Cap'n Proto builder. |
| [`read_metadata_file_render_params`](#read_metadata_file_render_params) | function | Decode a `MetadataFileRenderParams` from a Cap'n Proto reader. |
| [`write_metadata_file_rendered`](#write_metadata_file_rendered) | function | Encode a `MetadataFileRendered` onto a Cap'n Proto builder. |
| [`read_metadata_file_rendered`](#read_metadata_file_rendered) | function | Decode a `MetadataFileRendered` from a Cap'n Proto reader. |
| [`write_metadata_file_render_reply`](#write_metadata_file_render_reply) | function | Encode a `MetadataFileRenderReply` union from a typed result. |
| [`read_metadata_file_render_reply`](#read_metadata_file_render_reply) | function | Decode a `MetadataFileRenderReply` union into a typed result. |
| [`write_notification_field`](#write_notification_field) | function | Encode a `NotificationField` onto a Cap'n Proto builder. |
| [`read_notification_field`](#read_notification_field) | function | Decode a `NotificationField` from a Cap'n Proto reader. |
| [`write_notification_message`](#write_notification_message) | function | Encode a `NotificationMessage` onto a Cap'n Proto builder. |
| [`read_notification_message`](#read_notification_message) | function | Decode a `NotificationMessage` from a Cap'n Proto reader. |
| [`write_notify_destination`](#write_notify_destination) | function | Encode a `NotifyDestination` onto a Cap'n Proto builder. |
| [`read_notify_destination`](#read_notify_destination) | function | Decode a `NotifyDestination` from a Cap'n Proto reader. |
| [`write_message_theme_logo`](#write_message_theme_logo) | function | Encode a `MessageThemeLogo` onto a Cap'n Proto builder. |
| [`read_message_theme_logo`](#read_message_theme_logo) | function | Decode a `MessageThemeLogo` from a Cap'n Proto reader. |
| [`write_message_theme`](#write_message_theme) | function | Encode a `MessageTheme` onto a Cap'n Proto builder. |
| [`read_message_theme`](#read_message_theme) | function | Decode a `MessageTheme` from a Cap'n Proto reader. |
| [`write_notify_send_params`](#write_notify_send_params) | function | Encode a `NotifySendParams` onto a Cap'n Proto builder. |
| [`read_notify_send_params`](#read_notify_send_params) | function | Decode a `NotifySendParams` from a Cap'n Proto reader. |
| [`write_notify_recipient_result`](#write_notify_recipient_result) | function | Encode a `NotifyRecipientResult` onto a Cap'n Proto builder. |
| [`read_notify_recipient_result`](#read_notify_recipient_result) | function | Decode a `NotifyRecipientResult` from a Cap'n Proto reader. |
| [`write_notify_sent`](#write_notify_sent) | function | Encode a `NotifySent` onto a Cap'n Proto builder. |
| [`read_notify_sent`](#read_notify_sent) | function | Decode a `NotifySent` from a Cap'n Proto reader. |
| [`write_notify_delivery_report`](#write_notify_delivery_report) | function | Encode a `NotifyDeliveryReport` onto a Cap'n Proto builder. |
| [`read_notify_delivery_report`](#read_notify_delivery_report) | function | Decode a `NotifyDeliveryReport` from a Cap'n Proto reader. |
| [`write_notify_report_params`](#write_notify_report_params) | function | Encode a `NotifyReportParams` onto a Cap'n Proto builder. |
| [`read_notify_report_params`](#read_notify_report_params) | function | Decode a `NotifyReportParams` from a Cap'n Proto reader. |
| [`write_notify_reported`](#write_notify_reported) | function | Encode a `NotifyReported` onto a Cap'n Proto builder. |
| [`read_notify_reported`](#read_notify_reported) | function | Decode a `NotifyReported` from a Cap'n Proto reader. |
| [`write_notify_report_reply`](#write_notify_report_reply) | function | Encode a `NotifyReportReply` union from a typed result. |
| [`read_notify_report_reply`](#read_notify_report_reply) | function | Decode a `NotifyReportReply` union into a typed result. |
| [`write_notify_send_reply`](#write_notify_send_reply) | function | Encode a `NotifySendReply` union from a typed result. |
| [`read_notify_send_reply`](#read_notify_send_reply) | function | Decode a `NotifySendReply` union into a typed result. |
| [`write_notify_validate_params`](#write_notify_validate_params) | function | Encode a `NotifyValidateParams` onto a Cap'n Proto builder. |
| [`read_notify_validate_params`](#read_notify_validate_params) | function | Decode a `NotifyValidateParams` from a Cap'n Proto reader. |
| [`write_notify_validated`](#write_notify_validated) | function | Encode a `NotifyValidated` onto a Cap'n Proto builder. |
| [`read_notify_validated`](#read_notify_validated) | function | Decode a `NotifyValidated` from a Cap'n Proto reader. |
| [`write_notify_validate_reply`](#write_notify_validate_reply) | function | Encode a `NotifyValidateReply` union from a typed result. |
| [`read_notify_validate_reply`](#read_notify_validate_reply) | function | Decode a `NotifyValidateReply` union into a typed result. |
| [`write_notify_deliverability_params`](#write_notify_deliverability_params) | function | Encode a `NotifyDeliverabilityParams` onto a Cap'n Proto builder. |
| [`read_notify_deliverability_params`](#read_notify_deliverability_params) | function | Decode a `NotifyDeliverabilityParams` from a Cap'n Proto reader. |
| [`write_notify_deliverability_check`](#write_notify_deliverability_check) | function | Encode a `NotifyDeliverabilityCheck` onto a Cap'n Proto builder. |
| [`read_notify_deliverability_check`](#read_notify_deliverability_check) | function | Decode a `NotifyDeliverabilityCheck` from a Cap'n Proto reader. |
| [`write_notify_deliverability_advice`](#write_notify_deliverability_advice) | function | Encode a `NotifyDeliverabilityAdvice` onto a Cap'n Proto builder. |
| [`read_notify_deliverability_advice`](#read_notify_deliverability_advice) | function | Decode a `NotifyDeliverabilityAdvice` from a Cap'n Proto reader. |
| [`write_notify_deliverability_report`](#write_notify_deliverability_report) | function | Encode a `NotifyDeliverabilityReport` onto a Cap'n Proto builder. |
| [`read_notify_deliverability_report`](#read_notify_deliverability_report) | function | Decode a `NotifyDeliverabilityReport` from a Cap'n Proto reader. |
| [`write_notify_deliverability_reply`](#write_notify_deliverability_reply) | function | Encode a `NotifyDeliverabilityReply` union from a typed result. |
| [`read_notify_deliverability_reply`](#read_notify_deliverability_reply) | function | Decode a `NotifyDeliverabilityReply` union into a typed result. |
| [`write_notify_raise_params`](#write_notify_raise_params) | function | Encode a `NotifyRaiseParams` onto a Cap'n Proto builder. |
| [`read_notify_raise_params`](#read_notify_raise_params) | function | Decode a `NotifyRaiseParams` from a Cap'n Proto reader. |
| [`write_notify_raised`](#write_notify_raised) | function | Encode a `NotifyRaised` onto a Cap'n Proto builder. |
| [`read_notify_raised`](#read_notify_raised) | function | Decode a `NotifyRaised` from a Cap'n Proto reader. |
| [`write_notify_raise_reply`](#write_notify_raise_reply) | function | Encode a `NotifyRaiseReply` union from a typed result. |
| [`read_notify_raise_reply`](#read_notify_raise_reply) | function | Decode a `NotifyRaiseReply` union into a typed result. |
| [`write_data_point`](#write_data_point) | function | Encode a `DataPoint` onto a Cap'n Proto builder. |
| [`read_data_point`](#read_data_point) | function | Decode a `DataPoint` from a Cap'n Proto reader. |
| [`write_data_point_value`](#write_data_point_value) | function | Encode a `DataPointValue` union. |
| [`read_data_point_value`](#read_data_point_value) | function | Decode a `DataPointValue` union. |
| [`write_data_points_written`](#write_data_points_written) | function | Encode a `DataPointsWritten` onto a Cap'n Proto builder. |
| [`read_data_points_written`](#read_data_points_written) | function | Decode a `DataPointsWritten` from a Cap'n Proto reader. |
| [`write_write_data_points_reply`](#write_write_data_points_reply) | function | Encode a `WriteDataPointsReply` union from a typed result. |
| [`read_write_data_points_reply`](#read_write_data_points_reply) | function | Decode a `WriteDataPointsReply` union into a typed result. |
| [`write_ai_model`](#write_ai_model) | function | Encode a `AiModel` onto a Cap'n Proto builder. |
| [`read_ai_model`](#read_ai_model) | function | Decode a `AiModel` from a Cap'n Proto reader. |
| [`write_ai_model_list`](#write_ai_model_list) | function | Encode a `AiModelList` onto a Cap'n Proto builder. |
| [`read_ai_model_list`](#read_ai_model_list) | function | Decode a `AiModelList` from a Cap'n Proto reader. |
| [`write_ai_models_reply`](#write_ai_models_reply) | function | Encode a `AiModelsReply` union from a typed result. |
| [`read_ai_models_reply`](#read_ai_models_reply) | function | Decode a `AiModelsReply` union into a typed result. |
| [`write_ai_embed_text`](#write_ai_embed_text) | function | Encode a `AiEmbedText` onto a Cap'n Proto builder. |
| [`read_ai_embed_text`](#read_ai_embed_text) | function | Decode a `AiEmbedText` from a Cap'n Proto reader. |
| [`write_ai_text_embeddings_input`](#write_ai_text_embeddings_input) | function | Encode a `AiTextEmbeddingsInput` onto a Cap'n Proto builder. |
| [`read_ai_text_embeddings_input`](#read_ai_text_embeddings_input) | function | Decode a `AiTextEmbeddingsInput` from a Cap'n Proto reader. |
| [`write_ai_text_embeddings_output`](#write_ai_text_embeddings_output) | function | Encode a `AiTextEmbeddingsOutput` onto a Cap'n Proto builder. |
| [`read_ai_text_embeddings_output`](#read_ai_text_embeddings_output) | function | Decode a `AiTextEmbeddingsOutput` from a Cap'n Proto reader. |
| [`write_ai_speech_to_text_input`](#write_ai_speech_to_text_input) | function | Encode a `AiSpeechToTextInput` onto a Cap'n Proto builder. |
| [`read_ai_speech_to_text_input`](#read_ai_speech_to_text_input) | function | Decode a `AiSpeechToTextInput` from a Cap'n Proto reader. |
| [`write_ai_speech_word`](#write_ai_speech_word) | function | Encode a `AiSpeechWord` onto a Cap'n Proto builder. |
| [`read_ai_speech_word`](#read_ai_speech_word) | function | Decode a `AiSpeechWord` from a Cap'n Proto reader. |
| [`write_ai_speech_to_text_output`](#write_ai_speech_to_text_output) | function | Encode a `AiSpeechToTextOutput` onto a Cap'n Proto builder. |
| [`read_ai_speech_to_text_output`](#read_ai_speech_to_text_output) | function | Decode a `AiSpeechToTextOutput` from a Cap'n Proto reader. |
| [`write_ai_input`](#write_ai_input) | function | Encode a `AiInput` onto a Cap'n Proto builder. |
| [`read_ai_input`](#read_ai_input) | function | Decode a `AiInput` from a Cap'n Proto reader. |
| [`write_ai_output`](#write_ai_output) | function | Encode a `AiOutput` onto a Cap'n Proto builder. |
| [`read_ai_output`](#read_ai_output) | function | Decode a `AiOutput` from a Cap'n Proto reader. |
| [`write_ai_run_params`](#write_ai_run_params) | function | Encode a `AiRunParams` onto a Cap'n Proto builder. |
| [`read_ai_run_params`](#read_ai_run_params) | function | Decode a `AiRunParams` from a Cap'n Proto reader. |
| [`write_ai_run_ok`](#write_ai_run_ok) | function | Encode a `AiRunOk` onto a Cap'n Proto builder. |
| [`read_ai_run_ok`](#read_ai_run_ok) | function | Decode a `AiRunOk` from a Cap'n Proto reader. |
| [`write_ai_run_reply`](#write_ai_run_reply) | function | Encode a `AiRunReply` union from a typed result. |
| [`read_ai_run_reply`](#read_ai_run_reply) | function | Decode a `AiRunReply` union into a typed result. |
| [`write_book_ref`](#write_book_ref) | function | Encode a `BookRef` onto a Cap'n Proto builder. |
| [`read_book_ref`](#read_book_ref) | function | Decode a `BookRef` from a Cap'n Proto reader. |
| [`write_wish_add`](#write_wish_add) | function | Encode a `WishAdd` onto a Cap'n Proto builder. |
| [`read_wish_add`](#read_wish_add) | function | Decode a `WishAdd` from a Cap'n Proto reader. |
| [`write_activity_follow_ref`](#write_activity_follow_ref) | function | Encode a `ActivityFollowRef` onto a Cap'n Proto builder. |
| [`read_activity_follow_ref`](#read_activity_follow_ref) | function | Decode a `ActivityFollowRef` from a Cap'n Proto reader. |
| [`write_position_set`](#write_position_set) | function | Encode a `PositionSet` onto a Cap'n Proto builder. |
| [`read_position_set`](#read_position_set) | function | Decode a `PositionSet` from a Cap'n Proto reader. |
| [`write_finished_set`](#write_finished_set) | function | Encode a `FinishedSet` onto a Cap'n Proto builder. |
| [`read_finished_set`](#read_finished_set) | function | Decode a `FinishedSet` from a Cap'n Proto reader. |
| [`write_reading_status_set`](#write_reading_status_set) | function | Encode a `ReadingStatusSet` onto a Cap'n Proto builder. |
| [`read_reading_status_set`](#read_reading_status_set) | function | Decode a `ReadingStatusSet` from a Cap'n Proto reader. |
| [`write_rating_set`](#write_rating_set) | function | Encode a `RatingSet` onto a Cap'n Proto builder. |
| [`read_rating_set`](#read_rating_set) | function | Decode a `RatingSet` from a Cap'n Proto reader. |
| [`write_review_set`](#write_review_set) | function | Encode a `ReviewSet` onto a Cap'n Proto builder. |
| [`read_review_set`](#read_review_set) | function | Decode a `ReviewSet` from a Cap'n Proto reader. |
| [`write_activity_remove`](#write_activity_remove) | function | Encode a `ActivityRemove` onto a Cap'n Proto builder. |
| [`read_activity_remove`](#read_activity_remove) | function | Decode a `ActivityRemove` from a Cap'n Proto reader. |
| [`write_activity_change`](#write_activity_change) | function | Encode a `ActivityChange` union. |
| [`read_activity_change`](#read_activity_change) | function | Decode a `ActivityChange` union. |
| [`write_activity_edit`](#write_activity_edit) | function | Encode a `ActivityEdit` onto a Cap'n Proto builder. |
| [`read_activity_edit`](#read_activity_edit) | function | Decode a `ActivityEdit` from a Cap'n Proto reader. |
| [`write_activity_changed`](#write_activity_changed) | function | Encode a `ActivityChanged` onto a Cap'n Proto builder. |
| [`read_activity_changed`](#read_activity_changed) | function | Decode a `ActivityChanged` from a Cap'n Proto reader. |
| [`write_activity_change_reply`](#write_activity_change_reply) | function | Encode a `ActivityChangeReply` union from a typed result. |
| [`read_activity_change_reply`](#read_activity_change_reply) | function | Decode a `ActivityChangeReply` union into a typed result. |
| [`write_activity_query`](#write_activity_query) | function | Encode a `ActivityQuery` onto a Cap'n Proto builder. |
| [`read_activity_query`](#read_activity_query) | function | Decode a `ActivityQuery` from a Cap'n Proto reader. |
| [`write_wish_entry`](#write_wish_entry) | function | Encode a `WishEntry` onto a Cap'n Proto builder. |
| [`read_wish_entry`](#read_wish_entry) | function | Decode a `WishEntry` from a Cap'n Proto reader. |
| [`write_follow_entry`](#write_follow_entry) | function | Encode a `FollowEntry` onto a Cap'n Proto builder. |
| [`read_follow_entry`](#read_follow_entry) | function | Decode a `FollowEntry` from a Cap'n Proto reader. |
| [`write_progress_entry`](#write_progress_entry) | function | Encode a `ProgressEntry` onto a Cap'n Proto builder. |
| [`read_progress_entry`](#read_progress_entry) | function | Decode a `ProgressEntry` from a Cap'n Proto reader. |
| [`write_reading_status_entry`](#write_reading_status_entry) | function | Encode a `ReadingStatusEntry` onto a Cap'n Proto builder. |
| [`read_reading_status_entry`](#read_reading_status_entry) | function | Decode a `ReadingStatusEntry` from a Cap'n Proto reader. |
| [`write_rating_entry`](#write_rating_entry) | function | Encode a `RatingEntry` onto a Cap'n Proto builder. |
| [`read_rating_entry`](#read_rating_entry) | function | Decode a `RatingEntry` from a Cap'n Proto reader. |
| [`write_review_entry`](#write_review_entry) | function | Encode a `ReviewEntry` onto a Cap'n Proto builder. |
| [`read_review_entry`](#read_review_entry) | function | Decode a `ReviewEntry` from a Cap'n Proto reader. |
| [`write_activity_entry`](#write_activity_entry) | function | Encode a `ActivityEntry` union. |
| [`read_activity_entry`](#read_activity_entry) | function | Decode a `ActivityEntry` union. |
| [`write_activity_page`](#write_activity_page) | function | Encode a `ActivityPage` onto a Cap'n Proto builder. |
| [`read_activity_page`](#read_activity_page) | function | Decode a `ActivityPage` from a Cap'n Proto reader. |
| [`write_activity_list_reply`](#write_activity_list_reply) | function | Encode a `ActivityListReply` union from a typed result. |
| [`read_activity_list_reply`](#read_activity_list_reply) | function | Decode a `ActivityListReply` union into a typed result. |
| [`write_patron_list_params`](#write_patron_list_params) | function | Encode a `PatronListParams` onto a Cap'n Proto builder. |
| [`read_patron_list_params`](#read_patron_list_params) | function | Decode a `PatronListParams` from a Cap'n Proto reader. |
| [`write_patron_entry`](#write_patron_entry) | function | Encode a `PatronEntry` onto a Cap'n Proto builder. |
| [`read_patron_entry`](#read_patron_entry) | function | Decode a `PatronEntry` from a Cap'n Proto reader. |
| [`write_patron_page`](#write_patron_page) | function | Encode a `PatronPage` onto a Cap'n Proto builder. |
| [`read_patron_page`](#read_patron_page) | function | Decode a `PatronPage` from a Cap'n Proto reader. |
| [`write_patron_list_reply`](#write_patron_list_reply) | function | Encode a `PatronListReply` union from a typed result. |
| [`read_patron_list_reply`](#read_patron_list_reply) | function | Decode a `PatronListReply` union into a typed result. |
| [`write_patron_link_params`](#write_patron_link_params) | function | Encode a `PatronLinkParams` onto a Cap'n Proto builder. |
| [`read_patron_link_params`](#read_patron_link_params) | function | Decode a `PatronLinkParams` from a Cap'n Proto reader. |
| [`write_patron_link_url`](#write_patron_link_url) | function | Encode a `PatronLinkUrl` onto a Cap'n Proto builder. |
| [`read_patron_link_url`](#read_patron_link_url) | function | Decode a `PatronLinkUrl` from a Cap'n Proto reader. |
| [`write_patron_link_url_reply`](#write_patron_link_url_reply) | function | Encode a `PatronLinkUrlReply` union from a typed result. |
| [`read_patron_link_url_reply`](#read_patron_link_url_reply) | function | Decode a `PatronLinkUrlReply` union into a typed result. |
| [`write_patron_linked`](#write_patron_linked) | function | Encode a `PatronLinked` onto a Cap'n Proto builder. |
| [`read_patron_linked`](#read_patron_linked) | function | Decode a `PatronLinked` from a Cap'n Proto reader. |
| [`write_patron_linked_reply`](#write_patron_linked_reply) | function | Encode a `PatronLinkedReply` union from a typed result. |
| [`read_patron_linked_reply`](#read_patron_linked_reply) | function | Decode a `PatronLinkedReply` union into a typed result. |
| [`write_link_code_made`](#write_link_code_made) | function | Encode a `LinkCodeMade` onto a Cap'n Proto builder. |
| [`read_link_code_made`](#read_link_code_made) | function | Decode a `LinkCodeMade` from a Cap'n Proto reader. |
| [`write_redeem_code_params`](#write_redeem_code_params) | function | Encode a `RedeemCodeParams` onto a Cap'n Proto builder. |
| [`read_redeem_code_params`](#read_redeem_code_params) | function | Decode a `RedeemCodeParams` from a Cap'n Proto reader. |
| [`write_code_redeemed`](#write_code_redeemed) | function | Encode a `CodeRedeemed` onto a Cap'n Proto builder. |
| [`read_code_redeemed`](#read_code_redeemed) | function | Decode a `CodeRedeemed` from a Cap'n Proto reader. |
| [`write_redeem_code_reply`](#write_redeem_code_reply) | function | Encode a `RedeemCodeReply` union from a typed result. |
| [`read_redeem_code_reply`](#read_redeem_code_reply) | function | Decode a `RedeemCodeReply` union into a typed result. |
| [`write_socket_frame`](#write_socket_frame) | function | Encode a `SocketFrame` union. |
| [`read_socket_frame`](#read_socket_frame) | function | Decode a `SocketFrame` union. |
| [`write_socket_header`](#write_socket_header) | function | Encode a `SocketHeader` onto a Cap'n Proto builder. |
| [`read_socket_header`](#read_socket_header) | function | Decode a `SocketHeader` from a Cap'n Proto reader. |
| [`write_socket_auto_response`](#write_socket_auto_response) | function | Encode a `SocketAutoResponse` onto a Cap'n Proto builder. |
| [`read_socket_auto_response`](#read_socket_auto_response) | function | Decode a `SocketAutoResponse` from a Cap'n Proto reader. |
| [`write_socket_frame_match`](#write_socket_frame_match) | function | Encode a `SocketFrameMatch` union. |
| [`read_socket_frame_match`](#read_socket_frame_match) | function | Decode a `SocketFrameMatch` union. |
| [`write_socket_heartbeat`](#write_socket_heartbeat) | function | Encode a `SocketHeartbeat` onto a Cap'n Proto builder. |
| [`read_socket_heartbeat`](#read_socket_heartbeat) | function | Decode a `SocketHeartbeat` from a Cap'n Proto reader. |
| [`write_socket_connect_request`](#write_socket_connect_request) | function | Encode a `SocketConnectRequest` onto a Cap'n Proto builder. |
| [`read_socket_connect_request`](#read_socket_connect_request) | function | Decode a `SocketConnectRequest` from a Cap'n Proto reader. |
| [`write_socket_info`](#write_socket_info) | function | Encode a `SocketInfo` onto a Cap'n Proto builder. |
| [`read_socket_info`](#read_socket_info) | function | Decode a `SocketInfo` from a Cap'n Proto reader. |
| [`write_socket_connect_reply`](#write_socket_connect_reply) | function | Encode a `SocketConnectReply` union from a typed result. |
| [`read_socket_connect_reply`](#read_socket_connect_reply) | function | Decode a `SocketConnectReply` union into a typed result. |
| [`write_socket_list`](#write_socket_list) | function | Encode a `SocketList` onto a Cap'n Proto builder. |
| [`read_socket_list`](#read_socket_list) | function | Decode a `SocketList` from a Cap'n Proto reader. |
| [`write_socket_list_reply`](#write_socket_list_reply) | function | Encode a `SocketListReply` union from a typed result. |
| [`read_socket_list_reply`](#read_socket_list_reply) | function | Decode a `SocketListReply` union into a typed result. |
| [`write_socket_message_reply`](#write_socket_message_reply) | function | Encode a `SocketMessageReply` union from a typed result. |
| [`read_socket_message_reply`](#read_socket_message_reply) | function | Decode a `SocketMessageReply` union into a typed result. |
| [`write_socket_message_ok`](#write_socket_message_ok) | function | Encode a `SocketMessageOk` onto a Cap'n Proto builder. |
| [`read_socket_message_ok`](#read_socket_message_ok) | function | Decode a `SocketMessageOk` from a Cap'n Proto reader. |
| [`write_socket_message`](#write_socket_message) | function | Encode a `SocketMessage` onto a Cap'n Proto builder. |
| [`read_socket_message`](#read_socket_message) | function | Decode a `SocketMessage` from a Cap'n Proto reader. |
| [`write_socket_closed`](#write_socket_closed) | function | Encode a `SocketClosed` onto a Cap'n Proto builder. |
| [`read_socket_closed`](#read_socket_closed) | function | Decode a `SocketClosed` from a Cap'n Proto reader. |
| [`write_origin_header`](#write_origin_header) | function | Encode a `OriginHeader` onto a Cap'n Proto builder. |
| [`read_origin_header`](#read_origin_header) | function | Decode a `OriginHeader` from a Cap'n Proto reader. |
| [`write_origin_request`](#write_origin_request) | function | Encode a `OriginRequest` onto a Cap'n Proto builder. |
| [`read_origin_request`](#read_origin_request) | function | Decode a `OriginRequest` from a Cap'n Proto reader. |
| [`write_origin_refusal`](#write_origin_refusal) | function | Encode a `OriginRefusal` onto a Cap'n Proto builder. |
| [`read_origin_refusal`](#read_origin_refusal) | function | Decode a `OriginRefusal` from a Cap'n Proto reader. |
| [`write_origin_connected`](#write_origin_connected) | function | Encode a `OriginConnected` union. |
| [`read_origin_connected`](#read_origin_connected) | function | Decode a `OriginConnected` union. |
| [`write_origin_connect_reply`](#write_origin_connect_reply) | function | Encode a `OriginConnectReply` union from a typed result. |
| [`read_origin_connect_reply`](#read_origin_connect_reply) | function | Decode a `OriginConnectReply` union into a typed result. |
| [`write_ingress_started`](#write_ingress_started) | function | Encode a `IngressStarted` onto a Cap'n Proto builder. |
| [`read_ingress_started`](#read_ingress_started) | function | Decode a `IngressStarted` from a Cap'n Proto reader. |
| [`write_ingress_start_reply`](#write_ingress_start_reply) | function | Encode a `IngressStartReply` union from a typed result. |
| [`read_ingress_start_reply`](#read_ingress_start_reply) | function | Decode a `IngressStartReply` union into a typed result. |
| [`write_webhook_url`](#write_webhook_url) | function | Encode a `WebhookUrl` onto a Cap'n Proto builder. |
| [`read_webhook_url`](#read_webhook_url) | function | Decode a `WebhookUrl` from a Cap'n Proto reader. |
| [`write_webhook_url_reply`](#write_webhook_url_reply) | function | Encode a `WebhookUrlReply` union from a typed result. |
| [`read_webhook_url_reply`](#read_webhook_url_reply) | function | Decode a `WebhookUrlReply` union into a typed result. |
| [`write_webhook_pull_request`](#write_webhook_pull_request) | function | Encode a `WebhookPullRequest` onto a Cap'n Proto builder. |
| [`read_webhook_pull_request`](#read_webhook_pull_request) | function | Decode a `WebhookPullRequest` from a Cap'n Proto reader. |
| [`write_webhook_header`](#write_webhook_header) | function | Encode a `WebhookHeader` onto a Cap'n Proto builder. |
| [`read_webhook_header`](#read_webhook_header) | function | Decode a `WebhookHeader` from a Cap'n Proto reader. |
| [`write_webhook_delivery`](#write_webhook_delivery) | function | Encode a `WebhookDelivery` onto a Cap'n Proto builder. |
| [`read_webhook_delivery`](#read_webhook_delivery) | function | Decode a `WebhookDelivery` from a Cap'n Proto reader. |
| [`write_webhook_pull_page`](#write_webhook_pull_page) | function | Encode a `WebhookPullPage` onto a Cap'n Proto builder. |
| [`read_webhook_pull_page`](#read_webhook_pull_page) | function | Decode a `WebhookPullPage` from a Cap'n Proto reader. |
| [`write_webhook_pull_reply`](#write_webhook_pull_reply) | function | Encode a `WebhookPullReply` union from a typed result. |
| [`read_webhook_pull_reply`](#read_webhook_pull_reply) | function | Decode a `WebhookPullReply` union into a typed result. |
| [`write_ingress_health`](#write_ingress_health) | function | Encode a `IngressHealth` onto a Cap'n Proto builder. |
| [`read_ingress_health`](#read_ingress_health) | function | Decode a `IngressHealth` from a Cap'n Proto reader. |
| [`write_ingress_health_reply`](#write_ingress_health_reply) | function | Encode a `IngressHealthReply` union from a typed result. |
| [`read_ingress_health_reply`](#read_ingress_health_reply) | function | Decode a `IngressHealthReply` union into a typed result. |
| [`write_webhook_ack_request`](#write_webhook_ack_request) | function | Encode a `WebhookAckRequest` onto a Cap'n Proto builder. |
| [`read_webhook_ack_request`](#read_webhook_ack_request) | function | Decode a `WebhookAckRequest` from a Cap'n Proto reader. |
| [`write_webhook_delivered`](#write_webhook_delivered) | function | Encode a `WebhookDelivered` onto a Cap'n Proto builder. |
| [`read_webhook_delivered`](#read_webhook_delivered) | function | Decode a `WebhookDelivered` from a Cap'n Proto reader. |
| [`write_webhook_request`](#write_webhook_request) | function | Encode a `WebhookRequest` onto a Cap'n Proto builder. |
| [`read_webhook_request`](#read_webhook_request) | function | Decode a `WebhookRequest` from a Cap'n Proto reader. |
| [`write_webhook_response`](#write_webhook_response) | function | Encode a `WebhookResponse` onto a Cap'n Proto builder. |
| [`read_webhook_response`](#read_webhook_response) | function | Decode a `WebhookResponse` from a Cap'n Proto reader. |
| [`write_webhook_respond_reply`](#write_webhook_respond_reply) | function | Encode a `WebhookRespondReply` union from a typed result. |
| [`read_webhook_respond_reply`](#read_webhook_respond_reply) | function | Decode a `WebhookRespondReply` union into a typed result. |
| [`write_provision_grant`](#write_provision_grant) | function | Encode a `ProvisionGrant` onto a Cap'n Proto builder. |
| [`read_provision_grant`](#read_provision_grant) | function | Decode a `ProvisionGrant` from a Cap'n Proto reader. |
| [`write_provision_request`](#write_provision_request) | function | Encode a `ProvisionRequest` onto a Cap'n Proto builder. |
| [`read_provision_request`](#read_provision_request) | function | Decode a `ProvisionRequest` from a Cap'n Proto reader. |
| [`write_provisioned_secret`](#write_provisioned_secret) | function | Encode a `ProvisionedSecret` onto a Cap'n Proto builder. |
| [`read_provisioned_secret`](#read_provisioned_secret) | function | Decode a `ProvisionedSecret` from a Cap'n Proto reader. |
| [`write_provisioned`](#write_provisioned) | function | Encode a `Provisioned` onto a Cap'n Proto builder. |
| [`read_provisioned`](#read_provisioned) | function | Decode a `Provisioned` from a Cap'n Proto reader. |
| [`write_provision_reply`](#write_provision_reply) | function | Encode a `ProvisionReply` union from a typed result. |
| [`read_provision_reply`](#read_provision_reply) | function | Decode a `ProvisionReply` union into a typed result. |
| [`write_refresh_credentials_params`](#write_refresh_credentials_params) | function | Encode a `RefreshCredentialsParams` onto a Cap'n Proto builder. |
| [`read_refresh_credentials_params`](#read_refresh_credentials_params) | function | Decode a `RefreshCredentialsParams` from a Cap'n Proto reader. |
| [`write_refresh_credentials_result`](#write_refresh_credentials_result) | function | Encode a `RefreshCredentialsResult` onto a Cap'n Proto builder. |
| [`read_refresh_credentials_result`](#read_refresh_credentials_result) | function | Decode a `RefreshCredentialsResult` from a Cap'n Proto reader. |
| [`write_refresh_credentials_reply`](#write_refresh_credentials_reply) | function | Encode a `RefreshCredentialsReply` union from a typed result. |
| [`read_refresh_credentials_reply`](#read_refresh_credentials_reply) | function | Decode a `RefreshCredentialsReply` union into a typed result. |
| [`write_deprovision_request`](#write_deprovision_request) | function | Encode a `DeprovisionRequest` onto a Cap'n Proto builder. |
| [`read_deprovision_request`](#read_deprovision_request) | function | Decode a `DeprovisionRequest` from a Cap'n Proto reader. |
| [`write_event_poll_params`](#write_event_poll_params) | function | Encode a `EventPollParams` onto a Cap'n Proto builder. |
| [`read_event_poll_params`](#read_event_poll_params) | function | Decode a `EventPollParams` from a Cap'n Proto reader. |
| [`write_event_ack_params`](#write_event_ack_params) | function | Encode a `EventAckParams` onto a Cap'n Proto builder. |
| [`read_event_ack_params`](#read_event_ack_params) | function | Decode a `EventAckParams` from a Cap'n Proto reader. |
| [`write_listening_sessions_params`](#write_listening_sessions_params) | function | Encode a `ListeningSessionsParams` onto a Cap'n Proto builder. |
| [`read_listening_sessions_params`](#read_listening_sessions_params) | function | Decode a `ListeningSessionsParams` from a Cap'n Proto reader. |
| [`write_listening_session`](#write_listening_session) | function | Encode a `ListeningSession` onto a Cap'n Proto builder. |
| [`read_listening_session`](#read_listening_session) | function | Decode a `ListeningSession` from a Cap'n Proto reader. |
| [`write_listening_sessions_result`](#write_listening_sessions_result) | function | Encode a `ListeningSessionsResult` onto a Cap'n Proto builder. |
| [`read_listening_sessions_result`](#read_listening_sessions_result) | function | Decode a `ListeningSessionsResult` from a Cap'n Proto reader. |
| [`write_listening_sessions_reply`](#write_listening_sessions_reply) | function | Encode a `ListeningSessionsReply` union from a typed result. |
| [`read_listening_sessions_reply`](#read_listening_sessions_reply) | function | Decode a `ListeningSessionsReply` union into a typed result. |
| [`write_observability_batch`](#write_observability_batch) | function | Encode a `ObservabilityBatch` onto a Cap'n Proto builder. |
| [`read_observability_batch`](#read_observability_batch) | function | Decode a `ObservabilityBatch` from a Cap'n Proto reader. |
| [`write_observability_partial`](#write_observability_partial) | function | Encode a `ObservabilityPartial` onto a Cap'n Proto builder. |
| [`read_observability_partial`](#read_observability_partial) | function | Decode a `ObservabilityPartial` from a Cap'n Proto reader. |
| [`write_observability_retry`](#write_observability_retry) | function | Encode a `ObservabilityRetry` onto a Cap'n Proto builder. |
| [`read_observability_retry`](#read_observability_retry) | function | Decode a `ObservabilityRetry` from a Cap'n Proto reader. |
| [`write_observability_outcome`](#write_observability_outcome) | function | Encode a `ObservabilityOutcome` union. |
| [`read_observability_outcome`](#read_observability_outcome) | function | Decode a `ObservabilityOutcome` union. |
| [`write_observability_reply`](#write_observability_reply) | function | Encode a `ObservabilityReply` union from a typed result. |
| [`read_observability_reply`](#read_observability_reply) | function | Decode a `ObservabilityReply` union into a typed result. |
| [`write_observability_query`](#write_observability_query) | function | Encode a `ObservabilityQuery` onto a Cap'n Proto builder. |
| [`read_observability_query`](#read_observability_query) | function | Decode a `ObservabilityQuery` from a Cap'n Proto reader. |
| [`write_observability_hot_request`](#write_observability_hot_request) | function | Encode a `ObservabilityHotRequest` onto a Cap'n Proto builder. |
| [`read_observability_hot_request`](#read_observability_hot_request) | function | Decode a `ObservabilityHotRequest` from a Cap'n Proto reader. |
| [`write_observability_hot_table`](#write_observability_hot_table) | function | Encode a `ObservabilityHotTable` onto a Cap'n Proto builder. |
| [`read_observability_hot_table`](#read_observability_hot_table) | function | Decode a `ObservabilityHotTable` from a Cap'n Proto reader. |
| [`write_observability_hot_rows`](#write_observability_hot_rows) | function | Encode a `ObservabilityHotRows` onto a Cap'n Proto builder. |
| [`read_observability_hot_rows`](#read_observability_hot_rows) | function | Decode a `ObservabilityHotRows` from a Cap'n Proto reader. |
| [`write_observability_hot_reply`](#write_observability_hot_reply) | function | Encode a `ObservabilityHotReply` union. |
| [`read_observability_hot_reply`](#read_observability_hot_reply) | function | Decode a `ObservabilityHotReply` union. |
| [`write_observability_paged_out_files`](#write_observability_paged_out_files) | function | Encode a `ObservabilityPagedOutFiles` onto a Cap'n Proto builder. |
| [`read_observability_paged_out_files`](#read_observability_paged_out_files) | function | Decode a `ObservabilityPagedOutFiles` from a Cap'n Proto reader. |
| [`write_observability_rows`](#write_observability_rows) | function | Encode a `ObservabilityRows` onto a Cap'n Proto builder. |
| [`read_observability_rows`](#read_observability_rows) | function | Decode a `ObservabilityRows` from a Cap'n Proto reader. |
| [`write_observability_query_reply`](#write_observability_query_reply) | function | Encode a `ObservabilityQueryReply` union from a typed result. |
| [`read_observability_query_reply`](#read_observability_query_reply) | function | Decode a `ObservabilityQueryReply` union into a typed result. |
| [`write_personal_fields`](#write_personal_fields) | function | Encode a `PersonalFields` onto a Cap'n Proto builder. |
| [`read_personal_fields`](#read_personal_fields) | function | Decode a `PersonalFields` from a Cap'n Proto reader. |
| [`write_read_personal_state_params`](#write_read_personal_state_params) | function | Encode a `ReadPersonalStateParams` onto a Cap'n Proto builder. |
| [`read_read_personal_state_params`](#read_read_personal_state_params) | function | Decode a `ReadPersonalStateParams` from a Cap'n Proto reader. |
| [`write_personal_state_entry`](#write_personal_state_entry) | function | Encode a `PersonalStateEntry` onto a Cap'n Proto builder. |
| [`read_personal_state_entry`](#read_personal_state_entry) | function | Decode a `PersonalStateEntry` from a Cap'n Proto reader. |
| [`write_read_personal_state_result`](#write_read_personal_state_result) | function | Encode a `ReadPersonalStateResult` onto a Cap'n Proto builder. |
| [`read_read_personal_state_result`](#read_read_personal_state_result) | function | Decode a `ReadPersonalStateResult` from a Cap'n Proto reader. |
| [`write_read_personal_state_reply`](#write_read_personal_state_reply) | function | Encode a `ReadPersonalStateReply` union from a typed result. |
| [`read_read_personal_state_reply`](#read_read_personal_state_reply) | function | Decode a `ReadPersonalStateReply` union into a typed result. |
| [`write_list_wanted_titles_params`](#write_list_wanted_titles_params) | function | Encode a `ListWantedTitlesParams` onto a Cap'n Proto builder. |
| [`read_list_wanted_titles_params`](#read_list_wanted_titles_params) | function | Decode a `ListWantedTitlesParams` from a Cap'n Proto reader. |
| [`write_wanted_title`](#write_wanted_title) | function | Encode a `WantedTitle` onto a Cap'n Proto builder. |
| [`read_wanted_title`](#read_wanted_title) | function | Decode a `WantedTitle` from a Cap'n Proto reader. |
| [`write_wanted_titles`](#write_wanted_titles) | function | Encode a `WantedTitles` onto a Cap'n Proto builder. |
| [`read_wanted_titles`](#read_wanted_titles) | function | Decode a `WantedTitles` from a Cap'n Proto reader. |
| [`write_wanted_titles_reply`](#write_wanted_titles_reply) | function | Encode a `WantedTitlesReply` union from a typed result. |
| [`read_wanted_titles_reply`](#read_wanted_titles_reply) | function | Decode a `WantedTitlesReply` union into a typed result. |
| [`write_personal_state_change`](#write_personal_state_change) | function | Encode a `PersonalStateChange` onto a Cap'n Proto builder. |
| [`read_personal_state_change`](#read_personal_state_change) | function | Decode a `PersonalStateChange` from a Cap'n Proto reader. |
| [`write_write_personal_state_params`](#write_write_personal_state_params) | function | Encode a `WritePersonalStateParams` onto a Cap'n Proto builder. |
| [`read_write_personal_state_params`](#read_write_personal_state_params) | function | Decode a `WritePersonalStateParams` from a Cap'n Proto reader. |
| [`write_personal_write_outcome`](#write_personal_write_outcome) | function | Encode a `PersonalWriteOutcome` onto a Cap'n Proto builder. |
| [`read_personal_write_outcome`](#read_personal_write_outcome) | function | Decode a `PersonalWriteOutcome` from a Cap'n Proto reader. |
| [`write_write_personal_state_result`](#write_write_personal_state_result) | function | Encode a `WritePersonalStateResult` onto a Cap'n Proto builder. |
| [`read_write_personal_state_result`](#read_write_personal_state_result) | function | Decode a `WritePersonalStateResult` from a Cap'n Proto reader. |
| [`write_write_personal_state_reply`](#write_write_personal_state_reply) | function | Encode a `WritePersonalStateReply` union from a typed result. |
| [`read_write_personal_state_reply`](#read_write_personal_state_reply) | function | Decode a `WritePersonalStateReply` union into a typed result. |
| [`write_book_search`](#write_book_search) | function | Encode a `BookSearch` onto a Cap'n Proto builder. |
| [`read_book_search`](#read_book_search) | function | Decode a `BookSearch` from a Cap'n Proto reader. |
| [`write_book_summary`](#write_book_summary) | function | Encode a `BookSummary` onto a Cap'n Proto builder. |
| [`read_book_summary`](#read_book_summary) | function | Decode a `BookSummary` from a Cap'n Proto reader. |
| [`write_book_page`](#write_book_page) | function | Encode a `BookPage` onto a Cap'n Proto builder. |
| [`read_book_page`](#read_book_page) | function | Decode a `BookPage` from a Cap'n Proto reader. |
| [`write_book_page_reply`](#write_book_page_reply) | function | Encode a `BookPageReply` union from a typed result. |
| [`read_book_page_reply`](#read_book_page_reply) | function | Decode a `BookPageReply` union into a typed result. |
| [`write_book_lookup`](#write_book_lookup) | function | Encode a `BookLookup` onto a Cap'n Proto builder. |
| [`read_book_lookup`](#read_book_lookup) | function | Decode a `BookLookup` from a Cap'n Proto reader. |
| [`write_library_edition`](#write_library_edition) | function | Encode a `LibraryEdition` onto a Cap'n Proto builder. |
| [`read_library_edition`](#read_library_edition) | function | Decode a `LibraryEdition` from a Cap'n Proto reader. |
| [`write_library_name`](#write_library_name) | function | Encode a `LibraryName` onto a Cap'n Proto builder. |
| [`read_library_name`](#read_library_name) | function | Decode a `LibraryName` from a Cap'n Proto reader. |
| [`write_library_book`](#write_library_book) | function | Encode a `LibraryBook` onto a Cap'n Proto builder. |
| [`read_library_book`](#read_library_book) | function | Decode a `LibraryBook` from a Cap'n Proto reader. |
| [`write_library_book_reply`](#write_library_book_reply) | function | Encode a `LibraryBookReply` union from a typed result. |
| [`read_library_book_reply`](#read_library_book_reply) | function | Decode a `LibraryBookReply` union into a typed result. |
| [`write_name_query`](#write_name_query) | function | Encode a `NameQuery` onto a Cap'n Proto builder. |
| [`read_name_query`](#read_name_query) | function | Decode a `NameQuery` from a Cap'n Proto reader. |
| [`write_name_page`](#write_name_page) | function | Encode a `NamePage` onto a Cap'n Proto builder. |
| [`read_name_page`](#read_name_page) | function | Decode a `NamePage` from a Cap'n Proto reader. |
| [`write_name_page_reply`](#write_name_page_reply) | function | Encode a `NamePageReply` union from a typed result. |
| [`read_name_page_reply`](#read_name_page_reply) | function | Decode a `NamePageReply` union into a typed result. |
| [`write_download_query`](#write_download_query) | function | Encode a `DownloadQuery` onto a Cap'n Proto builder. |
| [`read_download_query`](#read_download_query) | function | Decode a `DownloadQuery` from a Cap'n Proto reader. |
| [`write_download_entry`](#write_download_entry) | function | Encode a `DownloadEntry` onto a Cap'n Proto builder. |
| [`read_download_entry`](#read_download_entry) | function | Decode a `DownloadEntry` from a Cap'n Proto reader. |
| [`write_download_page`](#write_download_page) | function | Encode a `DownloadPage` onto a Cap'n Proto builder. |
| [`read_download_page`](#read_download_page) | function | Decode a `DownloadPage` from a Cap'n Proto reader. |
| [`write_download_page_reply`](#write_download_page_reply) | function | Encode a `DownloadPageReply` union from a typed result. |
| [`read_download_page_reply`](#read_download_page_reply) | function | Decode a `DownloadPageReply` union into a typed result. |
| [`write_download_ask`](#write_download_ask) | function | Encode a `DownloadAsk` onto a Cap'n Proto builder. |
| [`read_download_ask`](#read_download_ask) | function | Decode a `DownloadAsk` from a Cap'n Proto reader. |
| [`write_download_asked`](#write_download_asked) | function | Encode a `DownloadAsked` onto a Cap'n Proto builder. |
| [`read_download_asked`](#read_download_asked) | function | Decode a `DownloadAsked` from a Cap'n Proto reader. |
| [`write_download_ask_reply`](#write_download_ask_reply) | function | Encode a `DownloadAskReply` union from a typed result. |
| [`read_download_ask_reply`](#read_download_ask_reply) | function | Decode a `DownloadAskReply` union into a typed result. |
| [`write_holding_query`](#write_holding_query) | function | Encode a `HoldingQuery` onto a Cap'n Proto builder. |
| [`read_holding_query`](#read_holding_query) | function | Decode a `HoldingQuery` from a Cap'n Proto reader. |
| [`write_holding_entry`](#write_holding_entry) | function | Encode a `HoldingEntry` onto a Cap'n Proto builder. |
| [`read_holding_entry`](#read_holding_entry) | function | Decode a `HoldingEntry` from a Cap'n Proto reader. |
| [`write_holding_page`](#write_holding_page) | function | Encode a `HoldingPage` onto a Cap'n Proto builder. |
| [`read_holding_page`](#read_holding_page) | function | Decode a `HoldingPage` from a Cap'n Proto reader. |
| [`write_holding_page_reply`](#write_holding_page_reply) | function | Encode a `HoldingPageReply` union from a typed result. |
| [`read_holding_page_reply`](#read_holding_page_reply) | function | Decode a `HoldingPageReply` union into a typed result. |
| [`write_fingerprint_query`](#write_fingerprint_query) | function | Encode a `FingerprintQuery` onto a Cap'n Proto builder. |
| [`read_fingerprint_query`](#read_fingerprint_query) | function | Decode a `FingerprintQuery` from a Cap'n Proto reader. |
| [`write_audio_fingerprint`](#write_audio_fingerprint) | function | Encode a `AudioFingerprint` onto a Cap'n Proto builder. |
| [`read_audio_fingerprint`](#read_audio_fingerprint) | function | Decode a `AudioFingerprint` from a Cap'n Proto reader. |
| [`write_fingerprinted_copy`](#write_fingerprinted_copy) | function | Encode a `FingerprintedCopy` onto a Cap'n Proto builder. |
| [`read_fingerprinted_copy`](#read_fingerprinted_copy) | function | Decode a `FingerprintedCopy` from a Cap'n Proto reader. |
| [`write_fingerprint_page`](#write_fingerprint_page) | function | Encode a `FingerprintPage` onto a Cap'n Proto builder. |
| [`read_fingerprint_page`](#read_fingerprint_page) | function | Decode a `FingerprintPage` from a Cap'n Proto reader. |
| [`write_fingerprint_page_reply`](#write_fingerprint_page_reply) | function | Encode a `FingerprintPageReply` union from a typed result. |
| [`read_fingerprint_page_reply`](#read_fingerprint_page_reply) | function | Decode a `FingerprintPageReply` union into a typed result. |
| [`write_fingerprint_read`](#write_fingerprint_read) | function | Encode a `FingerprintRead` onto a Cap'n Proto builder. |
| [`read_fingerprint_read`](#read_fingerprint_read) | function | Decode a `FingerprintRead` from a Cap'n Proto reader. |
| [`write_fingerprint_bytes`](#write_fingerprint_bytes) | function | Encode a `FingerprintBytes` onto a Cap'n Proto builder. |
| [`read_fingerprint_bytes`](#read_fingerprint_bytes) | function | Decode a `FingerprintBytes` from a Cap'n Proto reader. |
| [`write_fingerprint_bytes_reply`](#write_fingerprint_bytes_reply) | function | Encode a `FingerprintBytesReply` union from a typed result. |
| [`read_fingerprint_bytes_reply`](#read_fingerprint_bytes_reply) | function | Decode a `FingerprintBytesReply` union into a typed result. |
| [`write_listing_query`](#write_listing_query) | function | Encode a `ListingQuery` onto a Cap'n Proto builder. |
| [`read_listing_query`](#read_listing_query) | function | Decode a `ListingQuery` from a Cap'n Proto reader. |
| [`write_edition_listing`](#write_edition_listing) | function | Encode a `EditionListing` onto a Cap'n Proto builder. |
| [`read_edition_listing`](#read_edition_listing) | function | Decode a `EditionListing` from a Cap'n Proto reader. |
| [`write_listing_page`](#write_listing_page) | function | Encode a `ListingPage` onto a Cap'n Proto builder. |
| [`read_listing_page`](#read_listing_page) | function | Decode a `ListingPage` from a Cap'n Proto reader. |
| [`write_listing_page_reply`](#write_listing_page_reply) | function | Encode a `ListingPageReply` union from a typed result. |
| [`read_listing_page_reply`](#read_listing_page_reply) | function | Decode a `ListingPageReply` union into a typed result. |
| [`write_store_search`](#write_store_search) | function | Encode a `StoreSearch` onto a Cap'n Proto builder. |
| [`read_store_search`](#read_store_search) | function | Decode a `StoreSearch` from a Cap'n Proto reader. |
| [`write_store_listing`](#write_store_listing) | function | Encode a `StoreListing` onto a Cap'n Proto builder. |
| [`read_store_listing`](#read_store_listing) | function | Decode a `StoreListing` from a Cap'n Proto reader. |
| [`write_store_book`](#write_store_book) | function | Encode a `StoreBook` onto a Cap'n Proto builder. |
| [`read_store_book`](#read_store_book) | function | Decode a `StoreBook` from a Cap'n Proto reader. |
| [`write_store_book_page`](#write_store_book_page) | function | Encode a `StoreBookPage` onto a Cap'n Proto builder. |
| [`read_store_book_page`](#read_store_book_page) | function | Decode a `StoreBookPage` from a Cap'n Proto reader. |
| [`write_store_book_page_reply`](#write_store_book_page_reply) | function | Encode a `StoreBookPageReply` union from a typed result. |
| [`read_store_book_page_reply`](#read_store_book_page_reply) | function | Decode a `StoreBookPageReply` union into a typed result. |
| [`write_shelf_info`](#write_shelf_info) | function | Encode a `ShelfInfo` onto a Cap'n Proto builder. |
| [`read_shelf_info`](#read_shelf_info) | function | Decode a `ShelfInfo` from a Cap'n Proto reader. |
| [`write_shelf_list`](#write_shelf_list) | function | Encode a `ShelfList` onto a Cap'n Proto builder. |
| [`read_shelf_list`](#read_shelf_list) | function | Decode a `ShelfList` from a Cap'n Proto reader. |
| [`write_shelf_list_reply`](#write_shelf_list_reply) | function | Encode a `ShelfListReply` union from a typed result. |
| [`read_shelf_list_reply`](#read_shelf_list_reply) | function | Decode a `ShelfListReply` union into a typed result. |
| [`write_shelf_query`](#write_shelf_query) | function | Encode a `ShelfQuery` onto a Cap'n Proto builder. |
| [`read_shelf_query`](#read_shelf_query) | function | Decode a `ShelfQuery` from a Cap'n Proto reader. |
| [`write_match_book`](#write_match_book) | function | Encode a `MatchBook` onto a Cap'n Proto builder. |
| [`read_match_book`](#read_match_book) | function | Decode a `MatchBook` from a Cap'n Proto reader. |
| [`write_match_query`](#write_match_query) | function | Encode a `MatchQuery` onto a Cap'n Proto builder. |
| [`read_match_query`](#read_match_query) | function | Decode a `MatchQuery` from a Cap'n Proto reader. |
| [`write_book_offer`](#write_book_offer) | function | Encode a `BookOffer` onto a Cap'n Proto builder. |
| [`read_book_offer`](#read_book_offer) | function | Decode a `BookOffer` from a Cap'n Proto reader. |
| [`write_book_match`](#write_book_match) | function | Encode a `BookMatch` onto a Cap'n Proto builder. |
| [`read_book_match`](#read_book_match) | function | Decode a `BookMatch` from a Cap'n Proto reader. |
| [`write_book_matches`](#write_book_matches) | function | Encode a `BookMatches` onto a Cap'n Proto builder. |
| [`read_book_matches`](#read_book_matches) | function | Decode a `BookMatches` from a Cap'n Proto reader. |
| [`write_book_matches_reply`](#write_book_matches_reply) | function | Encode a `BookMatchesReply` union from a typed result. |
| [`read_book_matches_reply`](#read_book_matches_reply) | function | Decode a `BookMatchesReply` union into a typed result. |
| [`write_book_radar_axis`](#write_book_radar_axis) | function | Encode a `BookRadarAxis` onto a Cap'n Proto builder. |
| [`read_book_radar_axis`](#read_book_radar_axis) | function | Decode a `BookRadarAxis` from a Cap'n Proto reader. |
| [`read_any_message`](#read_any_message) | function | Decodes `bytes` as an unpacked single-segment Cap'n Proto message whose root is the struct `selector` names, through that struct's `read_*` codec, and drops the result. |
| [`roundtrip_any_message`](#roundtrip_any_message) | function | Decodes `bytes` as the struct `selector` names (as `read_any_message` does), writes the value back through that struct's `write_*` codec, decodes the result and requires it to equal the first value. |
| [`READ_ANY_COUNT`](#read_any_count) | constant | Number of root structs `read_any_message` can decode; selectors are `0..READ_ANY_COUNT` in schema order. |

## Structs

### EventConsumerSpec

```rust
pub struct EventConsumerSpec {
    pub event_type: String,
    pub schema_versions: Vec<u32>,
    pub supports_suspend: bool,
}
```

One declared event consumer: a `\[\[events.consumers\]\]` row the default
entrypoint's `event(batch)` handler accepts.

**Fields**

- `event_type`: Versioned event type (snake_case, e.g. `book_acquired`).
- `schema_versions`: Schema versions the guest can consume; never empty.
- `supports_suspend`: Whether `EventResult.suspended` is supported for this type.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PluginCapabilities

```rust
pub struct PluginCapabilities {
    pub entrypoints: Vec<Entrypoint>,
    pub consumes: Vec<EventConsumerSpec>,
    pub produces: Vec<String>,
    pub jobs: Vec<String>,
    pub databases: Vec<String>,
    pub bindings: Vec<String>,
    pub queue_consumers: Vec<String>,
    pub queue_producers: Vec<String>,
    pub crons: Vec<String>,
    pub sockets: bool,
    pub webhooks: bool,
}
```

Typed capability declaration returned by `describe()`. The host compares
it with `plugin.toml` and the operator grant; widening is rejected at spawn.

**Fields**

- `entrypoints`: Named entrypoints the guest exports.
- `consumes`: Event types the default entrypoint consumes (`event(batch)` trigger).
- `produces`: Event types the guest may publish through its `EVENTS` binding.
- `jobs`: Command types the default entrypoint runs (`job(controller)` trigger).
- `databases`: Plugin-owned database binding names (`\[\[databases\]\]`).
- `bindings`: Other named bindings the guest expects on `env` (`CONFIG`, `SECRETS`,
  `WORK_FS`, `OAUTH`, `KV`, `EVENTS`, `\[\[queues.producers\]\]` names, ...).
- `queue_consumers`: Queues the default entrypoint consumes (`queue(batch)` trigger).
- `queue_producers`: Queues the guest may send to through its `\[\[queues.producers\]\]` bindings.
- `crons`: Five-field UTC cron schedules the default entrypoint handles
  (`scheduled(controller)` trigger, `\[triggers\] crons`), normalized to
  single spaces.
- `sockets`: True when the guest declared `\[sockets\]`: it receives the host-brokered
  `Sockets` binding and may export a `SocketHandler` for pushed messages.
- `webhooks`: True when the guest declared `\[\[webhooks\]\]`: it receives the host-served
  `Webhooks` binding and may export a `WebhookHandler` the host wakes when
  it stores deliveries.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CatalogCapabilities

```rust
pub struct CatalogCapabilities {
    pub detail_by_isbn: bool,
    pub price_by_isbn: bool,
    pub price_by_asin: bool,
    pub detail_by_product_id: bool,
    pub quality_offers: bool,
    pub series_listing: bool,
    pub contributor_listing: bool,
    pub related_listing: bool,
    pub feeds: bool,
    pub personal_reads: PersonalFields,
    pub personal_writes: PersonalFields,
    pub personal_match: PersonalMatch,
    pub rating_scale: RatingScale,
    pub wanted_titles: bool,
    pub open_titles: bool,
    pub store_records: bool,
}
```

Catalog behaviours a storefront declares in `describe()`. Catalog search
reads them instead of special-casing plugin ids; every flag defaults to
false, so a guest that says nothing keeps the plain behaviour.

**Fields**

- `detail_by_isbn`: True when `catalogDetail` resolves a bare ISBN (sent in both `productId`
  and `isbn`) to a full bibliographic record. Catalog search then asks this
  store to fill description, narrators, runtime and genres on lean result
  rows from any store that carry an ISBN.
- `price_by_isbn`: True when `purchaseHint` / `purchaseHints` price a query by its exact
  ISBN (`lookup = isbn`): the answer is the store's listing of that ISBN
  or not found, never a title match. The host then prices a card at this
  store by the ISBNs of the card's recording before searching by title.
- `price_by_asin`: True when `purchaseHint` / `purchaseHints` price a query by its exact
  ASIN (`lookup = asin`), as `priceByIsbn` does for ISBNs.
- `detail_by_product_id`: True when `catalogDetail` resolves this store's own `productId` (an id
  its search, expand or deals hits gave) to a full bibliographic record.
  Catalog search then asks this store to fill lean result rows it listed
  itself, and a book's page asks it for the editions it listed. A store
  that leaves it false is never woken for a detail lookup by product id.
- `quality_offers`: True when `qualityOffers` answers which audio quality an account would
  download for a title. The host's quality-upgrade check asks only stores
  that declare it.
- `series_listing`: True when `listSeries` answers the books of a series by the store's own
  series id. The host fills series from this store's ids only when set.
- `contributor_listing`: True when `listContributor` answers the books of a contributor by the
  store's own contributor id. The host fills people from this store's ids
  only when set.
- `related_listing`: True when `expandCandidates`, sent a seed that names only one of this
  store's own product ids (its `source` and `productId`, with no title,
  people or series), answers that product's related list as the store
  shows it ("listeners also enjoyed", "you might also like") and nothing
  else. The host's catalog fill asks only stores that declare it for the
  related lists of the books the library holds or wishes for.
- `feeds`: True when `listFeeds` and `readFeed` answer: the store offers ranked
  lists of books (bestsellers, deals, editors' picks) that the host shows
  as Discover shelves. The host asks only stores that declare it.
- `personal_reads`: The parts of a patron's own state on this store (listening position,
  finished flag, ratings, review) that `readPersonalState` answers. All
  false (the default) means the host never asks.
- `personal_writes`: The parts of a patron's own state `writePersonalState` saves on the
  store. All false (the default) means the host never sends changes.
- `personal_match`: How the host names the titles it asks about: by the product ids the
  account's scan listed (the default), or, for a store that keeps a
  patron's shelves without selling them, by the identifiers of the
  patron's titles in the library (`ReadPersonalStateParams.titles`).
- `rating_scale`: The scale the store rates on. The host keeps a patron's own rating in
  half stars and converts at the boundary
  (`docs/adr/store-personal-state.md`). The default is whole stars.
- `wanted_titles`: True when `listWantedTitles` answers: the store keeps a list of titles
  the account holder wants to read. The host asks only stores that
  declare it. When the store is matched by product id and also reads and
  writes `readingStatus`, that status says only whether a title is on the
  list: the host asks for it by `ReadPersonalStateParams.titles` to send
  the patron's wishes, and not for the titles the account holds.
- `open_titles`: True when every title the store lists is free to download and needs no
  sign-in (public-domain recordings, a publisher's giveaways): the host
  calls `fetchTitle` for it with empty `credentials`. The host lets a
  patron add such a title to the library straight from its catalog record
  (`catalogDetail`, so `detailByProductId` must be true too), and keeps it
  under an account of its own making that holds no sign-in. Only valid with
  `portalAuthMode = none`; the store then counts as one that sells, so its
  titles are listed, priced (`priceCents = 0`) and shown on its feeds'
  shelves like any store's.
- `store_records`: True when `fetchTitle` answers `FetchOptions.recordsOnly`: the store's
  own records of a title (`catalogRecord`, `annotations`) without its
  audio. The host then takes the audio from a copy it can reach and asks
  the store only for the records. A store that leaves it false is never
  sent `recordsOnly`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RatingScale

```rust
pub struct RatingScale {
    pub kind: RatingScaleKind,
    pub steps: u32,
    pub dimensions: bool,
}
```

The scale a store rates titles on.

**Fields**

- `kind`: The kind of scale.
- `steps`: The scale's top step for `points` (2 to 100) and `thumbs` (2 or 3);
  ignored for stars.
- `dimensions`: True when the store rates the performance and the story apart from
  the overall rating (`PersonalStateEntry.ratingPerformance` and
  `ratingStory`, whole stars; Audible). Only a `wholeStars` scale may
  declare it. False (the default) means the store keeps one overall
  rating, and the host keeps Bookclerk's performance and story ratings
  whatever the store answers.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonalTitleRef

```rust
pub struct PersonalTitleRef {
    pub product_id: String,
    pub identifiers: Vec<Identifier>,
    pub store_ref: String,
}
```

One title the host asks a store about by its identifiers
(`PersonalMatch.identifiers`, or a wish on a store with
`CatalogCapabilities.wantedTitles`).

**Fields**

- `product_id`: The host's key for the title (its work id); entries answer with it as
  `PersonalStateEntry.productId`.
- `identifiers`: The title's identifiers in the library (ISBN, ASIN, the store's own
  schemes); at most `maxPersonalTitleIdentifiers`.
- `store_ref`: The store's own reference for the title, as an earlier entry's
  `storeRef` gave it; empty before the store first matched it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Brand

```rust
pub struct Brand {
    pub id: String,
    pub name: String,
    pub bg: String,
    pub fg: String,
    pub accent: String,
    pub icon_url: Option<String>,
}
```

Portal brand crossing the RPC boundary. Distinct from `plugin.toml`
`logo`: `iconUrl` is the live URL or data URI the SPA renders.

**Fields**

- `id`: Brand id (often matches the plugin id); empty means "no brand".
- `name`: Display name shown next to the brand swatch.
- `bg`: Background CSS color (hex or named).
- `fg`: Foreground CSS color for text on `bg`.
- `accent`: Accent CSS color for highlights / CTAs.
- `icon_url`: Icon URL or data URI for the portal.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ConfigOption

```rust
pub struct ConfigOption {
    pub key: String,
    pub label: String,
    pub values: Vec<ConfigOptionValue>,
}
```

One discoverable config option group advertised for sources.

**Fields**

- `key`: Config key under the plugin's `config.toml` table.
- `label`: Operator-facing label for the option group.
- `values`: Allowed selectable values for this key.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ConfigOptionValue

```rust
pub struct ConfigOptionValue {
    pub id: String,
    pub label: String,
}
```

One selectable value under a `ConfigOption`.

**Fields**

- `id`: Value written to config when selected.
- `label`: Operator-facing label for this value.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliSchema

```rust
pub struct CliSchema {
    pub commands: Vec<CliCommandSpec>,
}
```

Declared plugin CLI surface (`PluginCli.describe` / `describe().cli`).

**Fields**

- `commands`: Commands exposed as `bookclerk plugins <id> <command> ...`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliCommandSpec

```rust
pub struct CliCommandSpec {
    pub name: String,
    pub about: Option<String>,
    pub args: Vec<CliArgSpec>,
}
```

One plugin CLI command under `CliSchema`.

**Fields**

- `name`: Command verb after the plugin id (for example "ping").
- `about`: Short help text for `--help`.
  `None` when absent (wire zero value).
- `args`: Argument / flag specs for this command.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliArgSpec

```rust
pub struct CliArgSpec {
    pub name: String,
    pub long: Option<String>,
    pub short: Option<String>,
    pub kind: CliArgKind,
    pub required: bool,
    pub default: Option<String>,
    pub about: Option<String>,
    pub positional: bool,
}
```

One CLI argument or flag under a `CliCommandSpec`.

**Fields**

- `name`: Internal arg name used as `CliArg.name` on invoke.
- `long`: Long flag without leading dashes (e.g. "message" -> `--message`).
  `None` when absent (wire zero value).
- `short`: Short flag character (e.g. "m" -> `-m`).
  `None` when absent (wire zero value).
- `kind`: Parsed value kind.
- `required`: When true, the host rejects invoke if the arg is missing.
- `default`: Default string form when the operator omits the arg.
  `None` when absent (wire zero value).
- `about`: Help text for this arg.
  `None` when absent (wire zero value).
- `positional`: When true, the arg is positional rather than a flagged option.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliArg

```rust
pub struct CliArg {
    pub name: String,
    pub value: String,
}
```

One named argument value passed to `PluginCli.invoke`.

**Fields**

- `name`: Arg name matching a `CliArgSpec.name`.
- `value`: String form of the value (the guest parses per `CliArgSpec.kind`).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliInvokeParams

```rust
pub struct CliInvokeParams {
    pub command: String,
    pub args: Vec<CliArg>,
}
```

Params of `PluginCli.invoke`.

**Fields**

- `command`: Command name matching a `CliCommandSpec.name`.
- `args`: Named argument values.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CliInvokeResult

```rust
pub struct CliInvokeResult {
    pub exit_code: i32,
    pub stdout: String,
    pub stderr: String,
    pub payload: ExtensibleConfig,
}
```

Result of `PluginCli.invoke`.

**Fields**

- `exit_code`: Process-style exit code (0 = success).
- `stdout`: Captured standard output text.
- `stderr`: Captured standard error text.
- `payload`: Structured payload for machine consumers; empty `mediaType` when absent.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DatabaseAdapterConfig

```rust
pub struct DatabaseAdapterConfig {
    pub plugin_data_dir: String,
    pub settings: ExtensibleConfig,
    pub binding: Option<String>,
    pub instance_id: Option<String>,
    pub open_existing: bool,
}
```

Author-facing database adapter configuration carried in
`DatabaseContext.adapter`. This is the generic bootstrap mechanism for
third-party adapters: the operator's granted `\[database.<id>\]` table plus
the scoped writable data dir. First-party host-managed adapters receive
host-private connect params in `DatabaseContext.config` instead.

**Fields**

- `plugin_data_dir`: Scoped writable directory for this plugin (`.../plugins/<id>/data`).
- `settings`: Granted plugin settings (operator `\[database.<id>\]` table) as
  `application/json`; `{}` when the operator configured nothing.
- `binding`: Named plugin database binding this open serves; empty for the primary
  library open. Adapters advertising `DbCapabilities.pluginDatabases` must
  serve each binding from its own isolated database.
  `None` when absent (wire zero value).
- `instance_id`: Host-issued opaque instance id for this (owner plugin, binding) pair.
  Collision-resistant and stable across re-opens. Empty for the primary
  library open. Third-party adapters must key isolated databases on this
  value rather than `binding` alone (two plugins may both declare `DB`).
  `None` when absent (wire zero value).
- `open_existing`: When true, open an existing binding unit and do not provision a missing
  one (read-only backup capture). False lets the adapter create the unit.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DiagnoseResult

```rust
pub struct DiagnoseResult {
    pub lines: Vec<String>,
}
```

Operator-facing diagnostic lines printed by `bookclerk plugins diagnose`.

**Fields**

- `lines`: Human-readable probe lines.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SourceAccount

```rust
pub struct SourceAccount {
    pub account_id: String,
    pub source: String,
    pub marketplace: String,
    pub label: Option<String>,
    pub scan_enabled: bool,
}
```

Source account metadata returned from login and stored by the host.

**Fields**

- `account_id`: Stable account id within this source plugin.
- `source`: Source plugin id (the host forces this to the guest's install id).
- `marketplace`: Storefront marketplace / region code (for example `us`, `uk`).
- `label`: Operator-facing label.
  `None` when absent (wire zero value).
- `scan_enabled`: When true, bare / scheduled scans include this account. Explicit CLI
  `--account` bypasses this flag.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LoginParams

```rust
pub struct LoginParams {
    pub plugin_data_dir: String,
    pub marketplace: String,
    pub label: Option<String>,
    pub email: Option<String>,
    pub password: Option<String>,
    pub force: bool,
    pub callback_bind: Option<String>,
    pub callback_ipc: Option<String>,
    pub callback_public_base: Option<String>,
    pub external: bool,
    pub response_url: Option<String>,
    pub show_qr: bool,
    pub timeout_secs: Option<u64>,
    pub extra: ExtensibleConfig,
    pub sign_in: SignInOffer,
}
```

Params of `ContentSource.login` and `ContentSource.loginStart`. Password
sources fill email/password; OAuth sources use callback / external fields.
There is no files-dir root or library DB path -- only `pluginDataDir`.

**Fields**

- `plugin_data_dir`: Scoped writable directory for this plugin only (`.../plugins/<id>/data`).
- `marketplace`: Marketplace / locale for the storefront; empty means the guest default.
- `label`: Operator label stored on the account row.
  `None` when absent (wire zero value).
- `email`: Account email / username for password logins; empty for pure OAuth.
  `None` when absent (wire zero value).
- `password`: Account password for password logins; never logged; empty for OAuth.
  `None` when absent (wire zero value).
- `force`: When true, overwrite an existing sealed credential for this account.
- `callback_bind`: Unused: hosts leave it empty since browser sign-in moved to `signIn`,
  and guests ignore it. Kept so the ordinals stay append-only.
  `None` when absent (wire zero value).
- `callback_ipc`: Unused: hosts leave it empty since browser sign-in moved to `signIn`,
  and guests ignore it. Kept so the ordinals stay append-only.
  `None` when absent (wire zero value).
- `callback_public_base`: Unused: hosts leave it empty since browser sign-in moved to `signIn`,
  and guests ignore it. Kept so the ordinals stay append-only.
  `None` when absent (wire zero value).
- `external`: When true, the operator pastes the store's redirect URL back instead of
  the host serving the sign-in.
- `response_url`: Pre-supplied OAuth redirect URL (paste flow).
  `None` when absent (wire zero value).
- `show_qr`: Prefer QR output when the guest supports it.
- `timeout_secs`: Seconds a browser sign-in may take to complete; guest default when 0.
  `None` when absent (wire zero value).
- `extra`: Store-specific knobs as `application/json`; guests may ignore unknowns.
- `sign_in`: Where the host serves this browser sign-in, on `loginStart` only. Its
  `path` is empty on `login`, and on a `loginStart` from a host that
  cannot serve one: the guest then fails with `unsupported` or falls back
  to `external`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInOffer

```rust
pub struct SignInOffer {
    pub path: String,
    pub origin: Option<String>,
}
```

The host's offer for one browser sign-in (`LoginParams.signIn`).

The host serves `path` on the library's own origin, the one the person's
browser already reaches it at (a domain name, a local address, a branch,
the hosted demo), and forwards every request under it to the guest's
`ContentSource.loginRequest`. The guest needs no listener of its own. It
answers `loginStart` with a URL under `path` to serve its own pages (a
sign-in proxy), or with the provider's page when the provider redirects
back to `origin` + `path`.

**Fields**

- `path`: Path prefix on the library's origin, such as
  `/api/portal/sign-in/3f9c...`: starts with `/`, no trailing slash, at
  most `maxSignInPathBytes`. Its last segment is a host-chosen token of
  128 random bits, the only thing that admits a request, so the guest
  must not show it to anyone but the person signing in.
- `origin`: The library's public origin (`https://books.example.com`), no path or
  trailing slash, when the operator pinned one; empty otherwise. A guest
  whose provider needs an absolute redirect URL refuses with
  `unsupported` when it is empty.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInRequest

```rust
pub struct SignInRequest {
    pub session_id: String,
    pub method: String,
    pub target: String,
    pub headers: Vec<OriginHeader>,
    pub body: Vec<u8>,
}
```

One browser request under `SignInOffer.path`, for
`ContentSource.loginRequest`.

**Fields**

- `session_id`: Session id `loginStart` returned.
- `method`: Request method, an HTTP token (`GET`, `POST`, ...).
- `target`: Path and query in origin form, starting with `SignInOffer.path`, at
  most `maxSignInTargetBytes`.
- `headers`: Request header fields in order, at most `maxSignInHeaders` and
  `maxSignInHeaderBytes`. The host removes `cookie`, `authorization`,
  `host`, hop-by-hop and forwarding fields: the library's own sign-in
  never reaches the guest.
- `body`: Request body, at most `maxSignInRequestBodyBytes`; empty when none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInResponse

```rust
pub struct SignInResponse {
    pub status: u16,
    pub headers: Vec<OriginHeader>,
    pub body: Vec<u8>,
    pub finished: bool,
    pub form: Vec<SignInForm>,
}
```

The guest's answer to one `SignInRequest`.

**Fields**

- `status`: HTTP status code, 200 to 599 and never `101`.
- `headers`: Response header fields, at most `maxSignInHeaders` and
  `maxSignInHeaderBytes`. The host keeps only `content-type`, `location`
  (a path under `SignInOffer.path`, or an absolute `https://` URL) and
  `cache-control`, and sets its own security headers: the page runs in a
  sandbox with no access to the library's origin, and sets no cookies.
- `body`: Response body, at most `maxSignInResponseBodyBytes`.
- `finished`: True when this answer ends the browser's part: the guest holds what
  `loginComplete` needs. The host then serves its own finish page in place
  of `headers` and `body`, so a person who came from a Bookclerk app finds
  the way back to it. A guest still sends its "you can close this tab"
  page, for hosts that do not know this field.
- `form`: A form for the host to show in place of `headers` and `body`: empty, or
  one entry. Password managers refuse to fill a sandboxed page,
  so a guest that asks for a store's user name and password itself
  describes the form here and the library writes the page, outside the
  sandbox. A guest still sends the form as a page in `body`, for hosts
  that do not know this field. An answer whose form breaks a rule below is
  refused with `502`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInForm

```rust
pub struct SignInForm {
    pub action: String,
    pub note: Option<String>,
    pub error: Option<String>,
    pub fields: Vec<SignInField>,
    pub submit_label: String,
    pub other_label: Option<String>,
}
```

A sign-in form the host writes for the guest (`SignInResponse.form`).
Every text is plain text of at most `maxSignInFormTextBytes`, never HTML.

**Fields**

- `action`: Where the form posts, as `application/x-www-form-urlencoded`: a path
  under `SignInOffer.path`.
- `note`: What the form asks for, shown above the fields.
  `None` when absent (wire zero value).
- `error`: What went wrong, shown first and announced to screen readers: the
  store's own error, for example.
  `None` when absent (wire zero value).
- `fields`: The fields in order, 1 to `maxSignInFormFields`, each with its own name.
- `submit_label`: Label of the button that sends the form.
- `other_label`: Label of a second button that sends the form without checking that its
  fields are filled in, to sign in another way. It adds `other=1`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInField

```rust
pub struct SignInField {
    pub name: String,
    pub label: String,
    pub kind: SignInFieldKind,
    pub value: Option<String>,
    pub options: Vec<SignInFieldOption>,
}
```

One field of a `SignInForm`.

**Fields**

- `name`: Form field name: ASCII letters, digits and `_`, and not `other`.
- `label`: Visible label.
- `kind`: What the field holds.
- `value`: What the field starts with, or the chosen option's `value`. Must be
  empty for `password`.
  `None` when absent (wire zero value).
- `options`: The choices of a `choice` field, 1 to `maxSignInFieldOptions`; empty for
  every other kind.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SignInFieldOption

```rust
pub struct SignInFieldOption {
    pub value: String,
    pub label: String,
}
```

One choice of a `SignInField`.

**Fields**

- `value`: The value the form sends.
- `label`: What the person reads.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LoginResult

```rust
pub struct LoginResult {
    pub account: SourceAccount,
    pub credentials: Option<Vec<u8>>,
}
```

Result of `ContentSource.login` / `loginComplete`: account metadata plus
opaque credentials for the host to seal into `encrypted_secrets`
(`provider = plugin id`). Guests never write secrets into the library DB.

**Fields**

- `account`: Account row fields for the host to upsert.
- `credentials`: Opaque credential blob the host seals; empty when login only refreshed
  metadata. Guests choose the encoding (typically JSON bytes).
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LoginStartResult

```rust
pub struct LoginStartResult {
    pub session_id: String,
    pub url: String,
}
```

Result of `ContentSource.loginStart` (interactive OAuth). The person
opens `url`; the host forwards each request under `LoginParams.signIn.path`
to `loginRequest` with `sessionId`, and `loginComplete` later uses it too.

**Fields**

- `session_id`: Opaque session id for `loginRequest` and `loginComplete`.
- `url`: Browser URL the person should open: a path under
  `LoginParams.signIn.path` (the host serves it on the library's origin),
  or an absolute `https://` URL of the provider's own page.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LoginCompleteParams

```rust
pub struct LoginCompleteParams {
    pub session_id: String,
}
```

Params of `ContentSource.loginComplete`.

**Fields**

- `session_id`: Session id previously returned by `loginStart`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AccountCredential

```rust
pub struct AccountCredential {
    pub account_id: String,
    pub credentials: Vec<u8>,
    pub refresh_kept_elsewhere: bool,
}
```

Host-sealed credentials for one account, delivered on `scan`.

**Fields**

- `account_id`: Account id the blob belongs to.
- `credentials`: Opaque credential bytes exactly as the guest returned them at login.
- `refresh_kept_elsewhere`: True when another install keeps this account's sign-in (a branch keeps a
  `credentials = "single_keeper"` account for this library): use the
  access token as it is and never refresh it at the store. When it has
  expired, fail with `unauthorized` and `details.reason =
  "refresh_kept_elsewhere"`; the host then asks the keeper to refresh.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScanParams

```rust
pub struct ScanParams {
    pub plugin_data_dir: String,
    pub account_id: String,
    pub page_size: u32,
    pub import_episodes: bool,
    pub import_plus_titles: bool,
    pub credential: AccountCredential,
    pub cursor: String,
    pub sync_token: String,
}
```

Params of `ContentSource.scan`: one page of one account's scan pass. The
host injects that account's sealed credentials so the plugin does not need a
private credential store under `pluginDataDir`, and drives the pass page by
page: the first call of a pass sends an empty `cursor`, every later call
echoes the previous page's `nextCursor`.

**Fields**

- `plugin_data_dir`: Scoped plugin data directory.
- `account_id`: Account this pass scans; always one of the plugin's connected accounts.
- `page_size`: Storefront page size; the host always sends an explicit value.
- `import_episodes`: When true, import podcast/episode-style rows.
- `import_plus_titles`: When true, import Plus/catalog entitlement titles.
- `credential`: Host-loaded credential blob for `accountId`.
- `cursor`: Opaque position the guest returned as `ScanPage.nextCursor`; empty on the
  first page of a pass. At most `maxScanCursorBytes`.
- `sync_token`: Opaque token the guest returned as `ScanPage.syncToken` at the end of the
  account's last pass; empty asks for a full pass. At most
  `maxScanCursorBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MediaSupport

```rust
pub struct MediaSupport {
    pub work_kinds: Vec<WorkKind>,
    pub lists: Vec<MediaKind>,
    pub fetches: Vec<MediaKind>,
}
```

Media a plugin works with, declared in `describe()` and in the manifest's
`\[media\]` table. Required for plugins that export the storefront or
metadata entrypoint: the host refuses to spawn one whose `workKinds` or
`lists` is empty, holds `unspecified`, or is wider than its manifest, and
refuses any record whose kinds fall outside the declaration.

**Fields**

- `work_kinds`: Work kinds the plugin reports.
- `lists`: Edition carriers the plugin reports in scans, catalog search and
  metadata records.
- `fetches`: Edition carriers `ContentSource.fetchTitle` can deliver; a subset of
  `lists`. Empty for metadata providers and for stores that only list.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Identifier

```rust
pub struct Identifier {
    pub scheme: IdentifierScheme,
    pub value: String,
    pub marketplace: Option<String>,
}
```

One external identifier a storefront or metadata provider reports.

**Fields**

- `scheme`: Scheme the value belongs to; it decides the identifier's level.
- `value`: The identifier as the source printed it; the host trims and normalises.
- `marketplace`: Marketplace the id is scoped to (ASIN); absent for global schemes.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Credit

```rust
pub struct Credit {
    pub name: String,
    pub role: CreditRole,
    pub level: CreditLevel,
    pub store_contributor_id: Option<String>,
}
```

One credited contributor. Credits are listed in billing order.

**Fields**

- `name`: Contributor display name as the source prints it, one person or body.
- `role`: What the contributor did.
- `level`: Level the credit attaches to.
- `store_contributor_id`: The store's own id for this contributor (an Audible author ASIN) when
  it has one. Two credits with one store id are one person to the host;
  a name alone never joins two people (docs/adr/entity-identity.md).
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### GenreLabelPiece

```rust
pub struct GenreLabelPiece {
    pub name: String,
    pub source_id: Option<String>,
}
```

One piece of a genre label path, as the source names it.

**Fields**

- `name`: The piece's display text as the source prints it ("Epic", "Fantasy",
  "FIC009000"). Never translated or mapped by the plugin.
- `source_id`: The source's own id for this node when it has one (an Audible category
  id, a Thema or BISAC code an ONIX feed carried).
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### GenreLabel

```rust
pub struct GenreLabel {
    pub path: Vec<GenreLabelPiece>,
}
```

One genre label as the source gives it. A store with a category tree sends
the whole ladder, broadest first ("Science Fiction & Fantasy" > "Fantasy" >
"Epic"); a flat tag is a one-piece path. Plugins split combined strings
into labels but never map them: the host matches every label to the
library's genre vocabulary (docs/adr/genre-vocabulary.md).

**Fields**

- `path`: The path's pieces, broadest first; never empty.

#### GenreLabel::flat

```rust
pub fn flat(name: impl Into<String>) -> Self
```

Builds a one-piece label from a flat tag.

##### Arguments

* `name` - The tag as the source prints it.

##### Returns

A label whose path is the single piece `name`, with no source id.

#### GenreLabel::ladder

```rust
pub fn ladder<I, S>(names: I) -> Self
where
    I: IntoIterator<Item = S>,
    S: Into<String>,
```

Builds a label from a category ladder, broadest first.

##### Arguments

* `names` - The ladder's piece names, broadest first.

##### Returns

A label with one piece per name and no source ids.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SeriesEntry

```rust
pub struct SeriesEntry {
    pub name: String,
    pub position: Option<String>,
    pub store_series_id: Option<String>,
}
```

A work's place in one series.

**Fields**

- `name`: Series name as the source prints it.
- `position`: Position label as the source prints it (`1`, `2.5`, `1-3`).
  `None` when absent (wire zero value).
- `store_series_id`: The store's own id for the series (an Audible series ASIN) when known.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScanBook

```rust
pub struct ScanBook {
    pub account_id: String,
    pub product_id: String,
    pub title: String,
    pub marketplace: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub subtitle: Option<String>,
    pub work_kind: WorkKind,
    pub expression_kind: ExpressionKind,
    pub media_kind: MediaKind,
    pub identifiers: Vec<Identifier>,
    pub credits: Vec<Credit>,
    pub series_entries: Vec<SeriesEntry>,
    pub parent_product_id: Option<String>,
    pub language: Option<String>,
    pub abridgement: Abridgement,
    pub published_at: Option<String>,
    pub purchased_at: Option<String>,
    pub genres: Vec<GenreLabel>,
    pub explicitness: Explicitness,
    pub description: Option<String>,
    pub entitlement: ScanEntitlement,
    pub access: HoldingAccess,
    pub cover_url: Option<String>,
}
```

One library title returned by `ContentSource.scan`. The host forces `source`
to the plugin id and, until the library stores works, expressions and
editions, maps the record onto one flat library row.

**Fields**

- `account_id`: Account that owns this library entry.
- `product_id`: Storefront product / SKU id.
- `title`: Primary title string.
- `marketplace`: Marketplace / region when known.
  `None` when absent (wire zero value).
- `publisher`: Publisher name when known.
  `None` when absent (wire zero value).
- `length_minutes`: Runtime in whole minutes when known.
  `None` when absent (wire zero value).
- `subtitle`: Subtitle when distinct from `title`.
  `None` when absent (wire zero value).
- `work_kind`: Kind of work the title is.
- `expression_kind`: How the work is realised in this edition.
- `media_kind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `series_entries`: Series the work belongs to.
- `parent_product_id`: Product id of the parent podcast show, for a podcast episode.
  `None` when absent (wire zero value).
- `language`: Content language code when known.
  `None` when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the storefront says so.
- `published_at`: Publication date as RFC 3339 when known.
  `None` when absent (wire zero value).
- `purchased_at`: When the account bought or added the title, as RFC 3339, when known.
  `None` when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `explicitness`: Whether the storefront marks the edition explicit (adult) content.
- `description`: The store's synopsis of the title (its publisher summary), as the store
  gives it (it may hold simple HTML), when known. The host keeps it on the
  listing and fills the work's description with it when the work has none.
  `None` when absent (wire zero value).
- `entitlement`: On what terms the account holds the title.
- `access`: Whether the account can download or play the title now. A store that
  keeps a title listed after its terms end (a membership title that left
  the catalog) reports `ended`: the host keeps the title in the library
  and acquires it only while access is `available` or unspecified.
- `cover_url`: The store's cover image of the title, an absolute `https` URL, when
  known. The host keeps it on the listing and downloads it through a media
  downloader only when a page shows it; a client never sees the URL. Send
  an address that stays the same between scans: one that changes every
  time makes the title read as changed on every delta scan.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScanPage

```rust
pub struct ScanPage {
    pub books: Vec<ScanBook>,
    pub removed: Vec<String>,
    pub next_cursor: String,
    pub sync_token: String,
    pub complete: bool,
    pub store_pages: u32,
    pub refreshed_credentials: Option<Vec<u8>>,
}
```

One page of an account's scan pass, the result of `ContentSource.scan`.
A pass is the run of pages from an empty `cursor` to the page whose
`nextCursor` is empty; `syncToken` and `complete` are read from that last
page only. A guest that does not page answers the first call with every
title, an empty `nextCursor` and `complete = true`.

**Fields**

- `books`: Titles for the host to upsert; at most `maxScanPageBooks`.
- `removed`: Product ids the storefront reports as gone from the account since the
  pass's `syncToken` (delta passes only); at most `maxScanPageBooks`.
- `next_cursor`: Opaque position of the next page; empty ends the pass. At most
  `maxScanCursorBytes`; never equal to the cursor this page answered.
- `sync_token`: On the last page: the opaque token the host sends as
  `ScanParams.syncToken` on the account's next pass; empty means the next
  pass is a full one. At most `maxScanCursorBytes`.
- `complete`: On the last page: true when the pass listed every title the account
  holds (a full pass), false for a delta pass that listed only changes.
- `store_pages`: Storefront requests this page took.
- `refreshed_credentials`: The account's credentials as the guest holds them after refreshing them
  while producing this page (for example a renewed access token): the
  same encoding login returned, a JSON object of at most
  `maxRefreshedCredentialBytes`. The host stores them in place of the
  credentials it sent, unless the account was signed in again meanwhile,
  and sends them on the pass's later pages. Empty when nothing changed.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FetchOptions

```rust
pub struct FetchOptions {
    pub download_cover: bool,
    pub download_pdf: bool,
    pub cover_size: String,
    pub chapter_layout: String,
    pub download_clips_bookmarks: bool,
    pub retain_aax_file: bool,
    pub download_speed_limit_kbps: u32,
    pub save_metadata_json: bool,
    pub records_only: bool,
}
```

Fetch-relevant acquire knobs the host forwards so external load matches
in-process. Packaging / naming knobs stay host-side.

**Fields**

- `download_cover`: When true, download a cover image alongside audio.
- `download_pdf`: When true, hand back the title's companion PDF as a `companionPdf` file
  when the store has one.
- `cover_size`: Cover image size request (`500`, `1215`, or `native`).
- `chapter_layout`: Preferred chapter API layout when fetching (`tree` or `flat`).
- `download_clips_bookmarks`: When true, hand back the account's clips and bookmarks for the title as
  an `annotations` file when the store keeps them.
- `retain_aax_file`: Retired: hosts always send false and guests ignore it. A kept encrypted
  download plays only with its keys, which the host does not store.
- `download_speed_limit_kbps`: Fetch speed cap in KB/s (`0` = unlimited).
- `save_metadata_json`: When true, hand back the store's catalog record of the title as a
  `catalogRecord` file.
- `records_only`: When true, hand back only the records `saveMetadataJson` and
  `downloadClipsBookmarks` ask for, and download no audio, cover or PDF:
  `PlainFetch.files` then holds at most one `catalogRecord` and one
  `annotations` file, or none when the store has neither, and
  `mediaKind`, the chapters and the cuts are ignored. A reply with any
  other file is refused. Answer with an error when the store did not
  answer, so the host can tell that from a title without records. Sent
  only to a storefront that declares `CatalogCapabilities.storeRecords`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FetchTitleParams

```rust
pub struct FetchTitleParams {
    pub plugin_data_dir: String,
    pub account_id: String,
    pub title_id: String,
    pub credentials: Option<Vec<u8>>,
    pub source_config: ExtensibleConfig,
    pub fetch: FetchOptions,
    pub refresh_kept_elsewhere: bool,
    pub resume: Vec<FetchResume>,
    pub account_permissions: Vec<AccountPermissionGrant>,
}
```

Params of `ContentSource.fetchTitle`. The plugin answers with plain
(DRM-free) streams, which the host drains into its own work folder. The
host injects credentials; guests must not open `library.db` or
`master.key`.

**Fields**

- `plugin_data_dir`: Scoped plugin data directory.
- `account_id`: Account whose credentials apply.
- `title_id`: Library / storefront title id to download.
- `credentials`: Host-loaded credential blob for this account; empty when unavailable.
  `None` when absent (wire zero value).
- `source_config`: Granted `\[sources.<id>\]` table as `application/json`.
- `fetch`: Fetch-relevant acquire options.
- `refresh_kept_elsewhere`: As `AccountCredential.refreshKeptElsewhere`, for `credentials`.
- `resume`: Bytes the host already holds from an earlier attempt at this title, per
  file key. Empty on a fresh start. The guest may begin those files'
  bodies at the given offsets (`FetchedStream.startOffset`).
- `account_permissions`: The outside services this account's owner allows, among the permissions
  the plugin declares in `\[\[account_permissions\]\]`. A permission that is
  not here is not allowed: send nothing to its service, and when the
  download needs it fail with `forbidden`, `details.reason =
  "account_permission_needed"`, `details.permission` (the declared key) and
  `details.service`; the host then asks the owner.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AccountPermissionGrant

```rust
pub struct AccountPermissionGrant {
    pub permission: String,
    pub service: String,
}
```

One outside service an account's owner allows
(`FetchTitleParams.accountPermissions`).

**Fields**

- `permission`: Key of the permission, from the plugin's `\[\[account_permissions\]\]`.
- `service`: The service the owner was shown and allowed, spelled as the guest named it
  in `details.service`. The answer covers no other service.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<AccountPermission>`, `PartialEq`, `Serialize`

### FetchResume

```rust
pub struct FetchResume {
    pub key: String,
    pub offset: u64,
    pub validator: Option<String>,
}
```

How far an earlier attempt got with one file (`FetchTitleParams.resume`).

**Fields**

- `key`: The file's `FetchedStream.key` from the earlier attempt.
- `offset`: Bytes of the file the host holds, from the start of the file.
- `validator`: The earlier attempt's `FetchedStream.validator`, echoed; empty when it
  had none. A guest whose current validator differs restarts the file.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ChapterMarker

```rust
pub struct ChapterMarker {
    pub title: String,
    pub start_ms: u64,
}
```

One chapter marker of a fetched title.

**Fields**

- `title`: Chapter title.
- `start_ms`: Chapter start offset in milliseconds from the beginning of the title.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SourceAccounts

```rust
pub struct SourceAccounts {
    pub accounts: Vec<SourceAccount>,
}
```

Success payload of `ContentSource.listAccounts`.

**Fields**

- `accounts`: Accounts the guest knows about.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SearchCatalogParams

```rust
pub struct SearchCatalogParams {
    pub query: String,
    pub region: String,
    pub limit: u32,
    pub page: u32,
    pub sort: CatalogSort,
    pub field: CatalogField,
    pub language: Option<String>,
}
```

Params of `ContentSource.searchCatalog`.

**Fields**

- `query`: Free-text search query.
- `region`: Storefront region / marketplace code; empty means the guest default.
- `limit`: Maximum hits to return; 0 means the storefront default (20 hits).
- `page`: 1-based page for storefronts that page.
- `sort`: Sort order.
- `field`: Facet restriction.
- `language`: Preferred content language (soft-prioritize; e.g. `en`).
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ExpandCandidatesParams

```rust
pub struct ExpandCandidatesParams {
    pub source: String,
    pub product_id: String,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_asin: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub region: String,
    pub limit: u32,
}
```

Params of `ContentSource.expandCandidates`. Seed fields identify a known
title; the guest returns related catalog hits.

**Fields**

- `source`: Source plugin id hint when expanding across storefronts.
- `product_id`: Seed storefront product id.
- `title`: Seed title text.
- `authors`: Seed authors string.
  `None` when absent (wire zero value).
- `narrators`: Seed narrators string.
  `None` when absent (wire zero value).
- `series`: Seed series name.
  `None` when absent (wire zero value).
- `series_asin`: Seed series ASIN when known.
  `None` when absent (wire zero value).
- `asin`: Seed Amazon ASIN.
  `None` when absent (wire zero value).
- `isbn`: Seed ISBN.
  `None` when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `limit`: Maximum candidates to return; the host always sends an explicit value.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PurchaseHintParams

```rust
pub struct PurchaseHintParams {
    pub product_id: Option<String>,
    pub title: Option<String>,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub region: String,
    pub with_price: bool,
    pub lookup: PriceLookup,
}
```

Params of `ContentSource.purchaseHint`. At least one identity field
(`productId` / `asin` / `isbn` / title+authors) should be set; guests may
return `invalid_params` when none are usable.

**Fields**

- `product_id`: Storefront product id when known.
  `None` when absent (wire zero value).
- `title`: Title text for fuzzy lookup.
  `None` when absent (wire zero value).
- `authors`: Authors string for fuzzy lookup.
  `None` when absent (wire zero value).
- `asin`: Amazon ASIN when known.
  `None` when absent (wire zero value).
- `isbn`: ISBN when known.
  `None` when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `with_price`: When true, guests should include live price fields when available.
- `lookup`: How the host asks the store to find the title. `unspecified` (an older
  host) leaves the guest free to use any field, as before.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListDealsParams

```rust
pub struct ListDealsParams {
    pub limit: Option<u32>,
}
```

Params of `ContentSource.listDeals`.

**Fields**

- `limit`: Maximum number of deals to return; guest default when 0.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CatalogDetailParams

```rust
pub struct CatalogDetailParams {
    pub product_id: String,
    pub isbn: Option<String>,
}
```

Params of `ContentSource.catalogDetail`.

**Fields**

- `product_id`: Store product id (Libro ISBN or ISBN-slug).
- `isbn`: ISBN when it differs from `productId`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RevokeAccountParams

```rust
pub struct RevokeAccountParams {
    pub account_id: String,
    pub credentials: Option<Vec<u8>>,
}
```

Params of `ContentSource.revokeAccount`. The host sends the credentials it
is about to delete so the guest can sign the device out at the store.

**Fields**

- `account_id`: Account being revoked.
- `credentials`: Decrypted credential blob for this account, exactly as login returned
  it; never log it. Empty when none is stored.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CatalogHit

```rust
pub struct CatalogHit {
    pub product_id: String,
    pub title: String,
    pub url: Option<String>,
    pub cover_url: Option<String>,
    pub origin: String,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<i64>,
    pub published_at: Option<String>,
    pub genres: Vec<GenreLabel>,
    pub language: Option<String>,
    pub price_cents: Option<i64>,
    pub currency: Option<String>,
    pub price_label: Option<String>,
    pub rating_overall: Option<f64>,
    pub rating_count: Option<i64>,
    pub abridgement: Abridgement,
    pub work_kind: WorkKind,
    pub expression_kind: ExpressionKind,
    pub media_kind: MediaKind,
    pub identifiers: Vec<Identifier>,
    pub credits: Vec<Credit>,
    pub series_entries: Vec<SeriesEntry>,
    pub parent_product_id: Option<String>,
    pub rank_hint: Option<u32>,
    pub explicitness: Explicitness,
    pub sample_url: Option<String>,
    pub regular_price_cents: Option<i64>,
    pub regular_price_label: Option<String>,
    pub sale_ends_at: Option<String>,
    pub credit_price: Option<i64>,
    pub credit_sale: Option<CreditSale>,
    pub member_price_cents: Option<i64>,
    pub member_price_label: Option<String>,
}
```

One catalog / candidate hit returned by `searchCatalog`,
`expandCandidates`, `listDeals`, and `catalogDetail`.

**Fields**

- `product_id`: Storefront product / SKU id.
- `title`: Primary title.
- `url`: Storefront product page URL.
  `None` when absent (wire zero value).
- `cover_url`: Cover image URL.
  `None` when absent (wire zero value).
- `origin`: Hit origin label (plugin id or storefront name).
- `subtitle`: Subtitle when distinct from `title`.
  `None` when absent (wire zero value).
- `description`: Long description / blurb when fetched.
  `None` when absent (wire zero value).
- `publisher`: Publisher name when known.
  `None` when absent (wire zero value).
- `length_minutes`: Runtime in whole minutes.
  `None` when absent (wire zero value).
- `published_at`: Publication date string as provided by the storefront.
  `None` when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `language`: Content language code when known.
  `None` when absent (wire zero value).
- `price_cents`: What someone without an account at the store pays now, in minor units of
  `currency`: cents for most, whole yen for `JPY`, which has none.
  `None` when absent (wire zero value).
- `currency`: ISO currency code for `priceCents`.
  `None` when absent (wire zero value).
- `price_label`: Pre-formatted price for display.
  `None` when absent (wire zero value).
- `rating_overall`: Aggregate rating when known.
  `None` when absent (wire zero value).
- `rating_count`: Number of ratings when known.
  `None` when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the storefront says so.
- `work_kind`: Kind of work the hit is.
- `expression_kind`: How the work is realised in this edition.
- `media_kind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `series_entries`: Series the work belongs to.
- `parent_product_id`: Product id of the parent podcast show, for a podcast episode.
  `None` when absent (wire zero value).
- `rank_hint`: The storefront's own rank for this hit in `searchCatalog` results:
  1-based position in the store's ordering for the requested sort across
  all pages (page 2 of 20-hit pages starts at 21), or a store-wide
  popularity rank when the store has one. 0 means unranked. Catalog search
  merges stores by it for relevance and popularity sorts and puts unranked
  hits after ranked ones. Other catalog methods leave it 0.
  `None` when absent (wire zero value).
- `explicitness`: Whether the storefront marks the edition explicit (adult) content.
- `sample_url`: Absolute `https://` URL of a short audio sample of this edition that
  the storefront offers publicly (a few minutes, in any format the media
  worker decodes). The host never hands it to a client: a book's details
  play it through a same-origin path, fetched by a `mediaDownload` plugin with
  `media = audio` and re-encoded in the media worker. Empty when the store
  has none.
  `None` when absent (wire zero value).
- `regular_price_cents`: What `priceCents` is reduced from while a sale open to everyone runs, in
  minor units. Absent when the price is the store's usual one. A member
  price is not a sale.
  `None` when absent (wire zero value).
- `regular_price_label`: Pre-formatted regular price.
  `None` when absent (wire zero value).
- `sale_ends_at`: When the sale ends, as an RFC 3339 time, when the store says.
  `None` when absent (wire zero value).
- `credit_price`: Whole credits the store takes for the edition. Set it only from what
  the store reports, never as an assumed 1.
  `None` when absent (wire zero value).
- `credit_sale`: Whether the store sells the edition for credits. A `creditPrice` counts
  as `accepted`.
  `None` when absent (wire zero value).
- `member_price_cents`: Member or cart price in minor units, when the store tells it apart from
  `priceCents`.
  `None` when absent (wire zero value).
- `member_price_label`: Pre-formatted member price.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### CatalogHits

```rust
pub struct CatalogHits {
    pub hits: Vec<CatalogHit>,
}
```

Success payload of the catalog list methods.

**Fields**

- `hits`: Hits in storefront order.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### CatalogDetail

```rust
pub struct CatalogDetail {
    pub found: bool,
    pub hit: CatalogHit,
}
```

Success payload of `ContentSource.catalogDetail`.

**Fields**

- `found`: False when the product is unknown to the storefront (`hit` is empty).
- `hit`: Full catalog record when `found`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ListSeriesParams

```rust
pub struct ListSeriesParams {
    pub store_series_id: String,
    pub name: Option<String>,
    pub region: String,
    pub page: u32,
    pub limit: u32,
}
```

Params of `ContentSource.listSeries`.

**Fields**

- `store_series_id`: The store's own id for the series, as its `SeriesEntry.storeSeriesId`
  gave it; never empty.
- `name`: The series name the host knows it by; a hint only.
  `None` when absent (wire zero value).
- `region`: Storefront region / marketplace code.
- `page`: 1-based page; 0 means the first.
- `limit`: Maximum books per page; 0 means the storefront default.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListContributorParams

```rust
pub struct ListContributorParams {
    pub store_contributor_id: String,
    pub name: Option<String>,
    pub role: CreditRole,
    pub region: String,
    pub page: u32,
    pub limit: u32,
}
```

Params of `ContentSource.listContributor`.

**Fields**

- `store_contributor_id`: The store's own id for the contributor, as its
  `Credit.storeContributorId` gave it; never empty.
- `name`: The name the host knows the contributor by; a hint only.
  `None` when absent (wire zero value).
- `role`: The role the host is filling (an author's or a narrator's books); a hint
  for stores that list them apart.
- `region`: Storefront region / marketplace code.
- `page`: 1-based page; 0 means the first.
- `limit`: Maximum books per page; 0 means the storefront default.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EntityProfile

```rust
pub struct EntityProfile {
    pub name: Option<String>,
    pub description: Option<String>,
    pub image_url: Option<String>,
    pub url: Option<String>,
}
```

What a store says about a series or contributor itself.

**Fields**

- `name`: The name as the store prints it.
  `None` when absent (wire zero value).
- `description`: The store's description of a series, or biography of a person.
  `None` when absent (wire zero value).
- `image_url`: Absolute `https://` URL of the series' artwork or the person's photo.
  `None` when absent (wire zero value).
- `url`: The store's page for the series or person.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EntityListing

```rust
pub struct EntityListing {
    pub found: bool,
    pub profile: EntityProfile,
    pub hits: Vec<CatalogHit>,
    pub next_page: Option<u32>,
    pub total: Option<u32>,
}
```

Success payload of `listSeries` and `listContributor`.

**Fields**

- `found`: False when the store does not know the id (`hits` is empty).
- `profile`: The store's text for the series or person.
- `hits`: One page of the entity's books, in the store's order (series order for a
  series). Each hit carries its credits and series entries, so the host
  places it in the series or under the person.
- `next_page`: The next page to ask for; 0 when this is the last.
  `None` when absent (wire zero value).
- `total`: How many books the store lists for the entity, when it says.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### FeedAttribution

```rust
pub struct FeedAttribution {
    pub label: String,
    pub url: Option<String>,
}
```

Who publishes a feed's list, as its shelf credits it.

**Fields**

- `label`: The credit line shown under the shelf heading ("Data from ...") as its
  subtitle.
- `url`: Absolute `https://` URL of the list's own page: a host name (no IP
  address, so the last label is not a number), an optional port up to
  65535, no user info. The host stores it with the feed; Discover does
  not link it yet.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FeedDescriptor

```rust
pub struct FeedDescriptor {
    pub feed_id: String,
    pub title: String,
    pub subtitle: Option<String>,
    pub kind: FeedKind,
    pub regions: Vec<String>,
    pub languages: Vec<String>,
    pub refresh_every_hours: Option<u32>,
    pub attribution: FeedAttribution,
    pub media_kinds: Vec<MediaKind>,
}
```

One feed a storefront offers.

**Fields**

- `feed_id`: The store's stable id for the feed, unique within the plugin (for
  example `hardcover-fiction`); the host keys the shelf by it. Never empty.
- `title`: Shelf heading, as readers know the list.
- `subtitle`: One-line description of the list. The host stores it; a feed shelf's
  subtitle is the attribution label for now.
  `None` when absent (wire zero value).
- `kind`: What kind of list it is.
- `regions`: Region / marketplace codes the feed is published for (`us`, `de`, ...);
  empty when it is not regional.
- `languages`: Content language codes the list's books are mostly in; empty when mixed
  or unknown.
- `refresh_every_hours`: How often the list changes, in hours: the host reuses its last answer
  for this long before reading the list again. The host honours 24 to
  720 hours: shorter is read as 24 (never more often than daily), longer
  as 720 (30 days). Absent or 0 means 24.
  `None` when absent (wire zero value).
- `attribution`: The credit the shelf shows.
- `media_kinds`: Carriers the list's entries are (print, ebook, audio). The host places
  print and ebook entries, and every entry of a catalog-only storefront,
  under their works by ISBN and shows the audio editions found there.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FeedList

```rust
pub struct FeedList {
    pub feeds: Vec<FeedDescriptor>,
}
```

Success payload of `listFeeds`.

**Fields**

- `feeds`: Feeds in the order the store suggests showing them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ReadFeedParams

```rust
pub struct ReadFeedParams {
    pub feed_id: String,
    pub region: String,
    pub cursor: String,
    pub limit: u32,
}
```

Params of `ContentSource.readFeed`.

**Fields**

- `feed_id`: A `FeedDescriptor.feedId` from `listFeeds`; never empty.
- `region`: Region / marketplace code to answer for; empty for the feed's default.
- `cursor`: Opaque cursor from the previous page's `nextCursor`; empty for the first.
- `limit`: Maximum entries per page; 0 means the store default.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FeedEntry

```rust
pub struct FeedEntry {
    pub rank: u32,
    pub previous_rank: Option<u32>,
    pub weeks_on_list: Option<u32>,
    pub hit: CatalogHit,
}
```

One book on a feed.

**Fields**

- `rank`: 1-based position on the list as published. Entries with the same rank
  are tied.
- `previous_rank`: The book's rank on the previous edition of the list; 0 when it is new
  or the list does not say.
  `None` when absent (wire zero value).
- `weeks_on_list`: Weeks (or editions) the book has been on the list; 0 when unknown.
  `None` when absent (wire zero value).
- `hit`: The book as the list describes it. The shelf places it by its store
  edition (this storefront and `productId`). An audio entry is recorded
  as a catalog listing like any search hit, so the catalog resolver
  joins it to a work by its identifiers (ISBN, ASIN, Open Library ids)
  or, with none that match, by a unique title and author match. Matching
  print or ebook entries to audio editions goes by identifiers only and
  is not done yet.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### FeedPage

```rust
pub struct FeedPage {
    pub list_date: Option<String>,
    pub entries: Vec<FeedEntry>,
    pub next_cursor: Option<String>,
}
```

Success payload of `readFeed`.

**Fields**

- `list_date`: Publication date of this edition of the list (`YYYY-MM-DD`); empty when
  the list is not dated.
  `None` when absent (wire zero value).
- `entries`: Entries in list order.
- `next_cursor`: Cursor for the next page; empty when this is the last.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### PurchaseHint

```rust
pub struct PurchaseHint {
    pub product_id: String,
    pub title: Option<String>,
    pub url: Option<String>,
    pub price_cents: Option<i64>,
    pub currency: Option<String>,
    pub price_label: Option<String>,
    pub list_price_cents: Option<i64>,
    pub list_price_label: Option<String>,
    pub member_price_cents: Option<i64>,
    pub member_price_label: Option<String>,
    pub regular_price_cents: Option<i64>,
    pub regular_price_label: Option<String>,
    pub sale_ends_at: Option<String>,
    pub credit_price: Option<i64>,
    pub credit_sale: Option<CreditSale>,
}
```

Purchase hint for SPA / CLI purchase deep-links.

**Fields**

- `product_id`: Storefront product id.
- `title`: Title when resolved.
  `None` when absent (wire zero value).
- `url`: Purchase or product-page URL.
  `None` when absent (wire zero value).
- `price_cents`: Current price in minor units of `currency`: cents for most, whole yen
  for `JPY`, which has none.
  `None` when absent (wire zero value).
- `currency`: ISO currency code for price fields.
  `None` when absent (wire zero value).
- `price_label`: Pre-formatted current price.
  `None` when absent (wire zero value).
- `list_price_cents`: What someone without an account at the store pays, in minor units: the
  sale price while a sale open to everyone runs.
  `None` when absent (wire zero value).
- `list_price_label`: Pre-formatted list price.
  `None` when absent (wire zero value).
- `member_price_cents`: Member / Plus price in minor units.
  `None` when absent (wire zero value).
- `member_price_label`: Pre-formatted member price.
  `None` when absent (wire zero value).
- `regular_price_cents`: What `listPriceCents` is reduced from while a sale open to everyone runs, in
  minor units. Absent when the price is the store's usual one. A member
  price is not a sale.
  `None` when absent (wire zero value).
- `regular_price_label`: Pre-formatted regular price.
  `None` when absent (wire zero value).
- `sale_ends_at`: When the sale ends, as an RFC 3339 time, when the store says.
  `None` when absent (wire zero value).
- `credit_price`: Whole credits the store takes for the edition. Set it only from what
  the store reports, never as an assumed 1.
  `None` when absent (wire zero value).
- `credit_sale`: Whether the store sells the edition for credits. A `creditPrice` counts
  as `accepted`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PurchaseHintResult

```rust
pub struct PurchaseHintResult {
    pub found: bool,
    pub hint: PurchaseHint,
    pub records: Vec<PricedRecord>,
    pub incomplete: bool,
}
```

Success payload of `ContentSource.purchaseHint`.

**Fields**

- `found`: False when the guest could not resolve the title (`hint` is empty).
- `hint`: Purchase hint when `found`.
- `records`: Every priced listing a title search matched (`lookup = title`), each
  with its full catalog record, so the host can tell recordings apart by
  identifiers, credits and kinds rather than by title. Empty for other
  lookups and for guests that do not return records; `hint` then stays
  the answer.
- `incomplete`: True when the guest did not finish looking this title up: it ran out of
  time before starting, or the store did not answer. Not the same as
  `found = false`, which says the store does not sell the title. The host
  shows what is here and asks again later. A batch answers the titles it
  did not reach with `incomplete` alone set.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### PricedRecord

```rust
pub struct PricedRecord {
    pub record: CatalogHit,
    pub hint: PurchaseHint,
}
```

One priced listing returned by a title search.

**Fields**

- `record`: The listing's catalog record: identifiers, credits, kinds, language.
- `hint`: Its purchase link and prices, as `PurchaseHint` carries them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### PurchaseHintsParams

```rust
pub struct PurchaseHintsParams {
    pub queries: Vec<PurchaseHintParams>,
}
```

Params of `ContentSource.purchaseHints`: the titles to price together.

**Fields**

- `queries`: One query per title, each as for `purchaseHint`; at most `maxListPage`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PurchaseHintsResult

```rust
pub struct PurchaseHintsResult {
    pub results: Vec<PurchaseHintResult>,
}
```

Success payload of `ContentSource.purchaseHints`.

**Fields**

- `results`: One answer per query, in the order the queries were sent.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### QualityOffer

```rust
pub struct QualityOffer {
    pub codec: OfferedCodec,
    pub aac_profile: OfferedAacProfile,
    pub bitrate_kbps: Option<u32>,
    pub sample_rate_hz: Option<u32>,
    pub channels: Option<u32>,
}
```

The stream one account would download for a title today.

**Fields**

- `codec`: Codec of the offered stream.
- `aac_profile`: AAC profile when `codec` is `aac`; `unknown` otherwise.
- `bitrate_kbps`: Average bitrate in kbit/s; zero when unknown.
  `None` when absent (wire zero value).
- `sample_rate_hz`: Sample rate in Hz; zero when unknown.
  `None` when absent (wire zero value).
- `channels`: Channel count; zero when unknown.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QualityOffersParams

```rust
pub struct QualityOffersParams {
    pub account_id: String,
    pub credentials: Option<Vec<u8>>,
    pub source_config: ExtensibleConfig,
    pub title_ids: Vec<String>,
    pub fetch: FetchOptions,
    pub refresh_kept_elsewhere: bool,
}
```

Params of `ContentSource.qualityOffers`: the titles one account holds.

**Fields**

- `account_id`: Account whose download would be made.
- `credentials`: Decrypted credential blob for this account; never log it. Empty when
  none is stored.
  `None` when absent (wire zero value).
- `source_config`: The instance's settings as `application/json` (bitrate tier and the
  like, which change what a download gets).
- `title_ids`: Store product ids, as the account's scan listed them; at most
  `maxListPage`.
- `fetch`: The fetch options a download would carry, so the answer names what that
  download would get.
- `refresh_kept_elsewhere`: As `AccountCredential.refreshKeptElsewhere`, for `credentials`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### TitleQualityOffer

```rust
pub struct TitleQualityOffer {
    pub found: bool,
    pub offer: QualityOffer,
}
```

One title's answer in `QualityOffersResult`.

**Fields**

- `found`: False when the store could not say for this title (`offer` is empty).
- `offer`: What a download would get, when `found`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QualityOffersResult

```rust
pub struct QualityOffersResult {
    pub offers: Vec<TitleQualityOffer>,
    pub refreshed_credentials: Option<Vec<u8>>,
}
```

Success payload of `ContentSource.qualityOffers`.

**Fields**

- `offers`: One answer per title id, in the order they were sent. A short list
  leaves the rest unanswered.
- `refreshed_credentials`: The account's credentials as the guest holds them after refreshing them
  during the call, as in `ScanPage.refreshedCredentials`. Empty when
  nothing changed.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScanLibraryParams

```rust
pub struct ScanLibraryParams {
    pub force: bool,
}
```

Params of `RemoteLibrary.scanLibrary` (remote library sync).

**Fields**

- `force`: When true, force a full rescan even if the guest would otherwise
  incremental-sync.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AuthenticateUserParams

```rust
pub struct AuthenticateUserParams {
    pub username: String,
    pub password: String,
}
```

Params of `Oidc.authenticateUser`.

**Fields**

- `username`: Integration username / login id.
- `password`: Integration password; never logged by the host.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ExternalUser

```rust
pub struct ExternalUser {
    pub provider: String,
    pub external_user_id: String,
    pub display_name: Option<String>,
    pub access_token: Option<String>,
}
```

One external user observed by an integration. The host may mint claim
tickets without exposing portal details to the guest.

**Fields**

- `provider`: Integration provider id (often the plugin id).
- `external_user_id`: Provider-scoped user id.
- `display_name`: Display name for UI.
  `None` when absent (wire zero value).
- `access_token`: Ephemeral remote token (e.g. ABS JWT). Guest-to-host only; never
  persisted.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventPollResult

```rust
pub struct EventPollResult {
    pub users: Vec<ExternalUser>,
}
```

Success payload of `RemoteLibrary.pollEvents`: signals for the host to kick
off workflows.

**Fields**

- `users`: Newly observed external users since the last poll.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListeningProgress

```rust
pub struct ListeningProgress {
    pub external_user_id: String,
    pub external_item_id: String,
    pub identity_id: Option<i64>,
    pub title: Option<String>,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub progress: Option<f64>,
    pub current_time_seconds: Option<f64>,
    pub duration_seconds: Option<f64>,
    pub is_finished: bool,
    pub last_listened_at_unix_ms: Option<u64>,
}
```

One listening-progress row. The host upserts into `listening_progress`
tagged with the plugin id; plugins never open the library DB.

**Fields**

- `external_user_id`: Provider-scoped user id.
- `external_item_id`: Provider-scoped item / library id.
- `identity_id`: Bookclerk identity row id when already linked.
  `None` when absent (wire zero value).
- `title`: Title text when known.
  `None` when absent (wire zero value).
- `authors`: Authors string when known.
  `None` when absent (wire zero value).
- `asin`: Amazon ASIN when known.
  `None` when absent (wire zero value).
- `isbn`: ISBN when known.
  `None` when absent (wire zero value).
- `progress`: Fractional progress in `0.0..=1.0` when the provider reports it.
  `None` when absent (wire zero value).
- `current_time_seconds`: Current playback position in seconds.
  `None` when absent (wire zero value).
- `duration_seconds`: Total duration in seconds when known.
  `None` when absent (wire zero value).
- `is_finished`: When true, the provider marks the item finished.
- `last_listened_at_unix_ms`: Last listen timestamp as unix milliseconds (UTC).
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### SyncListeningResult

```rust
pub struct SyncListeningResult {
    pub items: Vec<ListeningProgress>,
}
```

Success payload of `RemoteLibrary.syncListening`.

**Fields**

- `items`: Progress snapshots to upsert.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### PluginEvent

```rust
pub struct PluginEvent {
    pub event_type: String,
    pub schema_version: u32,
    pub deduplication_key: String,
    pub payload: Vec<u8>,
    pub occurred_at_unix_ms: u64,
    pub correlation_id: String,
    pub causation_id: String,
}
```

Guest-published domain event (`EventPublisher.publish`). The host stamps
`eventId`, `source` (the plugin id), and `accountId` from the invocation;
guests cannot forge either.

**Fields**

- `event_type`: Snake_case event type; must be listed in `\[\[events.producers\]\]`.
- `schema_version`: Schema version of `payload`, owned by the event type.
- `deduplication_key`: Producer idempotency key, unique per (account, source, eventType) in the
  outbox; a repeat returns `PublishOk.duplicate = true` with the earlier id.
  Empty publishes unconditionally.
- `payload`: Encoded event payload; at most `maxEventPayloadBytes`.
- `occurred_at_unix_ms`: When the producer observed the fact; zero means "now" on the host clock.
- `correlation_id`: Trace correlation id; empty inherits `Invocation.correlationId`.
- `causation_id`: Id of the event or command that caused this one; empty inherits
  `Invocation.causationId`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PublishOk

```rust
pub struct PublishOk {
    pub event_id: String,
    pub duplicate: bool,
}
```

Success payload of `EventPublisher.publish`.

**Fields**

- `event_id`: Outbox event id (new or the earlier row when `duplicate`).
- `duplicate`: True when `deduplicationKey` matched an existing outbox row.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Invocation

```rust
pub struct Invocation {
    pub id: String,
    pub account_id: String,
    pub deadline_unix_ms: u64,
    pub correlation_id: String,
    pub causation_id: String,
    pub purpose: InvocationPurpose,
}
```

Identity of one `PluginWorker.open` invocation. The host issues ids; guests
echo `correlationId` / `causationId` onto published events.

**Fields**

- `id`: Unique host-issued invocation id.
- `account_id`: Account scope; empty for operator / host-wide invocations.
- `deadline_unix_ms`: UTC Unix milliseconds; zero when the invocation has no deadline. The host
  fence is authoritative.
- `correlation_id`: Trace correlation id; empty when none.
- `causation_id`: Id of the event or command that caused this invocation; empty when none.
- `purpose`: What the host opens the entrypoints for. `provision` opens an instance
  that may not be configured yet: `CONFIG` and `SECRETS` hold what is
  stored so far, required settings may be missing, and the host calls
  only `Entrypoints.provisioning`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueMessage

```rust
pub struct QueueMessage {
    pub id: String,
    pub timestamp_unix_ms: u64,
    pub body: Vec<u8>,
    pub content_type: String,
    pub attempts: u32,
    pub source: String,
}
```

One message on a Workers-style queue, delivered by `QueueConsumer.queue`.

**Fields**

- `id`: Outbox row id; stable across redeliveries.
- `timestamp_unix_ms`: When the producer sent the message (UTC Unix milliseconds).
- `body`: Encoded body; at most `maxEventPayloadBytes`.
- `content_type`: Body encoding: `json`, `text`, or `bytes`.
- `attempts`: Delivery counter, starting at 1.
- `source`: Producer plugin id; empty when the host sent it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueBatch

```rust
pub struct QueueBatch {
    pub queue: String,
    pub messages: Vec<QueueMessage>,
}
```

One `QueueConsumer.queue` delivery: messages from one queue in send order.

**Fields**

- `queue`: Queue the messages were sent to.
- `messages`: Messages in delivery order; the reply carries one `QueueResult` per entry.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueRetry

```rust
pub struct QueueRetry {
    pub delay_seconds: u32,
    pub reason: String,
}
```

Redeliver a queue message later.

**Fields**

- `delay_seconds`: Seconds before redelivery; zero applies the consumer's `retry_delay`.
- `reason`: Short human reason.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueBatchOk

```rust
pub struct QueueBatchOk {
    pub results: Vec<QueueResult>,
}
```

Success payload of `QueueConsumer.queue`: exactly one entry per
`QueueBatch.messages` entry, in order. A short list is a host-side error
and the missing tail is retried.

**Fields**

- `results`: Per-message outcomes in delivery order.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueSendMessage

```rust
pub struct QueueSendMessage {
    pub body: Vec<u8>,
    pub content_type: String,
    pub delay_seconds: u32,
}
```

One message to send through a `\[\[queues.producers\]\]` binding.

**Fields**

- `body`: Encoded body; at most `maxEventPayloadBytes`.
- `content_type`: Body encoding: `json` (default when empty), `text`, or `bytes`.
- `delay_seconds`: Seconds before the message may be delivered; zero means now.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### QueueSendOk

```rust
pub struct QueueSendOk {
    pub message_ids: Vec<String>,
}
```

Success payload of `QueueProducer.send` / `sendBatch`.

**Fields**

- `message_ids`: Outbox row ids in send order.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvPutOptions

```rust
pub struct KvPutOptions {
    pub expiration_unix_ms: u64,
    pub expiration_ttl_seconds: u64,
    pub metadata: String,
}
```

Expiration and metadata for `KvNamespace.put`.

**Fields**

- `expiration_unix_ms`: Absolute expiry (UTC Unix milliseconds); zero means none.
- `expiration_ttl_seconds`: Relative expiry in seconds from the write; zero means none. Ignored when
  `expirationUnixMs` is set.
- `metadata`: Opaque JSON metadata text, at most `maxKvMetadataBytes`; empty means none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvGetOk

```rust
pub struct KvGetOk {
    pub found: bool,
    pub value: Vec<u8>,
    pub metadata: String,
    pub expiration_unix_ms: u64,
}
```

Success payload of `KvNamespace.get`.

**Fields**

- `found`: True when the key exists and has not expired.
- `value`: Stored value; empty when not found.
- `metadata`: Stored metadata JSON text; empty when none.
- `expiration_unix_ms`: Absolute expiry (UTC Unix milliseconds); zero means none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvPutOk

```rust
pub struct KvPutOk {
    pub expiration_unix_ms: u64,
}
```

Success payload of `KvNamespace.put`.

**Fields**

- `expiration_unix_ms`: Effective absolute expiry (UTC Unix milliseconds); zero means none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvDeleteOk

```rust
pub struct KvDeleteOk {
    pub existed: bool,
}
```

Success payload of `KvNamespace.delete`.

**Fields**

- `existed`: True when a live value existed before the delete.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvListOptions

```rust
pub struct KvListOptions {
    pub prefix: String,
    pub cursor: String,
    pub limit: u32,
}
```

Page request for `KvNamespace.list`.

**Fields**

- `prefix`: Only keys starting with this prefix; empty means all.
- `cursor`: Opaque cursor from a previous page; empty means the first page.
- `limit`: Most keys to return; zero means the host default, at most `maxListPage`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvListKey

```rust
pub struct KvListKey {
    pub key: String,
    pub metadata: String,
    pub expiration_unix_ms: u64,
}
```

One key on a `KvNamespace.list` page.

**Fields**

- `key`: Key name.
- `metadata`: Stored metadata JSON text; empty when none.
- `expiration_unix_ms`: Absolute expiry (UTC Unix milliseconds); zero means none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### KvListOk

```rust
pub struct KvListOk {
    pub keys: Vec<KvListKey>,
    pub list_complete: bool,
    pub cursor: String,
}
```

Success payload of `KvNamespace.list`.

**Fields**

- `keys`: Keys in lexical order.
- `list_complete`: True when no further page exists.
- `cursor`: Cursor for the next page; empty when `listComplete`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ScheduledController

```rust
pub struct ScheduledController {
    pub cron: String,
    pub scheduled_time: u64,
    pub fire_id: String,
    pub attempt: u32,
    pub deadline_unix_ms: u64,
}
```

One fire of a `\[triggers\] crons` schedule (`scheduled(controller)`).

**Fields**

- `cron`: The schedule that fired, normalized to single spaces (`0 3 * * MON`).
- `scheduled_time`: Fire time, UTC unix milliseconds (always a whole minute). Retries of
  one fire keep it.
- `fire_id`: Durable id of this fire, stable across retries; dedupe on it.
- `attempt`: Failure attempt, starting at 1.
- `deadline_unix_ms`: UTC unix milliseconds. Host fence/lease is authoritative; this hint must
  not outlive the fence.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataLookupParams

```rust
pub struct MetadataLookupParams {
    pub identifiers: Vec<Identifier>,
    pub marketplace: Option<String>,
    pub limit: Option<u32>,
    pub credential: AccountCredential,
}
```

Params of `MetadataProvider.lookup`.

**Fields**

- `identifiers`: Identifiers naming the wanted edition or work; never empty. A provider
  ignores schemes it does not serve.
- `marketplace`: Marketplace to answer for (`us`, `uk`, ...) when the provider is
  regional.
  `None` when absent (wire zero value).
- `limit`: Most records to return; the provider picks a small default when absent.
  `None` when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest
  declares `\[metadata\] account = "lookup"`: the sealed credential of the
  account its `type = "account"` setting names. Empty (`accountId` "")
  for every other provider and when no account is chosen; never log it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataSearchParams

```rust
pub struct MetadataSearchParams {
    pub title: String,
    pub author: Option<String>,
    pub language: Option<String>,
    pub marketplace: Option<String>,
    pub limit: Option<u32>,
    pub credential: AccountCredential,
}
```

Params of `MetadataProvider.search`.

**Fields**

- `title`: Title to match; never empty.
- `author`: Author display name to narrow the match when known.
  `None` when absent (wire zero value).
- `language`: Preferred content language code when known.
  `None` when absent (wire zero value).
- `marketplace`: Marketplace to answer for when the provider is regional.
  `None` when absent (wire zero value).
- `limit`: Most records to return; the provider picks a small default when absent.
  `None` when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest
  declares `\[metadata\] account = "lookup"`: the sealed credential of the
  account its `type = "account"` setting names. Empty (`accountId` "")
  for every other provider and when no account is chosen; never log it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataChaptersParams

```rust
pub struct MetadataChaptersParams {
    pub identifiers: Vec<Identifier>,
    pub marketplace: Option<String>,
    pub credential: AccountCredential,
}
```

Params of `MetadataProvider.chapters`.

**Fields**

- `identifiers`: Identifiers of one edition (an ASIN for Audnexus); never empty.
- `marketplace`: Marketplace to answer for when the provider is regional.
  `None` when absent (wire zero value).
- `credential`: The account this provider looks up as, for a provider whose manifest
  declares `\[metadata\] account = "lookup"`: the sealed credential of the
  account its `type = "account"` setting names. Empty (`accountId` "")
  for every other provider and when no account is chosen; never log it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataRecord

```rust
pub struct MetadataRecord {
    pub title: String,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub cover_url: Option<String>,
    pub url: Option<String>,
    pub publisher: Option<String>,
    pub length_minutes: Option<u32>,
    pub published_at: Option<String>,
    pub genres: Vec<GenreLabel>,
    pub language: Option<String>,
    pub abridgement: Abridgement,
    pub work_kind: WorkKind,
    pub expression_kind: ExpressionKind,
    pub media_kind: MediaKind,
    pub identifiers: Vec<Identifier>,
    pub credits: Vec<Credit>,
    pub series_entries: Vec<SeriesEntry>,
    pub rating_overall: Option<f64>,
    pub rating_count: Option<u32>,
}
```

One edition as a metadata provider describes it: the same structured
fields as `CatalogHit`, without store pricing.

**Fields**

- `title`: Primary title.
- `subtitle`: Subtitle when distinct from `title`.
  `None` when absent (wire zero value).
- `description`: Long description / blurb when known.
  `None` when absent (wire zero value).
- `cover_url`: Cover image URL.
  `None` when absent (wire zero value).
- `url`: The provider's page for this record.
  `None` when absent (wire zero value).
- `publisher`: Publisher name when known.
  `None` when absent (wire zero value).
- `length_minutes`: Runtime in whole minutes when known.
  `None` when absent (wire zero value).
- `published_at`: Publication date string as the provider prints it.
  `None` when absent (wire zero value).
- `genres`: Genre labels as the source gives them, ladders whole.
- `language`: Content language code when known.
  `None` when absent (wire zero value).
- `abridgement`: Whether the edition is abridged when the provider says so.
- `work_kind`: Kind of work the record describes.
- `expression_kind`: How the work is realised in this edition.
- `media_kind`: Carrier of this edition.
- `identifiers`: External identifiers (ISBN, ASIN, OpenLibrary ids).
- `credits`: Credited contributors in billing order.
- `series_entries`: Series the work belongs to.
- `rating_overall`: Aggregate rating when the provider publishes one; a finite number
  (the host refuses an `editions` reply carrying NaN or an infinity).
  `None` when absent (wire zero value).
- `rating_count`: Number of ratings behind `ratingOverall` when known.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### MetadataRecords

```rust
pub struct MetadataRecords {
    pub records: Vec<MetadataRecord>,
}
```

Success payload of `MetadataProvider.lookup` / `search`.

**Fields**

- `records`: Records in the provider's relevance order; empty when nothing matched.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### MetadataChapter

```rust
pub struct MetadataChapter {
    pub title: String,
    pub start_ms: u64,
    pub length_ms: Option<u64>,
    pub depth: u32,
}
```

One chapter in a provider's chapter layout. Chapters are listed in
pre-order: a chapter with `depth` n + 1 is nested under the nearest
earlier chapter with `depth` n.

**Fields**

- `title`: Chapter title.
- `start_ms`: Start offset in milliseconds from the beginning of the title.
- `length_ms`: Length in milliseconds when known.
  `None` when absent (wire zero value).
- `depth`: Nesting depth; 0 for a top-level chapter.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataChapters

```rust
pub struct MetadataChapters {
    pub found: bool,
    pub chapters: Vec<MetadataChapter>,
    pub brand_intro_ms: Option<u64>,
    pub brand_outro_ms: Option<u64>,
    pub runtime_ms: Option<u64>,
    pub accurate: bool,
}
```

Success payload of `MetadataProvider.chapters`.

**Fields**

- `found`: False when the provider has no chapter layout for the edition.
- `chapters`: Chapters in pre-order; empty when not `found`.
- `brand_intro_ms`: Length of the store's spoken brand intro in milliseconds when known.
  `None` when absent (wire zero value).
- `brand_outro_ms`: Length of the store's spoken brand outro in milliseconds when known.
  `None` when absent (wire zero value).
- `runtime_ms`: Total runtime the layout was measured against, in milliseconds.
  `None` when absent (wire zero value).
- `accurate`: Whether the provider marks the offsets as exact rather than estimated.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataEditionsParams

```rust
pub struct MetadataEditionsParams {
    pub identifiers: Vec<Identifier>,
    pub media_kinds: Vec<MediaKind>,
    pub credential: AccountCredential,
}
```

Params of `MetadataProvider.editions`.

**Fields**

- `identifiers`: Identifiers to place, at most `maxMetadataEditionIds`; never empty. A
  provider answers the schemes it serves (ISBN for Open Library) and
  leaves the rest out of its reply.
- `media_kinds`: Carriers the host wants listed in `MetadataEditionGroup.editions`; empty
  means every carrier.
- `credential`: The account this provider looks up as, for a provider whose manifest
  declares `\[metadata\] account = "lookup"`: the sealed credential of the
  account its `type = "account"` setting names. Empty (`accountId` "")
  for every other provider and when no account is chosen; never log it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataEditionGroup

```rust
pub struct MetadataEditionGroup {
    pub identifier: Identifier,
    pub work_identifiers: Vec<Identifier>,
    pub editions: Vec<MetadataRecord>,
    pub other_identifiers: Vec<Identifier>,
}
```

What a provider knows about the work one asked identifier belongs to.

**Fields**

- `identifier`: The asked identifier this group answers, as the host sent it.
- `work_identifiers`: Identifiers naming the work (an Open Library or catalog work id); empty when the
  provider knows the identifier but not its work. At most
  `maxMetadataGroupIdentifiers`.
- `editions`: Editions of that work in a wanted carrier, each with its `mediaKind`
  set and its own identifiers; at most `maxMetadataGroupEditions`. The
  asked edition itself may be among them.
- `other_identifiers`: Identifiers of the work's other editions whose carrier the provider does
  not know; the host may ask storefronts about them. At most
  `maxMetadataGroupIdentifiers`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### MetadataEditions

```rust
pub struct MetadataEditions {
    pub groups: Vec<MetadataEditionGroup>,
}
```

Success payload of `MetadataProvider.editions`.

**Fields**

- `groups`: One group per asked identifier the provider could place, in any order;
  an identifier it knows nothing about has no group.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### MetadataPassagesParams

```rust
pub struct MetadataPassagesParams {
    pub identifiers: Vec<Identifier>,
    pub languages: Vec<String>,
}
```

Params of `MetadataProvider.passages`.

**Fields**

- `identifiers`: Identifiers of one work: its editions' ISBNs and store ids and the
  work's own ids (an Open Library work id); at most `maxPassageIds`, never
  empty. A provider uses the schemes it can resolve and ignores the rest.
- `languages`: Language tags the library reads (`en`, `de`), most preferred first; at
  most `maxPassageLanguages`. Empty means any language.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataPassage

```rust
pub struct MetadataPassage {
    pub kind: PassageKind,
    pub language: String,
    pub text: String,
    pub source_url: String,
    pub revision: String,
    pub licence: String,
    pub title: String,
}
```

One passage of free-licensed text about a work, with what its licence
needs to credit it.

**Fields**

- `kind`: What the passage tells; `unspecified` is refused.
- `language`: Language tag of the text; one of the asked languages when any were
  asked.
- `text`: Plain text without markup, 1 to `maxPassageBytes` bytes.
- `source_url`: `https://` address of the page the text comes from, at most
  `maxPassageFieldBytes` bytes.
- `revision`: The source's id of the page version the text was read from, 1 to
  `maxPassageFieldBytes` bytes; another value means the text changed.
- `licence`: SPDX identifier of the text's licence, such as `CC-BY-SA-4.0`.
- `title`: Title of the source page, for the credit line; at most
  `maxPassageFieldBytes` bytes.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataPassages

```rust
pub struct MetadataPassages {
    pub passages: Vec<MetadataPassage>,
}
```

Success payload of `MetadataProvider.passages`.

**Fields**

- `passages`: Passages about the work, at most `maxPassages`, best first; empty when
  the provider found none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonId

```rust
pub struct PersonId {
    pub source: String,
    pub value: String,
    pub marketplace: Option<String>,
}
```

One id a store or catalog gives a person.

**Fields**

- `source`: Key of the plugin that issued the id (`audible`), as the host records it;
  a provider uses the issuers it knows and ignores the rest.
- `value`: The id as the issuer prints it (an Audible author ASIN); never empty.
- `marketplace`: Marketplace the id is scoped to; absent for global ids.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataPersonParams

```rust
pub struct MetadataPersonParams {
    pub name: String,
    pub roles: Vec<CreditRole>,
    pub ids: Vec<PersonId>,
    pub work_identifiers: Vec<Identifier>,
    pub languages: Vec<String>,
}
```

Params of `MetadataProvider.person`.

**Fields**

- `name`: The person's name as the library shows it, 1 to `maxPersonFieldBytes`
  bytes.
- `roles`: What the person does in the library (`author`, `narrator`, or both);
  never empty.
- `ids`: Ids stores and catalogs give the person, at most `maxPersonIds`; empty
  when none is known.
- `work_identifiers`: Identifiers of works credited to the person and of their editions, at
  most `maxPersonWorkIds`. A provider may follow a work to its author or
  narrator and accept the one whose name this is.
- `languages`: Language tags the library reads, most preferred first, at most
  `maxPersonLanguages`. Empty means any language.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonBiography

```rust
pub struct PersonBiography {
    pub language: String,
    pub text: String,
    pub source_name: String,
    pub source_url: Option<String>,
    pub revision: Option<String>,
    pub licence: Option<String>,
}
```

One biography of a person, with what its credit line needs.

**Fields**

- `language`: Language tag of the text; one of the asked languages when any were
  asked.
- `text`: Plain text without markup, 1 to `maxBiographyBytes` bytes; a blank line
  separates paragraphs.
- `source_name`: Name of the source, as a reader knows it (`Wikipedia`); 1 to
  `maxPersonLabelBytes` bytes.
- `source_url`: `https://` address of the page the text comes from; absent when the
  source has no page for the person.
  `None` when absent (wire zero value).
- `revision`: The source's id of the page version the text was read from; absent when
  the source keeps none.
  `None` when absent (wire zero value).
- `licence`: SPDX identifier of the text's licence, such as `CC-BY-SA-4.0`; absent
  when the source states none.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonPicture

```rust
pub struct PersonPicture {
    pub image_url: String,
    pub source_name: String,
    pub source_url: Option<String>,
    pub credit: Option<String>,
    pub licence: Option<String>,
}
```

One picture of a person, with what its credit line needs.

**Fields**

- `image_url`: `https://` address of the image; the host downloads and re-encodes it.
- `source_name`: Name of the source, as a reader knows it (`Wikimedia Commons`); 1 to
  `maxPersonLabelBytes` bytes.
- `source_url`: `https://` address of the page that describes the image; absent when
  there is none.
  `None` when absent (wire zero value).
- `credit`: Who made the image, as plain text; absent when the source does not say.
  `None` when absent (wire zero value).
- `licence`: The image's licence as a reader knows it (`CC BY-SA 4.0`, `Public
  domain`), at most `maxPersonLabelBytes` bytes; absent when the source
  states none.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataPerson

```rust
pub struct MetadataPerson {
    pub biographies: Vec<PersonBiography>,
    pub pictures: Vec<PersonPicture>,
}
```

Success payload of `MetadataProvider.person`.

**Fields**

- `biographies`: Biographies, at most `maxPersonEntries`, best first; empty when the
  provider found none.
- `pictures`: Pictures, at most `maxPersonEntries`, best first; empty when the
  provider found none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MediaDownloadParams

```rust
pub struct MediaDownloadParams {
    pub urls: Vec<String>,
    pub max_bytes: u32,
    pub conditions: Vec<DownloadCondition>,
    pub media: RemoteMedia,
    pub range_start: u64,
    pub range_length: u32,
}
```

Params of `MediaDownloader.downloadMedia`.

**Fields**

- `urls`: Absolute `https://` URLs to fetch, at most `maxDownloadUrls`; never empty.
  The host has already checked each one against its URL policy.
- `max_bytes`: Largest body, in bytes, the host accepts for one URL; at most
  `maxImageBytes` for images and `maxAudioBytes` for audio. The sink refuses a larger body, which fails that URL
  only.
- `conditions`: Conditional request headers per URL, in the same order as `urls`, from
  the host's cached copy. Empty, or shorter than `urls`, means the
  remaining URLs are fetched unconditionally.
- `media`: What the URLs name: cover art (the default) or a storefront's audio
  sample (`CatalogHit.sampleUrl`). A fetcher sends a matching `Accept`
  header and refuses a body whose `Content-Type` names something else;
  the host checks and re-encodes either kind regardless.
- `range_start`: First byte to fetch of each body, when `rangeLength` is not zero.
- `range_length`: How many bytes to fetch of each body from `rangeStart` on; `0` (the
  default) fetches whole bodies. At most `maxBytes`. A fetcher sends a
  `Range` header and stores only a `206` for exactly these bytes, with
  `DownloadResult.completeLength`; it stores nothing when the server
  answers with the whole body. The host then does without the range.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadCondition

```rust
pub struct DownloadCondition {
    pub if_none_match: Option<String>,
    pub if_modified_since: Option<String>,
}
```

Validators the host already holds for one URL, sent as conditional request
headers so an unchanged image costs a `304` instead of its body.

**Fields**

- `if_none_match`: `If-None-Match` value: the `ETag` the host stored, verbatim; empty for
  none.
  `None` when absent (wire zero value).
- `if_modified_since`: `If-Modified-Since` value: the `Last-Modified` the host stored,
  verbatim; empty for none.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadResult

```rust
pub struct DownloadResult {
    pub url: String,
    pub stored: bool,
    pub content_type: Option<String>,
    pub error: Option<String>,
    pub not_modified: bool,
    pub etag: Option<String>,
    pub last_modified: Option<String>,
    pub cache_control: Option<String>,
    pub expires: Option<String>,
    pub date: Option<String>,
    pub age: Option<String>,
    pub status: Option<u16>,
    pub complete_length: Option<u64>,
}
```

What happened to one requested URL.

**Fields**

- `url`: The requested URL, verbatim.
- `stored`: Whether the body was put into the sink under this URL's index.
- `content_type`: `Content-Type` the server sent. Advisory: the host sniffs the bytes.
  `None` when absent (wire zero value).
- `error`: Why nothing was stored (HTTP status, size cap, timeout, refused host).
  `None` when absent (wire zero value).
- `not_modified`: The server answered `304 Not Modified` to the URL's conditions: nothing
  was put into the sink and the host's copy is still current.
- `etag`: `ETag` the server sent, verbatim. Advisory: the host parses and caps it.
  `None` when absent (wire zero value).
- `last_modified`: `Last-Modified` the server sent, verbatim.
  `None` when absent (wire zero value).
- `cache_control`: `Cache-Control` the server sent, verbatim (several lines joined with
  `, `).
  `None` when absent (wire zero value).
- `expires`: `Expires` the server sent, verbatim.
  `None` when absent (wire zero value).
- `date`: `Date` the server sent, verbatim.
  `None` when absent (wire zero value).
- `age`: `Age` the server (or a cache in front of it) sent, verbatim.
  `None` when absent (wire zero value).
- `status`: HTTP status of the final response when the server answered but nothing
  was stored because of that answer (for example `404` for an image that
  does not exist). Absent when something else stopped the download (a
  timeout, a refused host, the size cap) or a body was stored. The host
  answers its own clients `404` for a `404` or `410` here instead of a
  gateway failure.
  `None` when absent (wire zero value).
- `complete_length`: Length of the complete body in bytes, from the `Content-Range` of a
  stored range (`MediaDownloadParams.rangeLength`); absent for a whole
  body. The host refuses a range of a body of another length than the one
  it is reading.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadResults

```rust
pub struct DownloadResults {
    pub downloads: Vec<DownloadResult>,
}
```

Success payload of `MediaDownloader.downloadMedia`.

**Fields**

- `downloads`: One entry per requested URL, in request order.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileRecord

```rust
pub struct MetadataFileRecord {
    pub present: Vec<MetadataField>,
    pub title: Option<String>,
    pub subtitle: Option<String>,
    pub description: Option<String>,
    pub publisher: Option<String>,
    pub published_at: Option<String>,
    pub language: Option<String>,
    pub genres: Vec<String>,
    pub tags: Vec<String>,
    pub abridgement: Abridgement,
    pub expression_kind: ExpressionKind,
    pub identifiers: Vec<Identifier>,
    pub credits: Vec<Credit>,
    pub credit_roles: Vec<CreditRole>,
    pub series_entries: Vec<SeriesEntry>,
    pub chapters: Vec<MetadataChapter>,
    pub duration_ms: Option<u64>,
    pub explicitness: Explicitness,
}
```

What one metadata file says about the edition it sits beside. A field the
file does not state is left out of `present` and means "unknown", never
"cleared"; a field in `present` with an empty value means the file states
that it is empty. The host checks every value against the `maxMetadataFile*`
caps and refuses a record that states a field its dialect does not carry.

**Fields**

- `present`: Fields the file states, each at most once; at most the fields the
  dialect declares.
- `title`: Primary title.
  `None` when absent (wire zero value).
- `subtitle`: Subtitle when distinct from `title`.
  `None` when absent (wire zero value).
- `description`: Long description / blurb; at most `maxMetadataFileDescriptionBytes`.
  `None` when absent (wire zero value).
- `publisher`: Publisher name.
  `None` when absent (wire zero value).
- `published_at`: Publication date as `YYYY`, `YYYY-MM` or `YYYY-MM-DD`.
  `None` when absent (wire zero value).
- `language`: Content language as the file prints it (a code or a name).
  `None` when absent (wire zero value).
- `genres`: Genre labels in file order.
- `tags`: Free tags in file order.
- `abridgement`: Whether the edition is abridged; `unknown` when the file does not say.
- `expression_kind`: How the work is realised; `unspecified` when the file does not say.
- `identifiers`: External identifiers the file carries.
- `credits`: Credited contributors in billing order, only in the roles `creditRoles`
  names.
- `credit_roles`: Credit roles the file states, each at most once. A role listed here
  with no credit means the file states nobody in that role; a role left
  out is unknown. Empty unless `present` holds `credits`.
- `series_entries`: Series the work belongs to.
- `chapters`: Chapter layout in pre-order (see `MetadataChapter`); at most
  `maxMetadataFileChapters`, starts never decreasing.
- `duration_ms`: Running time in milliseconds.
  `None` when absent (wire zero value).
- `explicitness`: Whether the edition is explicit (adult) content; `unknown` when the
  file does not say.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileParseParams

```rust
pub struct MetadataFileParseParams {
    pub dialect: String,
    pub file_name: String,
    pub bytes: Vec<u8>,
}
```

Params of `MetadataFiles.parse`.

**Fields**

- `dialect`: Dialect id from the manifest's `\[\[metadata_files.dialects\]\]` that the
  host routed the file to.
- `file_name`: The file's name without any folder (`metadata.json`, `Book.opf`).
- `bytes`: The whole file; at most `maxMetadataFileBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileParsed

```rust
pub struct MetadataFileParsed {
    pub record: MetadataFileRecord,
}
```

Success payload of `MetadataFiles.parse`.

**Fields**

- `record`: What the file says.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataAudioFile

```rust
pub struct MetadataAudioFile {
    pub name: String,
    pub duration_ms: u64,
}
```

One audio file of the edition a sidecar describes, for formats that name
their audio (a CUE sheet's `FILE` lines).

**Fields**

- `name`: The file's name without any folder, as it sits next to the sidecar.
- `duration_ms`: Running time in milliseconds; 0 when the host does not know it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileRenderParams

```rust
pub struct MetadataFileRenderParams {
    pub dialect: String,
    pub record: MetadataFileRecord,
    pub fields: Vec<MetadataField>,
    pub existing: Vec<u8>,
    pub audio_files: Vec<MetadataAudioFile>,
}
```

Params of `MetadataFiles.render`.

**Fields**

- `dialect`: Dialect id from the manifest; one that declares `writes = true`.
- `record`: Values to write. Only the fields in `fields` are read from it.
- `fields`: Fields to set, each at most once and all declared by the dialect. A
  listed field with an empty value removes it from the file.
- `existing`: The file as it is now; empty when the host is creating it. Everything
  the dialect does not change (unknown keys, comments, other fields) is
  kept. At most `maxMetadataFileBytes`.
- `audio_files`: The edition's audio files in playback order, at most
  `maxMetadataAudioFiles`; empty when the host has none or does not know
  them. Chapter starts in `record` count from the start of the first file.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MetadataFileRendered

```rust
pub struct MetadataFileRendered {
    pub bytes: Vec<u8>,
}
```

Success payload of `MetadataFiles.render`.

**Fields**

- `bytes`: The new file; at most `maxMetadataFileBytes`. Empty when the dialect has
  nothing left to write; the host decides whether to remove the file.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotificationField

```rust
pub struct NotificationField {
    pub name: String,
    pub value: String,
}
```

One labelled value shown with a notification.

**Fields**

- `name`: Label; at most `maxNotificationTitleBytes`.
- `value`: Value; at most `maxNotificationFieldBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotificationMessage

```rust
pub struct NotificationMessage {
    pub notification_id: String,
    pub notification_type: String,
    pub severity: NotificationSeverity,
    pub title: String,
    pub text: String,
    pub markdown: Option<String>,
    pub html: Option<String>,
    pub link: Option<String>,
    pub fields: Vec<NotificationField>,
    pub group_key: Option<String>,
    pub alert_action: NotificationAlertAction,
    pub alert_key: Option<String>,
    pub sensitive: bool,
    pub library_origin: Option<String>,
    pub unsubscribe_url: Option<String>,
}
```

A message the host rendered for one notification. Every link is built
from the library's public origin, never from a request.

**Fields**

- `notification_id`: Host-assigned id, the same on every destination's copy; plugins use it
  as an idempotency key where the service takes one.
- `notification_type`: Notification type id (`job_failed`, `<plugin>:sync_failed`).
- `severity`: How urgent it is.
- `title`: Short title; at most `maxNotificationTitleBytes`.
- `text`: Plain-text body; at most `maxNotificationTextBytes`.
- `markdown`: Markdown body for chat services; at most `maxNotificationTextBytes`.
  `None` when absent (wire zero value).
- `html`: Minimal HTML body for email; at most `maxNotificationHtmlBytes`.
  `None` when absent (wire zero value).
- `link`: Absolute `https` (or loopback `http`) link into the library.
  `None` when absent (wire zero value).
- `fields`: Labelled values, at most `maxNotificationFields`.
- `group_key`: Messages with one group key may be threaded or collapsed together.
  `None` when absent (wire zero value).
- `alert_action`: Alert lifecycle step; `none` for a one-off message.
- `alert_key`: Alert this message opens or closes; required unless `alertAction` is
  `none`.
  `None` when absent (wire zero value).
- `sensitive`: True when the body carries a secret (an account-mail link): the plugin
  and SDKs must never log it.
- `library_origin`: The library's home page (`https://library.example.com/`), built from its
  public origin like `link`; absent when no public origin is set. Email
  footers link to it.
  `None` when absent (wire zero value).
- `unsubscribe_url`: One-click unsubscribe link (RFC 8058) for a patron notification sent to
  one patron's personal address, built from the public origin like `link`:
  a POST of `List-Unsubscribe=One-Click` to it turns this notification
  type off at this address, and a GET shows a confirmation page. Absent
  for channel destinations, account mail and when the public origin is
  not set or not `https`. Email notifiers put it in `List-Unsubscribe`
  with `List-Unsubscribe-Post` and link it from the footer. The URL is a
  credential (its token turns the type off without signing in): the
  plugin and SDKs must never log it, even when `sensitive` is false.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDestination

```rust
pub struct NotifyDestination {
    pub kind: NotifyDestinationKind,
    pub destination_id: String,
    pub address_json: String,
}
```

Where a `Notifier.send` goes.

**Fields**

- `kind`: Channel or personal destination.
- `destination_id`: Host id of the destination, stable across sends.
- `address_json`: Personal address as a JSON object of the fields the manifest's
  `\[\[notifier.address_fields\]\]` declare; empty for a channel. At most
  `maxNotifierAddressBytes`. May hold secrets; never logged.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MessageThemeLogo

```rust
pub struct MessageThemeLogo {
    pub png: Vec<u8>,
    pub width: u16,
    pub height: u16,
    pub alt: String,
}
```

Logo of a `MessageTheme`: a lockup drawn in place of the Bookclerk mark and
name at the top of a message.

**Fields**

- `png`: The PNG, at most `maxMessageThemeLogoBytes`; empty when the theme has no
  logo. The host checked that it is one still image of `width` by `height`
  pixels. Send it inside the message; there is no URL to link to.
- `width`: Width in pixels, at most 1024.
- `height`: Height in pixels, 30 to 1024.
- `alt`: What the logo says, for readers that do not show it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MessageTheme

```rust
pub struct MessageTheme {
    pub revision: String,
    pub name: String,
    pub page: String,
    pub card: String,
    pub panel: String,
    pub text: String,
    pub muted_text: String,
    pub accent: String,
    pub line: String,
    pub button_background: String,
    pub button_text: String,
    pub heading_font: String,
    pub body_font: String,
    pub corner_radius_px: u16,
    pub logo: MessageThemeLogo,
}
```

How the library's administrator wants messages to look: values the host
read from the library's theme and checked, for a notifier that lays its
messages out. It is the same for every recipient and says nothing about
them.

Colours are `#rrggbb` in lower case. Font stacks are CSS `font-family`
lists that end in a generic family; no font is fetched for them.

**Fields**

- `revision`: SHA-256 of the frozen theme, in lower-case hex. Empty when the host gives
  no theme: every other value is then unset, and the notifier uses its own
  look.
- `name`: The theme's name.
- `page`: Behind everything.
- `card`: Behind the message.
- `panel`: Behind an introduction or aside.
- `text`: Body text and headings.
- `muted_text`: Secondary text and the footer.
- `accent`: The rule across the card's top.
- `line`: Hairlines between fields.
- `button_background`: The button's fill.
- `button_text`: The button's label.
- `heading_font`: Font stack of headings.
- `body_font`: Font stack of everything else.
- `corner_radius_px`: Corner radius of cards and buttons, in pixels.
- `logo`: Logo, when the theme has one.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifySendParams

```rust
pub struct NotifySendParams {
    pub message: NotificationMessage,
    pub destination: NotifyDestination,
    pub recipients: Vec<String>,
    pub theme: MessageTheme,
}
```

Params of `Notifier.send`.

**Fields**

- `message`: What to send.
- `destination`: Where to send it.
- `recipients`: Recipient keys this attempt is for: the ones an earlier `NotifySent`
  said were deferred or left unanswered. Empty sends to every recipient.
  A plugin that never answers recipients never gets any.
- `theme`: How the library's messages look.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyRecipientResult

```rust
pub struct NotifyRecipientResult {
    pub recipient: String,
    pub label: String,
    pub state: NotifySendState,
    pub code: Option<String>,
}
```

What happened to one recipient of a message with several.

**Fields**

- `recipient`: The plugin's own stable key for the recipient, at most
  `maxNotifyRecipientKeyBytes` of printable ASCII without spaces. Never the
  address itself: it is stored in the delivery log.
- `label`: Masked name for administrators (`a***@example.com`); at most
  `maxNotificationTitleBytes`.
- `state`: How far this recipient's copy got.
- `code`: Short machine code of the answer (`550 5.1.1`), at most
  `maxNotifyCodeBytes` of letters, digits, spaces, `.`, `_` and `-`; never
  the service's own text.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifySent

```rust
pub struct NotifySent {
    pub provider_id: Option<String>,
    pub place: Option<String>,
    pub state: NotifySendState,
    pub message_id: Option<String>,
    pub recipients: Vec<NotifyRecipientResult>,
}
```

Success payload of `Notifier.send`.

**Fields**

- `provider_id`: The service's id for the message, when it gives one. Delivery reports
  name the message by it or by `messageId`.
  `None` when absent (wire zero value).
- `place`: Where the message landed, as `service:kind:id`
  (`discord:channel:1234`), when the service says. The library keeps it so
  another plugin that posts there can tell what is already there. Never a
  secret, and never the address the message was sent through.
  `None` when absent (wire zero value).
- `state`: How far the message got. Ignored when `recipients` is not empty.
  `deferred` and `rejected` are not valid here.
- `message_id`: The id the plugin itself gave the message (an email's `Message-ID`), the
  same on every attempt with one `notificationId`. It correlates copies and
  reports; it does not stop a service from delivering twice.
  `None` when absent (wire zero value).
- `recipients`: One entry per recipient tried, at most `maxNotifyRecipients`; empty when
  the destination is a single recipient the plugin does not name.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDeliveryReport

```rust
pub struct NotifyDeliveryReport {
    pub event_id: String,
    pub kind: NotifyReportKind,
    pub message: String,
    pub recipient: Option<String>,
    pub code: Option<String>,
    pub occurred_at_ms: u64,
}
```

One report about one message.

**Fields**

- `event_id`: The service's id for this report, at most `maxNotificationFieldBytes`;
  the host applies each id once per instance.
- `kind`: What happened.
- `message`: The `providerId` or `messageId` the send answered.
- `recipient`: The recipient key it is about; absent for the whole message.
  `None` when absent (wire zero value).
- `code`: Short machine code, as `NotifyRecipientResult.code`.
  `None` when absent (wire zero value).
- `occurred_at_ms`: When the service says it happened, in Unix milliseconds; zero when it
  does not say. The host never stores a time in the future.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyReportParams

```rust
pub struct NotifyReportParams {
    pub reports: Vec<NotifyDeliveryReport>,
}
```

Params of `NotificationRaiser.report`.

**Fields**

- `reports`: 1 to `maxNotifyReports` reports.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyReported

```rust
pub struct NotifyReported {
    pub recorded: u32,
    pub ignored: u32,
    pub unmatched: Vec<String>,
}
```

Success payload of `NotificationRaiser.report`.

**Fields**

- `recorded`: Reports that changed the delivery log.
- `ignored`: Reports that changed nothing: repeats, or older news than the log has.
- `unmatched`: `eventId`s that name no message this instance sent. A report can outrun
  the `send` it is about, so offer these again later (leave the webhook
  delivery unacknowledged) before giving up.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyValidateParams

```rust
pub struct NotifyValidateParams {
    pub address_json: String,
}
```

Params of `Notifier.validateDestination`.

**Fields**

- `address_json`: Address document as the patron entered it; at most
  `maxNotifierAddressBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyValidated

```rust
pub struct NotifyValidated {
    pub address_json: String,
    pub label: Option<String>,
}
```

Success payload of `Notifier.validateDestination`.

**Fields**

- `address_json`: Normalised address document the host saves; at most
  `maxNotifierAddressBytes`.
- `label`: Short label shown to the patron (`a***@example.com`); never a secret.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDeliverabilityParams

```rust
pub struct NotifyDeliverabilityParams {
    pub message: NotificationMessage,
    pub theme: MessageTheme,
}
```

Params of `Notifier.checkDeliverability`.

**Fields**

- `message`: The host's `test` notification, rendered as a real one is, so the
  checkers score the plugin's real output.
- `theme`: How the library's messages look, as `Notifier.send` gets it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDeliverabilityCheck

```rust
pub struct NotifyDeliverabilityCheck {
    pub service: String,
    pub outcome: NotifyCheckOutcome,
    pub summary: String,
    pub report_url: Option<String>,
}
```

One checker's result.

**Fields**

- `service`: Service name (`Postmark spam check`); at most `maxNotificationTitleBytes`.
- `outcome`: How it came out.
- `summary`: One-line result (`SpamAssassin score 0.8; under 5 passes`); at most
  `maxNotificationFieldBytes`.
- `report_url`: Absolute `https` link to the service's full report, when it has one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDeliverabilityAdvice

```rust
pub struct NotifyDeliverabilityAdvice {
    pub outcome: NotifyCheckOutcome,
    pub title: String,
    pub detail: String,
    pub sources: Vec<String>,
}
```

One thing the operator can do, merged from every check.

**Fields**

- `outcome`: `failed` is a fix, `warning` an improvement, `passed` what is already
  right; never `skipped`.
- `title`: Short heading; at most `maxNotificationTitleBytes`.
- `detail`: What to change and where; at most `maxNotificationFieldBytes`.
- `sources`: The `service` names of the checks that raised it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyDeliverabilityReport

```rust
pub struct NotifyDeliverabilityReport {
    pub checks: Vec<NotifyDeliverabilityCheck>,
    pub advice: Vec<NotifyDeliverabilityAdvice>,
}
```

Success payload of `Notifier.checkDeliverability`.

**Fields**

- `checks`: One entry per checker, at most `maxDeliverabilityChecks`.
- `advice`: Merged advice, most urgent first; at most `maxDeliverabilityAdvice`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyRaiseParams

```rust
pub struct NotifyRaiseParams {
    pub notification_type: String,
    pub fields: Vec<NotificationField>,
    pub patron_id: Option<String>,
    pub link_path: Option<String>,
    pub group_key: Option<String>,
    pub alert_action: NotificationAlertAction,
    pub alert_key: Option<String>,
}
```

Params of `NotificationRaiser.raise`.

**Fields**

- `notification_type`: Type id from the plugin's `\[\[notifications.types\]\]` (without the plugin
  prefix the host adds).
- `fields`: Labelled values, at most `maxNotificationFields`.
- `patron_id`: Patron the notification is for; required for a patron-audience type
  and must be inside the invocation's account scope; empty otherwise.
  `None` when absent (wire zero value).
- `link_path`: Path inside the library the notification links to (starts with `/`);
  the host prefixes the public origin.
  `None` when absent (wire zero value).
- `group_key`: Messages with one group key may be threaded or collapsed together.
  `None` when absent (wire zero value).
- `alert_action`: Alert lifecycle step; `none` for a one-off notification.
- `alert_key`: Alert this raise opens or closes; required unless `alertAction` is
  `none`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NotifyRaised

```rust
pub struct NotifyRaised {
    pub notification_id: String,
}
```

Success payload of `NotificationRaiser.raise`.

**Fields**

- `notification_id`: Host-assigned notification id.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DataPoint

```rust
pub struct DataPoint {
    pub blobs: Vec<DataPointValue>,
    pub doubles: Vec<f64>,
    pub indexes: Vec<DataPointValue>,
}
```

One data point, shaped like Workers Analytics Engine's
`writeDataPoint({ blobs, doubles, indexes })`.

**Fields**

- `blobs`: Dimensions, `blob1` onwards; at most `maxDataPointBlobs`, together at
  most `maxDataPointBlobBytes`.
- `doubles`: Numeric values, `double1` onwards; at most `maxDataPointDoubles`, each
  finite.
- `indexes`: The sampling key; at most `maxDataPointIndexes`, at most
  `maxDataPointIndexBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### DataPointsWritten

```rust
pub struct DataPointsWritten {
    pub accepted: u32,
}
```

Success payload of `MetricsDataset.writeDataPoints`.

**Fields**

- `accepted`: Points accepted: kept, sampled out, or dropped because metrics are off.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiModel

```rust
pub struct AiModel {
    pub model_id: String,
    pub task: AiTask,
    pub revision: String,
    pub dimensions: Option<u32>,
    pub max_tokens: Option<u32>,
    pub languages: Vec<String>,
    pub max_audio_ms: Option<u32>,
    pub word_times: bool,
}
```

One model an `ai` plugin serves.

**Fields**

- `model_id`: Model id within the plugin (`bekko-a8m`): lowercase letters, digits,
  `.`, `_` and `-`. Callers name it `@<plugin id>/<model id>`; the whole
  name is at most `maxAiModelNameBytes`.
- `task`: The model's one task.
- `revision`: Digest of everything that decides the output: weights, tokenizer and
  the language packs loaded. Outputs are comparable only when it matches.
- `dimensions`: Text embeddings: numbers per vector, at most `maxAiEmbedDimensions`.
  `None` when absent (wire zero value).
- `max_tokens`: Text embeddings: tokens read from one text; the rest is cut off.
  `None` when absent (wire zero value).
- `languages`: BCP 47 tags of the languages the model is loaded for, at most
  `maxAiLanguages`; empty when it has no language packs. For speech to
  text, the languages the model transcribes; empty when it does not say.
- `max_audio_ms`: Speech to text: longest audio one run takes, in milliseconds, at most
  the length `maxAiSpeechAudioBytes` holds. A caller cuts longer audio
  into pieces.
  `None` when absent (wire zero value).
- `word_times`: Speech to text: whether a reply carries `AiSpeechToTextOutput.words`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiModelList

```rust
pub struct AiModelList {
    pub models: Vec<AiModel>,
}
```

Success payload of `AiModels.models`.

**Fields**

- `models`: Served models, at most `maxAiModels`, each `modelId` once.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiEmbedText

```rust
pub struct AiEmbedText {
    pub text: String,
    pub role: AiTextRole,
}
```

One text to embed.

**Fields**

- `text`: The text, at most `maxAiEmbedTextBytes`; never empty.
- `role`: Document or query.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiTextEmbeddingsInput

```rust
pub struct AiTextEmbeddingsInput {
    pub texts: Vec<AiEmbedText>,
}
```

Input of the `textEmbeddings` task.

**Fields**

- `texts`: Texts to embed, 1 to `maxAiEmbedTexts`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiTextEmbeddingsOutput

```rust
pub struct AiTextEmbeddingsOutput {
    pub dimensions: u32,
    pub vectors: Vec<u8>,
    pub revision: String,
    pub fallbacks: Vec<u32>,
}
```

Output of the `textEmbeddings` task.

**Fields**

- `dimensions`: Numbers per vector; equals the model's `AiModel.dimensions`.
- `vectors`: One vector per input text, in input order: `dimensions` little-endian
  IEEE 754 32-bit floats each, concatenated. Every number is finite.
- `revision`: `AiModel.revision` of the model that made the vectors.
- `fallbacks`: Indexes (into the input texts, ascending, each once) of the texts
  where the tokenizer met text outside the loaded language packs and
  fell back to smaller pieces; such a vector should be recomputed after
  the missing pack is added.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiSpeechToTextInput

```rust
pub struct AiSpeechToTextInput {
    pub audio: Vec<u8>,
    pub language: Option<String>,
    pub hints: Vec<String>,
}
```

Input of the `speechToText` task: one stretch of audio.

**Fields**

- `audio`: The audio: one channel of signed 16-bit little-endian samples at
  `aiSpeechSampleRateHz`. At least one sample, a whole number of
  samples, at most `maxAiSpeechAudioBytes` and no longer than the
  model's `AiModel.maxAudioMs`.
- `language`: BCP 47 tag of the language spoken, when the caller knows it. Empty
  lets the model decide. A model may ignore it.
  `None` when absent (wire zero value).
- `hints`: Names and unusual words likely to be spoken (an author, a character),
  to help the model spell them. At most `maxAiSpeechHints`, each 1 to
  `maxAiSpeechHintBytes` bytes with no control character. A model may
  ignore them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiSpeechWord

```rust
pub struct AiSpeechWord {
    pub text: String,
    pub start_ms: u32,
    pub end_ms: u32,
}
```

One word of an `AiSpeechToTextOutput`, with when it was spoken.

**Fields**

- `text`: The word as written, with any punctuation attached to it: 1 to
  `maxAiSpeechWordBytes` bytes, no control character.
- `start_ms`: When the word starts, in milliseconds from the start of the audio.
- `end_ms`: When the word ends, in milliseconds from the start of the audio; not
  before `startMs` and not after the end of the audio.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiSpeechToTextOutput

```rust
pub struct AiSpeechToTextOutput {
    pub text: String,
    pub words: Vec<AiSpeechWord>,
    pub language: Option<String>,
    pub revision: String,
    pub confidence: Option<u32>,
}
```

Output of the `speechToText` task.

**Fields**

- `text`: What was said, as one line: at most `maxAiSpeechTextBytes` bytes, no
  control character. Empty when the audio holds no speech.
- `words`: The words of `text` in spoken order, at most `maxAiSpeechWords`, with
  start times that never go back. Empty when the model's
  `AiModel.wordTimes` is false.
- `language`: BCP 47 tag of the language the model wrote; empty when it does not
  say.
  `None` when absent (wire zero value).
- `revision`: `AiModel.revision` of the model that wrote the text.
- `confidence`: How sure the model is of the text, 1 (a guess) to 100 (certain); absent
  when the model gives no figure.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiInput

```rust
pub struct AiInput {
    pub text_embeddings: AiTextEmbeddingsInput,
    pub speech_to_text: AiSpeechToTextInput,
}
```

Input to one model run: one field per `AiTask`, and exactly one is set
(the others are null). A new task appends a field.

**Fields**

- `text_embeddings`: `textEmbeddings` task.
- `speech_to_text`: `speechToText` task.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiOutput

```rust
pub struct AiOutput {
    pub text_embeddings: AiTextEmbeddingsOutput,
    pub speech_to_text: AiSpeechToTextOutput,
}
```

Output of one model run: one field per `AiTask`, and exactly one is set
(the others are null). A new task appends a field.

**Fields**

- `text_embeddings`: `textEmbeddings` task.
- `speech_to_text`: `speechToText` task.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiRunParams

```rust
pub struct AiRunParams {
    pub model: String,
    pub input: AiInput,
}
```

Params of `AiModels.run` and `AiRunner.run`.

**Fields**

- `model`: On `AiModels.run`, the plugin's own `AiModel.modelId`. On
  `AiRunner.run`, `@<plugin id>/<model id>` or a task alias
  (`@library/text-embeddings`: the model the library chose for the task).
- `input`: The input; the field set must match the model's task.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AiRunOk

```rust
pub struct AiRunOk {
    pub output: AiOutput,
    pub model: Option<String>,
}
```

Success payload of a model run.

**Fields**

- `output`: The output; the field set matches the model's task.
- `model`: Full name of the model that ran (`@<plugin id>/<model id>`), so a
  caller that used a task alias knows what answered. Set by the host on
  `AiRunner.run`; empty on `AiModels.run`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookRef

```rust
pub struct BookRef {
    pub work_id: Option<String>,
    pub edition_id: Option<String>,
    pub product_id: Option<String>,
    pub plugin_key: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
}
```

Names one book. Exactly one of `workId`, `editionId`, `productId`, `asin` and
`isbn` is set; a title never names a book, as two books can share one.

**Fields**

- `work_id`: The library's work id, as events carry it.
  `None` when absent (wire zero value).
- `edition_id`: The library's edition id, as events carry it.
  `None` when absent (wire zero value).
- `product_id`: A store's product id.
  `None` when absent (wire zero value).
- `plugin_key`: With `productId`: plugin key of the store it belongs to
  (`platform:bookclerk/source-chirp`); absent means the calling plugin.
  `None` when absent (wire zero value).
- `asin`: Audible ASIN of an edition.
  `None` when absent (wire zero value).
- `isbn`: ISBN-10 or ISBN-13 of an edition. One that sits on several works names
  none of them.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WishAdd

```rust
pub struct WishAdd {
    pub book: BookRef,
    pub title: Option<String>,
    pub authors: Option<String>,
}
```

Wishes for a book. The one change that may name a book the library does not
know: by `asin`, `isbn` or `productId`, which the host then looks up in the
stores.

**Fields**

- `book`: The book.
- `title`: Title to show until the stores answer, at most `maxWishTextBytes`; ignored
  for a book the library knows. Stores are asked by the book's ids only.
  `None` when absent (wire zero value).
- `authors`: Authors to show until the stores answer, at most `maxWishTextBytes`;
  ignored for a book the library knows.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityFollowRef

```rust
pub struct ActivityFollowRef {
    pub kind: ActivityFollowKind,
    pub id: String,
}
```

One followed series or person.

**Fields**

- `kind`: Whether it is a series or a person.
- `id`: The library's series or person id, as events carry it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PositionSet

```rust
pub struct PositionSet {
    pub book: BookRef,
    pub position_ms: u64,
    pub changed_at_unix_ms: Option<u64>,
}
```

Sets how far a patron is in an edition.

**Fields**

- `book`: The book. An edition is the clearest name; for a work, the host takes the
  edition the patron last played, or else its first.
- `position_ms`: Milliseconds from the start of the library's copy.
- `changed_at_unix_ms`: When the patron got there; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FinishedSet

```rust
pub struct FinishedSet {
    pub book: BookRef,
    pub finished: bool,
    pub changed_at_unix_ms: Option<u64>,
}
```

Marks a book finished, or not finished again.

**Fields**

- `book`: The book.
- `finished`: Whether the patron finished it.
- `changed_at_unix_ms`: When that changed; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ReadingStatusSet

```rust
pub struct ReadingStatusSet {
    pub book: BookRef,
    pub status: ReadingStatus,
    pub started_on: Option<String>,
    pub finished_on: Option<String>,
    pub changed_at_unix_ms: Option<u64>,
}
```

Puts a book on a shelf, or takes it off.

**Fields**

- `book`: The book.
- `status`: The shelf; `none` takes the book off every shelf, and `unknown` is
  refused. `read` also marks the book finished.
- `started_on`: The day the patron started, `YYYY-MM-DD`; absent keeps the one stored.
  `None` when absent (wire zero value).
- `finished_on`: The day the patron finished, `YYYY-MM-DD`; absent keeps the one stored.
  `None` when absent (wire zero value).
- `changed_at_unix_ms`: When that changed; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RatingSet

```rust
pub struct RatingSet {
    pub book: BookRef,
    pub overall: Option<f64>,
    pub performance: Option<f64>,
    pub story: Option<f64>,
    pub changed_at_unix_ms: Option<u64>,
}
```

Rates a book in stars: 0.5 to 5 in half steps. A rating left out is kept; at
least one is set.

**Fields**

- `book`: The book.
- `overall`: The book overall.
  `None` when absent (wire zero value).
- `performance`: The narration.
  `None` when absent (wire zero value).
- `story`: The story.
  `None` when absent (wire zero value).
- `changed_at_unix_ms`: When the patron rated it; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ReviewSet

```rust
pub struct ReviewSet {
    pub book: BookRef,
    pub title: Option<String>,
    pub text: String,
    pub changed_at_unix_ms: Option<u64>,
}
```

Writes a patron's review. It stays in the library: a plugin can never turn
on "Also post on" for a store.

**Fields**

- `book`: The book.
- `title`: Headline, plain text, at most `maxReviewTitleBytes`.
  `None` when absent (wire zero value).
- `text`: The review, plain text, at most `maxReviewTextBytes`.
- `changed_at_unix_ms`: When the patron wrote it; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityRemove

```rust
pub struct ActivityRemove {
    pub book: BookRef,
    pub changed_at_unix_ms: Option<u64>,
}
```

Removes a patron's ratings or review of a book.

**Fields**

- `book`: The book.
- `changed_at_unix_ms`: When it was removed; 0 or a time in the future means now.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityEdit

```rust
pub struct ActivityEdit {
    pub patron_id: String,
    pub change: ActivityChange,
}
```

Params of `Activity.change`.

**Fields**

- `patron_id`: The patron to act for, as events and `Patrons` name them. A patron that is
  disabled or does not exist is refused.
- `change`: The change.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ActivityChanged

```rust
pub struct ActivityChanged {
    pub outcome: ActivityOutcome,
}
```

Success payload of `Activity.change`.

**Fields**

- `outcome`: What came of it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityQuery

```rust
pub struct ActivityQuery {
    pub kind: ActivityKind,
    pub patron_id: Option<String>,
    pub work_id: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Activity.list`.

**Fields**

- `kind`: The kind of entry.
- `patron_id`: Only this patron's entries. Needs the kind's `.identity` scope.
  `None` when absent (wire zero value).
- `work_id`: Only entries about this work (`ActivityPage` entries carry the id); not
  for follows.
  `None` when absent (wire zero value).
- `cursor`: `ActivityPage.cursor` of the page before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WishEntry

```rust
pub struct WishEntry {
    pub patron_id: Option<String>,
    pub work_id: String,
    pub edition_id: Option<String>,
    pub title: String,
    pub authors: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub created_at_unix_ms: u64,
}
```

An open wish.

**Fields**

- `patron_id`: Who wishes; absent without `activity.wishlist.identity:read`, and for a
  wish of the library's own.
  `None` when absent (wire zero value).
- `work_id`: The library's work id.
- `edition_id`: The edition wished for, when the wish names one.
  `None` when absent (wire zero value).
- `title`: The book's title.
- `authors`: Its authors, comma-separated.
  `None` when absent (wire zero value).
- `asin`: Its Audible ASIN.
  `None` when absent (wire zero value).
- `isbn`: Its ISBN.
  `None` when absent (wire zero value).
- `created_at_unix_ms`: When the wish was made.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FollowEntry

```rust
pub struct FollowEntry {
    pub patron_id: Option<String>,
    pub follow: ActivityFollowRef,
    pub name: String,
    pub created_at_unix_ms: u64,
}
```

A follow.

**Fields**

- `patron_id`: Who follows; absent without `activity.follows.identity:read`, and for a
  follow of the library's own.
  `None` when absent (wire zero value).
- `follow`: What is followed.
- `name`: Its name.
- `created_at_unix_ms`: When the follow was made.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProgressEntry

```rust
pub struct ProgressEntry {
    pub patron_id: Option<String>,
    pub work_id: Option<String>,
    pub edition_id: String,
    pub position_ms: u64,
    pub duration_ms: Option<u64>,
    pub finished: bool,
    pub changed_at_unix_ms: u64,
}
```

How far a patron is in one edition.

**Fields**

- `patron_id`: Who; absent without `activity.progress.identity:read`.
  `None` when absent (wire zero value).
- `work_id`: The edition's work; absent only while the edition moves between works.
  `None` when absent (wire zero value).
- `edition_id`: The edition.
- `position_ms`: Milliseconds from the start of the library's copy.
- `duration_ms`: The copy's length in milliseconds, when known.
  `None` when absent (wire zero value).
- `finished`: Whether they reached its end.
- `changed_at_unix_ms`: When it last changed.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ReadingStatusEntry

```rust
pub struct ReadingStatusEntry {
    pub patron_id: Option<String>,
    pub work_id: String,
    pub status: ReadingStatus,
    pub finished: bool,
    pub started_on: Option<String>,
    pub finished_on: Option<String>,
    pub changed_at_unix_ms: u64,
}
```

The shelf a book is on for a patron.

**Fields**

- `patron_id`: Who; absent without `activity.progress.identity:read`.
  `None` when absent (wire zero value).
- `work_id`: The book.
- `status`: The shelf; `none` when it is on none.
- `finished`: Whether they finished the book.
- `started_on`: The day they started, `YYYY-MM-DD`.
  `None` when absent (wire zero value).
- `finished_on`: The day they finished, `YYYY-MM-DD`.
  `None` when absent (wire zero value).
- `changed_at_unix_ms`: When any of these last changed.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RatingEntry

```rust
pub struct RatingEntry {
    pub patron_id: Option<String>,
    pub work_id: String,
    pub overall: Option<f64>,
    pub performance: Option<f64>,
    pub story: Option<f64>,
    pub changed_at_unix_ms: u64,
}
```

A patron's ratings of a book, in stars.

**Fields**

- `patron_id`: Who; absent without `activity.ratings.identity:read`.
  `None` when absent (wire zero value).
- `work_id`: The book.
- `overall`: The book overall.
  `None` when absent (wire zero value).
- `performance`: The narration.
  `None` when absent (wire zero value).
- `story`: The story.
  `None` when absent (wire zero value).
- `changed_at_unix_ms`: When they last changed.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ReviewEntry

```rust
pub struct ReviewEntry {
    pub patron_id: Option<String>,
    pub work_id: String,
    pub changed_at_unix_ms: u64,
}
```

That a patron reviewed a book. The words stay in the library.

**Fields**

- `patron_id`: Who; absent without `activity.reviews.identity:read`.
  `None` when absent (wire zero value).
- `work_id`: The book.
- `changed_at_unix_ms`: When the review last changed.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityPage

```rust
pub struct ActivityPage {
    pub entries: Vec<ActivityEntry>,
    pub cursor: Option<String>,
}
```

Success payload of `Activity.list`.

**Fields**

- `entries`: The entries, in a stable order that says nothing about who they belong to.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### PatronListParams

```rust
pub struct PatronListParams {
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Patrons.list`.

**Fields**

- `cursor`: `PatronPage.cursor` of the page before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most patrons to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronEntry

```rust
pub struct PatronEntry {
    pub patron_id: String,
    pub name: String,
}
```

One patron of the library.

**Fields**

- `patron_id`: Their id, as events and `Activity` name them.
- `name`: The name the library shows for them.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronPage

```rust
pub struct PatronPage {
    pub patrons: Vec<PatronEntry>,
    pub cursor: Option<String>,
}
```

Success payload of `Patrons.list`.

**Fields**

- `patrons`: Active patrons, in id order.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronLinkParams

```rust
pub struct PatronLinkParams {
    pub external_id: String,
    pub label: String,
}
```

Params of `Patrons.linkUrl`.

**Fields**

- `external_id`: The outside account's own id, such as a Discord user id; at most
  `maxPatronExternalIdBytes`. The patron never sees it.
- `label`: How the patron knows that account, such as a user name; at most
  `maxPatronLinkLabelBytes`. Shown where they confirm.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronLinkUrl

```rust
pub struct PatronLinkUrl {
    pub url: String,
    pub expires_at_unix_ms: u64,
}
```

Success payload of `Patrons.linkUrl`.

**Fields**

- `url`: The address to hand to the person, privately: whoever opens it first and
  signs in is linked. It works once.
- `expires_at_unix_ms`: When it stops working.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PatronLinked

```rust
pub struct PatronLinked {
    pub patron_id: Option<String>,
}
```

Success payload of `Patrons.linked`.

**Fields**

- `patron_id`: The linked patron; absent when the account is linked to nobody, or to a
  patron who is disabled.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LinkCodeMade

```rust
pub struct LinkCodeMade {
    pub kind: LinkCodeKind,
    pub code_hash: String,
    pub expires_at_unix_ms: u64,
}
```

JSON body of the message the host puts on the queue `\[link_codes\]` names
when someone makes a code. It never carries the code itself: a plugin whose
service must recognize the code compares hashes.

**Fields**

- `kind`: Whom the code is for.
- `code_hash`: SHA-256 of the code's `linkCodeChars` capital characters, as unpadded
  base64url.
- `expires_at_unix_ms`: When the code stops working.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RedeemCodeParams

```rust
pub struct RedeemCodeParams {
    pub kind: LinkCodeKind,
    pub code: Option<String>,
    pub code_hash: Option<String>,
    pub external_id: Option<String>,
    pub label: Option<String>,
}
```

Params of `Patrons.redeemCode`. Exactly one of `code` and `codeHash` is set.

**Fields**

- `kind`: Whom the code must be for; one for the other is `not_found`.
- `code`: The code as the person typed it: spaces, hyphens and small letters do not
  matter, and `O`, `I` and `L` read as digits.
  `None` when absent (wire zero value).
- `code_hash`: The code's hash instead, as `LinkCodeMade.codeHash`.
  `None` when absent (wire zero value).
- `external_id`: For a patron's code, the own id of the account it was typed from
  (`PatronLinkParams.externalId`); absent for a library's.
  `None` when absent (wire zero value).
- `label`: For a patron's code, how the patron knows that account
  (`PatronLinkParams.label`); absent for a library's.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### CodeRedeemed

```rust
pub struct CodeRedeemed {
    pub patron_id: Option<String>,
}
```

Success payload of `Patrons.redeemCode`.

**Fields**

- `patron_id`: The patron the account is now linked to; absent for a library's code.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketHeader

```rust
pub struct SocketHeader {
    pub name: String,
    pub value: String,
}
```

One request header on `Sockets.connect`.

**Fields**

- `name`: Header name; the broker refuses hop-by-hop and WebSocket handshake names.
- `value`: Header value. May carry a credential: the host never logs it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketAutoResponse

```rust
pub struct SocketAutoResponse {
    pub request: SocketFrame,
    pub response: SocketFrame,
}
```

A heartbeat the broker answers itself: when `request` arrives byte for byte,
it sends `response` and does not wake the guest.

**Fields**

- `request`: Frame to match, at most `maxSocketAutoResponseBytes`.
- `response`: Frame to send back, at most `maxSocketAutoResponseBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketHeartbeat

```rust
pub struct SocketHeartbeat {
    pub frame: SocketFrame,
    pub interval_ms: u32,
    pub acks: Vec<SocketFrameMatch>,
    pub requests: Vec<SocketFrameMatch>,
}
```

A heartbeat the broker sends on a timer (`Sockets.setHeartbeat`).

The first beat goes out after a random part of the interval, then one every
interval. Setting a heartbeat again with the same interval replaces what is
sent and keeps the timer, so a guest may update a sequence number after
each message; a different interval starts the timer again.

**Fields**

- `frame`: Frame to send, 1 to `maxSocketAutoResponseBytes` bytes. Ignored when
  `intervalMs` is zero.
- `interval_ms`: Time between beats, `minSocketHeartbeatMs` to `maxSocketHeartbeatMs`;
  zero stops the heartbeat.
- `acks`: Frames that acknowledge a beat, at most `maxSocketHeartbeatMatches`. The
  broker keeps them from the guest. With any here, a beat still
  unacknowledged when the next one is due ends the socket: the broker drops
  the connection and `closed` reports 1006. Empty checks nothing.
- `requests`: Frames by which the server asks for a beat at once, at most
  `maxSocketHeartbeatMatches`. The broker answers with `frame`, keeps them
  from the guest and leaves the timer alone.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketConnectRequest

```rust
pub struct SocketConnectRequest {
    pub url: String,
    pub protocols: Vec<String>,
    pub headers: Vec<SocketHeader>,
    pub auto_responses: Vec<SocketAutoResponse>,
    pub attachment: Vec<u8>,
    pub trust_anchors: Vec<Vec<u8>>,
    pub server_name: String,
}
```

Arguments of `Sockets.connect`.

**Fields**

- `url`: `wss://` or `ws://` URL, at most `maxSocketUrlBytes`, or
  `tls://host:port` for a raw TLS byte stream (port required, nothing
  after it). The host must be on the plugin's network grant; a `tls://`
  stream needs a `tcp` grant for that host and port.
- `protocols`: Requested subprotocols, at most `maxSocketHeaders`; on a `tls://`
  stream, the ALPN protocol ids to offer (visible ASCII, 1 to 255 bytes).
- `headers`: Extra request headers, at most `maxSocketHeaders`; none on `tls://`.
- `auto_responses`: Heartbeats the broker answers, at most `maxSocketAutoResponses`; none on
  `tls://`.
- `attachment`: Initial attachment, at most `maxSocketAttachmentBytes`.
- `trust_anchors`: `tls://` only: DER root certificates, at most `maxSocketTrustAnchors` of
  at most `maxSocketTrustAnchorBytes` each, that the server's chain must
  end in instead of Mozilla's roots, for a service that signs its own
  (an ngrok or Cloudflare Tunnel agent endpoint). Empty uses Mozilla's.
- `server_name`: `tls://` only: the DNS name to send as SNI and to check the server's
  certificate against, for an endpoint reached at one name that answers
  for another (a Cloudflare Tunnel edge, dialed at `region1.v2.argotunnel.com`
  and serving `h2.cftunnel.com`). It must be on a `tcp` grant for the
  URL's port too, so it can't route past the grant by name. At most
  `maxSocketServerNameBytes`; empty uses the URL's host.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketInfo

```rust
pub struct SocketInfo {
    pub socket: String,
    pub url: String,
    pub protocol: Option<String>,
    pub attachment: Vec<u8>,
}
```

One open host-brokered socket.

**Fields**

- `socket`: Host-minted socket id, stable for the socket's life.
- `url`: URL the socket was opened to, without credentials.
- `protocol`: Subprotocol the server chose (on `tls://`, the negotiated ALPN id);
  empty when none.
  `None` when absent (wire zero value).
- `attachment`: Current attachment.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketList

```rust
pub struct SocketList {
    pub sockets: Vec<SocketInfo>,
}
```

Success payload of `Sockets.list`.

**Fields**

- `sockets`: Open sockets, oldest first.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketMessageOk

```rust
pub struct SocketMessageOk {
    pub poll_events: bool,
}
```

What a guest asks of the host after handling one pushed message.

**Fields**

- `poll_events`: True asks the host to call `Integration.pollEvents` now, while the
  guest is awake, instead of at the next scheduled poll: the message
  announced something the poll hands over (a new user). The host ignores
  it for a plugin whose host schedules no poll.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketMessage

```rust
pub struct SocketMessage {
    pub socket: String,
    pub frame: SocketFrame,
    pub attachment: Vec<u8>,
}
```

Argument of `SocketHandler.message`.

**Fields**

- `socket`: Socket the message arrived on.
- `frame`: The message.
- `attachment`: The socket's attachment when the message arrived.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketClosed

```rust
pub struct SocketClosed {
    pub socket: String,
    pub code: u16,
    pub reason: Option<String>,
    pub clean: bool,
    pub attachment: Vec<u8>,
}
```

Argument of `SocketHandler.closed`.

**Fields**

- `socket`: Socket that closed; its id is not reused.
- `code`: WebSocket close code; 1006 when the connection dropped without one.
- `reason`: Close reason the peer sent; empty when none.
  `None` when absent (wire zero value).
- `clean`: True when the close handshake completed.
- `attachment`: The socket's last attachment.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OriginHeader

```rust
pub struct OriginHeader {
    pub name: String,
    pub value: String,
}
```

One header field on an `Origin.fetch` request or response.

**Fields**

- `name`: Field name, an HTTP token; the host refuses hop-by-hop names.
- `value`: Field value, visible ASCII, spaces and tabs. May carry a credential (a
  cookie, an authorization): the host never logs it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OriginRequest

```rust
pub struct OriginRequest {
    pub method: String,
    pub target: String,
    pub headers: Vec<OriginHeader>,
    pub client_address: Option<String>,
}
```

The head of one public request a relay `ingress` plugin carries
(`Origin.fetch`). Its scheme is `https` and its authority is the library's
public origin; neither is the plugin's to choose.

**Fields**

- `method`: Request method, an HTTP token (`GET`, `PUT`, ...).
- `target`: Path and query in origin form (`/api/status?x=1`), at most
  `maxOriginTargetBytes`.
- `headers`: Request header fields in order, at most `maxOriginHeaders` and
  `maxOriginHeaderBytes`. `host` and forwarding headers are ignored.
- `client_address`: IP address of the client, from the provider's own connection metadata;
  empty when the provider gives none.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OriginRefusal

```rust
pub struct OriginRefusal {
    pub status: u16,
    pub headers: Vec<OriginHeader>,
    pub body: Vec<u8>,
}
```

The library's answer to an `Origin.connect` it did not upgrade: an
ordinary response (`401`, `403`, `404`, ...) for the plugin to hand back
to the client.

**Fields**

- `status`: HTTP status code, 200 to 599 and never `101`.
- `headers`: Response header fields in order, at most `maxOriginHeaders` and
  `maxOriginHeaderBytes`.
- `body`: Response body, at most `maxOriginRefusalBodyBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### IngressStarted

```rust
pub struct IngressStarted {
    pub origin: String,
}
```

Success payload of `Ingress.start`.

**Fields**

- `origin`: The public origin now serving: `https://` and a host name, no port, path
  or trailing slash, at most `maxIngressOriginBytes` after the scheme.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookUrl

```rust
pub struct WebhookUrl {
    pub url: Option<String>,
}
```

Success payload of `Webhooks.url`.

**Fields**

- `url`: Absolute `https://` URL; empty when the library cannot be reached from
  the Internet or webhooks are turned off, and the plugin should use its
  fallback.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookPullRequest

```rust
pub struct WebhookPullRequest {
    pub name: String,
    pub batch_size: u32,
    pub visibility_timeout_ms: u32,
}
```

Arguments of `Webhooks.pull`.

**Fields**

- `name`: `\[\[webhooks\]\]` name.
- `batch_size`: Most deliveries to lease, 1 to `maxWebhookPullBatch`.
- `visibility_timeout_ms`: How long leased deliveries stay hidden from the next pull, in
  milliseconds, at most `maxWebhookVisibilityMs`; zero means one minute.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookHeader

```rust
pub struct WebhookHeader {
    pub name: String,
    pub value: String,
}
```

One request header kept with a delivery.

**Fields**

- `name`: Lowercase header name, one the row's `headers` names or `content-type`.
- `value`: Header value as received.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookDelivery

```rust
pub struct WebhookDelivery {
    pub lease_id: String,
    pub received_at_unix_ms: u64,
    pub attempt: u32,
    pub headers: Vec<WebhookHeader>,
    pub body: Vec<u8>,
}
```

One stored request, leased to the guest.

**Fields**

- `lease_id`: Lease id for `ack`, at most `maxWebhookLeaseIdBytes`; a new one each
  time the delivery is pulled.
- `received_at_unix_ms`: When the host stored the request, in Unix milliseconds.
- `attempt`: How many times this delivery has been pulled, counting this one.
- `headers`: Kept request headers, in the order the row names them.
- `body`: Request body as received, at most the row's `max_body_bytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookPullPage

```rust
pub struct WebhookPullPage {
    pub deliveries: Vec<WebhookDelivery>,
    pub missed: bool,
}
```

Success payload of `Webhooks.pull`.

**Fields**

- `deliveries`: Leased deliveries, oldest first.
- `missed`: True when the host dropped deliveries for this webhook since the last
  pull (the waiting cap was full or a delivery expired unacknowledged):
  the guest should treat what it follows as incomplete.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### IngressHealth

```rust
pub struct IngressHealth {
    pub serving: bool,
    pub detail: Option<String>,
}
```

Success payload of `Ingress.health`.

**Fields**

- `serving`: True when the address is serving.
- `detail`: Why it is not serving, for the operator; empty when serving.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookAckRequest

```rust
pub struct WebhookAckRequest {
    pub name: String,
    pub acks: Vec<String>,
    pub retries: Vec<String>,
}
```

Arguments of `Webhooks.ack`.

**Fields**

- `name`: `\[\[webhooks\]\]` name.
- `acks`: Leases whose deliveries are done and are deleted.
- `retries`: Leases whose deliveries the next pull offers again.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookDelivered

```rust
pub struct WebhookDelivered {
    pub name: String,
    pub waiting: u32,
}
```

Argument of `WebhookHandler.delivered`.

**Fields**

- `name`: `\[\[webhooks\]\]` name.
- `waiting`: Deliveries waiting for this webhook when the host called.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookRequest

```rust
pub struct WebhookRequest {
    pub name: String,
    pub received_at_unix_ms: u64,
    pub deadline_unix_ms: u64,
    pub headers: Vec<WebhookHeader>,
    pub body: Vec<u8>,
}
```

Argument of `WebhookHandler.respond`.

**Fields**

- `name`: `\[\[webhooks\]\]` name.
- `received_at_unix_ms`: When the host received the request, in Unix milliseconds.
- `deadline_unix_ms`: When the host stops waiting for the answer, in Unix milliseconds.
- `headers`: Kept request headers, in the order the row names them.
- `body`: Request body as received, at most the row's `max_body_bytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WebhookResponse

```rust
pub struct WebhookResponse {
    pub status: u16,
    pub content_type: Option<String>,
    pub body: Vec<u8>,
}
```

What the host sends back to a webhook's caller. The host adds headers that
keep a browser from running or sniffing it, since the route shares the
library's origin.

**Fields**

- `status`: HTTP status, 200 to 299 or 400 to 599.
- `content_type`: `application/json`, `text/plain`, `application/xml` or `text/xml`, with
  at most a `charset=utf-8` parameter. Empty only without a body.
  `None` when absent (wire zero value).
- `body`: Response body, at most `maxWebhookResponseBytes`; empty for status 204.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProvisionGrant

```rust
pub struct ProvisionGrant {
    pub kind: ProvisionGrantKind,
    pub token: Option<String>,
    pub expires_at_unix_ms: Option<u64>,
}
```

A short-lived credential for one guided setup run. The host never stores
or logs it; the plugin uses it only during the call.

**Fields**

- `kind`: Kind of grant.
- `token`: The token; empty for `none`. At most `maxProvisionTokenBytes`.
  `None` when absent (wire zero value).
- `expires_at_unix_ms`: When the token expires (UTC Unix milliseconds); zero when unknown or it
  does not expire.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProvisionRequest

```rust
pub struct ProvisionRequest {
    pub grant: ProvisionGrant,
    pub inputs_json: String,
}
```

Arguments of `Provisioning.provision`.

**Fields**

- `grant`: The operator's grant; never `none`.
- `inputs_json`: The operator's choices as a JSON object keyed by `\[provisioning\] inputs`
  setting keys (`{"bucket": "books"}`); `{}` when none were asked for.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ProvisionedSecret

```rust
pub struct ProvisionedSecret {
    pub key: String,
    pub value: String,
}
```

One credential a guided setup returns for the host to seal.

**Fields**

- `key`: A `secret` setting key listed in `\[provisioning\] outputs`.
- `value`: The credential, at most `maxProvisionSecretBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### Provisioned

```rust
pub struct Provisioned {
    pub settings_json: String,
    pub secrets: Vec<ProvisionedSecret>,
    pub summary: Vec<String>,
}
```

Success payload of `Provisioning.provision`.

**Fields**

- `settings_json`: Non-secret settings to store, as a JSON object keyed by setting keys
  listed in `\[provisioning\] outputs`; at most `maxProvisionSettingsBytes`.
- `secrets`: Credentials to seal; each key at most once.
- `summary`: Short lines for the setup screen ("Created bucket books"), at most
  `maxProvisionSummaryLines` of `maxProvisionSummaryLineBytes`. Never a
  credential.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RefreshCredentialsParams

```rust
pub struct RefreshCredentialsParams {
    pub account_id: String,
    pub credentials: Vec<u8>,
    pub source_config: ExtensibleConfig,
    pub refresh_within_ms: u64,
}
```

Params of `ContentSource.refreshCredentials`.

**Fields**

- `account_id`: Account whose sign-in to refresh.
- `credentials`: Decrypted credential blob for this account; never log it.
- `source_config`: The instance's settings as `application/json`.
- `refresh_within_ms`: Refresh when the access token expires within this many milliseconds
  (`0` refreshes only an expired token; the largest value always
  refreshes).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RefreshCredentialsResult

```rust
pub struct RefreshCredentialsResult {
    pub refreshed_credentials: Option<Vec<u8>>,
    pub valid_until_unix_ms: Option<u64>,
}
```

Success payload of `ContentSource.refreshCredentials`.

**Fields**

- `refreshed_credentials`: The account's credentials after the refresh, as in
  `ScanPage.refreshedCredentials`; empty when nothing changed. At most
  `maxRefreshedCredentialBytes`.
  `None` when absent (wire zero value).
- `valid_until_unix_ms`: When the access token the guest now holds expires, UTC Unix
  milliseconds; absent when the store does not say.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DeprovisionRequest

```rust
pub struct DeprovisionRequest {
    pub grant: ProvisionGrant,
}
```

Arguments of `Provisioning.deprovision`.

**Fields**

- `grant`: The operator's grant, or kind `none` to use the stored secrets.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventPollParams

```rust
pub struct EventPollParams {
    pub ack_follows: bool,
}
```

Params of `RemoteLibrary.pollEvents`.

**Fields**

- `ack_follows`: The host calls `ackEvents` with every user it passes on, so the guest
  keeps returning a user until it is acknowledged. False from hosts that
  predate `ackEvents`: the guest then treats a returned user as delivered.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EventAckParams

```rust
pub struct EventAckParams {
    pub external_user_ids: Vec<String>,
}
```

Params of `RemoteLibrary.ackEvents`.

**Fields**

- `external_user_ids`: `ExternalUser.externalUserId` of each user the host passed on.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListeningSessionsParams

```rust
pub struct ListeningSessionsParams {
    pub cursor: String,
}
```

Params of `RemoteLibrary.listeningSessions`.

**Fields**

- `cursor`: The cursor of the last page the host stored, as the guest wrote it.
  Empty asks from the beginning of the history.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListeningSession

```rust
pub struct ListeningSession {
    pub session_id: String,
    pub external_user_id: String,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub started_at_unix_ms: u64,
    pub ended_at_unix_ms: u64,
    pub listened_seconds: f64,
}
```

One stretch of listening the remote library recorded.

**Fields**

- `session_id`: Provider-scoped session id. The host stores one session per id: the same
  id sent again replaces what was stored.
- `external_user_id`: Provider-scoped user id, as `ListeningProgress.externalUserId` names it.
- `asin`: Amazon ASIN when known.
  `None` when absent (wire zero value).
- `isbn`: ISBN when known. A session with no identifier the library holds is not
  stored.
  `None` when absent (wire zero value).
- `started_at_unix_ms`: When listening began, as unix milliseconds (UTC).
- `ended_at_unix_ms`: When it last moved on, as unix milliseconds (UTC); never before
  `startedAtUnixMs`.
- `listened_seconds`: Time spent listening in between, in seconds; pauses do not count.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ListeningSessionsResult

```rust
pub struct ListeningSessionsResult {
    pub items: Vec<ListeningSession>,
    pub cursor: String,
    pub more: bool,
}
```

Success payload of `RemoteLibrary.listeningSessions`.

**Fields**

- `items`: Sessions that are new or changed since the cursor; at most `maxListPage`.
- `cursor`: Opaque position after this page, at most `maxScalarBytes`. The host
  stores it once the page is written.
- `more`: True when the host should ask again now with the new cursor.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ObservabilityBatch

```rust
pub struct ObservabilityBatch {
    pub signal: ObservabilitySignal,
    pub encoding: ObservabilityEncoding,
    pub body: Vec<u8>,
    pub record_count: u32,
    pub attempt: u32,
    pub dropped_records: Option<u64>,
    pub temporality: MetricsTemporality,
    pub first_time_unix_nano: u64,
    pub last_time_unix_nano: u64,
}
```

One batch of one signal, handed to an `ObservabilityDestination`
handler.

**Fields**

- `signal`: Which signal the body carries; matches the handler called.
- `encoding`: How the body is encoded: the plugin's `\[observability\] encoding`.
- `body`: One OTLP export request (`ExportLogsServiceRequest`,
  `ExportTraceServiceRequest` or `ExportMetricsServiceRequest`) in
  `encoding`, or a records document for `records`, or for `tail` a JSON
  array of tail items whatever the encoding; already redacted. At most
  `maxObservabilityBatchBytes`.
- `record_count`: Log records, spans or metric data points in `body`.
- `attempt`: Which send of this batch this is: 1 for the first, higher on a retry.
- `dropped_records`: Records of this signal the host dropped for this destination since its
  previous batch (buffer full, record too large, batch given up); zero
  when none.
  `None` when absent (wire zero value).
- `temporality`: Temporality of the sums and histograms in a metrics batch; `cumulative`
  for logs and traces.
- `first_time_unix_nano`: Time of the batch's oldest record (a log's time, a span's start, a
  data point's time), in nanoseconds since the Unix epoch.
- `last_time_unix_nano`: Time of the batch's newest record, in nanoseconds since the Unix epoch.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityPartial

```rust
pub struct ObservabilityPartial {
    pub rejected_records: u64,
    pub message: Option<String>,
}
```

Some records of a batch were refused for good (OTLP partial success).

**Fields**

- `rejected_records`: Records the platform refused.
- `message`: The platform's reason, at most `maxObservabilityMessageBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityRetry

```rust
pub struct ObservabilityRetry {
    pub retry_after_ms: Option<u32>,
    pub message: Option<String>,
}
```

The platform asked for the batch again later.

**Fields**

- `retry_after_ms`: How long to wait first, in milliseconds (an HTTP `Retry-After`); zero
  when the platform did not say, and the host backs off on its own. At
  most `maxObservabilityRetryAfterMs`.
  `None` when absent (wire zero value).
- `message`: Why, at most `maxObservabilityMessageBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityQuery

```rust
pub struct ObservabilityQuery {
    pub sql: String,
    pub start_time_unix_nano: u64,
    pub end_time_unix_nano: u64,
    pub max_rows: u32,
    pub extra_rows: Vec<ObservabilityHotTable>,
    pub skip_keys: Vec<String>,
    pub paged_out_keys: Vec<String>,
}
```

One read-only query of a local store's logs, spans and metrics.

**Fields**

- `sql`: One SQL `SELECT` (or `WITH ... SELECT`) over the `logs`, `spans` and
  `metrics` tables, at most `maxObservabilityQuerySqlBytes`.
- `start_time_unix_nano`: Oldest record time the query reads, in nanoseconds since the Unix
  epoch; the store skips files wholly older.
- `end_time_unix_nano`: Record time the query reads up to (exclusive), in nanoseconds since the
  Unix epoch; the store skips files wholly newer.
- `max_rows`: Most rows to answer, 1 to `maxObservabilityQueryRows`.
- `extra_rows`: Rows other nodes' stores hold in memory (`hotRows` answers), read as
  part of their tables; at most `maxObservabilityQueryExtraTables`.
- `skip_keys`: Files the store skips because `extraRows` already holds their rows
  (other stores' page-outs in flight); at most
  `maxObservabilityQuerySkipKeys`.
- `paged_out_keys`: Files other nodes' stores wrote for this query instead of handing their
  rows over (`ObservabilityHotReply.pagedOutFiles`), spelled as there; at
  most `maxObservabilityQueryPagedOutKeys`. The store reads them after
  everything else and leaves out those that pass what one query may read,
  naming them in `ObservabilityRows.omittedKeys`, rather than refuse the
  query as it does for any other file.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityHotRequest

```rust
pub struct ObservabilityHotRequest {
    pub tables: Vec<String>,
    pub start_time_unix_nano: u64,
    pub end_time_unix_nano: u64,
    pub max_bytes: u32,
}
```

What `ObservabilityDestination.hotRows` asks a local store for.

**Fields**

- `tables`: Table names (`logs`, `spans`, `metrics`) whose rows to hand over.
- `start_time_unix_nano`: Oldest record time wanted, in nanoseconds since the Unix epoch.
- `end_time_unix_nano`: Record time wanted up to (exclusive), in nanoseconds since the Unix
  epoch; 0 for no end.
- `max_bytes`: Most bytes the answer may carry, Parquet and `skipKeys` together, at
  most `maxObservabilityHotRowsBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityHotTable

```rust
pub struct ObservabilityHotTable {
    pub table: String,
    pub parquet: Vec<u8>,
}
```

One table's rows, as one zstd-compressed Parquet file in the table's
columns.

**Fields**

- `table`: The table (`logs`, `spans` or `metrics`).
- `parquet`: The Parquet bytes.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityHotRows

```rust
pub struct ObservabilityHotRows {
    pub tables: Vec<ObservabilityHotTable>,
    pub skip_keys: Vec<String>,
}
```

The rows a store held in memory.

**Fields**

- `tables`: One entry per table that held rows in range.
- `skip_keys`: Keys of the store's files being written now, whose rows `tables`
  already holds; at most `maxObservabilityHotSkipKeys`, each 1 to 1,024
  visible ASCII bytes (no space, quote or backslash), and counted in
  `maxBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityPagedOutFiles

```rust
pub struct ObservabilityPagedOutFiles {
    pub keys: Vec<String>,
}
```

The files a store wrote its rows to for one query.

**Fields**

- `keys`: Their keys, at most `maxObservabilityHotSkipKeys`, each 1 to 1,024
  visible ASCII bytes (no space, quote or backslash), and together at
  most `maxBytes`. An `observabilityHotRowsAfter` mark names every file
  its writer wrote from a sequence number on. A file merged since is
  named by what named the files it covers.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityRows

```rust
pub struct ObservabilityRows {
    pub columns: Vec<String>,
    pub rows: Vec<u8>,
    pub truncated: bool,
    pub omitted_keys: Vec<String>,
}
```

The rows a query answered.

**Fields**

- `columns`: Column names in result order, at most `maxObservabilityQueryColumns`.
- `rows`: The rows as one UTF-8 JSON array of arrays, one value per column (a
  string, number, boolean or null), at most
  `maxObservabilityQueryReplyBytes`.
- `truncated`: Whether rows were left out (more matched than `maxRows`, or the rows
  did not fit `maxObservabilityQueryReplyBytes`).
- `omitted_keys`: The entries of `ObservabilityQuery.pagedOutKeys` whose files the store
  left out, wholly or in part, because the query would have read too
  much; the host names the nodes that wrote them partial.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonalFields

```rust
pub struct PersonalFields {
    pub position: bool,
    pub finished: bool,
    pub ratings: bool,
    pub review: bool,
    pub reading_status: bool,
    pub reading_dates: bool,
}
```

Which parts of an account holder's own state a call or capability covers.

**Fields**

- `position`: Listening position and runtime.
- `finished`: Finished flag.
- `ratings`: Overall, performance and story star ratings.
- `review`: Review title and text.
- `reading_status`: Reading status (want to read, reading, read, did not finish).
- `reading_dates`: The dates the account holder started and finished the title.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ReadPersonalStateParams

```rust
pub struct ReadPersonalStateParams {
    pub account_id: String,
    pub credential: AccountCredential,
    pub product_ids: Vec<String>,
    pub sync_token: String,
    pub cursor: String,
    pub fields: PersonalFields,
    pub titles: Vec<PersonalTitleRef>,
}
```

Params of `ContentSource.readPersonalState`.

**Fields**

- `account_id`: Account whose holder's state is read; always one of the plugin's
  connected accounts.
- `credential`: Host-loaded credential blob for `accountId`.
- `product_ids`: Store product ids, as the account's scan listed them; at most
  `maxPersonalStateBatch`. Empty asks for every title whose state changed
  since `syncToken` (all titles with any state when `syncToken` is empty).
- `sync_token`: Opaque token from the previous reply's `syncToken`; empty for a full
  read. Ignored when `productIds` is not empty.
- `cursor`: Opaque position from the previous reply's `nextCursor`; empty on the
  first page. At most `maxScanCursorBytes`.
- `fields`: The fields the host wants; the guest may leave the rest unknown.
- `titles`: For a store matched by identifiers (`PersonalMatch.identifiers`): the
  titles in `productIds`, in the same order, with their identifiers.
  Empty for a store matched by product id, except when the host asks
  whether wished titles are on its want-to-read list
  (`CatalogCapabilities.wantedTitles`): the account holds none of them,
  so `productIds` then holds the host's keys and not the store's ids.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonalStateEntry

```rust
pub struct PersonalStateEntry {
    pub product_id: String,
    pub position_ms: Option<u64>,
    pub position_changed_at_unix_ms: Option<u64>,
    pub runtime_ms: Option<u64>,
    pub finished: FinishedState,
    pub finished_changed_at_unix_ms: Option<u64>,
    pub rating_overall: Option<u32>,
    pub rating_performance: Option<u32>,
    pub rating_story: Option<u32>,
    pub ratings_changed_at_unix_ms: Option<u64>,
    pub review_title: Option<String>,
    pub review_text: Option<String>,
    pub review_changed_at_unix_ms: Option<u64>,
    pub rating_steps: Option<u32>,
    pub reading_status: ReadingStatus,
    pub reading_status_changed_at_unix_ms: Option<u64>,
    pub started_on: Option<String>,
    pub finished_on: Option<String>,
    pub reading_dates_changed_at_unix_ms: Option<u64>,
    pub store_ref: Option<String>,
}
```

One title's own state for the account holder on the store. Every change
time is unix milliseconds (UTC) when the store said when the value last
changed, and 0 when it did not (the host then treats a changed value as
changed when it read it).

**Fields**

- `product_id`: Store product id, as the account's scan listed it.
- `position_ms`: Listening position in milliseconds from the start; 0 with
  `positionChangedAtUnixMs` 0 means unknown.
  `None` when absent (wire zero value).
- `position_changed_at_unix_ms`: When the position last changed.
  `None` when absent (wire zero value).
- `runtime_ms`: The recording's runtime in milliseconds when known, so the host can
  check the position belongs to the same timeline.
  `None` when absent (wire zero value).
- `finished`: Finished flag.
- `finished_changed_at_unix_ms`: When the finished flag last changed.
  `None` when absent (wire zero value).
- `rating_overall`: Overall rating, 1 to 5 whole stars, for a store whose scale declares
  `RatingScale.dimensions` (any other store uses `ratingSteps`); 0 means
  unrated.
  `None` when absent (wire zero value).
- `rating_performance`: Performance (narration) rating, 1 to 5, only with
  `RatingScale.dimensions`; 0 means unrated.
  `None` when absent (wire zero value).
- `rating_story`: Story rating, 1 to 5, only with `RatingScale.dimensions`; 0 means
  unrated.
  `None` when absent (wire zero value).
- `ratings_changed_at_unix_ms`: When any rating last changed. Three ratings of 0 with this 0 read as
  not reported (the host keeps its own); send it with a cleared rating.
  `None` when absent (wire zero value).
- `review_title`: Review headline; at most `maxReviewTitleBytes`. Plain text.
  `None` when absent (wire zero value).
- `review_text`: Review body; at most `maxReviewTextBytes`. Plain text, never HTML.
  `None` when absent (wire zero value).
- `review_changed_at_unix_ms`: When the review last changed.
  `None` when absent (wire zero value).
- `rating_steps`: Overall rating in the store's declared `RatingScale` steps, for every
  store whose scale does not declare `dimensions`, whole stars included
  (a store that declares it uses `ratingOverall`, `ratingPerformance` and
  `ratingStory`); 0 means unrated. Shares `ratingsChangedAtUnixMs`.
  `None` when absent (wire zero value).
- `reading_status`: Reading status.
- `reading_status_changed_at_unix_ms`: When the reading status last changed.
  `None` when absent (wire zero value).
- `started_on`: The day the account holder started the title, `YYYY-MM-DD`; absent
  when not set.
  `None` when absent (wire zero value).
- `finished_on`: The day the account holder finished the title, `YYYY-MM-DD`; absent
  when not set.
  `None` when absent (wire zero value).
- `reading_dates_changed_at_unix_ms`: When either date last changed.
  `None` when absent (wire zero value).
- `store_ref`: The store's own reference for the title (for example its book id), for
  a title asked for by its identifiers: the host sends it back in
  `PersonalTitleRef.storeRef`. At most `maxPersonalStoreRefBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ReadPersonalStateResult

```rust
pub struct ReadPersonalStateResult {
    pub entries: Vec<PersonalStateEntry>,
    pub next_cursor: String,
    pub sync_token: String,
    pub refreshed_credentials: Option<Vec<u8>>,
}
```

Success payload of `ContentSource.readPersonalState`.

**Fields**

- `entries`: One entry per title with state; at most `maxPersonalStateBatch`. A title
  asked for by id with no state on the store may be left out.
- `next_cursor`: Opaque cursor for the next page; empty on the last page. At most
  `maxScanCursorBytes`.
- `sync_token`: Opaque token for the next delta read, returned on the last page of a
  delta or full read; empty when the store has none. At most
  `maxScanCursorBytes`.
- `refreshed_credentials`: New credentials when the guest refreshed the sign-in during the call;
  empty otherwise. At most `maxRefreshedCredentialBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListWantedTitlesParams

```rust
pub struct ListWantedTitlesParams {
    pub account_id: String,
    pub credential: AccountCredential,
    pub cursor: String,
}
```

Params of `ContentSource.listWantedTitles`.

**Fields**

- `account_id`: Account whose holder's list is read; always one of the plugin's
  connected accounts.
- `credential`: Host-loaded credential blob for `accountId`.
- `cursor`: Opaque position from the previous reply's `nextCursor`; empty on the
  first page. At most `maxScanCursorBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WantedTitle

```rust
pub struct WantedTitle {
    pub store_ref: String,
    pub title: String,
    pub authors: Vec<String>,
    pub identifiers: Vec<Identifier>,
    pub other_identifiers: Vec<Identifier>,
    pub cover_url: Option<String>,
}
```

One title the account holder wants to read, with what the host needs to
find it in the library or to wish for it.

**Fields**

- `store_ref`: The store's own reference for the title (for example its book id), the
  same on every read and unique in the list. At most
  `maxPersonalStoreRefBytes`.
- `title`: The title's name, never blank; at most `maxWantedTitleBytes`.
- `authors`: The authors' names, first author first; at most `maxWantedTitleAuthors`
  of `maxWantedTitleAuthorBytes` each.
- `identifiers`: Identifiers of the work itself and of its audiobook editions, the best
  first; at most `maxPersonalTitleIdentifiers`. A wish names the first
  ISBN and the first ASIN.
- `other_identifiers`: Identifiers of the work's other editions (print, ebook), used only to
  find the work in the library; at most `maxPersonalTitleIdentifiers`.
- `cover_url`: An `https` URL of the cover, when known; at most `maxWantedTitleBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WantedTitles

```rust
pub struct WantedTitles {
    pub titles: Vec<WantedTitle>,
    pub next_cursor: String,
    pub refreshed_credentials: Option<Vec<u8>>,
}
```

Success payload of `ContentSource.listWantedTitles`.

**Fields**

- `titles`: The page's titles, at most `maxWantedTitles`. Leave out a title that is
  no longer wanted; the whole list, over all pages, is what the account
  holder wants now.
- `next_cursor`: Opaque cursor for the next page; empty on the last page. At most
  `maxScanCursorBytes`.
- `refreshed_credentials`: New credentials when the guest refreshed the sign-in during the call;
  empty otherwise. At most `maxRefreshedCredentialBytes`.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonalStateChange

```rust
pub struct PersonalStateChange {
    pub fields: PersonalFields,
    pub entry: PersonalStateEntry,
}
```

One title's change in `ContentSource.writePersonalState`.

**Fields**

- `fields`: The fields to save; the others in `entry` are ignored. Only fields the
  store declares in `CatalogCapabilities.personalWrites`.
- `entry`: The values to save; `entry.productId` names the title. A rating of 0
  clears that rating; an empty review clears the review; a position of 0
  with a change time is a restart (the patron started the book over).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WritePersonalStateParams

```rust
pub struct WritePersonalStateParams {
    pub account_id: String,
    pub credential: AccountCredential,
    pub changes: Vec<PersonalStateChange>,
}
```

Params of `ContentSource.writePersonalState`.

**Fields**

- `account_id`: Account whose holder's state is saved.
- `credential`: Host-loaded credential blob for `accountId`.
- `changes`: The changes; at most `maxPersonalStateBatch`, one per product id.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### PersonalWriteOutcome

```rust
pub struct PersonalWriteOutcome {
    pub product_id: String,
    pub status: PersonalWriteStatus,
    pub code: Option<String>,
    pub message: Option<String>,
}
```

The outcome of one change of `ContentSource.writePersonalState`.

**Fields**

- `product_id`: Store product id of the change.
- `status`: What happened.
- `code`: `PluginErrorCode` wire string when refused or failed; empty when applied.
  `None` when absent (wire zero value).
- `message`: Human-readable reason; never a credential or the review text.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### WritePersonalStateResult

```rust
pub struct WritePersonalStateResult {
    pub outcomes: Vec<PersonalWriteOutcome>,
    pub refreshed_credentials: Option<Vec<u8>>,
    pub stop_code: Option<String>,
    pub stop_message: Option<String>,
    pub stop_retry_after_ms: Option<u64>,
}
```

Success payload of `ContentSource.writePersonalState`.

**Fields**

- `outcomes`: One outcome per change, in any order; a change left out is `unknown`.
- `refreshed_credentials`: New credentials when the guest refreshed the sign-in during the call;
  empty otherwise. At most `maxRefreshedCredentialBytes`.
  `None` when absent (wire zero value).
- `stop_code`: Why the store took no more changes part-way through the batch, as a
  `PluginErrorCode` wire string: `rate_limited` when it asked to slow
  down, `unauthorized` when it refused the sign-in. Empty when every
  change was tried. The outcomes still count; the host sends the changes
  that are neither applied nor refused again, after `stopRetryAfterMs` for
  `rate_limited`, and ends the sync for any other code. When nothing was
  saved, fail the call with the error instead.
  `None` when absent (wire zero value).
- `stop_message`: Human-readable reason for `stopCode`; never a credential.
  `None` when absent (wire zero value).
- `stop_retry_after_ms`: How long the store asked to be left alone, in milliseconds, with a
  `stopCode` of `rate_limited`; 0 when it did not say.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookSearch

```rust
pub struct BookSearch {
    pub query: Option<String>,
    pub for_patron: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.search`.

**Fields**

- `query`: Words of a title, author, narrator or series, at most
  `maxSearchTextBytes`; absent walks every book by title.
  `None` when absent (wire zero value).
- `for_patron`: Only what this patron may see; a patron that is disabled or does not
  exist is refused. Absent means everything in the library.
  `None` when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookSummary

```rust
pub struct BookSummary {
    pub work_id: String,
    pub kind: WorkKind,
    pub title: String,
    pub authors: Option<String>,
    pub series: Option<String>,
    pub series_position: Option<String>,
    pub length_minutes: Option<u64>,
    pub added_at_unix_ms: u64,
}
```

A book in a list.

**Fields**

- `work_id`: The library's work id.
- `kind`: Book or podcast.
- `title`: Its title.
- `authors`: Its authors, comma-separated.
  `None` when absent (wire zero value).
- `series`: The first series it is in.
  `None` when absent (wire zero value).
- `series_position`: Its place in `series`, as the store writes it.
  `None` when absent (wire zero value).
- `length_minutes`: Length of the longest edition held, in minutes.
  `None` when absent (wire zero value).
- `added_at_unix_ms`: When the library last got a copy of it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookPage

```rust
pub struct BookPage {
    pub books: Vec<BookSummary>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.search`.

**Fields**

- `books`: The books: the best matches first, or by title without a query.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookLookup

```rust
pub struct BookLookup {
    pub book: BookRef,
    pub for_patron: Option<String>,
}
```

Params of `Library.get`.

**Fields**

- `book`: The book.
- `for_patron`: Only what this patron may see; a patron that is disabled or does not
  exist is refused. Absent means everything in the library.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LibraryEdition

```rust
pub struct LibraryEdition {
    pub edition_id: String,
    pub title: String,
    pub media_kind: MediaKind,
    pub language: Option<String>,
    pub duration_minutes: Option<u64>,
    pub published_at: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub cover_url: Option<String>,
}
```

One edition of a book.

**Fields**

- `edition_id`: The library's edition id, as events carry it.
- `title`: Its title.
- `media_kind`: Audio, ebook or print.
- `language`: Language as a BCP 47 tag.
  `None` when absent (wire zero value).
- `duration_minutes`: Length in minutes.
  `None` when absent (wire zero value).
- `published_at`: When it was published, as the store writes it.
  `None` when absent (wire zero value).
- `asin`: Its Audible ASIN.
  `None` when absent (wire zero value).
- `isbn`: Its ISBN.
  `None` when absent (wire zero value).
- `cover_url`: The public `https` address of its cover, as the store or a metadata source
  gave it. It names no one, but whoever loads it is seen by that site.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LibraryName

```rust
pub struct LibraryName {
    pub kind: LibraryNameKind,
    pub id: String,
    pub name: String,
}
```

A series, author or narrator.

**Fields**

- `kind`: What it is.
- `id`: The library's id for it, as `ActivityFollowRef` takes it. A person has one
  id, whether they are named as an author or as a narrator.
- `name`: Its name.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### LibraryBook

```rust
pub struct LibraryBook {
    pub work_id: String,
    pub kind: WorkKind,
    pub title: String,
    pub description: Option<String>,
    pub series_position: Option<String>,
    pub genres: Vec<String>,
    pub names: Vec<LibraryName>,
    pub editions: Vec<LibraryEdition>,
    pub held: bool,
    pub library_url: Option<String>,
}
```

Success payload of `Library.get`.

**Fields**

- `work_id`: The library's work id.
- `kind`: Book or podcast.
- `title`: Its title.
- `description`: What it is about, plain text.
  `None` when absent (wire zero value).
- `series_position`: Its place in the first series of `names`, as the store writes it.
  `None` when absent (wire zero value).
- `genres`: Its genres, as the library names them.
- `names`: Its series, authors and narrators.
- `editions`: Its editions the library knows.
- `held`: Whether an account, a branch or a patron here has it. The library also
  knows books it does not have, such as one a patron wishes for.
- `library_url`: Public HTTPS book page for this patron, only on a visible holding.
  Contains no sign-in token. Absent without a public web app.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NameQuery

```rust
pub struct NameQuery {
    pub kind: LibraryNameKind,
    pub for_patron: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.names`.

**Fields**

- `kind`: Series, authors or narrators.
- `for_patron`: Only what this patron may see; a patron that is disabled or does not
  exist is refused. Absent means everything in the library.
  `None` when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### NamePage

```rust
pub struct NamePage {
    pub names: Vec<LibraryName>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.names`.

**Fields**

- `names`: The entries, by name.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadQuery

```rust
pub struct DownloadQuery {
    pub state: DownloadFilter,
    pub work_id: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.downloads`.

**Fields**

- `state`: Which states.
- `work_id`: Only the editions of this book.
  `None` when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadEntry

```rust
pub struct DownloadEntry {
    pub work_id: Option<String>,
    pub edition_id: String,
    pub title: String,
    pub state: DownloadState,
    pub changed_at_unix_ms: u64,
}
```

The download of one edition.

**Fields**

- `work_id`: The book; absent only while the edition moves between works.
  `None` when absent (wire zero value).
- `edition_id`: The edition.
- `title`: The edition's title.
- `state`: How far it is.
- `changed_at_unix_ms`: When that last changed.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadPage

```rust
pub struct DownloadPage {
    pub downloads: Vec<DownloadEntry>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.downloads`.

**Fields**

- `downloads`: The downloads, by edition id.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadAsk

```rust
pub struct DownloadAsk {
    pub book: BookRef,
    pub for_patron: Option<String>,
}
```

Params of `Library.requestDownload`.

**Fields**

- `book`: The book. For a work, the host takes an edition an account holds.
- `for_patron`: The patron who asks: only a book they may see, and only while their
  controls let them ask for books. Absent asks for the library itself.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadAsked

```rust
pub struct DownloadAsked {
    pub outcome: DownloadAskOutcome,
}
```

Success payload of `Library.requestDownload`.

**Fields**

- `outcome`: What came of it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HoldingQuery

```rust
pub struct HoldingQuery {
    pub work_id: Option<String>,
    pub patron_id: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.holdings`.

**Fields**

- `work_id`: Only holdings of this book.
  `None` when absent (wire zero value).
- `patron_id`: Only what this patron has. Needs `library.holdings.identity:read`.
  `None` when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HoldingEntry

```rust
pub struct HoldingEntry {
    pub patron_id: Option<String>,
    pub work_id: Option<String>,
    pub edition_id: String,
    pub plugin_key: String,
    pub downloadable: bool,
    pub added_at_unix_ms: u64,
}
```

That someone has an edition.

**Fields**

- `patron_id`: The patron who has it, or whose store account does; absent without
  `library.holdings.identity:read`, and for a copy of the library's own.
  `None` when absent (wire zero value).
- `work_id`: The book; absent only while the edition moves between works.
  `None` when absent (wire zero value).
- `edition_id`: The edition.
- `plugin_key`: Plugin key of the store it comes from.
- `downloadable`: Whether the store still lets the account download it; false for a copy
  without a store account, such as an upload.
- `added_at_unix_ms`: When the library learned of it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### HoldingPage

```rust
pub struct HoldingPage {
    pub holdings: Vec<HoldingEntry>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.holdings`.

**Fields**

- `holdings`: The holdings, in an order that says nothing about who they belong to.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FingerprintQuery

```rust
pub struct FingerprintQuery {
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.fingerprints`.

**Fields**

- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most copies to return, at most `maxActivityPage`; 0 means that many. A
  page can hold fewer while more follow.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### AudioFingerprint

```rust
pub struct AudioFingerprint {
    pub algorithm: String,
    pub digest: String,
    pub hashes: u32,
    pub duration_ms: u64,
}
```

The fingerprint of one audio file: what it sounds like, not its bytes. Two
files of the same recording have nearly the same one.

**Fields**

- `algorithm`: How it was made (`chromaprint-1`); fingerprints of different algorithms
  cannot be compared.
- `digest`: Lowercase hex SHA-256 of its bytes, which names it.
- `hashes`: Number of 32-bit hashes in it.
- `duration_ms`: Length of the audio it covers.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FingerprintedCopy

```rust
pub struct FingerprintedCopy {
    pub work_id: Option<String>,
    pub edition_id: String,
    pub identifiers: Vec<Identifier>,
    pub store: Option<String>,
    pub files: Vec<AudioFingerprint>,
    pub store_identifiers: Vec<Identifier>,
}
```

One stored copy of an edition's audio, every file of which has a
fingerprint.

**Fields**

- `work_id`: The book; absent only while the edition moves between works.
  `None` when absent (wire zero value).
- `edition_id`: The edition.
- `identifiers`: The edition's own identifiers, without those of its work.
- `store`: The store the copy was downloaded from, as its plugin's plain id
  (`libro`); absent for an upload or when the library does not know.
  `None` when absent (wire zero value).
- `files`: Its audio files in playing order, at most `maxFingerprintFiles`.
- `store_identifiers`: Those of `identifiers` that are the product id of the edition at the
  store this copy came from (`store`); empty when `store` is absent or it
  numbers its products with ids of its own. The rest may be another
  store's, or come from a lookup that found them by the title, so only
  these say for certain what the audio is a copy of.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FingerprintPage

```rust
pub struct FingerprintPage {
    pub copies: Vec<FingerprintedCopy>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.fingerprints`.

**Fields**

- `copies`: The copies, by edition id. Copies of one edition with the same
  fingerprints are listed once.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FingerprintRead

```rust
pub struct FingerprintRead {
    pub digest: String,
    pub offset: u32,
}
```

Params of `Library.fingerprint`.

**Fields**

- `digest`: `AudioFingerprint.digest`.
- `offset`: First byte to answer; one past the end answers none.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### FingerprintBytes

```rust
pub struct FingerprintBytes {
    pub bytes: Vec<u8>,
    pub size: u32,
}
```

Success payload of `Library.fingerprint`.

**Fields**

- `bytes`: At most `maxFingerprintReadBytes` of the fingerprint: a byte with the
  algorithm's number, then every hash in time order, big-endian. All of
  them hash to its digest.
- `size`: How long the whole fingerprint is.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListingQuery

```rust
pub struct ListingQuery {
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Library.listings`.

**Fields**

- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most listings to return, at most `maxActivityPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### EditionListing

```rust
pub struct EditionListing {
    pub work_id: Option<String>,
    pub edition_id: String,
    pub identifiers: Vec<Identifier>,
    pub source_package: Option<String>,
    pub media_kind: MediaKind,
    pub title: String,
    pub subtitle: Option<String>,
    pub authors: Vec<String>,
    pub narrators: Vec<String>,
    pub series: Vec<SeriesEntry>,
    pub publisher: Option<String>,
    pub published_at: Option<String>,
    pub length_minutes: Option<u64>,
    pub language: Option<String>,
    pub abridgement: Abridgement,
}
```

What one store says about an edition of a book. It says neither who holds
the edition nor when they got it.

**Fields**

- `work_id`: The book; absent only while the edition moves between works.
  `None` when absent (wire zero value).
- `edition_id`: The edition. An edition several stores sell has a listing of each, and one
  of each marketplace of a store.
- `identifiers`: The edition's identifiers this store gives. One the library may have from
  another store or a lookup is left out.
- `source_package`: The published package the store's plugin comes from:
  `bookclerk/<package>` for one Bookclerk ships, else `npm/<package>`,
  `cargo/<package>` or `pypi/<package>`. Absent for a plugin installed from
  a folder or from another registry, whose name says something about this
  library.
  `None` when absent (wire zero value).
- `media_kind`: Audio, ebook or print.
- `title`: Title as the store lists it.
- `subtitle`: Subtitle as the store lists it.
  `None` when absent (wire zero value).
- `authors`: Authors as the store credits them, in its order.
- `narrators`: Narrators as the store credits them, in its order.
- `series`: The series the store lists it in.
- `publisher`: Publisher or imprint.
  `None` when absent (wire zero value).
- `published_at`: When it was published, as the store writes it.
  `None` when absent (wire zero value).
- `length_minutes`: Length in minutes.
  `None` when absent (wire zero value).
- `language`: Language code as the store gives it.
  `None` when absent (wire zero value).
- `abridgement`: Whether the store marks it abridged.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ListingPage

```rust
pub struct ListingPage {
    pub listings: Vec<EditionListing>,
    pub cursor: Option<String>,
}
```

Success payload of `Library.listings`.

**Fields**

- `listings`: The listings, in an order that says nothing about them.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### StoreSearch

```rust
pub struct StoreSearch {
    pub query: String,
    pub for_patron: Option<String>,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Discover.search`.

**Fields**

- `query`: What to look for, 2 bytes to `maxSearchTextBytes`.
- `for_patron`: Only what this patron may see; a patron that is disabled or does not
  exist is refused. Absent means everything the stores answer.
  `None` when absent (wire zero value).
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxStoreBookPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### StoreListing

```rust
pub struct StoreListing {
    pub plugin_key: String,
    pub product_id: String,
}
```

A store's listing of a book, named as `BookRef` names one.

**Fields**

- `plugin_key`: Plugin key of the store.
- `product_id`: The store's id of the book.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### StoreBook

```rust
pub struct StoreBook {
    pub work_id: Option<String>,
    pub title: String,
    pub authors: Option<String>,
    pub narrators: Option<String>,
    pub series: Option<String>,
    pub series_position: Option<String>,
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub length_minutes: Option<u64>,
    pub listings: Vec<StoreListing>,
}
```

A book in the stores.

**Fields**

- `work_id`: The library's work id, when the library knows the book and the plugin
  has the scope `library.books:read`.
  `None` when absent (wire zero value).
- `title`: Its title.
- `authors`: Its authors, comma-separated.
  `None` when absent (wire zero value).
- `narrators`: Its narrators, comma-separated.
  `None` when absent (wire zero value).
- `series`: The first series it is in.
  `None` when absent (wire zero value).
- `series_position`: Its place in `series`, as the store writes it.
  `None` when absent (wire zero value).
- `asin`: Its Audible ASIN.
  `None` when absent (wire zero value).
- `isbn`: Its ISBN.
  `None` when absent (wire zero value).
- `length_minutes`: Length in minutes.
  `None` when absent (wire zero value).
- `listings`: The stores that list it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### StoreBookPage

```rust
pub struct StoreBookPage {
    pub books: Vec<StoreBook>,
    pub cursor: Option<String>,
}
```

Success payload of `Discover.search` and `Discover.shelf`.

**Fields**

- `books`: The books, the best first.
- `cursor`: Pass it to read the next page; absent on the last one.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ShelfInfo

```rust
pub struct ShelfInfo {
    pub shelf_id: String,
    pub title: String,
    pub books: u32,
}
```

One shelf recommended to a patron.

**Fields**

- `shelf_id`: Its id, as `ShelfQuery.shelfId` takes it.
- `title`: Its heading.
- `books`: How many books are on it.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ShelfList

```rust
pub struct ShelfList {
    pub shelves: Vec<ShelfInfo>,
}
```

Success payload of `Discover.shelves`.

**Fields**

- `shelves`: The shelves, in the order the patron sees them; empty while the library
  has not worked them out yet.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ShelfQuery

```rust
pub struct ShelfQuery {
    pub patron_id: String,
    pub shelf_id: String,
    pub cursor: Option<String>,
    pub limit: Option<u32>,
}
```

Params of `Discover.shelf`.

**Fields**

- `patron_id`: Whose shelf. A patron that is disabled or does not exist is refused.
- `shelf_id`: `ShelfInfo.shelfId` of the shelf.
- `cursor`: The page's cursor of the call before; absent starts over.
  `None` when absent (wire zero value).
- `limit`: Most entries to return, at most `maxStoreBookPage`; 0 means that many.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MatchBook

```rust
pub struct MatchBook {
    pub asin: Option<String>,
    pub isbn: Option<String>,
    pub title: String,
    pub authors: Option<String>,
    pub series: Option<String>,
    pub genres: Option<String>,
    pub description: Option<String>,
    pub format: Option<String>,
}
```

A book to match with a patron's taste, by what the plugin knows of it. The
more it says, the better the match: a title alone says little.

**Fields**

- `asin`: Its Audible ASIN.
  `None` when absent (wire zero value).
- `isbn`: Its ISBN.
  `None` when absent (wire zero value).
- `title`: Its title, never empty.
- `authors`: Its authors, comma-separated.
  `None` when absent (wire zero value).
- `series`: Its series, comma-separated.
  `None` when absent (wire zero value).
- `genres`: Its genres, comma-separated.
  `None` when absent (wire zero value).
- `description`: Its synopsis.
  `None` when absent (wire zero value).
- `format`: Selected edition format (audio, ebook or print). When supplied, only
  offers for this edition are returned.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### MatchQuery

```rust
pub struct MatchQuery {
    pub patron_id: String,
    pub books: Vec<MatchBook>,
    pub with_offers: bool,
    pub radar_limit: Option<u32>,
}
```

Params of `Discover.matches`.

**Fields**

- `patron_id`: Whose taste. A patron that is disabled or does not exist is refused.
- `books`: The books, 1 to `maxMatchBooks`, or 1 to `maxOfferBooks` with
  `withOffers`. Their text takes at most `maxMatchTextBytes` together.
- `with_offers`: Whether to look up where the patron can buy or hear each book, which asks
  the stores and takes some seconds.
- `radar_limit`: For a single book, request 1 to 6 taste axes for this patron alone.
  Omit for the match score alone. Requires library.books:read.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookOffer

```rust
pub struct BookOffer {
    pub plugin_key: String,
    pub price_cents: u32,
    pub currency: String,
    pub url: Option<String>,
    pub audience: Option<String>,
    pub credits: Option<u32>,
    pub observed_at: Option<String>,
}
```

Where a book is sold.

**Fields**

- `plugin_key`: Plugin key of the store.
- `price_cents`: What the patron pays there in minor units of `currency`, the member price
  where they have an account; 0 is free.
- `currency`: ISO 4217 code of the currency.
- `url`: The store's `https` page of the book.
  `None` when absent (wire zero value).
- `audience`: Who may pay this price: public or member. Absent on older hosts.
  `None` when absent (wire zero value).
- `credits`: Credits the store accepts for this edition for a linked member.
  Never the patron's balance. Absent without confirmed eligibility.
  `None` when absent (wire zero value).
- `observed_at`: When the store quoted this amount, in RFC 3339.
  `None` when absent (wire zero value).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookMatch

```rust
pub struct BookMatch {
    pub known: bool,
    pub percent: u32,
    pub held: bool,
    pub offers: Vec<BookOffer>,
    pub sample_url: Option<String>,
    pub library_url: Option<String>,
    pub discover_url: Option<String>,
    pub radar: Vec<BookRadarAxis>,
}
```

How one book goes with a patron.

**Fields**

- `known`: Whether `percent` is known. It is not without a taste of the patron's own
  or before the library could read the book's text.
- `percent`: How well the book goes with their taste, 0 to 100; 0 when not known.
- `held`: Whether the library has it where this patron can see it. Told by ASIN and
  ISBN alone, so `false` can also mean it is there as another edition.
- `offers`: Up to six quotes for the selected edition, or the best price alone
  without a selected format. Empty for holdings, without `withOffers`,
  when no store answered or when the patron may not see prices.
- `sample_url`: A store's public `https` address of an audio sample, when asked
  `withOffers`. Never a part of the library's own copy.
  `None` when absent (wire zero value).
- `library_url`: Public HTTPS book page for a visible holding. Requires library.books:read
  and a public web app. No sign-in token. For the asking patron only.
  `None` when absent (wire zero value).
- `discover_url`: Public HTTPS Discover page for a matching store edition the patron does
  not hold. Requires withOffers, library.books:read and a public web app.
  No sign-in token. For the asking patron only.
  `None` when absent (wire zero value).
- `radar`: Up to radarLimit taste axes comparing this book with the patron.
  Empty unless requested for a known score with library.books:read.
  Keep private to the asking patron.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookMatches

```rust
pub struct BookMatches {
    pub books: Vec<BookMatch>,
}
```

Success payload of `Discover.matches`.

**Fields**

- `books`: One for each book, in the order asked.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### BookRadarAxis

```rust
pub struct BookRadarAxis {
    pub name: String,
    pub share: u32,
    pub book_share: u32,
}
```

One dimension of a patron's taste compared with the matched book.

**Fields**

- `name`: Display label of 1 to 64 UTF-8 bytes without control characters.
- `share`: Patron's strength on this axis, from 0 to 1000.
- `book_share`: Book's strength on this axis, from 0 to 1000.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### Entrypoint

```rust
pub enum Entrypoint {
    Storefront,
    Storage,
    DatabaseAdapter,
    RemoteLibrary,
    Cli,
    Oidc,
    Metadata,
    MediaDownload,
    MetadataFiles,
    Notifier,
    Ingress,
    Ai,
    Provisioning,
    ObservabilityDestination,
}
```

Named entrypoint a plugin exports (Cloudflare Workers named-entrypoint
analogue). Each value is a capability the host calls over RPC; triggers on
the default entrypoint (`event`, `job`) are declared separately.

**Variants**

- `Storefront`: Storefront: login, scan, fetch, catalog search (`ContentSource`).
- `Storage`: Object storage destination (`Destination`).
- `DatabaseAdapter`: Library database adapter (`Database`).
- `RemoteLibrary`: Remote-library lifecycle: start/stop, scanLibrary, syncListening,
  pollEvents (`RemoteLibrary`).
- `Cli`: Guest CLI (`PluginCli.describe` / `PluginCli.invoke`).
- `Oidc`: OIDC bridge: relying-party client templates and `authenticateUser`.
- `Metadata`: Metadata provider: `lookup`, `search` and `chapters`
  (`MetadataProvider`).
- `MediaDownload`: Public media downloader: `downloadMedia` (`MediaDownloader`).
- `MetadataFiles`: Metadata file dialects: `parse` and `render` (`MetadataFiles`).
- `Notifier`: Notification delivery: `send` and `validateDestination` (`Notifier`).
- `Ingress`: Public address provider: `start`, `health` and `stop` (`Ingress`).
- `Ai`: Model serving: `models` and `run` (`AiModels`).
- `Provisioning`: Guided setup: `provision` and `deprovision` (`Provisioning`).
- `ObservabilityDestination`: Observability destination: `logs`, `traces` and `metrics`
  (`ObservabilityDestination`).

#### Entrypoint::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### Entrypoint::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<Entrypoint>`, `Hash`, `PartialEq`, `Serialize`

### PersonalMatch

```rust
pub enum PersonalMatch {
    Products,
    Identifiers,
}
```

How `readPersonalState` and `writePersonalState` name titles.

**Variants**

- `Products`: By the store product ids the account's scan listed.
- `Identifiers`: By the identifiers of the patron's titles in the library: the store
  holds no products for the account (a reading tracker such as
  Hardcover) and finds each title by ISBN, ASIN or its own id.

#### PersonalMatch::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### PersonalMatch::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<PersonalMatch>`, `Hash`, `PartialEq`, `Serialize`

### RatingScaleKind

```rust
pub enum RatingScaleKind {
    WholeStars,
    HalfStars,
    Points,
    Thumbs,
}
```

What kind of scale a store rates titles on.

**Variants**

- `WholeStars`: Whole stars: `PersonalStateEntry.ratingSteps` 1 to 5, or the three
  whole-star ratings when `RatingScale.dimensions` is set.
- `HalfStars`: Half stars: `PersonalStateEntry.ratingSteps` 1 to 10 is 0.5 to 5 stars.
- `Points`: Points: `ratingSteps` 1 to `RatingScale.steps` (2 to 100).
- `Thumbs`: Thumbs: `ratingSteps` 1 is a thumb down and `RatingScale.steps` (2 or
  3) a thumb up; 2 of 3 is neutral.

#### RatingScaleKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### RatingScaleKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<RatingScaleKind>`, `Hash`, `PartialEq`, `Serialize`

### ReadingStatus

```rust
pub enum ReadingStatus {
    Unknown,
    None,
    WantToRead,
    Reading,
    Read,
    DidNotFinish,
}
```

Where the account holder is with a title on a store that tracks reading.

**Variants**

- `Unknown`: The store did not say, or the field was not asked for.
- `None`: The title is on no shelf (never shelved, or taken off).
- `WantToRead`: Wants to read it.
- `Reading`: Reading or listening now.
- `Read`: Read it.
- `DidNotFinish`: Stopped without finishing.

#### ReadingStatus::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ReadingStatus::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ReadingStatus>`, `Hash`, `PartialEq`, `Serialize`

### PortalAuthMode

```rust
pub enum PortalAuthMode {
    Unspecified,
    Password,
    Oauth,
    None,
}
```

Portal Accounts connect mode for storefronts.

**Variants**

- `Unspecified`: Guest did not declare a mode; the host assumes password login.
- `Password`: Email / password login through the Accounts UI.
- `Oauth`: Browser sign-in through `loginStart`, `loginRequest` and
  `loginComplete`, served on the library's own origin (`SignInOffer`).
- `None`: No sign-in at all: a catalog-only storefront, such as one that only
  serves feeds. The Accounts page offers it no card and the portal
  sign-in routes refuse it. An account stored before the plugin turned
  to `none` is still revoked when it is removed.

#### PortalAuthMode::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### PortalAuthMode::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<PortalAuthMode>`, `Hash`, `PartialEq`, `Serialize`

### CliArgKind

```rust
pub enum CliArgKind {
    String,
    Bool,
    Int,
    Path,
}
```

Value kind for a `CliArgSpec`.

**Variants**

- `String`: Free-form string argument (default).
- `Bool`: Boolean flag ("true" / "false").
- `Int`: Integer argument.
- `Path`: Filesystem path argument.

#### CliArgKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CliArgKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CliArgKind>`, `Hash`, `PartialEq`, `Serialize`

### SignInFieldKind

```rust
pub enum SignInFieldKind {
    Username,
    Password,
    Choice,
    Hidden,
}
```

What a `SignInField` holds.

**Variants**

- `Username`: The account's user name or email address, which password managers fill.
- `Password`: The account's password, which password managers fill.
- `Choice`: One of the field's `options`.
- `Hidden`: A value the person does not see.

#### SignInFieldKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### SignInFieldKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<SignInFieldKind>`, `Hash`, `PartialEq`, `Serialize`

### WorkKind

```rust
pub enum WorkKind {
    Unspecified,
    Book,
    Podcast,
}
```

What family of creative work a record describes (FRBR work). Every record
names one: `unspecified` is refused by the host, so a guest that forgets
the field fails instead of silently describing a book. Whether a podcast
work is a show or an episode is structural, not a kind: an episode names
its show through `parentProductId`, a show names no parent.

**Variants**

- `Unspecified`: Not set; the host refuses the record.
- `Book`: A book: fiction or non-fiction, in any expression (read, narrated,
  dramatised, illustrated) and on any carrier.
- `Podcast`: A podcast: the show, or one episode of it when the record names a
  parent.

#### WorkKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### WorkKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<WorkKind>`, `Hash`, `PartialEq`, `Serialize`

### ExpressionKind

```rust
pub enum ExpressionKind {
    Unspecified,
    Text,
    Narration,
    Dramatisation,
    Graphic,
    OriginalAudio,
}
```

How a work is realised (FRBR expression): the kind of content you get,
independent of the carrier. A translation is not a kind: the expression's
language and its translator credits say it. `unspecified` is refused.

**Variants**

- `Unspecified`: Not set; the host refuses the record.
- `Text`: The written text, as sold in print and ebook editions.
- `Narration`: A reading of the text by one or more narrators.
- `Dramatisation`: A full-cast dramatisation or performance of the work.
- `Graphic`: Sequential art: comics, graphic novels, manga.
- `OriginalAudio`: Audio that is itself the first realisation rather than a reading of a
  text: podcast episodes, lectures, single-voice originals.

#### ExpressionKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ExpressionKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ExpressionKind>`, `Hash`, `PartialEq`, `Serialize`

### MediaKind

```rust
pub enum MediaKind {
    Unspecified,
    Audio,
    Ebook,
    Print,
}
```

Carrier of an edition (FRBR manifestation): what form you receive.
Whether the host acquires an edition depends on the storefront's
`MediaSupport.fetches` and what the host supports, not on this value
alone. `unspecified` is refused.

**Variants**

- `Unspecified`: Not set; the host refuses the record.
- `Audio`: Downloadable audio: audiobooks and podcast episodes.
- `Ebook`: A downloadable document: EPUB, PDF, CBZ and similar.
- `Print`: A printed edition.

#### MediaKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### MediaKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<MediaKind>`, `Hash`, `PartialEq`, `Serialize`

### IdentifierScheme

```rust
pub enum IdentifierScheme {
    Isbn,
    Asin,
    OpenLibraryEdition,
    OpenLibraryWork,
    HardcoverBook,
    HardcoverEdition,
    CatalogEdition,
    CatalogWork,
    SourceEdition,
    SourceWork,
}
```

Scheme of an external identifier. The scheme fixes whether the id names a
work or an edition, and whether it is strong (unique) or weak (shared).

**Variants**

- `Isbn`: ISBN-10 or ISBN-13 of an edition; weak, because one ISBN can sit on
  several editions. The host normalises it to ISBN-13.
- `Asin`: Amazon ASIN of an edition in one marketplace; strong.
- `OpenLibraryEdition`: OpenLibrary edition id (`OL…M`); strong.
- `OpenLibraryWork`: OpenLibrary work id (`OL…W`); names the work, not an edition.
- `HardcoverBook`: Hardcover book id (decimal); names the work, not an edition.
- `HardcoverEdition`: Hardcover edition id (decimal); strong.
- `CatalogEdition`: Global catalog id of an edition (`E` and 26 Crockford base32
  characters); strong.
- `CatalogWork`: Global catalog id of a work (`W` and 26 Crockford base32 characters);
  names the work, not an edition.
- `SourceEdition`: Any other source's id of an edition, as `label:value`
  (`librivox:47`); strong. The label is one the plugin declares under
  `\[source_ids\]`, so a new source needs no scheme of its own.
- `SourceWork`: Any other source's id of a work, as `label:value`; names the work, not
  an edition.

#### IdentifierScheme::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### IdentifierScheme::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<IdentifierScheme>`, `Hash`, `PartialEq`, `Serialize`

### CreditRole

```rust
pub enum CreditRole {
    Author,
    Narrator,
    Translator,
    Editor,
    Illustrator,
    Publisher,
    Host,
    Cast,
    Adaptor,
}
```

A contributor's responsibility for a work, expression or edition.

**Variants**

- `Author`: Wrote the work.
- `Narrator`: Reads the text in a narration.
- `Translator`: Translated the text.
- `Editor`: Edited the work or the edition.
- `Illustrator`: Illustrated the work or the edition.
- `Publisher`: Published the edition.
- `Host`: Hosts a podcast show or episode.
- `Cast`: Performs a part in a dramatisation.
- `Adaptor`: Adapted the work into a dramatisation.

#### CreditRole::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CreditRole::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CreditRole>`, `Hash`, `PartialEq`, `Serialize`

### CreditLevel

```rust
pub enum CreditLevel {
    RoleDefault,
    Work,
    Expression,
    Edition,
}
```

Which level a credit attaches to. Ordinal 0 is the role's usual level, so
a guest sets this only when a credit departs from it.

**Variants**

- `RoleDefault`: The role's usual level: author and adaptor on the work; narrator,
  translator, host and cast on the expression; editor, illustrator and
  publisher on the edition.
- `Work`: The work.
- `Expression`: The expression.
- `Edition`: The edition.

#### CreditLevel::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CreditLevel::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CreditLevel>`, `Hash`, `PartialEq`, `Serialize`

### ScanEntitlement

```rust
pub enum ScanEntitlement {
    Unspecified,
    Purchase,
    Membership,
    Loan,
    Free,
}
```

On what terms an account holds a scanned title (`ScanBook.entitlement`).

**Variants**

- `Unspecified`: The storefront did not say; the host records a purchase.
- `Purchase`: Bought outright: the account keeps it.
- `Membership`: Included with a store membership while the title stays in the catalog
  and the membership lasts.
- `Loan`: Borrowed for a time.
- `Free`: Given away by the store.

#### ScanEntitlement::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ScanEntitlement::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ScanEntitlement>`, `Hash`, `PartialEq`, `Serialize`

### HoldingAccess

```rust
pub enum HoldingAccess {
    Unspecified,
    Available,
    Ended,
}
```

Whether an account can download or play a scanned title now
(`ScanBook.access`).

**Variants**

- `Unspecified`: The storefront did not say; the host treats the title as available.
- `Available`: The account can download and play the title now.
- `Ended`: The title stays in the account's library, but the store does not let
  the account download or play it now.

#### HoldingAccess::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### HoldingAccess::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<HoldingAccess>`, `Hash`, `PartialEq`, `Serialize`

### FetchedFileRole

```rust
pub enum FetchedFileRole {
    Unspecified,
    Part,
    Whole,
    Cover,
    CatalogRecord,
    Annotations,
    Archive,
    CompanionPdf,
}
```

What one fetched file is to the edition it belongs to.

**Variants**

- `Unspecified`: Not set; the host refuses a file without a role.
- `Part`: One ordered piece of the edition (an audio part or chapter file, one
  volume of a set). The host joins parts in list order.
- `Whole`: The whole edition in one file (an assembled M4B, an EPUB, a PDF).
- `Cover`: The edition's cover image.
- `CatalogRecord`: The store's own catalog record of the title, as JSON, when the host asked
  for it (`FetchOptions.saveMetadataJson`). The host stores it beside the
  audio as `<name>.metadata.json` and never parses it.
- `Annotations`: The account's clips, notes and bookmarks for the title, as JSON, when the
  host asked for them (`FetchOptions.downloadClipsBookmarks`). The host
  stores it beside the audio as `<name>.clips.json` and never parses it.
- `Archive`: A ZIP or tar archive of ordered parts, as the store hands it out. The
  host expands it in its confined media worker, under the fetch's byte
  budget, and the archive's audio entries, in entry-name order, become
  `part`s in its place (each titled by its file name without the
  extension). Other entries are dropped; an archive with no audio entry
  fails the fetch. Counts as a part: a reply may not also carry `whole`.
- `CompanionPdf`: The PDF the store sells with the title (maps, figures), when the host
  asked for it (`FetchOptions.downloadPdf`), at most one. The guest
  downloads it under its own network grant; the host never opens an
  address a guest names. Not the edition itself: a reply still needs a
  `part` or a `whole`. A body that fails, or that is no PDF, costs the
  title its PDF and nothing else, so list it last.

#### FetchedFileRole::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### FetchedFileRole::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<FetchedFileRole>`, `Hash`, `PartialEq`, `Serialize`

### ChapterKind

```rust
pub enum ChapterKind {
    Unknown,
    Chapters,
    Tracks,
}
```

What a storefront's chapter markers mark (`PlainFetch.chapterKind`).

**Variants**

- `Unknown`: The storefront does not say.
- `Chapters`: Literary chapters: what a listener would call the book's chapters.
- `Tracks`: Track or part boundaries: where the store cut its files, which need
  not fall on a chapter.

#### ChapterKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ChapterKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ChapterKind>`, `Hash`, `PartialEq`, `Serialize`

### CatalogSort

```rust
pub enum CatalogSort {
    Relevance,
    Popularity,
    Rating,
    Title,
    Author,
}
```

Catalog search ordering.

**Variants**

- `Relevance`: Storefront relevance ranking (default).
- `Popularity`: Most popular first.
- `Rating`: Highest rated first.
- `Title`: Alphabetical by title.
- `Author`: Alphabetical by author.

#### CatalogSort::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CatalogSort::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CatalogSort>`, `Hash`, `PartialEq`, `Serialize`

### CatalogField

```rust
pub enum CatalogField {
    Any,
    Author,
    Narrator,
    Series,
    Genre,
}
```

Catalog search facet restricting which field the query matches.

**Variants**

- `Any`: Match any field.
- `Author`: Match author names.
- `Narrator`: Match narrator names.
- `Series`: Match series names.
- `Genre`: Match genre / category labels.

#### CatalogField::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CatalogField::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CatalogField>`, `Hash`, `PartialEq`, `Serialize`

### PriceLookup

```rust
pub enum PriceLookup {
    Unspecified,
    Product,
    Isbn,
    Asin,
    Title,
}
```

How a purchase-hint query names the title to price.

**Variants**

- `Unspecified`: Any field may be used, strongest first (older hosts).
- `Product`: `productId` names the store's own product; answer for it alone.
- `Isbn`: `isbn` names the edition; answer for that exact ISBN or not found.
  Sent only to a store that declared `CatalogCapabilities.priceByIsbn`.
- `Asin`: `asin` names the edition; answer for that exact ASIN or not found.
  Sent only to a store that declared `CatalogCapabilities.priceByAsin`.
- `Title`: Search by `title` and `authors`, and return every priced listing the
  search matched in `PurchaseHintResult.records`, so the host can place
  each one in the library model and keep only the recording it asked for.

#### PriceLookup::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### PriceLookup::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<PriceLookup>`, `Hash`, `PartialEq`, `Serialize`

### Abridgement

```rust
pub enum Abridgement {
    Unknown,
    Unabridged,
    Abridged,
}
```

Whether an edition is abridged.

**Variants**

- `Unknown`: The storefront did not say.
- `Unabridged`: Unabridged edition.
- `Abridged`: Abridged edition.

#### Abridgement::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### Abridgement::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<Abridgement>`, `Hash`, `PartialEq`, `Serialize`

### CreditSale

```rust
pub enum CreditSale {
    Unknown,
    Accepted,
    Refused,
}
```

Whether a store sells an edition for its membership credits.

**Variants**

- `Unknown`: The storefront did not say, or has no credits.
- `Accepted`: The edition can be bought with credits.
- `Refused`: The store has credits, but does not take them for this edition.

#### CreditSale::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### CreditSale::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CreditSale>`, `Hash`, `PartialEq`, `Serialize`

### Explicitness

```rust
pub enum Explicitness {
    Unknown,
    Clean,
    Explicit,
}
```

Whether an edition is marked as explicit (adult) content. A patron scope
can hide explicit editions; `unknown` and `clean` editions stay visible.

**Variants**

- `Unknown`: The storefront or file did not say.
- `Clean`: Marked as not explicit.
- `Explicit`: Marked as explicit (adult) content.

#### Explicitness::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### Explicitness::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<Explicitness>`, `Hash`, `PartialEq`, `Serialize`

### FeedKind

```rust
pub enum FeedKind {
    Unspecified,
    Bestseller,
    Deals,
    Editorial,
    Award,
}
```

What kind of list a feed is, so the host can word and place its shelf.

**Variants**

- `Unspecified`: Not set; the host treats the feed as `editorial`.
- `Bestseller`: A sales chart: a bestseller list or a store's top sellers.
- `Deals`: Discounted or free books for a while.
- `Editorial`: Books picked by editors, staff or critics.
- `Award`: Books that won or were shortlisted for an award.

#### FeedKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### FeedKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<FeedKind>`, `Hash`, `PartialEq`, `Serialize`

### OfferedCodec

```rust
pub enum OfferedCodec {
    Unknown,
    Aac,
    Alac,
    Flac,
    Mp3,
    Opus,
    Vorbis,
    Eac3,
    Ac4,
}
```

Audio codec of a stream a store offers (`QualityOffer.codec`). Spelled as
the host's probed codecs are, so an offer compares with a held file.

**Variants**

- `Unknown`: The store did not say; the host never upgrades to an unknown codec.
- `Aac`: MPEG-4 AAC, lossy.
- `Alac`: Apple Lossless.
- `Flac`: FLAC, lossless.
- `Mp3`: MPEG audio layer III (or I / II), lossy.
- `Opus`: Opus, lossy.
- `Vorbis`: Vorbis, lossy.
- `Eac3`: Dolby Digital Plus (E-AC-3), lossy.
- `Ac4`: Dolby AC-4, lossy.

#### OfferedCodec::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### OfferedCodec::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<OfferedCodec>`, `Hash`, `PartialEq`, `Serialize`

### OfferedAacProfile

```rust
pub enum OfferedAacProfile {
    Unknown,
    Lc,
    He,
    HeV2,
    Xhe,
}
```

AAC profile of an offered AAC stream (`QualityOffer.aacProfile`).

**Variants**

- `Unknown`: Not AAC, or the store did not say.
- `Lc`: AAC-LC.
- `He`: HE-AAC (AAC-LC plus SBR).
- `HeV2`: HE-AAC v2 (SBR plus parametric stereo).
- `Xhe`: xHE-AAC (USAC).

#### OfferedAacProfile::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### OfferedAacProfile::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<OfferedAacProfile>`, `Hash`, `PartialEq`, `Serialize`

### InvocationPurpose

```rust
pub enum InvocationPurpose {
    Serve,
    Provision,
}
```

Why the host opens a plugin's entrypoints (`Invocation.purpose`).

**Variants**

- `Serve`: Ordinary work: every required setting is set.
- `Provision`: Guided setup (`Entrypoints.provisioning`): settings may be incomplete.

#### InvocationPurpose::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### InvocationPurpose::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<InvocationPurpose>`, `Hash`, `PartialEq`, `Serialize`

### PassageKind

```rust
pub enum PassageKind {
    Unspecified,
    Plot,
}
```

What a passage tells about its work.

**Variants**

- `Unspecified`: Not set; the host refuses the passage.
- `Plot`: A summary of what happens in the work: an article's plot or synopsis
  section.

#### PassageKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### PassageKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<PassageKind>`, `Hash`, `PartialEq`, `Serialize`

### RemoteMedia

```rust
pub enum RemoteMedia {
    Image,
    Audio,
}
```

The kind of public media `MediaDownloader.downloadMedia` downloads.

**Variants**

- `Image`: Cover art or another image.
- `Audio`: A short audio sample of a book.

#### RemoteMedia::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### RemoteMedia::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<RemoteMedia>`, `Hash`, `PartialEq`, `Serialize`

### MetadataField

```rust
pub enum MetadataField {
    Title,
    Subtitle,
    Description,
    Publisher,
    PublishedAt,
    Language,
    Genres,
    Tags,
    Abridgement,
    ExpressionKind,
    Identifiers,
    Credits,
    Series,
    Chapters,
    Duration,
    Explicitness,
}
```

A field of a `MetadataFileRecord`. Dialects declare in the manifest which
fields their format carries; a parsed record lists the ones its file
states, and a render request lists the ones to write.

**Variants**

- `Title`: `MetadataFileRecord.title`.
- `Subtitle`: `MetadataFileRecord.subtitle`.
- `Description`: `MetadataFileRecord.description`.
- `Publisher`: `MetadataFileRecord.publisher`.
- `PublishedAt`: `MetadataFileRecord.publishedAt`.
- `Language`: `MetadataFileRecord.language`.
- `Genres`: `MetadataFileRecord.genres`.
- `Tags`: `MetadataFileRecord.tags`.
- `Abridgement`: `MetadataFileRecord.abridgement`.
- `ExpressionKind`: `MetadataFileRecord.expressionKind`.
- `Identifiers`: `MetadataFileRecord.identifiers`.
- `Credits`: `MetadataFileRecord.credits` in the roles `creditRoles` names.
- `Series`: `MetadataFileRecord.seriesEntries`.
- `Chapters`: `MetadataFileRecord.chapters`.
- `Duration`: `MetadataFileRecord.durationMs`.
- `Explicitness`: `MetadataFileRecord.explicitness`.

#### MetadataField::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### MetadataField::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<MetadataField>`, `Hash`, `PartialEq`, `Serialize`

### NotificationSeverity

```rust
pub enum NotificationSeverity {
    Info,
    Warning,
    Critical,
}
```

How urgent a notification is. Routing rules carry a minimum severity.

**Variants**

- `Info`: Informational.
- `Warning`: Needs attention soon.
- `Critical`: Needs attention now; ignores quiet hours for administrators.

#### NotificationSeverity::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotificationSeverity::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotificationSeverity>`, `Hash`, `PartialEq`, `Serialize`

### NotificationAudience

```rust
pub enum NotificationAudience {
    Operational,
    Patron,
    Account,
}
```

Who a notification type is for. The account audience is reserved to the
host; a plugin may declare only operational and patron types.

**Variants**

- `Operational`: Administrators and library channels.
- `Patron`: One patron, under their own preferences.
- `Account`: Account mail and security notices; host-only.

#### NotificationAudience::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotificationAudience::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotificationAudience>`, `Hash`, `PartialEq`, `Serialize`

### NotificationAlertAction

```rust
pub enum NotificationAlertAction {
    None,
    Trigger,
    Resolve,
}
```

Lifecycle step of an alert, for services such as PagerDuty that open and
close incidents.

**Variants**

- `None`: Not an alert: a one-off message.
- `Trigger`: Open (or update) the alert named by `alertKey`.
- `Resolve`: Close the alert named by `alertKey`.

#### NotificationAlertAction::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotificationAlertAction::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotificationAlertAction>`, `Hash`, `PartialEq`, `Serialize`

### NotifyDestinationKind

```rust
pub enum NotifyDestinationKind {
    Channel,
    Personal,
}
```

Kind of destination a `Notifier` sends to.

**Variants**

- `Channel`: A library channel the instance itself is configured for (its settings
  hold the webhook or service key); `addressJson` is empty.
- `Personal`: One patron's own address on this instance (`addressJson`).

#### NotifyDestinationKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotifyDestinationKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotifyDestinationKind>`, `Hash`, `PartialEq`, `Serialize`

### NotifySendState

```rust
pub enum NotifySendState {
    Accepted,
    Delivered,
    Ambiguous,
    Deferred,
    Rejected,
}
```

How far a message, or one recipient's copy, got when `send` returned.

**Variants**

- `Accepted`: The service or relay took responsibility for it. Whether it arrives is
  not known yet; this is all SMTP can say.
- `Delivered`: The recipient's service itself has it (a chat post, a webhook receiver's
  `2xx`).
- `Ambiguous`: Everything was handed over but no answer came back, so it may or may not
  have been accepted. The host sends an operational or account message
  once more and a patron's not at all.
- `Deferred`: Not taken now; the host retries this recipient. Only in a
  `NotifyRecipientResult`: a whole send that must wait answers an error.
- `Rejected`: Refused for good. Only in a `NotifyRecipientResult`.

#### NotifySendState::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotifySendState::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotifySendState>`, `Hash`, `PartialEq`, `Serialize`

### NotifyReportKind

```rust
pub enum NotifyReportKind {
    Delivered,
    Delayed,
    Bounced,
    Complaint,
}
```

What a service reported about a message after it was accepted.

**Variants**

- `Delivered`: It reached the recipient's service.
- `Delayed`: Still trying, or a temporary bounce.
- `Bounced`: It was returned for good: the address does not take mail.
- `Complaint`: The recipient marked it as spam.

#### NotifyReportKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotifyReportKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotifyReportKind>`, `Hash`, `PartialEq`, `Serialize`

### NotifyCheckOutcome

```rust
pub enum NotifyCheckOutcome {
    Passed,
    Warning,
    Failed,
    Skipped,
}
```

How one deliverability check or piece of advice came out.

**Variants**

- `Passed`: Passed; nothing to change.
- `Warning`: Works, but could be better.
- `Failed`: Likely to land in spam or be refused; fix it first.
- `Skipped`: Not run: not set up, not approved, or the service did not answer.

#### NotifyCheckOutcome::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### NotifyCheckOutcome::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<NotifyCheckOutcome>`, `Hash`, `PartialEq`, `Serialize`

### AiTask

```rust
pub enum AiTask {
    TextEmbeddings,
    SpeechToText,
}
```

What a model does. A model has exactly one task, and the task fixes the
shape of `AiRunParams.input` and of the reply.

**Variants**

- `TextEmbeddings`: Turns each text into one vector; similar texts get nearby vectors.
- `SpeechToText`: Writes down the words spoken in a stretch of audio.

#### AiTask::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### AiTask::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<AiTask>`, `Hash`, `PartialEq`, `Serialize`

### AiTextRole

```rust
pub enum AiTextRole {
    Document,
    Query,
}
```

What a text is to an embedding model. Some models embed a search query
differently from the documents it is matched against.

**Variants**

- `Document`: Stored content: a description, a passage.
- `Query`: A search query matched against documents.

#### AiTextRole::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### AiTextRole::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<AiTextRole>`, `Hash`, `PartialEq`, `Serialize`

### ActivityKind

```rust
pub enum ActivityKind {
    Wish,
    Follow,
    Progress,
    ReadingStatus,
    Rating,
    Review,
}
```

What an `ACTIVITY` entry or change is about. Each kind belongs to one
consent scope.

**Variants**

- `Wish`: A wish for a book (`activity.wishlist`).
- `Follow`: A followed series or person (`activity.follows`).
- `Progress`: How far a patron is in an edition (`activity.progress`).
- `ReadingStatus`: The shelf a book is on, and whether it is finished (`activity.progress`).
- `Rating`: A patron's ratings of a book (`activity.ratings`).
- `Review`: That a patron reviewed a book (`activity.reviews`).

#### ActivityKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ActivityKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ActivityKind>`, `Hash`, `PartialEq`, `Serialize`

### ActivityFollowKind

```rust
pub enum ActivityFollowKind {
    Series,
    Person,
}
```

What a follow follows.

**Variants**

- `Series`: A series.
- `Person`: A person, for everything they write, host or read.

#### ActivityFollowKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ActivityFollowKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ActivityFollowKind>`, `Hash`, `PartialEq`, `Serialize`

### ActivityOutcome

```rust
pub enum ActivityOutcome {
    Saved,
    Unchanged,
    Outdated,
}
```

What came of a change.

**Variants**

- `Saved`: The library stored it and published its event.
- `Unchanged`: The library already held that value.
- `Outdated`: The library holds a newer change, which stays.

#### ActivityOutcome::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ActivityOutcome::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ActivityOutcome>`, `Hash`, `PartialEq`, `Serialize`

### LinkCodeKind

```rust
pub enum LinkCodeKind {
    Patron,
    Library,
}
```

Whom a link code is for.

**Variants**

- `Patron`: The patron who made it, to link an account elsewhere to them.
- `Library`: The library, made by an Administrator, to connect something the plugin
  serves for everyone, such as a chat server.

#### LinkCodeKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### LinkCodeKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<LinkCodeKind>`, `Hash`, `PartialEq`, `Serialize`

### ProvisionGrantKind

```rust
pub enum ProvisionGrantKind {
    None,
    ApiToken,
    OauthAccessToken,
}
```

What kind of grant the operator gave a guided setup (`ProvisionGrant`).

**Variants**

- `None`: No grant: `deprovision` uses the instance's stored secrets.
- `ApiToken`: An API token the operator created at the provider and pasted.
- `OauthAccessToken`: An OAuth access token from the provider's sign-in.

#### ProvisionGrantKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ProvisionGrantKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ProvisionGrantKind>`, `Hash`, `PartialEq`, `Serialize`

### ObservabilitySignal

```rust
pub enum ObservabilitySignal {
    Logs,
    Traces,
    Metrics,
    DataPoints,
    Tail,
}
```

One of the three observability signals, as Cloudflare Workers
Observability separates them.

**Variants**

- `Logs`: Log records: invocation logs, custom logs and errors.
- `Traces`: Spans from automatic instrumentation.
- `Metrics`: Metric data points: built-in metrics and custom metrics.
- `DataPoints`: Plugins' custom data points as written (`\[\[metrics.datasets\]\]`),
  unaggregated, for a local store (`\[observability\] store = true`).
- `Tail`: Finished units of work with the logs and exceptions recorded while
  they ran, for a tail consumer (Cloudflare's Tail Workers).

#### ObservabilitySignal::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ObservabilitySignal::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ObservabilitySignal>`, `Hash`, `PartialEq`, `Serialize`

### ObservabilityEncoding

```rust
pub enum ObservabilityEncoding {
    OtlpJson,
    OtlpProtobuf,
    Records,
}
```

How `ObservabilityBatch.body` is encoded.

**Variants**

- `OtlpJson`: OTLP/HTTP JSON (`application/json`), as Cloudflare destinations send.
- `OtlpProtobuf`: OTLP/HTTP binary protobuf (`application/x-protobuf`).
- `Records`: Bookclerk's records document (`application/json`), logs only: a
  `resource` object of string attributes and a `records` array, each
  record mirroring the OTLP log data model with plain JSON values, for
  destinations that speak another protocol (Loki, Splunk HEC, syslog,
  GELF). The SDKs parse it and format it for those protocols.

#### ObservabilityEncoding::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### ObservabilityEncoding::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<ObservabilityEncoding>`, `Hash`, `PartialEq`, `Serialize`

### MetricsTemporality

```rust
pub enum MetricsTemporality {
    Cumulative,
    Delta,
}
```

Aggregation temporality of the sums and histograms in a metrics batch.

**Variants**

- `Cumulative`: Totals since the process started.
- `Delta`: Totals since the previous collection.

#### MetricsTemporality::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### MetricsTemporality::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<MetricsTemporality>`, `Hash`, `PartialEq`, `Serialize`

### FinishedState

```rust
pub enum FinishedState {
    Unknown,
    Unfinished,
    Finished,
}
```

Whether the account holder marked a title finished on the store.

**Variants**

- `Unknown`: The store did not say, or the field was not asked for.
- `Unfinished`: Not finished (never finished, or marked unfinished again).
- `Finished`: Finished.

#### FinishedState::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### FinishedState::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<FinishedState>`, `Hash`, `PartialEq`, `Serialize`

### PersonalWriteStatus

```rust
pub enum PersonalWriteStatus {
    Unknown,
    Applied,
    Refused,
    Failed,
}
```

What happened to one change of `ContentSource.writePersonalState`.

**Variants**

- `Unknown`: The store did not answer for this change; the host retries it later.
- `Applied`: The store saved every field of the change.
- `Refused`: The store refused the change (see `PersonalWriteOutcome.code`); the
  host does not resend it until the value changes again.
- `Failed`: The store failed for a reason that may pass (throttled, unavailable);
  the host retries it later.

#### PersonalWriteStatus::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### PersonalWriteStatus::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<PersonalWriteStatus>`, `Hash`, `PartialEq`, `Serialize`

### LibraryNameKind

```rust
pub enum LibraryNameKind {
    Series,
    Author,
    Narrator,
}
```

What a name of the library's books is the name of.

**Variants**

- `Series`: A series.
- `Author`: A person credited as an author, or as a podcast's host.
- `Narrator`: A person credited as a narrator.

#### LibraryNameKind::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### LibraryNameKind::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<LibraryNameKind>`, `Hash`, `PartialEq`, `Serialize`

### DownloadState

```rust
pub enum DownloadState {
    Queued,
    Downloading,
    Acquired,
    Failed,
}
```

How far the download of an edition is. A download just asked for shows once
its account's pace lets it start; until then the edition keeps the state of
the attempt before, or has none.

**Variants**

- `Queued`: Its turn has come and it waits for its files.
- `Downloading`: It is being downloaded.
- `Acquired`: Its files are in the library.
- `Failed`: The last attempt failed.

#### DownloadState::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### DownloadState::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<DownloadState>`, `Hash`, `PartialEq`, `Serialize`

### DownloadFilter

```rust
pub enum DownloadFilter {
    All,
    Queued,
    Downloading,
    Acquired,
    Failed,
}
```

Which downloads `Library.downloads` answers.

**Variants**

- `All`: Every edition a download was ever started for.
- `Queued`: Only `DownloadState.queued`.
- `Downloading`: Only `DownloadState.downloading`.
- `Acquired`: Only `DownloadState.acquired`.
- `Failed`: Only `DownloadState.failed`.

#### DownloadFilter::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### DownloadFilter::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<DownloadFilter>`, `Hash`, `PartialEq`, `Serialize`

### DownloadAskOutcome

```rust
pub enum DownloadAskOutcome {
    Queued,
    Unchanged,
}
```

What came of asking for a download.

**Variants**

- `Queued`: The download waits for its turn.
- `Unchanged`: The book is downloaded already, or its download was asked for before.

#### DownloadAskOutcome::wire_name

```rust
pub fn wire_name(self) -> &'static str
```

Wire name of this enumerant (matches the TypeScript / Python SDK literal).

#### DownloadAskOutcome::from_wire_name

```rust
pub fn from_wire_name(name: &str) -> Option<Self>
```

Parse a wire name; `None` for unknown strings.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<DownloadAskOutcome>`, `Hash`, `PartialEq`, `Serialize`

### QueueResult

```rust
pub enum QueueResult {
    Ack,
    Retry(QueueRetry),
}
```

Per-message outcome inside a `QueueConsumer.queue` batch reply.

**Variants**

- `Ack`: Handled; the host marks the message delivered.
- `Retry`: Redeliver later.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DataPointValue

```rust
pub enum DataPointValue {
    Null,
    Text(String),
    Bytes(Vec<u8>),
}
```

One blob or index of a `DataPoint`.

**Variants**

- `Null`: No value (JavaScript `null`).
- `Text`: A UTF-8 string.
- `Bytes`: Bytes (JavaScript `ArrayBuffer`).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ActivityChange

```rust
pub enum ActivityChange {
    AddWish(WishAdd),
    RemoveWish(BookRef),
    AddFollow(ActivityFollowRef),
    RemoveFollow(ActivityFollowRef),
    SetPosition(PositionSet),
    SetFinished(FinishedSet),
    SetReadingStatus(ReadingStatusSet),
    SetRating(RatingSet),
    RemoveRating(ActivityRemove),
    SetReview(ReviewSet),
    RemoveReview(ActivityRemove),
}
```

One change to what a patron does.

**Variants**

- `AddWish`: Wish for a book (`activity.wishlist:write`).
- `RemoveWish`: Stop wishing for a book (`activity.wishlist:write`).
- `AddFollow`: Follow a series or a person (`activity.follows:write`).
- `RemoveFollow`: Stop following one (`activity.follows:write`).
- `SetPosition`: Set how far the patron is (`activity.progress:write`).
- `SetFinished`: Mark a book finished or not (`activity.progress:write`).
- `SetReadingStatus`: Put a book on a shelf (`activity.progress:write`).
- `SetRating`: Rate a book (`activity.ratings:write`).
- `RemoveRating`: Remove the ratings of a book (`activity.ratings:write`).
- `SetReview`: Write a review (`activity.reviews:write`).
- `RemoveReview`: Remove a review (`activity.reviews:write`).

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### ActivityEntry

```rust
pub enum ActivityEntry {
    Wish(WishEntry),
    Follow(FollowEntry),
    Progress(ProgressEntry),
    ReadingStatus(ReadingStatusEntry),
    Rating(RatingEntry),
    Review(ReviewEntry),
}
```

One entry of an `ActivityPage`; its member matches the kind asked for.

**Variants**

- `Wish`: `ActivityKind.wish`.
- `Follow`: `ActivityKind.follow`.
- `Progress`: `ActivityKind.progress`.
- `ReadingStatus`: `ActivityKind.readingStatus`.
- `Rating`: `ActivityKind.rating`.
- `Review`: `ActivityKind.review`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `PartialEq`, `Serialize`

### SocketFrame

```rust
pub enum SocketFrame {
    Text(String),
    Binary(Vec<u8>),
}
```

One WebSocket message, or one chunk of a `tls://` stream (always
`binary`).

**Variants**

- `Text`: Text message, UTF-8.
- `Binary`: Binary message.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### SocketFrameMatch

```rust
pub enum SocketFrameMatch {
    Exact(SocketFrame),
    Json(String),
}
```

How the broker recognizes one incoming frame of at most
`maxSocketAutoResponseBytes`; a longer frame never matches.

**Variants**

- `Exact`: The same frame, byte for byte.
- `Json`: A JSON object, as text. A text frame matches when it is a JSON object
  whose top-level members include every member given here with an equal
  value, whatever else it holds: `{"type":"pong"}` matches
  `{"type":"pong","at":1700000000}`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### OriginConnected

```rust
pub enum OriginConnected {
    Socket(SocketInfo),
    Refused(OriginRefusal),
}
```

Success payload of `Origin.connect`.

**Variants**

- `Socket`: The library accepted the upgrade; the socket is open in
  `Bindings.sockets`. Its `protocol` is the subprotocol the library
  chose.
- `Refused`: The library answered without upgrading.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityOutcome

```rust
pub enum ObservabilityOutcome {
    Ok,
    Partial(ObservabilityPartial),
    Retry(ObservabilityRetry),
    Failed(String),
}
```

What became of one batch.

**Variants**

- `Ok`: The platform took every record.
- `Partial`: The platform took the batch but refused some records; never retried.
- `Retry`: The batch was not taken and may succeed later (OTLP 408, 429, 502,
  503, 504 or a network failure).
- `Failed`: The batch was refused for good; the reason, at most
  `maxObservabilityMessageBytes`.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### ObservabilityHotReply

```rust
pub enum ObservabilityHotReply {
    Rows(ObservabilityHotRows),
    PagedOut,
    Err(PluginError),
    PagedOutFiles(ObservabilityPagedOutFiles),
}
```

What `ObservabilityDestination.hotRows` answered.

**Variants**

- `Rows`: The rows in memory.
- `PagedOut`: The rows did not fit `maxBytes`, so the store wrote them to its
  files, where the asking store reads them like any other file. A store
  that can name those files answers `pagedOutFiles` instead.
- `Err`: Why the store could not answer (`unsupported` for a destination that
  is not a store).
- `PagedOutFiles`: As `pagedOut`, with the files named, so the asking store can leave
  them out when they pass what its query may read.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### RoundTripFailure

```rust
pub enum RoundTripFailure {
    Rejected(Error),
    Codec(String),
}
```

Why [`roundtrip_any_message`](#roundtrip_any_message) could not show `read(write(v)) == v`.

**Variants**

- `Rejected`: The input bytes did not decode; expected for arbitrary input and
  not a codec defect.
- `Codec`: A value that did decode failed to re-encode, to decode again, or
  came back different: a defect in a generated codec pair.

Implements: `Debug`, `From<Error>`

## Functions

### write_event_consumer_spec

```rust
pub fn write_event_consumer_spec(b: Builder<'_>, v: &EventConsumerSpec) -> Result<()>
```

Encode a [`EventConsumerSpec`](#eventconsumerspec) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_event_consumer_spec

```rust
pub fn read_event_consumer_spec(r: Reader<'_>) -> Result<EventConsumerSpec>
```

Decode a [`EventConsumerSpec`](#eventconsumerspec) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_plugin_capabilities

```rust
pub fn write_plugin_capabilities(b: Builder<'_>, v: &PluginCapabilities) -> Result<()>
```

Encode a [`PluginCapabilities`](#plugincapabilities) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_plugin_capabilities

```rust
pub fn read_plugin_capabilities(r: Reader<'_>) -> Result<PluginCapabilities>
```

Decode a [`PluginCapabilities`](#plugincapabilities) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_capabilities

```rust
pub fn write_catalog_capabilities(b: Builder<'_>, v: &CatalogCapabilities) -> Result<()>
```

Encode a [`CatalogCapabilities`](#catalogcapabilities) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_catalog_capabilities

```rust
pub fn read_catalog_capabilities(r: Reader<'_>) -> Result<CatalogCapabilities>
```

Decode a [`CatalogCapabilities`](#catalogcapabilities) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_rating_scale

```rust
pub fn write_rating_scale(b: Builder<'_>, v: &RatingScale) -> Result<()>
```

Encode a [`RatingScale`](#ratingscale) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_rating_scale

```rust
pub fn read_rating_scale(r: Reader<'_>) -> Result<RatingScale>
```

Decode a [`RatingScale`](#ratingscale) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_personal_title_ref

```rust
pub fn write_personal_title_ref(b: Builder<'_>, v: &PersonalTitleRef) -> Result<()>
```

Encode a [`PersonalTitleRef`](#personaltitleref) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_personal_title_ref

```rust
pub fn read_personal_title_ref(r: Reader<'_>) -> Result<PersonalTitleRef>
```

Decode a [`PersonalTitleRef`](#personaltitleref) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_brand

```rust
pub fn write_brand(b: Builder<'_>, v: &Brand) -> Result<()>
```

Encode a [`Brand`](#brand) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_brand

```rust
pub fn read_brand(r: Reader<'_>) -> Result<Brand>
```

Decode a [`Brand`](#brand) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_config_option

```rust
pub fn write_config_option(b: Builder<'_>, v: &ConfigOption) -> Result<()>
```

Encode a [`ConfigOption`](#configoption) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_config_option

```rust
pub fn read_config_option(r: Reader<'_>) -> Result<ConfigOption>
```

Decode a [`ConfigOption`](#configoption) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_config_option_value

```rust
pub fn write_config_option_value(b: Builder<'_>, v: &ConfigOptionValue) -> Result<()>
```

Encode a [`ConfigOptionValue`](#configoptionvalue) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_config_option_value

```rust
pub fn read_config_option_value(r: Reader<'_>) -> Result<ConfigOptionValue>
```

Decode a [`ConfigOptionValue`](#configoptionvalue) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_schema

```rust
pub fn write_cli_schema(b: Builder<'_>, v: &CliSchema) -> Result<()>
```

Encode a [`CliSchema`](#clischema) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_schema

```rust
pub fn read_cli_schema(r: Reader<'_>) -> Result<CliSchema>
```

Decode a [`CliSchema`](#clischema) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_command_spec

```rust
pub fn write_cli_command_spec(b: Builder<'_>, v: &CliCommandSpec) -> Result<()>
```

Encode a [`CliCommandSpec`](#clicommandspec) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_command_spec

```rust
pub fn read_cli_command_spec(r: Reader<'_>) -> Result<CliCommandSpec>
```

Decode a [`CliCommandSpec`](#clicommandspec) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_arg_spec

```rust
pub fn write_cli_arg_spec(b: Builder<'_>, v: &CliArgSpec) -> Result<()>
```

Encode a [`CliArgSpec`](#cliargspec) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_arg_spec

```rust
pub fn read_cli_arg_spec(r: Reader<'_>) -> Result<CliArgSpec>
```

Decode a [`CliArgSpec`](#cliargspec) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_arg

```rust
pub fn write_cli_arg(b: Builder<'_>, v: &CliArg) -> Result<()>
```

Encode a [`CliArg`](#cliarg) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_arg

```rust
pub fn read_cli_arg(r: Reader<'_>) -> Result<CliArg>
```

Decode a [`CliArg`](#cliarg) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_invoke_params

```rust
pub fn write_cli_invoke_params(b: Builder<'_>, v: &CliInvokeParams) -> Result<()>
```

Encode a [`CliInvokeParams`](#cliinvokeparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_invoke_params

```rust
pub fn read_cli_invoke_params(r: Reader<'_>) -> Result<CliInvokeParams>
```

Decode a [`CliInvokeParams`](#cliinvokeparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_invoke_result

```rust
pub fn write_cli_invoke_result(b: Builder<'_>, v: &CliInvokeResult) -> Result<()>
```

Encode a [`CliInvokeResult`](#cliinvokeresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_cli_invoke_result

```rust
pub fn read_cli_invoke_result(r: Reader<'_>) -> Result<CliInvokeResult>
```

Decode a [`CliInvokeResult`](#cliinvokeresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_cli_schema_reply

```rust
pub fn write_cli_schema_reply(
    b: Builder<'_>,
    v: &Result<CliSchema, PluginError>,
) -> Result<()>
```

Encode a `CliSchemaReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_cli_schema_reply

```rust
pub fn read_cli_schema_reply(r: Reader<'_>) -> Result<Result<CliSchema, PluginError>>
```

Decode a `CliSchemaReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_cli_invoke_reply

```rust
pub fn write_cli_invoke_reply(
    b: Builder<'_>,
    v: &Result<CliInvokeResult, PluginError>,
) -> Result<()>
```

Encode a `CliInvokeReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_cli_invoke_reply

```rust
pub fn read_cli_invoke_reply(
    r: Reader<'_>,
) -> Result<Result<CliInvokeResult, PluginError>>
```

Decode a `CliInvokeReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_database_adapter_config

```rust
pub fn write_database_adapter_config(
    b: Builder<'_>,
    v: &DatabaseAdapterConfig,
) -> Result<()>
```

Encode a [`DatabaseAdapterConfig`](#databaseadapterconfig) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_database_adapter_config

```rust
pub fn read_database_adapter_config(r: Reader<'_>) -> Result<DatabaseAdapterConfig>
```

Decode a [`DatabaseAdapterConfig`](#databaseadapterconfig) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_diagnose_result

```rust
pub fn write_diagnose_result(b: Builder<'_>, v: &DiagnoseResult) -> Result<()>
```

Encode a [`DiagnoseResult`](#diagnoseresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_diagnose_result

```rust
pub fn read_diagnose_result(r: Reader<'_>) -> Result<DiagnoseResult>
```

Decode a [`DiagnoseResult`](#diagnoseresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_diagnose_reply

```rust
pub fn write_diagnose_reply(
    b: Builder<'_>,
    v: &Result<DiagnoseResult, PluginError>,
) -> Result<()>
```

Encode a `DiagnoseReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_diagnose_reply

```rust
pub fn read_diagnose_reply(r: Reader<'_>) -> Result<Result<DiagnoseResult, PluginError>>
```

Decode a `DiagnoseReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_source_account

```rust
pub fn write_source_account(b: Builder<'_>, v: &SourceAccount) -> Result<()>
```

Encode a [`SourceAccount`](#sourceaccount) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_source_account

```rust
pub fn read_source_account(r: Reader<'_>) -> Result<SourceAccount>
```

Decode a [`SourceAccount`](#sourceaccount) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_login_params

```rust
pub fn write_login_params(b: Builder<'_>, v: &LoginParams) -> Result<()>
```

Encode a [`LoginParams`](#loginparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_login_params

```rust
pub fn read_login_params(r: Reader<'_>) -> Result<LoginParams>
```

Decode a [`LoginParams`](#loginparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_offer

```rust
pub fn write_sign_in_offer(b: Builder<'_>, v: &SignInOffer) -> Result<()>
```

Encode a [`SignInOffer`](#signinoffer) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_offer

```rust
pub fn read_sign_in_offer(r: Reader<'_>) -> Result<SignInOffer>
```

Decode a [`SignInOffer`](#signinoffer) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_request

```rust
pub fn write_sign_in_request(b: Builder<'_>, v: &SignInRequest) -> Result<()>
```

Encode a [`SignInRequest`](#signinrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_request

```rust
pub fn read_sign_in_request(r: Reader<'_>) -> Result<SignInRequest>
```

Decode a [`SignInRequest`](#signinrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_response

```rust
pub fn write_sign_in_response(b: Builder<'_>, v: &SignInResponse) -> Result<()>
```

Encode a [`SignInResponse`](#signinresponse) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_response

```rust
pub fn read_sign_in_response(r: Reader<'_>) -> Result<SignInResponse>
```

Decode a [`SignInResponse`](#signinresponse) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_form

```rust
pub fn write_sign_in_form(b: Builder<'_>, v: &SignInForm) -> Result<()>
```

Encode a [`SignInForm`](#signinform) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_form

```rust
pub fn read_sign_in_form(r: Reader<'_>) -> Result<SignInForm>
```

Decode a [`SignInForm`](#signinform) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_field

```rust
pub fn write_sign_in_field(b: Builder<'_>, v: &SignInField) -> Result<()>
```

Encode a [`SignInField`](#signinfield) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_field

```rust
pub fn read_sign_in_field(r: Reader<'_>) -> Result<SignInField>
```

Decode a [`SignInField`](#signinfield) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_field_option

```rust
pub fn write_sign_in_field_option(b: Builder<'_>, v: &SignInFieldOption) -> Result<()>
```

Encode a [`SignInFieldOption`](#signinfieldoption) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sign_in_field_option

```rust
pub fn read_sign_in_field_option(r: Reader<'_>) -> Result<SignInFieldOption>
```

Decode a [`SignInFieldOption`](#signinfieldoption) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sign_in_response_reply

```rust
pub fn write_sign_in_response_reply(
    b: Builder<'_>,
    v: &Result<SignInResponse, PluginError>,
) -> Result<()>
```

Encode a `SignInResponseReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_sign_in_response_reply

```rust
pub fn read_sign_in_response_reply(
    r: Reader<'_>,
) -> Result<Result<SignInResponse, PluginError>>
```

Decode a `SignInResponseReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_login_result

```rust
pub fn write_login_result(b: Builder<'_>, v: &LoginResult) -> Result<()>
```

Encode a [`LoginResult`](#loginresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_login_result

```rust
pub fn read_login_result(r: Reader<'_>) -> Result<LoginResult>
```

Decode a [`LoginResult`](#loginresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_login_start_result

```rust
pub fn write_login_start_result(b: Builder<'_>, v: &LoginStartResult) -> Result<()>
```

Encode a [`LoginStartResult`](#loginstartresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_login_start_result

```rust
pub fn read_login_start_result(r: Reader<'_>) -> Result<LoginStartResult>
```

Decode a [`LoginStartResult`](#loginstartresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_login_complete_params

```rust
pub fn write_login_complete_params(b: Builder<'_>, v: &LoginCompleteParams) -> Result<()>
```

Encode a [`LoginCompleteParams`](#logincompleteparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_login_complete_params

```rust
pub fn read_login_complete_params(r: Reader<'_>) -> Result<LoginCompleteParams>
```

Decode a [`LoginCompleteParams`](#logincompleteparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_login_reply

```rust
pub fn write_login_reply(
    b: Builder<'_>,
    v: &Result<LoginResult, PluginError>,
) -> Result<()>
```

Encode a `LoginReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_login_reply

```rust
pub fn read_login_reply(r: Reader<'_>) -> Result<Result<LoginResult, PluginError>>
```

Decode a `LoginReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_login_start_reply

```rust
pub fn write_login_start_reply(
    b: Builder<'_>,
    v: &Result<LoginStartResult, PluginError>,
) -> Result<()>
```

Encode a `LoginStartReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_login_start_reply

```rust
pub fn read_login_start_reply(
    r: Reader<'_>,
) -> Result<Result<LoginStartResult, PluginError>>
```

Decode a `LoginStartReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_account_credential

```rust
pub fn write_account_credential(b: Builder<'_>, v: &AccountCredential) -> Result<()>
```

Encode a [`AccountCredential`](#accountcredential) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_account_credential

```rust
pub fn read_account_credential(r: Reader<'_>) -> Result<AccountCredential>
```

Decode a [`AccountCredential`](#accountcredential) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_scan_params

```rust
pub fn write_scan_params(b: Builder<'_>, v: &ScanParams) -> Result<()>
```

Encode a [`ScanParams`](#scanparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_scan_params

```rust
pub fn read_scan_params(r: Reader<'_>) -> Result<ScanParams>
```

Decode a [`ScanParams`](#scanparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_media_support

```rust
pub fn write_media_support(b: Builder<'_>, v: &MediaSupport) -> Result<()>
```

Encode a [`MediaSupport`](#mediasupport) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_media_support

```rust
pub fn read_media_support(r: Reader<'_>) -> Result<MediaSupport>
```

Decode a [`MediaSupport`](#mediasupport) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_identifier

```rust
pub fn write_identifier(b: Builder<'_>, v: &Identifier) -> Result<()>
```

Encode a [`Identifier`](#identifier) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_identifier

```rust
pub fn read_identifier(r: Reader<'_>) -> Result<Identifier>
```

Decode a [`Identifier`](#identifier) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_credit

```rust
pub fn write_credit(b: Builder<'_>, v: &Credit) -> Result<()>
```

Encode a [`Credit`](#credit) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_credit

```rust
pub fn read_credit(r: Reader<'_>) -> Result<Credit>
```

Decode a [`Credit`](#credit) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_genre_label_piece

```rust
pub fn write_genre_label_piece(b: Builder<'_>, v: &GenreLabelPiece) -> Result<()>
```

Encode a [`GenreLabelPiece`](#genrelabelpiece) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_genre_label_piece

```rust
pub fn read_genre_label_piece(r: Reader<'_>) -> Result<GenreLabelPiece>
```

Decode a [`GenreLabelPiece`](#genrelabelpiece) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_genre_label

```rust
pub fn write_genre_label(b: Builder<'_>, v: &GenreLabel) -> Result<()>
```

Encode a [`GenreLabel`](#genrelabel) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_genre_label

```rust
pub fn read_genre_label(r: Reader<'_>) -> Result<GenreLabel>
```

Decode a [`GenreLabel`](#genrelabel) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_series_entry

```rust
pub fn write_series_entry(b: Builder<'_>, v: &SeriesEntry) -> Result<()>
```

Encode a [`SeriesEntry`](#seriesentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_series_entry

```rust
pub fn read_series_entry(r: Reader<'_>) -> Result<SeriesEntry>
```

Decode a [`SeriesEntry`](#seriesentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_scan_book

```rust
pub fn write_scan_book(b: Builder<'_>, v: &ScanBook) -> Result<()>
```

Encode a [`ScanBook`](#scanbook) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_scan_book

```rust
pub fn read_scan_book(r: Reader<'_>) -> Result<ScanBook>
```

Decode a [`ScanBook`](#scanbook) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_scan_page

```rust
pub fn write_scan_page(b: Builder<'_>, v: &ScanPage) -> Result<()>
```

Encode a [`ScanPage`](#scanpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_scan_page

```rust
pub fn read_scan_page(r: Reader<'_>) -> Result<ScanPage>
```

Decode a [`ScanPage`](#scanpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_scan_reply

```rust
pub fn write_scan_reply(b: Builder<'_>, v: &Result<ScanPage, PluginError>) -> Result<()>
```

Encode a `ScanReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_scan_reply

```rust
pub fn read_scan_reply(r: Reader<'_>) -> Result<Result<ScanPage, PluginError>>
```

Decode a `ScanReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_fetch_options

```rust
pub fn write_fetch_options(b: Builder<'_>, v: &FetchOptions) -> Result<()>
```

Encode a [`FetchOptions`](#fetchoptions) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fetch_options

```rust
pub fn read_fetch_options(r: Reader<'_>) -> Result<FetchOptions>
```

Decode a [`FetchOptions`](#fetchoptions) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fetch_title_params

```rust
pub fn write_fetch_title_params(b: Builder<'_>, v: &FetchTitleParams) -> Result<()>
```

Encode a [`FetchTitleParams`](#fetchtitleparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fetch_title_params

```rust
pub fn read_fetch_title_params(r: Reader<'_>) -> Result<FetchTitleParams>
```

Decode a [`FetchTitleParams`](#fetchtitleparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_account_permission_grant

```rust
pub fn write_account_permission_grant(
    b: Builder<'_>,
    v: &AccountPermissionGrant,
) -> Result<()>
```

Encode a [`AccountPermissionGrant`](#accountpermissiongrant) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_account_permission_grant

```rust
pub fn read_account_permission_grant(r: Reader<'_>) -> Result<AccountPermissionGrant>
```

Decode a [`AccountPermissionGrant`](#accountpermissiongrant) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fetch_resume

```rust
pub fn write_fetch_resume(b: Builder<'_>, v: &FetchResume) -> Result<()>
```

Encode a [`FetchResume`](#fetchresume) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fetch_resume

```rust
pub fn read_fetch_resume(r: Reader<'_>) -> Result<FetchResume>
```

Decode a [`FetchResume`](#fetchresume) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_chapter_marker

```rust
pub fn write_chapter_marker(b: Builder<'_>, v: &ChapterMarker) -> Result<()>
```

Encode a [`ChapterMarker`](#chaptermarker) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_chapter_marker

```rust
pub fn read_chapter_marker(r: Reader<'_>) -> Result<ChapterMarker>
```

Decode a [`ChapterMarker`](#chaptermarker) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_source_accounts

```rust
pub fn write_source_accounts(b: Builder<'_>, v: &SourceAccounts) -> Result<()>
```

Encode a [`SourceAccounts`](#sourceaccounts) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_source_accounts

```rust
pub fn read_source_accounts(r: Reader<'_>) -> Result<SourceAccounts>
```

Decode a [`SourceAccounts`](#sourceaccounts) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_source_accounts_reply

```rust
pub fn write_source_accounts_reply(
    b: Builder<'_>,
    v: &Result<SourceAccounts, PluginError>,
) -> Result<()>
```

Encode a `SourceAccountsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_source_accounts_reply

```rust
pub fn read_source_accounts_reply(
    r: Reader<'_>,
) -> Result<Result<SourceAccounts, PluginError>>
```

Decode a `SourceAccountsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_search_catalog_params

```rust
pub fn write_search_catalog_params(b: Builder<'_>, v: &SearchCatalogParams) -> Result<()>
```

Encode a [`SearchCatalogParams`](#searchcatalogparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_search_catalog_params

```rust
pub fn read_search_catalog_params(r: Reader<'_>) -> Result<SearchCatalogParams>
```

Decode a [`SearchCatalogParams`](#searchcatalogparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_expand_candidates_params

```rust
pub fn write_expand_candidates_params(
    b: Builder<'_>,
    v: &ExpandCandidatesParams,
) -> Result<()>
```

Encode a [`ExpandCandidatesParams`](#expandcandidatesparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_expand_candidates_params

```rust
pub fn read_expand_candidates_params(r: Reader<'_>) -> Result<ExpandCandidatesParams>
```

Decode a [`ExpandCandidatesParams`](#expandcandidatesparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_purchase_hint_params

```rust
pub fn write_purchase_hint_params(b: Builder<'_>, v: &PurchaseHintParams) -> Result<()>
```

Encode a [`PurchaseHintParams`](#purchasehintparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_purchase_hint_params

```rust
pub fn read_purchase_hint_params(r: Reader<'_>) -> Result<PurchaseHintParams>
```

Decode a [`PurchaseHintParams`](#purchasehintparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_list_deals_params

```rust
pub fn write_list_deals_params(b: Builder<'_>, v: &ListDealsParams) -> Result<()>
```

Encode a [`ListDealsParams`](#listdealsparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_list_deals_params

```rust
pub fn read_list_deals_params(r: Reader<'_>) -> Result<ListDealsParams>
```

Decode a [`ListDealsParams`](#listdealsparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_detail_params

```rust
pub fn write_catalog_detail_params(b: Builder<'_>, v: &CatalogDetailParams) -> Result<()>
```

Encode a [`CatalogDetailParams`](#catalogdetailparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_catalog_detail_params

```rust
pub fn read_catalog_detail_params(r: Reader<'_>) -> Result<CatalogDetailParams>
```

Decode a [`CatalogDetailParams`](#catalogdetailparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_revoke_account_params

```rust
pub fn write_revoke_account_params(b: Builder<'_>, v: &RevokeAccountParams) -> Result<()>
```

Encode a [`RevokeAccountParams`](#revokeaccountparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_revoke_account_params

```rust
pub fn read_revoke_account_params(r: Reader<'_>) -> Result<RevokeAccountParams>
```

Decode a [`RevokeAccountParams`](#revokeaccountparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_hit

```rust
pub fn write_catalog_hit(b: Builder<'_>, v: &CatalogHit) -> Result<()>
```

Encode a [`CatalogHit`](#cataloghit) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_catalog_hit

```rust
pub fn read_catalog_hit(r: Reader<'_>) -> Result<CatalogHit>
```

Decode a [`CatalogHit`](#cataloghit) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_hits

```rust
pub fn write_catalog_hits(b: Builder<'_>, v: &CatalogHits) -> Result<()>
```

Encode a [`CatalogHits`](#cataloghits) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_catalog_hits

```rust
pub fn read_catalog_hits(r: Reader<'_>) -> Result<CatalogHits>
```

Decode a [`CatalogHits`](#cataloghits) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_hits_reply

```rust
pub fn write_catalog_hits_reply(
    b: Builder<'_>,
    v: &Result<CatalogHits, PluginError>,
) -> Result<()>
```

Encode a `CatalogHitsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_catalog_hits_reply

```rust
pub fn read_catalog_hits_reply(r: Reader<'_>) -> Result<Result<CatalogHits, PluginError>>
```

Decode a `CatalogHitsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_catalog_detail

```rust
pub fn write_catalog_detail(b: Builder<'_>, v: &CatalogDetail) -> Result<()>
```

Encode a [`CatalogDetail`](#catalogdetail) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_catalog_detail

```rust
pub fn read_catalog_detail(r: Reader<'_>) -> Result<CatalogDetail>
```

Decode a [`CatalogDetail`](#catalogdetail) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_catalog_detail_reply

```rust
pub fn write_catalog_detail_reply(
    b: Builder<'_>,
    v: &Result<CatalogDetail, PluginError>,
) -> Result<()>
```

Encode a `CatalogDetailReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_catalog_detail_reply

```rust
pub fn read_catalog_detail_reply(
    r: Reader<'_>,
) -> Result<Result<CatalogDetail, PluginError>>
```

Decode a `CatalogDetailReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_list_series_params

```rust
pub fn write_list_series_params(b: Builder<'_>, v: &ListSeriesParams) -> Result<()>
```

Encode a [`ListSeriesParams`](#listseriesparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_list_series_params

```rust
pub fn read_list_series_params(r: Reader<'_>) -> Result<ListSeriesParams>
```

Decode a [`ListSeriesParams`](#listseriesparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_list_contributor_params

```rust
pub fn write_list_contributor_params(
    b: Builder<'_>,
    v: &ListContributorParams,
) -> Result<()>
```

Encode a [`ListContributorParams`](#listcontributorparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_list_contributor_params

```rust
pub fn read_list_contributor_params(r: Reader<'_>) -> Result<ListContributorParams>
```

Decode a [`ListContributorParams`](#listcontributorparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_entity_profile

```rust
pub fn write_entity_profile(b: Builder<'_>, v: &EntityProfile) -> Result<()>
```

Encode a [`EntityProfile`](#entityprofile) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_entity_profile

```rust
pub fn read_entity_profile(r: Reader<'_>) -> Result<EntityProfile>
```

Decode a [`EntityProfile`](#entityprofile) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_entity_listing

```rust
pub fn write_entity_listing(b: Builder<'_>, v: &EntityListing) -> Result<()>
```

Encode a [`EntityListing`](#entitylisting) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_entity_listing

```rust
pub fn read_entity_listing(r: Reader<'_>) -> Result<EntityListing>
```

Decode a [`EntityListing`](#entitylisting) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_entity_listing_reply

```rust
pub fn write_entity_listing_reply(
    b: Builder<'_>,
    v: &Result<EntityListing, PluginError>,
) -> Result<()>
```

Encode a `EntityListingReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_entity_listing_reply

```rust
pub fn read_entity_listing_reply(
    r: Reader<'_>,
) -> Result<Result<EntityListing, PluginError>>
```

Decode a `EntityListingReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_feed_attribution

```rust
pub fn write_feed_attribution(b: Builder<'_>, v: &FeedAttribution) -> Result<()>
```

Encode a [`FeedAttribution`](#feedattribution) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_feed_attribution

```rust
pub fn read_feed_attribution(r: Reader<'_>) -> Result<FeedAttribution>
```

Decode a [`FeedAttribution`](#feedattribution) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_descriptor

```rust
pub fn write_feed_descriptor(b: Builder<'_>, v: &FeedDescriptor) -> Result<()>
```

Encode a [`FeedDescriptor`](#feeddescriptor) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_feed_descriptor

```rust
pub fn read_feed_descriptor(r: Reader<'_>) -> Result<FeedDescriptor>
```

Decode a [`FeedDescriptor`](#feeddescriptor) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_list

```rust
pub fn write_feed_list(b: Builder<'_>, v: &FeedList) -> Result<()>
```

Encode a [`FeedList`](#feedlist) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_feed_list

```rust
pub fn read_feed_list(r: Reader<'_>) -> Result<FeedList>
```

Decode a [`FeedList`](#feedlist) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_list_reply

```rust
pub fn write_feed_list_reply(
    b: Builder<'_>,
    v: &Result<FeedList, PluginError>,
) -> Result<()>
```

Encode a `FeedListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_feed_list_reply

```rust
pub fn read_feed_list_reply(r: Reader<'_>) -> Result<Result<FeedList, PluginError>>
```

Decode a `FeedListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_read_feed_params

```rust
pub fn write_read_feed_params(b: Builder<'_>, v: &ReadFeedParams) -> Result<()>
```

Encode a [`ReadFeedParams`](#readfeedparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_read_feed_params

```rust
pub fn read_read_feed_params(r: Reader<'_>) -> Result<ReadFeedParams>
```

Decode a [`ReadFeedParams`](#readfeedparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_entry

```rust
pub fn write_feed_entry(b: Builder<'_>, v: &FeedEntry) -> Result<()>
```

Encode a [`FeedEntry`](#feedentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_feed_entry

```rust
pub fn read_feed_entry(r: Reader<'_>) -> Result<FeedEntry>
```

Decode a [`FeedEntry`](#feedentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_page

```rust
pub fn write_feed_page(b: Builder<'_>, v: &FeedPage) -> Result<()>
```

Encode a [`FeedPage`](#feedpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_feed_page

```rust
pub fn read_feed_page(r: Reader<'_>) -> Result<FeedPage>
```

Decode a [`FeedPage`](#feedpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_feed_page_reply

```rust
pub fn write_feed_page_reply(
    b: Builder<'_>,
    v: &Result<FeedPage, PluginError>,
) -> Result<()>
```

Encode a `FeedPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_feed_page_reply

```rust
pub fn read_feed_page_reply(r: Reader<'_>) -> Result<Result<FeedPage, PluginError>>
```

Decode a `FeedPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_purchase_hint

```rust
pub fn write_purchase_hint(b: Builder<'_>, v: &PurchaseHint) -> Result<()>
```

Encode a [`PurchaseHint`](#purchasehint) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_purchase_hint

```rust
pub fn read_purchase_hint(r: Reader<'_>) -> Result<PurchaseHint>
```

Decode a [`PurchaseHint`](#purchasehint) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_purchase_hint_result

```rust
pub fn write_purchase_hint_result(b: Builder<'_>, v: &PurchaseHintResult) -> Result<()>
```

Encode a [`PurchaseHintResult`](#purchasehintresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_purchase_hint_result

```rust
pub fn read_purchase_hint_result(r: Reader<'_>) -> Result<PurchaseHintResult>
```

Decode a [`PurchaseHintResult`](#purchasehintresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_priced_record

```rust
pub fn write_priced_record(b: Builder<'_>, v: &PricedRecord) -> Result<()>
```

Encode a [`PricedRecord`](#pricedrecord) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_priced_record

```rust
pub fn read_priced_record(r: Reader<'_>) -> Result<PricedRecord>
```

Decode a [`PricedRecord`](#pricedrecord) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_purchase_hint_reply

```rust
pub fn write_purchase_hint_reply(
    b: Builder<'_>,
    v: &Result<PurchaseHintResult, PluginError>,
) -> Result<()>
```

Encode a `PurchaseHintReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_purchase_hint_reply

```rust
pub fn read_purchase_hint_reply(
    r: Reader<'_>,
) -> Result<Result<PurchaseHintResult, PluginError>>
```

Decode a `PurchaseHintReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_purchase_hints_params

```rust
pub fn write_purchase_hints_params(b: Builder<'_>, v: &PurchaseHintsParams) -> Result<()>
```

Encode a [`PurchaseHintsParams`](#purchasehintsparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_purchase_hints_params

```rust
pub fn read_purchase_hints_params(r: Reader<'_>) -> Result<PurchaseHintsParams>
```

Decode a [`PurchaseHintsParams`](#purchasehintsparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_purchase_hints_result

```rust
pub fn write_purchase_hints_result(b: Builder<'_>, v: &PurchaseHintsResult) -> Result<()>
```

Encode a [`PurchaseHintsResult`](#purchasehintsresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_purchase_hints_result

```rust
pub fn read_purchase_hints_result(r: Reader<'_>) -> Result<PurchaseHintsResult>
```

Decode a [`PurchaseHintsResult`](#purchasehintsresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_purchase_hints_reply

```rust
pub fn write_purchase_hints_reply(
    b: Builder<'_>,
    v: &Result<PurchaseHintsResult, PluginError>,
) -> Result<()>
```

Encode a `PurchaseHintsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_purchase_hints_reply

```rust
pub fn read_purchase_hints_reply(
    r: Reader<'_>,
) -> Result<Result<PurchaseHintsResult, PluginError>>
```

Decode a `PurchaseHintsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_quality_offer

```rust
pub fn write_quality_offer(b: Builder<'_>, v: &QualityOffer) -> Result<()>
```

Encode a [`QualityOffer`](#qualityoffer) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_quality_offer

```rust
pub fn read_quality_offer(r: Reader<'_>) -> Result<QualityOffer>
```

Decode a [`QualityOffer`](#qualityoffer) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_quality_offers_params

```rust
pub fn write_quality_offers_params(b: Builder<'_>, v: &QualityOffersParams) -> Result<()>
```

Encode a [`QualityOffersParams`](#qualityoffersparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_quality_offers_params

```rust
pub fn read_quality_offers_params(r: Reader<'_>) -> Result<QualityOffersParams>
```

Decode a [`QualityOffersParams`](#qualityoffersparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_title_quality_offer

```rust
pub fn write_title_quality_offer(b: Builder<'_>, v: &TitleQualityOffer) -> Result<()>
```

Encode a [`TitleQualityOffer`](#titlequalityoffer) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_title_quality_offer

```rust
pub fn read_title_quality_offer(r: Reader<'_>) -> Result<TitleQualityOffer>
```

Decode a [`TitleQualityOffer`](#titlequalityoffer) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_quality_offers_result

```rust
pub fn write_quality_offers_result(b: Builder<'_>, v: &QualityOffersResult) -> Result<()>
```

Encode a [`QualityOffersResult`](#qualityoffersresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_quality_offers_result

```rust
pub fn read_quality_offers_result(r: Reader<'_>) -> Result<QualityOffersResult>
```

Decode a [`QualityOffersResult`](#qualityoffersresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_quality_offers_reply

```rust
pub fn write_quality_offers_reply(
    b: Builder<'_>,
    v: &Result<QualityOffersResult, PluginError>,
) -> Result<()>
```

Encode a `QualityOffersReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_quality_offers_reply

```rust
pub fn read_quality_offers_reply(
    r: Reader<'_>,
) -> Result<Result<QualityOffersResult, PluginError>>
```

Decode a `QualityOffersReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_scan_library_params

```rust
pub fn write_scan_library_params(b: Builder<'_>, v: &ScanLibraryParams) -> Result<()>
```

Encode a [`ScanLibraryParams`](#scanlibraryparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_scan_library_params

```rust
pub fn read_scan_library_params(r: Reader<'_>) -> Result<ScanLibraryParams>
```

Decode a [`ScanLibraryParams`](#scanlibraryparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_authenticate_user_params

```rust
pub fn write_authenticate_user_params(
    b: Builder<'_>,
    v: &AuthenticateUserParams,
) -> Result<()>
```

Encode a [`AuthenticateUserParams`](#authenticateuserparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_authenticate_user_params

```rust
pub fn read_authenticate_user_params(r: Reader<'_>) -> Result<AuthenticateUserParams>
```

Decode a [`AuthenticateUserParams`](#authenticateuserparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_external_user

```rust
pub fn write_external_user(b: Builder<'_>, v: &ExternalUser) -> Result<()>
```

Encode a [`ExternalUser`](#externaluser) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_external_user

```rust
pub fn read_external_user(r: Reader<'_>) -> Result<ExternalUser>
```

Decode a [`ExternalUser`](#externaluser) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_external_user_reply

```rust
pub fn write_external_user_reply(
    b: Builder<'_>,
    v: &Result<ExternalUser, PluginError>,
) -> Result<()>
```

Encode a `ExternalUserReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_external_user_reply

```rust
pub fn read_external_user_reply(
    r: Reader<'_>,
) -> Result<Result<ExternalUser, PluginError>>
```

Decode a `ExternalUserReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_event_poll_result

```rust
pub fn write_event_poll_result(b: Builder<'_>, v: &EventPollResult) -> Result<()>
```

Encode a [`EventPollResult`](#eventpollresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_event_poll_result

```rust
pub fn read_event_poll_result(r: Reader<'_>) -> Result<EventPollResult>
```

Decode a [`EventPollResult`](#eventpollresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_event_poll_reply

```rust
pub fn write_event_poll_reply(
    b: Builder<'_>,
    v: &Result<EventPollResult, PluginError>,
) -> Result<()>
```

Encode a `EventPollReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_event_poll_reply

```rust
pub fn read_event_poll_reply(
    r: Reader<'_>,
) -> Result<Result<EventPollResult, PluginError>>
```

Decode a `EventPollReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_listening_progress

```rust
pub fn write_listening_progress(b: Builder<'_>, v: &ListeningProgress) -> Result<()>
```

Encode a [`ListeningProgress`](#listeningprogress) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listening_progress

```rust
pub fn read_listening_progress(r: Reader<'_>) -> Result<ListeningProgress>
```

Decode a [`ListeningProgress`](#listeningprogress) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sync_listening_result

```rust
pub fn write_sync_listening_result(b: Builder<'_>, v: &SyncListeningResult) -> Result<()>
```

Encode a [`SyncListeningResult`](#synclisteningresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_sync_listening_result

```rust
pub fn read_sync_listening_result(r: Reader<'_>) -> Result<SyncListeningResult>
```

Decode a [`SyncListeningResult`](#synclisteningresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_sync_listening_reply

```rust
pub fn write_sync_listening_reply(
    b: Builder<'_>,
    v: &Result<SyncListeningResult, PluginError>,
) -> Result<()>
```

Encode a `SyncListeningReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_sync_listening_reply

```rust
pub fn read_sync_listening_reply(
    r: Reader<'_>,
) -> Result<Result<SyncListeningResult, PluginError>>
```

Decode a `SyncListeningReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_plugin_event

```rust
pub fn write_plugin_event(b: Builder<'_>, v: &PluginEvent) -> Result<()>
```

Encode a [`PluginEvent`](#pluginevent) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_plugin_event

```rust
pub fn read_plugin_event(r: Reader<'_>) -> Result<PluginEvent>
```

Decode a [`PluginEvent`](#pluginevent) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_publish_ok

```rust
pub fn write_publish_ok(b: Builder<'_>, v: &PublishOk) -> Result<()>
```

Encode a [`PublishOk`](#publishok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_publish_ok

```rust
pub fn read_publish_ok(r: Reader<'_>) -> Result<PublishOk>
```

Decode a [`PublishOk`](#publishok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_publish_reply

```rust
pub fn write_publish_reply(
    b: Builder<'_>,
    v: &Result<PublishOk, PluginError>,
) -> Result<()>
```

Encode a `PublishReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_publish_reply

```rust
pub fn read_publish_reply(r: Reader<'_>) -> Result<Result<PublishOk, PluginError>>
```

Decode a `PublishReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_invocation

```rust
pub fn write_invocation(b: Builder<'_>, v: &Invocation) -> Result<()>
```

Encode a [`Invocation`](#invocation) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_invocation

```rust
pub fn read_invocation(r: Reader<'_>) -> Result<Invocation>
```

Decode a [`Invocation`](#invocation) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_message

```rust
pub fn write_queue_message(b: Builder<'_>, v: &QueueMessage) -> Result<()>
```

Encode a [`QueueMessage`](#queuemessage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_message

```rust
pub fn read_queue_message(r: Reader<'_>) -> Result<QueueMessage>
```

Decode a [`QueueMessage`](#queuemessage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_batch

```rust
pub fn write_queue_batch(b: Builder<'_>, v: &QueueBatch) -> Result<()>
```

Encode a [`QueueBatch`](#queuebatch) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_batch

```rust
pub fn read_queue_batch(r: Reader<'_>) -> Result<QueueBatch>
```

Decode a [`QueueBatch`](#queuebatch) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_retry

```rust
pub fn write_queue_retry(b: Builder<'_>, v: &QueueRetry) -> Result<()>
```

Encode a [`QueueRetry`](#queueretry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_retry

```rust
pub fn read_queue_retry(r: Reader<'_>) -> Result<QueueRetry>
```

Decode a [`QueueRetry`](#queueretry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_result

```rust
pub fn write_queue_result(b: Builder<'_>, v: &QueueResult) -> Result<()>
```

Encode a `QueueResult` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_queue_result

```rust
pub fn read_queue_result(r: Reader<'_>) -> Result<QueueResult>
```

Decode a `QueueResult` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_queue_batch_ok

```rust
pub fn write_queue_batch_ok(b: Builder<'_>, v: &QueueBatchOk) -> Result<()>
```

Encode a [`QueueBatchOk`](#queuebatchok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_batch_ok

```rust
pub fn read_queue_batch_ok(r: Reader<'_>) -> Result<QueueBatchOk>
```

Decode a [`QueueBatchOk`](#queuebatchok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_batch_reply

```rust
pub fn write_queue_batch_reply(
    b: Builder<'_>,
    v: &Result<QueueBatchOk, PluginError>,
) -> Result<()>
```

Encode a `QueueBatchReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_queue_batch_reply

```rust
pub fn read_queue_batch_reply(r: Reader<'_>) -> Result<Result<QueueBatchOk, PluginError>>
```

Decode a `QueueBatchReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_queue_send_message

```rust
pub fn write_queue_send_message(b: Builder<'_>, v: &QueueSendMessage) -> Result<()>
```

Encode a [`QueueSendMessage`](#queuesendmessage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_send_message

```rust
pub fn read_queue_send_message(r: Reader<'_>) -> Result<QueueSendMessage>
```

Decode a [`QueueSendMessage`](#queuesendmessage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_send_ok

```rust
pub fn write_queue_send_ok(b: Builder<'_>, v: &QueueSendOk) -> Result<()>
```

Encode a [`QueueSendOk`](#queuesendok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_queue_send_ok

```rust
pub fn read_queue_send_ok(r: Reader<'_>) -> Result<QueueSendOk>
```

Decode a [`QueueSendOk`](#queuesendok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_queue_send_reply

```rust
pub fn write_queue_send_reply(
    b: Builder<'_>,
    v: &Result<QueueSendOk, PluginError>,
) -> Result<()>
```

Encode a `QueueSendReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_queue_send_reply

```rust
pub fn read_queue_send_reply(r: Reader<'_>) -> Result<Result<QueueSendOk, PluginError>>
```

Decode a `QueueSendReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_kv_put_options

```rust
pub fn write_kv_put_options(b: Builder<'_>, v: &KvPutOptions) -> Result<()>
```

Encode a [`KvPutOptions`](#kvputoptions) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_put_options

```rust
pub fn read_kv_put_options(r: Reader<'_>) -> Result<KvPutOptions>
```

Decode a [`KvPutOptions`](#kvputoptions) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_get_ok

```rust
pub fn write_kv_get_ok(b: Builder<'_>, v: &KvGetOk) -> Result<()>
```

Encode a [`KvGetOk`](#kvgetok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_get_ok

```rust
pub fn read_kv_get_ok(r: Reader<'_>) -> Result<KvGetOk>
```

Decode a [`KvGetOk`](#kvgetok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_get_reply

```rust
pub fn write_kv_get_reply(b: Builder<'_>, v: &Result<KvGetOk, PluginError>) -> Result<()>
```

Encode a `KvGetReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_kv_get_reply

```rust
pub fn read_kv_get_reply(r: Reader<'_>) -> Result<Result<KvGetOk, PluginError>>
```

Decode a `KvGetReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_kv_put_ok

```rust
pub fn write_kv_put_ok(b: Builder<'_>, v: &KvPutOk) -> Result<()>
```

Encode a [`KvPutOk`](#kvputok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_put_ok

```rust
pub fn read_kv_put_ok(r: Reader<'_>) -> Result<KvPutOk>
```

Decode a [`KvPutOk`](#kvputok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_delete_ok

```rust
pub fn write_kv_delete_ok(b: Builder<'_>, v: &KvDeleteOk) -> Result<()>
```

Encode a [`KvDeleteOk`](#kvdeleteok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_delete_ok

```rust
pub fn read_kv_delete_ok(r: Reader<'_>) -> Result<KvDeleteOk>
```

Decode a [`KvDeleteOk`](#kvdeleteok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_put_reply

```rust
pub fn write_kv_put_reply(b: Builder<'_>, v: &Result<KvPutOk, PluginError>) -> Result<()>
```

Encode a `KvPutReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_kv_put_reply

```rust
pub fn read_kv_put_reply(r: Reader<'_>) -> Result<Result<KvPutOk, PluginError>>
```

Decode a `KvPutReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_kv_delete_reply

```rust
pub fn write_kv_delete_reply(
    b: Builder<'_>,
    v: &Result<KvDeleteOk, PluginError>,
) -> Result<()>
```

Encode a `KvDeleteReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_kv_delete_reply

```rust
pub fn read_kv_delete_reply(r: Reader<'_>) -> Result<Result<KvDeleteOk, PluginError>>
```

Decode a `KvDeleteReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_kv_list_options

```rust
pub fn write_kv_list_options(b: Builder<'_>, v: &KvListOptions) -> Result<()>
```

Encode a [`KvListOptions`](#kvlistoptions) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_list_options

```rust
pub fn read_kv_list_options(r: Reader<'_>) -> Result<KvListOptions>
```

Decode a [`KvListOptions`](#kvlistoptions) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_list_key

```rust
pub fn write_kv_list_key(b: Builder<'_>, v: &KvListKey) -> Result<()>
```

Encode a [`KvListKey`](#kvlistkey) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_list_key

```rust
pub fn read_kv_list_key(r: Reader<'_>) -> Result<KvListKey>
```

Decode a [`KvListKey`](#kvlistkey) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_list_ok

```rust
pub fn write_kv_list_ok(b: Builder<'_>, v: &KvListOk) -> Result<()>
```

Encode a [`KvListOk`](#kvlistok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_kv_list_ok

```rust
pub fn read_kv_list_ok(r: Reader<'_>) -> Result<KvListOk>
```

Decode a [`KvListOk`](#kvlistok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_kv_list_reply

```rust
pub fn write_kv_list_reply(
    b: Builder<'_>,
    v: &Result<KvListOk, PluginError>,
) -> Result<()>
```

Encode a `KvListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_kv_list_reply

```rust
pub fn read_kv_list_reply(r: Reader<'_>) -> Result<Result<KvListOk, PluginError>>
```

Decode a `KvListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_scheduled_controller

```rust
pub fn write_scheduled_controller(b: Builder<'_>, v: &ScheduledController) -> Result<()>
```

Encode a [`ScheduledController`](#scheduledcontroller) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_scheduled_controller

```rust
pub fn read_scheduled_controller(r: Reader<'_>) -> Result<ScheduledController>
```

Decode a [`ScheduledController`](#scheduledcontroller) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_lookup_params

```rust
pub fn write_metadata_lookup_params(
    b: Builder<'_>,
    v: &MetadataLookupParams,
) -> Result<()>
```

Encode a [`MetadataLookupParams`](#metadatalookupparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_lookup_params

```rust
pub fn read_metadata_lookup_params(r: Reader<'_>) -> Result<MetadataLookupParams>
```

Decode a [`MetadataLookupParams`](#metadatalookupparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_search_params

```rust
pub fn write_metadata_search_params(
    b: Builder<'_>,
    v: &MetadataSearchParams,
) -> Result<()>
```

Encode a [`MetadataSearchParams`](#metadatasearchparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_search_params

```rust
pub fn read_metadata_search_params(r: Reader<'_>) -> Result<MetadataSearchParams>
```

Decode a [`MetadataSearchParams`](#metadatasearchparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_chapters_params

```rust
pub fn write_metadata_chapters_params(
    b: Builder<'_>,
    v: &MetadataChaptersParams,
) -> Result<()>
```

Encode a [`MetadataChaptersParams`](#metadatachaptersparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_chapters_params

```rust
pub fn read_metadata_chapters_params(r: Reader<'_>) -> Result<MetadataChaptersParams>
```

Decode a [`MetadataChaptersParams`](#metadatachaptersparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_record

```rust
pub fn write_metadata_record(b: Builder<'_>, v: &MetadataRecord) -> Result<()>
```

Encode a [`MetadataRecord`](#metadatarecord) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_record

```rust
pub fn read_metadata_record(r: Reader<'_>) -> Result<MetadataRecord>
```

Decode a [`MetadataRecord`](#metadatarecord) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_records

```rust
pub fn write_metadata_records(b: Builder<'_>, v: &MetadataRecords) -> Result<()>
```

Encode a [`MetadataRecords`](#metadatarecords) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_records

```rust
pub fn read_metadata_records(r: Reader<'_>) -> Result<MetadataRecords>
```

Decode a [`MetadataRecords`](#metadatarecords) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_records_reply

```rust
pub fn write_metadata_records_reply(
    b: Builder<'_>,
    v: &Result<MetadataRecords, PluginError>,
) -> Result<()>
```

Encode a `MetadataRecordsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_records_reply

```rust
pub fn read_metadata_records_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataRecords, PluginError>>
```

Decode a `MetadataRecordsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_metadata_chapter

```rust
pub fn write_metadata_chapter(b: Builder<'_>, v: &MetadataChapter) -> Result<()>
```

Encode a [`MetadataChapter`](#metadatachapter) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_chapter

```rust
pub fn read_metadata_chapter(r: Reader<'_>) -> Result<MetadataChapter>
```

Decode a [`MetadataChapter`](#metadatachapter) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_chapters

```rust
pub fn write_metadata_chapters(b: Builder<'_>, v: &MetadataChapters) -> Result<()>
```

Encode a [`MetadataChapters`](#metadatachapters) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_chapters

```rust
pub fn read_metadata_chapters(r: Reader<'_>) -> Result<MetadataChapters>
```

Decode a [`MetadataChapters`](#metadatachapters) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_chapters_reply

```rust
pub fn write_metadata_chapters_reply(
    b: Builder<'_>,
    v: &Result<MetadataChapters, PluginError>,
) -> Result<()>
```

Encode a `MetadataChaptersReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_chapters_reply

```rust
pub fn read_metadata_chapters_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataChapters, PluginError>>
```

Decode a `MetadataChaptersReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_metadata_editions_params

```rust
pub fn write_metadata_editions_params(
    b: Builder<'_>,
    v: &MetadataEditionsParams,
) -> Result<()>
```

Encode a [`MetadataEditionsParams`](#metadataeditionsparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_editions_params

```rust
pub fn read_metadata_editions_params(r: Reader<'_>) -> Result<MetadataEditionsParams>
```

Decode a [`MetadataEditionsParams`](#metadataeditionsparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_edition_group

```rust
pub fn write_metadata_edition_group(
    b: Builder<'_>,
    v: &MetadataEditionGroup,
) -> Result<()>
```

Encode a [`MetadataEditionGroup`](#metadataeditiongroup) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_edition_group

```rust
pub fn read_metadata_edition_group(r: Reader<'_>) -> Result<MetadataEditionGroup>
```

Decode a [`MetadataEditionGroup`](#metadataeditiongroup) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_editions

```rust
pub fn write_metadata_editions(b: Builder<'_>, v: &MetadataEditions) -> Result<()>
```

Encode a [`MetadataEditions`](#metadataeditions) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_editions

```rust
pub fn read_metadata_editions(r: Reader<'_>) -> Result<MetadataEditions>
```

Decode a [`MetadataEditions`](#metadataeditions) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_editions_reply

```rust
pub fn write_metadata_editions_reply(
    b: Builder<'_>,
    v: &Result<MetadataEditions, PluginError>,
) -> Result<()>
```

Encode a `MetadataEditionsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_editions_reply

```rust
pub fn read_metadata_editions_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataEditions, PluginError>>
```

Decode a `MetadataEditionsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_metadata_passages_params

```rust
pub fn write_metadata_passages_params(
    b: Builder<'_>,
    v: &MetadataPassagesParams,
) -> Result<()>
```

Encode a [`MetadataPassagesParams`](#metadatapassagesparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_passages_params

```rust
pub fn read_metadata_passages_params(r: Reader<'_>) -> Result<MetadataPassagesParams>
```

Decode a [`MetadataPassagesParams`](#metadatapassagesparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_passage

```rust
pub fn write_metadata_passage(b: Builder<'_>, v: &MetadataPassage) -> Result<()>
```

Encode a [`MetadataPassage`](#metadatapassage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_passage

```rust
pub fn read_metadata_passage(r: Reader<'_>) -> Result<MetadataPassage>
```

Decode a [`MetadataPassage`](#metadatapassage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_passages

```rust
pub fn write_metadata_passages(b: Builder<'_>, v: &MetadataPassages) -> Result<()>
```

Encode a [`MetadataPassages`](#metadatapassages) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_passages

```rust
pub fn read_metadata_passages(r: Reader<'_>) -> Result<MetadataPassages>
```

Decode a [`MetadataPassages`](#metadatapassages) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_passages_reply

```rust
pub fn write_metadata_passages_reply(
    b: Builder<'_>,
    v: &Result<MetadataPassages, PluginError>,
) -> Result<()>
```

Encode a `MetadataPassagesReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_passages_reply

```rust
pub fn read_metadata_passages_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataPassages, PluginError>>
```

Decode a `MetadataPassagesReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_person_id

```rust
pub fn write_person_id(b: Builder<'_>, v: &PersonId) -> Result<()>
```

Encode a [`PersonId`](#personid) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_person_id

```rust
pub fn read_person_id(r: Reader<'_>) -> Result<PersonId>
```

Decode a [`PersonId`](#personid) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_person_params

```rust
pub fn write_metadata_person_params(
    b: Builder<'_>,
    v: &MetadataPersonParams,
) -> Result<()>
```

Encode a [`MetadataPersonParams`](#metadatapersonparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_person_params

```rust
pub fn read_metadata_person_params(r: Reader<'_>) -> Result<MetadataPersonParams>
```

Decode a [`MetadataPersonParams`](#metadatapersonparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_person_biography

```rust
pub fn write_person_biography(b: Builder<'_>, v: &PersonBiography) -> Result<()>
```

Encode a [`PersonBiography`](#personbiography) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_person_biography

```rust
pub fn read_person_biography(r: Reader<'_>) -> Result<PersonBiography>
```

Decode a [`PersonBiography`](#personbiography) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_person_picture

```rust
pub fn write_person_picture(b: Builder<'_>, v: &PersonPicture) -> Result<()>
```

Encode a [`PersonPicture`](#personpicture) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_person_picture

```rust
pub fn read_person_picture(r: Reader<'_>) -> Result<PersonPicture>
```

Decode a [`PersonPicture`](#personpicture) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_person

```rust
pub fn write_metadata_person(b: Builder<'_>, v: &MetadataPerson) -> Result<()>
```

Encode a [`MetadataPerson`](#metadataperson) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_person

```rust
pub fn read_metadata_person(r: Reader<'_>) -> Result<MetadataPerson>
```

Decode a [`MetadataPerson`](#metadataperson) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_person_reply

```rust
pub fn write_metadata_person_reply(
    b: Builder<'_>,
    v: &Result<MetadataPerson, PluginError>,
) -> Result<()>
```

Encode a `MetadataPersonReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_person_reply

```rust
pub fn read_metadata_person_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataPerson, PluginError>>
```

Decode a `MetadataPersonReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_media_download_params

```rust
pub fn write_media_download_params(b: Builder<'_>, v: &MediaDownloadParams) -> Result<()>
```

Encode a [`MediaDownloadParams`](#mediadownloadparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_media_download_params

```rust
pub fn read_media_download_params(r: Reader<'_>) -> Result<MediaDownloadParams>
```

Decode a [`MediaDownloadParams`](#mediadownloadparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_condition

```rust
pub fn write_download_condition(b: Builder<'_>, v: &DownloadCondition) -> Result<()>
```

Encode a [`DownloadCondition`](#downloadcondition) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_condition

```rust
pub fn read_download_condition(r: Reader<'_>) -> Result<DownloadCondition>
```

Decode a [`DownloadCondition`](#downloadcondition) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_result

```rust
pub fn write_download_result(b: Builder<'_>, v: &DownloadResult) -> Result<()>
```

Encode a [`DownloadResult`](#downloadresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_result

```rust
pub fn read_download_result(r: Reader<'_>) -> Result<DownloadResult>
```

Decode a [`DownloadResult`](#downloadresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_results

```rust
pub fn write_download_results(b: Builder<'_>, v: &DownloadResults) -> Result<()>
```

Encode a [`DownloadResults`](#downloadresults) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_results

```rust
pub fn read_download_results(r: Reader<'_>) -> Result<DownloadResults>
```

Decode a [`DownloadResults`](#downloadresults) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_results_reply

```rust
pub fn write_download_results_reply(
    b: Builder<'_>,
    v: &Result<DownloadResults, PluginError>,
) -> Result<()>
```

Encode a `DownloadResultsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_download_results_reply

```rust
pub fn read_download_results_reply(
    r: Reader<'_>,
) -> Result<Result<DownloadResults, PluginError>>
```

Decode a `DownloadResultsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_metadata_file_record

```rust
pub fn write_metadata_file_record(b: Builder<'_>, v: &MetadataFileRecord) -> Result<()>
```

Encode a [`MetadataFileRecord`](#metadatafilerecord) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_file_record

```rust
pub fn read_metadata_file_record(r: Reader<'_>) -> Result<MetadataFileRecord>
```

Decode a [`MetadataFileRecord`](#metadatafilerecord) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_parse_params

```rust
pub fn write_metadata_file_parse_params(
    b: Builder<'_>,
    v: &MetadataFileParseParams,
) -> Result<()>
```

Encode a [`MetadataFileParseParams`](#metadatafileparseparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_file_parse_params

```rust
pub fn read_metadata_file_parse_params(r: Reader<'_>) -> Result<MetadataFileParseParams>
```

Decode a [`MetadataFileParseParams`](#metadatafileparseparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_parsed

```rust
pub fn write_metadata_file_parsed(b: Builder<'_>, v: &MetadataFileParsed) -> Result<()>
```

Encode a [`MetadataFileParsed`](#metadatafileparsed) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_file_parsed

```rust
pub fn read_metadata_file_parsed(r: Reader<'_>) -> Result<MetadataFileParsed>
```

Decode a [`MetadataFileParsed`](#metadatafileparsed) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_parse_reply

```rust
pub fn write_metadata_file_parse_reply(
    b: Builder<'_>,
    v: &Result<MetadataFileParsed, PluginError>,
) -> Result<()>
```

Encode a `MetadataFileParseReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_file_parse_reply

```rust
pub fn read_metadata_file_parse_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataFileParsed, PluginError>>
```

Decode a `MetadataFileParseReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_metadata_audio_file

```rust
pub fn write_metadata_audio_file(b: Builder<'_>, v: &MetadataAudioFile) -> Result<()>
```

Encode a [`MetadataAudioFile`](#metadataaudiofile) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_audio_file

```rust
pub fn read_metadata_audio_file(r: Reader<'_>) -> Result<MetadataAudioFile>
```

Decode a [`MetadataAudioFile`](#metadataaudiofile) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_render_params

```rust
pub fn write_metadata_file_render_params(
    b: Builder<'_>,
    v: &MetadataFileRenderParams,
) -> Result<()>
```

Encode a [`MetadataFileRenderParams`](#metadatafilerenderparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_file_render_params

```rust
pub fn read_metadata_file_render_params(r: Reader<'_>) -> Result<MetadataFileRenderParams>
```

Decode a [`MetadataFileRenderParams`](#metadatafilerenderparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_rendered

```rust
pub fn write_metadata_file_rendered(
    b: Builder<'_>,
    v: &MetadataFileRendered,
) -> Result<()>
```

Encode a [`MetadataFileRendered`](#metadatafilerendered) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_metadata_file_rendered

```rust
pub fn read_metadata_file_rendered(r: Reader<'_>) -> Result<MetadataFileRendered>
```

Decode a [`MetadataFileRendered`](#metadatafilerendered) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_metadata_file_render_reply

```rust
pub fn write_metadata_file_render_reply(
    b: Builder<'_>,
    v: &Result<MetadataFileRendered, PluginError>,
) -> Result<()>
```

Encode a `MetadataFileRenderReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_metadata_file_render_reply

```rust
pub fn read_metadata_file_render_reply(
    r: Reader<'_>,
) -> Result<Result<MetadataFileRendered, PluginError>>
```

Decode a `MetadataFileRenderReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_notification_field

```rust
pub fn write_notification_field(b: Builder<'_>, v: &NotificationField) -> Result<()>
```

Encode a [`NotificationField`](#notificationfield) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notification_field

```rust
pub fn read_notification_field(r: Reader<'_>) -> Result<NotificationField>
```

Decode a [`NotificationField`](#notificationfield) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notification_message

```rust
pub fn write_notification_message(b: Builder<'_>, v: &NotificationMessage) -> Result<()>
```

Encode a [`NotificationMessage`](#notificationmessage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notification_message

```rust
pub fn read_notification_message(r: Reader<'_>) -> Result<NotificationMessage>
```

Decode a [`NotificationMessage`](#notificationmessage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_destination

```rust
pub fn write_notify_destination(b: Builder<'_>, v: &NotifyDestination) -> Result<()>
```

Encode a [`NotifyDestination`](#notifydestination) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_destination

```rust
pub fn read_notify_destination(r: Reader<'_>) -> Result<NotifyDestination>
```

Decode a [`NotifyDestination`](#notifydestination) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_message_theme_logo

```rust
pub fn write_message_theme_logo(b: Builder<'_>, v: &MessageThemeLogo) -> Result<()>
```

Encode a [`MessageThemeLogo`](#messagethemelogo) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_message_theme_logo

```rust
pub fn read_message_theme_logo(r: Reader<'_>) -> Result<MessageThemeLogo>
```

Decode a [`MessageThemeLogo`](#messagethemelogo) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_message_theme

```rust
pub fn write_message_theme(b: Builder<'_>, v: &MessageTheme) -> Result<()>
```

Encode a [`MessageTheme`](#messagetheme) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_message_theme

```rust
pub fn read_message_theme(r: Reader<'_>) -> Result<MessageTheme>
```

Decode a [`MessageTheme`](#messagetheme) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_send_params

```rust
pub fn write_notify_send_params(b: Builder<'_>, v: &NotifySendParams) -> Result<()>
```

Encode a [`NotifySendParams`](#notifysendparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_send_params

```rust
pub fn read_notify_send_params(r: Reader<'_>) -> Result<NotifySendParams>
```

Decode a [`NotifySendParams`](#notifysendparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_recipient_result

```rust
pub fn write_notify_recipient_result(
    b: Builder<'_>,
    v: &NotifyRecipientResult,
) -> Result<()>
```

Encode a [`NotifyRecipientResult`](#notifyrecipientresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_recipient_result

```rust
pub fn read_notify_recipient_result(r: Reader<'_>) -> Result<NotifyRecipientResult>
```

Decode a [`NotifyRecipientResult`](#notifyrecipientresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_sent

```rust
pub fn write_notify_sent(b: Builder<'_>, v: &NotifySent) -> Result<()>
```

Encode a [`NotifySent`](#notifysent) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_sent

```rust
pub fn read_notify_sent(r: Reader<'_>) -> Result<NotifySent>
```

Decode a [`NotifySent`](#notifysent) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_delivery_report

```rust
pub fn write_notify_delivery_report(
    b: Builder<'_>,
    v: &NotifyDeliveryReport,
) -> Result<()>
```

Encode a [`NotifyDeliveryReport`](#notifydeliveryreport) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_delivery_report

```rust
pub fn read_notify_delivery_report(r: Reader<'_>) -> Result<NotifyDeliveryReport>
```

Decode a [`NotifyDeliveryReport`](#notifydeliveryreport) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_report_params

```rust
pub fn write_notify_report_params(b: Builder<'_>, v: &NotifyReportParams) -> Result<()>
```

Encode a [`NotifyReportParams`](#notifyreportparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_report_params

```rust
pub fn read_notify_report_params(r: Reader<'_>) -> Result<NotifyReportParams>
```

Decode a [`NotifyReportParams`](#notifyreportparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_reported

```rust
pub fn write_notify_reported(b: Builder<'_>, v: &NotifyReported) -> Result<()>
```

Encode a [`NotifyReported`](#notifyreported) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_reported

```rust
pub fn read_notify_reported(r: Reader<'_>) -> Result<NotifyReported>
```

Decode a [`NotifyReported`](#notifyreported) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_report_reply

```rust
pub fn write_notify_report_reply(
    b: Builder<'_>,
    v: &Result<NotifyReported, PluginError>,
) -> Result<()>
```

Encode a `NotifyReportReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_notify_report_reply

```rust
pub fn read_notify_report_reply(
    r: Reader<'_>,
) -> Result<Result<NotifyReported, PluginError>>
```

Decode a `NotifyReportReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_notify_send_reply

```rust
pub fn write_notify_send_reply(
    b: Builder<'_>,
    v: &Result<NotifySent, PluginError>,
) -> Result<()>
```

Encode a `NotifySendReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_notify_send_reply

```rust
pub fn read_notify_send_reply(r: Reader<'_>) -> Result<Result<NotifySent, PluginError>>
```

Decode a `NotifySendReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_notify_validate_params

```rust
pub fn write_notify_validate_params(
    b: Builder<'_>,
    v: &NotifyValidateParams,
) -> Result<()>
```

Encode a [`NotifyValidateParams`](#notifyvalidateparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_validate_params

```rust
pub fn read_notify_validate_params(r: Reader<'_>) -> Result<NotifyValidateParams>
```

Decode a [`NotifyValidateParams`](#notifyvalidateparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_validated

```rust
pub fn write_notify_validated(b: Builder<'_>, v: &NotifyValidated) -> Result<()>
```

Encode a [`NotifyValidated`](#notifyvalidated) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_validated

```rust
pub fn read_notify_validated(r: Reader<'_>) -> Result<NotifyValidated>
```

Decode a [`NotifyValidated`](#notifyvalidated) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_validate_reply

```rust
pub fn write_notify_validate_reply(
    b: Builder<'_>,
    v: &Result<NotifyValidated, PluginError>,
) -> Result<()>
```

Encode a `NotifyValidateReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_notify_validate_reply

```rust
pub fn read_notify_validate_reply(
    r: Reader<'_>,
) -> Result<Result<NotifyValidated, PluginError>>
```

Decode a `NotifyValidateReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_notify_deliverability_params

```rust
pub fn write_notify_deliverability_params(
    b: Builder<'_>,
    v: &NotifyDeliverabilityParams,
) -> Result<()>
```

Encode a [`NotifyDeliverabilityParams`](#notifydeliverabilityparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_deliverability_params

```rust
pub fn read_notify_deliverability_params(
    r: Reader<'_>,
) -> Result<NotifyDeliverabilityParams>
```

Decode a [`NotifyDeliverabilityParams`](#notifydeliverabilityparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_deliverability_check

```rust
pub fn write_notify_deliverability_check(
    b: Builder<'_>,
    v: &NotifyDeliverabilityCheck,
) -> Result<()>
```

Encode a [`NotifyDeliverabilityCheck`](#notifydeliverabilitycheck) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_deliverability_check

```rust
pub fn read_notify_deliverability_check(
    r: Reader<'_>,
) -> Result<NotifyDeliverabilityCheck>
```

Decode a [`NotifyDeliverabilityCheck`](#notifydeliverabilitycheck) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_deliverability_advice

```rust
pub fn write_notify_deliverability_advice(
    b: Builder<'_>,
    v: &NotifyDeliverabilityAdvice,
) -> Result<()>
```

Encode a [`NotifyDeliverabilityAdvice`](#notifydeliverabilityadvice) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_deliverability_advice

```rust
pub fn read_notify_deliverability_advice(
    r: Reader<'_>,
) -> Result<NotifyDeliverabilityAdvice>
```

Decode a [`NotifyDeliverabilityAdvice`](#notifydeliverabilityadvice) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_deliverability_report

```rust
pub fn write_notify_deliverability_report(
    b: Builder<'_>,
    v: &NotifyDeliverabilityReport,
) -> Result<()>
```

Encode a [`NotifyDeliverabilityReport`](#notifydeliverabilityreport) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_deliverability_report

```rust
pub fn read_notify_deliverability_report(
    r: Reader<'_>,
) -> Result<NotifyDeliverabilityReport>
```

Decode a [`NotifyDeliverabilityReport`](#notifydeliverabilityreport) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_deliverability_reply

```rust
pub fn write_notify_deliverability_reply(
    b: Builder<'_>,
    v: &Result<NotifyDeliverabilityReport, PluginError>,
) -> Result<()>
```

Encode a `NotifyDeliverabilityReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_notify_deliverability_reply

```rust
pub fn read_notify_deliverability_reply(
    r: Reader<'_>,
) -> Result<Result<NotifyDeliverabilityReport, PluginError>>
```

Decode a `NotifyDeliverabilityReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_notify_raise_params

```rust
pub fn write_notify_raise_params(b: Builder<'_>, v: &NotifyRaiseParams) -> Result<()>
```

Encode a [`NotifyRaiseParams`](#notifyraiseparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_raise_params

```rust
pub fn read_notify_raise_params(r: Reader<'_>) -> Result<NotifyRaiseParams>
```

Decode a [`NotifyRaiseParams`](#notifyraiseparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_raised

```rust
pub fn write_notify_raised(b: Builder<'_>, v: &NotifyRaised) -> Result<()>
```

Encode a [`NotifyRaised`](#notifyraised) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_notify_raised

```rust
pub fn read_notify_raised(r: Reader<'_>) -> Result<NotifyRaised>
```

Decode a [`NotifyRaised`](#notifyraised) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_notify_raise_reply

```rust
pub fn write_notify_raise_reply(
    b: Builder<'_>,
    v: &Result<NotifyRaised, PluginError>,
) -> Result<()>
```

Encode a `NotifyRaiseReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_notify_raise_reply

```rust
pub fn read_notify_raise_reply(r: Reader<'_>) -> Result<Result<NotifyRaised, PluginError>>
```

Decode a `NotifyRaiseReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_data_point

```rust
pub fn write_data_point(b: Builder<'_>, v: &DataPoint) -> Result<()>
```

Encode a [`DataPoint`](#datapoint) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_data_point

```rust
pub fn read_data_point(r: Reader<'_>) -> Result<DataPoint>
```

Decode a [`DataPoint`](#datapoint) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_data_point_value

```rust
pub fn write_data_point_value(b: Builder<'_>, v: &DataPointValue) -> Result<()>
```

Encode a `DataPointValue` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_data_point_value

```rust
pub fn read_data_point_value(r: Reader<'_>) -> Result<DataPointValue>
```

Decode a `DataPointValue` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_data_points_written

```rust
pub fn write_data_points_written(b: Builder<'_>, v: &DataPointsWritten) -> Result<()>
```

Encode a [`DataPointsWritten`](#datapointswritten) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_data_points_written

```rust
pub fn read_data_points_written(r: Reader<'_>) -> Result<DataPointsWritten>
```

Decode a [`DataPointsWritten`](#datapointswritten) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_write_data_points_reply

```rust
pub fn write_write_data_points_reply(
    b: Builder<'_>,
    v: &Result<DataPointsWritten, PluginError>,
) -> Result<()>
```

Encode a `WriteDataPointsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_write_data_points_reply

```rust
pub fn read_write_data_points_reply(
    r: Reader<'_>,
) -> Result<Result<DataPointsWritten, PluginError>>
```

Decode a `WriteDataPointsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_ai_model

```rust
pub fn write_ai_model(b: Builder<'_>, v: &AiModel) -> Result<()>
```

Encode a [`AiModel`](#aimodel) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_model

```rust
pub fn read_ai_model(r: Reader<'_>) -> Result<AiModel>
```

Decode a [`AiModel`](#aimodel) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_model_list

```rust
pub fn write_ai_model_list(b: Builder<'_>, v: &AiModelList) -> Result<()>
```

Encode a [`AiModelList`](#aimodellist) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_model_list

```rust
pub fn read_ai_model_list(r: Reader<'_>) -> Result<AiModelList>
```

Decode a [`AiModelList`](#aimodellist) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_models_reply

```rust
pub fn write_ai_models_reply(
    b: Builder<'_>,
    v: &Result<AiModelList, PluginError>,
) -> Result<()>
```

Encode a `AiModelsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_ai_models_reply

```rust
pub fn read_ai_models_reply(r: Reader<'_>) -> Result<Result<AiModelList, PluginError>>
```

Decode a `AiModelsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_ai_embed_text

```rust
pub fn write_ai_embed_text(b: Builder<'_>, v: &AiEmbedText) -> Result<()>
```

Encode a [`AiEmbedText`](#aiembedtext) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_embed_text

```rust
pub fn read_ai_embed_text(r: Reader<'_>) -> Result<AiEmbedText>
```

Decode a [`AiEmbedText`](#aiembedtext) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_text_embeddings_input

```rust
pub fn write_ai_text_embeddings_input(
    b: Builder<'_>,
    v: &AiTextEmbeddingsInput,
) -> Result<()>
```

Encode a [`AiTextEmbeddingsInput`](#aitextembeddingsinput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_text_embeddings_input

```rust
pub fn read_ai_text_embeddings_input(r: Reader<'_>) -> Result<AiTextEmbeddingsInput>
```

Decode a [`AiTextEmbeddingsInput`](#aitextembeddingsinput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_text_embeddings_output

```rust
pub fn write_ai_text_embeddings_output(
    b: Builder<'_>,
    v: &AiTextEmbeddingsOutput,
) -> Result<()>
```

Encode a [`AiTextEmbeddingsOutput`](#aitextembeddingsoutput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_text_embeddings_output

```rust
pub fn read_ai_text_embeddings_output(r: Reader<'_>) -> Result<AiTextEmbeddingsOutput>
```

Decode a [`AiTextEmbeddingsOutput`](#aitextembeddingsoutput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_speech_to_text_input

```rust
pub fn write_ai_speech_to_text_input(
    b: Builder<'_>,
    v: &AiSpeechToTextInput,
) -> Result<()>
```

Encode a [`AiSpeechToTextInput`](#aispeechtotextinput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_speech_to_text_input

```rust
pub fn read_ai_speech_to_text_input(r: Reader<'_>) -> Result<AiSpeechToTextInput>
```

Decode a [`AiSpeechToTextInput`](#aispeechtotextinput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_speech_word

```rust
pub fn write_ai_speech_word(b: Builder<'_>, v: &AiSpeechWord) -> Result<()>
```

Encode a [`AiSpeechWord`](#aispeechword) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_speech_word

```rust
pub fn read_ai_speech_word(r: Reader<'_>) -> Result<AiSpeechWord>
```

Decode a [`AiSpeechWord`](#aispeechword) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_speech_to_text_output

```rust
pub fn write_ai_speech_to_text_output(
    b: Builder<'_>,
    v: &AiSpeechToTextOutput,
) -> Result<()>
```

Encode a [`AiSpeechToTextOutput`](#aispeechtotextoutput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_speech_to_text_output

```rust
pub fn read_ai_speech_to_text_output(r: Reader<'_>) -> Result<AiSpeechToTextOutput>
```

Decode a [`AiSpeechToTextOutput`](#aispeechtotextoutput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_input

```rust
pub fn write_ai_input(b: Builder<'_>, v: &AiInput) -> Result<()>
```

Encode a [`AiInput`](#aiinput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_input

```rust
pub fn read_ai_input(r: Reader<'_>) -> Result<AiInput>
```

Decode a [`AiInput`](#aiinput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_output

```rust
pub fn write_ai_output(b: Builder<'_>, v: &AiOutput) -> Result<()>
```

Encode a [`AiOutput`](#aioutput) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_output

```rust
pub fn read_ai_output(r: Reader<'_>) -> Result<AiOutput>
```

Decode a [`AiOutput`](#aioutput) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_run_params

```rust
pub fn write_ai_run_params(b: Builder<'_>, v: &AiRunParams) -> Result<()>
```

Encode a [`AiRunParams`](#airunparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_run_params

```rust
pub fn read_ai_run_params(r: Reader<'_>) -> Result<AiRunParams>
```

Decode a [`AiRunParams`](#airunparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_run_ok

```rust
pub fn write_ai_run_ok(b: Builder<'_>, v: &AiRunOk) -> Result<()>
```

Encode a [`AiRunOk`](#airunok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ai_run_ok

```rust
pub fn read_ai_run_ok(r: Reader<'_>) -> Result<AiRunOk>
```

Decode a [`AiRunOk`](#airunok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ai_run_reply

```rust
pub fn write_ai_run_reply(b: Builder<'_>, v: &Result<AiRunOk, PluginError>) -> Result<()>
```

Encode a `AiRunReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_ai_run_reply

```rust
pub fn read_ai_run_reply(r: Reader<'_>) -> Result<Result<AiRunOk, PluginError>>
```

Decode a `AiRunReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_book_ref

```rust
pub fn write_book_ref(b: Builder<'_>, v: &BookRef) -> Result<()>
```

Encode a [`BookRef`](#bookref) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_ref

```rust
pub fn read_book_ref(r: Reader<'_>) -> Result<BookRef>
```

Decode a [`BookRef`](#bookref) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_wish_add

```rust
pub fn write_wish_add(b: Builder<'_>, v: &WishAdd) -> Result<()>
```

Encode a [`WishAdd`](#wishadd) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_wish_add

```rust
pub fn read_wish_add(r: Reader<'_>) -> Result<WishAdd>
```

Decode a [`WishAdd`](#wishadd) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_follow_ref

```rust
pub fn write_activity_follow_ref(b: Builder<'_>, v: &ActivityFollowRef) -> Result<()>
```

Encode a [`ActivityFollowRef`](#activityfollowref) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_follow_ref

```rust
pub fn read_activity_follow_ref(r: Reader<'_>) -> Result<ActivityFollowRef>
```

Decode a [`ActivityFollowRef`](#activityfollowref) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_position_set

```rust
pub fn write_position_set(b: Builder<'_>, v: &PositionSet) -> Result<()>
```

Encode a [`PositionSet`](#positionset) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_position_set

```rust
pub fn read_position_set(r: Reader<'_>) -> Result<PositionSet>
```

Decode a [`PositionSet`](#positionset) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_finished_set

```rust
pub fn write_finished_set(b: Builder<'_>, v: &FinishedSet) -> Result<()>
```

Encode a [`FinishedSet`](#finishedset) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_finished_set

```rust
pub fn read_finished_set(r: Reader<'_>) -> Result<FinishedSet>
```

Decode a [`FinishedSet`](#finishedset) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_reading_status_set

```rust
pub fn write_reading_status_set(b: Builder<'_>, v: &ReadingStatusSet) -> Result<()>
```

Encode a [`ReadingStatusSet`](#readingstatusset) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_reading_status_set

```rust
pub fn read_reading_status_set(r: Reader<'_>) -> Result<ReadingStatusSet>
```

Decode a [`ReadingStatusSet`](#readingstatusset) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_rating_set

```rust
pub fn write_rating_set(b: Builder<'_>, v: &RatingSet) -> Result<()>
```

Encode a [`RatingSet`](#ratingset) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_rating_set

```rust
pub fn read_rating_set(r: Reader<'_>) -> Result<RatingSet>
```

Decode a [`RatingSet`](#ratingset) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_review_set

```rust
pub fn write_review_set(b: Builder<'_>, v: &ReviewSet) -> Result<()>
```

Encode a [`ReviewSet`](#reviewset) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_review_set

```rust
pub fn read_review_set(r: Reader<'_>) -> Result<ReviewSet>
```

Decode a [`ReviewSet`](#reviewset) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_remove

```rust
pub fn write_activity_remove(b: Builder<'_>, v: &ActivityRemove) -> Result<()>
```

Encode a [`ActivityRemove`](#activityremove) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_remove

```rust
pub fn read_activity_remove(r: Reader<'_>) -> Result<ActivityRemove>
```

Decode a [`ActivityRemove`](#activityremove) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_change

```rust
pub fn write_activity_change(b: Builder<'_>, v: &ActivityChange) -> Result<()>
```

Encode a `ActivityChange` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_activity_change

```rust
pub fn read_activity_change(r: Reader<'_>) -> Result<ActivityChange>
```

Decode a `ActivityChange` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_activity_edit

```rust
pub fn write_activity_edit(b: Builder<'_>, v: &ActivityEdit) -> Result<()>
```

Encode a [`ActivityEdit`](#activityedit) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_edit

```rust
pub fn read_activity_edit(r: Reader<'_>) -> Result<ActivityEdit>
```

Decode a [`ActivityEdit`](#activityedit) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_changed

```rust
pub fn write_activity_changed(b: Builder<'_>, v: &ActivityChanged) -> Result<()>
```

Encode a [`ActivityChanged`](#activitychanged) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_changed

```rust
pub fn read_activity_changed(r: Reader<'_>) -> Result<ActivityChanged>
```

Decode a [`ActivityChanged`](#activitychanged) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_change_reply

```rust
pub fn write_activity_change_reply(
    b: Builder<'_>,
    v: &Result<ActivityChanged, PluginError>,
) -> Result<()>
```

Encode a `ActivityChangeReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_activity_change_reply

```rust
pub fn read_activity_change_reply(
    r: Reader<'_>,
) -> Result<Result<ActivityChanged, PluginError>>
```

Decode a `ActivityChangeReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_activity_query

```rust
pub fn write_activity_query(b: Builder<'_>, v: &ActivityQuery) -> Result<()>
```

Encode a [`ActivityQuery`](#activityquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_query

```rust
pub fn read_activity_query(r: Reader<'_>) -> Result<ActivityQuery>
```

Decode a [`ActivityQuery`](#activityquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_wish_entry

```rust
pub fn write_wish_entry(b: Builder<'_>, v: &WishEntry) -> Result<()>
```

Encode a [`WishEntry`](#wishentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_wish_entry

```rust
pub fn read_wish_entry(r: Reader<'_>) -> Result<WishEntry>
```

Decode a [`WishEntry`](#wishentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_follow_entry

```rust
pub fn write_follow_entry(b: Builder<'_>, v: &FollowEntry) -> Result<()>
```

Encode a [`FollowEntry`](#followentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_follow_entry

```rust
pub fn read_follow_entry(r: Reader<'_>) -> Result<FollowEntry>
```

Decode a [`FollowEntry`](#followentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_progress_entry

```rust
pub fn write_progress_entry(b: Builder<'_>, v: &ProgressEntry) -> Result<()>
```

Encode a [`ProgressEntry`](#progressentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_progress_entry

```rust
pub fn read_progress_entry(r: Reader<'_>) -> Result<ProgressEntry>
```

Decode a [`ProgressEntry`](#progressentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_reading_status_entry

```rust
pub fn write_reading_status_entry(b: Builder<'_>, v: &ReadingStatusEntry) -> Result<()>
```

Encode a [`ReadingStatusEntry`](#readingstatusentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_reading_status_entry

```rust
pub fn read_reading_status_entry(r: Reader<'_>) -> Result<ReadingStatusEntry>
```

Decode a [`ReadingStatusEntry`](#readingstatusentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_rating_entry

```rust
pub fn write_rating_entry(b: Builder<'_>, v: &RatingEntry) -> Result<()>
```

Encode a [`RatingEntry`](#ratingentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_rating_entry

```rust
pub fn read_rating_entry(r: Reader<'_>) -> Result<RatingEntry>
```

Decode a [`RatingEntry`](#ratingentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_review_entry

```rust
pub fn write_review_entry(b: Builder<'_>, v: &ReviewEntry) -> Result<()>
```

Encode a [`ReviewEntry`](#reviewentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_review_entry

```rust
pub fn read_review_entry(r: Reader<'_>) -> Result<ReviewEntry>
```

Decode a [`ReviewEntry`](#reviewentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_entry

```rust
pub fn write_activity_entry(b: Builder<'_>, v: &ActivityEntry) -> Result<()>
```

Encode a `ActivityEntry` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_activity_entry

```rust
pub fn read_activity_entry(r: Reader<'_>) -> Result<ActivityEntry>
```

Decode a `ActivityEntry` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_activity_page

```rust
pub fn write_activity_page(b: Builder<'_>, v: &ActivityPage) -> Result<()>
```

Encode a [`ActivityPage`](#activitypage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_activity_page

```rust
pub fn read_activity_page(r: Reader<'_>) -> Result<ActivityPage>
```

Decode a [`ActivityPage`](#activitypage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_activity_list_reply

```rust
pub fn write_activity_list_reply(
    b: Builder<'_>,
    v: &Result<ActivityPage, PluginError>,
) -> Result<()>
```

Encode a `ActivityListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_activity_list_reply

```rust
pub fn read_activity_list_reply(
    r: Reader<'_>,
) -> Result<Result<ActivityPage, PluginError>>
```

Decode a `ActivityListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_patron_list_params

```rust
pub fn write_patron_list_params(b: Builder<'_>, v: &PatronListParams) -> Result<()>
```

Encode a [`PatronListParams`](#patronlistparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_list_params

```rust
pub fn read_patron_list_params(r: Reader<'_>) -> Result<PatronListParams>
```

Decode a [`PatronListParams`](#patronlistparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_entry

```rust
pub fn write_patron_entry(b: Builder<'_>, v: &PatronEntry) -> Result<()>
```

Encode a [`PatronEntry`](#patronentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_entry

```rust
pub fn read_patron_entry(r: Reader<'_>) -> Result<PatronEntry>
```

Decode a [`PatronEntry`](#patronentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_page

```rust
pub fn write_patron_page(b: Builder<'_>, v: &PatronPage) -> Result<()>
```

Encode a [`PatronPage`](#patronpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_page

```rust
pub fn read_patron_page(r: Reader<'_>) -> Result<PatronPage>
```

Decode a [`PatronPage`](#patronpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_list_reply

```rust
pub fn write_patron_list_reply(
    b: Builder<'_>,
    v: &Result<PatronPage, PluginError>,
) -> Result<()>
```

Encode a `PatronListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_patron_list_reply

```rust
pub fn read_patron_list_reply(r: Reader<'_>) -> Result<Result<PatronPage, PluginError>>
```

Decode a `PatronListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_patron_link_params

```rust
pub fn write_patron_link_params(b: Builder<'_>, v: &PatronLinkParams) -> Result<()>
```

Encode a [`PatronLinkParams`](#patronlinkparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_link_params

```rust
pub fn read_patron_link_params(r: Reader<'_>) -> Result<PatronLinkParams>
```

Decode a [`PatronLinkParams`](#patronlinkparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_link_url

```rust
pub fn write_patron_link_url(b: Builder<'_>, v: &PatronLinkUrl) -> Result<()>
```

Encode a [`PatronLinkUrl`](#patronlinkurl) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_link_url

```rust
pub fn read_patron_link_url(r: Reader<'_>) -> Result<PatronLinkUrl>
```

Decode a [`PatronLinkUrl`](#patronlinkurl) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_link_url_reply

```rust
pub fn write_patron_link_url_reply(
    b: Builder<'_>,
    v: &Result<PatronLinkUrl, PluginError>,
) -> Result<()>
```

Encode a `PatronLinkUrlReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_patron_link_url_reply

```rust
pub fn read_patron_link_url_reply(
    r: Reader<'_>,
) -> Result<Result<PatronLinkUrl, PluginError>>
```

Decode a `PatronLinkUrlReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_patron_linked

```rust
pub fn write_patron_linked(b: Builder<'_>, v: &PatronLinked) -> Result<()>
```

Encode a [`PatronLinked`](#patronlinked) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_patron_linked

```rust
pub fn read_patron_linked(r: Reader<'_>) -> Result<PatronLinked>
```

Decode a [`PatronLinked`](#patronlinked) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_patron_linked_reply

```rust
pub fn write_patron_linked_reply(
    b: Builder<'_>,
    v: &Result<PatronLinked, PluginError>,
) -> Result<()>
```

Encode a `PatronLinkedReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_patron_linked_reply

```rust
pub fn read_patron_linked_reply(
    r: Reader<'_>,
) -> Result<Result<PatronLinked, PluginError>>
```

Decode a `PatronLinkedReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_link_code_made

```rust
pub fn write_link_code_made(b: Builder<'_>, v: &LinkCodeMade) -> Result<()>
```

Encode a [`LinkCodeMade`](#linkcodemade) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_link_code_made

```rust
pub fn read_link_code_made(r: Reader<'_>) -> Result<LinkCodeMade>
```

Decode a [`LinkCodeMade`](#linkcodemade) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_redeem_code_params

```rust
pub fn write_redeem_code_params(b: Builder<'_>, v: &RedeemCodeParams) -> Result<()>
```

Encode a [`RedeemCodeParams`](#redeemcodeparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_redeem_code_params

```rust
pub fn read_redeem_code_params(r: Reader<'_>) -> Result<RedeemCodeParams>
```

Decode a [`RedeemCodeParams`](#redeemcodeparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_code_redeemed

```rust
pub fn write_code_redeemed(b: Builder<'_>, v: &CodeRedeemed) -> Result<()>
```

Encode a [`CodeRedeemed`](#coderedeemed) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_code_redeemed

```rust
pub fn read_code_redeemed(r: Reader<'_>) -> Result<CodeRedeemed>
```

Decode a [`CodeRedeemed`](#coderedeemed) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_redeem_code_reply

```rust
pub fn write_redeem_code_reply(
    b: Builder<'_>,
    v: &Result<CodeRedeemed, PluginError>,
) -> Result<()>
```

Encode a `RedeemCodeReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_redeem_code_reply

```rust
pub fn read_redeem_code_reply(r: Reader<'_>) -> Result<Result<CodeRedeemed, PluginError>>
```

Decode a `RedeemCodeReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_frame

```rust
pub fn write_socket_frame(b: Builder<'_>, v: &SocketFrame) -> Result<()>
```

Encode a `SocketFrame` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_socket_frame

```rust
pub fn read_socket_frame(r: Reader<'_>) -> Result<SocketFrame>
```

Decode a `SocketFrame` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_header

```rust
pub fn write_socket_header(b: Builder<'_>, v: &SocketHeader) -> Result<()>
```

Encode a [`SocketHeader`](#socketheader) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_header

```rust
pub fn read_socket_header(r: Reader<'_>) -> Result<SocketHeader>
```

Decode a [`SocketHeader`](#socketheader) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_auto_response

```rust
pub fn write_socket_auto_response(b: Builder<'_>, v: &SocketAutoResponse) -> Result<()>
```

Encode a [`SocketAutoResponse`](#socketautoresponse) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_auto_response

```rust
pub fn read_socket_auto_response(r: Reader<'_>) -> Result<SocketAutoResponse>
```

Decode a [`SocketAutoResponse`](#socketautoresponse) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_frame_match

```rust
pub fn write_socket_frame_match(b: Builder<'_>, v: &SocketFrameMatch) -> Result<()>
```

Encode a `SocketFrameMatch` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_socket_frame_match

```rust
pub fn read_socket_frame_match(r: Reader<'_>) -> Result<SocketFrameMatch>
```

Decode a `SocketFrameMatch` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_heartbeat

```rust
pub fn write_socket_heartbeat(b: Builder<'_>, v: &SocketHeartbeat) -> Result<()>
```

Encode a [`SocketHeartbeat`](#socketheartbeat) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_heartbeat

```rust
pub fn read_socket_heartbeat(r: Reader<'_>) -> Result<SocketHeartbeat>
```

Decode a [`SocketHeartbeat`](#socketheartbeat) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_connect_request

```rust
pub fn write_socket_connect_request(
    b: Builder<'_>,
    v: &SocketConnectRequest,
) -> Result<()>
```

Encode a [`SocketConnectRequest`](#socketconnectrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_connect_request

```rust
pub fn read_socket_connect_request(r: Reader<'_>) -> Result<SocketConnectRequest>
```

Decode a [`SocketConnectRequest`](#socketconnectrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_info

```rust
pub fn write_socket_info(b: Builder<'_>, v: &SocketInfo) -> Result<()>
```

Encode a [`SocketInfo`](#socketinfo) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_info

```rust
pub fn read_socket_info(r: Reader<'_>) -> Result<SocketInfo>
```

Decode a [`SocketInfo`](#socketinfo) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_connect_reply

```rust
pub fn write_socket_connect_reply(
    b: Builder<'_>,
    v: &Result<SocketInfo, PluginError>,
) -> Result<()>
```

Encode a `SocketConnectReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_socket_connect_reply

```rust
pub fn read_socket_connect_reply(r: Reader<'_>) -> Result<Result<SocketInfo, PluginError>>
```

Decode a `SocketConnectReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_list

```rust
pub fn write_socket_list(b: Builder<'_>, v: &SocketList) -> Result<()>
```

Encode a [`SocketList`](#socketlist) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_list

```rust
pub fn read_socket_list(r: Reader<'_>) -> Result<SocketList>
```

Decode a [`SocketList`](#socketlist) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_list_reply

```rust
pub fn write_socket_list_reply(
    b: Builder<'_>,
    v: &Result<SocketList, PluginError>,
) -> Result<()>
```

Encode a `SocketListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_socket_list_reply

```rust
pub fn read_socket_list_reply(r: Reader<'_>) -> Result<Result<SocketList, PluginError>>
```

Decode a `SocketListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_message_reply

```rust
pub fn write_socket_message_reply(
    b: Builder<'_>,
    v: &Result<SocketMessageOk, PluginError>,
) -> Result<()>
```

Encode a `SocketMessageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_socket_message_reply

```rust
pub fn read_socket_message_reply(
    r: Reader<'_>,
) -> Result<Result<SocketMessageOk, PluginError>>
```

Decode a `SocketMessageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_socket_message_ok

```rust
pub fn write_socket_message_ok(b: Builder<'_>, v: &SocketMessageOk) -> Result<()>
```

Encode a [`SocketMessageOk`](#socketmessageok) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_message_ok

```rust
pub fn read_socket_message_ok(r: Reader<'_>) -> Result<SocketMessageOk>
```

Decode a [`SocketMessageOk`](#socketmessageok) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_message

```rust
pub fn write_socket_message(b: Builder<'_>, v: &SocketMessage) -> Result<()>
```

Encode a [`SocketMessage`](#socketmessage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_message

```rust
pub fn read_socket_message(r: Reader<'_>) -> Result<SocketMessage>
```

Decode a [`SocketMessage`](#socketmessage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_socket_closed

```rust
pub fn write_socket_closed(b: Builder<'_>, v: &SocketClosed) -> Result<()>
```

Encode a [`SocketClosed`](#socketclosed) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_socket_closed

```rust
pub fn read_socket_closed(r: Reader<'_>) -> Result<SocketClosed>
```

Decode a [`SocketClosed`](#socketclosed) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_origin_header

```rust
pub fn write_origin_header(b: Builder<'_>, v: &OriginHeader) -> Result<()>
```

Encode a [`OriginHeader`](#originheader) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_origin_header

```rust
pub fn read_origin_header(r: Reader<'_>) -> Result<OriginHeader>
```

Decode a [`OriginHeader`](#originheader) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_origin_request

```rust
pub fn write_origin_request(b: Builder<'_>, v: &OriginRequest) -> Result<()>
```

Encode a [`OriginRequest`](#originrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_origin_request

```rust
pub fn read_origin_request(r: Reader<'_>) -> Result<OriginRequest>
```

Decode a [`OriginRequest`](#originrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_origin_refusal

```rust
pub fn write_origin_refusal(b: Builder<'_>, v: &OriginRefusal) -> Result<()>
```

Encode a [`OriginRefusal`](#originrefusal) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_origin_refusal

```rust
pub fn read_origin_refusal(r: Reader<'_>) -> Result<OriginRefusal>
```

Decode a [`OriginRefusal`](#originrefusal) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_origin_connected

```rust
pub fn write_origin_connected(b: Builder<'_>, v: &OriginConnected) -> Result<()>
```

Encode a `OriginConnected` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_origin_connected

```rust
pub fn read_origin_connected(r: Reader<'_>) -> Result<OriginConnected>
```

Decode a `OriginConnected` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_origin_connect_reply

```rust
pub fn write_origin_connect_reply(
    b: Builder<'_>,
    v: &Result<OriginConnected, PluginError>,
) -> Result<()>
```

Encode a `OriginConnectReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_origin_connect_reply

```rust
pub fn read_origin_connect_reply(
    r: Reader<'_>,
) -> Result<Result<OriginConnected, PluginError>>
```

Decode a `OriginConnectReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_ingress_started

```rust
pub fn write_ingress_started(b: Builder<'_>, v: &IngressStarted) -> Result<()>
```

Encode a [`IngressStarted`](#ingressstarted) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ingress_started

```rust
pub fn read_ingress_started(r: Reader<'_>) -> Result<IngressStarted>
```

Decode a [`IngressStarted`](#ingressstarted) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ingress_start_reply

```rust
pub fn write_ingress_start_reply(
    b: Builder<'_>,
    v: &Result<IngressStarted, PluginError>,
) -> Result<()>
```

Encode a `IngressStartReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_ingress_start_reply

```rust
pub fn read_ingress_start_reply(
    r: Reader<'_>,
) -> Result<Result<IngressStarted, PluginError>>
```

Decode a `IngressStartReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_webhook_url

```rust
pub fn write_webhook_url(b: Builder<'_>, v: &WebhookUrl) -> Result<()>
```

Encode a [`WebhookUrl`](#webhookurl) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_url

```rust
pub fn read_webhook_url(r: Reader<'_>) -> Result<WebhookUrl>
```

Decode a [`WebhookUrl`](#webhookurl) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_url_reply

```rust
pub fn write_webhook_url_reply(
    b: Builder<'_>,
    v: &Result<WebhookUrl, PluginError>,
) -> Result<()>
```

Encode a `WebhookUrlReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_webhook_url_reply

```rust
pub fn read_webhook_url_reply(r: Reader<'_>) -> Result<Result<WebhookUrl, PluginError>>
```

Decode a `WebhookUrlReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_webhook_pull_request

```rust
pub fn write_webhook_pull_request(b: Builder<'_>, v: &WebhookPullRequest) -> Result<()>
```

Encode a [`WebhookPullRequest`](#webhookpullrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_pull_request

```rust
pub fn read_webhook_pull_request(r: Reader<'_>) -> Result<WebhookPullRequest>
```

Decode a [`WebhookPullRequest`](#webhookpullrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_header

```rust
pub fn write_webhook_header(b: Builder<'_>, v: &WebhookHeader) -> Result<()>
```

Encode a [`WebhookHeader`](#webhookheader) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_header

```rust
pub fn read_webhook_header(r: Reader<'_>) -> Result<WebhookHeader>
```

Decode a [`WebhookHeader`](#webhookheader) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_delivery

```rust
pub fn write_webhook_delivery(b: Builder<'_>, v: &WebhookDelivery) -> Result<()>
```

Encode a [`WebhookDelivery`](#webhookdelivery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_delivery

```rust
pub fn read_webhook_delivery(r: Reader<'_>) -> Result<WebhookDelivery>
```

Decode a [`WebhookDelivery`](#webhookdelivery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_pull_page

```rust
pub fn write_webhook_pull_page(b: Builder<'_>, v: &WebhookPullPage) -> Result<()>
```

Encode a [`WebhookPullPage`](#webhookpullpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_pull_page

```rust
pub fn read_webhook_pull_page(r: Reader<'_>) -> Result<WebhookPullPage>
```

Decode a [`WebhookPullPage`](#webhookpullpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_pull_reply

```rust
pub fn write_webhook_pull_reply(
    b: Builder<'_>,
    v: &Result<WebhookPullPage, PluginError>,
) -> Result<()>
```

Encode a `WebhookPullReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_webhook_pull_reply

```rust
pub fn read_webhook_pull_reply(
    r: Reader<'_>,
) -> Result<Result<WebhookPullPage, PluginError>>
```

Decode a `WebhookPullReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_ingress_health

```rust
pub fn write_ingress_health(b: Builder<'_>, v: &IngressHealth) -> Result<()>
```

Encode a [`IngressHealth`](#ingresshealth) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_ingress_health

```rust
pub fn read_ingress_health(r: Reader<'_>) -> Result<IngressHealth>
```

Decode a [`IngressHealth`](#ingresshealth) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_ingress_health_reply

```rust
pub fn write_ingress_health_reply(
    b: Builder<'_>,
    v: &Result<IngressHealth, PluginError>,
) -> Result<()>
```

Encode a `IngressHealthReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_ingress_health_reply

```rust
pub fn read_ingress_health_reply(
    r: Reader<'_>,
) -> Result<Result<IngressHealth, PluginError>>
```

Decode a `IngressHealthReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_webhook_ack_request

```rust
pub fn write_webhook_ack_request(b: Builder<'_>, v: &WebhookAckRequest) -> Result<()>
```

Encode a [`WebhookAckRequest`](#webhookackrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_ack_request

```rust
pub fn read_webhook_ack_request(r: Reader<'_>) -> Result<WebhookAckRequest>
```

Decode a [`WebhookAckRequest`](#webhookackrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_delivered

```rust
pub fn write_webhook_delivered(b: Builder<'_>, v: &WebhookDelivered) -> Result<()>
```

Encode a [`WebhookDelivered`](#webhookdelivered) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_delivered

```rust
pub fn read_webhook_delivered(r: Reader<'_>) -> Result<WebhookDelivered>
```

Decode a [`WebhookDelivered`](#webhookdelivered) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_request

```rust
pub fn write_webhook_request(b: Builder<'_>, v: &WebhookRequest) -> Result<()>
```

Encode a [`WebhookRequest`](#webhookrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_request

```rust
pub fn read_webhook_request(r: Reader<'_>) -> Result<WebhookRequest>
```

Decode a [`WebhookRequest`](#webhookrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_response

```rust
pub fn write_webhook_response(b: Builder<'_>, v: &WebhookResponse) -> Result<()>
```

Encode a [`WebhookResponse`](#webhookresponse) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_webhook_response

```rust
pub fn read_webhook_response(r: Reader<'_>) -> Result<WebhookResponse>
```

Decode a [`WebhookResponse`](#webhookresponse) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_webhook_respond_reply

```rust
pub fn write_webhook_respond_reply(
    b: Builder<'_>,
    v: &Result<WebhookResponse, PluginError>,
) -> Result<()>
```

Encode a `WebhookRespondReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_webhook_respond_reply

```rust
pub fn read_webhook_respond_reply(
    r: Reader<'_>,
) -> Result<Result<WebhookResponse, PluginError>>
```

Decode a `WebhookRespondReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_provision_grant

```rust
pub fn write_provision_grant(b: Builder<'_>, v: &ProvisionGrant) -> Result<()>
```

Encode a [`ProvisionGrant`](#provisiongrant) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_provision_grant

```rust
pub fn read_provision_grant(r: Reader<'_>) -> Result<ProvisionGrant>
```

Decode a [`ProvisionGrant`](#provisiongrant) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_provision_request

```rust
pub fn write_provision_request(b: Builder<'_>, v: &ProvisionRequest) -> Result<()>
```

Encode a [`ProvisionRequest`](#provisionrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_provision_request

```rust
pub fn read_provision_request(r: Reader<'_>) -> Result<ProvisionRequest>
```

Decode a [`ProvisionRequest`](#provisionrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_provisioned_secret

```rust
pub fn write_provisioned_secret(b: Builder<'_>, v: &ProvisionedSecret) -> Result<()>
```

Encode a [`ProvisionedSecret`](#provisionedsecret) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_provisioned_secret

```rust
pub fn read_provisioned_secret(r: Reader<'_>) -> Result<ProvisionedSecret>
```

Decode a [`ProvisionedSecret`](#provisionedsecret) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_provisioned

```rust
pub fn write_provisioned(b: Builder<'_>, v: &Provisioned) -> Result<()>
```

Encode a [`Provisioned`](#provisioned) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_provisioned

```rust
pub fn read_provisioned(r: Reader<'_>) -> Result<Provisioned>
```

Decode a [`Provisioned`](#provisioned) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_provision_reply

```rust
pub fn write_provision_reply(
    b: Builder<'_>,
    v: &Result<Provisioned, PluginError>,
) -> Result<()>
```

Encode a `ProvisionReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_provision_reply

```rust
pub fn read_provision_reply(r: Reader<'_>) -> Result<Result<Provisioned, PluginError>>
```

Decode a `ProvisionReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_refresh_credentials_params

```rust
pub fn write_refresh_credentials_params(
    b: Builder<'_>,
    v: &RefreshCredentialsParams,
) -> Result<()>
```

Encode a [`RefreshCredentialsParams`](#refreshcredentialsparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_refresh_credentials_params

```rust
pub fn read_refresh_credentials_params(r: Reader<'_>) -> Result<RefreshCredentialsParams>
```

Decode a [`RefreshCredentialsParams`](#refreshcredentialsparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_refresh_credentials_result

```rust
pub fn write_refresh_credentials_result(
    b: Builder<'_>,
    v: &RefreshCredentialsResult,
) -> Result<()>
```

Encode a [`RefreshCredentialsResult`](#refreshcredentialsresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_refresh_credentials_result

```rust
pub fn read_refresh_credentials_result(r: Reader<'_>) -> Result<RefreshCredentialsResult>
```

Decode a [`RefreshCredentialsResult`](#refreshcredentialsresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_refresh_credentials_reply

```rust
pub fn write_refresh_credentials_reply(
    b: Builder<'_>,
    v: &Result<RefreshCredentialsResult, PluginError>,
) -> Result<()>
```

Encode a `RefreshCredentialsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_refresh_credentials_reply

```rust
pub fn read_refresh_credentials_reply(
    r: Reader<'_>,
) -> Result<Result<RefreshCredentialsResult, PluginError>>
```

Decode a `RefreshCredentialsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_deprovision_request

```rust
pub fn write_deprovision_request(b: Builder<'_>, v: &DeprovisionRequest) -> Result<()>
```

Encode a [`DeprovisionRequest`](#deprovisionrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_deprovision_request

```rust
pub fn read_deprovision_request(r: Reader<'_>) -> Result<DeprovisionRequest>
```

Decode a [`DeprovisionRequest`](#deprovisionrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_event_poll_params

```rust
pub fn write_event_poll_params(b: Builder<'_>, v: &EventPollParams) -> Result<()>
```

Encode a [`EventPollParams`](#eventpollparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_event_poll_params

```rust
pub fn read_event_poll_params(r: Reader<'_>) -> Result<EventPollParams>
```

Decode a [`EventPollParams`](#eventpollparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_event_ack_params

```rust
pub fn write_event_ack_params(b: Builder<'_>, v: &EventAckParams) -> Result<()>
```

Encode a [`EventAckParams`](#eventackparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_event_ack_params

```rust
pub fn read_event_ack_params(r: Reader<'_>) -> Result<EventAckParams>
```

Decode a [`EventAckParams`](#eventackparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listening_sessions_params

```rust
pub fn write_listening_sessions_params(
    b: Builder<'_>,
    v: &ListeningSessionsParams,
) -> Result<()>
```

Encode a [`ListeningSessionsParams`](#listeningsessionsparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listening_sessions_params

```rust
pub fn read_listening_sessions_params(r: Reader<'_>) -> Result<ListeningSessionsParams>
```

Decode a [`ListeningSessionsParams`](#listeningsessionsparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listening_session

```rust
pub fn write_listening_session(b: Builder<'_>, v: &ListeningSession) -> Result<()>
```

Encode a [`ListeningSession`](#listeningsession) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listening_session

```rust
pub fn read_listening_session(r: Reader<'_>) -> Result<ListeningSession>
```

Decode a [`ListeningSession`](#listeningsession) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listening_sessions_result

```rust
pub fn write_listening_sessions_result(
    b: Builder<'_>,
    v: &ListeningSessionsResult,
) -> Result<()>
```

Encode a [`ListeningSessionsResult`](#listeningsessionsresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listening_sessions_result

```rust
pub fn read_listening_sessions_result(r: Reader<'_>) -> Result<ListeningSessionsResult>
```

Decode a [`ListeningSessionsResult`](#listeningsessionsresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listening_sessions_reply

```rust
pub fn write_listening_sessions_reply(
    b: Builder<'_>,
    v: &Result<ListeningSessionsResult, PluginError>,
) -> Result<()>
```

Encode a `ListeningSessionsReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_listening_sessions_reply

```rust
pub fn read_listening_sessions_reply(
    r: Reader<'_>,
) -> Result<Result<ListeningSessionsResult, PluginError>>
```

Decode a `ListeningSessionsReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_observability_batch

```rust
pub fn write_observability_batch(b: Builder<'_>, v: &ObservabilityBatch) -> Result<()>
```

Encode a [`ObservabilityBatch`](#observabilitybatch) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_batch

```rust
pub fn read_observability_batch(r: Reader<'_>) -> Result<ObservabilityBatch>
```

Decode a [`ObservabilityBatch`](#observabilitybatch) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_partial

```rust
pub fn write_observability_partial(b: Builder<'_>, v: &ObservabilityPartial) -> Result<()>
```

Encode a [`ObservabilityPartial`](#observabilitypartial) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_partial

```rust
pub fn read_observability_partial(r: Reader<'_>) -> Result<ObservabilityPartial>
```

Decode a [`ObservabilityPartial`](#observabilitypartial) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_retry

```rust
pub fn write_observability_retry(b: Builder<'_>, v: &ObservabilityRetry) -> Result<()>
```

Encode a [`ObservabilityRetry`](#observabilityretry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_retry

```rust
pub fn read_observability_retry(r: Reader<'_>) -> Result<ObservabilityRetry>
```

Decode a [`ObservabilityRetry`](#observabilityretry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_outcome

```rust
pub fn write_observability_outcome(b: Builder<'_>, v: &ObservabilityOutcome) -> Result<()>
```

Encode a `ObservabilityOutcome` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_observability_outcome

```rust
pub fn read_observability_outcome(r: Reader<'_>) -> Result<ObservabilityOutcome>
```

Decode a `ObservabilityOutcome` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_observability_reply

```rust
pub fn write_observability_reply(
    b: Builder<'_>,
    v: &Result<ObservabilityOutcome, PluginError>,
) -> Result<()>
```

Encode a `ObservabilityReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_observability_reply

```rust
pub fn read_observability_reply(
    r: Reader<'_>,
) -> Result<Result<ObservabilityOutcome, PluginError>>
```

Decode a `ObservabilityReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_observability_query

```rust
pub fn write_observability_query(b: Builder<'_>, v: &ObservabilityQuery) -> Result<()>
```

Encode a [`ObservabilityQuery`](#observabilityquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_query

```rust
pub fn read_observability_query(r: Reader<'_>) -> Result<ObservabilityQuery>
```

Decode a [`ObservabilityQuery`](#observabilityquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_hot_request

```rust
pub fn write_observability_hot_request(
    b: Builder<'_>,
    v: &ObservabilityHotRequest,
) -> Result<()>
```

Encode a [`ObservabilityHotRequest`](#observabilityhotrequest) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_hot_request

```rust
pub fn read_observability_hot_request(r: Reader<'_>) -> Result<ObservabilityHotRequest>
```

Decode a [`ObservabilityHotRequest`](#observabilityhotrequest) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_hot_table

```rust
pub fn write_observability_hot_table(
    b: Builder<'_>,
    v: &ObservabilityHotTable,
) -> Result<()>
```

Encode a [`ObservabilityHotTable`](#observabilityhottable) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_hot_table

```rust
pub fn read_observability_hot_table(r: Reader<'_>) -> Result<ObservabilityHotTable>
```

Decode a [`ObservabilityHotTable`](#observabilityhottable) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_hot_rows

```rust
pub fn write_observability_hot_rows(
    b: Builder<'_>,
    v: &ObservabilityHotRows,
) -> Result<()>
```

Encode a [`ObservabilityHotRows`](#observabilityhotrows) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_hot_rows

```rust
pub fn read_observability_hot_rows(r: Reader<'_>) -> Result<ObservabilityHotRows>
```

Decode a [`ObservabilityHotRows`](#observabilityhotrows) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_hot_reply

```rust
pub fn write_observability_hot_reply(
    b: Builder<'_>,
    v: &ObservabilityHotReply,
) -> Result<()>
```

Encode a `ObservabilityHotReply` union.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_observability_hot_reply

```rust
pub fn read_observability_hot_reply(r: Reader<'_>) -> Result<ObservabilityHotReply>
```

Decode a `ObservabilityHotReply` union.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_observability_paged_out_files

```rust
pub fn write_observability_paged_out_files(
    b: Builder<'_>,
    v: &ObservabilityPagedOutFiles,
) -> Result<()>
```

Encode a [`ObservabilityPagedOutFiles`](#observabilitypagedoutfiles) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_paged_out_files

```rust
pub fn read_observability_paged_out_files(
    r: Reader<'_>,
) -> Result<ObservabilityPagedOutFiles>
```

Decode a [`ObservabilityPagedOutFiles`](#observabilitypagedoutfiles) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_rows

```rust
pub fn write_observability_rows(b: Builder<'_>, v: &ObservabilityRows) -> Result<()>
```

Encode a [`ObservabilityRows`](#observabilityrows) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_observability_rows

```rust
pub fn read_observability_rows(r: Reader<'_>) -> Result<ObservabilityRows>
```

Decode a [`ObservabilityRows`](#observabilityrows) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_observability_query_reply

```rust
pub fn write_observability_query_reply(
    b: Builder<'_>,
    v: &Result<ObservabilityRows, PluginError>,
) -> Result<()>
```

Encode a `ObservabilityQueryReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_observability_query_reply

```rust
pub fn read_observability_query_reply(
    r: Reader<'_>,
) -> Result<Result<ObservabilityRows, PluginError>>
```

Decode a `ObservabilityQueryReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_personal_fields

```rust
pub fn write_personal_fields(b: Builder<'_>, v: &PersonalFields) -> Result<()>
```

Encode a [`PersonalFields`](#personalfields) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_personal_fields

```rust
pub fn read_personal_fields(r: Reader<'_>) -> Result<PersonalFields>
```

Decode a [`PersonalFields`](#personalfields) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_read_personal_state_params

```rust
pub fn write_read_personal_state_params(
    b: Builder<'_>,
    v: &ReadPersonalStateParams,
) -> Result<()>
```

Encode a [`ReadPersonalStateParams`](#readpersonalstateparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_read_personal_state_params

```rust
pub fn read_read_personal_state_params(r: Reader<'_>) -> Result<ReadPersonalStateParams>
```

Decode a [`ReadPersonalStateParams`](#readpersonalstateparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_personal_state_entry

```rust
pub fn write_personal_state_entry(b: Builder<'_>, v: &PersonalStateEntry) -> Result<()>
```

Encode a [`PersonalStateEntry`](#personalstateentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_personal_state_entry

```rust
pub fn read_personal_state_entry(r: Reader<'_>) -> Result<PersonalStateEntry>
```

Decode a [`PersonalStateEntry`](#personalstateentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_read_personal_state_result

```rust
pub fn write_read_personal_state_result(
    b: Builder<'_>,
    v: &ReadPersonalStateResult,
) -> Result<()>
```

Encode a [`ReadPersonalStateResult`](#readpersonalstateresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_read_personal_state_result

```rust
pub fn read_read_personal_state_result(r: Reader<'_>) -> Result<ReadPersonalStateResult>
```

Decode a [`ReadPersonalStateResult`](#readpersonalstateresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_read_personal_state_reply

```rust
pub fn write_read_personal_state_reply(
    b: Builder<'_>,
    v: &Result<ReadPersonalStateResult, PluginError>,
) -> Result<()>
```

Encode a `ReadPersonalStateReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_read_personal_state_reply

```rust
pub fn read_read_personal_state_reply(
    r: Reader<'_>,
) -> Result<Result<ReadPersonalStateResult, PluginError>>
```

Decode a `ReadPersonalStateReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_list_wanted_titles_params

```rust
pub fn write_list_wanted_titles_params(
    b: Builder<'_>,
    v: &ListWantedTitlesParams,
) -> Result<()>
```

Encode a [`ListWantedTitlesParams`](#listwantedtitlesparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_list_wanted_titles_params

```rust
pub fn read_list_wanted_titles_params(r: Reader<'_>) -> Result<ListWantedTitlesParams>
```

Decode a [`ListWantedTitlesParams`](#listwantedtitlesparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_wanted_title

```rust
pub fn write_wanted_title(b: Builder<'_>, v: &WantedTitle) -> Result<()>
```

Encode a [`WantedTitle`](#wantedtitle) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_wanted_title

```rust
pub fn read_wanted_title(r: Reader<'_>) -> Result<WantedTitle>
```

Decode a [`WantedTitle`](#wantedtitle) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_wanted_titles

```rust
pub fn write_wanted_titles(b: Builder<'_>, v: &WantedTitles) -> Result<()>
```

Encode a [`WantedTitles`](#wantedtitles) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_wanted_titles

```rust
pub fn read_wanted_titles(r: Reader<'_>) -> Result<WantedTitles>
```

Decode a [`WantedTitles`](#wantedtitles) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_wanted_titles_reply

```rust
pub fn write_wanted_titles_reply(
    b: Builder<'_>,
    v: &Result<WantedTitles, PluginError>,
) -> Result<()>
```

Encode a `WantedTitlesReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_wanted_titles_reply

```rust
pub fn read_wanted_titles_reply(
    r: Reader<'_>,
) -> Result<Result<WantedTitles, PluginError>>
```

Decode a `WantedTitlesReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_personal_state_change

```rust
pub fn write_personal_state_change(b: Builder<'_>, v: &PersonalStateChange) -> Result<()>
```

Encode a [`PersonalStateChange`](#personalstatechange) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_personal_state_change

```rust
pub fn read_personal_state_change(r: Reader<'_>) -> Result<PersonalStateChange>
```

Decode a [`PersonalStateChange`](#personalstatechange) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_write_personal_state_params

```rust
pub fn write_write_personal_state_params(
    b: Builder<'_>,
    v: &WritePersonalStateParams,
) -> Result<()>
```

Encode a [`WritePersonalStateParams`](#writepersonalstateparams) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_write_personal_state_params

```rust
pub fn read_write_personal_state_params(r: Reader<'_>) -> Result<WritePersonalStateParams>
```

Decode a [`WritePersonalStateParams`](#writepersonalstateparams) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_personal_write_outcome

```rust
pub fn write_personal_write_outcome(
    b: Builder<'_>,
    v: &PersonalWriteOutcome,
) -> Result<()>
```

Encode a [`PersonalWriteOutcome`](#personalwriteoutcome) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_personal_write_outcome

```rust
pub fn read_personal_write_outcome(r: Reader<'_>) -> Result<PersonalWriteOutcome>
```

Decode a [`PersonalWriteOutcome`](#personalwriteoutcome) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_write_personal_state_result

```rust
pub fn write_write_personal_state_result(
    b: Builder<'_>,
    v: &WritePersonalStateResult,
) -> Result<()>
```

Encode a [`WritePersonalStateResult`](#writepersonalstateresult) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_write_personal_state_result

```rust
pub fn read_write_personal_state_result(r: Reader<'_>) -> Result<WritePersonalStateResult>
```

Decode a [`WritePersonalStateResult`](#writepersonalstateresult) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_write_personal_state_reply

```rust
pub fn write_write_personal_state_reply(
    b: Builder<'_>,
    v: &Result<WritePersonalStateResult, PluginError>,
) -> Result<()>
```

Encode a `WritePersonalStateReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_write_personal_state_reply

```rust
pub fn read_write_personal_state_reply(
    r: Reader<'_>,
) -> Result<Result<WritePersonalStateResult, PluginError>>
```

Decode a `WritePersonalStateReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_book_search

```rust
pub fn write_book_search(b: Builder<'_>, v: &BookSearch) -> Result<()>
```

Encode a [`BookSearch`](#booksearch) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_search

```rust
pub fn read_book_search(r: Reader<'_>) -> Result<BookSearch>
```

Decode a [`BookSearch`](#booksearch) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_summary

```rust
pub fn write_book_summary(b: Builder<'_>, v: &BookSummary) -> Result<()>
```

Encode a [`BookSummary`](#booksummary) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_summary

```rust
pub fn read_book_summary(r: Reader<'_>) -> Result<BookSummary>
```

Decode a [`BookSummary`](#booksummary) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_page

```rust
pub fn write_book_page(b: Builder<'_>, v: &BookPage) -> Result<()>
```

Encode a [`BookPage`](#bookpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_page

```rust
pub fn read_book_page(r: Reader<'_>) -> Result<BookPage>
```

Decode a [`BookPage`](#bookpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_page_reply

```rust
pub fn write_book_page_reply(
    b: Builder<'_>,
    v: &Result<BookPage, PluginError>,
) -> Result<()>
```

Encode a `BookPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_book_page_reply

```rust
pub fn read_book_page_reply(r: Reader<'_>) -> Result<Result<BookPage, PluginError>>
```

Decode a `BookPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_book_lookup

```rust
pub fn write_book_lookup(b: Builder<'_>, v: &BookLookup) -> Result<()>
```

Encode a [`BookLookup`](#booklookup) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_lookup

```rust
pub fn read_book_lookup(r: Reader<'_>) -> Result<BookLookup>
```

Decode a [`BookLookup`](#booklookup) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_library_edition

```rust
pub fn write_library_edition(b: Builder<'_>, v: &LibraryEdition) -> Result<()>
```

Encode a [`LibraryEdition`](#libraryedition) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_library_edition

```rust
pub fn read_library_edition(r: Reader<'_>) -> Result<LibraryEdition>
```

Decode a [`LibraryEdition`](#libraryedition) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_library_name

```rust
pub fn write_library_name(b: Builder<'_>, v: &LibraryName) -> Result<()>
```

Encode a [`LibraryName`](#libraryname) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_library_name

```rust
pub fn read_library_name(r: Reader<'_>) -> Result<LibraryName>
```

Decode a [`LibraryName`](#libraryname) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_library_book

```rust
pub fn write_library_book(b: Builder<'_>, v: &LibraryBook) -> Result<()>
```

Encode a [`LibraryBook`](#librarybook) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_library_book

```rust
pub fn read_library_book(r: Reader<'_>) -> Result<LibraryBook>
```

Decode a [`LibraryBook`](#librarybook) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_library_book_reply

```rust
pub fn write_library_book_reply(
    b: Builder<'_>,
    v: &Result<LibraryBook, PluginError>,
) -> Result<()>
```

Encode a `LibraryBookReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_library_book_reply

```rust
pub fn read_library_book_reply(r: Reader<'_>) -> Result<Result<LibraryBook, PluginError>>
```

Decode a `LibraryBookReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_name_query

```rust
pub fn write_name_query(b: Builder<'_>, v: &NameQuery) -> Result<()>
```

Encode a [`NameQuery`](#namequery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_name_query

```rust
pub fn read_name_query(r: Reader<'_>) -> Result<NameQuery>
```

Decode a [`NameQuery`](#namequery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_name_page

```rust
pub fn write_name_page(b: Builder<'_>, v: &NamePage) -> Result<()>
```

Encode a [`NamePage`](#namepage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_name_page

```rust
pub fn read_name_page(r: Reader<'_>) -> Result<NamePage>
```

Decode a [`NamePage`](#namepage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_name_page_reply

```rust
pub fn write_name_page_reply(
    b: Builder<'_>,
    v: &Result<NamePage, PluginError>,
) -> Result<()>
```

Encode a `NamePageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_name_page_reply

```rust
pub fn read_name_page_reply(r: Reader<'_>) -> Result<Result<NamePage, PluginError>>
```

Decode a `NamePageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_download_query

```rust
pub fn write_download_query(b: Builder<'_>, v: &DownloadQuery) -> Result<()>
```

Encode a [`DownloadQuery`](#downloadquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_query

```rust
pub fn read_download_query(r: Reader<'_>) -> Result<DownloadQuery>
```

Decode a [`DownloadQuery`](#downloadquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_entry

```rust
pub fn write_download_entry(b: Builder<'_>, v: &DownloadEntry) -> Result<()>
```

Encode a [`DownloadEntry`](#downloadentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_entry

```rust
pub fn read_download_entry(r: Reader<'_>) -> Result<DownloadEntry>
```

Decode a [`DownloadEntry`](#downloadentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_page

```rust
pub fn write_download_page(b: Builder<'_>, v: &DownloadPage) -> Result<()>
```

Encode a [`DownloadPage`](#downloadpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_page

```rust
pub fn read_download_page(r: Reader<'_>) -> Result<DownloadPage>
```

Decode a [`DownloadPage`](#downloadpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_page_reply

```rust
pub fn write_download_page_reply(
    b: Builder<'_>,
    v: &Result<DownloadPage, PluginError>,
) -> Result<()>
```

Encode a `DownloadPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_download_page_reply

```rust
pub fn read_download_page_reply(
    r: Reader<'_>,
) -> Result<Result<DownloadPage, PluginError>>
```

Decode a `DownloadPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_download_ask

```rust
pub fn write_download_ask(b: Builder<'_>, v: &DownloadAsk) -> Result<()>
```

Encode a [`DownloadAsk`](#downloadask) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_ask

```rust
pub fn read_download_ask(r: Reader<'_>) -> Result<DownloadAsk>
```

Decode a [`DownloadAsk`](#downloadask) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_asked

```rust
pub fn write_download_asked(b: Builder<'_>, v: &DownloadAsked) -> Result<()>
```

Encode a [`DownloadAsked`](#downloadasked) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_download_asked

```rust
pub fn read_download_asked(r: Reader<'_>) -> Result<DownloadAsked>
```

Decode a [`DownloadAsked`](#downloadasked) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_download_ask_reply

```rust
pub fn write_download_ask_reply(
    b: Builder<'_>,
    v: &Result<DownloadAsked, PluginError>,
) -> Result<()>
```

Encode a `DownloadAskReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_download_ask_reply

```rust
pub fn read_download_ask_reply(
    r: Reader<'_>,
) -> Result<Result<DownloadAsked, PluginError>>
```

Decode a `DownloadAskReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_holding_query

```rust
pub fn write_holding_query(b: Builder<'_>, v: &HoldingQuery) -> Result<()>
```

Encode a [`HoldingQuery`](#holdingquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_holding_query

```rust
pub fn read_holding_query(r: Reader<'_>) -> Result<HoldingQuery>
```

Decode a [`HoldingQuery`](#holdingquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_holding_entry

```rust
pub fn write_holding_entry(b: Builder<'_>, v: &HoldingEntry) -> Result<()>
```

Encode a [`HoldingEntry`](#holdingentry) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_holding_entry

```rust
pub fn read_holding_entry(r: Reader<'_>) -> Result<HoldingEntry>
```

Decode a [`HoldingEntry`](#holdingentry) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_holding_page

```rust
pub fn write_holding_page(b: Builder<'_>, v: &HoldingPage) -> Result<()>
```

Encode a [`HoldingPage`](#holdingpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_holding_page

```rust
pub fn read_holding_page(r: Reader<'_>) -> Result<HoldingPage>
```

Decode a [`HoldingPage`](#holdingpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_holding_page_reply

```rust
pub fn write_holding_page_reply(
    b: Builder<'_>,
    v: &Result<HoldingPage, PluginError>,
) -> Result<()>
```

Encode a `HoldingPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_holding_page_reply

```rust
pub fn read_holding_page_reply(r: Reader<'_>) -> Result<Result<HoldingPage, PluginError>>
```

Decode a `HoldingPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_fingerprint_query

```rust
pub fn write_fingerprint_query(b: Builder<'_>, v: &FingerprintQuery) -> Result<()>
```

Encode a [`FingerprintQuery`](#fingerprintquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fingerprint_query

```rust
pub fn read_fingerprint_query(r: Reader<'_>) -> Result<FingerprintQuery>
```

Decode a [`FingerprintQuery`](#fingerprintquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_audio_fingerprint

```rust
pub fn write_audio_fingerprint(b: Builder<'_>, v: &AudioFingerprint) -> Result<()>
```

Encode a [`AudioFingerprint`](#audiofingerprint) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_audio_fingerprint

```rust
pub fn read_audio_fingerprint(r: Reader<'_>) -> Result<AudioFingerprint>
```

Decode a [`AudioFingerprint`](#audiofingerprint) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fingerprinted_copy

```rust
pub fn write_fingerprinted_copy(b: Builder<'_>, v: &FingerprintedCopy) -> Result<()>
```

Encode a [`FingerprintedCopy`](#fingerprintedcopy) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fingerprinted_copy

```rust
pub fn read_fingerprinted_copy(r: Reader<'_>) -> Result<FingerprintedCopy>
```

Decode a [`FingerprintedCopy`](#fingerprintedcopy) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fingerprint_page

```rust
pub fn write_fingerprint_page(b: Builder<'_>, v: &FingerprintPage) -> Result<()>
```

Encode a [`FingerprintPage`](#fingerprintpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fingerprint_page

```rust
pub fn read_fingerprint_page(r: Reader<'_>) -> Result<FingerprintPage>
```

Decode a [`FingerprintPage`](#fingerprintpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fingerprint_page_reply

```rust
pub fn write_fingerprint_page_reply(
    b: Builder<'_>,
    v: &Result<FingerprintPage, PluginError>,
) -> Result<()>
```

Encode a `FingerprintPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_fingerprint_page_reply

```rust
pub fn read_fingerprint_page_reply(
    r: Reader<'_>,
) -> Result<Result<FingerprintPage, PluginError>>
```

Decode a `FingerprintPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_fingerprint_read

```rust
pub fn write_fingerprint_read(b: Builder<'_>, v: &FingerprintRead) -> Result<()>
```

Encode a [`FingerprintRead`](#fingerprintread) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fingerprint_read

```rust
pub fn read_fingerprint_read(r: Reader<'_>) -> Result<FingerprintRead>
```

Decode a [`FingerprintRead`](#fingerprintread) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fingerprint_bytes

```rust
pub fn write_fingerprint_bytes(b: Builder<'_>, v: &FingerprintBytes) -> Result<()>
```

Encode a [`FingerprintBytes`](#fingerprintbytes) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_fingerprint_bytes

```rust
pub fn read_fingerprint_bytes(r: Reader<'_>) -> Result<FingerprintBytes>
```

Decode a [`FingerprintBytes`](#fingerprintbytes) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_fingerprint_bytes_reply

```rust
pub fn write_fingerprint_bytes_reply(
    b: Builder<'_>,
    v: &Result<FingerprintBytes, PluginError>,
) -> Result<()>
```

Encode a `FingerprintBytesReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_fingerprint_bytes_reply

```rust
pub fn read_fingerprint_bytes_reply(
    r: Reader<'_>,
) -> Result<Result<FingerprintBytes, PluginError>>
```

Decode a `FingerprintBytesReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_listing_query

```rust
pub fn write_listing_query(b: Builder<'_>, v: &ListingQuery) -> Result<()>
```

Encode a [`ListingQuery`](#listingquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listing_query

```rust
pub fn read_listing_query(r: Reader<'_>) -> Result<ListingQuery>
```

Decode a [`ListingQuery`](#listingquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_edition_listing

```rust
pub fn write_edition_listing(b: Builder<'_>, v: &EditionListing) -> Result<()>
```

Encode a [`EditionListing`](#editionlisting) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_edition_listing

```rust
pub fn read_edition_listing(r: Reader<'_>) -> Result<EditionListing>
```

Decode a [`EditionListing`](#editionlisting) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listing_page

```rust
pub fn write_listing_page(b: Builder<'_>, v: &ListingPage) -> Result<()>
```

Encode a [`ListingPage`](#listingpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_listing_page

```rust
pub fn read_listing_page(r: Reader<'_>) -> Result<ListingPage>
```

Decode a [`ListingPage`](#listingpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_listing_page_reply

```rust
pub fn write_listing_page_reply(
    b: Builder<'_>,
    v: &Result<ListingPage, PluginError>,
) -> Result<()>
```

Encode a `ListingPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_listing_page_reply

```rust
pub fn read_listing_page_reply(r: Reader<'_>) -> Result<Result<ListingPage, PluginError>>
```

Decode a `ListingPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_store_search

```rust
pub fn write_store_search(b: Builder<'_>, v: &StoreSearch) -> Result<()>
```

Encode a [`StoreSearch`](#storesearch) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_store_search

```rust
pub fn read_store_search(r: Reader<'_>) -> Result<StoreSearch>
```

Decode a [`StoreSearch`](#storesearch) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_store_listing

```rust
pub fn write_store_listing(b: Builder<'_>, v: &StoreListing) -> Result<()>
```

Encode a [`StoreListing`](#storelisting) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_store_listing

```rust
pub fn read_store_listing(r: Reader<'_>) -> Result<StoreListing>
```

Decode a [`StoreListing`](#storelisting) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_store_book

```rust
pub fn write_store_book(b: Builder<'_>, v: &StoreBook) -> Result<()>
```

Encode a [`StoreBook`](#storebook) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_store_book

```rust
pub fn read_store_book(r: Reader<'_>) -> Result<StoreBook>
```

Decode a [`StoreBook`](#storebook) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_store_book_page

```rust
pub fn write_store_book_page(b: Builder<'_>, v: &StoreBookPage) -> Result<()>
```

Encode a [`StoreBookPage`](#storebookpage) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_store_book_page

```rust
pub fn read_store_book_page(r: Reader<'_>) -> Result<StoreBookPage>
```

Decode a [`StoreBookPage`](#storebookpage) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_store_book_page_reply

```rust
pub fn write_store_book_page_reply(
    b: Builder<'_>,
    v: &Result<StoreBookPage, PluginError>,
) -> Result<()>
```

Encode a `StoreBookPageReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_store_book_page_reply

```rust
pub fn read_store_book_page_reply(
    r: Reader<'_>,
) -> Result<Result<StoreBookPage, PluginError>>
```

Decode a `StoreBookPageReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_shelf_info

```rust
pub fn write_shelf_info(b: Builder<'_>, v: &ShelfInfo) -> Result<()>
```

Encode a [`ShelfInfo`](#shelfinfo) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_shelf_info

```rust
pub fn read_shelf_info(r: Reader<'_>) -> Result<ShelfInfo>
```

Decode a [`ShelfInfo`](#shelfinfo) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_shelf_list

```rust
pub fn write_shelf_list(b: Builder<'_>, v: &ShelfList) -> Result<()>
```

Encode a [`ShelfList`](#shelflist) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_shelf_list

```rust
pub fn read_shelf_list(r: Reader<'_>) -> Result<ShelfList>
```

Decode a [`ShelfList`](#shelflist) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_shelf_list_reply

```rust
pub fn write_shelf_list_reply(
    b: Builder<'_>,
    v: &Result<ShelfList, PluginError>,
) -> Result<()>
```

Encode a `ShelfListReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_shelf_list_reply

```rust
pub fn read_shelf_list_reply(r: Reader<'_>) -> Result<Result<ShelfList, PluginError>>
```

Decode a `ShelfListReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_shelf_query

```rust
pub fn write_shelf_query(b: Builder<'_>, v: &ShelfQuery) -> Result<()>
```

Encode a [`ShelfQuery`](#shelfquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_shelf_query

```rust
pub fn read_shelf_query(r: Reader<'_>) -> Result<ShelfQuery>
```

Decode a [`ShelfQuery`](#shelfquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_match_book

```rust
pub fn write_match_book(b: Builder<'_>, v: &MatchBook) -> Result<()>
```

Encode a [`MatchBook`](#matchbook) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_match_book

```rust
pub fn read_match_book(r: Reader<'_>) -> Result<MatchBook>
```

Decode a [`MatchBook`](#matchbook) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_match_query

```rust
pub fn write_match_query(b: Builder<'_>, v: &MatchQuery) -> Result<()>
```

Encode a [`MatchQuery`](#matchquery) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_match_query

```rust
pub fn read_match_query(r: Reader<'_>) -> Result<MatchQuery>
```

Decode a [`MatchQuery`](#matchquery) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_offer

```rust
pub fn write_book_offer(b: Builder<'_>, v: &BookOffer) -> Result<()>
```

Encode a [`BookOffer`](#bookoffer) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_offer

```rust
pub fn read_book_offer(r: Reader<'_>) -> Result<BookOffer>
```

Decode a [`BookOffer`](#bookoffer) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_match

```rust
pub fn write_book_match(b: Builder<'_>, v: &BookMatch) -> Result<()>
```

Encode a [`BookMatch`](#bookmatch) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_match

```rust
pub fn read_book_match(r: Reader<'_>) -> Result<BookMatch>
```

Decode a [`BookMatch`](#bookmatch) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_matches

```rust
pub fn write_book_matches(b: Builder<'_>, v: &BookMatches) -> Result<()>
```

Encode a [`BookMatches`](#bookmatches) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_matches

```rust
pub fn read_book_matches(r: Reader<'_>) -> Result<BookMatches>
```

Decode a [`BookMatches`](#bookmatches) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### write_book_matches_reply

```rust
pub fn write_book_matches_reply(
    b: Builder<'_>,
    v: &Result<BookMatches, PluginError>,
) -> Result<()>
```

Encode a `BookMatchesReply` union from a typed result.

#### Errors

Returns a Cap'n Proto error when a nested field cannot be encoded.

### read_book_matches_reply

```rust
pub fn read_book_matches_reply(r: Reader<'_>) -> Result<Result<BookMatches, PluginError>>
```

Decode a `BookMatchesReply` union into a typed result.

#### Errors

Returns a Cap'n Proto error when the discriminant names no known arm or a
field is malformed. A default (all-zero) union reads as its first arm.

### write_book_radar_axis

```rust
pub fn write_book_radar_axis(b: Builder<'_>, v: &BookRadarAxis) -> Result<()>
```

Encode a [`BookRadarAxis`](#bookradaraxis) onto a Cap'n Proto builder.

#### Errors

Returns a Cap'n Proto error when a list is too long or a nested field cannot be encoded.

### read_book_radar_axis

```rust
pub fn read_book_radar_axis(r: Reader<'_>) -> Result<BookRadarAxis>
```

Decode a [`BookRadarAxis`](#bookradaraxis) from a Cap'n Proto reader.

#### Errors

Returns a Cap'n Proto error when a text field is not UTF-8 or a pointer is malformed.

### read_any_message

```rust
pub fn read_any_message(selector: u16, bytes: &[u8]) -> Result<()>
```

Decodes `bytes` as an unpacked single-segment Cap'n Proto message whose
root is the struct `selector` names, through that struct's `read_*`
codec, and drops the result.

Harness entry point for the `abi_decode` fuzz target and its corpus
replay: every generated decoder runs with a traversal budget derived
from the input size and a fixed nesting limit, so a small buffer cannot
expand into a large graph.

#### Errors

Returns the Cap'n Proto error the framing or the codec reports, or a
failure for a selector at or past [`READ_ANY_COUNT`](#read_any_count).

### roundtrip_any_message

```rust
pub fn roundtrip_any_message(selector: u16, bytes: &[u8]) -> Result<(), RoundTripFailure>
```

Decodes `bytes` as the struct `selector` names (as [`read_any_message`](#read_any_message)
does), writes the value back through that struct's `write_*` codec,
decodes the result and requires it to equal the first value.

Harness entry point for the `abi_roundtrip` fuzz target and its corpus
replay. The first decode runs under the same traversal and nesting
budget as [`read_any_message`](#read_any_message); the re-decode runs on bytes this crate
produced from an already bounded value, so it uses the default budget.
Equality is the DTO's `PartialEq`; because `NaN != NaN`, two values
that `PartialEq` separates still count as equal when their `Debug`
renderings agree (a field-by-field comparison that prints every NaN
the same way and keeps `-0.0` apart from `0.0`) and the re-decoded
value re-encodes to the same bytes (which also covers fields whose
`Debug` redacts).

#### Errors

[`RoundTripFailure::Rejected`](#roundtripfailure) when the input does not decode or the
selector is at or past [`READ_ANY_COUNT`](#read_any_count); [`RoundTripFailure::Codec`](#roundtripfailure)
when the decoded value does not survive `write_*` then `read_*` intact.

## Constants

### READ_ANY_COUNT

```rust
pub const READ_ANY_COUNT: u16 = 363;
```

Number of root structs [`read_any_message`](#read_any_message) can decode; selectors are
`0..READ_ANY_COUNT` in schema order.
