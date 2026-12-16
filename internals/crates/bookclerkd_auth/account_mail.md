# bookclerkd_auth::account_mail

Account mail (`docs/server/notifications.md#account-mail`): the messages
the library sends about a patron's own account, never routed and never
patron-chosen.

An Administrator picks one notifier instance whose manifest sets
`[notifier] account_mail = true`. Account mail is ready when that
instance is installed and the library's public origin is set, since
every link in a message is built from the public origin and never from
a request's `Host`. These messages exist:

- a test to the Administrator's own address;
- an invite, whose claim ticket the send job mints at send time and
  which verifies the address once it is used;
- a verification link, also minted at send time, for an address a
  patron set or changed;
- a password-reset link, minted at send time, only to a verified
  address ([`crate::password_reset`](password_reset.md));
- a notice, with no link, that a reset link changed the password.

Only a token's hash is stored, and the link is written nowhere but the
message: a retry mints a new token and voids the last one. The send
job (`notify_send` with an `account_mail` payload) shares the
notification send path's retries and stall handling
([`crate::notify_jobs`](notify_jobs.md)).

| Item | Kind | Summary |
| --- | --- | --- |
| [`run_password_reset_request`](#run_password_reset_request) | function | Runs one `notify_send` job that answers a self-service password-reset request: when an enabled user has the address verified, it queues the reset mail, at most one per account every five minutes. The job's summary does not say whether an account was found. |
| [`run_account_mail_send`](#run_account_mail_send) | function | Runs one `notify_send` job that sends account mail: mints the link's token, sends the message and records the outcome on the mail. |

## Functions

### run_password_reset_request

```rust
pub async fn run_password_reset_request(
    state: &AppState,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs one `notify_send` job that answers a self-service password-reset
request: when an enabled user has the address verified, it queues the
reset mail, at most one per account every five minutes. The job's
summary does not say whether an account was found.

#### Errors

An error when the library could not be read or written.

### run_account_mail_send

```rust
pub async fn run_account_mail_send(
    state: &AppState,
    payload: &JobPayload,
    ctx: Option<&JobExecCtx>,
) -> Result<String>
```

Runs one `notify_send` job that sends account mail: mints the link's
token, sends the message and records the outcome on the mail.

#### Arguments

* `state` - Daemon state (library, integrations, config).
* `payload` - The job payload; `account_mail` names the mail.
* `ctx` - Lease and cancel token; needed to park a retry.

#### Returns

A one-line summary for the job row, or the suspended marker when the
job was parked for a retry.

#### Errors

[`JobFailedForGood`](../bookclerkd_core/jobs.md#jobfailedforgood) when the mail failed for good; another error when
the library could not be read or written.
