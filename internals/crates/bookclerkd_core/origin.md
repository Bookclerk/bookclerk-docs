# bookclerkd_core::origin

Public origin used for OIDC issuer, SSO callbacks, and invite URLs.

Prefers `integrations.public_origin`. When that pin is unset, only a
**bound loopback** `Origin` / `Host` (matching `daemon.listen` ports) is
accepted — never an arbitrary hostname, and never `X-Forwarded-*` /
`Forwarded` / `Via` / `X-Real-IP`. Non-loopback operation must set
`public_origin`; forwarded headers are for login throttling via
`daemon.trusted_proxies`, not for minting issuers.

| Item | Kind | Summary |
| --- | --- | --- |
| [`configured_public_origin`](#configured_public_origin) | function | Trimmed configured origin with no trailing slash, or `None` when unset. |
| [`rewrite_loopback_host`](#rewrite_loopback_host) | function | Rewrite loopback IPs (`127.0.0.1`, `::1`) to `localhost`, keeping scheme/port. |
| [`request_origin`](#request_origin) | function | Request `Origin` when it is a usable absolute origin (not `null`). |
| [`loopback_fallback`](#loopback_fallback) | function | Loopback issuer when nothing is configured or detected, on the port of the loopback bind (`ListenAddrs::localhost_origin`). |
| [`sign_in_origin`](#sign_in_origin) | function | Where a browser on this computer opens a one-time sign-in link. |
| [`detected_origin`](#detected_origin) | function | Origin detected from this request, rewritten to `localhost` on loopback IPs. |
| [`effective_public_origin`](#effective_public_origin) | function | Effective public origin: pinned config, else bound loopback request, else localhost. |
| [`serves_loopback_only`](#serves_loopback_only) | function | True when `integrations.public_origin` is unset or an `http` address of this computer itself, so a page served to another loopback name of the daemon is as much its own as one on the configured address. |
| [`sign_in_return_origin`](#sign_in_return_origin) | function | Origin an identity provider sends the browser back to. |
| [`effective_origin_from_config`](#effective_origin_from_config) | function | Effective origin from a live `Config` plus optional request headers. |

## Functions

### configured_public_origin

```rust
pub fn configured_public_origin(public_origin: Option<&str>) -> Option<String>
```

Trimmed configured origin with no trailing slash, or `None` when unset.

### rewrite_loopback_host

```rust
pub fn rewrite_loopback_host(origin: &str) -> String
```

Rewrite loopback IPs (`127.0.0.1`, `::1`) to `localhost`, keeping scheme/port.

### request_origin

```rust
pub fn request_origin(headers: &HeaderMap) -> Option<String>
```

Request `Origin` when it is a usable absolute origin (not `null`).

### loopback_fallback

```rust
pub fn loopback_fallback(listen: &ListenAddrs) -> String
```

Loopback issuer when nothing is configured or detected, on the port of the
loopback bind (`ListenAddrs::localhost_origin`).

### sign_in_origin

```rust
pub fn sign_in_origin(bound: &[SocketAddr]) -> Option<String>
```

Where a browser on this computer opens a one-time sign-in link.

`http://localhost:<port>` is the origin passkeys need, but a browser tries
both `::1` and `127.0.0.1` for it, and another user's program may listen
on whichever the daemon does not hold. So the link names `localhost` only
when the daemon holds both, or the other does not exist here; otherwise it
names the address the daemon does hold.

#### Arguments

* `bound` - The addresses the daemon's web listeners hold.

#### Returns

The origin, or `None` when the daemon holds no loopback address.

### detected_origin

```rust
pub fn detected_origin(headers: &HeaderMap, listen: &ListenAddrs) -> String
```

Origin detected from this request, rewritten to `localhost` on loopback IPs.

Ignores `Origin` / `Host` when any forwarding header is present, or when the
authority is not a bound loopback listen port.

### effective_public_origin

```rust
pub fn effective_public_origin(
    public_origin: Option<&str>,
    headers: Option<&HeaderMap>,
    listen: &ListenAddrs,
) -> String
```

Effective public origin: pinned config, else bound loopback request, else localhost.

### serves_loopback_only

```rust
pub fn serves_loopback_only(public_origin: Option<&str>) -> bool
```

True when `integrations.public_origin` is unset or an `http` address of this
computer itself, so a page served to another loopback name of the daemon is as much
its own as one on the configured address.

### sign_in_return_origin

```rust
pub fn sign_in_return_origin(cfg: &Config, headers: Option<&HeaderMap>) -> String
```

Origin an identity provider sends the browser back to.

The sign-in's transaction cookie belongs to the host the browser started
on, and a sign-in link may name a loopback address (see
[`sign_in_origin`](#sign_in_origin)), so there the browser returns to that address rather
than to `localhost`. Everywhere else this is
[`effective_origin_from_config`](#effective_origin_from_config).

#### Arguments

* `cfg` - The live configuration.
* `headers` - The browser's request, or `None` outside one.

### effective_origin_from_config

```rust
pub fn effective_origin_from_config(cfg: &Config, headers: Option<&HeaderMap>) -> String
```

Effective origin from a live [`Config`](../bookclerk_config/README.md#config) plus optional request headers.
