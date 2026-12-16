# bookclerkd_link::library_link::connections

Store connections across the libraries this install is a branch of
("Accounts on every instance" in the library catalog network ADR).

- `POST /api/config/join/connections` `{library_id, accounts}`: "Add my
  connections to *library*". The branch's person picks some of their own
  connected accounts; the branch seals them to the library's owner box
  key over the link's socket ([`HostClientHandle::offer_accounts`](../../bookclerk_node_client/README.md#hostclienthandleoffer_accounts)),
  records where each went (`account_shares`, peer `link:<library>`) and
  answers what the library kept.
- `POST /api/config/join/connections/disconnect` `{plugin_key,
  account_id, everywhere}`: disconnects one of the person's accounts
  here, and with `everywhere` also in every linked library it was
  shared with (`accounts.remove` up each link).

Only an active Owner may call them, and each acts only through the links
that Owner joined: the join binds a link to its person
(`LibraryLink::person_user_id`,
the Owner who elevated into the joining session, or else the install's
only Owner), because the library attributes what arrives to the user its
node row names as the branch's owner. Another Owner is refused on add
and their disconnect stays on this install. Each call to a library is
bounded by [`LIBRARY_CALL_TIMEOUT`](#library_call_timeout), inside the routes' API deadline. An
account of a single-keeper storefront travels too: this branch then keeps
its login fresh in the library ([`super::keeper`](keeper.md)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`ConnectionsAdded`](#connectionsadded) | struct | JSON body after `POST /api/config/join/connections`. |
| [`Disconnected`](#disconnected) | struct | JSON body after `POST /api/config/join/connections/disconnect`. |
| [`post_join_connections`](#post_join_connections) | function | `POST /api/config/join/connections`: "Add my connections to *library*". |
| [`post_join_connections_disconnect`](#post_join_connections_disconnect) | function | `POST /api/config/join/connections/disconnect`: disconnects one of the person's store accounts here, and with `everywhere` in every linked library it was shared with. |
| [`LIBRARY_CALL_TIMEOUT`](#library_call_timeout) | constant | Longest one call to a library may take on these routes (the client otherwise waits up to its 30 s request timeout for a connection); the routes' API deadline in `api_timeout_for_path` leaves room for one other connection request ahead of this one (`CONNECTIONS_LOCK`) and margin above both. |

## Structs

### ConnectionsAdded

```rust
pub struct ConnectionsAdded {
    pub added: u64,
    pub already_here: u64,
    pub taken: u64,
    pub failed: u64,
    pub not_sent: u64,
    pub not_allowed: bool,
}
```

JSON body after `POST /api/config/join/connections`.

**Fields**

- `added`: Accounts now connected in the library for the person.
- `already_here`: Accounts the person had already connected there.
- `taken`: Accounts connected to someone else there; left as they are.
- `failed`: Accounts that could not be kept there.
- `not_sent`: Accounts not sent: not the person's, not connected, or of a
  storefront whose sign-ins can't be shared.
- `not_allowed`: The library's operator does not let the person connect store
  accounts there; nothing was kept.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### Disconnected

```rust
pub struct Disconnected {
    pub here: bool,
    pub libraries: Vec<String>,
    pub unreached: Vec<String>,
}
```

JSON body after `POST /api/config/join/connections/disconnect`.

**Fields**

- `here`: The account was the person's here and is disconnected here now.
- `libraries`: Linked libraries (parent library ids) that confirmed the disconnect.
- `unreached`: Linked libraries that could not be reached or refused; the account
  stays connected there until the person disconnects it there.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### post_join_connections

```rust
pub async fn post_join_connections(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<AddConnectionsBody>,
) -> Response
```

`POST /api/config/join/connections`: "Add my connections to *library*".

### post_join_connections_disconnect

```rust
pub async fn post_join_connections_disconnect(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<DisconnectBody>,
) -> Response
```

`POST /api/config/join/connections/disconnect`: disconnects one of the
person's store accounts here, and with `everywhere` in every linked
library it was shared with.

## Constants

### LIBRARY_CALL_TIMEOUT

```rust
pub const LIBRARY_CALL_TIMEOUT: Duration = _;
```

Longest one call to a library may take on these routes (the client
otherwise waits up to its 30 s request timeout for a connection); the
routes' API deadline in `api_timeout_for_path` leaves room for one
other connection request ahead of this one (`CONNECTIONS_LOCK`) and
margin above both.
