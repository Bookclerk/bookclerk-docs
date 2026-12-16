# bookclerkd_auth::recovery_codes

Second-factor recovery codes (`docs/adr/notifications.md` decision 8,
`docs/server/sign-in.md#recovery-codes`).

A patron gets ten single-use codes when they set up their first second
factor (an authenticator app or a passkey), shown once in the answer to
that enrollment. They can see how many are left and make a new set,
which replaces the old one. A code finishes a password reset in place
of the authenticator code or passkey (`crate::password_reset`); the
codes go in the same write that removes the account's last second
factor.
