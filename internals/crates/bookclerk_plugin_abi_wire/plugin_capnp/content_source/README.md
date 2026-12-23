# bookclerk_plugin_abi_wire::plugin_capnp::content_source

| Item | Kind | Summary |
| --- | --- | --- |
| [`Server`](#server) | trait |  |
| [`Client`](#client) | struct |  |
| [`Owned`](#owned) | struct |  |
| [`ServerDispatch`](#serverdispatch) | struct |  |
| [`LoginParams`](#loginparams) | type alias |  |
| [`LoginResults`](#loginresults) | type alias |  |
| [`ScanParams`](#scanparams) | type alias |  |
| [`ScanResults`](#scanresults) | type alias |  |
| [`FetchTitleParams`](#fetchtitleparams) | type alias |  |
| [`FetchTitleResults`](#fetchtitleresults) | type alias |  |
| [`ListAccountsParams`](#listaccountsparams) | type alias |  |
| [`ListAccountsResults`](#listaccountsresults) | type alias |  |
| [`LoginStartParams`](#loginstartparams) | type alias |  |
| [`LoginStartResults`](#loginstartresults) | type alias |  |
| [`LoginCompleteParams`](#logincompleteparams) | type alias |  |
| [`LoginCompleteResults`](#logincompleteresults) | type alias |  |
| [`SearchCatalogParams`](#searchcatalogparams) | type alias |  |
| [`SearchCatalogResults`](#searchcatalogresults) | type alias |  |
| [`ExpandCandidatesParams`](#expandcandidatesparams) | type alias |  |
| [`ExpandCandidatesResults`](#expandcandidatesresults) | type alias |  |
| [`PurchaseHintParams`](#purchasehintparams) | type alias |  |
| [`PurchaseHintResults`](#purchasehintresults) | type alias |  |
| [`ListDealsParams`](#listdealsparams) | type alias |  |
| [`ListDealsResults`](#listdealsresults) | type alias |  |
| [`HealthParams`](#healthparams) | type alias |  |
| [`HealthResults`](#healthresults) | type alias |  |
| [`DiagnoseParams`](#diagnoseparams) | type alias |  |
| [`DiagnoseResults`](#diagnoseresults) | type alias |  |
| [`CatalogDetailParams`](#catalogdetailparams) | type alias |  |
| [`CatalogDetailResults`](#catalogdetailresults) | type alias |  |
| [`RevokeAccountParams`](#revokeaccountparams) | type alias |  |
| [`RevokeAccountResults`](#revokeaccountresults) | type alias |  |
| [`PurchaseHintsParams`](#purchasehintsparams) | type alias |  |
| [`PurchaseHintsResults`](#purchasehintsresults) | type alias |  |
| [`QualityOffersParams`](#qualityoffersparams) | type alias |  |
| [`QualityOffersResults`](#qualityoffersresults) | type alias |  |
| [`RefreshCredentialsParams`](#refreshcredentialsparams) | type alias |  |
| [`RefreshCredentialsResults`](#refreshcredentialsresults) | type alias |  |
| [`LoginRequestParams`](#loginrequestparams) | type alias |  |
| [`LoginRequestResults`](#loginrequestresults) | type alias |  |
| [`ListSeriesParams`](#listseriesparams) | type alias |  |
| [`ListSeriesResults`](#listseriesresults) | type alias |  |
| [`ListContributorParams`](#listcontributorparams) | type alias |  |
| [`ListContributorResults`](#listcontributorresults) | type alias |  |
| [`ListFeedsParams`](#listfeedsparams) | type alias |  |
| [`ListFeedsResults`](#listfeedsresults) | type alias |  |
| [`ReadFeedParams`](#readfeedparams) | type alias |  |
| [`ReadFeedResults`](#readfeedresults) | type alias |  |
| [`ReadPersonalStateParams`](#readpersonalstateparams) | type alias |  |
| [`ReadPersonalStateResults`](#readpersonalstateresults) | type alias |  |
| [`WritePersonalStateParams`](#writepersonalstateparams) | type alias |  |
| [`WritePersonalStateResults`](#writepersonalstateresults) | type alias |  |
| [`ListWantedTitlesParams`](#listwantedtitlesparams) | type alias |  |
| [`ListWantedTitlesResults`](#listwantedtitlesresults) | type alias |  |

## Modules

- [`login_params`](login_params.md)
- [`login_results`](login_results.md)
- [`scan_params`](scan_params.md)
- [`scan_results`](scan_results.md)
- [`fetch_title_params`](fetch_title_params.md)
- [`fetch_title_results`](fetch_title_results.md)
- [`list_accounts_params`](list_accounts_params.md)
- [`list_accounts_results`](list_accounts_results.md)
- [`login_start_params`](login_start_params.md)
- [`login_start_results`](login_start_results.md)
- [`login_complete_params`](login_complete_params.md)
- [`login_complete_results`](login_complete_results.md)
- [`search_catalog_params`](search_catalog_params.md)
- [`search_catalog_results`](search_catalog_results.md)
- [`expand_candidates_params`](expand_candidates_params.md)
- [`expand_candidates_results`](expand_candidates_results.md)
- [`purchase_hint_params`](purchase_hint_params.md)
- [`purchase_hint_results`](purchase_hint_results.md)
- [`list_deals_params`](list_deals_params.md)
- [`list_deals_results`](list_deals_results.md)
- [`health_params`](health_params.md)
- [`health_results`](health_results.md)
- [`diagnose_params`](diagnose_params.md)
- [`diagnose_results`](diagnose_results.md)
- [`catalog_detail_params`](catalog_detail_params.md)
- [`catalog_detail_results`](catalog_detail_results.md)
- [`revoke_account_params`](revoke_account_params.md)
- [`revoke_account_results`](revoke_account_results.md)
- [`purchase_hints_params`](purchase_hints_params.md)
- [`purchase_hints_results`](purchase_hints_results.md)
- [`quality_offers_params`](quality_offers_params.md)
- [`quality_offers_results`](quality_offers_results.md)
- [`refresh_credentials_params`](refresh_credentials_params.md)
- [`refresh_credentials_results`](refresh_credentials_results.md)
- [`login_request_params`](login_request_params.md)
- [`login_request_results`](login_request_results.md)
- [`list_series_params`](list_series_params.md)
- [`list_series_results`](list_series_results.md)
- [`list_contributor_params`](list_contributor_params.md)
- [`list_contributor_results`](list_contributor_results.md)
- [`list_feeds_params`](list_feeds_params.md)
- [`list_feeds_results`](list_feeds_results.md)
- [`read_feed_params`](read_feed_params.md)
- [`read_feed_results`](read_feed_results.md)
- [`read_personal_state_params`](read_personal_state_params.md)
- [`read_personal_state_results`](read_personal_state_results.md)
- [`write_personal_state_params`](write_personal_state_params.md)
- [`write_personal_state_results`](write_personal_state_results.md)
- [`list_wanted_titles_params`](list_wanted_titles_params.md)
- [`list_wanted_titles_results`](list_wanted_titles_results.md)

## Traits

### Server

```rust
pub trait Server: 'static {
    fn login(
        self: Rc<Self>,
        _: LoginParams,
        _: LoginResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn scan(
        self: Rc<Self>,
        _: ScanParams,
        _: ScanResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn fetch_title(
        self: Rc<Self>,
        _: FetchTitleParams,
        _: FetchTitleResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_accounts(
        self: Rc<Self>,
        _: ListAccountsParams,
        _: ListAccountsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn login_start(
        self: Rc<Self>,
        _: LoginStartParams,
        _: LoginStartResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn login_complete(
        self: Rc<Self>,
        _: LoginCompleteParams,
        _: LoginCompleteResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn search_catalog(
        self: Rc<Self>,
        _: SearchCatalogParams,
        _: SearchCatalogResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn expand_candidates(
        self: Rc<Self>,
        _: ExpandCandidatesParams,
        _: ExpandCandidatesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn purchase_hint(
        self: Rc<Self>,
        _: PurchaseHintParams,
        _: PurchaseHintResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_deals(
        self: Rc<Self>,
        _: ListDealsParams,
        _: ListDealsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn health(
        self: Rc<Self>,
        _: HealthParams,
        _: HealthResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn diagnose(
        self: Rc<Self>,
        _: DiagnoseParams,
        _: DiagnoseResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn catalog_detail(
        self: Rc<Self>,
        _: CatalogDetailParams,
        _: CatalogDetailResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn revoke_account(
        self: Rc<Self>,
        _: RevokeAccountParams,
        _: RevokeAccountResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn purchase_hints(
        self: Rc<Self>,
        _: PurchaseHintsParams,
        _: PurchaseHintsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn quality_offers(
        self: Rc<Self>,
        _: QualityOffersParams,
        _: QualityOffersResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn refresh_credentials(
        self: Rc<Self>,
        _: RefreshCredentialsParams,
        _: RefreshCredentialsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn login_request(
        self: Rc<Self>,
        _: LoginRequestParams,
        _: LoginRequestResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_series(
        self: Rc<Self>,
        _: ListSeriesParams,
        _: ListSeriesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_contributor(
        self: Rc<Self>,
        _: ListContributorParams,
        _: ListContributorResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_feeds(
        self: Rc<Self>,
        _: ListFeedsParams,
        _: ListFeedsResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn read_feed(
        self: Rc<Self>,
        _: ReadFeedParams,
        _: ReadFeedResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn read_personal_state(
        self: Rc<Self>,
        _: ReadPersonalStateParams,
        _: ReadPersonalStateResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn write_personal_state(
        self: Rc<Self>,
        _: WritePersonalStateParams,
        _: WritePersonalStateResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
    fn list_wanted_titles(
        self: Rc<Self>,
        _: ListWantedTitlesParams,
        _: ListWantedTitlesResults,
    ) -> impl Future<Output = Result<(), Error>> + 'static;
}
```

#### Server::login

```rust
fn login(
    self: Rc<Self>,
    _: LoginParams,
    _: LoginResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::scan

```rust
fn scan(
    self: Rc<Self>,
    _: ScanParams,
    _: ScanResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::fetch_title

```rust
fn fetch_title(
    self: Rc<Self>,
    _: FetchTitleParams,
    _: FetchTitleResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_accounts

```rust
fn list_accounts(
    self: Rc<Self>,
    _: ListAccountsParams,
    _: ListAccountsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::login_start

```rust
fn login_start(
    self: Rc<Self>,
    _: LoginStartParams,
    _: LoginStartResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::login_complete

```rust
fn login_complete(
    self: Rc<Self>,
    _: LoginCompleteParams,
    _: LoginCompleteResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::search_catalog

```rust
fn search_catalog(
    self: Rc<Self>,
    _: SearchCatalogParams,
    _: SearchCatalogResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::expand_candidates

```rust
fn expand_candidates(
    self: Rc<Self>,
    _: ExpandCandidatesParams,
    _: ExpandCandidatesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::purchase_hint

```rust
fn purchase_hint(
    self: Rc<Self>,
    _: PurchaseHintParams,
    _: PurchaseHintResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_deals

```rust
fn list_deals(
    self: Rc<Self>,
    _: ListDealsParams,
    _: ListDealsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::health

```rust
fn health(
    self: Rc<Self>,
    _: HealthParams,
    _: HealthResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::diagnose

```rust
fn diagnose(
    self: Rc<Self>,
    _: DiagnoseParams,
    _: DiagnoseResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::catalog_detail

```rust
fn catalog_detail(
    self: Rc<Self>,
    _: CatalogDetailParams,
    _: CatalogDetailResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::revoke_account

```rust
fn revoke_account(
    self: Rc<Self>,
    _: RevokeAccountParams,
    _: RevokeAccountResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::purchase_hints

```rust
fn purchase_hints(
    self: Rc<Self>,
    _: PurchaseHintsParams,
    _: PurchaseHintsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::quality_offers

```rust
fn quality_offers(
    self: Rc<Self>,
    _: QualityOffersParams,
    _: QualityOffersResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::refresh_credentials

```rust
fn refresh_credentials(
    self: Rc<Self>,
    _: RefreshCredentialsParams,
    _: RefreshCredentialsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::login_request

```rust
fn login_request(
    self: Rc<Self>,
    _: LoginRequestParams,
    _: LoginRequestResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_series

```rust
fn list_series(
    self: Rc<Self>,
    _: ListSeriesParams,
    _: ListSeriesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_contributor

```rust
fn list_contributor(
    self: Rc<Self>,
    _: ListContributorParams,
    _: ListContributorResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_feeds

```rust
fn list_feeds(
    self: Rc<Self>,
    _: ListFeedsParams,
    _: ListFeedsResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::read_feed

```rust
fn read_feed(
    self: Rc<Self>,
    _: ReadFeedParams,
    _: ReadFeedResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::read_personal_state

```rust
fn read_personal_state(
    self: Rc<Self>,
    _: ReadPersonalStateParams,
    _: ReadPersonalStateResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::write_personal_state

```rust
fn write_personal_state(
    self: Rc<Self>,
    _: WritePersonalStateParams,
    _: WritePersonalStateResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

#### Server::list_wanted_titles

```rust
fn list_wanted_titles(
    self: Rc<Self>,
    _: ListWantedTitlesParams,
    _: ListWantedTitlesResults,
) -> impl Future<Output = Result<(), Error>> + 'static
```

## Structs

### Client

```rust
pub struct Client {
    pub client: Client,
}
```

#### Client::login_request

```rust
pub fn login_request(&self) -> Request<Owned, Owned>
```

#### Client::login_request_with_size_hint

```rust
pub fn login_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::scan_request

```rust
pub fn scan_request(&self) -> Request<Owned, Owned>
```

#### Client::scan_request_with_size_hint

```rust
pub fn scan_request_with_size_hint(&self, size_hint: MessageSize) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::fetch_title_request

```rust
pub fn fetch_title_request(&self) -> Request<Owned, Owned>
```

#### Client::fetch_title_request_with_size_hint

```rust
pub fn fetch_title_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_accounts_request

```rust
pub fn list_accounts_request(&self) -> Request<Owned, Owned>
```

#### Client::list_accounts_request_with_size_hint

```rust
pub fn list_accounts_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::login_start_request

```rust
pub fn login_start_request(&self) -> Request<Owned, Owned>
```

#### Client::login_start_request_with_size_hint

```rust
pub fn login_start_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::login_complete_request

```rust
pub fn login_complete_request(&self) -> Request<Owned, Owned>
```

#### Client::login_complete_request_with_size_hint

```rust
pub fn login_complete_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::search_catalog_request

```rust
pub fn search_catalog_request(&self) -> Request<Owned, Owned>
```

#### Client::search_catalog_request_with_size_hint

```rust
pub fn search_catalog_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::expand_candidates_request

```rust
pub fn expand_candidates_request(&self) -> Request<Owned, Owned>
```

#### Client::expand_candidates_request_with_size_hint

```rust
pub fn expand_candidates_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::purchase_hint_request

```rust
pub fn purchase_hint_request(&self) -> Request<Owned, Owned>
```

#### Client::purchase_hint_request_with_size_hint

```rust
pub fn purchase_hint_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_deals_request

```rust
pub fn list_deals_request(&self) -> Request<Owned, Owned>
```

#### Client::list_deals_request_with_size_hint

```rust
pub fn list_deals_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::health_request

```rust
pub fn health_request(&self) -> Request<Owned, Owned>
```

#### Client::health_request_with_size_hint

```rust
pub fn health_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::diagnose_request

```rust
pub fn diagnose_request(&self) -> Request<Owned, Owned>
```

#### Client::diagnose_request_with_size_hint

```rust
pub fn diagnose_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::catalog_detail_request

```rust
pub fn catalog_detail_request(&self) -> Request<Owned, Owned>
```

#### Client::catalog_detail_request_with_size_hint

```rust
pub fn catalog_detail_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::revoke_account_request

```rust
pub fn revoke_account_request(&self) -> Request<Owned, Owned>
```

#### Client::revoke_account_request_with_size_hint

```rust
pub fn revoke_account_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::purchase_hints_request

```rust
pub fn purchase_hints_request(&self) -> Request<Owned, Owned>
```

#### Client::purchase_hints_request_with_size_hint

```rust
pub fn purchase_hints_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::quality_offers_request

```rust
pub fn quality_offers_request(&self) -> Request<Owned, Owned>
```

#### Client::quality_offers_request_with_size_hint

```rust
pub fn quality_offers_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::refresh_credentials_request

```rust
pub fn refresh_credentials_request(&self) -> Request<Owned, Owned>
```

#### Client::refresh_credentials_request_with_size_hint

```rust
pub fn refresh_credentials_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::login_request_request

```rust
pub fn login_request_request(&self) -> Request<Owned, Owned>
```

#### Client::login_request_request_with_size_hint

```rust
pub fn login_request_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_series_request

```rust
pub fn list_series_request(&self) -> Request<Owned, Owned>
```

#### Client::list_series_request_with_size_hint

```rust
pub fn list_series_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_contributor_request

```rust
pub fn list_contributor_request(&self) -> Request<Owned, Owned>
```

#### Client::list_contributor_request_with_size_hint

```rust
pub fn list_contributor_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_feeds_request

```rust
pub fn list_feeds_request(&self) -> Request<Owned, Owned>
```

#### Client::list_feeds_request_with_size_hint

```rust
pub fn list_feeds_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::read_feed_request

```rust
pub fn read_feed_request(&self) -> Request<Owned, Owned>
```

#### Client::read_feed_request_with_size_hint

```rust
pub fn read_feed_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::read_personal_state_request

```rust
pub fn read_personal_state_request(&self) -> Request<Owned, Owned>
```

#### Client::read_personal_state_request_with_size_hint

```rust
pub fn read_personal_state_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::write_personal_state_request

```rust
pub fn write_personal_state_request(&self) -> Request<Owned, Owned>
```

#### Client::write_personal_state_request_with_size_hint

```rust
pub fn write_personal_state_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

#### Client::list_wanted_titles_request

```rust
pub fn list_wanted_titles_request(&self) -> Request<Owned, Owned>
```

#### Client::list_wanted_titles_request_with_size_hint

```rust
pub fn list_wanted_titles_request_with_size_hint(
    &self,
    size_hint: MessageSize,
) -> Request<Owned, Owned>
```

Creates a request with an allocation hint for its first segment.
Use the estimated size of the params struct and its contents (as returned by
`total_size()`), excluding RPC overhead. The message can grow beyond the hint.

Implements: `Clone`, `FromClientHook`, `FromPointerBuilder<'a>`, `FromPointerReader<'a>`, `FromServer<_S>`, `HasTypeId`, `SetterInput<Owned>`

### Owned

```rust
pub struct Owned(/* private */);
```

Implements: `Clone`, `Copy`, `Introspect`, `Owned`, `Pipelined`, `SetterInput<Owned>`

### ServerDispatch

```rust
pub struct ServerDispatch<_T> {
    pub server: Rc<_T>,
}
```

#### ServerDispatch::dispatch_call_internal

```rust
pub fn dispatch_call_internal(
    this: Rc<_T>,
    method_id: u16,
    params: Params<Owned>,
    results: Results<Owned>,
) -> DispatchCallResult
```

Implements: `Clone`, `Deref`, `Server`

## Type aliases

### LoginParams

```rust
pub type LoginParams = Params<Owned>;
```

### LoginResults

```rust
pub type LoginResults = Results<Owned>;
```

### ScanParams

```rust
pub type ScanParams = Params<Owned>;
```

### ScanResults

```rust
pub type ScanResults = Results<Owned>;
```

### FetchTitleParams

```rust
pub type FetchTitleParams = Params<Owned>;
```

### FetchTitleResults

```rust
pub type FetchTitleResults = Results<Owned>;
```

### ListAccountsParams

```rust
pub type ListAccountsParams = Params<Owned>;
```

### ListAccountsResults

```rust
pub type ListAccountsResults = Results<Owned>;
```

### LoginStartParams

```rust
pub type LoginStartParams = Params<Owned>;
```

### LoginStartResults

```rust
pub type LoginStartResults = Results<Owned>;
```

### LoginCompleteParams

```rust
pub type LoginCompleteParams = Params<Owned>;
```

### LoginCompleteResults

```rust
pub type LoginCompleteResults = Results<Owned>;
```

### SearchCatalogParams

```rust
pub type SearchCatalogParams = Params<Owned>;
```

### SearchCatalogResults

```rust
pub type SearchCatalogResults = Results<Owned>;
```

### ExpandCandidatesParams

```rust
pub type ExpandCandidatesParams = Params<Owned>;
```

### ExpandCandidatesResults

```rust
pub type ExpandCandidatesResults = Results<Owned>;
```

### PurchaseHintParams

```rust
pub type PurchaseHintParams = Params<Owned>;
```

### PurchaseHintResults

```rust
pub type PurchaseHintResults = Results<Owned>;
```

### ListDealsParams

```rust
pub type ListDealsParams = Params<Owned>;
```

### ListDealsResults

```rust
pub type ListDealsResults = Results<Owned>;
```

### HealthParams

```rust
pub type HealthParams = Params<Owned>;
```

### HealthResults

```rust
pub type HealthResults = Results<Owned>;
```

### DiagnoseParams

```rust
pub type DiagnoseParams = Params<Owned>;
```

### DiagnoseResults

```rust
pub type DiagnoseResults = Results<Owned>;
```

### CatalogDetailParams

```rust
pub type CatalogDetailParams = Params<Owned>;
```

### CatalogDetailResults

```rust
pub type CatalogDetailResults = Results<Owned>;
```

### RevokeAccountParams

```rust
pub type RevokeAccountParams = Params<Owned>;
```

### RevokeAccountResults

```rust
pub type RevokeAccountResults = Results<Owned>;
```

### PurchaseHintsParams

```rust
pub type PurchaseHintsParams = Params<Owned>;
```

### PurchaseHintsResults

```rust
pub type PurchaseHintsResults = Results<Owned>;
```

### QualityOffersParams

```rust
pub type QualityOffersParams = Params<Owned>;
```

### QualityOffersResults

```rust
pub type QualityOffersResults = Results<Owned>;
```

### RefreshCredentialsParams

```rust
pub type RefreshCredentialsParams = Params<Owned>;
```

### RefreshCredentialsResults

```rust
pub type RefreshCredentialsResults = Results<Owned>;
```

### LoginRequestParams

```rust
pub type LoginRequestParams = Params<Owned>;
```

### LoginRequestResults

```rust
pub type LoginRequestResults = Results<Owned>;
```

### ListSeriesParams

```rust
pub type ListSeriesParams = Params<Owned>;
```

### ListSeriesResults

```rust
pub type ListSeriesResults = Results<Owned>;
```

### ListContributorParams

```rust
pub type ListContributorParams = Params<Owned>;
```

### ListContributorResults

```rust
pub type ListContributorResults = Results<Owned>;
```

### ListFeedsParams

```rust
pub type ListFeedsParams = Params<Owned>;
```

### ListFeedsResults

```rust
pub type ListFeedsResults = Results<Owned>;
```

### ReadFeedParams

```rust
pub type ReadFeedParams = Params<Owned>;
```

### ReadFeedResults

```rust
pub type ReadFeedResults = Results<Owned>;
```

### ReadPersonalStateParams

```rust
pub type ReadPersonalStateParams = Params<Owned>;
```

### ReadPersonalStateResults

```rust
pub type ReadPersonalStateResults = Results<Owned>;
```

### WritePersonalStateParams

```rust
pub type WritePersonalStateParams = Params<Owned>;
```

### WritePersonalStateResults

```rust
pub type WritePersonalStateResults = Results<Owned>;
```

### ListWantedTitlesParams

```rust
pub type ListWantedTitlesParams = Params<Owned>;
```

### ListWantedTitlesResults

```rust
pub type ListWantedTitlesResults = Results<Owned>;
```
