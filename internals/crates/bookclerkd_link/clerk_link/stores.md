# bookclerkd_link::clerk_link::stores

On a clerk: connecting store accounts on a library this install holds a
card for.

A clerk runs no storefront and opens no port, so the library signs in to
the store for it ([`bookclerk_node_proto::ClerkStores`](../../bookclerk_node_proto/README.md#clerkstores)). These routes
send the library's clerk routes with the card, for this install's own
Accounts page:

- `GET /api/config/clerk/stores` lists the library's stores and the
  person's accounts there;
- `POST /api/config/clerk/stores/sign-in` starts a browser sign-in and
  answers the address to open in the system browser: a one-use page on
  the library's own origin, never one the library names elsewhere;
- `POST /api/config/clerk/stores/password` passes an email and password
  to the library, for a store that takes them. They are never stored or
  logged here.

The library decides everything, as it does on its own Accounts page. Its
answers are read by the strict parsers of `bookclerk-node-proto`, and of
a refusal only the status is read.

| Item | Kind | Summary |
| --- | --- | --- |
| [`ClerkStoresQuery`](#clerkstoresquery) | struct | Which library a clerk's Accounts page asks about. |
| [`ClerkStoreSignInBody`](#clerkstoresigninbody) | struct | `POST /api/config/clerk/stores/sign-in` body. |
| [`ClerkStorePasswordBody`](#clerkstorepasswordbody) | struct | `POST /api/config/clerk/stores/password` body. Its `Debug` prints neither the email nor the password. |
| [`ClerkStoreSignInPage`](#clerkstoresigninpage) | struct | `POST /api/config/clerk/stores/sign-in` answer. |
| [`get_clerk_stores`](#get_clerk_stores) | function | `GET /api/config/clerk/stores`: the stores a library this install holds a card for can connect accounts of, and the accounts the card's person has there. The library is asked each time; nothing is kept here. |
| [`post_clerk_store_sign_in`](#post_clerk_store_sign_in) | function | `POST /api/config/clerk/stores/sign-in`: starts a browser sign-in to a store on a library this install holds a card for, and answers the page to open in the system browser. |
| [`post_clerk_store_password`](#post_clerk_store_password) | function | `POST /api/config/clerk/stores/password`: connects an account of a store that takes an email and a password, on a library this install holds a card for. |

## Structs

### ClerkStoresQuery

```rust
pub struct ClerkStoresQuery {
    /* private fields */
}
```

Which library a clerk's Accounts page asks about.

Implements: `Debug`, `Deserialize<'de>`, `IntoParams`

### ClerkStoreSignInBody

```rust
pub struct ClerkStoreSignInBody {
    /* private fields */
}
```

`POST /api/config/clerk/stores/sign-in` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkStorePasswordBody

```rust
pub struct ClerkStorePasswordBody {
    /* private fields */
}
```

`POST /api/config/clerk/stores/password` body. Its `Debug` prints
neither the email nor the password.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### ClerkStoreSignInPage

```rust
pub struct ClerkStoreSignInPage {
    /* private fields */
}
```

`POST /api/config/clerk/stores/sign-in` answer.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

## Functions

### get_clerk_stores

```rust
pub async fn get_clerk_stores(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Query<ClerkStoresQuery>,
) -> Response
```

`GET /api/config/clerk/stores`: the stores a library this install holds
a card for can connect accounts of, and the accounts the card's person
has there. The library is asked each time; nothing is kept here.

### post_clerk_store_sign_in

```rust
pub async fn post_clerk_store_sign_in(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkStoreSignInBody>,
) -> Response
```

`POST /api/config/clerk/stores/sign-in`: starts a browser sign-in to a
store on a library this install holds a card for, and answers the page
to open in the system browser.

The library links the account to the card's person when the sign-in ends;
`GET /api/config/clerk/stores` shows the store as signing in until then.

### post_clerk_store_password

```rust
pub async fn post_clerk_store_password(
    __arg0: State<Arc<AppState>>,
    __arg1: Extension<UserCaller>,
    __arg2: Json<ClerkStorePasswordBody>,
) -> Response
```

`POST /api/config/clerk/stores/password`: connects an account of a store
that takes an email and a password, on a library this install holds a
card for.
