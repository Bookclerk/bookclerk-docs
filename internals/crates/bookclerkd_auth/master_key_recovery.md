# bookclerkd_auth::master_key_recovery

The operator's recovery copy of the library key, from the web app.

A key kept in the OS keychain is not in any file a backup picks up, so
the desktop window's first run asks its operator to save a recovery copy
(or skip it after a warning) and Settings reminds them until they do.
These routes are the web form of `bookclerk config master-key export`:

- `GET /api/config/master-key` says where the key lives and what the
  operator recorded about a recovery copy of it.
- `POST /api/config/master-key/recovery-copy` answers a recovery copy,
  wrapped with a password from the body (never the URL).
- `PUT /api/config/master-key/recovery-copy/state` records that a copy
  was saved, or that the step was skipped.

The operator token alone never answers the key. A key wrapped with the
auth password needs that password too, from anywhere. Any other key is
copied only on the computer that holds it: from the desktop window or a
direct loopback connection of an install without a reverse proxy.
Elsewhere, `bookclerk config master-key export` on the server makes the
copy.

An Owner may read the status, so the web app can remind them to
elevate; making a copy or recording an answer needs the operator (or an
elevated Owner), since holding the key is the operator's (see the
owner-and-operator ADR).
