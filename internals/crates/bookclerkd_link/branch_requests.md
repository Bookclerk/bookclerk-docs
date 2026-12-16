# bookclerkd_link::branch_requests

Interlibrary requests on this library: `POST /api/branch-requests`
asks a branch for a book it listed (`control_plane::branch_requests`).

The request becomes a `branch_request` job pinned to the branch's node,
and the branch is woken to claim it. The branch takes it automatically
for anything it listed; the book reaches this library through the
branch's catalog sync and is held through that branch.

## Structs

### BranchRequestQueued

```rust
pub struct BranchRequestQueued {
    pub job_id: String,
    pub node_id: String,
    pub already_queued: bool,
}
```

`POST /api/branch-requests` answer.

**Fields**

- `job_id`: The request's job (kind `branch_request`), as `/api/jobs` lists it.
- `node_id`: The branch the request went to.
- `already_queued`: `true` when a request for this work to this branch was already
  waiting or being taken; `job_id` is that request.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`
