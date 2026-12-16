# bookclerkd_auth::branch_authorize

The authorization request of a joining branch: the query
`/oidc/authorize` forwards to the SPA page `/join/approve` for the
built-in public client [`BRANCH_CLIENT_ID`](../bookclerk_node_proto/README.md#branch_client_id), how it is parsed and why it
may be malformed. The node API's branch enrollment
(`bookclerkd::node_api::branch`) serves the flow; the OIDC provider
([`crate::oidc`](oidc.md)) only checks the request before forwarding it.

| Item | Kind | Summary |
| --- | --- | --- |
| [`BranchAuthorizeParams`](#branchauthorizeparams) | struct | The authorization request a consent is for (the query `/oidc/authorize` forwarded to `/join/approve`). |
| [`parse_branch_query`](#parse_branch_query) | function | Parses an authorize query string; `None` when a parameter repeats or the shape is wrong. |
| [`branch_request_problem`](#branch_request_problem) | function | Why a branch authorization request is malformed, or `None`. |

## Structs

### BranchAuthorizeParams

```rust
pub struct BranchAuthorizeParams {
    pub client_id: String,
    pub redirect_uri: String,
    pub response_type: String,
    pub scope: Option<String>,
    pub state: Option<String>,
    pub code_challenge: String,
    pub code_challenge_method: Option<String>,
    pub branch_name: Option<String>,
    pub shared_branch_offer: Option<String>,
}
```

The authorization request a consent is for (the query `/oidc/authorize`
forwarded to `/join/approve`).

**Fields**

- `client_id`: Must be [`BRANCH_CLIENT_ID`](../bookclerk_node_proto/README.md#branch_client_id).
- `redirect_uri`: Where the code goes: loopback or https.
- `response_type`: Must be `code`.
- `scope`: Must be [`BRANCH_SCOPE`](../bookclerk_node_proto/README.md#branch_scope).
- `state`: Echoed on the redirect.
- `code_challenge`: PKCE S256 challenge.
- `code_challenge_method`: Must be `S256`.
- `branch_name`: The name the branch asks to join as.
- `shared_branch_offer`: `1` when the joining install offers to join as a shared branch
  ([`bookclerk_node_proto::SHARED_BRANCH_OFFER_PARAM`](../bookclerk_node_proto/README.md#shared_branch_offer_param)).

#### BranchAuthorizeParams::shared_branch_offered

```rust
pub fn shared_branch_offered(&self) -> bool
```

True when the joining install offered to join as a shared branch.

Implements: `Clone`, `ComposeSchema`, `Debug`, `Deserialize<'de>`, `IntoParams`, `ToSchema`

## Functions

### parse_branch_query

```rust
pub fn parse_branch_query(raw: &str) -> Option<BranchAuthorizeParams>
```

Parses an authorize query string; `None` when a parameter repeats or the
shape is wrong.

### branch_request_problem

```rust
pub fn branch_request_problem(params: &BranchAuthorizeParams) -> Option<&'static str>
```

Why a branch authorization request is malformed, or `None`.
