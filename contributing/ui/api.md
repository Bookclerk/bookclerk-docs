# api

## Classes

### ApiError

HTTP failure from Bookclerk JSON APIs, including optional machine `code`.

#### Extends

- `Error`

#### Constructors

##### Constructor

```ts
new ApiError(
   status, 
   message, 
   extras?
): ApiError;
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `status` | `number` |
| `message` | `string` |
| `extras?` | \{ `code?`: `string`; `pluginId?`: `string`; `summary?`: `string`[]; \} |
| `extras.code?` | `string` |
| `extras.pluginId?` | `string` |
| `extras.summary?` | `string`[] |

###### Returns

[`ApiError`](#apierror)

###### Overrides

`Error.constructor`

#### Properties

##### code?

```ts
code?: string;
```

Machine slug from JSON error bodies when present.

##### pluginId?

```ts
pluginId?: string;
```

##### status

```ts
status: number;
```

##### summary?

```ts
summary?: string[];
```

## Interfaces

### AccountHolder

A listing held by a store account.

#### Properties

##### account\_id

```ts
account_id: string;
```

The account's id on that storefront.

##### kind

```ts
kind: "account";
```

Discriminant.

##### plugin\_key

```ts
plugin_key: string;
```

The account's storefront plugin (`audible`, `libro`, ...).

***

### AccountMailStatus

Account mail's settings and whether it can be sent.

#### Properties

##### not\_ready

```ts
not_ready: AccountMailNotReady | null;
```

Why not, when not ready.

##### plugin\_instance\_id

```ts
plugin_instance_id: string | null;
```

The notifier instance that sends account mail, or `null`.

##### ready

```ts
ready: boolean;
```

Whether invites and verification messages are sent.

##### tested\_at

```ts
tested_at: string | null;
```

When the mail service last took a test message (RFC 3339), or `null`.

***

### ActionResponse

Ack payload for scan / acquire job triggers.

#### Properties

##### error?

```ts
error?: string | null;
```

##### job\_id

```ts
job_id: string;
```

##### message

```ts
message: string;
```

##### ok

```ts
ok: boolean;
```

***

### AuthMeImpersonating

Active impersonation target when an administrator is viewing as another user.

#### Properties

##### display\_name

```ts
display_name: string | null;
```

##### expires\_in\_secs

```ts
expires_in_secs: number;
```

Seconds until the operator session, and the impersonation with it, ends.

##### user\_id

```ts
user_id: number;
```

***

### AuthMeUser

Signed-in administrator or member profile from `/api/auth/me`.

#### Properties

##### avatar\_source?

```ts
avatar_source?: string | null;
```

`auto`, `monogram`, `gravatar`, `upload`, or `sso:{id}`.

##### display\_name

```ts
display_name: string | null;
```

##### email?

```ts
email?: string | null;
```

##### email\_problem?

```ts
email_problem?: string | null;
```

`bounced` or `complaint` when mail to the address fails.

##### email\_verified?

```ts
email_verified?: boolean;
```

True when the email address was proven by a link mailed to it.

##### gravatar\_hash?

```ts
gravatar_hash?: string | null;
```

SHA-256 hex of the contact email for Gravatar.

##### has\_avatar?

```ts
has_avatar?: boolean;
```

True when a profile picture file is stored for this user.

##### has\_password?

```ts
has_password?: boolean;
```

##### id

```ts
id: number;
```

##### login\_name?

```ts
login_name?: string | null;
```

##### role

```ts
role: string;
```

##### sso\_pictures?

```ts
sso_pictures?: object[];
```

IdP-supplied pictures the user can pick.

###### identity\_id

```ts
identity_id: number;
```

###### last\_used\_at?

```ts
last_used_at?: string | null;
```

###### picture\_path?

```ts
picture_path?: string | null;
```

Same-origin 128 px copy of `picture_url`, when the server signed one.

###### picture\_url

```ts
picture_url: string;
```

###### provider

```ts
provider: string;
```

##### status?

```ts
status?: string;
```

***

### AuthSecondFactor

Host MFA policy plus this user's TOTP / passkey enrollment.

#### Properties

##### enrolled

```ts
enrolled: boolean;
```

##### passkey\_count

```ts
passkey_count: number;
```

##### required

```ts
required: boolean;
```

##### totp

```ts
totp: boolean;
```

***

### AuthSession

Normalized client session used to gate SPA views and actions.

#### Properties

##### acquires\_books?

```ts
acquires_books?: boolean;
```

Whether the library has a storage destination to acquire books to;
absent from a server that does not say. See `lib/serverCan.ts`.

##### administers\_nodes?

```ts
administers_nodes?: boolean;
```

Whether the session reaches node administration and the Status page:
the operator, an Owner or Administrator, or a Member who owns a node.

##### authenticated

```ts
authenticated: boolean;
```

##### can\_acquire

```ts
can_acquire: boolean;
```

##### default\_view

```ts
default_view: AppView;
```

##### elevated?

```ts
elevated?: boolean;
```

##### impersonating?

```ts
impersonating?: AuthMeImpersonating;
```

##### plays\_books?

```ts
plays_books?: boolean;
```

Whether this server has one, so books can play from it.

##### portal?

```ts
portal?: PortalInfo;
```

##### role?

```ts
role?: AuthRole;
```

##### second\_factor?

```ts
second_factor?: AuthSecondFactor;
```

##### see\_prices

```ts
see_prices: boolean;
```

Whether the caller may see prices and store links. When false the
library already drops them from its answers, and the app shows no
store links of its own either.

##### user?

```ts
user?: AuthMeUser;
```

***

### BootstrapAdministratorResponse

Bootstrap response for the first owner.

#### Properties

##### claim\_ticket

```ts
claim_ticket: string;
```

##### has\_password

```ts
has_password: boolean;
```

##### invite\_url?

```ts
invite_url?: string | null;
```

##### login\_name

```ts
login_name: string | null;
```

##### ok

```ts
ok: boolean;
```

##### user\_id

```ts
user_id: number;
```

***

### BranchAvailability

One branch of this library that can supply a title (it answered a
catalog lookup for the title's work).

#### Properties

##### node\_id

```ts
node_id: string;
```

The branch node id.

##### owner\_name?

```ts
owner_name?: string | null;
```

The branch owner's display name, when the owner has one.

##### product\_id

```ts
product_id: string;
```

The store's product id of the branch's copy.

##### store

```ts
store: string;
```

The store the branch has the book from (`audible`).

##### work\_id

```ts
work_id: string;
```

This library's work the branch supplies; what [requestFromBranch](#requestfrombranch) asks for.

***

### BranchRequestQueued

`POST /api/branch-requests` answer.

#### Properties

##### already\_queued

```ts
already_queued: boolean;
```

`true` when a request for this work to this branch was already waiting.

##### job\_id

```ts
job_id: string;
```

The request's job, as `/api/jobs` lists it.

##### node\_id

```ts
node_id: string;
```

The branch the request went to.

***

### BucketDestinationOption

A storage destination a bucket binding can be mapped to.

#### Properties

##### id

```ts
id: string;
```

Plugin instance id.

##### label

```ts
label: string;
```

Display name, or the plugin when the instance has none.

***

### BucketTarget

Where one bucket binding points: a storage destination and a prefix in it.

#### Properties

##### destination

```ts
destination: string;
```

Plugin instance id of the storage destination.

##### prefix

```ts
prefix: string;
```

Prefix inside the destination; never empty, stored with a trailing `/`.

***

### CatalogListingView

The signed-in user's catalog listing choice.

#### Properties

##### always\_listed

```ts
always_listed: boolean;
```

`true` for an Owner, whose books are always listed; `listed` then has no effect.

##### libraries

```ts
libraries: number;
```

Libraries this server is currently a branch of; the choice matters only above zero.

##### listed

```ts
listed: boolean;
```

`true` (the default) unless the user keeps their books out of catalog answers.

***

### CatalogSearchHit

One hit from `/api/discover/search`.

#### Properties

##### asin

```ts
asin: string | null;
```

##### authors

```ts
authors: string | null;
```

##### available\_through?

```ts
available_through?: BranchAvailability[];
```

Branches of this library that currently list this title.

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

##### cover\_url?

```ts
cover_url?: string | null;
```

##### description?

```ts
description?: string | null;
```

##### genres?

```ts
genres?: string | null;
```

##### in\_library?

```ts
in_library?: LibraryCopy | null;
```

Whether the library already holds this edition or another edition of the book.

##### is\_abridged?

```ts
is_abridged?: boolean | null;
```

##### isbn

```ts
isbn: string | null;
```

##### language?

```ts
language?: string | null;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### library\_languages?

```ts
library_languages?: string[];
```

The languages the library holds that work in (codes), counting every
language its stored audio reads in. Absent when it is not held.

##### library\_work\_id?

```ts
library_work_id?: string | null;
```

The library work this hit is a copy of, when the library holds that work.

##### narrators

```ts
narrators: string | null;
```

##### price\_cents?

```ts
price_cents?: number | null;
```

##### published\_at?

```ts
published_at?: string | null;
```

##### publisher?

```ts
publisher?: string | null;
```

##### purchase\_hints?

```ts
purchase_hints?: PurchaseHint[];
```

##### rating\_count?

```ts
rating_count?: number | null;
```

##### rating\_overall?

```ts
rating_overall?: number | null;
```

##### series

```ts
series: string | null;
```

##### series\_index?

```ts
series_index?: string | null;
```

##### sources

```ts
sources: string[];
```

##### store\_editions

```ts
store_editions: StoreEdition[];
```

##### subtitle?

```ts
subtitle?: string | null;
```

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

##### title

```ts
title: string;
```

##### work\_key

```ts
work_key: string;
```

***

### CatalogSearchPage

Cursor-paginated catalog search page.

#### Properties

##### has\_more

```ts
has_more: boolean;
```

##### items

```ts
items: CatalogSearchHit[];
```

##### next\_cursor?

```ts
next_cursor?: string | null;
```

##### page\_size

```ts
page_size: number;
```

##### sort

```ts
sort: string;
```

##### sort\_dir?

```ts
sort_dir?: string;
```

##### unanswered?

```ts
unanswered?: string[];
```

The ids of the stores that did not answer, so the page may lack their
books. Absent when every store did.

***

### ChapterAlignResponse

A queued chapter alignment.

#### Properties

##### job\_id

```ts
job_id: string;
```

The `chapter_align` job; an alignment already queued is returned.

***

### Collaborator

A person a page names with a count of shared books.

#### Extends

