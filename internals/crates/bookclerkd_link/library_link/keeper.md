# bookclerkd_link::library_link::keeper

A branch keeping its person's single-keeper store accounts fresh in the
libraries it shares them with ("one refresh keeper" in the library
catalog network ADR; [`bookclerk_library::control_plane::apply_keeper_update`](../../bookclerk_library/control_plane.md#apply_keeper_update)
is the library's side).

Each link runs one [`SignInPusher`](#signinpusher). A pass reads the accounts this
install shares with that library (`account_shares`, peer
`link:<library>`), keeps those whose storefront is not shareable, and
for each whose sign-in here differs from the one last pushed there
sends it up the link (`accounts.update`) with a revision above the last
one sent (`bookclerk_library::control_plane::KeptShare::next_revision`). The library applies it
only when it is newer than the last one it applied, so a push that is
retried, or overtaken by a newer one, changes nothing there. A push the
library does not take from this branch yet (`not_shared`, such as one
that overtook its offer) is sent again on the next pass.

Before it looks for newer sign-ins, a pass refreshes each kept account
ahead of expiry ([`SignInPusher::refresh_ahead`](#signinpusherrefresh_ahead)): it asks the
storefront to refresh the sign-in when its access token expires within
[`REFRESH_AHEAD`](#refresh_ahead) (`ContentSource.refreshCredentials`), so the library
gets the new sign-in before the old one lapses. The library never
refreshes a kept account itself: when one of its own calls finds the
sign-in expired anyway (this branch was offline), it marks the account,
and the pass reads the marks (`accounts.refresh_requests`) and refreshes
those at once. No lock or check-in is needed: whichever comes first, the
next push carries the refreshed sign-in, and the library applies only
sign-ins newer than the last.

A sign-in is told apart by a fingerprint of the account's secrets here
([`bookclerk_library::control_plane::SignIn`](../../bookclerk_library/control_plane.md#signin)): a sign-in in Accounts, a
refresh a storefront handed back, or a sign-in that arrived from the
library at join all change it, even two writes in one millisecond or
one whose clock went back. A push the library answers `stale` (it
already holds that revision, as after a lost answer) uses the revision
up but leaves the sign-in unsent, so the next pass sends it above it.

The first push of an account can meet a refresh the library saved after
it sent the account here: the library then answers `reconcile` with its
own sign-in instead of applying the push
([`bookclerk_library::control_plane::keeper_reconcile`](../../bookclerk_library/control_plane.md#keeper_reconcile)). When this
install's copy is still the one the library sent, it takes the
library's sign-in and pushes that back, which the library applies;
otherwise its own sign-in is newer, and it pushes it again with
`keeps_own`.

| Item | Kind | Summary |
| --- | --- | --- |
| [`RefreshSchedule`](#refreshschedule) | struct | When each kept account (plugin key, account id) is next due a refresh check; an account not listed is due now. |
| [`SignInPusher`](#signinpusher) | struct | Pushes the person's newer single-keeper sign-ins up one link. |
| [`PushPass`](#pushpass) | struct | What one pass did. |
| [`PUSH_POLL`](#push_poll) | constant | How often a link's pusher looks for newer sign-ins while connected. |
| [`REFRESH_AHEAD`](#refresh_ahead) | constant | How long before its access token expires a kept sign-in is refreshed. |

## Structs

### RefreshSchedule

```rust
pub struct RefreshSchedule {
    /* private fields */
}
```

When each kept account (plugin key, account id) is next due a
refresh check; an account not listed is due now.

Implements: `Debug`, `Default`

### SignInPusher

```rust
pub struct SignInPusher {
    pub state: Arc<AppState>,
    pub library: LibraryStore,
    pub library_id: String,
    pub handle: HostClientHandle,
    pub schedule: RefreshSchedule,
}
```

Pushes the person's newer single-keeper sign-ins up one link.

**Fields**

- `state`: Daemon state, for the plugins' credential declarations.
- `library`: This install's library.
- `library_id`: The library this link joined.
- `handle`: The link's client.
- `schedule`: When each kept account is next due a refresh check.

#### SignInPusher::run

```rust
pub async fn run(self, shutdown: Receiver<bool>)
```

Runs passes until `shutdown` turns true: at once, on each new
connection, and every [`PUSH_POLL`](#push_poll).

#### SignInPusher::push_once

```rust
pub async fn push_once(&self) -> Result<PushPass>
```

One pass over this link's kept accounts.

##### Errors

Returns a read error from before any push.

#### SignInPusher::refreshes_wanted

```rust
pub async fn refreshes_wanted(&self) -> BTreeSet<(String, String)>
```

The accounts the library asks this branch to refresh now
(`accounts.refresh_requests`); empty when it cannot be asked, as
the accounts are refreshed ahead of expiry anyway.

#### SignInPusher::refresh_ahead

```rust
pub async fn refresh_ahead(&self, key: &(String, String), wanted: bool)
```

Refreshes one kept account's sign-in here when it is due: always
when the library asked (`wanted`), otherwise when its access token
expires within [`REFRESH_AHEAD`](#refresh_ahead). The storefront stores what the
store hands back, and the pass then pushes it. A storefront that
cannot refresh on request is skipped; a failure is logged and the
account is tried again after `REFRESH_RECHECK`.

### PushPass

```rust
pub struct PushPass {
    pub applied: usize,
    pub settled: usize,
    pub not_kept: usize,
    pub retry: usize,
    pub taken: usize,
}
```

What one pass did.

**Fields**

- `applied`: Sign-ins the library applied.
- `settled`: Sign-ins the library already had; recorded so they are not sent
  again.
- `not_kept`: Sign-ins the library does not take from this branch (it doesn't
  count this branch as the account's keeper there, at least not yet);
  sent again next pass, and not logged.
- `retry`: Sign-ins that could not be sent this time; tried again next pass.
- `taken`: First pushes the library answered with its own newer sign-in, which
  this install took in place of its unchanged copy.

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

## Constants

### PUSH_POLL

```rust
pub const PUSH_POLL: Duration = _;
```

How often a link's pusher looks for newer sign-ins while connected.

### REFRESH_AHEAD

```rust
pub const REFRESH_AHEAD: Duration = _;
```

How long before its access token expires a kept sign-in is refreshed.
