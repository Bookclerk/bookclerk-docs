# Schemas

The request and response bodies of the [web API](README.md), in alphabetical order.

## AbridgementJson

Whether an expression is abridged.

Type: one of `unknown`, `unabridged`, `abridged`

## AccountMailJson

One message in the account-mail log. It never holds the link the
message carried.

- `mail_id` *string*, **required** — Message id.
- `kind` *[`AccountMailKind`](#accountmailkind)*, **required** — What it says.
- `user_id` *integer (int64)*, **required** — The user it is for.
- `user_name` *string or null* — The user's name, sign-in name or address, the first one set.
- `plugin_instance_id` *string*, **required** — The notifier instance that sends it.
- `state` *string*, **required** — What sending it came to, as in the delivery log: `pending`, `accepted`, `delivered`, `ambiguous`, `failed` or `dropped`.
- `attempts` *integer (int64)*, **required** — Send attempts made.
- `reason` *string or null* — Why the last attempt failed, or why it was dropped.
- `report` *[`DeliveryReportJson`](#deliveryreportjson) or null* — What the service said later, for a notifier with `delivery_reports`.
- `created_at` *string*, **required** — When it was queued (RFC 3339).
- `updated_at` *string*, **required** — When it last changed (RFC 3339).

## AccountMailKind

What an account-mail message says.

Type: one of `test`, `invite`, `verify_email`, `password_reset`, `password_changed`, `recovery_started`, `recovery_completed`, `recovery_alert`

## AccountMailPage

One page of the account-mail log.

- `messages` *array of [`AccountMailJson`](#accountmailjson)*, **required** — Newest first.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page.

## AccountMailQueued

The answer to a queued account mail.

- `mail_id` *string*, **required** — The message's id. The send runs as a job; its outcome is kept for 30 days.

## AccountMailSettingsBody

The body of `PUT /api/notifications/account-mail`.

- `plugin_instance_id` *string or null*, **required** — A notifier instance whose plugin sends account mail, or `null` to turn account mail off. The key is required.

## AccountMailStatus

Account mail's settings and whether it can be sent.

- `plugin_instance_id` *string or null* — The notifier instance that sends account mail; `null` when none is chosen.
- `ready` *boolean*, **required** — Whether invites and verification messages are sent.
- `not_ready` *[`NotReady`](#notready) or null* — Why not, when not ready.
- `tested_at` *string (date-time) or null* — When this instance's service last took a test message.

## AccountRef

One store account, by storefront plugin key and store account id.

- `plugin_key` *string*, **required** — Provenance-qualified plugin key of the storefront, as sent.
- `account_id` *string*, **required** — Store account id, as sent.

## AcquireRequestBody

Optional body for `POST /api/library/acquire`.

- `asin` *string or null* — Audible ASIN filter; first of uuid/asin/isbn/product_id wins.
- `uuid` *string or null* — Library title UUID filter.
- `isbn` *string or null* — ISBN filter for non-Audible stores.
- `product_id` *string or null* — Store product id filter.
- `account` *string or null* — Restrict acquire to this store account.
- `plugin_instance_id` *string or null* — When set, fetch through this deployed plugin instance.
- `titles` *array of string* — More title ids; each (with the single filter above) becomes its own job.
- `editions` *array of string* — Editions to acquire (`id` of an edition in a work's detail). Each becomes one job for a title that sells it in an account the caller may acquire for (in `account` when that is set); the edition's titles share its files.
- `force` *boolean* — Re-download titles already acquired.
- `pdf_only` *boolean* — Fetch only each title's companion PDF.

## AcquireStatus

Acquire / download state for a title.

Type: one of `not_acquired`, `queued`, `downloading`, `acquired`, `error`

## ActionResponse

Generic mutation result with success flag, message, and optional job id.

- `ok` *boolean*, **required** — True when the action was accepted or completed.
- `message` *string*, **required** — Operator-facing status text.
- `job_id` *string*, **required** — Queued job id, or empty when the action is synchronous.
- `error` *string or null* — Machine slug when admission failed (`conflict`, `queue_full`).

## ActiveVersionChanged

`PUT /api/config/plugins/{key}/active` body: the pointer after the move.

- `plugin_key` *string*, **required** — Canonical plugin key.
- `version` *string*, **required** — Version now active.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision of the pointer after the move.

## AddConnectionsBody

`POST /api/config/join/connections` body.

- `library_id` *string*, **required** — The library (parent library id) to add the connections to.
- `accounts` *array of [`AccountRef`](#accountref)*, **required** — The person's accounts to add; 1 to 64.

## AddedMonth

Books added in one month.

- `month` *string*, **required** — The year and month.
- `works` *integer*, **required** — How many books. At least 0.

## AddressFieldJson

One field a patron fills in for a personal destination.

- `key` *string*, **required** — Key in the address document.
- `label` *string*, **required** — Label shown on the form.
- `required` *boolean*, **required** — Whether a destination must carry it.
- `secret` *boolean*, **required** — Whether the value is a secret: shown masked, never logged.

## AdminControlOverrides

One Administrator's overrides: a value for some switches, and the
library's default for the rest (an absent or `null` field).

- `manage_members` *boolean or null* — Overrides [`AdminControls::manage_members`].
- `set_patron_limits` *boolean or null* — Overrides [`AdminControls::set_patron_limits`].
- `library_scan` *boolean or null* — Overrides [`AdminControls::library_scan`].
- `run_jobs` *boolean or null* — Overrides [`AdminControls::run_jobs`].
- `fix_catalog` *boolean or null* — Overrides [`AdminControls::fix_catalog`].
- `invite_branches` *boolean or null* — Overrides [`AdminControls::invite_branches`].
- `approve_requests` *boolean or null* — Overrides [`AdminControls::approve_requests`].

## AdminControls

A value for each switch: the library's default, or what applies to one
Administrator.

- `manage_members` *boolean* — May manage Members ([`AdminControl::ManageMembers`]).
- `set_patron_limits` *boolean* — May set patron limits ([`AdminControl::SetPatronLimits`]).
- `library_scan` *boolean* — May scan and acquire library-wide ([`AdminControl::LibraryScan`]).
- `run_jobs` *boolean* — May run the job queue ([`AdminControl::RunJobs`]).
- `fix_catalog` *boolean* — May fix the catalog ([`AdminControl::FixCatalog`]).
- `invite_branches` *boolean* — May invite branches ([`AdminControl::InviteBranches`]).
- `approve_requests` *boolean* — May approve interlibrary requests ([`AdminControl::ApproveRequests`]).

## AdminSwitchChoice

What a change does to one switch of one Administrator.

Type: one of `on`, `off`, `default`

## AfterIngest

What happens to a drop folder item once it has been ingested.

Type: one of `move`, `delete`, `leave`

## AlikeJson

A patron whose taste is close to the caller's.

- `user_id` *integer (int64)*, **required** — The patron (`user_id` in `patrons`).
- `alike` *integer (int32)*, **required** — How alike the two tastes are, from 0 to 100. At least 0.
- `genre` *string or null* — The genre both finished the most books of; absent when there is none with two books or more of each.

## ApiError

An error. `error` is a stable slug; bodies the error middleware writes also carry `message` and `status`, and some routes add fields of their own.

- `error` *string*, **required** — Stable machine slug.
- `message` *string* — Explanation for people.
- `status` *integer* — The HTTP status, repeated.

## ApproveBody

`POST /api/config/library-consents/approve` body.

- `library_id` *string*, **required** — Library id.
- `plugin_key` *string*, **required** — Canonical plugin key.
- `request_digest` *string*, **required** — The `request_digest` of the request the operator reviewed, as the listing shows it (refused when the recorded request is another one).
- `deny_domains` *array of string* — Domains to take out of the request. No duplicates.
- `deny_bindings` *array of string* — Bindings to take out of the request. No duplicates.
- `deny_own_user_agent_hosts` *array of string* — Requested hosts to refuse the plugin's own User-Agent on; requests to them carry Bookclerk's agent instead. No duplicates.
- `deny_scopes` *array of string or null* — Requested consent scopes to refuse. One the plugin cannot run without is not accepted here; leave the plugin unapproved instead. Left out, the scopes refused in this host's last approval of the plugin stay refused; an empty list approves every requested scope.
- `deny_network` *boolean* — Deny all network access.

## AssertionFinish

`POST /api/auth/passkeys/login/finish` and `elevate/finish` body: the
browser's assertion plus the challenge id from the matching `begin`.

The credential is read straight into WebAuthn's typed assertion, so the
handler never decodes caller JSON itself.

- `challenge_id` *string*, **required** — Server-issued challenge id (consumed once; 5-minute TTL).
- `credential` *any JSON*, **required** — W3C PublicKeyCredential as the browser serializes it: a registration attestation (`response.attestationObject`) or an authentication assertion (`response.authenticatorData`, `signature`, `userHandle`), binary fields base64url-encoded.

## AudioFile

An audio file of a book.

- `index` *integer (int64)*, **required** — The file's place in play order, from 1. At least 0.
- `ino` *string*, **required** — The file's `ino` ([`crate::ids::file_ino`]).
- `metadata` *[`FileMetadata`](#filemetadata)*, **required** — The file's name, size and times.
- `addedAt` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `trackNumFromMeta` *integer (int64) or null* — The track number the file's tags state: not read. At least 0.
- `discNumFromMeta` *integer (int64) or null* — The disc number the file's tags state: not read. At least 0.
- `trackNumFromFilename` *integer (int64) or null* — The track number in the file name: not read. At least 0.
- `discNumFromFilename` *integer (int64) or null* — The disc number in the file name: not read. At least 0.
- `manuallyVerified` *boolean*, **required** — Always false.
- `exclude` *boolean*, **required** — Always false.
- `error` *string or null* — Always null.
- `format` *string or null* — The container format, such as `mp4` or `mp3`.
- `duration` *number (double)*, **required** — The file's length in seconds.
- `bitRate` *integer (int64) or null* — Bits per second, if known. At least 0.
- `language` *string or null* — The file's language, if known.
- `codec` *string or null* — The codec, if known.
- `timeBase` *string or null* — The time base, if known.
- `channels` *integer (int64) or null* — Audio channels, if known. At least 0.
- `channelLayout` *string or null* — The channel layout, if known.
- `chapters` *array of [`Chapter`](#chapter)*, **required** — Chapters embedded in the file: none are read.
- `embeddedCoverArt` *string or null* — Always null.
- `metaTags` *[`MetaTags`](#metatags)*, **required** — Tags read from the file: none until the stored media probe reads them.
- `mimeType` *string*, **required** — The file's media type, such as `audio/mp4`.

## AudioTrack

A track with its place in the book.

- `index` *integer (int64)*, **required** — The track's place in play order, from 1. At least 0.
- `startOffset` *number (double)*, **required** — Where the track starts in the book, in seconds.
- `duration` *number (double)*, **required** — The track's length in seconds.
- `title` *string*, **required** — The track's title: its file name.
- `contentUrl` *string*, **required** — The path the track streams from, under the API's base address (`/api/items/{id}/file/{ino}`); apps add `?token=`.
- `mimeType` *string*, **required** — The track's media type.
- `codec` *string or null* — The codec, if known.
- `metadata` *[`FileMetadata`](#filemetadata) or null* — The file's name, size and times.

## AuthFormData

Text an app shows on its sign-in screen.

- `authLoginCustomMessage` *string or null* — A note under the sign-in form: where to get a player password.
- `authOpenIDButtonText` *string*, **required** — The label of the browser sign-in button.
- `authOpenIDAutoLaunch` *boolean*, **required** — Whether apps open the browser sign-in without a tap: never.

## AuthMeImpersonating

Target user shown while an operator session is impersonating.

- `user_id` *integer (int64)*, **required** — First-party `users.id` being impersonated.
- `display_name` *string or null* — Display name of the impersonated user when the row exists.
- `expires_in_secs` *integer (int64)*, **required** — Seconds until the operator session behind the impersonation ends, and the impersonation with it. The browser is then signed out. At least 0.

## AuthMeResponse

JSON body for `GET /api/auth/me`.

- `authenticated` *boolean*, **required** — Whether the request resolved to an operator, portal, or impersonated session.
- `role` *string or null* — `operator`, `owner`, `administrator`, or `member` (legacy clients may still send `portal`).
- `default_view` *string*, **required** — Configured post-auth landing view (`discover` / `library` / `accounts` / `wishlist`). Loaded from per-user DB preferences (not config.toml).
- `can_acquire` *boolean*, **required** — Whether this session may acquire / scan / manage jobs. True for operator and administrator.
- `elevated` *boolean*, **required** — True when this operator session was created via Owner elevate.
- `administers_nodes` *boolean*, **required** — Whether this session reaches the node administration routes and the library Status page: the operator, an Owner or Administrator, or a Member who owns at least one node (a branch they linked).
- `impersonating` *[`AuthMeImpersonating`](#authmeimpersonating) or null* — Present when the operator is impersonating a User.
- `portal` *[`PortalMeInfo`](#portalmeinfo) or null* — Linked portal identity when the caller is a portal (or impersonated) user.
- `user` *[`AuthMeUser`](#authmeuser) or null* — First-party user when the session is linked to a `users` row.
- `second_factor` *[`AuthSecondFactor`](#authsecondfactor) or null* — Password-login second-factor policy and this user's enrollment.
- `see_prices` *boolean*, **required** — Whether the caller's "See prices and store links" member control allows prices and store links. The library already drops them from its answers when it does not; the app uses this to show no store links of its own either. Always true for the operator.
- `acquires_books` *boolean*, **required** — Whether the library has a storage destination to acquire books to, on any node. False says no book can be acquired here by anybody, so the app offers it to nobody; `can_acquire` says whether this caller may.
- `plays_books` *boolean*, **required** — Whether this node has a storage destination, so it can hold books to play. False says nothing plays from here, in the app or in a player app.

## AuthMeUser

First-party user snapshot attached to `/me` when a `users` row is linked.

- `id` *integer (int64)*, **required** — First-party `users.id`.
- `role` *string*, **required** — Role string (`owner`, `administrator`, `member`).
- `display_name` *string or null* — Optional human-readable name from the user row.
- `email` *string or null* — Optional email; omitted from JSON when unset.
- `has_password` *boolean*, **required** — True when a local password hash is stored (invite users may be false).
- `email_verified` *boolean*, **required** — True when the email address was proven by a link mailed to it.
- `email_problem` *string or null* — What the mail service reported about the address, by the newest account mail to it: `bounced` (it takes no mail) or `complaint` (the mail was marked as spam); omitted from JSON when nothing was.
- `has_avatar` *boolean*, **required** — True when a JPEG avatar is stored under `files_dir/avatars/{id}.*`.
- `avatar_source` *string*, **required** — Selected picture source (`auto`, `monogram`, `gravatar`, `upload`, `sso:{id}`).
- `gravatar_hash` *string or null* — SHA-256 hex of the contact email for Gravatar, when an email is set.
- `sso_pictures` *array of [`AuthSsoPicture`](#authssopicture)* — IdP-supplied pictures the user can pick.

## Author

An author.

- `id` *string*, **required** — The contributor id.
- `asin` *string or null* — Always null.
- `name` *string*, **required** — The author's name.
- `lastFirst` *string*, **required** — The name family name first.
- `description` *string or null* — Always null.
- `imagePath` *string or null* — Always null: no author images.
- `libraryId` *string*, **required** — The library it is listed in.
- `addedAt` *integer (int64)*, **required** — When the library first saw the author, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When the record last changed, in epoch milliseconds.
- `numBooks` *integer (int64)*, **required** — Items by the author the patron can see. At least 0.
- `libraryItems` *array of [`LibraryItem`](#libraryitem) or null* — The author's items, when asked for.
- `series` *array of [`AuthorSeries`](#authorseries) or null* — The author's series with their items, when asked for.

## Authors

`GET /api/libraries/{id}/authors` without paging.

- `authors` *array of [`Author`](#author)*, **required** — The authors.

## AuthorSeries

A series of an author's, with the author's items in it.

- `id` *string*, **required** — The series id.
- `name` *string*, **required** — The series name.
- `items` *array of [`LibraryItem`](#libraryitem)*, **required** — The items, in series order.

## AuthSecondFactor

Host MFA policy plus whether this user has TOTP and/or passkeys.

- `required` *boolean*, **required** — `daemon.auth.require_second_factor`.
- `totp` *boolean*, **required** — Confirmed authenticator-app TOTP.
- `passkey_count` *integer (int64)*, **required** — Number of registered passkeys. At least 0.
- `enrolled` *boolean*, **required** — True when TOTP is enabled or at least one passkey exists.

## AuthSsoPicture

HTTPS picture from a linked identity provider.

- `identity_id` *integer (int64)*, **required** — `portal_identities.id`.
- `provider` *string*, **required** — Identity-broker id (`oidc:google`, …).
- `picture_url` *string*, **required** — HTTPS URL to display.
- `picture_path` *string or null* — Same-origin 128 px copy of `picture_url` for the web app to show, when this node can sign it.
- `last_used_at` *string or null* — RFC 3339 last portal-session activity for this identity, when any.

## AvailableThemeJson

One theme the library can choose.

- `key` *string*, **required** — Key to choose it by.
- `name` *string*, **required** — Its name.
- `description` *string or null* — What the package says about itself.
- `version` *string*, **required** — Version of the package.
- `in_use` *boolean*, **required** — True when the library uses exactly this theme. False for the chosen theme's package once it has another version to apply.
- `problem` *string or null* — Why it can't be used; `null` when it can.
- `document` *object or null* — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256. `null` when the theme can't be used.
- `logo` *string or null* — Its logo for light surfaces as a `data:` address; `null` without one.

## AvatarChanged

JSON body after the caller's avatar was stored or removed.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `has_avatar` *boolean*, **required** — Whether an uploaded picture is stored now.
- `avatar_source` *string or null* — Present only after an upload, always `upload`; absent after a removal (the stored source is then unchanged unless it was `upload`).

## AwardJson

An award for the last 30 days.

- `kind` *[`AwardKind`](#awardkind)*, **required** — What for.
- `user_id` *integer (int64)*, **required** — Who has it.
- `listened_ms` *integer (int64) or null* — Time heard, in milliseconds, for `night_owl` and `longest_sitting`. At least 0.
- `count` *integer (int32) or null* — How many genres for `explorer`, or days for `on_a_roll`. At least 0.

## AwardKind

What an award is for.

Type: one of `night_owl`, `longest_sitting`, `explorer`, `on_a_roll`

## AxisChoiceBody

Body of `PATCH /api/discover/taste/axes/{axis_id}`: each field left
out stays as it is.

- `name` *string or null* — The caller's name for the axis, at most 60 characters; `null` gives back the profile's name.
- `importance` *[`TasteImportance`](#tasteimportance) or null* — How much the axis should count.

## AxisProvenance

Whose works make an axis.

Type: one of `own`, `library`, `mixed`

## BadBookAction

How to handle acquire failures (`BadBook` setting).

Type: one of `ask`, `abort`, `retry`, `ignore`

## BatchGetBody

`POST /player/api/items/batch/get`.

- `libraryItemIds` *array of string*, **required** — The items, at most 100.

## BinaryBody

A request body of raw bytes (a file upload), documented as
`type: string, format: binary` so generated clients send the bytes
rather than a JSON array.

Type: binary

## BiographyBody

`PUT /api/contributors/{id}/biography` body: the biography an
Administrator writes.

- `text` *string*, **required** — The biography as plain text; paragraphs are separated by a blank line. At most 32,768 bytes once trimmed.

## BoardRow

One patron's place on the leaderboard.

- `user_id` *integer (int64)*, **required** — The patron (`user_id` in `patrons`).
- `listened_ms` *integer (int64)*, **required** — Time heard in the period, in milliseconds. At least 0.
- `finished` *integer*, **required** — Books finished in it. At least 0.
- `longest_run` *integer (int32)*, **required** — The most days in a row with listening in it, by the patron's own days. At least 0.
- `new_authors` *integer*, **required** — Authors they first heard in it. At least 0.

## Bookmark

A bookmark.

- `libraryItemId` *string*, **required** — The item it is in.
- `title` *string*, **required** — Its title.
- `time` *number (double)*, **required** — Where it is, in seconds.
- `createdAt` *integer (int64)*, **required** — When it was made, in epoch milliseconds.

## BookmarkBody

`POST` and `PATCH /player/api/me/item/{id}/bookmark`.

- `time` *number (double)*, **required** — The place, in seconds; on `PATCH`, which bookmark to rename.
- `title` *string or null* — The bookmark's title.

## BookmarkEditBody

`PUT /api/playback/bookmarks/{id}` body: what to change. A field left
out keeps its stored value.

- `position_ms` *integer (int64) or null* — The new place, in milliseconds. At least 0.
- `title` *string or null* — The new note; an empty string clears it.
- `language` *string or null* — The language `position_ms` is measured in, and the answer's place is to be told in; left out, as for a new bookmark. It alone changes nothing.

## BookmarkJson

A place the caller marked in an edition.

- `id` *string*, **required** — Bookmark id.
- `edition_id` *string*, **required** — The edition it is in.
- `position_ms` *integer (int64)*, **required** — The marked place, in milliseconds from the edition's start, on the timeline of `language`: one made in another language is at the same point of the same chapter. At least 0.
- `language` *string or null* — The language `position_ms` is measured in (`en`); null when the edition's copy has no choice of languages.
- `title` *string*, **required** — The caller's note; may be empty.
- `created_at` *string*, **required** — When it was made (RFC 3339).

## BookmarksJson

`GET /api/library/editions/{id}/bookmarks` answer.

- `bookmarks` *array of [`BookmarkJson`](#bookmarkjson)*, **required** — The caller's bookmarks in the edition, in timeline order, less those with no counterpart in the language listed.

## BookMedia

A book's media: metadata, tracks and chapters.

- `id` *string*, **required** — The media id: the edition id.
- `libraryItemId` *string or null* — The item id, when fetched expanded.
- `metadata` *[`BookMetadata`](#bookmetadata)*, **required** — The book's metadata.
- `coverPath` *string or null* — A cover path apps only test for presence; covers are fetched from `/api/items/{id}/cover`.
- `tags` *array of string*, **required** — Tags: none.
- `numTracks` *integer (int64)*, **required** — Tracks in play order. At least 0.
- `numAudioFiles` *integer (int64)*, **required** — Audio files. At least 0.
- `numChapters` *integer (int64)*, **required** — Chapters. At least 0.
- `duration` *number (double)*, **required** — The book's length in seconds.
- `size` *integer (int64)*, **required** — Bytes in its audio files. At least 0.
- `audioFiles` *array of [`AudioFile`](#audiofile) or null* — The audio files, when fetched expanded.
- `chapters` *array of [`Chapter`](#chapter) or null* — The chapters, when fetched expanded.
- `tracks` *array of [`AudioTrack`](#audiotrack) or null* — The tracks with their place in the book, when fetched expanded.

## BookMetadata

A book's metadata.

- `title` *string*, **required** — The title.
- `titleIgnorePrefix` *string*, **required** — The title for sorting.
- `subtitle` *string or null* — The subtitle, if any.
- `authors` *array of [`NamedRef`](#namedref)*, **required** — The authors.
- `authorName` *string*, **required** — The authors' names joined with `, `.
- `authorNameLF` *string*, **required** — The authors' names, family name first, joined with `, `.
- `narrators` *array of string*, **required** — The narrators' names.
- `narratorName` *string*, **required** — The narrators' names joined with `, `.
- `series` *array of [`SeriesRef`](#seriesref)*, **required** — The series the book is in.
- `seriesName` *string*, **required** — The series names with the book's place (`Name #2`), joined.
- `genres` *array of string*, **required** — Genres.
- `publishedYear` *string or null* — The year of publication, as a string (`"2019"`).
- `publishedDate` *string or null* — The date of publication, if known.
- `publisher` *string or null* — The publisher.
- `description` *string or null* — The description, as the library stores it.
- `descriptionPlain` *string or null* — The description with markup removed.
- `isbn` *string or null* — The ISBN, if known.
- `asin` *string or null* — The ASIN, if known.
- `language` *string or null* — The language.
- `explicit` *boolean*, **required** — Always false.
- `abridged` *boolean*, **required** — Whether the edition is abridged.

## BootstrapRequest

Operator-only body for creating the first Owner when none exist.

- `display_name` *string or null* — Optional display name; falls back to login or email.
- `login_name` *string or null* — Optional local login name.
- `email` *string or null* — Optional email.
- `password` *string or null* — Optional password (at least 8 characters), used exactly as sent; hashed before persist and never stored in plaintext.

## BranchAuthorizeParams

The authorization request a consent is for (the query `/oidc/authorize`
forwarded to `/join/approve`).

- `client_id` *string*, **required** — Must be [`BRANCH_CLIENT_ID`].
- `redirect_uri` *string*, **required** — Where the code goes: loopback or https.
- `response_type` *string*, **required** — Must be `code`.
- `scope` *string or null* — Must be [`BRANCH_SCOPE`].
- `state` *string or null* — Echoed on the redirect.
- `code_challenge` *string*, **required** — PKCE S256 challenge.
- `code_challenge_method` *string or null* — Must be `S256`.
- `branch_name` *string or null* — The name the branch asks to join as.
- `shared_branch_offer` *string or null* — `1` when the joining install offers to join as a shared branch ([`crate::SHARED_BRANCH_OFFER_PARAM`]).

## BranchAvailability

One branch a title is available through.

- `work_id` *string*, **required** — This library's work the branch supplies: the `work_id` to send `POST /api/branch-requests` to ask the branch for it.
- `node_id` *string*, **required** — The branch node id.
- `owner_name` *string or null* — The branch owner's display name, for "available through Riley's branch"; absent when the owner has none.
- `store` *string*, **required** — The store the branch has the book from.
- `product_id` *string*, **required** — The store's product id of the branch's copy.

## BranchConfirmed

JSON body after a branch was confirmed.

- `node_id` *string*, **required** — The branch, which may now run every patron's work.

## BranchConsentBody

`POST /api/auth/branch-consent` body.

Includes every field of [`BranchAuthorizeParams`](#branchauthorizeparams).

- `approve` *boolean*, **required** — True to let the branch join; false to deny.
- `connection` *string or null* — `branch` (default) or `shared_branch`.
- `step_up` *[`StepUp`](#stepup) or null* — The fresh confirmation that a shared branch, and any branch of an Owner or Administrator, needs.
- `bring_connections` *boolean* — True to send the user's store connections that may travel to the branch when it joins. Ignored for a shared branch. Defaults to false.

## BranchConsentPage

JSON body for `GET /api/auth/branch-consent`: what the consent page shows.

- `library_name` *string*, **required** — This library's name.
- `branch_name` *string*, **required** — The name the branch asks to join as.
- `redirect_origin` *string*, **required** — Origin of the branch's redirect URI, for the page to name.
- `redirect_loopback` *boolean*, **required** — True when that origin is the person's own computer (a loopback address). Any other origin receives the approval over the network, so the page asks the person to check it.
- `enrollment` *boolean*, **required** — Whether this library lets new branches join right now.
- `user` *[`ConsentingUser`](#consentinguser)*, **required** — The signed-in user the branch would belong to.
- `branch_step_up` *array of [`StepUpMethod`](#stepupmethod) or null* — What approving it as a branch must be confirmed with. `null` when the branch may run only the user's own work, which needs no confirmation. An Owner's or Administrator's branch is trusted with every patron's work, so it lists the second factors the user can confirm with. Empty when they have none and must set one up first.
- `connection` *[`ConnectionChoice`](#connectionchoice)*, **required** — The connection types the page may offer.
- `connections` *array of [`ConsentConnection`](#consentconnection)*, **required** — The user's store connections here, and whether each would travel to the branch if the user chooses to bring them.

## BranchEnrollment

The branch-enrollment switch.

- `enabled` *boolean*, **required** — Whether branch nodes may enroll into this library.
- `revision` *integer (int64) or null* — Stored revision; `null` while the default (enabled) applies.

## BranchesResponse

JSON body for `GET /api/config/branches`.

- `library_name` *string*, **required** — This library's name.
- `origin` *string*, **required** — The canonical origin branches connect to.
- `transport` *string*, **required** — The node API transport mode (`acme`, `proxy`, `self_signed`, `loopback`).
- `enrollment` *boolean*, **required** — Whether new branches may join.
- `spki_fingerprint` *string or null* — In `self_signed` mode, the fingerprint a joining operator confirms.
- `library_key` *string*, **required** — The library's own identity key, which its branches pin. A person who joins with a sign-in can compare it with the one shown there.
- `branches` *array of [`BranchView`](#branchview)*, **required** — Every branch, newest first.

## BranchJoined

JSON body once this install joined a library as a branch.

- `library` *[`LibraryLinkView`](#librarylinkview)*, **required** — The new link.
- `library_name` *string or null* — The library's name, when the join came from a sign-in (not an invite link).
- `running` *boolean*, **required** — Whether the link's client is running now.
- `connections` *[`BroughtConnectionsView`](#broughtconnectionsview) or null* — What became of the store connections the library's user chose to bring to this branch; left out when none came.
- `replaced_card` *[`ReplacedCard`](#replacedcard) or null* — Set when this install held a library card for the library: the branch replaced it. Whether the card is gone here and whether the library ended its session are in [`ReplacedCard`]. Left out when there was none.

## BranchJoinSetting

JSON body after `PUT /api/config/branches`.

- `enrollment` *boolean*, **required** — "Let new branches join", as stored.

## BranchMembersBooks

JSON body after `PUT /api/config/branches/members-books`.

- `node_id` *string*, **required** — The branch.
- `acquire_members_books` *boolean*, **required** — "Acquire all of this branch's members' books", as stored.

## BranchOnlyChoice

The consent page's connection block when only a branch is offered.

- `choice` *boolean*, **required** — Always `false`.
- `default` *string*, **required** — Always `branch`.

## BranchRelationship

How a node relates to the library, as people are told: a shared branch
serves the library from its database, and a branch with its own
database is a remote branch when it reports a public address (it is a
core branch other installs can reach) and a local branch when it does
not.

Type: one of `shared_branch`, `remote_branch`, `local_branch`

## BranchRequestBody

`POST /api/branch-requests` body: the work to ask a branch for, and
optionally which branch.

- `work_id` *string*, **required** — This library's work id, as Discover and search name it.
- `node_id` *string or null* — The branch to ask, from the work's `available_through`; absent or `null` asks the first branch that lists the work.

## BranchRequestQueued

`POST /api/branch-requests` answer.

- `job_id` *string*, **required** — The request's job (kind `branch_request`), as `/api/jobs` lists it.
- `node_id` *string*, **required** — The branch the request went to.
- `already_queued` *boolean*, **required** — `true` when a request for this work to this branch was already waiting or being taken; `job_id` is that request.

## BranchTitleCounts

Counts of one branch's shared titles.

- `shared` *integer (int64)*, **required** — Titles it shares now. At least 0.
- `delivered` *integer (int64)*, **required** — Of those, titles whose files arrived. At least 0.
- `detached` *integer (int64)*, **required** — Editions whose files it delivered that nothing in this library holds any more (it stopped sharing, left, or withdrew them, and no store account or other branch here holds them). At least 0.

## BranchTitlesRemoved

JSON body after detached branch titles were removed.

- `removed` *integer (int64)*, **required** — How many title entries were removed. At least 0.

## BranchView

One branch (branch node) of this library.

- `node_id` *string*, **required** — The branch's node id.
- `created_at` *string*, **required** — RFC 3339 time the node was created.
- `owner_user_id` *integer (int64) or null* — The user who owns the branch.
- `owner_name` *string or null* — That user's display or login name.
- `joined` *boolean*, **required** — Whether its credential is still valid (it has not left or been revoked).
- `live` *boolean*, **required** — Whether it is online: it reported within the last few heartbeats.
- `last_heard_at` *string or null* — RFC 3339 time it was last heard from; `null` when it never was.
- `share_books` *boolean or null* — "Share this branch's books" as it last reported it; `null` until its first catalog sync.
- `include_branches` *boolean or null* — "Include books from my own branches" as it last reported it; `null` until its first catalog sync.
- `acquire_members_books` *boolean*, **required** — This library's "Acquire all of this branch's members' books": the branch also sends the books its members acquired that it lists here, not only its owner's.
- `titles` *[`BranchTitleCounts`](#branchtitlecounts)*, **required** — Counts of the titles it shared.

## BrandInfo

CSS colors and logo href for a storefront or integration brand.

- `bg` *string*, **required** — Background color (`#RRGGBB`).
- `fg` *string*, **required** — Foreground / text color (`#RRGGBB`).
- `accent` *string*, **required** — Accent color (`#RRGGBB`).
- `logo` *string*, **required** — Same-origin logo image (a 128 px copy of the brand's icon), or empty when there is none.

## BroughtConnectionsView

The store connections a library sent with its person, as this install
kept them.

- `offered` *integer*, **required** — How many came with the join. At least 0.
- `added` *integer*, **required** — How many are now connected here for the person. At least 0.
- `already_here` *integer*, **required** — How many the person had already connected here (left as they are). At least 0.
- `taken` *integer*, **required** — How many are connected to someone else here (left as they are). At least 0.
- `failed` *integer*, **required** — How many could not be kept: no secret came with them, or their write failed. At least 0.
- `not_kept` *string or null* — Why none were kept, when none were: `not_allowed` (this install's operator does not let the person connect store accounts), `no_owner` (no single Owner here to keep them for) or `failed`.

## BucketDestinationOption

A storage destination deployed on this node that a bucket binding can
be mapped to.

- `id` *string*, **required** — Plugin instance id of the destination.
- `label` *string*, **required** — The instance's display name, or its plugin when it has none.

## BucketTargetView

Where one `[[buckets]]` binding points: a storage destination and a
prefix inside it.

- `destination` *string*, **required** — Plugin instance id of the storage destination.
- `prefix` *string*, **required** — Prefix inside the destination; the plugin sees only the objects under it. Never empty; stored with a trailing `/`. At least 1 characters; at most 512 characters.

## CallbackBody

`POST /api/config/join/callback` body.

- `code` *string* — The code from the library.
- `state` *string* — The `state` it came back with.
- `error` *string or null* — The library's `error` (`access_denied`), when it sent one.
- `connection` *string or null* — The connection type the library's user chose (`shared_branch`; a branch when left out). The code is bound to it, so a changed value only fails the redeem.

## CallbackParams

Query or form_post fields from the IdP callback.

- `code` *string or null* — Authorization code to exchange; required unless `error` is set.
- `state` *string or null* — CSRF `state` that must match the `bookclerk_oidc_tx` cookie.
- `error` *string or null* — IdP-reported deny/error; redirects the browser to `/?sso_error=denied`.
- `user` *string or null* — Apple first-login name/email JSON (form_post only).

## CapacityBody

`POST /api/config/join/capacity` body: one library and the job cap to
set for it.

- `library_id` *string*, **required** — The library (parent library id).
- `max_jobs` *integer (int32) or null*, **required** — The most jobs to run for the library at once (0 runs none); `null` gives it an equal share of the machine. Required: a body without it is refused rather than read as `null`. At least 0; at most 16.

## CatalogListing

Whether the caller's books are listed to the libraries this install is
a branch of (`GET` / `PUT /api/auth/profile/catalog-listing`).

- `listed` *boolean*, **required** — `true` (the default): the libraries this install joined can see, when they ask, that it can supply the caller's books. `false` keeps them out of those answers; the owner's books are always listed.

## CatalogListingView

The caller's listing choice and how many libraries it applies to.

- `listed` *boolean*, **required** — The caller's choice; see [`CatalogListing::listed`].
- `libraries` *integer (int32)*, **required** — Libraries this install is currently a branch of (active links). With none, the choice has no effect yet, and the app hides it. At least 0.
- `always_listed` *boolean*, **required** — `true` for an active Owner: an Owner's books are always listed, so `listed` has no effect and the app shows that instead of the toggle.

## CatalogSearchHit

One autocomplete / results-page hit (possibly spanning multiple storefronts).

- `work_key` *string*, **required** — Stable map key for this work (`isbn:…`, `asin:…`, or soft title+author).
- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `series` *string or null* — Series name when the title belongs to a named series.
- `series_index` *string or null* — Position within the series (e.g. `1`, `1.5`) when known.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url` *string or null* — HTTPS URL for cover art when the catalog exposes one.
- `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the book goes with the caller's taste, 0 to 100, as its shelves rank it; absent when that is not known. Set when the result is served, never stored.
- `store_editions` *array of [`StoreEdition`](#storeedition)*, **required** — Per-storefront edition ids that collapsed into this work card.
- `sources` *array of string*, **required** — Storefronts that matched (deduped source ids).
- `subtitle` *string or null* — Optional subtitle when the catalog distinguishes it from the title.
- `description` *string or null* — Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher` *string or null* — Publisher imprint as reported by the catalog.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `published_at` *string or null* — Publication date string from the catalog (ISO or storefront format).
- `genres` *string or null* — Genre labels from the catalog (comma-separated when multiple).
- `language` *string or null* — BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_abridged` *boolean or null* — When `Some(true)`, the edition is marked abridged by the storefront.
- `is_explicit` *boolean or null* — When `Some(true)`, a storefront marks the edition explicit (adult) content; `None` when none said.
- `rating_overall` *number (double) or null* — Aggregate listener rating on the storefront's scale when known.
- `rating_count` *integer (int64) or null* — Number of ratings backing [`Self::rating_overall`] when known.
- `price_cents` *integer (int64) or null* — Catalog list/deal price in cents when the storefront provided it.
- `purchase_hints` *array of [`PurchaseHint`](#purchasehint)* — Buy / open-in-store links with optional member vs list pricing.
- `available_through` *array of [`BranchAvailability`](#branchavailability)* — Branches of this library that currently list this title, matched through a store listing the library already holds. Filled by the daemon after the search.
- `in_library` *[`LibraryCopy`](#librarycopy) or null* — Whether the library already holds this edition or another edition of the book; absent when it holds neither. Filled by the daemon after the search.
- `library_work_id` *string or null* — The library work this hit is a copy of, when the library holds that work (whichever edition), so the hit's dialog can open the library's own record. Filled by the daemon after the search.
- `library_languages` *array of string* — The languages the library holds that work in (normalized codes): each held edition's own language and every language its stored audio reads in, so a book held only as a second-language stream of another file shows here. Empty when the work is not held or no language is known. Filled by the daemon after the search.

## CatalogSearchPage

Paged catalog-search response.

- `items` *array of [`CatalogSearchHit`](#catalogsearchhit)*, **required** — Ordered collection of child entries for this response.
- `page_size` *integer*, **required** — Maximum number of items returned in this page. At least 0.
- `has_more` *boolean*, **required** — When true, another page is available via [`Self::next_cursor`].
- `next_cursor` *string or null* — Opaque cursor for the next page; omit or `None` when exhausted.
- `sort` *string*, **required** — Sort field applied to the merged result set.
- `sort_dir` *string* — Ascending or descending order for [`Self::sort`].
- `unanswered` *array of string* — The ids of the stores that were asked for this page and did not answer (out of time, or failing), so their titles may be missing. The pages after it do not ask them again; a new search does. Omitted when every store answered.

## ChannelList

The library's channels.

- `channels` *array of [`DestinationJson`](#destinationjson)*, **required** — Oldest first.

## Chapter

A chapter of a book.

- `id` *integer (int64)*, **required** — The chapter's place, from 0. At least 0.
- `start` *number (double)*, **required** — Where it starts, in seconds.
- `end` *number (double)*, **required** — Where it ends, in seconds.
- `title` *string*, **required** — Its title.

## ChapterAlignJson

A queued chapter alignment.

- `job_id` *string*, **required** — The `chapter_align` job that does the work; it answers through the jobs API. An alignment already queued for the edition is returned rather than a second one.

## ChapterClaimJson

One source's chapter claim for an edition.

- `source_kind` *[`ChapterSourceKind`](#chaptersourcekind)*, **required** — The kind of source.
- `source_id` *string*, **required** — Which source of that kind (a PluginKey; empty for an edit or for Bookclerk's own processing).
- `quality` *string*, **required** — Where a machine source ranks within its kind: `strong_accurate`, `strong_estimated` or `weak` for a provider, `chapters`, `tracks` or `unknown` for a store listing; empty otherwise.
- `digest` *string*, **required** — SHA-256 of the claimed list, 64 lower-case hex characters.
- `chapters` *array of [`EditionChapter`](#editionchapter) or null* — The claimed chapters; absent while the list's write is unfinished.
- `runtime_ms` *integer (int64) or null* — Length of the timeline the list was measured on, in milliseconds. At least 0.
- `input_digest` *string or null* — For a processed claim, the digest of the provider list it was aligned from.
- `plays` *boolean*, **required** — Whether the edition plays this claim now.
- `pinned_at` *string or null* — When an Administrator pinned it (RFC 3339); absent when unpinned.
- `created_by_user_id` *integer (int64) or null* — The person whose edit it is; absent for a machine source or the operator.
- `updated_at` *string*, **required** — When it last changed (RFC 3339).

## ChapterClaimsJson

The chapter claims for an edition in its own language; claims for
another language of a multi-language copy are left out.

- `claims` *array of [`ChapterClaimJson`](#chapterclaimjson)*, **required** — The claims, most recently changed first.

## ChapterEditBody

`PUT /api/library/editions/{id}/chapters` body: the edition's chapters
as an Administrator sets them, in pre-order. An empty list clears them.

- `chapters` *array of [`ChapterEditEntry`](#chaptereditentry)*, **required** — The chapters, at most 2,000. At most 2000 items.

## ChapterEditEntry

One chapter of an edit, as JSON carries it: an object, never an array.

- `title` *string*, **required** — Chapter title: 1 to 512 bytes, no control characters, no leading or trailing white space.
- `start_ms` *integer (int64)*, **required** — Start, in milliseconds from the start of the edition's timeline; no earlier than the chapter before it. At least 0.
- `depth` *integer (int32)* — Nesting depth, 0 for a top-level chapter; at most one more than the chapter before it, and at most 7. Left out reads as 0. At least 0.

## ChapterJsonMode

Whether / which chapter JSON sidecars to write beside acquired audio.

Default is [`Self::Off`]. Replaces the old `save_chapter_json` bool +
`chapter_layout` pair for *sidecar output* (Audible API fetch layout is
chosen separately when chapters are needed for embedding).

Type: one of `off`, `flat`, `tree`, `both`

## ChapterPinBody

`PUT /api/library/editions/{id}/chapters/pin` body: the claim to pin.

- `source_kind` *[`ChapterSourceKind`](#chaptersourcekind)*, **required** — The claim's source kind, as the claims list names it.
- `source_id` *string or null* — The claim's source id (a PluginKey; empty for an edit or for Bookclerk's own processing). Left out reads as empty.

## ChapterSourceKind

The kind of source a chapter claim came from (`source_kind`).

Type: one of `person`, `outside_edit`, `processed`, `provider`, `listing`, `file`, `part_names`

## ChapterSpan

One chapter as a player seeks between them: where it starts and ends
on the edition's timeline ([`ChapterList::spans`]).

- `title` *string*, **required** — Chapter title.
- `start_ms` *integer (int64)*, **required** — Start, in milliseconds from the start of the edition's timeline. At least 0.
- `end_ms` *integer (int64)*, **required** — End, in milliseconds: the next chapter's start, or the end of the timeline for the last chapter; never before `start_ms`. At least 0.
- `depth` *integer (int32)*, **required** — Nesting depth; 0 for a top-level chapter. A chapter at depth n + 1 is nested under the nearest earlier chapter at depth n. At least 0.

## CheckOutcomeJson

How a deliverability check or piece of advice came out.

Type: one of `passed`, `warning`, `failed`, `skipped`

## ChoiceBody

Body of `PUT /api/me/notifications/choices/{type}`.

- `enabled` *boolean*, **required** — `false` keeps the type in the inbox only.
- `destination_ids` *array of string* — The caller's own destinations it goes to; at most 32. Left out or empty, the type goes to no destination outside the inbox, even with `enabled: true`; delete the choice to return to the defaults. At most 32 items.

## ChooseThemeBody

`PUT /api/config/themes` body.

- `theme` *[`ThemeChoice`](#themechoice) or null* — The theme to use; `null` for the classic look.

## ClerkAuthorizeParams

The authorization request a clerk consent is for (the query
`/oidc/authorize` forwards to the library's `/clerk/approve` page).

- `client_id` *string*, **required** — Must be [`CLERK_CLIENT_ID`].
- `redirect_uri` *string*, **required** — Where the code goes: loopback or https.
- `response_type` *string*, **required** — Must be `code`.
- `scope` *string or null* — `library:member` ([`CLERK_SCOPE`], a library card) or `person:sync` ([`PERSON_SYNC_SCOPE`], a patron link).
- `state` *string or null* — Echoed on the redirect.
- `code_challenge` *string*, **required** — PKCE S256 challenge.
- `code_challenge_method` *string or null* — Must be `S256`.
- `clerk_name` *string or null* — The name the clerk gives itself, shown on the consent page and in the user's session list.

## ClerkCallbackBody

`POST /api/config/clerk/callback` body.

- `code` *string* — The code from the library.
- `state` *string* — The `state` it came back with.
- `error` *string or null* — The library's `error` (`access_denied`), when it sent one.

## ClerkCards

JSON body for `GET /api/config/clerk`.

- `cards` *array of [`ClerkLinkView`](#clerklinkview)*, **required** — The libraries this install holds (or held) a card for, oldest sign-in first.
- `default_clerk_name` *string*, **required** — The name this install signs in as unless another is given.

## ClerkConsentBody

`POST /api/auth/clerk-consent` body.

Includes every field of [`ClerkAuthorizeParams`](#clerkauthorizeparams).

- `approve` *boolean*, **required** — True to let the clerk sign in; false to deny.

## ClerkConsentPage

JSON body for `GET /api/auth/clerk-consent`: what the consent page shows.

- `library_name` *string*, **required** — This library's name.
- `clerk_name` *string*, **required** — The name the clerk gives itself.
- `redirect_origin` *string*, **required** — Origin of the clerk's redirect URI, for the page to name.
- `user` *[`ConsentingUser`](#consentinguser)*, **required** — The signed-in user the clerk would sign in as.
- `scope` *[`ClerkScope`](#clerkscope)*, **required** — What the clerk asks for: a library card (`member`), or a patron link that only keeps the user's own state in step (`person_sync`).

## ClerkInspectBody

`POST /api/config/clerk/inspect` body.

- `address` *string*, **required** — The library's address (`https://books.example.com`, `books.lan:8443`).

## ClerkLinkView

A library this install holds (or held) a library card for, without the
card.

- `library_id` *string*, **required** — The library id.
- `origin` *string*, **required** — The library's canonical origin.
- `library_name` *string*, **required** — The library's name at sign-in.
- `pinned` *boolean*, **required** — Whether the card's connection pins the library's self-signed certificate.
- `display_name` *string or null* — The person's display name on the library, when it has one.
- `clerk_name` *string*, **required** — The name this install signed in as.
- `state` *string*, **required** — `active`, or `signed_out` once the library ended the card.
- `signed_in_at` *string*, **required** — RFC 3339 sign-in time.

## ClerkRequestBody

`POST /api/config/clerk/request` body.

- `library_id` *string*, **required** — The library to ask: one this install holds an active card for.
- `work_id` *string*, **required** — The library's own work id: 1 to 64 ASCII letters, digits and `-`.
- `from` *[`ClerkRequestFrom`](#clerkrequestfrom)*, **required** — Where the copy comes from: the edition's `request.from` in the window books.
- `node_id` *string or null* — The library's branch to ask, from the work's `available_through` there; absent asks the first branch that lists it. Only with `from` `branch`.

## ClerkRequestFrom

Where a clerk's request asks the library to get a copy from.

Type: one of `branch`, `library`

## ClerkRequestSent

JSON body for `POST /api/config/clerk/request`.

- `library_id` *string*, **required** — The library that took the request.

## ClerkScope

What a [`CLERK_CLIENT_ID`] sign-in asks for.

Type: one of `member`, `person_sync`

## ClerkSignedIn

JSON body for `POST /api/config/clerk/callback`.

- `card` *[`ClerkLinkView`](#clerklinkview)*, **required** — The library this install now holds a card for.
- `left_branch` *[`LeftBranch`](#leftbranch) or null* — Set when the card replaced this install's branch link to the library (a sign-in started `from_branch`): the branch was left.

## ClerkSignedOut

JSON body for `POST /api/config/clerk/sign-out`.

- `library_id` *string*, **required** — The library id.
- `library_signed_out` *boolean*, **required** — Whether the library ended the card's session too. False when it could not be reached (or the card had already ended): the session then stays in the person's session list there until it idles out or they revoke it.

## ClerkSignInPage

Answer of `POST` [`CLERK_STORE_SIGN_IN_PATH`].

- `path` *string*, **required** — The one-use path to open on the library's origin ([`is_sign_in_page_path`]).

## ClerkSignOutBody

`POST /api/config/clerk/sign-out` body.

- `library_id` *string*, **required** — The library id.

## ClerkStartBody

`POST /api/config/clerk/start` body.

- `address` *string* — The library's address. Left out with `from_branch`.
- `from_branch` *string or null* — The library id of a library this install is an active branch of: the card replaces the branch. The library's address and pinned certificate come from the branch link, so `address` and `fingerprint` are left out; once the library hands over the card, the callback leaves the branch (as Leave library does) and records the card. Only the operator may, as only the operator leaves a library.
- `fingerprint` *string or null* — The fingerprint the person confirmed (self-signed libraries).
- `clerk_name` *string or null* — The name to sign in as (default: this machine's name).

## ClerkStarted

JSON body for `POST /api/config/clerk/start`.

- `authorize_url` *string*, **required** — The library's sign-in URL to open in the browser.
- `library` *[`InspectedLibraryView`](#inspectedlibraryview)*, **required** — What the library said about itself.
- `clerk_name` *string*, **required** — The name this install signs in as.
- `expires_in_secs` *integer (int64)*, **required** — Seconds the pending sign-in stays valid. At least 0.

## ClerkStore

One store the library can connect accounts of.

- `id` *string*, **required** — The store's id ([`is_store_id`]).
- `name` *string*, **required** — The store's name.
- `auth` *[`ClerkStoreAuth`](#clerkstoreauth)*, **required** — How a person signs in to it.
- `signing_in` *boolean*, **required** — Whether the card's person has a browser sign-in to it open now.

## ClerkStoreAccount

One store account of the card's person.

- `store` *string*, **required** — The store's id.
- `account_id` *string*, **required** — The account's id at the store.
- `label` *string or null* — The account's label, when it has one.
- `active` *boolean*, **required** — Whether the library can use the account now; false once its sign-in ended, until the person signs in again.

## ClerkStoreAuth

How a person signs in to a store.

Type: one of `browser`, `password`

## ClerkStorePassword

Body of `POST` [`CLERK_STORE_PASSWORD_PATH`]. Its `Debug` prints neither
the email nor the password, and the password is zeroized when dropped.

- `store` *string*, **required** — The store to sign in to.
- `email` *string*, **required** — The account's email or user name at the store.
- `password` *string*, **required** — The account's password at the store; never logged.

## ClerkStorePasswordBody

`POST /api/config/clerk/stores/password` body. Its `Debug` prints
neither the email nor the password.

- `library_id` *string*, **required** — The library that connects the account: one this install holds an active card for.
- `store` *string*, **required** — The store to sign in to.
- `email` *string*, **required** — The account's email or user name at the store.
- `password` *string*, **required** — The account's password at the store; sent to the library over its verified connection, never stored or logged here.

## ClerkStores

The stores a clerk may connect accounts of, and the accounts its card's
person has there.

- `may_connect` *boolean*, **required** — Whether the library's administrator lets the person connect accounts.
- `stores` *array of [`ClerkStore`](#clerkstore)*, **required** — The stores, at most [`MAX_CLERK_STORES`].
- `accounts` *array of [`ClerkStoreAccount`](#clerkstoreaccount)*, **required** — The person's accounts, at most [`MAX_CLERK_STORE_ACCOUNTS`].

## ClerkStoreSignIn

Body of `POST` [`CLERK_STORE_SIGN_IN_PATH`].

- `store` *string*, **required** — The store to sign in to.
- `app` *boolean*, **required** — Whether the clerk is an app that `bookclerk://` links open: the last page then offers the way back to it.

## ClerkStoreSignInBody

`POST /api/config/clerk/stores/sign-in` body.

- `library_id` *string*, **required** — The library that connects the account: one this install holds an active card for.
- `store` *string*, **required** — The store to sign in to, by the id `GET /api/config/clerk/stores` lists.
- `app` *boolean*, **required** — Whether the caller is the desktop app, which `bookclerk://` links open: the last page then has a link back to it.

## ClerkStoreSignInPage

`POST /api/config/clerk/stores/sign-in` answer.

- `url` *string*, **required** — The page to open in the system browser. It works once, within two minutes.

## ClerkTokenAnswer

`POST /api/clerk/v1/token` answer.

- `token` *string*, **required** — The session token, sent as `Authorization: Bookclerk-Clerk <token>`. Shown once; the library keeps only its hash.
- `library_id` *string*, **required** — The library id.
- `user` *[`ClerkUser`](#clerkuser)*, **required** — The signed-in person on that library.
- `idle_secs` *integer (int64)*, **required** — Seconds the session stays signed in unused; each use resets it.

## ClerkTokenRequest

`POST /api/clerk/v1/token` body: exactly these three strings, each
once, and nothing else.

- `code` *string*, **required** — The single-use code from the redirect.
- `code_verifier` *string*, **required** — The PKCE verifier whose S256 challenge the authorize request sent.
- `redirect_uri` *string*, **required** — The redirect URI the authorize request named.

## ClerkUser

The person a clerk session signs in as.

- `id` *integer (int64)*, **required** — The user's id on the library.
- `display_name` *string or null* — The user's display name on the library, when set.

## CollaboratorJson

A person a page names with a count of shared books.

- `id` *string*, **required** — The person's id.
- `name` *string*, **required** — Display name.
- `works` *integer*, **required** — Books on the page they are credited on. At least 0.

## CommitTopic

What a background worker waits for: a family of tables whose committed
writes may give it work.

Type: one of `jobs`, `events`, `deliveries`, `control`, `links`, `person`

## ConfigOptionValueInfo

One allowed value for a storefront config option.

- `id` *string*, **required** — Stored option value (for example `m4b`).
- `label` *string*, **required** — Operator-facing value label.

## ConflictJson

One conflict the resolver could not decide.

- `listing_id` *string*, **required** — The listing whose resolution conflicted.
- `kind` *string*, **required** — What conflicted: `strong_identifiers` (two editions share the listing's strong identifiers), `work_identifiers` (its work identifiers name two works), `ambiguous_work` (two works match its title and authors) or `work_kind_mismatch` (its work identifier names a work of another kind).
- `subject_ids` *array of string*, **required** — The editions (`strong_identifiers`) or works (the other kinds) involved.
- `plugin_key` *string*, **required** — The listing's storefront PluginKey.
- `product_id` *string*, **required** — The store's product id.
- `title` *string*, **required** — The listing's title as the store reported it.
- `edition_id` *string*, **required** — The edition the listing sells now.
- `updated_at` *string*, **required** — When the conflict was last seen (RFC 3339).

## ConflictPage

One page of conflicts.

- `conflicts` *array of [`ConflictJson`](#conflictjson)*, **required** — The conflicts, by listing.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; absent on the last page.

## ConnectedAccount

An outside account linked to the caller.

- `plugin_key` *string*, **required** — Provenance-qualified key of the plugin that uses the link.
- `plugin_name` *string*, **required** — The plugin's name.
- `external_id` *string*, **required** — The outside account's own id, sent back to remove the link.
- `label` *string*, **required** — How the plugin named the outside account.
- `linked_at` *string*, **required** — When the patron confirmed the link (RFC 3339).

## ConnectedServices

`GET /api/me/connected-services` answer.

- `offers` *array of [`LinkCodeOffer`](#linkcodeoffer)*, **required** — Plugins the caller can link an outside account for by a code, by their keys.
- `accounts` *array of [`ConnectedAccount`](#connectedaccount)*, **required** — Linked outside accounts, newest first.
- `changes` *array of [`PluginChangeView`](#pluginchangeview)*, **required** — What plugins changed for the caller in the last 90 days, newest first, at most 100.

## ConnectionChoice

What the consent page may offer: branch only, or a choice between branch and shared_branch for an Owner.

Type: [`BranchOnlyChoice`](#branchonlychoice) or [`OwnerChoice`](#ownerchoice)

## ConnectionInfo

One linked store account on the portal Accounts page.

- `account_id` *string*, **required** — Store account id (unique within its source).
- `source` *string*, **required** — Source plugin id that owns this account.
- `plugin_key` *string*, **required** — Provenance-qualified PluginKey that owns the account.
- `label` *string or null* — Operator-facing account label when the store provided one.
- `connection_status` *string*, **required** — Connection state (`active`, revoked, …); defaults to `active` if the account row is missing.
- `source_enabled` *boolean*, **required** — Whether `[sources.<id>] enabled` is currently true (new connects blocked when false).
- `scan` *[`ConnectionScanView`](#connectionscanview)*, **required** — How the account is checked for new books.
- `brand` *[`BrandInfo`](#brandinfo) or null* — Storefront or integration brand when a plugin or fallback palette is available.
- `pace` *[`PaceView`](#paceview)*, **required** — How fast Bookclerk downloads from this account when it starts the downloads itself.
- `personal_sync` *[`PersonalSyncView`](#personalsyncview) or null* — The patron's own state that syncs with this account; absent when its store syncs none or its plugin is not deployed here.
- `widevine_device` *[`WidevineDeviceView`](#widevinedeviceview) or null* — The question whether an outside service may be asked for a Widevine device file; absent until a download from the account needed one.

## ConnectionsAdded

JSON body after `POST /api/config/join/connections`.

- `added` *integer (int64)*, **required** — Accounts now connected in the library for the person. At least 0.
- `already_here` *integer (int64)*, **required** — Accounts the person had already connected there. At least 0.
- `taken` *integer (int64)*, **required** — Accounts connected to someone else there; left as they are. At least 0.
- `failed` *integer (int64)*, **required** — Accounts that could not be kept there. At least 0.
- `not_sent` *integer (int64)*, **required** — Accounts not sent: not the person's, not connected, or of a storefront whose sign-ins can't be shared. At least 0.
- `not_allowed` *boolean*, **required** — The library's operator does not let the person connect store accounts there; nothing was kept.

## ConnectionScanRequestBody

Body of the scan route.

- `enabled` *boolean*, **required** — Whether scheduled scans include the account.

## ConnectionScanView

How one store account is checked for new books.

- `enabled` *boolean*, **required** — Whether scheduled scans include the account.
- `checked_at` *string or null* — When a scan last read the account to its end (RFC 3339); absent before the first one.
- `title_count` *integer (int64)*, **required** — Titles the library holds through the account. At least 0.

## ConnectionsResponse

JSON body for `GET /connections`.

- `connections` *array of [`ConnectionInfo`](#connectioninfo)*, **required** — Linked store accounts the SPA may show or revoke.
- `signing_in` *array of string*, **required** — Ids of the stores the caller has a browser sign-in open for on this host, in order. A sign-in ends when it connects an account, fails or runs out of time (five minutes).

## ConnectionType

How a joining install connects to a library.

Type: one of `branch`, `shared_branch`

## ConsentBody

Form body for `POST /oidc/authorize` after the user grants or denies consent.

- `client_id` *string*, **required** — Registered OIDC client id (must exist in the library store).
- `redirect_uri` *string*, **required** — Redirect URI; must match a URI registered for the client.
- `response_type` *string*, **required** — OAuth `response_type`; only `code` is accepted.
- `scope` *string or null* — Space-separated scopes; defaults to `openid profile` when omitted.
- `state` *string or null* — Opaque CSRF value echoed back on the redirect.
- `code_challenge` *string*, **required** — PKCE S256 challenge (base64url SHA-256 of the verifier).
- `code_challenge_method` *string or null* — PKCE method; omitted is treated as `plain` and then rejected.
- `consent` *string or null* — `deny` aborts with `access_denied`; any other value proceeds to issue a code.

## ConsentChanged

JSON body after a consent was approved or revoked.

- `consent` *[`RemoteConsentView`](#remoteconsentview)*, **required** — The consent as stored now.

## ConsentConnection

One of the consenting user's store connections, as the consent page
lists it.

- `source` *string*, **required** — Display alias of the storefront.
- `account_id` *string*, **required** — Store account id.
- `label` *string or null* — The account's display label, when it has one.
- `travels` *boolean*, **required** — True when the connection travels: a shareable storefront's, or a single-keeper one's that no other branch keeps yet (the branch then keeps its login fresh for this library). False when another branch already keeps it, or it does not fit one join's bundle.

## ConsentingUser

The user a branch consent is for.

- `id` *integer (int64)*, **required** — `users.id`.
- `display_name` *string or null* — Display name, when set.

## ConsentRedirect

JSON body after a branch consent was answered.

- `redirect` *string*, **required** — Where to send the browser: the branch's callback with a code, or with `error=access_denied`.

## ConsentScopeView

One consent scope a plugin asks for, as the consent screens show it.

- `scope` *string*, **required** — The scope's name, sent back to approve it.
- `sentence` *string*, **required** — What it allows, as a sentence that starts with a verb.
- `sensitive` *boolean*, **required** — True when it covers what patrons do, or names someone.
- `required` *boolean*, **required** — True when the plugin cannot run without it.
- `extends` *string or null* — The scope this one adds who the event is about to; approving it needs that one too. Absent for a scope that names nobody.
- `reasons` *array of string*, **required** — The plugin author's reasons, from `plugin.toml`.
- `events` *array of string*, **required** — Event types the scope lets through.

## ControlChanges

Changes to some of one patron's overrides: a choice for each named
control; a control left out (or `null`) keeps what it had, so two
Administrators editing different controls do not undo each other.

- `link_accounts` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::LinkAccounts`].
- `download` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::Download`].
- `edit_metadata` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::EditMetadata`].
- `upload` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::Upload`].
- `request_books` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::RequestBooks`].
- `see_prices` *[`ControlChoice`](#controlchoice) or null* — Change to [`MemberControl::SeePrices`].

## ControlChoice

What a change does to one control of one patron.

Type: one of `on`, `off`, `default`

## ControlOverrides

One patron's overrides: a value for some controls; the rest (an absent
or `null` field) follow the library's default for a Member and are
allowed for an Administrator.

- `link_accounts` *boolean or null* — Overrides [`MemberControls::link_accounts`].
- `download` *boolean or null* — Overrides [`MemberControls::download`].
- `edit_metadata` *boolean or null* — Overrides [`MemberControls::edit_metadata`].
- `upload` *boolean or null* — Overrides [`MemberControls::upload`].
- `request_books` *boolean or null* — Overrides [`MemberControls::request_books`].
- `see_prices` *boolean or null* — Overrides [`MemberControls::see_prices`].

## ConvertRequestBody

Body for `POST /api/library/convert`.

- `copy` *[`OutputCopy`](#outputcopy)*, **required** — The copy to add: a format and a quality, as `output.copies` lists them. `original` is refused: a convert makes a new encoding.
- `titles` *array of string* — Title ids (uuid, ASIN, ISBN, product id) of stored books; each becomes its own job.
- `editions` *array of string* — Editions to convert (`id` of an edition in a work's detail); each becomes one job for the title that acquired it.
- `force` *boolean* — Make the copy again when the book already has it.

## CopyFormat

The format of one copy of a book.

Type: one of `m4b`, `mp3`, `mp3_chapters`, `original`, `opus`

## CopyQuality

A copy's quality: `original`, a bitrate (for MP3 a constant rate the encoder writes: `64k`, `96k`, `128k`, `160k`, `192k`, `256k` or `320k`; for Opus a target: `16k`, `24k`, `32k`, `48k`, `64k`, `96k` or `128k`), or a LAME VBR quality `v0` to `v9` (MP3 only); the last two may end in `-mono`.

Type: string

Constraints: matches `^(original|((16|24|32|48|64|96|128|160|192|256|320)k|v[0-9])(-mono)?)$`

## CopySupplierJson

The branch a stored copy came from.

- `node_id` *string*, **required** — The branch.
- `branch_name` *string or null* — The branch's name; `null` when it has none, or is gone.
- `user_id` *integer (int64) or null* — The person who owned the branch when it sent the copy.
- `person_name` *string or null* — That person's name; `null` when they have none or no account now.

## CreatePluginInstance

`POST /api/config/plugin-instances` body.

- `plugin_key` *string*, **required** — Canonical plugin key; the plugin must have a pinned schema.
- `display_name` *string* — Operator-facing name.
- `node_id` *string or null* — Make the instance local to this node (H-2): it deploys only there and is never placed by the scheduler.

## CreateRequestBody

Wishlist / title-request create body from Discover or the portal.

- `title` *string*, **required** — Required title text; empty values are rejected with 400.
- `authors` *string or null* — Optional author list as a single display string.
- `asin` *string or null* — Optional Audible ASIN used for work-key identity.
- `isbn` *string or null* — Optional ISBN used for work-key identity.
- `notes` *string or null* — Optional operator or member note stored on the request.
- `store_editions` *array of [`StoreEdition`](#storeedition)* — Known storefront editions to persist as `title_request_sources`.
- `purchase_hints` *array of [`PurchaseHint`](#purchasehint)* — Optional priced storefront links snapshotted at wishlist time.
- `cover_url` *string or null* — Optional cover image URL snapshotted onto the request.
- `description` *string or null* — Optional plot/summary text persisted with the request.
- `subtitle` *string or null* — Optional subtitle stored on the request and source rows.
- `narrators` *string or null* — Optional narrator list as a single display string.
- `series` *string or null* — Optional series name.
- `series_index` *string or null* — Optional series position as a display string.
- `publisher` *string or null* — Optional publisher name.
- `length_minutes` *integer (int64) or null* — Optional runtime in minutes.
- `published_at` *string or null* — Optional publication date as a display string.
- `genres` *string or null* — Optional genre list as a single display string.
- `language` *string or null* — Optional content language code.
- `queue_entry` *[`QueueEntryRef`](#queueentryref) or null* — The request-queue entry this wish joins: its `work_id` and `recording` as `GET /api/request-queue` answered them. The wish then names that entry's work and edition; when the queue no longer shows the entry, the work is found from the title and identifiers.

## CreateUserRequest

Provisioner body for creating a user and optional invite ticket.

- `role` *string or null* — Role to assign when permitted (`member` when omitted).
- `display_name` *string or null* — Optional display name for the new user.
- `login_name` *string or null* — Optional local login name for the new user.
- `email` *string or null* — Optional email for the new user.
- `password` *string or null* — Optional password (at least 8 characters), used exactly as sent; hashed before persist. Empty or omitted leaves the user passwordless.
- `mint_invite` *boolean* — When true (default), also invite the user: by mail when account mail is ready and an email is given, otherwise as a claim ticket and link in the answer.

## DatabaseMigrateRequest

Preview the number of source rows available for migration. Send `dry_run: true`.

- `from` *string or null* — Source database adapter id. Defaults to the active `[database].plugin`.
- `to` *string*, **required** — Destination adapter id to resolve. The preview does not open or validate its database.
- `dry_run` *boolean* — Set to true to count source rows. A false or omitted value returns HTTP 409.
- `force` *boolean* — Legacy input. The preview ignores this flag.
- `apply` *boolean* — Legacy input. The preview ignores this flag and keeps the active database.

## DecadeJson

Books first published in one decade.

- `decade` *integer (int32)*, **required** — Its first year.
- `works` *integer*, **required** — How many books. At least 0.

## DefaultAdminControlsJson

The library's default Administrator switches as the switch routes
report them.

- `controls` *[`AdminControls`](#admincontrols)*, **required** — The switches every Administrator follows unless set for them alone.

## DefaultControlsJson

The library's default member controls as the control routes report
them.

- `controls` *[`MemberControls`](#membercontrols)*, **required** — The controls every Member follows unless set for them alone. Administrators do not follow it.

## DefaultScopeJson

The library's default scope as the scope routes report it.

- `scope` *[`PatronScope`](#patronscope)*, **required** — The scope patrons without their own follow.
- `version` *[`ScopeVersion`](#scopeversion)*, **required** — The version of the default, which a write sends back as `expected_version`.

## DefaultSwitchChanges

Changes to some of the library's default switches: a new value for
each named switch; an absent switch keeps its stored value.

- `manage_members` *boolean or null* — New default for [`AdminControl::ManageMembers`].
- `set_patron_limits` *boolean or null* — New default for [`AdminControl::SetPatronLimits`].
- `library_scan` *boolean or null* — New default for [`AdminControl::LibraryScan`].
- `run_jobs` *boolean or null* — New default for [`AdminControl::RunJobs`].
- `fix_catalog` *boolean or null* — New default for [`AdminControl::FixCatalog`].
- `invite_branches` *boolean or null* — New default for [`AdminControl::InviteBranches`].
- `approve_requests` *boolean or null* — New default for [`AdminControl::ApproveRequests`].

## DeliverabilityAdviceJson

One thing to do, merged from every check.

- `outcome` *[`CheckOutcomeJson`](#checkoutcomejson)*, **required** — `failed` is a fix, `warning` an improvement, `passed` what is already right.
- `title` *string*, **required** — Short heading.
- `detail` *string*, **required** — What to change and where.
- `sources` *array of string*, **required** — The checks that raised it.

## DeliverabilityCheckJson

One checker's result.

- `service` *string*, **required** — The checker.
- `outcome` *[`CheckOutcomeJson`](#checkoutcomejson)*, **required** — How it came out.
- `summary` *string*, **required** — One line on the result.
- `report_url` *string or null* — The checker's full report, an `https` link, when it has one.

## DeliverabilityReportJson

The answer to a deliverability check.

- `checks` *array of [`DeliverabilityCheckJson`](#deliverabilitycheckjson)*, **required** — One entry per checker.
- `advice` *array of [`DeliverabilityAdviceJson`](#deliverabilityadvicejson)*, **required** — What to do, most urgent first.

## DeliveryBacklog

Event delivery backlog across the library.

- `pending` *integer (int64)*, **required** — Deliveries waiting for a consumer.
- `running` *integer (int64)*, **required** — Deliveries a consumer is handling now.
- `dead_letter` *integer (int64)*, **required** — Deliveries that exhausted their retries.
- `oldest_pending_age_secs` *integer (int64) or null* — Age of the oldest pending delivery in seconds; `null` when none is pending.

## DeliveryJson

One delivery-log row.

- `id` *string*, **required** — Delivery id.
- `notification_id` *string*, **required** — The notification.
- `notification_type` *string*, **required** — Its type.
- `title` *string*, **required** — Its title.
- `destination_id` *string*, **required** — The destination.
- `plugin_instance_id` *string*, **required** — The notifier instance.
- `state` *string*, **required** — What sending it came to: `pending`, `accepted` (the service took it; not proof that it arrived), `delivered` (the recipient's own service has it), `ambiguous` (no answer came, so it may or may not have been sent), `failed` or `dropped`.
- `attempts` *integer (int64)*, **required** — Send attempts made.
- `provider_id` *string or null* — The service's id for the message.
- `place` *string or null* — Where the message landed in the service, when its notifier says.
- `message_id` *string or null* — The id the notifier gave the message, such as an email's `Message-ID`.
- `report` *[`DeliveryReportJson`](#deliveryreportjson) or null* — What the service said later, for a notifier with `delivery_reports`.
- `recipients` *array of [`DeliveryRecipientJson`](#deliveryrecipientjson)*, **required** — Each recipient, for a destination that sends to several.
- `reason` *string or null* — The last failure or retry reason.
- `created_at` *string*, **required** — When it was made (RFC 3339).
- `updated_at` *string*, **required** — When it last changed (RFC 3339).

## DeliveryPage

One page of the delivery log.

- `deliveries` *array of [`DeliveryJson`](#deliveryjson)*, **required** — Newest first.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page, where paging stops.

## DeliveryRecipientJson

What became of one recipient of a delivery to several.

- `label` *string*, **required** — Masked name of the recipient.
- `state` *string*, **required** — `accepted`, `delivered`, `ambiguous`, `deferred` or `rejected`.
- `code` *string or null* — The service's short machine code, when it gave one.
- `report` *[`DeliveryReportJson`](#deliveryreportjson) or null* — What the service said later.

## DeliveryReportJson

What the service said about a message after it took it.

- `kind` *string*, **required** — `delivered` (the recipient's own service has it), `delayed`, `bounced` (returned for good) or `complaint` (reported as spam).
- `code` *string or null* — The service's short machine code, when it gave one.
- `at` *string*, **required** — When it happened (RFC 3339).

## DeploymentConflict

`PUT /api/config/plugin-instances/{id}/deployments/{node_id}` `409` body: the two conflicts a deployment write can hit.

Type: [`RevisionConflict`](#revisionconflict) or [`ErrorMessage`](#errormessage)

## DeprovisionPluginInstance

`POST /api/config/plugin-instances/{id}/deprovision` body.

- `grant` *[`ProvisionGrantBody`](#provisiongrantbody) or null* — A fresh grant, when the plugin's stored credentials cannot remove what it created; omitted to use them.

## DesiredState

What a deployment row asks its node to do, and who decided it.

Operators write [`DesiredState::Present`] and [`DesiredState::Absent`]
(`plugins deploy|undeploy`, the Settings switch). The placement scheduler
writes [`DesiredState::Placed`] and [`DesiredState::Unplaced`] for an
instance it owns. A node runs the instance for `present` and `placed`
and retires it for `absent` and `unplaced`; the split only records whose
decision the row carries, so "the operator turned this off" never reads
like "the scheduler put the replica elsewhere".

Type: one of `present`, `absent`, `placed`, `unplaced`

## DestinationFilter

Which books one destination takes.

- `rules` *array of [`FilterRule`](#filterrule)* — Filter rules, at most 64. Empty means the destination takes every book. At most 64 items.

## DestinationFilterResponse

`GET` and `PUT /api/config/plugin-instances/{id}/filter` body: which
books a storage destination takes.

- `plugin_instance_id` *string*, **required** — The destination's plugin instance id.
- `revision` *integer (int64)*, **required** — Revision of the destination's `core.destination` document; `0` when none was written, so the destination takes every book.
- `filter` *[`DestinationFilter`](#destinationfilter)*, **required** — The filter; no rules take every book.

## DestinationJson

A destination as administrators and its owner see it. The address is
never returned: it may hold secrets.

- `id` *string*, **required** — Destination id.
- `kind` *[`DestinationKind`](#destinationkind)*, **required** — `channel` (the library's) or `personal` (a patron's).
- `plugin_instance_id` *string*, **required** — The notifier instance that carries it.
- `label` *string*, **required** — Name shown in pickers.
- `failure_count` *integer (int64)*, **required** — Deliveries in a row that ended `failed`, whether refused for good or out of attempts; a delivery, or resuming the destination, resets it to 0. It pauses at 5.
- `paused_at` *string or null* — When repeated failures paused it (RFC 3339); `null` while active.
- `paused_reason` *string or null* — Why it was paused.
- `created_at` *string*, **required** — When it was made (RFC 3339).

## DestinationKind

Whether a destination is a library channel or one patron's address.

Type: one of `channel`, `personal`

## DestinationOptions

Options for one destination.

- `redaction` *[`Redaction`](#redaction)* — How much is removed before records reach the destination.
- `service_name` *string or null* — `service.name` sent to this destination; `bookclerkd` when absent.
- `environment` *string or null* — `deployment.environment.name` sent to this destination, if any.
- `host_name` *boolean* — Whether `host.name` is sent. Off by default: it can name a person's computer.

## DeviceInfoBody

The device an app plays on, as it describes itself.

- `clientName` *string or null* — The app's name.
- `manufacturer` *string or null* — The device's maker.
- `model` *string or null* — The device's model.
- `deviceName` *string or null* — The name the patron gave the device.

## DiagnosticsReportDeleted

Body of `DELETE /api/diagnostics/reports/{id}`.

- `report_id` *string*, **required** — The report's ID.
- `deleted_at_unix_ms` *integer (int64)*, **required** — When its stored copy was deleted, Unix milliseconds. At least 0.

## DiagnosticsReportLookup

Body of `GET /api/diagnostics/reports/{id}`: the report as the collector
holds it, and what became of it.

- `report_id` *string*, **required** — The report's ID.
- `received_at_unix_ms` *integer (int64)*, **required** — When the collector received it, Unix milliseconds. At least 0.
- `deleted_at_unix_ms` *integer (int64) or null* — When its stored copy was deleted, Unix milliseconds, or null. At least 0.
- `report` *[`StoredReportView`](#storedreportview) or null* — The stored report, or null once deleted.
- `issues` *array of [`ReportIssueView`](#reportissueview)*, **required** — Issues tracking it, the tracking issue first.
- `fix` *[`ReportFixView`](#reportfixview) or null* — The tracking issue's fix, or null.

## DiagnosticsReportsResponse

Body of `GET /api/diagnostics/reports`.

- `reports` *array of [`DiagnosticsReportView`](#diagnosticsreportview)*, **required** — Sent reports, newest first (the last 200 are kept).

## DiagnosticsReportView

One diagnostics report this install sent.

- `report_id` *string*, **required** — The collector's ID for the report (a UUID). The GitHub issue filed for it mentions this ID; search the issues for it or give it to a maintainer.
- `trigger` *string*, **required** — Why it was sent: `crash`, `error_burst`, `slow_burst`, `job_failed`, `cli_error`, `cli_manual`, ….
- `version` *string*, **required** — The Bookclerk version that sent it.
- `sent_at_unix_ms` *integer (int64)*, **required** — When the collector accepted it, Unix milliseconds. At least 0.
- `access_code` *string or null* — The code that reads the report back or deletes it, in groups of four, or null when the collector issued none. With the ID it also opens the collector's public lookup page.
- `deleted_at_unix_ms` *integer (int64) or null* — When this install deleted the collector's stored copy, Unix milliseconds, or null while it is stored. At least 0.

## DisconnectBody

`POST /api/config/join/connections/disconnect` body.

- `plugin_key` *string*, **required** — Provenance-qualified plugin key of the storefront.
- `account_id` *string*, **required** — Store account id.
- `everywhere` *boolean* — Also disconnect it in every linked library it was shared with; absent means `false`.

## Disconnected

JSON body after `POST /api/config/join/connections/disconnect`.

- `here` *boolean*, **required** — The account was the person's here and is disconnected here now.
- `libraries` *array of string*, **required** — Linked libraries (parent library ids) that confirmed the disconnect.
- `unreached` *array of string*, **required** — Linked libraries that could not be reached or refused; the account stays connected there until the person disconnects it there.

## DiscoverFeed

Full Discover page payload: ordered shelves of personalized candidates.

- `shelves` *array of [`DiscoverShelf`](#discovershelf)*, **required** — Ordered horizontal shelves that make up the Discover page.
- `shelf_kinds` *array of [`ShelfKindInfo`](#shelfkindinfo)* — Catalog of shelf kinds for ignore prefs (empty `disabled_shelves` = all on).
- `state` *[`FeedState`](#feedstate) or null* — Whether these are the caller's current shelves, set by the daemon's read of the stored feed. Absent in a stored feed and from the CLI.
- `computed_at` *string or null* — RFC 3339 time the shelves were ranked; absent while `state` is `preparing`.
- `visibility` *string or null* — Names what the caller may see, set by the daemon's read: it changes when the caller's scope or patron controls may have changed, or whether they see prices. Compare it for equality only. A page that keeps cards on screen replaces them when it differs from the one they were read under. Absent when there was nothing to recommend from, in a stored feed and from the CLI.

## DiscoverLayout

How a person's Discover page shows its shelves.

Type: one of `spotlight`, `shelves`

## DiscoverShelf

One horizontal Discover row (series to finish, more by author, …).

- `id` *string*, **required** — Stable identifier for this item.
- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `subtitle` *string or null* — Optional subtitle when the catalog distinguishes it from the title.
- `items` *array of [`Recommendation`](#recommendation)*, **required** — Ordered collection of child entries for this response: the whole shelf when stored, the row (or one page of it) when read.
- `total` *integer* — How many titles the whole shelf holds, as its See all page shows them; at least `items.len()`. At least 0.

## DiscoverShelfPage

One page of a shelf's See all view.

- `shelf` *[`DiscoverShelf`](#discovershelf)*, **required** — The shelf, with this page's titles in `items` and how many it holds in `total`.
- `next_offset` *integer or null* — The offset to ask for the next page; absent on the last page. At least 0.
- `state` *[`FeedState`](#feedstate) or null* — How current the stored feed the shelf comes from is.
- `computed_at` *string or null* — RFC 3339 time that feed was ranked.
- `revision` *string or null* — The shelf's order under this `sort` for this caller: pages with different revisions do not join up, because a newer ranking or a catalog refresh (a changed date or runtime) reordered the shelf between them. Absent when the caller has no stored feed.

## DiscoverStatusResponse

Stored Discover state of the caller's shelves.

- `subject` *string*, **required** — The caller's subject key (`operator`, `user:<id>`, `portal:<id>`).
- `ready` *boolean*, **required** — True once the caller has stored shelves to show.
- `scope` *string or null* — Seeds the stored feed was ranked from (`own` or `household`), when ranked.
- `feed_computed_at` *string or null* — RFC 3339 time the stored feed was ranked, when ranked.
- `candidates_fetched_at` *string or null* — RFC 3339 time the caller's last storefront fetch finished, when any.
- `updating` *boolean*, **required** — True while a fetch or ranking for the caller is waiting or running.

## DiscoveryDocument

OIDC discovery document served at `/.well-known/openid-configuration`.

- `issuer` *string*, **required** — Issuer origin used as `iss` in minted JWTs (`public_origin` or loopback).
- `authorization_endpoint` *string*, **required** — Absolute URL of the authorization endpoint (`/oidc/authorize`).
- `token_endpoint` *string*, **required** — Absolute URL of the token endpoint (`/oidc/token`).
- `userinfo_endpoint` *string*, **required** — Absolute URL of the userinfo endpoint (`/oidc/userinfo`).
- `revocation_endpoint` *string*, **required** — Absolute URL of the refresh-token revocation endpoint (`/oidc/revoke`).
- `jwks_uri` *string*, **required** — Absolute URL of the public keys that check a token (`/oidc/jwks`).
- `response_types_supported` *array of string*, **required** — Supported `response_type` values; this server only issues `code`.
- `grant_types_supported` *array of string*, **required** — Supported token grants: `authorization_code` and `refresh_token`.
- `code_challenge_methods_supported` *array of string*, **required** — PKCE methods; only S256 is accepted (`plain` is rejected).
- `scopes_supported` *array of string*, **required** — Scopes advertised to clients (`openid`, `profile`, and `email`).
- `subject_types_supported` *array of string*, **required** — Subject identifier types; only public (stable user id) is used.
- `id_token_signing_alg_values_supported` *array of string*, **required** — ID-token signing algorithms; tokens are signed with the library's own RSA key.
- `token_endpoint_auth_methods_supported` *array of string*, **required** — Client auth methods: public PKCE (`none`) or `client_secret_post`.

## DomainEventInfo

Operator JSON for one `domain_events` row.

- `id` *string*, **required** — Event id.
- `eventType` *string*, **required** — Event type (`book_acquired`).
- `schemaVersion` *integer (int64)*, **required** — Payload schema version.
- `dispatchState` *string*, **required** — `pending` or `dispatched`.
- `accountId` *string*, **required** — Tenant / account id.
- `dedupKey` *string*, **required** — Producer idempotency key.
- `createdAt` *string*, **required** — RFC 3339 insert time.
- `queueName` *string*, **required** — Queue the row belongs to (`core.events` for domain events).
- `contentType` *string*, **required** — Body encoding (`json`, `text`, `bytes`).
- `source` *string*, **required** — Producer plugin id; empty when the host published it.
- `deliverAfter` *string or null* — RFC 3339 earliest delivery time for delayed queue messages.

## DomainReplayed

Body of a `PUT` to a configuration domain whose write committed but
could not be read back as the current document: another write landed
between the commit and the read-back, so only the committed revision is
reported (the library also returns it when a request id is replayed).

- `namespace` *string*, **required** — Domain namespace (`core.events` or `core.output`).
- `replayed` *boolean*, **required** — Always `true`: the write was a replay.
- `revision` *integer (int64)*, **required** — Revision the earlier write produced.

## DomainRevision

Where a configuration domain document lives and which revision it is at:
the metadata every domain response carries before its settings.

- `namespace` *string*, **required** — Domain namespace (`core.events` or `core.output`).
- `scope_type` *string*, **required** — Scope type: `library` for a shared document, `node` for one node's.
- `scope_id` *string*, **required** — Scope id: `singleton` for the library, else the node id.
- `schema_version` *integer (int64)*, **required** — Version of the document's schema, starting at 1.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision; send it back as `expected_revision`.
- `updated_at` *string*, **required** — RFC 3339 time of the last write.
- `updated_by` *string*, **required** — Audit identity of the last writer.

## DownloadRequestBody

`POST /api/download-requests` body: the work to download.

- `work_id` *string*, **required** — This library's work id, as its window books and search name it.

## DownloadRequestQueued

`POST /api/download-requests` answer.

- `job_id` *string*, **required** — The acquire job, as `/api/jobs` lists it.
- `edition_id` *string*, **required** — The edition being downloaded.
- `already_queued` *boolean*, **required** — `true` when a download of that edition was already waiting or running; `job_id` is that download.

## EditionChapter

One chapter of a checked list.

Named `EditionChapter` in the OpenAPI documents, apart from the player
apps' `Chapter`.

- `title` *string*, **required** — Chapter title; never empty, at most 512 bytes, no control characters.
- `start_ms` *integer (int64)*, **required** — Start, in milliseconds from the start of the edition's timeline. At least 0.
- `depth` *integer (int32)*, **required** — Nesting depth; 0 for a top-level chapter, at most 7. A chapter at depth n + 1 is nested under the nearest earlier chapter at depth n. At least 0.

## EditionChaptersJson

The chapters an edition plays.

- `edition_id` *string*, **required** — The edition.
- `chapters` *array of [`EditionChapter`](#editionchapter)*, **required** — The chapters in pre-order, starts never decreasing; empty when the edition has none or an Administrator cleared them.
- `source_kind` *[`ChapterSourceKind`](#chaptersourcekind) or null* — The kind of source the chapters came from; absent when the edition has no chapters yet.
- `source_id` *string or null* — Which source of that kind (a PluginKey; empty for an edit or for Bookclerk's own processing).
- `runtime_ms` *integer (int64) or null* — Length of the timeline the starts were measured on, in milliseconds. At least 0.

## EditionEvidenceJson

What an edition's files said.

- `checks` *array of [`EvidenceCheckJson`](#evidencecheckjson)*, **required** — Each checked source's latest check, oldest first.
- `embedded_covers` *array of [`EmbeddedCoverJson`](#embeddedcoverjson)*, **required** — The covers the files carry, newest first.

## EditionIdentifierJson

One identifier of an edition.

- `scheme` *[`IdentifierSchemeJson`](#identifierschemejson)*, **required** — The identifier's scheme.
- `value` *string*, **required** — The normalised value: an ISBN-13, an upper-case ASIN, an OpenLibrary id.
- `marketplace` *string or null* — The marketplace an ASIN belongs to.

## EditionJson

One edition of a work.

- `id` *string*, **required** — Edition id.
- `work_id` *string*, **required** — The work it realises: this work, or one of a show's episodes.
- `expression_id` *string*, **required** — The expression it carries.
- `expression_kind` *[`ExpressionKindJson`](#expressionkindjson)*, **required** — How the expression realises the work.
- `language` *string or null* — The expression's language tag, when known.
- `abridgement` *[`AbridgementJson`](#abridgementjson)*, **required** — Whether the expression is abridged.
- `media_kind` *[`MediaKindJson`](#mediakindjson)*, **required** — Carrier of the edition.
- `format` *[`WorkFormatJson`](#workformatjson)*, **required** — What the edition is read or listened to as.
- `title` *string*, **required** — The edition's title.
- `subtitle` *string or null* — The edition's subtitle.
- `published_at` *string or null* — Publication date as the store gave it.
- `duration_minutes` *integer (int64) or null* — Running time in minutes, for audio.
- `narrators` *array of string*, **required** — Who reads it, in billing order; empty when no source says, and for an edition nobody reads aloud.
- `publisher` *string or null* — Who published it, when known.
- `cover_path` *string or null* — Same-origin path of the edition's cover, when it has one.
- `acquire_status` *[`AcquireStatus`](#acquirestatus)*, **required** — The edition's acquire state.
- `listings` *array of [`ListingJson`](#listingjson)*, **required** — The edition's store listings.
- `identifiers` *array of [`EditionIdentifierJson`](#editionidentifierjson)*, **required** — The edition's identifiers. A listing's product id has no scheme of its own (an Audible ASIN can be all digits), so a client names an edition's ASIN and ISBN from these.
- `languages` *array of [`EditionLanguageJson`](#editionlanguagejson)*, **required** — The languages the edition's stored audio reads in, `language`'s first: one file can carry readings in several (a second language is another expression of the work). Empty until a stored file has been probed.

## EditionLanguageJson

One language an edition's stored audio reads in.

- `language` *string*, **required** — Normalized language code.
- `expression_id` *string or null* — The expression the streams in this language read, once linked.

## EditionPatronsJson

Where the patrons are in a book.

- `enabled` *boolean*, **required** — Whether the library lets patrons see each other's place. When false nobody is listed.
- `sharing` *boolean*, **required** — Whether the caller shows theirs. When false nobody is listed.
- `chapters` *integer or null* — How many chapters this edition has; null when it has none. At least 0.
- `you` *[`PlaceJson`](#placejson) or null* — How far the caller is; null before they have started.
- `safe_chapters` *integer or null* — How many chapters, counted from the first, the caller and everybody listed with a place have heard to the end: what is safe to talk about with all of them. Null when nobody is listed with a place or the edition has no chapters. At least 0.
- `patrons` *array of [`PatronPlaceJson`](#patronplacejson)*, **required** — The other patrons who have started the book, furthest first; those with no comparable place are last.

## EditionTranscriptJson

What the library has of an edition's transcript.

- `edition_id` *string*, **required** — The edition.
- `full_requested` *boolean*, **required** — Whether someone asked a full transcript of the edition.
- `mode` *string or null* — How much of the copy was listened to: `sample` (sixteen two-minute windows) or `full`. Absent when the edition has no transcript.
- `readable` *boolean*, **required** — Whether the copy's audio could be decoded. `false` for a copy the job could not read, which has no text.
- `model` *string or null* — Full name of the speech model that wrote the text.
- `revision` *string or null* — The model's revision when it wrote the text.
- `files` *integer (int64)*, **required** — Audio files of the copy the transcript was made of. At least 0.
- `words` *integer (int64)*, **required** — Words written, over all files. At least 0.
- `covered_ms` *integer (int64)*, **required** — How much of the copy was listened to, in milliseconds. At least 0.
- `duration_ms` *integer (int64)*, **required** — The copy's running time, in milliseconds. At least 0.
- `computed_at` *string or null* — When the text was made (RFC 3339).

## Elevated

JSON body after a successful Owner elevation.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `elevated` *boolean*, **required** — Always `true`: the cookie the response sets is an elevated operator session.
- `expires_in_secs` *integer (int64)*, **required** — Seconds until the elevated session expires. At least 0.

## ElevateRequest

JSON body for Owner password re-auth before issuing an elevated operator cookie.

- `password` *string*, **required** — Owner account password (re-authentication).

## EmailVerified

The answer to a used verification link.

- `verified` *boolean*, **required** — Always true; a link that did not verify is a `400`.

## EmbeddedCoverJson

One cover a book's files carry.

- `source_id` *string*, **required** — The delivery or upload batch whose files carry it.
- `image_sha256` *string*, **required** — SHA-256 of the picture, 64 lower-case hex characters.

## EmptyPage

An empty page, for collections and playlists the library does not
have yet.

- `results` *array of object*, **required** — Always empty.
- `total` *integer (int64)*, **required** — Always 0. At least 0.
- `limit` *integer (int64)*, **required** — Items per page, echoed. At least 0.
- `page` *integer (int64)*, **required** — The page number, echoed. At least 0.

## EnrollFinish

First TOTP code that confirms the pending secret.

- `code` *string*, **required** — Six-digit code from the authenticator app.

## EnrollmentLinkView

An enrollment link as the invites routes list it; never its secret.

- `link_id` *string*, **required** — Public link id.
- `for_user_id` *integer (int64)*, **required** — User the enrolled node will belong to.
- `label` *string*, **required** — Label shown in listings.
- `created_by` *string*, **required** — Audit id of whoever minted it (`operator` or `user:<id>`).
- `created_at` *string*, **required** — RFC 3339 mint time.
- `expires_at` *string*, **required** — RFC 3339 expiry.
- `redeemed_at` *string or null* — RFC 3339 redeem time, once a host used it.
- `redeemed_node_id` *string or null* — Node the redeem created.
- `revoked_at` *string or null* — RFC 3339 revoke time.
- `state` *string*, **required** — `pending`, `redeemed`, `revoked`, or `expired` right now.

## EntitlementJson

On what terms a holder has a listing.

Type: one of `purchase`, `plus`, `loan`, `free`, `own`

## EntityBrowseJson

One page of a Library browse list.

- `items` *array of [`EntityTileJson`](#entitytilejson)*, **required** — The tiles, by name.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; absent on the last page.

## EntityLinkJson

A series or person, as a page links to it.

- `id` *string*, **required** — The library's id for the series or person.
- `name` *string*, **required** — Display name.

## EntityTileJson

One tile of a Library browse list.

- `id` *string*, **required** — The series' or person's id.
- `name` *string*, **required** — Display name.
- `works` *integer (int64)*, **required** — Held works it names that the caller may see. At least 0.
- `cover_paths` *array of string*, **required** — Same-origin paths of the covers of up to three of those works; empty when none has one.
- `picture_path` *string or null* — Same-origin path of the person's picture; absent for a series, and for a person no source has a picture of.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the held works it names go with the caller's taste together, 0 to 100: the average of the matches known among those the caller may see; absent when fewer than two are.

## ErrorAnswer

An error answer in one of several shapes: the standard body, `error` alone, or `error` with `detail`; the route's examples name each.

Type: [`ErrorJson`](#errorjson) or [`ErrorMessage`](#errormessage) or [`ErrorDetail`](#errordetail)

## ErrorDetail

JSON error body with a machine slug and a longer explanation (`detail`).

- `error` *string*, **required** — Stable machine slug clients branch on.
- `detail` *string*, **required** — What went wrong, for the person reading the answer.

## ErrorJson

JSON error object (`error`, `message`, numeric `status`) for API clients.

- `error` *string*, **required** — Machine slug (same as [`ErrorBody::code`]).
- `message` *string*, **required** — Operator-facing explanation.
- `status` *integer (int32)*, **required** — Numeric HTTP status (duplicates the response status for clients). At least 0.

## ErrorMessage

JSON error object with a single `error` message, written by handlers
that report a library or plugin error in their own words.

- `error` *string*, **required** — What went wrong, as the handler describes it.

## EventDeliveryInfo

Operator JSON for one `event_deliveries` row.

- `id` *string*, **required** — Delivery id (`{event_id}:{plugin_id}`).
- `eventId` *string*, **required** — Parent event id.
- `pluginId` *string*, **required** — Subscriber plugin id.
- `state` *string*, **required** — Lifecycle state.
- `attemptCount` *integer (int64)*, **required** — Claim count (not incremented on resume).
- `leaseGeneration` *integer (int64)*, **required** — Fence generation.
- `invocationSequence` *integer (int64)*, **required** — Resume ordinal.
- `outcome` *string or null* — Terminal outcome when set.
- `errorMessage` *string or null* — Operator-facing error.
- `runAfter` *string*, **required** — RFC 3339 earliest claim time.
- `updatedAt` *string*, **required** — RFC 3339 last update.
- `cancelRequested` *boolean*, **required** — Cooperative cancel flag.
- `resourceClass` *string*, **required** — Concurrency class (`network` today).
- `resumePending` *boolean*, **required** — Next claim should resume rather than increment attempt.
- `hasCheckpoint` *boolean*, **required** — True when a suspend checkpoint is stored.
- `queueName` *string*, **required** — Queue of the parent event.

## EventQueueStatus

Outbox delivery counts for `GET /api/status`.

- `pending` *integer (int64)*, **required** — Pending deliveries without a suspend checkpoint.
- `running` *integer (int64)*, **required** — Currently claimed deliveries.
- `suspended` *integer (int64)*, **required** — Pending deliveries parked with a checkpoint.
- `dead_letter` *integer (int64)*, **required** — Dead-lettered deliveries.
- `acked` *integer (int64)*, **required** — Successfully acked deliveries.
- `oldest_pending_age_secs` *integer (int64) or null* — Age in seconds of the oldest pending delivery, when any exist.
- `retries_total` *integer (int64)*, **required** — Durable retry outcomes (including reclaim-as-retry).
- `suspensions_total` *integer (int64)*, **required** — Durable suspend outcomes.
- `dead_letters_total` *integer (int64)*, **required** — Durable transitions into `dead_letter`.
- `dispatch_latency_ms_avg` *integer (int64) or null* — Average first-dispatch latency in milliseconds, when sampled.
- `handler_latency_ms_avg` *integer (int64) or null* — Average `onEvent` handler duration in milliseconds, when sampled.

## EventsDomainChange

Body of `PUT /api/config/domains/core.events`: the settings after the
change, or a replay note.

Type: [`EventsDomainResponse`](#eventsdomainresponse) or [`DomainReplayed`](#domainreplayed)

## EventsDomainResponse

Body of `GET /api/config/domains/core.events` and of a `PUT` that was
applied: the revision metadata, then the `[events]` settings themselves.

Includes every field of [`DomainRevision`](#domainrevision), [`EventsSettingsV1`](#eventssettingsv1).

## EventsSettingsV1

Typed `[events]` document, schema version 1.

- `retention_days` *integer (int64)*, **required** — Days to keep acked and rejected deliveries. At least 0.
- `dead_letter_retention_days` *integer (int64)*, **required** — Days to keep dead-lettered deliveries. At least 0.
- `concurrency` *integer (int32)*, **required** — Local delivery workers and the library in-flight cap. At least 0.

## Evidence

What a work on a taste is evidence of. Kept on every member so a
reader can tell a book someone finished from one that only sits in the
household's library.

Type: one of `finished`, `rated`, `listened`, `held`, `wished`, `household`

## EvidenceCheckJson

One check of one source's files.

- `edition_id` *string*, **required** — The edition.
- `source_kind` *string*, **required** — `delivery` for the files a store delivered, `upload` for the files of an upload batch.
- `source_id` *string*, **required** — Which delivery or upload batch.
- `verdict` *string*, **required** — `consistent`, `inconclusive` (too little to compare) or `mismatch`.
- `reasons` *array of string*, **required** — For a mismatch, what disagreed: `runtime`, `chapter_layout`, `chapter_titles`, `language` or `cover`.
- `checked_at` *string*, **required** — When the files were checked (RFC 3339).
- `reviewed_at` *string or null* — When an Administrator marked the mismatch reviewed (RFC 3339); absent while nobody has.
- `needs_review` *boolean*, **required** — Whether this check flags the edition for review: a mismatch nobody has marked reviewed.

## EvidenceReviewedJson

How many checks were marked reviewed.

- `marked` *integer (int64)*, **required** — Mismatches marked reviewed; 0 when the edition had none open. At least 0.

## EvidenceReviewJson

Checks that flag their edition for review.

- `checks` *array of [`EvidenceCheckJson`](#evidencecheckjson)*, **required** — The checks, newest first.

## ExplicitContent

Whether a patron sees books marked as explicit (adult) content.

Type: one of `allow`, `hide`

## ExpressionKindJson

How an expression realises its work (`expressions.kind`).

Type: one of `text`, `narration`, `dramatisation`, `graphic`, `original_audio`

## FacetValueJson

One value of a facet.

- `value` *string*, **required** — The value, as `value` of `GET /api/library/works` takes it. For `genre`, the vocabulary concept's name.
- `store` *string or null* — For `source`: the store's plugin id, to show in place of `value`, which is the plugin's key and may hold a folder's path.
- `works` *integer (int64)*, **required** — How many held works have it. At least 0.
- `id` *string or null* — For `genre`: the vocabulary concept's id.
- `parent` *string or null* — For `genre`: the id of the concept one level up, absent for a root. A work has every ancestor of its concepts, so a parent's count includes its descendants'.
- `group` *[`GenreFacetJson`](#genrefacetjson) or null* — For `genre`: the vocabulary facet the concept belongs to.

## FacetValuesJson

A page of `GET /api/library/works/facets/{facet}`.

- `values` *array of [`FacetValueJson`](#facetvaluejson)*, **required** — The values, in order of their lower-cased spelling.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; absent on the last page.

## FastestJson

The book the caller finished in the fewest days.

- `work_id` *string*, **required** — The book.
- `days` *integer (int32)*, **required** — Days from the first one it was heard on to the one it was finished on, both included. At least 0.

## FeedState

How current a stored Discover feed is.

Type: one of `ready`, `refreshing`, `preparing`

## FieldJson

One labelled value.

- `name` *string*, **required** — Label.
- `value` *string*, **required** — Value.

## FileMetadata

A file's name, size and times.

- `filename` *string*, **required** — The file name.
- `ext` *string*, **required** — The extension with its dot (`.m4b`).
- `path` *string*, **required** — A display path: the file name.
- `relPath` *string*, **required** — A display path: the file name.
- `size` *integer (int64)*, **required** — The file's size in bytes. At least 0.
- `mtimeMs` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `ctimeMs` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `birthtimeMs` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.

## FileTimestampMode

Which timestamp to apply after acquire (`CreationTime` / `LastWriteTime`).

Type: one of `now`, `purchased`, `published`

## FillRequestBody

Optional body for `POST /api/library/fill`.

- `account` *string or null* — Only the books of this store account, which leaves out the ones only a branch shares.
- `titles` *array of string* — Title ids (uuid, ASIN, ISBN, product id) of stored books; each becomes its own job. Every stored book when empty.

## FilterData

The values an app offers as filters.

- `authors` *array of [`NamedRef`](#namedref)*, **required** — Authors with at least one item.
- `genres` *array of string*, **required** — Genres.
- `tags` *array of string*, **required** — Tags: none are shown.
- `series` *array of [`NamedRef`](#namedref)*, **required** — Series with at least one item.
- `narrators` *array of string*, **required** — Narrators.
- `languages` *array of string*, **required** — Languages.
- `publishers` *array of string*, **required** — Publishers.
- `publishedDecades` *array of string*, **required** — Decades of publication: none are offered.
- `bookCount` *integer (int64)*, **required** — Items in the library. At least 0.
- `authorCount` *integer (int64)*, **required** — Authors in the library. At least 0.
- `seriesCount` *integer (int64)*, **required** — Series in the library. At least 0.
- `podcastCount` *integer (int64)*, **required** — Always 0. At least 0.
- `numberEpisodes` *integer (int64)*, **required** — Always 0. At least 0.
- `loadedAt` *integer (int64)*, **required** — When the values were read, in epoch milliseconds.

## FilterEffect

Whether a [`FilterRule`] lets matching books in or keeps them out.

Type: one of `include`, `exclude`

## FilterField

The book field a [`FilterRule`] matches one value of.

Type: one of `patron`, `storefront`, `account`, `media_kind`, `format`, `quality`

## FilterRule

One rule of a destination filter: a field, one value of it, and its
effect.

- `field` *[`FilterField`](#filterfield)*, **required** — The field the rule matches.
- `value` *string*, **required** — The value: a user id for `patron`, `book` or `podcast` for `media_kind`, a copy format for `format`, a copy quality for `quality`, otherwise 1 to 128 bytes of text.
- `effect` *[`FilterEffect`](#filtereffect)*, **required** — Include or exclude.

## FittingJson

A book others finished that fits the caller's taste.

- `work_id` *string*, **required** — The book. Its `taste_match` in `works` says how well it fits.
- `finished_by` *array of integer (int64)*, **required** — The patrons who finished it, the last to do so first.

## Follow

One follow, as the person sees it.

- `kind` *[`FollowKind`](#followkind)*, **required** — What is followed.
- `id` *string*, **required** — The `series` or `contributors` id followed (the survivor, when the id followed was merged since).
- `name` *string*, **required** — Its name as the library keeps it.
- `notify` *boolean*, **required** — Whether a new title sends the person a notification. Only a person with a patron account receives them; the operator and a sign-in with no patron behind it get none.
- `wish_track` *string or null* — For a series: the recording track key every entry is wished for in (`narration:full:en`); absent when the follow wishes for nothing.
- `created_at` *string*, **required** — RFC 3339 time the follow was made.

## FollowKind

What a follow follows.

Type: one of `series`, `person`

## FollowRequest

Body of `PUT /api/follows/{kind}/{id}`: how to follow.

- `notify` *boolean*, **required** — Whether a new title sends a notification (to the inbox, and to the addresses the caller chose for new titles). On unless false. Only a caller with a patron account receives them; the operator and a sign-in with no patron behind it get none.
- `wish_track` *string or null* — For a series: keep wishing for every entry in this recording track (a key from the series page's `tracks`). Ignored for a person; a blank key wishes for nothing.

## FollowsJson

The caller's follows.

- `follows` *array of [`Follow`](#follow)*, **required** — Everything the caller follows, series first, then authors, then narrators, each by name.

## GenreFacetJson

A facet of the genre vocabulary.

Type: one of `genre`, `audience`, `form`, `theme`

## GenreRowJson

One genre row of a narrator's page.

- `name` *string*, **required** — The genre label.
- `work_ids` *array of string*, **required** — The works of `others` in it, in their order there.

## GoalBody

A goal as a patron writes it.

- `kind` *[`GoalKind`](#goalkind)*, **required** — What it counts.
- `target` *integer (int32)*, **required** — How many in a calendar year. At least 1; at most 8784.

## GoalJson

The caller's goal, and how far they are this calendar year.

- `kind` *[`GoalKind`](#goalkind)*, **required** — What it counts.
- `target` *integer (int32)*, **required** — How many they aim for. At least 0.
- `done` *integer (int64)*, **required** — How many they have: books finished, or whole hours listened. At least 0.

## GoalKind

What a yearly goal counts.

Type: one of `books`, `hours`

## GuestReservation

CPU and memory one guest may use at most: its grant's ceilings after the
node's `[plugins.jail]` limits.

- `memory_bytes` *integer (int64)*, **required** — Memory ceiling in bytes.
- `cpu_millicores` *integer (int64)*, **required** — CPU ceiling in millicores.

## HealthResponse

Liveness payload for unauthenticated `GET /health`.

- `status` *string*, **required** — Always `ok` when the process can serve HTTP.

## HeardDay

One day of the calendar.

- `day` *string (date)*, **required** — The day.
- `listened_ms` *integer (int64)*, **required** — Time heard on it, in milliseconds. At least 0.

## HeardMonth

One month of the history.

- `month` *string*, **required** — The year and month.
- `listened_ms` *integer (int64)*, **required** — Time heard in it, in milliseconds. At least 0.

## HeardName

One name of a list with what was heard of it.

- `name` *string*, **required** — The author, narrator or genre.
- `listened_ms` *integer (int64)*, **required** — Time heard, in milliseconds. A book with several authors counts in full for each. At least 0.
- `works` *integer*, **required** — How many books that was. At least 0.

## HeardOnJson

What a play session was heard on.

Type: one of `web`, `desktop`, `app`

## HeardPlaceJson

A place the caller stopped at.

- `session_id` *string*, **required** — The play session that ended there.
- `position_ms` *integer (int64)*, **required** — The place, in milliseconds on the timeline that plays now. At least 0.
- `at` *string*, **required** — RFC 3339 time they were last heard there.
- `player` *[`HeardOnJson`](#heardonjson)*, **required** — The kind of player.
- `player_name` *string*, **required** — The player's own name for itself; may be empty.

## HeardPlacesJson

`GET /api/library/editions/{id}/history` answer.

- `places` *array of [`HeardPlaceJson`](#heardplacejson)*, **required** — The places, the latest first, at most 30.

## HeldName

Something the library holds a number of books of.

- `name` *string*, **required** — The author, narrator, genre or store.
- `works` *integer (int64)*, **required** — How many books. At least 0.

## HolderJson

Who holds a listing.

Type: object

## HoldingAccessJson

Whether a holder can download or play a title now.

Type: one of `available`, `ended`

## HoldingJson

One holding of a listing.

- `id` *string*, **required** — Holding id.
- `holder` *[`HolderJson`](#holderjson)*, **required** — Who holds the listing.
- `entitlement` *[`EntitlementJson`](#entitlementjson)*, **required** — On what terms.
- `access` *[`HoldingAccessJson`](#holdingaccessjson)*, **required** — Whether the holder can download or play the title now: `ended` when the store keeps it in the holder's library but no longer lets them (a membership title that left the catalog), which acquire skips.
- `purchased_at` *string or null* — RFC 3339 purchase time, when the store reported one.
- `added_at` *string*, **required** — RFC 3339 time the holding was first recorded.

## IdentifierSchemeJson

Scheme of an edition identifier (`edition_identifiers.scheme`).

Type: one of `isbn`, `asin`, `openlibrary_edition`, `openlibrary_work`, `hardcover_book`, `hardcover_edition`, `catalog_edition`, `catalog_work`, `source_edition`, `source_work`

## IdentityProof

The daemon's proof that it holds the library's key.

- `proof` *string*, **required** — HMAC-SHA256 over the challenge, the address the daemon was reached at and its node id, as 64 lowercase hex digits.

## IdentityRequest

What a local program asks the daemon to prove itself with.

- `challenge` *string*, **required** — 32 fresh random bytes as 64 lowercase hex digits.

## ImpersonateRequest

JSON body naming the first-party user to impersonate.

- `user_id` *integer (int64)*, **required** — Target `users.id` to impersonate.

## ImpersonationStarted

JSON body after an operator session started impersonating a user.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `impersonating` *[`AuthMeImpersonating`](#authmeimpersonating)*, **required** — The user the session now acts as.

## InboxEntryJson

One inbox entry.

- `id` *string*, **required** — Notification id.
- `notification_type` *string*, **required** — Type id.
- `severity` *string*, **required** — `info`, `warning` or `critical`.
- `title` *string*, **required** — Title.
- `text` *string*, **required** — Plain-text body.
- `link_path` *string or null* — Path inside the library it links to.
- `fields` *array of [`FieldJson`](#fieldjson)*, **required** — Labelled values.
- `created_at` *string*, **required** — When it arrived (RFC 3339).
- `read_at` *string or null* — When the patron read it (RFC 3339); `null` while unread.

## InboxPage

One page of the inbox.

- `entries` *array of [`InboxEntryJson`](#inboxentryjson)*, **required** — Newest first.
- `unread` *integer (int64)*, **required** — Unread entries in the whole inbox. At least 0.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; `null` on the last page, where paging stops.

## IngressChange

`POST /api/config/ingress` body: each field is one change, applied in order
(off or on, then exposure, then accepting a reported origin).

- `activate` *string or null* — Makes this the library's active ingress: a plugin instance UUID, or a plugin key for that plugin's default instance.
- `deactivate` *boolean* — Turns ingress off; the adopted origin is kept.
- `exposure` *[`IngressExposure`](#ingressexposure) or null* — What public traffic may reach.
- `accept_reported_origin` *boolean* — Adopts the origin the active instance reported. Renaming the library breaks passkeys and sign-in redirects registered under the old name.

## IngressExposure

What public traffic from the ingress may reach.

Type: one of `branches`, `library`

## IngressStatus

`GET /api/config/ingress` and the answer to `POST /api/config/ingress`: the library's
ingress settings and what they mean now.

- `active_instance` *string or null* — The plugin instance serving the library's public address, as its UUID; `null` when ingress is off.
- `plugin_key` *string or null* — The active instance's plugin, when the instance exists.
- `exposure` *[`IngressExposure`](#ingressexposure)*, **required** — What public traffic may reach.
- `origin` *string or null* — The adopted public origin, kept while ingress is off.
- `reported_origin` *string or null* — A different origin the active instance reported, waiting for the operator to accept it.
- `public_origin` *string or null* — The origin the library serves under now: `integrations.public_origin` when set, else the ingress origin while the instance runs.
- `operator_override` *boolean*, **required** — True when `integrations.public_origin` in `config.toml` overrides the ingress origin.
- `blocked` *string or null* — Why ingress can't run now (no Owner yet, or operator auth off); `null` when it can.

## InspectBody

`POST /api/config/join/inspect` body.

- `address` *string*, **required** — The library's address (`https://owner.example`, `owner.lan:8443`).

## InspectedLibraryResponse

JSON body for `POST /api/config/join/inspect`.

- `library` *[`InspectedLibraryView`](#inspectedlibraryview)*, **required** — What the library said about itself.

## InspectedLibraryView

A library as `POST /api/config/join/inspect` saw it.

- `library_id` *string*, **required** — The library id.
- `library_name` *string*, **required** — A name to show for the library.
- `origin` *string*, **required** — Its canonical origin.
- `transport` *string*, **required** — The node API transport mode (`acme`, `proxy`, `self_signed`, `loopback`).
- `enrollment` *boolean*, **required** — Whether it lets new branches join.
- `fingerprint` *string or null* — The SPKI fingerprint to confirm (self-signed libraries only).
- `needs_fingerprint` *boolean*, **required** — Whether the operator must confirm `fingerprint` before joining.
- `library_key` *string*, **required** — The library's own identity key, which this install pins when it joins. A person can compare it with the library's Settings → Branches page.

## InstalledPluginDetail

`GET /api/config/plugins/{key}` body: the plugin and its pinned schema.

Includes every field of [`InstalledPluginSummary`](#installedpluginsummary).

- `schema` *[`PinnedSchemaSummary`](#pinnedschemasummary) or null* — The pinned settings schema; `null` until a node pins one.

## InstalledPluginsResponse

`GET /api/config/plugins` body.

- `plugins` *array of [`InstalledPluginSummary`](#installedpluginsummary)*, **required** — Every plugin with at least one installed version, by key.

## InstalledPluginSummary

One installed plugin: its active version and every installed version,
newest first.

- `plugin_key` *string*, **required** — Canonical plugin key.
- `id` *string or null* — Manifest id (display alias) of the active version, or of the newest one when none is active; `null` without versions.
- `active_version` *string or null* — Active version; `null` when the plugin is installed but not activated.
- `revision` *integer (int64) or null* — Compare-and-swap revision of the active-version pointer; `null` when nothing is active.
- `versions` *array of [`PluginVersionSummary`](#pluginversionsummary)*, **required** — Every installed version, newest first.

## InstanceConfigView

Instance document as the API renders it: values and secret *names* only.

- `revision` *integer (int64)*, **required** — Compare-and-swap revision.
- `settings` *map of string to [`SettingValue`](#settingvalue)*, **required** — Scalar settings the operator wrote.
- `secret_refs` *array of [`InstanceSecretRefV1`](#instancesecretrefv1)*, **required** — Secret refs; ciphertext stays in `encrypted_secrets`.

## InstanceSecretRefV1

A name in `encrypted_secrets`. The ciphertext is not part of the document.

- `key` *string*, **required** — Key in the `SECRETS` object delivered to the guest.
- `name` *string*, **required** — `encrypted_secrets.name` for this instance.

## IntakeAttribution

Who holds the books a drop folder ingests.

Type: one of `owner`, `subfolder`

## IntakeResponse

`GET`, `PUT` and `DELETE /api/config/plugin-instances/{id}/intake` body:
whether a storage instance is a drop folder, and its settings.

- `plugin_instance_id` *string*, **required** — The storage instance's plugin instance id.
- `revision` *integer (int64)*, **required** — Revision of the instance's `core.intake` document; `0` when none was written, so the instance is a destination.
- `intake` *[`IntakeSettings`](#intakesettings) or null* — The drop folder's settings; `null` when the instance is a destination.

## IntakeSettings

The settings of one drop folder (`core.intake`).

Every field has a default, so `{}` is a valid body only when
`attribute_to` is `subfolder`; `owner` needs a `patron`.

- `settle_seconds` *integer (int32)*, **required** — Seconds an item's files must stay unchanged before it is ingested, 5 to 86,400 (default 60). At least 5; at most 86400.
- `scan_interval_seconds` *integer (int32)*, **required** — Seconds between two full listings of the folder, 30 to 86,400 (default 300). A change feed starts a listing sooner. At least 30; at most 86400.
- `after_ingest` *[`AfterIngest`](#afteringest)*, **required** — What happens to an item once it is ingested (default `move`).
- `attribute_to` *[`IntakeAttribution`](#intakeattribution)*, **required** — Who holds the ingested books (default `owner`).
- `patron` *integer (int64) or null* — The user id that holds every book in `owner` mode; required there and refused in `subfolder` mode. At least 1.
- `ignore` *array of string*, **required** — Extra file name patterns to ignore, at most 64, each 1 to 128 bytes with no `/`: `*` matches any run of characters and `?` one character, compared without ASCII case. The built-in list always applies too ([`BUILTIN_IGNORE_PATTERNS`]). At most 64 items.
- `prune_imported_days` *integer (int32) or null* — With `after_ingest = move`, delete `_imported` day folders older than this many days, 1 to 3,650; absent keeps them. At least 1; at most 3650.

## IntakeSettingsRequest

The drop folder settings as a request body may send them: every field
may be left out and takes the default [`IntakeSettings`] names. Only the
published API schema uses it; the body is read as [`IntakeSettings`].

- `settle_seconds` *integer (int32)* — Seconds an item's files must stay unchanged before it is ingested, 5 to 86,400 (default 60). At least 5; at most 86400.
- `scan_interval_seconds` *integer (int32)* — Seconds between two full listings of the folder, 30 to 86,400 (default 300). At least 30; at most 86400.
- `after_ingest` *[`AfterIngest`](#afteringest)* — What happens to an item once it is ingested (default `move`).
- `attribute_to` *[`IntakeAttribution`](#intakeattribution)* — Who holds the ingested books (default `owner`).
- `patron` *integer (int64) or null* — The user id that holds every book in `owner` mode; required there and refused in `subfolder` mode. It must name an active user. At least 1.
- `ignore` *array of string* — Extra file name patterns to ignore, at most 64, each 1 to 128 bytes with no `/` (default none). At most 64 items.
- `prune_imported_days` *integer (int32) or null* — With `after_ingest = move`, delete `_imported` day folders older than this many days, 1 to 3,650; absent keeps them. At least 1; at most 3650.

## IntegrationLoginBody

JSON body for `POST /login/integration` (provider credential login).

- `provider` *string*, **required** — Integration plugin id (must be enabled in config).
- `username` *string*, **required** — Provider login name forwarded to `authenticate_user`.
- `password` *string*, **required** — Provider password; never logged.

## IntegrationScanRequest

Optional body for `POST /integrations/{id}/scan`.

- `force` *boolean or null* — When true, the integration rescans even if it considers itself current.

## InviteBody

`POST /api/config/join/invite` body.

- `link` *string*, **required** — The whole branch invite (`https://<library>/enroll#bcn1...`).

## InviteEnrollAnswer

`POST /api/node/v1/enroll` answer.

- `library_id` *string*, **required** — The library the node joined.
- `node_id` *string*, **required** — The node id minted for it.
- `sig` *string*, **required** — The library's Ed25519 signature over the [`crate::EnrollAnswerContext`]: this answer and the public keys it recorded. The node checks it with the key its invite names.

## InviteEnrollRequest

`POST /api/node/v1/enroll` body. Keys and the signature are base64url
without padding.

- `link_id` *string*, **required** — Link id from the token.
- `sig` *string*, **required** — Ed25519 signature over the library's key, the link id, both public keys and the version, with the key the link's secret derives. The secret itself is never sent.
- `sign_pk` *string*, **required** — Ed25519 public signing key.
- `box_pk` *string*, **required** — X25519 public box key.
- `software_version` *string* — Host's Bookclerk version.

## ItemListening

Seconds listened to one item.

- `id` *string*, **required** — The item id.
- `timeListening` *number (double)*, **required** — Seconds listened.
- `mediaMetadata` *[`BookMetadata`](#bookmetadata)*, **required** — The item's metadata.

## ItemPage

A page of items: `GET /api/libraries/{id}/items` and the like.

- `results` *array of [`LibraryItem`](#libraryitem)*, **required** — The page's items.
- `total` *integer (int64)*, **required** — Items matching the query in all. At least 0.
- `limit` *integer (int64)*, **required** — Items per page (0: no paging). At least 0.
- `page` *integer (int64)*, **required** — The page number, from 0. At least 0.
- `sortBy` *string or null* — The sort key the app sent, echoed.
- `sortDesc` *boolean*, **required** — Whether the order is reversed.
- `filterBy` *string or null* — The filter the app sent, echoed.
- `mediaType` *string*, **required** — Always [`MEDIA_TYPE_BOOK`].
- `minified` *boolean*, **required** — Whether items are minified.
- `collapseseries` *boolean*, **required** — Whether series were collapsed: never.
- `include` *string*, **required** — The include list the app sent, echoed.
- `offset` *integer (int64)*, **required** — The offset of the first result. At least 0.

## JobBookInfo

The library's book a job is about.

- `work_id` *string*, **required** — The work's id.
- `title` *string*, **required** — The work's title.

## JobInfo

Snapshot of one queued or running control-plane job.

- `id` *string*, **required** — Opaque job id returned to the client when the job is accepted.
- `kind` *[`JobKind`](#jobkind)*, **required** — What the job does.
- `status` *[`JobState`](#jobstate)*, **required** — Where the job is in its lifecycle.
- `detail` *string or null* — Optional operator-facing progress or error text.
- `progress` *string or null* — Human-readable progress string while the job is running.
- `attempt_count` *integer (int64)* — Number of times a worker has claimed this row.
- `max_attempts` *integer (int64)* — Maximum claims before a failure is terminal.
- `error_kind` *string or null* — Structured error kind when failed or cancelled.
- `created_at` *string or null* — RFC 3339 timestamp when the row was inserted.
- `finished_at` *string or null* — RFC 3339 timestamp when the row reached a terminal state.
- `error` *string or null* — Why the last attempt failed, also when `detail` shows progress.
- `account` *string or null* — Store account the job is limited to: its id or its label.
- `title_id` *string or null* — The title the job was asked for, as it was asked: a store's product id, an ASIN, an ISBN, a holding id or an edition id.
- `book` *[`JobBookInfo`](#jobbookinfo) or null* — The library's book the job is about, when it names exactly one.
- `node_id` *string or null* — The node running the job; absent for a job that is not running.
- `plugin` *string or null* — Plugin the job runs or fills from.
- `convert` *string or null* — The copy an acquire job makes from the stored book instead of downloading it: a format and a quality.
- `copies_only` *boolean* — True for an acquire job that downloads nothing and only gives destinations the stored books they lack.
- `pdf_only` *boolean* — True for an acquire job that fetches only the companion PDF.
- `superseded` *boolean* — True for a failed job whose work was asked for again later, so this failure needs nobody any more.
- `retry` *[`JobRetry`](#jobretry) or null* — How to ask for a failed scan or acquire again; absent for a job that cannot be repeated this way.

## JobKind

Kind of durable daemon work stored in the `jobs` table.

Type: one of `scan`, `acquire`, `listen_sync`, `integration_scan`, `plugin_copy`, `plugin_scheduled`, `discover_candidates`, `discover_feed`, `discover_request_queue`, `intake_drain`, `catalog_fill`, `follow_check`, `discover_embed`, `cache_sweep`, `search_index_rebuild`, `library_index_rebuild`, `branch_request`, `ingest_batch`, `notify_send`, `chapter_align`, `file_probe`, `file_fingerprint`, `transcribe`, `edition_lookup`, `passage_lookup`, `person_lookup`, `personal_sync`, `edition_match`, `invalid`

## JobRetry

What to send to repeat a failed job. The fields besides `action` are the
route's own request fields.

- `action` *[`JobRetryAction`](#jobretryaction)*, **required** — Which route to send it to.
- `account` *string or null* — Limit to this store account.
- `plugin_instance_id` *string or null* — The deployed plugin instance the job was pinned to.
- `titles` *array of string* — Title ids to acquire; empty for a scan or an acquire of everything.
- `force` *boolean* — Re-download titles already acquired.
- `pdf_only` *boolean* — Fetch only the companion PDF.

## JobRetryAction

The route that repeats a failed job.

Type: one of `scan`, `acquire`

## JobState

Lifecycle state of a durable job row.

Type: one of `pending`, `running`, `succeeded`, `failed`, `cancelled`

## JobStatusEntry

One job's state in [`Body::JobStatuses`].

- `id` *string*, **required** — Job id.
- `kind` *string*, **required** — Job kind (`scan`, `acquire`, ...).
- `state` *string*, **required** — `pending`, `running`, `succeeded`, `failed`, or `cancelled`.
- `progress` *string or null* — Progress or result text.
- `error_kind` *string or null* — Structured error kind when it failed or was cancelled.
- `error_message` *string or null* — Error text when it failed or was cancelled.

## JoinCompleted

JSON body once a join completed: as a branch, or as a shared branch.

Type: [`BranchJoined`](#branchjoined) or [`SharedBranchJoined`](#sharedbranchjoined)

## JoinConflict

A `409` from a join step: the handler's error, or an origin mismatch that names the address to join with; the route's examples name each.

Type: [`ErrorDetail`](#errordetail) or [`OriginMismatch`](#originmismatch)

## JoinStarted

JSON body for `POST /api/config/join/start`.

- `authorize_url` *string*, **required** — The library's sign-in URL to open in the browser.
- `library` *[`InspectedLibraryView`](#inspectedlibraryview)*, **required** — What the library said about itself.
- `branch_name` *string*, **required** — The name this install asked to join as.
- `shared_branch_offered` *boolean*, **required** — Whether joining as a shared branch was offered.
- `expires_in_secs` *integer (int64)*, **required** — Seconds the pending sign-in stays valid. At least 0.

## JoinStatus

JSON body for `GET /api/config/join`.

- `fresh` *boolean*, **required** — Whether this install has no users, no libraries and no library cards yet.
- `has_owner` *boolean*, **required** — Whether an Owner (or legacy administrator) exists here.
- `shared_branch_eligible` *boolean*, **required** — Whether this install could still join a library as a shared branch.
- `shared_branch_problem` *string or null* — Why it cannot join as a shared branch, when it cannot.
- `default_branch_name` *string*, **required** — The name a join is offered under by default (this machine's name).
- `links` *array of [`LibraryLinkView`](#librarylinkview)*, **required** — Every library this install is a branch of, with whether its client runs.

## JwksDocument

`GET /oidc/jwks`: the public keys that check this library's tokens.

- `keys` *array of [`PublicSigningKey`](#publicsigningkey)*, **required** — The keys; the token's `kid` header names the one it was signed with.

## KnownFor

What the books of a series or person are known for, best first.

- `genres` *array of [`KnownLabel`](#knownlabel)*, **required** — Genres, at most 4.
- `themes` *array of [`KnownLabel`](#knownlabel)*, **required** — Themes, at most 6.

## KnownLabel

A genre or theme the books of a series or person are known for.

- `id` *string or null* — The genre concept's id, which `genre` of `GET /api/library/works` takes; absent for a theme read from the books' descriptions.
- `label` *string*, **required** — The name shown.
- `work_ids` *array of string*, **required** — The works of the series or person that carry it.

## LameConfig

LAME encoder tuning (classic `Lame*` settings).

- `target` *string* — `LameTarget`: `quality`, `bitrate`, `constant`, etc. Default `"quality"`.
- `vbr_quality` *integer (int32)* — `LameVBRQuality` (0–9, lower = better). At least 0; default `2`.
- `bitrate_kbps` *integer (int32)* — `LameBitrate` in kbps when target is bitrate/constant. At least 0; default `128`.
- `mode` *string* — `LameMode`: `default`, `mono`, `stereo`. Default `"default"`.
- `downsample_mono` *boolean* — `LameDownsampleMono`. Default `false`.
- `constant_bitrate` *boolean* — `LameConstantBitrate`. Default `false`.

## LanguageGroupJson

The books of a person page in one language the caller does not read.

- `language` *string*, **required** — Normalized language code.
- `work_ids` *array of string*, **required** — The works in it, each one of `held` or `others`, by id.

## LanguageMoveJson

Where a session's listener was in another language.

- `language` *string or null* — The language the stored position was measured in; null when it is unknown (recorded before languages were kept, on a default stream that names none), and the session then starts at the beginning.
- `position_ms` *integer (int64)*, **required** — The stored position, on that language's timeline. At least 0.
- `mapped` *boolean*, **required** — True when `position_ms` of the session is the same point of the same chapter; false when the two languages' chapters could not be matched and the session starts at the beginning.

## LeaseView

A library lease as the status page shows it.

- `name` *string*, **required** — Lease name.
- `holder` *string*, **required** — Holder (a node id).
- `token` *integer (int64)*, **required** — Fencing token; a new holder always gets a larger one.
- `held` *boolean*, **required** — True while the lease has not expired.
- `expires_at_ms` *integer (int64)*, **required** — Expiry in Unix milliseconds.

## LeaveBody

`POST /api/config/join/leave` body.

- `library_id` *string*, **required** — The library (parent library id) to leave.

## LeaveStarted

JSON body once leaving a library started.

- `library` *[`LibraryLinkView`](#librarylinkview)*, **required** — The link, now `left`.
- `owner_notified` *boolean*, **required** — Whether the library was told (otherwise it notices the missed heartbeats).

## LeftBranch

The branch a card sign-in left.

- `owner_notified` *boolean*, **required** — Whether the library accepted the leave notice. False when it could not be told: the branch then stays in its list until it is removed there.

## LengthJson

Books of about one length.

- `from_hours` *integer (int64)*, **required** — The hours the shortest of them has, included. At least 0.
- `to_hours` *integer (int64) or null* — The hours they are all shorter than; absent for the longest group. At least 0.
- `works` *integer*, **required** — How many books. At least 0.

## Libraries

`GET /api/libraries`.

- `libraries` *array of [`Library`](#library)*, **required** — The libraries the patron may open.

## Library

One library an app can open.

- `id` *string*, **required** — The library id ([`crate::ids::WHOLE_LIBRARY_ID`] for the whole library).
- `name` *string*, **required** — The library's name.
- `folders` *array of object*, **required** — Folders on disk: none are shown.
- `displayOrder` *integer (int32)*, **required** — The library's place in the list, from 1. At least 0.
- `icon` *string*, **required** — The icon apps show (`audiobookshelf` names a book stack).
- `mediaType` *string*, **required** — Always [`MEDIA_TYPE_BOOK`].
- `provider` *string*, **required** — The metadata provider apps show: none.
- `settings` *[`LibrarySettings`](#librarysettings)*, **required** — Display settings.
- `lastScan` *integer (int64) or null* — Always null.
- `lastScanVersion` *string or null* — Always null.
- `createdAt` *integer (int64)*, **required** — When the library was made, in epoch milliseconds.
- `lastUpdate` *integer (int64)*, **required** — When it last changed, in epoch milliseconds.

## LibraryAnswer

`GET /player/api/libraries/{id}` answer: the library, with its filter
values when asked for (`include=filterdata`).

Type: [`LibraryWithFilterData`](#librarywithfilterdata) or [`Library`](#library)

## LibraryCollection

One collection: a name and the storage key prefixes whose files belong
to it.

- `name` *string*, **required** — The name people see and scope rules match, 1 to 64 bytes, distinct ignoring case.
- `prefixes` *array of string*, **required** — Storage key prefixes, 1 to 8, each a folder relative to the destination's root (no leading `/`); a closing `/` is added when missing, so `kids` matches `kids/…` but not `kidsbooks/…`. At most 8 items.

## LibraryCollections

The library's collections: the `core.collections` document and the
body of `PUT /api/library/collections`.

- `collections` *array of [`LibraryCollection`](#librarycollection)*, **required** — The collections, at most 32, in the order shown. At most 32 items.

## LibraryConsentsResponse

JSON body for `GET /api/config/library-consents`.

- `libraries` *array of [`LibraryLinkView`](#librarylinkview)*, **required** — Every library this install is a branch of.
- `consents` *array of [`RemoteConsentView`](#remoteconsentview)*, **required** — Every plugin request from those libraries, pending or answered.

## LibraryCopy

How the library holds a catalog search hit.

Type: one of `this_edition`, `other_edition`

## LibraryFile

A file of an item, in the expanded item's `libraryFiles`.

- `ino` *string*, **required** — The file's `ino` ([`crate::ids::file_ino`]).
- `metadata` *[`FileMetadata`](#filemetadata)*, **required** — The file's name, size and times.
- `addedAt` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When the file was stored, in epoch milliseconds.
- `fileType` *string*, **required** — Always `audio`.

## LibraryHoldings

Answer of `GET /api/stats/library`.

- `books` *integer*, **required** — How many books the library holds. At least 0.
- `minutes` *integer (int64)*, **required** — Minutes of audio in them: each counts its longest recording once. At least 0.
- `added_lately` *integer*, **required** — How many were added in the last 30 days. At least 0.
- `authors` *integer*, **required** — How many authors wrote them. At least 0.
- `narrators` *integer*, **required** — How many narrators read them. At least 0.
- `series` *integer*, **required** — How many series they are from. At least 0.
- `added` *array of [`AddedMonth`](#addedmonth)*, **required** — Books added in each of the last 12 months, this one last.
- `genres` *array of [`HeldName`](#heldname)*, **required** — The broad genres with the most books. A book can be in several.
- `decades` *array of [`DecadeJson`](#decadejson)*, **required** — When the books came out, by decade, in order. Books whose date no source gave are left out, and so are the decades without any.
- `lengths` *array of [`LengthJson`](#lengthjson)*, **required** — How long the books are. Books of unknown length are left out.
- `top_authors` *array of [`HeldName`](#heldname)*, **required** — The authors with the most books.
- `top_narrators` *array of [`HeldName`](#heldname)*, **required** — The narrators with the most books.
- `sources` *array of [`HeldName`](#heldname)*, **required** — The stores the books came from, by plugin id, the most books first.
- `longest` *array of string*, **required** — The longest books, the longest first.
- `newest` *array of string*, **required** — The books added last, the newest first.
- `open_series` *array of [`OpenSeriesJson`](#openseriesjson)*, **required** — Series to finish: those that lack the fewest books first.
- `readers` *[`ReadersJson`](#readersjson) or null* — What patrons played and liked of it. Absent while the library or the caller hides patrons' listening, and for the operator.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The works named above, each once.

## LibraryItem

An item: an edition with a stored copy.

- `id` *string*, **required** — The item id: the edition id.
- `ino` *string*, **required** — The item's inode as apps expect one: the edition id again.
- `oldLibraryItemId` *string or null* — Always null.
- `libraryId` *string*, **required** — The library the item is listed in.
- `folderId` *string*, **required** — The folder id: the library id.
- `path` *string*, **required** — A display path: the title.
- `relPath` *string*, **required** — A display path: the title.
- `isFile` *boolean*, **required** — Always false: an item is a folder of tracks.
- `mtimeMs` *integer (int64)*, **required** — When the copy last changed, in epoch milliseconds.
- `ctimeMs` *integer (int64)*, **required** — When the copy was stored, in epoch milliseconds.
- `birthtimeMs` *integer (int64)*, **required** — When the copy was stored, in epoch milliseconds.
- `addedAt` *integer (int64)*, **required** — When the item joined the library, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When its record last changed, in epoch milliseconds.
- `isMissing` *boolean*, **required** — Always false.
- `isInvalid` *boolean*, **required** — Always false.
- `mediaType` *string*, **required** — Always [`MEDIA_TYPE_BOOK`].
- `media` *[`BookMedia`](#bookmedia)*, **required** — The book.
- `numFiles` *integer (int64)*, **required** — Files in the item. At least 0.
- `size` *integer (int64)*, **required** — Bytes in all its files. At least 0.
- `libraryFiles` *array of [`LibraryFile`](#libraryfile) or null* — The item's files, when the item is fetched expanded.
- `userMediaProgress` *[`MediaProgress`](#mediaprogress) or null* — The patron's progress, when the app asked for it.
- `seriesSequence` *string or null* — The item's place in a series, on a series' book list.

## LibraryItems

`{ "libraryItems": [...] }`: in-progress items and batch reads.

- `libraryItems` *array of [`LibraryItem`](#libraryitem)*, **required** — The items.

## LibraryJobsBody

`POST /api/config/libraries/{library_id}/jobs` body.

- `job_ids` *array of string*, **required** — Job ids on the library.

## LibraryJobsResponse

JSON body for `POST /api/config/libraries/{library_id}/jobs`.

- `jobs` *array of [`JobStatusEntry`](#jobstatusentry)*, **required** — The owner's state of each job this install may see, in request order.

## LibraryLayout

How a person's Library shows its titles.

Type: one of `shelves`, `covers`, `list`

## LibraryLinkCodes

`GET /api/plugins/link-codes` answer.

- `offers` *array of [`LinkCodeOffer`](#linkcodeoffer)*, **required** — Plugins that take the library's code now, by their keys.

## LibraryLinkView

A library this install is a branch of: ids, origin and state, never key material.

- `library_id` *string*, **required** — The library id.
- `owner_origin` *string*, **required** — The library's canonical origin.
- `node_id` *string*, **required** — The node id the library minted for this install.
- `pinned` *boolean*, **required** — Whether the link pins the library's self-signed certificate.
- `library_key` *string or null* — The library's own identity key, pinned when this install joined; `null` when the stored one can't be read, and the link then does not connect.
- `state` *string*, **required** — `active`, `revoked`, or `left`.
- `enrolled_at` *string*, **required** — RFC 3339 enrollment time.
- `share_books` *boolean*, **required** — "Share this branch's books with the library".
- `include_branches` *boolean*, **required** — "Include books from my own branches".
- `work_for_members` *boolean*, **required** — "Download for other members of the library": this install takes the library's work for its other members too, not only its owner's (off by default).
- `keep_member_copies` *boolean*, **required** — "Keep copies of other members' books": a book acquired here for another member is also written to this install's own destinations (off by default).
- `max_jobs` *integer or null* — The most jobs this install runs for the library at once, as its operator set it; `null` gives the library an equal share of the machine. At least 0; at most 16.
- `job_share` *integer or null* — How many jobs the library may have running here now: its share of the machine after this install's own work, within `max_jobs`. Only the listing and sharing routes report it, and only while the link's client runs. At least 0.
- `list_members_books` *boolean*, **required** — "List my members' books to the library": the library's catalog lookups are answered with members' books (except those who opted out) as well as the owner's.
- `keep_copies` *boolean*, **required** — "Keep copies on this computer": the branch takes the library's copies of its person's books into its own storage. The branch takes the library's work and shows its books whether or not this is on.
- `running` *boolean or null* — Whether this install's client for the link is running now; only the join routes report it.

## LibraryPrior

Whether the library's shelves may stand in for a patron's taste while
they have few books of their own.

Type: one of `on`, `off`

## LibraryScanBody

`POST /api/config/libraries/{library_id}/scan` body.

- `account` *string or null* — Scan only this store account of the library.
- `plugin_instance_id` *string or null* — Pin every planned job to this owner plugin instance.

## LibraryScanPlanned

JSON body after the owner library queued a scan for this install.

- `library_id` *string*, **required** — The parent library's id.
- `created` *array of string*, **required** — Ids of the jobs the owner created.
- `duplicates` *array of string*, **required** — Ids of jobs that were already pending or running.
- `queue_full` *integer (int64)*, **required** — Planned jobs the owner's queue had no room for. At least 0.

## LibrarySettings

A library's display settings.

- `coverAspectRatio` *integer (int32)*, **required** — 1 for square covers, 2 for the 1.6:1 book shape: square. At least 0.
- `disableWatcher` *boolean*, **required** — Always true: the library is not a watched folder.
- `audiobooksOnly` *boolean*, **required** — Always true: audiobooks only.
- `hideSingleBookSeries` *boolean*, **required** — Whether one-book series are hidden from the series list: no.
- `onlyShowLaterBooksInContinueSeries` *boolean*, **required** — Whether continue series skips earlier books: no.
- `epubsAllowScriptedContent` *boolean*, **required** — Always false.
- `markAsFinishedPercentComplete` *number (double) or null* — An item counts as finished at this share listened, in percent.
- `markAsFinishedTimeRemaining` *number (double)*, **required** — An item counts as finished with this many seconds left.

## LibraryStats

`GET /api/libraries/{id}/stats`.

- `totalItems` *integer (int64)*, **required** — Items. At least 0.
- `totalAuthors` *integer (int64)*, **required** — Authors. At least 0.
- `totalGenres` *integer (int64)*, **required** — Genres. At least 0.
- `totalDuration` *number (double)*, **required** — Seconds of audio in all.
- `numAudioTracks` *integer (int64)*, **required** — Audio tracks in all. At least 0.
- `totalSize` *integer (int64)*, **required** — Bytes in all: not counted. At least 0.

## LibraryStatusResponse

`GET /api/library-status` body.

- `library` *[`LibrarySummary`](#librarysummary)*, **required** — Library-wide counters.
- `node_id` *string*, **required** — Id of the node that answered.
- `nodes` *array of [`NodeView`](#nodeview)*, **required** — The nodes the caller administers.
- `capabilities` *[`NodeCapabilities`](#nodecapabilities)*, **required** — What the caller may do with them.

## LibrarySummary

Library-wide counters every node administrator may see.

- `nodes` *integer*, **required** — Nodes in the library's node list. At least 0.
- `live` *integer*, **required** — Nodes whose last heartbeat is recent enough. At least 0.
- `drained` *integer*, **required** — Live nodes an operator drained. At least 0.
- `branch_nodes` *integer*, **required** — Enrolled hosts (nodes with their own database). At least 0.
- `cpu_budget_millicores` *integer (int64)*, **required** — CPU the scheduler may commit across live nodes, in millicores.
- `cpu_reserved_millicores` *integer (int64)*, **required** — CPU the running guests' ceilings add up to, in millicores.
- `memory_budget_bytes` *integer (int64)*, **required** — Memory the scheduler may commit across live nodes, in bytes.
- `memory_reserved_bytes` *integer (int64)*, **required** — Memory the running guests' ceilings add up to, in bytes.
- `running_guests` *integer (int64)*, **required** — Guests running across live nodes.
- `active_jobs` *integer (int64)*, **required** — Jobs queued or running.
- `deliveries` *[`DeliveryBacklog`](#deliverybacklog)*, **required** — Event delivery backlog.
- `leases` *array of [`LeaseView`](#leaseview)*, **required** — Every library lease, held or expired.
- `schema` *[`SchemaStateView`](#schemastateview)*, **required** — The database schema against this binary.

## LibraryWithFilterData

`GET /api/libraries/{id}?include=filterdata`.

- `filterdata` *[`FilterData`](#filterdata)*, **required** — The filter values.
- `issues` *integer (int64)*, **required** — Items with problems: none are reported. At least 0.
- `numUserPlaylists` *integer (int64)*, **required** — The patron's playlists in the library: none. At least 0.
- `library` *[`Library`](#library)*, **required** — The library.

## LinkCallbackBody

`POST /api/me/linked-libraries/callback` body.

- `code` *string* — The code from the library.
- `state` *string* — The `state` it came back with.
- `error` *string or null* — The library's `error` (`access_denied`), when it sent one.

## LinkCodeBody

Which plugin a code is for.

- `plugin_key` *string*, **required** — The plugin's key, as listed.

## LinkCodeOffer

A plugin that takes link codes now.

- `plugin_key` *string*, **required** — Provenance-qualified key of the plugin, sent back to make a code.
- `plugin_name` *string*, **required** — The plugin's name.
- `name` *string*, **required** — What a code connects, in the plugin's words.
- `hint` *string*, **required** — Where to type the code, in the plugin's words.

## LinkCodeView

A link code just made.

- `code` *string*, **required** — The code. Whoever types it first uses it, so it is shown to the person who asked and nowhere else.
- `expires_at` *string*, **required** — When it stops working (RFC 3339): ten minutes after it was made, or once it is used or replaced.

## LinkedIdentitiesResponse

JSON body for `GET /api/auth/oidc/identities`.

- `identities` *array of [`LinkedIdentity`](#linkedidentity)*, **required** — Every sign-in identity linked to the caller's user, the local one included.

## LinkedIdentity

One sign-in identity linked to a user.

- `provider` *string*, **required** — Identity-broker id (`local`, `oidc:google`, …).
- `external_user_id` *string*, **required** — Provider-stable subject.
- `label` *string or null* — Operator-facing label, when the provider supplied one.

## LinkedLibraries

JSON body for `GET /api/me/linked-libraries`.

- `libraries` *array of [`LinkedLibraryView`](#linkedlibraryview)*, **required** — The libraries this branch joined, by id.

## LinkedLibraryState

Whether a patron's state follows them to one library.

Type: one of `linked`, `signed_out`, `not_linked`, `this_branch`

## LinkedLibraryView

One library this branch joined, as the patron's list shows it.

- `library_id` *string*, **required** — The library id.
- `name` *string*, **required** — What this branch calls the library (the host of its address).
- `state` *[`LinkedLibraryState`](#linkedlibrarystate)*, **required** — Whether the patron's state follows them there.
- `display_name` *string or null* — The patron's display name on the library, once linked.
- `linked_at` *string or null* — RFC 3339 time of the link, once linked.

## LinkStartBody

`POST /api/me/linked-libraries/start` body.

- `library_id` *string*, **required** — A library this branch joined.

## LinkStarted

JSON body for `POST /api/me/linked-libraries/start`.

- `authorize_url` *string*, **required** — The library's sign-in URL to open in the browser.
- `expires_in_secs` *integer (int64)*, **required** — Seconds the pending link stays valid. At least 0.

## LinkTokenBody

The token of a link address, from the page's fragment.

- `token` *string*, **required** — What follows `#` in the address.

## ListenEvent

One of the latest listens.

- `user_id` *integer (int64)*, **required** — The patron.
- `kind` *[`ListenKind`](#listenkind)*, **required** — What they did.
- `work_id` *string*, **required** — The book.
- `at` *string (date-time)*, **required** — When, to the quarter hour (RFC 3339). With a `day` it only puts the event in order: the last they heard of the book that day, or the start of the day.
- `day` *string (date) or null* — The day by the patron's own calendar, when no more than that is known: they finished the book where the library did not see it.

## ListeningGoal

A patron's goal for a calendar year.

- `kind` *[`GoalKind`](#goalkind)*, **required** — What it counts.
- `target` *integer (int32)*, **required** — How many, from 1 to [`MAX_GOAL_TARGET`]. At least 1; at most 8784.

## ListeningStats

`GET /api/me/listening-stats`.

- `totalTime` *number (double)*, **required** — Seconds listened in all.
- `items` *map of string to [`ItemListening`](#itemlistening)*, **required** — Seconds listened per item, by item id.
- `days` *map of string to number (double)*, **required** — Seconds listened per day, by `YYYY-MM-DD`.
- `dayOfWeek` *map of string to number (double)*, **required** — Seconds listened per weekday, by English weekday name.
- `today` *number (double)*, **required** — Seconds listened today.
- `recentSessions` *array of [`PlaybackSession`](#playbacksession)*, **required** — The most recent sessions.

## ListenKind

What somebody did with a book.

Type: one of `started`, `halfway`, `finished`, `reviewed`

## ListingJson

One store listing of an edition.

- `id` *string*, **required** — Listing id.
- `plugin_key` *string*, **required** — The storefront plugin that lists it.
- `store` *string or null* — The id of the deployed storefront whose plugin is `plugin_key` (what store names and icons are looked up by), when one is deployed on this node; a plugin installed from a path has a key that is not its id.
- `marketplace` *string*, **required** — Store marketplace; empty when the store has one.
- `product_id` *string*, **required** — The store's product id.
- `url` *string or null* — The product page, when known.
- `holdings` *array of [`HoldingJson`](#holdingjson)*, **required** — The listing's holdings.

## LocalSessionBody

`POST /player/api/session/local`: a stretch of listening the app made
offline.

- `id` *string*, **required** — The app's own id for the session.
- `libraryItemId` *string*, **required** — The item.
- `currentTime` *number (double)*, **required** — The position, in seconds.
- `timeListening` *number (double) or null* — Seconds listened in the session.
- `duration` *number (double) or null* — The runtime the app measured, in seconds.
- `updatedAt` *integer (int64) or null* — When the app last updated the session, in epoch milliseconds.
- `startedAt` *integer (int64) or null* — When the session began, in epoch milliseconds: where its time is placed in the patron's listening stats. Left out, the time counts back from `updatedAt`.

## LocalSessionsBody

`POST /player/api/session/local-all`: several offline sessions.

- `sessions` *array of [`LocalSessionBody`](#localsessionbody)*, **required** — The sessions; each is answered on its own.

## LoginBegin

Whom a passkey sign-in is for: a named account, or nobody yet.

- `login` *string or null* — Login name or email of the account whose passkeys may answer. Absent or `null` lets any discoverable passkey of this library answer, and the one that does names the account.

## LoginBody

`POST /player/login`: a sign-in with a player password.

- `username` *string*, **required** — The patron's sign-in name or email address.
- `password` *string*, **required** — A player password from Account settings; the account password is never accepted.

## LoginRequest

JSON body for `POST /api/auth/login` (operator token).

- `token` *string*, **required** — Operator token from the client; compared in constant time and never persisted.

## LoginResponse

JSON body after a successful operator token login.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `role` *string*, **required** — Issued role (`operator` for token login).
- `default_view` *string*, **required** — Post-login SPA landing view from operator preferences (`discover` on lookup failure).

## LoginThrottled

JSON body of a 429 after too many failed sign-in attempts from one client.

- `error` *string*, **required** — Always `too_many_requests`.
- `message` *string*, **required** — Caller-facing explanation naming the wait.
- `status` *integer (int32)*, **required** — Always 429 (duplicates the response status for clients). At least 0.
- `retry_after_secs` *integer (int64)*, **required** — Seconds until this client may try again; the same value as `Retry-After`. At least 0.

## LoginVerify

TOTP code plus the challenge id from password login.

- `challenge_id` *string*, **required** — Server-issued challenge id (5-minute TTL, single use).
- `code` *string*, **required** — Six-digit authenticator code.

## LogLevel

A log severity, least to most severe.

Type: one of `trace`, `debug`, `info`, `warn`, `error`

## LogsSettings

The logs signal: invocation logs, custom logs and errors.

- `enabled` *boolean* — Whether logs are recorded at all.
- `head_sampling_rate` *number (double) or null* — Share of units of work whose logs are kept; the top-level rate when absent. Decided once per unit of work, so a kept invocation keeps every one of its logs.
- `invocation_logs` *boolean* — Whether each finished unit of work (a web request, a job, an event delivery, a scheduled pass, a plugin call) writes one invocation log with its outcome and duration.
- `level` *[`LogLevel`](#loglevel)* — Least severe level sent.
- `targets` *array of string* — Per-target overrides of `level`, each `target=level` (for example `bookclerk_library::jobs=debug`); the longest matching target prefix wins.
- `persist` *boolean* — Keep logs in the local store when one is deployed.
- `destinations` *array of string* — Destination names that receive logs.

## LovedJson

A book patrons rated.

- `work_id` *string*, **required** — The book.
- `rating` *number (double)*, **required** — The mean of the ratings, up to 5.
- `ratings` *integer*, **required** — How many patrons rated it. At least 0.

## ManifestFile

One file of a `POST /api/uploads` manifest, as sent.

- `path` *string*, **required** — Relative path, folders kept (`Book/01 Chapter.mp3`); `\` reads as `/`. Refused when absolute, when it climbs out with `..`, or when it is too long or too deep.
- `size` *integer (int64)*, **required** — Size in bytes. At least 0.
- `sha256` *string or null* — Lower-case hex SHA-256 of the file, checked before it is stored.

## MasterKeyStatus

`GET /api/config/master-key` and the `PUT` answer.

- `store` *[`MasterKeyStore`](#masterkeystore)*, **required** — Where the key lives.
- `recovery_copy` *[`RecoveryCopyAnswer`](#recoverycopyanswer)*, **required** — What the operator recorded about a recovery copy of this key. A record for an earlier key (since restored or replaced) reads as `unrecorded`.
- `recorded_at` *string or null* — When that was recorded (RFC 3339, UTC); absent when `unrecorded`.
- `needs_recovery_copy` *boolean*, **required** — Whether the web app should remind the operator to save a copy: the key is in the OS keychain or sealed with `systemd-creds` (so backups of the files directory don't include it) and no copy was recorded as saved.
- `recovery_copy_needs` *[`RecoveryCopyNeeds`](#recoverycopyneeds)*, **required** — What `POST …/recovery-copy` needs beside the operator's sign-in, seen from this caller.

## MasterKeyStore

Where this install keeps its key.

Type: one of `file`, `password_file`, `keychain`, `systemd_creds`

## MatchesRequest

Body of `POST /api/discover/taste/matches`: the books of a list whose
match with the caller's taste is asked for, each as a radar names one.

- `books` *array of [`RadarRequest`](#radarrequest)*, **required** — At most 48 books, answered in this order. One that names neither a work nor a title, or whose text is too long for a radar, has no known match; the others are still answered.

## MatchPercent

How well a book goes with a person's taste, as the percent shown beside
it: 0 to 100.

Absent wherever the match is not known (no taste yet, no embedding
model, a book that has no vector). Unknown is never 0.

Type: integer (int32)

Constraints: at least 0; at most 100

## MeaningState

Whether a way of reading the library by meaning can be used now.

Type: one of `ready`, `no_model`, `embedding`

## MeaningStatus

Answer of `GET /api/library/works/meaning`.

- `search` *[`MeaningState`](#meaningstate)*, **required** — Whether a search (`q`) also finds works by what they are about on this node; until it does, a search goes by its words.
- `similar` *[`MeaningState`](#meaningstate)*, **required** — Whether `GET /api/library/works/{id}/similar` lists works.

## MediaCapabilitiesJson

The codecs, containers and encodings this build's media worker handles.

- `decodes` *array of string*, **required** — Audio codecs the worker decodes (`aac`, `alac`, `flac`, `mp3`, `opus`, `vorbis` and `eac3`).
- `reads` *array of string*, **required** — Media types of files the worker opens, compared without case or parameters.
- `encodes` *array of [`OutputEncodingJson`](#outputencodingjson)*, **required** — Encodings the worker writes.

## MediaKindJson

Carrier of an edition (`editions.media_kind`).

Type: one of `audio`, `ebook`, `print`

## MediaProgress

The patron's progress on one item.

- `id` *string*, **required** — The progress id: the item id (one record per patron and item).
- `userId` *string*, **required** — The patron's id.
- `libraryItemId` *string*, **required** — The item id.
- `episodeId` *string or null* — Always null.
- `mediaItemId` *string*, **required** — The media id: the item id.
- `mediaItemType` *string*, **required** — Always `book`.
- `duration` *number (double)*, **required** — The book's length in seconds, as last reported.
- `progress` *number (double)*, **required** — The share listened, from 0 to 1.
- `currentTime` *number (double)*, **required** — Where the patron is, in seconds.
- `isFinished` *boolean*, **required** — Whether the patron finished it.
- `hideFromContinueListening` *boolean*, **required** — Whether it is hidden from continue listening.
- `ebookLocation` *string or null* — Always null.
- `ebookProgress` *number (double) or null* — Always null.
- `lastUpdate` *integer (int64)*, **required** — When the progress last changed, in epoch milliseconds.
- `startedAt` *integer (int64)*, **required** — When the patron started, in epoch milliseconds.
- `finishedAt` *integer (int64) or null* — When the patron finished, in epoch milliseconds.

## MemberControls

A value for each control: the library's default, or what applies to
one user.

- `link_accounts` *boolean* — May connect store accounts ([`MemberControl::LinkAccounts`]).
- `download` *boolean* — May take copies of the library's files ([`MemberControl::Download`]).
- `edit_metadata` *boolean* — May change metadata ([`MemberControl::EditMetadata`]).
- `upload` *boolean* — May upload books ([`MemberControl::Upload`]); off unless set.
- `request_books` *boolean* — May ask branches for books ([`MemberControl::RequestBooks`]).
- `see_prices` *boolean* — May see prices and store links ([`MemberControl::SeePrices`]).

## MembersBooksBody

`PUT /api/config/branches/members-books` body: a branch, and whether
this library acquires all of its members' books.

- `node_id` *string*, **required** — The branch's node id, as Settings → Branches lists it.
- `acquire` *boolean*, **required** — "Acquire all of this branch's members' books".

## MeResponse

JSON body for `GET /me`.

- `provider` *string*, **required** — Identity provider id (`local` or an integration plugin id).
- `external_user_id` *string*, **required** — Provider-scoped user id stored on the portal identity row.
- `label` *string or null* — Optional display label from the identity row.

## MetaTags

The tags read from an audio file, as apps read them: always empty until
the stored media probe reads tags, so it serializes as `{}`.

Type: object

## MetricsDestination

One entry of `metrics.destinations`.

Type: string or object

## MetricsSettings

The metrics signal: built-in metrics collected every interval.

Metrics have no head sampling: an aggregate costs the same however busy
the library is.

- `enabled` *boolean* — Whether metrics are recorded at all.
- `interval` *integer (int32)* — Seconds between two collections, 10 to 3600. At least 0.
- `built_in` *boolean* — Whether the host's built-in metrics are recorded.
- `datasets` *boolean* — Whether data points plugins write to their `[[metrics.datasets]]` bindings become metrics.
- `persist` *boolean* — Keep metrics in the local store when one is deployed.
- `destinations` *array of [`MetricsDestination`](#metricsdestination)* — Destinations that receive metrics: a bare name (cumulative temporality) or an object choosing the temporality.

## MfaPolicy

The host-wide second-factor policy.

- `require_second_factor` *boolean*, **required** — Whether every password sign-in must be followed by a passkey or authenticator code.

## MfaPolicyPut

PUT body for the host-wide second-factor policy.

- `require_second_factor` *boolean*, **required** — When true, password login requires TOTP or the user must use a passkey.

## MissingFileAction

What happens to a stored copy whose file disappears from its destination
outside Bookclerk (noticed by the destination's change feed or listing).

Type: one of `mark_missing`, `restore`

## MissingPrice

What the books a patron is missing from a series cost together.

- `total_cents` *integer (int64)*, **required** — The sum of each priced book's cheapest price, in minor units of `currency`.
- `currency` *string*, **required** — ISO 4217 currency of `total_cents`.
- `source` *string or null* — The store every priced book's cheapest price is from; absent when they come from more than one.
- `priced` *integer*, **required** — Books the sum covers. At least 0.
- `unpriced` *integer*, **required** — Missing books with no current price (or one in another currency), left out of the sum. At least 0.

## ModelInstallState

Where one offered model stands on the answering node.

Type: one of `not_installed`, `checking`, `downloading`, `waiting`, `downloads_off`, `installed`

## MostPlayed

A book several patrons played this year.

- `work_id` *string*, **required** — The book.
- `patrons` *integer*, **required** — How many patrons. At least 0.

## MultiDestinationMode

Behavior when some output destinations already have a title and others do not.

Type: one of `sync_missing`, `refetch_missing`, `refetch_all`

## MyStats

Answer of `GET /api/stats/me`.

- `span` *[`SpanJson`](#spanjson)*, **required** — The days the totals are over.
- `listened_ms` *integer (int64)*, **required** — Time heard, in milliseconds. At least 0.
- `listened_before_ms` *integer (int64) or null* — The same over the stretch before: as many days, or the same days of last year. Absent for the whole history. At least 0.
- `finished` *integer*, **required** — How many books they finished. At least 0.
- `finished_before` *integer or null* — The same over the stretch before. At least 0.
- `days` *integer (int32)*, **required** — How many days the period has had so far. At least 0.
- `days_listened` *integer*, **required** — On how many of them they listened for a minute or more. At least 0.
- `current_run` *[`RunJson`](#runjson) or null* — Days in a row up to today, or up to yesterday while today has none.
- `calendar` *array of [`HeardDay`](#heardday)*, **required** — The days of the last 53 weeks with listening, in order.
- `months` *array of [`HeardMonth`](#heardmonth)*, **required** — Every month since the first with listening, those without included.
- `hours` *array of integer (int64)*, **required** — Time heard in each hour of the day in the period, from midnight: 24 values, in milliseconds.
- `weekdays` *array of integer (int64)*, **required** — Time heard on each day of the week in the period, from Monday: 7 values, in milliseconds.
- `goal` *[`GoalJson`](#goaljson) or null* — Their goal for the year; absent when they set none.
- `authors` *array of [`HeardName`](#heardname)*, **required** — The authors they heard most in the period.
- `narrators` *array of [`HeardName`](#heardname)*, **required** — The narrators they heard most in the period.
- `genres` *array of [`HeardName`](#heardname)*, **required** — The broad genres they heard most in the period.
- `records` *[`RecordsJson`](#recordsjson)*, **required** — Their records over the whole history.
- `year` *[`YearJson`](#yearjson)*, **required** — Their calendar year.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The works named above, each once.

## MyTaste

Answer of the My Taste routes.

- `state` *[`RadarState`](#radarstate)*, **required** — `ready` when `axes` holds the caller's taste; otherwise why it is empty. Never `embedding` for a work: the page asks about no book.
- `profile_revision` *string or null* — The revision of the profile shown; absent unless `state` is `ready`.
- `built_at` *string or null* — When the taste shown was built (RFC 3339); absent with no taste.
- `up_to_date` *boolean*, **required** — `false` while a change to what the taste is built from (a work left out or taken back, the library setting, a reset) is newer than the taste shown: the next fetch builds it again.
- `library_prior` *[`LibraryPrior`](#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.
- `uses_library` *boolean*, **required** — Whether any of the taste shown comes from the library's shelves rather than the caller's own books and wishes.
- `axes` *array of [`MyTasteAxis`](#mytasteaxis)*, **required** — The axes, the one that weighs most first: the caller's fine interests, each of which a ranking reads.
- `groups` *array of [`MyTasteGroup`](#mytastegroup)*, **required** — The broad groups the axes are joined into, the heaviest first, as the taste radar draws them. A taste of no more axes than a radar draws has each axis a group of its own.
- `unplaced` *integer*, **required** — How many of the caller's works are on no axis yet: they show no leaning so far. At least 0.
- `excluded` *array of [`TasteWork`](#tastework)*, **required** — The works the caller left out, by title.

## MyTasteAxis

One axis of the caller's taste, with their choices for it.

- `id` *string*, **required** — What identifies the axis, across revisions of the profile while the work at its middle stays. Choices are kept by this id.
- `name` *string*, **required** — What the axis is called: the caller's name for it when they gave one, otherwise [`Self::profile_name`].
- `profile_name` *string*, **required** — What the profile calls the axis. A caller who may not see the work it is named after gets a name that does not carry its title.
- `renamed` *boolean*, **required** — Whether [`Self::name`] is the caller's own.
- `importance` *[`TasteImportance`](#tasteimportance)*, **required** — How much the caller wants the axis to count.
- `importance_factor` *number (float)*, **required** — [`Self::importance`] as the factor a ranking applies: 0.5 for less, 1 for usual, 1.5 for more.
- `pull` *number (float)*, **required** — What a ranking multiplies a book's fit on this axis by: half, and half of [`Self::strength`], times [`Self::importance_factor`], so from above 0.25 to 1.5. A book ranks by the axis where its fit times this is largest.
- `strength` *number (float)*, **required** — How much the axis weighs in the caller's taste when shelves are ranked, 0 to 1: 1 for the axis whose works weigh most. It says how strong the interest is, not how well any book fits it.
- `share` *number (float)*, **required** — How much of the caller's taste the axis carries, 0 to 1: 1 for the heaviest axis, and for the others the square root of their weight (all their works' weights together) over its. It grows with the axis's books, where [`Self::strength`] is how much each weighs on average; the page's weight bar shows it.
- `confidence` *number (float)*, **required** — How far the axis can be trusted as a lasting interest, 0 to below 1: two equally weighted works give 0.5 and eight give 0.8.
- `books` *integer*, **required** — How many books and wishes make the axis. At least 0.
- `provenance` *[`AxisProvenance`](#axisprovenance)*, **required** — Whose works make the axis.
- `new` *boolean*, **required** — Whether the axis is a new interest: all of its works first showed up among the caller's newest, and the profile built before did not already hold most of them. The page marks it "new" until newer works push it back.
- `works` *array of [`TasteWork`](#tastework)*, **required** — Up to 24 of its works the caller may see, heaviest first.

## MyTasteGroup

One broad group of the caller's interests: what the taste radar draws
as one axis.

- `id` *string*, **required** — What identifies the group: the radar's axis id for it.
- `name` *string*, **required** — What the profile calls the group. A caller who may not see the work it is named after gets a name that does not carry its title.
- `axes` *array of string*, **required** — The ids of its interests in [`MyTaste::axes`], heaviest first.
- `share` *number (float)*, **required** — How much of the caller's taste the group carries, 0 to 1, as the radar says it: 1 for the heaviest group, and for the others the square root of their weight over its.

## NamedRef

An id and a name.

- `id` *string*, **required** — The entity's id.
- `name` *string*, **required** — Its display name.

## NamingProfile

Preset path-template profile.

Select via `output.naming_profile`. Individual `folder_template` /
`file_template` / `chapter_file_template` values override the profile when
set.

Type: one of `audiobookshelf`, `classic`

## Narrator

A narrator with how many items they read.

- `id` *string*, **required** — The name in URL-safe base64, as apps filter by it.
- `name` *string*, **required** — The narrator's name.
- `numBooks` *integer (int64)*, **required** — Items they read that the patron can see. At least 0.

## Narrators

`GET /api/libraries/{id}/narrators`.

- `narrators` *array of [`Narrator`](#narrator)*, **required** — The narrators.

## NewBookmarkBody

`POST /api/library/editions/{id}/bookmarks` body.

- `position_ms` *integer (int64)*, **required** — The place to mark, in milliseconds (at most sixty days). At least 0.
- `title` *string* — A note for it, at most 200 bytes, no control characters; empty when left out.
- `language` *string or null* — The language `position_ms` was measured in, one of the manifest's `languages`; left out, the one the caller's web player plays the edition in now, else the one a new session would play.

## NewChannelBody

Body of `POST /api/notifications/channels`.

- `plugin_instance_id` *string*, **required** — A notifier instance that sends to channels; its own settings say where (a webhook URL, a service key).
- `label` *string*, **required** — Name shown in the routing matrix, 1 to 128 bytes on one line.

## NewPersonalBody

Body of `POST /api/me/notifications/destinations`.

- `plugin_instance_id` *string*, **required** — A notifier instance that sends to patrons.
- `address` *map of string to string*, **required** — The address, as the notifier's `address_fields` describe it: a flat object of strings. A key written twice is refused (`422`) rather than one value kept.
- `label` *string or null* — Name shown in pickers; the notifier's own label for the address, or the notifier's name, when absent.

## NewPlayerPasswordBody

`POST /api/auth/player-passwords` body.

- `label` *string*, **required** — A name for it, such as the app or device (1 to 64 bytes once trimmed).

## NewPlayerPasswordJson

`POST /api/auth/player-passwords` answer.

- `password` *[`PlayerPasswordJson`](#playerpasswordjson)*, **required** — The stored password.
- `secret` *string*, **required** — The password itself, shown this once: the library keeps only its digest.

## NodeCapabilities

What the caller may do on the nodes it sees.

- `scope` *[`NodeScope`](#nodescope)*, **required** — `all` for the operator, `owned` for a node owner.
- `can_edit_runtime` *boolean*, **required** — True: every caller may edit the runtime settings of the nodes it sees.
- `can_edit_labels` *boolean*, **required** — True for the operator, who may replace placement labels.
- `can_assign_owner` *boolean*, **required** — True for the operator, who may assign or clear a node's owner.

## NodeCredentialRevoked

JSON body after a host's credential was revoked.

- `credential` *[`NodeCredentialView`](#nodecredentialview)*, **required** — The credential, with `revoked_at` set (revoking twice keeps the first time).

## NodeCredentialView

A host's node credential as the credentials routes show it; never its keys.

- `node_id` *string*, **required** — Branch node.
- `link_id` *string*, **required** — Link that enrolled it.
- `enrolled_at` *string*, **required** — RFC 3339 enrollment time.
- `revoked_at` *string or null* — RFC 3339 revoke time.
- `last_connected_at` *string or null* — RFC 3339 time of the last authenticated connection.

## NodeInviteCreated

JSON body after an enrollment link was minted.

- `link` *[`EnrollmentLinkView`](#enrollmentlinkview)*, **required** — The link's record.
- `url` *string*, **required** — The full enrollment URL with the secret, shown once.

## NodeInviteRevoked

JSON body after an enrollment link was revoked.

- `link` *[`EnrollmentLinkView`](#enrollmentlinkview)*, **required** — The link, with `revoked_at` set.

## NodeInvitesResponse

JSON body for `GET /api/config/node-invites`.

- `links` *array of [`EnrollmentLinkView`](#enrollmentlinkview)*, **required** — The links the caller may see, newest first.
- `step_up` *array of [`StepUpMethod`](#stepupmethod) or null* — How the caller can confirm making a link: empty for an Owner or Administrator who must set up a second factor first, `null` when nothing is asked.

## NodeKind

How a node joined the library.

Type: one of `shared`, `branch`

## NodeOwnerChanged

`PUT /api/config/nodes/{node_id}/owner` body: the owner after the
change.

- `node_id` *string*, **required** — Node id.
- `owner_user_id` *integer (int64) or null* — User id of the owner; `null` when cleared.

## NodeOwnerSummary

The user who owns a node, as the nodes listing shows them.

- `user_id` *integer (int64)*, **required** — The owner's user id.
- `display_name` *string or null* — Display name, or the login name when none is set; `null` when the user has neither.
- `role` *[`UserRole`](#userrole)*, **required** — The owner's role.

## NodeRefusal

A `403` from a node API route: the transport policy's refusal, the standard body, or the handler's own error; the route's examples name each.

Type: [`TransportRefused`](#transportrefused) or [`ErrorJson`](#errorjson) or [`ErrorMessage`](#errormessage) or [`ErrorDetail`](#errordetail)

## NodeRuntimeChanged

`PUT /api/config/nodes/{node_id}/runtime` body: the document after the
write.

- `node_id` *string*, **required** — Node id, trimmed.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision of the runtime document after the write.
- `runtime` *[`NodeRuntimeSettingsV1`](#noderuntimesettingsv1)*, **required** — The runtime document now stored.

## NodeRuntimeSettingsV1

Typed node-scoped runtime document, schema version 1.

Desired state for one node, editable from any node in the library: an
operator label, and the budget the scheduler may commit on this node.
Budgets are shares of the capacity the node detects at heartbeat
(CPU cores and memory, the tighter of the machine and its cgroup).

- `label` *string*, **required** — Operator label shown for this node. Empty is allowed.
- `cpu_budget_percent` *integer (int32)* — Share of detected CPU cores the scheduler may commit to plugin guests on this node (1..=100). At least 1; at most 100.
- `memory_budget_percent` *integer (int32)* — Share of detected memory the scheduler may commit (1..=100). At least 1; at most 100.
- `schedulable` *boolean* — False drains the node: the scheduler places nothing new here and moves its replicas elsewhere. Hand-managed deployments still run.
- `cache_budget_bytes` *integer (int64) or null* — Disk space, in bytes, this node's image caches may use together, overriding the library's `core.cache` budget (16 MiB to 1 TiB). Absent means the library budget applies. At least 16777216; at most 1099511627776.

## NodeScope

Which nodes a listing shows the caller.

Type: one of `all`, `owned`

## NodesResponse

`GET /api/config/nodes` body.

- `node_id` *string*, **required** — Id of the node that answered.
- `nodes` *array of [`NodeView`](#nodeview)*, **required** — The nodes the caller administers.
- `capabilities` *[`NodeCapabilities`](#nodecapabilities)*, **required** — What the caller may do with them.

## NodeStatus

A node's latest heartbeat with budget, accounting, and availability.

- `node_id` *string*, **required** — Reporting node.
- `incarnation` *string*, **required** — Daemon process incarnation.
- `started_at` *string*, **required** — RFC 3339 daemon start.
- `heartbeat_at` *string*, **required** — RFC 3339 heartbeat time.
- `heartbeat_ms` *integer (int64)*, **required** — Heartbeat time in Unix milliseconds.
- `interval_ms` *integer (int64)*, **required** — Promised interval in milliseconds.
- `cpu_millicores` *integer (int64)*, **required** — Detected CPU capacity in millicores.
- `memory_bytes` *integer (int64) or null* — Detected memory in bytes.
- `cpu_budget_millicores` *integer (int64)*, **required** — CPU the scheduler may commit, in millicores.
- `memory_budget_bytes` *integer (int64) or null* — Memory the scheduler may commit, in bytes.
- `schedulable` *boolean*, **required** — False when an operator drained the node.
- `cpu_used_millicores` *integer (int64) or null* — Measured CPU in use, in millicores.
- `memory_available_bytes` *integer (int64) or null* — Measured memory available, in bytes.
- `files_dir_free_bytes` *integer (int64) or null* — Free bytes on the files directory's filesystem.
- `reserved` *[`GuestReservation`](#guestreservation)*, **required** — Ceilings of the guests running here.
- `running_guests` *integer (int64)*, **required** — Guests running here.
- `availability_ppm` *integer (int64)*, **required** — Recent online fraction in parts per million.
- `online_since_ms` *integer (int64)*, **required** — Unix milliseconds the current online stretch began.
- `cache_bytes` *integer (int64) or null* — Bytes the node's image caches hold; `None` from a node that keeps none.
- `cache_budget_bytes` *integer (int64) or null* — Bytes the node's image caches may hold.
- `cache_swept_ms` *integer (int64) or null* — When the node's last cache sweep finished, in Unix milliseconds.
- `public_origin` *string or null* — The address other installs reach this branch at, as it last reported it; `null` for a local branch and for a shared node. A branch with one is a remote branch of this library.

## NodeView

One node with its latest heartbeat, budget and owner.

- `node_id` *string*, **required** — Node id.
- `library_id` *string*, **required** — Library the node belongs to.
- `created_at` *string*, **required** — RFC 3339 time the node first enrolled.
- `heartbeat_at` *string*, **required** — RFC 3339 time of the last heartbeat the node row recorded.
- `software_version` *string*, **required** — Bookclerk version the node runs.
- `schema_state` *string*, **required** — Database schema the node last applied.
- `compatible` *boolean*, **required** — True when the node's own binary accepted the schema it reported; not a comparison with this daemon's schema.
- `target` *string*, **required** — Bookclerk target the node runs on.
- `labels` *array of string*, **required** — Operator-set placement labels.
- `implicit_labels` *array of string*, **required** — Labels the scheduler adds for the node (its id and target).
- `live` *boolean*, **required** — True while the last heartbeat is recent enough.
- `runtime` *[`NodeRuntimeSettingsV1`](#noderuntimesettingsv1)*, **required** — The node's runtime document, or the defaults when it never wrote one.
- `status` *[`NodeStatus`](#nodestatus) or null* — The latest heartbeat; `null` before the first one.
- `this_node` *boolean*, **required** — True for the node that answered the request.
- `kind` *[`NodeKind`](#nodekind)*, **required** — `shared` for a node sharing this library's database, `branch` for an enrolled branch.
- `relationship` *[`BranchRelationship`](#branchrelationship)*, **required** — How the node relates to this library: `shared_branch` (shares its database), `remote_branch` (a branch reporting a public address in its heartbeat, `status.public_origin`) or `local_branch` (a branch with none).
- `owner_user_id` *integer (int64) or null* — User id of the node's owner; `null` when unassigned.
- `share_books` *boolean or null* — A branch's sharing setting, as it last reported it; `null` for a shared node.
- `include_branches` *boolean or null* — A branch's include-branches setting, as it last reported it; `null` for a shared node.
- `needs_confirmation` *boolean*, **required** — True for a branch that joined before its owner became an Owner or Administrator and was not confirmed since (`POST /api/config/branches/confirm`): it runs only its owner's work.
- `owner` *[`NodeOwnerSummary`](#nodeownersummary) or null* — The owner, when the node has one and the user still exists.

## NotificationCatalog

Everything the routing screens pick from.

- `types` *array of [`NotificationTypeJson`](#notificationtypejson)*, **required** — Host types first, then plugin types by id.
- `notifiers` *array of [`NotifierJson`](#notifierjson)*, **required** — Notifier instances installed on this server.

## NotificationTypeJson

One notification type a routing rule or a patron choice can name.

- `id` *string*, **required** — Qualified id: a host type (`test`) or `<plugin id>:<type>`.
- `audience` *string*, **required** — Who it is for: `operational` (routed to channels) or `patron` (offered to patrons).
- `severity` *string*, **required** — Default severity: `info`, `warning` or `critical`.
- `title` *string*, **required** — Title shown in the routing matrix and on each notification.
- `source` *string*, **required** — The plugin that raises it; empty for a host type.
- `lowest_role` *string or null* — The lowest role a patron type's offers may be open to: `member`, `administrator` or `owner`. `null` for an operational type, which goes to channels and is not offered.

## NotifierJson

One notifier instance.

- `plugin_instance_id` *string*, **required** — Plugin instance id.
- `plugin_key` *string*, **required** — Canonical plugin key.
- `name` *string*, **required** — Name shown in pickers.
- `channel` *boolean*, **required** — Whether administrators can make library channels on it.
- `personal` *boolean*, **required** — Whether patrons can add their own address on it.
- `address_fields` *array of [`AddressFieldJson`](#addressfieldjson)*, **required** — What a patron enters for a personal destination.
- `account_mail` *boolean*, **required** — Whether it can send account mail (invites, email verification and password resets).
- `delivery_reports` *array of string*, **required** — What it reports about messages after its service took them: `delivered`, `delayed`, `bounced` and `complaint`. Empty for one that hears nothing back, whose log can only say `accepted`.

## NotReady

Why account mail cannot be sent yet.

Type: one of `not_configured`, `notifier_missing`, `no_public_origin`

## NowPlaying

Somebody listening right now.

- `user_id` *integer (int64)*, **required** — The patron.
- `work_id` *string*, **required** — The book.
- `chapter` *integer or null* — The number of the chapter that plays, from 1; absent when the recording has none, or the patron or the caller hides their place in a book. At least 0.

## OAuthEnrollAnswer

`POST /api/node/v1/enroll/oauth` answer.

- `library_id` *string*, **required** — The library id.
- `node_id` *string*, **required** — The node id recorded for the joining install.
- `connection` *[`ConnectionType`](#connectiontype)* — The connection type recorded (`branch` when left out).
- `bootstrap` *string or null* — For a shared branch: the [`crate::SharedBranchBootstrap`] sealed to the node's box key ([`crate::seal_shared_branch_bootstrap`]), as base64url without padding.
- `accounts` *string or null* — For a branch whose user chose "Bring my store connections to this branch": the user's own store accounts as a [`crate::AccountBundle`] sealed to the node's box key ([`crate::seal_account_bundle`]), as base64url without padding. Left out when the user did not choose it or had none to bring.
- `sig` *string*, **required** — The library's Ed25519 signature over the [`crate::EnrollAnswerContext`]: this answer and the public keys it recorded for the install. Base64url without padding.

## OAuthEnrollRequest

`POST /api/node/v1/enroll/oauth` body. Keys are base64url without
padding.

- `code` *string*, **required** — The authorization code from the callback.
- `code_verifier` *string*, **required** — The PKCE verifier.
- `redirect_uri` *string*, **required** — The redirect URI the authorization was requested with.
- `sign_pk` *string*, **required** — Ed25519 public signing key.
- `box_pk` *string*, **required** — X25519 public box key.
- `branch_name` *string* — The name this branch joins as (the node's label).
- `software_version` *string* — The joining install's Bookclerk version.
- `connection` *[`ConnectionType`](#connectiontype)* — The connection type the code was approved for. It must match the one bound to the code at consent; left out for a branch.

## OAuthStartUrl

JSON body of an OAuth start: the browser login URL to open.

- `url` *string*, **required** — The page to open: the library's own, which names the plugin that runs the sign-in and leads on to it. A path on the library's origin, bound to this sign-in; started from the desktop app's window, an address on this computer for the system browser that works once, within two minutes.

## ObservabilityDomainResponse

Body of `GET /api/config/domains/core.observability` and of an applied
`PUT`.

- `revision` *integer (int64)*, **required** — Compare-and-swap revision; send it back as `expected_revision`. 0 while nobody has written the document and the defaults apply.
- `updated_at` *string or null* — RFC 3339 time of the last write, when there was one.
- `updated_by` *string or null* — Audit identity of the last writer, when there was one.
- `settings` *[`ObservabilitySettingsV1`](#observabilitysettingsv1)*, **required** — The settings at that revision.

## ObservabilityQueryRequest

JSON body for `POST /api/observability/query`.

- `sql` *string*, **required** — One SQL `SELECT` over the `logs`, `spans` and `metrics` tables.
- `start` *string or null* — RFC 3339 time of the oldest record to read; an hour ago by default.
- `end` *string or null* — RFC 3339 time to read up to (exclusive); no limit by default.
- `max_rows` *integer (int32) or null* — Most rows to answer, 1 to 10000; 1000 by default. At least 0.
- `store` *string or null* — The store's destination name, when more than one runs here; the first by name otherwise.

## ObservabilityQueryResponse

Body of `POST /api/observability/query`.

Includes every field of [`QueryAnswer`](#queryanswer).

- `store` *string*, **required** — The store that answered, by destination name.
- `partial` *array of [`PartialNode`](#partialnode)*, **required** — Other nodes whose last minutes (the rows their stores had not yet written to files) the answer lacks: they did not answer in time, could not, run another Bookclerk version, or sent rows that did not fit what the query could still read after the store's own files and the other nodes' rows. Node `*` means the other replicas could not be listed, so none was asked. Empty when every eligible node's contribution was available.

## ObservabilitySettingsV1

Typed `core.observability` document, schema version 1.

Every field has a default, so `{}` is a valid document: observability
off, nothing sent anywhere.

- `enabled` *boolean* — Master switch. While `false` nothing is recorded for any destination, whatever the signal blocks say.
- `head_sampling_rate` *number (double)* — Share of units of work (0.0 to 1.0) whose logs and traces are kept, unless a signal sets its own rate.
- `logs` *[`LogsSettings`](#logssettings)* — The logs signal.
- `traces` *[`TracesSettings`](#tracessettings)* — The traces signal.
- `metrics` *[`MetricsSettings`](#metricssettings)* — The metrics signal.
- `tail_consumers` *array of [`TailConsumer`](#tailconsumer)* — Tail consumers, as Wrangler's `tail_consumers`: destinations that receive every finished unit of work with the logs and exceptions recorded while it ran. Head sampling does not apply; the logs level filter does. Delivery is bounded: an item keeps at most 1,000 lines and fits the plugin's `max_record_bytes`, so lines and exceptions can be cut (the item is then marked `truncated`), and an item too large even without them is dropped.
- `destinations` *map of string to [`DestinationOptions`](#destinationoptions)* — Per-destination options, keyed by destination name. A destination with no entry uses [`DestinationOptions::default`].

## OfferedModelView

One model a model plugin offers.

- `id` *string*, **required** — The model id: the value the choosing setting takes.
- `label` *string*, **required** — Name shown in the picker.
- `summary` *string*, **required** — One sentence on what the model is good for.
- `download_bytes` *integer (int64)*, **required** — Bytes downloaded and kept on disk. At least 0.
- `memory_bytes` *integer (int64)*, **required** — Memory the plugin needs while the model is loaded, in bytes. At least 0.
- `fits` *boolean*, **required** — False when the model needs more memory than the plugin may use on this node; the picker does not offer it.
- `state` *[`ModelInstallState`](#modelinstallstate)*, **required** — Where the model stands on this node.
- `received_bytes` *integer (int64) or null* — Bytes on disk so far, while `state` is `downloading`. At least 0.
- `detail` *string or null* — Why the last download failed, while `state` is `waiting`.

## OfferJson

One notifier offered to patrons for a type.

- `plugin_instance_id` *string*, **required** — A notifier instance that sends to personal destinations.
- `default_on` *boolean*, **required** — Whether a patron who chose nothing gets the type there.
- `min_role` *string or null* — The lowest role it is open to: `member` (everyone), `administrator` (Administrators and Owners) or `owner`. Left out of a request, it is the lowest the type allows: `administrator` for `staff_alerts`, else `member`. Always present in an answer.

## OffersBody

Body of `PUT /api/notifications/offers/{type}`.

- `offers` *array of [`OfferJson`](#offerjson)*, **required** — The type's offers, replacing the old ones; at most 32. Empty keeps the type in patrons' inboxes only. At most 32 items.

## OfferTable

Every patron offer, by type.

- `offers` *map of string to array of [`OfferJson`](#offerjson)*, **required** — Type id to its offers.

## OidcClientsResponse

JSON body for `GET /api/auth/oidc/clients`.

- `clients` *array of [`OidcClientView`](#oidcclientview)*, **required** — Every registered client, without secrets.

## OidcClientView

A Bookclerk-as-IdP client as operators see it; the secret appears only when freshly minted.

- `client_id` *string*, **required** — Public client id used at the authorize and token endpoints.
- `name` *string or null* — Operator-facing display name.
- `redirect_uris` *array of string*, **required** — Allowed OAuth redirect URIs.
- `confidential` *boolean*, **required** — Whether the client authenticates with a secret (otherwise it is a public PKCE client).
- `issue_refresh_token` *boolean*, **required** — Whether token responses include a refresh token.
- `allowed_scopes` *array of string*, **required** — Scopes the client may be granted.
- `has_secret` *boolean*, **required** — Same as `confidential`: a secret hash is stored.
- `enabled` *boolean*, **required** — Whether the authorize and token endpoints accept this client.
- `plugin_id` *string or null* — Plugin that provides this client, or `null` for an operator-created one.
- `client_secret` *string or null* — The new secret, shown once after create, rotate-secret, or a PUT that makes a public client confidential; never stored in clear.

## OidcClientWrite

Body for creating or updating a Bookclerk-as-IdP client.

- `client_id` *string or null* — Public client_id (create only; path wins on update).
- `name` *string or null* — Operator-facing display name.
- `redirect_uris` *array of string* — Allowed OAuth redirect URIs.
- `confidential` *boolean* — When true, mint a client secret (confidential). When false, public PKCE.
- `issue_refresh_token` *boolean* — When true, token responses include a refresh token.
- `allowed_scopes` *array of string* — Scopes this client may request (`openid`, `profile`, `email`).
- `enabled` *boolean* — When true, authorize and token endpoints accept this client.

## OidcConfigPut

Operator PUT body that replaces the broker table (secrets omitted or replaced).

- `enabled` *boolean*, **required** — Whether the broker should accept authorize starts after this write.
- `allowed_email_domains` *array of string* — Replacement broker-wide email domain allowlist.
- `providers` *array of [`OidcProviderPut`](#oidcproviderput)* — Full replacement list of IdPs (omitted secrets keep the previous generation).
- `public_origin` *string or null* — `integrations.public_origin`. Omit to leave unchanged; empty string clears.

## OidcConfigResponse

Operator-facing OIDC broker snapshot; secret material is never included.

- `enabled` *boolean*, **required** — Whether the broker accepts new authorize starts.
- `allowed_email_domains` *array of string*, **required** — Broker-wide email domain allowlist applied before per-provider rules.
- `public_origin` *string or null* — Configured `integrations.public_origin` (issuer / callback / invite base).
- `issuer_url` *string*, **required** — Effective issuer origin (`public_origin`, else this request, else localhost).
- `detected_origin` *string*, **required** — Origin detected from this request (loopback IPs rewritten to `localhost`).
- `discovery_url` *string*, **required** — Absolute OpenID discovery URL (`/.well-known/openid-configuration`).
- `authorization_endpoint` *string*, **required** — Absolute authorization endpoint (`/oidc/authorize`) for Bookclerk-as-IdP.
- `token_endpoint` *string*, **required** — Absolute token endpoint (`/oidc/token`) for Bookclerk-as-IdP.
- `userinfo_endpoint` *string*, **required** — Absolute userinfo endpoint (`/oidc/userinfo`) for Bookclerk-as-IdP.
- `revocation_endpoint` *string*, **required** — Absolute revocation endpoint (`/oidc/revoke`) for Bookclerk-as-IdP.
- `callback_url` *string*, **required** — Absolute `/api/auth/oidc/callback` a sign-in started from this address returns to: on the issuer origin, or on the loopback address the browser is on.
- `providers` *array of [`OidcProviderView`](#oidcproviderview)*, **required** — Configured IdPs with presence flags instead of secret material.

## OidcProviderPut

One IdP in a PUT: omit secret fields to keep, empty string to clear.

- `id` *string*, **required** — Stable provider id; also the logical name of the sealed client-secret row.
- `name` *string* — Operator-facing display name stored in config.toml.
- `preset` *string or null* — Built-in social preset; empty or omitted means a generic OpenID issuer.
- `issuer` *string or null* — OpenID issuer URL required when `preset` is unset.
- `client_id` *string*, **required** — OAuth client id registered at the IdP.
- `client_secret` *string or null* — Omit to keep; empty string to clear; non-empty to store.
- `scopes` *array of string* — OAuth scopes; empty is replaced with the provider default set.
- `provision` *string* — JIT, mapped-role, allowlist, or invite-only policy for first login.
- `default_role` *string* — Fallback portal role when no mapped claim matches.
- `role_claim` *string* — Claim name used for role mapping (defaults to `groups`).
- `role_map` *map of string to string* — Claim value to portal role mapping applied at provision time.
- `link_by_email` *boolean* — When true, verified email may attach this IdP to an existing user.
- `allowed_email_domains` *array of string* — Per-provider email domain allowlist.
- `allowed_emails` *array of string* — Exact emails permitted under allowlist provision.
- `allowed_subjects` *array of string* — Exact IdP subject ids permitted under allowlist provision.
- `apple_team_id` *string or null* — Apple Developer team id for client-secret JWT minting.
- `apple_key_id` *string or null* — Apple Sign In key id paired with the sealed private key.
- `apple_private_key` *string or null* — Omit to keep; empty string to clear; non-empty to store.

## OidcProvidersResponse

JSON body for `GET /api/auth/oidc/providers`.

- `enabled` *boolean*, **required** — Whether the OIDC broker is switched on at all.
- `providers` *array of [`SigninOidcProvider`](#signinoidcprovider)*, **required** — Providers enabled in configuration, in configuration order (empty while the broker is off).

## OidcProviderView

One IdP as shown to an operator (no client secret or Apple PEM).

- `id` *string*, **required** — Stable provider id used in authorize URLs and sealed-row names.
- `name` *string*, **required** — Operator-facing display name.
- `preset` *string or null* — Built-in social preset (`google`, `github`, `apple`, `discord`) when not a generic issuer.
- `issuer` *string or null* — OpenID issuer URL for discovery when no social preset applies.
- `client_id` *string*, **required** — OAuth client id registered at the IdP.
- `scopes` *array of string*, **required** — OAuth scopes requested at authorize.
- `provision` *string*, **required** — How a first login becomes a portal user (JIT, mapped role, allowlist, invite-only).
- `default_role` *string*, **required** — Portal role used when no mapped claim matches (`member` by default).
- `role_claim` *string*, **required** — Claim name read from id_token/userinfo for role mapping (`groups` by default).
- `role_map` *map of string to string*, **required** — IdP group/role claim values mapped onto Bookclerk portal roles.
- `link_by_email` *boolean*, **required** — When true, a verified email may attach this IdP to an existing user.
- `allowed_email_domains` *array of string*, **required** — Per-provider email domain allowlist (in addition to the broker-wide list).
- `allowed_emails` *array of string*, **required** — Exact emails permitted under allowlist provision.
- `allowed_subjects` *array of string*, **required** — Exact IdP subject ids permitted under allowlist provision.
- `apple_team_id` *string or null* — Apple Developer team id used to mint the client-secret JWT.
- `apple_key_id` *string or null* — Apple Sign In key id paired with the sealed private key.
- `has_client_secret` *boolean*, **required** — Whether a client secret exists in env, TOML, or the sealed store (value never returned).
- `has_apple_private_key` *boolean*, **required** — Whether an Apple PEM exists in env, TOML, or the sealed store (PEM never returned).
- `secret_source` *string*, **required** — Where the client secret was found: `env`, `config`, `store`, or `none`.

## OkResponse

Acknowledgement body (`{"ok": true}`) for actions with nothing else to report.

- `ok` *boolean*, **required** — Always `true`: a failure answers with an error status instead.

## OneClickForm

The RFC 8058 one-click body (`List-Unsubscribe=One-Click`), sent as an
`application/x-www-form-urlencoded` form or a `multipart/form-data` part.

- `List-Unsubscribe` *string*, **required** — Always `One-Click`; any other value is refused. Matches `^One-Click$`.

## OpenApiDocument

An OpenAPI document as this daemon serves it: the `openapi` version string, `info` about the daemon, every route under `paths` and the schemas under `components`.

Type: object

## OpenApiV30Unavailable

Body of the `500` from `GET /api/openapi-3.0.json` when the 3.1
document could not be restated as 3.0.3.

- `error` *string*, **required** — Always `openapi_v30_unavailable`.
- `message` *string*, **required** — What to do: the daemon log names the form that could not be restated.

## OpenSeriesJson

A series the library holds some books of but not all.

- `series_id` *string*, **required** — The series.
- `name` *string*, **required** — Its name.
- `work_id` *string*, **required** — One of its books the library holds, for its cover.
- `held` *integer*, **required** — How many of its books the library holds, as the series' page counts them. At least 0.
- `known` *integer*, **required** — How many books it is known to have, as the series' page counts them. At least 0.

## OpenSessionBody

`POST /api/playback/sessions` body.

- `edition_id` *string*, **required** — The edition to play (1 to 128 bytes).
- `player` *[`PlayerKindParam`](#playerkindparam)* — What kind of player asks; `web` when left out.
- `player_name` *string* — The player's own name, shown in listening history. Control characters are dropped and at most 64 bytes are kept.
- `language` *string or null* — The language to play, a primary code as the manifest's `languages` give it (2 or 3 lowercase letters): the listener's own pick. Left out, the session plays the language the listener's position is in, else the first of `preferred_languages` the copy holds, else the edition's own language, else the files' default stream.
- `preferred_languages` *array of string* — The player's languages, most preferred first (a browser's `navigator.languages`): at most 8 tags of at most 35 bytes.

## OperatorSessionView

An operator session as listed by `GET /api/auth/sessions`.

- `id` *integer (int64)*, **required** — Session id, for `DELETE /api/auth/sessions/{id}`.
- `created_at` *string*, **required** — RFC 3339 time the session was created.
- `last_used_at` *string or null* — RFC 3339 time of the last authenticated use, when any.
- `expires_at` *string*, **required** — RFC 3339 expiry.
- `elevated` *boolean*, **required** — Whether an Owner elevated into this session (rather than the operator token).
- `impersonating_user_id` *integer (int64) or null* — User the session is impersonating, when it is. Never set on the session making the request: while that session impersonates, the list shows the target's portal sessions instead.
- `is_current` *boolean*, **required** — Whether this is the session making the request.
- `client_label` *string or null* — Best-effort OS or client label from the User-Agent.
- `device_type` *string or null* — Best-effort device class (`desktop`, `mobile`, `tablet`, `api`).
- `user_agent` *string or null* — Raw User-Agent captured when the session was created.

## OriginMismatch

`409 origin_mismatch`: the library's canonical address is not the one
the join was started with. An [`crate::http_error::ErrorDetail`] that
also carries the address to use.

- `error` *string*, **required** — Always `origin_mismatch`.
- `detail` *string*, **required** — Why, naming the address to join with instead.
- `origin` *string*, **required** — The library's canonical origin, to join with instead.

## OutputCopy

One copy of every acquired book: a format at a quality.

- `format` *[`CopyFormat`](#copyformat)*, **required** — The copy's format.
- `quality` *[`CopyQuality`](#copyquality)*, **required** — The copy's quality.

## OutputDomainChange

Body of `PUT /api/config/domains/core.output`: the settings after the
change, or a replay note.

Type: [`OutputDomainResponse`](#outputdomainresponse) or [`DomainReplayed`](#domainreplayed)

## OutputDomainResponse

Body of `GET /api/config/domains/core.output` and of a `PUT` that was
applied: the revision metadata and the `[output]` document.

Includes every field of [`DomainRevision`](#domainrevision).

- `document` *[`OutputSettingsV1`](#outputsettingsv1)*, **required** — The settings at that revision (schema version 1).

## OutputEncodingJson

One encoding the media worker writes.

- `name` *string*, **required** — The output format id that selects it (`m4b`, `mp3` or `opus`).
- `advanced` *boolean*, **required** — True when settings offer it only under their advanced options, because fewer players open it than M4B and MP3.

## OutputExample

Where a sample book would be saved: the folders inside a storage
destination, then the file.

- `folders` *array of string*, **required** — The folders, outermost first. Empty when the naming writes none.
- `file` *string*, **required** — The audio file's name; the first chapter's for a file per chapter.

## OutputFormat

Post-download output formatting. Default is enriched M4B (tags + chapters).
`split_mp3_by_size` parses but is not implemented yet: the acquire
pipeline rejects a job that selects it before downloading.

Type: one of `enriched_m4b`, `single_mp3`, `split_mp3_by_chapter`, `split_mp3_by_size`, `opus`, `none`

## OutputSettingsV1

Typed `core.output` document, schema version 1.

Field meanings match [`OutputConfig`]. Unknown fields are rejected, inside
the nested `lame` and `replacement_characters` objects too, so a document
written by a newer binary under the same schema version fails closed
instead of being silently truncated on the next write.

- `format` *[`OutputFormat`](#outputformat)*, **required** — Post-acquire packaging format.
- `copies` *array of [`OutputCopy`](#outputcopy)* — Further copies of every acquired book beside the main output, at most 8; empty keeps one copy. Each needs a quality that suits its format, and none may repeat another or the main output's copy. At most 8 items.
- `languages` *array of string* — The languages kept from a delivery with an audio stream per language, as language codes (`en`, `es-MX`), at most 16: a copy that holds one stream (MP3, Opus) is written once per language here that every part of an MP4 delivery carries; when none of them is, once in the first language every part carries (the default stream's, when it runs through every part); when no language runs through every part, once from each part's default stream. A code matches by its primary language (`es-MX` keeps any Spanish stream), and a part whose lone stream names no language counts as carrying every language and is copied as it is. The streams of an Ogg delivery are not yet copied apart. None repeats another. Empty keeps every language. At most 16 items.
- `widevine` *boolean*, **required** — Prefer Widevine/CENC.
- `xhe_aac` *boolean*, **required** — Prefer xHE-AAC on the Widevine path when offered.
- `widevine_cdm_provider` *string or null* — Remote L3 CDM provider endpoint URL (`None` = the built-in AudibleCdm provider, empty/`off` disables provisioning).
- `naming_profile` *[`NamingProfile`](#namingprofile)*, **required** — Named path-template preset.
- `folder_template` *string or null* — Folder-path template override.
- `file_template` *string or null* — File-stem template override.
- `chapter_file_template` *string or null* — Per-chapter file-stem template override.
- `chapter_title_template` *string or null* — Embedded chapter-title template.
- `download_cover` *boolean*, **required** — Save cover JPEG alongside audio.
- `download_pdf` *boolean*, **required** — Download companion PDF when available.
- `create_cue` *boolean*, **required** — Write a `.cue` sidecar.
- `keep_codec_in_m4b` *boolean* — Keep Opus, FLAC, ALAC, E-AC-3 and AC-4 audio unchanged inside an M4B instead of encoding it to AAC (advanced; off by default).
- `fixup_metadata` *boolean*, **required** — Embed tags, cover, and chapters natively.
- `chapter_json` *[`ChapterJsonMode`](#chapterjsonmode)*, **required** — Chapter JSON sidecars.
- `save_metadata_json` *boolean*, **required** — Persist raw catalog API JSON.
- `cover_size` *string*, **required** — Cover image size (`500`, `1215`, another pixel size, or `native`).
- `chapter_layout` *string*, **required** — Preferred chapter API layout (`tree`, `flat`, or `both`).
- `overwrite_existing` *boolean*, **required** — Re-acquire when media already exists at the destination.
- `multi_destination` *[`MultiDestinationMode`](#multidestinationmode)*, **required** — Policy when only some enabled destinations have a title.
- `missing_files` *[`MissingFileAction`](#missingfileaction)* — What happens to a stored copy whose file disappears from its destination outside Bookclerk. Absent in documents written before the setting existed, which read as the default.
- `bad_book_action` *[`BadBookAction`](#badbookaction)*, **required** — Operator action when a title fails to acquire.
- `split_mp3_max_mb` *integer (int32)*, **required** — Max MP3 part size in MiB for `split_mp3_by_size`. At least 0.
- `minimum_file_duration_minutes` *integer (int32)*, **required** — Drop chapter splits shorter than this many minutes. At least 0.
- `combine_nested_chapter_titles` *boolean*, **required** — Flatten nested chapter titles.
- `merge_opening_and_end_credits` *boolean*, **required** — Merge opening/end credit chapters into neighbours.
- `strip_unabridged` *boolean*, **required** — Strip an "Unabridged" suffix from titles used in naming.
- `strip_audible_brand_audio` *boolean*, **required** — Trim Audible brand intro/outro audio.
- `download_clips_bookmarks` *boolean*, **required** — Download Audible clips/bookmarks sidecars.
- `download_speed_limit_kbps` *integer (int32)*, **required** — Fetch speed cap in KB/s (`0` = unlimited). At least 0.
- `lame` *[`LameConfig`](#lameconfig)*, **required** — LAME encoder knobs.
- `max_sample_rate` *integer (int32) or null* — Optional output sample-rate ceiling in Hz. At least 0.
- `creation_time` *[`FileTimestampMode`](#filetimestampmode)*, **required** — File creation timestamp policy.
- `last_write_time` *[`FileTimestampMode`](#filetimestampmode)*, **required** — File last-write timestamp policy.
- `path_sanitization` *[`PathSanitizationMode`](#pathsanitizationmode)*, **required** — Sanitization profile used when no explicit rules are set.
- `replacement_characters` *array of [`ReplacementRule`](#replacementrule)*, **required** — Explicit find/replace rules for path segments.
- `max_filename_length` *integer (int32)*, **required** — Max length per path segment (`0` disables truncation); otherwise 64 to 1024. At least 0.

## OverrideSwitchChanges

Changes to some of one Administrator's overrides: `on` or `off` for
them alone, or `default` to follow the library's default again; an
absent switch keeps what it had.

- `manage_members` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::ManageMembers`].
- `set_patron_limits` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::SetPatronLimits`].
- `library_scan` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::LibraryScan`].
- `run_jobs` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::RunJobs`].
- `fix_catalog` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::FixCatalog`].
- `invite_branches` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::InviteBranches`].
- `approve_requests` *[`AdminSwitchChoice`](#adminswitchchoice) or null* — Change to [`AdminControl::ApproveRequests`].

## OwnerBootstrapped

JSON body after the first Owner was created.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `user_id` *integer (int64)*, **required** — `users.id` of the new Owner.
- `claim_ticket` *string*, **required** — Single-use claim ticket that signs the Owner in once (valid for seven days).
- `invite_url` *string*, **required** — Invite link carrying the ticket, for the browser.
- `login_name` *string or null* — Login name the Owner signs in with, when one was given.
- `has_password` *boolean*, **required** — Whether a password was set, so password sign-in works right away.

## OwnerChoice

The consent page's connection block for an Owner, who may pick shared branch.

- `choice` *boolean*, **required** — Always `true`.
- `default` *string*, **required** — Always `branch`.
- `shared_branch_available` *boolean*, **required** — Whether shared branch may be chosen right now.
- `shared_branch_reason` *string or null* — Why shared branch is shown disabled, when it is.
- `step_up` *array of [`StepUpMethod`](#stepupmethod)*, **required** — The second factors the Owner can step up with (`totp`, `passkey`).

## OwnerInfo

`GET /api/node/v1/info` answer.

- `library_id` *string*, **required** — The library id.
- `library_name` *string*, **required** — A name to show for the library.
- `origin` *string*, **required** — The library's canonical origin: the one the node handshake signs and the authorize endpoint lives under.
- `transport` *string*, **required** — The node API transport mode (`acme`, `proxy`, `self_signed`, `loopback`).
- `enrollment` *boolean*, **required** — Whether the library lets new branches join (`core.branch_enrollment`).
- `spki_fingerprint` *string or null* — In `self_signed` mode: base64url SHA-256 of the certificate's SubjectPublicKeyInfo, which the joining operator confirms against the owner's Settings → Branches page.
- `library_key` *string*, **required** — The library's own Ed25519 identity key. The joining install pins it, and shows it so that a person can compare it with the owner's Settings → Branches page.
- `software_version` *string* — The library's Bookclerk version.
- `ancestry` *array of string* — The library's ancestry: its own library id first, then the library id of every library above it up to the root. A joining library refuses a parent whose ancestry names its own library id, so a tree of libraries never becomes a cycle.

## PaceModeSchema

The `mode` of a [`PaceRequestBody`], for the API reference.

Type: one of `default`, `custom`, `unlimited`

## PaceRequestBody

Request body of the pace route, for the API reference (the route reads
the raw bytes with `bookclerk_library::pacing::parse_pace_request`).

- `mode` *[`PaceModeSchema`](#pacemodeschema) or null* — `default`, `custom` or `unlimited`. Leave it out to only end the cool-down (then `clear_cooldown` must be `true`) and keep the stored pace.
- `downloads_per_day` *integer (int32) or null* — Custom downloads per rolling 24 hours; `custom` only. At least 1; at most 10000.
- `min_gap_seconds` *integer (int32) or null* — Custom seconds between downloads; `custom` only. At least 0; at most 86400.
- `clear_cooldown` *boolean or null* — Also end a cool-down the store asked for.

## PaceView

How fast Bookclerk downloads from one store account when it starts the
downloads itself, for the Accounts page.

- `mode` *string*, **required** — `default` (the store's pace), `custom` or `unlimited`.
- `downloads_per_day` *integer (int32) or null* — Downloads allowed in any rolling 24 hours now in force; `null` for no daily budget. At least 0.
- `min_gap_seconds` *integer (int64)*, **required** — Seconds between two downloads now in force. At least 0.
- `store_downloads_per_day` *integer (int32) or null* — The store's declared daily budget; `null` when it declares none or its plugin is not deployed here. At least 0.
- `store_min_gap_seconds` *integer (int64) or null* — The store's declared gap in seconds; `null` when its plugin is not deployed here. At least 0.
- `custom_downloads_per_day` *integer (int32) or null* — Custom daily budget the operator set, when `mode` is `custom`. At least 0.
- `custom_min_gap_seconds` *integer (int32) or null* — Custom gap the operator set, when `mode` is `custom`. At least 0.
- `downloads_last_day` *integer*, **required** — Downloads from this account in the last 24 hours, by hand or not. At least 0.
- `cooldown_until` *string or null* — End of the cool-down the store asked for (RFC 3339), when one is running.
- `next_automatic_at` *string or null* — When the next automatic download may start (RFC 3339); `null` when one may start now.

## PartialNode

A node whose rows the answer lacks, and why.

- `node` *string*, **required** — The node's id.
- `reason` *string*, **required** — Why its last minutes are missing.

## PasskeyCreationOptions

WebAuthn creation options for `navigator.credentials.create()`, plus the challenge id for the finish step.

- `challenge_id` *string*, **required** — Server-issued challenge id to send back with the attestation; consumed once, five-minute lifetime.
- `publicKey` *any JSON*, **required** — W3C PublicKeyCredentialCreationOptions (relying party, user, challenge, algorithms, excluded credentials), binary fields base64url-encoded.

## PasskeyReauthBody

Optional current password for step-up before register or delete.

- `current_password` *string or null* — Password used for recent-reauth when the user already has a credential.

## PasskeyRegistered

The answer to a stored passkey.

- `ok` *boolean*, **required** — Always `true`.
- `recovery_codes` *array of string or null* — Ten single-use recovery codes, when this is the caller's first second factor; shown this once. Absent when the caller already had codes.

## PasskeyRequestOptions

WebAuthn request options for `navigator.credentials.get()`, plus the challenge id for the finish step.

- `challenge_id` *string*, **required** — Server-issued challenge id to send back with the assertion; consumed once, five-minute lifetime.
- `publicKey` *any JSON*, **required** — W3C PublicKeyCredentialRequestOptions (challenge, relying party id, allowed credentials), binary fields base64url-encoded.
- `mediation` *string or null* — Credential mediation the daemon asks the browser for; absent unless conditional mediation was requested.

## PasskeysResponse

JSON body for `GET /api/auth/passkeys`.

- `passkeys` *array of [`PasskeySummary`](#passkeysummary)*, **required** — The caller's passkeys, oldest first.

## PasskeySummary

One stored passkey.

- `id` *integer (int64)*, **required** — Row id, for `DELETE /api/auth/passkeys/{id}`.
- `credential_id` *string*, **required** — Base64url credential id the authenticator reports.
- `name` *string*, **required** — Label chosen at registration (`Passkey` when none was given).

## PasswordLoginBody

JSON body for password-store connect (`email` + `password`).

- `email` *string*, **required** — Store account email / username.
- `password` *string*, **required** — Store account password; never logged.

## PasswordLoginOutcome

JSON body of a successful `POST /api/auth/password`.

Type: [`PortalSessionIssued`](#portalsessionissued) or [`TotpChallenge`](#totpchallenge)

## PasswordLoginRequest

JSON body for local password login (login name or email plus password).

- `login` *string*, **required** — Login name or email.
- `password` *string*, **required** — Password verified against the stored hash; mismatch fails closed and counts toward lockout.

## PasswordResetAccepted

The answer to a reset request, the same whether or not an account has
the address.

- `accepted` *boolean*, **required** — Always true.

## PasswordResetAskBody

The body of `POST /api/auth/password-reset`.

- `email` *string*, **required** — The address to send a link to.

## PasswordResetAvailability

Whether self-service password reset is on.

- `available` *boolean*, **required** — True when the sign-in page may offer "Forgot password": account mail is set up and a test message through it was delivered.

## PasswordResetDone

The answer to a finished reset.

- `ok` *boolean*, **required** — Always true.
- `revoked_sessions` *integer (int64) or null* — Sessions of the account that were signed out. Every session is signed out either way; the count is `null` in the rare case the database's reply was lost and a retry found the reset already done. At least 0.

## PasswordResetFinishBody

The body of `POST /api/auth/password-reset/finish`.

- `token` *string*, **required** — The token from the link: 64 lowercase hex characters.
- `password` *string*, **required** — The new password: at least 8 characters and at most 1024 bytes, not blank. Used exactly as sent.
- `totp_code` *string or null* — Six-digit authenticator code, when the link asks for `totp`.
- `passkey` *[`PasswordResetPasskeyBody`](#passwordresetpasskeybody) or null* — Passkey assertion, when the link asks for `passkey`.
- `recovery_code` *string or null* — One of the account's recovery codes, in place of the authenticator code or passkey: 16 letters and digits, case, spaces and hyphens ignored. Finishing with one also removes the account's authenticator, passkeys and other codes.

## PasswordResetLinkBody

The body of `POST /api/auth/password-reset/check` and
`POST /api/auth/password-reset/passkey`.

- `token` *string*, **required** — The token from the link: 64 lowercase hex characters.

## PasswordResetLinkState

What a working reset link needs to finish.

- `second_factor` *[`ResetFactor`](#resetfactor)*, **required** — The second factor the finish step asks for.
- `recovery_code` *boolean*, **required** — Whether the account has an unused recovery code, which the finish step takes (`recovery_code`) in place of `second_factor`.
- `recovery_delay_days` *integer (int32) or null* — For an account with a second factor, the days a recovery started from this link (`POST /api/auth/password-reset/recovery`) waits before it completes on its own; `null` when only an administrator's approval completes it, or when the account has no second factor. At least 0.

## PasswordResetPasskeyBody

A passkey assertion in the finish body.

- `challenge_id` *string*, **required** — The challenge from `POST /api/auth/password-reset/passkey`.
- `credential` *any JSON*, **required** — W3C PublicKeyCredential from `navigator.credentials.get()`, as the browser serializes it: an authentication assertion (`response.authenticatorData`, `clientDataJSON`, `signature`, `userHandle`), binary fields base64url-encoded.

## PasswordResetRecoveryBody

The body of `POST /api/auth/password-reset/recovery`.

- `token` *string*, **required** — The token from the link: 64 lowercase hex characters. At least 64 characters; at most 64 characters; matches `^[0-9a-f]{64}$`.
- `password` *string*, **required** — The password the recovery sets when it completes: at least 8 characters and at most 1024 bytes, not blank. Used exactly as sent.

## PasswordResetRecoveryStarted

The answer to a started recovery.

- `ok` *boolean*, **required** — Always true.
- `completes_at` *string (date-time) or null* — When the recovery becomes due to complete on its own unless it is cancelled. From then on a sweep (they run every minute) may complete it, while the account is enabled and still has the verified address the recovery started from; it may stay pending after this time. `null` when it waits for an administrator's approval.

## PasswordSet

JSON body after a password was set.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `revoked_sessions` *integer (int64)*, **required** — Portal sessions of that user revoked by the change (the caller signs in again). At least 0.

## PatchDefaultAdminControls

`PATCH /api/users/default-admin-controls` body.

- `changes` *[`DefaultSwitchChanges`](#defaultswitchchanges)*, **required** — The default switches to change and their new values. Switches it does not name keep their stored value, so two Owners editing different switches do not undo each other.

## PatchDefaultControls

`PATCH /api/users/default-controls` body.

- `changes` *[`ControlOverrides`](#controloverrides)*, **required** — The new default of each control to change; a control left out (or `null`) keeps its stored value.

## PatchPatronSharing

`PATCH /api/sharing/library` and `PATCH /api/sharing/me` body.

- `places` *boolean or null* — Whether places in a book are shown; left out or `null`, it keeps its value.
- `reviews` *boolean or null* — Whether written reviews are shown; left out or `null`, it keeps its value.
- `stats` *boolean or null* — Whether listening is shown on the Stats page; left out or `null`, it keeps its value.

## PatchPreferencesBody

A partial preferences update: each field left out (or, but for
`discover_language`, given as `null`) keeps its stored value. Keys the
body names besides these are ignored.

- `default_view` *string or null* — Replacement landing view when set.
- `disabled_shelves` *array of string or null* — Replacement hidden-shelf list when set.
- `discover_sort` *string or null* — Replacement Discover sort key when set.
- `discover_sort_dir` *string or null* — Replacement Discover sort direction when set.
- `discover_language` *string or null* — Language of catalog search and the Discover shelves. Present with a value (a code, or `__all__` for every language) sets it; present as `null` clears it, so search uses the browser's and the shelves the languages the caller listens in (English when none is known); left out leaves it unchanged.
- `discover_excluded_sources` *array of string or null* — Replacement excluded-store list when set.
- `theme` *string or null* — Replacement appearance preference when set (`system`, `light`, `dark`).
- `taste_chart` *[`TasteChart`](#tastechart) or null* — Replacement chart for My Taste when set.
- `library_layout` *[`LibraryLayout`](#librarylayout) or null* — Replacement Library layout when set.
- `store_search_layout` *[`StoreSearchLayout`](#storesearchlayout) or null* — Replacement store search layout when set.
- `discover_layout` *[`DiscoverLayout`](#discoverlayout) or null* — Replacement Discover layout when set.
- `show_taste_match` *boolean or null* — Whether books show how well they match the caller's taste, when set.

## PatchProfileRequest

JSON body for `PATCH /api/auth/profile`.

- `display_name` *string or null* — Replacement display name; empty or whitespace clears the field.
- `email` *string or null* — Replacement email; empty or whitespace clears the field.
- `avatar_source` *string or null* — Picture choice (`auto`, `monogram`, `gravatar`, `upload`, or `sso:{id}`).

## PatchSettingsRequest

Body for `PATCH /api/settings`.

- `settings` *array of [`SettingsUpdate`](#settingsupdate)*, **required** — Key/value pairs to validate, persist, and reload.
- `expected_output_revision` *integer (int64) or null* — `core.output` document revision the client read (`output_revision` in `GET /api/settings`). When set and stale, an `output.*` update is rejected with 409.

## PatchUserAdminControls

`PATCH /api/users/{id}/admin-controls` body.

- `changes` *[`OverrideSwitchChanges`](#overrideswitchchanges)*, **required** — The switches to change for this Administrator: `on` or `off` sets the switch for them alone, `default` follows the library's default again. Switches it does not name keep what they had, so two Owners editing different switches do not undo each other.

## PatchUserControls

`PATCH /api/users/{id}/controls` body.

- `changes` *[`ControlChanges`](#controlchanges)*, **required** — The controls to change for this patron and how; a control left out (or `null`) keeps what it had.

## PatchUserRequest

Partial profile, role, or status patch for a first-party user.

- `role` *string or null* — Replacement role (`owner` / `administrator` / `member`) when present.
- `status` *string or null* — Replacement status (`active` / `disabled`) when present.
- `display_name` *string or null* — Replacement display name when present.
- `login_name` *string or null* — Replacement local login name when present.
- `email` *string or null* — Replacement email when present.

## PathSanitizationMode

How to sanitize storage path segments when [`crate::OutputConfig::replacement_characters`]
is empty (explicit rules always win).

Type: one of `auto`, `windows`, `posix`, `s3`, `none`

## PatronOfferJson

One notifier a patron may pick for a type.

- `plugin_instance_id` *string*, **required** — The notifier instance.
- `name` *string*, **required** — Its name.
- `default_on` *boolean*, **required** — Whether the type goes there when the patron chose nothing.

## PatronPlaceJson

One other patron in the book.

- `patron` *[`QueueWisher`](#queuewisher)*, **required** — Who, with what their picture is made from.
- `place` *[`PlaceJson`](#placejson)*, **required** — How far they are.

## PatronRatingJson

The mean of the stars the reviews' writers gave. Each score is absent
unless at least three of them gave it.

- `overall` *number (double) or null* — Mean overall rating, absent when fewer than three writers gave one.
- `performance` *number (double) or null* — Mean narration rating, absent when fewer than three writers gave one.
- `story` *number (double) or null* — Mean story rating, absent when fewer than three writers gave one.
- `rating_count` *integer*, **required** — How many writers `overall` averages; 0 while it is absent. At least 0.
- `performance_count` *integer*, **required** — How many writers `performance` averages; 0 while it is absent. At least 0.
- `story_count` *integer*, **required** — How many writers `story` averages; 0 while it is absent. At least 0.

## PatronReviewJson

One patron's review, as other patrons read it.

- `author` *[`QueueWisher`](#queuewisher)*, **required** — Who wrote it: a display name, when they set one, and a picture.
- `title` *string or null* — Its headline.
- `text` *string*, **required** — Its text, plain.
- `rating_overall` *number (double) or null* — The writer's overall rating, 0.5 to 5.
- `rating_performance` *number (double) or null* — The writer's narration rating, 0.5 to 5.
- `rating_story` *number (double) or null* — The writer's story rating, 0.5 to 5.
- `written_at` *string*, **required** — When the text last changed (RFC 3339).

## PatronReviewsJson

`GET /api/works/{work_id}/reviews` answer.

- `enabled` *boolean*, **required** — Whether the library shows patrons each other's reviews; when false, nobody's are listed.
- `sharing` *boolean*, **required** — Whether the caller shows the others theirs; when false, nobody's are listed. True for the operator, who has none.
- `reviews` *array of [`PatronReviewJson`](#patronreviewjson)*, **required** — This page's reviews, the newest first.
- `total` *integer*, **required** — All of the book's patron reviews but the caller's own. At least 0.
- `rating` *[`PatronRatingJson`](#patronratingjson)*, **required** — The stars of all of them.
- `page` *integer*, **required** — The 1-based page this is. At least 0.
- `has_more` *boolean*, **required** — Whether a further page has more.

## PatronScope

Which part of the library a patron sees.

- `rules` *array of [`ScopeRule`](#scoperule)* — Visibility rules, at most 16 and 1,024 bytes as JSON. Empty means every book is visible. At most 16 items.
- `explicit` *[`ExplicitContent`](#explicitcontent)* — Whether books marked explicit are visible; left out means `allow`.

## PatronSettings

A patron's notification settings.

- `types` *array of [`PatronTypeJson`](#patrontypejson)*, **required** — Patron types administrators offer a notifier for.
- `destinations` *array of [`DestinationJson`](#destinationjson)*, **required** — The patron's own destinations.
- `notifiers` *array of [`NotifierJson`](#notifierjson)*, **required** — Notifiers the patron can add a destination on.

## PatronSharing

What the library lets its patrons see of each other.

- `places` *boolean* — Whether the player shows where the other patrons are in a book.
- `reviews` *boolean* — Whether a book's page shows the reviews the other patrons wrote.
- `stats` *boolean* — Whether the Stats page shows the patrons' listening to each other.

## PatronStats

Answer of `GET /api/stats/patrons`.

- `state` *[`PatronStatsState`](#patronstatsstate)*, **required** — Whether patrons are listed, and why not.
- `notice` *boolean*, **required** — Whether to tell the caller that patrons see each other's listening: true until they have answered.
- `span` *[`SpanJson`](#spanjson)*, **required** — The days the leaderboard is over.
- `patrons` *array of [`QueueWisher`](#queuewisher)*, **required** — The patrons who show their listening, the caller included.
- `board` *array of [`BoardRow`](#boardrow)*, **required** — How each of them did in the period, the most time heard first.
- `now` *array of [`NowPlaying`](#nowplaying)*, **required** — Who is listening right now.
- `latest` *array of [`ListenEvent`](#listenevent)*, **required** — The latest listens of the last 30 days, the newest first.
- `awards` *array of [`AwardJson`](#awardjson)*, **required** — Awards for the last 30 days; one nobody earned is left out.
- `together` *array of [`TogetherJson`](#togetherjson)*, **required** — Books the caller is in the middle of together with others.
- `year` *[`SharedYear`](#sharedyear)*, **required** — This calendar year, over all of them.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The works named above, each once.

## PatronStatsState

Why an answer holds patrons or none.

Type: one of `on`, `hidden`, `off`

## PatronTypeJson

One patron type and what the patron chose for it.

- `id` *string*, **required** — Type id.
- `title` *string*, **required** — Title.
- `offers` *array of [`PatronOfferJson`](#patronofferjson)*, **required** — Notifiers offered for it.
- `chosen` *boolean*, **required** — Whether the patron made a choice; without one the defaults apply.
- `enabled` *boolean*, **required** — The patron's preference, not a delivery result: `false` keeps the type in the inbox only. `true` when nothing is chosen, in which case the offers' defaults pick where it goes.
- `destination_ids` *array of string*, **required** — The destinations the patron saved for it, when chosen. These are saved choices, not live targets: routing skips one whose notifier is no longer offered for the type, so check `offers` before showing one as eligible or sending the list back.

## PendingLinkView

What a link address asks the caller to confirm.

- `plugin_key` *string*, **required** — Provenance-qualified key of the plugin that asks.
- `plugin_name` *string*, **required** — The plugin's name.
- `label` *string*, **required** — How the plugin names the outside account.
- `display_name` *string or null* — The signed-in patron the account would be linked to.

## PendingRecovery

One pending recovery in the administrators' list.

- `user_id` *integer (int64)*, **required** — The user recovering (`users.id`).
- `display_name` *string or null* — Their display name, when they have one.
- `role` *string*, **required** — Their role: `owner`, `administrator` or `member`.
- `email` *string*, **required** — The verified address the reset link went to.
- `started_at` *string (date-time)*, **required** — When it started; approving or refusing passes it back, so a recovery started again since is not acted on unseen.
- `completes_at` *string (date-time) or null* — When it becomes due to complete on its own. From then on a sweep (they run every minute, up to 100 due recoveries each) may complete it, while the account is enabled and still has the verified address the recovery started from; it may stay pending after this time. `null` while only an approval completes it, including while the account's current role differs from the role the recovery started as, whose wait this is; should the account return to that role, the wait applies again.
- `actionable` *boolean*, **required** — Whether the caller may approve or refuse it: the provisioning rules allow them to act on this account (an Administrator only on a Member, and only with member management on; an Owner's recovery needs the operator or an elevated Owner), and it is not their own.

## PendingRecoveryPage

One page of pending recoveries.

- `recoveries` *array of [`PendingRecovery`](#pendingrecovery)*, **required** — The page, by user id.
- `next_after` *integer (int64) or null*, **required** — The `after` to pass for the next page: the last user id this page scanned, which may not be the last one listed, since a recovery whose account could not be read is skipped. `null` when the scan found nothing more. Keep asking until it is `null`: a page may be empty with a cursor, and a page shorter than `limit` does not mean the list ended, since the database may cap a page.

## Permissions

What a patron may do, as apps read it.

- `download` *boolean*, **required** — Whether the patron may download items to the device.
- `update` *boolean*, **required** — Always false: apps edit nothing.
- `delete` *boolean*, **required** — Always false.
- `upload` *boolean*, **required** — Always false.
- `createEreader` *boolean*, **required** — Always false.
- `accessAllLibraries` *boolean*, **required** — Always true: the libraries listed are the ones the patron sees.
- `accessAllTags` *boolean*, **required** — Always true.
- `accessExplicitContent` *boolean*, **required** — Always true: scope, not an explicit flag, decides visibility.
- `selectedTagsNotAccessible` *boolean*, **required** — Always false.

## PersonAboutJson

Who a person is: the biography and picture to show, each from the first
source that has one. This library's own biography comes first, then a
store's, then the metadata providers' by plugin key.

- `biography` *[`PersonBiographyJson`](#personbiographyjson) or null* — The biography; absent when no source has one.
- `picture` *[`PersonPictureJson`](#personpicturejson) or null* — The picture; absent when no source has one.
- `filling` *boolean*, **required** — True while a lookup queued for this page has not finished: read the page again when the caller's jobs change.
- `editable` *boolean*, **required** — True when the caller may write this library's own biography (`PUT /api/contributors/{id}/biography`).

## PersonalSyncRequestBody

Body of the personal-sync route.

- `enabled` *boolean*, **required** — Whether the account's position, finished, ratings and reviews sync.

## PersonalSyncView

The patron's own state that syncs with one store account, for the
Accounts page (`docs/adr/store-personal-state.md`).

- `enabled` *boolean*, **required** — Whether position, finished, ratings and reviews sync with the account.
- `reads` *array of string*, **required** — The fields Bookclerk reads from the store: `position`, `finished`, `ratings`, `review`.
- `writes` *array of string*, **required** — The fields Bookclerk writes to the store. A review is written only when the patron ticks "Also post on the store" for it.
- `pulled_at` *string or null* — When the last pull finished (RFC 3339).
- `pushed_at` *string or null* — When the last push finished (RFC 3339).
- `last_error` *string or null* — Why the last sync failed, when it did.

## PersonBiographyJson

The biography a person page shows.

- `text` *string*, **required** — The biography as plain text; a blank line separates paragraphs.
- `source` *[`PersonCreditJson`](#personcreditjson) or null* — Where it came from; absent for one this library wrote.

## PersonCreditJson

Where a biography or picture came from, for its credit line.

- `provider` *string*, **required** — PluginKey of the store or metadata provider that gave it.
- `name` *string or null* — Who wrote or publishes it, as the provider names them; for a store's own text, the store's name. Absent when that store is no longer registered here.
- `url` *string or null* — The page it was read from. A store's page is absent for a caller who may not see store links.
- `credit` *string or null* — Who made the picture, when the source says; show it with the picture.
- `licence` *string or null* — The licence it is shared under: an SPDX identifier for a biography, a plain name for a picture.

## PersonPageJson

`GET /api/contributors/{id}`.

- `id` *string*, **required** — The person's id: the one asked for, or the one it merged into.
- `name` *string*, **required** — Display name.
- `store` *[`StoreTextJson`](#storetextjson)*, **required** — What a store says about the person.
- `about` *[`PersonAboutJson`](#personaboutjson)*, **required** — Their biography and picture, with where each came from.
- `held` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — Their books the library holds, by title.
- `series` *array of [`PersonSeriesJson`](#personseriesjson)*, **required** — The series of their books, by name.
- `others` *array of [`Recommendation`](#recommendation)*, **required** — Their other books the pool knows, newest first. A book sold in one of the caller's languages is shown as sold in it.
- `other_languages` *array of [`LanguageGroupJson`](#languagegroupjson)*, **required** — The books of `held` and `others` in languages the caller does not read, one group a language, most books first. The caller's languages are those of their Discover shelves: the one chosen in Preferences, else the ones they listen in. A book in none of the groups is in one of them, or in a language no store gave.
- `recordings` *array of [`WorkRecordingsJson`](#workrecordingsjson)*, **required** — What the works of `held` and `others` are recorded as, by work id: each work is listed once above, whatever forms it comes in. A work whose recordings are of no known kind is left out.
- `works` *array of [`PersonWorkJson`](#personworkjson)*, **required** — What they did in each work of `held` and `others`, and the formats it comes in, by work id. A page sorts its books by these: what someone wrote, what they only read, and their comics and podcasts.
- `read_by` *array of [`CollaboratorJson`](#collaboratorjson)*, **required** — The narrators of the works they wrote, most works first, without themselves.
- `reads` *array of [`CollaboratorJson`](#collaboratorjson)*, **required** — The authors of the works they read, most works first, without themselves.
- `genres` *array of [`GenreRowJson`](#genrerowjson)*, **required** — The top genres of `others`, for someone who reads more than they write; empty for anyone else.
- `follow` *[`Follow`](#follow) or null* — The caller's follow of the person; absent when they do not follow them.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the person's books go with the caller's taste together, 0 to 100: the average of the matches known among `held` and `others`; absent when fewer than two are.

## PersonPictureJson

The picture a person page shows.

- `image_path` *string*, **required** — Same-origin path of the picture.
- `source` *[`PersonCreditJson`](#personcreditjson)*, **required** — Where it came from.

## PersonRoleJson

What a person did in a work.

Type: one of `author`, `narrator`

## PersonSeriesJson

A series on a person page.

- `id` *string*, **required** — The series' id.
- `name` *string*, **required** — Display name.
- `work_ids` *array of string*, **required** — The person's books in it that the page shows, each one of `held` or `others`.

## PersonWorkJson

A person's part in one work of their page.

- `work_id` *string*, **required** — The work, one of `held` or `others`.
- `roles` *array of [`PersonRoleJson`](#personrolejson)*, **required** — What they did in it; both for an author who reads their own book.
- `formats` *array of [`WorkFormatJson`](#workformatjson)*, **required** — The formats the library or a store has it in, in the order of the format tabs; empty when none is known.

## PinBody

Body of `PUT /api/library/listings/{id}/pin`.

- `edition_id` *string*, **required** — The edition the listing sells.

## Ping

`GET /ping`: `{ "success": true }`.

- `success` *boolean*, **required** — Always true.

## PinJson

A listing's pin.

- `listing_id` *string*, **required** — The listing.
- `edition_id` *string*, **required** — The edition it is pinned to, and now sells.
- `moved_from` *string or null* — The edition it sold before, when the pin moved it; absent when it already sold the pinned edition.

## PinnedSchemaSummary

The settings schema pinned for a plugin, as the API renders it.

- `manifest_id` *string*, **required** — Manifest id (display alias) at pin time.
- `schema_sha256` *string*, **required** — Fingerprint of the normalized schema.
- `package_version` *string*, **required** — Semver package version that produced the pinned schema.
- `recorded_at` *string*, **required** — RFC 3339 time of the last pin.
- `recorded_by_node` *string*, **required** — Node that recorded the last pin.
- `settings` *array of [`SettingSpec`](#settingspec)*, **required** — Declared settings.

## PlaceJson

How far somebody is in the edition the caller plays.

- `finished` *boolean*, **required** — Whether they finished the book, in any edition or elsewhere.
- `comparable` *boolean*, **required** — Whether their place can be put on this edition's timeline; the fields below are null when it cannot (an abridged or dramatised edition, or one cut into other chapters).
- `chapter` *integer or null* — The number of the chapter they are in, from 1; null for one who finished, or when the edition has no chapters. At least 0.
- `chapters_heard` *integer or null* — How many chapters they have heard to the end, counted from the first; null when the edition has no chapters. At least 0.
- `position_ms` *integer (int64) or null* — The furthest place they have heard, in milliseconds on this edition's timeline; its end for one who finished, null when that is not known. At least 0.

## PlacementView

Scheduler placement of one instance: the operator's intent and the last
pass's result.

- `replicas` *integer or `all`*, **required** — A replica count (0 stops every replica) or `"all"`.
- `constraints` *array of string*, **required** — Label constraints every chosen node must satisfy.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision of the intent.
- `placed` *integer (int32)*, **required** — Replicas the last scheduler pass placed. At least 0.
- `detail` *string*, **required** — Why fewer than requested are placed; empty when satisfied.
- `scheduled_at` *string*, **required** — RFC 3339 time the scheduler last changed the status.
- `updated_at` *string*, **required** — RFC 3339 time of the last intent write.

## PlanConflict

`POST /api/library/scan` and `POST /api/library/acquire` `409` body: the two conflicts a plan can hit.

Type: [`ScanPlanResponse`](#scanplanresponse) or [`ActionResponse`](#actionresponse)

## PlaybackManifestJson

`GET /api/library/editions/{id}/playback` answer.

- `edition_id` *string*, **required** — The edition.
- `work_id` *string or null* — Its work.
- `title` *string*, **required** — The edition's display title.
- `playable` *boolean*, **required** — True when this node holds a copy the caller may play. False when the library has not acquired the edition, no destination of this node holds it, or the caller may not take it.
- `duration_ms` *integer (int64) or null* — Runtime in milliseconds: the last player's report when the caller has one, else the catalog's, to the minute; null when neither is known. At least 0.
- `tracks` *array of [`TrackJson`](#trackjson)*, **required** — The tracks in play order, those of `language` when each language has files of its own; empty when not playable. A session's answer adds the stream paths.
- `progress` *[`ProgressJson`](#progressjson) or null* — The caller's progress; null before they first play it.
- `bookmarks` *array of [`BookmarkJson`](#bookmarkjson)*, **required** — The caller's bookmarks on the timeline of `language`, in timeline order. One made in another language is at the same point of the same chapter, and left out when the two languages' chapters do not match.
- `chapters` *array of [`ChapterSpan`](#chapterspan)*, **required** — The chapters the edition plays in `language`, in pre-order, each ending where the next starts and the last at `duration_ms`; empty when it has none in that language.
- `languages` *array of string*, **required** — The languages the caller can choose between (normalized codes, `en`), the files' default first: only when this node's copy holds a stream per language or was written once per language; empty otherwise, and a player shows no choice.
- `language` *string or null* — The language a session would play and `duration_ms` and `chapters` describe: the `language` asked for, else the one the caller's position is in, else the edition's own, else the files' default. Null when `languages` is empty.

## PlaybackQueueBody

`PUT /api/playback/queue` body: the whole list of what is up next.

- `works` *array of string*, **required** — The ids of the works, the next one first: at most 50, each once and at most 128 bytes. An empty list clears the queue.

## PlaybackQueueJson

The books up next.

- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The books, the next one first. One the caller may no longer see is left out.

## PlaybackSession

A playback session, as `POST /api/items/{id}/play` answers.

- `id` *string*, **required** — The session id; apps send it back to sync and close.
- `userId` *string*, **required** — The patron's id.
- `libraryId` *string*, **required** — The library id.
- `libraryItemId` *string*, **required** — The item id.
- `bookId` *string*, **required** — The media id: the item id.
- `episodeId` *string or null* — Always null.
- `mediaType` *string*, **required** — Always [`MEDIA_TYPE_BOOK`].
- `mediaMetadata` *[`BookMetadata`](#bookmetadata)*, **required** — The book's metadata.
- `chapters` *array of [`Chapter`](#chapter)*, **required** — The book's chapters.
- `displayTitle` *string*, **required** — The title apps show.
- `displayAuthor` *string*, **required** — The author apps show.
- `coverPath` *string or null* — A cover path apps test for presence.
- `duration` *number (double)*, **required** — The book's length in seconds.
- `playMethod` *integer (int32)*, **required** — How the app plays: 0, direct play of the stored files. At least 0.
- `mediaPlayer` *string*, **required** — The player the app reported.
- `deviceInfo` *[`SessionDevice`](#sessiondevice)*, **required** — The device the session was opened from.
- `serverVersion` *string*, **required** — [`crate::COMPATIBLE_SERVER_VERSION`].
- `date` *string*, **required** — The day the session started, `YYYY-MM-DD` in UTC.
- `dayOfWeek` *string*, **required** — The weekday the session started, in English.
- `timeListening` *number (double)*, **required** — Seconds listened in this session.
- `startTime` *number (double)*, **required** — Where the session started, in seconds.
- `currentTime` *number (double)*, **required** — Where the patron is, in seconds.
- `startedAt` *integer (int64)*, **required** — When the session started, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When it last synced, in epoch milliseconds.
- `audioTracks` *array of [`AudioTrack`](#audiotrack)*, **required** — The tracks to play, in order.
- `libraryItem` *[`LibraryItem`](#libraryitem) or null* — The item, expanded.

## PlaybackSyncBody

`POST /api/playback/sessions/{id}/sync` and `.../close` body: where
the listener is.

- `position_ms` *integer (int64)*, **required** — Position on the edition's timeline, in milliseconds from its start (at most sixty days). At least 0.
- `listened_ms` *integer (int64)*, **required** — Milliseconds listened since this session's last report, as the player counted them; left out reads as 0. At least 0.
- `duration_ms` *integer (int64) or null* — The edition's whole runtime in milliseconds, when the player knows it; left out or `null` keeps the stored one. At least 0.

## PlayBody

`POST /player/api/items/{id}/play`: what an app asks for when it starts
playing. Tracks always play directly, whatever it asks.

- `deviceInfo` *[`DeviceInfoBody`](#deviceinfobody) or null* — The device, named in the patron's session list.
- `forceDirectPlay` *boolean or null* — Whether the app asks for direct play; tracks always play directly.
- `forceTranscode` *boolean or null* — Whether the app asks for transcoding; it gets direct tracks too.
- `mediaPlayer` *string or null* — The app's player, shown in the session list.

## PlayerConsentBody

`POST /api/auth/player-consent` body.

Includes every field of [`PlayerConsentParams`](#playerconsentparams).

- `approve` *boolean*, **required** — True to let the app sign in; false to decline.

## PlayerConsentPage

`GET /api/auth/player-consent` answer: what the consent page shows.

- `app_name` *string*, **required** — The app asking, as the page names it.
- `display_name` *string or null* — The signed-in patron's display name.

## PlayerConsentParams

The consent page's parameters, as the app passed them on.

- `redirect_uri` *string*, **required** — The return address from `/player/auth/openid`: the library's mobile-redirect path with the app's address as `app`.
- `code_challenge` *string*, **required** — The PKCE S256 challenge.
- `state` *string or null* — The app's state.

## PlayerConsentRedirect

`POST /api/auth/player-consent` answer.

- `redirect` *string*, **required** — Where to send the browser: the library's own way back to the app, with a code or the refusal.

## PlayerKindParam

The kind of first-party player that opens a session. Outside player
apps open theirs through the player API.

Type: one of `web`, `desktop`

## PlayerLoginResponse

The answer to a sign-in, a token refresh, `POST /api/authorize` and
the browser sign-in's callback.

- `user` *[`User`](#user)*, **required** — The signed-in patron, with the card's tokens.
- `userDefaultLibraryId` *string*, **required** — The library an app opens first: the whole library.
- `serverSettings` *[`ServerSettings`](#serversettings)*, **required** — Settings apps read at sign-in.
- `ereaderDevices` *array of object*, **required** — E-reader devices: always empty, the API serves no ebooks.
- `Source` *string*, **required** — How the server was installed; apps only display it.

## PlayerPasswordJson

A player password as Account settings lists it.

- `id` *string*, **required** — Its id, for removing it.
- `label` *string*, **required** — The name the patron gave it.
- `created_at` *string*, **required** — When it was made (RFC 3339).
- `last_used_at` *string or null* — When it last signed an app in (RFC 3339), if ever.

## PlayerPasswordsJson

`GET /api/auth/player-passwords` answer.

- `passwords` *array of [`PlayerPasswordJson`](#playerpasswordjson)*, **required** — The patron's player passwords, newest first.

## PluginArtifactSummary

One downloadable artifact of an installed version, as the API renders
it.

- `target` *string*, **required** — Bookclerk target (`linux-x64-gnu`, …; `any` for packages without platform files).
- `url` *string*, **required** — Where nodes fetch the archive: `https:`, `file:`, or `blob:sha256:<hex>`.
- `archive_sha256` *string*, **required** — Lowercase hex SHA-256 of the archive bytes.
- `payload_root_sha256` *string*, **required** — Payload-root digest of the extracted plugin tree.

## PluginChangeKind

A kind of change a plugin made for a patron, as the patron sees it.

Type: one of `add_wish`, `remove_wish`, `add_follow`, `remove_follow`, `set_position`, `set_finished`, `set_reading_status`, `set_rating`, `remove_rating`, `set_review`, `remove_review`

## PluginChangeView

What a plugin changed for the caller; the same change made again counts
on one entry.

- `plugin_key` *string*, **required** — Provenance-qualified key of the plugin.
- `plugin_name` *string*, **required** — The plugin's name.
- `kind` *[`PluginChangeKind`](#pluginchangekind)*, **required** — What it did.
- `title` *string*, **required** — The book, series or person it did it to, as named then.
- `changes` *integer (int64)*, **required** — How often it did so.
- `changed_at` *string*, **required** — When it last did (RFC 3339).

## PluginConsentApproveRequest

Body for `POST /api/plugins/{id}/consent`.

- `approve` *boolean*, **required** — Must be true; a false value is rejected with 400.
- `grant` *[`PluginGrantOverride`](#plugingrantoverride) or null* — Optional operator overrides applied on top of the manifest request.
- `setting_destinations` *array of [`PluginSettingDestinationApproval`](#pluginsettingdestinationapproval)* — Setting destinations to approve, from the response's `setting_destinations`. An approved destination stays approved while a setting still names it; one left out stays pending, and one no setting names any more is withdrawn.
- `turn_off` *boolean* — Accept an approval that leaves out a scope the plugin cannot run without: the plugin is turned off on every node. Without it such an approval is refused with `required_scope`.

## PluginConsentBrand

Optional branding shown on the plugin consent dialog.

- `name` *string*, **required** — Display name from the portal brand or plugin manifest.
- `bg` *string or null* — Background CSS color from the portal brand, when known.
- `fg` *string or null* — Foreground CSS color from the portal brand, when known.
- `accent` *string or null* — Accent CSS color from the portal brand, when known.
- `logo` *string or null* — Same-origin logo: the host-served embed path, or a 128 px copy of the remote logo the plugin names.

## PluginConsentLimits

Host-capped resource defaults shown on the consent dialog.

- `cpu_ms` *integer (int32)*, **required** — Requested workerd CPU budget in milliseconds. At least 0.
- `subrequests` *integer (int32)*, **required** — Requested workerd subrequest budget. At least 0.
- `max_cpu_ms` *integer (int32)*, **required** — Host hard cap for workerd CPU milliseconds. At least 0.
- `max_subrequests` *integer (int32)*, **required** — Host hard cap for workerd subrequests. At least 0.
- `disk_mib` *integer (int32)*, **required** — Default plugin state disk budget in mebibytes. At least 0.
- `max_disk_mib` *integer (int32)*, **required** — Host hard cap for plugin state disk in mebibytes. At least 0.
- `memory_mib` *integer (int32)*, **required** — Default jail memory in mebibytes. At least 0.
- `max_memory_mib` *integer (int32)*, **required** — Host hard cap for jail memory in mebibytes. At least 0.
- `cpu_cores` *number (double)*, **required** — Manifest / default jail CPU in cores (2 d.p.).
- `max_cpu_cores` *number (double)*, **required** — Host max jail CPU in cores (2 d.p.).
- `jail_cpu_cores` *number (double) or null* — Optional `[plugins.jail]` ceiling in cores.
- `extra_processes` *integer (int32)*, **required** — Default extra process/thread budget (native consent). At least 0.
- `max_extra_processes` *integer (int32)*, **required** — Host hard cap for extra process budget. At least 0.
- `known_bindings` *array of string*, **required** — Suggested / default host bindings operators may grant.

## PluginConsentPending

The difference between a plugin's request and its stored grant.

- `lines` *array of string*, **required** — Operator-facing lines naming every capability awaiting consent, the same lines `bookclerk plugins info` and `bookclerk plugins approve` print; empty when the stored grant covers the request.
- `domains` *array of string*, **required** — Fetch host patterns the request adds (`*` is any public host).
- `tcp` *array of [`TcpGrantView`](#tcpgrantview)*, **required** — TCP `host:ports` the request adds, narrowed to the new ports.
- `addressCidrs` *array of string*, **required** — CIDRs the request adds.
- `allowUndeclaredPublicRedirects` *boolean*, **required** — Whether the request newly asks to follow undeclared public redirects.

## PluginConsentResponse

Consent dialog payload for one plugin.

- `plugin_id` *string*, **required** — Plugin id whose grant is being reviewed.
- `plugin_key` *string*, **required** — Canonical PluginKey for this install (empty when unknown).
- `provenance` *string*, **required** — Host-evaluated provenance label.
- `runtime` *string*, **required** — Guest runtime (`native` or `workerd`) — drives which controls are enforceable.
- `request` *[`PluginGrantView`](#plugingrantview)*, **required** — Manifest-derived grant the plugin is asking for.
- `scopes` *array of [`ConsentScopeView`](#consentscopeview)*, **required** — What the request's consent scopes mean, one row per scope.
- `covered` *boolean*, **required** — True when an existing on-disk grant already satisfies the request.
- `summary` *array of string*, **required** — Operator-facing bullet list of requested capabilities.
- `existing` *[`PluginGrantView`](#plugingrantview) or null* — Previously approved grant, when one is stored.
- `pending` *[`PluginConsentPending`](#pluginconsentpending) or null* — What the request asks for beyond the stored grant (a plugin upgrade that widened its capabilities); absent when no grant is stored. The plugin keeps running under the stored grant until these are approved.
- `brand` *[`PluginConsentBrand`](#pluginconsentbrand) or null* — Optional portal or manifest branding for the dialog.
- `limits` *[`PluginConsentLimits`](#pluginconsentlimits)*, **required** — Host-capped resource defaults (workerd budgets + shared disk). Always set.
- `host_user_agent` *string*, **required** — The `User-Agent` this host sends for the plugin's requests, except to the request's `ownUserAgentHosts`.
- `setting_destinations` *array of [`PluginSettingDestinationView`](#pluginsettingdestinationview)*, **required** — The destination each network setting (`network = "fetch"` or `"tcp"`) names on each instance, and whether it is approved. Empty when the plugin declares no network setting. A `pending` row is not reachable until it is approved; `covered` is false while one is.
- `bucket_destinations` *array of [`BucketDestinationOption`](#bucketdestinationoption)* — The storage destinations deployed on this node, for mapping the request's `bucket:<BINDING>` bindings. Empty when the plugin declares no `[[buckets]]`.

## PluginDeploymentChanged

`PUT /api/config/plugin-instances/{id}/deployments/{node_id}` body: the
deployment row after the write.

- `deployment_id` *string*, **required** — Deployment row id.
- `plugin_instance_id` *string*, **required** — Instance the row belongs to.
- `node_id` *string*, **required** — Node the row targets.
- `desired` *[`DesiredState`](#desiredstate)*, **required** — Desired state now stored.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision after the write.

## PluginDeploymentView

This node's view of one deployment row, with its latest observation.

- `deployment_id` *string*, **required** — Deployment row id.
- `node_id` *string*, **required** — Node the row targets.
- `desired` *[`DesiredState`](#desiredstate)*, **required** — What the row asks the node to do: `present` / `absent` from an operator, `placed` / `unplaced` from the scheduler.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision of the desired row.
- `status` *string or null* — Latest observation status from that node, when it reported one.
- `detail` *string or null* — Observation detail (error text, redacted).
- `applied_config_revision` *integer (int64) or null* — Document revision the running guest applied.
- `observed_at` *string or null* — RFC 3339 time of the observation.

## PluginGrantOverride

Operator-supplied grant fields that replace matching request values.

- `networkMode` *string or null* — Override egress mode (`deny` or `outbound`) when set.
- `domains` *array of string or null* — Override approved hostnames when set.
- `tcp` *array of [`TcpGrantView`](#tcpgrantview) or null* — Override raw TCP grants when set.
- `addressCidrs` *array of string or null* — Override address-space CIDRs when set.
- `allowUndeclaredPublicRedirects` *boolean or null* — Override undeclared-public-redirect permission when set.
- `ownUserAgentHosts` *array of string or null* — Override the hosts that keep the plugin's own `User-Agent` when set. Each entry must be one the request lists; leaving one out sends the host's agent there instead.
- `scopes` *array of string or null* — The consent scopes to approve, each one the request lists; one left out is refused and not asked again. When absent, every requested scope is approved except those refused before.
- `bindings` *array of string or null* — Override approved bindings when set. Entries are host binding names (`config`, `secrets`, `work_fs`, `oauth`, `sockets`) and the manifest tokens the consent request lists (`database:<NAME>`, `kv:<BINDING>`, `queue:<BINDING>`, `queue_consumer:<queue>`, `cron:<schedule>`, `webhook:<name>`, `webhook_respond:<name>`, `notify:<type>`). A manifest token must match one in the request exactly; leaving one out narrows the grant.
- `hostFileTargets` *map of string to string or null* — Point approved `host_file:<path>` paths elsewhere when set: manifest path to an absolute path on the computer that runs the plugin, read in its place without the plugin knowing. An empty value reads the manifest path again. A target inside a protected folder is refused. Left out, the stored targets stay.
- `bucketTargets` *map of string to [`BucketTargetView`](#buckettargetview) or null* — Map approved `bucket:<BINDING>` bindings when set: binding name to a storage destination (plugin instance id) and a non-empty prefix inside it. A binding left out is approved but not handed to the plugin. Left out, the stored targets stay for the bindings still approved.
- `compatibilityFlags` *array of string or null* — Override compatibility flags when set.
- `cpuMs` *integer (int32) or null* — Override workerd CPU milliseconds when set. At least 0.
- `subrequests` *integer (int32) or null* — Override workerd subrequest budget when set. At least 0.
- `diskMib` *integer (int32) or null* — Override disk budget in mebibytes when set. At least 0.
- `memoryMib` *integer (int32) or null* — Override jail memory in mebibytes when set. At least 0.
- `cpuCores` *number (double) or null* — Jail CPU in cores (2 d.p.); converted to Spec percent server-side.
- `extraProcesses` *integer (int32) or null* — Extra process/thread budget (native); ignored for workerd. At least 0.

## PluginGrantView

Operator-facing grant JSON: CPU as cores (not Spec percent).

- `pluginKey` *string*, **required** — Canonical provenance-qualified PluginKey.
- `pluginId` *string*, **required** — Plugin id this grant applies to.
- `entrypoints` *array of string*, **required** — Exported entrypoints the operator approved (`storefront`, `cli`, …).
- `scopes` *array of string*, **required** — Consent scopes: which events the plugin may receive and publish, and whether it learns who they are about.
- `refusedScopes` *array of string* — Scopes an Administrator reviewed and refused; they are not pending.
- `jobs` *array of string*, **required** — Approved job trigger types.
- `networkMode` *string*, **required** — Approved egress mode (`deny` or `outbound`).
- `domains` *array of string*, **required** — Hostnames the operator approved for egress.
- `manifestDomains` *array of string*, **required** — Destinations requested by the current manifest.
- `operatorAddedDomains` *array of string*, **required** — Operator-added destinations beyond the manifest.
- `operatorDeniedDomains` *array of string*, **required** — Operator-denied destinations still listed by the manifest.
- `tcp` *array of [`TcpGrantView`](#tcpgrantview)*, **required** — Effective raw TCP grants.
- `operatorAddedTcp` *array of [`TcpGrantView`](#tcpgrantview)*, **required** — Operator-added TCP grants.
- `operatorDeniedTcp` *array of [`TcpGrantView`](#tcpgrantview)*, **required** — Operator-denied TCP grants still listed by the manifest.
- `addressCidrs` *array of string*, **required** — Effective address-space CIDRs.
- `operatorAddedCidrs` *array of string*, **required** — Operator-added CIDRs.
- `operatorDeniedCidrs` *array of string*, **required** — Operator-denied CIDRs still listed by the manifest.
- `allowUndeclaredPublicRedirects` *boolean*, **required** — Undeclared public redirect permission.
- `ownUserAgentHosts` *array of string or null* — Hosts (exact or `*.` wildcard) that receive the plugin's own `User-Agent`; every other request carries the host's agent. Absent on a grant approved before this permission existed, which keeps the hosts the plugin's manifest declares.
- `ownUserAgentReason` *string or null* — The plugin's reason for [`Self::own_user_agent_hosts`], from `plugin.toml`.
- `hostEnvReason` *string or null* — The plugin's `[capabilities.host_env]` reason, from `plugin.toml`: why it reads the `host_env:<NAME>` values in [`Self::bindings`].
- `hostFilesReason` *string or null* — The plugin's `[capabilities.host_files]` reason, from `plugin.toml`: why it reads the `host_file:<path>` files in [`Self::bindings`].
- `mediaHostsReason` *string or null* — The plugin's `[capabilities.media_hosts]` reason, from `plugin.toml`: what the `media_host:<host>` hosts in [`Self::bindings`] serve.
- `metricsBlobs` *map of string to array of string* — The blob names each `metrics:<BINDING>` dataset declares, from `plugin.toml`: their values leave the machine as metric attributes.
- `hostFileTargets` *map of string to string* — Where the operator points approved `host_file:<path>` paths instead: manifest path to an absolute path on the computer that runs the plugin. The plugin never sees these.
- `bucketTargets` *map of string to [`BucketTargetView`](#buckettargetview)* — Where the operator mapped each approved `bucket:<BINDING>` binding: binding name to a storage destination (plugin instance id) and the prefix inside it the plugin is confined to.
- `grantRevision` *string*, **required** — SHA-256 of persisted operator consent (no host overlays).
- `authorityRevision` *string*, **required** — SHA-256 of the canonical effective authority.
- `bindings` *array of string*, **required** — Host bindings the operator approved.
- `compatibilityFlags` *array of string*, **required** — Extra compatibility flags stored on the grant.
- `approvedAt` *string*, **required** — RFC 3339 timestamp when the grant was last approved.
- `cpuMs` *integer (int32) or null* — Optional workerd CPU budget in milliseconds. At least 0.
- `subrequests` *integer (int32) or null* — Optional workerd subrequest budget. At least 0.
- `diskMib` *integer (int32) or null* — Optional plugin state disk budget in mebibytes. At least 0.
- `memoryMib` *integer (int32) or null* — Optional jail memory in mebibytes. At least 0.
- `cpuCores` *number (double) or null* — Jail CPU in cores (2 d.p.); absent for workerd.
- `extraProcesses` *integer (int32) or null* — Extra process/thread budget beyond launcher overhead; native only. At least 0.

## PluginInstalled

`POST /api/config/plugins` body: what the install did.

- `created` *boolean*, **required** — True when the version row was written now; false when the same version with the same artifacts was installed already.
- `plugin_instance_id` *string or null* — Id of the plugin's default instance; `null` for a theme, which has none.
- `version` *[`PluginVersionSummary`](#pluginversionsummary)*, **required** — The installed version.

## PluginInstanceConfigChanged

`PUT /api/config/plugin-instances/{id}/config` body: the document after
the write.

- `plugin_instance_id` *string*, **required** — Instance id.
- `revision` *integer (int64)*, **required** — Revision after the write; unchanged when the same write was replayed.
- `settings` *map of string to [`SettingValue`](#settingvalue)*, **required** — Scalar settings now stored.
- `secret_refs` *array of [`InstanceSecretRefV1`](#instancesecretrefv1)*, **required** — Secret refs now stored, the newly sealed secrets included.

## PluginInstanceConfigResponse

`GET /api/config/plugin-instances/{id}/config` body: the stored document
and the configuration the guest receives.

- `plugin_instance_id` *string*, **required** — Instance id.
- `plugin_key` *string*, **required** — Canonical plugin key.
- `revision` *integer (int64)*, **required** — Compare-and-swap revision of the document.
- `settings` *map of string to [`SettingValue`](#settingvalue)*, **required** — Scalar settings the operator wrote.
- `secret_refs` *array of [`InstanceSecretRefV1`](#instancesecretrefv1)*, **required** — Secret refs; ciphertext stays in `encrypted_secrets`.
- `effective` *map of string to any JSON*, **required** — Settings as the guest sees them: schema defaults overlaid with the stored values. Empty when the plugin has no pinned schema.
- `schema` *array of [`SettingSpec`](#settingspec)*, **required** — Declared settings from the pinned schema; empty when there is none.

## PluginInstanceCreated

`POST /api/config/plugin-instances` body: the instance that was created.

- `plugin_instance_id` *string*, **required** — Id of the new instance.
- `plugin_key` *string*, **required** — Canonical plugin key the instance belongs to.
- `display_name` *string*, **required** — Operator-facing name, trimmed.
- `owner_node_id` *string or null* — Node the instance is local to; `null` for a library-wide instance.

## PluginInstanceDeleted

`DELETE /api/config/plugin-instances/{id}` body.

- `plugin_instance_id` *string*, **required** — Id of the instance that was removed.
- `deleted` *boolean*, **required** — Always true: removing an instance that is already gone answers the same way.

## PluginInstanceDeprovisioned

`POST /api/config/plugin-instances/{id}/deprovision` reply.

- `plugin_instance_id` *string*, **required** — Instance id.
- `deprovisioned` *boolean*, **required** — Always true: what the guided setup created is gone.

## PluginInstanceProvisioned

`POST /api/config/plugin-instances/{id}/provision` reply: the document
after the plugin's settings and credentials were stored.

- `plugin_instance_id` *string*, **required** — Instance id.
- `revision` *integer (int64)*, **required** — Revision after the write.
- `settings` *map of string to [`SettingValue`](#settingvalue)*, **required** — Scalar settings now stored.
- `secret_refs` *array of [`InstanceSecretRefV1`](#instancesecretrefv1)*, **required** — Secret refs now stored, the newly sealed credentials included.
- `summary` *array of string*, **required** — What the plugin did, for the setup screen.

## PluginInstanceProvisioning

`GET /api/config/plugin-instances/{id}/provisioning` body: what the
setup screen asks for before it runs the plugin's guided setup.

- `plugin_instance_id` *string*, **required** — Instance id.
- `provisioning` *[`ProvisioningView`](#provisioningview) or null* — The plugin's `[provisioning]` table; absent when it offers no guided setup.

## PluginInstancesResponse

`GET /api/config/plugin-instances` body: every instance as this node
sees it.

- `node_id` *string*, **required** — Id of the node that answered; its deployments carry its own observations.
- `instances` *array of [`PluginInstanceView`](#plugininstanceview)*, **required** — Every plugin instance in the library.

## PluginInstanceView

One plugin instance with its schema, document, and deployments.

- `plugin_instance_id` *string*, **required** — Instance id.
- `plugin_key` *string*, **required** — Canonical plugin key.
- `alias` *string*, **required** — Manifest id recorded with the pinned schema (display alias).
- `display_name` *string*, **required** — Operator-facing name; empty for the default instance.
- `is_default` *boolean*, **required** — True when a bare plugin key or alias routes to this instance.
- `created_at` *string*, **required** — RFC 3339 creation time.
- `schema` *array of [`SettingSpec`](#settingspec)*, **required** — Declared settings from the pinned schema.
- `families` *array of string*, **required** — Families the pinned plugin version provides (`output` for storage, `source` for a storefront, and so on); empty until a node pins the plugin. Only an instance of an `output` plugin can be a drop folder or take a destination filter.
- `config` *[`InstanceConfigView`](#instanceconfigview) or null* — Current document, when the instance has one.
- `deployments` *array of [`PluginDeploymentView`](#plugindeploymentview)*, **required** — Deployment rows across nodes.
- `placement` *[`PlacementView`](#placementview) or null* — Scheduler placement; absent when the instance is hand-managed.
- `storage_sync` *[`StorageSyncView`](#storagesyncview) or null* — How outside changes at this destination are followed; absent until a storage instance's first sync pass.

## PluginModelsView

The models a model plugin offers, as this node has them.

- `setting` *string*, **required** — Key of the instance setting that chooses the model.
- `chosen` *string*, **required** — The model the setting names now (the package's default when it names none).
- `memory_ceiling_bytes` *integer (int64)*, **required** — Memory the plugin may use on this node, in bytes. At least 0.
- `models` *array of [`OfferedModelView`](#offeredmodelview)*, **required** — Every offered model, ascending by id.

## PluginNamesResponse

Body of `GET /api/plugins/names`.

- `names` *map of string to string*, **required** — Names by what a record may refer to the plugin by: its plugin key, its id, or the id of one of its instances.

## PluginPlacementChanged

`PUT /api/config/plugin-instances/{id}/placement` body: the placement
after the write.

- `plugin_instance_id` *string*, **required** — Instance the scheduler now places.
- `placement` *[`PlacementView`](#placementview)*, **required** — The stored intent and the last scheduler pass's result.

## PluginPlacementDeleted

`DELETE /api/config/plugin-instances/{id}/placement` body.

- `plugin_instance_id` *string*, **required** — Instance that is hand-managed again.
- `deleted` *boolean*, **required** — True when a placement existed and was removed; false when the instance was hand-managed already.

## PluginSettingChoice

One selectable value for a Settings dropdown.

- `value` *string*, **required** — Stored config value; empty string means use the plugin default.
- `label` *string*, **required** — Operator-facing choice caption.

## PluginSettingColumn

One column of a `table` setting in the Settings UI.

- `key` *string*, **required** — Record field the column fills in each row.
- `label` *string*, **required** — Column heading.
- `value_type` *string*, **required** — UI widget hint (`boolean`, `string`, or `number`).
- `choices` *array of [`PluginSettingChoice`](#pluginsettingchoice) or null* — Dropdown values of an `enum` column; omitted otherwise.
- `default` *string or null* — String form of the value a new row starts with; omitted when there is no default.
- `required` *boolean* — True when every row must have a value in this column.

## PluginSettingDestinationApproval

A setting destination the operator approves.

- `setting` *string*, **required** — The setting key.
- `destination` *string*, **required** — The destination exactly as the consent response shows it.

## PluginSettingDestinationView

One network setting's destination on one plugin instance.

- `instanceId` *string or null* — The instance whose settings name it; absent when the plugin has no instance yet and the row shows the setting's default.
- `setting` *string*, **required** — The setting key, the source the grant is stored under.
- `label` *string*, **required** — The setting's label (its key when it has none).
- `network` *string*, **required** — `fetch` (HTTP requests) or `tcp` (a raw socket).
- `destination` *string or null* — The destination: `scheme://host:port` for a fetch, `host:port` for TCP (IPv6 in brackets); absent when the setting is unset or invalid.
- `scope` *string or null* — What kind of host it is: `name` (may resolve to a local-network address, for this name only), `publicAddress`, `localAddress` (this one local-network address) or `restricted` (loopback, link-local or a name such as `localhost`, which also needs an address grant).
- `tls` *boolean or null* — True for an `https` fetch, whose certificate is verified; false for plain HTTP and raw TCP, which trust the network's DNS answer.
- `state` *string*, **required** — `approved`, `pending` (awaiting consent), `unset` or `invalid`.
- `error` *string or null* — Why the value names no destination, when `state` is `invalid`.

## PluginSettingOption

One editable setting shown in the Settings UI.

- `key` *string*, **required** — Dotted `config.toml` key for this option.
- `label` *string*, **required** — Operator-facing field caption.
- `value` *string*, **required** — Current string form of the setting.
- `value_type` *string*, **required** — UI widget hint (`boolean`, `string`, `number`, `secret`, or `table`).
- `choices` *array of [`PluginSettingChoice`](#pluginsettingchoice) or null* — Optional dropdown values; omitted for free-form fields.
- `secret` *boolean* — True for a `secret` setting: `value` is never the stored value.
- `secret_set` *boolean or null* — For a secret setting, whether the instance document names a sealed value.
- `columns` *array of [`PluginSettingColumn`](#pluginsettingcolumn) or null* — Columns of a `table` setting, in display order; omitted for other kinds. `value` is then the rows as JSON text.

## PluginSettingsGroup

Settings UI group for one discovered or loaded plugin.

- `id` *string*, **required** — Plugin id (`audible`, `sqlite`, and similar).
- `family` *string*, **required** — Handler family wire label (`source`, `integration`, `output`, `database`).
- `plugin_key` *string or null* — Provenance-qualified PluginKey when this row came from a discovered install.
- `provenance` *string or null* — Host-evaluated provenance (`platform_bundled`, `verified_staged`, `installed`, …).
- `logo` *string or null* — Same-origin logo for Settings list rows: the plugin's embedded logo, or a 128 px copy of the remote logo its manifest names.
- `description` *string or null* — What the plugin is for, as its installed manifest says; absent when the manifest has no description or the plugin is not on this node.
- `name` *string or null* — The plugin's own name, as its installed manifest says; absent when the manifest names none or the plugin is not on this node.
- `version` *string or null* — The installed version; absent when the plugin is not on this node.
- `entrypoints` *array of string* — What the plugin provides, as the wire names of its entrypoints (`storefront`, `metadata`, `notifier`, and similar). Left out when the plugin is not on this node.
- `settings` *array of [`PluginSettingOption`](#pluginsettingoption)*, **required** — Editable options for this plugin, including `.enabled`.
- `plugin_instance_id` *string or null* — Plugin instance this group edits; absent for a bootstrap database adapter.
- `display_name` *string or null* — Operator-facing instance name, when the operator set one.
- `is_default` *boolean* — True when a bare plugin key or alias routes to this instance.
- `config_revision` *integer (int64) or null* — Instance document revision for compare-and-swap writes.
- `deployment` *[`PluginDeploymentView`](#plugindeploymentview) or null* — This node's deployment of the instance, when one exists.
- `placement` *[`PlacementView`](#placementview) or null* — Scheduler placement; absent when the instance is hand-managed (the Enabled switch applies only then).
- `storage_sync` *[`StorageSyncView`](#storagesyncview) or null* — How outside changes at this destination are followed; absent for other plugins and before a destination's first sync pass.
- `models` *[`PluginModelsView`](#pluginmodelsview) or null* — The models a model plugin offers and where each stands on this node; absent for other plugins and while the plugin is not deployed here.
- `deliverability_check` *boolean* — True when the plugin is a notifier with a deliverability check (`[notifier].deliverability_check`), so the instance's settings offer `POST /api/notifications/notifiers/{id}/deliverability`.
- `present_on` *array of string* — Nodes whose deployment of the instance is `present`.

## PluginUninstalled

`DELETE /api/config/plugins/{key}` body.

- `plugin_key` *string*, **required** — Canonical plugin key.
- `uninstalled` *boolean*, **required** — True when an active-version pointer existed and was cleared.
- `deployments_undeployed` *integer*, **required** — Deployment rows switched to `absent` across the plugin's instances. At least 0.

## PluginVersionApproval

Body for `POST /api/config/plugins/{key}/versions/{version}/approve`.

- `refuse_scopes` *array of string* — Consent scopes to refuse, such as `activity.progress.identity:read`, besides the ones refused in the plugin's earlier approval. Never one the plugin cannot run without.
- `reset` *boolean* — Forgets the plugin's earlier approval: the network destinations denied or added in it, a network it turned off and the scopes it refused. Only `refuse_scopes` is left out of the request then.

## PluginVersionApproved

`POST /api/config/plugins/{key}/versions/{version}/approve` body.

- `plugin_key` *string*, **required** — Canonical plugin key.
- `version` *string*, **required** — Semver version whose grant was approved.
- `approved` *boolean*, **required** — Always true: a version that cannot be approved is an error instead.
- `grant` *object*, **required** — The grant document, as the consent store keeps it: approved entrypoints, event producers and consumers, jobs, the network mode with the effective, manifest, operator-added and operator-denied domains, TCP targets and CIDRs, host bindings, compatibility flags, resource budgets and the approval time.

## PluginVersionSummary

One installed version of a plugin, as the API renders it.

- `plugin_key` *string*, **required** — Canonical plugin key.
- `id` *string*, **required** — Manifest id (display alias).
- `version` *string*, **required** — Semver package version.
- `active` *boolean*, **required** — True when this is the plugin's active version.
- `approved` *boolean*, **required** — True once an operator approved the version's consent request; always true for a theme, which asks for nothing.
- `publisher_verified` *boolean*, **required** — True when the publisher was verified at install time.
- `coordinate` *string*, **required** — Package coordinate the version was resolved from; empty for a local archive.
- `installed_at` *string*, **required** — RFC 3339 install time.
- `installed_by` *string*, **required** — Audit identity of the installer.
- `host_payload_root_sha256` *string or null* — Payload-root digest of the artifact this host would run; `null` when no artifact fits the host's target.
- `artifacts` *array of [`PluginArtifactSummary`](#pluginartifactsummary)*, **required** — Per-target artifacts.

## PortalErrorBody

JSON body of every portal error response.

- `error` *string*, **required** — Operator-facing error text (no structured code).

## PortalMeInfo

Portal identity fields exposed on `/me` for SSO / local-portal callers.

- `identity_id` *integer (int64)*, **required** — `portal_identities.id` for this session.
- `provider` *string*, **required** — Identity-broker id (`local`, OIDC provider name, …).
- `external_user_id` *string*, **required** — Provider-stable subject / external user id.
- `label` *string or null* — Optional operator-facing label for the identity.

## PortalOk

JSON body of a portal route that has nothing to report beyond success.

- `ok` *boolean*, **required** — Always `true`.

## PortalSessionIssued

JSON body after a portal session was minted for a first-party user.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `role` *string*, **required** — The user's role (`owner`, `administrator`, or `member`).

## PortalSessionKind

Where a user's session token is presented.

A token works only in its own place: a browser token only as the session
cookie, a library card only as `Authorization: Bookclerk-Clerk`, and a
player card's tokens only on the `/player` API.

Type: one of `browser`, `clerk`, `player`, `person_sync`

## PortalSessionView

A portal (user) session as listed by `GET /api/auth/sessions`.

- `id` *integer (int64)*, **required** — Session id, for `DELETE /api/auth/sessions/{id}`.
- `created_at` *string*, **required** — RFC 3339 time the session was created.
- `expires_at` *string*, **required** — RFC 3339 expiry.
- `last_used_at` *string or null* — RFC 3339 time of the last authenticated use, when any.
- `is_current` *boolean*, **required** — Whether this is the session making the request.
- `client_label` *string or null* — Best-effort OS or client label from the User-Agent.
- `device_type` *string or null* — Best-effort device class (`desktop`, `mobile`, `tablet`, `api`).
- `user_agent` *string or null* — Raw User-Agent captured when the session was created.
- `channel` *[`PortalSessionKind`](#portalsessionkind)*, **required** — How the session is used: `browser` for a browser session, `clerk` for a library card, whose `client_label` is the name the clerk gave itself, `player` for a player app's card (`/player`), whose `client_label` is the player password's label or the app's name, `person_sync` for a branch's link to the user's account here, which only keeps the user's own state in step and whose `client_label` is the branch's name.

## PostBranchConfirm

`POST /api/config/branches/confirm` body.

- `node_id` *string*, **required** — The branch to confirm.
- `step_up` *[`StepUp`](#stepup) or null* — The fresh second factor its owner confirms with; not needed by the operator.

## PostNodeInvite

`POST /api/config/node-invites` body.

- `user_id` *integer (int64) or null* — User who will own the node. Defaults to the caller; the operator must name one.
- `ttl_secs` *integer (int64) or null* — Link lifetime in seconds (default 24 h, 5 min to 7 days). At least 0.
- `label` *string* — Label shown in listings.
- `step_up` *[`StepUp`](#stepup) or null* — The fresh second factor an Owner or Administrator confirms with.

## PostPluginInstall

`POST /api/config/plugins` body: exactly one of `coordinate` or
`package` (a directory name under `plugin-packages/`).

- `coordinate` *string or null* — Registry coordinate (`cargo:…@v`, `registry:…#name@v`).
- `package` *string or null* — Operator-placed package directory under `plugin-packages/`.
- `activate` *boolean* — Make the new version active even when another is.
- `approve` *boolean* — Record the requested consent as approved.
- `allow_unverified_publisher` *boolean* — Accept a publisher without independent authenticity.

## PreferencesResponse

Normalized Discover/library preferences for the authenticated subject.

- `default_view` *string*, **required** — Landing view id (`library`, `discover`, …) after normalization.
- `disabled_shelves` *array of string*, **required** — Lowercased Discover shelf ids the user has hidden.
- `discover_sort` *string*, **required** — Discover sort key (`relevance`, `popularity`, …).
- `discover_sort_dir` *string*, **required** — Discover sort direction (`asc` or `desc`).
- `discover_language` *string or null* — Language of catalog search and the Discover shelves (`en`), or `__all__` for every language. `null` = the browser's language in search, and the languages the caller listens in on the shelves (English when none is known).
- `discover_excluded_sources` *array of string*, **required** — Lowercased store ids hidden from Discover results.
- `theme` *string*, **required** — Appearance preference (`system`, `light`, or `dark`).
- `taste_chart` *[`TasteChart`](#tastechart)*, **required** — The chart My Taste draws the taste as.
- `library_layout` *[`LibraryLayout`](#librarylayout)*, **required** — How the Library shows its titles.
- `store_search_layout` *[`StoreSearchLayout`](#storesearchlayout)*, **required** — How store search shows its results.
- `discover_layout` *[`DiscoverLayout`](#discoverlayout)*, **required** — How Discover shows its shelves.
- `show_taste_match` *boolean*, **required** — Whether the web app shows how well books match the caller's taste. `taste_match` is sent either way.

## PriceHistory

What a title cost at the stores since the library first saw a price.

- `stores` *array of [`StorePriceHistory`](#storepricehistory)*, **required** — One history per store, in the order the library lists its stores. A store no price is known from is left out.

## PricePeriod

A stretch of time in which a store's price stayed the same.

- `from` *string (date-time)*, **required** — When the store was first seen asking this.
- `until` *string (date-time)*, **required** — When it was last seen asking this. Between this and the next period's `from` nobody looked.
- `price_cents` *integer (int64)*, **required** — Price in minor units of the currency; `0` is free.
- `price_label` *string*, **required** — The price as text.
- `regular_price_cents` *integer (int64) or null* — The usual price while this was a sale, in minor units.
- `regular_price_label` *string or null* — The usual price as text.

## ProfileChanged

JSON body after `PATCH /api/auth/profile`.

- `ok` *boolean*, **required** — Always `true` on this success path.
- `user` *[`AuthMeUser`](#authmeuser)*, **required** — The profile after the change, as `GET /api/auth/me` reports it.

## ProgressBatchEntry

One entry of `PATCH /player/api/me/progress/batch/update`.

- `libraryItemId` *string*, **required** — The item.
- `currentTime` *number (double) or null* — The position, in seconds.
- `duration` *number (double) or null* — The runtime, in seconds.
- `isFinished` *boolean or null* — Whether the book is finished.

## ProgressBody

`PATCH /player/api/me/progress/{id}`: a change to the patron's progress.

- `currentTime` *number (double) or null* — The position, in seconds.
- `progress` *number (double) or null* — The share of `duration` listened, 0 to 1, read when `currentTime` is absent.
- `duration` *number (double) or null* — The runtime, in seconds.
- `isFinished` *boolean or null* — Whether the book is finished.
- `hideFromContinueListening` *boolean or null* — True to take the item off Continue listening.

## ProgressEditBody

`PUT /api/playback/progress/{edition_id}` body: what to set. A field
left out keeps its stored value.

- `position_ms` *integer (int64) or null* — Position in milliseconds (at most sixty days). At least 0.
- `duration_ms` *integer (int64) or null* — The edition's runtime in milliseconds, when the page knows it. At least 0.
- `is_finished` *boolean or null* — True marks the edition and its work finished; false clears the edition's flag (the work's stays, and is changed with the work's own state). Left out, the position decides.

## ProgressJson

One person's progress in one edition.

- `edition_id` *string*, **required** — The edition.
- `work_id` *string or null* — The edition's work, when known: what a Continue listening shelf reads the title and cover from.
- `position_ms` *integer (int64)*, **required** — Position on the edition's timeline, in milliseconds. At least 0.
- `duration_ms` *integer (int64) or null* — The edition's runtime in milliseconds as the last player reported it; null until one has. At least 0.
- `is_finished` *boolean*, **required** — True once the caller reached the end of this edition.
- `started_at` *string*, **required** — When the caller first played it (RFC 3339).
- `finished_at` *string or null* — When the caller last reached the end (RFC 3339).
- `updated_at` *string*, **required** — When the progress last changed (RFC 3339).
- `language` *string or null* — The language of the recording the position was measured in, when the edition's files hold a stream per language (`en`); null otherwise.

## ProgressPage

`GET /api/playback/progress` answer.

- `items` *array of [`ProgressJson`](#progressjson)*, **required** — The caller's progress rows, most recently played first. Editions their patron scope no longer shows are left out, so a page can be shorter than `limit` with more to come.
- `next_cursor` *string or null* — Cursor of the next page; absent on the last.

## ProvisionGrantBody

The grant an operator gives a guided setup run.

Type: object

## ProvisioningView

A plugin's `[provisioning]` table as the setup screen reads it.

- `provider` *string*, **required** — The provider the grant is for, lowercase.
- `grants` *array of string*, **required** — The grants the plugin accepts, in `plugin.toml` spelling; never empty.
- `token_url` *string or null* — Where the operator creates a token at the provider.
- `token_permissions` *array of string*, **required** — The permissions a pasted token needs, one line each.
- `inputs` *array of string*, **required** — Setting keys the screen asks for before running.
- `outputs` *array of string*, **required** — Setting keys the plugin may write back.
- `deprovision` *boolean*, **required** — Whether the plugin removes what it created, which the screen offers before the instance is deleted.

## ProvisionPluginInstance

`POST /api/config/plugin-instances/{id}/provision` body.

- `expected_revision` *integer (int64)*, **required** — Revision the caller last observed; the run is refused before it starts when it is not current.
- `grant` *[`ProvisionGrantBody`](#provisiongrantbody)*, **required** — The operator's grant for this run.
- `inputs` *map of string to [`SettingValue`](#settingvalue)* — The operator's choices, keyed by `[provisioning] inputs`; they are stored with what the plugin returns.

## PublicSigningKey

One RSA public key as a JSON Web Key (RFC 7517).

- `kty` *string*, **required** — Key type, always `RSA`.
- `use` *string*, **required** — What the key is for, always `sig`.
- `alg` *string*, **required** — The signature algorithm, always `RS256`.
- `kid` *string*, **required** — The key's id: its SHA-256 thumbprint (RFC 7638).
- `n` *string*, **required** — The modulus, base64url.
- `e` *string*, **required** — The public exponent, base64url.

## PurchaseHint

A purchase / catalog availability hint (optionally priced at view time).

- `source` *string*, **required** — Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).
- `product_id` *string*, **required** — Storefront-native product id (ASIN, ISBN, UUID, …).
- `title` *string or null* — Display title as shown on the storefront or library card.
- `url` *string or null* — Absolute HTTPS URL.
- `price_cents` *integer (int64) or null* — Primary / best known sell price in minor units (prefer member when dual). `0` = free.
- `currency` *string or null* — ISO 4217 currency code for price fields (`USD`, `EUR`, …).
- `price_label` *string or null* — Display string from the store (`$2.99`, `FREE`, …).
- `list_price_cents` *integer (int64) or null* — Non-member / list price in integer cents when known.
- `list_price_label` *string or null* — Human-readable list price from the storefront.
- `member_price_cents` *integer (int64) or null* — Member / credit price in integer cents when known.
- `member_price_label` *string or null* — Human-readable member price from the storefront.
- `regular_price_cents` *integer (int64) or null* — While a sale open to everyone runs, the usual price it lowers, in minor units.
- `regular_price_label` *string or null* — The store's text for the usual price.
- `sale_ends_at` *string (date-time) or null* — When the sale ends, when the store says.
- `credit_price` *integer (int64) or null* — What the title costs in the store's credits, when it states that.
- `credits_accepted` *boolean or null* — Whether the store sells the title for credits. Omitted when it does not say, or has no credits.
- `priced_at` *string (date-time) or null* — When the store quoted these prices.

## PurchaseHintsBatchBody

Body for batched purchase-hint lookups (max 24 queries).

- `queries` *array of [`PurchaseHintsQuery`](#purchasehintsquery)* — Per-title purchase-hint queries in this batch.

## PurchaseHintsBatchResponse

Parallel purchase-hint results aligned with the request queries.

- `results` *array of [`PurchaseHintsResponse`](#purchasehintsresponse)*, **required** — One purchase-hint response per query, in request order.

## PurchaseHintsQuery

Inputs for view-time catalog + pricing lookup.

- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `candidate_source` *string or null* — Storefront id of the edition that produced this card.
- `candidate_product_id` *string or null* — Storefront product id of the edition that produced this card.
- `store_editions` *array of [`StoreEdition`](#storeedition)* — Known storefront editions already on the recommendation card.
- `region` *string or null* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `preferred_sources` *array of string* — Storefronts the caller has linked accounts for. Treated as **member** pricing when picking `best`; other stores are compared at list / non-member price. Every catalog match is still returned in `hints`.

## PurchaseHintsResponse

Priced catalog matches for one title, sorted best-first.

- `hints` *array of [`PurchaseHint`](#purchasehint)*, **required** — Resolved purchase hints for this query.
- `best` *[`PurchaseHint`](#purchasehint) or null* — Lowest-priced hint (or first catalog hit when no prices resolved).
- `member_stores` *array of string* — Stores among `hints` the caller has an account at, in lower case: a member price is theirs only there, and elsewhere the list price is. Omitted when there are none.
- `incomplete` *boolean* — True when a store in `unanswered` has not answered yet, or when the hints could not be checked against the card's recording in time: the hints here are good to show, but a cheaper one may be missing, so a client asks again shortly, which asks only the stores still missing. Until then any hint here may name another recording of the book, since the check may be what did not finish, also with stores in `unanswered`. Omitted (false) for a finished lookup.
- `unanswered` *array of string* — The ids of the stores that have not answered for this title: out of time, failing, or paused after asking to slow down. A store that answered without a hint does not sell the title and is not named. Omitted when every store answered.

## PutActiveVersion

`PUT /api/config/plugins/{key}/active` body.

- `version` *string*, **required** — Installed version to activate.

## PutBranchEnrollment

`PUT /api/config/branch-enrollment` body.

- `enabled` *boolean*, **required** — Whether branch nodes may enroll into this library.

## PutBranches

`PUT /api/config/branches` body.

- `enrollment` *boolean*, **required** — "Let new branches join" (`core.branch_enrollment.enabled`).

## PutDefaultScope

`PUT /api/users/default-scope` body.

- `scope` *[`PatronScope`](#patronscope)*, **required** — The new default scope.
- `expected_version` *string*, **required** — The `version` the caller read the default at; the write is refused with a conflict when the default has changed since.

## PutEventsDomainRequest

JSON body for `PUT /api/config/domains/core.events`.

- `expected_revision` *integer (int64)*, **required** — Revision the caller read. A mismatch is a conflict.
- `retention_days` *integer (int64)*, **required** — Replacement `[events]` document. At least 0.
- `dead_letter_retention_days` *integer (int64)*, **required** — Replacement dead-letter retention. At least 0.
- `concurrency` *integer (int32)*, **required** — Replacement concurrency cap. At least 0.

## PutNodeLabels

`PUT /api/config/nodes/{node_id}/labels` body.

- `labels` *array of string*, **required** — The node's complete operator label set.

## PutNodeOwner

`PUT /api/config/nodes/{node_id}/owner` body.

- `user_id` *integer (int64) or null* — User who owns the node, or `null` to clear.

## PutNodeRuntime

`PUT /api/config/nodes/{node_id}/runtime` body: any subset of the
node's runtime document.

- `label` *string or null* — Operator label.
- `cpu_budget_percent` *integer (int32) or null* — Share of detected CPU the scheduler may commit (1..=100). At least 0.
- `memory_budget_percent` *integer (int32) or null* — Share of detected memory the scheduler may commit (1..=100). At least 0.
- `schedulable` *boolean or null* — False drains the node.
- `cache_budget_bytes` *integer (int64) or null* — This node's image cache budget in bytes (16 MiB to 1 TiB), overriding the library's `cache.budget_bytes`. `null` removes the override; leaving the field out keeps it as it is. At least 0.

## PutObservabilityDomainRequest

JSON body for `PUT /api/config/domains/core.observability`.

- `expected_revision` *integer (int64)*, **required** — Revision the caller read (0 for the defaults of an absent document). A mismatch is a conflict.
- `settings` *[`ObservabilitySettingsV1`](#observabilitysettingsv1)*, **required** — The replacement document.

## PutOutputDomainRequest

JSON body for `PUT /api/config/domains/core.output`.

- `expected_revision` *integer (int64)*, **required** — Revision the caller read. A mismatch is a conflict.
- `document` *[`OutputSettingsV1`](#outputsettingsv1)*, **required** — Complete replacement document (schema version 1).

## PutPluginDeployment

`PUT /api/config/plugin-instances/{id}/deployments/{node_id}` body.

- `desired` *[`DesiredState`](#desiredstate)*, **required** — What the node should do: `present` or `absent` (the scheduler's `placed` / `unplaced` are accepted too).
- `expected_revision` *integer (int64) or null* — Revision the caller last observed; required when the row exists and the caller wants compare-and-swap. Omitted means "replace whatever is current".

## PutPluginInstanceConfig

`PUT /api/config/plugin-instances/{id}/config` body.

- `expected_revision` *integer (int64)*, **required** — Revision the caller last observed.
- `settings` *map of string to [`SettingValue`](#settingvalue)* — Scalar settings. Secret values are not accepted here.
- `secret_refs` *array of object* — Secret refs to keep. Omitted refs are dropped from the document; the ciphertext stays sealed until the secret is overwritten.
- `secrets` *map of string to string* — Secret values to seal, keyed by the declared `secret` setting. Each is sealed into `encrypted_secrets` and referenced from the document; the plaintext is never stored in the document or echoed back.

## PutPluginPlacement

`PUT /api/config/plugin-instances/{id}/placement` body.

- `replicas` *integer or `all`*, **required** — A replica count (0 stops every replica) or `"all"`.
- `constraints` *array of string* — Label constraints (`name`, `name=value`, `!name`).
- `expected_revision` *integer (int64) or null* — Current revision to replace; omit (or 0) to create.

## PutUserScope

`PUT /api/users/{id}/scope` body.

- `scope` *[`PatronScope`](#patronscope) or null* — The patron's own scope, or `null` to return them to the library's default.
- `expected_version` *string*, **required** — The `version` the caller read the patron's scope at; the write is refused with a conflict when the scope has changed since.

## QueryAnswer

The rows one query answered.

- `columns` *array of string*, **required** — Column names in result order.
- `rows` *array of array of any JSON*, **required** — The rows, one string, number, boolean or null per column. Timestamps are RFC 3339 text in UTC.
- `truncated` *boolean*, **required** — Whether rows were left out (more matched than `max_rows`, or the answer did not fit the store's reply).

## QueueDetail

Operator JSON for `GET /api/queues/{name}`.

Includes every field of [`QueueInfo`](#queueinfo).

- `messages` *array of [`DomainEventInfo`](#domaineventinfo)*, **required** — Recent messages on the queue, newest first.
- `deliveries` *array of [`EventDeliveryInfo`](#eventdeliveryinfo)*, **required** — Recent deliveries on the queue, newest first.

## QueueEntryRef

One entry of the shared request queue: its work and the kind of
recording its wishes name.

The work id is never blank, holds no control character and is at most
[`MAX_QUEUE_ENTRY_WORK_ID_BYTES`] long. Both fields are written as
`GET /api/request-queue` spells them.

- `work_id` *string*, **required** — The entry's `work_id`. At most 256 characters.
- `recording` *[`RecordingTrack`](#recordingtrack) or null* — The entry's `recording`; absent for the entry of wishes that name no kind of recording.

## QueueInfo

Operator JSON for one queue on `GET /api/queues`.

- `name` *string*, **required** — Queue name.
- `core` *boolean*, **required** — True for the domain-event bus (`core.events`).
- `pending` *integer (int64)*, **required** — Deliveries waiting to be claimed (including suspended rows).
- `running` *integer (int64)*, **required** — Deliveries currently claimed by a worker.
- `acked` *integer (int64)*, **required** — Deliveries acked.
- `deadLetter` *integer (int64)*, **required** — Deliveries parked for operator review.
- `consumers` *array of string*, **required** — Live catalog consumers (plugin keys or instance ids) of this queue.

## QueueWisher

Compact wisher shown on the global queue (avatar + label).

- `user_id` *integer (int64) or null* — First-party `users.id` when the portal identity is linked.
- `identity_id` *integer (int64) or null* — Portal identity that created the wish (dedupe for unlinked identities).
- `display_name` *string or null* — Display name, identity label, or `"Operator"`.
- `login_name` *string or null* — Local login name when the first-party user has one.
- `operator` *boolean* — True when the wish came from the operator token (no portal user).
- `has_avatar` *boolean* — True when an uploaded avatar file exists (filled by the daemon).
- `avatar_source` *string or null* — Explicit picture choice when the user has set one.
- `gravatar_hash` *string or null* — SHA-256 hex of the contact email for Gravatar.
- `picture_url` *string or null* — HTTPS picture from the wishing identity, when any.
- `picture_path` *string or null* — Same-origin 128 px copy of `picture_url` for the web app to show (filled by the daemon; never stored).

## RadarAxis

One spoke of a radar, with the book placed on it: one of the caller's
fine interests, or one of the book's genres no spoke drawn stands
for (`picked` `genre`).

- `id` *string*, **required** — What identifies the spoke: the interest's `ax_` id, stable across revisions of the caller's profile while the interest keeps it, or for a genre spoke `genre:` and the genre's path in lower case.
- `interest` *string*, **required** — The same as `id`: the fine interest whose numbers are given.
- `interest_name` *string*, **required** — What that interest is called, as My Taste names it: the same as `name`.
- `interests` *integer*, **required** — How many fine interests the spoke is: 1, or 0 for a genre spoke. At least 0.
- `name` *string*, **required** — What the axis's works have in common and the caller's other works lack: a genre, a series, a phrase their descriptions share, or "Like" and the title of the work at its middle, or the name the caller gave the axis on their My Taste page. A caller who may not see the work it is named after gets a name that does not carry its title.
- `score` *number (float)*, **required** — How well the book fits the axis, 0 to 1: 0 is no closer than books that have nothing to do with it, 1 as close as the axis's own works sit to each other. A low score says little similarity was found, not that the caller would dislike the book.
- `position` *number (float)*, **required** — Where the book sits on the axis's scale before `score` clamps it to 0 to 1: 0 where a fit starts, 1 as close as the axis's own works, below 0 the further the book's closeness falls below where a fit starts. What the radar draws the book's shape with, so a book that fits one axis still shows which of the others it leans towards; nothing is ranked by it. On a spoke it is lifted by half the share of the interest's weight that carries the book's genres, so a book filed with the interest's works moves out along it even where its text reads unlike them. 1 on a genre spoke.
- `importance_factor` *number (float)*, **required** — What the caller asked of the axis, as the factor a ranking applies: 0.5 for less, 1 for usual, 1.5 for more.
- `contribution` *number (float)*, **required** — What the axis adds to the book's place on the caller's shelves: `score` times the axis's pull (half, and half of its strength) times `importance_factor`, so from 0 to 1.5. A ranking takes the largest over the axes (`ranked_by`); `score` alone is the raw fit.
- `strength` *number (float)*, **required** — How much the axis weighs in the caller's taste when shelves are ranked, 0 to 1: 1 for the axis whose works weigh most. A property of the caller's taste, not of the book: a book that fits an axis in full need not reach its strength, and the two together are no measure of a match.
- `share` *number (float)*, **required** — How much of the caller's taste the spoke carries: the square root of the interest's part of the taste over the heaviest interest's, so the heaviest interest is 1. Each of the caller's works counts in full in the interest it belongs to and is lent a little to the others that carry its genres, and an interest's part is the sum of those shares by the works' weights. It grows with the spoke's books, where `strength` is how much each weighs on average; the radar draws and words the taste's shape from it. A property of the taste, not of the book, except on a genre spoke (`picked` `genre`): there it is the weight of the caller's works that carry the genre, leaving out the book itself, so the book shown can change it; it may pass 1 where those works outweigh the heaviest interest.
- `book_share` *number (float)*, **required** — How much of the book the spoke carries, on the same scale as `share` so the two compare directly: the book is shared out over the caller's interests by how well it fits each (its position with the genre lift, from 0 to 1, cubed) and over its genre spokes (1 each), and its part here goes through the transform the taste's does (over the heaviest interest's part of the whole taste, square root), then drawn with as much area as the taste's `share` over the spokes drawn and times how near the book comes to the taste at all (its highest lifted position, 0 to 1), so a book unlike the taste draws small. A book that is all of one interest reaches past a taste that is partly of it; one that fits nothing is 0 on every spoke. At most 1, the rim.
- `confidence` *number (float)*, **required** — How far the axis can be trusted as a lasting interest, 0 to below 1: two equally weighted works give 0.5 and eight give 0.8. Told to the reader; it does not change the score.
- `books` *integer*, **required** — How many books and wishes make the axis, over all of its interests. At least 0.
- `provenance` *[`AxisProvenance`](#axisprovenance)*, **required** — Whose works make the axis.
- `examples` *array of [`RadarExample`](#radarexample)*, **required** — The works of `interest` nearest the book asked about that the caller may see, nearest first, without that book itself.
- `picked` *[`RadarPick`](#radarpick)*, **required** — Why the spoke is on this radar: `taste` for the parts that weigh most in the caller's taste, on every book's radar; `book` for an interest shown for this book that those do not show (the one it ranks by, one carrying its genres even where it misses, or one it sits above 0 on); `genre` for a genre of the book's no spoke drawn stands for.

## RadarExample

One of the works on an axis.

- `work_id` *string*, **required** — The work.
- `title` *string*, **required** — Its title proper: the display title without the subtitle its cover edition records ("Path of Daggers", not "Path of Daggers: Book Eight of The Wheel of Time").
- `subtitle` *string or null* — The subtitle taken off `title`, when the work's display title carried its cover edition's subtitle.
- `cover_path` *string or null* — Same-origin path of the work's cover, when it has one: the library's, or for a book it does not hold the wish's or a store's.
- `held` *boolean*, **required** — Whether the library holds the work where the caller may see it. A wish for a book the library does not have is not held; its page (`/books/{work_id}`) shows what the stores say of it.
- `evidence` *array of [`Evidence`](#evidence)*, **required** — Why the work is part of the caller's taste. `household` alone marks a work that is the library's and not the caller's own.

## RadarPick

Why a spoke is on a book's radar.

Type: one of `taste`, `book`, `genre`

## RadarRequest

Body of `POST /api/discover/taste/radar`: a library work by id, or a
store title by what is known of it, or both for a store title whose
work is known: that work, and its text for while that work has no
vector or the caller may not see it.

- `work_id` *string or null* — The library work to place. When set, the other fields are read as the store title they describe only when its text fields take at most 16,384 bytes together, and then: to measure the book while the work has no vector yet, while the library knows it by its title alone and they name a genre, a series or a synopsis, or when the caller may not see it and their taste holds no wish for it; and `genres` to pick spokes while neither the work nor a wish for it has genres. Otherwise the work waits for its own vector, or is refused.
- `title` *string or null* — Display title of a store title; required without `work_id`.
- `authors` *string or null* — Its authors, as one comma-separated line.
- `series` *string or null* — Its series names, as one comma-separated line.
- `genres` *string or null* — Its genres or categories, as one line.
- `description` *string or null* — Its synopsis, embedded in pieces of whole sentences of up to 1,600 characters, at most 16 pieces; the text fields take at most 16,384 bytes together.

## RadarState

Why a radar has axes or has none.

Type: one of `ready`, `no_model`, `embedding`, `no_taste`, `rebuilding`

## RankedQueueEntry

Global wishlist queue entry ranked by overall/operator recommend taste +
heavy wish-count weight (shared order; not per-viewer personalized).

- `work_key` *string*, **required** — Stable map key for this work (`isbn:…`, `asin:…`, or soft title+author).
- `work_id` *string*, **required** — The work every wish of this entry is for. Wishes for one work in one kind of recording are one entry even when their `work_key`s differ, so a client matches its own wishes on this id and `recording` first and on `work_key` otherwise.
- `recording` *[`RecordingTrack`](#recordingtrack) or null* — The kind of recording the entry's wishes name; absent when they name no edition (any recording satisfies them). One work wished in two recordings is two entries.
- `own_track_only` *boolean* — True when only wishes naming `recording` belong to the entry, because the work is wished in several recordings and wishes for any recording of it are an entry of their own. A client matches its own wish for any recording to a tracked entry only while this is false.
- `entry_key` *string*, **required** — Identifies the entry: its work and, when its wishes name one, their kind of recording (`work#narration:full:en`). Compare it; never parse it.
- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url` *string or null* — HTTPS URL for cover art when the catalog exposes one.
- `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the book goes with the caller's taste, 0 to 100, as their shelves rank it; absent when that is not known. Set when the queue is served, never stored.
- `wish_count` *integer (int64)*, **required** — Number of distinct users who wishlisted this title.
- `wishers` *array of [`QueueWisher`](#queuewisher)* — Distinct people who have this title on an open wishlist.
- `sample_uuids` *array of string*, **required** — Sample Bookclerk user UUIDs who requested this title (privacy-capped).
- `first_requested_at` *string (date-time)*, **required** — UTC timestamp of the earliest wishlist request for this work.
- `last_requested_at` *string (date-time)*, **required** — UTC timestamp of the latest wishlist request for this work.
- `score` *number (double)*, **required** — Final rank score (`taste_score + wish_count * `[`WISH_COUNT_WEIGHT`]).
- `taste_score` *number (double)*, **required** — Local taste / embedding component before the wish-count boost.
- `reasons` *array of string*, **required** — Short human-readable explanations for why this item was ranked here.

## ReadBody

Body of `POST /api/me/notifications/inbox/read`.

- `notification_id` *string or null* — One notification to mark read; absent or `null` marks the whole inbox read.

## ReadersJson

What the patrons who show their listening did with the shelves.

- `played` *integer*, **required** — How many of the books at least one of them played or finished. At least 0.
- `waiting` *array of string*, **required** — Up to 12 books none of them has, the newest first.
- `loved` *array of [`LovedJson`](#lovedjson)*, **required** — The books they rated highest, from 4 up, of those at least three of them rated.

## ReadingStatusJson

Where a patron is with a work, the shelves a reading tracker keeps.

Type: one of `want_to_read`, `reading`, `read`, `did_not_finish`

## ReadMarked

How many entries a read marked.

- `marked` *integer (int64)*, **required** — Entries that were unread and are now read. At least 0.

## ReceivedJson

Where a file's bytes stand after a `PATCH`.

- `memberNo` *integer (int32)*, **required** — The file's number. At least 0.
- `received` *integer (int64)*, **required** — Bytes received; send the next `PATCH` from here. At least 0.
- `complete` *boolean*, **required** — True once every byte has arrived.

## Recommendation

One ranked recommendation (typically an unowned storefront title).

- `work_id` *string or null* — Library `works.id` of the work the card's edition belongs to, when the library's data model places it (a wish, or a store listing from the shared listing pool). Cards for one work are one card.
- `title` *string*, **required** — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `series` *string or null* — Series name when the title belongs to a named series.
- `series_index` *string or null* — Position within the series (e.g. `1`, `1.5`) when known.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `score` *number (double)*, **required** — Ranking score (higher is better); units are algorithm-specific.
- `reasons` *array of string*, **required** — Short human-readable explanations for why this item was ranked here.
- `purchase_hints` *array of [`PurchaseHint`](#purchasehint)*, **required** — Buy / open-in-store links with optional member vs list pricing.
- `from_request` *boolean*, **required** — True when sourced from an open title request rather than storefront discovery.
- `request_uuid` *string or null* — Wishlist / title-request UUID when this card came from a request.
- `recording` *[`RecordingTrack`](#recordingtrack) or null* — For a card that came from a request-queue entry, the kind of recording the entry's wishes name; absent for a store card and for an entry of wishes for any recording.
- `own_track_only` *boolean* — For a card that came from a request-queue entry, true when only wishes naming [`Self::recording`] belong to it (see [`RankedQueueEntry::own_track_only`]).
- `folded_request_uuids` *array of string* — Wishes for other recordings of the card's work whose cards were folded into this one (their `request_uuid`s): their wishers and reasons count toward the card, so the stored feed is stale once one of them is satisfied.
- `candidate_source` *string or null* — Storefront that proposed this title (`audible`, `libro`, …).
- `candidate_product_id` *string or null* — Storefront product id of the edition that produced this card.
- `store_editions` *array of [`StoreEdition`](#storeedition)* — All known storefront editions (for multi-store purchase links).
- `seed_categories` *string or null* — Categories/subjects copied from the taste seed that produced this hit.
- `categories` *array of string* — Stable shelf-kind tags for prefs (`finish_series`, `author`, …). Dynamic shelf titles stay in `build_discover_feed`; membership uses these. Store feed shelves are the exception: a card sits on one by the feed's ranks of its store editions, and carries no `feed` tag.
- `work_key` *string* — Stable bibliographic key for wishlist / merge (`isbn:` / `asin:` / `soft:`…).
- `cover_url` *string or null* — Cover art URL when known from a storefront catalog hit or wishlist row.
- `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the book goes with the caller's taste, 0 to 100, as its shelves rank it; absent when that is not known. Set when the card is served, never stored.
- `subtitle` *string or null* — Optional bibliographic extras from storefront catalog / Audnexus.
- `description` *string or null* — Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher` *string or null* — Publisher imprint as reported by the catalog.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `published_at` *string or null* — Publication date string from the catalog (ISO or storefront format).
- `genres` *string or null* — Candidate genres (not taste-seed `seed_categories`).
- `language` *string or null* — BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_explicit` *boolean or null* — When `Some(true)`, a storefront marks the edition explicit (adult) content; `None` when none said (a wishlist entry says nothing).
- `wishers` *array of [`QueueWisher`](#queuewisher)* — Distinct people who have this title on an open wishlist.
- `wish_count` *integer (int64)* — Number of distinct users who wishlisted this title (may exceed `wishers.len()`).
- `seed_title` *string or null* — Title of the book or wish the storefront was asked about to find this card, when it came from such an expansion.
- `starter_genre` *string or null* — Starter genre this card was browsed from while the taste was thin.
- `available_through` *array of [`BranchAvailability`](#branchavailability)* — Branches of this library that currently list this title (they answered a catalog lookup for its work). Filled when the feed is read, never stored with it.

## RecordingCountJson

One kind of recording of a work, with how many there are of it.

- `recording` *[`RecordingTrack`](#recordingtrack)*, **required** — The kind, whether it is abridged, and its language.
- `count` *integer*, **required** — Recordings of the kind the library holds or a store sells: two narrators' readings are two. At least 0.
- `held` *boolean*, **required** — Whether the library holds one of them.
- `other_language` *boolean*, **required** — Whether it is in a language the caller does not read.

## RecordingKind

How a recording realises its work, as a track names it
(`expressions.kind`).

Type: one of `narration`, `dramatisation`, `original_audio`, `text`, `graphic`

## RecordingTrack

One kind of recording of a work: its expression's kind, whether it is
abridged and its language.

An expression whose abridgement the store did not say counts as
unabridged, so a missing value never splits a series into two tracks.
A track with no language matches a track of any language
([`RecordingTrack::accepts`]).

- `kind` *[`RecordingKind`](#recordingkind)*, **required** — How the recording realises the work.
- `abridged` *boolean*, **required** — True for an abridged recording.
- `language` *string or null* — The recording's language, in the resolver's one spelling per language (`en`); absent when no store said.

## RecordsJson

The caller's records over their whole history.

- `sitting` *[`SittingJson`](#sittingjson) or null* — The longest sitting.
- `fastest` *[`FastestJson`](#fastestjson) or null* — The fastest finish, of the books at least half of which was heard where the library saw it.
- `longest_work_id` *string or null* — The longest book they finished.
- `run` *[`RunJson`](#runjson) or null* — The most days in a row.

## RecoveryApproved

The answer to an approved recovery.

- `ok` *boolean*, **required** — Always true.
- `revoked_sessions` *integer (int64)*, **required** — How many of the account's portal sessions were signed out: browser, clerk and player sessions alike. Elevated sessions and OpenID tokens are revoked too but not counted. At least 0.

## RecoveryCancelBody

The body of `POST /api/auth/recovery/cancel`.

- `token` *string*, **required** — The token from the notice's link: 64 lowercase hex characters. At least 64 characters; at most 64 characters; matches `^[0-9a-f]{64}$`.

## RecoveryCancelDone

The answer to a cancel link, the same whether or not it cancelled
anything.

- `ok` *boolean*, **required** — Always true.

## RecoveryCodeSet

A new set of recovery codes, shown this once.

- `codes` *array of string*, **required** — Ten single-use codes, each four groups of four letters and digits. They are never shown again; a new set replaces them.

## RecoveryCodesReauthBody

The body of `POST /api/auth/recovery-codes`.

- `current_password` *string or null* — The caller's password, needed when their sign-in is older than fifteen minutes.

## RecoveryCodeStatus

How many recovery codes the caller has left.

- `remaining` *integer (int64)*, **required** — Unused codes; 0 when the caller has no second factor. At least 0.

## RecoveryCopyAnswer

What the operator recorded about a recovery copy of the key in use.

Type: one of `unrecorded`, `saved`, `skipped`

## RecoveryCopyChoiceBody

What the operator did about a recovery copy.

Type: one of `saved`, `skipped`

## RecoveryCopyNeeds

What stands between this caller and a recovery copy, beside being the
operator.

Type: one of `nothing`, `auth_password`, `this_computer`

## RecoveryCopyRequest

`POST /api/config/master-key/recovery-copy` body.

- `password` *string*, **required** — The password the copy is wrapped with: at least 12 characters. Keep it apart from the copy; without it the copy can't be restored.
- `auth_password` *string or null* — The auth password that wraps `master.key` today. Needed when `store` is `password_file`, ignored otherwise.

## RecoveryCopyStateRequest

`PUT /api/config/master-key/recovery-copy/state` body.

- `state` *[`RecoveryCopyChoiceBody`](#recoverycopychoicebody)*, **required** — What the operator did.

## RecoveryPolicyJson

The library's delayed self-recovery policy.

- `member_delay_days` *integer (int32)*, **required** — Days a Member's recovery waits before it completes on its own, 0 to 90; 0 turns delayed recovery off for Members, so only an administrator's approval completes theirs. At least 0; at most 90.
- `administrator_delay_days` *integer (int32)*, **required** — Days an Administrator's or Owner's recovery waits, 0 to 90; 0 turns it off for them. At least 0; at most 90.

## Redaction

Redaction level of one destination.

Type: one of `secrets`, `reports`

## RedeemBody

JSON body for `POST /redeem` (claim ticket plus retry nonce).

- `ticket` *string*, **required** — Raw claim-ticket token to redeem into a portal session.
- `nonce` *string*, **required** — Browser-generated one-time nonce persisted across HTTP retries.
- `password` *string or null* — Required when the linked local user has no password (invite / reset).

## RegistrationFinish

`POST /api/auth/passkeys/register/finish` body: the browser's attestation
plus the challenge id from `register/begin`.

The credential is read straight into WebAuthn's typed attestation, so the
handler never decodes caller JSON itself.

- `challenge_id` *string*, **required** — Server-issued challenge id (consumed once; 5-minute TTL).
- `credential` *any JSON*, **required** — W3C PublicKeyCredential as the browser serializes it: a registration attestation (`response.attestationObject`) or an authentication assertion (`response.authenticatorData`, `signature`, `userHandle`), binary fields base64url-encoded.
- `name` *string or null* — Label stored with the credential (`Passkey` when empty).

## RemoteConsentView

An owner library's request to run a plugin on this install, and what the operator answered.

- `library_id` *string*, **required** — The parent library's id.
- `plugin_key` *string*, **required** — Canonical plugin key.
- `requested_version` *string*, **required** — Version the owner deploys here now.
- `requested_grant` *any JSON*, **required** — A plugin grant document (the plugin host's `PluginGrant`): the plugin key, the entrypoints, network mode and domains, and the bindings it may use; `null` when nothing was approved.
- `requested_scopes` *array of [`ConsentScopeView`](#consentscopeview)*, **required** — What the request's consent scopes mean, one row per scope.
- `requested_artifact` *[`RequestedArtifact`](#requestedartifact)*, **required** — The archive the owner deploys to this install.
- `request_digest` *string*, **required** — Digest of the request as a whole; an approval names it so a changed request is not approved by mistake.
- `approved_version` *string or null* — Version this install's operator approved, when any.
- `grant` *any JSON*, **required** — A plugin grant document (the plugin host's `PluginGrant`): the plugin key, the entrypoints, network mode and domains, and the bindings it may use; `null` when nothing was approved.
- `approved_at` *string or null* — RFC 3339 approval time.
- `approved_by` *string or null* — Who approved (`operator`, or `platform` for an automatic approval).
- `revoked_at` *string or null* — RFC 3339 time the operator revoked the approval.
- `updated_at` *string*, **required** — RFC 3339 time of the last write.
- `state` *string*, **required** — How this host stands on the request: `consented`, `awaiting_host_consent` (no approval, or a revoked one), `awaiting_host_reapproval` (the owner changed the request or the archive since the approval), or `invalid_grant` (a grant that does not parse).
- `pending` *array of string*, **required** — What the owner's current request asks for beyond the request the operator approved, as the operator-facing lines the CLI prints; empty when nothing was approved yet or the request stays within the approval.

## RemoveBranchTitles

`POST /api/config/branches/titles/remove` body.

- `node_id` *string or null* — Only this branch's entries; every branch's when absent.

## RemoveLinkBody

Which link to remove.

- `plugin_key` *string*, **required** — The plugin's key, as listed.
- `external_id` *string*, **required** — The outside account's id, as listed.

## RenameBody

Body of `PATCH /api/notifications/channels/{id}`.

- `label` *string*, **required** — The new name, 1 to 128 bytes on one line.

## ReplacedCard

The library card a branch join replaced.

- `card_removed` *boolean*, **required** — Whether the card was dropped here. False when it could not be read or dropped: it is then still listed under Library cards, and the person signs it out there. The branch join stands either way.
- `library_signed_out` *boolean*, **required** — Whether the library ended the card's session too. False when it could not be reached, or the card was not dropped here.

## ReplacementRule

Character replacement rule (`ReplacementCharacters` in classic Settings.json).

- `find` *string*, **required** — Substring to search for in each path segment / tag value.
- `replace` *string*, **required** — Replacement text (may be empty to strip `find`).

## ReportEventField

One field recorded with an event.

- `name` *string*, **required** — The field's name.
- `value` *string*, **required** — Its value, redacted before the report was sent.

## ReportEventLevel

Severity of one event in a report.

Type: one of `ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`

## ReportEventView

One logged event in a stored report.

- `ts_unix_ms` *integer (int64)*, **required** — When it happened, Unix milliseconds, or `0` when the report had none. At least 0.
- `level` *[`ReportEventLevel`](#reporteventlevel)*, **required** — Its severity.
- `target` *string*, **required** — Where it was logged (the tracing target).
- `message` *string*, **required** — The message, redacted before the report was sent.
- `fields` *array of [`ReportEventField`](#reporteventfield)*, **required** — Fields recorded with it.

## ReportFixView

The fix recorded for the report's tracking issue.

- `pr_number` *integer (int64) or null* — The pull request that fixed it, when known. At least 0.
- `pr_url` *string or null* — That pull request's page (`https://`), when known.
- `fixed_in` *string or null* — The first release with the fix, when one has shipped.

## ReportIssueState

Whether an issue is open.

Type: one of `open`, `closed`

## ReportIssueView

A GitHub issue tracking the report.

- `number` *integer (int64)*, **required** — The issue number. At least 0.
- `title` *string*, **required** — Its title.
- `state` *[`ReportIssueState`](#reportissuestate)*, **required** — Whether it is open.
- `url` *string*, **required** — Its page (always `https://`).

## RequestedArtifact

The archive an owner library deploys to this install.

- `url` *string*, **required** — Where the owner fetches it from.
- `archive_sha256` *string*, **required** — SHA-256 of the archive.
- `payload_root_sha256` *string*, **required** — Payload-root digest of the tree it unpacks to.

## RequestStatus

Wishlist row status (`open` while wishlisted; `cancelled` after un-wishlist).

Type: one of `open`, `cancelled`

## ResetFactor

The second factor a reset link asks for.

Type: one of `none`, `totp`, `passkey`

## ReviewItemJson

One stored book to review.

- `upload_id` *string*, **required** — The upload.
- `member_no` *integer (int32)*, **required** — The file's number in it. At least 0.
- `path` *string*, **required** — The file's path in the upload.
- `edition_id` *string or null* — The local edition it was stored under.
- `user_id` *integer (int64)*, **required** — The patron who uploaded it.

## ReviewPage

One page of books to review.

- `items` *array of [`ReviewItemJson`](#reviewitemjson)*, **required** — The books, oldest upload first.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; absent when this page is empty.

## RevisionConflict

Body of a `409 Conflict` from a compare-and-swap write whose
`expected_revision` lost to a newer revision.

- `error` *string*, **required** — Always `revision_conflict`.
- `current_revision` *integer (int64)*, **required** — The revision to read and retry against.

## RevokeBody

`POST /api/config/library-consents/revoke` body.

- `library_id` *string*, **required** — Library id.
- `plugin_key` *string*, **required** — Canonical plugin key.

## RevokeForm

Form body for `POST /oidc/revoke` (RFC 7009-style refresh-token revoke).

- `token` *string*, **required** — Token to revoke; treated as a refresh token (hashed before lookup). Its whole grant ends.
- `token_type_hint` *string or null* — Optional hint ignored; this server only stores refresh tokens.

## RouteJson

One route: a channel, or the built-in "In app" target, and the least
severity it takes.

- `destination_id` *string*, **required** — The channel's id, or `in-app` for the built-in target that puts the notification in every active Owner's and Administrator's inbox (the bell in the web app, and browser or desktop notifications where they turned them on). `in-app` runs no plugin and is listed first.
- `min_severity` *string*, **required** — `info`, `warning` or `critical`: notifications less urgent than this skip the channel.

## RoutesBody

Body of `PUT /api/notifications/routes/{type}`.

- `routes` *array of [`RouteJson`](#routejson)*, **required** — The type's routes, replacing the old ones; at most 32. Empty sends the type nowhere. At most 32 items.

## RouteTable

Every routing rule, by type.

- `routes` *map of string to array of [`RouteJson`](#routejson)*, **required** — Type id to its routes.

## RuleEffect

Whether a [`ScopeRule`] lets matching books in or keeps them out.

Type: one of `include`, `exclude`

## RunJson

Days in a row with listening on each.

- `from` *string (date)*, **required** — The first of them.
- `days` *integer (int32)*, **required** — How many. At least 0.

## SampleFormatJson

One format a sample is offered in.

- `format` *string*, **required** — The `format` to add to the sample path.
- `content_type` *string*, **required** — The `Content-Type` it is served with, to test with `canPlayType`. A sample whose source states no duration is served as `audio/mpeg` instead, whichever format was asked for.

## ScanPlanResponse

Result of a planned scan or acquire: [`ActionResponse`] plus every job id.

- `ok` *boolean*, **required** — True when at least one job was accepted.
- `message` *string*, **required** — Operator-facing status text.
- `job_id` *string*, **required** — First accepted (or, when none was, already queued) job id.
- `job_ids` *array of string*, **required** — Every accepted or already-queued job id, in plan order.
- `error` *string or null* — Machine slug when nothing was accepted (`conflict`, `queue_full`, `nothing_to_scan`, `nothing_to_acquire`).

## ScanRequest

Optional body for `POST /api/library/scan`.

- `account` *string or null* — When set, scan this account even if `scan_enabled` is false.
- `plugin_instance_id` *string or null* — When set, scan only this deployed plugin instance.

## SchemaStateView

Whether the database carries exactly the schema this binary applies.

The object example is the successful read; a failed read has `state`
null, `compatible` false and the `error` text.

- `state` *string or null* — The schema state (`uninitialized`, `unreleased@base<n>+<checksum>` or `frozen@<n>+<checksum>`); `null` when it could not be read.
- `compatible` *boolean*, **required** — True when this binary can run against that schema.
- `error` *string or null* — Why the state could not be read; omitted when it was.

## ScopeField

The book field a [`ScopeRule`] matches one value of.

Type: one of `genre`, `series`, `author`, `narrator`, `tag`, `collection`

## ScopeRule

One rule of a scope: a field, one value of it, and its effect.

- `field` *[`ScopeField`](#scopefield)*, **required** — The field the rule matches.
- `value` *string*, **required** — The value, compared without case and surrounding space (1 to 256 bytes).
- `effect` *[`RuleEffect`](#ruleeffect)*, **required** — Include or exclude.

## ScopeVersion

Opaque version of a scope as one read saw it, which a write names so
that it goes through only while the scope is still what was read.

The token is 32 lowercase hex digits taken from a SHA-256 over what the
scope is: for a patron, whether they have their own scope and, if so,
its stored JSON; for the library's default, its JSON. Equal content
gives an equal version, so a scope changed and changed back does not
refuse a write made from the first reading, which would leave the same
result.

Type: string

## SearchBook

An item that matched a search.

- `libraryItem` *[`LibraryItem`](#libraryitem)*, **required** — The item.

## SearchResults

`GET /api/libraries/{id}/search`.

- `book` *array of [`SearchBook`](#searchbook)*, **required** — Matching items.
- `podcast` *array of object*, **required** — Always empty.
- `narrators` *array of [`Narrator`](#narrator)*, **required** — Matching narrators.
- `tags` *array of object*, **required** — Always empty.
- `genres` *array of object*, **required** — Always empty.
- `series` *array of [`SearchSeries`](#searchseries)*, **required** — Matching series.
- `authors` *array of [`Author`](#author)*, **required** — Matching authors.

## SearchSeries

A series that matched a search.

- `series` *[`Series`](#series)*, **required** — The series.
- `books` *array of [`LibraryItem`](#libraryitem)*, **required** — Its items.

## SelectedThemeJson

The theme an administrator chose.

- `key` *string*, **required** — Key of its package.
- `name` *string*, **required** — Its name.
- `version` *string*, **required** — Version it was chosen at.
- `unavailable` *boolean*, **required** — True when the stored copy can't be read and the classic look shows in its place.

## Series

A series.

- `id` *string*, **required** — The series id.
- `name` *string*, **required** — Its name.
- `nameIgnorePrefix` *string*, **required** — The name for sorting.
- `description` *string or null* — Its description: none.
- `addedAt` *integer (int64)*, **required** — When the library first saw it, in epoch milliseconds.
- `updatedAt` *integer (int64)*, **required** — When it last changed, in epoch milliseconds.
- `libraryId` *string*, **required** — The library it is listed in.
- `books` *array of [`LibraryItem`](#libraryitem) or null* — Its items in series order, on lists.
- `progress` *[`SeriesProgress`](#seriesprogress) or null* — The patron's progress through it, when asked for.

## SeriesEntryJson

One entry of a series page, in reading order.

- `work_id` *string*, **required** — The entry's work.
- `position` *string or null* — Position in the series, as the store gave it.
- `held` *[`WorkSummaryJson`](#worksummaryjson) or null* — The work as the Library lists it, when the library holds it.
- `card` *[`Recommendation`](#recommendation) or null* — The store card, when the library does not hold it.
- `wished` *boolean*, **required** — True when the caller has an open wish for the work that this track's recording answers (one for this kind of recording, or one naming no edition); another patron's wish does not count.

## SeriesPage

A page of series.

- `results` *array of [`Series`](#series)*, **required** — The page's series.
- `total` *integer (int64)*, **required** — Series in all. At least 0.
- `limit` *integer (int64)*, **required** — Series per page. At least 0.
- `page` *integer (int64)*, **required** — The page number, from 0. At least 0.
- `sortBy` *string or null* — The sort key, echoed.
- `sortDesc` *boolean*, **required** — Whether the order is reversed.
- `filterBy` *string or null* — The filter, echoed.
- `minified` *boolean*, **required** — Whether items are minified.
- `include` *string*, **required** — The include list, echoed.

## SeriesPageJson

`GET /api/series/{id}`.

- `id` *string*, **required** — The series' id: the one asked for, or the one it merged into.
- `name` *string*, **required** — Display name.
- `authors` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — The series' authors, most books first.
- `narrators` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — Who reads its books, most books first, at most 24.
- `store` *[`StoreTextJson`](#storetextjson)*, **required** — What a store says about the series.
- `tracks` *array of [`SeriesTrackJson`](#seriestrackjson)*, **required** — The kinds of recording the series exists in (narrated, dramatised, abridged, another language), by key; one per tab.
- `track` *string or null* — The `key` of the track `entries` show; absent when the series has no recordings to split.
- `entries` *array of [`SeriesEntryJson`](#seriesentryjson)*, **required** — The entries the caller may see in the shown track, in reading order. An entry with no recording of that kind is left out.
- `held` *integer*, **required** — How many of `books` the library holds (in the shown track). At least 0.
- `books` *integer*, **required** — How many books the series has in the shown track, of those the caller may see. Two entries can be one book, so it can be less than `entries` lists. A box set is none, unless the series is sold only in box sets; the books only a held one contains count. A book that is not out yet is none until the library holds it. The library's statistics count the same way. At least 0.
- `missing` *[`MissingPrice`](#missingprice) or null* — What the `books` the library lacks cost together, from each one's cheapest store; absent when none has a price, or for a caller who may not see prices. An entry for a book that a held box set contains is not in it.
- `follow` *[`Follow`](#follow) or null* — The caller's follow of the series (and the track it keeps wishing in); absent when they do not follow it.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the series' books go with the caller's taste together, 0 to 100: the average of the matches known among `entries`; absent when fewer than two are.

## SeriesProgress

The patron's progress through a series.

- `libraryItemIds` *array of string*, **required** — The series' items, by id.
- `libraryItemIdsFinished` *array of string*, **required** — Those the patron finished.
- `isFinished` *boolean*, **required** — Whether the patron finished every one.

## SeriesRef

A series an item belongs to, with the item's place in it.

- `id` *string*, **required** — The series id.
- `name` *string*, **required** — The series name.
- `sequence` *string or null* — The item's place in the series as the library writes it (`1`, `2.5`), if known.

## SeriesTrackJson

One kind of recording a series exists in, as a series page's tab.

- `key` *string*, **required** — Pass as `track` to open the page on this recording.
- `recording` *[`RecordingTrack`](#recordingtrack)*, **required** — The kind of recording.
- `entries` *integer*, **required** — How many books the series has in this kind, before the caller's scope, counted as the page's `books`. At least 0.
- `held` *integer*, **required** — How many of those the library holds in this kind. At least 0.

## SeriesWishJson

A follow made, with what it wished for at once.

- `follow` *[`Follow`](#follow)*, **required** — The follow, which keeps wishing for new entries.
- `wished` *integer*, **required** — Entries wished for now that the caller did not wish for before. At least 0.

## SeriesWishRequest

Body of `POST /api/series/{id}/wish`: which track to keep wishing in.

- `track` *string or null* — A key from the series page's `tracks`; the page's default track when absent or blank.

## ServerSettings

The server settings apps read.

- `id` *string*, **required** — Always `server-settings`.
- `version` *string*, **required** — [`crate::COMPATIBLE_SERVER_VERSION`]: apps turn features on by it.
- `buildNumber` *integer (int32)*, **required** — Always 1. At least 0.
- `language` *string*, **required** — The interface language.
- `dateFormat` *string*, **required** — How apps format dates.
- `timeFormat` *string*, **required** — How apps format times.
- `sortingIgnorePrefix` *boolean*, **required** — Whether sorting skips leading articles: no.
- `sortingPrefixes` *array of string*, **required** — The articles sorting would skip.
- `chromecastEnabled` *boolean*, **required** — Whether apps offer casting: no.
- `homeBookshelfView` *integer (int32)*, **required** — The home shelf style (1: standard). At least 0.
- `bookshelfView` *integer (int32)*, **required** — The library shelf style (1: standard). At least 0.
- `authActiveAuthMethods` *array of string*, **required** — [`AUTH_METHODS`].
- `authOpenIDButtonText` *string*, **required** — The browser sign-in button's label.
- `authOpenIDAutoLaunch` *boolean*, **required** — Never true.
- `authLoginCustomMessage` *string or null* — The sign-in screen's note.
- `timeZone` *string*, **required** — The host's time zone name, or UTC.

## SessionDevice

The device a playback session was opened from.

- `deviceId` *string*, **required** — The device's id: the card's session id.
- `deviceName` *string or null* — The device name the app reported, if any.
- `clientName` *string or null* — The app's name, if reported.

## SessionJson

`POST /api/playback/sessions` answer.

- `session_id` *string*, **required** — The session's id, for its sync, close and track routes.
- `edition_id` *string*, **required** — The edition being played.
- `work_id` *string or null* — Its work.
- `position_ms` *integer (int64)*, **required** — Where to start, in milliseconds: the caller's stored position, or 0 for a first listen or an edition they had finished. At least 0.
- `duration_ms` *integer (int64) or null* — Runtime in milliseconds when known (see the manifest). At least 0.
- `tracks` *array of [`TrackJson`](#trackjson)*, **required** — The tracks in play order, each with the path to stream it from.
- `idle_secs` *integer (int64)*, **required** — Seconds without a report after which the session stops streaming and the player opens a new one.
- `language` *string or null* — The language the session plays, one of `languages`; null when there is no choice. Read the manifest with this `language` for the chapters it plays.
- `languages` *array of string*, **required** — The languages a new session could play instead (see the manifest); empty when there is no choice.
- `moved_from` *[`LanguageMoveJson`](#languagemovejson) or null* — Set when the caller's position was measured in another language: where it was, and whether `position_ms` is that place mapped by chapter or the start of the recording.

## SessionPage

`GET /api/me/listening-sessions`.

- `total` *integer (int64)*, **required** — Sessions in all. At least 0.
- `numPages` *integer (int64)*, **required** — Pages in all. At least 0.
- `page` *integer (int64)*, **required** — The page number, from 0. At least 0.
- `itemsPerPage` *integer (int64)*, **required** — Sessions per page. At least 0.
- `sessions` *array of [`PlaybackSession`](#playbacksession)*, **required** — The page's sessions, newest first.

## SessionsResponse

JSON body for `GET /api/auth/sessions`.

- `sessions` *array of [`SessionView`](#sessionview)*, **required** — The caller's sessions, newest first; empty for a Bearer-only caller, who has no session rows.

## SessionView

One session in the caller's list, told apart by `kind`: an operator
session or a portal (user) session.

Type: [`OperatorSessionView`](#operatorsessionview) and object or [`PortalSessionView`](#portalsessionview) and object

## SetPasswordRequest

JSON body for setting a password (self or provisioner target).

- `password` *string*, **required** — New password, used exactly as sent: at least 8 characters and at most 1024 bytes, not blank. Hashed before persist.
- `current_password` *string or null* — Required when the caller already has a password (not first-time invite setup).
- `user_id` *integer (int64) or null* — Target `users.id` when a provisioner sets another user's password.

## SettingCell

One cell of a table setting row: the scalar kinds only.

Type: boolean or [`SettingNumber`](#settingnumber) or string

## SettingKind

Value type of a declared plugin setting.

Type: one of `string`, `bool`, `integer`, `enum`, `secret`, `table`, `account`

## SettingNumber

A finite JSON number; an integer for integer settings.

Type: number

## SettingSpec

One setting a plugin declares in its `plugin.toml` `[[settings]]`:
its key, value type, default and help text.

- `key` *string*, **required** — Setting key (`[a-z][a-z0-9_]*`, at most 64 bytes).
- `label` *string or null* — Operator-facing label; omitted when the key is shown.
- `type` *[`SettingKind`](#settingkind)*, **required** — Value type: `string`, `bool`, `integer`, `enum`, `secret` or `table`.
- `values` *array of [`SettingValueSpec`](#settingvaluespec) or null* — Allowed values of an `enum` setting; omitted for other kinds.
- `default` *any JSON* — Default applied when the instance document has no value; omitted when there is none. A string, boolean or integer, or for a `table` an array of row objects, as the setting's `type` says.
- `required` *boolean or null* — True when the instance cannot run without a value; omitted when false.
- `description` *string or null* — Help text shown beside the setting; omitted when there is none.
- `columns` *array of [`SettingSpec`](#settingspec) or null* — Columns of a `table` setting, in display order: each a scalar entry naming one field of every row. Omitted for other kinds.

## SettingsResponse

Settings page payload: file values, effective runtime, and plugin groups.

- `settings` *map of string to string*, **required** — Values as written in config.toml (and env overlays), plus `output.*` from the `core.output` database document.
- `effective` *map of string to string*, **required** — Runtime-effective values after the last successful reload (auth, plugins).
- `plugins` *array of [`PluginSettingsGroup`](#pluginsettingsgroup)*, **required** — Per-plugin setting groups rendered by the Settings UI.
- `host_cpu_cores_max` *number (double)*, **required** — Host max jail CPU in cores (2 d.p.; equals logical CPU count).
- `jail_cpu_cores` *number (double) or null* — Optional global per-jail CPU ceiling in cores (from `[plugins.jail]`).
- `output_revision` *integer (int64) or null* — Revision of the `core.output` document the `output.*` values in `settings` were read from; send it back as `expected_output_revision`. `effective["output.revision"]` is the revision this host has applied, which lags the document until the host's next wakeup.
- `output_example` *[`OutputExample`](#outputexample) or null* — Where a sample book would be saved under the `output.*` values in `settings`; absent when `core.output` could not be read.

## SettingsUpdate

One `config.toml` key/value pair from a settings PATCH.

- `key` *string*, **required** — Dotted config key; rejected unless it passes the settings allowlist.
- `value` *string*, **required** — Raw string value, normalized before it is written.

## SettingValue

One setting value: a scalar, or the rows of a table setting.

Type: boolean or [`SettingNumber`](#settingnumber) or string or array of map of string to [`SettingCell`](#settingcell)

## SettingValueSpec

One allowed value of an `enum` setting: the stored id and its label.

- `id` *string*, **required** — Stored value.
- `label` *string or null* — Operator-facing label; omitted when the id is shown.

## SharedBranchesResponse

`GET /api/config/shared-branches` body.

- `node_id` *string*, **required** — Id of the node that answered.
- `nodes` *array of [`NodeView`](#nodeview)*, **required** — This node and the shared branches the caller may see.

## SharedBranchJoined

JSON body once this install joined a library as a shared branch.

- `connection` *string*, **required** — Always `shared_branch`.
- `library_id` *string*, **required** — The library id.
- `node_id` *string*, **required** — The node id the library minted for this install.
- `library_name` *string*, **required** — The library's name.
- `database` *string*, **required** — The database plugin this install now runs (`postgres`).
- `master_key_wrapped` *boolean*, **required** — Whether the shared master key was wrapped with this install's password.
- `restarting` *boolean*, **required** — Always `true`: the daemon restarts as a shared node right after answering.

## SharedGoalBody

Body of `PUT /api/stats/goal`: what the library aims for together.

- `hours` *integer (int32) or null*, **required** — Hours of listening in a calendar year, over every patron who shares theirs; `null` to have no shared goal. At least 1; at most 1000000.

## SharedGoalJson

The library's shared goal.

- `hours` *integer (int32) or null* — Hours of listening in a calendar year; absent with no goal. At least 0.

## SharedJson

Whether one thing patrons may see of each other is shown.

- `library` *boolean*, **required** — Whether the library lets patrons see it of each other.
- `me` *boolean or null* — Whether the caller shows theirs; null for an operator, who has none.

## SharedNodeRemoved

`DELETE /api/config/nodes/{node_id}` body.

- `node_id` *string*, **required** — Id of the node that was removed, trimmed.
- `removed` *boolean*, **required** — Always true: a refused removal is an error status instead.

## SharedYear

What the listed patrons add up to this calendar year.

- `listened_ms` *integer (int64)*, **required** — Time heard, in milliseconds. At least 0.
- `goal_hours` *integer (int32) or null* — The hours the library aims for in the year; absent with no goal. At least 0.
- `may_set_goal` *boolean*, **required** — Whether the caller may change that goal (`PUT /api/stats/goal`).
- `most_played` *array of [`MostPlayed`](#mostplayed)*, **required** — The books the most patrons played, of those more than one did.

## SharingBody

`POST /api/config/join/sharing` body: one library and the settings to
change for it.

- `library_id` *string*, **required** — The library (parent library id).
- `share_books` *boolean*, **required** — "Share this branch's books with *library*".
- `include_branches` *boolean*, **required** — "Include books from my own branches".
- `list_members_books` *boolean or null* — "List my members' books to *library*"; absent or `null` keeps the stored setting.
- `work_for_members` *boolean or null* — "Download for other members of *library*": take the library's work for its other members too, not only this install owner's. Absent or `null` keeps the stored setting.
- `keep_member_copies` *boolean or null* — "Keep copies of other members' books": also write a book acquired here for another member to this install's own destinations. Absent or `null` keeps the stored setting.
- `keep_copies` *boolean or null* — "Keep copies on this computer": take the library's copies of this install's person's books into its own storage. Absent or `null` keeps the stored setting.

## SharingChanged

JSON body after `POST /api/config/join/sharing`.

- `library` *[`LibraryLinkView`](#librarylinkview)*, **required** — The link with its settings as stored now.

## SharingJson

What patrons see of each other.

- `places` *[`SharedJson`](#sharedjson)*, **required** — Each other's place in a book.
- `reviews` *[`SharedJson`](#sharedjson)*, **required** — The reviews they wrote.
- `stats` *[`SharedJson`](#sharedjson)*, **required** — Each other's listening on the Stats page.

## SharingSettings

JSON body for `GET /api/config/join/sharing`.

- `libraries` *array of [`LibraryLinkView`](#librarylinkview)*, **required** — Every library this install is a branch of, with its sharing and work settings.

## Shelf

A personalized shelf on the home screen.

- `id` *string*, **required** — The shelf id, such as `continue-listening`.
- `label` *string*, **required** — The shelf's English label.
- `labelStringKey` *string*, **required** — The key apps translate the label by.
- `type` *string*, **required** — What the shelf holds: `book`, `series` or `authors`.
- `entities` *[`ShelfEntities`](#shelfentities)*, **required** — The shelf's entries.
- `total` *integer (int64)*, **required** — Entries in all. At least 0.

## ShelfEntities

A shelf's entries.

Type: array of [`LibraryItem`](#libraryitem) or array of [`Series`](#series) or array of [`Author`](#author)

## ShelfKindInfo

A shelf kind the operator can ignore (all offered by default).

- `id` *string*, **required** — Stable kind id (`finish_series`, `author`, `genre`, `from_store`, …).
- `label` *string*, **required** — Operator-visible label for this account or item.

## SigninIntegration

One integration that signs people in with its own credentials.

- `id` *string*, **required** — Integration id, used in `/api/integrations/{id}/login`.
- `name` *string*, **required** — Button label.

## SigninMethods

JSON body for `GET /api/auth/signin`: the ways this library lets people sign in.

- `operator_token` *boolean*, **required** — Whether the operator token may be entered in the SPA (only before an Owner exists).
- `oidc` *array of [`SigninOidcProvider`](#signinoidcprovider)*, **required** — Enabled OIDC identity providers, in configuration order.
- `integrations` *array of [`SigninIntegration`](#signinintegration)*, **required** — Integrations that accept their own credentials at sign-in.
- `require_second_factor` *boolean*, **required** — Whether `daemon.auth.require_second_factor` is on, so clients can explain the enrollment step.

## SigninOidcProvider

One OIDC identity provider offered on the sign-in page.

- `id` *string*, **required** — Provider id from `[auth.oidc.providers]`, used in `/api/auth/oidc/{id}/start`.
- `name` *string*, **required** — Button label.
- `preset` *string or null* — Known social preset the client may style (`google`, `github`, …), when the provider matches one.
- `can_step_up` *boolean*, **required** — Whether an Owner can confirm operator access through it: only a provider that says when the person signed in can.

## SimilarCoverJson

A cover of a similar series' or person's books.

- `work_id` *string*, **required** — The library's id of the work.
- `title` *string*, **required** — The book's title.
- `cover_path` *string or null* — Path of its cover on this server; absent when there is none.

## SimilarEntitiesJson

What a series or person is known for, and the ones most like it.

- `role` *[`PersonRoleJson`](#personrolejson) or null* — What a person is compared as: the role with more of their books, author when both have as many. Absent for a series.
- `known_for` *[`KnownFor`](#knownfor)*, **required** — Genres and themes its books share, best first. Given whatever `state` is.
- `state` *[`MeaningState`](#meaningstate)*, **required** — `ready` when `similar` was looked up; otherwise why it is empty.
- `pending` *boolean*, **required** — Whether store books are still being read by the model: asking again in a few seconds may list more.
- `similar` *array of [`SimilarEntityJson`](#similarentityjson)*, **required** — The most alike in the library and at the stores, closest first, at most 12.

## SimilarEntityJson

A series or person like the one asked about.

- `id` *string*, **required** — The id its page is opened with.
- `name` *string*, **required** — Display name.
- `authors` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — A series' authors, most books first; empty for a person.
- `image_path` *string or null* — Path of a person's picture on this server; absent for a series and when no source has one.
- `books` *integer*, **required** — Its books the caller may see, in the library and at the stores. At least 0.
- `held` *integer*, **required** — How many of those the library holds. At least 0.
- `taste_match` *integer (int32) or null* — How well its books match the caller's taste, 0 to 100: the average of those of them with a known match; absent with fewer than two. At least 0.
- `covers` *array of [`SimilarCoverJson`](#similarcoverjson)*, **required** — Up to five of its books for their covers: a series' in reading order, a person's with the library's own first.
- `shared` *array of string*, **required** — Genres and themes both are known for, at most three: why they are alike. Empty when they are only close in meaning.

## SimilarWorks

Answer of `GET /api/library/works/{id}/similar`.

- `state` *[`MeaningState`](#meaningstate)*, **required** — `ready` when `works` was looked up; otherwise why it is empty.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The held works most like the one asked about, most alike first. Empty when the work has no vector yet.

## SittingJson

The caller's longest sitting: quarter hours in a row, each with
listening in it.

- `started_at` *string (date-time)*, **required** — When it began, to the quarter hour (RFC 3339).
- `listened_ms` *integer (int64)*, **required** — Time heard in it, in milliseconds. At least 0.
- `work_id` *string or null* — The book most of it went to; absent when the caller may not see it or the library no longer has it.

## SourceConfigOptionInfo

One storefront config option (key, label, allowed values).

- `key` *string*, **required** — Config table key (for example `container`).
- `label` *string*, **required** — Operator-facing option name.
- `values` *array of [`ConfigOptionValueInfo`](#configoptionvalueinfo)*, **required** — Allowed values the SPA may offer for this option.

## SourceConnected

JSON body of a connected store account.

- `ok` *boolean*, **required** — Always `true`.
- `account_id` *string*, **required** — The store's id for the account.
- `source` *string*, **required** — The source's id, as listed by `GET /api/portal/sources`.
- `plugin_key` *string*, **required** — The plugin that owns the account.

## SourceInfo

One enabled storefront as shown on the portal Accounts page.

- `id` *string*, **required** — Source plugin id (`audible`, `libro`, …).
- `name` *string*, **required** — Operator-facing storefront name.
- `auth` *string*, **required** — Portal auth mode (`password` or `oauth`; catalog-only `none` stores are not listed).
- `open_titles` *boolean*, **required** — Whether the store's titles are free and need no sign-in, so any of them can be added with `POST /api/store-books/take`.
- `config_options` *array of [`SourceConfigOptionInfo`](#sourceconfigoptioninfo)* — Store-specific knobs the SPA can present (omitted when empty).
- `brand` *[`BrandInfo`](#brandinfo)*, **required** — Storefront colors and logo href for the Accounts UI.

## SourceRating

How one store or book site rates a title.

- `source` *string*, **required** — The storefront or metadata provider: its plugin id, which also names its icon (`/api/stores/{id}/icon`).
- `name` *string or null* — The plugin's display name, when it is deployed here.
- `overall` *number (double)*, **required** — Mean overall rating, above 0 and at most 5.
- `performance` *number (double) or null* — Mean narration rating, when the source splits its ratings.
- `story` *number (double) or null* — Mean story rating, when the source splits its ratings.
- `rating_count` *integer (int64)*, **required** — How many people rated it; at least 1.
- `review_count` *integer (int64) or null* — How many wrote a review, when the source says.

## SourcesResponse

JSON body for `GET /sources`.

- `sources` *array of [`SourceInfo`](#sourceinfo)*, **required** — Enabled storefronts the SPA may offer for connect / login. A catalog-only storefront (no sign-in) is listed only when asked for.

## SpanJson

A stretch of days as the answers write it.

- `period` *[`StatsPeriod`](#statsperiod)*, **required** — What was asked for.
- `from` *string (date) or null* — Its first day; for the whole history the first day anything was heard or added, absent when nothing was.
- `to` *string (date)*, **required** — Its last day: today where the reader is.
- `time_zone` *string*, **required** — IANA name of the zone the days are counted in.

## SplitJson

The result of a split.

- `work_id` *string*, **required** — The new work the expressions moved to.
- `split_from` *string*, **required** — The work that was split.

## StartBody

`POST /api/config/join/start` body.

- `address` *string* — The library's address. Left out with `from_card`.
- `from_card` *string or null* — The library id of a library this install holds an active library card for: the branch replaces the card. The library's address and pinned certificate come from the card, so `address` and `fingerprint` are left out, and the branch name defaults to the card's name. Not with `shared_branch`.
- `fingerprint` *string or null* — The fingerprint the operator confirmed (self-signed libraries).
- `branch_name` *string or null* — The name to join as (default: this machine's name).
- `shared_branch` *boolean* — Offer to join as a shared branch (a shared node that shares the library's database): only an empty install may, and its data is replaced.

## StatsPeriod

The stretch of time a stats page covers, in the reader's own days.

Type: one of `week`, `month`, `year`, `all`

## StatsSettingsBody

Body of `PATCH /api/stats/settings`: each field left out stays as it is.

- `time_zone` *string or null* — IANA name of the zone the caller's days are counted in, as their browser reports it.
- `goal` *[`GoalBody`](#goalbody) or null* — Their goal for the year; `null` to have none.
- `notice_seen` *boolean or null* — `true` once they answered the note that patrons see each other's listening; `false` changes nothing.

## StatsSettingsJson

What a patron set for their stats.

- `time_zone` *string or null* — IANA name of the zone their days are counted in when others see them; absent until a browser has reported one.
- `goal` *[`ListeningGoal`](#listeninggoal) or null* — Their goal for the year.
- `notice_seen` *boolean*, **required** — Whether they answered the note that patrons see each other's listening.

## Status

`GET /status`: what an app asks before it signs in.

- `app` *string*, **required** — Always [`STATUS_APP`].
- `serverVersion` *string*, **required** — The server release whose API this one answers like ([`crate::COMPATIBLE_SERVER_VERSION`]).
- `isInit` *boolean*, **required** — Always true: the library is set up before an app can sign in.
- `language` *string*, **required** — The interface language apps show server text in.
- `authMethods` *array of string*, **required** — [`AUTH_METHODS`].
- `authFormData` *[`AuthFormData`](#authformdata)*, **required** — What the sign-in screen shows.

## StatusResponse

Library and daemon snapshot for `GET /api/status`.

- `accounts` *integer*, **required** — Count of configured store accounts. At least 0.
- `books` *integer*, **required** — Held works in the library (the works page index). At least 0.
- `acquired` *integer (int64)*, **required** — Held works whose furthest acquire state is `acquired`.
- `pending` *integer (int64)*, **required** — Held works still needing acquire (`not_acquired`).
- `error` *integer (int64)*, **required** — Held works stuck in `error` after a failed acquire.
- `in_progress` *integer (int64)*, **required** — Held works currently `queued` or `downloading`.
- `failed_jobs` *integer*, **required** — Failed scans and downloads nothing has made up for since: the jobs `GET /api/jobs` lists with a `retry` and without `superseded`. At least 0.
- `active_scans` *integer (int64)*, **required** — Store scans waiting or running. At least 0.
- `listen` *string*, **required** — Comma-joined `daemon.listen` addresses from live config.
- `storage_backend` *string*, **required** — Comma-joined enabled destination plugin ids, or `none`.
- `auth_enabled` *boolean*, **required** — Whether the live auth middleware requires operator credentials.
- `events` *[`EventQueueStatus`](#eventqueuestatus)*, **required** — Durable domain-event delivery-queue counters.

## StepUp

The fresh proof that confirms a branch. `Debug` prints no code.

Type: object

## StepUpMethod

A way to confirm a branch consent is really the signed-in user's.

Type: one of `totp`, `passkey`

## StorageFeedState

The state of a destination's change feed, as the API reports it.

Type: one of `off`, `healthy`, `gap`, `failing`

## StorageSyncView

How a destination notices changes made outside Bookclerk: its change
feed's state and its listings (storage destinations ADR, decision 5).

- `feed_state` *[`StorageFeedState`](#storagefeedstate)*, **required** — The change feed's state: `off` (no feed; listings alone), `healthy`, `gap` (the feed may have missed changes; a listing runs at once) or `failing` (reading the feed failed; listings cover it).
- `feed_error` *string or null* — The last feed failure.
- `feed_checked_at` *string or null* — RFC 3339 time the feed was last read.
- `listed_at` *string or null* — RFC 3339 time the last listing finished.
- `next_listing_at` *string or null* — RFC 3339 time the next scheduled listing is due.
- `listing_in_progress` *boolean*, **required** — True while a listing is in progress (it continues on the next pass).
- `listing_error` *string or null* — Why the last listing failed or its removals were held back.
- `objects` *integer (int64)*, **required** — Files the destination held after the last listing or feed page. At least 0.

## StoreBookJson

The card of a book the stores sell.

- `held` *boolean*, **required** — Whether the library holds the card's work (`card.work_id`), so the book has a library page (`GET /api/library/works/{id}`).
- `recording_held` *boolean*, **required** — Whether the library holds the kind of recording the address names: false for a dramatised edition of a book held only as a narration, which can still be wished for. An address that names a work, or a recording whose kind is not known, answers the same as `held`.
- `card` *[`Recommendation`](#recommendation)*, **required** — The book as the stores list it, with the prices they gave.

## StoredCopyJson

One copy of an edition at one destination.

- `edition_id` *string*, **required** — The edition it is a copy of.
- `destination` *string*, **required** — The destination that holds it.
- `format` *string or null* — Its format as `output.copies` names it; `null` for audio that is no output copy the library knows.
- `quality` *string or null* — Its quality; `null` exactly when `format` is.
- `language` *string or null* — The language of a copy made once per language.
- `storage_key` *string or null* — Where its main audio file is on the destination.
- `source_store` *string or null* — The store the audio was downloaded from, when known.
- `bitrate_kbps` *integer (int32) or null* — Average audio bitrate in kilobits per second, once measured. At least 0.
- `written_at` *string or null* — When the main audio file was last written (RFC 3339).
- `supplied_by` *[`CopySupplierJson`](#copysupplierjson) or null* — The branch it came from, or the copy it was made from did; `null` for one this library downloaded itself.

## StoredReportView

The stored report as the collector keeps it.

- `version` *string*, **required** — The Bookclerk version that sent it.
- `trigger` *string*, **required** — Why it was sent.
- `os` *string*, **required** — The sender's operating system.
- `arch` *string*, **required** — The sender's CPU architecture.
- `distro` *string*, **required** — The sender's Linux distribution, or empty.
- `events` *array of [`ReportEventView`](#reporteventview)*, **required** — Its events, oldest first.

## StoreEdition

One storefront edition of a work (for multi-store purchase links).

- `source` *string*, **required** — Canonical storefront / plugin id (`audible`, `libro`, `chirp`, …).
- `product_id` *string*, **required** — Storefront-native product id (ASIN, ISBN, UUID, …).

## StoreGenresJson

The genre labels one source gave a work.

- `plugin_key` *string or null* — The storefront plugin of the listing; absent for the work's own metadata.
- `store` *string or null* — The id of the deployed storefront whose plugin is `plugin_key`, when one is deployed on this node.
- `labels` *array of string*, **required** — Each label path, its pieces joined with `" > "`.

## StorePriceHistory

What one store asked for a title over time.

- `source` *string*, **required** — Storefront id.
- `product_id` *string*, **required** — The store's product the prices are for.
- `member` *boolean*, **required** — Whether these are the prices the caller pays with their account at the store: a member's, and everyone's while the store had no member price.
- `currency` *string*, **required** — ISO 4217 code of every price here.
- `periods` *array of [`PricePeriod`](#priceperiod)*, **required** — The prices, oldest first, each for the time nothing changed.

## StoreSearchLayout

How a person's store search shows its results.

Type: one of `covers`, `list`, `prices`

## StoreTextJson

What a store says about a series or person.

- `description` *string or null* — The store's description or biography, whole.
- `image_path` *string or null* — Same-origin path of the store's image (a series cover or a photo).
- `page_url` *string or null* — The store's own page; absent for a caller who may not see store links.
- `source` *string or null* — Storefront id of the store the text and the page are from, as a store card's `source` names it, or its PluginKey when that store is no longer registered here; absent when no store has said anything yet.
- `book_count` *integer (int32) or null* — How many books the store lists in the series (or by the person). At least 0.
- `filling` *boolean*, **required** — True while a catalog fill queued for this page has not finished: read the page again when the caller's jobs change.

## SyncBody

`POST /player/api/session/{id}/sync` and `.../close`: where the patron
is.

- `currentTime` *number (double) or null* — The position, in seconds.
- `timeListened` *number (double) or null* — Seconds listened since the last sync.
- `duration` *number (double) or null* — The runtime the app measured, in seconds.

## SyncJson

`POST /api/playback/sessions/{id}/sync` and `.../close` answer.

- `progress` *[`ProgressJson`](#progressjson)*, **required** — The caller's progress after the report.
- `finished_now` *boolean*, **required** — True when this report is the one that reached the edition's end: the edition and its work are now finished for the caller.

## SyncResult

One entry's outcome in a batch sync.

- `id` *string*, **required** — The session or item id the entry named.
- `success` *boolean*, **required** — Whether it was applied.
- `error` *string or null* — Why not, when it was not.

## SyncResults

`POST /api/session/local-all`.

- `results` *array of [`SyncResult`](#syncresult)*, **required** — One outcome per entry, in the order sent.

## TailConsumer

One tail consumer (`tail_consumers` entry), shaped as Wrangler's.

- `service` *string*, **required** — The destination name of the instance that receives the items; its plugin must carry the `tail` signal.

## TakeTitleBody

`POST /api/store-books/take` body: the free title to add.

- `store` *string*, **required** — The storefront's id, as a card's `candidate_source` gives it.
- `product_id` *string*, **required** — The store's own id for the product.

## TasteChart

The chart a patron's My Taste page draws their taste as: each draws
the broad groups and the fine interests inside them, sized by how much
each weighs.

Type: one of `treemap`, `sunburst`, `bubbles`

## TasteImportance

How much a patron wants one axis of their taste to count.

Type: one of `less`, `usual`, `more`

## TasteMatches

Answer of `POST /api/discover/taste/matches`.

- `matches` *array of integer (int32) or null*, **required** — Each book's match with the caller's taste, 0 to 100, in the order asked; `null` where it is not known.
- `pending` *boolean*, **required** — Whether some of the unknown ones are still being measured: ask again in a few seconds. `false` when the rest stay unknown.

## TasteRadar

Answer of `POST /api/discover/taste/radar`.

- `state` *[`RadarState`](#radarstate)*, **required** — `ready` when `axes` places the book; otherwise why it is empty.
- `profile_revision` *string or null* — The revision of the caller's taste profile the book was measured against. A book's scores are the same wherever they are shown while this stays, for the same request: a work known by its title alone may be measured by the listing text sent with it, so its id sent alone can score otherwise. Absent unless `state` is `ready`.
- `axes` *array of [`RadarAxis`](#radaraxis)*, **required** — One to six spokes, each one interest or one of the book's genres. Four show the parts that weigh most in the caller's taste (`picked` `taste`): its broad groups shared out by weight, each group's spokes its interests that carry the book's genres first, then its heaviest. Then what the book is that those leave out (`picked` `book`): the interest it ranks by, interests that carry its genres wherever the book sits on them; up to two of its genres no spoke drawn stands for (`picked` `genre`); then interests where its `position` is above 0. An interest named after one work is a spoke only while the caller finished or rated that work, or when it is the one the book ranks by (`ranked_by` always names a spoke). Spokes of one broad group sit together, the heaviest group's first, genre spokes last. Empty unless `state` is `ready`.
- `ranked_by` *string or null* — The id of the axis the book ranks by on the caller's shelves: the one of the largest `contribution`, which need not be the one of the largest `score`. Absent when the book fits no axis.

## TasteSettingsBody

Body of `PATCH /api/discover/taste`.

- `library_prior` *[`LibraryPrior`](#libraryprior)*, **required** — Whether the library's shelves may stand in while the caller has few books of their own.

## TasteStats

Answer of `GET /api/stats/taste`.

- `state` *[`PatronStatsState`](#patronstatsstate)*, **required** — Why patrons are listed, or not.
- `closest` *array of [`AlikeJson`](#alikejson)*, **required** — Up to 3 patrons whose taste has the most in common with the caller's, the closest first.
- `fitting` *array of [`FittingJson`](#fittingjson)*, **required** — Up to 4 books other patrons finished and the caller has not started, the best match first.
- `patrons` *array of [`QueueWisher`](#queuewisher)*, **required** — The patrons named above, each once.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The books named above, each once.

## TasteWork

One work on the page.

- `work_id` *string*, **required** — The work.
- `title` *string*, **required** — Its display title.
- `evidence` *array of [`Evidence`](#evidence)*, **required** — Why the work is part of the caller's taste. `household` alone marks a work that is the library's and not the caller's own.

## TcpGrantView

Operator-facing TCP grant (`host` + `ports`).

- `host` *string*, **required** — Hostname or `*.` wildcard.
- `ports` *array of integer (int32)*, **required** — Destination ports.

## Temporality

Metrics temporality a destination entry asks for.

Type: one of `cumulative`, `delta`

## TestSent

The answer to a test send.

- `notification_id` *string*, **required** — The stored test notification.
- `delivery_id` *string*, **required** — Its delivery; follow it in the delivery log.

## ThemeChoice

A theme from the list, as it was shown.

- `key` *string*, **required** — Its `key`.
- `version` *string*, **required** — Its `version`, so what is applied is what was looked at.

## ThemeJson

What a page needs to wear the library's look.

- `name` *string*, **required** — The theme's name.
- `revision` *string*, **required** — Digest of the frozen theme; another value means another look.
- `classic` *boolean*, **required** — True for the look built into Bookclerk.
- `logos` *[`ThemeLogosJson`](#themelogosjson) or null* — The library's logo; `null` to show Bookclerk's own.
- `document` *object*, **required** — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.

## ThemeLogoJson

One logo image.

- `url` *string*, **required** — Path of the PNG on this server.
- `width` *integer (int32)*, **required** — Width in pixels. At least 0.
- `height` *integer (int32)*, **required** — Height in pixels. At least 0.

## ThemeLogosJson

A theme's logo, for light and dark surfaces.

- `alt` *string*, **required** — Text to show or read out in its place.
- `light` *[`ThemeLogoJson`](#themelogojson)*, **required** — The logo for light surfaces.
- `dark` *[`ThemeLogoJson`](#themelogojson)*, **required** — The logo for dark surfaces.

## ThemesResponse

The themes the library can choose from, and its choice.

- `selected` *[`SelectedThemeJson`](#selectedthemejson) or null* — The theme in use; `null` for the classic look.
- `classic` *object*, **required** — Every value of the theme, in the shape of a package's `theme.json` with nothing left out and each logo as its SHA-256.
- `themes` *array of [`AvailableThemeJson`](#availablethemejson)*, **required** — Every installed theme, by name.

## TitleMeta

Bibliographic fields suitable for an Audible-style detail panel.

- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `title` *string or null* — Display title as shown on the storefront or library card.
- `subtitle` *string or null* — Optional subtitle when the catalog distinguishes it from the title.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `series` *string or null* — Series name when the title belongs to a named series.
- `series_index` *string or null* — Position within the series (e.g. `1`, `1.5`) when known.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `cover_url` *string or null* — HTTPS URL for cover art when the catalog exposes one.
- `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
- `description` *string or null* — Publisher or storefront synopsis; may be truncated for embeddings.
- `publisher` *string or null* — Publisher imprint as reported by the catalog.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `published_at` *string or null* — Publication date string from the catalog (ISO or storefront format).
- `categories` *string or null* — Genre / subject tags as a single delimited string when known.
- `language` *string or null* — BCP-47 / storefront language code (`en`, `de`, …) when known.
- `is_abridged` *boolean or null* — `Some(true)` abridged / `Some(false)` unabridged when the storefront said so.
- `genre_concepts` *array of [`WorkGenreJson`](#workgenrejson)* — The genre vocabulary concepts [`Self::categories`] resolve to, most specific only, as a library work's details list them, so a dialog shows the same normalized genres for a store record as for a work.
- `rating_overall` *number (double) or null* — Audible community overall rating (0–5).
- `rating_performance` *number (double) or null* — Narration / performance sub-score when the storefront splits ratings.
- `rating_story` *number (double) or null* — Story / content sub-score when the storefront splits ratings.
- `rating_count` *integer (int64) or null* — Count of star ratings (Audible `num_ratings`).
- `review_count` *integer (int64) or null* — Count of written reviews (Audible `num_reviews`).
- `reviews` *array of [`TitleReview`](#titlereview)* — Deprecated: reviews load via `/api/discover/title-reviews`. Kept empty for older clients; prefer the paginated reviews endpoint.

## TitleMetaBatchBody

Body for batched title-metadata lookups (max 24 queries).

- `queries` *array of [`TitleMetaQuery`](#titlemetaquery)* — Per-title metadata queries in this batch.

## TitleMetaBatchResponse

Title-metadata results aligned with the request; failed items are `null`.

- `results` *array of [`TitleMeta`](#titlemeta) or null*, **required** — One optional metadata payload per query; enrichment errors become `None`.
- `incomplete` *array of boolean*, **required** — Per query, in order: `true` when its result is not a final answer (the query failed or ran past the batch deadline, so its `null` is no answer, or a metadata provider or store failed or timed out while it resolved, so it may be missing details), so the client shows it but does not keep it and may ask again later.

## TitleMetaQuery

Query for public title metadata (Audnexus / Audible catalog).

- `title` *string* — Display title as shown on the storefront or library card.
- `authors` *string or null* — Comma-separated author names when the storefront provides them.
- `asin` *string or null* — Audible / Amazon ASIN when this edition is sold on Audible.
- `isbn` *string or null* — Canonical ISBN-13 (or ISBN-10 normalized) when published.
- `narrators` *string or null* — Comma-separated narrator names when known.
- `length_minutes` *integer (int64) or null* — Audiobook runtime in whole minutes when known.
- `region` *string* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `store_editions` *array of [`StoreEdition`](#storeedition)* — Store editions that listed this title (the search hit's or card's `store_editions`), at most 16. A sparse record is filled from each of these stores that declared `detailByProductId`, by the product id it gave the title, before the stores that declared `detailByIsbn` are asked by ISBN.

## TitleRatings

The ratings of one title, one per source, the most rated first.

- `sources` *array of [`SourceRating`](#sourcerating)*, **required** — Each source that rates the title and says how many people did.

## TitleRequestRecord

Personal wishlist row (also contributes to the shared global queue while open).

- `id` *integer (int64)*, **required** — Surrogate primary key assigned by the database.
- `uuid` *string*, **required** — Stable UUID for this row (API / foreign-key identity).
- `identity_id` *integer (int64) or null* — Foreign key to `portal_identities.id`.
- `title` *string*, **required** — Display title: the title of the wish's work.
- `authors` *string or null* — Comma-separated authors: the work's author credits in billing order.
- `asin` *string or null* — Amazon ASIN from the wish's storefront sources, when one carries it.
- `isbn` *string or null* — ISBN-10/13 from the wish's storefront sources, when one carries it.
- `notes` *string or null* — Free-form operator or requester notes.
- `status` *[`RequestStatus`](#requeststatus)*, **required** — Lifecycle status for the row (user, request, …).
- `work_key` *string* — Bibliographic card key (`isbn:…` / `asin:…` / `soft:…`) clients use to match a wish to a catalog card. Derived from the work's title and authors and the sources' identifiers on every read, never stored.
- `work_id` *string*, **required** — The work the wish is for; wishes for one work in one kind of recording are one queue entry.
- `recording` *[`RecordingTrack`](#recordingtrack) or null* — The kind of recording the wish is for: the track of the edition it names. Only a holding of that track satisfies it (owning the narrated book leaves a wish for the dramatised one open). Absent when the wish names no edition, so any recording satisfies it.
- `edition_id` *string or null* — The edition the wish named, when the library knows it.
- `resolved_edition_id` *string or null* — Edition (`editions.id`) the library holds once the wishlist item is fulfilled.
- `cover_url` *string or null* — HTTPS URL for cover art when known.
- `cover_path` *string or null* — Same-origin path of this cover's processed images, set by the daemon when `cover_url` is an `https` URL. Append `/128` (thumbnail), `/360` (card) or `/full`, so a client can show covers without loading `cover_url` from another site.
- `sources` *array of [`TitleRequestSourceRecord`](#titlerequestsourcerecord)* — Per-storefront snapshots (empty for legacy rows).
- `description` *string or null* — Blurb / synopsis text (may contain HTML).
- `subtitle` *string or null* — Optional subtitle from bibliographic metadata.
- `narrators` *string or null* — Comma-separated or JSON narrator list when present.
- `series` *string or null* — Series name when the title belongs to a series.
- `series_index` *string or null* — Position within the series (storefront string form).
- `publisher` *string or null* — Publisher name from metadata enrichment or the storefront.
- `length_minutes` *integer (int64) or null* — Runtime in whole minutes when the storefront reports it.
- `published_at` *string or null* — Publication date string from the storefront or enrichment.
- `genres` *string or null* — Merged genre / category list for display.
- `language` *string or null* — BCP-47 or storefront language code when known.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the book goes with the caller's taste, 0 to 100, as its shelves rank it; absent when that is not known. Set when the row is served, never stored.
- `store_editions` *array of [`WishlistStoreEdition`](#wishliststoreedition)* — Distinct storefront editions contributing to this wishlist item.
- `purchase_hints` *array of [`WishlistPurchaseHint`](#wishlistpurchasehint)* — Purchase URLs and prices observed per storefront.
- `created_at` *string (date-time)*, **required** — RFC 3339 timestamp when the row was inserted.
- `updated_at` *string (date-time)*, **required** — RFC 3339 timestamp when the row was last modified.

## TitleRequestSourceRecord

Per-storefront catalog/pricing snapshot attached to a wishlist row.

- `id` *integer (int64)*, **required** — Surrogate primary key assigned by the database.
- `title_request_id` *integer (int64)*, **required** — Foreign key to `title_requests.id`.
- `source` *string*, **required** — Content-source plugin id (`audible`, `libro`, …).
- `product_id` *string*, **required** — Storefront product id (ASIN, ISBN, UUID, …).
- `title` *string or null* — Display title of the work or edition.
- `subtitle` *string or null* — Optional subtitle from bibliographic metadata.
- `authors` *string or null* — Comma-separated or JSON author list from the storefront.
- `narrators` *string or null* — Comma-separated or JSON narrator list when present.
- `series` *string or null* — Series name when the title belongs to a series.
- `series_index` *string or null* — Position within the series (storefront string form).
- `asin` *string or null* — Amazon ASIN when known; otherwise null.
- `isbn` *string or null* — ISBN-10/13 when known; otherwise null.
- `description` *string or null* — Blurb / synopsis text (may contain HTML).
- `publisher` *string or null* — Publisher name from metadata enrichment or the storefront.
- `length_minutes` *integer (int64) or null* — Runtime in whole minutes when the storefront reports it.
- `published_at` *string or null* — Publication date string from the storefront or enrichment.
- `categories` *string or null* — Storefront category / genre path list (serialized).
- `language` *string or null* — BCP-47 or storefront language code when known.
- `cover_url` *string or null* — HTTPS URL for cover art when known.
- `url` *string or null* — Storefront product or purchase URL when known.
- `price_cents` *integer (int64) or null* — Observed price in minor currency units, when known.
- `currency` *string or null* — ISO 4217 currency code for price fields.
- `price_label` *string or null* — Storefront-formatted price string for display.
- `list_price_cents` *integer (int64) or null* — List/MSRP price in minor units, when known.
- `list_price_label` *string or null* — Storefront-formatted list price for display.
- `member_price_cents` *integer (int64) or null* — Member/subscriber price in minor units, when known.
- `member_price_label` *string or null* — Storefront-formatted member price for display.
- `observed_at` *string (date-time) or null* — RFC 3339 time when this storefront snapshot was observed.
- `created_at` *string (date-time)*, **required** — RFC 3339 timestamp when the row was inserted.
- `updated_at` *string (date-time)*, **required** — RFC 3339 timestamp when the row was last modified.

## TitleReview

One Audible customer review for the title detail panel.

- `id` *string or null* — Stable identifier for this item.
- `title` *string or null* — Display title as shown on the storefront or library card.
- `body` *string*, **required** — Full review text from the storefront.
- `author_name` *string or null* — Display name of the review author on the storefront.
- `overall_rating` *integer (int64) or null* — Overall star rating for this review when present.
- `performance_rating` *integer (int64) or null* — Narration sub-rating for this review when present.
- `story_rating` *integer (int64) or null* — Story sub-rating for this review when present.
- `submitted_at` *string or null* — When the review was submitted (storefront timestamp string).

## TitleReviewsPage

One page of title reviews for infinite scroll.

- `asin` *string*, **required** — Audible / Amazon ASIN when this edition is sold on Audible.
- `page` *integer (int32)*, **required** — 1-based page index for this reviews / list request. At least 0.
- `page_size` *integer (int32)*, **required** — Maximum number of items returned in this page. At least 0.
- `has_more` *boolean*, **required** — When true, another page is available by incrementing [`Self::page`].
- `sort_by` *string*, **required** — Remote sort key for reviews (`MostHelpful` or `MostRecent`, as applied).
- `reviews` *array of [`TitleReview`](#titlereview)*, **required** — Review rows on this page.

## TitleReviewsQuery

Query for a page of Audible customer reviews.

- `asin` *string*, **required** — Audible / Amazon ASIN when this edition is sold on Audible.
- `region` *string* — Marketplace / region code (`us`, `uk`, …) for catalog lookups.
- `page` *integer (int32)* — 1-based page index. At least 0.
- `page_size` *integer (int32)* — Page size (clamped server-side to 1..=20). At least 0.
- `sort_by` *string* — `MostHelpful` (default) or `MostRecent`.

## TitleSampleJson

`POST /api/discover/title-sample` answer. At most one path is given;
none means no sample can be played here, so the app shows no sample
control.

- `edition_sample_path` *string or null* — Same-origin path of a sample cut from the held edition (`GET /api/library/editions/{id}/sample`); present when the caller may hear that edition and this node reaches its audio.
- `sample_path` *string or null* — Same-origin path of a storefront's sample of the title, to play with `GET`; absent when an edition sample is offered instead, or no store that lists the title offers one.
- `formats` *array of [`SampleFormatJson`](#sampleformatjson)* — The formats either path plays in, best first: a player takes the first its `canPlayType` accepts and adds `?format=` to the path. The last plays everywhere. Absent when no path is given.

## TitleSampleQuery

`POST /api/discover/title-sample` request: the title as title-meta
sees it, and the edition this library holds of it, when it holds one.

Includes every field of [`TitleMetaQuery`](#titlemetaquery).

- `edition_id` *string or null* — The library edition the caller would hear a sample of (an `id` in a work's `editions`); the stores are asked only when this node cannot cut a sample from it.

## TitleTaken

`POST /api/store-books/take` answer.

- `work_id` *string*, **required** — The book's work in the library (`GET /api/library/works/{id}`).
- `job_id` *string or null* — The download, as `/api/jobs` lists it; absent when the library already has a copy.

## TogetherJson

A book the caller and others are in the middle of.

- `work_id` *string*, **required** — The book.
- `edition_id` *string*, **required** — The edition the caller plays, which the places are counted in.
- `places` *[`EditionPatronsJson`](#editionpatronsjson)*, **required** — How far each of them is, and which chapters are safe to talk about.

## TokenError

A token-endpoint refusal as RFC 6749 §5.2 writes it: JSON with an
`error` code and a human-readable `error_description`, sent with
`Cache-Control: no-store`.

- `error` *[`TokenErrorCode`](#tokenerrorcode)*, **required** — What went wrong, as a client library branches on it.
- `error_description` *string or null* — A sentence for the person debugging the client; never a secret or a token.

## TokenErrorCode

The `error` code of a token-endpoint refusal (RFC 6749 §5.2), which also
fixes its status.

Type: one of `invalid_request`, `invalid_client`, `invalid_grant`, `unsupported_grant_type`, `server_error`

## TokenForm

`application/x-www-form-urlencoded` body for `POST /oidc/token`.

- `grant_type` *string*, **required** — Grant: `authorization_code` or `refresh_token`; anything else is 400.
- `code` *string or null* — Authorization code from the redirect (`authorization_code` grant).
- `redirect_uri` *string or null* — Must match the URI bound to the consumed authorization code.
- `client_id` *string or null* — Client id; required for code exchange, optional (but checked) on refresh.
- `client_secret` *string or null* — Client secret for confidential clients (`client_secret_post`).
- `code_verifier` *string or null* — PKCE verifier; SHA-256 must match the stored challenge.
- `refresh_token` *string or null* — Refresh token to use (`refresh_token` grant). It works once: the answer carries the one that replaces it.

## TokenResponse

Successful token-endpoint JSON (access, optional refresh, and ID tokens).

- `access_token` *string*, **required** — RS256 JWT access token bound to the User (`token_use=access`).
- `token_type` *string*, **required** — Always `Bearer` for this server.
- `expires_in` *integer (int64)*, **required** — Access-token lifetime in seconds (same as [`ACCESS_TTL_SECS`]).
- `refresh_token` *string or null* — Opaque refresh token when the client is allowed to receive one. Each use replaces it; using a replaced one ends the grant.
- `id_token` *string*, **required** — RS256 ID token; profile/email claims follow the granted scope.
- `scope` *string*, **required** — Space-separated scopes granted to this token pair.

## TotpChallenge

Password accepted, but an authenticator-app code is needed before a session is issued.

- `ok` *boolean*, **required** — Always `true`: the password step succeeded.
- `mfa` *[`TotpChallengeDetails`](#totpchallengedetails)*, **required** — The second step the client must complete.

## TotpChallengeDetails

The pending second-factor step after a password login.

- `method` *string*, **required** — Always `totp`: finish with `POST /api/auth/totp/login`.
- `challenge_id` *string*, **required** — Challenge to send with the code; expires after five minutes.

## TotpEnrolled

The answer to a confirmed TOTP enrollment.

- `ok` *boolean*, **required** — Always `true`.
- `recovery_codes` *array of string or null* — Ten single-use recovery codes, when this is the caller's first second factor; shown this once. Absent when the caller already had codes.

## TotpEnrollment

JSON body after TOTP enrollment began: what the authenticator app needs.

- `secret` *string*, **required** — Pending base32 secret, for typing into an app by hand.
- `otpauth_url` *string*, **required** — `otpauth://` URL the QR code encodes.
- `qr_svg` *string*, **required** — The QR code as an SVG document, ready to inline.

## TotpReauthBody

Optional current password for enroll/disable step-up.

- `current_password` *string or null* — Password used for recent-reauth when the user already has a credential.

## TotpStatus

JSON body for `GET /api/auth/totp`.

- `enabled` *boolean*, **required** — Whether an authenticator app is confirmed for the caller.

## TraceResponse

Body of `GET /api/observability/traces/{trace_id}`.

- `store` *string*, **required** — The store that answered, by destination name.
- `spans` *[`QueryAnswer`](#queryanswer)*, **required** — The trace's spans, oldest first.
- `logs` *[`QueryAnswer`](#queryanswer)*, **required** — The log records written inside the trace, oldest first.
- `partial` *array of [`PartialNode`](#partialnode)*, **required** — Other nodes whose last minutes the answer lacks, as in a query.

## TracesSettings

The traces signal: spans of the host's units of work.

- `enabled` *boolean* — Whether traces are recorded at all.
- `head_sampling_rate` *number (double) or null* — Share of traces kept; the top-level rate when absent. Decided once per trace at its root span.
- `persist` *boolean* — Keep traces in the local store when one is deployed.
- `destinations` *array of string* — Destination names that receive traces.

## TrackJson

One audio file of an edition, as a player sees it.

- `index` *integer*, **required** — The track's place in play order, from 0. At least 0.
- `path` *string or null* — Path to stream it from, on this origin; only in a session's answer.
- `captions` *string or null* — Path to the track's captions (WebVTT), on this origin; only in a session's answer, and only when the track has a transcript of the whole file.
- `content_type` *string*, **required** — Media type the stream states, such as `audio/mp4`.
- `bitrate_kbps` *integer (int32) or null* — Average bitrate in kilobits per second, once probed. At least 0.
- `lossless` *boolean*, **required** — True for a lossless encoding.

## TranscribeJson

A queued transcript.

- `job_id` *string*, **required** — The `transcribe` job that does the work; it answers through the jobs API. A transcript already queued for the edition is returned rather than a second one.

## TransportRefused

JSON body of a `403` from the node API's transport policy: the
connection is plain HTTP off loopback, or arrived through a proxy the
policy does not trust, and `reason` names the check that refused it.

- `error` *string*, **required** — Always `transport_insecure`.
- `reason` *string*, **required** — The transport check that refused the connection (`plain_http`, `unknown_peer`, `untrusted_forwarding`, `proxy_proto_missing`, `proxy_proto_ambiguous`, `proxy_proto_not_https`, `public_origin_not_https`, `listener_mode_mismatch`, `node_api_misconfigured`).

## TrayHandoffPrepareResponse

JSON returned to the tray after a successful prepare.

- `code` *string*, **required** — Single-use loopback handoff code for `GET /api/auth/tray-handoff?code=`.
- `expires_in_secs` *integer (int64)*, **required** — Seconds until this ticket expires (matches the in-process deadline). At least 0.
- `origin` *string or null* — Origin the link goes on, an address only this daemon answers at. Absent when the daemon listens on no loopback address.

## UnlinkBody

`POST /api/me/linked-libraries/unlink` body.

- `library_id` *string*, **required** — The library to unlink.

## Unlinked

JSON body for `POST /api/me/linked-libraries/unlink`.

- `library_id` *string*, **required** — The library unlinked.
- `library_signed_out` *boolean*, **required** — True when the library confirmed the link's session is gone there. False when it gave no such confirmation (it could not be reached, or the link had already ended): a session it still holds stays in the patron's session list there until it idles out or they sign it out.

## UploadAnswer

Answer of the upload endpoint (every status carries one).

- `status` *string*, **required** — Stable outcome: `received`, `partial` (a part that is not the file's last was taken), `committed`, `taking` (an offered copy's commit is still running on the library: commit again to wait for it), `lost`, `refused`, `misdirected`, `unauthorized`, `unavailable`.
- `reason` *string or null* — Why, for `refused`, and `resume` for an `unavailable` part that does not continue the open file at [`Self::offset`].
- `offset` *integer (int64) or null* — For `partial`, and an `unavailable` part with reason `resume`: the offset of the next byte of the file the owner needs. At least 0.

## UploadCommitRequest

Body of `POST <UPLOADS_PATH><upload_id>/commit`: an empty object. A
commit never completes a job (a branch reports that with `complete`),
so a body asking to finish one is refused.

Type: object

## UploadJson

One upload.

- `id` *string*, **required** — The upload id (32 hex digits).
- `state` *string*, **required** — `open` (taking bytes), `committed` (queued), `running`, `done`, `failed` or `cancelled`.
- `source` *string*, **required** — `upload`, or `intake` for a batch a drop folder made.
- `fileCount` *integer (int64)*, **required** — Files the manifest named. At least 0.
- `declaredBytes` *integer (int64)*, **required** — Bytes the manifest declared. At least 0.
- `jobId` *string or null* — The ingest job, once committed.
- `detail` *string or null* — Why the upload failed.
- `createdAt` *string*, **required** — When it was created (RFC 3339).
- `updatedAt` *string*, **required** — Its last activity (RFC 3339).
- `finishedAt` *string or null* — When it finished (RFC 3339).
- `files` *array of [`UploadMemberJson`](#uploadmemberjson) or null* — Its files; left out of lists.

## UploadList

The caller's uploads, newest first.

- `uploads` *array of [`UploadJson`](#uploadjson)*, **required** — At most 50 uploads, without their files.

## UploadManifest

`POST /api/uploads` body: the files of one batch.

- `files` *array of [`ManifestFile`](#manifestfile)*, **required** — Every file of the batch, in the order their numbers follow.

## UploadMemberJson

One file of an upload.

- `memberNo` *integer (int32)*, **required** — Its number in the upload; manifest files are numbered from 0 in order, an archive's entries after every earlier file. At least 0.
- `parentNo` *integer (int32) or null* — The archive it was expanded from. At least 0.
- `path` *string*, **required** — Its path in the upload (for a refused archive entry, its cleaned name).
- `size` *integer (int64)*, **required** — Its size in bytes. At least 0.
- `received` *integer (int64)*, **required** — Bytes received so far; resume a `PATCH` here. At least 0.
- `outcome` *string*, **required** — What became of it: `pending`, `expanded` (an archive), `matched`, `needs_review`, `duplicate`, `refused` or `failed`.
- `reason` *string or null* — Why it was refused or failed, as a stable code.
- `editionId` *string or null* — The edition it was stored under.

## User

A patron as apps see them.

- `id` *string*, **required** — The patron's portal identity id, as a string.
- `username` *string*, **required** — The name the patron signs in with.
- `email` *string or null* — The patron's email address, if the library has one.
- `type` *string*, **required** — Always `user`: no app is given administrator powers.
- `token` *string*, **required** — The access token, for apps that read it from here (older apps send this one as their bearer). Empty where the answer is not a sign-in.
- `accessToken` *string or null* — The card's access token, on sign-in and refresh answers only.
- `refreshToken` *string or null* — The card's refresh token, on sign-in and refresh answers only.
- `isOldToken` *boolean*, **required** — Always false: tokens are never the old non-expiring kind.
- `mediaProgress` *array of [`MediaProgress`](#mediaprogress)*, **required** — Progress on every item the patron has started.
- `seriesHideFromContinueListening` *array of string*, **required** — Series hidden from continue listening: none.
- `bookmarks` *array of [`Bookmark`](#bookmark)*, **required** — Every bookmark the patron has made.
- `isActive` *boolean*, **required** — Always true: a disabled patron cannot sign in.
- `isLocked` *boolean*, **required** — Always false.
- `lastSeen` *integer (int64) or null* — When the patron was last seen, in epoch milliseconds.
- `createdAt` *integer (int64)*, **required** — When the patron joined, in epoch milliseconds.
- `permissions` *[`Permissions`](#permissions)*, **required** — What the patron may do.
- `librariesAccessible` *array of string*, **required** — Libraries the patron may open, by id.
- `itemTagsSelected` *array of string*, **required** — Tags that limit what the patron sees: none (scope is applied by the host, not by tags).
- `hasOpenIDLink` *boolean*, **required** — Whether the patron signed in through the browser at least once.

## UserAdminControlsJson

An Administrator's switches as the switch routes report them.

- `user_id` *integer (int64)*, **required** — The user (`users.id`).
- `defaults` *[`AdminControls`](#admincontrols)*, **required** — The library's default for every Administrator.
- `overrides` *[`AdminControlOverrides`](#admincontroloverrides)*, **required** — The switches set for this Administrator alone; the others follow the default.
- `effective` *[`AdminControls`](#admincontrols)*, **required** — What applies to the user now: everything for an Owner, nothing for a disabled user or a Member, and the default with the overrides applied for an Administrator.
- `applies` *boolean*, **required** — Whether the switches limit the user's role: true only for an Administrator.

## UserChangeConflict

Body of a `409 Conflict` from a user change that would leave the
library without an owner or administrator.

- `error` *string*, **required** — Why the change was refused: `last_owner` or `last_administrator`.

## UserChangeInvalid

Body of a `400 Bad Request` from a user change with an invalid email.

- `error` *string*, **required** — Machine slug for the rejected value.
- `message` *string*, **required** — A sentence to show the person who made the request.

## UserChangeResponse

Body of a user change that succeeded: the user as stored afterwards.

- `ok` *boolean*, **required** — Always true; the status code says the change was applied.
- `user` *[`UserSummary`](#usersummary)*, **required** — The user after the change.

## UserClaimTicketResponse

Body of `POST /api/users/{id}/claim-ticket`.

- `ok` *boolean*, **required** — Always true; the status code says the ticket was minted.
- `claim_ticket` *string*, **required** — Opaque single-use claim ticket for the user.
- `invite_url` *string*, **required** — Invite link that redeems the claim ticket.

## UserControlsJson

A patron's member controls as the control routes report them.

- `user_id` *integer (int64)*, **required** — The user (`users.id`).
- `defaults` *[`MemberControls`](#membercontrols)*, **required** — The library's default, which Members follow.
- `overrides` *[`ControlOverrides`](#controloverrides)*, **required** — The controls set for this patron alone; the others follow the default for a Member and are allowed for an Administrator.
- `effective` *[`MemberControls`](#membercontrols)*, **required** — What applies to the user now: nothing for a disabled user, everything for an Owner, the overrides alone for an Administrator, and the default with the overrides applied for a Member.
- `applies` *boolean*, **required** — Whether controls can limit the user's role: false for an Owner, who may always do everything.
- `follows_default` *boolean*, **required** — Whether the user follows the library's default: true for a Member, false for an Administrator, whom only controls set for them alone limit (and only an Owner or the operator sets those).

## UserCreatedResponse

Body of `POST /api/users`: the new user and, when one was asked for,
the invite that lets them claim it.

- `ok` *boolean*, **required** — Always true; the status code says the user was created.
- `user` *[`UserSummary`](#usersummary)*, **required** — The user as created.
- `claim_ticket` *string or null* — Opaque single-use claim ticket, when `mint_invite` was true.
- `invite_url` *string or null* — Invite link that redeems the claim ticket, when one was minted.
- `invite_emailed` *boolean*, **required** — True when the invite was mailed to the user's address instead of returned: account mail is ready and the user has an email address. The ticket is minted when the mail is sent, so `claim_ticket` and `invite_url` are then empty.

## UserDeletedResponse

Body of `DELETE /api/users/{id}`.

- `ok` *boolean*, **required** — Always true; the status code says the user was deleted.

## UserIdentitySummary

An external sign-in identity linked to a user.

- `provider` *string*, **required** — Identity-broker id (`oidc:google`, `oidc:github`, …).
- `external_user_id` *string*, **required** — The user's id at the provider.
- `label` *string or null* — Operator-facing label for the identity, when one was set.

## UserinfoResponse

Standard OIDC claims for `GET /oidc/userinfo`, limited to the token's scopes.

- `sub` *string*, **required** — Subject: the Bookclerk `users.id` as a string.
- `name` *string or null* — Display name (`profile` scope), when the user has one.
- `preferred_username` *string or null* — Login name (`profile` scope), when the user has one.
- `email` *string or null* — Email (`email` scope), when the user has one.
- `email_verified` *boolean or null* — Always `true` when `email` is present: Bookclerk trusts the address the Owner recorded.

## UserIntegrationHint

Storefront / integration connection summary for admin user lists.

- `source` *string*, **required** — Content-source or integration plugin id (`audible`, `libro`, …).
- `account_id` *string*, **required** — Store or operator account id this row belongs to.
- `label` *string or null* — Optional operator-facing account label.

## UserListeningHint

Recent unfinished listening hint for admin user lists.

- `title` *string or null* — Title of the work being listened to, when the library knows it.
- `provider` *string*, **required** — Integration / storefront provider id.
- `last_listened_at` *string (date-time)*, **required** — RFC 3339 time of the last playback update.

## UserListEntry

One user in the list `GET /api/users` returns: the summary plus
presence, avatar and connection details for administration.

Includes every field of [`UserSummary`](#usersummary).

- `email_problem` *string or null* — What the mail service reported about the user's address, by the newest account mail to it: `bounced` (it takes no mail) or `complaint` (the mail was marked as spam). Null when nothing was.
- `online` *boolean*, **required** — Whether the user has a portal session that has not expired.
- `last_active_at` *string or null* — RFC 3339 time of the most recent activity on an unexpired portal session, when the user is online.
- `last_seen_at` *string or null* — RFC 3339 time of the last authenticated portal activity; kept after the session ends.
- `has_avatar` *boolean*, **required** — Whether an uploaded avatar is stored for the user.
- `avatar_source` *string*, **required** — Which avatar the user shows: `auto`, `upload`, `gravatar`, or an identity's picture.
- `gravatar_hash` *string or null* — SHA-256 digest of the user's email for Gravatar, when they have one.
- `sso_pictures` *array of [`UserSsoPictureSummary`](#userssopicturesummary)*, **required** — Pictures the user's identity providers supplied.
- `listening` *[`UserListeningHint`](#userlisteninghint) or null* — The most recent unfinished listen within the last 30 minutes, if any.
- `integrations` *array of [`UserIntegrationHint`](#userintegrationhint)*, **required** — Storefront and integration accounts linked to the user.
- `controls` *[`MemberControls`](#membercontrols)*, **required** — What the user may do here (the member controls that apply to them; see `GET /api/users/{id}/controls` for the default and overrides).
- `identities` *array of [`UserIdentitySummary`](#useridentitysummary)*, **required** — External sign-in identities linked to the user.

## UserListResponse

Body of `GET /api/users`.

- `users` *array of [`UserListEntry`](#userlistentry)*, **required** — Every first-party user.

## UserPasswordResetResponse

Body of `POST /api/users/{id}/reset-password`.

- `ok` *boolean*, **required** — Always true; the status code says the password was cleared.
- `claim_ticket` *string*, **required** — Opaque single-use claim ticket that lets the user set a new password.
- `revoked_sessions` *integer (int64)*, **required** — How many of the user's portal sessions were signed out. At least 0.

## UserRole

First-party user role (`owner` | `administrator` | `member`).

Type: one of `owner`, `administrator`, `member`

## UserScopeJson

A patron's scope as the scope routes report it.

- `user_id` *integer (int64)*, **required** — The user (`users.id`).
- `scope` *[`PatronScope`](#patronscope)*, **required** — The scope that applies to them: their own, or the library's default.
- `own` *boolean*, **required** — True when an Administrator gave them this scope; false when they follow the library's default.
- `applies` *boolean*, **required** — Whether the scope applies to the user's role: false for an Owner or Administrator, who always see the whole library.
- `version` *[`ScopeVersion`](#scopeversion)*, **required** — The version of the patron's scope, which a write sends back as `expected_version`. It changes only with the patron's own record, not with the library's default.

## UserSsoPictureSummary

A profile picture an identity provider supplied for a user.

- `identity_id` *integer (int64)*, **required** — The linked identity the picture came from.
- `provider` *string*, **required** — Identity-broker id (`oidc:google`, `oidc:github`, …).
- `picture_url` *string*, **required** — HTTPS URL of the picture at the provider or its CDN.
- `picture_path` *string or null* — Same-origin 128 px copy of `picture_url` for the web app to show, when this node can sign it.
- `last_used_at` *string or null* — RFC 3339 time the identity last signed in, when it has.

## UserStatus

First-party user status.

Type: one of `active`, `disabled`

## UserSummary

A first-party user as the Users routes return one: profile, role and
status, never the password hash.

- `id` *integer (int64)*, **required** — Surrogate primary key assigned by the database.
- `role` *[`UserRole`](#userrole)*, **required** — First-party role.
- `status` *[`UserStatus`](#userstatus)*, **required** — Whether the account may sign in.
- `display_name` *string or null* — Human-readable name shown in the UI, when set.
- `login_name` *string or null* — Local username for password login, when set.
- `email` *string or null* — Contact email, when set.
- `has_password` *boolean*, **required** — Whether a local password is stored for the user.
- `email_verified` *boolean*, **required** — Whether the email address was proven by a link mailed to it.

## VerifyEmailBody

The body of `POST /api/auth/verify-email`.

- `token` *string*, **required** — The token from the link: 64 lowercase hex characters.

## WakeRequest

The body of the daemon's local wake route (`POST /api/local/wake`):
the topics a local process committed, whose workers should look for
work now.

- `topics` *array of [`CommitTopic`](#committopic)*, **required** — The topics to wake. Repeats fold into one; an empty list wakes nothing.

## WidevineDeviceRequestBody

Body of the Widevine device route.

- `enabled` *boolean*, **required** — Whether the service may be asked for a device file.

## WidevineDeviceView

Whether an outside service may be asked for a Widevine device file with
one store account's sign-in
(`docs/server/stores.md#the-widevine-cdm`).

- `question` *string*, **required** — Id of this question, to send back with the answer; new whenever the service changes.
- `answer` *string*, **required** — `asked` while the owner has not answered, then `allowed` or `refused`. Nothing is sent to the service unless it is `allowed`.
- `service_host` *string or null* — Host name of the service when the library's administrator chose another one; absent for the store plugin's own (AudibleCdm).

## WindowBooks

JSON body for `GET /api/config/join/window`.

- `revision` *string or null* — Opaque revision shared by pages and attachments for the same authorized inventory. Omitted for the full legacy view or when the read could not establish a stable revision.
- `libraries` *array of [`LibraryLinkView`](#librarylinkview)*, **required** — The libraries this install is an active branch of.
- `cards` *array of [`ClerkLinkView`](#clerklinkview)*, **required** — The libraries this install holds an active library card for.
- `next_cursor` *string or null* — Exclusive key for the next page; omitted at the end.
- `books` *array of [`WindowEntryView`](#windowentryview)*, **required** — Linked works selected by the request: the ordered page, attachments for the requested ids, or every linked work in title order for the full legacy view.

## WindowEditionView

One edition in [`WindowBooks`], and the library that holds it.

- `library_id` *string*, **required** — The library (parent library id) that holds it.
- `owner_origin` *string*, **required** — The library's origin.
- `store` *string*, **required** — The store's plain id.
- `marketplace` *string*, **required** — Lower-cased store marketplace; empty when the store has none.
- `product_id` *string*, **required** — The store's product id.
- `formats` *array of string*, **required** — Formats that library has (`audio`, `pdf`); empty when unknown.
- `title` *string*, **required** — The edition's title.
- `subtitle` *string or null* — Subtitle, when known.
- `authors` *string or null* — Authors as one display string, when known.
- `narrators` *string or null* — Narrators as one display string, when known.
- `series` *string or null* — Series name, when known.
- `series_index` *string or null* — Position in the series, when known.
- `length_minutes` *integer (int64) or null* — Length in minutes, when known.
- `yours` *boolean*, **required** — True when this install's person holds it there through a store account of their own; false for a book only other people there hold.
- `request` *[`WindowRequestView`](#windowrequestview) or null* — How to ask the library for a copy of this edition (`POST /api/config/clerk/request`): set when this install holds a card for the library and the library holds no copy, while one of its branches lists it (`from` is `branch`) or one of its own store accounts holds it (`from` is `library`). Absent otherwise.

## WindowEntryView

One work in [`WindowBooks`]: every edition its libraries hold for the person.

- `key` *string*, **required** — A key that stays the same while the entry's editions do.
- `work_id` *string or null* — The work of this install's own library the entry was placed on, by identifier; absent when none was.
- `editions` *array of [`WindowEditionView`](#windoweditionview)*, **required** — The editions, in library then store order; the first names the entry.

## WindowRequestView

How a clerk asks a library for a copy of one edition in [`WindowBooks`].

- `work_id` *string*, **required** — The library's own work id to ask for.
- `from` *[`ClerkRequestFrom`](#clerkrequestfrom)*, **required** — Where the copy would come from.

## WishArrivalJson

How far a wished recording has come since the library got hold of it.

- `acquire_status` *[`AcquireStatus`](#acquirestatus)*, **required** — How far its download is: the furthest state of its held editions.
- `play_edition_id` *string or null* — The edition to play, once its audio is stored.
- `is_started` *boolean*, **required** — Whether the caller has begun or finished it.

## WishJson

One of the caller's open wishes.

Includes every field of [`TitleRequestRecord`](#titlerequestrecord).

- `arrival` *[`WishArrivalJson`](#wisharrivaljson) or null* — How far the wished recording has come, once the library holds one of the kind the wish is for. Absent before that, and for a work outside the caller's patron scope.

## WishlistPurchaseHint

Snapshotted purchase link/price for a wishlist title.

- `source` *string*, **required** — Content-source plugin id (`audible`, `libro`, …).
- `product_id` *string*, **required** — Storefront product id (ASIN, ISBN, UUID, …).
- `title` *string or null* — Display title of the work or edition.
- `url` *string or null* — Storefront product or purchase URL when known.
- `price_cents` *integer (int64) or null* — Observed price in minor currency units, when known.
- `currency` *string or null* — ISO 4217 currency code for price fields.
- `price_label` *string or null* — Storefront-formatted price string for display.
- `list_price_cents` *integer (int64) or null* — List/MSRP price in minor units, when known.
- `list_price_label` *string or null* — Storefront-formatted list price for display.
- `member_price_cents` *integer (int64) or null* — Member/subscriber price in minor units, when known.
- `member_price_label` *string or null* — Storefront-formatted member price for display.

## WishlistStoreEdition

Storefront edition key for wishlist / queue payloads.

- `source` *string*, **required** — Content-source plugin id (`audible`, `libro`, …).
- `product_id` *string*, **required** — Storefront product id (ASIN, ISBN, UUID, …).

## WorkCopiesJson

The copies the destinations hold of a work.

- `work_id` *string*, **required** — The work.
- `copies` *array of [`StoredCopyJson`](#storedcopyjson)*, **required** — Every stored copy, by edition, destination and format.

## WorkDetailJson

`GET /api/library/works/{id}` answer.

- `id` *string*, **required** — Work id.
- `kind` *[`WorkKindJson`](#workkindjson)*, **required** — Book or podcast.
- `title` *string*, **required** — Display title.
- `description` *string or null* — Blurb or synopsis (may contain HTML).
- `authors` *array of string*, **required** — Authors (hosts for a podcast), in billing order.
- `series` *string or null* — First series the work belongs to.
- `series_position` *string or null* — Position in `series`.
- `editions` *array of [`EditionJson`](#editionjson)*, **required** — Editions; a show's episodes' editions included.
- `state` *[`WorkStateJson`](#workstatejson) or null* — The caller's own state; absent for the operator or when the caller recorded nothing.
- `can_edit_state` *boolean*, **required** — Whether the caller can keep their own state for the work (`PUT /api/library/works/{id}/state`): false when the session has no library user, such as the operator token.
- `genres` *array of [`WorkGenreJson`](#workgenrejson)*, **required** — The genre vocabulary concepts the work's labels resolve to, most specific only.
- `store_genres` *array of [`StoreGenresJson`](#storegenresjson)*, **required** — The genre labels each source gave, as stored ("What the stores say"): the work's own metadata first, then each store listing.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the work goes with the caller's taste, 0 to 100, as their shelves rank it; absent when that is not known.

## WorkEntitiesJson

`GET /api/works/{work_id}/entities`.

- `series` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — The work's series.
- `authors` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — Its authors (on the work, a recording or an edition).
- `narrators` *array of [`EntityLinkJson`](#entitylinkjson)*, **required** — Its narrators.

## WorkFormatJson

What a work is read or listened to as: a tab of the Library, and a
choice on a book's page.

Type: one of `audiobook`, `podcast`, `ebook`, `comic`, `print`

## WorkGenreJson

One genre vocabulary concept of a title.

- `id` *string*, **required** — The concept's id, which `value` of `GET /api/library/works` takes for the `genre` facet.
- `label` *string*, **required** — The concept's name.
- `facet` *[`GenreFacetJson`](#genrefacetjson)*, **required** — The vocabulary facet the concept belongs to.

## WorkKindJson

Book or podcast (`works.kind`).

Type: one of `book`, `podcast`

## WorkListeningJson

How far the caller is in a listed work.

- `is_finished` *boolean*, **required** — Whether they finished the work: marked so here, or finished in a connected player and not marked unfinished since.
- `is_started` *boolean*, **required** — Whether they have played any of it, here or in a connected player. True without a `position_ms` when that player only told the share of the work they are through.
- `position_ms` *integer (int64) or null* — Milliseconds from the start of the edition they last played to where they are; absent once they reached its end. At least 0.
- `duration_ms` *integer (int64) or null* — That edition's runtime in milliseconds, once a player reported it. At least 0.

## WorkRecordingsJson

What one work of a person page is recorded as, so its one card can name
every form of it.

- `work_id` *string*, **required** — The work, one of `held` or `others`.
- `recordings` *array of [`RecordingCountJson`](#recordingcountjson)*, **required** — Its kinds of recording, the ones the library holds first.

## WorkReviewJson

One patron's review of a work.

- `title` *string or null* — Its headline, at most 256 bytes.
- `text` *string*, **required** — Its text, plain, 1 to 8192 bytes.
- `post_to_store` *boolean* — Whether a store account linked to the caller that holds the work also gets the review (the "Also post on the store" tick); off unless sent.

## WorksPage

A page of `GET /api/library/works`.

- `revision` *string or null* — Revision of the authorized query at the start of this read, when requested.
- `changed_ids` *array of string or null* — Visible work ids changed since the client's revision. An empty list means the client can keep its rows; absence requires using this fresh page.
- `works` *array of [`WorkSummaryJson`](#worksummaryjson)*, **required** — The works, in the requested order.
- `next_cursor` *string or null* — Pass as `cursor` for the next page; absent on the last page.
- `total` *integer (int64) or null* — How many works pass the filters in all. Sent with the first page of a browse and with a list of changes; a search (`q`) and a continuation have none. At least 0.

## WorkSplitBody

`POST /api/library/works/{id}/split` body: the expressions to move.

- `expression_ids` *array of string*, **required** — The expressions to move to the new work (1 to 256 distinct ids, each at most 64 bytes), from the work detail's editions (`expression_id`).

## WorkStateEdit

`PUT /api/library/works/{id}/state` body: the fields of the caller's
own state to change. A field left out keeps its stored value; `null`
clears a rating or the tags.

- `is_finished` *boolean or null* — Whether the caller finished the work.
- `rating_overall` *number (double) or null* — Overall rating, 0.5 to 5 in half stars; `null` clears it.
- `rating_performance` *number (double) or null* — Narration rating, 0.5 to 5 in half stars; `null` clears it.
- `rating_story` *number (double) or null* — Story rating, 0.5 to 5 in half stars; `null` clears it.
- `tags` *string or null* — Tags separated by whitespace (at most 32, each at most 64 bytes, 1024 bytes in all); `null` or an empty string clears them.
- `reading_status` *[`ReadingStatusJson`](#readingstatusjson) or null* — The shelf to put the work on; `null` takes it off every shelf. Marking the work finished without a status puts it on `read`; `read` without `is_finished` marks it finished, and any other shelf, or `null`, without it marks it unfinished.
- `started_on` *string or null* — The day the caller started, `YYYY-MM-DD`; `null` clears it.
- `finished_on` *string or null* — The day the caller finished, `YYYY-MM-DD`; `null` clears it.
- `review` *[`WorkReviewJson`](#workreviewjson) or null* — The caller's review; `null` removes it.

## WorkStateJson

The caller's own state for a work.

- `is_finished` *boolean*, **required** — Whether the caller finished the work.
- `rating_overall` *number (double) or null* — Overall rating, 0 to 5.
- `rating_performance` *number (double) or null* — Narration rating, 0 to 5.
- `rating_story` *number (double) or null* — Story rating, 0 to 5.
- `tags` *string or null* — The caller's tags, as one serialized string.
- `reading_status` *[`ReadingStatusJson`](#readingstatusjson) or null* — The shelf the caller has the work on, when any.
- `started_on` *string or null* — The day the caller started the work, `YYYY-MM-DD`.
- `finished_on` *string or null* — The day the caller finished the work, `YYYY-MM-DD`.
- `review` *[`WorkReviewJson`](#workreviewjson) or null* — The caller's review, when they wrote one.

## WorkSummaryJson

One work in a page of `GET /api/library/works`.

- `id` *string*, **required** — Work id.
- `kind` *[`WorkKindJson`](#workkindjson)*, **required** — Book or podcast.
- `title` *string*, **required** — Display title.
- `authors` *string or null* — Authors (hosts for a podcast), joined for display.
- `series` *string or null* — First series the work belongs to.
- `series_position` *string or null* — Position in `series`, as the store gave it.
- `cover_edition_id` *string or null* — The edition whose cover the list shows.
- `cover_path` *string or null* — Same-origin path of that cover, when it has one.
- `formats` *array of [`WorkFormatJson`](#workformatjson)*, **required** — The formats the work exists in, as far as the library knows, in the order of the Library's tabs.
- `held_formats` *array of [`WorkFormatJson`](#workformatjson)*, **required** — Those of `formats` the library has: someone holds an edition in it, or one was acquired.
- `acquire_status` *[`AcquireStatus`](#acquirestatus)*, **required** — The furthest acquire state any edition reached. A list asked for one `format` answers this, `acquirable_editions` and `length_minutes` for the editions in it alone.
- `edition_count` *integer (int64)*, **required** — How many editions the work has. At least 0.
- `holding_count` *integer (int64)*, **required** — How many holdings the work's listings have. At least 0.
- `added_at` *string*, **required** — RFC 3339 time of the newest holding.
- `length_minutes` *integer (int64) or null* — Runtime in minutes of the longest held edition, when known. At least 0.
- `purchased_at` *string or null* — RFC 3339 time of the newest purchase a store reported.
- `acquirable_editions` *integer (int64)*, **required** — How many held editions an acquire would still queue: neither acquired, queued nor downloading. The library offers Acquire while it is above 0, even when `acquire_status` is `acquired` (an acquired audio edition beside a held ebook, or a second narration). At least 0.
- `narrators` *array of string*, **required** — Narrators of the recordings the library holds, by name.
- `stores` *array of string*, **required** — The stores the work is held through: the id of the deployed storefront (what store names and icons are looked up by), or the plugin key of one that is not deployed on this node.
- `listening` *[`WorkListeningJson`](#worklisteningjson) or null* — How far the caller is in the work; absent when they have not started it, and for a caller with no listening of their own.
- `taste_match` *[`MatchPercent`](#matchpercent) or null* — How well the work goes with the caller's taste, 0 to 100, as their shelves rank it; absent when that is not known.

## WorkTag

One library tag on a work.

- `value` *string*, **required** — The tag as written.
- `source` *[`WorkTagSource`](#worktagsource)*, **required** — Where it came from.

## WorkTagsBody

`PUT /api/library/works/{id}/tags` body: the tags an Administrator sets.

- `tags` *array of string*, **required** — The tags, replacing the ones set in Bookclerk (sidecar tags stay). Blanks and repeats, ignoring case, are dropped; at most 32 tags of at most 256 bytes each. At most 32 items.

## WorkTagsJson

A work's library tags.

- `work_id` *string*, **required** — The work.
- `tags` *array of [`WorkTag`](#worktag)*, **required** — Every tag, by key, with where it came from.

## WorkTagSource

Where a library tag came from (`work_tags.source`).

Type: one of `admin`, `sidecar`

## YearJson

The caller's calendar year so far.

- `year` *integer (int32)*, **required** — The year.
- `listened_ms` *integer (int64)*, **required** — Time heard in it, in milliseconds. At least 0.
- `finished` *integer*, **required** — How many books they finished in it. At least 0.
- `work_ids` *array of string*, **required** — Up to 100 of those the caller may see, the last finished first.
- `run` *[`RunJson`](#runjson) or null* — The most days in a row in it.
