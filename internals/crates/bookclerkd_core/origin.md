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
| [`detected_origin`](#detected_origin) | function | Origin detected from this request, rewritten to `localhost` on loopback IPs. |
| [`effective_public_origin`](#effective_public_origin) | function | Effective public origin: pinned config, else bound loopback request, else localhost. |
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

### effective_origin_from_config

```rust
pub fn effective_origin_from_config(cfg: &Config, headers: Option<&HeaderMap>) -> String
```

Effective origin from a live [`Config`](../bookclerk_config/README.md#config) plus optional request headers.
