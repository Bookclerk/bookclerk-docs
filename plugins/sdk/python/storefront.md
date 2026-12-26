# bookclerk_plugin_sdk.storefront

Record helpers for storefront plugins.

The same name splitting, entity decoding, identifier and language
normalization the Rust storefront crate (`bookclerk-storefront`) and the
TypeScript SDK's `storefront` module apply, so a store listed by a plugin
in any language produces the same credits, identifiers and languages. The
shared vectors in ``packages/plugin-sdk/scripts/fixtures/
storefront-text-vectors.json`` check all three. Inside a workerd isolate,
import it as `from bookclerk_plugin_sdk.storefront import ...`.

| Name | Kind | Summary |
| --- | --- | --- |
| [`abridgement_from_flag`](#abridgement_from_flag) | function | Whether an edition is abridged, from a store's flag. |
| [`credit`](#credit) | function | One credit at the role's default level, or none for a blank name. |
| [`credits_from_display`](#credits_from_display) | function | Credits for a store's display list ("Jane Doe & John Roe"). |
| [`credits_from_names`](#credits_from_names) | function | Credits for a list of names, all with one role. |
| [`decode_html_entities`](#decode_html_entities) | function | Decode HTML character references that end in `;`. |
| [`identifier`](#identifier) | function | An identifier, or none for a blank value. |
| [`language_rank`](#language_rank) | function | How well a listing's language fits a preference, for ordering hits. |
| [`normalize_identifier`](#normalize_identifier) | function | An identifier in the form the library compares. |
| [`normalize_language`](#normalize_language) | function | A language as a two- or three-letter code. |
| [`sample_url`](#sample_url) | function | A sample link, kept only when it is a clean absolute `https://` URL. |
| [`series_entries`](#series_entries) | function | The series a title belongs to, as a list of at most one entry. |
| [`entity_page_window`](#entity_page_window) | function | The slice of a store's full entity list that one page names. |
| [`split_display_names`](#split_display_names) | function | Split a store's display list of names into names, after decoding entities. |
| [`DEFAULT_PREFERRED_LANGUAGE`](#default_preferred_language) | constant |  |
| [`NAME_SEPARATOR`](#name_separator) | constant | Joins a name and its suffix ("Martin King, Jr."). |
| [`MAX_ENTITY_PAGE`](#max_entity_page) | constant | Most books one page of a `listSeries` / `listContributor` reply may carry. |
| [`DEFAULT_ENTITY_PAGE`](#default_entity_page) | constant | Books per entity page when the host sends no page size. |

## Functions

### abridgement_from_flag

```python
def abridgement_from_flag(is_abridged: bool | None) -> str
```

Whether an edition is abridged, from a store's flag.

**Args**

- `is_abridged`: The store's flag, if it sent one.

**Returns**

`unknown` without a flag, else `abridged` or `unabridged`.

### credit

```python
def credit(name: str, role: str) -> dict[str, Any] | None
```

One credit at the role's default level, or none for a blank name.

**Args**

- `name`: The person's name.
- `role`: What they did (a `CreditRole` wire name).

**Returns**

The credit, or `None` when the name is blank.

### credits_from_display

```python
def credits_from_display(display: str | None, role: str) -> list[dict[str, Any]]
```

Credits for a store's display list ("Jane Doe & John Roe").

**Args**

- `display`: The list, if the store sent one.
- `role`: What they did.

**Returns**

A credit per name [`split_display_names`](#split_display_names) finds.

### credits_from_names

```python
def credits_from_names(names: Iterable[str], role: str) -> list[dict[str, Any]]
```

Credits for a list of names, all with one role.

**Args**

- `names`: The names.
- `role`: What they did.

**Returns**

A credit per non-blank name, in order.

### decode_html_entities

```python
def decode_html_entities(raw: str) -> str
```

Decode HTML character references that end in `;`.

Named ones come from the WHATWG table, plus decimal (`&#39;`) and hex
(`&#x27;`). A reference that does not decode is left as written.

**Args**

- `raw`: Text as the store sent it.

**Returns**

The decoded text.

### identifier

```python
def identifier(
    scheme: str,
    value: str,
    marketplace: str | None=None,
) -> dict[str, Any] | None
```

An identifier, or none for a blank value.

**Args**

- `scheme`: The identifier's scheme (an `IdentifierScheme` wire name).
- `value`: Its value.
- `marketplace`: The marketplace it belongs to (ASINs), if any.

**Returns**

The identifier with value and marketplace trimmed, or `None`.

### language_rank

```python
def language_rank(hit_language: str | None, preferred: str) -> Literal[0, 1, 2]
```

How well a listing's language fits a preference, for ordering hits.

**Args**

- `hit_language`: The listing's language, if known.
- `preferred`: The person's preferred language.

**Returns**

`0` for the preferred language, `1` for unknown, `2` for another.

### normalize_identifier

```python
def normalize_identifier(scheme: str, raw: str) -> str | None
```

An identifier in the form the library compares.

ASINs are upper-cased; ISBNs lose separators and become ISBN-13 when they
are a valid ISBN-10; catalog ids are upper-cased. A source id is
`label:value`, its value kept but for Unicode composition (NFC).

**Args**

- `scheme`: The identifier's scheme.
- `raw`: The value as the store gave it.

**Returns**

The normalized value, or `None` when blank or a catalog or source id
that is not in its form.

### normalize_language

```python
def normalize_language(raw: str) -> str | None
```

A language as a two- or three-letter code.

BCP 47 tags keep their primary subtag; common names and MARC codes map to
ISO 639-1 ("English", "eng", "fre"); any other two- or three-byte subtag
stays as it is.

**Args**

- `raw`: The language as the store gave it.

**Returns**

The code, lowercased, or `None` when unknown or blank.

### sample_url

```python
def sample_url(raw: str) -> str | None
```

A sample link, kept only when it is a clean absolute `https://` URL.

**Args**

- `raw`: The link as the store gave it.

**Returns**

The trimmed link, or `None` without a host, or with white space or
control characters.

### series_entries

```python
def series_entries(
    name: str | None,
    position: str | None=None,
    store_series_id: str | None=None,
) -> list[dict[str, Any]]
```

The series a title belongs to, as a list of at most one entry.

**Args**

- `name`: The series name, if any.
- `position`: The title's place in it ("3", "1.5"), if any.
- `store_series_id`: The store's own id for the series, if it has one; the host lists the series by it (`listSeries`).

**Returns**

One entry for a non-blank name, else none.

### entity_page_window

```python
def entity_page_window(total: int, page: int, limit: int) -> tuple[int, int, int | None]
```

The slice of a store's full entity list that one page names.

For a store that answers a whole series or author list at once.

**Args**

- `total`: How many books the store listed.
- `page`: The page asked for (1-based; 0 is read as 1).
- `limit`: The page size asked for; 0 is `DEFAULT_ENTITY_PAGE`, and it never exceeds `MAX_ENTITY_PAGE`.

**Returns**

`(start, end, next_page)`: the slice, and the next page when one
follows (else `None`).

### split_display_names

```python
def split_display_names(display: str) -> list[str]
```

Split a store's display list of names into names, after decoding entities.

Names split on `,`, `;`, `&` and the word `and`; a suffix such as
`Jr.` stays with the name before it. White space runs read as one space.

**Args**

- `display`: The list as the store shows it.

**Returns**

The names, trimmed, in order; empty pieces are dropped.

## Constants

### DEFAULT_PREFERRED_LANGUAGE

```python
DEFAULT_PREFERRED_LANGUAGE = 'en'
```

### NAME_SEPARATOR

```python
NAME_SEPARATOR = ', '
```

Joins a name and its suffix ("Martin King, Jr.").

### MAX_ENTITY_PAGE

```python
MAX_ENTITY_PAGE = 100
```

Most books one page of a `listSeries` / `listContributor` reply may carry.

### DEFAULT_ENTITY_PAGE

```python
DEFAULT_ENTITY_PAGE = 20
```

Books per entity page when the host sends no page size.
