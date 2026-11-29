# bookclerk_plugin_sdk.testkit_tcp

An in-memory `connect()` for plugin tests: a scripted server behind a fake relay.

The fake speaks the launcher egress relay's frames, so a plugin's
[`start_tls`](tcp.md#tcpsocketstart_tls) and
`secure_transport="on"` code runs as it would on a host. The TypeScript
testkit's `createTestConnect` behaves the same way.

TLS itself is simulated: the fake answers the upgrade with TLS ready (or the
failure `tls_failure` names) and the server sees
[`TestTcpConnection.tls`](#testtcpconnectiontls) turn true. Certificate checks are the relay's
job and are covered by its own tests.

```python
from bookclerk_plugin_sdk.testkit import TestConnect

async def serve(conn):
    greeting = "220 ready"
    await conn.write(greeting + chr(13) + chr(10))

fake = TestConnect(serve)
sock = await fake.connect(("mail.example.com", 587), secure_transport="starttls")
```

| Name | Kind | Summary |
| --- | --- | --- |
| [`TestConnect`](#testconnect) | class | The fake `connect()`, plus what it saw. |
| [`TestDial`](#testdial) | class | One connection the plugin opened. |
| [`TestTcpConnection`](#testtcpconnection) | class | The server's side of one test connection. |

## Classes

### TestConnect

```python
class TestConnect
```

The fake `connect()`, plus what it saw.

Pass [`dial`](#testconnectdial) as `connect(..., dial=fake.dial)`, or call
`connect` directly.

#### TestConnect.__init__

```python
def __init__(
    self,
    serve: Callable[[TestTcpConnection], Awaitable[None] | None],
    *,
    allows: Callable[[str, int], bool] | None=None,
    tls_failure: Callable[[str], str | None] | None=None,
) -> None
```

Creates the fake.

**Args**

- `serve`: Runs the server for each connection the plugin opens.
- `allows`: Stands in for the plugin's `tcp` grant: return `False` to refuse, as the egress gate does (`network_not_granted`). Default: allow all.
- `tls_failure`: The handshake outcome for an upgrade: a reason string fails it, as a certificate that does not verify would. Default: succeed.

#### TestConnect.dial

```python
async def dial(self, hostname: str, port: int) -> RawSocket
```

Opens a raw socket as workerd's `connect()` would.

**Args**

- `hostname`: Host as the SDK dials it, suffix included for a framed tunnel.
- `port`: Port.

**Returns**

The raw socket to the fake relay.

**Raises**

- `ConnectionError`: `allows` refused the host (`network_not_granted`).

#### TestConnect.connect

```python
async def connect(
    self,
    address: str | tuple[str, int],
    *,
    secure_transport: SecureTransport='off',
) -> TcpSocket
```

The SDK's [`connect`](tcp.md#connect) against this fake.

**Args**

- `address`: `"host:port"` or `(host, port)`.
- `secure_transport`: `"off"`, `"starttls"` or `"on"`.

**Returns**

The connected socket.

### TestDial

```python
@dataclass(frozen=True)
class TestDial
```

One connection the plugin opened.

**Attributes**

- `hostname`: Host without the framing suffix.
- `port`: Port the plugin dialed.
- `tunnel`: `"off"` for a plain socket, `"framed"` for one that may use TLS.

### TestTcpConnection

```python
class TestTcpConnection
```

The server's side of one test connection.

#### TestTcpConnection.__init__

```python
def __init__(self, dial: TestDial, pair: _Pair) -> None
```

Wraps the shared state of one dial.

**Args**

- `dial`: What the plugin dialed.
- `pair`: The state the fake relay and the server share.

#### TestTcpConnection.tls

```python
@property
def tls(self) -> bool
```

Whether the connection has upgraded to (simulated) TLS.

#### TestTcpConnection.read

```python
async def read(self) -> bytes | None
```

The next plaintext bytes the plugin wrote.

**Returns**

The bytes, or `None` once the plugin closed its side.

#### TestTcpConnection.read_line

```python
async def read_line(self) -> str | None
```

Reads up to and including the next newline, decoded as UTF-8.

**Returns**

The line, or `None` when the plugin closed first.

#### TestTcpConnection.write

```python
async def write(self, data: bytes | str) -> None
```

Sends bytes (or UTF-8 text) to the plugin.

**Args**

- `data`: What to send.

#### TestTcpConnection.wait_for_tls

```python
async def wait_for_tls(self) -> None
```

Waits until the plugin asks to upgrade and the upgrade is answered.

#### TestTcpConnection.close

```python
async def close(self) -> None
```

Ends the connection; after an upgrade, TLS ends cleanly.

#### TestTcpConnection.cut

```python
async def cut(self) -> None
```

Cuts the connection without ending TLS, as a dropped one would.

After an upgrade the plugin's next read fails as possibly truncated.
