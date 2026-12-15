# bookclerkd_core::second_factor

The second-factor policy every library session layer applies: whether
the host requires a passkey or TOTP, and whether a user who has not
enrolled one yet may use a route. Enrollment itself lives in the
daemon's `totp` and `passkeys` modules.
