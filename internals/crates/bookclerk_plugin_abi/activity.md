# bookclerk_plugin_abi::activity

Sans-IO checks for the `ACTIVITY` and `PATRONS` bindings.

A plugin looks up and changes what patrons do with books through
[`crate::Activity`](README.md#activity), and links outside accounts to patrons through
[`crate::Patrons`](README.md#patrons). The guest SDK applies these checks before a call
leaves, and the host again before one reaches the library, so malformed
input never gets there. They work over plain values, which lets the fuzz
target and the unit tests drive the code the host runs.

Whether the operator approved the scope a call needs, whether the patron
exists and what they may see are the host's checks: only it knows.

| Item | Kind | Summary |
| --- | --- | --- |
| [`CheckedQuery`](#checkedquery) | struct | A lookup whose fields are well formed. |
| [`CheckedRedeem`](#checkedredeem) | struct | A checked `RedeemCodeParams`. |
| [`ActivityArea`](#activityarea) | enum | The part of `activity` a call is about. Each has its own consent scopes. |
| [`BookName`](#bookname) | enum | How an `BookRef` names its book, once it names exactly one. |
| [`LinkCodeRef`](#linkcoderef) | enum | A link code as a checked `RedeemCodeParams` names it. |
| [`parse_patron_id`](#parse_patron_id) | function | The patron `patron_id` names: a user id in decimal, without a sign, a leading zero or anything around it, so that one patron is never named two ways. |
| [`check_book`](#check_book) | function | Checks that `book` names one book in one way. |
| [`check_activity_edit`](#check_activity_edit) | function | Checks a change before it leaves the guest and again before the library sees it. |
| [`check_activity_query`](#check_activity_query) | function | Checks a lookup. |
| [`entry_kind`](#entry_kind) | function | The kind of an entry. |
| [`entry_patron`](#entry_patron) | function | The patron an entry names, if it names one. |
| [`check_activity_page`](#check_activity_page) | function | Checks a page the host answers: entries of the kind asked for, no more than asked, and nobody named without the `.identity` scope. |
| [`check_patron_list`](#check_patron_list) | function | Checks a request for a page of patrons. |
| [`check_patron_page`](#check_patron_page) | function | Checks a page of patrons the host answers. |
| [`check_external_id`](#check_external_id) | function | Checks an outside account's id. |
| [`check_patron_link`](#check_patron_link) | function | Checks a request for a link address. The label is shown to the patron who confirms the link, so it must read as what it is. |
| [`normalize_link_code`](#normalize_link_code) | function | The canonical form of a link code a person typed: capitals, without spaces and hyphens, and with the letters Crockford's base 32 reads as digits (`O` as 0, `I` and `L` as 1). A code's hash is that of this form. |
| [`check_redeem_code`](#check_redeem_code) | function | Checks a call that uses up a link code. |

## Structs

### CheckedQuery

```rust
pub struct CheckedQuery<'a> {
    pub kind: ActivityKind,
    pub patron: Option<i64>,
    pub work_id: Option<&'a str>,
    pub cursor: Option<&'a str>,
    pub limit: u32,
}
```

A lookup whose fields are well formed.

**Fields**

- `kind`: The kind of entry.
- `patron`: Only this patron's entries.
- `work_id`: Only entries about this work.
- `cursor`: Where the page before ended.
- `limit`: Most entries to answer, 1 to `maxActivityPage`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### CheckedRedeem

```rust
pub struct CheckedRedeem {
    pub code: LinkCodeRef,
    pub account: Option<PatronLinkParams>,
}
```

A checked [`RedeemCodeParams`](../bookclerk_plugin_abi_wire/generated.md#redeemcodeparams).

**Fields**

- `code`: The code to use up.
- `account`: The account to link when it is a patron's code; `None` when it is
  the library's.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### ActivityArea

```rust
pub enum ActivityArea {
    Wishlist,
    Follows,
    Progress,
    Ratings,
    Reviews,
}
```

The part of `activity` a call is about. Each has its own consent scopes.

**Variants**

- `Wishlist`: Wishes.
- `Follows`: Followed series, authors and narrators.
- `Progress`: Progress and reading status.
- `Ratings`: Ratings.
- `Reviews`: Reviews.

#### ActivityArea::ALL

```rust
pub const ALL: [Self; 5] = _
```

Every area, in the order the consent screens show them.

#### ActivityArea::key

```rust
pub fn key(self) -> &'static str
```

The area's key under `[bindings.activity]`, which is also its name on
`env.ACTIVITY` and the last part of its scope.

#### ActivityArea::read_scope

```rust
pub fn read_scope(self) -> String
```

The scope that covers looking the area up.

#### ActivityArea::identity_scope

```rust
pub fn identity_scope(self) -> String
```

The scope that adds who each entry belongs to.

#### ActivityArea::write_scope

```rust
pub fn write_scope(self) -> String
```

The scope that covers changing the area.

#### ActivityArea::of_kind

```rust
pub fn of_kind(kind: ActivityKind) -> Self
```

The area an entry kind belongs to.

#### ActivityArea::of_change

```rust
pub fn of_change(change: &ActivityChange) -> Self
```

The area a change belongs to.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `Hash`, `Ord`, `PartialEq`, `PartialOrd`

### BookName

```rust
pub enum BookName<'a> {
    Work(&'a str),
    Edition(&'a str),
    Product { plugin_key: Option<&'a str>, product_id: &'a str },
    Asin(&'a str),
    Isbn(&'a str),
}
```

How an [`BookRef`](../bookclerk_plugin_abi_wire/generated.md#bookref) names its book, once it names exactly one.

**Variants**

- `Work`: The library's work id.
- `Edition`: The library's edition id.
- `Product`: A store's product id.
  - `plugin_key`: Plugin key of the store; `None` is the calling plugin.
  - `product_id`: The store's id.
- `Asin`: An Audible ASIN.
- `Isbn`: An ISBN-10 or ISBN-13.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### LinkCodeRef

```rust
pub enum LinkCodeRef {
    Code(String),
    Hash(String),
}
```

A link code as a checked [`RedeemCodeParams`](../bookclerk_plugin_abi_wire/generated.md#redeemcodeparams) names it.

**Variants**

- `Code`: The code, in the form [`normalize_link_code`](#normalize_link_code) gives it.
- `Hash`: Its SHA-256, as unpadded base64url.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Functions

### parse_patron_id

```rust
pub fn parse_patron_id(patron_id: &str) -> Option<i64>
```

The patron `patron_id` names: a user id in decimal, without a sign, a
leading zero or anything around it, so that one patron is never named two
ways.

### check_book

```rust
pub fn check_book(book: &BookRef) -> Result<BookName<'_>>
```

Checks that `book` names one book in one way.

#### Returns

How it names it.

#### Errors

`invalid_params` when no name or several are set, when `pluginKey` comes
without `productId`, or when the name has spaces, control or non-ASCII
characters or is over `maxActivityIdBytes`.

### check_activity_edit

```rust
pub fn check_activity_edit(edit: &ActivityEdit) -> Result<i64>
```

Checks a change before it leaves the guest and again before the library
sees it.

#### Returns

The patron it is for.

#### Errors

`invalid_params` for a patron id that is no patron's, a malformed book,
follow, rating, date or status, or text over its limit.

### check_activity_query

```rust
pub fn check_activity_query(query: &ActivityQuery) -> Result<CheckedQuery<'_>>
```

Checks a lookup.

#### Errors

`invalid_params` for a malformed patron or work id, a work id on a lookup
of follows, or a limit over `maxActivityPage`; `invalid_cursor` for a
malformed cursor.

### entry_kind

```rust
pub fn entry_kind(entry: &ActivityEntry) -> ActivityKind
```

The kind of an entry.

### entry_patron

```rust
pub fn entry_patron(entry: &ActivityEntry) -> Option<&str>
```

The patron an entry names, if it names one.

### check_activity_page

```rust
pub fn check_activity_page(
    page: &ActivityPage,
    query: &CheckedQuery<'_>,
    identity: bool,
) -> Result<()>
```

Checks a page the host answers: entries of the kind asked for, no more
than asked, and nobody named without the `.identity` scope.

#### Arguments

* `page` - The page.
* `query` - What was asked.
* `identity` - Whether the caller may learn who entries belong to.

#### Errors

`internal` for a page that breaks one of them, which is a fault of the
host; nothing of it reaches the plugin.

### check_patron_list

```rust
pub fn check_patron_list(params: &PatronListParams) -> Result<(Option<i64>, u32)>
```

Checks a request for a page of patrons.

#### Returns

Where the page before ended, and how many patrons to answer.

#### Errors

`invalid_params` for a limit over `maxActivityPage`, `invalid_cursor` for
a malformed cursor.

### check_patron_page

```rust
pub fn check_patron_page(page: &PatronPage, max: u32) -> Result<()>
```

Checks a page of patrons the host answers.

#### Errors

`internal` when it holds more than `limit` patrons.

### check_external_id

```rust
pub fn check_external_id(external_id: &str) -> Result<()>
```

Checks an outside account's id.

#### Errors

`invalid_params` when it is empty, over `maxPatronExternalIdBytes`, or
holds a control character.

### check_patron_link

```rust
pub fn check_patron_link(params: &PatronLinkParams) -> Result<()>
```

Checks a request for a link address. The label is shown to the patron who
confirms the link, so it must read as what it is.

#### Errors

`invalid_params` for a malformed `externalId`, or a label that is blank,
over `maxPatronLinkLabelBytes`, or holds a control, invisible or
text-direction character.

### normalize_link_code

```rust
pub fn normalize_link_code(typed: &str) -> Option<String>
```

The canonical form of a link code a person typed: capitals, without
spaces and hyphens, and with the letters Crockford's base 32 reads as
digits (`O` as 0, `I` and `L` as 1). A code's hash is that of this form.

#### Returns

The `linkCodeChars` characters; `None` for text that is no code.

### check_redeem_code

```rust
pub fn check_redeem_code(params: &RedeemCodeParams) -> Result<CheckedRedeem>
```

Checks a call that uses up a link code.

#### Errors

`invalid_params` when not exactly one of `code` and `codeHash` is set, for
a malformed hash, for a patron's code without an account
[`check_patron_link`](#check_patron_link) accepts, and for a library's code with one.
`not_found` for text that can be no code, as for a code nobody made: the
person may have mistyped it.
