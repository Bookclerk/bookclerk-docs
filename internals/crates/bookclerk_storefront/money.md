# bookclerk_storefront::money

Money in a currency's own minor units, and what an offer says beyond its
price: the regular price of a sale, when it ends, and the price in
credits.

| Item | Kind | Summary |
| --- | --- | --- |
| [`OfferTerms`](#offerterms) | struct | What an offer says beyond its price. |
| [`CreditSale`](#creditsale) | enum | Whether a store sells an edition for its membership credits. |
| [`minor_digits`](#minor_digits) | function | How many decimals `currency` has: 2 for most, 0 for the yen, 3 for a few dinars. An unknown code counts as 2. |
| [`to_minor_units`](#to_minor_units) | function | A decimal amount in whole minor units of `currency`: `14.95` USD is 1495, `600.0` JPY is 600. |
| [`money_label`](#money_label) | function | A price as a label: `$14.95`, `£9.99`, `¥600`, `12.00 CAD`, or `FREE` at zero or less. |

## Structs

### OfferTerms

```rust
pub struct OfferTerms {
    pub regular_price_cents: Option<i64>,
    pub regular_price_label: Option<String>,
    pub sale_ends_at: Option<DateTime<Utc>>,
    pub credit_price: Option<i64>,
    pub credit_sale: CreditSale,
}
```

What an offer says beyond its price.

**Fields**

- `regular_price_cents`: What the price is reduced from while a sale open to everyone runs, in
  minor units; `None` when the price is the usual one.
- `regular_price_label`: The store's text for the regular price (`$29.99`).
- `sale_ends_at`: When the sale ends, when the store says.
- `credit_price`: Whole credits the store takes for the edition.
- `credit_sale`: Whether the store takes credits for the edition.

#### OfferTerms::checked

```rust
pub fn checked(self, price_cents: Option<i64>) -> Self
```

The terms as they can be trusted, next to the price they go with.

A store's answer is untrusted, so what makes no sense is left out: a
regular price that is not above `price_cents`, a sale end without a
sale, and a credit price that is not between 1 and 1,000 or that comes
with a refusal. A credit price means credits are accepted.

##### Arguments

* `price_cents` - What someone without an account pays, when known.

Implements: `Clone`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### CreditSale

```rust
pub enum CreditSale {
    Unknown,
    Accepted,
    Refused,
}
```

Whether a store sells an edition for its membership credits.

**Variants**

- `Unknown`: The store did not say, or has no credits.
- `Accepted`: The edition can be bought with credits.
- `Refused`: The store has credits, but does not take them for this edition.

#### CreditSale::as_str

```rust
pub fn as_str(self) -> &'static str
```

The stored and API name.

#### CreditSale::parse

```rust
pub fn parse(text: &str) -> Self
```

Parses [`Self::as_str`](#creditsaleas_str) text; anything else is [`Self::Unknown`](#creditsale).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Deserialize<'de>`, `Eq`, `From<CreditSale>`, `Hash`, `PartialEq`, `Serialize`

## Functions

### minor_digits

```rust
pub fn minor_digits(currency: &str) -> u32
```

How many decimals `currency` has: 2 for most, 0 for the yen, 3 for a few
dinars. An unknown code counts as 2.

#### Arguments

* `currency` - ISO 4217 code, in any case.

### to_minor_units

```rust
pub fn to_minor_units(amount: f64, currency: &str) -> Option<i64>
```

A decimal amount in whole minor units of `currency`: `14.95` USD is 1495,
`600.0` JPY is 600.

#### Arguments

* `amount` - The amount in major units, as a store's JSON number.
* `currency` - ISO 4217 code.

#### Returns

The minor units, never negative; `None` when the amount is not finite or
is implausibly large.

### money_label

```rust
pub fn money_label(minor: i64, currency: &str) -> String
```

A price as a label: `$14.95`, `£9.99`, `¥600`, `12.00 CAD`, or `FREE` at
zero or less.

#### Arguments

* `minor` - The price in minor units of `currency`.
* `currency` - ISO 4217 code; empty reads as USD.
