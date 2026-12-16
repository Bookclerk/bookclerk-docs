# bookclerkd_link::routes

The HTTP routes this crate serves, by who may call them.

The daemon's router composes every crate's [`route_groups`]: it wraps
each group in the auth layer its [`Access`](../bookclerkd_core/openapi.md#access) names, and the OpenAPI
document reads the same groups, so a served route always has its spec
entry and states the access that is enforced.

## Functions

### route_groups

```rust
pub fn route_groups() -> Vec<RouteGroup>
```

Every route group this crate serves, with who may call it.

#### Returns

The groups for joining and leaving a library, library consents and jobs,
library cards, linked libraries, and branch and download requests.
