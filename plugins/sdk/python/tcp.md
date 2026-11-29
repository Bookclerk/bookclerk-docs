# bookclerk_plugin_sdk.tcp

TCP sockets for workerd plugins, with `start_tls` that works under Bookclerk.

The same behavior as the TypeScript SDK's `connect()` (`tcp.ts`) and the
Rust SDK's `net` + `http::start_tls`: a plugin opens a socket to a host
its `[capabilities.network] tcp` grant names, and may upgrade it to TLS
(`secure_transport="starttls"` then [`TcpSocket.start_tls`](#tcpsocketstart_tls)) or start
in TLS (`secure_transport="on"`). The server's certificate is checked for
the dialed name against Mozilla's roots.

The pinned workerd cannot upgrade a socket relayed through the egress worker,
so a socket that may use TLS is a framed tunnel: the SDK dials the host with
[`STARTTLS_HOST_SUFFIX`](#starttls_host_suffix) appended and the launcher's egress relay
originates TLS when asked. Between the plugin and the relay every byte is a
frame: a kind byte, a big-endian 16-bit payload length, then the payload
(`bookclerk-workerd`'s `egress_starttls` module documents the layout).
This module hides the frames; reads and writes are plaintext.

Inside a workerd isolate:

```
from bookclerk_plugin_sdk.tcp import connect

sock = await connect(("smtp.example.com", 587), secure_transport="starttls")
greeting = await sock.read()
...
sock = await sock.start_tls()   # raises when the certificate does not verify
```

Tests pass `dial=` (see [`bookclerk_plugin_sdk.testkit.TestConnect`](testkit_tcp.md#testconnect)).

| Name | Kind | Summary |
| --- | --- | --- |
| [`RawSocket`](#rawsocket) | class | The byte stream a socket runs on: a Workers socket, or a test fake. |
| [`RelayFrame`](#relayframe) | class | One frame the relay sent. |
| [`RelayFrameDecoder`](#relayframedecoder) | class | Splits the relay's byte stream into `RelayFrame`s (sans-IO). |
| [`TcpSocket`](#tcpsocket) | class | A TCP socket; plaintext reads and writes, TLS done by the relay. |
| [`connect`](#connect) | function | Opens a TCP socket to a host the plugin's `tcp` grant names. |
| [`encode_data_frames`](#encode_data_frames) | function | Encodes plaintext for the server as data frames. |
| [`encode_start_tls_frame`](#encode_start_tls_frame) | function | The start-TLS frame. |
| [`parse_tcp_address`](#parse_tcp_address) | function | Parses `"host:port"` (IPv6 in brackets) or `(host, port)`. |
| [`MAX_TCP_FRAME_PAYLOAD`](#max_tcp_frame_payload) | constant | Largest payload one frame carries, in bytes. |
| [`MAX_TLS_FAILURE_REASON_BYTES`](#max_tls_failure_reason_bytes) | constant | Largest reason a TLS-failed frame carries, in bytes. |
| [`STARTTLS_HOST_SUFFIX`](#starttls_host_suffix) | constant | Host-name suffix that asks the egress gate and relay for a framed tunnel. |
| [`SecureTransport`](#securetransport) | constant | How the socket uses TLS, as Workers `SocketOptions.secureTransport`. |

## Classes

### RawSocket

```python
class RawSocket(Protocol)
```

The byte stream a socket runs on: a Workers socket, or a test fake.

#### RawSocket.read

```python
async def read(self) -> bytes | None
```

The next bytes, or `None` once the peer closed.

#### RawSocket.write

```python
async def write(self, data: bytes) -> None
```

Sends `data`.

#### RawSocket.close_write

```python
async def close_write(self) -> None
```

Closes the sending side (a half-close); reads go on.

#### RawSocket.close

```python
async def close(self) -> None
```

Closes both directions.

### RelayFrame

```python
@dataclass(frozen=True)
class RelayFrame
```

One frame the relay sent.

**Fields**

- `kind: Literal['data', 'tls_ready', 'tls_failed', 'tls_closed']`
- `payload: bytes = b''`

### RelayFrameDecoder

```python
class RelayFrameDecoder
```

Splits the relay's byte stream into [`RelayFrame`](#relayframe)s (sans-IO).

Appending and dropping consumed bytes from the front of a `bytearray`
are both amortized constant time per byte in CPython, so delivery split
into small reads stays linear.

#### RelayFrameDecoder.__init__

```python
def __init__(self) -> None
```

A decoder with nothing buffered.

#### RelayFrameDecoder.push

```python
def push(self, data: bytes) -> None
```

Appends bytes read from the relay.

**Args**

- `data`: The next bytes, in order.

#### RelayFrameDecoder.buffered

```python
@property
def buffered(self) -> int
```

Bytes buffered that do not yet make a whole frame.

#### RelayFrameDecoder.next

```python
def next(self) -> RelayFrame | None
```

Takes the next complete frame, if one is buffered.

**Returns**

The frame, or `None` when more bytes are needed.

**Raises**

- `ValueError`: The header shows a malformed frame.

### TcpSocket

```python
class TcpSocket
```

A TCP socket; plaintext reads and writes, TLS done by the relay.

Reads pull from the relay only when called, so a plugin that stops
reading holds the server back rather than filling memory.

The TLS boundary is strict: [`start_tls`](#tcpsocketstart_tls) refuses plaintext the
plugin did not read, and any data the server sends before the relay
reports TLS ready, since either could only be bytes injected before the
handshake. After an upgrade this socket is stale: reads and writes raise,
and `close` does nothing, because the secure socket owns the
connection.

#### TcpSocket.__init__

```python
def __init__(
    self,
    raw: RawSocket,
    hostname: str,
    port: int,
    *,
    framed: bool,
    can_upgrade: bool,
    tls: bool=False,
    link: _Link | None=None,
) -> None
```

Wraps `raw`; use [`connect`](#connect) rather than this constructor.

**Args**

- `raw`: The byte stream to the relay.
- `hostname`: Host the plugin dialed, without the suffix.
- `port`: Port the plugin dialed.
- `framed`: Whether `raw` carries frames.
- `can_upgrade`: Whether [`start_tls`](#tcpsocketstart_tls) is allowed.
- `tls`: Whether the socket is already inside TLS.
- `link`: State shared with the socket this one upgraded from.

#### TcpSocket.read

```python
async def read(self) -> bytes | None
```

The next bytes from the server.

**Returns**

Plaintext bytes, or `None` once the server closed (after an
upgrade: once it ended TLS with `close_notify`).

**Raises**

- `RuntimeError`: The socket upgraded or closed.
- `ValueError`: The relay sent a malformed or unexpected frame.
- `ConnectionError`: After an upgrade, the connection ended without `close_notify`, so the reply may be truncated.

#### TcpSocket.write

```python
async def write(self, data: bytes) -> None
```

Sends bytes to the server.

**Args**

- `data`: Plaintext bytes; empty sends nothing.

**Raises**

- `RuntimeError`: The socket upgraded or closed, or its sending side is closed.

#### TcpSocket.close_write

```python
async def close_write(self) -> None
```

Closes the sending side; reads go on until the server ends.

The TypeScript SDK's `writable.close()`. Does nothing on a stale or
closed socket.

#### TcpSocket.start_tls

```python
async def start_tls(self) -> TcpSocket
```

Upgrades to TLS; call after reading the server's go-ahead.

**Returns**

The secure socket. This socket stops being usable.

**Raises**

- `RuntimeError`: The socket was not opened with `secure_transport="starttls"`, has already upgraded, or has a read still waiting for server bytes (the socket stays plain and usable; finish or cancel that read first).
- `ConnectionError`: The handshake failed (for example the certificate does not verify for the host), or the connection closed first.
- `ValueError`: The server sent plaintext the plugin had not read, or sent data while TLS was starting; the connection is closed.

#### TcpSocket.close

```python
async def close(self) -> None
```

Closes both directions; does nothing on a stale (upgraded) socket.

## Functions

### connect

```python
async def connect(
    address: str | tuple[str, int],
    *,
    secure_transport: SecureTransport='off',
    dial: Dial | None=None,
) -> TcpSocket
```

Opens a TCP socket to a host the plugin's `tcp` grant names.

**Args**

- `address`: `"host:port"` or `(host, port)`.
- `secure_transport`: `"off"` (plain), `"starttls"` (plain until [`TcpSocket.start_tls`](#tcpsocketstart_tls)) or `"on"` (TLS from the start).
- `dial`: Opens the raw socket; workerd's `connect()` by default, a test fake in tests.

**Returns**

The connected socket (after the handshake for `"on"`).

**Raises**

- `ValueError`: A bad address, an IPv6 host with TLS, or an unknown mode.
- `ConnectionError`: The TLS handshake failed.
- `Exception`: Whatever `dial` raises when the grant refuses the host.

### encode_data_frames

```python
def encode_data_frames(data: bytes) -> bytes
```

Encodes plaintext for the server as data frames.

**Args**

- `data`: Bytes to send; empty encodes nothing.

**Returns**

One frame per [`MAX_TCP_FRAME_PAYLOAD`](#max_tcp_frame_payload) bytes.

### encode_start_tls_frame

```python
def encode_start_tls_frame() -> bytes
```

The start-TLS frame.

### parse_tcp_address

```python
def parse_tcp_address(address: str | tuple[str, int]) -> tuple[str, int]
```

Parses `"host:port"` (IPv6 in brackets) or `(host, port)`.

**Args**

- `address`: Where to connect.

**Returns**

`(hostname, port)` with IPv6 brackets removed.

**Raises**

- `ValueError`: No host, or a port outside 1 to 65535.

## Constants

### MAX_TCP_FRAME_PAYLOAD

```python
MAX_TCP_FRAME_PAYLOAD = 16 * 1024
```

Largest payload one frame carries, in bytes.

### MAX_TLS_FAILURE_REASON_BYTES

```python
MAX_TLS_FAILURE_REASON_BYTES = 512
```

Largest reason a TLS-failed frame carries, in bytes.

### STARTTLS_HOST_SUFFIX

```python
STARTTLS_HOST_SUFFIX = '.starttls.bookclerk.invalid'
```

Host-name suffix that asks the egress gate and relay for a framed tunnel.

### SecureTransport

```python
SecureTransport = Literal['off', 'on', 'starttls']
```

How the socket uses TLS, as Workers `SocketOptions.secureTransport`.
