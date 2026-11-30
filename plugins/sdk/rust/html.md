# bookclerk_plugin_sdk::html

A small, tolerant HTML reader for store pages: a tree of elements and text
and a CSS selector subset to find things in it.

Guests that scrape a store's HTML (catalog grids, product pages, account
pages) read it without a browser. The reader is sans-IO: [`parse_html`](#parse_html)
takes the page's text and never fails, so the fuzz target drives the same
code a guest does. It is a port of the TypeScript SDK's `parseHtml`
(`packages/plugin-sdk/src/html.ts`) and the Python SDK's `html_tree`, and
all three check the shared vectors in
`packages/plugin-sdk/scripts/fixtures/html-select-vectors.json`.

Tree building follows the common HTML rules a store page relies on, not
the whole HTML5 algorithm:

- void elements (`br`, `img`, `input`, `meta`, …) never hold children;
- `script`, `style`, `textarea`, `title` and the other raw text elements
  hold their text up to their own end tag (only `textarea` and `title`
  decode references in it);
- a new `li`, `dt`/`dd`, `option`, `tr`, `td`/`th` or table section, and a
  block element after an open `p`, close the element they imply;
- an end tag closes the nearest open element of that name, and one with
  no open element is ignored;
- comments, doctypes and processing instructions are dropped, and a tag
  cut off by the end of the input is dropped too;
- at most 512 elements are open at once: past that, a start tag closes
  the innermost element first, so the new element becomes its sibling.

Character references that end in `;` decode in text and attribute values
(WHATWG named references, decimal and hex; one that does not decode is
kept as written). Tag and attribute names are lower-cased; the first of
two attributes with one name wins.

```rust
use bookclerk_plugin_sdk::html::parse_html;

let page = parse_html(r#"<ul><li class="book"><a href="/b/1">Dune</a></ul>"#);
let links = page.root().select("li.book > a").expect("a supported selector");
assert_eq!(links[0].attr("href"), Some("/b/1"));
assert_eq!(links[0].text(), "Dune");
```

| Item | Kind | Summary |
| --- | --- | --- |
| [`HtmlDocument`](#htmldocument) | struct | A parsed page: the tree `parse_html` builds. |
| [`HtmlElement`](#htmlelement) | struct | An element of a `HtmlDocument`: a cheap handle that borrows the tree. |
| [`HtmlText`](#htmltext) | struct | A run of text in a `HtmlDocument`. |
| [`SelectorError`](#selectorerror) | struct | A selector outside the supported subset. |
| [`Selector`](#selector) | struct | A parsed selector list, reusable across calls. |
| [`HtmlNode`](#htmlnode) | enum | A child of an element: an element or a text run. |
| [`parse_html`](#parse_html) | function | Reads a page into a tree. Never fails: anything it cannot read becomes text or is dropped (see the module notes). |
| [`parse_selector`](#parse_selector) | function | Parses a selector list in the supported subset (see `Selector`). |

## Structs

### HtmlDocument

```rust
pub struct HtmlDocument {
    /* private fields */
}
```

A parsed page: the tree [`parse_html`](#parse_html) builds.

#### HtmlDocument::root

```rust
pub fn root(&self) -> HtmlElement<'_>
```

The root element, named `#document`, whose children are the page's
top-level nodes.

Implements: `Clone`, `Debug`

### HtmlElement

```rust
pub struct HtmlElement<'a> {
    /* private fields */
}
```

An element of a [`HtmlDocument`]: a cheap handle that borrows the tree.

Two handles are equal when they name the same element of the same tree.

#### HtmlElement::name

```rust
pub fn name(&self) -> &'a str
```

The lower-cased tag name; the root of a parsed page is `#document`.

#### HtmlElement::parent

```rust
pub fn parent(&self) -> Option<HtmlElement<'a>>
```

The parent element; `None` only for the root.

#### HtmlElement::attrs

```rust
pub fn attrs(&self) -> &'a [(String, String)]
```

The attributes in source order: lower-cased names, decoded values,
one per name.

#### HtmlElement::attr

```rust
pub fn attr(&self, name: &str) -> Option<&'a str>
```

One attribute's value.

##### Arguments

* `name` - The attribute name, in any case.

##### Returns

The decoded value, or `None` when the element has no such attribute.

#### HtmlElement::classes

```rust
pub fn classes(&self) -> Vec<&'a str>
```

The element's class names: the `class` attribute split on ASCII
white space.

#### HtmlElement::children

```rust
pub fn children(&self) -> Vec<HtmlNode<'a>>
```

The child elements and text runs, in order.

#### HtmlElement::elements

```rust
pub fn elements(&self) -> Vec<HtmlElement<'a>>
```

The child elements, without text, in order.

#### HtmlElement::ancestors

```rust
pub fn ancestors(&self) -> Vec<HtmlElement<'a>>
```

The ancestors, nearest first, ending with the root.

#### HtmlElement::text

```rust
pub fn text(&self) -> String
```

All the text under the element, in order, as written (raw text such
as a script's included).

#### HtmlElement::select

```rust
pub fn select(&self, selector: &str) -> Result<Vec<HtmlElement<'a>>, SelectorError>
```

Every descendant element matching `selector`, in document order, each
once. Ancestors above this element count for descendant combinators,
as in a browser's `querySelectorAll`.

##### Arguments

* `selector` - A selector in the supported subset (see [`Selector`](#selector)).

##### Errors

[`SelectorError`](#selectorerror) when the selector is empty or outside the subset.

#### HtmlElement::select_with

```rust
pub fn select_with(&self, selector: &Selector) -> Vec<HtmlElement<'a>>
```

Every descendant element matching an already parsed `selector`, in
document order, each once.

#### HtmlElement::select_first

```rust
pub fn select_first(
    &self,
    selector: &str,
) -> Result<Option<HtmlElement<'a>>, SelectorError>
```

The first descendant element matching `selector`, in document order.

##### Errors

[`SelectorError`](#selectorerror) when the selector is empty or outside the subset.

#### HtmlElement::select_first_with

```rust
pub fn select_first_with(&self, selector: &Selector) -> Option<HtmlElement<'a>>
```

The first descendant element matching an already parsed `selector`.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### HtmlText

```rust
pub struct HtmlText<'a> {
    /* private fields */
}
```

A run of text in a [`HtmlDocument`](#htmldocument).

#### HtmlText::text

```rust
pub fn text(&self) -> &'a str
```

The text, references decoded (raw text elements keep theirs as
written).

#### HtmlText::parent

```rust
pub fn parent(&self) -> HtmlElement<'a>
```

The element holding the text.

Implements: `Clone`, `Copy`, `Debug`

### SelectorError

```rust
pub struct SelectorError {
    /* private fields */
}
```

A selector outside the supported subset.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

### Selector

```rust
pub struct Selector {
    /* private fields */
}
```

A parsed selector list, reusable across calls.

Supported: type selectors and `*`; `.class`, `#id` and `[attr]`,
`[attr=v]`, `[attr*=v]`, `[attr^=v]`, `[attr$=v]` and `[attr~=v]` (values
quoted or bare); the descendant (space) and child (`>`) combinators; and
comma-separated lists. A backslash escapes the next character in a name.

#### Selector::matches

```rust
pub fn matches(&self, el: HtmlElement<'_>) -> bool
```

Whether `el` matches any alternative.

Implements: `Clone`, `Debug`

## Enums

### HtmlNode

```rust
pub enum HtmlNode<'a> {
    Element(HtmlElement<'a>),
    Text(HtmlText<'a>),
}
```

A child of an element: an element or a text run.

**Variants**

- `Element`: An element.
- `Text`: A run of text.

Implements: `Clone`, `Copy`, `Debug`

## Functions

### parse_html

```rust
pub fn parse_html(html: &str) -> HtmlDocument
```

Reads a page into a tree. Never fails: anything it cannot read becomes
text or is dropped (see the module notes).

#### Arguments

* `html` - The page's text.

#### Returns

The tree; [`HtmlDocument::root`](#htmldocumentroot) is `#document`, whose children are the
page's top-level nodes.

### parse_selector

```rust
pub fn parse_selector(text: &str) -> Result<Selector, SelectorError>
```

Parses a selector list in the supported subset (see [`Selector`](#selector)).

#### Arguments

* `text` - The selector.

#### Errors

[`SelectorError`](#selectorerror) when it is empty or outside the subset.
