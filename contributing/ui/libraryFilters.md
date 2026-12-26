# libraryFilters

## Functions

### formatDate()

```ts
function formatDate(iso): string;
```

Formats an ISO date for library tables. A day without a time
(`2023-05-02`, or midnight UTC, which is how stores give a publication
date) is that day everywhere, not the evening before in zones behind UTC.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `iso` | `string` \| `null` | ISO timestamp or date, or `null`. |

#### Returns

`string`

Locale short date, raw string on parse failure, or `—`.

***

### formatDuration()

```ts
function formatDuration(minutes): string;
```

Formats runtime minutes as `Xh Ym` (or `—` when unknown).

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `minutes` | `number` \| `null` | Length in minutes, or `null`. |

#### Returns

`string`

Human-readable duration.
