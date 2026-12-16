# bookclerkd_auth::routes

The HTTP routes this crate serves, by who may call them.

The daemon's router composes every crate's [`route_groups`]: it wraps
each group in the auth layer its [`Access`](../bookclerkd_core/openapi.md#access) names, and the OpenAPI
document reads the same groups, so a served route always has its spec
entry and states the access that is enforced.

| Item | Kind | Summary |
| --- | --- | --- |
| [`route_groups`](#route_groups) | function | Every route group this crate serves, with who may call it. |
| [`module_route_groups`](#module_route_groups) | function | The route groups this crate's modules register themselves, in a fixed order. |

## Functions

### route_groups

```rust
pub fn route_groups() -> Vec<RouteGroup>
```

Every route group this crate serves, with who may call it.

#### Returns

The groups for sign-in, users, sessions, notifications, account mail,
profiles and admin controls.

### module_route_groups

```rust
pub fn module_route_groups() -> Vec<RouteGroup>
```

The route groups this crate's modules register themselves, in a fixed order.

The daemon appends these after every crate's [`route_groups`](#route_groups), in this
order, so their place in the OpenAPI document does not move.

#### Returns

The OIDC provider and relying party, passkeys, TOTP, password reset,
recovery codes, account recovery and the library key's recovery copy.
