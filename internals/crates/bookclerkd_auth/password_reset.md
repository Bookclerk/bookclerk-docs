# bookclerkd_auth::password_reset

Self-service password reset (`docs/adr/notifications.md` decision 7,
`docs/server/notifications.md#password-reset`).

A patron who forgot their password asks for a link by address. The
request always answers `202` with the same body and its work runs in a
job, so neither the answer nor its timing says whether an account has
the address. A link goes only to a verified address, works once and
for 30 minutes, and a new one voids the last. The password stays until
the link is used, so asking for links cannot lock anyone out.

Using the link asks for the account's second factor when it has one
(an authenticator code, otherwise a passkey), then sets the password,
signs every device out and mails a password-changed notice. The flow
is off until account mail is ready and a test message through its
notifier was delivered. Requests and link checks count toward the
client's sign-in throttle.
