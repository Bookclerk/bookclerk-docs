# utils

## Variables

### pageHeaderClass

```ts
const pageHeaderClass: "sticky top-0 z-10 border-b border-ink/15 bg-bar px-3 py-2.5 sm:px-5 short:py-1" = "sticky top-0 z-10 border-b border-ink/15 bg-bar px-3 py-2.5 sm:px-5 short:py-1";
```

The bar across the top of every signed-in page, which stays while the page scrolls.

***

### pageWidthClass

```ts
const pageWidthClass: "w-full" = "w-full";
```

The width of a page's header and main: the whole window, however wide.

No page sits between gutters. From 1440 to 3440 px everything sized in
`rem` grows with the window (index.css), so a wide one gets larger parts
and more of them rather than stretched ones.

***

### proseClass

```ts
const proseClass: "[&_b]:font-semibold [&_strong]:font-semibold [&_p]:mb-2 [&_p:last-child]:mb-0 [&_ul]:my-2 [&_ul]:list-disc [&_ul]:pl-5 [&_ol]:my-2 [&_ol]:list-decimal [&_ol]:pl-5" = "[&_b]:font-semibold [&_strong]:font-semibold [&_p]:mb-2 [&_p:last-child]:mb-0 [&_ul]:my-2 [&_ul]:list-disc [&_ul]:pl-5 [&_ol]:my-2 [&_ol]:list-decimal [&_ol]:pl-5";
```

Text from a store or a site, as `prepareDescriptionHtml` makes it: its paragraphs, lists and bold.

***

### selectClass

```ts
const selectClass: "min-h-10 rounded-md border border-ink/15 bg-card-strong px-2.5 text-base text-ink outline-none focus:border-teal focus:ring-2 focus:ring-teal/30 disabled:opacity-60" = "min-h-10 rounded-md border border-ink/15 bg-card-strong px-2.5 text-base text-ink outline-none focus:border-teal focus:ring-2 focus:ring-teal/30 disabled:opacity-60";
```

A select, in a row, a form or a query.

## Functions

### cn()

```ts
function cn(...inputs): string;
```

Merges Tailwind class names with conflict resolution via `tailwind-merge`.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| ...`inputs` | `ClassValue`[] | Class values accepted by `clsx`. |

#### Returns

`string`

Merged class string.
