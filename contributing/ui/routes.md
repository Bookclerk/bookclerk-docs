# routes

## Interfaces

### EntityRoute

A series or person page.

#### Properties

##### id

```ts
id: string;
```

The library's id for the series or person.

##### kind

```ts
kind: EntityKind;
```

Which kind of page.

## Type Aliases

### DiscoverSearchHandoff

```ts
type DiscoverSearchHandoff = object;
```

Optional post-search filter/sort applied after a Discover catalog query.

#### Properties

##### authors?

```ts
authors?: string[];
```

Seed include filters (server-applied).

##### excludeSources?

```ts
excludeSources?: string[];
```

##### field?

```ts
field?: "author" | "narrator" | "series" | "genre";
```

Storefront-scoped search (`author` / `narrator` / `series` / `genre`).

##### ~~filterKind?~~

```ts
filterKind?: "all" | "authors" | "series" | "narrators" | "genres" | "sources";
```

###### Deprecated

legacy single-dimension filter

##### ~~filterValue?~~

```ts
filterValue?: string;
```

###### Deprecated

##### genres?

```ts
genres?: string[];
```

##### hideVirtualVoice?

```ts
hideVirtualVoice?: boolean;
```

When false, do not exclude Virtual Voice (default hide is on).

##### language?

```ts
language?: string;
```

Hard language include (`en`, `zh`, …) or `__all__` for no hard filter.
Omit to use the browser language default.

##### minRating?

```ts
minRating?: number;
```

##### narrators?

```ts
narrators?: string[];
```

##### q

```ts
q: string;
```

##### runtimeBucket?

```ts
runtimeBucket?: "any" | "under6" | "6to12" | "12to20" | "over20";
```

##### series?

```ts
series?: string[];
```

##### sort?

```ts
sort?: 
  | "relevance"
  | "popularity"
  | "rating"
  | "title"
  | "author"
  | "price"
  | "length";
```

##### sortDir?

```ts
sortDir?: "asc" | "desc";
```

##### ~~sortKey?~~

```ts
sortKey?: 
  | "title"
  | "author"
  | "series"
  | "relevance"
  | "popularity"
  | "rating"
  | "price"
  | "length";
```

###### Deprecated

##### sources?

```ts
sources?: string[];
```

***

### JoinPage

```ts
type JoinPage = 
  | "approve"
  | "clerk-approve"
  | "callback"
  | "clerk-callback"
  | "link-callback"
  | "player-approve"
  | "connect-account";
```

A page that sign-in flows from other installs own: a branch's consent
(`approve`), a clerk's consent (`clerk-approve`), the joining install's
callback (`callback`), this install's library card callback
(`clerk-callback`), a patron's linked-library callback
(`link-callback`), a player app's consent (`player-approve`), or the
confirmation of an outside account (`connect-account`).

## Variables

### CANCEL\_RECOVERY\_PATH

```ts
const CANCEL_RECOVERY_PATH: "/cancel-recovery" = "/cancel-recovery";
```

The page the link in a recovery notice opens, which cancels the recovery.

***

### CLERK\_APPROVE\_PATH

```ts
const CLERK_APPROVE_PATH: "/clerk/approve" = "/clerk/approve";
```

The library's consent page for a clerk's sign-in (a library card).

***

### CLERK\_CALLBACK\_PATH

```ts
const CLERK_CALLBACK_PATH: "/clerk/callback" = "/clerk/callback";
```

Where a library sends the browser back after a library card sign-in.

***

### CONNECT\_ACCOUNT\_PATH

```ts
const CONNECT_ACCOUNT_PATH: "/connected-services/approve" = "/connected-services/approve";
```

Where a plugin's link address asks a patron to confirm an outside account.

***

### JOIN\_APPROVE\_PATH

```ts
const JOIN_APPROVE_PATH: "/join/approve" = "/join/approve";
```

The library's consent page for a branch's sign-in.

***

### JOIN\_CALLBACK\_PATH

```ts
const JOIN_CALLBACK_PATH: "/join/callback" = "/join/callback";
```

Where a library sends the joining install's browser back.

***

### LINK\_CALLBACK\_PATH

```ts
const LINK_CALLBACK_PATH: "/linked-libraries/callback" = "/linked-libraries/callback";
```

Where a library sends a patron's browser back after they link their account on it.

***

### OBSERVABILITY\_PARAMS

```ts
const OBSERVABILITY_PARAMS: readonly ["view", "range", "trace", "sql", "signal", "dataset", "measure", "of", "split", "where", "op", "value"];
```

