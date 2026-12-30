# bookclerk_library::notifications

Notifications: the router's rules and the shapes the library stores
(`docs/adr/notifications.md`, `docs/server/notifications.md`).

The host decides what is worth a notification and who gets it; a
notifier plugin only sends one message to one destination. This module
is pure. The library database holds the destinations, the
administrators' routes and offers, each patron's choices, every
accepted notification, the delivery log and the inbox
(`LibraryStore::route_notification` and its neighbours), and
`bookclerkd` runs one `notify_send` job per delivery-log row.

Routing, for a notification of type `T`:

- **Operational** (`T` is for administrators): every channel destination
  with a route for `T` whose minimum severity the notification reaches.
- **Patron** (`T` is for one patron): the patron's inbox, always. Then,
  when the patron chose for `T`, the personal destinations they picked
  (when on); when they did not, every personal destination of theirs on
  an instance the administrators offer for `T` with `default_on`. Either
  way only instances the administrators offer for `T` are used.
- **Account** is the host's own mail. It is never routed: each message
  goes by itself, through the instance administrators chose for it
  (`store::account_mail`).

A paused destination is skipped.

| Item | Kind | Summary |
| --- | --- | --- |
| [`DeliveryReport`](#deliveryreport) | struct | What a notifier's service reported about a message after it took it. |
| [`DeliveryRecipient`](#deliveryrecipient) | struct | One recipient of a delivery to several. |
| [`AccountMailSettings`](#accountmailsettings) | struct | The notifier instance administrators chose for account mail. |
| [`AccountMailRequest`](#accountmailrequest) | struct | A message to queue: what it says, who it is for and who asked for it. |
| [`AccountMail`](#accountmail) | struct | One account-mail message and where its delivery stands. |
| [`AccountMailEntry`](#accountmailentry) | struct | One account mail as the Administrators' log shows it. |
| [`MintedToken`](#mintedtoken) | struct | The link token an account-mail send mints: the raw value goes into the message once and only its hash is stored. |
| [`VerifyEmailToken`](#verifyemailtoken) | struct | The token of a verification link, as a patron's browser sends it back: exactly `VERIFY_TOKEN_CHARS` lowercase hex characters. |
| [`AccountMailSettingsRequest`](#accountmailsettingsrequest) | struct | The body of `PUT /api/notifications/account-mail`, read from a JSON object only, before `AccountMailSettingsRequest::validate` checks it. |
| [`VerifyEmailRequest`](#verifyemailrequest) | struct | The body of `POST /api/auth/verify-email`, read from a JSON object only, before `VerifyEmailRequest::validate` checks it. |
| [`RedeemedReset`](#redeemedreset) | struct | A reset link that was redeemed: the password is set and every session of the account is signed out. |
| [`PasswordResetToken`](#passwordresettoken) | struct | The token of a password-reset link, as the patron's browser sends it back: exactly `VERIFY_TOKEN_CHARS` lowercase hex characters. |
| [`PasswordResetAsk`](#passwordresetask) | struct | The body of `POST /api/auth/password-reset`: the address to send a reset link to, read from a JSON object only. |
| [`PasswordResetLink`](#passwordresetlink) | struct | The body of `POST /api/auth/password-reset/check` and `POST /api/auth/password-reset/passkey`: a reset link's token, read from a JSON object only. |
| [`ResetFinish`](#resetfinish) | struct | A checked `PasswordResetFinish`. |
| [`PasswordResetFinish`](#passwordresetfinish) | struct | The body of `POST /api/auth/password-reset/finish`, read from a JSON object only. |
| [`ResetRecovery`](#resetrecovery) | struct | A checked `PasswordResetRecovery`: the reset link and the password the recovery sets when it completes. |
| [`PasswordResetRecovery`](#passwordresetrecovery) | struct | The body of `POST /api/auth/password-reset/recovery`, read from a JSON object only: a reset link and a new password, for a patron who lost every second factor and recovery code. |
| [`RecoveryCancelToken`](#recoverycanceltoken) | struct | The token of a recovery's cancel link, as the browser sends it back: exactly `VERIFY_TOKEN_CHARS` lowercase hex characters. |
| [`RecoveryCancelLink`](#recoverycancellink) | struct | The body of `POST /api/auth/recovery/cancel`: a cancel link's token, read from a JSON object only. |
| [`RecoveryPolicy`](#recoverypolicy) | struct | The library's delayed self-recovery policy (ADR decision 8): how many days a recovery without a second factor waits before it completes on its own. 0 turns delayed recovery off for those roles, so only an administrator's approval (or the operator) completes it. |
| [`RecoveryPolicyRequest`](#recoverypolicyrequest) | struct | The body of `PUT /api/auth/recovery-policy`, read from a JSON object only: both waits, in whole days. |
| [`RecoveryRequest`](#recoveryrequest) | struct | A user's pending recovery. |
| [`HostNotificationType`](#hostnotificationtype) | struct | A notification type the host itself raises. |
| [`NewNotification`](#newnotification) | struct | A notification for the router to accept: rendered once, copied to every destination. |
| [`PendingDelivery`](#pendingdelivery) | struct | One accepted notification's delivery waiting for its send job. |
| [`StalledSend`](#stalledsend) | struct | A send job that has been ready to run for a long time and that nothing claimed. It is stalled only when its notifier instance runs on no live node; otherwise it is waiting for a worker. |
| [`Routed`](#routed) | struct | What the router did with a notification. |
| [`Destination`](#destination) | struct | A destination as stored. |
| [`SealedAddress`](#sealedaddress) | struct | A personal address as stored: sealed with the library key for one destination, notifier instance and owner, so a copy on another row does not open (`docs/adr/sealed-values.md`). |
| [`NewDestination`](#newdestination) | struct | A destination to create. |
| [`Route`](#route) | struct | One operational route. |
| [`PatronOffer`](#patronoffer) | struct | One instance offered to patrons for a patron type. |
| [`PatronChoice`](#patronchoice) | struct | One patron's choice for one patron type. |
| [`StoredNotification`](#storednotification) | struct | A stored notification. |
| [`SendWork`](#sendwork) | struct | Everything one `notify_send` job needs. |
| [`DeliveryRecord`](#deliveryrecord) | struct | One delivery-log row, joined with what a reader needs to show it. |
| [`InboxEntry`](#inboxentry) | struct | One inbox entry. |
| [`DestinationKind`](#destinationkind) | enum | Whether a destination is a library channel or one patron's address. |
| [`DeliveryState`](#deliverystate) | enum | Where one delivery stands. |
| [`SentEffect`](#senteffect) | enum | What recording a sent message came to. |
| [`ReportEffect`](#reporteffect) | enum | What a delivery report did. |
| [`AccountMailKind`](#accountmailkind) | enum | What an account-mail message says. |
| [`PasswordResetFactor`](#passwordresetfactor) | enum | The second factor a reset was checked with. |
| [`ResetSecondFactor`](#resetsecondfactor) | enum | The second factor a reset is finished with. |
| [`RecoveryCancel`](#recoverycancel) | enum | Who ended a pending recovery without completing it, as the audit row records it. |
| [`StallOutcome`](#stalloutcome) | enum | What failing one `StalledSend` did. |
| [`Remaining`](#remaining) | enum | Who the next attempt of a delivery is for. |
| [`FailureEffect`](#failureeffect) | enum | What a finished send attempt did to its destination. |
| [`FailedAttempt`](#failedattempt) | enum | Whether recording a failed delivery spends one more attempt. |
| [`resends_ambiguous`](#resends_ambiguous) | function | Whether a message for `audience` is sent again after a send that ended with no answer. A patron's never is: their inbox has a copy, and a repeated message is the worse outcome. |
| [`parse_password_reset_ask`](#parse_password_reset_ask) | function | Parses the body of `POST /api/auth/password-reset` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `PasswordResetAsk` with the JSON extractor. |
| [`parse_password_reset_link`](#parse_password_reset_link) | function | Parses the body of `POST /api/auth/password-reset/check` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `PasswordResetLink` with the JSON extractor. |
| [`parse_password_reset_finish`](#parse_password_reset_finish) | function | Parses the body of `POST /api/auth/password-reset/finish` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `PasswordResetFinish` with the JSON extractor. |
| [`parse_password_reset_recovery`](#parse_password_reset_recovery) | function | Parses the body of `POST /api/auth/password-reset/recovery` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `PasswordResetRecovery` with the JSON extractor. |
| [`parse_recovery_cancel`](#parse_recovery_cancel) | function | Parses the body of `POST /api/auth/recovery/cancel` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `RecoveryCancelLink` with the JSON extractor. |
| [`parse_recovery_policy`](#parse_recovery_policy) | function | Parses the body of `PUT /api/auth/recovery-policy` from bytes (sans-IO), for the fuzz target and tests; the route reads the same `RecoveryPolicyRequest` with the JSON extractor. |
| [`parse_account_mail_settings`](#parse_account_mail_settings) | function | Parses the body of `PUT /api/notifications/account-mail` from bytes (sans-IO), for the fuzz target and tests. The route reads the same `AccountMailSettingsRequest` with the JSON extractor and calls the same validation. |
| [`parse_verify_email_request`](#parse_verify_email_request) | function | Parses the body of `POST /api/auth/verify-email` from bytes (sans-IO), for the fuzz target and tests. The route reads the same `VerifyEmailRequest` with the JSON extractor and calls the same validation. |
| [`host_notification_type`](#host_notification_type) | function | The host type named `id`, if it is one. |
| [`lowest_role`](#lowest_role) | function | The lowest role a patron type may be offered to: Administrators and Owners for alerts about how the library runs, everyone for the rest. An offer may narrow it (`PatronOffer::min_role`), never widen it. |
| [`qualified_plugin_type`](#qualified_plugin_type) | function | The routed id of a plugin's type: `<plugin id>:<type id>`. |
| [`fields_text`](#fields_text) | function | A plain-text body from labelled fields: one `name: value` line each, cut at a character boundary (ending in `…`) when it would pass `maxNotificationTextBytes`, so a raise within the field limits is never refused for its rendered body; the fields themselves are kept whole. |
| [`link_for`](#link_for) | function | The link a notifier is sent: the library's public origin and the path. `None` when either is missing, or when the result is not a link a notifier may be sent (an `http://` origin that is not loopback, say), so the message goes without a link rather than not at all. |
| [`unsubscribe_link`](#unsubscribe_link) | function | The one-click unsubscribe link for sending `notification` to `destination`, built from the public origin like `link_for`. |
| [`severity_reaches`](#severity_reaches) | function | Whether a route with minimum severity `min` takes a notification of `severity`. |
| [`PAUSE_AFTER_FAILURES`](#pause_after_failures) | constant | Permanent send failures in a row after which a destination is paused. A delivery clears the count; an administrator or the patron resumes a paused destination by hand. |
| [`MAX_ADDRESS_BYTES`](#max_address_bytes) | constant | Longest destination address, in bytes of its JSON text before it is sealed. A database whose cell limit is smaller than the sealed text lowers it further. 1 KiB keeps the insert inside the smallest statement payload any adapter advertises. |
| [`MAX_SEND_ATTEMPTS`](#max_send_attempts) | constant | Send attempts one delivery may make, retries included. A delivery whose notifier still asks to retry after this many fails. |
| [`NOTIFICATION_RETENTION_DAYS`](#notification_retention_days) | constant | Days a notification, its delivery log and its inbox rows are kept. |
| [`MAX_DESTINATION_LABEL_BYTES`](#max_destination_label_bytes) | constant | Longest destination label, in bytes. |
| [`MAX_ROUTES_PER_TYPE`](#max_routes_per_type) | constant | Most routes, offers or patron targets one notification type may have. |
| [`IN_APP_DESTINATION`](#in_app_destination) | constant | The reserved destination id of the built-in "In app" target: an operational route to it puts the notification in the inbox of every active Owner and Administrator, where the web app's bell, browser notifications and the desktop window's system notifications show it. It is not a stored destination and runs no plugin. |
| [`TEST_NOTIFICATION_TYPE`](#test_notification_type) | constant | The host's built-in `test` type: an administrator or a patron sends it to one destination to check that it works. |
| [`FOLLOW_NEW_TITLE_NOTIFICATION_TYPE`](#follow_new_title_notification_type) | constant | The host's `follow_new_title` type: a series, author or narrator a patron follows has a title the library did not know before. |
| [`LIBRARY_BOOKS_ARRIVED_NOTIFICATION_TYPE`](#library_books_arrived_notification_type) | constant | The host's `library_books_arrived` type: a scan of a store account a patron linked brought books into the library. |
| [`LIBRARY_NEW_BOOKS_NOTIFICATION_TYPE`](#library_new_books_notification_type) | constant | The operational type raised when books arrive in the library, for shared channels. Patrons' own addresses get `NEW_BOOKS_NOTIFICATION_TYPE`. |
| [`NEW_BOOKS_NOTIFICATION_TYPE`](#new_books_notification_type) | constant | The patron type raised when books the patron may see arrive in the library. |
| [`STAFF_ALERTS_NOTIFICATION_TYPE`](#staff_alerts_notification_type) | constant | The patron type that carries `JOB_FAILED_NOTIFICATION_TYPE` and `STORE_SIGN_IN_EXPIRED_NOTIFICATION_TYPE` alerts to an Administrator's or Owner's own address. |
| [`JOB_FAILED_NOTIFICATION_TYPE`](#job_failed_notification_type) | constant | The operational type raised when a job has failed with no try left. |
| [`STORE_SIGN_IN_EXPIRED_NOTIFICATION_TYPE`](#store_sign_in_expired_notification_type) | constant | The operational type raised when a scan ends because the store turned an account's saved sign-in down. |
| [`MAX_AMBIGUOUS_ANSWERS`](#max_ambiguous_answers) | constant | Sends to one recipient that may end with no answer before the host stops trying: an operational or account message goes out once more after the first, since missing it is worse than getting it twice. |
| [`ACCOUNT_MAIL_RETENTION_DAYS`](#account_mail_retention_days) | constant | How long a delivered or failed account-mail record is kept. |
| [`EMAIL_VERIFICATION_HOURS`](#email_verification_hours) | constant | How long an email verification link works. |
| [`INVITE_DAYS`](#invite_days) | constant | How long an emailed invite works, as for every claim ticket. |
| [`PASSWORD_RESET_MINUTES`](#password_reset_minutes) | constant | How long a password-reset link works. |
| [`VERIFY_TOKEN_CHARS`](#verify_token_chars) | constant | Length of a verification link's token: 32 random bytes as lowercase hex. |
| [`MAX_INSTANCE_ID_BYTES`](#max_instance_id_bytes) | constant | Longest plugin instance id the account-mail settings body takes. |
| [`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days) | constant | Longest delayed-recovery wait an Owner may set, in days. |
| [`AUDIENCES`](#audiences) | constant | Every audience, in the order of the `audience` column's CHECK list. |
| [`SEVERITIES`](#severities) | constant | Every severity, lowest first, in the order of the CHECK lists. |
| [`ALERT_ACTIONS`](#alert_actions) | constant | Every alert action, in the order of the `alert_action` CHECK list. |
| [`HOST_NOTIFICATION_TYPES`](#host_notification_types) | constant | The host's own notification types. Producers of operational and patron events add theirs here as they land. |
| [`UNSUBSCRIBE_PATH`](#unsubscribe_path) | constant | The path of the one-click unsubscribe routes, before the token. |

## Structs

### DeliveryReport

```rust
pub struct DeliveryReport {
    pub kind: NotifyReportKind,
    pub code: Option<String>,
    pub at: String,
}
```

What a notifier's service reported about a message after it took it.

**Fields**

- `kind`: What happened.
- `code`: Short machine code (`550 5.1.1`).
- `at`: RFC 3339 time it happened.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DeliveryRecipient

```rust
pub struct DeliveryRecipient {
    pub recipient: String,
    pub label: String,
    pub state: NotifySendState,
    pub code: Option<String>,
    pub report: Option<DeliveryReport>,
}
```

One recipient of a delivery to several.

**Fields**

- `recipient`: The notifier's own key; never an address.
- `label`: Masked name shown to administrators.
- `state`: How far the copy got.
- `code`: Machine code of the service's answer.
- `report`: What the service reported later.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AccountMailSettings

```rust
pub struct AccountMailSettings {
    pub plugin_instance_id: String,
    pub tested_at: Option<DateTime<Utc>>,
}
```

The notifier instance administrators chose for account mail.

**Fields**

- `plugin_instance_id`: The instance that sends account mail.
- `tested_at`: When a test message through it was last delivered; `None` until one
  is, and again after the instance changes.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AccountMailRequest

```rust
pub struct AccountMailRequest<'a> {
    pub kind: AccountMailKind,
    pub user_id: i64,
    pub address: &'a str,
    pub requested_by: Option<i64>,
}
```

A message to queue: what it says, who it is for and who asked for it.

**Fields**

- `kind`: What it says.
- `user_id`: The user it is for.
- `address`: The address it goes to.
- `requested_by`: The Administrator who asked for it, recorded so an invite can name
  them, or for a [`AccountMailKind::RecoveryAlert`](#accountmailkind) the account
  recovering; `None` when the library sends it on its own.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### AccountMail

```rust
pub struct AccountMail {
    pub id: String,
    pub kind: AccountMailKind,
    pub user_id: i64,
    pub address: String,
    pub plugin_instance_id: String,
    pub state: DeliveryState,
    pub attempts: i64,
    pub requested_by: Option<i64>,
    pub reason: Option<String>,
    pub report: Option<DeliveryReport>,
    pub created_at: String,
    pub updated_at: String,
}
```

One account-mail message and where its delivery stands.

**Fields**

- `id`: Message id.
- `kind`: What it says.
- `user_id`: The user it is for.
- `address`: The address it goes to.
- `plugin_instance_id`: The notifier instance that sends it.
- `state`: Where it stands.
- `attempts`: Send attempts made.
- `requested_by`: The Administrator who asked for an invite, named in its subject, or
  the account a recovery alert is about; `None` when the library sent
  it on its own or that user is gone.
- `reason`: Why the last attempt failed or why it was dropped.
- `report`: What the service reported later.
- `created_at`: RFC 3339 time it was queued.
- `updated_at`: RFC 3339 time it last changed.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AccountMailEntry

```rust
pub struct AccountMailEntry {
    pub mail: AccountMail,
    pub user_name: Option<String>,
}
```

One account mail as the Administrators' log shows it.

**Fields**

- `mail`: The message.
- `user_name`: The user's name, sign-in name or address, the first one set.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### MintedToken

```rust
pub struct MintedToken(/* private */);
```

The link token an account-mail send mints: the raw value goes into the
message once and only its hash is stored.

#### MintedToken::expose

```rust
pub fn expose(&self) -> &str
```

The raw token, for the link in the message. Never logged.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### VerifyEmailToken

```rust
pub struct VerifyEmailToken(/* private */);
```

The token of a verification link, as a patron's browser sends it back:
exactly [`VERIFY_TOKEN_CHARS`](#verify_token_chars) lowercase hex characters.

#### VerifyEmailToken::expose

```rust
pub fn expose(&self) -> &str
```

The raw token, to hash and look up. Never logged.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### AccountMailSettingsRequest

```rust
pub struct AccountMailSettingsRequest(/* private */);
```

The body of `PUT /api/notifications/account-mail`, read from a JSON
object only, before [`AccountMailSettingsRequest::validate`](#accountmailsettingsrequestvalidate) checks it.

The route reads it with the web framework's JSON extractor and
[`parse_account_mail_settings`](#parse_account_mail_settings) reads it from bytes; both go through
this type's reader and the same validation.

#### AccountMailSettingsRequest::validate

```rust
pub fn validate(self) -> Result<Option<String>>
```

Checks the instance id.

##### Returns

The instance id: 1 to [`MAX_INSTANCE_ID_BYTES`](#max_instance_id_bytes) printable ASCII
bytes with no space, or `None` for `null`.

##### Errors

`crate::LibraryError::Invalid` when the id breaks those rules.

Implements: `Debug`, `Deserialize<'de>`

### VerifyEmailRequest

```rust
pub struct VerifyEmailRequest(/* private */);
```

The body of `POST /api/auth/verify-email`, read from a JSON object
only, before [`VerifyEmailRequest::validate`](#verifyemailrequestvalidate) checks it.

The route reads it with the web framework's JSON extractor and
[`parse_verify_email_request`](#parse_verify_email_request) reads it from bytes; both go through
this type's reader and the same validation.

#### VerifyEmailRequest::validate

```rust
pub fn validate(self) -> Result<VerifyEmailToken>
```

Checks the token.

##### Returns

The token: exactly [`VERIFY_TOKEN_CHARS`](#verify_token_chars) lowercase hex characters.

##### Errors

`crate::LibraryError::Invalid` when the token breaks that rule.

Implements: `Debug`, `Deserialize<'de>`

### RedeemedReset

```rust
pub struct RedeemedReset {
    pub revoked_sessions: Option<u64>,
}
```

A reset link that was redeemed: the password is set and every session
of the account is signed out.

**Fields**

- `revoked_sessions`: How many portal sessions were signed out, or `None` when the
  database's reply was lost and the retry found this reset already
  applied: the count left with the lost reply.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### PasswordResetToken

```rust
pub struct PasswordResetToken(/* private */);
```

The token of a password-reset link, as the patron's browser sends it
back: exactly [`VERIFY_TOKEN_CHARS`](#verify_token_chars) lowercase hex characters.

#### PasswordResetToken::expose

```rust
pub fn expose(&self) -> &str
```

The raw token, to hash and look up. Never logged.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PasswordResetAsk

```rust
pub struct PasswordResetAsk(/* private */);
```

The body of `POST /api/auth/password-reset`: the address to send a
reset link to, read from a JSON object only.

#### PasswordResetAsk::validate

```rust
pub fn validate(self) -> Result<String>
```

Checks the address.

##### Returns

The address trimmed and lowercased, as addresses are stored.

##### Errors

`crate::LibraryError::Invalid` when it is empty or not a valid
address.

Implements: `Debug`, `Deserialize<'de>`

### PasswordResetLink

```rust
pub struct PasswordResetLink(/* private */);
```

The body of `POST /api/auth/password-reset/check` and
`POST /api/auth/password-reset/passkey`: a reset link's token, read
from a JSON object only.

#### PasswordResetLink::validate

```rust
pub fn validate(self) -> Result<PasswordResetToken>
```

Checks the token.

##### Errors

`crate::LibraryError::Invalid` when it is not a link token.

Implements: `Debug`, `Deserialize<'de>`

### ResetFinish

```rust
pub struct ResetFinish {
    pub token: PasswordResetToken,
    pub password: Zeroizing<String>,
    pub second_factor: ResetSecondFactor,
}
```

A checked [`PasswordResetFinish`](#passwordresetfinish).

**Fields**

- `token`: The link's token.
- `password`: The new password as typed, which passed
  [`check_new_password`](../bookclerk_secrets/password.md#check_new_password).
- `second_factor`: The second factor sent with it.

Implements: `Debug`

### PasswordResetFinish

```rust
pub struct PasswordResetFinish(/* private */);
```

The body of `POST /api/auth/password-reset/finish`, read from a JSON
object only.

#### PasswordResetFinish::validate

```rust
pub fn validate(self) -> Result<ResetFinish>
```

Checks the body.

##### Returns

The token, the password and the second factor.

##### Errors

`crate::LibraryError::Invalid` naming the first rule the body
breaks: the token is not a link token; the password breaks
[`check_new_password`](../bookclerk_secrets/password.md#check_new_password); more than one
second factor is sent; `totp_code` is not six digits; the passkey's
challenge id is not 1 to 64 printable characters; or `recovery_code`
is not a recovery code
(`crate::recovery_code::RecoveryCode::parse`).

Implements: `Debug`, `Deserialize<'de>`

### ResetRecovery

```rust
pub struct ResetRecovery {
    pub token: PasswordResetToken,
    pub password: Zeroizing<String>,
}
```

A checked [`PasswordResetRecovery`]: the reset link and the password
the recovery sets when it completes.

**Fields**

- `token`: The link's token.
- `password`: The new password as typed, which passed
  [`check_new_password`](../bookclerk_secrets/password.md#check_new_password).

Implements: `Debug`

### PasswordResetRecovery

```rust
pub struct PasswordResetRecovery(/* private */);
```

The body of `POST /api/auth/password-reset/recovery`, read from a JSON
object only: a reset link and a new password, for a patron who lost
every second factor and recovery code.

#### PasswordResetRecovery::validate

```rust
pub fn validate(self) -> Result<ResetRecovery>
```

Checks the body.

##### Returns

The token and the password.

##### Errors

`crate::LibraryError::Invalid` when the token is not a link token
or the password breaks
[`check_new_password`](../bookclerk_secrets/password.md#check_new_password).

Implements: `Debug`, `Deserialize<'de>`

### RecoveryCancelToken

```rust
pub struct RecoveryCancelToken(/* private */);
```

The token of a recovery's cancel link, as the browser sends it back:
exactly [`VERIFY_TOKEN_CHARS`](#verify_token_chars) lowercase hex characters.

#### RecoveryCancelToken::expose

```rust
pub fn expose(&self) -> &str
```

The raw token, to hash and look up. Never logged.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### RecoveryCancelLink

```rust
pub struct RecoveryCancelLink(/* private */);
```

The body of `POST /api/auth/recovery/cancel`: a cancel link's token,
read from a JSON object only.

#### RecoveryCancelLink::validate

```rust
pub fn validate(self) -> Result<RecoveryCancelToken>
```

Checks the token.

##### Errors

`crate::LibraryError::Invalid` when it is not a link token.

Implements: `Debug`, `Deserialize<'de>`

### RecoveryPolicy

```rust
pub struct RecoveryPolicy {
    pub member_delay_days: u32,
    pub administrator_delay_days: u32,
}
```

The library's delayed self-recovery policy (ADR decision 8): how many
days a recovery without a second factor waits before it completes on
its own. 0 turns delayed recovery off for those roles, so only an
administrator's approval (or the operator) completes it.

**Fields**

- `member_delay_days`: Days for Members; 0 to [`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days).
- `administrator_delay_days`: Days for Administrators and Owners; 0 to
  [`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days).

#### RecoveryPolicy::delay_for

```rust
pub fn delay_for(self, role: UserRole) -> Option<Duration>
```

The wait for a user of `role`; `None` when delayed recovery is off
for that role.

#### RecoveryPolicy::validate

```rust
pub fn validate(self) -> Result<Self>
```

Checks both waits.

##### Errors

`crate::LibraryError::Invalid` when either is above
[`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days).

Implements: `Clone`, `Copy`, `Debug`, `Default`, `Eq`, `PartialEq`

### RecoveryPolicyRequest

```rust
pub struct RecoveryPolicyRequest(/* private */);
```

The body of `PUT /api/auth/recovery-policy`, read from a JSON object
only: both waits, in whole days.

#### RecoveryPolicyRequest::validate

```rust
pub fn validate(self) -> Result<RecoveryPolicy>
```

Checks both waits.

##### Errors

`crate::LibraryError::Invalid` when either is above
[`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days).

Implements: `Debug`, `Deserialize<'de>`

### RecoveryRequest

```rust
pub struct RecoveryRequest {
    pub user_id: i64,
    pub email: String,
    pub started_as: UserRole,
    pub started_at: DateTime<Utc>,
    pub completes_at: Option<DateTime<Utc>>,
}
```

A user's pending recovery.

**Fields**

- `user_id`: The user recovering.
- `email`: The verified address the reset link went to, where its notices go.
- `started_as`: The account's role when it started, which `completes_at` was
  computed for.
- `started_at`: When it started.
- `completes_at`: When delayed recovery completes it, while the account still has
  the role it started as; `None` while only an administrator's
  approval can. [`Self::completes_at_for`](#recoveryrequestcompletes_at_for) gives the time that holds
  for the account's current role.

#### RecoveryRequest::completes_at_for

```rust
pub fn completes_at_for(&self, role: UserRole) -> Option<DateTime<Utc>>
```

When delayed recovery completes it for an account that now has
`role`: [`Self::completes_at`](#recoveryrequest) while that is the role it started
as, otherwise `None`, because a recovery whose account changed
role waits for an administrator's approval.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### HostNotificationType

```rust
pub struct HostNotificationType {
    pub id: &'static str,
    pub audience: NotificationAudience,
    pub severity: NotificationSeverity,
    pub title: &'static str,
}
```

A notification type the host itself raises.

**Fields**

- `id`: Type id; host types carry no plugin prefix.
- `audience`: Who it is for.
- `severity`: Default severity.
- `title`: Title shown in the routing matrix and on each notification.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### NewNotification

```rust
pub struct NewNotification {
    pub notification_type: String,
    pub audience: NotificationAudience,
    pub severity: NotificationSeverity,
    pub title: String,
    pub text: String,
    pub link_path: Option<String>,
    pub fields: Vec<NotificationField>,
    pub group_key: Option<String>,
    pub alert_action: NotificationAlertAction,
    pub alert_key: Option<String>,
    pub source: String,
    pub patron: Option<i64>,
}
```

A notification for the router to accept: rendered once, copied to every
destination.

**Fields**

- `notification_type`: Qualified type (`test`, `<plugin>:<type>`).
- `audience`: Who it is for; decides how it is routed.
- `severity`: How urgent it is.
- `title`: Short title.
- `text`: Plain-text body.
- `link_path`: Path inside the library to link to; the send job prefixes the
  public origin.
- `fields`: Labelled values.
- `group_key`: Grouping key.
- `alert_action`: Alert lifecycle step.
- `alert_key`: Alert key; required unless `alert_action` is `none`.
- `source`: Empty for a host type, else the raising plugin's id.
- `patron`: Patron a patron-audience notification is for; required for that
  audience and refused for the others.

#### NewNotification::check

```rust
pub fn check(&self, notification_id: &str) -> Result<(), NotificationError>
```

Checks the notification the way every send will be checked, so a bad
one is refused before anything is stored.

##### Arguments

* `notification_id` - The id it will be stored under.

##### Errors

The first [`NotificationError`](../bookclerk_plugin_abi/notifications.md#notificationerror) the rendered message or its link path
breaks; [`NotificationError::BadId`](../bookclerk_plugin_abi/notifications.md#notificationerror) for a patron that does not match
the audience.

#### NewNotification::message

```rust
pub fn message(
    &self,
    notification_id: &str,
    link: Option<String>,
    library_origin: Option<String>,
) -> NotificationMessage
```

The message a notifier is sent, with `link` and `library_origin`
already built from the public origin ([`link_for`](#link_for)).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PendingDelivery

```rust
pub struct PendingDelivery {
    pub id: String,
    pub plugin_instance_id: String,
}
```

One accepted notification's delivery waiting for its send job.

**Fields**

- `id`: Delivery-log row id.
- `plugin_instance_id`: Notifier instance that sends it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StalledSend

```rust
pub struct StalledSend {
    pub job_id: String,
    pub run_after: String,
    pub lease_generation: i64,
    pub delivery_id: Option<String>,
    pub account_mail_id: Option<String>,
    pub notifier: Option<String>,
}
```

A send job that has been ready to run for a long time and that nothing
claimed. It is stalled only when its notifier instance runs on no live
node; otherwise it is waiting for a worker.

**Fields**

- `job_id`: The pending send job nothing claimed.
- `run_after`: When the job became ready to run, as stored: the write that fails
  it matches this, so a job retried in the meantime is left alone.
- `lease_generation`: The job's lease generation when it was read, matched the same way.
- `delivery_id`: Its pending delivery, named by the job's dedup key; `None` when the
  delivery is gone, already finished or linked to another job, and
  the job only needs cancelling.
- `account_mail_id`: Its pending account mail, when the job sends one instead of a
  delivery; `None` when the mail is gone, finished or linked to
  another job.
- `notifier`: The notifier instance the delivery or account mail goes through,
  or that a password-reset request names; `None` when the job has
  none of those.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Routed

```rust
pub struct Routed {
    pub notification_id: String,
    pub deliveries: Vec<PendingDelivery>,
    pub inboxed: bool,
}
```

What the router did with a notification.

**Fields**

- `notification_id`: The id it was stored under.
- `deliveries`: The deliveries it made, each with a send job enqueued (or left for
  the sweep when the enqueue failed).
- `inboxed`: Whether it reached an inbox: its patron's, or the staff's through an
  "In app" route.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Destination

```rust
pub struct Destination {
    pub id: String,
    pub plugin_instance_id: String,
    pub kind: DestinationKind,
    pub user_id: Option<i64>,
    pub label: String,
    pub address: Option<SealedAddress>,
    pub failure_count: i64,
    pub paused_at: Option<String>,
    pub paused_reason: Option<String>,
    pub created_at: String,
}
```

A destination as stored.

**Fields**

- `id`: Destination id.
- `plugin_instance_id`: Notifier instance that sends to it.
- `kind`: Channel or personal.
- `user_id`: Owner of a personal destination.
- `label`: Name shown to people.
- `address`: The sealed address of a personal destination; `None` for a channel.
- `failure_count`: Permanent failures since the last delivery.
- `paused_at`: When it was paused; `None` while active.
- `paused_reason`: Why it was paused.
- `created_at`: RFC 3339 creation time.

#### Destination::open_address

```rust
pub fn open_address(&self) -> Result<Zeroizing<String>>
```

Opens the address document for the notifier. Only a send needs it:
everything else about a destination reads without the library key.

##### Returns

The canonical address document; empty for a channel. It may hold a
secret, so never log it or answer it to a client.

##### Errors

An error when the library key is unavailable, or the stored address
does not open for this destination, notifier instance and owner.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SealedAddress

```rust
pub struct SealedAddress {
    /* private fields */
}
```

A personal address as stored: sealed with the library key for one
destination, notifier instance and owner, so a copy on another row does
not open (`docs/adr/sealed-values.md`).

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### NewDestination

```rust
pub struct NewDestination {
    pub plugin_instance_id: String,
    pub kind: DestinationKind,
    pub user_id: Option<i64>,
    pub label: String,
    pub address_json: String,
}
```

A destination to create.

**Fields**

- `plugin_instance_id`: Notifier instance that will send to it.
- `kind`: Channel or personal.
- `user_id`: Owner; required for a personal destination, refused for a channel.
- `label`: Name shown to people; one line, at most
  [`MAX_DESTINATION_LABEL_BYTES`](#max_destination_label_bytes).
- `address_json`: Canonical address document the notifier validated, in plain text
  (empty for a channel). The store seals it.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### Route

```rust
pub struct Route {
    pub destination_id: String,
    pub min_severity: NotificationSeverity,
}
```

One operational route.

**Fields**

- `destination_id`: Channel destination, or [`IN_APP_DESTINATION`](#in_app_destination) for the staff inbox.
- `min_severity`: Lowest severity sent.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PatronOffer

```rust
pub struct PatronOffer {
    pub plugin_instance_id: String,
    pub default_on: bool,
    pub min_role: UserRole,
}
```

One instance offered to patrons for a patron type.

**Fields**

- `plugin_instance_id`: Notifier instance.
- `default_on`: Whether a patron who has not chosen gets the type there.
- `min_role`: The lowest role the offer is open to. A patron below it is offered
  nothing and gets nothing there, whatever they chose while they held
  a higher role.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### PatronChoice

```rust
pub struct PatronChoice {
    pub notification_type: String,
    pub enabled: bool,
    pub destination_ids: Vec<String>,
}
```

One patron's choice for one patron type.

**Fields**

- `notification_type`: Qualified patron type.
- `enabled`: Whether the patron wants it outside the inbox.
- `destination_ids`: The patron's personal destinations it goes to.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### StoredNotification

```rust
pub struct StoredNotification {
    pub id: String,
    pub notification: NewNotification,
    pub created_at: String,
}
```

A stored notification.

**Fields**

- `id`: Notification id.
- `notification`: The notification as accepted.
- `created_at`: RFC 3339 creation time.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### SendWork

```rust
pub struct SendWork {
    pub delivery_id: String,
    pub state: DeliveryState,
    pub attempts: i64,
    pub plugin_instance_id: String,
    pub notification: StoredNotification,
    pub destination: Option<Destination>,
    pub remaining: Remaining,
}
```

Everything one `notify_send` job needs.

**Fields**

- `delivery_id`: Delivery-log row id.
- `state`: Where the delivery stands.
- `attempts`: Attempts made so far.
- `plugin_instance_id`: Notifier instance that sends it.
- `notification`: The notification.
- `destination`: The destination; `None` when it was removed.
- `remaining`: Who the next attempt is for.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### DeliveryRecord

```rust
pub struct DeliveryRecord {
    pub id: String,
    pub notification_id: String,
    pub notification_type: String,
    pub title: String,
    pub destination_id: String,
    pub plugin_instance_id: String,
    pub state: DeliveryState,
    pub attempts: i64,
    pub provider_id: Option<String>,
    pub place: Option<String>,
    pub message_id: Option<String>,
    pub report: Option<DeliveryReport>,
    pub recipients: Vec<DeliveryRecipient>,
    pub reason: Option<String>,
    pub created_at: String,
    pub updated_at: String,
}
```

One delivery-log row, joined with what a reader needs to show it.

**Fields**

- `id`: Delivery-log row id.
- `notification_id`: Notification id.
- `notification_type`: Qualified type.
- `title`: Notification title.
- `destination_id`: Destination id.
- `plugin_instance_id`: Notifier instance.
- `state`: Where it stands.
- `attempts`: Attempts made.
- `provider_id`: The service's id for the message.
- `place`: Where the message landed in the service (`discord:channel:1234`),
  when its notifier says.
- `message_id`: The id the notifier gave the message itself.
- `report`: What the service reported later about the whole message.
- `recipients`: Each recipient, by key, when the notifier told them apart.
- `reason`: Last failure or retry reason.
- `created_at`: RFC 3339 creation time.
- `updated_at`: RFC 3339 time of the last change.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### InboxEntry

```rust
pub struct InboxEntry {
    pub notification: StoredNotification,
    pub read_at: Option<String>,
}
```

One inbox entry.

**Fields**

- `notification`: The notification.
- `read_at`: When the patron read it; `None` while unread.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### DestinationKind

```rust
pub enum DestinationKind {
    Channel,
    Personal,
}
```

Whether a destination is a library channel or one patron's address.

**Variants**

- `Channel`: A library channel; the notifier instance's own settings say where.
- `Personal`: One patron's personal address.

#### DestinationKind::ALL

```rust
pub const ALL: [Self; 2] = _
```

Every kind, in the order of the `kind` column's CHECK list.

#### DestinationKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The stored spelling.

#### DestinationKind::parse

```rust
pub fn parse(s: &str) -> Option<Self>
```

Parses the stored spelling; `None` when unknown.

#### DestinationKind::wire

```rust
pub fn wire(self) -> NotifyDestinationKind
```

The kind the notifier sees.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`, `ToSchema`

### DeliveryState

```rust
pub enum DeliveryState {
    Pending,
    Accepted,
    Delivered,
    Ambiguous,
    Failed,
    Dropped,
}
```

Where one delivery stands.

**Variants**

- `Pending`: Waiting for its send job, or between retries.
- `Accepted`: The service took responsibility for it (for at least one recipient);
  whether it arrived is not known unless the service reports it.
- `Delivered`: The recipient's service itself has it.
- `Ambiguous`: Handed over with no answer: it may or may not have been accepted.
- `Failed`: The notifier refused it for good, or it ran out of attempts.
- `Dropped`: Not sent: its destination was paused or removed, or its notifier
  instance is gone.

#### DeliveryState::ALL

```rust
pub const ALL: [Self; 6] = _
```

Every state, in the order of the `state` column's CHECK list.

#### DeliveryState::as_str

```rust
pub fn as_str(self) -> &'static str
```

The stored spelling.

#### DeliveryState::parse

```rust
pub fn parse(s: &str) -> Option<Self>
```

Parses the stored spelling; `None` when unknown.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`, `ToSchema`

### SentEffect

```rust
pub enum SentEffect {
    Ended(DeliveryState),
    Retry { attempts: i64 },
    Failed(FailureEffect),
}
```

What recording a sent message came to.

**Variants**

- `Ended`: The delivery is over, as accepted, delivered or ambiguous.
- `Retry`: Some recipients (or the whole message, after no answer) are tried
  again.
  - `attempts`: Send attempts made, this one included.
- `Failed`: Every recipient was refused for good; the failure is counted.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### ReportEffect

```rust
pub enum ReportEffect {
    Recorded,
    Ignored,
    Unmatched,
}
```

What a delivery report did.

**Variants**

- `Recorded`: It changed the delivery log.
- `Ignored`: It was seen before, says less than the log already knows, or doesn't
  tell which recipients it is about.
- `Unmatched`: It names no message the instance sent (or several).

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### AccountMailKind

```rust
pub enum AccountMailKind {
    Test,
    Invite,
    VerifyEmail,
    PasswordReset,
    PasswordChanged,
    RecoveryStarted,
    RecoveryCompleted,
    RecoveryAlert,
}
```

What an account-mail message says.

**Variants**

- `Test`: A test message from the account-mail settings; delivering it marks
  the instance tested.
- `Invite`: An invite: a link that sets up the account (a claim ticket).
- `VerifyEmail`: A link that proves the user's email address.
- `PasswordReset`: A link that sets a new password, sent only to a verified address.
- `PasswordChanged`: A notice, with no link, that the password was changed through a
  reset link.
- `RecoveryStarted`: A notice that a recovery of the account started, with a link that
  cancels it without signing in; sent when it starts and daily until
  it ends, only to the verified address the reset link went to.
- `RecoveryCompleted`: A notice, with no link, that a recovery completed: the password was
  set and the account's second factors removed.
- `RecoveryAlert`: A notice, with no link, to another Owner that an Administrator or
  Owner started a recovery; `requested_by` names the account
  recovering.

#### AccountMailKind::ALL

```rust
pub const ALL: [Self; 8] = _
```

Every kind, in the order of the `kind` column's CHECK list.

#### AccountMailKind::as_str

```rust
pub fn as_str(self) -> &'static str
```

The stored spelling.

#### AccountMailKind::carries_link

```rust
pub fn carries_link(self) -> bool
```

Whether the message carries a link made for it. Every attempt at one
makes a new link and voids the last, so only the newest copy is of
use.

#### AccountMailKind::parse

```rust
pub fn parse(s: &str) -> Option<Self>
```

Parses the stored spelling; `None` when unknown.

Implements: `Clone`, `ComposeSchema`, `Copy`, `Debug`, `Deserialize<'de>`, `Eq`, `Hash`, `PartialEq`, `Serialize`, `ToSchema`

### PasswordResetFactor

```rust
pub enum PasswordResetFactor {
    None,
    Totp,
    Passkey,
    RecoveryCode { selector: String },
}
```

The second factor a reset was checked with.

Redeeming a link repeats the check inside the same atomic write, so a
factor enrolled or removed after the check makes the redemption fail
rather than set a password without it.

**Variants**

- `None`: No authenticator and no passkey.
- `Totp`: An authenticator app (it takes precedence over passkeys).
- `Passkey`: At least one passkey and no authenticator.
- `RecoveryCode`: One of the account's recovery codes, in place of its authenticator
  or passkey. The redemption uses the code up and removes the
  account's authenticator, passkeys and other codes, since the patron
  no longer has them.
  - `selector`: The selector of the code that was checked; it must still be
    unused when the reset is redeemed.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### ResetSecondFactor

```rust
pub enum ResetSecondFactor {
    None,
    Totp(String),
    Passkey { challenge_id: String, credential: PasskeyAssertion },
    RecoveryCode(RecoveryCode),
}
```

The second factor a reset is finished with.

**Variants**

- `None`: None was sent; enough only for an account without one.
- `Totp`: A six-digit authenticator code.
- `Passkey`: A passkey assertion answering the challenge the reset began.
  - `challenge_id`: The challenge from `POST /api/auth/password-reset/passkey`.
  - `credential`: The browser's credential, read into WebAuthn's own type.
- `RecoveryCode`: One of the account's recovery codes, in place of its authenticator
  or passkey.

Implements: `Clone`, `Debug`, `PartialEq`

### RecoveryCancel

```rust
pub enum RecoveryCancel {
    Link,
    SignIn,
    Reset,
    Denied,
}
```

Who ended a pending recovery without completing it, as the audit row
records it.

**Variants**

- `Link`: The patron opened a cancel link from a recovery notice
  (`recovery_cancelled_link`).
- `SignIn`: The patron signed in (`recovery_cancelled_sign_in`).
- `Reset`: The patron reset their password with a second factor or recovery
  code (`recovery_cancelled_reset`).
- `Denied`: An administrator or the operator refused it (`recovery_denied`).

#### RecoveryCancel::audit_action

```rust
pub fn audit_action(self) -> &'static str
```

The audit action.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### StallOutcome

```rust
pub enum StallOutcome {
    NotStalled,
    Cancelled,
    Dropped,
    Failed(FailureEffect),
}
```

What failing one [`StalledSend`](#stalledsend) did.

**Variants**

- `NotStalled`: The job was claimed, retried or ended meanwhile; nothing changed.
- `Cancelled`: The job was cancelled; it had no pending delivery to fail, or the
  delivery had already reached somebody and ended as that.
- `Dropped`: The job was cancelled and its delivery dropped, because the
  destination was already paused; nothing was counted.
- `Failed`: The job was cancelled and its delivery failed, in one write.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### Remaining

```rust
pub enum Remaining {
    Everyone,
    Only(Vec<String>),
    Nobody,
}
```

Who the next attempt of a delivery is for.

**Variants**

- `Everyone`: Everyone: no recipient is known yet, or the destination has only one.
- `Only`: The recipients with these keys; never empty.
- `Nobody`: Nobody: every recipient is settled, the last ones by a report that
  came while the next attempt waited.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FailureEffect

```rust
pub enum FailureEffect {
    Counted,
    Paused,
    Kept(DeliveryState),
}
```

What a finished send attempt did to its destination.

**Variants**

- `Counted`: The destination stays active.
- `Paused`: This failure paused the destination.
- `Kept`: Nothing was counted: an earlier attempt had reached somebody
  ([`DeliveryState::Accepted`](#deliverystate)) or may have
  ([`DeliveryState::Ambiguous`](#deliverystate)), and the delivery ended as that.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

### FailedAttempt

```rust
pub enum FailedAttempt {
    New,
    AlreadyCounted,
}
```

Whether recording a failed delivery spends one more attempt.

**Variants**

- `New`: A send the notifier refused for good: this answer is a new attempt.
- `AlreadyCounted`: A delivery that ran out of attempts: its last answer (a retry) was
  already counted when it was recorded.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### resends_ambiguous

```rust
pub fn resends_ambiguous(audience: NotificationAudience, answers: i64) -> bool
```

Whether a message for `audience` is sent again after a send that ended
with no answer. A patron's never is: their inbox has a copy, and a
repeated message is the worse outcome.

#### Arguments

* `audience` - Who the message is for.
* `answers` - Sends that ended with no answer so far.

### parse_password_reset_ask

```rust
pub fn parse_password_reset_ask(body: &[u8]) -> Result<String>
```

Parses the body of `POST /api/auth/password-reset` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`PasswordResetAsk`](#passwordresetask) with the JSON extractor.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_password_reset_link

```rust
pub fn parse_password_reset_link(body: &[u8]) -> Result<PasswordResetToken>
```

Parses the body of `POST /api/auth/password-reset/check` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`PasswordResetLink`](#passwordresetlink) with the JSON extractor.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_password_reset_finish

```rust
pub fn parse_password_reset_finish(body: &[u8]) -> Result<ResetFinish>
```

Parses the body of `POST /api/auth/password-reset/finish` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`PasswordResetFinish`](#passwordresetfinish) with the JSON extractor.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_password_reset_recovery

```rust
pub fn parse_password_reset_recovery(body: &[u8]) -> Result<ResetRecovery>
```

Parses the body of `POST /api/auth/password-reset/recovery` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`PasswordResetRecovery`](#passwordresetrecovery) with the JSON extractor.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_recovery_cancel

```rust
pub fn parse_recovery_cancel(body: &[u8]) -> Result<RecoveryCancelToken>
```

Parses the body of `POST /api/auth/recovery/cancel` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`RecoveryCancelLink`](#recoverycancellink) with the JSON extractor.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_recovery_policy

```rust
pub fn parse_recovery_policy(body: &[u8]) -> Result<RecoveryPolicy>
```

Parses the body of `PUT /api/auth/recovery-policy` from bytes
(sans-IO), for the fuzz target and tests; the route reads the same
[`RecoveryPolicyRequest`](#recoverypolicyrequest) with the JSON extractor.

The body is one JSON object of exactly `member_delay_days` and
`administrator_delay_days`, each a whole number from 0 to
[`MAX_RECOVERY_DELAY_DAYS`](#max_recovery_delay_days); neither key may repeat.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_account_mail_settings

```rust
pub fn parse_account_mail_settings(body: &[u8]) -> Result<Option<String>>
```

Parses the body of `PUT /api/notifications/account-mail`
from bytes (sans-IO), for the fuzz target and tests. The route reads
the same [`AccountMailSettingsRequest`](#accountmailsettingsrequest) with the JSON extractor and
calls the same validation.

The body is one JSON object whose only key is `plugin_instance_id`: a
string of 1 to [`MAX_INSTANCE_ID_BYTES`](#max_instance_id_bytes) printable ASCII bytes with no
space, or `null` to turn account mail off. The key is required and may
not repeat.

#### Returns

The instance id, or `None` for `null`.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### parse_verify_email_request

```rust
pub fn parse_verify_email_request(body: &[u8]) -> Result<VerifyEmailToken>
```

Parses the body of `POST /api/auth/verify-email` from bytes (sans-IO),
for the fuzz target and tests. The route reads the same
[`VerifyEmailRequest`](#verifyemailrequest) with the JSON extractor and calls the same
validation.

The body is one JSON object whose only key is `token`: exactly
[`VERIFY_TOKEN_CHARS`](#verify_token_chars) lowercase hex characters. The key is required
and may not repeat.

#### Errors

`crate::LibraryError::Invalid` naming the first rule the body breaks.

### host_notification_type

```rust
pub fn host_notification_type(id: &str) -> Option<&'static HostNotificationType>
```

The host type named `id`, if it is one.

### lowest_role

```rust
pub fn lowest_role(notification_type: &str) -> UserRole
```

The lowest role a patron type may be offered to: Administrators and
Owners for alerts about how the library runs, everyone for the rest. An
offer may narrow it ([`PatronOffer::min_role`](#patronoffer)), never widen it.

#### Arguments

* `notification_type` - A patron type, the host's or a plugin's.

### qualified_plugin_type

```rust
pub fn qualified_plugin_type(plugin_id: &str, type_id: &str) -> String
```

The routed id of a plugin's type: `<plugin id>:<type id>`.

### fields_text

```rust
pub fn fields_text(fields: &[NotificationField]) -> String
```

A plain-text body from labelled fields: one `name: value` line each,
cut at a character boundary (ending in `…`) when it would pass
`maxNotificationTextBytes`, so a raise within the field limits is never
refused for its rendered body; the fields themselves are kept whole.

### link_for

```rust
pub fn link_for(public_origin: Option<&str>, path: Option<&str>) -> Option<String>
```

The link a notifier is sent: the library's public origin and the path.
`None` when either is missing, or when the result is not a link a
notifier may be sent (an `http://` origin that is not loopback, say), so
the message goes without a link rather than not at all.

### unsubscribe_link

```rust
pub fn unsubscribe_link(
    public_origin: Option<&str>,
    notification: &NewNotification,
    destination: &Destination,
    key: &UnsubscribeKey,
    issued_at: u64,
) -> Option<String>
```

The one-click unsubscribe link for sending `notification` to
`destination`, built from the public origin like [`link_for`](#link_for).

#### Arguments

* `public_origin` - The library's public origin, if set.
* `notification` - The notification being sent.
* `destination` - Where this copy goes.
* `key` - The library's unsubscribe token key.
* `issued_at` - Now, in Unix seconds, recorded in the token.

#### Returns

`None` unless the notification is for a patron and the destination is
that patron's personal address (channels and account mail never carry
one), or when the public origin is not set or is not `https` (RFC 8058
one-click needs HTTPS, so a loopback `http` origin gets no link).

### severity_reaches

```rust
pub fn severity_reaches(severity: NotificationSeverity, min: NotificationSeverity) -> bool
```

Whether a route with minimum severity `min` takes a notification of
`severity`.

## Constants

### PAUSE_AFTER_FAILURES

```rust
pub const PAUSE_AFTER_FAILURES: i64 = 5;
```

Permanent send failures in a row after which a destination is paused.
A delivery clears the count; an administrator or the patron resumes a
paused destination by hand.

### MAX_ADDRESS_BYTES

```rust
pub const MAX_ADDRESS_BYTES: usize = 1024;
```

Longest destination address, in bytes of its JSON text before it is
sealed. A database whose cell limit is smaller than the sealed text
lowers it further. 1 KiB keeps the insert inside the smallest statement
payload any adapter advertises.

### MAX_SEND_ATTEMPTS

```rust
pub const MAX_SEND_ATTEMPTS: i64 = 10;
```

Send attempts one delivery may make, retries included. A delivery whose
notifier still asks to retry after this many fails.

### NOTIFICATION_RETENTION_DAYS

```rust
pub const NOTIFICATION_RETENTION_DAYS: i64 = 30;
```

Days a notification, its delivery log and its inbox rows are kept.

### MAX_DESTINATION_LABEL_BYTES

```rust
pub const MAX_DESTINATION_LABEL_BYTES: usize = 128;
```

Longest destination label, in bytes.

### MAX_ROUTES_PER_TYPE

```rust
pub const MAX_ROUTES_PER_TYPE: usize = 32;
```

Most routes, offers or patron targets one notification type may have.

### IN_APP_DESTINATION

```rust
pub const IN_APP_DESTINATION: &str = "in-app";
```

The reserved destination id of the built-in "In app" target: an
operational route to it puts the notification in the inbox of every
active Owner and Administrator, where the web app's bell, browser
notifications and the desktop window's system notifications show it.
It is not a stored destination and runs no plugin.

### TEST_NOTIFICATION_TYPE

```rust
pub const TEST_NOTIFICATION_TYPE: &str = "test";
```

The host's built-in `test` type: an administrator or a patron sends it to
one destination to check that it works.

### FOLLOW_NEW_TITLE_NOTIFICATION_TYPE

```rust
pub const FOLLOW_NEW_TITLE_NOTIFICATION_TYPE: &str = "follow_new_title";
```

The host's `follow_new_title` type: a series, author or narrator a
patron follows has a title the library did not know before.

### LIBRARY_BOOKS_ARRIVED_NOTIFICATION_TYPE

```rust
pub const LIBRARY_BOOKS_ARRIVED_NOTIFICATION_TYPE: &str = "library_books_arrived";
```

The host's `library_books_arrived` type: a scan of a store account a
patron linked brought books into the library.

### LIBRARY_NEW_BOOKS_NOTIFICATION_TYPE

```rust
pub const LIBRARY_NEW_BOOKS_NOTIFICATION_TYPE: &str = "library_new_books";
```

The operational type raised when books arrive in the library, for shared
channels. Patrons' own addresses get [`NEW_BOOKS_NOTIFICATION_TYPE`](#new_books_notification_type).

### NEW_BOOKS_NOTIFICATION_TYPE

```rust
pub const NEW_BOOKS_NOTIFICATION_TYPE: &str = "new_books";
```

The patron type raised when books the patron may see arrive in the
library.

### STAFF_ALERTS_NOTIFICATION_TYPE

```rust
pub const STAFF_ALERTS_NOTIFICATION_TYPE: &str = "staff_alerts";
```

The patron type that carries [`JOB_FAILED_NOTIFICATION_TYPE`](#job_failed_notification_type) and
[`STORE_SIGN_IN_EXPIRED_NOTIFICATION_TYPE`](#store_sign_in_expired_notification_type) alerts to an Administrator's
or Owner's own address.

### JOB_FAILED_NOTIFICATION_TYPE

```rust
pub const JOB_FAILED_NOTIFICATION_TYPE: &str = "job_failed";
```

The operational type raised when a job has failed with no try left.

### STORE_SIGN_IN_EXPIRED_NOTIFICATION_TYPE

```rust
pub const STORE_SIGN_IN_EXPIRED_NOTIFICATION_TYPE: &str = "store_sign_in_expired";
```

The operational type raised when a scan ends because the store turned an
account's saved sign-in down.

### MAX_AMBIGUOUS_ANSWERS

```rust
pub const MAX_AMBIGUOUS_ANSWERS: i64 = 2;
```

Sends to one recipient that may end with no answer before the host stops
trying: an operational or account message goes out once more after the
first, since missing it is worse than getting it twice.

### ACCOUNT_MAIL_RETENTION_DAYS

```rust
pub const ACCOUNT_MAIL_RETENTION_DAYS: i64 = 30;
```

How long a delivered or failed account-mail record is kept.

### EMAIL_VERIFICATION_HOURS

```rust
pub const EMAIL_VERIFICATION_HOURS: i64 = 24;
```

How long an email verification link works.

### INVITE_DAYS

```rust
pub const INVITE_DAYS: i64 = 7;
```

How long an emailed invite works, as for every claim ticket.

### PASSWORD_RESET_MINUTES

```rust
pub const PASSWORD_RESET_MINUTES: i64 = 30;
```

How long a password-reset link works.

### VERIFY_TOKEN_CHARS

```rust
pub const VERIFY_TOKEN_CHARS: usize = 64;
```

Length of a verification link's token: 32 random bytes as lowercase hex.

### MAX_INSTANCE_ID_BYTES

```rust
pub const MAX_INSTANCE_ID_BYTES: usize = 128;
```

Longest plugin instance id the account-mail settings body takes.

### MAX_RECOVERY_DELAY_DAYS

```rust
pub const MAX_RECOVERY_DELAY_DAYS: u32 = 90;
```

Longest delayed-recovery wait an Owner may set, in days.

### AUDIENCES

```rust
pub const AUDIENCES: [NotificationAudience; 3] = _;
```

Every audience, in the order of the `audience` column's CHECK list.

### SEVERITIES

```rust
pub const SEVERITIES: [NotificationSeverity; 3] = _;
```

Every severity, lowest first, in the order of the CHECK lists.

### ALERT_ACTIONS

```rust
pub const ALERT_ACTIONS: [NotificationAlertAction; 3] = _;
```

Every alert action, in the order of the `alert_action` CHECK list.

### HOST_NOTIFICATION_TYPES

```rust
pub const HOST_NOTIFICATION_TYPES: &[HostNotificationType] = _;
```

The host's own notification types. Producers of operational and patron
events add theirs here as they land.

### UNSUBSCRIBE_PATH

```rust
pub const UNSUBSCRIBE_PATH: &str = "/unsubscribe/";
```

The path of the one-click unsubscribe routes, before the token.
