# catalogTitle

## Type Aliases

### CatalogFilterKind

```ts
type CatalogFilterKind = "all" | "authors" | "series" | "narrators" | "genres" | "sources";
```

Client-side catalog filter categories (legacy / local lists).

***

### CatalogSearchField

```ts
type CatalogSearchField = "author" | "narrator" | "series" | "genre";
```

Storefront search facet passed as `?field=` on `/api/discover/search`.

***

### CatalogSortKey

```ts
type CatalogSortKey = CatalogSearchSort;
```

Alias of [CatalogSearchSort](api.md#catalogsearchsort) for Discover UI state.

***

### CatalogTitle

```ts
type CatalogTitle = object;
```

Unified title shape for Discover / Wishlist detail dialogs and result rows.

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

##### catalog\_work\_id?

```ts
catalog_work_id?: string | null;
```

The catalog work a Discover card names, held or not (name links only).

##### cover\_path

```ts
cover_path: string | null;
```

Same-origin path of the processed cover (see `coverSrc`).

##### cover\_url

```ts
cover_url: string | null;
```

##### description?

```ts
description?: string | null;
```

##### entry\_key?

```ts
entry_key?: string;
```

The request-queue entry this title shows (its work and recording), when
it came from one; stable across metadata enrichment. Compare, never parse.

##### genres?

```ts
genres?: string | null;
```

##### in\_library?

```ts
in_library?: LibraryCopy | null;
```

Whether the library already holds this edition or another edition (search hits only).

##### is\_abridged?

```ts
is_abridged?: boolean | null;
```

`true` abridged / `false` unabridged when known.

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

The languages the library holds that work in (search hits only).

##### library\_work\_id?

```ts
library_work_id?: string | null;
```

The library work a held search hit is a copy of (search hits only).

##### narrators

```ts
narrators: string | null;
```

##### notes?

```ts
notes?: string | null;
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

##### queue\_entry?

```ts
queue_entry?: QueueEntryRef | null;
```

The request-queue entry the title was read from: a wish for the title
joins it, and so names its kind of recording.

##### rating\_overall?

```ts
rating_overall?: number | null;
```

Audible community overall rating (0–5), when known.

##### reasons?

```ts
reasons?: string[];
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
taste_match?: number | null;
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

##### wish\_work\_id?

```ts
wish_work_id?: string | null;
```

The library work the viewer's open wish for this title names, when
there is one: the work the taste radar measures it as, so a wish is
never compared with itself.

##### wishers?

```ts
wishers?: QueueWisher[];
```

People who have this title on an open wishlist.

##### wishlist\_uuid?

```ts
wishlist_uuid?: string | null;
```

Present when the title is already on the current user’s wishlist.

##### work\_key

```ts
work_key: string;
```

***

### OfferTerms

```ts
type OfferTerms = object;
```

What an offer says besides its price: a sale and credits.

#### Properties

##### notes

```ts
notes: string[];
```

Lines such as `Sale ends Jan 3` and `or 1 credit`.

##### usual

```ts
usual: string | null;
```

The usual price a sale lowered, such as `$19.99`; `null` without a sale.

***

### RuntimeBucket

```ts
type RuntimeBucket = "any" | "under6" | "6to12" | "12to20" | "over20";
```

Discover runtime length buckets for server filters.

## Variables

### CATALOG\_FILTER\_KINDS

```ts
const CATALOG_FILTER_KINDS: object[];
```

UI labels for [CatalogFilterKind](#catalogfilterkind).

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `label` | `string` |
| `value` | [`CatalogFilterKind`](#catalogfilterkind) |

***

### CATALOG\_LANGUAGE\_ALL

```ts
const CATALOG_LANGUAGE_ALL: "__all__" = "__all__";
```

Wire value for “no hard language filter” in the Discover language control.

***

### CATALOG\_LANGUAGE\_OPTIONS

```ts
const CATALOG_LANGUAGE_OPTIONS: object[];
```

Language select options for Discover (includes [CATALOG\_LANGUAGE\_ALL](#catalog_language_all)).

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `label` | `string` |
| `value` | `string` |

***

### CATALOG\_SORT\_OPTIONS

```ts
const CATALOG_SORT_OPTIONS: object[];
```

UI labels for Discover catalog sort keys.

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `label` | `string` |
| `value` | [`CatalogSortKey`](#catalogsortkey) |

***

### CATALOG\_SOURCE\_IDS

```ts
const CATALOG_SOURCE_IDS: readonly ["audible", "chirp", "libro", "graphicaudio"];
```

Known storefront ids for prefs / empty facet fallbacks.

***

### RUNTIME\_BUCKET\_OPTIONS

```ts
const RUNTIME_BUCKET_OPTIONS: object[];
```

UI options and minute bounds for [RuntimeBucket](#runtimebucket).

#### Type Declaration

| Name | Type |
| ------ | ------ |
| `label` | `string` |
| `max?` | `number` |
| `min?` | `number` |
| `value` | [`RuntimeBucket`](#runtimebucket) |

***

### VIRTUAL\_VOICE\_EXCLUDE

```ts
const VIRTUAL_VOICE_EXCLUDE: "Virtual Voice" = "Virtual Voice";
```

Narrator name excluded when “Hide Virtual Voice” is enabled.

## Functions

### applyTitleMeta()

```ts
function applyTitleMeta(title, meta): CatalogTitle;
```

Overlays public Audnexus / catalog metadata onto a sparse [CatalogTitle](#catalogtitle).

An Audnexus ASIN is a trusted Audible product id (same rule as purchase-hint
resolve), so a missing Audible store edition is filled in for Where-to-buy.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Existing title. |
| `meta` | [`TitleMeta`](api.md#titlemeta) \| `null` \| `undefined` | Fetched metadata (no-op when nullish). |

#### Returns

[`CatalogTitle`](#catalogtitle)

Merged title.

***

### attachWishersFromQueue()

```ts
function attachWishersFromQueue(
   title, 
   queue, 
   wish?
): CatalogTitle;
```

Copies household queue identity onto a personal wishlist title.

Personal `TitleRequest` rows do not include household wishers or the merged
store editions from the global queue. Discover shelves use that merged row,
so Wishlist must union the same editions or Where-to-buy diverges.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Catalog title, typically from [catalogTitleFromRequest](#catalogtitlefromrequest). |
| `queue` | readonly [`GlobalQueueEntry`](api.md#globalqueueentry)[] | Global request-queue entries. |
| `wish?` | [`TitleRequest`](api.md#titlerequest) | The wish the title is for, when known: the entry is then the one that wish is behind (`myWishFor` in `myWish`), never an entry for another recording of its work. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Title with wishers, identifiers, and store editions from the queue.

***

### attachWishlistCommerce()

```ts
function attachWishlistCommerce(title, wishlist): CatalogTitle;
```

Unions snapshotted wishlist store editions / hints onto a Discover (or other)
catalog title so Where-to-buy matches the Wishlist detail for the same work.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Catalog title from search or shelves. |
| `wishlist` | readonly [`TitleRequest`](api.md#titlerequest)[] | Open personal wishlist rows. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Title with wishlist commerce merged when a row matches.

***

### buildCatalogSearchFilters()

```ts
function buildCatalogSearchFilters(opts): CatalogSearchFilters;
```

Builds the server filter payload from UI multi-select state.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `opts` | \{ `authors`: `string`[]; `excludeSources?`: `string`[]; `genres`: `string`[]; `hideVirtualVoice`: `boolean`; `languages?`: `string`[]; `minRating?`: `number` \| `null`; `narrators`: `string`[]; `runtimeBucket?`: [`RuntimeBucket`](#runtimebucket); `series`: `string`[]; `sources?`: `string`[]; \} | Include lists, exclusions, rating, and runtime bucket. |
| `opts.authors` | `string`[] | - |
| `opts.excludeSources?` | `string`[] | - |
| `opts.genres` | `string`[] | - |
| `opts.hideVirtualVoice` | `boolean` | - |
| `opts.languages?` | `string`[] | - |
| `opts.minRating?` | `number` \| `null` | - |
| `opts.narrators` | `string`[] | - |
| `opts.runtimeBucket?` | [`RuntimeBucket`](#runtimebucket) | - |
| `opts.series` | `string`[] | - |
| `opts.sources?` | `string`[] | **Deprecated** prefer excludeSources |

#### Returns

[`CatalogSearchFilters`](api.md#catalogsearchfilters)

`CatalogSearchFilters` for `searchCatalog`.

***

### catalogFilterValues()

```ts
function catalogFilterValues(titles, kind): object[];
```

Builds distinct local filter options from a title list.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `titles` | [`CatalogTitle`](#catalogtitle)[] | Catalog titles. |
| `kind` | [`CatalogFilterKind`](#catalogfilterkind) | Filter category. |

#### Returns

`object`[]

Value/label pairs.

***

### catalogIdentityMatches()

```ts
function catalogIdentityMatches(a, b): boolean;
```

True when two catalog identities refer to the same work (work key, ASIN, ISBN, or title).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `a` | \{ `asin?`: `string` \| `null`; `isbn?`: `string` \| `null`; `title?`: `string` \| `null`; `work_key?`: `string` \| `null`; \} | First identity. |
| `a.asin?` | `string` \| `null` | - |
| `a.isbn?` | `string` \| `null` | - |
| `a.title?` | `string` \| `null` | - |
| `a.work_key?` | `string` \| `null` | - |
| `b` | \{ `asin?`: `string` \| `null`; `isbn?`: `string` \| `null`; `title?`: `string` \| `null`; `work_key?`: `string` \| `null`; \} | Second identity. |
| `b.asin?` | `string` \| `null` | - |
| `b.isbn?` | `string` \| `null` | - |
| `b.title?` | `string` \| `null` | - |
| `b.work_key?` | `string` \| `null` | - |

#### Returns

`boolean`

Whether the rows should share store editions and wishlist state.

***

### catalogLanguageRank()

```ts
function catalogLanguageRank(hitLanguage, preferred?): number;
```

Soft language rank for ordering search hits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hitLanguage` | `string` \| `null` \| `undefined` | Language on the hit. |
| `preferred?` | `string` | Preferred language (default: browser). |

#### Returns

`number`

`0` preferred, `1` unknown, `2` other.

***

### catalogLanguageSearchOpts()

```ts
function catalogLanguageSearchOpts(filterLanguage): object;
```

Maps Discover language control → hard filter / all-languages flag.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `filterLanguage` | `string` | Selected language code or [CATALOG\_LANGUAGE\_ALL](#catalog_language_all). |

#### Returns

`object`

Server search language options.

| Name | Type |
| ------ | ------ |
| `allLanguages?` | `boolean` |
| `languages?` | `string`[] |

***

### catalogLanguageSelectOptions()

```ts
function catalogLanguageSelectOptions(preferred?): object[];
```

Options for the language `<select>`, ensuring the browser default appears.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `preferred?` | `string` | Preferred BCP-47 primary tag (default: browser language). |

#### Returns

`object`[]

Value/label pairs for the control.

***

### catalogMatchesFilter()

```ts
function catalogMatchesFilter(
   title, 
   kind, 
   value
): boolean;
```

Returns whether a title matches a local catalog filter.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Catalog title. |
| `kind` | [`CatalogFilterKind`](#catalogfilterkind) | Filter category. |
| `value` | `string` | Selected value (`all` / empty always matches). |

#### Returns

`boolean`

True when visible under the filter.

***

### catalogTitleFromHit()

```ts
function catalogTitleFromHit(hit, wishlistUuid?): CatalogTitle;
```

Maps a catalog search hit into a [CatalogTitle](#catalogtitle).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hit` | [`CatalogSearchHit`](api.md#catalogsearchhit) | Search hit. |
| `wishlistUuid?` | `string` \| `null` | Optional wishlist uuid when already wished. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Unified catalog title.

***

### catalogTitleFromQueueEntry()

```ts
function catalogTitleFromQueueEntry(entry, wishlistUuid?): CatalogTitle;
```

Maps a global request-queue entry into a [CatalogTitle](#catalogtitle).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `entry` | [`GlobalQueueEntry`](api.md#globalqueueentry) | Queue entry. |
| `wishlistUuid?` | `string` \| `null` | Optional wishlist uuid when the current user also wished it. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Unified catalog title.

***

### catalogTitleFromRec()

```ts
function catalogTitleFromRec(rec, wishlistUuid?): CatalogTitle;
```

Maps a Discover recommendation into a [CatalogTitle](#catalogtitle).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `rec` | [`Recommendation`](api.md#recommendation) | Recommendation row. |
| `wishlistUuid?` | `string` \| `null` | The viewer's wish for it, when the caller knows: a uuid, or `null` for none (which overrides a stale `request_uuid` on the card). Left out, the card's own `request_uuid` is used. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Unified catalog title.

***

### catalogTitleFromRequest()

```ts
function catalogTitleFromRequest(req): CatalogTitle;
```

Maps a wishlist title-request into a [CatalogTitle](#catalogtitle).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `req` | [`TitleRequest`](api.md#titlerequest) | Wishlist row. |

#### Returns

[`CatalogTitle`](#catalogtitle)

Unified catalog title (with `wishlist_uuid` set).

***

### defaultSortDirFor()

```ts
function defaultSortDirFor(sort): "desc" | "asc";
```

Default sort direction for a catalog sort key.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `sort` | [`CatalogSearchSort`](api.md#catalogsearchsort) | Catalog sort key. |

#### Returns

`"desc"` \| `"asc"`

`asc` for title/author/length; otherwise `desc`.

***

### descriptionLooksComplete()

```ts
function descriptionLooksComplete(raw): boolean;
```

Returns whether a blurb looks like a full store description, not a truncated teaser.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` \| `null` \| `undefined` | Optional HTML/plain description. |

#### Returns

`boolean`

True when length and ending look complete.

***

### discoverSearchFromMeta()

```ts
function discoverSearchFromMeta(kind, value): object;
```

Composes a Discover catalog search + facet filter from a title-detail meta link.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `kind` | `"series"` \| `"authors"` \| `"narrators"` \| `"genres"` | Metadata link kind (authors / narrators / series / genres). |
| `value` | `string` | Linked label text. |

#### Returns

`object`

Search query, field, sort, and matching include filters.

| Name | Type |
| ------ | ------ |
| `authors?` | `string`[] |
| `field` | [`CatalogSearchField`](#catalogsearchfield) |
| `genres?` | `string`[] |
| `hideVirtualVoice` | `boolean` |
| `narrators?` | `string`[] |
| `q` | `string` |
| `series?` | `string`[] |
| `sort` | [`CatalogSearchSort`](api.md#catalogsearchsort) |

***

### formatPurchasePrices()

```ts
function formatPurchasePrices(hint): string | null;
```

Compact purchase price line; prefers dual member/list when both exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hint` | \{ `list_price_label?`: `string` \| `null`; `member_price_label?`: `string` \| `null`; `price_label?`: `string` \| `null`; \} | Price label fields from a purchase hint. |
| `hint.list_price_label?` | `string` \| `null` | - |
| `hint.member_price_label?` | `string` \| `null` | - |
| `hint.price_label?` | `string` \| `null` | - |

#### Returns

`string` \| `null`

Display string, or `null` when no prices.

***

### formatSeriesLabel()

```ts
function formatSeriesLabel(series, seriesIndex?): string | null;
```

Formats series name + book number for list/card rows (`Sun Eater #3`).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `series` | `string` \| `null` \| `undefined` | Series name. |
| `seriesIndex?` | `string` \| `null` | Optional book number. |

#### Returns

`string` \| `null`

Label, or `null` when series is empty.

***

### formatShelfBestPrice()

```ts
function formatShelfBestPrice(hint): string | null;
```

Single best price for shelf cards (member / primary only — no dual list).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hint` | \{ `list_price_label?`: `string` \| `null`; `member_price_label?`: `string` \| `null`; `price_label?`: `string` \| `null`; \} | Price label fields from a purchase hint. |
| `hint.list_price_label?` | `string` \| `null` | - |
| `hint.member_price_label?` | `string` \| `null` | - |
| `hint.price_label?` | `string` \| `null` | - |

#### Returns

`string` \| `null`

Display string, or `null` when no prices.

***

### offerTerms()

```ts
function offerTerms(hint, now?): OfferTerms;
```

What a store says about a sale and about its credits.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `hint` | `Pick`\<[`PurchaseHint`](api.md#purchasehint), \| `"regular_price_label"` \| `"sale_ends_at"` \| `"credit_price"` \| `"credits_accepted"`\> | The store's offer. |
| `now?` | `Date` | The current time; a sale that ended before it is over. |

#### Returns

[`OfferTerms`](#offerterms)

The usual price to strike through, and what to say below.

***

### pickBetterDescription()

```ts
function pickBetterDescription(a, b): string | null;
```

Prefers richer store/Audnexus blurbs over short plain catalog teasers.

HTML descriptions win over plain text; otherwise the longer string wins.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `a` | `string` \| `null` \| `undefined` | Current description. |
| `b` | `string` \| `null` \| `undefined` | Incoming description. |

#### Returns

`string` \| `null`

Preferred non-empty description, or `null`.

***

### preferCatalogLanguageOrder()

```ts
function preferCatalogLanguageOrder<T>(items, preferred?): T[];
```

Stable soft-sort: preferred language first, then unknown, then other.

#### Type Parameters

| Type Parameter |
| ------ |
| <a id="type-parameter-t"></a> `T` *extends* `object` |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `items` | `T`[] | Rows with optional `language`. |
| `preferred?` | `string` | Preferred language code. |

#### Returns

`T`[]

New array sorted by [catalogLanguageRank](#cataloglanguagerank).

***

### preferredCatalogLanguage()

```ts
function preferredCatalogLanguage(): string;
```

Primary BCP-47 language tag from the browser (default `en`).

#### Returns

`string`

Two/three-letter language code.

***

### runtimeBucketBounds()

```ts
function runtimeBucketBounds(bucket): object;
```

Maps a runtime bucket to server min/max length filters.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `bucket` | [`RuntimeBucket`](#runtimebucket) | Selected runtime bucket. |

#### Returns

`object`

Optional `min_length_minutes` / `max_length_minutes`.

| Name | Type |
| ------ | ------ |
| `max_length_minutes?` | `number` |
| `min_length_minutes?` | `number` |

***

### seriesChoices()

```ts
function seriesChoices(names): string[];
```

One label per series among names that may spell it differently.

Names are grouped by [seriesKey](#serieskey); each group shows the spelling most
of its names use (the first seen on a tie).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `names` | `Iterable`\<`string`\> | Series names, blanks allowed. |

#### Returns

`string`[]

The labels, sorted.

***

### seriesKey()

```ts
function seriesKey(name): string;
```

The key series names are grouped by.

Stores spell one series differently (`King & Maxwell`, `King and Maxwell`);
the key reads `&` as `and` and ignores case, accents, apostrophes,
parenthesised text and extra spaces, as the server's series filter does.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | A series name. |

#### Returns

`string`

The key; empty for a blank name.

***

### sortCatalogTitles()

```ts
function sortCatalogTitles(titles, sortKey): CatalogTitle[];
```

Client-sorts catalog titles for keys the server does not re-rank locally.

Relevance / popularity / rating keep input order (server ranking).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `titles` | [`CatalogTitle`](#catalogtitle)[] | Catalog titles. |
| `sortKey` | [`CatalogSearchSort`](api.md#catalogsearchsort) | Sort key. |

#### Returns

[`CatalogTitle`](#catalogtitle)[]

Sorted copy or original order for server-ranked keys.

***

### splitGenres()

```ts
function splitGenres(raw): string[];
```

Splits a genre / category line into its labels, as the server's
`genre_labels` does: a line holding `;`, `|` or `>` splits on those alone,
so a label with a comma ("Mystery, Thriller & Suspense") stays whole; any
other line splits on commas. `&` and `/` never split.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` \| `null` \| `undefined` | Genre line as a store wrote it. |

#### Returns

`string`[]

Trimmed non-empty labels in written order.

***

### splitMetaList()

```ts
function splitMetaList(raw): string[];
```

Splits a list of names on commas, semicolons and bars.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `raw` | `string` \| `null` \| `undefined` | Combined list string. |

#### Returns

`string`[]

Trimmed non-empty parts.

***

### storeIconSrc()

```ts
function storeIconSrc(source): string | undefined;
```

Same-origin icon for a storefront or integration id (`audible`, `libro`, …).

Bookclerk downloads the icon the plugin names and serves a 128 px copy; the
route fails when no deployed plugin has that id, so callers fall back to a
monogram on error.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Store id. |

#### Returns

`string` \| `undefined`

Icon path, or `undefined` for an id that cannot name a plugin.

***

### storeLabel()

```ts
function storeLabel(source): string;
```

Human-readable label for a storefront plugin id in Discover filters.

Falls back to the id when the store is unknown so future plugins still render.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `source` | `string` | Store id (`audible`, `libro`, …). |

#### Returns

`string`

Display name for UI chrome.

***

### titleNeedsMeta()

```ts
function titleNeedsMeta(title): boolean;
```

Returns whether a title still needs public metadata enrichment.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Catalog title. |

#### Returns

`boolean`

True when core fields (description, length, publisher, narrators, series index) are incomplete.

***

### titleNeedsShelfMeta()

```ts
function titleNeedsShelfMeta(title): boolean;
```

Returns whether a shelf card should pull title-meta (includes missing overall rating).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `title` | [`CatalogTitle`](#catalogtitle) | Catalog title. |

#### Returns

`boolean`

True when [titleNeedsMeta](#titleneedsmeta) or `rating_overall` is unknown.

***

### withAudibleEditionFromAsin()

```ts
function withAudibleEditionFromAsin<T>(row): T;
```

Adds an Audible store edition when an ASIN is known and no Audible row exists.

Used by Discover shelves, Wishlist enrichment, and the shared detail modal so
Where-to-buy does not depend on which surface fetched title-meta first.

#### Type Parameters

| Type Parameter |
| ------ |
| <a id="type-parameter-t-1"></a> `T` *extends* `object` |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `row` | `T` | Title or detail fields that carry editions. |

#### Returns

`T`

The same object, or a copy with an Audible edition appended.
