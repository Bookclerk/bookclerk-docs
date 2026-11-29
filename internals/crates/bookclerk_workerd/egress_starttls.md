# bookclerk_workerd::egress_starttls

The framed tunnel that lets a workerd plugin upgrade a `connect()` socket
to TLS: `startTls()`, and `secureTransport: "on"`, for SMTP, Postgres and
other protocols that do not speak HTTP.

The pinned workerd cannot upgrade a socket it relays through the egress
worker ("not supported on this connection"), so the launcher's egress
relay does it, the same way it originates TLS for `https` fetches. The
SDK's `connect()` asks for a framed tunnel by dialing the host with
[`STARTTLS_HOST_SUFFIX`](#starttls_host_suffix) appended. The egress gate strips the suffix, checks
the real host and port against the plugin's `tcp` grant, and dials on with
the suffix kept; the relay strips it again and asks the host for a tunnel
to the real host, so the host's own check sees the real host too.

On a framed tunnel every byte between the plugin and the relay is a frame:
a one-byte kind, a two-byte big-endian payload length, then the payload.

| Direction | Kind | Payload |
| --- | --- | --- |
| plugin to relay | `0` data | 1 to [`MAX_FRAME_PAYLOAD`](#max_frame_payload) bytes for the server |
| plugin to relay | `1` start TLS | empty |
| relay to plugin | `0` data | 1 to [`MAX_FRAME_PAYLOAD`](#max_frame_payload) bytes from the server |
| relay to plugin | `1` TLS ready | empty |
| relay to plugin | `2` TLS failed | UTF-8 reason, at most [`MAX_FAILURE_REASON_BYTES`](#max_failure_reason_bytes) |
| relay to plugin | `3` TLS closed | empty |

Data frames carry plaintext: before the upgrade the bytes on the wire, and
after it the bytes inside the TLS session, which the relay originates with
the server name the plugin dialed and Mozilla's roots. A tunnel upgrades at
most once. Anything else (an unknown kind, a bad length, a second start)
ends the tunnel. TLS closed means the server ended the session with an
authenticated `close_notify`; a TLS tunnel that ends without it was cut
short, and the SDKs fail the plugin's read instead of reporting a clean
end of stream.

The decoder is sans-IO ([`FrameDecoder`](#framedecoder)) so the `egress_starttls_frames`
fuzz target and the unit tests drive the same code the relay runs.

| Item | Kind | Summary |
| --- | --- | --- |
| [`FrameDecoder`](#framedecoder) | struct | Splits the plugin's byte stream into `ClientFrame`s. |
| [`ClientFrame`](#clientframe) | enum | One frame the plugin sent the relay. |
| [`FrameError`](#frameerror) | enum | Why the plugin's frames were refused. |
| [`encode_data`](#encode_data) | function | Encodes server bytes as data frames for the plugin. |
| [`encode_tls_ready`](#encode_tls_ready) | function | The TLS-ready frame: the upgrade succeeded and later data frames are inside the TLS session. |
| [`encode_tls_closed`](#encode_tls_closed) | function | The TLS-closed frame: the server ended the TLS session with an authenticated `close_notify`, so the plugin's reads end cleanly. A tunnel that ends after TLS ready without this frame was cut short, and the SDKs fail the read rather than report a clean end. |
| [`encode_tls_failed`](#encode_tls_failed) | function | The TLS-failed frame, with `reason` cut to `MAX_FAILURE_REASON_BYTES` on a character boundary. |
| [`encode_client_frame`](#encode_client_frame) | function | Encodes one plugin frame, the inverse of `FrameDecoder`: for tests, the fuzz oracle and the SDK vectors. |
| [`strip_starttls_suffix`](#strip_starttls_suffix) | function | Splits a framed-tunnel host into the real host, or returns `None` when `host` does not ask for a framed tunnel. |
| [`STARTTLS_HOST_SUFFIX`](#starttls_host_suffix) | constant | Host-name suffix that asks the egress gate and relay for a framed tunnel. |
| [`MAX_FRAME_PAYLOAD`](#max_frame_payload) | constant | Largest payload one frame carries, in bytes. |
| [`MAX_FAILURE_REASON_BYTES`](#max_failure_reason_bytes) | constant | Largest reason a TLS-failed frame carries, in bytes. |
| [`FRAME_HEADER_BYTES`](#frame_header_bytes) | constant | Bytes in a frame header: kind, then the payload length. |

## Structs

### FrameDecoder

```rust
pub struct FrameDecoder {
    /* private fields */
}
```

Splits the plugin's byte stream into [`ClientFrame`](#clientframe)s.

Holds at most one partial frame plus the bytes of one read:
[`FrameDecoder::next_frame`](#framedecodernext_frame) consumes each complete frame by moving a
read cursor, and [`FrameDecoder::push`](#framedecoderpush) drops the consumed prefix once
before appending, so each byte is copied a bounded number of times
however the frames are split.

#### FrameDecoder::new

```rust
pub fn new() -> Self
```

A decoder with nothing buffered.

#### FrameDecoder::push

```rust
pub fn push(&mut self, bytes: &[u8])
```

Appends bytes read from the plugin.

##### Arguments

* `bytes` - The next bytes, in order.

#### FrameDecoder::buffered

```rust
pub fn buffered(&self) -> usize
```

Bytes buffered that do not yet make a whole frame.

#### FrameDecoder::next_frame

```rust
pub fn next_frame(&mut self) -> Result<Option<ClientFrame>, FrameError>
```

Takes the next complete frame, if one is buffered.

##### Returns

`Ok(Some(frame))` for a complete frame, `Ok(None)` when more bytes are
needed.

##### Errors

[`FrameError`](#frameerror) as soon as the header shows the frame is malformed,
before its payload arrives; the tunnel must then end.

Implements: `Debug`, `Default`

## Enums

### ClientFrame

```rust
pub enum ClientFrame {
    Data(Vec<u8>),
    StartTls,
}
```

One frame the plugin sent the relay.

**Variants**

- `Data`: Bytes for the server.
- `StartTls`: Upgrade the tunnel to TLS now.

Implements: `Clone`, `Debug`, `Eq`, `PartialEq`

### FrameError

```rust
pub enum FrameError {
    UnknownKind(u8),
    BadDataLength(usize),
    StartTlsPayload(usize),
}
```

Why the plugin's frames were refused.

**Variants**

- `UnknownKind`: The kind byte is not data or start TLS.
- `BadDataLength`: A data frame is empty or longer than [`MAX_FRAME_PAYLOAD`](#max_frame_payload).
- `StartTlsPayload`: A start-TLS frame carries a payload.

Implements: `Clone`, `Copy`, `Debug`, `Display`, `Eq`, `Error`, `PartialEq`

## Functions

### encode_data

```rust
pub fn encode_data(bytes: &[u8]) -> Vec<u8>
```

Encodes server bytes as data frames for the plugin.

#### Arguments

* `bytes` - Bytes from the server, in order; empty encodes nothing.

#### Returns

One data frame per [`MAX_FRAME_PAYLOAD`](#max_frame_payload) bytes.

### encode_tls_ready

```rust
pub fn encode_tls_ready() -> Vec<u8>
```

The TLS-ready frame: the upgrade succeeded and later data frames are
inside the TLS session.

### encode_tls_closed

```rust
pub fn encode_tls_closed() -> Vec<u8>
```

The TLS-closed frame: the server ended the TLS session with an
authenticated `close_notify`, so the plugin's reads end cleanly. A tunnel
that ends after TLS ready without this frame was cut short, and the SDKs
fail the read rather than report a clean end.

### encode_tls_failed

```rust
pub fn encode_tls_failed(reason: &str) -> Vec<u8>
```

The TLS-failed frame, with `reason` cut to [`MAX_FAILURE_REASON_BYTES`](#max_failure_reason_bytes) on
a character boundary.

#### Arguments

* `reason` - Why the handshake failed, for the plugin's error; never
  carries plugin data.

### encode_client_frame

```rust
pub fn encode_client_frame(frame: &ClientFrame) -> Vec<u8>
```

Encodes one plugin frame, the inverse of [`FrameDecoder`]: for tests, the
fuzz oracle and the SDK vectors.

#### Arguments

* `frame` - The frame; a data payload must be 1 to [`MAX_FRAME_PAYLOAD`](#max_frame_payload)
  bytes.

### strip_starttls_suffix

```rust
pub fn strip_starttls_suffix(host: &str) -> Option<&str>
```

Splits a framed-tunnel host into the real host, or returns `None` when
`host` does not ask for a framed tunnel.

#### Arguments

* `host` - Lowercased host from the `CONNECT` line.

#### Returns

`Some(real)` when `host` ends in [`STARTTLS_HOST_SUFFIX`](#starttls_host_suffix) after a
non-empty name; `real` may still be malformed, which the host's check
refuses.

## Constants

### STARTTLS_HOST_SUFFIX

```rust
pub const STARTTLS_HOST_SUFFIX: &str = ".starttls.bookclerk.invalid";
```

Host-name suffix that asks the egress gate and relay for a framed tunnel.

`.invalid` is reserved (RFC 6761), so no real host ends this way.

### MAX_FRAME_PAYLOAD

```rust
pub const MAX_FRAME_PAYLOAD: usize = _;
```

Largest payload one frame carries, in bytes.

### MAX_FAILURE_REASON_BYTES

```rust
pub const MAX_FAILURE_REASON_BYTES: usize = 512;
```

Largest reason a TLS-failed frame carries, in bytes.

### FRAME_HEADER_BYTES

```rust
pub const FRAME_HEADER_BYTES: usize = 3;
```

Bytes in a frame header: kind, then the payload length.