- [`EntityLink`](#entitylink)

#### Properties

##### id

```ts
id: string;
```

The library's id for the series or person.

###### Inherited from

[`EntityLink`](#entitylink).[`id`](#id-5)

##### name

```ts
name: string;
```

Display name.

###### Inherited from

[`EntityLink`](#entitylink).[`name`](#name-1)

##### works

```ts
works: number;
```

Books on the page they are credited on.

***

### ConfigNodeView

One library node as `GET /api/config/nodes` returns it.

#### Properties

##### implicit\_labels

```ts
implicit_labels: string[];
```

Labels every node carries (`node=<id>`, `target=<target>`).

##### kind

```ts
kind: "shared" | "branch";
```

`shared` (shares the database) or `branch` (its own database, enrolled to contribute).

##### labels

```ts
labels: string[];
```

Operator labels.

##### live

```ts
live: boolean;
```

True while the node's daemon heartbeats.

##### needs\_confirmation

```ts
needs_confirmation: boolean;
```

True for a branch that joined before its owner became an Owner or Administrator:
it runs only their own work until `confirmBranch`.

##### node\_id

```ts
node_id: string;
```

##### owner

```ts
owner: 
  | {
  display_name: string | null;
  role: string;
  user_id: number;
}
  | null;
```

User who administers this node, when one is assigned.

##### relationship

```ts
relationship: BranchRelationship;
```

`shared_branch` (shares the database), `remote_branch` (a branch that
reports a public address) or `local_branch` (a branch with none).

##### runtime

```ts
runtime: NodeRuntimeView;
```

##### software\_version?

```ts
software_version?: string;
```

##### status

```ts
status: NodeStatusView | null;
```

Latest heartbeat; null when the node's daemon never ran.

##### target

```ts
target: string;
```

##### this\_node

```ts
this_node: boolean;
```

True for the node serving this request.

***

### ConsentScope

One consent scope a plugin asks for.

#### Properties

##### events

```ts
events: string[];
```

Event types the scope lets through.

##### extends?

```ts
extends?: string;
```

The scope this one adds who the event is about to.

##### reasons

```ts
reasons: string[];
```

The plugin author's reasons, from `plugin.toml`.

##### required

```ts
required: boolean;
```

True when the plugin cannot run without it.

##### scope

```ts
scope: string;
```

The scope's name, sent back to approve it (`activity.progress:read`).

##### sensitive

```ts
sensitive: boolean;
```

True when it covers what patrons do, or names someone.

##### sentence

```ts
sentence: string;
```

What it allows, starting with a verb.

***

### CopySupplier

The branch a stored copy came from.

#### Properties

##### branch\_name

```ts
branch_name: string | null;
```

The branch's name; `null` when it has none, or is gone.

##### node\_id

```ts
node_id: string;
```

The branch.

##### person\_name

```ts
person_name: string | null;
```

That person's name; `null` when they have none or no account now.

##### user\_id

```ts
user_id: number | null;
```

The person who owned the branch when it sent the copy.

***

### DefaultScope

The library's default scope as `GET`/`PUT /api/users/default-scope` report it.

#### Properties

##### scope

```ts
scope: PatronScope;
```

The scope patrons without their own follow.

##### version

```ts
version: string;
```

The version of the default; a write sends it back as `expected_version`.

***

### DeliverabilityAdvice

One thing to do, merged from every check.

#### Properties

##### detail

```ts
detail: string;
```

What to change and where.

##### outcome

```ts
outcome: DeliverabilityOutcome;
```

`failed` is a fix, `warning` an improvement, `passed` already right.

##### sources

```ts
sources: string[];
```

The checks that raised it.

##### title

```ts
title: string;
```

Short heading.

***

### DeliverabilityCheck

One checker's result in a deliverability report.

#### Properties

##### outcome

```ts
outcome: DeliverabilityOutcome;
```

How it came out.

##### report\_url?

```ts
report_url?: string;
```

The checker's full report, when it has one.

##### service

```ts
service: string;
```

The checker's name.

##### summary

```ts
summary: string;
```

One line on the result.

***

### DeliverabilityReport

What a notifier's deliverability check found.

#### Properties

##### advice

```ts
advice: DeliverabilityAdvice[];
```

What to do, most urgent first.

##### checks

```ts
checks: DeliverabilityCheck[];
```

One entry per checker.

***

### DiagnosticsReport

One diagnostics report this install sent (`GET /api/diagnostics/reports`).

#### Properties

##### access\_code

```ts
access_code: string | null;
```

The code that reads it back or deletes it (`XXXX-XXXX-XXXX-XXXX`), or null when the collector issued none.

##### deleted\_at\_unix\_ms

```ts
deleted_at_unix_ms: number | null;
```

When this install deleted the collector's stored copy, Unix milliseconds, or null.

##### report\_id

```ts
report_id: string;
```

The collector's ID for the report; the GitHub issue filed for it mentions this ID.

##### sent\_at\_unix\_ms

```ts
sent_at_unix_ms: number;
```

When the collector accepted it, Unix milliseconds.

##### trigger

```ts
trigger: string;
```

Why it was sent: `crash`, `error_burst`, `slow_burst`, `job_failed`, `cli_error`, ….

##### version

```ts
version: string;
```

The Bookclerk version that sent it.

***

### DiagnosticsReportEvent

One logged event in a stored report.

#### Properties

##### fields

```ts
fields: object[];
```

Redacted fields recorded with it.

###### name

```ts
name: string;
```

###### value

```ts
value: string;
```

##### level

```ts
level: "ERROR" | "WARN" | "INFO" | "DEBUG" | "TRACE";
```

Severity.

##### message

```ts
message: string;
```

The redacted message.

##### target

```ts
target: string;
```

Where it was logged.

##### ts\_unix\_ms

```ts
ts_unix_ms: number;
```

When it happened, Unix milliseconds, or 0 when unknown.

***

### DiagnosticsReportLookup

A report read back from the collector (`GET /api/diagnostics/reports/{id}`).

#### Properties

##### deleted\_at\_unix\_ms

```ts
deleted_at_unix_ms: number | null;
```

When its stored copy was deleted, Unix milliseconds, or null.

##### fix

```ts
fix: 
  | {
  fixed_in: string | null;
  pr_number: number | null;
  pr_url: string | null;
}
  | null;
```

The tracking issue's fix, or null.

##### issues

```ts
issues: object[];
```

GitHub issues tracking it, the tracking issue first.

###### number

```ts
number: number;
```

###### state

```ts
state: "open" | "closed";
```

###### title

```ts
title: string;
```

###### url

```ts
url: string;
```

##### received\_at\_unix\_ms

```ts
received_at_unix_ms: number;
```

When the collector received it, Unix milliseconds.

##### report

```ts
report: 
  | {
  arch: string;
  distro: string;
  events: DiagnosticsReportEvent[];
  os: string;
  trigger: string;
  version: string;
}
  | null;
```

The stored report, or null once deleted.

###### Union Members

###### Type Literal

```ts
{
  arch: string;
  distro: string;
  events: DiagnosticsReportEvent[];
  os: string;
  trigger: string;
  version: string;
}
```

###### arch

```ts
arch: string;
```

CPU architecture.

###### distro

```ts
distro: string;
```

Linux distribution, or empty.

###### events

```ts
events: DiagnosticsReportEvent[];
```

Events, oldest first.

###### os

```ts
os: string;
```

Operating system.

###### trigger

```ts
trigger: string;
```

Why it was sent.

###### version

```ts
version: string;
```

Version that sent it.

***

`null`

##### report\_id

```ts
report_id: string;
```

The report's ID.

***

### DiscoverFeed

Discover recommendations feed payload.

#### Properties

##### computed\_at?

```ts
computed_at?: string;
```

RFC 3339 time the stored shelves were ranked.

##### shelf\_kinds?

```ts
shelf_kinds?: ShelfKindInfo[];
```

##### shelves

```ts
shelves: DiscoverShelf[];
```

##### state?

```ts
state?: DiscoverFeedState;
```

How current the stored shelves are: `preparing` (none stored yet),
`refreshing` (newer ones queued) or `ready`.

##### visibility?

```ts
visibility?: string;
```

Names what the viewer may see; a read whose value differs from the one
on screen was made after their scope, controls or prices changed.

***

### DiscoverShelf

One Discover feed shelf (id, copy, items).

#### Properties

##### id

```ts
id: string;
```

##### items

```ts
items: Recommendation[];
```

##### subtitle

```ts
subtitle: string | null;
```

##### title

```ts
title: string;
```

##### total?

```ts
total?: number;
```

How many titles the shelf holds. A feed row shows only the first of
them; See all pages through the rest.

***

### DiscoverShelfPage

One page of a shelf's See all view.

#### Properties

##### computed\_at?

```ts
computed_at?: string;
```

RFC 3339 time that feed was ranked.

##### next\_offset?

```ts
next_offset?: number;
```

The offset of the next page; absent on the last one.

##### revision?

```ts
revision?: string;
```

The shelf's order under this sort for this viewer; pages of different
revisions do not join up (a newer ranking or a catalog refresh
reordered the shelf between them).

##### shelf

```ts
shelf: DiscoverShelf;
```

The shelf, with this page's titles in `items`.

##### state?

```ts
state?: DiscoverFeedState;
```

How current the stored feed the shelf comes from is.

***

### DiscoverStatus

Stored state of the caller's Discover shelves (`GET /api/discover/status`).

#### Properties

##### candidates\_fetched\_at?

```ts
candidates_fetched_at?: string | null;
```

##### feed\_computed\_at?

```ts
feed_computed_at?: string | null;
```

##### ready

```ts
ready: boolean;
```

##### scope?

```ts
scope?: string | null;
```

##### subject

```ts
subject: string;
```

##### updating

```ts
updating: boolean;
```

True while a fetch or ranking for the caller is waiting or running.

***

### Edition

One edition of a work, with its listings.

#### Properties

##### abridgement

```ts
abridgement: Abridgement;
```

Whether it is abridged.

##### acquire\_status

```ts
acquire_status: AcquireStatus;
```

Its acquire state.

##### cover\_path

```ts
cover_path: string | null;
```

Same-origin path of its processed cover; see [coverSrc](#coversrc).

##### duration\_minutes

```ts
duration_minutes: number | null;
```

Runtime in minutes, when known.

##### expression\_id

```ts
expression_id: string;
```

Its expression.

##### expression\_kind

```ts
expression_kind: ExpressionKind;
```

How the expression renders the work.

##### format

```ts
format: WorkFormat;
```

What it is read or listened to as.

##### id

```ts
id: string;
```

Edition id; acquire takes it in `editions`.

##### identifiers?

```ts
identifiers?: EditionIdentifier[];
```

Its identifiers. A listing's product id has no scheme of its own (an
Audible ASIN can be all digits, like an ISBN-10), so ASIN and ISBN come
from these. Absent from an older server.

##### language

```ts
language: string | null;
```

Language code, when known.

##### languages?

```ts
languages?: EditionLanguage[];
```

The languages its stored audio reads in, `language`'s first: one file
can carry readings in several. Empty until a stored file is probed;
absent from an older server.

##### listings

```ts
listings: Listing[];
```

Store listings that sell it.

##### media\_kind

```ts
media_kind: MediaKind;
```

How it is consumed.

##### narrators?

```ts
narrators?: string[];
```

Who reads it, in billing order.

##### published\_at

```ts
published_at: string | null;
```

Publication date (ISO-8601), when known.

##### publisher?

```ts
publisher?: string | null;
```

Who published it, when known.

##### subtitle

```ts
subtitle: string | null;
```

Subtitle, when known.

##### title

```ts
title: string;
```

Edition title.

##### work\_id

```ts
work_id: string;
```

The work it belongs to (an episode for a podcast's editions).

***

### EditionIdentifier

One identifier of an edition.

#### Properties

##### marketplace

```ts
marketplace: string | null;
```

The marketplace an ASIN belongs to.

##### scheme

```ts
scheme: "isbn" | "asin" | "openlibrary_edition" | "openlibrary_work";
```

The identifier's scheme.

##### value

```ts
value: string;
```

The normalised value: an ISBN-13, an upper-case ASIN, an OpenLibrary id.

***

### EditionLanguage

One language an edition's stored audio reads in.

#### Properties

##### expression\_id

```ts
expression_id: string | null;
```

The expression the readings in it realise, once linked.

##### language

```ts
language: string;
```

Normalized language code (`en`, `de`).

***

### EntityBrowsePage

One page of a Library browse list.

#### Properties

##### items

```ts
items: EntityTile[];
```

The tiles, by name.

##### next\_cursor?

```ts
next_cursor?: string;
```

Pass as `cursor` for the next page; absent on the last.

***

### EntityLink

A series or person a page links to.

#### Extended by

- [`PersonSeries`](#personseries)
- [`Collaborator`](#collaborator)
- [`EntityTile`](#entitytile)
- [`SimilarEntity`](#similarentity)

#### Properties

##### id

```ts
id: string;
```

The library's id for the series or person.

##### name

```ts
name: string;
```

Display name.

***

### EntityStoreText

What a store says about a series or person.

#### Properties

##### book\_count?

```ts
book_count?: number;
```

Books the store lists in the series (or by the person).

##### description?

```ts
description?: string;
```

The store's description or biography, whole.

##### filling

```ts
filling: boolean;
```

True while a catalog fill queued for this page runs: read it again when jobs change.

##### image\_path?

```ts
image_path?: string;
```

Same-origin path of the store's image; see [coverSrc](#coversrc).

##### page\_url?

```ts
page_url?: string;
```

The store's own page; absent for a patron who may not see store links.

##### source?

```ts
source?: string;
```

Id of the store the text and the page are from; absent when none has any.

***

### EntityTile

One tile of a Library browse list.

#### Extends

- [`EntityLink`](#entitylink)

#### Properties

##### cover\_paths

```ts
cover_paths: string[];
```

Same-origin paths of the covers of up to three of those works.

##### id

```ts
id: string;
```

The library's id for the series or person.

###### Inherited from

[`EntityLink`](#entitylink).[`id`](#id-5)

##### name

```ts
name: string;
```

Display name.

###### Inherited from

[`EntityLink`](#entitylink).[`name`](#name-1)

##### picture\_path?

```ts
picture_path?: string;
```

Same-origin path of the person's picture; absent for a series.

##### taste\_match?

```ts
taste_match?: number;
```

The average match of its books with the viewer's taste, 0 to 100;
absent when fewer than two are known.

##### works

```ts
works: number;
```

Held works it names that the caller may see.

***

### EventDeliveryInfo

Operator delivery row from `/api/events/deliveries`.

#### Properties

##### attemptCount

```ts
attemptCount: number;
```

##### cancelRequested

```ts
cancelRequested: boolean;
```

##### errorMessage

```ts
errorMessage: string | null;
```

##### eventId

```ts
eventId: string;
```

##### hasCheckpoint

```ts
hasCheckpoint: boolean;
```

##### id

```ts
id: string;
```

##### invocationSequence

```ts
invocationSequence: number;
```

##### leaseGeneration

```ts
leaseGeneration: number;
```

##### outcome

```ts
outcome: string | null;
```

##### pluginId

```ts
pluginId: string;
```

##### resourceClass

```ts
resourceClass: string;
```

##### resumePending

```ts
resumePending: boolean;
```

##### runAfter

```ts
runAfter: string;
```

##### state

```ts
state: string;
```

##### updatedAt

```ts
updatedAt: string;
```

***

### EventQueueStatus

Durable domain-event delivery-queue counters from `/api/status`.

#### Properties

##### acked

```ts
acked: number;
```

##### dead\_letter

```ts
dead_letter: number;
```

##### dead\_letters\_total?

```ts
dead_letters_total?: number;
```

##### dispatch\_latency\_ms\_avg?

```ts
dispatch_latency_ms_avg?: number | null;
```

##### handler\_latency\_ms\_avg?

```ts
handler_latency_ms_avg?: number | null;
```

##### oldest\_pending\_age\_secs

```ts
oldest_pending_age_secs: number | null;
```

##### pending

```ts
pending: number;
```

##### retries\_total?

```ts
retries_total?: number;
```

##### running

```ts
running: number;
```

##### suspended

```ts
suspended: number;
```

##### suspensions\_total?

```ts
suspensions_total?: number;
```

***

### FacetValue

One value of a facet, from `GET /api/library/works/facets/{facet}`.

#### Properties

##### group?

```ts
group?: GenreFacet;
```

For `genre`: the vocabulary facet the concept belongs to.

##### id?

```ts
id?: string;
```

For `genre`: the vocabulary concept's id (also a valid [WorksQuery.value](#value-6)).

##### parent?

```ts
parent?: string;
```

For `genre`: the id of the concept one level up; absent for a root.

##### store?

```ts
store?: string;
```

For `source`: the store's id, shown in place of `value`, a plugin key.

##### value

```ts
value: string;
```

The value, as [WorksQuery.value](#value-6) takes it; for `genre`, the concept's name.

##### works

```ts
works: number;
```

How many held works have it.

***

### FacetValuesPage

A page of a facet's values and the cursor of the next one.

#### Properties

##### next\_cursor?

```ts
next_cursor?: string | null;
```

Pass as `cursor` for the next page; absent on the last.

##### values

```ts
values: FacetValue[];
```

The page's values, by their lower-cased spelling.

***

### Follow

A series or person the caller follows (`GET /api/follows`).

#### Properties

##### created\_at

```ts
created_at: string;
```

When the follow began (RFC 3339).

##### id

```ts
id: string;
```

The series' or person's id (the one it merged into, for a retired id).

##### kind

```ts
kind: FollowKind;
```

What is followed.

##### name

```ts
name: string;
```

Display name.

##### notify

```ts
notify: boolean;
```

Whether the caller is told about new titles.

##### wish\_track?

```ts
wish_track?: string;
```

The series track new entries are wished for in, as a [SeriesTrack](#seriestrack)
`key`; absent when the follow wishes for nothing.

***

### GlobalQueueEntry

Aggregated global request-queue entry (shared wishlist demand).

#### Properties

##### asin

```ts
asin: string | null;
```

##### authors

```ts
authors: string | null;
```

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

##### cover\_url?

```ts
cover_url?: string | null;
```

##### description?

```ts
description?: string | null;
```

##### first\_requested\_at

```ts
first_requested_at: string;
```

##### genres?

```ts
genres?: string | null;
```

##### isbn

```ts
isbn: string | null;
```

##### language?

```ts
language?: string | null;
```

##### last\_requested\_at

```ts
last_requested_at: string;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### narrators?

```ts
narrators?: string | null;
```

##### own\_track\_only?

```ts
own_track_only?: boolean;
```

True when only wishes naming `recording` belong to the entry: the work is
wished in several recordings, so wishes for any recording of it are an
entry of their own. The server sets it before it leaves out entries the
library already holds, so a client never infers it from the rest of the
queue.

##### published\_at?

```ts
published_at?: string | null;
```

##### publisher?

```ts
publisher?: string | null;
```

##### purchase\_hints?

```ts
purchase_hints?: PurchaseHint[];
```

##### reasons?

```ts
reasons?: string[];
```

##### recording?

```ts
recording?: RecordingTrack | null;
```

The kind of recording the entry's wishes name; absent when none.

##### sample\_uuids

```ts
sample_uuids: string[];
```

##### score?

```ts
score?: number;
```

Final rank (`taste_score + wish_count` boost).

##### series?

```ts
series?: string | null;
```

##### series\_index?

```ts
series_index?: string | null;
```

##### store\_editions?

```ts
store_editions?: StoreEdition[];
```

##### subtitle?

```ts
subtitle?: string | null;
```

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

##### taste\_score?

```ts
taste_score?: number;
```

##### title

```ts
title: string;
```

##### wish\_count

```ts
wish_count: number;
```

##### wishers?

```ts
wishers?: QueueWisher[];
```

Distinct people who have this title on an open wishlist.

##### work\_id

```ts
work_id: string;
```

Library work the entry's wishes are for. Wishes for one work in one kind
of recording share an entry even when their `work_key`s differ, so match
on this and `recording` first.

##### work\_key

```ts
work_key: string;
```

***

### Holding

One holding of a store listing.

#### Properties

##### access?

```ts
access?: HoldingAccess;
```

Whether the holder can download or play it now: `ended` when the store
keeps it in their library but no longer lets them (a membership title
that left the catalog). Absent from servers older than the field.

##### added\_at

```ts
added_at: string;
```

When the library first saw it (ISO-8601).

##### entitlement

```ts
entitlement: Entitlement;
```

How it is held.

##### holder

```ts
holder: Holder;
```

Who holds it.

##### id

```ts
id: string;
```

Holding id.

##### purchased\_at

```ts
purchased_at: string | null;
```

When the store says it was bought (ISO-8601), when known.

***

### JobInfo

Background job row from `/api/jobs`.

#### Properties

##### account?

```ts
account?: string | null;
```

The store account it is limited to, by id or label.

##### attempt\_count?

```ts
attempt_count?: number;
```

##### book?

```ts
book?: 
  | {
  title: string;
  work_id: string;
}
  | null;
```

The library's book it is about, when it names exactly one.

##### convert?

```ts
convert?: string | null;
```

The copy it makes from the stored book (`mp3:128k`) instead of downloading.

##### copies\_only?

```ts
copies_only?: boolean;
```

Whether it only copies stored books to destinations that lack them.

##### created\_at?

```ts
created_at?: string | null;
```

##### detail

```ts
detail: string | null;
```

##### error?

```ts
error?: string | null;
```

Why the last try failed, also when `detail` shows progress.

##### error\_kind?

```ts
error_kind?: string | null;
```

##### finished\_at?

```ts
finished_at?: string | null;
```

##### id

```ts
id: string;
```

##### kind

```ts
kind: string;
```

##### max\_attempts?

```ts
max_attempts?: number;
```

##### node\_id?

```ts
node_id?: string | null;
```

The branch (node) running it; none while it does not run.

##### pdf\_only?

```ts
pdf_only?: boolean;
```

Whether it fetches only the companion PDF.

##### plugin?

```ts
plugin?: string | null;
```

The plugin it runs or fills from.

##### progress?

```ts
progress?: string | null;
```

##### retry?

```ts
retry?: JobRetry | null;
```

How to ask for a failed scan or acquire again, when it can be.

##### status

```ts
status: string;
```

##### superseded?

```ts
superseded?: boolean;
```

For a failed job: the same work was asked for again later.

##### title\_id?

```ts
title_id?: string | null;
```

The title it was asked for, as it was asked: an ASIN, ISBN or other id.

***

### JobRetry

What to send to repeat a failed job: a route, and that route's own fields.

#### Properties

##### account?

```ts
account?: string | null;
```

Limits it to this store account.

##### action

```ts
action: "scan" | "acquire";
```

`scan` or `acquire`: the library route that repeats it.

##### force

```ts
force: boolean;
```

Whether to download titles already acquired.

##### pdf\_only

```ts
pdf_only: boolean;
```

Whether to fetch only the companion PDF.

##### plugin\_instance\_id?

```ts
plugin_instance_id?: string | null;
```

The plugin instance the job was pinned to.

##### titles

```ts
titles: string[];
```

Title ids to acquire; empty for a scan or an acquire of everything.

***

### LanguageGroup

The books of a person page in one language the viewer does not read.

#### Properties

##### language

```ts
language: string;
```

Language code, such as `es`.

##### work\_ids

```ts
work_ids: string[];
```

The works in it, each in `held` or `others`.

***

### LibraryCollection

One collection: a name and the storage key prefixes whose files belong to it.

#### Properties

##### name

```ts
name: string;
```

The name people see and scope rules match.

##### prefixes

```ts
prefixes: string[];
```

Folders relative to a destination's root, each ending in `/`.

***

### LibraryCollections

The library's collections.

#### Properties

##### collections

```ts
collections: LibraryCollection[];
```

The collections, in the order shown.

***

### LibraryConsentsResponse

`GET /api/config/library-consents`.

#### Properties

##### consents

```ts
consents: RemoteConsentView[];
```

Every recorded owner plugin request, approved or not.

##### libraries

```ts
libraries: LibraryLinkView[];
```

Every library link this install holds, in any state.

***

### LibraryLinkView

A library this install is enrolled in as a host (no key material).

#### Properties

##### enrolled\_at

```ts
enrolled_at: string;
```

RFC 3339 time of the latest enrollment (a re-enrollment resets it).

##### include\_branches?

```ts
include_branches?: boolean;
```

"Include books from my own branches" (on by default).

##### job\_share?

```ts
job_share?: number;
```

Jobs the library may have running here now; absent while its link is not running.

##### keep\_copies?

```ts
keep_copies?: boolean;
```

"Keep copies on this computer" (on by default): take the library's copies of this server's person's books.

##### keep\_member\_copies?

```ts
keep_member_copies?: boolean;
```

"Keep copies of other members' books" (off by default).

##### library\_id

```ts
library_id: string;
```

Id of the library; one link per library.

##### library\_key?

```ts
library_key?: string | null;
```

The library's own identity key this host accepts answers from.

##### list\_members\_books?

```ts
list_members_books?: boolean;
```

"List my members' books" when the library asks (on by default).

##### max\_jobs?

```ts
max_jobs?: number | null;
```

The most jobs this host runs for the library at once; `null` is an equal share of the machine.

##### node\_id

```ts
node_id: string;
```

Node id the owner minted for this install.

##### owner\_origin

```ts
owner_origin: string;
```

Canonical origin (`https://host[:port]`) this host dials the owner at.

##### pinned

```ts
pinned: boolean;
```

True when the link pins the owner's self-signed certificate.

##### share\_books?

```ts
share_books?: boolean;
```

"Share this branch's books with <library>" (on by default).

##### state

```ts
state: string;
```

`active`, `revoked` (by the owner), or `left` (by this host).

##### work\_for\_members?

```ts
work_for_members?: boolean;
```

"Download for other members of <library>" (off by default).

***

### LibraryStatusResponse

`GET /api/library-status`: library health plus the nodes the caller may see.

#### Extends

- [`NodesResponse`](#nodesresponse)

#### Properties

##### capabilities

```ts
capabilities: NodeCapabilities;
```

###### Inherited from

[`NodesResponse`](#nodesresponse).[`capabilities`](#capabilities-1)

##### library

```ts
library: LibrarySummary;
```

##### node\_id

```ts
node_id: string;
```

###### Inherited from

[`NodesResponse`](#nodesresponse).[`node_id`](#node_id-8)

##### nodes

```ts
nodes: ConfigNodeView[];
```

###### Inherited from

[`NodesResponse`](#nodesresponse).[`nodes`](#nodes-2)

***

### LibrarySummary

Library-wide health from `GET /api/library-status`.

#### Properties

##### active\_jobs

```ts
active_jobs: number;
```

##### branch\_nodes

```ts
branch_nodes: number;
```

##### cpu\_budget\_millicores

```ts
cpu_budget_millicores: number;
```

##### cpu\_reserved\_millicores

```ts
cpu_reserved_millicores: number;
```

##### deliveries

```ts
deliveries: object;
```

###### dead\_letter

```ts
dead_letter: number;
```

###### oldest\_pending\_age\_secs

```ts
oldest_pending_age_secs: number | null;
```

###### pending

```ts
pending: number;
```

###### running

```ts
running: number;
```

##### drained

```ts
drained: number;
```

##### live

```ts
live: number;
```

##### memory\_budget\_bytes

```ts
memory_budget_bytes: number;
```

##### memory\_reserved\_bytes

```ts
memory_reserved_bytes: number;
```

##### nodes

```ts
nodes: number;
```

##### running\_guests

```ts
running_guests: number;
```

***

### LinkedIdentity

Linked portal identity (local or `oidc:{id}`).

#### Properties

##### external\_user\_id

```ts
external_user_id: string;
```

##### label

```ts
label: string | null;
```

##### provider

```ts
provider: string;
```

***

### ListedPasskey

Registered passkey row.

#### Properties

##### credential\_id

```ts
credential_id: string;
```

##### id

```ts
id: number;
```

##### name?

```ts
name?: string | null;
```

***

### ListedSession

Active auth session row visible to the current principal.

#### Properties

##### channel?

```ts
channel?: "browser" | "clerk" | "player" | "person_sync" | null;
```

For a portal session: `browser`, `clerk` for a clerk's library card,
`player` for a player app's card, or `person_sync` for a branch's link
to the user's account (it only keeps the user's own state in step).

##### client\_label?

```ts
client_label?: string | null;
```

##### created\_at

```ts
created_at: string;
```

##### device\_type?

```ts
device_type?: string | null;
```

##### elevated?

```ts
elevated?: boolean;
```

##### expires\_at

```ts
expires_at: string;
```

##### id

```ts
id: number;
```

##### impersonating\_user\_id?

```ts
impersonating_user_id?: number | null;
```

##### is\_current?

```ts
is_current?: boolean;
```

##### kind

```ts
kind: string;
```

##### last\_used\_at?

```ts
last_used_at?: string | null;
```

##### user\_agent?

```ts
user_agent?: string | null;
```

***

### ListedUser

User row from `GET /api/users` (administrator settings).

#### Properties

##### avatar\_source?

```ts
avatar_source?: string | null;
```

`auto`, `monogram`, `gravatar`, `upload`, or `sso:{id}`.

##### controls?

```ts
controls?: MemberControls;
```

What the user may do here: the member controls that apply to them.

##### display\_name

```ts
display_name: string | null;
```

##### email?

```ts
email?: string | null;
```

##### email\_problem?

```ts
email_problem?: string | null;
```

`bounced` or `complaint` when mail to the address fails.

##### email\_verified?

```ts
email_verified?: boolean;
```

True when the email address was proven by a link mailed to it.

##### gravatar\_hash?

```ts
gravatar_hash?: string | null;
```

SHA-256 hex of the contact email for Gravatar.

##### has\_avatar?

```ts
has_avatar?: boolean;
```

True when a profile picture file is stored for this user.

##### has\_password

```ts
has_password: boolean;
```

##### id

```ts
id: number;
```

##### identities?

```ts
identities?: object[];
```

Linked login identities (local + OIDC).

###### external\_user\_id

```ts
external_user_id: string;
```

###### label

```ts
label: string | null;
```

###### provider

```ts
provider: string;
```

##### integrations?

```ts
integrations?: object[];
```

Linked storefront / integration accounts.

###### account\_id

```ts
account_id: string;
```

###### label

```ts
label: string | null;
```

###### source

```ts
source: string;
```

##### last\_active\_at?

```ts
last_active_at?: string | null;
```

Most recent unexpired portal session activity (RFC 3339). Active vs idle is ~5 minutes.

##### last\_seen\_at?

```ts
last_seen_at?: string | null;
```

Durable last portal use (RFC 3339); survives logout. Null means never signed in.

##### listening?

```ts
listening?: 
  | {
  last_listened_at: string;
  provider: string;
  title: string | null;
}
  | null;
```

Unfinished listen within ~30 minutes (waveform uses the last ~5 minutes).

##### login\_name

```ts
login_name: string | null;
```

##### online?

```ts
online?: boolean;
```

Non-expired portal session present (`true` even when idle).

##### role

```ts
role: string;
```

##### sso\_pictures?

```ts
sso_pictures?: object[];
```

IdP-supplied pictures the user can pick.

###### identity\_id

```ts
identity_id: number;
```

###### last\_used\_at?

```ts
last_used_at?: string | null;
```

###### picture\_path?

```ts
picture_path?: string | null;
```

Same-origin 128 px copy of `picture_url`, when the server signed one.

###### picture\_url

```ts
picture_url: string;
```

###### provider

```ts
provider: string;
```

##### status

```ts
status: string;
```

***

### Listing

One store listing of an edition.

#### Properties

##### holdings

```ts
holdings: Holding[];
```

Who holds it.

##### id

```ts
id: string;
```

Listing id.

##### marketplace

```ts
marketplace: string;
```

Marketplace code (`us`, `uk`, …).

##### plugin\_key

```ts
plugin_key: string;
```

Storefront plugin (`audible`, `libro`, …).

##### product\_id

```ts
product_id: string;
```

The store's product id (ASIN, ISBN, …).

##### store?

```ts
store?: string | null;
```

The id of the deployed storefront whose plugin this is, which store
names and icons are looked up by (a plugin installed from a path has a
key that is not its id); absent when none is deployed here.

##### url

```ts
url: string | null;
```

The listing's store page, when known.

***

### MeaningStatus

What `GET /api/library/works/meaning` reports.

#### Properties

##### search

```ts
search: MeaningState;
```

Whether a works search also finds books by what they are about.

##### similar

```ts
similar: MeaningState;
```

Whether [fetchSimilarWorks](#fetchsimilarworks) lists works.

***

### MissingPrice

What the books missing from a series cost together.

#### Properties

##### currency

```ts
currency: string;
```

ISO 4217 currency of the sum.

##### priced

```ts
priced: number;
```

Books the sum covers.

##### source?

```ts
source?: string;
```

The one store every cheapest price is from, when it is one.

##### total\_cents

```ts
total_cents: number;
```

The sum of each book's cheapest price, in minor units.

##### unpriced

```ts
unpriced: number;
```

Missing books left out of the sum: those with no current price and
those priced only in another currency than `currency`.

***

### MyTaste

What the My Taste routes answer.

#### Properties

##### axes

```ts
axes: MyTasteAxis[];
```

The axes, the one that weighs most first: the viewer's fine interests.

##### built\_at

```ts
built_at: string | null;
```

When the taste shown was built (RFC 3339).

##### excluded

```ts
excluded: TasteWork[];
```

The works the viewer left out.

##### groups

```ts
groups: MyTasteGroup[];
```

The broad groups the axes are joined into, as the taste radar draws them.

##### library\_prior

```ts
library_prior: TasteLibraryPrior;
```

Whether the library's shelves may stand in.

##### profile\_revision

```ts
profile_revision: string | null;
```

The revision of the profile shown.

##### state

```ts
state: MeaningState | "no_taste" | "rebuilding";
```

`ready` when `axes` holds the viewer's taste; otherwise why it is empty.

##### unplaced

```ts
unplaced: number;
```

How many of the viewer's works are on no axis yet.

##### up\_to\_date

```ts
up_to_date: boolean;
```

`false` while a change to what the taste is built from waits for the next build.

##### uses\_library

```ts
uses_library: boolean;
```

Whether any of the taste shown comes from the library's shelves.

***

### MyTasteAxis

One axis of the viewer's taste, with their choices for it.

#### Properties

##### books

```ts
books: number;
```

How many books and wishes make the axis.

##### confidence

```ts
confidence: number;
```

How far the axis can be trusted as a lasting interest, 0 to below 1:
two equally weighted works give 0.5 and eight give 0.8.

##### id

```ts
id: string;
```

What identifies the axis; choices are kept by it.

##### importance

```ts
importance: TasteImportance;
```

How much the viewer wants the axis to count.

##### importance\_factor

```ts
importance_factor: number;
```

`importance` as the factor a ranking applies (0.5, 1 or 1.5).

##### name

```ts
name: string;
```

What the axis is called: the viewer's name when they gave one.

##### new

```ts
new: boolean;
```

Whether the axis is a new interest: all of its works are among the viewer's newest signals.

##### profile\_name

```ts
profile_name: string;
```

What the taste profile calls the axis.

##### provenance

```ts
provenance: TasteAxisProvenance;
```

Whose works make the axis.

##### pull

```ts
pull: number;
```

What a ranking multiplies a book's fit on this axis by, importance included.

##### renamed

```ts
renamed: boolean;
```

Whether `name` is the viewer's own.

##### share

```ts
share: number;
```

How much of the viewer's taste the axis carries, 0 to 1: 1 for the
heaviest axis, the square root of their weight over its for the others.

##### strength

```ts
strength: number;
```

How much the axis weighs when shelves are ranked, 0 to 1.

##### works

```ts
works: TasteWork[];
```

Up to 24 of its works the viewer may see, heaviest first.

***

### MyTasteGroup

A broad group of the viewer's interests: one axis of the taste radar.

#### Properties

##### axes

```ts
axes: string[];
```

The ids of its interests in [MyTaste.axes](#axes), heaviest first.

##### id

```ts
id: string;
```

The radar's axis id for the group.

##### name

```ts
name: string;
```

What the profile calls the group.

##### share

```ts
share: number;
```

How much of the viewer's taste the group carries, 0 to 1, as the radar says it.

***

### NodeCapabilities

What the caller may do on the nodes it was sent.

#### Properties

##### can\_assign\_owner

```ts
can_assign_owner: boolean;
```

##### can\_edit\_labels

```ts
can_edit_labels: boolean;
```

##### can\_edit\_runtime

```ts
can_edit_runtime: boolean;
```

##### scope

```ts
scope: "all" | "owned";
```

`all` for an operator; `owned` for a user who owns nodes.

***

### NodeHolder

A listing held by a branch library's node.

#### Properties

##### kind

```ts
kind: "node";
```

Discriminant.

##### node\_id

```ts
node_id: string;
```

The holding node's id.

***

### NodeRuntimeView

A node's runtime document (`node.runtime`): its label, the share of its
detected capacity the scheduler may commit, and the drain switch.

#### Properties

##### cpu\_budget\_percent

```ts
cpu_budget_percent: number;
```

Share of detected CPU the scheduler may commit (1..=100).

##### label

```ts
label: string;
```

##### memory\_budget\_percent

```ts
memory_budget_percent: number;
```

Share of detected memory the scheduler may commit (1..=100).

##### schedulable

```ts
schedulable: boolean;
```

False drains the node: nothing new is placed there.

***

### NodesResponse

`GET /api/config/nodes`.

#### Extended by

- [`LibraryStatusResponse`](#librarystatusresponse)

#### Properties

##### capabilities

```ts
capabilities: NodeCapabilities;
```

##### node\_id

```ts
node_id: string;
```

##### nodes

```ts
nodes: ConfigNodeView[];
```

***

### NodeStatusView

A node's latest heartbeat (every 15 s while its daemon runs).

#### Properties

##### availability\_ppm

```ts
availability_ppm: number;
```

Recent online fraction in parts per million (decays over about a day).

##### cpu\_budget\_millicores

```ts
cpu_budget_millicores: number;
```

##### cpu\_millicores

```ts
cpu_millicores: number;
```

Detected CPU capacity in millicores.

##### cpu\_used\_millicores

```ts
cpu_used_millicores: number | null;
```

Measured CPU in use since the previous heartbeat.

##### files\_dir\_free\_bytes

```ts
files_dir_free_bytes: number | null;
```

##### heartbeat\_at

```ts
heartbeat_at: string;
```

##### interval\_ms

```ts
interval_ms: number;
```

##### memory\_available\_bytes

```ts
memory_available_bytes: number | null;
```

Measured memory available to new work.

##### memory\_budget\_bytes

```ts
memory_budget_bytes: number | null;
```

##### memory\_bytes

```ts
memory_bytes: number | null;
```

Detected memory in bytes, when the node could read it.

##### public\_origin?

```ts
public_origin?: string | null;
```

The address other installs reach a branch at, as its heartbeat last
reported it; null for a local branch and for a shared node.

##### reserved

```ts
reserved: object;
```

Sum of the running guests' jail ceilings.

###### cpu\_millicores

```ts
cpu_millicores: number;
```

###### memory\_bytes

```ts
memory_bytes: number;
```

##### running\_guests

```ts
running_guests: number;
```

##### schedulable

```ts
schedulable: boolean;
```

##### started\_at

```ts
started_at: string;
```

***

### NotifierOption

A notifier instance from the notifications catalog.

#### Properties

##### account\_mail

```ts
account_mail: boolean;
```

Whether it can send account mail.

##### delivery\_reports

```ts
delivery_reports: DeliveryReportKind[];
```

What it reports after its service took a message; empty for nothing.

##### name

```ts
name: string;
```

Name shown in pickers.

##### plugin\_instance\_id

```ts
plugin_instance_id: string;
```

Plugin instance id.

***

### ObservabilityAnswer

The rows one observability query answered.

#### Extended by

- [`ObservabilityQueryResponse`](#observabilityqueryresponse)

#### Properties

##### columns

```ts
columns: string[];
```

Column names in result order.

##### rows

```ts
rows: ObservabilityCell[][];
```

The rows, one cell per column.

##### truncated

```ts
truncated: boolean;
```

Whether rows were left out: more matched than asked for, or the answer did not fit.

***

### ObservabilityPartialNode

Another node whose last minutes (rows not yet in files) an answer lacks, and why.

#### Properties

##### node

```ts
node: string;
```

The node's id; `*` when the other nodes could not be listed.

##### reason

```ts
reason: string;
```

Why its rows are missing.

***

### ObservabilityQueryRequest

What `POST /api/observability/query` reads.

#### Properties

##### end?

```ts
end?: string;
```

RFC 3339 time to read up to (exclusive); no limit when left out.

##### max\_rows?

```ts
max_rows?: number;
```

Most rows to answer, 1 to 10000; 1000 when left out.

##### sql

```ts
sql: string;
```

One SQL `SELECT` over `logs`, `spans` and `metrics`.

##### start?

```ts
start?: string;
```

RFC 3339 time of the oldest record to read; an hour ago when left out.

***

### ObservabilityQueryResponse

`POST /api/observability/query`: the store's answer.

#### Extends

- [`ObservabilityAnswer`](#observabilityanswer)

#### Properties

##### columns

```ts
columns: string[];
```

Column names in result order.

###### Inherited from

[`ObservabilityAnswer`](#observabilityanswer).[`columns`](#columns)

##### partial

```ts
partial: ObservabilityPartialNode[];
```

Other nodes whose last minutes the answer lacks.

##### rows

```ts
rows: ObservabilityCell[][];
```

The rows, one cell per column.

###### Inherited from

[`ObservabilityAnswer`](#observabilityanswer).[`rows`](#rows)

##### store

```ts
store: string;
```

The store that answered, by destination name.

##### truncated

```ts
truncated: boolean;
```

Whether rows were left out: more matched than asked for, or the answer did not fit.

###### Inherited from

[`ObservabilityAnswer`](#observabilityanswer).[`truncated`](#truncated)

***

### ObservabilityTraceResponse

`GET /api/observability/traces/{trace_id}`: one trace's spans and logs.

#### Properties

##### logs

```ts
logs: ObservabilityAnswer;
```

The log records written inside the trace (every column), oldest first.

##### partial

```ts
partial: ObservabilityPartialNode[];
```

Other nodes whose last minutes the answer lacks.

##### spans

```ts
spans: ObservabilityAnswer;
```

The trace's spans (every column), oldest first.

##### store

```ts
store: string;
```

The store that answered, by destination name.

***

### OfferedModelView

One model a model plugin offers.

#### Properties

##### detail?

```ts
detail?: string;
```

Why the last download failed, while `state` is `waiting`.

##### download\_bytes

```ts
download_bytes: number;
```

Bytes downloaded and kept on disk.

##### fits

```ts
fits: boolean;
```

False when the model needs more memory than the plugin may use on this node.

##### id

```ts
id: string;
```

The model id: the value the choosing setting takes.

##### label

```ts
label: string;
```

Name shown in the picker.

##### memory\_bytes

```ts
memory_bytes: number;
```

Memory the plugin needs while the model is loaded, in bytes.

##### received\_bytes?

```ts
received_bytes?: number;
```

Bytes on disk so far, while `state` is `downloading`.

##### state

```ts
state: ModelInstallState;
```

Where the model stands on this node.

##### summary

```ts
summary: string;
```

One sentence on what the model is good for.

***

### OidcAsClient

Bookclerk-as-IdP OAuth client (secrets never listed after create/rotate).

#### Properties

##### allowed\_scopes

```ts
allowed_scopes: string[];
```

##### client\_id

```ts
client_id: string;
```

##### client\_secret?

```ts
client_secret?: string | null;
```

Plaintext secret, returned only on create or rotate.

##### confidential

```ts
confidential: boolean;
```

##### enabled

```ts
enabled: boolean;
```

##### has\_secret

```ts
has_secret: boolean;
```

##### issue\_refresh\_token

```ts
issue_refresh_token: boolean;
```

##### name?

```ts
name?: string | null;
```

##### plugin\_id?

```ts
plugin_id?: string | null;
```

Set when a plugin owns this client (redirects are read-only).

##### redirect\_uris

```ts
redirect_uris: string[];
```

***

### OidcAsClientWrite

Body for creating or updating a Bookclerk-as-IdP client.

#### Properties

##### allowed\_scopes

```ts
allowed_scopes: string[];
```

##### client\_id?

```ts
client_id?: string;
```

##### confidential

```ts
confidential: boolean;
```

##### enabled

```ts
enabled: boolean;
```

##### issue\_refresh\_token

```ts
issue_refresh_token: boolean;
```

##### name?

```ts
name?: string | null;
```

##### redirect\_uris

```ts
redirect_uris: string[];
```

***

### OidcBrokerConfigUpdate

Body for `PUT /api/auth/oidc/config`.

#### Properties

##### allowed\_email\_domains

```ts
allowed_email_domains: string[];
```

##### enabled

```ts
enabled: boolean;
```

##### providers

```ts
providers: OidcProviderConfigUpdate[];
```

##### public\_origin?

```ts
public_origin?: string | null;
```

Omit to leave unchanged; empty string clears `integrations.public_origin`.

***

### OidcBrokerConfigView

Owner/operator identity-broker settings payload.

#### Properties

##### allowed\_email\_domains

```ts
allowed_email_domains: string[];
```

##### authorization\_endpoint?

```ts
authorization_endpoint?: string;
```

##### callback\_url?

```ts
callback_url?: string | null;
```

##### detected\_origin?

```ts
detected_origin?: string;
```

Origin detected from this request when it is a bound loopback listen address.

##### discovery\_url?

```ts
discovery_url?: string;
```

Absolute OpenID discovery URL.

##### enabled

```ts
enabled: boolean;
```

##### issuer\_url?

```ts
issuer_url?: string;
```

Effective issuer origin (`public_origin`, else bound loopback, else localhost).

##### providers

```ts
providers: OidcProviderConfigView[];
```

##### public\_origin?

```ts
public_origin?: string | null;
```

Configured `integrations.public_origin` (issuer / callback / invite base).

##### revocation\_endpoint?

```ts
revocation_endpoint?: string;
```

##### token\_endpoint?

```ts
token_endpoint?: string;
```

##### userinfo\_endpoint?

```ts
userinfo_endpoint?: string;
```

***

### OidcProvider

Enabled upstream OIDC/OAuth login providers.

#### Properties

##### can\_step\_up

```ts
can_step_up: boolean;
```

Whether an Owner can confirm operator access through it.

##### id

```ts
id: string;
```

##### name

```ts
name: string;
```

##### preset?

```ts
preset?: string | null;
```

Built-in social preset (`google`, `github`, `apple`, `discord`) when set.

***

### OidcProviderConfigUpdate

Provider fields accepted by `PUT /api/auth/oidc/config`.

#### Properties

##### allowed\_email\_domains

```ts
allowed_email_domains: string[];
```

##### allowed\_emails

```ts
allowed_emails: string[];
```

##### allowed\_subjects

```ts
allowed_subjects: string[];
```

##### apple\_key\_id?

```ts
apple_key_id?: string | null;
```

##### apple\_private\_key?

```ts
apple_private_key?: string;
```

##### apple\_team\_id?

```ts
apple_team_id?: string | null;
```

##### client\_id

```ts
client_id: string;
```

##### client\_secret?

```ts
client_secret?: string;
```

Omit to keep; empty string to clear; non-empty to store.

##### default\_role

```ts
default_role: string;
```

##### id

```ts
id: string;
```

##### issuer?

```ts
issuer?: string | null;
```

##### link\_by\_email

```ts
link_by_email: boolean;
```

##### name

```ts
name: string;
```

##### preset?

```ts
preset?: string | null;
```

##### provision

```ts
provision: OidcProvisionMode;
```

##### role\_claim

```ts
role_claim: string;
```

##### role\_map

```ts
role_map: Record<string, string>;
```

##### scopes

```ts
scopes: string[];
```

***

### OidcProviderConfigView

Owner/operator view of one `[auth.oidc]` provider (secrets redacted).

#### Properties

##### allowed\_email\_domains

```ts
allowed_email_domains: string[];
```

##### allowed\_emails

```ts
allowed_emails: string[];
```

##### allowed\_subjects

```ts
allowed_subjects: string[];
```

##### apple\_key\_id?

```ts
apple_key_id?: string | null;
```

##### apple\_team\_id?

```ts
apple_team_id?: string | null;
```

##### client\_id

```ts
client_id: string;
```

##### default\_role

```ts
default_role: string;
```

##### has\_apple\_private\_key?

```ts
has_apple_private_key?: boolean;
```

##### has\_client\_secret

```ts
has_client_secret: boolean;
```

##### id

```ts
id: string;
```

##### issuer?

```ts
issuer?: string | null;
```

##### link\_by\_email

```ts
link_by_email: boolean;
```

##### name

```ts
name: string;
```

##### preset?

```ts
preset?: string | null;
```

##### provision

```ts
provision: OidcProvisionMode;
```

##### role\_claim

```ts
role_claim: string;
```

##### role\_map

```ts
role_map: Record<string, string>;
```

##### scopes

```ts
scopes: string[];
```

##### secret\_source

```ts
secret_source: OidcSecretSource;
```

***

### OutputCopy

One copy of a book: a format at a quality, as `output.copies` names it.

#### Properties

##### format

```ts
format: string;
```

`m4b`, `mp3`, `mp3_chapters`, `opus` (or `original`, which a convert refuses).

##### quality

```ts
quality: string;
```

`original`, a bitrate such as `64k` or `64k-mono`, or an MP3 VBR level such as `v2`.

***

### OutputExample

Where a sample book would be saved, inside a storage destination.

#### Properties

##### file

```ts
file: string;
```

The audio file; the first chapter's when each chapter is a file.

##### folders

```ts
folders: string[];
```

Its folders, outermost first.

***

### PatronScope

Which part of the library a patron sees.

#### Properties

##### explicit?

```ts
explicit?: ExplicitContent;
```

Whether books a store or metadata file marks explicit are visible;
left out means `allow`.

##### rules

```ts
rules: ScopeRule[];
```

Visibility rules; empty means every book is visible.

***

### PendingRecovery

One pending recovery in the administrators' list.

#### Properties

##### actionable

```ts
actionable: boolean;
```

Whether the caller may approve or refuse it.

##### completes\_at

```ts
completes_at: string | null;
```

When it completes on its own (RFC 3339), or `null` when it waits for an approval.

##### display\_name

```ts
display_name: string | null;
```

Their display name, when they have one.

##### email

```ts
email: string;
```

The verified address the reset link went to.

##### role

```ts
role: string;
```

Their role.

##### started\_at

```ts
started_at: string;
```

When it started (RFC 3339).

##### user\_id

```ts
user_id: number;
```

The user recovering.

***

### PersonAbout

Who an author or narrator is, each part from the first source that has one.

#### Properties

##### biography?

```ts
biography?: object;
```

The biography; absent when no source has one.

###### source?

```ts
source?: PersonCredit;
```

Where it came from; absent for one this library wrote.

###### text

```ts
text: string;
```

Plain text; a blank line separates paragraphs.

##### editable

```ts
editable: boolean;
```

True when the caller may write this library's own biography.

##### filling

```ts
filling: boolean;
```

True while a lookup queued for this page runs: read it again when jobs change.

##### picture?

```ts
picture?: object;
```

The picture; absent when no source has one.

###### image\_path

```ts
image_path: string;
```

Same-origin path of the picture; see [coverSrc](#coversrc).

###### source

```ts
source: PersonCredit;
```

Where it came from.

***

### PersonCredit

Where a biography or picture came from, for its credit line.

#### Properties

##### credit?

```ts
credit?: string;
```

The person to credit for it, such as a photographer.

##### licence?

```ts
licence?: string;
```

The licence it may be used under, such as `CC-BY-SA-4.0`.

##### name?

```ts
name?: string;
```

Who publishes it, such as `Wikipedia` or the store; absent for a store no longer here.

##### provider

```ts
provider: string;
```

Plugin key of the store or metadata provider that gave it.

##### url?

```ts
url?: string;
```

The page it is from; absent for a patron who may not see store links.

***

### PersonPage

`GET /api/contributors/{id}`.

#### Properties

##### about

```ts
about: PersonAbout;
```

Their biography and picture, with where each came from.

##### follow?

```ts
follow?: Follow;
```

The caller's follow of the person; absent when none.

##### genres

```ts
genres: object[];
```

The top genres of `others`, for someone who reads more than they write.

###### name

```ts
name: string;
```

###### work\_ids

```ts
work_ids: string[];
```

##### held

```ts
held: WorkSummary[];
```

Their books the library holds, by title.

##### id

```ts
id: string;
```

The person's id (the one it merged into, for a retired id).

##### name

```ts
name: string;
```

Display name.

##### other\_languages

```ts
other_languages: LanguageGroup[];
```

The books in languages the viewer does not read, one group a language,
most books first; a book in none is in one of theirs or of no known one.

##### others

```ts
others: Recommendation[];
```

Their other books the pool knows, newest first.

##### read\_by

```ts
read_by: Collaborator[];
```

The narrators of what they wrote, most works first, without themselves.

##### reads

```ts
reads: Collaborator[];
```

The authors of what they read, most works first, without themselves.

##### recordings

```ts
recordings: WorkRecordings[];
```

What each work of `held` and `others` is recorded as.

##### series

```ts
series: PersonSeries[];
```

The series of their books, by name.

##### store

```ts
store: EntityStoreText;
```

What a store says about them.

##### taste\_match?

```ts
taste_match?: number;
```

The average match of its books with the viewer's taste, 0 to 100;
absent when fewer than two are known.

##### works

```ts
works: PersonWork[];
```

What they did in each work of `held` and `others`, and its formats.

***

### PersonSeries

A series on a person page.

#### Extends

- [`EntityLink`](#entitylink)

#### Properties

##### id

```ts
id: string;
```

The library's id for the series or person.

###### Inherited from

[`EntityLink`](#entitylink).[`id`](#id-5)

##### name

```ts
name: string;
```

Display name.

###### Inherited from

[`EntityLink`](#entitylink).[`name`](#name-1)

##### work\_ids

```ts
work_ids: string[];
```

The person's books in it the page shows, each in `held` or `others`.

***

### PersonWork

A person's part in one work of their page.

#### Properties

##### formats

```ts
formats: WorkFormat[];
```

The formats the library or a store has it in; empty when none is known.

##### roles

```ts
roles: PersonRole[];
```

What they did in it; both for an author who reads their own book.

##### work\_id

```ts
work_id: string;
```

The work, in `held` or `others`.

***

### PluginConsentBrand

Branded display metadata for a plugin consent dialog.

#### Properties

##### accent?

```ts
accent?: string | null;
```

##### bg?

```ts
bg?: string | null;
```

##### fg?

```ts
fg?: string | null;
```

##### logo?

```ts
logo?: string | null;
```

##### name

```ts
name: string;
```

***

### PluginConsentLimits

Host-capped consent limit defaults (workerd budgets + shared jail/disk).

Jail CPU fields are cores (2 d.p.) from the daemon — no percent conversion.

#### Properties

##### cpu\_cores

```ts
cpu_cores: number;
```

Manifest / default jail CPU in cores.

##### cpu\_ms

```ts
cpu_ms: number;
```

##### disk\_mib

```ts
disk_mib: number;
```

##### extra\_processes

```ts
extra_processes: number;
```

Default extra process/thread budget (native).

##### jail\_cpu\_cores?

```ts
jail_cpu_cores?: number | null;
```

Optional Settings global jail CPU ceiling in cores.

##### known\_bindings

```ts
known_bindings: string[];
```

##### max\_cpu\_cores

```ts
max_cpu_cores: number;
```

Host max jail CPU in cores.

##### max\_cpu\_ms

```ts
max_cpu_ms: number;
```

##### max\_disk\_mib

```ts
max_disk_mib: number;
```

##### max\_extra\_processes

```ts
max_extra_processes: number;
```

Host hard cap for extra process budget.

##### max\_memory\_mib

```ts
max_memory_mib: number;
```

##### max\_subrequests

```ts
max_subrequests: number;
```

##### memory\_mib

```ts
memory_mib: number;
```

##### subrequests

```ts
subrequests: number;
```

***

### PluginConsentPending

The difference between a plugin's request and its stored grant.

#### Properties

##### addressCidrs

```ts
addressCidrs: string[];
```

CIDRs the request adds.

##### allowUndeclaredPublicRedirects

```ts
allowUndeclaredPublicRedirects: boolean;
```

Whether the request newly asks to follow undeclared public redirects.

##### domains

```ts
domains: string[];
```

Fetch host patterns the request adds (`*` is any public host).

##### lines

```ts
lines: string[];
```

Operator-facing lines naming every capability awaiting consent (the CLI prints the same).

##### tcp

```ts
tcp: object[];
```

TCP `host:ports` the request adds, narrowed to the new ports.

###### host

```ts
host: string;
```

###### ports

```ts
ports: number[];
```

***

### PluginConsentResponse

Network/capability consent status for a plugin.

#### Properties

##### brand?

```ts
brand?: PluginConsentBrand;
```

##### bucket\_destinations?

```ts
bucket_destinations?: BucketDestinationOption[];
```

Storage destinations deployed on this node, for mapping the request's
`bucket:<BINDING>` bindings; absent when the plugin declares no buckets.

##### covered

```ts
covered: boolean;
```

##### existing?

```ts
existing?: PluginGrant;
```

##### host\_user\_agent?

```ts
host_user_agent?: string;
```

The `User-Agent` the host sends, except to the request's `ownUserAgentHosts`.

##### limits

```ts
limits: PluginConsentLimits;
```

##### pending?

```ts
pending?: PluginConsentPending;
```

What the request asks for beyond the stored grant (a plugin upgrade that
widened its capabilities); absent when no grant is stored. The plugin runs
under the stored grant until these are approved.

##### plugin\_id

```ts
plugin_id: string;
```

##### plugin\_key?

```ts
plugin_key?: string;
```

##### provenance?

```ts
provenance?: string;
```

##### request

```ts
request: PluginGrant;
```

##### runtime

```ts
runtime: string;
```

Guest runtime: `native` or `workerd`.

##### scopes?

```ts
scopes?: ConsentScope[];
```

What the request's consent scopes mean, one row per scope.

##### setting\_destinations?

```ts
setting_destinations?: PluginSettingDestination[];
```

The destination each network setting names on each instance and whether it
is approved. A `pending` row is unreachable until approved, and `covered` is
false while one is.

##### summary

```ts
summary: string[];
```

***

### PluginDeploymentView

This node's deployment of a plugin instance, with its latest observation.

#### Properties

##### applied\_config\_revision?

```ts
applied_config_revision?: number;
```

##### deployment\_id

```ts
deployment_id: string;
```

##### desired

```ts
desired: string;
```

`present` / `absent` when an operator manages the instance (the Enabled
switch), `placed` / `unplaced` when the library scheduler does. The
host runs it for `present` and `placed`.

##### detail?

```ts
detail?: string;
```

##### node\_id

```ts
node_id: string;
```

##### observed\_at?

```ts
observed_at?: string;
```

##### revision

```ts
revision: number;
```

##### status?

```ts
status?: string;
```

`materialized`, `running`, `healthy`, `error`, or `retired` when observed.

***

### PluginGrant

Plugin consent grant shape serialized by the daemon.

#### Properties

##### addressCidrs?

```ts
addressCidrs?: string[];
```

##### allowUndeclaredPublicRedirects?

```ts
allowUndeclaredPublicRedirects?: boolean;
```

##### approvedAt

```ts
approvedAt: string;
```

##### authorityRevision?

```ts
authorityRevision?: string;
```

##### bindings

```ts
bindings: string[];
```

##### bucketTargets?

```ts
bucketTargets?: Record<string, BucketTarget>;
```

Where the operator mapped each approved `bucket:<BINDING>` binding: a
storage destination and the prefix inside it the plugin is confined to.

##### compatibilityFlags

```ts
compatibilityFlags: string[];
```

##### cpuCores?

```ts
cpuCores?: number;
```

Jail CPU in cores (2 d.p.) from the daemon.

##### cpuMs?

```ts
cpuMs?: number;
```

##### diskMib?

```ts
diskMib?: number;
```

##### domains

```ts
domains: string[];
```

##### entrypoints

```ts
entrypoints: string[];
```

Exported entrypoints the operator approved (`storefront`, `cli`, …).

##### extraProcesses?

```ts
extraProcesses?: number;
```

Extra process/thread budget beyond launcher overhead (native).

##### hostEnvReason?

```ts
hostEnvReason?: string;
```

The plugin's `[capabilities.host_env]` reason, from `plugin.toml`.

##### hostFilesReason?

```ts
hostFilesReason?: string;
```

The plugin's `[capabilities.host_files]` reason, from `plugin.toml`.

##### hostFileTargets?

```ts
hostFileTargets?: Record<string, string>;
```

Where the operator points approved `host_file:<path>` paths instead:
manifest path to an absolute path on the computer that runs the plugin.

##### jobs?

```ts
jobs?: string[];
```

Approved `[triggers].jobs` types.

##### manifestDomains?

```ts
manifestDomains?: string[];
```

##### mediaHostsReason?

```ts
mediaHostsReason?: string;
```

The plugin's `[capabilities.media_hosts]` reason, from `plugin.toml`.

##### memoryMib?

```ts
memoryMib?: number;
```

##### metricsBlobs?

```ts
metricsBlobs?: Record<string, string[]>;
```

Blob names each `metrics:<BINDING>` dataset sends as metric attributes.

##### networkMode

```ts
networkMode: string;
```

##### operatorAddedCidrs?

```ts
operatorAddedCidrs?: string[];
```

##### operatorAddedDomains?

```ts
operatorAddedDomains?: string[];
```

##### operatorAddedTcp?

```ts
operatorAddedTcp?: object[];
```

###### host

```ts
host: string;
```

###### ports

```ts
ports: number[];
```

##### operatorDeniedCidrs?

```ts
operatorDeniedCidrs?: string[];
```

##### operatorDeniedDomains?

```ts
operatorDeniedDomains?: string[];
```

##### operatorDeniedTcp?

```ts
operatorDeniedTcp?: object[];
```

###### host

```ts
host: string;
```

###### ports

```ts
ports: number[];
```

##### ownUserAgentHosts?

```ts
ownUserAgentHosts?: string[];
```

Hosts that receive the plugin's own `User-Agent`; every other request
carries the host's. Absent on a grant approved before this permission
existed, which keeps whatever the plugin declares.

##### ownUserAgentReason?

```ts
ownUserAgentReason?: string;
```

The plugin's reason for `ownUserAgentHosts`, from `plugin.toml`.

##### pluginId

```ts
pluginId: string;
```

##### pluginKey?

```ts
pluginKey?: string;
```

##### refusedScopes?

```ts
refusedScopes?: string[];
```

Scopes an Administrator reviewed and turned down.

##### scopes

```ts
scopes: string[];
```

Consent scopes: which events it may receive and send, and whether it
learns who they are about.

##### subrequests?

```ts
subrequests?: number;
```

##### tcp?

```ts
tcp?: object[];
```

###### host

```ts
host: string;
```

###### ports

```ts
ports: number[];
```

***

### PluginInstanceConfig

Instance document as `GET /api/config/plugin-instances/{id}/config` returns it.

#### Properties

##### effective

```ts
effective: Record<string, unknown>;
```

Schema defaults under the stored settings.

##### plugin\_instance\_id

```ts
plugin_instance_id: string;
```

##### plugin\_key

```ts
plugin_key: string;
```

##### revision

```ts
revision: number;
```

##### secret\_refs

```ts
secret_refs: object[];
```

Secret refs (names only).

###### key

```ts
key: string;
```

###### name

```ts
name: string;
```

##### settings

```ts
settings: Record<string, InstanceSettingValue>;
```

Stored settings (operator writes only; defaults are not stored).

***

### PluginInstanceConfigWrite

Body for `PUT /api/config/plugin-instances/{id}/config`.

#### Properties

##### expected\_revision

```ts
expected_revision: number;
```

##### secret\_refs

```ts
secret_refs: object[];
```

###### key

```ts
key: string;
```

###### name

```ts
name: string;
```

##### secrets?

```ts
secrets?: Record<string, string>;
```

Secret values to seal; never echoed back.

##### settings

```ts
settings: Record<string, InstanceSettingValue>;
```

***

### PluginInstanceProvisioned

What a guided setup run stored.

#### Properties

##### plugin\_instance\_id

```ts
plugin_instance_id: string;
```

##### revision

```ts
revision: number;
```

Revision after the write.

##### secret\_refs

```ts
secret_refs: object[];
```

Secret refs now stored (names only).

###### key

```ts
key: string;
```

###### name

```ts
name: string;
```

##### settings

```ts
settings: Record<string, InstanceSettingValue>;
```

Scalar settings now stored.

##### summary

```ts
summary: string[];
```

What the plugin did, one line each.

***

### PluginModelsView

The models a model plugin offers, as the answering node has them.

#### Properties

##### chosen

```ts
chosen: string;
```

The model the setting names now.

##### memory\_ceiling\_bytes

```ts
memory_ceiling_bytes: number;
```

Memory the plugin may use on this node, in bytes.

##### models

```ts
models: OfferedModelView[];
```

Every offered model, ascending by id.

##### setting

```ts
setting: string;
```

Key of the instance setting that chooses the model.

***

### PluginPlacementView

Scheduler placement of a plugin instance: the operator's intent and the
last scheduler pass's result.

#### Properties

##### constraints

```ts
constraints: string[];
```

Label constraints (`nas`, `zone=eu`, `!slow`, `host=<id>`).

##### detail

```ts
detail: string;
```

Why fewer than requested are placed; empty when satisfied.

##### placed

```ts
placed: number;
```

Replicas the last scheduler pass placed.

##### replicas

```ts
replicas: number | "all";
```

Nodes that should run the instance: a count (0 stops every replica) or
`"all"` (every live, schedulable host with budget room).

##### revision

```ts
revision: number;
```

Compare-and-swap revision of the intent.

##### scheduled\_at

```ts
scheduled_at: string;
```

##### updated\_at

```ts
updated_at: string;
```

***

### PluginSettingChoice

Select option for a plugin setting.

#### Properties

##### label

```ts
label: string;
```

##### value

```ts
value: string;
```

***

### PluginSettingColumn

One column of a `table` setting: the record field each row fills.

#### Properties

##### choices?

```ts
choices?: PluginSettingChoice[];
```

Dropdown values of an `enum` column.

##### default?

```ts
default?: string;
```

String form of the value a new row starts with.

##### key

```ts
key: string;
```

Field name in each row object.

##### label

```ts
label: string;
```

Column heading.

##### required?

```ts
required?: boolean;
```

True when every row must have a value in this column.

##### value\_type

```ts
value_type: "string" | "number" | "boolean";
```

***

### PluginSettingDestination

One network setting's destination on one plugin instance.

#### Properties

##### destination?

```ts
destination?: string;
```

`scheme://host:port` for a fetch, `host:port` for TCP; absent when unset or invalid.

##### error?

```ts
error?: string;
```

Why the value names no destination, when `state` is `invalid`.

##### instanceId?

```ts
instanceId?: string;
```

The instance whose settings name it; absent while the plugin has no instance.

##### label

```ts
label: string;
```

The setting's label.

##### network

```ts
network: "fetch" | "tcp";
```

`fetch` (HTTP requests) or `tcp` (a raw socket).

##### scope?

```ts
scope?: SettingDestinationScope;
```

`name` may resolve to a local-network address for this name only;
`localAddress` is exactly that one local-network address; `restricted`
(loopback, link-local, `localhost`) also needs an address grant.

##### setting

```ts
setting: string;
```

The setting key the grant is stored under.

##### state

```ts
state: "pending" | "approved" | "unset" | "invalid";
```

Approval state of the destination.

##### tls?

```ts
tls?: boolean;
```

True for an `https` fetch; false trusts the network's DNS answer.

***

### PluginSettingDestinationApproval

A setting destination the operator approves, as the consent response shows it.

#### Properties

##### destination

```ts
destination: string;
```

The destination exactly as `PluginSettingDestination.destination` shows it.

##### setting

```ts
setting: string;
```

The setting key.

***

### PluginSettingOption

Editable plugin setting descriptor from the settings API.

For a plugin instance group the key is the bare `[[settings]]` key from the
plugin's manifest and `value` is the effective value (document over schema
default). A `secret` option never carries its value.

#### Properties

##### choices?

```ts
choices?: PluginSettingChoice[];
```

##### columns?

```ts
columns?: PluginSettingColumn[];
```

Columns of a `table` setting, in display order.

##### key

```ts
key: string;
```

##### label

```ts
label: string;
```

##### secret?

```ts
secret?: boolean;
```

True for a `secret` setting; `value` is always empty.

##### secret\_set?

```ts
secret_set?: boolean;
```

For a secret setting, whether a sealed value is stored for the instance.

##### value

```ts
value: string;
```

String form of the value; for a `table` setting, the rows as JSON text.

##### value\_type

```ts
value_type: "string" | "number" | "boolean" | "table" | "secret";
```

***

### PluginSettingsGroup

Settings group for one plugin instance, or for a bootstrap database adapter.

#### Properties

##### config\_revision?

```ts
config_revision?: number;
```

Instance document revision for compare-and-swap writes.

##### deliverability\_check?

```ts
deliverability_check?: boolean;
```

True when the plugin is a notifier that can check its own deliverability.

##### deployment?

```ts
deployment?: PluginDeploymentView;
```

This node's deployment of the instance, when one exists.

##### description?

```ts
description?: string;
```

What the plugin is for, from its installed manifest.

##### display\_name?

```ts
display_name?: string;
```

Operator-facing instance name, when set.

##### entrypoints?

```ts
entrypoints?: string[];
```

What it provides, as entrypoint wire names (`storefront`, `notifier`, …).

##### family

```ts
family: string;
```

Handler family (`source`, `integration`, `output`, `database`).

##### id

```ts
id: string;
```

##### is\_default?

```ts
is_default?: boolean;
```

True when a bare plugin key or alias routes to this instance.

##### logo?

```ts
logo?: string;
```

Same-origin logo for Settings list rows (embedded, or a copy of the remote logo).

##### models?

```ts
models?: PluginModelsView;
```

The models a model plugin offers, as this node has them; absent for other plugins.

##### name?

```ts
name?: string;
```

The plugin's own name from its manifest; absent when it is not on this node.

##### placement?

```ts
placement?: PluginPlacementView;
```

Scheduler placement; absent when the instance is managed by hand.

##### plugin\_instance\_id?

```ts
plugin_instance_id?: string;
```

Instance this group edits; absent for a `config.toml`-backed database adapter.

##### plugin\_key?

```ts
plugin_key?: string;
```

Provenance-qualified PluginKey when this row came from a discovered install.

##### present\_on?

```ts
present_on?: string[];
```

Nodes whose deployment of the instance is `present`.

##### provenance?

```ts
provenance?: string;
```

Host-evaluated provenance (`platform_bundled`, `verified_staged`, `installed`, …).

##### settings

```ts
settings: PluginSettingOption[];
```

##### storage\_sync?

```ts
storage_sync?: StorageSyncView;
```

How a storage destination follows outside changes; absent until its first sync pass.

##### version?

```ts
version?: string;
```

The installed version; absent when the plugin is not on this node.

***

### PortalBrand

Storefront brand colors and logo URL for Accounts UI.

#### Properties

##### accent

```ts
accent: string;
```

##### bg

```ts
bg: string;
```

##### fg

```ts
fg: string;
```

##### logo

```ts
logo: string;
```

***

### PortalConnection

Linked store account for the current portal user.

#### Properties

##### account\_id

```ts
account_id: string;
```

##### brand?

```ts
brand?: PortalBrand;
```

##### connection\_status

```ts
connection_status: string;
```

##### label

```ts
label: string | null;
```

##### pace

```ts
pace: PortalPace;
```

How fast Bookclerk downloads from this account when it starts the downloads itself.

##### permissions

```ts
permissions: PortalConnectionPermission[];
```

Outside services a download from the account needed, each with its owner's answer.

##### personal\_sync?

```ts
personal_sync?: PortalPersonalSync;
```

The patron's own state that syncs with this account; absent when its store syncs none.

##### plugin\_key

```ts
plugin_key: string;
```

Provenance-qualified PluginKey that owns the account.

##### scan

```ts
scan: PortalScan;
```

How the account is checked for new books.

##### source

```ts
source: string;
```

##### source\_enabled

```ts
source_enabled: boolean;
```

***

### PortalConnectionPermission

Whether a store's plugin may use one outside service with a store account.

#### Properties

##### answer

```ts
answer: "asked" | "allowed" | "refused";
```

`asked` until the account's owner answers; nothing is sent unless `allowed`.

##### description

```ts
description: string;
```

The plugin's own account of what the service gets and why.

##### permission

```ts
permission: string;
```

Key of the permission in the plugin's manifest; names it in the answering route.

##### question

```ts
question: string;
```

Id of this question, sent back with the answer; new when the service changes.

##### service

```ts
service: string;
```

Plain name or host of the outside service.

##### title

```ts
title: string;
```

The plugin's own short name for what it asks for.

***

### PortalConnections

`GET /api/portal/connections`.

#### Properties

##### connections

```ts
connections: PortalConnection[];
```

The user's linked store accounts.

##### signing\_in

```ts
signing_in: string[];
```

Ids of the stores the user has a browser sign-in open for. One leaves the
list when its sign-in ends, and its account is in `connections` by then.

***

### PortalInfo

Linked portal identity attached to a user session.

#### Properties

##### external\_user\_id

```ts
external_user_id: string;
```

##### identity\_id

```ts
identity_id: number;
```

##### label

```ts
label: string | null;
```

##### provider

```ts
provider: string;
```

***

### PortalMe

Portal identity from `/api/portal/me`.

#### Properties

##### external\_user\_id

```ts
external_user_id: string;
```

##### label

```ts
label: string | null;
```

##### provider

```ts
provider: string;
```

***

### PortalPace

A store account's download pace from `/api/portal/connections`: the limits
in force for downloads Bookclerk starts itself (auto-acquire, upgrades,
requests from other libraries). Downloads a person starts are counted but
never held.

#### Properties

##### cooldown\_until

```ts
cooldown_until: string | null;
```

End of the store's cool-down (RFC 3339), when one is running.

##### custom\_downloads\_per\_day

```ts
custom_downloads_per_day: number | null;
```

The custom daily budget, when `mode` is `custom`.

##### custom\_min\_gap\_seconds

```ts
custom_min_gap_seconds: number | null;
```

The custom gap, when `mode` is `custom`.

##### downloads\_last\_day

```ts
downloads_last_day: number;
```

Downloads from this account in the last 24 hours.

##### downloads\_per\_day

```ts
downloads_per_day: number | null;
```

Downloads allowed in any rolling 24 hours; `null` for no daily budget.

##### min\_gap\_seconds

```ts
min_gap_seconds: number;
```

Seconds between two downloads.

##### mode

```ts
mode: PortalPaceMode;
```

`default` (the store's pace), `custom` or `unlimited`.

##### next\_automatic\_at

```ts
next_automatic_at: string | null;
```

When the next automatic download may start (RFC 3339); `null` for now.

##### store\_downloads\_per\_day

```ts
store_downloads_per_day: number | null;
```

The store's declared daily budget; `null` when none or its plugin isn't deployed here.

##### store\_min\_gap\_seconds

```ts
store_min_gap_seconds: number | null;
```

The store's declared gap; `null` when its plugin isn't deployed here.

***

### PortalPaceChange

Body of [portalSetConnectionPace](#portalsetconnectionpace).

#### Properties

##### clear\_cooldown?

```ts
clear_cooldown?: boolean;
```

Also end a cool-down the store asked for.

##### downloads\_per\_day?

```ts
downloads_per_day?: number;
```

Custom downloads per rolling 24 hours (1 to 10000); `custom` only.

##### min\_gap\_seconds?

```ts
min_gap_seconds?: number;
```

Custom seconds between downloads (0 to 86400); `custom` only.

##### mode?

```ts
mode?: PortalPaceMode;
```

`default`, `custom` or `unlimited`. Leave it out to only end the
cool-down (with `clear_cooldown: true`) and keep the stored pace.

***

### PortalPersonalSync

Whether a patron's listening position, finished flags, ratings and reviews
sync with one store account.

#### Properties

##### enabled

```ts
enabled: boolean;
```

Whether the sync runs.

##### last\_error

```ts
last_error: string | null;
```

Why the last sync failed, when it did.

##### pulled\_at

```ts
pulled_at: string | null;
```

When the last pull finished (RFC 3339).

##### pushed\_at

```ts
pushed_at: string | null;
```

When the last push finished (RFC 3339).

##### reads

```ts
reads: PersonalSyncField[];
```

Fields read from the store.

##### writes

```ts
writes: PersonalSyncField[];
```

Fields written to the store (a review only when ticked to post).

***

### PortalScan

How a store account is checked for new books.

#### Properties

##### checked\_at?

```ts
checked_at?: string | null;
```

When a scan last read the account (RFC 3339); absent before the first one.

##### enabled

```ts
enabled: boolean;
```

Whether scheduled scans include the account.

##### title\_count

```ts
title_count: number;
```

Titles the library holds through the account.

***

### PortalSource

Connectable storefront advertised by `/api/portal/sources`.

#### Properties

##### auth

```ts
auth: string;
```

##### brand

```ts
brand: PortalBrand;
```

##### id

```ts
id: string;
```

##### name

```ts
name: string;
```

##### open\_titles?

```ts
open_titles?: boolean;
```

Whether its titles are free and need no sign-in, so any of them can be
added with [takeFreeTitle](#takefreetitle). Absent from an older server.

***

### PriceHistory

What a title cost at the stores since the library first saw a price.

#### Properties

##### stores

```ts
stores: StorePriceHistory[];
```

One history per store that has one.

***

### PricePeriod

A stretch of time in which a store's price stayed the same.

#### Properties

##### from

```ts
from: string;
```

When the store was first seen asking this, as an ISO 8601 time.

##### price\_cents

```ts
price_cents: number;
```

Price in minor units of the store's currency; 0 is free.

##### price\_label

```ts
price_label: string;
```

The price as text.

##### regular\_price\_cents?

```ts
regular_price_cents?: number;
```

The usual price while this was a sale, in minor units.

##### regular\_price\_label?

```ts
regular_price_label?: string;
```

The usual price as text.

##### until

```ts
until: string;
```

When it was last seen asking this.

***

### ProvisioningView

A plugin's guided setup (`[provisioning]` in its `plugin.toml`), as
`GET /api/config/plugin-instances/{id}/provisioning` returns it.

#### Properties

##### deprovision

```ts
deprovision: boolean;
```

Whether the plugin removes what it created before the instance goes.

##### grants

```ts
grants: string[];
```

Grants the plugin accepts (`api_token`).

##### inputs

```ts
inputs: string[];
```

Setting keys the screen asks for before running.

##### outputs

```ts
outputs: string[];
```

Setting keys the plugin may write back.

##### provider

```ts
provider: string;
```

The provider the grant is for, lowercase (`cloudflare`).

##### token\_permissions

```ts
token_permissions: string[];
```

Permissions a pasted token needs, one line each.

##### token\_url?

```ts
token_url?: string | null;
```

Where the operator creates a token at the provider.

***

### PurchaseHint

Live or seeded storefront price / buy URL for a title.

#### Properties

##### credit\_price?

```ts
credit_price?: number | null;
```

Price in the store's own membership credits.

##### credits\_accepted?

```ts
credits_accepted?: boolean | null;
```

Whether the store takes credits for it; absent when it doesn't say.

##### currency?

```ts
currency?: string | null;
```

##### list\_price\_cents?

```ts
list_price_cents?: number | null;
```

##### list\_price\_label?

```ts
list_price_label?: string | null;
```

##### member\_price\_cents?

```ts
member_price_cents?: number | null;
```

##### member\_price\_label?

```ts
member_price_label?: string | null;
```

##### price\_cents?

```ts
price_cents?: number | null;
```

##### price\_label?

```ts
price_label?: string | null;
```

##### priced\_at?

```ts
priced_at?: string | null;
```

When the store quoted these prices, as an ISO 8601 time.

##### product\_id

```ts
product_id: string;
```

##### regular\_price\_cents?

```ts
regular_price_cents?: number | null;
```

The usual price while the store has it on sale, in minor units.

##### regular\_price\_label?

```ts
regular_price_label?: string | null;
```

The usual price as text.

##### sale\_ends\_at?

```ts
sale_ends_at?: string | null;
```

When the sale ends, as an ISO 8601 time; absent when the store doesn't say.

##### source

```ts
source: string;
```

##### title

```ts
title: string | null;
```

##### url

```ts
url: string | null;
```

***

### PurchaseHintsQuery

Query used to resolve purchase hints for a title.

#### Properties

##### asin?

```ts
asin?: string | null;
```

##### authors?

```ts
authors?: string | null;
```

##### candidate\_product\_id?

```ts
candidate_product_id?: string | null;
```

##### candidate\_source?

```ts
candidate_source?: string | null;
```

##### isbn?

```ts
isbn?: string | null;
```

##### region?

```ts
region?: string;
```

##### store\_editions?

```ts
store_editions?: StoreEdition[];
```

##### title

```ts
title: string;
```

***

### PurchaseHintsResponse

Purchase hint list plus optional best pick.

#### Properties

##### best

```ts
best: PurchaseHint | null;
```

##### hints

```ts
hints: PurchaseHint[];
```

##### incomplete?

```ts
incomplete?: boolean;
```

True while some store has not answered: the hints are good to show, but
a cheaper one may be missing. Asking again asks only those stores.

##### member\_stores?

```ts
member_stores?: string[];
```

Stores among the hints the caller has an account at, in lower case: a
member price is theirs only there. Absent when there are none.

##### unanswered?

```ts
unanswered?: string[];
```

The ids of those stores. Absent when every store answered.

***

### QueueWisher

Person who has a title on an open wishlist (global queue avatars).

#### Properties

##### avatar\_source?

```ts
avatar_source?: string | null;
```

Explicit picture choice (`auto` / `monogram` / `gravatar` / `upload` / `sso:{id}`).

##### display\_name?

```ts
display_name?: string | null;
```

Display name, identity label, or Operator.

##### gravatar\_hash?

```ts
gravatar_hash?: string | null;
```

SHA-256 hex of the contact email for Gravatar.

##### has\_avatar?

```ts
has_avatar?: boolean;
```

True when an uploaded avatar file exists.

##### identity\_id?

```ts
identity_id?: number | null;
```

Portal identity that created the wish.

##### login\_name?

```ts
login_name?: string | null;
```

Local login name when set.

##### operator?

```ts
operator?: boolean;
```

True when the wish came from the operator token.

##### picture\_path?

```ts
picture_path?: string | null;
```

Same-origin 128 px copy of `picture_url`, when the server signed one.

##### picture\_url?

```ts
picture_url?: string | null;
```

HTTPS picture from the wishing identity, when any; never loaded directly.

##### user\_id?

```ts
user_id?: number | null;
```

First-party user id when the portal identity is linked.

***

### Recommendation

Discover shelf recommendation item.

#### Properties

##### asin

```ts
asin: string | null;
```

##### authors

```ts
authors: string | null;
```

##### available\_through?

```ts
available_through?: BranchAvailability[];
```

Branches of this library that currently list this title.

##### candidate\_product\_id

```ts
candidate_product_id: string | null;
```

##### candidate\_source

```ts
candidate_source: string | null;
```

##### categories?

```ts
categories?: string[];
```

Stable shelf-kind tags (`finish_series`, `author`, `requests`, …).

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

##### cover\_url?

```ts
cover_url?: string | null;
```

##### description?

```ts
description?: string | null;
```

##### from\_request

```ts
from_request: boolean;
```

##### genres?

```ts
genres?: string | null;
```

##### isbn

```ts
isbn: string | null;
```

##### language?

```ts
language?: string | null;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### narrators

```ts
narrators: string | null;
```

##### own\_track\_only?

```ts
own_track_only?: boolean;
```

For a card from a request-queue entry, as on [GlobalQueueEntry](#globalqueueentry).

##### published\_at?

```ts
published_at?: string | null;
```

##### publisher?

```ts
publisher?: string | null;
```

##### purchase\_hints

```ts
purchase_hints: PurchaseHint[];
```

##### reasons

```ts
reasons: string[];
```

##### recording?

```ts
recording?: RecordingTrack | null;
```

For a card from a request-queue entry, the kind of recording the entry's
wishes name; absent for a store card and for wishes for any recording.

##### request\_uuid

```ts
request_uuid: string | null;
```

##### score

```ts
score: number;
```

##### seed\_categories?

```ts
seed_categories?: string | null;
```

##### seed\_title?

```ts
seed_title?: string | null;
```

Title of the book or wish the storefront was asked about to find this card.

##### series

```ts
series: string | null;
```

##### series\_index

```ts
series_index: string | null;
```

##### starter\_genre?

```ts
starter_genre?: string | null;
```

Starter genre this card was browsed from while the taste was thin.

##### store\_editions?

```ts
store_editions?: StoreEdition[];
```

##### subtitle?

```ts
subtitle?: string | null;
```

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

##### title

```ts
title: string;
```

##### wish\_count?

```ts
wish_count?: number;
```

Distinct wisher count (may exceed `wishers.length`).

##### wishers?

```ts
wishers?: QueueWisher[];
```

People who have this title on an open wishlist.

##### work\_id

```ts
work_id: string | null;
```

##### work\_key?

```ts
work_key?: string;
```

Stable bibliographic key (`isbn:` / `asin:` / `soft:`…).

***

### RecordingCount

One kind of recording of a work, with how many there are of it.

#### Properties

##### count

```ts
count: number;
```

Recordings of the kind the library has or a store sells.

##### held

```ts
held: boolean;
```

Whether the library has one of them.

##### other\_language

```ts
other_language: boolean;
```

Whether it is in a language the viewer does not read.

##### recording

```ts
recording: RecordingTrack;
```

The kind, whether it is abridged, and its language.

***

### RecordingTrack

One kind of recording of a work: its expression kind, whether it is
abridged and its language. Its key is `recordingKey` in `recording.ts`.

#### Properties

##### abridged

```ts
abridged: boolean;
```

True for an abridged recording.

##### kind

```ts
kind: "text" | "narration" | "dramatisation" | "original_audio" | "graphic";
```

How the recording realises the work.

##### language?

```ts
language?: string | null;
```

Language code (`en`); absent when no store said.

***

### RecoveryPolicy

The library's delayed self-recovery waits, in days; 0 means off.

#### Properties

##### administrator\_delay\_days

```ts
administrator_delay_days: number;
```

Days for Administrators and Owners.

##### member\_delay\_days

```ts
member_delay_days: number;
```

Days for Members.

***

### RemoteApprovalBody

Body of an approval: the reviewed request and what of it to leave out.
An approval can only narrow the request, never widen it.

#### Properties

##### deny\_bindings?

```ts
deny_bindings?: string[];
```

Host bindings to remove (`secrets`, `oauth`, `kv`, …).

##### deny\_domains?

```ts
deny_domains?: string[];
```

Outbound domain patterns to remove from the grant.

##### deny\_network?

```ts
deny_network?: boolean;
```

True turns outbound network off altogether (no domains, TCP or CIDRs).

##### deny\_own\_user\_agent\_hosts?

```ts
deny_own_user_agent_hosts?: string[];
```

Requested hosts refused the plugin's own User-Agent; they get Bookclerk's agent.

##### deny\_scopes?

```ts
deny_scopes?: string[];
```

Consent scopes to refuse; never one the plugin needs. Left out, the ones
refused in the last approval stay refused.

##### library\_id

```ts
library_id: string;
```

Library of the request.

##### plugin\_key

```ts
plugin_key: string;
```

Plugin key of the request.

##### request\_digest

```ts
request_digest: string;
```

The `request_digest` reviewed; refused when the recorded request is another one.

***

### RemoteConsentView

One owner plugin's request to run on this host, and this host's answer.

#### Properties

##### approved\_at

```ts
approved_at: string | null;
```

RFC 3339 time of the approval, if approved.

##### approved\_by

```ts
approved_by: string | null;
```

Who approved: the operator's audit identity, or `platform` for an automatic approval.

##### approved\_version

```ts
approved_version: string | null;
```

Version this host approved, if any.

##### grant

```ts
grant: RemoteGrantView | null;
```

What this host granted (the request, narrowed), if approved.

##### library\_id

```ts
library_id: string;
```

Library that asks; matches a [LibraryLinkView.library\_id](#library_id).

##### pending?

```ts
pending?: string[];
```

What the current request asks for beyond the request this host approved,
as the lines the CLI prints; empty when nothing was approved yet.

##### plugin\_key

```ts
plugin_key: string;
```

Canonical plugin key the request is for.

##### request\_digest

```ts
request_digest: string;
```

Digest of the whole request (version, grant, archive); approve by it.

##### requested\_artifact?

```ts
requested_artifact?: object;
```

The archive this host would fetch for that version (hex SHA-256 digests).

###### archive\_sha256

```ts
archive_sha256: string;
```

Digest of the archive file.

###### payload\_root\_sha256

```ts
payload_root_sha256: string;
```

Digest of the unpacked payload tree.

###### url

```ts
url: string;
```

`blob:` (served by the owner) or `https:` archive URL.

##### requested\_grant

```ts
requested_grant: RemoteGrantView | null;
```

What that version asks for; `null` when the stored request does not parse.

##### requested\_scopes?

```ts
requested_scopes?: ConsentScope[];
```

What the request's consent scopes mean, one row per scope.

##### requested\_version

```ts
requested_version: string;
```

Version the owner now asks to run.

##### revoked\_at?

```ts
revoked_at?: string | null;
```

RFC 3339 time this host's operator revoked it; a revoke holds until approved again.

##### state

```ts
state: RemoteConsentState;
```

Whether the guest may run here now, or what it waits on.

##### updated\_at?

```ts
updated_at?: string;
```

RFC 3339 time the row last changed.

***

### RemoteGrantView

The parts of a plugin grant the consent screen shows. Every field is
optional because the screen renders whatever the host sent; a missing set
means the grant asks for none of it, and a missing or `null` limit leaves
that limit to the version's manifest.

#### Properties

##### addressCidrs?

```ts
addressCidrs?: string[];
```

CIDR ranges beyond the public Internet (private or local addresses).

##### allowUndeclaredPublicRedirects?

```ts
allowUndeclaredPublicRedirects?: boolean;
```

Follow a redirect to a public host it did not declare.

##### bindings?

```ts
bindings?: string[];
```

Host bindings (`config`, `secrets`, `kv`, …).

##### compatibilityFlags?

```ts
compatibilityFlags?: string[];
```

workerd compatibility flags the isolate runs with.

##### cpuMs?

```ts
cpuMs?: number | null;
```

workerd CPU budget per request, in milliseconds.

##### cpuRatePercent?

```ts
cpuRatePercent?: number | null;
```

CPU rate as a percent of one logical CPU (above 100 asks for more than one core).

##### diskMib?

```ts
diskMib?: number | null;
```

Disk budget in MiB for each of its `data/` and `tmp/` directories.

##### domains?

```ts
domains?: string[];
```

Outbound domain patterns the guest may dial first (redirect hops aside).

##### entrypoints?

```ts
entrypoints?: string[];
```

Named entrypoints it exports (`storefront`, `storage`, `cli`, …).

##### extraProcesses?

```ts
extraProcesses?: number | null;
```

Processes or threads allowed beyond the launcher's own (native guests).

##### hostEnvReason?

```ts
hostEnvReason?: string | null;
```

The plugin's `[capabilities.host_env]` reason.

##### hostFilesReason?

```ts
hostFilesReason?: string | null;
```

The plugin's `[capabilities.host_files]` reason.

##### jobs?

```ts
jobs?: string[];
```

`[triggers].jobs` types it may handle.

##### mediaHostsReason?

```ts
mediaHostsReason?: string | null;
```

The plugin's `[capabilities.media_hosts]` reason.

##### memoryMib?

```ts
memoryMib?: number | null;
```

Memory ceiling in MiB.

##### metricsBlobs?

```ts
metricsBlobs?: Record<string, string[]> | null;
```

Blob names each `metrics:<BINDING>` dataset sends as metric attributes.

##### networkMode?

```ts
networkMode?: string;
```

`deny` (no egress) or `outbound`; anything else is treated as `deny`.

##### ownUserAgentHosts?

```ts
ownUserAgentHosts?: string[] | null;
```

Hosts that receive the plugin's own `User-Agent` instead of the host's.

##### ownUserAgentReason?

```ts
ownUserAgentReason?: string | null;
```

The plugin's reason for `ownUserAgentHosts`.

##### pluginId?

```ts
pluginId?: string;
```

Display alias from `plugin.toml` (not security authoritative).

##### scopes?

```ts
scopes?: string[];
```

Consent scopes: which events it receives and sends, and whether by name.

##### subrequests?

```ts
subrequests?: number | null;
```

workerd outbound fetch (subrequest) budget per request.

##### tcp?

```ts
tcp?: object[];
```

Raw TCP destinations: a host and the ports allowed on it.

###### host

```ts
host: string;
```

###### ports

```ts
ports: number[];
```

***

### ResetLinkState

What a working password-reset link needs to finish.

#### Properties

##### recovery\_code

```ts
recovery_code: boolean;
```

Whether a recovery code may stand in for that factor.

##### recovery\_delay\_days

```ts
recovery_delay_days: number | null;
```

For an account with a second factor: the days a recovery started from
this link waits before it completes on its own, or `null` when only an
administrator's approval completes it.

##### second\_factor

```ts
second_factor: ResetFactor;
```

The second factor finishing the reset asks for.

***

### ScopeRule

One rule of a patron scope.

#### Properties

##### effect

```ts
effect: RuleEffect;
```

Include or exclude.

##### field

```ts
field: ScopeField;
```

The field the rule matches.

##### value

```ts
value: string;
```

One value of the field, compared without case.

***

### SeriesEntry

One entry of a series page, in reading order.

#### Properties

##### card?

```ts
card?: Recommendation;
```

The store card, when the library does not hold it.

##### held?

```ts
held?: WorkSummary;
```

The work as the Library lists it, when the library holds it.

##### position?

```ts
position?: string;
```

Position in the series, as the store gave it.

##### wished

```ts
wished: boolean;
```

True when the caller has an open wish for the work.

##### work\_id

```ts
work_id: string;
```

The entry's work.

***

### SeriesPage

`GET /api/series/{id}`.

#### Properties

##### authors

```ts
authors: EntityLink[];
```

The series' authors, most books first.

##### books

```ts
books: number;
```

How many books the series has in the shown track. Copies of one book
count once, so it can be less than `entries` lists. A box set is none,
unless the series is sold only in box sets; the books only a held one
contains count. A book that is not out yet is none until the library
holds it. The statistics count the same way.

##### entries

```ts
entries: SeriesEntry[];
```

The entries the caller may see in the shown track, in reading order.

##### follow?

```ts
follow?: Follow;
```

The caller's follow of the series; absent when they don't follow it.

##### held

```ts
held: number;
```

How many of `books` the library holds (in the shown track).

##### id

```ts
id: string;
```

The series' id (the one it merged into, for a retired id).

##### missing?

```ts
missing?: MissingPrice;
```

What the missing entries cost, when any has a price the caller may see.

##### name

```ts
name: string;
```

Display name.

##### narrators

```ts
narrators: EntityLink[];
```

Who reads its books, most books first.

##### store

```ts
store: EntityStoreText;
```

What a store says about it.

##### taste\_match?

```ts
taste_match?: number;
```

The average match of its books with the viewer's taste, 0 to 100;
absent when fewer than two are known.

##### track?

```ts
track?: string;
```

The `key` of the track `entries` show; absent when there is none.

##### tracks

```ts
tracks: SeriesTrack[];
```

The kinds of recording the series exists in, one per tab.

***

### SeriesTrack

One kind of recording a series exists in (a series page tab).

#### Properties

##### entries

```ts
entries: number;
```

How many books the series has in this kind, counted as the page's `books`.

##### held

```ts
held: number;
```

How many of those the library holds in this kind.

##### key

```ts
key: string;
```

Pass to [fetchSeriesPage](#fetchseriespage) to open the page on this recording.

##### recording

```ts
recording: RecordingTrack;
```

The kind of recording.

***

### SeriesWishResult

What `POST /api/series/{id}/wish` did.

#### Properties

##### follow

```ts
follow: Follow;
```

The follow that keeps wishing for new entries.

##### wished

```ts
wished: number;
```

Wishes it made for entries the library lacks.

***

### SettingsResponse

Flat config map plus per-plugin setting groups.

#### Properties

##### effective?

```ts
effective?: Record<string, string>;
```

##### host\_cpu\_cores\_max?

```ts
host_cpu_cores_max?: number;
```

Host max jail CPU in cores (2 d.p.; equals logical CPU count).

##### jail\_cpu\_cores?

```ts
jail_cpu_cores?: number | null;
```

Optional global per-jail CPU ceiling in cores.

##### output\_example?

```ts
output_example?: OutputExample;
```

Where a sample book would be saved under those `output.*` values; absent with them.

##### output\_revision?

```ts
output_revision?: number;
```

`core.output` document revision the `output.*` values were read from; send it
as `expected_output_revision`. `effective["output.revision"]` is the revision
this host has applied, which can lag the document. Absent when the server
could not read `core.output`; the `output.*` values are then missing too and
must not be edited.

##### plugins

```ts
plugins: PluginSettingsGroup[];
```

##### settings

```ts
settings: Record<string, string>;
```

***

### SettingsUpdate

One config key/value pair for `PATCH /api/settings`.

#### Properties

##### key

```ts
key: string;
```

##### value

```ts
value: string;
```

***

### SharedLabel

A genre or theme the books of a page share.

#### Properties

##### id?

```ts
id?: string;
```

Genre id, as the Library's genre filter takes it; absent for a theme.

##### label

```ts
label: string;
```

The words to show.

##### work\_ids

```ts
work_ids: string[];
```

The page's books that carry it.

***

### ShelfKindInfo

Shelf kind id/label for preference toggles.

#### Properties

##### id

```ts
id: string;
```

##### label

```ts
label: string;
```

***

### SimilarCover

One book of a similar series or person, for its cover.

#### Properties

##### cover\_path?

```ts
cover_path?: string;
```

Same-origin path of its cover; absent without one.

##### title

```ts
title: string;
```

Its title.

##### work\_id

```ts
work_id: string;
```

The book's work.

***

### SimilarEntities

What a series or person is known for, and the ones most like it.

#### Properties

##### known\_for

```ts
known_for: object;
```

The genres and themes its books share, best first.

###### genres

```ts
genres: SharedLabel[];
```

###### themes

```ts
themes: SharedLabel[];
```

##### pending

```ts
pending: boolean;
```

Whether asking again in a few seconds may list more.

##### role?

```ts
role?: PersonRole;
```

What a person is compared as: the role with more of their books. Absent for a series.

##### similar

```ts
similar: SimilarEntity[];
```

The most alike, closest first.

##### state

```ts
state: "ready" | "no_model" | "embedding";
```

`ready` when `similar` was looked up; otherwise why it is empty.

***

### SimilarEntity

A series or person like the one a page is about.

#### Extends

- [`EntityLink`](#entitylink)

#### Properties

##### authors

```ts
authors: EntityLink[];
```

A series' authors; empty for a person.

##### books

```ts
books: number;
```

Its books the caller may see, in the library and at the stores.

##### covers

```ts
covers: SimilarCover[];
```

Up to five of its books for their covers.

##### held

```ts
held: number;
```

How many of those the library holds.

##### id

```ts
id: string;
```

The library's id for the series or person.

###### Inherited from

[`EntityLink`](#entitylink).[`id`](#id-5)

##### image\_path?

```ts
image_path?: string;
```

Same-origin path of a person's picture; absent for a series.

##### name

```ts
name: string;
```

Display name.

###### Inherited from

[`EntityLink`](#entitylink).[`name`](#name-1)

##### shared

```ts
shared: string[];
```

Genres and themes both share, at most three.

##### taste\_match?

```ts
taste_match?: number;
```

The average match of its books with the viewer's taste, 0 to 100;
absent when fewer than two are known.

***

### SimilarWorks

What `GET /api/library/works/{id}/similar` reports.

#### Properties

##### state

```ts
state: MeaningState;
```

`ready` when `works` was looked up; otherwise why it is empty.

##### works

```ts
works: WorkSummary[];
```

The held works most like the one asked about, most alike first.

***

### StatusResponse

Aggregate library counters from `/api/status`.

#### Properties

##### accounts

```ts
accounts: number;
```

##### acquired

```ts
acquired: number;
```

##### active\_scans

```ts
active_scans: number;
```

Store scans waiting or running.

##### books

```ts
books: number;
```

##### error

```ts
error: number;
```

##### events?

```ts
events?: EventQueueStatus;
```

##### failed\_jobs

```ts
failed_jobs: number;
```

Failed scans and downloads nothing has made up for since.

##### in\_progress

```ts
in_progress: number;
```

##### listen

```ts
listen: string;
```

##### pending

```ts
pending: number;
```

##### storage\_backend

```ts
storage_backend: string;
```

***

### StorageSyncView

How a destination notices changes made outside Bookclerk: its change feed
and its scheduled listings.

#### Properties

##### feed\_checked\_at?

```ts
feed_checked_at?: string;
```

RFC 3339 time the feed was last read.

##### feed\_error?

```ts
feed_error?: string;
```

The last feed failure.

##### feed\_state

```ts
feed_state: "off" | "healthy" | "gap" | "failing";
```

`off` (listings alone), `healthy`, `gap` (a listing runs at once) or `failing`.

##### listed\_at?

```ts
listed_at?: string;
```

RFC 3339 time the last listing finished.

##### listing\_error?

```ts
listing_error?: string;
```

Why the last listing failed or its removals were held back.

##### listing\_in\_progress

```ts
listing_in_progress: boolean;
```

True while a listing is in progress.

##### next\_listing\_at?

```ts
next_listing_at?: string;
```

RFC 3339 time the next scheduled listing is due.

##### objects

```ts
objects: number;
```

Files the destination held after the last listing or feed page.

***

### StoredCopy

One copy of an edition at one destination.

#### Properties

##### bitrate\_kbps

```ts
bitrate_kbps: number | null;
```

Average audio bitrate in kilobits per second, once measured.

##### destination

```ts
destination: string;
```

The destination that holds it.

##### edition\_id

```ts
edition_id: string;
```

The edition it is a copy of.

##### format

```ts
format: string | null;
```

Its format (`m4b`, `mp3`, …); `null` for audio the library can't name.

##### language

```ts
language: string | null;
```

The language of a copy made once per language.

##### quality

```ts
quality: string | null;
```

Its quality (`original`, `64k`, …); `null` exactly when `format` is.

##### source\_store

```ts
source_store: string | null;
```

The store the audio was downloaded from, when known.

##### storage\_key

```ts
storage_key: string | null;
```

Where its main audio file is on the destination.

##### supplied\_by

```ts
supplied_by: CopySupplier | null;
```

The branch it came from; `null` when this library downloaded it.

##### written\_at

```ts
written_at: string | null;
```

When the main audio file was last written (RFC 3339).

***

### StoreEdition

Storefront product identity for a catalog work.

#### Properties

##### product\_id

```ts
product_id: string;
```

##### source

```ts
source: string;
```

***

### StoreGenres

The genre labels one source gave a work, as stored.

#### Properties

##### labels

```ts
labels: string[];
```

Each label path, its pieces joined with " > ".

##### plugin\_key?

```ts
plugin_key?: string | null;
```

The storefront plugin of the listing; absent for the work's own metadata.

##### store?

```ts
store?: string | null;
```

The id of the deployed storefront whose plugin this is, when one is deployed here.

***

### StorePriceHistory

What one store asked for a title over time.

#### Properties

##### currency

```ts
currency: string;
```

ISO 4217 code of every price here.

##### member

```ts
member: boolean;
```

Whether these are member prices the viewer pays with their account.

##### periods

```ts
periods: PricePeriod[];
```

The prices, oldest first; never empty.

##### product\_id

```ts
product_id: string;
```

The store's product the prices are for.

##### source

```ts
source: string;
```

The store's id.

***

### TasteRadar

What [fetchTasteRadar](#fetchtasteradar) reports.

#### Properties

##### axes

```ts
axes: TasteRadarAxis[];
```

One to six axes; empty unless `state` is `ready`.

##### profile\_revision

```ts
profile_revision: string | null;
```

The revision of the viewer's taste profile the book was measured
against; a book scores the same wherever it is shown while this
stays, for the same query (a work known by its title alone may be
measured by the listing text sent with it). Absent unless `state` is
`ready`.

##### ranked\_by?

```ts
ranked_by?: string | null;
```

The id of the axis the book ranks by on the viewer's shelves, if it fits one.

##### state

```ts
state: MeaningState | "no_taste" | "rebuilding";
```

`ready` when `axes` places the book; otherwise why it is empty: no
embedding model, the library still being embedded, a taste with too
few books and wishes that sit together, or (`rebuilding`) a taste
profile that is being built again and cannot place a book yet.

***

### TasteRadarAxis

One axis of a taste radar, with the book placed on it: a broad group of
the viewer's interests, or one interest when the taste has six or fewer.
Its numbers are those of the group's interest the book adds most to.

#### Properties

##### book\_share

```ts
book_share: number;
```

How much of the book the spoke carries, on the same scale as `share`
so the two compare directly: the book shared out over the viewer's
interests by how well it fits each and over its genre spokes, scaled
as the taste's parts are, then drawn with as much area as the
taste's `share` over the spokes drawn and times how near the book
comes to the taste at all, so a book unlike it draws small. At most 1, the rim: a book that is all of one
interest reaches past a taste that is partly of it. The radar draws
the book's shape from it.

##### books

```ts
books: number;
```

How many books and wishes make the axis, over all of its interests.

##### confidence

```ts
confidence: number;
```

How far the axis can be trusted as a lasting interest, 0 to below 1:
two equally weighted works give 0.5 and eight give 0.8.

##### contribution

```ts
contribution: number;
```

What the axis adds to the book's place on the viewer's shelves:
`score` times the axis's pull times `importance_factor`, 0 to 1.5.

##### examples

```ts
examples: TasteRadarExample[];
```

The works of `interest` nearest the book that the viewer may see, nearest first.

##### id

```ts
id: string;
```

What identifies the axis in the viewer's taste profile.

##### importance\_factor

```ts
importance_factor: number;
```

What the viewer asked of the axis, as the factor a ranking applies (0.5, 1 or 1.5).

##### interest

```ts
interest: string;
```

The id of the interest the book adds most to, as My Taste lists it.

##### interest\_name

```ts
interest_name: string;
```

What that interest is called.

##### interests

```ts
interests: number;
```

How many interests the axis joins, 1 or more.

##### name

```ts
name: string;
```

What the axis's works share and the viewer's other works lack: a
genre, a series, a phrase from their descriptions, or "Like" and a
title.

##### picked

```ts
picked: "taste" | "book" | "genre";
```

Why the spoke is on this radar: `taste` for the parts that weigh most
in the viewer's taste, on every book's radar; `book` for an interest
shown for this book that those do not show (the one it ranks by, one
carrying its genres even where it misses, or one it sits above 0 on);
`genre` for a genre of the book's no spoke drawn stands for, with no
examples, the book on it in full and `share` how much of the taste
carries it.

##### position

```ts
position: number;
```

Where the book sits on the axis's scale before `score` clamps it: 0
where a fit starts, 1 as close as the axis's own works, below 0 the
further it is from the axis than books that do not fit it, lifted on
an interest by half the share of it that carries the book's genres.
Nothing is ranked by it.

##### provenance

```ts
provenance: TasteAxisProvenance;
```

Whose works make the axis.

##### score

```ts
score: number;
```

How well the book fits the axis, 0 to 1: 0 is no closer than books
that have nothing to do with it, 1 as close as the axis's own works
sit to each other. A low score says little similarity was found, not
that the viewer would dislike the book.

##### share

```ts
share: number;
```

How much of the viewer's taste the spoke carries: the square root of
the interest's part of the taste over the heaviest interest's (so the
heaviest is 1), each of the viewer's works counted in the interest it
belongs to and lent a little to others that carry its genres.
It grows with the spoke's books, where `strength` is how much each
weighs on average; the radar draws the taste's shape from it.

##### strength

```ts
strength: number;
```

How much the axis weighs in the viewer's taste when shelves are
ranked, 0 to 1. A property of the taste, not of the book: a book that
fits an axis in full need not reach its strength, and the gap between
the two is no measure of a match.

***

### TasteRadarExample

One of the works on a radar axis.

#### Properties

##### cover\_path?

```ts
cover_path?: string;
```

Same-origin path of the work's cover, when it has one; a wish's too.

##### evidence

```ts
evidence: TasteEvidence[];
```

Why the work is part of the viewer's taste.

##### held

```ts
held: boolean;
```

Whether the library holds the work; a wish for one it lacks is not held.

##### subtitle?

```ts
subtitle?: string;
```

The subtitle taken off `title`, when there was one.

##### title

```ts
title: string;
```

Its title proper: the display title without the subtitle its cover
edition records ("Path of Daggers", not "Path of Daggers: Book Eight
of The Wheel of Time").

##### work\_id

```ts
work_id: string;
```

The work.

***

### TasteRadarQuery

The book a radar is asked for: a library work, or a store title.

#### Properties

##### authors?

```ts
authors?: string | null;
```

Its authors, as one comma-separated line.

##### description?

```ts
description?: string | null;
```

Its synopsis, embedded in pieces of whole sentences of up to 1,600 characters, at most 16 pieces; the text fields take at most 16,384 bytes together.

##### genres?

```ts
genres?: string | null;
```

Its genres or categories, as one line.

##### series?

```ts
series?: string | null;
```

Its series names, as one comma-separated line.

##### title?

```ts
title?: string | null;
```

Display title of a store title.

##### work\_id?

```ts
work_id?: string | null;
```

The library work; when set, the other fields are read only while it has
no vector yet, while the library knows it by its title alone, or when the
viewer may not see it (a store title sends the work it is known to be and
its text), and `genres` while neither the work nor a wish for it has any.

***

### TasteWork

One work on the My Taste page.

#### Properties

##### evidence

```ts
evidence: TasteEvidence[];
```

Why the work is part of the viewer's taste; empty for a work left out.

##### title

```ts
title: string;
```

Its display title.

##### work\_id

```ts
work_id: string;
```

The work.

***

### TitleMeta

Public Audnexus / Audible catalog fields for detail dialogs.

#### Properties

##### asin?

```ts
asin?: string | null;
```

##### authors?

```ts
authors?: string | null;
```

##### categories?

```ts
categories?: string | null;
```

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

##### cover\_url?

```ts
cover_url?: string | null;
```

##### description?

```ts
description?: string | null;
```

##### genre\_concepts?

```ts
genre_concepts?: WorkGenre[];
```

The genre vocabulary concepts `categories` resolve to, as a library work lists them.

##### is\_abridged?

```ts
is_abridged?: boolean | null;
```

`true` abridged / `false` unabridged when the storefront said so.

##### isbn?

```ts
isbn?: string | null;
```

##### language?

```ts
language?: string | null;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### narrators?

```ts
narrators?: string | null;
```

##### published\_at?

```ts
published_at?: string | null;
```

##### publisher?

```ts
publisher?: string | null;
```

##### rating\_count?

```ts
rating_count?: number | null;
```

##### rating\_overall?

```ts
rating_overall?: number | null;
```

Audible community ratings (detail fetch only).

##### rating\_performance?

```ts
rating_performance?: number | null;
```

##### rating\_story?

```ts
rating_story?: number | null;
```

##### review\_count?

```ts
review_count?: number | null;
```

##### ~~reviews?~~

```ts
reviews?: TitleReview[];
```

###### Deprecated

Prefer [`fetchTitleReviews`]. Title-meta no longer embeds reviews.

##### series?

```ts
series?: string | null;
```

##### series\_index?

```ts
series_index?: string | null;
```

##### subtitle?

```ts
subtitle?: string | null;
```

##### title?

```ts
title?: string | null;
```

***

### TitleRequest

Wishlist / title-request row from `/api/wishlist`.

Represents a user ask for a work (and optional acquire queue linkage via
`resolved_edition_id`, the edition that fulfilled it).

#### Extended by

- [`Wish`](#wish)

#### Properties

##### asin

```ts
asin: string | null;
```

##### authors

```ts
authors: string | null;
```

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

##### cover\_url?

```ts
cover_url?: string | null;
```

##### created\_at

```ts
created_at: string;
```

##### description?

```ts
description?: string | null;
```

##### edition\_id?

```ts
edition_id?: string | null;
```

Edition the wish named, when its identifiers reached exactly one.

##### genres?

```ts
genres?: string | null;
```

##### id

```ts
id: number;
```

##### identity\_id

```ts
identity_id: number | null;
```

##### isbn

```ts
isbn: string | null;
```

##### language?

```ts
language?: string | null;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### narrators?

```ts
narrators?: string | null;
```

##### notes

```ts
notes: string | null;
```

##### published\_at?

```ts
published_at?: string | null;
```

##### publisher?

```ts
publisher?: string | null;
```

##### purchase\_hints?

```ts
purchase_hints?: PurchaseHint[];
```

##### recording?

```ts
recording?: RecordingTrack | null;
```

The kind of recording the wish is for (the edition it named); only a
holding of that kind satisfies it. Absent when it names no edition.

##### resolved\_edition\_id

```ts
resolved_edition_id: string | null;
```

##### series?

```ts
series?: string | null;
```

##### series\_index?

```ts
series_index?: string | null;
```

##### status

```ts
status: string;
```

##### store\_editions?

```ts
store_editions?: StoreEdition[];
```

##### subtitle?

```ts
subtitle?: string | null;
```

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

##### title

```ts
title: string;
```

##### updated\_at

```ts
updated_at: string;
```

##### uuid

```ts
uuid: string;
```

##### work\_id

```ts
work_id: string;
```

Library work the wish is for; every wish names one.

##### work\_key

```ts
work_key: string;
```

Bibliographic key derived from the wish's identifiers, for display matching.

***

### TitleReview

One Audible customer review for title detail.

#### Properties

##### author\_name?

```ts
author_name?: string | null;
```

##### body

```ts
body: string;
```

##### id?

```ts
id?: string | null;
```

##### overall\_rating?

```ts
overall_rating?: number | null;
```

##### performance\_rating?

```ts
performance_rating?: number | null;
```

##### story\_rating?

```ts
story_rating?: number | null;
```

##### submitted\_at?

```ts
submitted_at?: string | null;
```

##### title?

```ts
title?: string | null;
```

***

### TitleTaken

What [takeFreeTitle](#takefreetitle) answers.

#### Properties

##### job\_id?

```ts
job_id?: string;
```

Its download; absent when the library already has a copy.

##### work\_id

```ts
work_id: string;
```

The book's work in the library.

***

### UserAdminControls

An Administrator's switches as `GET /api/users/{id}/admin-controls` reports them.

#### Properties

##### applies

```ts
applies: boolean;
```

True only for an Administrator; an Owner may always do everything.

##### defaults

```ts
defaults: AdminControls;
```

The library's default for every Administrator.

##### effective

```ts
effective: AdminControls;
```

What applies to the user now (all off for anyone who isn't an Administrator or Owner).

##### overrides

```ts
overrides: AdminControlOverrides;
```

The switches set for this Administrator alone.

##### user\_id

```ts
user_id: number;
```

The user.

***

### UserControls

A patron's member controls as `GET /api/users/{id}/controls` reports them.

#### Properties

##### applies

```ts
applies: boolean;
```

False for an Owner, who may always do everything.

##### defaults

```ts
defaults: MemberControls;
```

The library's default for every patron.

##### effective

```ts
effective: MemberControls;
```

What applies to the user now.

##### follows\_default

```ts
follows_default: boolean;
```

True for a Member, who follows the library default; false for an
Administrator, whom only controls set for them alone limit.

##### overrides

```ts
overrides: ControlOverrides;
```

The controls set for this patron alone.

##### user\_id

```ts
user_id: number;
```

The user.

***

### UserMutationResponse

Created / patched user response from RBAC provisioning APIs.

#### Properties

##### claim\_ticket?

```ts
claim_ticket?: string | null;
```

##### invite\_emailed?

```ts
invite_emailed?: boolean;
```

True when the invite was mailed to the user instead of returned.

##### invite\_url?

```ts
invite_url?: string | null;
```

Magic-link URL for `/invite?ticket=…` when an invite was minted.

##### ok

```ts
ok: boolean;
```

##### user

```ts
user: ListedUser;
```

***

### UserPreferences

Per-user Discover / default-view preferences.

#### Properties

##### default\_view

```ts
default_view: AppView;
```

##### disabled\_shelves

```ts
disabled_shelves: string[];
```

##### discover\_excluded\_sources

```ts
discover_excluded_sources: string[];
```

Store ids hidden in Discover. Empty = all sources including future.

##### discover\_language

```ts
discover_language: string | null;
```

For search and the Discover shelves. `null` / omitted = browser language in
search and the languages the viewer listens in on the shelves (English when
none is known); `__all__` = no filter.

##### discover\_layout

```ts
discover_layout: DiscoverLayout;
```

How Discover shows its suggestions.

##### discover\_sort

```ts
discover_sort: CatalogSearchSort;
```

##### discover\_sort\_dir

```ts
discover_sort_dir: "desc" | "asc";
```

##### library\_layout

```ts
library_layout: LibraryLayout;
```

How the Library shows its titles.

##### show\_taste\_match

```ts
show_taste_match: boolean;
```

Whether books show how well they match the viewer's taste.

##### store\_search\_layout

```ts
store_search_layout: StoreSearchLayout;
```

How a store search shows its results.

##### taste\_chart

```ts
taste_chart: TasteChart;
```

The chart My Taste draws the taste as.

##### theme

```ts
theme: ThemePreference;
```

Appearance: `system` follows the OS (fallback light); `light` / `dark` pin it.

***

### UserScope

A patron's scope as `GET`/`PUT /api/users/{id}/scope` report it.

#### Properties

##### applies

```ts
applies: boolean;
```

False for an Owner or Administrator, who always see everything.

##### own

```ts
own: boolean;
```

True when the user has their own scope.

##### scope

```ts
scope: PatronScope;
```

The scope that applies: their own, or the library default.

##### user\_id

```ts
user_id: number;
```

The user.

##### version

```ts
version: string;
```

The version of the patron's scope; a write sends it back as
`expected_version` and is refused (409) when the scope changed since.

***

### Wish

One of the reader's own open wishes.

#### Extends

- [`TitleRequest`](#titlerequest)

#### Properties

##### arrival?

```ts
arrival?: WishArrival | null;
```

How far the wished recording has come, once the library holds one of the
kind the wish is for and the reader may see it.

##### asin

```ts
asin: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`asin`](#asin-5)

##### authors

```ts
authors: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`authors`](#authors-8)

##### cover\_path?

```ts
cover_path?: string | null;
```

Same-origin path of this cover's processed images; see [coverSrc](#coversrc).

###### Inherited from

[`TitleRequest`](#titlerequest).[`cover_path`](#cover_path-7)

##### cover\_url?

```ts
cover_url?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`cover_url`](#cover_url-4)

##### created\_at

```ts
created_at: string;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`created_at`](#created_at-3)

##### description?

```ts
description?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`description`](#description-8)

##### edition\_id?

```ts
edition_id?: string | null;
```

Edition the wish named, when its identifiers reached exactly one.

###### Inherited from

[`TitleRequest`](#titlerequest).[`edition_id`](#edition_id-1)

##### genres?

```ts
genres?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`genres`](#genres-5)

##### id

```ts
id: number;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`id`](#id-31)

##### identity\_id

```ts
identity_id: number | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`identity_id`](#identity_id-2)

##### isbn

```ts
isbn: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`isbn`](#isbn-5)

##### language?

```ts
language?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`language`](#language-9)

##### length\_minutes?

```ts
length_minutes?: number | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`length_minutes`](#length_minutes-4)

##### narrators?

```ts
narrators?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`narrators`](#narrators-6)

##### notes

```ts
notes: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`notes`](#notes)

##### published\_at?

```ts
published_at?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`published_at`](#published_at-5)

##### publisher?

```ts
publisher?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`publisher`](#publisher-5)

##### purchase\_hints?

```ts
purchase_hints?: PurchaseHint[];
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`purchase_hints`](#purchase_hints-3)

##### recording?

```ts
recording?: RecordingTrack | null;
```

The kind of recording the wish is for (the edition it named); only a
holding of that kind satisfies it. Absent when it names no edition.

###### Inherited from

[`TitleRequest`](#titlerequest).[`recording`](#recording-4)

##### resolved\_edition\_id

```ts
resolved_edition_id: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`resolved_edition_id`](#resolved_edition_id)

##### series?

```ts
series?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`series`](#series-6)

##### series\_index?

```ts
series_index?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`series_index`](#series_index-4)

##### status

```ts
status: string;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`status`](#status-6)

##### store\_editions?

```ts
store_editions?: StoreEdition[];
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`store_editions`](#store_editions-4)

##### subtitle?

```ts
subtitle?: string | null;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`subtitle`](#subtitle-7)

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

###### Inherited from

[`TitleRequest`](#titlerequest).[`taste_match`](#taste_match-7)

##### title

```ts
title: string;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`title`](#title-14)

##### updated\_at

```ts
updated_at: string;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`updated_at`](#updated_at-2)

##### uuid

```ts
uuid: string;
```

###### Inherited from

[`TitleRequest`](#titlerequest).[`uuid`](#uuid)

##### work\_id

```ts
work_id: string;
```

Library work the wish is for; every wish names one.

###### Inherited from

[`TitleRequest`](#titlerequest).[`work_id`](#work_id-10)

##### work\_key

```ts
work_key: string;
```

Bibliographic key derived from the wish's identifiers, for display matching.

###### Inherited from

[`TitleRequest`](#titlerequest).[`work_key`](#work_key-3)

***

### WishArrival

How far a wished recording has come since the library got hold of it.

#### Properties

##### acquire\_status

```ts
acquire_status: AcquireStatus;
```

How far its download is.

##### is\_started

```ts
is_started: boolean;
```

Whether the reader has begun or finished it.

##### play\_edition\_id?

```ts
play_edition_id?: string | null;
```

The edition to play, once its audio is stored.

***

### WorkCopies

A work's copies as `GET /api/library/works/{id}/copies` reports them.

#### Properties

##### copies

```ts
copies: StoredCopy[];
```

Every stored copy, by edition, destination and format.

##### work\_id

```ts
work_id: string;
```

The work.

***

### WorkDetail

One work from `GET /api/library/works/{id}`.

#### Properties

##### authors

```ts
authors: string[];
```

Authors (or hosts).

##### can\_edit\_state?

```ts
can_edit_state?: boolean;
```

Whether the caller can keep their own state (false for the operator token).

##### description

```ts
description: string | null;
```

Description, when known (may contain light HTML).

##### editions

```ts
editions: Edition[];
```

Its editions.

##### genres?

```ts
genres?: WorkGenre[];
```

The genre vocabulary concepts the work's labels resolve to, most specific only.

##### id

```ts
id: string;
```

Work id.

##### kind

```ts
kind: WorkKind;
```

Book or podcast.

##### series

```ts
series: string | null;
```

Series name, when in one.

##### series\_position

```ts
series_position: string | null;
```

Position within the series.

##### state?

```ts
state?: WorkState | null;
```

The caller's own state; absent when they recorded none.

##### store\_genres?

```ts
store_genres?: StoreGenres[];
```

The genre labels each source gave ("What the stores say").

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the viewer's taste, 0 to 100; absent when not known.

##### title

```ts
title: string;
```

Display title.

***

### WorkEntities

`GET /api/works/{work_id}/entities`: the names a title links.

#### Properties

##### authors

```ts
authors: EntityLink[];
```

Its authors.

##### narrators

```ts
narrators: EntityLink[];
```

Its narrators.

##### series

```ts
series: EntityLink[];
```

The work's series.

***

### WorkGenre

One genre vocabulary concept of a work.

#### Properties

##### facet

```ts
facet: GenreFacet;
```

The vocabulary facet the concept belongs to.

##### id

```ts
id: string;
```

The concept's id, as the `genre` filter takes it.

##### label

```ts
label: string;
```

The concept's name.

***

### WorkListening

How far the caller is in a listed work.

#### Properties

##### duration\_ms?

```ts
duration_ms?: number;
```

That edition's runtime, when a player reported it.

##### is\_finished

```ts
is_finished: boolean;
```

Whether they finished the work, here or in a connected player.

##### is\_started

```ts
is_started: boolean;
```

Whether they have played any of it, here or in a connected player.

##### position\_ms?

```ts
position_ms?: number;
```

Where they are in the edition last played; absent once at its end.

***

### WorkRecordings

What one work of a person page is recorded as.

#### Properties

##### recordings

```ts
recordings: RecordingCount[];
```

Its kinds of recording, the ones the library has first.

##### work\_id

```ts
work_id: string;
```

The work, in `held` or `others`.

***

### WorkReview

A patron's own review of a work.

#### Properties

##### post\_to\_store

```ts
post_to_store: boolean;
```

Whether their linked store account that holds the work also gets it.

##### text

```ts
text: string;
```

Plain text, 1 to 8192 bytes.

##### title?

```ts
title?: string | null;
```

Headline, at most 256 bytes.

***

### WorksPage

A page of works and the cursor of the next one.

#### Properties

##### changed\_ids?

```ts
changed_ids?: string[];
```

Empty when a conditional read covers the complete unchanged interval.

##### next\_cursor?

```ts
next_cursor?: string | null;
```

Pass as `cursor` for the next page; absent on the last.

##### revision?

```ts
revision?: string;
```

Opaque revision for the same authorized browse query.

##### total?

```ts
total?: number;
```

How many works pass the filters; only on a browse's first page.

##### works

```ts
works: WorkSummary[];
```

The page's works.

***

### WorksQuery

Filters and paging for [fetchWorks](#fetchworks).

#### Properties

##### account?

```ts
account?: string;
```

Only works held on this account id.

##### cursor?

```ts
cursor?: string;
```

The previous page's `next_cursor`.

##### facet?

```ts
facet?: WorkFacet;
```

Only works with [WorksQuery.value](#value-6) under this facet.

##### filters?

```ts
filters?: Partial<Record<WorkFacet, readonly string[]>>;
```

Several filters at once, beside the others.

##### format?

```ts
format?: WorkFormat;
```

Only works the library has in this format.

##### limit?

```ts
limit?: number;
```

Page size (the daemon caps it at 200).

##### q?

```ts
q?: string;
```

Search text; matches come best first and `sort` is ignored.

##### since?

```ts
since?: string;
```

Ask for a revision or condition the read on a prior one.

##### sort?

```ts
sort?: WorkSort;
```

Page order without `q`.

##### status?

```ts
status?: AcquireStatus | "all";
```

Only works in this acquire state (`all` or omitted for every state).

##### value?

```ts
value?: string;
```

The facet's value; an empty series value means works in no series.

***

### WorkState

The caller's own state for a work.

#### Properties

##### finished\_on?

```ts
finished_on?: string | null;
```

The day they finished it, `YYYY-MM-DD`.

##### is\_finished

```ts
is_finished: boolean;
```

Whether they finished it.

##### rating\_overall

```ts
rating_overall: number | null;
```

Overall rating (0.5–5 in half stars).

##### rating\_performance

```ts
rating_performance: number | null;
```

Performance rating (0.5–5 in half stars).

##### rating\_story

```ts
rating_story: number | null;
```

Story rating (0.5–5 in half stars).

##### reading\_status?

```ts
reading_status?: ReadingStatus | null;
```

The shelf they have it on, when any.

##### review?

```ts
review?: WorkReview | null;
```

Their review, when they wrote one.

##### started\_on?

```ts
started_on?: string | null;
```

The day they started it, `YYYY-MM-DD`.

##### tags

```ts
tags: string | null;
```

Space-separated tags.

***

### WorkStateEdit

A change to the caller's own state for a work. A field left out keeps
its value; `null` clears a rating or the tags.

#### Properties

##### finished\_on?

```ts
finished_on?: string | null;
```

The day they finished, `YYYY-MM-DD`; `null` clears it.

##### is\_finished?

```ts
is_finished?: boolean;
```

Whether they finished it.

##### rating\_overall?

```ts
rating_overall?: number | null;
```

Overall rating (0.5–5 in half stars).

##### rating\_performance?

```ts
rating_performance?: number | null;
```

Performance rating (0.5–5 in half stars).

##### rating\_story?

```ts
rating_story?: number | null;
```

Story rating (0.5–5 in half stars).

##### reading\_status?

```ts
reading_status?: ReadingStatus | null;
```

The shelf to put it on; `null` takes it off every shelf. Finishing
without a status shelves it as `read`, and `read` marks it finished.

##### review?

```ts
review?: WorkReview | null;
```

Their review; `null` removes it.

##### started\_on?

```ts
started_on?: string | null;
```

The day they started, `YYYY-MM-DD`; `null` clears it.

##### tags?

```ts
tags?: string | null;
```

Whitespace-separated tags (at most 32, each at most 64 bytes).

***

### WorkSummary

One work row from `GET /api/library/works`: a book or podcast once,
however many editions and accounts hold it.

#### Properties

##### acquirable\_editions?

```ts
acquirable_editions?: number;
```

Held editions an acquire would still queue (neither acquired, queued
nor downloading); the row offers Acquire while it is above zero.

##### acquire\_status

```ts
acquire_status: AcquireStatus;
```

The work's acquire state, summed over its editions.

##### added\_at

```ts
added_at: string;
```

When the newest holding was added (ISO-8601).

##### authors

```ts
authors: string | null;
```

Authors (or hosts), comma-separated, when known.

##### cover\_edition\_id

```ts
cover_edition_id: string | null;
```

Edition whose cover the row shows.

##### cover\_path

```ts
cover_path: string | null;
```

Same-origin path of that cover's processed images; see [coverSrc](#coversrc).

##### edition\_count

```ts
edition_count: number;
```

Editions of the work in the library.

##### formats

```ts
formats: WorkFormat[];
```

The formats the work exists in, as far as the library knows.

##### held\_formats

```ts
held_formats: WorkFormat[];
```

Those of them the library has.

##### holding\_count

```ts
holding_count: number;
```

Holdings of the work's listings.

##### id

```ts
id: string;
```

Work id; opens the detail at `/api/library/works/{id}`.

##### kind

```ts
kind: WorkKind;
```

Book or podcast.

##### length\_minutes?

```ts
length_minutes?: number | null;
```

Runtime in minutes of the longest held edition, when known.

##### listening?

```ts
listening?: WorkListening;
```

How far the caller is in the work; absent when they never started it.

##### narrators?

```ts
narrators?: string[];
```

Narrators of the recordings the library holds, by name.

##### purchased\_at?

```ts
purchased_at?: string | null;
```

When the newest purchase a store reported happened (ISO-8601).

##### series

```ts
series: string | null;
```

Series name when the work is in one.

##### series\_position

```ts
series_position: string | null;
```

Position within the series (text, so `1.5` keeps its spelling).

##### stores?

```ts
stores?: string[];
```

Ids of the stores the work is held through (`audible`, `libro`, ...).

##### taste\_match?

```ts
taste_match?: number;
```

How well it matches the caller's taste, 0 to 100; absent when not known.

##### title

```ts
title: string;
```

Display title.

***

### WorkTag

One library tag on a work.

#### Properties

##### source

```ts
source: WorkTagSource;
```

Set in Bookclerk (`admin`) or read from a sidecar file.

##### value

```ts
value: string;
```

The tag as written.

***

### WorkTags

A work's library tags as `GET /api/library/works/{id}/tags` reports them.

#### Properties

##### tags

```ts
tags: WorkTag[];
```

Every tag, by key.

##### work\_id

```ts
work_id: string;
```

The work.

## Type Aliases

### Abridgement

```ts
type Abridgement = "unknown" | "unabridged" | "abridged";
```

Whether an expression is abridged.

***

### AccountMailNotReady

```ts
type AccountMailNotReady = "not_configured" | "notifier_missing" | "no_public_origin";
```

Why account mail cannot be sent yet.

***

### AcquireStatus

```ts
type AcquireStatus = "not_acquired" | "queued" | "downloading" | "acquired" | "error";
```

Pipeline acquire state for a library book row.

***

### AdminControl

```ts
type AdminControl = 
  | "manage_members"
  | "set_patron_limits"
  | "library_scan"
  | "run_jobs"
  | "fix_catalog"
  | "invite_branches"
  | "approve_requests";
```

One thing an Owner may allow or refuse an Administrator.

***

### AdminControlOverrides

```ts
type AdminControlOverrides = Partial<Record<AdminControl, boolean>>;
```

One Administrator's overrides; a missing switch follows the library's default.

***

### AdminControls

```ts
type AdminControls = Record<AdminControl, boolean>;
```

A value for every Administrator switch (`true` = allowed).

***

### AdminSwitchChoice

```ts
type AdminSwitchChoice = "on" | "off" | "default";
```

What a change does to one of an Administrator's switches.

***

### AppView

```ts
type AppView = 
  | "discover"
  | "library"
  | "accounts"
  | "wishlist"
  | "taste"
  | "stats"
  | "status"
  | "observability"
  | "activity"
  | "settings";
```

Primary authenticated SPA views mirrored in the URL path.

***

### AuthRole

```ts
type AuthRole = "operator" | "owner" | "administrator" | "member";
```

Session role returned by the daemon auth APIs.

***

### BranchRelationship

```ts
type BranchRelationship = "shared_branch" | "remote_branch" | "local_branch";
```

How a node relates to the library.

***

### CatalogSearchFilters

```ts
type CatalogSearchFilters = object;
```

Server-side include/exclude filters for catalog search.

#### Properties

##### authors?

```ts
authors?: string[];
```

##### exclude\_narrators?

```ts
exclude_narrators?: string[];
```

##### exclude\_sources?

```ts
exclude_sources?: string[];
```

##### genres?

```ts
genres?: string[];
```

##### languages?

```ts
languages?: string[];
```

##### max\_length\_minutes?

```ts
max_length_minutes?: number;
```

##### min\_length\_minutes?

```ts
min_length_minutes?: number;
```

##### min\_match?

```ts
min_match?: "80" | "60";
```

Least match with the viewer's taste, a percentage.

##### min\_rating?

```ts
min_rating?: number;
```

##### narrators?

```ts
narrators?: string[];
```

##### series?

```ts
series?: string[];
```

##### sources?

```ts
sources?: string[];
```

***

### CatalogSearchSort

```ts
type CatalogSearchSort = 
  | "relevance"
  | "popularity"
  | "rating"
  | "title"
  | "author"
  | "price"
  | "length";
```

Server-supported Discover catalog sort keys.

***

### CatalogSortDir

```ts
type CatalogSortDir = "asc" | "desc";
```

Ascending or descending catalog sort direction.

***

### ControlChoice

```ts
type ControlChoice = "on" | "off" | "default";
```

What a change does to one of a patron's controls.

***

### ControlOverrides

```ts
type ControlOverrides = Partial<Record<MemberControl, boolean>>;
```

One patron's overrides; a missing control follows the library's default.

***

### CoverSize

```ts
type CoverSize = typeof COVER_EDGES[number] | "full";
```

A processed cover size the daemon serves: one of [COVER\_EDGES](#cover_edges), or the full image.

***

### DeliverabilityOutcome

```ts
type DeliverabilityOutcome = "passed" | "warning" | "failed" | "skipped";
```

How one deliverability check or piece of advice came out: `failed` needs a
fix, `warning` could be better, `skipped` did not run.

***

### DiscoverFeedState

```ts
type DiscoverFeedState = "ready" | "refreshing" | "preparing";
```

How current a stored Discover feed is.

***

### DiscoverLayout

```ts
type DiscoverLayout = "spotlight" | "shelves";
```

How Discover shows its suggestions: one book in front of the shelves, or shelves alone.

***

### Entitlement

```ts
type Entitlement = "purchase" | "plus" | "loan" | "free";
```

How a holder came to hold a listing.

***

### EntityKind

```ts
type EntityKind = "series" | "people";
```

Which pages exist for a series or a person: `/series/{id}` and `/people/{id}`.

***

### EntityListKind

```ts
type EntityListKind = "series" | "authors" | "narrators";
```

The Library's lists of series and people; a person can be in both of the last two.

***

### ExplicitContent

```ts
type ExplicitContent = "allow" | "hide";
```

Whether a patron sees books marked as explicit content.

***

### ExpressionKind

```ts
type ExpressionKind = "text" | "narration" | "dramatisation" | "graphic" | "original_audio";
```

How an expression renders its work.

***

### FixedFacet

```ts
type FixedFacet = "progress" | "match";
```

The facets whose values are fixed, so the server lists none.

***

### FollowKind

```ts
type FollowKind = "series" | "person";
```

What a patron can follow: a series, or a person in everything they do.

***

### GenreFacet

```ts
type GenreFacet = "genre" | "audience" | "form" | "theme";
```

A facet of the genre vocabulary.

***

### Holder

```ts
type Holder = AccountHolder | NodeHolder;
```

Who holds a listing: a store account, or a branch library's node.

***

### HoldingAccess

```ts
type HoldingAccess = "available" | "ended";
```

Whether a holder can download or play a title now.

***

### InstanceSettingValue

```ts
type InstanceSettingValue = SettingCellValue | SettingRow[];
```

One value in a plugin instance document.

***

### LibraryCopy

```ts
type LibraryCopy = "this_edition" | "other_edition";
```

How the library holds a catalog search hit: `this_edition` when one of
the hit's ASIN, ISBN or store products belongs to a held edition,
`other_edition` when it holds another edition of the book (another
recording, or this one from another store).

***

### LibraryLayout

```ts
type LibraryLayout = "shelves" | "covers" | "list";
```

How the Library shows its titles: rows of covers by theme above every
title (`shelves`), every title as covers, or every title as a table row.

***

### ListeningStage

```ts
type ListeningStage = "listening" | "not_started" | "finished" | "not_finished";
```

Where the caller is in a work, as the `progress` facet names it.

***

### MeaningState

```ts
type MeaningState = "ready" | "no_model" | "embedding";
```

Whether a way of reading the library by meaning can be used: it
answers, no embedding model is there for it, or the library is still
being embedded with the model.

***

### MediaKind

```ts
type MediaKind = "audio" | "ebook" | "print";
```

How an edition is consumed.

***

### MemberControl

```ts
type MemberControl = 
  | "link_accounts"
  | "download"
  | "edit_metadata"
  | "upload"
  | "request_books"
  | "see_prices";
```

One thing an administrator may allow or refuse a patron.

***

### MemberControls

```ts
type MemberControls = Record<MemberControl, boolean>;
```

A value for every member control (`true` = allowed).

***

### ModelInstallState

```ts
type ModelInstallState = 
  | "not_installed"
  | "checking"
  | "downloading"
  | "waiting"
  | "downloads_off"
  | "installed";
```

Where one offered model stands on the answering node: `not_installed`
(another model is chosen), `checking`, `downloading`, `waiting` (the last
download failed and is tried again), `downloads_off` (chosen, but this
node does not download models) or `installed`.

***

### ObservabilityCell

```ts
type ObservabilityCell = string | number | boolean | null;
```

One cell of an observability answer: text (times are RFC 3339 UTC), a number, a boolean or null.

***

### OidcProvisionMode

```ts
type OidcProvisionMode = "mapped_role" | "any" | "allowlist" | "invite_only";
```

How an upstream IdP decides who may become a first-party User.

***

### OidcSecretSource

```ts
type OidcSecretSource = "env" | "config" | "store" | "none";
```

Where a provider client secret is stored (never returned in plaintext).

***

### PersonalSyncField

```ts
type PersonalSyncField = "position" | "finished" | "ratings" | "review";
```

A personal-state field a store syncs.

***

### PersonRole

```ts
type PersonRole = "author" | "narrator";
```

What a person does in a work: writes it (or hosts it, for a podcast), or reads it aloud.

***

### PortalPaceMode

```ts
type PortalPaceMode = "default" | "custom" | "unlimited";
```

How a store account's pace is set.

***

### QueueEntryRef

```ts
type QueueEntryRef = Pick<GlobalQueueEntry, "work_id" | "recording">;
```

One entry of the shared request queue, as a wish names it to join it: the
server then wishes for that entry's work and edition.

***

### ReadingStatus

```ts
type ReadingStatus = "want_to_read" | "reading" | "read" | "did_not_finish";
```

Where a patron is with a work: the shelves a reading tracker keeps.

***

### RemoteConsentState

```ts
type RemoteConsentState = 
  | "consented"
  | "awaiting_host_consent"
  | "awaiting_host_reapproval"
  | "invalid_grant";
```

Where an owner plugin's request to run here stands.

***

### ResetFactor

```ts
type ResetFactor = "none" | "totp" | "passkey";
```

The second factor a password-reset link asks for before it sets a password.

***

### RuleEffect

```ts
type RuleEffect = "include" | "exclude";
```

Whether a patron scope rule lets matching books in or keeps them out.

***

### SampleFormat

```ts
type SampleFormat = object;
```

One format a sample can be served in (`?format=<format>`).

#### Properties

##### content\_type

```ts
content_type: string;
```

The media type the route answers with, for `canPlayType`.

##### format

```ts
format: string;
```

The name the sample routes take, such as `opus`, `aac` or `mp3`.

***

### ScopeField

```ts
type ScopeField = "genre" | "series" | "author" | "narrator" | "tag" | "collection";
```

The book field a patron scope rule matches one value of.

***

### SettingCellValue

```ts
type SettingCellValue = string | number | boolean;
```

One stored cell of a `table` setting row.

***

### SettingDestinationScope

```ts
type SettingDestinationScope = "name" | "publicAddress" | "localAddress" | "restricted";
```

Where a setting's destination points, which decides how the grant reaches it.

***

### SettingRow

```ts
type SettingRow = Record<string, SettingCellValue>;
```

One stored row of a `table` setting, keyed by column.

***

### ShelfSort

```ts
type ShelfSort = "best" | "newest" | "price" | "shortest" | "longest";
```

How a See all view orders a shelf's titles.

***

### StoreSearchLayout

```ts
type StoreSearchLayout = "covers" | "list" | "prices";
```

How a store search shows its results: covers, rows that say more about
each book, or a table of what each store asks for it.

***

### TasteAxisProvenance

```ts
type TasteAxisProvenance = "own" | "library" | "mixed";
```

Whose works make a radar axis: the viewer's own, the library's (blended
in while the viewer has few books of their own), or some of each.

***

### TasteChart

```ts
type TasteChart = "treemap" | "sunburst" | "bubbles";
```

A chart My Taste can draw a taste as.

***

### TasteEvidence

```ts
type TasteEvidence = "finished" | "rated" | "listened" | "held" | "wished" | "household";
```

Why a work is part of a taste: the viewer finished it, rated it three
stars or more, listened to some of it, holds it, or wished for it;
`household` marks a work that is the library's and not the viewer's own.

***

### TasteImportance

```ts
type TasteImportance = "less" | "usual" | "more";
```

How much a patron wants one axis of their taste to count.

***

### TasteLibraryPrior

```ts
type TasteLibraryPrior = "on" | "off";
```

Whether the library's shelves may stand in while a patron has few books of their own.

***

### TitleMetaQuery

```ts
type TitleMetaQuery = object;
```

Query for public title metadata enrichment.

#### Properties

##### asin?

```ts
asin?: string | null;
```

##### authors?

```ts
authors?: string | null;
```

##### isbn?

```ts
isbn?: string | null;
```

##### length\_minutes?

```ts
length_minutes?: number | null;
```

##### narrators?

```ts
narrators?: string | null;
```

##### region?

```ts
region?: string;
```

##### store\_editions?

```ts
store_editions?: StoreEdition[] | null;
```

Store editions that listed the title. The server fills a sparse record
from the stores that answer their own product ids before asking ISBN
stores.

##### title

```ts
title: string;
```

***

### TitleReviewsPage

```ts
type TitleReviewsPage = object;
```

One page of Audible customer reviews.

#### Properties

##### asin

```ts
asin: string;
```

##### has\_more

```ts
has_more: boolean;
```

##### page

```ts
page: number;
```

##### page\_size

```ts
page_size: number;
```

##### reviews

```ts
reviews: TitleReview[];
```

##### sort\_by?

```ts
sort_by?: string;
```

***

### TitleReviewsQuery

```ts
type TitleReviewsQuery = object;
```

Paginated title-reviews request body.

#### Properties

##### asin

```ts
asin: string;
```

##### page?

```ts
page?: number;
```

##### page\_size?

```ts
page_size?: number;
```

##### region?

```ts
region?: string;
```

##### sort\_by?

```ts
sort_by?: TitleReviewsSort;
```

***

### TitleReviewsSort

```ts
type TitleReviewsSort = "MostHelpful" | "MostRecent";
```

Audible review sort modes for title detail.

***

### TitleSample

```ts
type TitleSample = object;
```

The answer of `POST /api/discover/title-sample`: at most one path; none
means no sample can be played here.

#### Properties

##### edition\_sample\_path?

```ts
edition_sample_path?: string | null;
```

Same-origin path of a sample cut from the held edition, when the
caller may hear it and this node reaches its audio.

##### formats?

```ts
formats?: SampleFormat[];
```

The formats the sample can be served in, best first, when a path is
offered; the page asks for the first one its audio element can play
(`?format=<name>`). Absent means only the default MP3.

##### sample\_path?

```ts
sample_path?: string | null;
```

Same-origin path of a storefront's public sample, served through this
daemon; absent when an edition sample is offered or no store offers one.

***

### TitleSampleQuery

```ts
type TitleSampleQuery = TitleMetaQuery & object;
```

The body of `POST /api/discover/title-sample`.

#### Type Declaration

| Name | Type | Description |
| ------ | ------ | ------ |
| `edition_id?` | `string` \| `null` | The library edition the details show, when the library holds one; the stores are asked only when this node cannot cut a sample from it. |

***

### WorkFacet

```ts
type WorkFacet = 
  | "author"
  | "narrator"
  | "series"
  | "genre"
  | "publisher"
  | "source"
  | "tag"
  | "library_tag"
  | "collection"
  | "progress"
  | "status"
  | "match";
```

What `facet` and `value` filter works by: a value list of the page index
(`library_tag` is a library tag everyone sees), the caller's own tags
(`tag`), their progress (see [ListeningStage](#listeningstage)), the acquire state,
or the lowest match with the caller's taste (`match`: `60` or `80`, a
percentage). The format is asked for apart; see [WorksQuery.format](#format-3).

***

### WorkFormat

```ts
type WorkFormat = "audiobook" | "podcast" | "ebook" | "comic" | "print";
```

What a work is read or listened to as: a tab of the Library, and a choice
on a book's page. The server works it out from the kinds of the work, the
expression and the media; see `lib/formats.ts` for their names and order.

***

### WorkKind

```ts
type WorkKind = "book" | "podcast";
```

What a work is: a book, or a podcast (its show).

***

### WorksFilters

```ts
type WorksFilters = Partial<Record<WorkFacet, readonly string[]>>;
```

Filters a works page applies together, by facet: a work passes when it
has any of the values of every facet named. An empty series value means
works in no series.

***

### WorkSort

```ts
type WorkSort = 
  | "for_you"
  | "title"
  | "author"
  | "series"
  | "purchased"
  | "added"
  | "length";
```

How `/api/library/works` orders a page (ignored while searching).
`for_you` puts the best matches with the caller's taste first and works
whose match is not known last.

***

### WorkTagSource

```ts
type WorkTagSource = "admin" | "sidecar";
```

Where a library tag came from.

## Variables

### BEFORE\_SIGN\_OUT\_WAIT\_MS

```ts
const BEFORE_SIGN_OUT_WAIT_MS: 3000 = 3000;
```

How long a change of identity waits for the work registered with
[beforeSignOut](#beforesignout), in milliseconds.

***

### COVER\_EDGES

```ts
const COVER_EDGES: readonly [128, 240, 360, 540, 720, 1080];
```

The longest sides the daemon makes covers in, in pixels, smallest first.

***

### DISCOVER\_LAYOUTS

```ts
const DISCOVER_LAYOUTS: readonly DiscoverLayout[];
```

Every Discover layout, the usual one first.

***

### endElevate

```ts
const endElevate: () => Promise<void> = endElevation;
```

Alias used by Settings RBAC controls.

Ends an elevated operator window on a user session.

#### Returns

`Promise`\<`void`\>

Resolves when elevation is cleared.

***

### LIBRARY\_LAYOUTS

```ts
const LIBRARY_LAYOUTS: readonly LibraryLayout[];
```

The Library's layouts, in the order its switcher lists them.

***

### MAX\_WORKS\_FILTER\_VALUES

```ts
const MAX_WORKS_FILTER_VALUES: 40 = 40;
```

Most values one [WorksFilters](#worksfilters) may name over all its facets.

***

### SIGN\_OUT\_FAILED

```ts
const SIGN_OUT_FAILED: "Could not sign out, so you may still be signed in. Try again in a moment." = "Could not sign out, so you may still be signed in. Try again in a moment.";
```

What a page says when [signOut](#signout) failed.

***

### STORE\_SEARCH\_LAYOUTS

```ts
const STORE_SEARCH_LAYOUTS: readonly StoreSearchLayout[];
```

The store search layouts, in the order the switcher lists them.

***

### TASTE\_CHARTS

```ts
const TASTE_CHARTS: readonly TasteChart[];
```

The charts My Taste offers, in the order its switcher lists them.

## Functions

### ackEventDelivery()

```ts
function ackEventDelivery(id): Promise<ActionResponse>;
```

Acknowledges a dead-lettered delivery (no further retry).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Delivery id (`{eventId}:{pluginId}`). |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack from the daemon.

***

### acquirableEditions()

```ts
function acquirableEditions(work): string[];
```

The editions of `work` an acquire should queue: those someone holds
and may still download (a holding the store ended does not count) that
are not acquired or on their way.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `work` | [`WorkDetail`](#workdetail) | A work's detail. |

#### Returns

`string`[]

Edition ids for [triggerAcquire](#triggeracquire)'s `editions`.

***

### approveLibraryConsent()

```ts
function approveLibraryConsent(body): Promise<{
  consent: RemoteConsentView;
}>;
```

Approves an owner plugin's request, optionally narrowed. Only what the
request asks for can be approved.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`RemoteApprovalBody`](#remoteapprovalbody) | The request reviewed and what to leave out. |

#### Returns

`Promise`\<\{
  `consent`: [`RemoteConsentView`](#remoteconsentview);
\}\>

The consent row after approval.

***

### approvePluginConsent()

```ts
function approvePluginConsent(
   id, 
   grant?, 
   pluginKey?, 
   settingDestinations?, 
   turnOff?
): Promise<PluginConsentResponse>;
```

Approves network consent for a plugin.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Display alias from Settings. |
| `grant?` | \{ `addressCidrs?`: `string`[]; `allowUndeclaredPublicRedirects?`: `boolean`; `bindings`: `string`[]; `bucketTargets?`: `Record`\<`string`, [`BucketTarget`](#buckettarget)\>; `compatibilityFlags`: `string`[]; `cpuCores?`: `number`; `cpuMs?`: `number`; `diskMib?`: `number`; `domains`: `string`[]; `extraProcesses?`: `number`; `hostFileTargets?`: `Record`\<`string`, `string`\>; `memoryMib?`: `number`; `networkMode`: `string`; `ownUserAgentHosts?`: `string`[]; `scopes?`: `string`[]; `subrequests?`: `number`; `tcp?`: `object`[]; \} | Operator-approved grant overlay; omitted fields keep defaults. |
| `grant.addressCidrs?` | `string`[] | - |
| `grant.allowUndeclaredPublicRedirects?` | `boolean` | - |
| `grant.bindings` | `string`[] | - |
| `grant.bucketTargets?` | `Record`\<`string`, [`BucketTarget`](#buckettarget)\> | Bucket binding to the destination and prefix it maps to. |
| `grant.compatibilityFlags` | `string`[] | - |
| `grant.cpuCores?` | `number` | - |
| `grant.cpuMs?` | `number` | - |
| `grant.diskMib?` | `number` | - |
| `grant.domains` | `string`[] | - |
| `grant.extraProcesses?` | `number` | - |
| `grant.hostFileTargets?` | `Record`\<`string`, `string`\> | Manifest path to the operator's target; an empty value reads the manifest path. |
| `grant.memoryMib?` | `number` | - |
| `grant.networkMode` | `string` | - |
| `grant.ownUserAgentHosts?` | `string`[] | - |
| `grant.scopes?` | `string`[] | Scopes to approve; a requested one left out is refused. |
| `grant.subrequests?` | `number` | - |
| `grant.tcp?` | `object`[] | - |
| `pluginKey?` | `string` | Provenance-qualified PluginKey when the alias is ambiguous. |
| `settingDestinations?` | [`PluginSettingDestinationApproval`](#pluginsettingdestinationapproval)[] | Setting destinations to approve; one left out stays pending, and omitting the list keeps earlier approvals that a setting still names. |
| `turnOff?` | `boolean` | Accept that `scopes` leaves out one the plugin needs, which turns the plugin off; without it the server refuses such an approval. |

#### Returns

`Promise`\<[`PluginConsentResponse`](#pluginconsentresponse)\>

Updated consent response after approval.

***

### approveRecovery()

```ts
function approveRecovery(id, startedAt): Promise<void>;
```

Approves a user's pending recovery, only while it is the one reviewed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |
| `startedAt` | `string` | The reviewed recovery's `started_at`; the library answers `409` `recovery_changed` when it started again since. |

#### Returns

`Promise`\<`void`\>

Resolves once the recovery completed.

***

### authMe()

```ts
function authMe(): Promise<AuthSession>;
```

Loads the current session from `GET /api/auth/me`.

A 503 with `Retry-After` (the session could not be checked yet) is asked
again a few times; only a 401 means signed out.

#### Returns

`Promise`\<[`AuthSession`](#authsession)\>

Anonymous session when the response is 401.

#### Throws

When the check fails or times out, which is not a
  sign-out.

***

### authMeUntilAnswered()

```ts
function authMeUntilAnswered(
   stopped, 
   check?, 
   sleep?
): Promise<AuthSession | null>;
```

Asks [authMe](#authme) until it answers, backing off between attempts.

A check that timed out, could not reach the server, or found it busy
(502, 503 or 504) is not a sign-out, so the app keeps its loading screen
and asks again rather than showing the sign-in page to someone whose
session is fine. Waits 1 s, 2 s, 4 s … up to 10 s. Any other failure is
thrown to the caller.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `stopped` | () => `boolean` | `undefined` | True once the caller no longer wants the answer. |
| `check?` | () => `Promise`\<[`AuthSession`](#authsession)\> | `authMe` | Performs one session check (defaults to [authMe](#authme)). |
| `sleep?` | (`ms`) => `Promise`\<`void`\> | `...` | Waits the given milliseconds (defaults to a timer). |

#### Returns

`Promise`\<[`AuthSession`](#authsession) \| `null`\>

The session, or null when `stopped` turned true first.

#### Throws

When the check fails in a way asking again cannot fix.

***

### availableThroughLabel()

```ts
function availableThroughLabel(through): string | null;
```

One line naming the branches a title is available through.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `through` | [`BranchAvailability`](#branchavailability)[] \| `undefined` | The title's branch availability. |

#### Returns

`string` \| `null`

For example "Available through Riley's branch", or `null` when
  no branch lists the title.

***

### beforeSignOut()

```ts
function beforeSignOut(task, after?): () => void;
```

Registers work that must finish while the signed-in identity still
holds, such as the player's last position report.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `task` | () => `Promise`\<`void`\> | Run twice at the start of every sign-out and before impersonation starts or stops, so it must do nothing when there is nothing left to finish, and awaited for up to [BEFORE\_SIGN\_OUT\_WAIT\_MS](#before_sign_out_wait_ms). A task that fails, throws or takes longer does not stop the change. |
| `after?` | () => `void` | Run once the request that changes the identity has answered or failed, to take back whatever `task` held off meanwhile (the player starts no book in between). |

#### Returns

Removes the task and `after`.

() => `void`

***

### bootstrapAdministrator()

```ts
function bootstrapAdministrator(body): Promise<BootstrapAdministratorResponse>;
```

Creates the first Owner account when no owners (or legacy administrators) exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `display_name?`: `string`; `email?`: `string`; `login_name?`: `string`; `password?`: `string`; \} | Optional display/login/email/password fields for the new owner. |
| `body.display_name?` | `string` | - |
| `body.email?` | `string` | - |
| `body.login_name?` | `string` | - |
| `body.password?` | `string` | - |

#### Returns

`Promise`\<[`BootstrapAdministratorResponse`](#bootstrapadministratorresponse)\>

Bootstrap result including the one-time invite magic link.

***

### branchesToAsk()

```ts
function branchesToAsk(through): object[];
```

The distinct branches a title is available through, one entry per
branch, in the order given, with the label to ask each by.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `through` | [`BranchAvailability`](#branchavailability)[] \| `undefined` | The title's branch availability. |

#### Returns

`object`[]

For example `[{ node_id, work_id, label: "Riley's branch" }]`.

***

### cancelEventDelivery()

```ts
function cancelEventDelivery(id): Promise<ActionResponse>;
```

Cancels a pending delivery or flags a running one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Delivery id (`{eventId}:{pluginId}`). |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack from the daemon.

***

### cancelJob()

```ts
function cancelJob(id): Promise<ActionResponse>;
```

Requests cancel of a pending job or cooperative stop of a running job.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Durable job id from `/api/jobs`. |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack including the job id.

***

### cancelRecovery()

```ts
function cancelRecovery(token): Promise<void>;
```

Cancels a recovery from the link in one of its notices. Needs no
sign-in, and answers the same whether or not anything was cancelled.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | The token from the link. |

#### Returns

`Promise`\<`void`\>

Resolves once the library answered.

***

### checkNotifierDeliverability()

```ts
function checkNotifierDeliverability(instanceId): Promise<DeliverabilityReport>;
```

Asks a notifier to check how well its messages would be delivered: it
sends a sample through each checker it supports and merges the results.
Takes up to two minutes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | The notifier's plugin instance id. |

#### Returns

`Promise`\<[`DeliverabilityReport`](#deliverabilityreport)\>

The checks and the merged advice.

***

### checkPasswordReset()

```ts
function checkPasswordReset(token): Promise<ResetLinkState>;
```

Checks a password-reset link without using it up.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | The token from the link. |

#### Returns

`Promise`\<[`ResetLinkState`](#resetlinkstate)\>

The second factor finishing the reset asks for, and whether a
  recovery code may stand in for it.

***

### coverSrc()

```ts
function coverSrc(path, size): string | null;
```

The same-origin URL of one processed size of a remote cover.

The daemon hands out `cover_path` (`/api/covers/<token>`) for every remote
`https` cover, so the web app never loads `cover_url` from another site.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` \| `null` \| `undefined` | A `cover_path` from an API response. |
| `size` | [`CoverSize`](#coversize) | The size to load. |

#### Returns

`string` \| `null`

The image URL, or `null` when there is no usable path.

***

### createOidcClient()

```ts
function createOidcClient(body): Promise<OidcAsClient>;
```

Creates an OIDC client. Confidential clients return `client_secret` once.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`OidcAsClientWrite`](#oidcasclientwrite) | Client id, redirects, token policy. |

#### Returns

`Promise`\<[`OidcAsClient`](#oidcasclient)\>

Created client; confidential clients include `client_secret` once.

***

### createUser()

```ts
function createUser(body): Promise<UserMutationResponse>;
```

Creates a first-party Bookclerk user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `display_name?`: `string`; `email?`: `string`; `login_name?`: `string`; `mint_invite?`: `boolean`; `password?`: `string`; `role?`: `string`; \} | Role, profile fields, optional password, and invite choice. |
| `body.display_name?` | `string` | - |
| `body.email?` | `string` | - |
| `body.login_name?` | `string` | - |
| `body.mint_invite?` | `boolean` | - |
| `body.password?` | `string` | - |
| `body.role?` | `string` | - |

#### Returns

`Promise`\<[`UserMutationResponse`](#usermutationresponse)\>

Created user plus optional one-time claim ticket.

***

### createWishlistItem()

```ts
function createWishlistItem(body): Promise<TitleRequest>;
```

Adds a title to the current user's wishlist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `asin?`: `string`; `authors?`: `string`; `cover_url?`: `string` \| `null`; `description?`: `string` \| `null`; `genres?`: `string` \| `null`; `isbn?`: `string`; `language?`: `string` \| `null`; `length_minutes?`: `number` \| `null`; `narrators?`: `string` \| `null`; `notes?`: `string`; `published_at?`: `string` \| `null`; `publisher?`: `string` \| `null`; `purchase_hints?`: [`PurchaseHint`](#purchasehint)[]; `queue_entry?`: [`QueueEntryRef`](#queueentryref); `series?`: `string` \| `null`; `series_index?`: `string` \| `null`; `store_editions?`: [`StoreEdition`](#storeedition)[]; `subtitle?`: `string` \| `null`; `title`: `string`; \} | Title fields, optional catalog enrichment, and the request queue's entry when the wish joins one. |
| `body.asin?` | `string` | - |
| `body.authors?` | `string` | - |
| `body.cover_url?` | `string` \| `null` | - |
| `body.description?` | `string` \| `null` | - |
| `body.genres?` | `string` \| `null` | - |
| `body.isbn?` | `string` | - |
| `body.language?` | `string` \| `null` | - |
| `body.length_minutes?` | `number` \| `null` | - |
| `body.narrators?` | `string` \| `null` | - |
| `body.notes?` | `string` | - |
| `body.published_at?` | `string` \| `null` | - |
| `body.publisher?` | `string` \| `null` | - |
| `body.purchase_hints?` | [`PurchaseHint`](#purchasehint)[] | - |
| `body.queue_entry?` | [`QueueEntryRef`](#queueentryref) | - |
| `body.series?` | `string` \| `null` | - |
| `body.series_index?` | `string` \| `null` | - |
| `body.store_editions?` | [`StoreEdition`](#storeedition)[] | - |
| `body.subtitle?` | `string` \| `null` | - |
| `body.title` | `string` | - |

#### Returns

`Promise`\<[`TitleRequest`](#titlerequest)\>

Created title-request row.

***

### deleteDiagnosticsReport()

```ts
function deleteDiagnosticsReport(reportId): Promise<number>;
```

Deletes the collector's stored copy of a sent report; its summary and issue
links stay (operator only).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reportId` | `string` | The report's ID. |

#### Returns

`Promise`\<`number`\>

When the copy was deleted, Unix milliseconds.

***

### deleteOidcClient()

```ts
function deleteOidcClient(clientId): Promise<void>;
```

Deletes a registered OIDC client (operator or elevated Owner only).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `clientId` | `string` | Client to remove. |

#### Returns

`Promise`\<`void`\>

Resolves when the client is removed.

***

### deletePasskey()

```ts
function deletePasskey(id, currentPassword?): Promise<void>;
```

Delete a passkey owned by the current User.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | - |
| `currentPassword?` | `string` | - |

#### Returns

`Promise`\<`void`\>

***

### deletePluginPlacement()

```ts
function deletePluginPlacement(instanceId): Promise<{
  deleted: boolean;
  plugin_instance_id: string;
}>;
```

Drops an instance's placement: its deployments stay as they are and the
Enabled switch manages them again.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |

#### Returns

`Promise`\<\{
  `deleted`: `boolean`;
  `plugin_instance_id`: `string`;
\}\>

Whether a placement was removed.

***

### deleteProfileAvatar()

```ts
function deleteProfileAvatar(): Promise<void>;
```

Removes the signed-in user's stored profile picture.

#### Returns

`Promise`\<`void`\>

***

### deleteUser()

```ts
function deleteUser(id): Promise<{
  ok: boolean;
}>;
```

Deletes a first-party user (operator / administrator provisioner).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |

#### Returns

`Promise`\<\{
  `ok`: `boolean`;
\}\>

Ack payload.

***

### deprovisionPluginInstance()

```ts
function deprovisionPluginInstance(instanceId, token?): Promise<{
  deprovisioned: boolean;
  plugin_instance_id: string;
}>;
```

Asks an instance's plugin to remove what its guided setup created.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |
| `token?` | `string` | A fresh API token when the stored credentials cannot do it; omitted to use them. |

#### Returns

`Promise`\<\{
  `deprovisioned`: `boolean`;
  `plugin_instance_id`: `string`;
\}\>

Confirmation that the plugin removed it.

***

### disableTotp()

```ts
function disableTotp(currentPassword?): Promise<void>;
```

Disables TOTP for the current user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `currentPassword?` | `string` | Required when the portal session is older than the reauth window. |

#### Returns

`Promise`\<`void`\>

Resolves when TOTP is disabled.

***

### editionCoverUrl()

```ts
function editionCoverUrl(editionId): string;
```

Builds the authenticated URL of the cover an acquire wrote beside an
edition's file (404 when this node has none).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `editionId` | `string` | Edition id. |

#### Returns

`string`

Relative URL under `/api/library/editions/.../cover`.

***

### editionSampleUrl()

```ts
function editionSampleUrl(editionId): string;
```

Builds the authenticated URL of a short sample the daemon cuts from an
edition this node can play, in MP3 unless `?format=` names another of the
offered formats. Hearing it records no listening progress
and does not feed recommendations; it answers 404 or 422 (`no_sample`)
when there is nothing here to cut from and 503 when cutting is
unavailable.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `editionId` | `string` | Edition id. |

#### Returns

`string`

Relative URL under `/api/library/editions/.../sample`.

***

### elevate()

```ts
function elevate(password): Promise<void>;
```

Temporarily elevates an Owner session after password re-authentication.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `password` | `string` | The Owner's account password. |

#### Returns

`Promise`\<`void`\>

Resolves when elevation succeeds.

***

### emailUserInvite()

```ts
function emailUserInvite(id): Promise<{
  mail_id: string;
}>;
```

Mails a user a new invite.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |

#### Returns

`Promise`\<\{
  `mail_id`: `string`;
\}\>

The queued message's id.

***

### endElevation()

```ts
function endElevation(): Promise<void>;
```

Ends an elevated operator window on a user session.

#### Returns

`Promise`\<`void`\>

Resolves when elevation is cleared.

***

### fetchAccountMailLog()

```ts
function fetchAccountMailLog(cursor): Promise<{
  messages: AccountMailView[];
  next_cursor: string | null;
}>;
```

Reads one page of the account mail that was sent, newest first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `cursor` | `string` \| `null` | `next_cursor` of the previous page, or `null` for the first. |

#### Returns

`Promise`\<\{
  `messages`: `AccountMailView`[];
  `next_cursor`: `string` \| `null`;
\}\>

The page.

***

### fetchCatalogListing()

```ts
function fetchCatalogListing(): Promise<CatalogListingView>;
```

Whether the signed-in user's books are listed to the libraries this
server is a branch of (`GET /api/auth/profile/catalog-listing`).

#### Returns

`Promise`\<[`CatalogListingView`](#cataloglistingview)\>

The choice, and how many libraries it applies to.

***

### fetchDeliveries()

```ts
function fetchDeliveries(instanceId, cursor): Promise<{
  deliveries: DeliveryView[];
  next_cursor: string | null;
}>;
```

Reads one page of the messages a notifier sent, newest first.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | The notifier's plugin instance id. |
| `cursor` | `string` \| `null` | `next_cursor` of the previous page, or `null` for the first. |

#### Returns

`Promise`\<\{
  `deliveries`: `DeliveryView`[];
  `next_cursor`: `string` \| `null`;
\}\>

The page.

***

### fetchDiagnosticsReport()

```ts
function fetchDiagnosticsReport(reportId): Promise<DiagnosticsReportLookup>;
```

Reads a sent report back from the collector with its access code (operator only).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `reportId` | `string` | The report's ID. |

#### Returns

`Promise`\<[`DiagnosticsReportLookup`](#diagnosticsreportlookup)\>

The report, its issues and its fix.

***

### fetchDiagnosticsReports()

```ts
function fetchDiagnosticsReports(): Promise<DiagnosticsReport[]>;
```

Lists the diagnostics reports this install sent (operator only).

#### Returns

`Promise`\<[`DiagnosticsReport`](#diagnosticsreport)[]\>

Reports, newest first (the install keeps the last 200).

***

### fetchDiscoverFeed()

```ts
function fetchDiscoverFeed(): Promise<DiscoverFeed>;
```

Loads the caller's stored Discover shelves.

#### Returns

`Promise`\<[`DiscoverFeed`](#discoverfeed)\>

Discover feed payload; `state` says whether shelves are still being prepared.

***

### fetchDiscoverShelf()

```ts
function fetchDiscoverShelf(shelfId, page): Promise<DiscoverShelfPage>;
```

Loads one page of a stored Discover shelf, for its See all view.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shelfId` | `string` | The shelf's id, as the feed gives it. |
| `page` | \{ `limit`: `number`; `offset`: `number`; `sort`: [`ShelfSort`](#shelfsort); \} | Where the page starts, how many titles it holds and how they are ordered. |
| `page.limit` | `number` | - |
| `page.offset` | `number` | - |
| `page.sort` | [`ShelfSort`](#shelfsort) | - |

#### Returns

`Promise`\<[`DiscoverShelfPage`](#discovershelfpage)\>

The page; a shelf the stored feed no longer holds is a 404 error.

***

### fetchEventDeliveries()

```ts
function fetchEventDeliveries(): Promise<EventDeliveryInfo[]>;
```

Lists the plugin deliveries that are not finished, the stopped ones first.

#### Returns

`Promise`\<[`EventDeliveryInfo`](#eventdeliveryinfo)[]\>

Delivery rows from `/api/events/deliveries`.

***

### fetchFacetValues()

```ts
function fetchFacetValues(facet, cursor?): Promise<FacetValuesPage>;
```

Fetches one page of a facet's values across the library's held works.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `facet` | \| `"source"` \| `"tag"` \| `"status"` \| `"author"` \| `"series"` \| `"narrator"` \| `"genre"` \| `"publisher"` \| `"library_tag"` \| `"collection"` \| `"format"` | The facet (not one of [FixedFacet](#fixedfacet)), or `format` for how many works the library has in each format. |
| `cursor?` | `string` | The previous page's `next_cursor`; omitted for the first. |

#### Returns

`Promise`\<[`FacetValuesPage`](#facetvaluespage)\>

The page and the next page's cursor.

***

### fetchFollows()

```ts
function fetchFollows(): Promise<Follow[]>;
```

Lists what the caller follows, by kind and then name.

#### Returns

`Promise`\<[`Follow`](#follow)[]\>

The follows.

***

### fetchInbox()

```ts
function fetchInbox(options?): Promise<InboxPageView>;
```

Reads one page of the signed-in person's notification inbox.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `cursor?`: `string` \| `null`; `limit?`: `number`; \} | `cursor` from the previous page and a page size. |
| `options.cursor?` | `string` \| `null` | - |
| `options.limit?` | `number` | - |

#### Returns

`Promise`\<`InboxPageView`\>

The page, malformed entries dropped.

***

### fetchJobs()

```ts
function fetchJobs(): Promise<JobInfo[]>;
```

Lists the library's jobs: recent ones, and older ones that still wait,
run or need someone.

#### Returns

`Promise`\<[`JobInfo`](#jobinfo)[]\>

Job rows from `/api/jobs` (newest first as returned by the daemon).

***

### fetchLibraryEntities()

```ts
function fetchLibraryEntities(
   kind, 
   format, 
   cursor?
): Promise<EntityBrowsePage>;
```

Reads one page of the Library's series, authors or narrators.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `kind` | [`EntityListKind`](#entitylistkind) | Which list. |
| `format` | [`WorkFormat`](#workformat) \| `null` | Count only the works the library has in this format; `null` for every work. |
| `cursor?` | `string` | The previous page's `next_cursor`. |

#### Returns

`Promise`\<[`EntityBrowsePage`](#entitybrowsepage)\>

The page.

***

### fetchLibraryStatus()

```ts
function fetchLibraryStatus(): Promise<LibraryStatusResponse>;
```

Library health every node administrator may see, with detail for the
caller's visible nodes.

#### Returns

`Promise`\<[`LibraryStatusResponse`](#librarystatusresponse)\>

Library summary, visible nodes, and the caller's capabilities.

***

### fetchMeaningStatus()

```ts
function fetchMeaningStatus(): Promise<MeaningStatus>;
```

Asks whether the library can be searched by meaning and whether similar
works can be listed.

#### Returns

`Promise`\<[`MeaningStatus`](#meaningstatus)\>

The state of each.

***

### fetchMfaPolicy()

```ts
function fetchMfaPolicy(): Promise<{
  require_second_factor: boolean;
}>;
```

Host-wide password second-factor policy (`daemon.auth.require_second_factor`).

#### Returns

`Promise`\<\{
  `require_second_factor`: `boolean`;
\}\>

Whether password login requires a second factor.

***

### fetchMyTaste()

```ts
function fetchMyTaste(): Promise<MyTaste>;
```

Fetches the viewer's taste: its axes, their works and the viewer's choices.

#### Returns

`Promise`\<[`MyTaste`](#mytaste)\>

The taste, or the reason there is none to show.

***

### fetchObservabilityTrace()

```ts
function fetchObservabilityTrace(
   traceId, 
   start?, 
   signal?
): Promise<ObservabilityTraceResponse>;
```

Reads one trace's spans and the log records written inside it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `traceId` | `string` | 32 hex digits. |
| `start?` | `string` | RFC 3339 time of the oldest record to read; a day ago when left out. |
| `signal?` | `AbortSignal` | Aborts the request. |

#### Returns

`Promise`\<[`ObservabilityTraceResponse`](#observabilitytraceresponse)\>

The trace's spans and logs.

***

### fetchOidcConfig()

```ts
function fetchOidcConfig(): Promise<OidcBrokerConfigView>;
```

Owner/operator identity-broker configuration (secrets redacted).

#### Returns

`Promise`\<[`OidcBrokerConfigView`](#oidcbrokerconfigview)\>

Enabled flag, callback URL, and provider rows.

***

### fetchPersonPage()

```ts
function fetchPersonPage(id): Promise<PersonPage>;
```

Reads a person's page: what they wrote, read and host.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The person's id. |

#### Returns

`Promise`\<[`PersonPage`](#personpage)\>

The page.

***

### fetchPluginConsent()

```ts
function fetchPluginConsent(id, pluginKey?): Promise<PluginConsentResponse>;
```

Loads network/capability consent status for a plugin before enable.

Call from Settings when an operator reviews domains/bindings that still need
approval; `covered` is false until approvePluginConsent succeeds.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Display alias from Settings. |
| `pluginKey?` | `string` | Provenance-qualified PluginKey when the alias is ambiguous. |

#### Returns

`Promise`\<[`PluginConsentResponse`](#pluginconsentresponse)\>

Current consent request payload and whether it already covers the ask.

***

### fetchPluginInstanceConfig()

```ts
function fetchPluginInstanceConfig(instanceId): Promise<PluginInstanceConfig>;
```

Reads a plugin instance's stored document.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |

#### Returns

`Promise`\<[`PluginInstanceConfig`](#plugininstanceconfig)\>

Stored settings, secret refs, and the document revision.

***

### fetchPluginInstanceProvisioning()

```ts
function fetchPluginInstanceProvisioning(instanceId): Promise<ProvisioningView | null>;
```

Reads whether an instance's plugin offers a guided setup on this server.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |

#### Returns

`Promise`\<[`ProvisioningView`](#provisioningview) \| `null`\>

The plugin's `[provisioning]` table, or `null` when it has none.

***

### fetchPluginNames()

```ts
function fetchPluginNames(): Promise<PluginNames>;
```

What each plugin is called, by whatever a job, a delivery or a stored
record may refer to it by: its plugin key, its id or an instance's id.

#### Returns

`Promise`\<`PluginNames`\>

The names of the plugins installed on this branch.

***

### fetchPreferences()

```ts
function fetchPreferences(): Promise<UserPreferences>;
```

Loads the signed-in user's preferences.

#### Returns

`Promise`\<[`UserPreferences`](#userpreferences)\>

Normalized [UserPreferences](#userpreferences).

***

### fetchPriceHistory()

```ts
function fetchPriceHistory(body): Promise<PriceHistory>;
```

What a title cost at each store, from the prices the library kept. No
store is asked.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`PurchaseHintsQuery`](#purchasehintsquery) | The title, as for [fetchPurchaseHints](#fetchpurchasehints). |

#### Returns

`Promise`\<[`PriceHistory`](#pricehistory)\>

The histories; none for a viewer who may not see prices.

***

### fetchPurchaseHints()

```ts
function fetchPurchaseHints(body): Promise<PurchaseHintsResponse>;
```

Resolves purchase hints through a batch shared with every other card.

Lookups asked close together go out as one batch request, one batch at a
time, after the covers on screen have loaded (see `lookupBatcher.ts`).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`PurchaseHintsQuery`](#purchasehintsquery) | Title identity and optional candidate edition. |

#### Returns

`Promise`\<[`PurchaseHintsResponse`](#purchasehintsresponse)\>

Hints list plus optional best pick (client-cached).

***

### fetchRecoveryCodeCount()

```ts
function fetchRecoveryCodeCount(): Promise<number>;
```

How many unused recovery codes the current user has.

#### Returns

`Promise`\<`number`\>

The count; 0 without a second factor.

***

### fetchRequestQueue()

```ts
function fetchRequestQueue(): Promise<GlobalQueueEntry[]>;
```

Loads the global request queue (shared demand).

#### Returns

`Promise`\<[`GlobalQueueEntry`](#globalqueueentry)[]\>

Aggregated queue entries.

***

### fetchRetryingBusy()

```ts
function fetchRetryingBusy(
   input, 
   init, 
   fetcher?, 
   sleep?
): Promise<Response>;
```

Fetches a read, asking again while the daemon answers 503 with
`Retry-After`.

The daemon answers that way when it could not check the session yet (a
busy library, as on a small server that is still starting), which is not
the same as being signed out. Only for GET requests, which are safe to
repeat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `input` | `string` | Request URL. |
| `init` | `RequestInit` \| `undefined` | Request options; the method must be GET. |
| `fetcher?` | (`input`, `init?`) => `Promise`\<`Response`\> | Performs one request (defaults to `fetch`). |
| `sleep?` | (`ms`) => `Promise`\<`void`\> | Waits the given milliseconds (defaults to a timer). |

#### Returns

`Promise`\<`Response`\>

The first response that is not such a 503, or the last 503.

***

### fetchSeriesPage()

```ts
function fetchSeriesPage(id, track?): Promise<SeriesPage>;
```

Reads a series page.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The series' id. |
| `track?` | `string` | The `key` of the track to show; omit for the one the library holds most of. |

#### Returns

`Promise`\<[`SeriesPage`](#seriespage)\>

The page.

***

### fetchSettings()

```ts
function fetchSettings(): Promise<SettingsResponse>;
```

Loads operator settings groups and plugin option schemas for the Settings page.

#### Returns

`Promise`\<[`SettingsResponse`](#settingsresponse)\>

Core settings plus per-plugin option groups.

***

### fetchSigninMethods()

```ts
function fetchSigninMethods(): Promise<{
  integrations: object[];
  oidc: OidcProvider[];
  operator_token: boolean;
  require_second_factor: boolean;
}>;
```

Public sign-in picker (operator-token availability, SSO, integration logins).

#### Returns

`Promise`\<\{
  `integrations`: `object`[];
  `oidc`: [`OidcProvider`](#oidcprovider)[];
  `operator_token`: `boolean`;
  `require_second_factor`: `boolean`;
\}\>

Whether SPA operator-token login is offered, plus IdP and integration buttons.

***

### fetchSimilarEntities()

```ts
function fetchSimilarEntities(kind, id): Promise<SimilarEntities>;
```

Reads what a series or person is known for and who or what is most like
it. Slower than the page itself, so ask once that is shown.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `kind` | [`EntityKind`](#entitykind) | The kind of page. |
| `id` | `string` | The series' or person's id. |

#### Returns

`Promise`\<[`SimilarEntities`](#similarentities)\>

The answer.

***

### fetchSimilarWorks()

```ts
function fetchSimilarWorks(id, limit?): Promise<SimilarWorks>;
```

Fetches the held works most like one work, by what their descriptions
mean.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `id` | `string` | `undefined` | Work id. |
| `limit?` | `number` | `12` | Most works to list (the daemon caps it at 40). |

#### Returns

`Promise`\<[`SimilarWorks`](#similarworks)\>

The works, or the reason there are none.

***

### fetchStatus()

```ts
function fetchStatus(): Promise<StatusResponse>;
```

Loads aggregate library status counters.

#### Returns

`Promise`\<[`StatusResponse`](#statusresponse)\>

Status payload for the jobs strip / library header.

***

### fetchTasteRadar()

```ts
function fetchTasteRadar(query): Promise<TasteRadar>;
```

Asks how close one book is to each part of the viewer's taste.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query` | [`TasteRadarQuery`](#tasteradarquery) | The library work, or what is known of a store title. |

#### Returns

`Promise`\<[`TasteRadar`](#tasteradar)\>

The radar, or the reason it has no axes.

***

### fetchTitleMeta()

```ts
function fetchTitleMeta(body): Promise<TitleMeta | null>;
```

Fetches title metadata through a batch shared with every other card (see
[fetchPurchaseHints](#fetchpurchasehints)).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`TitleMetaQuery`](#titlemetaquery) | Title identity fields. |

#### Returns

`Promise`\<[`TitleMeta`](#titlemeta) \| `null`\>

Metadata or `null` when none matched (client-cached).

***

### fetchTitleMetaBatch()

```ts
function fetchTitleMetaBatch(queries): Promise<(TitleMeta | null)[]>;
```

Batch title-meta fetch (order preserved); shares the client TTL cache with singles.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `queries` | [`TitleMetaQuery`](#titlemetaquery)[] | Parallel title-meta queries. |

#### Returns

`Promise`\<([`TitleMeta`](#titlemeta) \| `null`)[]\>

Metadata (or `null`) aligned with `queries`.

***

### fetchTitleReviews()

```ts
function fetchTitleReviews(body): Promise<TitleReviewsPage>;
```

Loads a page of Audible customer reviews for title detail infinite scroll.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`TitleReviewsQuery`](#titlereviewsquery) | ASIN, region, page, and sort. |

#### Returns

`Promise`\<[`TitleReviewsPage`](#titlereviewspage)\>

Reviews page payload.

***

### fetchTitleSample()

```ts
function fetchTitleSample(body): Promise<TitleSample>;
```

Asks the daemon which sample a title's details can play: one cut from
the held edition, else a storefront's public sample, else none.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`TitleSampleQuery`](#titlesamplequery) | The title, as sent to title-meta, and the held edition. |

#### Returns

`Promise`\<[`TitleSample`](#titlesample)\>

The daemon's answer.

***

### fetchTotpStatus()

```ts
function fetchTotpStatus(): Promise<{
  enabled: boolean;
}>;
```

Whether TOTP is confirmed for the current user.

#### Returns

`Promise`\<\{
  `enabled`: `boolean`;
\}\>

`{ enabled }` for the signed-in user.

***

### fetchWishlist()

```ts
function fetchWishlist(): Promise<Wish[]>;
```

Loads the current user's wishlist items.

#### Returns

`Promise`\<[`Wish`](#wish)[]\>

Title-request rows.

***

### fetchWithTimeout()

```ts
function fetchWithTimeout(
   input, 
   init, 
   ms, 
   label
): Promise<Response>;
```

Sends a request that gives up after a while.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `input` | `URL` \| `RequestInfo` | The address. |
| `init` | `RequestInit` \| `undefined` | The request's options; its own signal is not used. |
| `ms` | `number` | How long to wait for the answer's headers, in milliseconds. |
| `label` | `string` | What was asked for, to say in the error. |

#### Returns

`Promise`\<`Response`\>

The answer, whatever its status.

#### Throws

ApiError With status 504 when the time is up.

***

### fetchWork()

```ts
function fetchWork(id): Promise<WorkDetail>;
```

Fetches one work with its editions, listings, holdings and own state.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Work id. |

#### Returns

`Promise`\<[`WorkDetail`](#workdetail)\>

The work.

***

### fetchWorkEntities()

```ts
function fetchWorkEntities(workId): Promise<WorkEntities>;
```

Reads the series, authors and narrators of a work, for name links.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workId` | `string` | The work. |

#### Returns

`Promise`\<[`WorkEntities`](#workentities)\>

Its names with their page ids.

***

### fetchWorks()

```ts
function fetchWorks(query): Promise<WorksPage>;
```

Fetches one page of the library's works.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `query` | [`WorksQuery`](#worksquery) | Filters, order and the cursor of the page to read. |

#### Returns

`Promise`\<[`WorksPage`](#workspage)\>

The page and the next page's cursor.

***

### finishPasswordReset()

```ts
function finishPasswordReset(body): Promise<{
  revoked_sessions: number | null;
}>;
```

Finishes a password reset: sets the password and signs every device out.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `passkey?`: \{ `challenge_id`: `string`; `credential`: `Record`\<`string`, `unknown`\>; \}; `password`: `string`; `recovery_code?`: `string`; `token`: `string`; `totp_code?`: `string`; \} | The link's token, the new password, and the second factor the link asked for (a code or a passkey assertion) or a recovery code in its place, if any. |
| `body.passkey?` | \{ `challenge_id`: `string`; `credential`: `Record`\<`string`, `unknown`\>; \} | - |
| `body.passkey.challenge_id` | `string` | - |
| `body.passkey.credential` | `Record`\<`string`, `unknown`\> | - |
| `body.password` | `string` | - |
| `body.recovery_code?` | `string` | - |
| `body.token` | `string` | - |
| `body.totp_code?` | `string` | - |

#### Returns

`Promise`\<\{
  `revoked_sessions`: `number` \| `null`;
\}\>

How many sessions were signed out.

***

### getAccountMail()

```ts
function getAccountMail(): Promise<AccountMailStatus>;
```

Reads account mail's settings and status.

#### Returns

`Promise`\<[`AccountMailStatus`](#accountmailstatus)\>

The status.

***

### getCollections()

```ts
function getCollections(): Promise<LibraryCollections>;
```

Reads the library's collections (operator, Owner or Administrator).

#### Returns

`Promise`\<[`LibraryCollections`](#librarycollections)\>

The collections.

***

### getDefaultAdminControls()

```ts
function getDefaultAdminControls(): Promise<{
  controls: AdminControls;
}>;
```

Reads the library's default Administrator switches.

#### Returns

`Promise`\<\{
  `controls`: [`AdminControls`](#admincontrols);
\}\>

The default.

***

### getDefaultControls()

```ts
function getDefaultControls(): Promise<{
  controls: MemberControls;
}>;
```

Reads the library's default member controls.

#### Returns

`Promise`\<\{
  `controls`: [`MemberControls`](#membercontrols);
\}\>

The default.

***

### getDefaultScope()

```ts
function getDefaultScope(): Promise<DefaultScope>;
```

Reads the library's default patron scope.

#### Returns

`Promise`\<[`DefaultScope`](#defaultscope)\>

The default.

***

### getRecoveryPolicy()

```ts
function getRecoveryPolicy(): Promise<RecoveryPolicy>;
```

Reads the delayed self-recovery policy (the operator or an Owner).

#### Returns

`Promise`\<[`RecoveryPolicy`](#recoverypolicy)\>

The waits.

***

### getUserAdminControls()

```ts
function getUserAdminControls(id): Promise<UserAdminControls>;
```

Reads what an Administrator may do.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |

#### Returns

`Promise`\<[`UserAdminControls`](#useradmincontrols)\>

The default, the Administrator's overrides and what applies.

***

### getUserControls()

```ts
function getUserControls(id): Promise<UserControls>;
```

Reads what a patron may do.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |

#### Returns

`Promise`\<[`UserControls`](#usercontrols)\>

The default, the patron's overrides and what applies.

***

### getUserScope()

```ts
function getUserScope(id): Promise<UserScope>;
```

Reads which part of the library a patron sees.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |

#### Returns

`Promise`\<[`UserScope`](#userscope)\>

The scope that applies and where it comes from.

***

### getWorkCopies()

```ts
function getWorkCopies(id): Promise<WorkCopies>;
```

Reads a work's stored copies and who supplied each (operator, Owner or
Administrator).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | A work. |

#### Returns

`Promise`\<[`WorkCopies`](#workcopies)\>

The copies.

***

### getWorkTags()

```ts
function getWorkTags(id): Promise<WorkTags>;
```

Reads a work's library tags (operator, Owner or Administrator).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | A top-level work. |

#### Returns

`Promise`\<[`WorkTags`](#worktags)\>

The tags.

***

### inLibraryLabel()

```ts
function inLibraryLabel(
   copy, 
   languages?, 
   locale?
): string | null;
```

The line a search row shows for a title the library already holds, with
the languages it holds the book in when they tell the reader something:
any for another edition (is it in a language they read?), and more than
one for this edition (a second reading came in the same file).

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `copy` | [`LibraryCopy`](#librarycopy) \| `null` \| `undefined` | `undefined` | The hit's `in_library` mark. |
| `languages?` | readonly `string`[] | `[]` | The hit's `library_languages`. |
| `locale?` | `string` | `undefined` | The reader's locale, for the language names. |

#### Returns

`string` \| `null`

"In your library", "Another edition in your library (German)",
  or `null` when the library holds neither.

***

### isApiError()

```ts
function isApiError(error): error is ApiError;
```

Narrows `unknown` to [ApiError](#apierror).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `error` | `unknown` | Caught value from a failed API call. |

#### Returns

`error is ApiError`

Whether `error` is an [ApiError](#apierror) instance.

***

### isDropFolder()

```ts
function isDropFolder(instanceId): Promise<boolean>;
```

Whether a storage instance is a drop folder, which Bookclerk takes books
from, rather than a destination it writes them to. Operator only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | The storage plugin's instance. |

#### Returns

`Promise`\<`boolean`\>

True for a drop folder.

***

### leaveIdentity()

```ts
function leaveIdentity(): Promise<void>;
```

Leaves an identity that another tab already changed: forgets the prices
looked up for it and ends the work registered with [beforeSignOut](#beforesignout),
so a book it was playing here stops.

#### Returns

`Promise`\<`void`\>

Resolves when that work settled or its wait ran out.

***

### listConfigNodes()

```ts
function listConfigNodes(): Promise<NodesResponse>;
```

Lists the nodes the caller may see: every node for an operator, the
owned ones for a node owner.

#### Returns

`Promise`\<[`NodesResponse`](#nodesresponse)\>

The serving node's id, the visible nodes, and what the caller may edit.

***

### listLibraryConsents()

```ts
function listLibraryConsents(): Promise<LibraryConsentsResponse>;
```

Lists the libraries this host is enrolled in and what each asks to
run here. Operator only.

#### Returns

`Promise`\<[`LibraryConsentsResponse`](#libraryconsentsresponse)\>

Links and consent rows.

***

### listNotifiers()

```ts
function listNotifiers(): Promise<NotifierOption[]>;
```

Lists the installed notifier instances (`GET /api/notifications/catalog`).

#### Returns

`Promise`\<[`NotifierOption`](#notifieroption)[]\>

The notifiers, in the server's order.

***

### listOidcClients()

```ts
function listOidcClients(): Promise<OidcAsClient[]>;
```

Lists Bookclerk-as-IdP clients (no plaintext secrets).

#### Returns

`Promise`\<[`OidcAsClient`](#oidcasclient)[]\>

Registered OAuth clients.

***

### listOidcIdentities()

```ts
function listOidcIdentities(): Promise<LinkedIdentity[]>;
```

Linked login identities for the current User.

#### Returns

`Promise`\<[`LinkedIdentity`](#linkedidentity)[]\>

***

### listOidcProviders()

```ts
function listOidcProviders(): Promise<{
  enabled: boolean;
  providers: OidcProvider[];
}>;
```

Public list of SSO providers for the login page.

#### Returns

`Promise`\<\{
  `enabled`: `boolean`;
  `providers`: [`OidcProvider`](#oidcprovider)[];
\}\>

***

### listPasskeys()

```ts
function listPasskeys(): Promise<ListedPasskey[]>;
```

Passkeys registered to the current User.

#### Returns

`Promise`\<[`ListedPasskey`](#listedpasskey)[]\>

***

### listRecoveries()

```ts
function listRecoveries(): Promise<PendingRecovery[]>;
```

Lists every pending recovery, following the pages.

#### Returns

`Promise`\<[`PendingRecovery`](#pendingrecovery)[]\>

The pending recoveries, by user id.

***

### listSessions()

```ts
function listSessions(): Promise<ListedSession[]>;
```

Lists sessions for the current principal.

#### Returns

`Promise`\<[`ListedSession`](#listedsession)[]\>

Active session rows.

***

### listUsers()

```ts
function listUsers(): Promise<ListedUser[]>;
```

Lists users for administrator settings.

#### Returns

`Promise`\<[`ListedUser`](#listeduser)[]\>

User rows (empty array when none).

***

### login()

```ts
function login(token): Promise<AuthSession>;
```

Signs in with the operator token via `POST /api/auth/login`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | Operator bearer token from `bookclerk daemon token`. |

#### Returns

`Promise`\<[`AuthSession`](#authsession)\>

Authenticated operator session (acquire enabled).

***

### logout()

```ts
function logout(): Promise<void>;
```

Clears the operator cookie session via `POST /api/auth/logout`.

#### Returns

`Promise`\<`void`\>

Resolves when the library answered that the sign-out is done.

#### Throws

When the library answers anything else.

***

### markInboxRead()

```ts
function markInboxRead(notificationId): Promise<number>;
```

Marks one inbox entry read, or the whole inbox when no id is given.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `notificationId` | `string` \| `null` | The entry to mark, or `null` for all of them. |

#### Returns

`Promise`\<`number`\>

How many entries changed.

***

### mintUserClaimTicket()

```ts
function mintUserClaimTicket(id): Promise<{
  claim_ticket: string;
  invite_url?: string | null;
  ok: boolean;
}>;
```

Mints a fresh one-time claim ticket for an existing active user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |

#### Returns

`Promise`\<\{
  `claim_ticket`: `string`;
  `invite_url?`: `string` \| `null`;
  `ok`: `boolean`;
\}\>

One-time claim ticket.

***

### noLongerIncluded()

```ts
function noLongerIncluded(work): boolean;
```

Whether `work` is held only on terms the store has ended: every holding
of it is a title the store keeps in the holder's library but no longer
lets them download or play (a membership title that left the catalog).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `work` | [`WorkDetail`](#workdetail) | A work's detail. |

#### Returns

`boolean`

True when it has holdings and none of them is still available.

***

### normalizeDiscoverLayout()

```ts
function normalizeDiscoverLayout(raw): DiscoverLayout;
```

Reads a stored Discover layout.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `unknown` | The value the server sent. |

#### Returns

[`DiscoverLayout`](#discoverlayout)

The layout; the usual one for a value this app does not know.

***

### normalizeLibraryLayout()

```ts
function normalizeLibraryLayout(raw): LibraryLayout;
```

The Library layout a stored or sent value names.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `unknown` | The value as the server sent it. |

#### Returns

[`LibraryLayout`](#librarylayout)

The layout, shelves for anything unknown.

***

### normalizeStoreSearchLayout()

```ts
function normalizeStoreSearchLayout(raw): StoreSearchLayout;
```

The store search layout a stored or sent value names.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `unknown` | The value as the server sent it. |

#### Returns

[`StoreSearchLayout`](#storesearchlayout)

The layout, covers for anything unknown.

***

### normalizeTasteChart()

```ts
function normalizeTasteChart(raw): TasteChart;
```

The chart a stored or sent value names.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `unknown` | The value as the server sent it. |

#### Returns

[`TasteChart`](#tastechart)

The chart, the treemap for anything unknown.

***

### parseJson()

```ts
function parseJson<T>(res): Promise<T>;
```

Reads a JSON answer, or throws what the daemon said.

#### Type Parameters

| Type Parameter |
| ------ |
| <a id="type-parameter-t"></a> `T` |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `res` | `Response` | The response. |

#### Returns

`Promise`\<`T`\>

The decoded body.

#### Throws

ApiError with the status and the daemon's message.

***

### passkeyElevateBegin()

```ts
function passkeyElevateBegin(): Promise<{
  challenge_id: string;
  publicKey: Record<string, unknown>;
}>;
```

Begin passkey Owner elevation.

#### Returns

`Promise`\<\{
  `challenge_id`: `string`;
  `publicKey`: `Record`\<`string`, `unknown`\>;
\}\>

***

### passkeyElevateFinish()

```ts
function passkeyElevateFinish(body): Promise<void>;
```

Finish passkey Owner elevation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `challenge_id`: `string`; `credential`: `Record`\<`string`, `unknown`\>; \} | - |
| `body.challenge_id` | `string` | - |
| `body.credential` | `Record`\<`string`, `unknown`\> | - |

#### Returns

`Promise`\<`void`\>

***

### passkeyLoginBegin()

```ts
function passkeyLoginBegin(login?): Promise<{
  challenge_id: string;
  publicKey: Record<string, unknown>;
}>;
```

Begins a passkey sign-in.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `login?` | `string` | The username or email to sign in as. Without one the browser offers the passkeys it holds for this site, and the one chosen names the account; a passkey the browser can't list needs the username. |

#### Returns

`Promise`\<\{
  `challenge_id`: `string`;
  `publicKey`: `Record`\<`string`, `unknown`\>;
\}\>

The challenge to answer.

***

### passkeyLoginFinish()

```ts
function passkeyLoginFinish(body): Promise<void>;
```

Finish passkey login (sets the portal session cookie).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `challenge_id`: `string`; `credential`: `Record`\<`string`, `unknown`\>; \} | - |
| `body.challenge_id` | `string` | - |
| `body.credential` | `Record`\<`string`, `unknown`\> | - |

#### Returns

`Promise`\<`void`\>

***

### passkeyRegisterBegin()

```ts
function passkeyRegisterBegin(currentPassword?): Promise<{
  challenge_id: string;
  publicKey: Record<string, unknown>;
}>;
```

Begin WebAuthn registration (authenticated).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `currentPassword?` | `string` | - |

#### Returns

`Promise`\<\{
  `challenge_id`: `string`;
  `publicKey`: `Record`\<`string`, `unknown`\>;
\}\>

***

### passkeyRegisterFinish()

```ts
function passkeyRegisterFinish(body): Promise<string[] | undefined>;
```

Finish WebAuthn registration.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `challenge_id`: `string`; `credential`: `Record`\<`string`, `unknown`\>; `name?`: `string`; \} | The challenge id, the browser's credential and an optional label. |
| `body.challenge_id` | `string` | - |
| `body.credential` | `Record`\<`string`, `unknown`\> | - |
| `body.name?` | `string` | - |

#### Returns

`Promise`\<`string`[] \| `undefined`\>

The ten recovery codes a first second factor brings, shown once;
  `undefined` when the user already had codes.

***

### passwordLogin()

```ts
function passwordLogin(login, password): Promise<{
  mfa?: {
     challenge_id: string;
     method: string;
  };
  ok: boolean;
}>;
```

Signs in with username/password via `POST /api/auth/password`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `login` | `string` | Username or email. |
| `password` | `string` | Account password. |

#### Returns

`Promise`\<\{
  `mfa?`: \{
     `challenge_id`: `string`;
     `method`: `string`;
  \};
  `ok`: `boolean`;
\}\>

Session cookie on success, or an MFA challenge when TOTP is enabled.

***

### passwordResetAvailable()

```ts
function passwordResetAvailable(): Promise<boolean>;
```

Whether the sign-in page may offer "Forgot password": account mail is set
up and a test message through it was delivered. Needs no sign-in.

#### Returns

`Promise`\<`boolean`\>

True when self-service password reset is on.

***

### passwordResetPasskeyBegin()

```ts
function passwordResetPasskeyBegin(token): Promise<{
  challenge_id: string;
  publicKey: Record<string, unknown>;
}>;
```

Begins the passkey step of a password reset.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | The token from the link. |

#### Returns

`Promise`\<\{
  `challenge_id`: `string`;
  `publicKey`: `Record`\<`string`, `unknown`\>;
\}\>

WebAuthn request options for the account's passkeys.

***

### patchDefaultAdminControls()

```ts
function patchDefaultAdminControls(changes): Promise<{
  controls: AdminControls;
}>;
```

Changes some of the library's default Administrator switches (Owner or operator only).

Only the named switches change, so a concurrent edit of another switch
is kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `changes` | `Partial`\<[`AdminControls`](#admincontrols)\> | The switches to change and their new values. |

#### Returns

`Promise`\<\{
  `controls`: [`AdminControls`](#admincontrols);
\}\>

The default after the change.

***

### patchDefaultControls()

```ts
function patchDefaultControls(changes): Promise<{
  controls: MemberControls;
}>;
```

Changes some of the library's default member controls.

Only the named controls change, so a concurrent edit of another control
is kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `changes` | `Partial`\<[`MemberControls`](#membercontrols)\> | The controls to change and their new values. |

#### Returns

`Promise`\<\{
  `controls`: [`MemberControls`](#membercontrols);
\}\>

The default after the change.

***

### patchPreferences()

```ts
function patchPreferences(body): Promise<UserPreferences>;
```

Partially updates the signed-in user's preferences.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `default_view?`: [`AppView`](#appview); `disabled_shelves?`: `string`[]; `discover_excluded_sources?`: `string`[]; `discover_language?`: `string` \| `null`; `discover_layout?`: [`DiscoverLayout`](#discoverlayout); `discover_sort?`: [`CatalogSearchSort`](#catalogsearchsort); `discover_sort_dir?`: `"desc"` \| `"asc"`; `library_layout?`: [`LibraryLayout`](#librarylayout); `show_taste_match?`: `boolean`; `store_search_layout?`: [`StoreSearchLayout`](#storesearchlayout); `taste_chart?`: [`TasteChart`](#tastechart); `theme?`: `ThemePreference`; \} | Fields to patch (`discover_language: null` clears to browser default). |
| `body.default_view?` | [`AppView`](#appview) | - |
| `body.disabled_shelves?` | `string`[] | - |
| `body.discover_excluded_sources?` | `string`[] | - |
| `body.discover_language?` | `string` \| `null` | Pass `null` to clear to browser default. |
| `body.discover_layout?` | [`DiscoverLayout`](#discoverlayout) | New Discover layout. |
| `body.discover_sort?` | [`CatalogSearchSort`](#catalogsearchsort) | - |
| `body.discover_sort_dir?` | `"desc"` \| `"asc"` | - |
| `body.library_layout?` | [`LibraryLayout`](#librarylayout) | - |
| `body.show_taste_match?` | `boolean` | - |
| `body.store_search_layout?` | [`StoreSearchLayout`](#storesearchlayout) | - |
| `body.taste_chart?` | [`TasteChart`](#tastechart) | - |
| `body.theme?` | `ThemePreference` | - |

#### Returns

`Promise`\<[`UserPreferences`](#userpreferences)\>

Updated preferences after save.

***

### patchProfile()

```ts
function patchProfile(body): Promise<{
  ok: boolean;
  user: AuthMeUser;
}>;
```

Updates the signed-in user's display name and/or email.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `avatar_source?`: `string`; `display_name?`: `string`; `email?`: `string`; \} | Fields to change; omitted keys are left unchanged. |
| `body.avatar_source?` | `string` | - |
| `body.display_name?` | `string` | - |
| `body.email?` | `string` | - |

#### Returns

`Promise`\<\{
  `ok`: `boolean`;
  `user`: [`AuthMeUser`](#authmeuser);
\}\>

Updated profile snapshot from the daemon.

***

### patchSettings()

```ts
function patchSettings(body): Promise<SettingsResponse>;
```

Writes bootstrap settings (`daemon`, `jail`, `[database]` keys) through
`PATCH /api/settings`. Plugin settings are not accepted here: they are
instance documents, written with [putPluginInstanceConfig](#putplugininstanceconfig).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `expected_output_revision?`: `number`; `settings`: [`SettingsUpdate`](#settingsupdate)[]; \} | Settings updates to apply. |
| `body.expected_output_revision?` | `number` | `core.output` revision the caller read; a stale value is rejected with 409. |
| `body.settings` | [`SettingsUpdate`](#settingsupdate)[] | - |

#### Returns

`Promise`\<[`SettingsResponse`](#settingsresponse)\>

The settings view after the write.

***

### patchUser()

```ts
function patchUser(id, body): Promise<UserMutationResponse>;
```

Updates a first-party user role, status, or profile fields.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id to patch. |
| `body` | \{ `display_name?`: `string`; `email?`: `string`; `login_name?`: `string`; `role?`: `string`; `status?`: `string`; \} | Partial user fields accepted by the daemon. |
| `body.display_name?` | `string` | - |
| `body.email?` | `string` | - |
| `body.login_name?` | `string` | - |
| `body.role?` | `string` | - |
| `body.status?` | `string` | - |

#### Returns

`Promise`\<[`UserMutationResponse`](#usermutationresponse)\>

Patched user row.

***

### patchUserAdminControls()

```ts
function patchUserAdminControls(id, changes): Promise<UserAdminControls>;
```

Changes some switches for one Administrator (Owner or operator only).

Only the named switches change, so a concurrent edit of another switch
is kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |
| `changes` | `Partial`\<`Record`\<[`AdminControl`](#admincontrol), [`AdminSwitchChoice`](#adminswitchchoice)\>\> | `on` or `off` for them alone, or `default` to follow the library's default. |

#### Returns

`Promise`\<[`UserAdminControls`](#useradmincontrols)\>

The switches after the change.

***

### patchUserControls()

```ts
function patchUserControls(id, changes): Promise<UserControls>;
```

Changes some controls for one patron.

Only the named controls change, so a concurrent edit of another control
is kept.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |
| `changes` | `Partial`\<`Record`\<[`MemberControl`](#membercontrol), [`ControlChoice`](#controlchoice)\>\> | `on` or `off` for them alone, or `default` to follow the library's default. |

#### Returns

`Promise`\<[`UserControls`](#usercontrols)\>

The controls after the change.

***

### portalConnections()

```ts
function portalConnections(): Promise<PortalConnections>;
```

Lists the current portal user's storefront connections, and the stores
they have a browser sign-in open for.

#### Returns

`Promise`\<[`PortalConnections`](#portalconnections)\>

The connections and the open sign-ins.

***

### portalLoginIntegration()

```ts
function portalLoginIntegration(body): Promise<void>;
```

Signs in via an integration provider username/password.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `password`: `string`; `provider`: `string`; `username`: `string`; \} | Provider id plus credentials. |
| `body.password` | `string` | - |
| `body.provider` | `string` | - |
| `body.username` | `string` | - |

#### Returns

`Promise`\<`void`\>

Resolves when the portal session is established.

***

### portalLogout()

```ts
function portalLogout(): Promise<void>;
```

Clears the portal / user session cookie.

#### Returns

`Promise`\<`void`\>

Resolves when the library answered that the sign-out is done.

#### Throws

When the library answers anything else.

***

### portalMe()

```ts
function portalMe(): Promise<PortalMe>;
```

Loads the linked portal identity for the signed-in SPA session.

#### Returns

`Promise`\<[`PortalMe`](#portalme)\>

Portal identity metadata used by Accounts / Settings headers.

***

### portalRedeem()

```ts
function portalRedeem(ticket, password?): Promise<void>;
```

Redeems a claim ticket into a portal user session.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ticket` | `string` | One-time claim ticket string. |
| `password?` | `string` | Optional password when claiming invite/reset tickets. |

#### Returns

`Promise`\<`void`\>

Resolves when the session cookie is set.

***

### portalRevokeConnection()

```ts
function portalRevokeConnection(source, accountId): Promise<void>;
```

Disconnects a storefront account from the current portal user.

Does not delete library rows; only revokes the sealed credentials / link.
Accounts belong to a plugin, so the source (alias or PluginKey) is part of
the address: the same account id may exist on two stores.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id or PluginKey from [portalConnections](#portalconnections-1). |
| `accountId` | `string` | Portal connection account id from [portalConnections](#portalconnections-1). |

#### Returns

`Promise`\<`void`\>

Resolves when the revoke POST succeeds.

***

### portalSetConnectionPace()

```ts
function portalSetConnectionPace(
   source, 
   accountId, 
   change
): Promise<PortalPace>;
```

Changes how fast Bookclerk downloads from one of the caller's store accounts
when it starts the downloads itself.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id or PluginKey from [portalConnections](#portalconnections-1). |
| `accountId` | `string` | Store account id from [portalConnections](#portalconnections-1). |
| `change` | [`PortalPaceChange`](#portalpacechange) | The new pace, and whether to end the store's cool-down. |

#### Returns

`Promise`\<[`PortalPace`](#portalpace)\>

The account's pace as it now stands.

***

### portalSetConnectionPermission()

```ts
function portalSetConnectionPermission(
   source, 
   accountId, 
   permission, 
   enabled
): Promise<PortalConnectionPermission>;
```

Answers whether a store's plugin may use an outside service with one of the
caller's store accounts.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id or PluginKey from [portalConnections](#portalconnections-1). |
| `accountId` | `string` | Store account id from [portalConnections](#portalconnections-1). |
| `permission` | [`PortalConnectionPermission`](#portalconnectionpermission) | The permission as the owner saw it; an answer covers its [PortalConnectionPermission.question](#question) only. |
| `enabled` | `boolean` | Whether the plugin may use the service. |

#### Returns

`Promise`\<[`PortalConnectionPermission`](#portalconnectionpermission)\>

The question as it now stands.

***

### portalSetConnectionScan()

```ts
function portalSetConnectionScan(
   source, 
   accountId, 
   enabled
): Promise<PortalScan>;
```

Sets whether one of the caller's store accounts is checked for new books.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id or PluginKey from [portalConnections](#portalconnections-1). |
| `accountId` | `string` | Store account id from [portalConnections](#portalconnections-1). |
| `enabled` | `boolean` | Whether scheduled scans include the account. |

#### Returns

`Promise`\<[`PortalScan`](#portalscan)\>

The account's checks as they now stand.

***

### portalSetPersonalSync()

```ts
function portalSetPersonalSync(
   source, 
   accountId, 
   enabled
): Promise<PortalPersonalSync>;
```

Turns the sync of the caller's own position, finished flags, ratings and
reviews with one of their store accounts on or off.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Source id or PluginKey from [portalConnections](#portalconnections-1). |
| `accountId` | `string` | Store account id from [portalConnections](#portalconnections-1). |
| `enabled` | `boolean` | Whether the sync runs. |

#### Returns

`Promise`\<[`PortalPersonalSync`](#portalpersonalsync)\>

The account's sync as it now stands.

***

### portalSourceLogin()

```ts
function portalSourceLogin(id, body): Promise<void>;
```

Password-connects a storefront account.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Source plugin id. |
| `body` | \{ `email`: `string`; `password`: `string`; \} | Store email and password. |
| `body.email` | `string` | - |
| `body.password` | `string` | - |

#### Returns

`Promise`\<`void`\>

Resolves when the connection is stored.

***

### portalSourceOauthStart()

```ts
function portalSourceOauthStart(id): Promise<{
  url: string;
}>;
```

Starts OAuth for a storefront and returns the authorize URL.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Source plugin id. |

#### Returns

`Promise`\<\{
  `url`: `string`;
\}\>

Object with browser `url` to open.

***

### portalSources()

```ts
function portalSources(options?): Promise<PortalSource[]>;
```

Lists storefronts: those Accounts can connect, or every one.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options?` | \{ `includeCatalogOnly?`: `boolean`; \} | `includeCatalogOnly` adds storefronts with no sign-in (`auth: "none"`), which publish lists and prices but have nothing to connect. |
| `options.includeCatalogOnly?` | `boolean` | - |

#### Returns

`Promise`\<[`PortalSource`](#portalsource)[]\>

Source descriptors including brand metadata.

***

### provisionPluginInstance()

```ts
function provisionPluginInstance(instanceId, body): Promise<PluginInstanceProvisioned>;
```

Runs an instance's guided setup with a pasted API token.

The token is used for this run only; the server never stores or echoes it.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |
| `body` | \{ `expected_revision`: `number`; `inputs`: `Record`\<`string`, [`InstanceSettingValue`](#instancesettingvalue)\>; `token`: `string`; \} | The revision last seen, the token and the operator's inputs. |
| `body.expected_revision` | `number` | - |
| `body.inputs` | `Record`\<`string`, [`InstanceSettingValue`](#instancesettingvalue)\> | - |
| `body.token` | `string` | - |

#### Returns

`Promise`\<[`PluginInstanceProvisioned`](#plugininstanceprovisioned)\>

The stored settings and the plugin's summary.

***

### putAccountMail()

```ts
function putAccountMail(pluginInstanceId): Promise<AccountMailStatus>;
```

Chooses the notifier instance that sends account mail.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `pluginInstanceId` | `string` \| `null` | The instance, or `null` to turn account mail off. |

#### Returns

`Promise`\<[`AccountMailStatus`](#accountmailstatus)\>

The status after the change.

***

### putCollections()

```ts
function putCollections(collections): Promise<LibraryCollections>;
```

Replaces the library's collections; the Library is re-indexed after.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `collections` | [`LibraryCollections`](#librarycollections) | The new collections. |

#### Returns

`Promise`\<[`LibraryCollections`](#librarycollections)\>

The collections as saved (names trimmed, prefixes ending in `/`).

***

### putDefaultScope()

```ts
function putDefaultScope(scope, expectedVersion): Promise<DefaultScope>;
```

Replaces the library's default patron scope, if it is still at
`expectedVersion`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `scope` | [`PatronScope`](#patronscope) | The new default. |
| `expectedVersion` | `string` | The `version` the default was read at. |

#### Returns

`Promise`\<[`DefaultScope`](#defaultscope)\>

The default after the change.

#### Throws

ApiError With status 409 when someone changed the default since it was read.

***

### putMfaPolicy()

```ts
function putMfaPolicy(requireSecondFactor): Promise<{
  require_second_factor: boolean;
}>;
```

Persists whether password login requires TOTP or a passkey (operator or
elevated Owner only).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `requireSecondFactor` | `boolean` | When true, password-only sign-in is not enough once enrolled. |

#### Returns

`Promise`\<\{
  `require_second_factor`: `boolean`;
\}\>

Saved `{ require_second_factor }` flag.

***

### putNodeLabels()

```ts
function putNodeLabels(nodeId, labels): Promise<unknown>;
```

Replaces a node's operator labels.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `nodeId` | `string` | Node to edit. |
| `labels` | `string`[] | The complete label set (`nas`, `zone=eu`). |

#### Returns

`Promise`\<`unknown`\>

The updated node.

***

### putNodeOwner()

```ts
function putNodeOwner(nodeId, userId): Promise<{
  node_id: string;
  owner_user_id: number | null;
}>;
```

Assigns a node to the user who administers it, or clears its owner.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `nodeId` | `string` | Node to assign. |
| `userId` | `number` \| `null` | Owning user, or `null` to clear. |

#### Returns

`Promise`\<\{
  `node_id`: `string`;
  `owner_user_id`: `number` \| `null`;
\}\>

The node id and its owner.

***

### putNodeRuntime()

```ts
function putNodeRuntime(nodeId, body): Promise<{
  node_id: string;
  revision: number;
  runtime: NodeRuntimeView;
}>;
```

Edits a node's label, budgets, or drain switch. The node applies it at
its next heartbeat.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `nodeId` | `string` | Node to edit. |
| `body` | `Partial`\<[`NodeRuntimeView`](#noderuntimeview)\> | Fields to change; omitted fields keep their value. |

#### Returns

`Promise`\<\{
  `node_id`: `string`;
  `revision`: `number`;
  `runtime`: [`NodeRuntimeView`](#noderuntimeview);
\}\>

The stored runtime document.

***

### putOidcConfig()

```ts
function putOidcConfig(body): Promise<OidcBrokerConfigView>;
```

Replaces `[auth.oidc]` providers. Omit `client_secret` to keep the stored value.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | [`OidcBrokerConfigUpdate`](#oidcbrokerconfigupdate) | Broker enablement and provider list. |

#### Returns

`Promise`\<[`OidcBrokerConfigView`](#oidcbrokerconfigview)\>

Saved configuration with redacted secrets.

***

### putPluginDeployment()

```ts
function putPluginDeployment(
   instanceId, 
   nodeId, 
   desired, 
   expectedRevision?
): Promise<PluginDeploymentView>;
```

Sets whether a plugin instance should run on a host (the enable switch).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |
| `nodeId` | `string` | Target node id. |
| `desired` | `"present"` \| `"absent"` | `present` to run it there, `absent` to retire it. |
| `expectedRevision?` | `number` | Deployment revision last observed, for compare-and-swap. |

#### Returns

`Promise`\<[`PluginDeploymentView`](#plugindeploymentview)\>

The deployment row after the write.

***

### putPluginInstanceConfig()

```ts
function putPluginInstanceConfig(instanceId, body): Promise<{
  plugin_instance_id: string;
  revision: number;
}>;
```

Replaces a plugin instance's document (compare-and-swap on `expected_revision`).

Secrets in `body.secrets` are sealed server-side and referenced by name;
the response never carries them.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |
| `body` | [`PluginInstanceConfigWrite`](#plugininstanceconfigwrite) | New document plus secrets to seal. |

#### Returns

`Promise`\<\{
  `plugin_instance_id`: `string`;
  `revision`: `number`;
\}\>

The committed revision.

***

### putPluginPlacement()

```ts
function putPluginPlacement(instanceId, body): Promise<{
  placement: PluginPlacementView;
  plugin_instance_id: string;
}>;
```

Hands an instance's deployments to the library scheduler, or changes its
placement (compare-and-swap on `expected_revision`; 0 creates).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `instanceId` | `string` | Plugin instance id. |
| `body` | \{ `constraints`: `string`[]; `expected_revision`: `number`; `replicas`: `number` \| `"all"`; \} | Replica count, label constraints, and the revision last seen. |
| `body.constraints` | `string`[] | - |
| `body.expected_revision` | `number` | - |
| `body.replicas` | `number` \| `"all"` | - |

#### Returns

`Promise`\<\{
  `placement`: [`PluginPlacementView`](#pluginplacementview);
  `plugin_instance_id`: `string`;
\}\>

The stored placement.

***

### putRecoveryPolicy()

```ts
function putRecoveryPolicy(policy): Promise<RecoveryPolicy>;
```

Sets the delayed self-recovery policy (the operator or an Owner).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `policy` | [`RecoveryPolicy`](#recoverypolicy) | The new waits, 0 to 90 days each. |

#### Returns

`Promise`\<[`RecoveryPolicy`](#recoverypolicy)\>

The policy after the change.

***

### putUserScope()

```ts
function putUserScope(
   id, 
   scope, 
   expectedVersion
): Promise<UserScope>;
```

Gives a patron their own scope, or with `null` returns them to the
library's default, if their scope is still at `expectedVersion`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | The user. |
| `scope` | [`PatronScope`](#patronscope) \| `null` | Their own scope, or `null`. |
| `expectedVersion` | `string` | The `version` the scope was read at. |

#### Returns

`Promise`\<[`UserScope`](#userscope)\>

The scope after the change.

#### Throws

ApiError With status 409 when someone changed the scope since it was read.

***

### putWorkState()

```ts
function putWorkState(id, edit): Promise<WorkState>;
```

Changes the caller's own finished flag, ratings or tags for a work.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The work. |
| `edit` | [`WorkStateEdit`](#workstateedit) | The fields to change. |

#### Returns

`Promise`\<[`WorkState`](#workstate)\>

The caller's state after the change.

***

### putWorkTags()

```ts
function putWorkTags(id, tags): Promise<WorkTags>;
```

Replaces the tags set in Bookclerk on a work; sidecar tags stay.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | A top-level work. |
| `tags` | `string`[] | The tags to set (`[]` removes them). |

#### Returns

`Promise`\<[`WorkTags`](#worktags)\>

The tags afterwards.

***

### queryObservability()

```ts
function queryObservability(request, signal?): Promise<ObservabilityQueryResponse>;
```

Runs one read-only SQL query on this library's observability store.
Only the operator, the Owner and Administrators may.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `request` | [`ObservabilityQueryRequest`](#observabilityqueryrequest) | The SQL and the range it reads. |
| `signal?` | `AbortSignal` | Aborts the request. |

#### Returns

`Promise`\<[`ObservabilityQueryResponse`](#observabilityqueryresponse)\>

The columns and rows, and which nodes' last minutes are missing.

***

### realignChapters()

```ts
function realignChapters(editionId): Promise<ChapterAlignResponse>;
```

Queues the alignment of a metadata provider's chapters to an edition's
stored copy: the provider's chapters are asked for by the edition's
ASIN and each start is snapped to the spoken chapter title.
Administrators, Owners and the operator only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `editionId` | `string` | The stored edition. |

#### Returns

`Promise`\<[`ChapterAlignResponse`](#chapteralignresponse)\>

The queued job.

***

### refuseRecovery()

```ts
function refuseRecovery(id, startedAt): Promise<void>;
```

Refuses a user's pending recovery, only while it is the one reviewed.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |
| `startedAt` | `string` | The reviewed recovery's `started_at`; the library answers `409` `recovery_changed` when it started again since. |

#### Returns

`Promise`\<`void`\>

Resolves once it was refused.

***

### regenerateRecoveryCodes()

```ts
function regenerateRecoveryCodes(currentPassword?): Promise<string[]>;
```

Makes a new set of ten recovery codes, replacing the current set.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `currentPassword?` | `string` | Required when the portal session is older than the reauth window. |

#### Returns

`Promise`\<`string`[]\>

The new codes, shown this once.

***

### removeBiography()

```ts
function removeBiography(id): Promise<void>;
```

Removes this library's own biography of an author or narrator, so their
page shows what the stores and metadata sources say again.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The person's id. |

#### Returns

`Promise`\<`void`\>

Resolves when it is gone.

***

### removeFollow()

```ts
function removeFollow(kind, id): Promise<void>;
```

Stops following a series or person.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `kind` | [`FollowKind`](#followkind-1) | What is followed. |
| `id` | `string` | The series' or person's id. |

#### Returns

`Promise`\<`void`\>

Resolves when the follow is gone.

***

### removeWishlistItem()

```ts
function removeWishlistItem(uuid): Promise<TitleRequest>;
```

Deletes a wishlist title-request owned by the current user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `uuid` | `string` | Wishlist title-request uuid from [fetchWishlist](#fetchwishlist). |

#### Returns

`Promise`\<[`TitleRequest`](#titlerequest)\>

The removed title-request row as echoed by the API.

***

### requestDiscoverRefresh()

```ts
function requestDiscoverRefresh(): Promise<DiscoverStatus>;
```

Queues a storefront fetch and ranking for the caller's shelves now, as
the Refresh button asks. A fetch already waiting absorbs the request.

#### Returns

`Promise`\<[`DiscoverStatus`](#discoverstatus)\>

The caller's Discover status once the fetch is queued.

***

### requestEmailVerification()

```ts
function requestEmailVerification(): Promise<{
  mail_id: string;
}>;
```

Asks for a new link that verifies the caller's email address.

#### Returns

`Promise`\<\{
  `mail_id`: `string`;
\}\>

The queued message's id.

***

### requestFromBranch()

```ts
function requestFromBranch(workId, nodeId): Promise<BranchRequestQueued>;
```

Asks a branch for a book it lists. The branch takes it automatically;
the book arrives with the branch's next catalog sync.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workId` | `string` | The title's work (`BranchAvailability.work_id`). |
| `nodeId` | `string` | The branch to ask. |

#### Returns

`Promise`\<[`BranchRequestQueued`](#branchrequestqueued)\>

The queued request.

#### Throws

404 when the branch no longer lists the title.

***

### requestPasswordReset()

```ts
function requestPasswordReset(email): Promise<void>;
```

Asks for a password-reset link. The answer is the same whether or not an
account has the address, so it never says whether a mail was sent.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `email` | `string` | The address to send the link to. |

#### Returns

`Promise`\<`void`\>

Resolves once the library accepted the request.

***

### resetTasteChoices()

```ts
function resetTasteChoices(): Promise<MyTaste>;
```

Forgets every choice the viewer made about their taste.

#### Returns

`Promise`\<[`MyTaste`](#mytaste)\>

The taste after the reset.

***

### resetUserPassword()

```ts
function resetUserPassword(id): Promise<{
  claim_ticket: string;
  invite_url?: string | null;
  ok: boolean;
  revoked_sessions: number;
}>;
```

Mints a password-reset claim ticket and revokes the user's portal sessions.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | User id. |

#### Returns

`Promise`\<\{
  `claim_ticket`: `string`;
  `invite_url?`: `string` \| `null`;
  `ok`: `boolean`;
  `revoked_sessions`: `number`;
\}\>

Reset ticket plus count of revoked sessions.

***

### resumeEventDelivery()

```ts
function resumeEventDelivery(id): Promise<ActionResponse>;
```

Wakes a suspended delivery for the next worker claim.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Delivery id (`{eventId}:{pluginId}`). |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack from the daemon.

***

### retryEventDelivery()

```ts
function retryEventDelivery(id): Promise<ActionResponse>;
```

Re-queues a dead-lettered delivery.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | Delivery id (`{eventId}:{pluginId}`). |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack from the daemon.

***

### retryJob()

```ts
function retryJob(retry): Promise<ActionResponse>;
```

Asks for a failed scan or acquire again.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `retry` | [`JobRetry`](#jobretry) | The job's `retry`. |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack from the daemon.

***

### revokeLibraryConsent()

```ts
function revokeLibraryConsent(libraryId, pluginKey): Promise<{
  consent: RemoteConsentView;
}>;
```

Withdraws an approval: held jobs of the plugin are cancelled and given
back, and nothing of it is claimed until approved again.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `libraryId` | `string` | Library. |
| `pluginKey` | `string` | Canonical plugin key. |

#### Returns

`Promise`\<\{
  `consent`: [`RemoteConsentView`](#remoteconsentview);
\}\>

The consent row after revoking.

***

### revokeSession()

```ts
function revokeSession(id): Promise<void>;
```

Revokes one session visible to the current principal.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `number` | Session id. |

#### Returns

`Promise`\<`void`\>

Resolves when the revoke succeeds.

***

### rotateOidcClientSecret()

```ts
function rotateOidcClientSecret(clientId): Promise<OidcAsClient>;
```

Rotates a confidential client's secret (operator or elevated Owner only);
plaintext is returned once.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `clientId` | `string` | Confidential client to rotate. |

#### Returns

`Promise`\<[`OidcAsClient`](#oidcasclient)\>

Client row including the new plaintext secret once.

***

### saveBiography()

```ts
function saveBiography(id, text): Promise<void>;
```

Writes this library's own biography of an author or narrator, which their
page shows before any other source's.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The person's id. |
| `text` | `string` | The biography, as plain text. |

#### Returns

`Promise`\<`void`\>

Resolves when it is saved.

***

### saveDiagnosticsSharing()

```ts
function saveDiagnosticsSharing(shareReports, shareUsage): Promise<SettingsResponse>;
```

Saves the install's diagnostics sharing choices (`diagnostics.share_reports`
and `diagnostics.share_usage`). The daemon applies them without a restart.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `shareReports` | `boolean` | Upload redacted reports after crashes and error bursts. |
| `shareUsage` | `boolean` | Send the weekly anonymous check-in and tag reports with the install ID. |

#### Returns

`Promise`\<[`SettingsResponse`](#settingsresponse)\>

The settings view after the write.

***

### searchCatalog()

```ts
function searchCatalog(q, opts?): Promise<CatalogSearchPage>;
```

Searches the Discover catalog across enabled storefronts.

Returns an empty page (without calling the network) when `q` trims to fewer
than 2 characters. Language defaults to the browser locale unless
`allLanguages` is set.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `q` | `string` | Free-text query (minimum 2 characters after trim). |
| `opts?` | \{ `allLanguages?`: `boolean`; `cursor?`: `string` \| `null`; `field?`: `"author"` \| `"series"` \| `"narrator"` \| `"genre"`; `filters?`: [`CatalogSearchFilters`](#catalogsearchfilters); `lang?`: `string`; `limit?`: `number`; `page_size?`: `number`; `rank?`: `"store"` \| `"meaning"`; `sort?`: `"for_you"` \| [`CatalogSearchSort`](#catalogsearchsort); `sort_dir?`: [`CatalogSortDir`](#catalogsortdir); \} | Pagination cursor, sort, language, and server-side facet filters. |
| `opts.allLanguages?` | `boolean` | When true, do not hard-filter by language. |
| `opts.cursor?` | `string` \| `null` | - |
| `opts.field?` | `"author"` \| `"series"` \| `"narrator"` \| `"genre"` | - |
| `opts.filters?` | [`CatalogSearchFilters`](#catalogsearchfilters) | - |
| `opts.lang?` | `string` | - |
| `opts.limit?` | `number` | **Deprecated** use page_size |
| `opts.page_size?` | `number` | - |
| `opts.rank?` | `"store"` \| `"meaning"` | `"store"` keeps the stores' order without asking the embedding model, for suggestions shown while the person types. Default: the server orders a relevance page with its meaning when it can. |
| `opts.sort?` | `"for_you"` \| [`CatalogSearchSort`](#catalogsearchsort) | `for_you` puts each page in the order of the viewer's taste. |
| `opts.sort_dir?` | [`CatalogSortDir`](#catalogsortdir) | - |

#### Returns

`Promise`\<[`CatalogSearchPage`](#catalogsearchpage)\>

Cursor-paginated search page (or an empty stub when `q` is too short).

***

### sendAccountMailTest()

```ts
function sendAccountMailTest(): Promise<{
  mail_id: string;
}>;
```

Mails a test message to the caller's own address.

#### Returns

`Promise`\<\{
  `mail_id`: `string`;
\}\>

The queued message's id.

***

### setCatalogListing()

```ts
function setCatalogListing(listed): Promise<CatalogListingView>;
```

Sets whether the signed-in user's books are listed to the libraries this
server is a branch of (`PUT /api/auth/profile/catalog-listing`).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `listed` | `boolean` | `false` keeps the user's books out of catalog answers. |

#### Returns

`Promise`\<[`CatalogListingView`](#cataloglistingview)\>

The stored choice.

***

### setFollow()

```ts
function setFollow(
   kind, 
   id, 
   choice?
): Promise<Follow>;
```

Follows a series or person, or changes an existing follow.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `kind` | [`FollowKind`](#followkind-1) | What to follow. |
| `id` | `string` | The series' or person's id. |
| `choice?` | \{ `notify?`: `boolean`; `wish_track?`: `string`; \} | Whether to be told about new titles (default on) and, for a series, the track to keep wishing in. |
| `choice.notify?` | `boolean` | - |
| `choice.wish_track?` | `string` | - |

#### Returns

`Promise`\<[`Follow`](#follow)\>

The follow as stored.

***

### setPassword()

```ts
function setPassword(body): Promise<{
  ok: boolean;
  revoked_sessions: number;
}>;
```

Sets a password for self or for a managed user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `current_password?`: `string`; `password`: `string`; `user_id?`: `number`; \} | New password and optional target user id. |
| `body.current_password?` | `string` | - |
| `body.password` | `string` | - |
| `body.user_id?` | `number` | - |

#### Returns

`Promise`\<\{
  `ok`: `boolean`;
  `revoked_sessions`: `number`;
\}\>

Count of revoked sessions.

***

### setTasteExclusion()

```ts
function setTasteExclusion(workId, excluded): Promise<MyTaste>;
```

Leaves one work out of the viewer's taste, or takes it back in.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `workId` | `string` | The work. |
| `excluded` | `boolean` | `true` to leave it out, `false` to take it back. |

#### Returns

`Promise`\<[`MyTaste`](#mytaste)\>

The taste after the change.

***

### setTasteLibraryPrior()

```ts
function setTasteLibraryPrior(libraryPrior): Promise<MyTaste>;
```

Sets whether the library's shelves may stand in for the viewer's taste.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `libraryPrior` | [`TasteLibraryPrior`](#tastelibraryprior) | `on` or `off`. |

#### Returns

`Promise`\<[`MyTaste`](#mytaste)\>

The taste after the change.

***

### signOut()

```ts
function signOut(): Promise<void>;
```

Signs out of every session this browser holds, after the work
registered with [beforeSignOut](#beforesignout).

The library decides what there is to end, not the role on the page:
while the operator or an elevated Owner impersonates someone, that role
is the impersonated person's, and the operator session must end too.

The library refuses that only when no operator session is left: the user
session ended meanwhile, or could not be checked. The user session's own
sign-out, which needs no such check, then clears its cookie.

#### Returns

`Promise`\<`void`\>

Resolves when the library answered that the sign-out is done.

#### Throws

When it did not: the browser may still be signed in, so the page
  says so ([SIGN\_OUT\_FAILED](#sign_out_failed)) rather than show the sign-in
  screen.

***

### startImpersonate()

```ts
function startImpersonate(userId): Promise<void>;
```

Starts operator (or elevated Owner) impersonation of another user,
after the work registered with [beforeSignOut](#beforesignout): what is playing
belongs to the identity being left.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `number` | Target user id. |

#### Returns

`Promise`\<`void`\>

Resolves when impersonation is active.

***

### startRecovery()

```ts
function startRecovery(token, password): Promise<{
  completes_at: string | null;
}>;
```

Starts a recovery for an account whose second factor and recovery codes
are lost. The link is used up; the new password applies when the
recovery completes.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | The token from the link. |
| `password` | `string` | The password the recovery sets. |

#### Returns

`Promise`\<\{
  `completes_at`: `string` \| `null`;
\}\>

When it completes on its own, or `null` when it waits for an
  administrator.

***

### stopImpersonate()

```ts
function stopImpersonate(): Promise<void>;
```

Stops the current operator impersonation session, after the work
registered with [beforeSignOut](#beforesignout): a book the impersonated person
was playing is closed as them, not reported as the restored account.

#### Returns

`Promise`\<`void`\>

Resolves when impersonation ends.

***

### storedEditions()

```ts
function storedEditions(work): string[];
```

The editions of `work` a convert can read from: the ones already stored.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `work` | [`WorkDetail`](#workdetail) | The work's detail. |

#### Returns

`string`[]

Edition ids.

***

### takeFreeTitle()

```ts
function takeFreeTitle(edition): Promise<TitleTaken>;
```

Adds a free book of a store with no sign-in to the library, and starts
its download.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `edition` | [`StoreEdition`](#storeedition) | The store and its id for the book. |

#### Returns

`Promise`\<[`TitleTaken`](#titletaken)\>

The book's work and its download.

***

### totpEnrollBegin()

```ts
function totpEnrollBegin(currentPassword?): Promise<{
  otpauth_url: string;
  qr_svg: string;
  secret: string;
}>;
```

Starts TOTP enrollment (pending secret, otpauth URL, QR SVG).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `currentPassword?` | `string` | Required when the portal session is older than the reauth window. |

#### Returns

`Promise`\<\{
  `otpauth_url`: `string`;
  `qr_svg`: `string`;
  `secret`: `string`;
\}\>

Pending secret, otpauth URL, and QR SVG.

***

### totpEnrollFinish()

```ts
function totpEnrollFinish(code): Promise<string[] | undefined>;
```

Confirms the pending TOTP secret with an authenticator code.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `code` | `string` | Six-digit code from the authenticator app. |

#### Returns

`Promise`\<`string`[] \| `undefined`\>

The ten recovery codes a first second factor brings, shown once;
  `undefined` when the user already had codes.

***

### totpLogin()

```ts
function totpLogin(challengeId, code): Promise<void>;
```

Completes password+TOTP login via `POST /api/auth/totp/login`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `challengeId` | `string` | Challenge from the password-login MFA payload. |
| `code` | `string` | Six-digit authenticator code. |

#### Returns

`Promise`\<`void`\>

Resolves when the session cookie is set.

***

### triggerAcquire()

```ts
function triggerAcquire(body): Promise<ActionResponse>;
```

Queues an acquire: everything pending when the body names nothing, or
the named editions or title.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `asin?`: `string`; `editions?`: `string`[]; `uuid?`: `string`; \} | `editions` (ids from a work's detail), or a title by `uuid` / `asin`. |
| `body.asin?` | `string` | - |
| `body.editions?` | `string`[] | - |
| `body.uuid?` | `string` | - |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack including `job_id`.

***

### triggerConvert()

```ts
function triggerConvert(body): Promise<ActionResponse>;
```

Queues a convert: each named edition gets `copy` beside its original,
made from the copy the library stores. Owners, Administrators and the
operator only.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `body` | \{ `copy`: [`OutputCopy`](#outputcopy); `editions`: `string`[]; `force?`: `boolean`; \} | The editions, the copy, and `force` to make it again. |
| `body.copy` | [`OutputCopy`](#outputcopy) | - |
| `body.editions` | `string`[] | - |
| `body.force?` | `boolean` | - |

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack including `job_id`.

***

### triggerFill()

```ts
function triggerFill(): Promise<ActionResponse>;
```

Queues a fill of the whole library: each destination gets the stored
books it lacks, copied from another destination. Nothing is downloaded.
Owners, Administrators and the operator only.

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack including `job_id`; its `error` is `conflict` when
  the same fill already waits or runs.

***

### triggerScan()

```ts
function triggerScan(): Promise<ActionResponse>;
```

Queues a full-library scan job for accounts with scan enabled.

Prefer CLI one-shot scans with an explicit `--account` in cloud testing; this
SPA helper hits the authenticated daemon endpoint used by the Library UI.

#### Returns

`Promise`\<[`ActionResponse`](#actionresponse)\>

Action ack including `job_id` when accepted.

***

### updateOidcClient()

```ts
function updateOidcClient(clientId, body): Promise<OidcAsClient>;
```

Updates an OIDC client without echoing a secret unless flipping to confidential.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `clientId` | `string` | Existing client_id. |
| `body` | [`OidcAsClientWrite`](#oidcasclientwrite) | Redirects and token policy. |

#### Returns

`Promise`\<[`OidcAsClient`](#oidcasclient)\>

Updated client row (no plaintext secret unless flipping to confidential).

***

### updateTasteAxis()

```ts
function updateTasteAxis(axisId, change): Promise<MyTaste>;
```

Renames one axis of the viewer's taste or sets how much it counts.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `axisId` | `string` | The axis. |
| `change` | \{ `importance?`: [`TasteImportance`](#tasteimportance); `name?`: `string` \| `null`; \} | `name` (`null` gives back the profile's name) and/or `importance`. |
| `change.importance?` | [`TasteImportance`](#tasteimportance) | - |
| `change.name?` | `string` \| `null` | - |

#### Returns

`Promise`\<[`MyTaste`](#mytaste)\>

The taste after the change.

***

### uploadProfileAvatar()

```ts
function uploadProfileAvatar(file): Promise<void>;
```

Uploads a JPEG/PNG/WebP profile picture for the signed-in user.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `File` | Image selected from the file picker. |

#### Returns

`Promise`\<`void`\>

***

### userAvatarUrl()

```ts
function userAvatarUrl(userId, cacheKey?): string;
```

Authenticated URL for a user's stored profile picture.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `userId` | `number` | First-party `users.id`. |
| `cacheKey?` | `number` | Optional cache-buster after upload. |

#### Returns

`string`

Path used by `<img src>`.

***

### userFacingApiError()

```ts
function userFacingApiError(error, fallback): string;
```

Maps API / network failures to short copy for non-technical users.

Keeps branded daemon messages when they already read as plain language.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `error` | `unknown` | Caught failure from fetch / parse helpers. |
| `fallback` | `string` | Copy used when the error has no safe user-facing text. |

#### Returns

`string`

Message suitable for inline SPA error banners.

***

### verifyEmail()

```ts
function verifyEmail(token): Promise<{
  verified: boolean;
}>;
```

Uses a mailed verification link. Needs no sign-in.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `token` | `string` | The token from the link. |

#### Returns

`Promise`\<\{
  `verified`: `boolean`;
\}\>

Whether the address was verified.

***

### wishForSeries()

```ts
function wishForSeries(id, track?): Promise<SeriesWishResult>;
```

Wishes for every entry of a series the library lacks in one track, and
follows the series so new entries are wished for too.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The series' id. |
| `track?` | `string` | The track's `key`; omit for the series' default track. |

#### Returns

`Promise`\<[`SeriesWishResult`](#serieswishresult)\>

The follow and how many wishes it made.

***

### workAcquireStatus()

```ts
function workAcquireStatus(work): AcquireStatus;
```

The acquire state a work shows, from its held editions: acquired when one
is, else the furthest state one of them is in (downloading, queued, an
error), else not acquired.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `work` | [`WorkDetail`](#workdetail) | The work from `/api/library/works/{id}`. |

#### Returns

[`AcquireStatus`](#acquirestatus)

The work's acquire state.
