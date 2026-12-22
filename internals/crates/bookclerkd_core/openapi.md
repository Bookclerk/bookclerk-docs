# bookclerkd_core::openapi

The OpenAPI pieces route handlers name: who a route group admits
([`Access`](#access)), the route group types, and shared schemas such as
[`BinaryBody`](#binarybody). The document itself is assembled in the daemon.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BinaryBody`](#binarybody) | struct | A request body of raw bytes (a file upload), documented as `type: string, format: binary` so generated clients send the bytes rather than a JSON array. |
| [`Access`](#access) | enum | Who a route group admits, as enforced by its auth layer. |
| [`replicas_schema`](#replicas_schema) | function | The schema of a placement's `replicas`: a replica count (0 stops every replica) or `"all"`, as `bookclerk_control_plane::Replicas` serializes. |
| [`ADMINISTRATORS_RULE`](#administrators_rule) | constant | The `x-bookclerk-access` rule of a route whose handler admits only the operator, Owners and Administrators, behind a layer that admits more callers. |
| [`SWITCHED_ADMINISTRATORS_RULE`](#switched_administrators_rule) | constant | `ADMINISTRATORS_RULE` for a route that also reads one of the Administrator's switches. |

## Structs

### BinaryBody

```rust
pub struct BinaryBody(/* private */);
```

A request body of raw bytes (a file upload), documented as
`type: string, format: binary` so generated clients send the bytes
rather than a JSON array.

Implements: `ComposeSchema`, `ToSchema`

## Enums

### Access

```rust
pub enum Access {
    Public,
    Operator,
    OperatorOrAdministrator,
    OperatorOrOwner,
    OperatorOrNodeOwner,
    OperatorOrUser,
    OperatorOrPortal,
    Player,
}
```

Who a route group admits, as enforced by its auth layer.

The variants mirror the `require_*` middleware in [`crate::auth`](auth.md); the
document states each as security requirements plus an `x-bookclerk-access`
extension with the role rule in words.

**Variants**

- `Public`: No auth layer. The handler checks what it needs (a session, a
  signed request, a form secret) and says so in its description.
- `Operator`: `require_operator_auth`: the operator token or session only.
- `OperatorOrAdministrator`: `require_operator_or_administrator_auth`: the operator, or a user
  with the Administrator role or above.
- `OperatorOrOwner`: `require_operator_or_owner_auth`: the operator, or an Owner.
- `OperatorOrNodeOwner`: `require_operator_or_node_owner_auth`: the operator, or a user who
  owns at least one node.
- `OperatorOrUser`: `require_operator_or_user_auth`: the operator, or any signed-in user.
- `OperatorOrPortal`: `require_operator_or_portal_auth`: the operator, or any portal session.
- `Player`: `crate::player::admit_player_card`: a player card's access token
  only; no session, cookie or operator token.

#### Access::gates_enrollment

```rust
pub fn gates_enrollment(self) -> bool
```

True when the layer resolves a library user's session and so refuses
a user who still has to enroll a second factor
(`crate::totp::enrollment_blocks`) before the handler runs: every
layer but the public and operator-only ones.

#### Access::schemes

```rust
pub fn schemes(self) -> &'static [&'static str]
```

The security schemes any one of which satisfies the layer.

##### Returns

Scheme names from `security_schemes`; empty for [`Access::Public`](#access).

#### Access::rule

```rust
pub fn rule(self) -> &'static str
```

The role rule in words, for the `x-bookclerk-access` extension.

##### Returns

One sentence naming who may call the route.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### replicas_schema

```rust
pub fn replicas_schema() -> Schema
```

The schema of a placement's `replicas`: a replica count (0 stops every
replica) or `"all"`, as [`bookclerk_control_plane::Replicas`](../bookclerk_control_plane/README.md#replicas)
serializes.

#### Returns

A `oneOf` of a non-negative integer and the string `all`.

## Constants

### ADMINISTRATORS_RULE

```rust
pub const ADMINISTRATORS_RULE: &str = "The operator, or a signed-in Owner or Administrator.";
```

The `x-bookclerk-access` rule of a route whose handler admits only the
operator, Owners and Administrators, behind a layer that admits more
callers.

A route declares it as an extension of its `#[utoipa::path]`
(`extensions(("x-bookclerk-access" = json!(…)))`), and the document keeps
it in place of the group's [`Access::rule`](#accessrule).

### SWITCHED_ADMINISTRATORS_RULE

```rust
pub const SWITCHED_ADMINISTRATORS_RULE: &str = "The operator, a signed-in Owner, or a signed-in Administrator whose switch for it is on.";
```

[`ADMINISTRATORS_RULE`](#administrators_rule) for a route that also reads one of the
Administrator's switches.
