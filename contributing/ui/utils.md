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

### titleDetailDialogClass

```ts
const titleDetailDialogClass: "w-full max-w-3xl lg:max-w-4xl xl:max-w-5xl" = "w-full max-w-3xl lg:max-w-4xl xl:max-w-5xl";
```

Title detail dialog width classes — wider than form modals for commerce + reviews.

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