Every address parameter of the Observability page, which no other page keeps
(`observabilityAddress.ts` reads and writes them).

***

### PLAYER\_APPROVE\_PATH

```ts
const PLAYER_APPROVE_PATH: "/apps/approve" = "/apps/approve";
```

The library's consent page for a player app's browser sign-in.

***

### RESET\_PASSWORD\_PATH

```ts
const RESET_PASSWORD_PATH: "/reset-password" = "/reset-password";
```

The page a mailed password-reset link opens.

***

### VERIFY\_EMAIL\_PATH

```ts
const VERIFY_EMAIL_PATH: "/verify-email" = "/verify-email";
```

The page a mailed link that verifies an email address opens.

## Functions

### bookHomeView()

```ts
function bookHomeView(search?): AppView;
```

The view a book's page shows as current in the navigation: the one it
was opened from (`?from=wishlist`), else Discover.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `search?` | `string` | `window.location.search` | Document query string. |

#### Returns

[`AppView`](api.md#appview)

The view.

***

### dropTicketUnlessInvitePath()

```ts
function dropTicketUnlessInvitePath(): void;
```

Invite magic links are `/invite?ticket=` only. Drop `ticket` on any other
path so `/discover?ticket=` cannot open the accept-invite form.

#### Returns

`void`

***

### entityFromPath()

```ts
function entityFromPath(pathname): EntityRoute | null;
```

Which series or person page a document path is. A person has one page;
`/authors/{id}` and `/narrators/{id}`, their addresses before that, still
lead to it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pathname` | `string` | Document pathname, such as `/series/ser_1`. |

#### Returns

[`EntityRoute`](#entityroute) \| `null`

The page, or `null` for any other path (an id that is empty,
  too long, or holds anything but letters, digits, `_` and `-`).

***

### entityHomeView()

```ts
function entityHomeView(search?): AppView;
```

The view an entity page shows as current in the navigation: the Library
when it was opened from there (`?from=library`), else Discover.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `search?` | `string` | `window.location.search` | Document query string. |

#### Returns

[`AppView`](api.md#appview)

`library` or `discover`.

***

### entityRoute()

```ts
function entityRoute(list, id): EntityRoute;
```

The page a name of a book or of a Library list opens.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `list` | [`EntityListKind`](api.md#entitylistkind) | What the name is there. |
| `id` | `string` | The series' or person's id. |

#### Returns

[`EntityRoute`](#entityroute)

The page.

***

### invitationAddress()

```ts
function invitationAddress(pasted): string | null;
```

This library's page for the invitation in `pasted`, a link someone was sent.

Only the ticket is taken from the link, never its host: the same library can
be reached under another address, and a pasted link must not lead the browser
to another site.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pasted` | `string` | What was pasted, spaces around it allowed. |

#### Returns

`string` \| `null`

A path on this origin, or null when `pasted` is not an invitation link.

***

### isAppPath()

```ts
function isAppPath(pathname): boolean;
```

Returns whether `pathname` is a known GUI route (not an API/static/unknown URL).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pathname` | `string` | Document pathname (may include a trailing slash). |

#### Returns

`boolean`

True when the path is owned by the React SPA.

***

### isCancelRecoveryPath()

```ts
function isCancelRecoveryPath(pathname?): boolean;
```

True when this document is the page a recovery notice's cancel link opens.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `pathname?` | `string` | `window.location.pathname` | Document pathname. |

#### Returns

`boolean`

True for `/cancel-recovery` (trailing slash ignored).

***

### isConsentPage()

```ts
function isConsentPage(page): boolean;
```

True for a consent page, which keeps its address across a sign-in.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `page` | [`JoinPage`](#joinpage) \| `null` | The page, from [joinPage](#joinpage-1). |

#### Returns

`boolean`

Whether it is a branch's, a clerk's or a player app's consent
  page, or the one that confirms an outside account.

***

### isInvitePath()

```ts
function isInvitePath(pathname?): boolean;
```

True when this document is the magic-link invite route.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `pathname?` | `string` | `window.location.pathname` | Document pathname. |

#### Returns

`boolean`

True for `/invite` (trailing slash ignored).

***

### isResetPasswordPath()

```ts
function isResetPasswordPath(pathname?): boolean;
```

True when this document is the page a mailed password-reset link opens.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `pathname?` | `string` | `window.location.pathname` | Document pathname. |

#### Returns

`boolean`

True for `/reset-password` (trailing slash ignored).

***

### isVerifyEmailPath()

```ts
function isVerifyEmailPath(pathname?): boolean;
```

True when this document is the page a mailed verification link opens.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `pathname?` | `string` | `window.location.pathname` | Document pathname. |

#### Returns

`boolean`

True for `/verify-email` (trailing slash ignored).

***

### joinPage()

```ts
function joinPage(pathname?): JoinPage | null;
```

Which Join a library page this document is, if any.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `pathname?` | `string` | `window.location.pathname` | Document pathname. |

#### Returns

[`JoinPage`](#joinpage) \| `null`

`approve`, `clerk-approve`, `callback`, `clerk-callback`,
  `link-callback`, `player-approve`, `connect-account`, or `null`.

***

### keepsAddressAcrossSignIn()

```ts
function keepsAddressAcrossSignIn(page): boolean;
```

True for a page whose address an SSO sign-in (which leaves the SPA and
comes back to `/`) must bring back: a consent page, or a patron link's
callback, whose code is still waiting to be redeemed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `page` | [`JoinPage`](#joinpage) \| `null` | The page, from [joinPage](#joinpage-1). |

#### Returns

`boolean`

Whether its address is kept across a sign-in.

***

### normalizeAppView()

```ts
function normalizeAppView(v): AppView;
```

Coerces an unknown string into a valid [AppView](api.md#appview).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `v` | `string` \| `undefined` | Candidate view id from the session or URL. |

#### Returns

[`AppView`](api.md#appview)

Valid view, defaulting to `discover`.

***

### normalizePathname()

```ts
function normalizePathname(pathname): string;
```

Strips a trailing slash (except for `/`).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pathname` | `string` | Raw document pathname. |

#### Returns

`string`

Normalized pathname.

***

### pathForEntity()

```ts
function pathForEntity(route): string;
```

The document path of a series or person page.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `route` | [`EntityRoute`](#entityroute) | The page. |

#### Returns

`string`

A path such as `/people/ctb_1`.

***

### pathForView()

```ts
function pathForView(view): string;
```

Returns the canonical document path for an app view.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `view` | [`AppView`](api.md#appview) | SPA view id. |

#### Returns

`string`

Path such as `/library`.

***

### queueDiscoverSearch()

```ts
function queueDiscoverSearch(handoff): void;
```

Queues a Discover catalog search for the next Discover page mount (cross-view).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `handoff` | `string` \| [`DiscoverSearchHandoff`](#discoversearchhandoff) | Query string or full handoff object (ignored when `q` is under 2 chars). |

#### Returns

`void`

***

### resolveView()

```ts
function resolveView(pathname, defaultView): AppView;
```

Resolves the view to show for the current URL plus signed-in default.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pathname` | `string` | Document pathname. |
| `defaultView` | `string` \| `undefined` | Session default view when the path is `/`. |

#### Returns

[`AppView`](api.md#appview)

Effective [AppView](api.md#appview).

***

### syncUrlToView()

```ts
function syncUrlToView(
   view, 
   mode?, 
   settings?
): void;
```

Updates the URL bar without a full reload.

Drops `ticket` and `sso_error` so a claimed invite URL is not kept on
`/discover?ticket=…` (a refresh of that path would skip the 410 invite page),
`from`, which only a book's or a person's page has,
and `trace` on any page but Observability, so an opened trace stays with its
own history entry instead of reopening from the next Observability link.
The Library's and a store search's own parameters stay only while their
page does: both have a `q`, which must not follow from one to the other.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `view` | [`AppView`](api.md#appview) | `undefined` | View to reflect in the path. |
| `mode?` | `"push"` \| `"replace"` | `"push"` | History `push` (default) or `replace`. |
| `settings?` | `SettingsRoute` | `undefined` | The Settings page, when `view` is Settings; the page the address already names when omitted. |

#### Returns

`void`

***

### takeQueuedDiscoverSearch()

```ts
function takeQueuedDiscoverSearch(): DiscoverSearchHandoff | null;
```

Consumes a queued Discover search (once).

#### Returns

[`DiscoverSearchHandoff`](#discoversearchhandoff) \| `null`

Handoff payload, or `null` when none / invalid.

***

### viewFromPath()

```ts
function viewFromPath(pathname): AppView | null;
```

Maps a document path to an app view, or `null` for `/` (use default_view).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pathname` | `string` | Document pathname. |

#### Returns

[`AppView`](api.md#appview) \| `null`

Matching [AppView](api.md#appview), or `null` when the path is `/` or unknown.
