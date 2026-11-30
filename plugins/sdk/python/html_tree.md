# bookclerk_plugin_sdk.html_tree

A small, tolerant HTML reader for store pages.

A tree of elements and text, and a CSS selector subset to find things in it.
Guests that scrape a store's HTML (catalog grids, product pages, account
pages) run it inside the isolate, where no DOM exists. The reader is sans-IO:
[`parse_html`](#parse_html) takes the page's text and never raises, so the fuzz tests
drive the same code a guest does. It is a line-by-line port of the
TypeScript SDK's `html` module, and both check the shared vectors in
`packages/plugin-sdk/scripts/fixtures/html-select-vectors.json`. Inside a
workerd isolate, import it as ``from bookclerk_plugin_sdk.html_tree import
...` (the module is not named `html`` so it never shadows the standard
library's).

Tree building follows the common HTML rules a store page relies on, not the
whole HTML5 algorithm:

- void elements (`br`, `img`, `input`, `meta`, ...) never hold
  children;
- `script`, `style`, `textarea`, `title` and the other raw text
  elements hold their text up to their own end tag (only `textarea` and
  `title` decode references in it);
- a new `li`, `dt`/`dd`, `option`, `tr`, `td`/`th` or table
  section, and a block element after an open `p`, close the element they
  imply;
- an end tag closes the nearest open element of that name, and one with no
  open element is ignored;
- comments, doctypes and processing instructions are dropped, and a tag cut
  off by the end of the input is dropped too;
- at most 512 elements are open at once: past that, a start tag closes the
  innermost element first, so the new element becomes its sibling.

Character references that end in `;` decode in text and attribute values
(see [`decode_html_entities`](storefront.md#decode_html_entities)). Tag and
attribute names are lower-cased; the first of two attributes with one name
wins.

| Name | Kind | Summary |
| --- | --- | --- |
| [`HtmlElement`](#htmlelement) | class | An element: its name, attributes and children. |
| [`HtmlText`](#htmltext) | class | A run of text in the tree. |
| [`Selector`](#selector) | class | A parsed selector list, reusable across calls. |
| [`parse_html`](#parse_html) | function | Reads a page into a tree. |
| [`parse_selector`](#parse_selector) | function | Parses a selector list in the supported subset (see `Selector`). |
| [`HtmlNode`](#htmlnode) | constant | An element, or text. |

## Classes

### HtmlElement

```python
class HtmlElement
```

An element: its name, attributes and children.

**Attributes**

- `name`: The lower-cased tag name; the root of a parsed page is `#document`.
- `parent`: The parent element; `None` only for the root.
- `attributes`: Attributes by lower-cased name, values decoded.
- `children`: Child elements and text, in order.

#### HtmlElement.__init__

```python
def __init__(
    self,
    name: str,
    attributes: dict[str, str],
    parent: HtmlElement | None,
) -> None
```

Makes an element.

**Args**

- `name`: The lower-cased tag name.
- `attributes`: Its attributes.
- `parent`: The parent element, or `None` for a root.

#### HtmlElement.type

```python
@property
def type(self) -> Literal['element']
```

Always `"element"`.

#### HtmlElement.attr

```python
def attr(self, name: str) -> str | None
```

One attribute's value.

**Args**

- `name`: The attribute name, any case.

**Returns**

The decoded value, or `None` when absent.

#### HtmlElement.classes

```python
def classes(self) -> list[str]
```

The element's class names.

**Returns**

The `class` attribute split on white space.

#### HtmlElement.text

```python
def text(self) -> str
```

All the text under the element, in order, as written.

Raw text such as a script's is included.

**Returns**

The text.

#### HtmlElement.elements

```python
def elements(self) -> list[HtmlElement]
```

The child elements, without text.

**Returns**

The elements, in order.

#### HtmlElement.ancestors

```python
def ancestors(self) -> list[HtmlElement]
```

The ancestors, nearest first, ending with the root.

**Returns**

The ancestors.

#### HtmlElement.select

```python
def select(self, selector: str | Selector) -> list[HtmlElement]
```

Every descendant element matching `selector`, in document order.

Each element is listed once. Ancestors above this element count for
descendant combinators, as in a browser's `querySelectorAll`.

**Args**

- `selector`: A selector in the supported subset (see [`parse_selector`](#parse_selector)).

**Returns**

The matching elements.

**Raises**

- `ValueError`: When the selector is outside the subset.

#### HtmlElement.select_first

```python
def select_first(self, selector: str | Selector) -> HtmlElement | None
```

The first descendant element matching `selector`.

**Args**

- `selector`: A selector in the supported subset.

**Returns**

The element, or `None`.

**Raises**

- `ValueError`: When the selector is outside the subset.

### HtmlText

```python
@dataclass(eq=False)
class HtmlText
```

A run of text in the tree.

**Attributes**

- `text`: The text, references decoded.
- `parent`: The element holding it.

#### HtmlText.type

```python
@property
def type(self) -> Literal['text']
```

Always `"text"`.

### Selector

```python
class Selector
```

A parsed selector list, reusable across calls.

Supported: type selectors and `*`; `.class`, `#id` and `[attr]`,
`[attr=v]`, `[attr*=v]`, `[attr^=v]`, `[attr$=v]` and
`[attr~=v]` (values quoted or bare); the descendant (space) and child
(`>`) combinators; and comma-separated lists. A backslash escapes the
next character in a name.

#### Selector.__init__

```python
def __init__(self, alternatives: list[list[_Step]]) -> None
```

Wraps parsed alternatives.

**Args**

- `alternatives`: The steps of each comma-separated alternative, left to right.

#### Selector.matches

```python
def matches(self, el: HtmlElement) -> bool
```

Whether `el` matches any alternative.

**Args**

- `el`: The element.

**Returns**

Whether it matches.

## Functions

### parse_html

```python
def parse_html(html: str) -> HtmlElement
```

Reads a page into a tree.

Never raises: anything it cannot read becomes text or is dropped (see
the module notes).

**Args**

- `html`: The page's text.

**Returns**

The root (`#document`), whose children are the page's top-level
nodes.

### parse_selector

```python
def parse_selector(text: str) -> Selector
```

Parses a selector list in the supported subset (see [`Selector`](#selector)).

**Args**

- `text`: The selector.

**Returns**

The parsed selector.

**Raises**

- `ValueError`: When it is empty or outside the subset.

## Constants

### HtmlNode

```python
HtmlNode = Union['HtmlElement', HtmlText]
```

An element, or text.
