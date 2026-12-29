# bookclerk_workerd::granted_activity

`POST /activity/<op>` and `POST /patrons/<op>` on the granted reverse
channel: a workerd isolate's `env.ACTIVITY` and `env.PATRONS` calls,
parsed and answered over plain byte slices.

The isolate holds one grant token minted at `open` that reaches only
these and the calls of [`crate::granted_library`](granted_library.md). Every request is checked with the same
`bookclerk_plugin_abi::activity` rules the host applies again when it
serves `Activity` and `Patrons`, so a malformed call fails here with a
typed error and never reaches the host. Whether the operator approved a
call's scope is the host's check. Keeping parsing sans-IO lets the
`activity_route` fuzz target drive the code the bridge runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ActivityGrant`](#activitygrant) | struct | The host stubs behind `env.ACTIVITY` and `env.PATRONS`; the one the operator approved nothing for is absent. |
| [`RouteExternalId`](#routeexternalid) | struct | `POST /patrons/linked` and `POST /patrons/unlink` body. |
| [`ActivityCall`](#activitycall) | enum | One checked `env.ACTIVITY` or `env.PATRONS` call, ready for the host. |
| [`ActivityReply`](#activityreply) | enum | What the host answered one `ActivityCall` with. |
| [`parse_activity_call`](#parse_activity_call) | function | Parses and checks one call. |
| [`activity_reply_json`](#activity_reply_json) | function | Encodes a host answer as the route's JSON reply body: the answer's own ABI shape, `{"patronId": ...}` for `linked` and `redeem`, and `{}` for `unlink`. |
| [`MAX_ACTIVITY_ROUTE_BODY_BYTES`](#max_activity_route_body_bytes) | constant | Largest request body of a `[bindings]` call: a review at `maxReviewTextBytes` and `maxReviewTitleBytes` with every character escaped, plus room for the book and the patron. The ABI checks bound each field once decoded; this only bounds the read. |
| [`ACTIVITY_ROUTE_PATHS`](#activity_route_paths) | constant | Paths the route serves. |

## Structs

### ActivityGrant

```rust
pub struct ActivityGrant {
    pub activity: Option<Rc<dyn Activity>>,
    pub patrons: Option<Rc<dyn Patrons>>,
}
```

The host stubs behind `env.ACTIVITY` and `env.PATRONS`; the one the operator approved
nothing for is absent.

**Fields**

- `activity`: Host side of `env.ACTIVITY`.
- `patrons`: Host side of `env.PATRONS`.

Implements: `Clone`, `Default`

### RouteExternalId

```rust
pub struct RouteExternalId {
    pub external_id: String,
}
```

`POST /patrons/linked` and `POST /patrons/unlink` body.

**Fields**

- `external_id`: The outside account's own id.

Implements: `Clone`, `Debug`, `Deserialize<'de>`, `Eq`, `PartialEq`, `Serialize`

## Enums

### ActivityCall

```rust
pub enum ActivityCall {
    List(ActivityQuery),
    Change(Box<ActivityEdit>),
    Patrons(PatronListParams),
    Link(PatronLinkParams),
    Linked(String),
    Unlink(String),
    Redeem(RedeemCodeParams),
}
```

One checked `env.ACTIVITY` or `env.PATRONS` call, ready for the host.

**Variants**

- `List`: `Activity.list`.
- `Change`: `Activity.change`.
- `Patrons`: `Patrons.list`.
- `Link`: `Patrons.linkUrl`.
- `Linked`: `Patrons.linked`.
- `Unlink`: `Patrons.unlink`.
- `Redeem`: `Patrons.redeemCode`.

Implements: `Clone`, `Debug`, `PartialEq`

### ActivityReply

```rust
pub enum ActivityReply {
    Page(ActivityPage),
    Changed(ActivityChanged),
    Patrons(PatronPage),
    Link(PatronLinkUrl),
    Linked(Option<String>),
    Done,
}
```

What the host answered one [`ActivityCall`](#activitycall) with.

**Variants**

- `Page`: A page of activity.
- `Changed`: What a change came to.
- `Patrons`: A page of patrons.
- `Link`: A one-time link address.
- `Linked`: The linked patron, or none; for a link code, whom it linked.
- `Done`: A link was removed.

Implements: `Clone`, `Debug`, `PartialEq`

## Functions

### parse_activity_call

```rust
pub fn parse_activity_call(path: &str, body: &[u8]) -> Result<ActivityCall, PluginError>
```

Parses and checks one call.

#### Arguments

* `path` - Request path, one of [`ACTIVITY_ROUTE_PATHS`](#activity_route_paths).
* `body` - Request body bytes, already bounded by
  [`MAX_ACTIVITY_ROUTE_BODY_BYTES`](#max_activity_route_body_bytes).

#### Returns

The call, with every field within the ABI limits.

#### Errors

Returns `not_found` for a path the route does not serve, and
`invalid_params` or `invalid_cursor` for malformed JSON or a field the
ABI refuses.

### activity_reply_json

```rust
pub fn activity_reply_json(reply: &ActivityReply) -> Result<Vec<u8>>
```

Encodes a host answer as the route's JSON reply body: the answer's own
ABI shape, `{"patronId": ...}` for `linked` and `redeem`, and `{}` for `unlink`.

#### Errors

Returns the serializer's error, which a well-formed answer never produces.

## Constants

### MAX_ACTIVITY_ROUTE_BODY_BYTES

```rust
pub const MAX_ACTIVITY_ROUTE_BODY_BYTES: u32 = _;
```

Largest request body of a `[bindings]` call: a review at
`maxReviewTextBytes` and `maxReviewTitleBytes` with every character
escaped, plus room for the book and the patron. The ABI checks bound each
field once decoded; this only bounds the read.

### ACTIVITY_ROUTE_PATHS

```rust
pub const ACTIVITY_ROUTE_PATHS: [&str; 7] = _;
```

Paths the route serves.
