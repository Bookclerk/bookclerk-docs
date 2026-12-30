# bookclerk_plugin_sdk::protocol

Shared role method names and typed method payloads.

Audience: guest authors who need the Cap'n Proto method parameter / result
structs (generated from `schema/plugin.capnp`) without depending on host
crates. Wire types live in `bookclerk_plugin_abi`; this module re-exports
them for a stable SDK import path.

## Trust boundary

External plugins are **untrusted** relative to the host. The host must never
hand them `library.db`, `master.key`, or the Bookclerk files-dir root. Plugins
receive only a scoped `plugin_data_dir` / `cache_dir`, and credentials are
host-mediated (login returns a blob the host seals; scan and fetch receive
that blob from the host). Scan returns book DTOs for the host to upsert.

Prefer product docs under `docs/plugins/README.md` for jail / capability rules.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PROTOCOL_NAME`](#protocol_name) | constant | Logical ABI identifier for diagnostics (not a `plugin.toml` field). |
| [`MAX_RPC_LINE_BYTES`](#max_rpc_line_bytes) | constant | Maximum length of one framed bridge line in bytes (including newline). |

## Re-exports

- [`bookclerk_plugin_abi::Abridgement`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#abridgement)
- [`bookclerk_plugin_abi::AccountCredential`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#accountcredential)
- [`bookclerk_plugin_abi::AccountPermissionGrant`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#accountpermissiongrant)
- [`bookclerk_plugin_abi::AuthenticateUserParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#authenticateuserparams)
- [`bookclerk_plugin_abi::Brand`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#brand)
- [`bookclerk_plugin_abi::CatalogCapabilities`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogcapabilities)
- [`bookclerk_plugin_abi::CatalogDetail`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogdetail)
- [`bookclerk_plugin_abi::CatalogDetailParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogdetailparams)
- [`bookclerk_plugin_abi::CatalogField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogfield)
- [`bookclerk_plugin_abi::CatalogHit`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cataloghit)
- [`bookclerk_plugin_abi::CatalogHits`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cataloghits)
- [`bookclerk_plugin_abi::CatalogSort`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#catalogsort)
- [`bookclerk_plugin_abi::ChapterKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#chapterkind)
- [`bookclerk_plugin_abi::ChapterMarker`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#chaptermarker)
- [`bookclerk_plugin_abi::CliArg`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliarg)
- [`bookclerk_plugin_abi::CliArgKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliargkind)
- [`bookclerk_plugin_abi::CliArgSpec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliargspec)
- [`bookclerk_plugin_abi::CliCommandSpec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#clicommandspec)
- [`bookclerk_plugin_abi::CliInvokeParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliinvokeparams)
- [`bookclerk_plugin_abi::CliInvokeResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#cliinvokeresult)
- [`bookclerk_plugin_abi::CliSchema`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#clischema)
- [`bookclerk_plugin_abi::ConfigOption`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#configoption)
- [`bookclerk_plugin_abi::ConfigOptionValue`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#configoptionvalue)
- [`bookclerk_plugin_abi::Credit`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#credit)
- [`bookclerk_plugin_abi::CreditLevel`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditlevel)
- [`bookclerk_plugin_abi::CreditRole`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditrole)
- [`bookclerk_plugin_abi::CreditSale`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#creditsale)
- [`bookclerk_plugin_abi::EntityListing`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#entitylisting)
- [`bookclerk_plugin_abi::EntityProfile`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#entityprofile)
- [`bookclerk_plugin_abi::EventPollResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#eventpollresult)
- [`bookclerk_plugin_abi::ExpandCandidatesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#expandcandidatesparams)
- [`bookclerk_plugin_abi::Explicitness`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#explicitness)
- [`bookclerk_plugin_abi::ExpressionKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#expressionkind)
- [`bookclerk_plugin_abi::ExternalUser`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#externaluser)
- [`bookclerk_plugin_abi::FeedAttribution`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedattribution)
- [`bookclerk_plugin_abi::FeedDescriptor`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feeddescriptor)
- [`bookclerk_plugin_abi::FeedEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedentry)
- [`bookclerk_plugin_abi::FeedKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedkind)
- [`bookclerk_plugin_abi::FeedList`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedlist)
- [`bookclerk_plugin_abi::FeedPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#feedpage)
- [`bookclerk_plugin_abi::FetchBody`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchbody)
- [`bookclerk_plugin_abi::FetchOptions`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchoptions)
- [`bookclerk_plugin_abi::FetchReader`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchreader)
- [`bookclerk_plugin_abi::FetchResume`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchresume)
- [`bookclerk_plugin_abi::FetchTitleParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchtitleparams)
- [`bookclerk_plugin_abi::FetchedFileRole`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#fetchedfilerole)
- [`bookclerk_plugin_abi::FetchedStream`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#fetchedstream)
- [`bookclerk_plugin_abi::FinishedState`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#finishedstate)
- [`bookclerk_plugin_abi::HoldingAccess`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#holdingaccess)
- [`bookclerk_plugin_abi::Identifier`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#identifier)
- [`bookclerk_plugin_abi::IdentifierScheme`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#identifierscheme)
- [`bookclerk_plugin_abi::ListContributorParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listcontributorparams)
- [`bookclerk_plugin_abi::ListDealsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listdealsparams)
- [`bookclerk_plugin_abi::ListSeriesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listseriesparams)
- [`bookclerk_plugin_abi::ListWantedTitlesParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listwantedtitlesparams)
- [`bookclerk_plugin_abi::ListeningProgress`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningprogress)
- [`bookclerk_plugin_abi::ListeningSession`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsession)
- [`bookclerk_plugin_abi::ListeningSessionsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsessionsparams)
- [`bookclerk_plugin_abi::ListeningSessionsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#listeningsessionsresult)
- [`bookclerk_plugin_abi::LoginCompleteParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#logincompleteparams)
- [`bookclerk_plugin_abi::LoginParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginparams)
- [`bookclerk_plugin_abi::LoginResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginresult)
- [`bookclerk_plugin_abi::LoginStartResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#loginstartresult)
- [`bookclerk_plugin_abi::MediaKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediakind)
- [`bookclerk_plugin_abi::MediaSupport`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#mediasupport)
- [`bookclerk_plugin_abi::OfferedAacProfile`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#offeredaacprofile)
- [`bookclerk_plugin_abi::OfferedCodec`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#offeredcodec)
- [`bookclerk_plugin_abi::OriginHeader`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#originheader)
- [`bookclerk_plugin_abi::OutputLocalContextDto`](../../../internals/crates/bookclerk_plugin_abi/kind.md#outputlocalcontextdto)
- [`bookclerk_plugin_abi::PersonalFields`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalfields)
- [`bookclerk_plugin_abi::PersonalMatch`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalmatch)
- [`bookclerk_plugin_abi::PersonalStateChange`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalstatechange)
- [`bookclerk_plugin_abi::PersonalStateEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalstateentry)
- [`bookclerk_plugin_abi::PersonalTitleRef`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personaltitleref)
- [`bookclerk_plugin_abi::PersonalWriteOutcome`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalwriteoutcome)
- [`bookclerk_plugin_abi::PersonalWriteStatus`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#personalwritestatus)
- [`bookclerk_plugin_abi::PlainFetch`](../../../internals/crates/bookclerk_plugin_abi/fetch_stream.md#plainfetch)
- [`bookclerk_plugin_abi::PortalAuthMode`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#portalauthmode)
- [`bookclerk_plugin_abi::PurchaseHint`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehint)
- [`bookclerk_plugin_abi::PurchaseHintParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintparams)
- [`bookclerk_plugin_abi::PurchaseHintResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintresult)
- [`bookclerk_plugin_abi::PurchaseHintsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintsparams)
- [`bookclerk_plugin_abi::PurchaseHintsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#purchasehintsresult)
- [`bookclerk_plugin_abi::QualityOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffer)
- [`bookclerk_plugin_abi::QualityOffersParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffersparams)
- [`bookclerk_plugin_abi::QualityOffersResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#qualityoffersresult)
- [`bookclerk_plugin_abi::RatingScale`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingscale)
- [`bookclerk_plugin_abi::RatingScaleKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#ratingscalekind)
- [`bookclerk_plugin_abi::ReadFeedParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readfeedparams)
- [`bookclerk_plugin_abi::ReadPersonalStateParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readpersonalstateparams)
- [`bookclerk_plugin_abi::ReadPersonalStateResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readpersonalstateresult)
- [`bookclerk_plugin_abi::ReadingStatus`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#readingstatus)
- [`bookclerk_plugin_abi::RefreshCredentialsParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#refreshcredentialsparams)
- [`bookclerk_plugin_abi::RefreshCredentialsResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#refreshcredentialsresult)
- [`bookclerk_plugin_abi::RevokeAccountParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#revokeaccountparams)
- [`bookclerk_plugin_abi::ScanBook`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanbook)
- [`bookclerk_plugin_abi::ScanEntitlement`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanentitlement)
- [`bookclerk_plugin_abi::ScanLibraryParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanlibraryparams)
- [`bookclerk_plugin_abi::ScanPage`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanpage)
- [`bookclerk_plugin_abi::ScanParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#scanparams)
- [`bookclerk_plugin_abi::SearchCatalogParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#searchcatalogparams)
- [`bookclerk_plugin_abi::SeriesEntry`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#seriesentry)
- [`bookclerk_plugin_abi::SignInField`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfield)
- [`bookclerk_plugin_abi::SignInFieldKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfieldkind)
- [`bookclerk_plugin_abi::SignInFieldOption`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinfieldoption)
- [`bookclerk_plugin_abi::SignInForm`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinform)
- [`bookclerk_plugin_abi::SignInOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinoffer)
- [`bookclerk_plugin_abi::SignInRequest`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinrequest)
- [`bookclerk_plugin_abi::SignInResponse`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#signinresponse)
- [`bookclerk_plugin_abi::SourceAccount`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#sourceaccount)
- [`bookclerk_plugin_abi::SourceAccounts`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#sourceaccounts)
- [`bookclerk_plugin_abi::SyncListeningResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#synclisteningresult)
- [`bookclerk_plugin_abi::TitleQualityOffer`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#titlequalityoffer)
- [`bookclerk_plugin_abi::WantedTitle`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wantedtitle)
- [`bookclerk_plugin_abi::WantedTitles`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#wantedtitles)
- [`bookclerk_plugin_abi::WorkKind`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#workkind)
- [`bookclerk_plugin_abi::WritePersonalStateParams`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#writepersonalstateparams)
- [`bookclerk_plugin_abi::WritePersonalStateResult`](../../../internals/crates/bookclerk_plugin_abi_wire/generated.md#writepersonalstateresult)

## Constants

### PROTOCOL_NAME

```rust
pub const PROTOCOL_NAME: &str = "workers-rpc";
```

Logical ABI identifier for diagnostics (not a `plugin.toml` field).

Manifests advertise compatibility via `api_version` only.

### MAX_RPC_LINE_BYTES

```rust
pub const MAX_RPC_LINE_BYTES: usize = _;
```

Maximum length of one framed bridge line in bytes (including newline).

Used by the workerd bridge framing. Currently 16 MiB.
