# bookclerkd_link::download_requests

Download requests on this library: `POST /api/download-requests` asks
the library to download a book it holds on one of its own store
accounts but has no copy of yet (`control_plane::plan_download_request`).

The request becomes an ordinary acquire of one edition on the account
that holds it, paced like any download the host starts for someone.
Once the copy is there, the patron's clerk takes it like any other
book the library has a copy of.

## Structs

### DownloadRequestQueued

```rust
pub struct DownloadRequestQueued {
    pub job_id: String,
    pub edition_id: String,
    pub already_queued: bool,
}
```

`POST /api/download-requests` answer.

**Fields**

- `job_id`: The acquire job, as `/api/jobs` lists it.
- `edition_id`: The edition being downloaded.
- `already_queued`: `true` when a download of that edition was already waiting or
  running; `job_id` is that download.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `Serialize`, `ToSchema`
