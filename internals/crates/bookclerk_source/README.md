# bookclerk_source

Host-side content-source traits plus the storefront types guests share.

## Audience

Host registration code and the plugin host adapter implementing
[`ContentSource`](#contentsource). The types a storefront guest also needs (DTOs, ABI
conversions, listing / record helpers) live in the slim
[`bookclerk_storefront`](../bookclerk_storefront/README.md) crate and are re-exported here unchanged, so host
code keeps importing them from `bookclerk_source`. Guests depend on
`bookclerk-storefront` directly and never link this crate, which pulls in
the library store and host configuration.

Product narrative: `docs/plugins/README.md`. Style: `docs/contributing/code-documentation.md`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ScratchBudget`](#scratchbudget) | trait | The scratch one fetch may fill, taken from a quota that every acquire of the install shares. |
| [`ContentSource`](#contentsource) | trait | Pluggable audiobook storefront (auth, scan, fetch, catalog). |
| [`FetchOptions`](#fetchoptions) | struct | Options passed to `crate::ContentSource::fetch_title`. |
| [`FixedScratch`](#fixedscratch) | struct | A budget of a fixed number of bytes that nothing else shares. |
| [`CredentialRefresh`](#credentialrefresh) | struct | What `ContentSource::refresh_credentials` did. |
| [`PersonalStateSupport`](#personalstatesupport) | struct | Which parts of an account holder's own state a store reads and writes (the guest's declared `CatalogCapabilities.personalReads` and `personalWrites`). See `docs/adr/store-personal-state.md`. |
| [`PersonalStateQuery`](#personalstatequery) | struct | One `ContentSource::read_personal_state` request. |
| [`PersonalWriteReply`](#personalwritereply) | struct | What a store did with one batch of personal-state changes. |
| [`DownloadOptions`](#downloadoptions) | struct | Options for acquire / fetch packaging and naming. |
| [`PersonalSyncSummary`](#personalsyncsummary) | struct | What one sync run of one account did. |
| [`SourceRegistry`](#sourceregistry) | struct | Maps a registry address to an installed `ContentSource`. |
| [`DeclaredAccountPermission`](#declaredaccountpermission) | struct | One outside service a storefront may ask an account's owner to allow, in the plugin's own words (`[[account_permissions]]`). |
| [`ScratchDenied`](#scratchdenied) | enum | Why a `ScratchBudget` gave a fetch no more room. |
| [`PortalAuthMode`](#portalauthmode) | enum | How the connect portal authenticates this source. |
| [`sync_first_wanted_titles`](#sync_first_wanted_titles) | function | Syncs an account's want-to-read list with its patron's wishlist when the account has never synced, before its first scan. The list is short and the library may take many minutes to arrive, so the patron sees their wishes, and Discover learns from them, right after linking. Later runs leave the list to the sync after the scan (`sync_personal_state`), which knows what the patron has bought since. |
| [`sync_personal_state`](#sync_personal_state) | function | Syncs `account_id`'s patron state with the store. |
| [`sync_personal_state_before_play`](#sync_personal_state_before_play) | function | Syncs one work's patron state with the store before a play session opens. |
| [`account_refresh_lock`](#account_refresh_lock) | function | The lock every caller of `ContentSource::refresh_credentials` holds for one account (plugin key, account id) while it refreshes. |
| [`revoke_credentials_default`](#revoke_credentials_default) | function | Shared revoke path for plugins that seal as `.plugin.auth` (and legacy names). |
| [`source_scope`](#source_scope) | function | Opens the `SourceScope` for `source`: rows are isolated by its `ContentSource::plugin_key` and labelled with its `ContentSource::id`. |
| [`RESUME_MANIFEST`](#resume_manifest) | constant | Name of the manifest the host keeps in a resume folder (and the prefix of its staged copy). It is small bounded metadata (one entry per fetched file), so neither the drain's budget nor the acquire's scratch quota counts it: both measure the same bytes, the files' own. |

## Re-exports

- [`bookclerk_storefront::money::money_label`](../bookclerk_storefront/money.md#money_label)
- [`bookclerk_storefront::audio_extension`](../bookclerk_storefront/README.md#audio_extension)
- [`bookclerk_storefront::default_preferred_language`](../bookclerk_storefront/README.md#default_preferred_language)
- [`bookclerk_storefront::extension_from_bytes`](../bookclerk_storefront/README.md#extension_from_bytes)
- [`bookclerk_storefront::extension_from_content_type`](../bookclerk_storefront/README.md#extension_from_content_type)
- [`bookclerk_storefront::extension_from_url`](../bookclerk_storefront/README.md#extension_from_url)
- [`bookclerk_storefront::language_rank`](../bookclerk_storefront/README.md#language_rank)
- [`bookclerk_storefront::listing`](../bookclerk_storefront/listing.md)
- [`bookclerk_storefront::normalize_language`](../bookclerk_language/README.md#normalize_language)
- [`bookclerk_storefront::records`](../bookclerk_storefront/records.md)
- [`bookclerk_storefront::AccountMatch`](../bookclerk_storefront/README.md#accountmatch)
- [`bookclerk_storefront::CatalogHit`](../bookclerk_storefront/README.md#cataloghit)
- [`bookclerk_storefront::CatalogSearchField`](../bookclerk_storefront/README.md#catalogsearchfield)
- [`bookclerk_storefront::CatalogSearchOpts`](../bookclerk_storefront/README.md#catalogsearchopts)
- [`bookclerk_storefront::CatalogSearchSort`](../bookclerk_storefront/README.md#catalogsearchsort)
- [`bookclerk_storefront::CatalogSortDir`](../bookclerk_storefront/README.md#catalogsortdir)
- [`bookclerk_storefront::ChapterKind`](../bookclerk_plugin_abi_wire/generated.md#chapterkind)
- [`bookclerk_storefront::ConfigOptionValue`](../bookclerk_storefront/README.md#configoptionvalue)
- [`bookclerk_storefront::CreditSale`](../bookclerk_storefront/money.md#creditsale)
- [`bookclerk_storefront::EntityKind`](../bookclerk_storefront/README.md#entitykind)
- [`bookclerk_storefront::EntityPage`](../bookclerk_storefront/README.md#entitypage)
- [`bookclerk_storefront::EntityQuery`](../bookclerk_storefront/README.md#entityquery)
- [`bookclerk_storefront::ExpandSeed`](../bookclerk_storefront/README.md#expandseed)
- [`bookclerk_storefront::FeedHit`](../bookclerk_storefront/README.md#feedhit)
- [`bookclerk_storefront::FeedHits`](../bookclerk_storefront/README.md#feedhits)
- [`bookclerk_storefront::FeedQuery`](../bookclerk_storefront/README.md#feedquery)
- [`bookclerk_storefront::FetchedPdf`](../bookclerk_storefront/README.md#fetchedpdf)
- [`bookclerk_storefront::ImportCredentialsOptions`](../bookclerk_storefront/README.md#importcredentialsoptions)
- [`bookclerk_storefront::LoginOptions`](../bookclerk_storefront/README.md#loginoptions)
- [`bookclerk_storefront::OAuthProgress`](../bookclerk_storefront/README.md#oauthprogress)
- [`bookclerk_storefront::OfferTerms`](../bookclerk_storefront/money.md#offerterms)
- [`bookclerk_storefront::PlainAudioPart`](../bookclerk_storefront/README.md#plainaudiopart)
- [`bookclerk_storefront::PlainFetch`](../bookclerk_storefront/README.md#plainfetch)
- [`bookclerk_storefront::PriceLookup`](../bookclerk_plugin_abi_wire/generated.md#pricelookup)
- [`bookclerk_storefront::PricedAnswer`](../bookclerk_storefront/README.md#pricedanswer)
- [`bookclerk_storefront::PricedListing`](../bookclerk_storefront/README.md#pricedlisting)
- [`bookclerk_storefront::PurchaseHintOpts`](../bookclerk_storefront/README.md#purchasehintopts)
- [`bookclerk_storefront::Result`](../bookclerk_storefront/README.md#result)
- [`bookclerk_storefront::ScanOptions`](../bookclerk_storefront/README.md#scanoptions)
- [`bookclerk_storefront::ScanSummary`](../bookclerk_storefront/README.md#scansummary)
- [`bookclerk_storefront::SignInHttpRequest`](../bookclerk_storefront/README.md#signinhttprequest)
- [`bookclerk_storefront::SignInHttpResponse`](../bookclerk_storefront/README.md#signinhttpresponse)
- [`bookclerk_storefront::SignInRoute`](../bookclerk_storefront/README.md#signinroute)
- [`bookclerk_storefront::SourceAccount`](../bookclerk_storefront/README.md#sourceaccount)
- [`bookclerk_storefront::SourceBrand`](../bookclerk_storefront/README.md#sourcebrand)
- [`bookclerk_storefront::SourceConfigOption`](../bookclerk_storefront/README.md#sourceconfigoption)
- [`bookclerk_storefront::SourceError`](../bookclerk_storefront/README.md#sourceerror)
- [`bookclerk_storefront::SourceFetch`](../bookclerk_storefront/README.md#sourcefetch)
- [`bookclerk_storefront::SourcePurchaseHint`](../bookclerk_storefront/README.md#sourcepurchasehint)
- [`bookclerk_storefront::StoreRecords`](../bookclerk_storefront/README.md#storerecords)
- [`bookclerk_storefront::TimelineCut`](../bookclerk_storefront/README.md#timelinecut)

## Modules

- [`abi`](abi.md): Host-side conversions between storefront types and the typed plugin ABI.

## Traits

### ScratchBudget

```rust
pub trait ScratchBudget: Send + Sync + Debug {
    fn cover<'life0, 'async_trait>(
        &'life0 self,
        bytes: u64,
    ) -> Pin<Box<dyn Future<Output = Result<(), ScratchDenied>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn cover_up_to<'life0, 'async_trait>(
        &'life0 self,
        bytes: u64,
    ) -> Pin<Box<dyn Future<Output = Result<u64, ScratchDenied>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

The scratch one fetch may fill, taken from a quota that every acquire of
the install shares.

Room is reserved before bytes land, so fetches that run at the same time
never pass the quota together. A fetch asks for the total it is about to
hold ([`Self::cover`](#scratchbudgetcover)); an implementation may reserve a little ahead, so
most calls cost nothing.

#### ScratchBudget::cover

```rust
fn cover<'life0, 'async_trait>(
    &'life0 self,
    bytes: u64,
) -> Pin<Box<dyn Future<Output = Result<(), ScratchDenied>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Makes sure the fetch may hold `bytes` in total.

##### Errors

[`ScratchDenied`](#scratchdenied) when that does not fit beside what others hold, or
the quota cannot be checked; what was reserved before stays.

#### ScratchBudget::cover_up_to

```rust
fn cover_up_to<'life0, 'async_trait>(
    &'life0 self,
    bytes: u64,
) -> Pin<Box<dyn Future<Output = Result<u64, ScratchDenied>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Reserves `bytes` in total, or as much of them as fits, for a step
whose output size is only guessed before it runs (an archive
expansion). Unlike [`Self::cover`](#scratchbudgetcover) it never reserves ahead, so what
is not asked for stays free for others.

##### Returns

Bytes the fetch may now hold in total: less than `bytes` when no
more fits, and more when it had more already.

##### Errors

[`ScratchDenied`](#scratchdenied) when the quota cannot be checked.

Implemented by: `FixedScratch`

### ContentSource

```rust
pub trait ContentSource: Send + Sync {
    fn id(&self) -> &str;
    fn plugin_key(&self) -> &str;
    fn plugin_instance_id(&self) -> Option<&str>;
    fn guest_pid(&self) -> Option<u32>;
    fn display_name(&self) -> &str;
    fn aliases(&self) -> &'static [&'static str];
    fn portal_auth_mode(&self) -> PortalAuthMode;
    fn portal_brand(&self) -> SourceBrand;
    fn sort_key(&self) -> u32;
    fn login<'life0, 'life1, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        opts: LoginOptions,
    ) -> Pin<Box<dyn Future<Output = Result<SourceAccount>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn login_with_oauth_progress<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        opts: LoginOptions,
        on_progress: &'life2 dyn Fn(OAuthProgress) + Send + Sync,
    ) -> Pin<Box<dyn Future<Output = Result<SourceAccount>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn sign_in_request<'life0, 'life1, 'async_trait>(
        &'life0 self,
        session_id: &'life1 str,
        request: SignInHttpRequest,
    ) -> Pin<Box<dyn Future<Output = Result<SignInHttpResponse>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn import_credentials<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        path: &'life2 Path,
        opts: ImportCredentialsOptions,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn revoke_credentials<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
    ) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn list_accounts<'life0, 'life1, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn scan<'life0, 'life1, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        opts: ScanOptions,
    ) -> Pin<Box<dyn Future<Output = Result<ScanSummary>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn fetch_title<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        title_id: &'life3 str,
        opts: &'life4 FetchOptions,
    ) -> Pin<Box<dyn Future<Output = Result<SourceFetch>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,;
    fn answers_store_records(&self) -> bool;
    fn fetch_store_records<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        title_id: &'life3 str,
        opts: &'life4 FetchOptions,
    ) -> Pin<Box<dyn Future<Output = Result<StoreRecords>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,;
    fn config_options(&self) -> &'static [SourceConfigOption];
    fn inspect_title<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        title_id: &'life3 str,
        opts: &'life4 FetchOptions,
    ) -> Pin<Box<dyn Future<Output = Result<Value>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,;
    fn search_catalog<'life0, 'life1, 'async_trait>(
        &'life0 self,
        opts: &'life1 CatalogSearchOpts,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn catalog_detail<'life0, 'life1, 'async_trait>(
        &'life0 self,
        product_id: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn answers_catalog_detail_by_product_id(&self) -> bool;
    fn answers_catalog_detail_by_isbn(&self) -> bool;
    fn catalog_detail_by_isbn<'life0, 'life1, 'async_trait>(
        &'life0 self,
        isbn: &'life1 str,
    ) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn expand_candidates<'life0, 'life1, 'async_trait>(
        &'life0 self,
        seed: &'life1 ExpandSeed,
        limit: usize,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn related_listing<'life0, 'life1, 'async_trait>(
        &'life0 self,
        seed: &'life1 ExpandSeed,
        limit: usize,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn purchase_hint<'life0, 'life1, 'async_trait>(
        &'life0 self,
        opts: &'life1 PurchaseHintOpts,
    ) -> Pin<Box<dyn Future<Output = Result<Option<SourcePurchaseHint>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn purchase_hints<'life0, 'life1, 'async_trait>(
        &'life0 self,
        opts: &'life1 [PurchaseHintOpts],
    ) -> Pin<Box<dyn Future<Output = Result<Vec<Option<SourcePurchaseHint>>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn answers_price_by_isbn(&self) -> bool;
    fn answers_price_by_asin(&self) -> bool;
    fn acquire_pace(&self) -> AcquirePace;
    fn account_permissions(&self) -> &[DeclaredAccountPermission];
    fn purchase_hint_answers<'life0, 'life1, 'async_trait>(
        &'life0 self,
        opts: &'life1 [PurchaseHintOpts],
    ) -> Pin<Box<dyn Future<Output = Result<Vec<PricedAnswer>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn answers_entity_listing(&self, kind: EntityKind) -> bool;
    fn answers_related_listing(&self) -> bool;
    fn offers_open_titles(&self) -> bool;
    fn sells_titles(&self) -> bool;
    fn list_entity<'life0, 'life1, 'async_trait>(
        &'life0 self,
        query: &'life1 EntityQuery,
    ) -> Pin<Box<dyn Future<Output = Result<Option<EntityPage>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn answers_quality_offers(&self) -> bool;
    fn quality_offers<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        title_ids: &'life3 [String],
        download: &'life4 DownloadOptions,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<Option<StreamQuality>>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,
        'life4: 'async_trait,;
    fn refresh_credentials<'life0, 'life1, 'life2, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        within: Duration,
    ) -> Pin<Box<dyn Future<Output = Result<Option<CredentialRefresh>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,;
    fn answers_feeds(&self) -> bool;
    fn list_feeds<'life0, 'async_trait>(
        &'life0 self,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<FeedDescriptor>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
    fn read_feed<'life0, 'life1, 'async_trait>(
        &'life0 self,
        query: &'life1 FeedQuery,
    ) -> Pin<Box<dyn Future<Output = Result<Option<FeedHits>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,;
    fn personal_state_support(&self) -> PersonalStateSupport;
    fn read_personal_state<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        query: &'life3 PersonalStateQuery,
    ) -> Pin<Box<dyn Future<Output = Result<Option<ReadPersonalStateResult>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn write_personal_state<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        changes: &'life3 [PersonalStateChange],
    ) -> Pin<Box<dyn Future<Output = Result<PersonalWriteReply>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn list_wanted_titles<'life0, 'life1, 'life2, 'life3, 'async_trait>(
        &'life0 self,
        scope: &'life1 SourceScope,
        account_id: &'life2 str,
        cursor: &'life3 str,
    ) -> Pin<Box<dyn Future<Output = Result<Option<WantedTitles>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,
        'life1: 'async_trait,
        'life2: 'async_trait,
        'life3: 'async_trait,;
    fn list_deals<'life0, 'async_trait>(
        &'life0 self,
        limit: usize,
    ) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
    where
        Self: 'async_trait,
        'life0: 'async_trait,;
}
```

Pluggable audiobook storefront (auth, scan, fetch, catalog).

Plugins own their id, brand, auth mode, and config parsing. Hosts register
concrete crates at startup and talk only through this trait.

All credential and library mutations go through [`SourceScope`](../bookclerk_library/scope.md#sourcescope), which
forces `source` / `provider` to this plugin's id. First-party in-repo
adapters and third-party JSON-RPC plugins share the same scope rules.

#### ContentSource::id

```rust
fn id(&self) -> &str
```

Display / CLI alias (`audible`, `libro`, …). Globally unique within one
installation; durable identity is [`Self::plugin_key`](#contentsourceplugin_key).

#### ContentSource::plugin_key

```rust
fn plugin_key(&self) -> &str
```

Provenance-qualified PluginKey when this adapter is an external guest.

Defaults to [`Self::id`](#contentsourceid) for in-crate test doubles.

#### ContentSource::plugin_instance_id

```rust
fn plugin_instance_id(&self) -> Option<&str>
```

Plugin instance that owns this deployed source.

`None` for transitional startup and in-crate adapters, which stay
addressable by [`Self::plugin_key`](#contentsourceplugin_key) and [`Self::id`](#contentsourceid). Two deployed
instances of one key each return their own id.

#### ContentSource::guest_pid

```rust
fn guest_pid(&self) -> Option<u32>
```

Native guest pid when this process spawned the source.

`None` for in-process adapters and sources that have not recorded a pid.

#### ContentSource::display_name

```rust
fn display_name(&self) -> &str
```

Human-facing store name for UI / logs.

#### ContentSource::aliases

```rust
fn aliases(&self) -> &'static [&'static str]
```

Alternate ids accepted by CLI / config (`libro.fm`, `ga`, …).

#### ContentSource::portal_auth_mode

```rust
fn portal_auth_mode(&self) -> PortalAuthMode
```

Connect-portal auth mode.

#### ContentSource::portal_brand

```rust
fn portal_brand(&self) -> SourceBrand
```

Portal button brand (colors + favicon).

#### ContentSource::sort_key

```rust
fn sort_key(&self) -> u32
```

Stable sort key for registry listing (lower first).

#### ContentSource::login

```rust
fn login<'life0, 'life1, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    opts: LoginOptions,
) -> Pin<Box<dyn Future<Output = Result<SourceAccount>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Authenticate and persist credentials via [`SourceScope`](../bookclerk_library/scope.md#sourcescope).

#### ContentSource::login_with_oauth_progress

```rust
fn login_with_oauth_progress<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    opts: LoginOptions,
    on_progress: &'life2 dyn Fn(OAuthProgress) + Send + Sync,
) -> Pin<Box<dyn Future<Output = Result<SourceAccount>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Interactive OAuth login with progress (URL / waiting).

Default: ignores progress and calls [`Self::login`](#contentsourcelogin). OAuth sources
(Audible, external guests with `login.start`) override this.

#### ContentSource::sign_in_request

```rust
fn sign_in_request<'life0, 'life1, 'async_trait>(
    &'life0 self,
    session_id: &'life1 str,
    request: SignInHttpRequest,
) -> Pin<Box<dyn Future<Output = Result<SignInHttpResponse>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Answers one browser request of a sign-in this source serves on the
library's origin, for the `session_id` a
[`OAuthProgress::LoginUrl`](../bookclerk_storefront/README.md#oauthprogress) named.

##### Errors

The default answers that the source serves no browser sign-in.

#### ContentSource::import_credentials

```rust
fn import_credentials<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    path: &'life2 Path,
    opts: ImportCredentialsOptions,
) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Import credentials from a file (auth JSON, Libation export, …).

Default: unsupported. Audible implements auth-file / Libation / mkb79.

#### ContentSource::revoke_credentials

```rust
fn revoke_credentials<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
) -> Pin<Box<dyn Future<Output = Result<()>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Delete stored credentials for `account_id` (books / account rows kept).

Default: removes `{account}.plugin.auth`, any other `source_auth` secrets
for the account, and common legacy name patterns.

#### ContentSource::list_accounts

```rust
fn list_accounts<'life0, 'life1, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
) -> Pin<Box<dyn Future<Output = Result<Vec<SourceAccount>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

List accounts for this plugin (scope filters by source id).

#### ContentSource::scan

```rust
fn scan<'life0, 'life1, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    opts: ScanOptions,
) -> Pin<Box<dyn Future<Output = Result<ScanSummary>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Sync library rows using scoped credentials / upserts.

#### ContentSource::fetch_title

```rust
fn fetch_title<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    title_id: &'life3 str,
    opts: &'life4 FetchOptions,
) -> Pin<Box<dyn Future<Output = Result<SourceFetch>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
```

Fetch everything needed to acquire one title (no storage writes).

`title_id` is the source-native product id (Audible ASIN or Libro ISBN).
Auth is loaded through `scope`.

#### ContentSource::answers_store_records

```rust
fn answers_store_records(&self) -> bool
```

Whether [`Self::fetch_store_records`](#contentsourcefetch_store_records) answers: the store hands back
its own records of a title without the audio (the guest's declared
`CatalogCapabilities.storeRecords`).

Default: `false`, so a title whose records only the store has is
downloaded whole.

#### ContentSource::fetch_store_records

```rust
fn fetch_store_records<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    title_id: &'life3 str,
    opts: &'life4 FetchOptions,
) -> Pin<Box<dyn Future<Output = Result<StoreRecords>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
```

Fetches only the store's own records of a title: its catalog record
when `opts.download.save_metadata_json`, and the account's clips and
bookmarks when `opts.download.download_clips_bookmarks`.

The audio comes from somewhere else (a copy the library holds), so
none is downloaded. The files lie in a folder under
`opts.cache_dir`, which the caller removes.

##### Returns

The records' files; one the store does not have is `None`, and so is
one that failed while the other arrived.

##### Errors

Returns the source's error when no record arrived because the store
did not answer, and [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) whenever it asked
to slow down. The
default answers that the source has no such fetch.

#### ContentSource::config_options

```rust
fn config_options(&self) -> &'static [SourceConfigOption]
```

Source-native `[sources.<id>]` knobs for config / UI discovery.

#### ContentSource::inspect_title

```rust
fn inspect_title<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    title_id: &'life3 str,
    opts: &'life4 FetchOptions,
) -> Pin<Box<dyn Future<Output = Result<Value>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
```

Optional diagnostic / license inspect for one title (opaque JSON).

Default: unsupported. Hosts must not special-case store APIs — sources
that expose license dumps (e.g. Audible) override this.

#### ContentSource::search_catalog

```rust
fn search_catalog<'life0, 'life1, 'async_trait>(
    &'life0 self,
    opts: &'life1 CatalogSearchOpts,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Public catalog typeahead / search (no account required).

Default: empty. Discover aggregates hits across registered sources.

#### ContentSource::catalog_detail

```rust
fn catalog_detail<'life0, 'life1, 'async_trait>(
    &'life0 self,
    product_id: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Fetch rich bibliographic metadata for one catalog product (no account).

Default: none. Used when search/expand hits are lean (e.g. HTML scrape)
and a title detail dialog needs narrator, runtime, description, etc.

##### Errors

Returns the source's error when it could not answer (an external
guest's failed call included); `Ok(None)` means the store answered
with no record this host accepts (none listed, or one whose media
the guest did not declare).

#### ContentSource::answers_catalog_detail_by_product_id

```rust
fn answers_catalog_detail_by_product_id(&self) -> bool
```

Whether [`Self::catalog_detail`](#contentsourcecatalog_detail) resolves this source's own product ids
(the ids its search, expand and deals hits carry) to a full record:
the guest's declared `CatalogCapabilities.detailByProductId`.

Catalog search and title dialogs ask a source for an edition it listed
only when this is `true`, so a source without a detail lookup is never
woken for one. Default: `false`.

#### ContentSource::answers_catalog_detail_by_isbn

```rust
fn answers_catalog_detail_by_isbn(&self) -> bool
```

Whether [`Self::catalog_detail_by_isbn`](#contentsourcecatalog_detail_by_isbn) resolves any audiobook ISBN to
a full record (the guest's declared `CatalogCapabilities.detailByIsbn`).

Catalog search asks every source that returns `true` to fill lean
result rows from other stores, instead of naming one storefront.
Default: `false`.

#### ContentSource::catalog_detail_by_isbn

```rust
fn catalog_detail_by_isbn<'life0, 'life1, 'async_trait>(
    &'life0 self,
    isbn: &'life1 str,
) -> Pin<Box<dyn Future<Output = Result<Option<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Full catalog record for an ISBN, from a source that declares
[`Self::answers_catalog_detail_by_isbn`](#contentsourceanswers_catalog_detail_by_isbn).

Default: [`Self::catalog_detail`](#contentsourcecatalog_detail) with the ISBN as the product id.

##### Errors

Returns the source's error, including an external guest's failed
call, so a caller can tell a store that did not answer from one
that answered with no accepted record; callers that only gap-fill
soft-fail on it themselves.

#### ContentSource::expand_candidates

```rust
fn expand_candidates<'life0, 'life1, 'async_trait>(
    &'life0 self,
    seed: &'life1 ExpandSeed,
    limit: usize,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Expand related / series / author candidates from a taste seed.

Default: empty. `limit` caps returned hits (sources may also budget HTTP).

#### ContentSource::related_listing

```rust
fn related_listing<'life0, 'life1, 'async_trait>(
    &'life0 self,
    seed: &'life1 ExpandSeed,
    limit: usize,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

The related list of one of this store's own products: what
[`Self::expand_candidates`](#contentsourceexpand_candidates) answers a seed that names only
`seed.product_id`, with a failed call kept as an error (the store's
"slow down" as [`crate::SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror)) instead of an
empty answer, so a caller can tell a failure from an empty list.

Default: [`Self::expand_candidates`](#contentsourceexpand_candidates).

##### Errors

Returns the call's failure.

#### ContentSource::purchase_hint

```rust
fn purchase_hint<'life0, 'life1, 'async_trait>(
    &'life0 self,
    opts: &'life1 PurchaseHintOpts,
) -> Pin<Box<dyn Future<Output = Result<Option<SourcePurchaseHint>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Resolve a purchase / catalog URL (optionally with live price).

Default: none.

#### ContentSource::purchase_hints

```rust
fn purchase_hints<'life0, 'life1, 'async_trait>(
    &'life0 self,
    opts: &'life1 [PurchaseHintOpts],
) -> Pin<Box<dyn Future<Output = Result<Vec<Option<SourcePurchaseHint>>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

Resolve purchase hints for several titles in one call, one answer
per query in order.

Default: [`Self::purchase_hint`](#contentsourcepurchase_hint) for each query, stopping at the
first error. A store whose catalog prices many products per request
overrides this to make one request. A [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror)
error applies to the whole batch.

##### Errors

Returns the first query's error.

#### ContentSource::answers_price_by_isbn

```rust
fn answers_price_by_isbn(&self) -> bool
```

Whether [`Self::purchase_hint_answers`](#contentsourcepurchase_hint_answers) prices a query with
`lookup = PriceLookup::Isbn` by that exact ISBN (the guest's
declared `CatalogCapabilities.priceByIsbn`).

Default: `false`, so the host never sends ISBN lookups.

#### ContentSource::answers_price_by_asin

```rust
fn answers_price_by_asin(&self) -> bool
```

Whether [`Self::purchase_hint_answers`](#contentsourcepurchase_hint_answers) prices a query with
`lookup = PriceLookup::Asin` by that exact ASIN (the guest's
declared `CatalogCapabilities.priceByAsin`).

Default: `false`, so the host never sends ASIN lookups.

#### ContentSource::acquire_pace

```rust
fn acquire_pace(&self) -> AcquirePace
```

How fast the host may download from one store account of this
storefront when it starts the downloads itself (the manifest's
`[acquire]` table; see `bookclerk_library::pacing`).

Default: no budget, no gap, the host's default cool-down.

#### ContentSource::account_permissions

```rust
fn account_permissions(&self) -> &[DeclaredAccountPermission]
```

The outside services this storefront may ask an account's owner to
allow (the manifest's `[[account_permissions]]`).

Default: none.

#### ContentSource::purchase_hint_answers

```rust
fn purchase_hint_answers<'life0, 'life1, 'async_trait>(
    &'life0 self,
    opts: &'life1 [PurchaseHintOpts],
) -> Pin<Box<dyn Future<Output = Result<Vec<PricedAnswer>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

[`Self::purchase_hints`](#contentsourcepurchase_hints) with each query's title-search records
(`PricedAnswer::records`) and whether the store finished looking it
up ([`PricedAnswer::incomplete`](../bookclerk_storefront/README.md#pricedanswer)), one answer per query in order.

Default: [`Self::purchase_hints`](#contentsourcepurchase_hints) with no records, so a caller falls
back to the store's own pick. External guests override this to pass
the records a `PriceLookup::Title` query returned.

##### Errors

As [`Self::purchase_hints`](#contentsourcepurchase_hints).

#### ContentSource::answers_entity_listing

```rust
fn answers_entity_listing(&self, kind: EntityKind) -> bool
```

Whether [`Self::list_entity`](#contentsourcelist_entity) answers `kind` by this store's own ids
(the guest's declared `CatalogCapabilities.seriesListing` /
`contributorListing`).

Default: `false`, so the catalog fill never asks the store.

#### ContentSource::answers_related_listing

```rust
fn answers_related_listing(&self) -> bool
```

Whether [`Self::expand_candidates`](#contentsourceexpand_candidates), sent a seed that names only one
of this store's own product ids, answers that product's related list
and nothing else (the guest's declared
`CatalogCapabilities.relatedListing`).

Default: `false`, so the catalog fill never asks the store for a
related list.

#### ContentSource::offers_open_titles

```rust
fn offers_open_titles(&self) -> bool
```

Whether every title the store lists is free to download with no
sign-in, so a patron adds one straight from its catalog record (the
guest's declared `CatalogCapabilities.openTitles`).

Default: `false`.

#### ContentSource::sells_titles

```rust
fn sells_titles(&self) -> bool
```

Whether the library can get books from this store: patrons connect
an account to it, or its titles are open
([`Self::offers_open_titles`](#contentsourceoffers_open_titles)). A store that does neither only
publishes lists.

#### ContentSource::list_entity

```rust
fn list_entity<'life0, 'life1, 'async_trait>(
    &'life0 self,
    query: &'life1 EntityQuery,
) -> Pin<Box<dyn Future<Output = Result<Option<EntityPage>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

One page of the books the store lists for a series or contributor,
by the store's own id (`listSeries` / `listContributor`).

Default: `Ok(None)` (the store lists no entities).

##### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when the store asked to slow
down, and another error when the call or its reply fails.

#### ContentSource::answers_quality_offers

```rust
fn answers_quality_offers(&self) -> bool
```

Whether [`Self::quality_offers`](#contentsourcequality_offers) answers which stream an account
would download today (the guest's declared
`CatalogCapabilities.qualityOffers`).

Default: `false`, so the quality-upgrade check skips the store.

#### ContentSource::quality_offers

```rust
fn quality_offers<'life0, 'life1, 'life2, 'life3, 'life4, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    title_ids: &'life3 [String],
    download: &'life4 DownloadOptions,
) -> Pin<Box<dyn Future<Output = Result<Vec<Option<StreamQuality>>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
    'life4: 'async_trait,
```

The stream `account_id` would download for each of `title_ids` (the
store's product ids) today with `download`'s fetch options, one
answer per id in order; `None` where the store could not say.
Nothing is licensed or downloaded.

Default: no answers.

##### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when the store asked to slow
down, and another error when the credentials cannot be read or the
call or its reply fails; either applies to the whole batch.

#### ContentSource::refresh_credentials

```rust
fn refresh_credentials<'life0, 'life1, 'life2, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    within: Duration,
) -> Pin<Box<dyn Future<Output = Result<Option<CredentialRefresh>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
```

Refreshes `account_id`'s stored sign-in now when its access token
expires within `within`, storing what the store handed back
(`ContentSource.refreshCredentials`).

The caller holds the account's refresh lease
(`bookclerk_plugin_host::RefreshLease`), which keeps two refreshes
from presenting one rotating refresh token twice.

Default: `Ok(None)` (the storefront cannot refresh on request).

##### Returns

`None` when the storefront does not refresh on request or no
credentials are stored; otherwise what the refresh did.

##### Errors

Returns [`SourceError::Auth`](../bookclerk_storefront/README.md#sourceerror) when the store refused the sign-in, or
another error when the credentials cannot be read or stored or the
call fails.

#### ContentSource::answers_feeds

```rust
fn answers_feeds(&self) -> bool
```

Whether the storefront publishes ranked feeds (the guest's declared
`CatalogCapabilities.feeds`).

Default: `false`, so the feed refresh never asks the store.

#### ContentSource::list_feeds

```rust
fn list_feeds<'life0, 'async_trait>(
    &'life0 self,
) -> Pin<Box<dyn Future<Output = Result<Vec<FeedDescriptor>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

The feeds the storefront publishes (`listFeeds`), validated.

Default: no feeds.

##### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when the store asked to slow
down, and another error when the call fails or its reply breaks the
feed limits.

#### ContentSource::read_feed

```rust
fn read_feed<'life0, 'life1, 'async_trait>(
    &'life0 self,
    query: &'life1 FeedQuery,
) -> Pin<Box<dyn Future<Output = Result<Option<FeedHits>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
```

One page of a feed (`readFeed`), validated: ranks never go down,
the cursor moves, and every hit is inside the declared media.

Default: `Ok(None)` (the store publishes no feeds).

##### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when the store asked to slow
down, and another error when the call fails or its reply breaks the
feed limits.

#### ContentSource::personal_state_support

```rust
fn personal_state_support(&self) -> PersonalStateSupport
```

Which parts of an account holder's own state the store reads and
writes.

Default: none, so the personal-state sync never asks the store.

#### ContentSource::read_personal_state

```rust
fn read_personal_state<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    query: &'life3 PersonalStateQuery,
) -> Pin<Box<dyn Future<Output = Result<Option<ReadPersonalStateResult>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

`account_id`'s holder's own state on the store
(`readPersonalState`), validated against the request.

Default: `Ok(None)` (the store reads no personal state).

##### Errors

Returns [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) when the store asked to slow
down, and another error when the credentials cannot be read, the
call fails, or its reply breaks the personal-state limits.

#### ContentSource::write_personal_state

```rust
fn write_personal_state<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    changes: &'life3 [PersonalStateChange],
) -> Pin<Box<dyn Future<Output = Result<PersonalWriteReply>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

Saves `changes` as `account_id`'s holder's own state on the store
(`writePersonalState`): one outcome per change, validated, and why
the store stopped when it stopped part-way.

Default: no outcomes (the store writes no personal state).

##### Errors

As [`Self::read_personal_state`](#contentsourceread_personal_state); an error applies to the whole
batch, so the store saved none of it.

#### ContentSource::list_wanted_titles

```rust
fn list_wanted_titles<'life0, 'life1, 'life2, 'life3, 'async_trait>(
    &'life0 self,
    scope: &'life1 SourceScope,
    account_id: &'life2 str,
    cursor: &'life3 str,
) -> Pin<Box<dyn Future<Output = Result<Option<WantedTitles>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
    'life1: 'async_trait,
    'life2: 'async_trait,
    'life3: 'async_trait,
```

One page of the titles `account_id`'s holder wants to read
(`listWantedTitles`), validated.

##### Arguments

* `scope` - The storefront's scope over the library.
* `account_id` - The store account.
* `cursor` - Cursor from the previous page; empty for the first.

##### Returns

The page, or `None` when the store lists none or the account has no
sign-in here. Default: `None`.

##### Errors

As [`Self::read_personal_state`](#contentsourceread_personal_state).

#### ContentSource::list_deals

```rust
fn list_deals<'life0, 'async_trait>(
    &'life0 self,
    limit: usize,
) -> Pin<Box<dyn Future<Output = Result<Vec<CatalogHit>>> + Send + 'async_trait>>
where
    Self: 'async_trait,
    'life0: 'async_trait,
```

Current deals / promos for discovery shelves.

Default: empty.

## Structs

### FetchOptions

```rust
pub struct FetchOptions {
    pub download: DownloadOptions,
    pub cache_dir: PathBuf,
    pub budget: Option<Arc<dyn ScratchBudget>>,
    pub cancel: Option<Arc<AtomicBool>>,
    pub resume_dir: Option<PathBuf>,
}
```

Options passed to [`crate::ContentSource::fetch_title`](#contentsourcefetch_title).

**Fields**

- `download`: Packaging / naming knobs for this acquire (from `[output]` + destination).
- `cache_dir`: Absolute directory for scratch downloads for this fetch.
- `budget`: What bounds the bytes the fetch holds in scratch, when bounded: the
  drained files, and while the guest's call runs, what it downloads
  into its own scratch first.
- `cancel`: Cooperative cancel for mid-fetch quota or a lost job fence.
- `resume_dir`: Folder kept between attempts at this title where the host drains the
  files a guest streams back, so a retry resumes each file at the bytes
  already held. [`Self::budget`](#fetchoptions) covers what it holds plus what the
  fetch adds. `None` drains into a fresh folder under `cache_dir` with
  nothing to resume. The acquire removes it once the title is stored.

Implements: `Clone`, `Debug`

### FixedScratch

```rust
pub struct FixedScratch(pub u64);
```

A budget of a fixed number of bytes that nothing else shares.

Implements: `Clone`, `Copy`, `Debug`, `ScratchBudget`

### CredentialRefresh

```rust
pub struct CredentialRefresh {
    pub refreshed: bool,
    pub valid_until_unix_ms: Option<u64>,
}
```

What [`ContentSource::refresh_credentials`](#contentsourcerefresh_credentials) did.

**Fields**

- `refreshed`: True when the store issued new credentials and they replaced the
  stored ones; false when nothing was renewed, or a newer sign-in
  landed meanwhile and was kept instead.
- `valid_until_unix_ms`: When the access token of the stored sign-in expires, UTC Unix
  milliseconds; `None` when the store does not say. `Some(0)` (already
  lapsed) when a newer sign-in was kept over the refresh, whose expiry
  is unknown here, so the keeper checks it on its next pass.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PersonalStateSupport

```rust
pub struct PersonalStateSupport {
    pub reads: PersonalFields,
    pub writes: PersonalFields,
    pub matching: PersonalMatch,
    pub rating_scale: RatingScale,
    pub wanted_titles: bool,
}
```

Which parts of an account holder's own state a store reads and writes
(the guest's declared `CatalogCapabilities.personalReads` and
`personalWrites`). See `docs/adr/store-personal-state.md`.

**Fields**

- `reads`: Fields `readPersonalState` answers.
- `writes`: Fields `writePersonalState` saves.
- `matching`: How the store names titles: by product id or by identifiers.
- `rating_scale`: The scale the store rates on.
- `wanted_titles`: Whether the store lists the titles the account holder wants to read
  (`CatalogCapabilities.wantedTitles`).

#### PersonalStateSupport::any

```rust
pub fn any(&self) -> bool
```

Whether the store syncs anything at all: it reads or writes a field,
or lists the titles the account holder wants.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PersonalStateQuery

```rust
pub struct PersonalStateQuery {
    pub product_ids: Vec<String>,
    pub sync_token: String,
    pub cursor: String,
    pub fields: PersonalFields,
    pub titles: Vec<PersonalTitleRef>,
}
```

One [`ContentSource::read_personal_state`](#contentsourceread_personal_state) request.

**Fields**

- `product_ids`: Store product ids to read, at most
  [`bookclerk_plugin_abi::MAX_PERSONAL_STATE_BATCH`](../bookclerk_plugin_abi/personal_state.md#max_personal_state_batch); empty reads every
  title that changed since `sync_token`.
- `sync_token`: Token from the previous delta read; empty for a full read.
- `cursor`: Cursor from the previous page; empty for the first page.
- `fields`: The fields the host wants.
- `titles`: For a store matched by identifiers: the titles in `product_ids`, in
  the same order, with their identifiers. Empty otherwise.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### PersonalWriteReply

```rust
pub struct PersonalWriteReply {
    pub outcomes: Vec<PersonalWriteOutcome>,
    pub stop: Option<SourceError>,
}
```

What a store did with one batch of personal-state changes.

**Fields**

- `outcomes`: What happened to each change; a change left out was not answered.
- `stop`: Why the store took no more changes part-way, such as
  [`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror) with its wait or a refused sign-in;
  `None` when it tried every change. The outcomes still count.

Implements: `Debug`, `Default`

### DownloadOptions

```rust
pub struct DownloadOptions {
    pub quality: AudioQuality,
    pub format: OutputFormat,
    pub naming_profile: NamingProfile,
    pub folder_template: Option<String>,
    pub file_template: Option<String>,
    pub download_cover: bool,
    pub download_pdf: bool,
    pub create_cue: bool,
    pub fixup_metadata: bool,
    pub fixup_passthrough: bool,
    pub languages: Vec<OutputLanguage>,
    pub stream_language: Option<String>,
    pub audio_language: Option<String>,
    pub alternate_language: bool,
    pub keep_codec_in_m4b: bool,
    pub chapter_json: ChapterJsonMode,
    pub save_metadata_json: bool,
    pub cover_size: String,
    pub chapter_layout: String,
    pub overwrite_existing: bool,
    pub split_files_by_chapter: bool,
    pub split_mp3_max_mb: u32,
    pub chapter_file_template: Option<String>,
    pub chapter_title_template: Option<String>,
    pub minimum_file_duration_minutes: u32,
    pub combine_nested_chapter_titles: bool,
    pub merge_opening_and_end_credits: bool,
    pub strip_unabridged: bool,
    pub download_clips_bookmarks: bool,
    pub download_speed_limit_kbps: u32,
    pub lame: LameConfig,
    pub copies: Vec<OutputCopy>,
    pub opus: OpusSettings,
    pub max_sample_rate: Option<u32>,
    pub creation_time: FileTimestampMode,
    pub last_write_time: FileTimestampMode,
    pub replacement_characters: Vec<ReplacementRule>,
    pub path_limits: PathLimits,
    pub save_podcasts_to_parent_folder: bool,
}
```

Options for acquire / fetch packaging and naming.

Store-specific ingest knobs live on each [`crate::ContentSource`](#contentsource) instance
(parsed from `[sources.<id>]` at registration). `quality` remains here so
Audible’s download helpers can overlay the plugin bitrate for a single fetch.

**Fields**

- `quality`: Optional per-fetch audio quality overlay (set by plugins that need it).
- `format`: Post-download packaging format (M4B / MP3 / passthrough).
- `naming_profile`: Path-template profile; per-field template overrides win when set.
- `folder_template`: Optional folder-path template override; `None` uses the naming profile.
- `file_template`: Optional file-stem template override; `None` uses the naming profile.
- `download_cover`: When true, download a cover JPEG alongside audio.
- `download_pdf`: When true, download a companion PDF when the store exposes one.
- `create_cue`: When true, write a `.cue` sidecar from API chapters.
- `fixup_metadata`: When true, embed tags, cover, and chapters after packaging.
- `fixup_passthrough`: When true with [`Self::fixup_metadata`](#downloadoptions), a passthrough (`none`)
  output of one store file embeds the title's tags, cover and the
  store's chapters in that file, in its own container and without
  encoding it: the store's audio a branch offers its library, which
  reads chapters only from the audio. A user's `original` copy keeps
  the store's bytes, so no setting turns this on.
- `languages`: The languages kept from a delivery with an audio stream per
  language (`output.languages`); empty keeps every language.
- `stream_language`: The language of the one audio stream this copy holds, when the
  delivery had a stream per language and the copy keeps one
  (normalized, `en`): set by the acquire for each language it writes
  such a copy in, never by configuration. Naming templates render it
  as `<language>`.
- `audio_language`: The language of the one audio stream this copy holds, written to
  the copy's tags (normalized, `en`): set by the acquire for each
  copy made from one stream of a delivery with several, even when
  only one language is kept and [`Self::stream_language`](#downloadoptions) leaves
  names as they were; `None` when the stream names no language or
  the copy mixes languages. Never set by configuration.
- `alternate_language`: True for a copy written in a language after the delivery's first
  (the reference recording): its own files carry its chapters, but
  the edition-wide chapter claims (layout and running time) stay the
  first language's, which playback uses. Set by the acquire, never
  by configuration.
- `keep_codec_in_m4b`: When true, an M4B keeps Opus, FLAC, ALAC, E-AC-3 or AC-4 audio as it
  is instead of encoding it to AAC (`output.keep_codec_in_m4b`).
- `chapter_json`: Which chapter JSON sidecars to write (`off` / `flat` / `tree` / `both`).
- `save_metadata_json`: When true, persist raw catalog API JSON as `metadata.json`.
- `cover_size`: Cover image size request (`500`, `1215`, or `native`).
- `chapter_layout`: Preferred Audible chapter API layout when fetching (`tree` or `flat`).
- `overwrite_existing`: When true, re-acquire even if media already exists at the destination.
- `split_files_by_chapter`: When true, also split packaged output into per-chapter files.
- `split_mp3_max_mb`: Max MP3 part size in MiB when format is `split_mp3_by_size`.
- `chapter_file_template`: Optional per-chapter file-stem template.
- `chapter_title_template`: Optional embedded chapter-title template.
- `minimum_file_duration_minutes`: Drop chapter splits shorter than this many minutes (`0` = keep all).
- `combine_nested_chapter_titles`: When true, flatten nested chapter titles into a single path segment.
- `merge_opening_and_end_credits`: When true, merge opening/end credit chapters into adjacent chapters.
- `strip_unabridged`: When true, strip an "Unabridged" suffix from titles used in naming.
- `download_clips_bookmarks`: When true, download Audible clips/bookmarks sidecars when offered.
- `download_speed_limit_kbps`: Fetch speed cap in KB/s (`0` = unlimited).
- `lame`: LAME encoder knobs used when packaging to MP3.
- `copies`: Further copies of each book beside the one [`Self::format`](#downloadoptions) and
  [`Self::lame`](#downloadoptions) make (`output.copies`).
- `opus`: Opus encoder settings used when [`Self::format`](#downloadoptions) is `opus`: the main
  output's defaults, or an Opus copy's quality after [`Self::for_copy`](#downloadoptionsfor_copy).
- `max_sample_rate`: Optional ceiling for output sample rate in Hz (`None` = leave source rate).
- `creation_time`: How to set the file creation / birth timestamp after acquire.
- `last_write_time`: How to set the file last-write / mtime after acquire.
- `replacement_characters`: Resolved find/replace rules the host applies to tag values when it
  fills a naming template.
- `path_limits`: Length limits for the host keys naming templates build.
- `save_podcasts_to_parent_folder`: Save podcast episodes under the parent show folder.

#### DownloadOptions::from_fetch_options

```rust
pub fn from_fetch_options(fetch: &FetchOptions) -> Self
```

Guest-side reconstruction: host defaults overlaid with the fetch knobs
the host sent in `abi::FetchTitleParams::fetch`.

#### DownloadOptions::apply_fetch_options

```rust
pub fn apply_fetch_options(&mut self, fetch: &FetchOptions)
```

Overlays wire fetch knobs onto these options (packaging knobs untouched).

#### DownloadOptions::for_destination

```rust
pub fn for_destination(cfg: &Config, naming: &DestinationNaming, prefix: &str) -> Self
```

Build acquire options stamped for one output destination.

Packaging knobs come from global `[output]`; naming templates prefer
the destination's own overrides, which a storage plugin may
declare as `[[settings]]` and the host reads from the deployed
instance document. `prefix` is that document's key prefix, which
the host-key length budget leaves room for. The storage plugin
translates each host key into the key it stores.

#### DownloadOptions::effective_output

```rust
pub fn effective_output(&self) -> OutputFormat
```

Resolved post-processing format.

#### DownloadOptions::copies_to_make

```rust
pub fn copies_to_make(&self) -> Vec<OutputCopy>
```

Every copy an acquire makes, the one [`Self::format`](#downloadoptions) and
[`Self::lame`](#downloadoptions) make first ([`bookclerk_config::copies_to_make`](../bookclerk_config/README.md#copies_to_make)).

#### DownloadOptions::for_copy

```rust
pub fn for_copy(&self, copy: &OutputCopy) -> Self
```

The options packaging `copy`: its format and the encoder settings
its quality gives, with chapter splitting on exactly for
`mp3_chapters`.

#### DownloadOptions::wants_mp3

```rust
pub fn wants_mp3(&self) -> bool
```

True when the effective format re-encodes to MP3.

#### DownloadOptions::wants_split_by_chapter

```rust
pub fn wants_split_by_chapter(&self) -> bool
```

True when output should be split into per-chapter files.

#### DownloadOptions::is_noop_output

```rust
pub fn is_noop_output(&self) -> bool
```

True when store-delivered media is left as-is (no remux/transcode).

#### DownloadOptions::wants_opus

```rust
pub fn wants_opus(&self) -> bool
```

True when the effective format encodes to Ogg Opus.

#### DownloadOptions::wants_split_by_size

```rust
pub fn wants_split_by_size(&self) -> bool
```

True when output is split into MP3 parts by target size.

#### DownloadOptions::chapter_json_flat

```rust
pub fn chapter_json_flat(&self) -> bool
```

True when a flat `chapters.flat.json` sidecar should be written.

#### DownloadOptions::chapter_json_tree

```rust
pub fn chapter_json_tree(&self) -> bool
```

True when a nested `chapters.tree.json` sidecar should be written.

#### DownloadOptions::wants_chapter_json

```rust
pub fn wants_chapter_json(&self) -> bool
```

True when any chapter JSON sidecar should be written.

#### DownloadOptions::naming_templates

```rust
pub fn naming_templates(&self) -> ResolvedNamingTemplates
```

Resolve folder / file / chapter-file templates from the naming profile
with per-field overrides.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `From<&Config>`, `From<&DownloadOptions>`, `From<&OutputConfig>`, `PartialEq`, `Serialize`

### PersonalSyncSummary

```rust
pub struct PersonalSyncSummary {
    pub titles: usize,
    pub pulled: usize,
    pub pushed: usize,
    pub applied: usize,
    pub refused: usize,
    pub failed: usize,
    pub wished: usize,
    pub unwished: usize,
    pub skipped: Option<&'static str>,
}
```

What one sync run of one account did.

**Fields**

- `titles`: Titles the account holds.
- `pulled`: Titles where a store value was written here.
- `pushed`: Titles sent to the store.
- `applied`: Titles the store applied.
- `refused`: Titles the store refused. Bookclerk keeps the patron's value and
  does not send it again until it changes.
- `failed`: Titles whose write failed (retried on the next run).
- `wished`: Titles of the store's want-to-read list put on the patron's
  wishlist.
- `unwished`: Titles taken off the patron's wishlist because they left the
  store's want-to-read list.
- `skipped`: Why nothing ran, when nothing did.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### SourceRegistry

```rust
pub struct SourceRegistry {
    /* private fields */
}
```

Maps a registry address to an installed [`ContentSource`](#contentsource).

A deployed source is addressed by [`ContentSource::plugin_instance_id`](#contentsourceplugin_instance_id).
A source with no instance id is addressed by [`ContentSource::plugin_key`](#contentsourceplugin_key).
A plugin key or display alias that several instances share routes to the
plugin's default instance (see [`Self::set_default_instance`](#sourceregistryset_default_instance)); a job may
pin another instance through [`Self::route`](#sourceregistryroute). Nothing fails closed on a
shared key: accounts belong to the plugin, so any instance may serve them.

#### SourceRegistry::new

```rust
pub fn new() -> Self
```

Empty registry with no sources registered.

#### SourceRegistry::register

```rust
pub fn register(&mut self, source: Arc<dyn ContentSource>)
```

Register (or replace) a source at its instance id, or its PluginKey.

A second instance of the same plugin key stays in the map. Re-registering
the same instance id replaces that guest only.

#### SourceRegistry::remove_instance

```rust
pub fn remove_instance(&mut self, plugin_instance_id: &str) -> bool
```

Drops the source registered under `plugin_instance_id`.

Other instances of the same plugin key stay. Returns whether a row was removed.

#### SourceRegistry::set_default_instance

```rust
pub fn set_default_instance(&mut self, plugin_key: &str, plugin_instance_id: &str)
```

Names the instance a bare plugin key or alias routes to when several
instances of `plugin_key` are registered.

#### SourceRegistry::default_instance

```rust
pub fn default_instance(&self, plugin_key: &str) -> Option<&str>
```

Default instance id recorded for `plugin_key`, if any.

#### SourceRegistry::get

```rust
pub fn get(&self, id_or_alias: &str) -> Option<Arc<dyn ContentSource>>
```

Look up a source by plugin instance id, PluginKey, or display alias.

An instance id matches that deployed source. A plugin key or alias
shared by several instances of **one** plugin routes to the default
instance, else the lowest instance id, so a bare key always resolves
while any instance is registered. An alias that two different plugins
claim is ambiguous and resolves to nothing: the caller names the
PluginKey or an instance id instead.

#### SourceRegistry::route

```rust
pub fn route(
    &self,
    id_or_alias: &str,
    preferred_instance: Option<&str>,
) -> Option<Arc<dyn ContentSource>>
```

[`Self::get`](#sourceregistryget) with an optional pinned instance.

`preferred_instance` must be a registered instance of the plugin that
`id_or_alias` names; a pin for another plugin, or an unknown id, yields
`None` rather than silently falling back.

#### SourceRegistry::require

```rust
pub fn require(&self, id_or_alias: &str) -> Result<Arc<dyn ContentSource>>
```

Look up a source or return [`crate::SourceError::Api`](../bookclerk_storefront/README.md#sourceerror) when missing.

##### Errors

Returns an API error when `id_or_alias` is not registered.

#### SourceRegistry::require_routed

```rust
pub fn require_routed(
    &self,
    id_or_alias: &str,
    preferred_instance: Option<&str>,
) -> Result<Arc<dyn ContentSource>>
```

[`Self::require`](#sourceregistryrequire) with an optional pinned instance.

##### Errors

Returns an API error when nothing is registered under `id_or_alias`,
or when `preferred_instance` is not one of its instances.

#### SourceRegistry::resolve_id

```rust
pub fn resolve_id(&self, id_or_alias: &str) -> Option<String>
```

Resolve a needle to the canonical plugin id when registered.

#### SourceRegistry::all

```rust
pub fn all(&self) -> Vec<Arc<dyn ContentSource>>
```

All registered sources in stable plugin order.

#### SourceRegistry::routed

```rust
pub fn routed(&self) -> Vec<Arc<dyn ContentSource>>
```

One routed source per registered plugin key, in stable plugin order.

Accounts belong to the plugin, so a scan that visited every instance
of one key would read and write the same rows twice. Bare-key routing
picks the instance; a pinned job goes through [`Self::route`](#sourceregistryroute).

#### SourceRegistry::scan_all

```rust
pub async fn scan_all(
    &self,
    library: &LibraryStore,
    opts: ScanOptions,
) -> Result<ScanSummary>
```

Scan every registered plugin once (honoring per-source account filters).

When `opts.accounts` is non-empty, each source only receives the subset of
account needles that resolve to an account on that source. Sources with no
matching accounts are skipped instead of failing the whole multi-source scan.
`ScanOptions::cancel` is checked between sources.

##### Errors

Returns an error when the operation fails.

#### SourceRegistry::scan_one

```rust
pub async fn scan_one(
    &self,
    library: &LibraryStore,
    source: Arc<dyn ContentSource>,
    opts: ScanOptions,
) -> Result<ScanSummary>
```

Scan one registered source (a job pinned to a plugin instance).

Account filters apply as in [`Self::scan_all`](#sourceregistryscan_all).

##### Errors

Returns an error when the scan fails or no account matches.

#### SourceRegistry::accounts_scanned

```rust
pub async fn accounts_scanned(
    &self,
    library: &LibraryStore,
    source: Option<&Arc<dyn ContentSource>>,
    opts: &ScanOptions,
) -> Vec<(String, String)>
```

The accounts a scan with `opts` reads: of `source`, or of every
plugin as [`Self::scan_all`](#sourceregistryscan_all) visits them.

Best effort: a store whose accounts cannot be listed is left out,
which is logged.

##### Returns

`(plugin_key, account_id)` of each account.

Implements: `Clone`, `Default`

### DeclaredAccountPermission

```rust
pub struct DeclaredAccountPermission {
    pub key: PermissionKey,
    pub title: String,
    pub description: String,
}
```

One outside service a storefront may ask an account's owner to allow, in
the plugin's own words (`[[account_permissions]]`).

**Fields**

- `key`: Key the guest names in its errors and the owner's answer is kept
  under.
- `title`: What the service is for, as a heading.
- `description`: What the service would be sent, for the account's owner.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### ScratchDenied

```rust
pub enum ScratchDenied {
    Full { limit: u64, needed: u64 },
    Unknown(String),
}
```

Why a [`ScratchBudget`](#scratchbudget) gave a fetch no more room.

**Variants**

- `Full`: The fetch would pass the scratch quota it shares with everything else
  that holds scratch now.
  - `limit`: Most bytes this fetch may hold beside what others hold.
  - `needed`: Bytes it asked to hold.
- `Unknown`: The shared reservation could not be read or written.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### PortalAuthMode

```rust
pub enum PortalAuthMode {
    Oauth,
    Password,
    None,
}
```

How the connect portal authenticates this source.

**Variants**

- `Oauth`: Browser / QR OAuth (Audible).
- `Password`: Username + password form.
- `None`: No sign-in at all: a catalog-only storefront (feeds, search) that
  patrons never connect an account to.

#### PortalAuthMode::as_str

```rust
pub fn as_str(self) -> &'static str
```

Wire / portal id (`oauth`, `password` or `none`).

#### PortalAuthMode::connects_accounts

```rust
pub fn connects_accounts(self) -> bool
```

Whether patrons can connect an account to the storefront at all.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### sync_first_wanted_titles

```rust
pub async fn sync_first_wanted_titles(
    library: &LibraryStore,
    source: &dyn ContentSource,
    scope: &SourceScope,
    account_id: &str,
) -> Result<PersonalSyncSummary>
```

Syncs an account's want-to-read list with its patron's wishlist when
the account has never synced, before its first scan. The list is short
and the library may take many minutes to arrive, so the patron sees
their wishes, and Discover learns from them, right after linking. Later
runs leave the list to the sync after the scan
([`sync_personal_state`](#sync_personal_state)), which knows what the patron has bought since.

#### Arguments

* `library` - The library.
* `source` - The account's storefront.
* `scope` - The storefront's scope over the library.
* `account_id` - The store account.

#### Returns

What changed; nothing for a store that lists no wanted titles, an
account that synced before, and one whose sync cannot run.

#### Errors

Returns the store's error or the database error. Nothing is recorded on
the account's sync row: the sync after the scan tries again.

### sync_personal_state

```rust
pub async fn sync_personal_state(
    library: &LibraryStore,
    source: &dyn ContentSource,
    scope: &SourceScope,
    account_id: &str,
    work_id: Option<&str>,
) -> Result<PersonalSyncSummary>
```

Syncs `account_id`'s patron state with the store.

Does nothing for a store that declares no personal-state fields, an
account whose sync is off, or one with no single linked patron. A
failure is recorded on the account's sync row as well as returned.

#### Arguments

* `library` - The library.
* `source` - The account's storefront.
* `scope` - The storefront's scope over the library.
* `account_id` - The store account.
* `work_id` - Sync only this work's titles (after a patron edited it or
  opened it to play); `None` syncs every title the account holds.

#### Errors

Returns the store's error (for example
[`SourceError::RateLimited`](../bookclerk_storefront/README.md#sourceerror)) or the database error.

### sync_personal_state_before_play

```rust
pub async fn sync_personal_state_before_play(
    library: &LibraryStore,
    source: &dyn ContentSource,
    scope: &SourceScope,
    account_id: &str,
    work_id: &str,
    opened: &AtomicBool,
) -> Result<PersonalSyncSummary>
```

Syncs one work's patron state with the store before a play session
opens.

Works as [`sync_personal_state`](#sync_personal_state) for `work_id`, except that once
`opened` is set (the player gave up waiting and opened the session at
Bookclerk's position) the run no longer pulls the store's position:
the session plays from where it opened, and its reports would
overwrite a pulled position anyway. The position keeps its old
baseline, so the next run merges it again.

#### Arguments

* `library` - The library.
* `source` - The account's storefront.
* `scope` - The storefront's scope over the library.
* `account_id` - The store account.
* `work_id` - The work being opened.
* `opened` - Set by the player once the session opened without this
  run.

#### Errors

As [`sync_personal_state`](#sync_personal_state).

### account_refresh_lock

```rust
pub fn account_refresh_lock(plugin_key: &str, account_id: &str) -> Arc<Mutex<()>>
```

The lock every caller of [`ContentSource::refresh_credentials`](#contentsourcerefresh_credentials) holds
for one account (plugin key, account id) while it refreshes.

Two refreshes of one account at once both read the same old sign-in;
the second result no longer matches the stored one and is thrown away,
and a store whose refresh tokens are single-use may revoke the sign-in
when the old one is presented twice. A branch keeping an account for two
libraries, a metadata provider looking up as the account, and the scans
and downloads of this process share this lock, so they take turns. It is
the process half of `bookclerk_plugin_host::RefreshLease`; a library
lease is the half other nodes see.

### revoke_credentials_default

```rust
pub async fn revoke_credentials_default(
    scope: &SourceScope,
    account_id: &str,
) -> Result<()>
```

Shared revoke path for plugins that seal as `.plugin.auth` (and legacy names).

#### Errors

Returns an error when the operation fails.

### source_scope

```rust
pub fn source_scope(library: &LibraryStore, source: &dyn ContentSource) -> SourceScope
```

Opens the [`SourceScope`](../bookclerk_library/scope.md#sourcescope) for `source`: rows are isolated by its
[`ContentSource::plugin_key`](#contentsourceplugin_key) and labelled with its [`ContentSource::id`](#contentsourceid).

Every instance of one plugin shares this scope; accounts are not tied
to a plugin instance.

## Constants

### RESUME_MANIFEST

```rust
pub const RESUME_MANIFEST: &str = ".resume.json";
```

Name of the manifest the host keeps in a resume folder (and the prefix of
its staged copy). It is small bounded metadata (one entry per fetched
file), so neither the drain's budget nor the acquire's scratch quota
counts it: both measure the same bytes, the files' own.
