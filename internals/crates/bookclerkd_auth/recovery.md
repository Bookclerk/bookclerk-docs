# bookclerkd_auth::recovery

Recovery without a second factor (`docs/adr/notifications.md` decision
8, `docs/server/sign-in.md#recovery-without-a-second-factor`).

A patron who lost their authenticator, passkeys and recovery codes
starts a recovery from a password-reset link
(`POST /api/auth/password-reset/recovery`, in `password_reset`). It
completes when an administrator approves it here, or once the delay
the library's policy sets for the patron's role is over; the
notification sweep completes due recoveries and mails a notice with a
cancel link when one starts and daily after. Opening a cancel link,
signing in to the web app (not a clerk app's library card), resetting
with a second factor or an administrator's
refusal cancels it. Other Owners hear when an Administrator or Owner
starts one.
