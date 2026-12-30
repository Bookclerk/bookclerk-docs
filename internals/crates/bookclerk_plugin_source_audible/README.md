# bookclerk_plugin_source_audible

Audible storefront guest: OAuth login, library scan, catalog lookups and
download + decrypt, over [audible-rs](https://github.com/mkb79/audible-rs).

The binary serves these to the host as a jailed plugin guest. The host
seals the credentials and passes them in on each call; nothing here opens
the library database.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OwnDevice`](#owndevice) | struct | The operator's own device file as the `widevine_device` setting holds it: base64 text, not checked until a fetch needs it, so a bad value fails that fetch and nothing else. It holds a private key, so its `Debug` shows only the length. |
| [`ServiceAddress`](#serviceaddress) | struct | Address of the device file service the operator chose, as the `device_service_url` setting holds it. It may carry a key, so its `Debug` shows only the length. |
| [`LicenseSummary`](#licensesummary) | struct | Public summary of a license grant (no secrets). |
| [`DecryptOutcome`](#decryptoutcome) | struct | Outcome of a successful decrypt. |
| [`AudibleScanCursor`](#audiblescancursor) | struct | Where an Audible scan pass stands between pages: the library listing's continuation token and the delta state token the pass's first page returned (Audible sends it only there, so the pass carries it to the last page, which hands it to the host). |
| [`DownloadOptions`](#downloadoptions) | struct | What one `fetchTitle` call asks of the download path. |
| [`LibraryPageRequest`](#librarypagerequest) | struct | Library listing filters and paging for one `/1.0/library` request. |
| [`LibraryPageRows`](#librarypagerows) | struct | One `/1.0/library` page mapped to scan rows. |
| [`DeviceService`](#deviceservice) | enum | The outside service one fetch may get a device file from. |
| [`DrmError`](#drmerror) | enum | Failures while locating input, credentials, or running native decrypt/remux. |
| [`AudibleError`](#audibleerror) | enum | Failures from Audible login, library sync, licensing, or download/decrypt. |
| [`Bitrate`](#bitrate) | enum | Audible license bitrate tier, the instance's `bitrate` setting. |
| [`fetch_chapter_info`](#fetch_chapter_info) | function | Fetch curated chapter metadata (`chapter_info` object). |
| [`check_wvd`](#check_wvd) | function | Checks that `bytes` are a `.wvd` device file a fetch could use: at most `MAX_WVD_BYTES`, a complete version 1 or 2 layout, and a readable RSA private key. |
| [`request_content_license`](#request_content_license) | function | Request an Adrm/Mpeg download license for `asin`. |
| [`summarize_license`](#summarize_license) | function | Summarize a license without exposing voucher / URL query secrets. |
| [`decrypt_adrm_native`](#decrypt_adrm_native) | function | Native Adrm aaxc decrypt (+ optional brand trim) to a DRM-free M4B. |
| [`decrypt_cenc_native`](#decrypt_cenc_native) | function | Native CENC decrypt for Audible Widevine media (and compatible CENC files). |
| [`deregister_device`](#deregister_device) | function | Deregister the device behind `client`, leaving the account's other devices registered. |
| [`guest_fetch_title`](#guest_fetch_title) | function | Download + decrypt one title into the guest's scratch folder; return the clear files as streamed bodies (never encrypted on the wire). |
| [`guest_login_complete`](#guest_login_complete) | function | Await a pending OAuth session and return account + opaque credential bytes. |
| [`guest_login_request`](#guest_login_request) | function | Answers one browser request of a sign-in `guest_login_start` began. |
| [`guest_login_start`](#guest_login_start) | function | Start LoginServer OAuth; return `(session_id, browser_url)`. |
| [`guest_quality_offers`](#guest_quality_offers) | function | Answers `qualityOffers`: the stream the account would download for each title today, from Audible's content metadata (nothing is licensed). |
| [`guest_refresh_credentials`](#guest_refresh_credentials) | function | Renews the account's access token when it expires within `refresh_within_ms` (`ContentSource.refreshCredentials`), as the install that keeps the sign-in does ahead of expiry, and hands back the renewed credentials with the token's expiry. |
| [`guest_revoke_account`](#guest_revoke_account) | function | Deregister the Audible device that login registered for these credentials. |
| [`guest_scan_page`](#guest_scan_page) | function | RPC scan: one page of one account's pass (the host upserts books). |
| [`guest_read_personal_state`](#guest_read_personal_state) | function | `readPersonalState`: the account holder's state for the titles asked for. Audible has no listing of titles with changed state, so a call with no product ids answers nothing; the host always names its titles. |
| [`guest_write_personal_state`](#guest_write_personal_state) | function | `writePersonalState`: saves each change's position, finished mark, ratings, review and place on the wishlist on Audible. A change naming no ASIN is refused. |
| [`rating_scale`](#rating_scale) | function | The scale Audible rates on: whole stars, with the performance and the story rated apart from the overall rating. |
| [`personal_reads`](#personal_reads) | function | The fields this guest reads. |
| [`personal_writes`](#personal_writes) | function | The fields this guest writes. |
| [`collect_account_books`](#collect_account_books) | function | Fetch every library page for one account without touching the library DB (a full pass). |
| [`fetch_library_page`](#fetch_library_page) | function | Fetch one library page for one account without touching the library DB. |
| [`item_to_scan_book`](#item_to_scan_book) | function | Reads one library item, as Audible sends it, into the row a scan answers with. |
| [`guest_list_wanted_titles`](#guest_list_wanted_titles) | function | `listWantedTitles`: the account holder's wishlist, a page at a time. |
| [`Result`](#result) | type alias | Result alias for Audible auth, sync, license, and download operations. |
| [`ID`](#id) | constant | Plugin id of this storefront (`audible`), stamped on accounts it returns. |
| [`DEVICE_SERVICE_PERMISSION`](#device_service_permission) | constant | Key of the manifest's `[[account_permissions]]` entry for the device file service. |
| [`MAX_WVD_BYTES`](#max_wvd_bytes) | constant | Largest device file accepted, in bytes. Real ones are a few KiB, and the file must fit in the account's credentials (64 KiB) in base64 beside the sign-in. |
| [`OWN_DEVICE_SETTING`](#own_device_setting) | constant | The secret setting that holds the operator's own device file in base64. |

## Re-exports

- [`audible_rs::auth::device::DeviceKind`](https://docs.rs/audible_rs/latest/audible_rs/auth/device/enum.DeviceKind.html)
- [`audible_rs::auth::login::CredentialForm`](https://docs.rs/audible_rs/latest/audible_rs/auth/login/reading/struct.CredentialForm.html)
- [`audible_rs::auth::login::Credentials`](https://docs.rs/audible_rs/latest/audible_rs/auth/login/reading/struct.Credentials.html)
- [`audible_rs::auth::login::LoginDefaults`](https://docs.rs/audible_rs/latest/audible_rs/auth/login/server/struct.LoginDefaults.html)
- [`audible_rs::auth::login::SignedIn`](https://docs.rs/audible_rs/latest/audible_rs/auth/login/reading/enum.SignedIn.html)
- [`audible_rs::auth::login::SubmittedLogin`](https://docs.rs/audible_rs/latest/audible_rs/auth/login/reading/struct.SubmittedLogin.html)

## Modules

- [`catalog`](catalog.md): Public Audible catalog helpers for Discover (`search_catalog` / expand / purchase).
- [`quality`](quality.md): `qualityOffers`: which stream an account would download for a title today, read from Audible's content metadata endpoint without licensing anything.

## Structs

### OwnDevice

```rust
pub struct OwnDevice(/* private */);
```

The operator's own device file as the `widevine_device` setting holds it:
base64 text, not checked until a fetch needs it, so a bad value fails that
fetch and nothing else. It holds a private key, so its `Debug` shows only
the length.

#### OwnDevice::from_secrets

```rust
pub fn from_secrets(secrets: &Value) -> Option<Self>
```

Reads the setting from the instance's `SECRETS` object.

##### Arguments

* `secrets` - The `SECRETS` binding as JSON; `Null` when the plugin
  was given none.

##### Returns

`None` when the setting is unset. Blank text is a device that does
not load, so a mistake never falls back to the service.

#### OwnDevice::check

```rust
pub fn check(&self) -> Result<()>
```

Checks that a fetch could use the setting: that its base64 decodes to
a device file [`check_wvd`](#check_wvd) accepts. Public so the `widevine_device`
fuzz target and its replay test drive the decoding a fetch runs.

##### Errors

Returns [`AudibleError::Widevine`](#audibleerror) naming the setting, never quoting
the value, when it does not.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ServiceAddress

```rust
pub struct ServiceAddress(/* private */);
```

Address of the device file service the operator chose, as the
`device_service_url` setting holds it. It may carry a key, so its `Debug`
shows only the length.

#### ServiceAddress::from_secrets

```rust
pub fn from_secrets(secrets: &Value) -> Option<Self>
```

Reads the setting from the instance's `SECRETS` object.

##### Arguments

* `secrets` - The `SECRETS` binding as JSON; `Null` when the plugin
  was given none.

##### Returns

`None` when the setting is unset. Text that is no address is kept, so
a mistake fails the fetch instead of asking AudibleCdm.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### LicenseSummary

```rust
pub struct LicenseSummary {
    pub asin: String,
    pub status_code: String,
    pub drm_type: Option<String>,
    pub content_format: Option<String>,
    pub content_size: Option<u64>,
    pub granted: bool,
    pub denial_message: Option<String>,
    pub has_voucher: bool,
    pub offline_url_present: bool,
}
```

Public summary of a license grant (no secrets).

**Fields**

- `asin`: Amazon ASIN identifier.
- `status_code`: Status code.
- `drm_type`: DRM type.
- `content_format`: Content format.
- `content_size`: Content size.
- `granted`: Granted.
- `denial_message`: Denial message.
- `has_voucher`: Has voucher.
- `offline_url_present`: Offline URL present.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Serialize`

### DecryptOutcome

```rust
pub struct DecryptOutcome {
    pub output: PathBuf,
}
```

Outcome of a successful decrypt.

**Fields**

- `output`: Path written on success (same as the request's output).

Implements: `Clone`, `Debug`

### AudibleScanCursor

```rust
pub struct AudibleScanCursor {
    pub continuation: String,
    pub state_token: Option<String>,
}
```

Where an Audible scan pass stands between pages: the library listing's
continuation token and the delta state token the pass's first page
returned (Audible sends it only there, so the pass carries it to the last
page, which hands it to the host).

It is the plugin's own store cursor: the SDK's [`scan_page`](../../../plugins/sdk/rust/README.md#scan_page) helper wraps
it in the scan cursor the host sees.

**Fields**

- `continuation`: Continuation token of the next library page.
- `state_token`: State token the pass has seen so far, if any.

#### AudibleScanCursor::parse

```rust
pub fn parse(cursor: &str) -> Result<Option<Self>, PluginError>
```

Reads a store cursor this plugin wrote; the empty cursor starts a pass.

##### Errors

Returns an `invalid_cursor` [`PluginError`](../bookclerk_plugin_abi_wire/error.md#pluginerror) for text this plugin did
not write.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

### DownloadOptions

```rust
pub struct DownloadOptions {
    pub quality: Bitrate,
    pub widevine: bool,
    pub xhe_aac: bool,
    pub own_device: Option<OwnDevice>,
    pub device_service: DeviceService,
    pub cover_size: String,
    pub chapter_layout: String,
    pub strip_brand_audio: bool,
    pub download_speed_limit_kbps: u32,
    pub save_metadata_json: bool,
    pub download_clips_bookmarks: bool,
    pub download_pdf: bool,
}
```

What one `fetchTitle` call asks of the download path.

Packaging (format, naming, tagging) is the host's job after the guest
returns plain audio, so only the knobs that change what is downloaded
live here.

**Fields**

- `quality`: License bitrate tier.
- `widevine`: Prefer the Widevine/CENC download when Audible offers it.
- `xhe_aac`: Prefer xHE-AAC on the Widevine path when offered.
- `own_device`: The operator's own Widevine device file, from the plugin's settings.
- `device_service`: The service that hands out Widevine device files, and whether the
  account's owner allows it.
- `cover_size`: Cover image size to request (`500`, `1215` or `native`).
- `chapter_layout`: Chapter API layout to request (`tree` or `flat`).
- `strip_brand_audio`: Trim Audible's brand intro and outro from the remux window.
- `download_speed_limit_kbps`: Download speed cap in KB/s (`0` = unlimited).
- `save_metadata_json`: Hand back the account's library record of the title as a
  `catalogRecord` file.
- `download_clips_bookmarks`: Hand back the account's clips and bookmarks as an `annotations` file.
- `download_pdf`: Hand back the title's PDF as a `companionPdf` file when it has one.

#### DownloadOptions::from_host

```rust
pub fn from_host(fetch: &FetchOptions, source_config: &Value) -> Self
```

Builds the options for one fetch from the host's wire knobs and the
instance's settings.

Empty `cover_size` and `chapter_layout` keep the defaults (`500` and
`tree`). `own_device` stays unset and `device_service` off: both need
the plugin's sealed settings, which do not come with the call.

##### Arguments

* `fetch` - `FetchTitleParams.fetch` as the host sent it.
* `source_config` - The instance's settings document.

Implements: `Clone`, `Debug`, `Default`, `Eq`, `PartialEq`

### LibraryPageRequest

```rust
pub struct LibraryPageRequest {
    pub continuation: Option<String>,
    pub state_token: Option<String>,
    pub page_size: u32,
    pub import_episodes: bool,
    pub import_plus_titles: bool,
}
```

Library listing filters and paging for one `/1.0/library` request.

**Fields**

- `continuation`: Continuation token of the page to fetch; `None` for the first page.
- `state_token`: Delta state token from the account's last pass; `None` for a full pass.
- `page_size`: Items per page (`num_results`).
- `import_episodes`: When true, keep podcast episodes.
- `import_plus_titles`: When true, keep Plus catalog titles that are not owned outright.

Implements: `Clone`, `Debug`, `Default`

### LibraryPageRows

```rust
pub struct LibraryPageRows {
    pub books: Vec<ScanBook>,
    pub removed: Vec<String>,
    pub next_continuation: Option<String>,
    pub state_token: Option<String>,
}
```

One `/1.0/library` page mapped to scan rows.

**Fields**

- `books`: Titles to upsert.
- `removed`: ASINs the delta reports as gone from the library (empty on a full pass).
- `next_continuation`: Continuation token of the next page; `None` on the last page.
- `state_token`: State token the response carried (Audible sends it on the first page).

Implements: `Clone`, `Debug`, `Default`

## Enums

### DeviceService

```rust
pub enum DeviceService {
    Off,
    BadAddress,
    NotAllowed(AccountPermission),
    Allowed { endpoint: Url, name: ServiceName },
}
```

The outside service one fetch may get a device file from.

**Variants**

- `Off`: The operator turned the service off.
- `BadAddress`: The operator's address for another service is not one.
- `NotAllowed`: The account's owner has not allowed it: nothing is sent.
- `Allowed`: The account's owner allows it.
  - `endpoint`: Where to send the signed request.
  - `name`: The name the owner allowed.

#### DeviceService::choose

```rust
pub fn choose(
    source_config: &Value,
    address: Option<&ServiceAddress>,
    granted: &[AccountPermissionGrant],
) -> Self
```

Works out the service of one fetch.

##### Arguments

* `source_config` - The instance's settings document; may be `null`.
* `address` - The operator's own service, when the setting holds one.
* `granted` - What the account's owner allows, as the host sent it
  with the call.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DrmError

```rust
pub enum DrmError {
    InputMissing(PathBuf),
    OutputMissing(PathBuf),
    MissingCredentials,
    UnsupportedActivationBytes,
    InvalidKey(String),
    Mp4(String),
    Native(String),
    Io(Error),
    Other(Error),
}
```

Failures while locating input, credentials, or running native decrypt/remux.

**Variants**

- `InputMissing`: Encrypted source file is not on disk at the expected path.
- `OutputMissing`: Decrypt finished but the plaintext output path was not created.
- `MissingCredentials`: AAXC decrypt was requested without both `audible_key` and `audible_iv`.
- `UnsupportedActivationBytes`: Legacy AAX activation-bytes decrypt is not implemented; use AAXC key/iv.
- `InvalidKey`: Key or IV bytes failed validation before native decrypt.
- `Mp4`: MP4 container parse or remux failed (including exhausted `moov` slack).
- `Native`: In-process decrypt/transform reported a sample-level failure.
- `Io`: Filesystem or read/write error during decrypt.
- `Other`: Unexpected anyhow failure bubbled from a helper.

Implements: `Debug`, `Display`, `Error`, `From<Error>`, `From<Mp4Error>`

### AudibleError

```rust
pub enum AudibleError {
    Auth(String),
    NoAccounts(String),
    Sync(String),
    License(String),
    Throttled(String),
    NoAaxcAsset { asin: String, message: String },
    Widevine(String),
    Download(String),
    RefreshKeptElsewhere(String),
    DeviceServiceNotAllowed(AccountPermission),
    Io(Error),
    Other(Error),
}
```

Failures from Audible login, library sync, licensing, or download/decrypt.

**Variants**

- `Auth`: Login, token refresh, or authenticator load failed.
- `NoAccounts`: The host passed no credentials, or none matching the requested accounts.
- `Sync`: Library listing or metadata sync against Audible APIs failed.
- `License`: Content license request was rejected or returned an unexpected payload.
- `Throttled`: Audible refused a license because the account is downloading too
  much (it throttles for a day or two), or answered another request
  with HTTP 429. The host pauses automatic downloads on the account
  instead of retrying into the throttle.
- `NoAaxcAsset`: Adrm licenserequest returned 000307 — title is Widevine-only (no aaxc).
  - `asin`: Title ASIN that has no AAXC asset.
  - `message`: Upstream error detail from Audible.
- `Widevine`: Widevine CDM load, provisioning, or CENC decrypt failed.
- `Download`: HTTP download of audio/PDF/cover bytes failed.
- `RefreshKeptElsewhere`: The access token has expired and another install keeps the account's
  sign-in, so this call may not refresh it (`refreshKeptElsewhere`).
- `DeviceServiceNotAllowed`: The download needs a Widevine device file and the account's owner has
  not allowed the service that hands them out; nothing was sent.
- `Io`: Local filesystem I/O while reading or writing cache files.
- `Other`: Unexpected failure wrapped from `anyhow`.

#### AudibleError::license_refused

```rust
pub fn license_refused(reason: &str, message: String) -> Self
```

The error for a refused license: [`Self::Throttled`](#audibleerror) when Audible's
reason says the account is being throttled, otherwise
[`Self::License`](#audibleerror) with `message`.

##### Arguments

* `reason` - Audible's denial reason, as it sent it.
* `message` - The full message for a plain refusal.

#### AudibleError::is_throttled

```rust
pub fn is_throttled(&self) -> bool
```

True when this error says Audible is throttling the account.

#### AudibleError::is_refresh_kept_elsewhere

```rust
pub fn is_refresh_kept_elsewhere(&self) -> bool
```

True when the call refused an expired sign-in it may not refresh
([`Self::RefreshKeptElsewhere`](#audibleerror)).

#### AudibleError::is_no_aaxc_asset

```rust
pub fn is_no_aaxc_asset(&self) -> bool
```

Returns true when this error is [`Self::NoAaxcAsset`](#audibleerror) (retry via Widevine).

Implements: `Debug`, `Display`, `Error`, `From<ApiError>`, `From<AuthError>`, `From<Error>`, `From<LoginError>`

### Bitrate

```rust
pub enum Bitrate {
    High,
    Normal,
}
```

Audible license bitrate tier, the instance's `bitrate` setting.

**Variants**

- `High`: Highest bitrate Audible offers for the title (the default).
- `Normal`: Audible's standard, lower bitrate.

#### Bitrate::from_source_config

```rust
pub fn from_source_config(source_config: &Value) -> Self
```

Reads the instance's `bitrate` setting (`high` / `normal`, any case).

##### Arguments

* `source_config` - The instance's settings document; may be `null`.

##### Returns

The configured tier, or [`Bitrate::High`](#bitrate) when the setting is missing
or holds an unknown value.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `From<Bitrate>`, `PartialEq`

## Functions

### fetch_chapter_info

```rust
pub async fn fetch_chapter_info(
    client: &Client,
    marketplace: &str,
    asin: &str,
    quality: Bitrate,
    chapter_layout: &str,
) -> Result<Value>
```

Fetch curated chapter metadata (`chapter_info` object).

#### Errors

Returns an error when the operation fails.

### check_wvd

```rust
pub fn check_wvd(bytes: &[u8]) -> Result<()>
```

Checks that `bytes` are a `.wvd` device file a fetch could use: at most
[`MAX_WVD_BYTES`](#max_wvd_bytes), a complete version 1 or 2 layout, and a readable RSA
private key.

#### Arguments

* `bytes` - The file, from the provisioning service, the account's
  credentials or the operator.

#### Errors

Returns [`AudibleError::Widevine`](#audibleerror) saying which rule failed, never
quoting the file.

### request_content_license

```rust
pub async fn request_content_license(
    client: &Client,
    marketplace: &str,
    asin: &str,
    quality: Bitrate,
) -> Result<DownloadLicense>
```

Request an Adrm/Mpeg download license for `asin`.

#### Errors

Returns an error when the operation fails.

### summarize_license

```rust
pub fn summarize_license(license: &DownloadLicense) -> LicenseSummary
```

Summarize a license without exposing voucher / URL query secrets.

### decrypt_adrm_native

```rust
pub fn decrypt_adrm_native(
    input: &Path,
    output: &Path,
    audible_key_hex: &str,
    audible_iv_hex: &str,
    trim: Option<TrimRange>,
) -> Result<DecryptOutcome, DrmError>
```

Native Adrm aaxc decrypt (+ optional brand trim) to a DRM-free M4B.

Every audio track is kept: one with the first track's sample entry is
decrypted under the given key, a clear `mp4a` track beside it is copied.

The download is used up: it is decrypted inside its own file, which then
takes the output's name, so scratch never holds the title twice. An input
refused before its samples move is left as it was; one whose decrypt fails
midway is deleted.

#### Errors

A path that is refused, a key or IV that is not 16 bytes of hex, an input
that does not parse, a later track under protection the key does not
cover, or an I/O failure while writing `output`.

### decrypt_cenc_native

```rust
pub fn decrypt_cenc_native(
    input: &Path,
    output: &Path,
    kid_hex: &str,
    key_hex: &str,
    trim: Option<TrimRange>,
) -> Result<DecryptOutcome, DrmError>
```

Native CENC decrypt for Audible Widevine media (and compatible CENC files).

Audible’s acquire path downloads a DASH **fragmented** CENC MP4 (`moof`/`senc`).
Progressive `enca` (constant_IV / `saiz`+`saio`) is supported as a general CENC
fallback when the input is not fragmented DASH.

The download is used up, as by [`decrypt_adrm_native`](#decrypt_adrm_native).

#### Errors

A path that is refused, a key id or key that is not 16 bytes of hex, an
input that does not parse, a track whose `tenc` is missing or names
another key id, an `aavd` track, or an I/O failure while writing
`output`.

### deregister_device

```rust
pub async fn deregister_device(client: &Client) -> Result<Option<String>>
```

Deregister the device behind `client`, leaving the account's other
devices registered.

Exposed for wiremock CI tests (inject a [`Client`](https://docs.rs/audible_rs/latest/audible_rs/api/client/struct.Client.html) with
`auth_base_override`).

#### Returns

The device name Amazon assigned at registration, when known.

#### Errors

Returns an error when the token refresh fails or Amazon rejects the
deregistration.

### guest_fetch_title

```rust
pub async fn guest_fetch_title(
    credentials: &Value,
    title_id: &str,
    scratch: &FetchScratch,
    options: &DownloadOptions,
    records_only: bool,
    refresh_kept_elsewhere: bool,
) -> Result<PlainFetch>
```

Download + decrypt one title into the guest's scratch folder; return the
clear files as streamed bodies (never encrypted on the wire).

`options` holds the host's fetch knobs and the instance's settings; with
`records_only` nothing but the store's records is fetched. Packaging
stays with the host.

#### Errors

Returns an error when the operation fails.

### guest_login_complete

```rust
pub async fn guest_login_complete(session_id: &str) -> Result<LoginResult>
```

Await a pending OAuth session and return account + opaque credential bytes.

#### Errors

Returns an error when the operation fails.

### guest_login_request

```rust
pub async fn guest_login_request(
    request: SignInRequest,
) -> Result<SignInResponse, PluginError>
```

Answers one browser request of a sign-in [`guest_login_start`](#guest_login_start) began.

#### Errors

Returns `not_found` when the session is unknown or already collected,
and `invalid_params` when the host's request has a method, target or
header the HTTP types refuse.

### guest_login_start

```rust
pub async fn guest_login_start(params: &LoginParams) -> Result<(String, String)>
```

Start LoginServer OAuth; return `(session_id, browser_url)`.

The host serves the sign-in under `params.sign_in.path` on the library's
own origin and forwards each browser request to [`guest_login_request`](#guest_login_request);
the URL returned is the config page under that path. Completes later via
[`guest_login_complete`](#guest_login_complete).

#### Errors

Returns [`AudibleError::Auth`](#audibleerror) when the host offered no sign-in path or
the session map is poisoned.

### guest_quality_offers

```rust
pub async fn guest_quality_offers(
    credentials: &Value,
    params: &QualityOffersParams,
) -> Result<QualityOffersResult>
```

Answers `qualityOffers`: the stream the account would download for each
title today, from Audible's content metadata (nothing is licensed).

The instance's settings (`bitrate`, `widevine`, `xhe_aac`) pick the
request, as for a download. A
token refreshed on the way is handed back.

#### Errors

Returns an error when the credentials do not sign in or Audible
throttles the account.

### guest_refresh_credentials

```rust
pub async fn guest_refresh_credentials(
    credentials: &Value,
    refresh_within_ms: u64,
) -> Result<RefreshCredentialsResult>
```

Renews the account's access token when it expires within
`refresh_within_ms` (`ContentSource.refreshCredentials`), as the install
that keeps the sign-in does ahead of expiry, and hands back the renewed
credentials with the token's expiry.

#### Errors

Returns an error when the credentials do not decode or Audible refuses
the refresh.

### guest_revoke_account

```rust
pub async fn guest_revoke_account(credentials: &Value) -> Result<Option<String>>
```

Deregister the Audible device that login registered for these credentials.

Only this device is removed (`deregister_all = false`); the account's other
devices stay. Amazon invalidates the tokens on success, so the host deletes
the credentials afterwards either way.

#### Arguments

* `credentials` - Credential JSON exactly as login returned it.

#### Returns

The device name Amazon assigned at registration, when the credentials
record one.

#### Errors

Returns an error when the credentials do not parse, the token refresh
fails, or Amazon rejects the deregistration.

### guest_scan_page

```rust
pub async fn guest_scan_page(params: &ScanParams) -> Result<ScanPage, PluginError>
```

RPC scan: one page of one account's pass (the host upserts books).

With a non-empty `syncToken` the pass is a delta: Audible lists items
added or revoked since that state token, revoked ASINs come back in
`removed`, and the pass ends with `complete = false`. Without one the pass
lists the whole active library and ends `complete`. Either way the last
page returns the state token Audible issued for the pass, so the next
pass can be a delta. The SDK's [`scan_page`](../../../plugins/sdk/rust/README.md#scan_page) helper pages Audible's
library pages into scan replies.

#### Arguments

* `params` - The pass's account, credential, options, cursor and sync
  token.

#### Errors

Returns `invalid_cursor` for a cursor this plugin did not write, and
`internal` when the credential is missing or invalid, the page request
fails, or the next cursor would exceed `maxScanCursorBytes`.

### guest_read_personal_state

```rust
pub async fn guest_read_personal_state(
    params: &ReadPersonalStateParams,
) -> Result<ReadPersonalStateResult, PluginError>
```

`readPersonalState`: the account holder's state for the titles asked
for. Audible has no listing of titles with changed state, so a call with
no product ids answers nothing; the host always names its titles.

#### Errors

`unauthorized` for a missing or foreign credential, `invalid_cursor`
for any cursor (one call answers in one page), and the error of a
failed Audible request.

### guest_write_personal_state

```rust
pub async fn guest_write_personal_state(
    params: &WritePersonalStateParams,
) -> Result<WritePersonalStateResult, PluginError>
```

`writePersonalState`: saves each change's position, finished mark,
ratings, review and place on the wishlist on Audible. A change naming no ASIN is refused.

#### Errors

`unauthorized` for a missing or foreign credential, or when the sign-in
cannot be used; `rate_limited` or `unauthorized` when Audible asked to
slow down or refused the sign-in before any change was answered.

### rating_scale

```rust
pub fn rating_scale() -> RatingScale
```

The scale Audible rates on: whole stars, with the performance and the
story rated apart from the overall rating.

### personal_reads

```rust
pub fn personal_reads() -> PersonalFields
```

The fields this guest reads.

### personal_writes

```rust
pub fn personal_writes() -> PersonalFields
```

The fields this guest writes.

### collect_account_books

```rust
pub async fn collect_account_books(
    client: &Client,
    account_id: &str,
    marketplace: &str,
    page_size: u32,
    import_episodes: bool,
    import_plus_titles: bool,
) -> Result<(Vec<ScanBook>, u32)>
```

Fetch every library page for one account without touching the library DB
(a full pass).

#### Errors

Returns an error when the operation fails.

### fetch_library_page

```rust
pub async fn fetch_library_page(
    client: &Client,
    account_id: &str,
    marketplace: &str,
    request: &LibraryPageRequest,
) -> Result<LibraryPageRows>
```

Fetch one library page for one account without touching the library DB.

A request with a `state_token` is a delta: it asks for active and revoked
items changed since that token, and revoked or soft-deleted items come
back in [`LibraryPageRows::removed`](#librarypagerows). Without one it lists the active
library and skips soft-deleted items.

#### Errors

Returns an error when the request fails.

### item_to_scan_book

```rust
pub fn item_to_scan_book(
    item: &Value,
    account_id: &str,
    marketplace: &str,
) -> Option<ScanBook>
```

Reads one library item, as Audible sends it, into the row a scan answers
with.

Public so the `audible_library_item` fuzz target and its replay test
drive the code a scan runs.

#### Arguments

* `item` - One entry of the library answer's `items` (untrusted).
* `account_id` - The account whose library it is.
* `marketplace` - The account's marketplace, which its ASIN belongs to.

#### Returns

`None` without an ASIN or a title.

### guest_list_wanted_titles

```rust
pub async fn guest_list_wanted_titles(
    params: &ListWantedTitlesParams,
) -> Result<WantedTitles, PluginError>
```

`listWantedTitles`: the account holder's wishlist, a page at a time.

#### Errors

`unauthorized` for a missing or foreign credential, `invalid_cursor` for
a cursor this plugin did not make, and the error of a failed Audible
request.

## Type aliases

### Result

```rust
pub type Result<T> = Result<T, AudibleError>;
```

Result alias for Audible auth, sync, license, and download operations.

## Constants

### ID

```rust
pub const ID: &str = "audible";
```

Plugin id of this storefront (`audible`), stamped on accounts it returns.

### DEVICE_SERVICE_PERMISSION

```rust
pub const DEVICE_SERVICE_PERMISSION: &str = "device_service";
```

Key of the manifest's `[[account_permissions]]` entry for the device file
service.

### MAX_WVD_BYTES

```rust
pub const MAX_WVD_BYTES: usize = provider::MAX_WVD_BYTES;
```

Largest device file accepted, in bytes. Real ones are a few KiB, and the
file must fit in the account's credentials (64 KiB) in base64 beside the
sign-in.

### OWN_DEVICE_SETTING

```rust
pub const OWN_DEVICE_SETTING: &str = "widevine_device";
```

The secret setting that holds the operator's own device file in base64.
