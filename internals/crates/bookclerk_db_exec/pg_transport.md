# bookclerk_db_exec::pg_transport

How a PostgreSQL connection URL is allowed to travel.

One rule for every PostgreSQL connection Bookclerk opens: TLS, except to
loopback. A URL that names another machine gets a verified TLS connection
unless it asks by name for a weaker one, which the host logs a warning
about ([`PgTransport::warning`](#pgtransportwarning)):

| `sslmode` | Loopback | Another machine |
| --- | --- | --- |
| absent, `allow`, `prefer` | no TLS | [`PgTls::VerifyFull`](#pgtls) |
| `disable` | no TLS | no TLS |
| `require` | [`PgTls::Unverified`](#pgtls) | [`PgTls::Unverified`](#pgtls) |
| `require` with `sslrootcert` | [`PgTls::VerifyFull`](#pgtls) | [`PgTls::VerifyFull`](#pgtls) |
| `verify-ca`, `verify-full` | [`PgTls::VerifyFull`](#pgtls) | [`PgTls::VerifyFull`](#pgtls) |

`verify-ca` checks the server's name too. The driver adds `sslrootcert`
to the public authorities instead of replacing them, and anyone can get
a certificate from a public authority, so only the name tells servers
apart.

`allow` and `prefer` mean "TLS if the server offers it", which anyone on
the network path can answer with "no", so they count as unset.

The database guest and `bookclerk export postgres` both connect through
[`PgTransport`](#pgtransport), and the host grants the guest the address
[`tcp_target`](#tcp_target) reads, so the three cannot disagree about a URL.

| Item | Kind | Summary |
| --- | --- | --- |
| [`PgTransport`](#pgtransport) | struct | A PostgreSQL URL split into where to dial, how to protect the connection, and the rest. |
| [`PgTransportError`](#pgtransporterror) | enum | Why a PostgreSQL URL cannot be used. No message holds the URL, which carries the password. |
| [`PgTls`](#pgtls) | enum | The TLS a PostgreSQL connection uses. |
| [`tcp_target`](#tcp_target) | function | TCP host and port a PostgreSQL URL dials; `None` when the text is not a URL, names no server or names a Unix socket. |

## Structs

### PgTransport

```rust
pub struct PgTransport {
    /* private fields */
}
```

A PostgreSQL URL split into where to dial, how to protect the connection,
and the rest.

#### PgTransport::from_url

```rust
pub fn from_url(url: &str) -> Result<Self, PgTransportError>
```

Reads `url` and settles its TLS by the rule in the
[module docs](#).

##### Arguments

* `url` - A `postgres://` URL. `sslrootcert`, when present, holds the
  PEM certificates themselves, or `system` for the public
  authorities alone.

##### Errors

Any [`PgTransportError`](#pgtransporterror); none of them holds the URL.

#### PgTransport::url

```rust
pub fn url(&self) -> &str
```

The URL to parse the remaining options from. It says nothing about
TLS, so options built from it must go through [`Self::apply`](#pgtransportapply). It
holds the password.

#### PgTransport::target

```rust
pub fn target(&self) -> Option<(&str, u16)>
```

Host and port to dial; `None` for a Unix-socket URL.

#### PgTransport::tls

```rust
pub fn tls(&self) -> PgTls
```

The TLS the connection uses.

#### PgTransport::warning

```rust
pub fn warning(&self) -> Option<&'static str>
```

What is weak about this connection, for the log; `None` when nothing
is. The host logs it: the database guest has no log of its own.

#### PgTransport::check_ambient_address

```rust
pub fn check_ambient_address(&self, ambient: bool) -> Result<(), PgTransportError>
```

Refuses an address from the environment that this connection would
follow without noticing.

##### Arguments

* `ambient` - The environment names an address (`PGHOSTADDR`).

##### Errors

[`PgTransportError::AmbientAddress`](#pgtransporterror) when `ambient` is set, the URL
names the server only by name, and no certificate check would tell a
different server apart.

#### PgTransport::apply

```rust
pub fn apply(
    &self,
    options: PgConnectOptions,
    socket_dir: Option<&Path>,
) -> PgConnectOptions
```

Sets this transport on sqlx options parsed from [`Self::url`](#pgtransporturl).

##### Arguments

* `options` - Options parsed from [`Self::url`](#pgtransporturl).
* `socket_dir` - Directory of a local Unix socket that carries the
  connection to [`Self::target`](#pgtransporttarget), when the process may not dial TCP
  itself. The certificate is still checked against the server's own
  name.

##### Returns

The options with their host, socket and TLS settings replaced.

#### PgTransport::explain

```rust
pub fn explain(&self, err: DbErr) -> DbErr
```

Adds what to do about it to a connection error that TLS caused; other
errors pass through unchanged.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

## Enums

### PgTransportError

```rust
pub enum PgTransportError {
    NotAUrl,
    NoServer,
    UnknownSslMode,
    AmbientAddress(String),
    RootCertPath,
}
```

Why a PostgreSQL URL cannot be used. No message holds the URL, which
carries the password.

**Variants**

- `NotAUrl`: The text is not a `postgres://` URL.
- `NoServer`: The URL names no server, or its port is not a number. The driver
  would take the server from `PGHOST`, which this rule cannot judge.
- `UnknownSslMode`: `sslmode` holds a value PostgreSQL does not define.
- `AmbientAddress`: `PGHOSTADDR` is set, and nothing would notice that it leads to another
  server than the one the URL names (its host name).
- `RootCertPath`: `sslrootcert` names a file. The host replaces the path in its own
  configuration with the certificate, so a path left here came from
  somewhere else, such as another host's settings.

Implements: `Clone`, `Debug`, `Display`, `Eq`, `Error`, `From<PgTransportError>`, `PartialEq`

### PgTls

```rust
pub enum PgTls {
    Off,
    Unverified,
    VerifyFull,
}
```

The TLS a PostgreSQL connection uses.

**Variants**

- `Off`: Cleartext: loopback, or `sslmode=disable` in the URL.
- `Unverified`: Encrypted, but any certificate is accepted (`sslmode=require`), so
  someone who can redirect the connection can still read it.
- `VerifyFull`: The certificate must come from a trusted authority and name the
  server.

Implements: `Clone`, `Copy`, `Debug`, `Eq`, `PartialEq`

## Functions

### tcp_target

```rust
pub fn tcp_target(url: &str) -> Option<(String, u16)>
```

TCP host and port a PostgreSQL URL dials; `None` when the text is not a
URL, names no server or names a Unix socket.

`host` and `port` in the query override the URL's authority, `hostaddr`
overrides both hosts, and a `host` that starts with `/` is the directory
of a `.s.PGSQL.{port}` socket.

#### Arguments

* `url` - The connection URL.

#### Returns

The host as written (an IPv6 address keeps its brackets) and the port.
