# bookclerkd_link::library_link::api

Operator API for host consent (H-4 design, step 8):

- `GET /api/config/library-consents`: the libraries this install
  is enrolled in (no key material: links carry ids, origin and state
  only), what each asks to run here (version, grant, and the archive URL
  and digest this host would fetch), and how this host stands on it;
- `POST /api/config/library-consents/approve`: approve one request by
  the `request_digest` the listing shows (refused with `409` when the
  recorded request is no longer that one, `404` when none is recorded,
  `400` for a narrowing it does not ask for, `503` on a store fault),
  optionally narrowed (denied domains, bindings, or all network);
- `POST /api/config/library-consents/revoke`: withdraw an approval (a
  revoke holds: a platform plugin is not approved automatically again).

- `POST /api/config/libraries/{library_id}/scan`: ask the library
  to queue a scan for this node's owner (H-5);
- `POST /api/config/libraries/{library_id}/jobs`: the owner's state of
  jobs this node may see.

All of them are operator-only: owner plugins run under this install's
jail with this install's network, so only its operator consents. A
change wakes every link supervisor in this process
([`super::consent::notify_consent_changed`](consent.md#notify_consent_changed)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`LibraryLinkView`](#librarylinkview) | struct | A library this install is a branch of: ids, origin and state, never key material. |
| [`RemoteConsentView`](#remoteconsentview) | struct | An owner library's request to run a plugin on this install, and what the operator answered. |
| [`RequestedArtifact`](#requestedartifact) | struct | The archive an owner library deploys to this install. |
| [`LibraryConsentsResponse`](#libraryconsentsresponse) | struct | JSON body for `GET /api/config/library-consents`. |
| [`ConsentChanged`](#consentchanged) | struct | JSON body after a consent was approved or revoked. |
| [`LibraryScanPlanned`](#libraryscanplanned) | struct | JSON body after the owner library queued a scan for this install. |
| [`LibraryJobsResponse`](#libraryjobsresponse) | struct | JSON body for `POST /api/config/libraries/{library_id}/jobs`. |
| [`ApproveBody`](#approvebody) | struct | `POST /api/config/library-consents/approve` body. |
| [`RevokeBody`](#revokebody) | struct | `POST /api/config/library-consents/revoke` body. |
| [`LibraryScanBody`](#libraryscanbody) | struct | `POST /api/config/libraries/{library_id}/scan` body. |
| [`LibraryJobsBody`](#libraryjobsbody) | struct | `POST /api/config/libraries/{library_id}/jobs` body. |
| [`get_library_consents`](#get_library_consents) | function | `GET /api/config/library-consents`. |
| [`post_library_consent_approve`](#post_library_consent_approve) | function | `POST /api/config/library-consents/approve`. |
| [`post_library_consent_revoke`](#post_library_consent_revoke) | function | `POST /api/config/library-consents/revoke`. |
| [`post_library_scan`](#post_library_scan) | function | `POST /api/config/libraries/{library_id}/scan`: asks the library to queue a scan for this node's owner (H-5). The owner's planner decides what that user may scan; the answer lists the queued job ids. |
| [`post_library_jobs`](#post_library_jobs) | function | `POST /api/config/libraries/{library_id}/jobs`: the owner's view of jobs this node may see (those it would be trusted to claim). |

## Structs

### LibraryLinkView

```rust
pub struct LibraryLinkView {
    pub library_id: String,
    pub owner_origin: String,
    pub node_id: String,
    pub pinned: bool,
    pub library_key: Option<LibraryKey>,
    pub state: String,
    pub enrolled_at: String,
    pub share_books: bool,
    pub include_branches: bool,
    pub work_for_members: bool,
    pub keep_member_copies: bool,
    pub max_jobs: Option<usize>,
    pub job_share: Option<usize>,
    pub list_members_books: bool,
    pub keep_copies: bool,
    pub running: Option<bool>,
}
```

A library this install is a branch of: ids, origin and state, never key material.

**Fields**

- `library_id`: The library id.
- `owner_origin`: The library's canonical origin.
- `node_id`: The node id the library minted for this install.
- `pinned`: Whether the link pins the library's self-signed certificate.
- `library_key`: The library's own identity key, pinned when this install joined;
  `null` when the stored one can't be read, and the link then does not
  connect.
- `state`: `active`, `revoked`, or `left`.
- `enrolled_at`: RFC 3339 enrollment time.
- `share_books`: "Share this branch's books with the library".
- `include_branches`: "Include books from my own branches".
- `work_for_members`: "Download for other members of the library": this install takes the library's work for its other members too, not only its owner's (off by default).
- `keep_member_copies`: "Keep copies of other members' books": a book acquired here for another member is also written to this install's own destinations (off by default).
- `max_jobs`: The most jobs this install runs for the library at once, as its operator set it; `null` gives the library an equal share of the machine.
- `job_share`: How many jobs the library may have running here now: its share of the machine after this install's own work, within `max_jobs`. Only the listing and sharing routes report it, and only while the link's client runs.
- `list_members_books`: "List my members' books to the library": the library's catalog
  lookups are answered with members' books (except those who opted
  out) as well as the owner's.
- `keep_copies`: "Keep copies on this computer": the branch takes the library's
  copies of its person's books into its own storage. The branch takes
  the library's work and shows its books whether or not this is on.
- `running`: Whether this install's client for the link is running now; only the join routes report it.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### RemoteConsentView

```rust
pub struct RemoteConsentView {
    pub library_id: String,
    pub plugin_key: String,
    pub requested_version: String,
    pub requested_grant: Value,
    pub requested_scopes: Vec<ConsentScopeView>,
    pub requested_artifact: RequestedArtifact,
    pub request_digest: String,
    pub approved_version: Option<String>,
    pub grant: Value,
    pub approved_at: Option<String>,
    pub approved_by: Option<String>,
    pub revoked_at: Option<String>,
    pub updated_at: String,
    pub state: &'static str,
    pub pending: Vec<String>,
}
```

An owner library's request to run a plugin on this install, and what the operator answered.

**Fields**

- `library_id`: The parent library's id.
- `plugin_key`: Canonical plugin key.
- `requested_version`: Version the owner deploys here now.
- `requested_grant`: The owner's approved grant for that version.
- `requested_scopes`: What the request's consent scopes mean, one row per scope.
- `requested_artifact`: The archive the owner deploys to this install.
- `request_digest`: Digest of the request as a whole; an approval names it so a changed request is not approved by mistake.
- `approved_version`: Version this install's operator approved, when any.
- `grant`: The grant the operator consented to, when any.
- `approved_at`: RFC 3339 approval time.
- `approved_by`: Who approved (`operator`, or `platform` for an automatic approval).
- `revoked_at`: RFC 3339 time the operator revoked the approval.
- `updated_at`: RFC 3339 time of the last write.
- `state`: How this host stands on the request: `consented`, `awaiting_host_consent` (no approval, or a revoked one), `awaiting_host_reapproval` (the owner changed the request or the archive since the approval), or `invalid_grant` (a grant that does not parse).
- `pending`: What the owner's current request asks for beyond the request the operator approved, as the operator-facing lines the CLI prints; empty when nothing was approved yet or the request stays within the approval.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### RequestedArtifact

```rust
pub struct RequestedArtifact {
    pub url: String,
    pub archive_sha256: String,
    pub payload_root_sha256: String,
}
```

The archive an owner library deploys to this install.

**Fields**

- `url`: Where the owner fetches it from.
- `archive_sha256`: SHA-256 of the archive.
- `payload_root_sha256`: Payload-root digest of the tree it unpacks to.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LibraryConsentsResponse

```rust
pub struct LibraryConsentsResponse {
    pub libraries: Vec<LibraryLinkView>,
    pub consents: Vec<RemoteConsentView>,
}
```

JSON body for `GET /api/config/library-consents`.

**Fields**

- `libraries`: Every library this install is a branch of.
- `consents`: Every plugin request from those libraries, pending or answered.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ConsentChanged

```rust
pub struct ConsentChanged {
    pub consent: RemoteConsentView,
}
```

JSON body after a consent was approved or revoked.

**Fields**

- `consent`: The consent as stored now.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LibraryScanPlanned

```rust
pub struct LibraryScanPlanned {
    pub library_id: String,
    pub created: Vec<String>,
    pub duplicates: Vec<String>,
    pub queue_full: u64,
}
```

JSON body after the owner library queued a scan for this install.

**Fields**

- `library_id`: The parent library's id.
- `created`: Ids of the jobs the owner created.
- `duplicates`: Ids of jobs that were already pending or running.
- `queue_full`: Planned jobs the owner's queue had no room for.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### LibraryJobsResponse

```rust
pub struct LibraryJobsResponse {
    pub jobs: Vec<JobStatusEntry>,
}
```

JSON body for `POST /api/config/libraries/{library_id}/jobs`.

**Fields**

- `jobs`: The owner's state of each job this install may see, in request order.

Implements: `ComposeSchema`, `Debug`, `Serialize`, `ToSchema`

### ApproveBody

```rust
pub struct ApproveBody {
    /* private fields */
}
```

`POST /api/config/library-consents/approve` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### RevokeBody

```rust
pub struct RevokeBody {
    /* private fields */
}
```

`POST /api/config/library-consents/revoke` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

### LibraryScanBody

```rust
pub struct LibraryScanBody {
    /* private fields */
}
```

`POST /api/config/libraries/{library_id}/scan` body.

Implements: `ComposeSchema`, `Debug`, `Default`, `Deserialize<'de>`, `ToSchema`

### LibraryJobsBody

```rust
pub struct LibraryJobsBody {
    /* private fields */
}
```

`POST /api/config/libraries/{library_id}/jobs` body.

Implements: `ComposeSchema`, `Debug`, `Deserialize<'de>`, `ToSchema`

## Functions

### get_library_consents

```rust
pub async fn get_library_consents(
    __arg0: State<Arc<AppState>>,
) -> Result<Json<LibraryConsentsResponse>, Response>
```

`GET /api/config/library-consents`.

### post_library_consent_approve

```rust
pub async fn post_library_consent_approve(
    __arg0: State<Arc<AppState>>,
    __arg1: Json<ApproveBody>,
) -> Result<Json<ConsentChanged>, Response>
```

`POST /api/config/library-consents/approve`.

### post_library_consent_revoke

```rust
pub async fn post_library_consent_revoke(
    __arg0: State<Arc<AppState>>,
    __arg1: Json<RevokeBody>,
) -> Result<Json<ConsentChanged>, Response>
```

`POST /api/config/library-consents/revoke`.

### post_library_scan

```rust
pub async fn post_library_scan(
    __arg0: State<Arc<AppState>>,
    __arg1: Path<String>,
    body: Option<Json<Option<LibraryScanBody>>>,
) -> Result<Json<LibraryScanPlanned>, Response>
```

`POST /api/config/libraries/{library_id}/scan`: asks the library
to queue a scan for this node's owner (H-5). The owner's planner decides
what that user may scan; the answer lists the queued job ids.

### post_library_jobs

```rust
pub async fn post_library_jobs(
    __arg0: State<Arc<AppState>>,
    __arg1: Path<String>,
    __arg2: Json<LibraryJobsBody>,
) -> Result<Json<LibraryJobsResponse>, Response>
```

`POST /api/config/libraries/{library_id}/jobs`: the owner's view of jobs
this node may see (those it would be trusted to claim).
